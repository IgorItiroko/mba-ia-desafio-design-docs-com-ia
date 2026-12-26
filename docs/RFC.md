# RFC — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Autor** | Larissa (Tech Lead) |
| **Status** | **Em revisão** — submetido à equipe `[09:50] Larissa` |
| **Data** | 2026-12-26 |
| **Revisores** | Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma) — revisão técnica em sessão agendada `[09:50] Larissa`; Sofia (Eng. Segurança) — revisão de segurança bloqueante, mín. 2 dias úteis antes do deploy `[09:46] Sofia`; Marcos (PM) — ciente, valida escopo e prazo |
| **Documentos relacionados** | [PRD](./PRD.md) (problema, escopo e métricas) · [FDD](./FDD.md) (contratos e implementação) · [ADRs](./adrs/) (decisões fechadas) |

---

## 1. Resumo executivo (TL;DR)

Três clientes B2B pediram formalmente notificação de mudança de status de pedido em tempo real, hoje suprida por polling em `GET /orders` `[09:00] Marcos`. Propomos implementar **webhooks outbound** usando o **padrão outbox sobre o MySQL existente**: a mudança de status grava o evento na mesma transação SQL que já atualiza o pedido, e um **worker em processo separado**, com polling de 2 segundos, entrega as notificações por HTTP POST assinado com HMAC-SHA256.

Falhas são retentadas 5 vezes com backoff exponencial ao longo de ~15 horas; esgotadas, o evento vai para uma dead letter com replay manual restrito a `ADMIN`. A garantia é **at-least-once**, com deduplicação pelo cliente via `X-Event-Id`.

**Nenhuma infraestrutura nova é introduzida** e nenhum padrão novo é criado: o módulo entra como mais um em `src/modules/`, reaproveitando `AppError`, error middleware, Pino, schemas Zod e `requireRole` `[09:30] Larissa`. Estimativa: **3 sprints**, incluindo a revisão de segurança `[09:46] Larissa`.

---

## 2. Contexto e problema

O OMS controla hoje todo o ciclo de vida do pedido — máquina de estados validada, estoque transacional e trilha de auditoria em `order_status_history` — mas **não tem nenhum mecanismo de notificação externa**: zero eventos, filas, brokers ou chamadas HTTP de saída.

A consequência é que os clientes integradores descobrem mudanças por consulta repetida ao endpoint de listagem de pedidos, o que *"tá deixando a integração lenta e cara pra eles"* `[09:00] Marcos`. Um dos três clientes sinalizou possível migração para o concorrente se não houver entrega até o fim do trimestre `[09:00] Marcos`.

Dois parâmetros do problema moldam toda a proposta:

- **A tolerância de latência é frouxa.** "Tempo real", para esses clientes, é qualquer coisa abaixo de 10 segundos `[09:02] Marcos`. Isso abre espaço para uma solução assíncrona simples.
- **A tolerância de inconsistência é zero.** *"Não pode ter caso de status mudar e evento não sair"* `[09:40] Bruno`. Isso fecha a porta para qualquer desenho em que a publicação do evento e a mudança de status possam divergir.

O escopo é exclusivamente **outbound**: os clientes querem receber, não enviar `[09:02] Marcos` / `[09:03] Sofia`.

A motivação de produto, as métricas e o escopo completo estão no [PRD](./PRD.md); este documento trata de como pretendemos resolver.

---

## 3. Proposta técnica

### Visão geral

```mermaid
flowchart LR
    A["PATCH /orders/:id/status"] --> B
    subgraph TX["Transação única (API)"]
        B["Atualiza orders<br/>+ order_status_history<br/>+ estoque"] --> C["INSERT na outbox<br/>payload renderizado"]
    end
    C -.->|"commit ou rollback<br/>em conjunto"| D[("MySQL<br/>webhook_outbox")]
    D -->|"polling 2s<br/>pendentes mais antigos"| E["Worker<br/>processo separado"]
    E -->|"POST assinado HMAC<br/>timeout 10s"| F["Endpoint https<br/>do cliente"]
    F -->|"falha"| G["Retry 1m/5m/30m/2h/12h"]
    G -->|"5ª falha"| H[("webhook_dead_letter")]
    H -.->|"replay manual (ADMIN)"| D
```

