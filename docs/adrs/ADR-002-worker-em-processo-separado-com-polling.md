# ADR-002 — Worker em processo separado com polling de 2 segundos

| Campo | Valor |
| --- | --- |
| **Status** | Aceito |
| **Data** | 2026-12-26 |
| **Decisores** | Diego (Eng. Sênior, Plataforma), Larissa (Tech Lead), Bruno (Eng. Pleno, Pedidos) |
| **Consultados** | Marcos (PM) |
| **Decisões relacionadas** | [ADR-001](./ADR-001-padrao-outbox-no-mysql.md), [ADR-003](./ADR-003-retry-com-backoff-e-dlq.md), [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md) |

## Contexto

Decidido o outbox ([ADR-001](./ADR-001-padrao-outbox-no-mysql.md)), a pergunta seguinte foi imediata: *"como o worker lê isso?"* `[09:08] Larissa`.

Três restrições delimitam a resposta:

1. **O banco é MySQL.** Não existe listener nativo equivalente ao `NOTIFY/LISTEN` do Postgres; trigger de banco executa SQL, mas não notifica processo externo `[09:09] Diego`.
2. **O requisito de latência é de 10 segundos**, não de milissegundos `[09:02] Marcos`.
3. **A aplicação tem uma única entry-point hoje** (`src/server.ts`), que sobe o Express e registra `SIGINT`/`SIGTERM` para shutdown. Não existe nenhum processo de background no projeto.

Diego levantou a restrição operacional que determina o formato:

> "Uma coisa importante: o worker tem que rodar como processo separado, não dentro da mesma instância da API. Senão se a API reinicia, perde o worker." `[09:11] Diego`

Larissa apontou o caminho dentro da estrutura existente: há espaço para uma entry-point nova, nos moldes do que já existe em `src/server.ts`, criando um `src/worker.ts` e um script `npm run worker` `[09:11] Larissa`.

## Decisão

O processamento da outbox roda em um **processo separado, com polling em loop a cada 2 segundos**.

- **Mecanismo:** a cada 2 segundos, o worker busca os eventos pendentes mais antigos, processa e marca o resultado `[09:09] Diego`.
- **Topologia:** processo próprio, nunca dentro da instância da API — reinício da API não pode derrubar a entrega `[09:11] Diego`. Mesmo banco, mesma stack, mesma `DATABASE_URL`; apenas não é o mesmo processo `[09:11] Diego`.
- **Conexão:** o worker instancia o **seu próprio `PrismaClient`**, porque o client é por processo: *"Mesmo banco, mesma DATABASE_URL, mas instância nova porque é outro processo Node."* `[09:30] Bruno`
- **Estrutura de código:** entry-point nova, a criar em `src/worker.ts`, espelhando a que já existe em `src/server.ts`, acionada por um script `npm run worker` `[09:11] Larissa`. A lógica de processamento mora dentro do próprio módulo de webhooks, não na entry-point `[09:28] Bruno`.
- **Concorrência:** **um único worker**. Com um só processo, a leitura segue a ordem de `created_at` da outbox e o cliente recebe os eventos de um mesmo pedido em ordem `[09:12] Diego`.
- **Latência aceita:** o pior caso de espera em fila é de 2 segundos, formalmente aceito: *"A latência mínima vai ser 2 segundos no pior caso. Aceitamos."* `[09:10] Larissa`. Marcos confirmou do lado de produto: *"2 segundos serve, perfeito."* `[09:10] Marcos`

### Limitação de ordering registrada

Não há garantia de **ordering global**, apenas ordering **por `order_id`** e **enquanto houver um único worker** `[09:13] Larissa`. Se o sistema for escalado para múltiplos workers em paralelo, a garantia se perde; as saídas conhecidas são particionar por `order_id` ou usar lock pessimista, tratadas como *"problema do futuro, não agora"* `[09:13] Diego`. A decisão é confortável porque os clientes nunca pediram ordering global — *"eles só querem saber se cada pedido deles mudou"* `[09:14] Marcos`.

## Alternativas consideradas

### A1 — Worker dentro do processo da API (descartada)

Rodar o loop de entrega como um `setInterval` ou job dentro da própria instância Express.

- **Por que foi descartada:** se a API reinicia, o worker vai junto `[09:11] Diego`. Além disso, o processamento competiria por event loop com o atendimento das requisições HTTP.
- **Trade-off que motivou o descarte:** seria operacionalmente mais barato (um processo só, um deploy só, nenhum script novo) ao custo de acoplar o ciclo de vida da entrega ao ciclo de vida da API — inaceitável para um mecanismo que precisa sobreviver a deploys e reinícios.

