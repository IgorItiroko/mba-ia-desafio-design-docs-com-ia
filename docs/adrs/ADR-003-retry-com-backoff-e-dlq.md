# ADR-003 — Retry com backoff exponencial e dead letter queue em tabela separada

| Campo | Valor |
| --- | --- |
| **Status** | Aceito |
| **Data** | 2026-12-26 |
| **Decisores** | Diego (Eng. Sênior, Plataforma), Larissa (Tech Lead), Bruno (Eng. Pleno, Pedidos) |
| **Consultados** | Marcos (PM), Sofia (Eng. Segurança) |
| **Decisões relacionadas** | [ADR-001](./ADR-001-padrao-outbox-no-mysql.md), [ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md), [ADR-005](./ADR-005-entrega-at-least-once-com-event-id.md) |

## Contexto

A entrega depende de um endpoint HTTP fora da nossa infraestrutura, então a falha não é exceção, é rotina. Larissa colocou a pergunta diretamente: *"Vamos pra retry. Se o cliente tá offline, o que a gente faz?"* `[09:14] Larissa`.

Duas referências concretas enquadraram a discussão:

- Já houve cliente com **indisponibilidade de duas horas em manutenção planejada** `[09:16] Diego` — qualquer política que morra em minutos perderia eventos num cenário já observado.
- Retry indefinido traz o problema oposto: *"evento ficar pendurado pra sempre se o cliente sumiu"* `[09:15] Diego`.

Há ainda uma restrição de produto relevante: o alerta automático ao cliente sobre webhooks com problema (por e-mail, após falhas consecutivas) foi **explicitamente adiado** para uma fase futura `[09:37] Marcos` / `[09:37] Larissa`. Logo, o tratamento de falha precisa se sustentar sem notificação proativa ao cliente.

## Decisão

### Política de retry

**5 tentativas**, com backoff exponencial em **1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas** — aproximadamente **15 horas** entre a primeira falha e a última tentativa `[09:17] Diego` / `[09:17] Larissa`.

Conta como falha, além de erro HTTP, a resposta que ultrapassa o **timeout de 10 segundos**: *"Cliente lento que não responde em 10s a gente trata como falha e marca pra retry."* `[09:42] Diego`

O número 5 foi escolhido por cobrir uma janela de 12 a 24 horas `[09:15] Diego`, e Marcos ratificou o limite do ponto de vista de negócio: *"Se um cliente meu cair por 15 horas, ele já tá com problema sério dele. Acho aceitável."* `[09:17] Marcos`

### Dead letter queue

Esgotadas as 5 tentativas, o evento é movido para uma **tabela `webhook_dead_letter` separada**, contendo a **payload, o motivo da falha e o timestamp** `[09:18] Diego`.

### Reprocessamento

O replay é **manual, via endpoint administrativo**, e recoloca o evento na outbox como pendente `[09:18] Diego` / `[09:35] Diego`.

Sofia impôs duas condições sobre esse endpoint:

> "Tem que ser ADMIN sim. Mexer em fila de entrega de notificação não é coisa de operador. E o endpoint de admin tem que logar quem fez o replay, pra auditoria." `[09:36] Sofia`

A autorização reaproveita o `requireRole` que já existe em `src/middlewares/auth.middleware.ts`, sem construir nada novo `[09:36] Larissa`.

## Alternativas consideradas

### A1 — 3 tentativas (descartada)

Bruno propôs uma política mais agressiva: *"3 não é melhor? Mais agressivo."* `[09:16] Bruno`

- **Por que foi descartada:** *"3 é pouco. Se o cliente teve indisponibilidade de manhã, a gente retentaria três vezes em 30 minutos e mataria. Já tinha cliente nosso com indisponibilidade de duas horas em manutenção planejada."* `[09:16] Diego`
- **Trade-off que motivou o descarte:** liberaria o evento (e a linha da outbox) mais rápido, dando sinal de falha mais cedo, mas ao custo de declarar morto um evento cujo destinatário voltaria em menos de duas horas — um caso real, não hipotético. Troca ruim: o custo de manter o evento vivo é baixo, o custo de perdê-lo é alto.

### A2 — Retry indefinido com backoff (descartada)

Citada por Diego como posição defendida por parte do mercado `[09:15] Diego`.