### Os cinco componentes

1. **Publicação transacional.** A publicação do evento entra dentro do `prisma.$transaction` que `OrderService.changeStatus` já executa em `src/modules/orders/order.service.ts`. Se o commit aconteceu, o evento existe; se houve rollback, ele não existe. A forma de acoplamento acordada é uma função que recebe o `tx` da transação corrente, em vez de injetar o repository de webhooks no `OrderService` `[09:41] Bruno` / `[09:41] Diego`.

2. **Outbox no MySQL existente.** Tabela com índice no campo de status e em `created_at`, lida em batch pequeno `[09:08] Diego`. O payload é gravado **já renderizado**, como snapshot do estado no instante da transição `[09:52] Larissa`. O filtro de quais status interessam a cada cliente é aplicado **na inserção**: status que ninguém assina não gera linha `[09:34] Bruno`.

3. **Worker em processo separado.** Entry-point nova, a criar, espelhando a que já existe em `src/server.ts`, com script `npm run worker` `[09:11] Larissa`. Processo próprio — *"se a API reinicia, perde o worker"* `[09:11] Diego` — com `PrismaClient` próprio, mesmo banco `[09:30] Bruno`. **Um único worker**, o que dá ordering por `order_id` de graça.

4. **Entrega assinada.** POST com timeout de 10 segundos `[09:42] Diego`, corpo assinado em HMAC-SHA256 com a secret **daquele endpoint** `[09:20] Sofia` / `[09:21] Sofia`, acompanhado dos headers de identificação do evento, do cadastro e do instante de envio. URL obrigatoriamente `https` `[09:23] Sofia` e payload limitado a 64KB `[09:24] Diego`.

5. **Falha e recuperação.** 5 tentativas com backoff 1m/5m/30m/2h/12h `[09:17] Diego`; depois, dead letter em tabela separada com payload e motivo `[09:18] Diego`, reprocessável por endpoint administrativo restrito a `ADMIN` e com log de quem executou `[09:36] Sofia`.

### Superfície de API

Quatro famílias de endpoint, detalhadas com payloads e status codes no [FDD](./FDD.md): CRUD de configuração de webhook, rotação de secret com grace period de 24h, consulta de histórico de entregas e replay administrativo da dead letter.

### O que a proposta deliberadamente não traz

Nenhum broker, cache ou componente de infraestrutura novo; nenhuma biblioteca de fila; nenhuma alteração no error middleware. O módulo entra como mais um em `src/modules/`, com códigos de erro no padrão `WEBHOOK_*` estendendo `AppError`, que o middleware centralizado já traduz sem precisar de mudança `[09:29] Bruno` / `[09:29] Larissa`.

---

## 4. Alternativas consideradas