### A2 — Trigger de banco para processamento reativo (descartada)

Bruno perguntou explicitamente se não daria para usar trigger do banco para ser mais reativo `[09:09] Bruno`.

- **Por que foi descartada:** MySQL não tem `NOTIFY/LISTEN`; a trigger só executa SQL e não avisa processo externo. Notificar o worker exigiria improvisar escrita em arquivo ou chamada a um endpoint, o que *"fica esquisito"*. E polling de 2 segundos *"atende o requisito de abaixo de 10 segundos tranquilo"* `[09:09] Diego`.
- **Trade-off que motivou o descarte:** latência quase zero em troca de um mecanismo frágil, fora do idioma do banco e difícil de testar. Como o requisito de latência tem uma ordem de grandeza de folga, não há o que comprar com essa complexidade.

### A3 — Múltiplos workers em paralelo desde o início (adiada)

Bruno perguntou o que acontece quando for preciso escalar `[09:13] Bruno`.

- **Por que foi adiada:** com múltiplos workers concorrendo na mesma tabela, perde-se a garantia de ordering por `order_id` e passa a ser necessário particionamento ou lock pessimista `[09:12] Diego` / `[09:13] Diego`. Nenhum dos dois é necessário no volume atual.
- **Trade-off que motivou o adiamento:** vazão e tolerância a falha do processo em troca de complexidade de coordenação e perda de uma garantia que hoje sai de graça. Fica registrado como caminho de evolução, não como lacuna.

### A4 — Intervalo de polling maior, de 5 a 10 segundos (alternativa plausível, não discutida na reunião)

- **Por que não foi adotada:** 2 segundos deixa margem confortável dentro do limite de 10 segundos percebido pelo cliente `[09:02] Marcos`, absorvendo o tempo da própria chamada HTTP (que tem timeout de 10 segundos, `[09:42] Diego`) sem furar a expectativa. Um intervalo maior consumiria essa margem sem ganho operacional relevante.

## Consequências

### Positivas

- **Entrega sobrevive a deploy e reinício da API.** Os ciclos de vida são independentes `[09:11] Diego`.
- **Isolamento de recursos.** Chamadas HTTP lentas para clientes não competem com o event loop que atende requisições de pedidos.
- **Ordering por pedido sai de graça.** Um único worker lendo por `created_at` entrega `PAID` → `PROCESSING` → `SHIPPED` na ordem correta, sem nenhum mecanismo adicional `[09:12] Diego`.
- **Reaproveita a stack inteira.** Mesmo Prisma, mesmo MySQL, mesmo Pino, mesma convenção de módulos — a entry-point nova é um espelho de `src/server.ts`, não um projeto à parte `[09:11] Larissa` / `[09:11] Bruno`.
- **Implementação simples e testável.** Um loop com consulta, processamento e marcação é trivial de simular em teste, sem depender de infraestrutura de mensageria.

### Negativas

- **Latência de fila de até 2 segundos**, aceita formalmente, mas que é piso: nenhuma entrega será mais rápida que o tick do polling `[09:10] Larissa`.
- **Consulta recorrente ao banco mesmo sem trabalho a fazer** — polling vazio a cada 2 segundos, indefinidamente.
- **Ponto único de falha.** Com um único worker, se o processo cai e ninguém percebe, os eventos se acumulam como pendentes e nenhuma entrega acontece. Não há failover nesta fase, e o alerta por e-mail ficou fora de escopo `[09:37] Larissa` — a detecção depende de observabilidade (detalhada no FDD).
- **Mais um processo para operar e implantar**, com seu próprio ciclo de vida, shutdown gracioso e pool de conexões `[09:30] Bruno`.
- **Garantia de ordering é condicional** e deixa de valer no dia em que escalar for necessário `[09:13] Larissa`.

### Trade-off explícito

Trocamos **reatividade e escalabilidade horizontal** por **simplicidade operacional e ordering garantida por pedido**. O polling de 2 segundos é deliberadamente "burro": custa uma consulta a cada tick e cria um piso de latência, mas elimina a necessidade de qualquer mecanismo de notificação entre banco e aplicação, e o single-worker converte um problema difícil (ordenação distribuída) em propriedade trivial. O preço real é o ponto único de falha, mitigado apenas por observabilidade nesta fase.
