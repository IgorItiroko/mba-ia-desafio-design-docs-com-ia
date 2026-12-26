# ADR-001 — Padrão Outbox no MySQL

| Campo | Valor |
| --- | --- |
| **Status** | Aceito |
| **Data** | 2026-12-26 |
| **Decisores** | Larissa (Tech Lead), Diego (Eng. Sênior, Plataforma), Bruno (Eng. Pleno, Pedidos) |
| **Consultados** | Marcos (PM), Sofia (Eng. Segurança) |
| **Decisões relacionadas** | [ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md), [ADR-003](./ADR-003-retry-com-backoff-e-dlq.md), [ADR-007](./ADR-007-payload-snapshot-na-insercao.md) |

## Contexto

Três clientes B2B pediram formalmente notificação em tempo real de mudança de status de pedido, com "tempo real" definido por eles como qualquer coisa abaixo de 10 segundos `[09:00] Marcos` / `[09:02] Marcos`. O OMS não possui hoje nenhum mecanismo de evento, fila, broker ou chamada HTTP de saída — a notificação precisa ser construída do zero.

A pergunta de abertura da reunião foi exatamente onde o disparo acontece: síncrono dentro do service de pedidos ou através de algum tipo de fila `[09:03] Larissa`.

O ponto de partida técnico é a transação que já existe em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`). Ela roda inteira dentro de um `prisma.$transaction` e hoje já faz quatro coisas: carrega o pedido, valida a transição contra a máquina de estados (`src/modules/orders/order.status.ts`), debita ou repõe estoque e grava uma linha em `order_status_history`. Bruno resumiu o problema de acrescentar HTTP nesse bloco:

> "A transação de mudança de status hoje já é pesada — atualiza orders, insere na order_status_history, decrementa stock_quantity dos produtos do pedido. Se a gente acrescentar um HTTP call no meio disso, qualquer cliente lento vai travar mudança de status pra outros pedidos." `[09:04] Bruno`

E, logo em seguida, o problema de consistência que nem timeout resolve:

> "Sem falar que se o cliente tiver fora do ar, o que a gente faz, dá rollback na mudança de status? Não dá." `[09:04] Bruno`

Há ainda uma restrição de time: a equipe é pequena e não quer operar infraestrutura nova `[09:07] Diego`.

## Decisão

Adotamos o **padrão outbox sobre o MySQL que já atende a aplicação**.

Quando o status de um pedido muda, **dentro da mesma transação SQL** que atualiza `orders` e grava `order_status_history`, inserimos também uma linha em uma tabela de outbox contendo o evento `[09:06] Diego`. Um worker separado lê essa tabela e dispara as chamadas HTTP — o worker é objeto do [ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md).

A garantia que isso compra, nas palavras de Diego:

> "Garante que se a transação principal commitou, o evento foi registrado, e se ela deu rollback, o evento some junto. Não tem inconsistência possível." `[09:06] Diego`

Consequências diretas de modelagem acordadas na reunião:

- A tabela tem **índice no campo de status** (pendente, processando, falhou, entregue) **e em `created_at`**; o worker lê somente os pendentes, em **batch pequeno**, processa e marca como entregue `[09:08] Diego`
- Se a inserção na outbox falhar, **a transação inteira dá rollback** — não pode existir caso de status mudar e evento não sair `[09:40] Bruno` / `[09:41] Diego`
- O filtro de quais status interessam a cada cliente é aplicado **na inserção**: se nenhum webhook ativo do customer assina aquele status, a linha nem é criada `[09:34] Bruno` / `[09:34] Diego`
- Os ids seguem o padrão do resto do schema, **UUID** `[09:51] Larissa`
- O arquivamento das linhas já entregues (após ~30 dias) é reconhecido como necessário, mas **fora do escopo desta feature** `[09:08] Diego`

A tabela `order_status_history` em `prisma/schema.prisma` serve de precedente: a aplicação já grava trilha de auditoria de mudança de status dentro da transação, então a outbox não introduz um padrão estranho ao schema — acrescenta uma segunda linha ao mesmo gesto.

## Alternativas consideradas

### A1 — Disparo síncrono de HTTP dentro do `changeStatus` (descartada)

Chamar o webhook do cliente direto no service, dentro ou logo após a transição de status.

- **Por que foi descartada:** um cliente lento travaria a mudança de status de outros pedidos, porque a transação já é pesada e passaria a depender de rede externa `[09:04] Bruno`. Pior, não existe resposta razoável para "o cliente está fora do ar": dar rollback na mudança de status por causa disso não é aceitável `[09:04] Bruno`. Diego foi categórico: *"Síncrono está fora de questão"* `[09:06] Diego`.
- **Trade-off que motivou o descarte:** ganharia latência mínima (entrega imediata, sem espera de polling) ao custo de acoplar a disponibilidade do nosso fluxo de pedidos à disponibilidade de terceiros. Latência não era o gargalo — o requisito é 10 segundos, folgado — então o custo não se paga.

### A2 — Redis Streams ou outro broker/fila dedicada (descartada)

Publicar o evento em Redis Streams (ou equivalente) e consumir de lá.

- **Por que foi descartada:** exigiria subir infraestrutura nova para um time pequeno `[09:07] Larissa` / `[09:07] Diego`. *"Subir Redis Cluster pra isso é overengineering. Outbox no MySQL existente resolve."* `[09:07] Diego`
- **Trade-off que motivou o descarte:** um broker entregaria consumo reativo (sem polling), melhor vazão e escala horizontal natural, ao custo de um componente novo para provisionar, monitorar e manter em pé — e de um problema de consistência que o outbox resolve de graça: publicar no broker e commitar no banco são duas operações que podem divergir (dual write).

### A3 — Trigger de banco notificando o worker (descartada)

Usar trigger no MySQL para avisar o processo de entrega assim que a linha é inserida.

- **Por que foi descartada:** MySQL não tem listener nativo equivalente ao `NOTIFY/LISTEN` do Postgres; a trigger existe, mas só executa SQL e não notifica processo externo. Para avisar o worker seria preciso improvisar algo como escrever em arquivo ou bater em um endpoint, o que *"fica esquisito"* `[09:09] Diego`.
- **Trade-off que motivou o descarte:** reatividade imediata em troca de um mecanismo frágil e fora do idioma do banco. Como polling de 2 segundos já atende o requisito de 10 segundos com folga, a complexidade não se justifica.

## Consequências

### Positivas

- **Atomicidade real entre mudança de status e registro do evento.** Commitou, o evento existe; deu rollback, o evento não existe. Não há janela de dual write `[09:06] Diego`.
- **Zero infraestrutura nova.** A feature cabe no MySQL que já está em produção, o que mantém o custo operacional do time pequeno estável `[09:07] Diego`.
- **Fluxo de pedidos permanece isolado de terceiros.** Nenhuma chamada de rede externa entra na transação; cliente fora do ar não afeta a operação de pedidos.
- **Trilha auditável e reprocessável.** A outbox é uma tabela consultável, consistente com o precedente de `order_status_history`: dá para inspecionar, contar pendentes e reprocessar.
- **Economia de escrita por filtro na origem.** Status que nenhum cliente assina não gera linha `[09:34] Bruno`.

### Negativas

- **A entrega deixa de ser imediata e passa a depender de um worker**, introduzindo latência de fila e mais um processo para operar — detalhado no [ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md).
- **A tabela cresce indefinidamente dentro deste escopo.** O arquivamento das linhas entregues foi explicitamente adiado `[09:08] Diego`, então a mitigação disponível no curto prazo são os índices em status e `created_at` mais a leitura em batch pequeno.
- **Carga adicional de escrita na transação mais crítica do sistema.** Toda mudança de status passa a fazer uma consulta de configuração de webhook e, quando aplicável, mais um `INSERT` dentro de uma transação que já era pesada.
- **Novo motivo de falha para a mudança de status.** Como a inserção é obrigatória dentro da transação, um erro ao gravar o evento derruba a transição de status inteira. Isso é intencional `[09:41] Diego`, mas significa que um defeito no módulo de webhooks tem potencial de bloquear o fluxo de pedidos.
- **Polling constante no banco**, mesmo quando não há eventos pendentes.

### Trade-off explícito

Trocamos **latência mínima e simplicidade do caminho de entrega** por **consistência garantida e custo de infraestrutura zero**. A decisão só é defensável porque o requisito de latência é frouxo (10 segundos `[09:02] Marcos`) e o requisito de consistência é rígido (*"Não pode ter caso de status mudar e evento não sair"* `[09:40] Bruno`). Se o requisito fosse sub-segundo, ou se o volume de eventos crescesse a ponto de a tabela virar gargalo, esta decisão precisaria ser revisitada em favor de A2.