| Alternativa | Por que foi descartada | Trade-off que motivou o descarte |
| --- | --- | --- |
| **Disparo síncrono de HTTP dentro do `changeStatus`** `[09:04] Bruno` / `[09:06] Diego` | A transação já é pesada; um cliente lento travaria mudança de status de outros pedidos. E não há resposta aceitável para "o cliente caiu": dar rollback na transição por causa disso não é opção `[09:04] Bruno` | Entrega imediata, sem latência de fila, em troca de acoplar a disponibilidade do fluxo de pedidos à de terceiros. Como o requisito é de 10 segundos, não havia latência a comprar |
| **Redis Streams ou broker dedicado** `[09:07] Larissa` / `[09:07] Diego` | Exigiria infraestrutura nova para um time pequeno: *"Subir Redis Cluster pra isso é overengineering"* `[09:07] Diego` | Consumo reativo, melhor vazão e escala horizontal natural, em troca de um componente novo para operar **e** do problema de dual write entre broker e banco, que o outbox elimina de graça |
| **Trigger de banco para notificar o worker** `[09:09] Bruno` / `[09:09] Diego` | MySQL não tem `NOTIFY/LISTEN`; trigger só executa SQL e não avisa processo externo. Improvisar via arquivo ou endpoint *"fica esquisito"* `[09:09] Diego` | Reatividade quase imediata em troca de um mecanismo frágil e fora do idioma do banco, sem ganho sobre o requisito de latência |
| **Retry em 3 tentativas** `[09:16] Bruno` / `[09:16] Diego` | Morreria em 30 minutos; já houve cliente com duas horas de indisponibilidade em manutenção planejada `[09:16] Diego` | Sinal de falha mais cedo e outbox liberada mais rápido, em troca de matar eventos cujo destinatário voltaria — caso já observado, não hipotético |
| **Secret global da plataforma** `[09:21] Sofia` | *"Senão se vaza uma, vaza tudo"* `[09:21] Sofia`, com precedente de cliente que vazou secret em log `[09:22] Diego` | Elimina toda a gestão de ciclo de vida de secret em troca de raio de explosão total no primeiro vazamento |
| **Entrega exactly-once** `[09:25] Diego` | Exigiria coordenação dos dois lados e complexidade muito maior; Stripe e GitHub operam com at-least-once `[09:25] Diego` | Dispensaria o cliente de deduplicar, em troca de um protocolo com estado que nenhum cliente de webhook implementa |
| **Dead letter como status `failed` na própria outbox** `[09:17] Larissa` / `[09:18] Diego` | Poluiria a tabela quente, lida a cada 2 segundos, com linhas que nunca mais serão processadas `[09:18] Diego` | Uma tabela a menos em troca de leitura mais suja no caminho crítico do worker |

O racional completo de cada uma está nos ADRs correspondentes (seção 7).

---

## 5. Questões em aberto

Pontos levantados na reunião e **não decididos** ou explicitamente adiados. Entram aqui para que a revisão os enderece ou confirme o adiamento.

**Q1 — Rate limiting de saída.** *"Se o cliente tem 50 pedidos mudando de status em um minuto, a gente bombardeia ele com 50 chamadas?"* `[09:38] Diego`. Decisão adiada: *"A gente observa e implementa se virar problema"* `[09:39] Diego`, registrada por Larissa como *"observar e decidir depois"* `[09:39] Larissa`. **Em aberto:** não há limite, nem métrica definida para disparar a revisão desse ponto.

**Q2 — Política de arquivamento da outbox.** Diego previu arquivar linhas entregues *"depois de 30 dias ou assim"*, mas colocou fora do escopo da feature `[09:08] Diego`. **Em aberto:** sem arquivamento, a tabela cresce indefinidamente — e o [ADR-007](./adrs/ADR-007-payload-snapshot-na-insercao.md) (payload renderizado por linha) acelera esse crescimento. Falta definir janela, mecanismo e dono.

**Q3 — Caminho de escala do worker.** Hoje é single-worker, o que garante ordering por `order_id` `[09:12] Diego`. Para escalar, Diego citou duas saídas — particionar por `order_id` ou lock pessimista — sem escolher: *"isso é problema do futuro, não agora"* `[09:13] Diego`. **Em aberto:** qual das duas, e qual o gatilho de volume que obriga a decidir.

**Q4 — `customer_id` no body ou no path.** O JWT atual representa o usuário operador, não o cliente, então o `customer_id` não pode vir do token `[09:32] Bruno`. Larissa fechou que ele é informado explicitamente, mas deixou a forma em aberto: *"o customer_id é passado no body ou no path"* `[09:32] Larissa`. **Em aberto:** é uma escolha de contrato que precisa ser resolvida antes de o FDD congelar os endpoints.

**Q5 — Endurecimento de autorização no CRUD de configuração.** O replay de DLQ exige `ADMIN` `[09:36] Sofia`, mas o CRUD segue aberto a qualquer role autenticada: *"Por enquanto sim. Mais pra frente a gente pode endurecer"* `[09:37] Sofia`. **Em aberto:** qualquer usuário autenticado pode cadastrar ou alterar o endpoint de destino e disparar rotação de secret de qualquer customer. Vale confirmar com a Sofia se isso se sustenta até a próxima fase.