- **Por que foi descartada:** *"isso traz o problema de evento ficar pendurado pra sempre se o cliente sumiu"* `[09:15] Diego`.
- **Trade-off que motivou o descarte:** eliminaria completamente a perda de evento, ao custo de acumular indefinidamente trabalho condenado — fila crescente, retentativas eternas contra endpoints mortos e nenhum momento em que o sistema declara "isto precisa de intervenção humana". Sem teto, não existe sinal de falha.

### A3 — Marcar o evento como `failed` na própria outbox, sem tabela separada (descartada)

Larissa colocou a alternativa explicitamente: *"DLQ. Faz numa tabela separada ou marca como 'failed' na própria outbox?"* `[09:17] Larissa`

- **Por que foi descartada:** *"Eu fazia uma tabela webhook_dead_letter separada, com a payload, motivo da falha e timestamp. Mais limpa a leitura da outbox principal, e fica como evidence pra debug e reprocessamento."* `[09:18] Diego`
- **Trade-off que motivou o descarte:** evitaria uma tabela e uma movimentação de linha, ao custo de misturar na tabela quente (lida a cada 2 segundos pelo worker) linhas que nunca mais serão processadas. Como a outbox é o caminho crítico do polling, mantê-la enxuta vale a tabela extra.

### A4 — Backoff com jitter aleatório (alternativa plausível, não discutida na reunião)

- **Por que não foi adotada:** jitter existe para evitar thundering herd de muitos clientes retentando em sincronia. Com a progressão fixa acordada e intervalos longos (minutos a horas), a sincronização é improvável no volume atual, e a progressão determinística tem a vantagem de ser previsível para suporte e trivial de testar. Permanece como ajuste futuro se a concentração de retries virar problema observável.

## Consequências

### Positivas

- **Cobre indisponibilidade real de cliente.** Os ~15 minutos iniciais absorvem instabilidade momentânea; os saltos de 2h e 12h cobrem manutenção planejada e incidente prolongado `[09:17] Diego`.
- **Existe um momento definido em que o sistema desiste** e escala para intervenção humana, em vez de retentar para sempre `[09:15] Diego`.
- **A outbox permanece enxuta.** O caminho quente do worker não acumula linhas condenadas `[09:18] Diego`.
- **Nenhum evento é perdido silenciosamente.** A DLQ guarda payload e motivo da falha, servindo de evidência para debug e base para reprocessamento `[09:18] Diego`.
- **Recuperação é possível sem deploy nem acesso ao banco**, pelo endpoint de replay `[09:35] Diego`.
- **Operação privilegiada é auditável e restrita** a `ADMIN`, reaproveitando o `requireRole` existente `[09:36] Sofia` / `[09:36] Larissa`.

### Negativas

- **Um evento pode levar ~15 horas até ser declarado morto.** Nesse intervalo ele ocupa a outbox e reaparece em cada ciclo de avaliação do worker.
- **Backoff longo significa entrega muito atrasada em caso de falha.** Um cliente que volta logo após o salto de 12 horas só recebe o evento no fim da janela, mesmo estando disponível — a progressão não reage à recuperação do destinatário.
- **Recuperação depende de alguém perceber.** Sem alerta automático, nada avisa que eventos chegaram à DLQ: o e-mail ao cliente está fora de escopo `[09:37] Larissa` e a detecção recai inteiramente sobre observabilidade e iniciativa da operação.
- **O replay é manual e um a um**, pelo id do evento `[09:35] Diego`. Um cliente que ficou fora por dias pode gerar muitos registros, e não há operação em lote nesta fase.
- **Replay reintroduz duplicidade.** Um evento pode ter sido efetivamente entregue e mesmo assim contabilizado como falha (timeout após processamento do lado do cliente, por exemplo); reprocessar entrega de novo. Isso é coberto pela garantia at-least-once e pela dedup por `X-Event-Id` ([ADR-005](./ADR-005-entrega-at-least-once-com-event-id.md)).
- **Mais uma tabela e mais um endpoint** no escopo de implementação, manutenção e teste.

### Trade-off explícito

Trocamos **recuperação automática e rápida** por **tolerância longa com desistência explícita**. As 5 tentativas são um meio-termo deliberado entre as duas falhas simétricas que a reunião nomeou: 3 tentativas matam eventos de clientes que voltariam `[09:16] Diego`, retry infinito nunca produz sinal de problema `[09:15] Diego`. O custo aceito é que, dentro da janela de 15 horas, o evento fica em limbo — nem entregue, nem morto, nem visível — e, depois dela, a recuperação exige ação humana consciente.