**Q6 — Detecção de problema sem alerta ao cliente.** O aviso por e-mail ao cliente com webhook falhando foi adiado para a próxima fase, *"depois que a gente medir o impacto"* `[09:37] Marcos` / `[09:37] Larissa`. **Em aberto:** enquanto isso, nada avisa ativamente que eventos estão chegando à dead letter ou que o worker parou — a detecção depende de alguém olhar. Qual é o mínimo de observabilidade que supre isso na fase 1?

---

## 6. Impacto e riscos

### Impacto no sistema existente

| Área | Impacto |
| --- | --- |
| `OrderService.changeStatus` | Passa a consultar configuração de webhook e, quando aplicável, inserir na outbox dentro da transação. É a única alteração em código existente, e é no caminho mais crítico do sistema `[09:40] Bruno` |
| Schema do banco | Quatro tabelas novas (configuração, outbox, entregas, dead letter) e a migration correspondente |
| Operação | Um processo novo para implantar e monitorar, com ciclo de vida independente da API `[09:11] Diego` |
| Error middleware, logger, auth | **Nenhuma alteração.** Os erros `WEBHOOK_*` estendem `AppError` e são traduzidos pelo middleware existente; o replay reusa `requireRole` `[09:29] Bruno` / `[09:36] Larissa` |
| Clientes B2B | Precisam implementar verificação de HMAC e deduplicação por `event_id` — trabalho do lado deles, apoiado pela documentação do portal `[09:26] Marcos` |

### Riscos de arquitetura

O registro completo (com probabilidade, impacto e contingência) está no [PRD](./PRD.md#10-riscos-e-mitigação). Em nível arquitetural, três merecem atenção da revisão:

- **O worker é ponto único de falha.** Sem failover e sem alerta automático nesta fase, um processo morto significa fila parada e silenciosa (ver Q6).
- **A transação de pedidos ganha um novo motivo de falhar.** A inserção obrigatória na outbox é intencional `[09:41] Diego`, mas significa que um defeito no módulo de webhooks pode bloquear mudança de status — o fluxo mais crítico do OMS.
- **A outbox cresce sem política de retenção** (ver Q2), com payload completo por linha.

---

## 7. Decisões relacionadas

| ADR | Decisão | O que ele fecha nesta proposta |
| --- | --- | --- |
| [ADR-001](./adrs/ADR-001-padrao-outbox-no-mysql.md) | Padrão outbox no MySQL | Onde o evento é registrado e por que na mesma transação |
| [ADR-002](./adrs/ADR-002-worker-em-processo-separado-com-polling.md) | Worker em processo separado, polling 2s | Como o evento sai da tabela e vira entrega |
| [ADR-003](./adrs/ADR-003-retry-com-backoff-e-dlq.md) | Retry com backoff e DLQ em tabela separada | O que acontece quando o cliente está fora do ar |
| [ADR-004](./adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint | Como o cliente confia no que recebe |
| [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-event-id.md) | At-least-once com `X-Event-Id` | Qual garantia de entrega prometemos |
| [ADR-006](./adrs/ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões do projeto | Por que não há padrão nem dependência nova |
| [ADR-007](./adrs/ADR-007-payload-snapshot-na-insercao.md) | Payload snapshot na inserção | Por que o evento é um fato histórico, não uma consulta tardia |

---

## 8. O que esta revisão precisa decidir

1. Confirmar ou rejeitar a abordagem geral da seção 3.
2. Resolver **Q4** (`customer_id` no body ou no path) — bloqueia o congelamento dos contratos no FDD.
3. Posicionar-se sobre **Q5** (autorização do CRUD) — é a única questão em aberto com implicação de segurança imediata; precisa de parecer da Sofia.
4. Definir o mínimo de observabilidade da fase 1 em resposta a **Q6**, dado que o alerta ao cliente está fora de escopo.
5. Registrar **Q1, Q2 e Q3** como dívida consciente, com gatilho de reavaliação, ou trazê-las para o escopo atual.
