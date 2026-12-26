# PRD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Versão** | v1 |
| **Data** | 2026-12-26 |
| **Responsável** | Larissa (Tech Lead) — abriu o doc de design da feature `[09:50] Larissa` |
| **Contribuintes** | Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Eng. Segurança) |
| **Status** | Proposto — pendente de revisão técnica com Bruno e Diego `[09:50] Larissa` |
| **Fonte** | Reunião técnica de ~55 min (`TRANSCRICAO.md`) + código do OMS (`src/`, `prisma/`) |

> **Rastreabilidade:** todo item deste documento tem origem em um timestamp da transcrição ou no código existente. Itens derivados (consolidação de duas ou mais falas) estão marcados com _(derivado)_. O mapa completo fica em [`docs/TRACKER.md`](./TRACKER.md).
>
> **Altitude:** este é um documento de produto. Ele cita caminhos de código apenas onde o arquivo é a própria fronteira da feature — o ponto de integração e a superfície que os clientes consomem hoje. Nomes de arquivo, contratos de endpoint, códigos de erro e detalhe de implementação ficam em [`docs/FDD.md`](./FDD.md).

---

## 1. Resumo e contexto da feature

O OMS entrega hoje um ciclo de vida de pedido completo — máquina de estados de pedido, controle transacional de estoque e auditoria de cada mudança em `order_status_history` — mas **não possui nenhum mecanismo de notificação externa**: não há eventos, filas, broker ou chamada HTTP de saída em nenhum ponto da aplicação.

Esta feature preenche esse vácuo com um **sistema de webhooks outbound**: sempre que o status de um pedido muda, a plataforma notifica, via HTTP POST assinado, os endpoints que o cliente B2B cadastrou. A direção é exclusivamente de saída — os clientes querem *receber* notificações, não enviar `[09:02] Marcos` / `[09:03] Sofia`.

A arquitetura acordada é o **padrão outbox sobre o MySQL já existente**: a mudança de status grava o evento na mesma transação SQL que atualiza o pedido, e um **worker em processo separado** faz polling da tabela e dispara as entregas `[09:06] Diego` / `[09:11] Diego`. Nenhuma infraestrutura nova é introduzida `[09:07] Diego`.

### Onde a feature será implantada

- Novo módulo `src/modules/webhooks/`, seguindo o mesmo shape dos demais módulos (controller, service, repository, routes, schemas) `[09:27] Bruno`
- Nova entry-point `src/worker.ts` + script `npm run worker`, espelhando o que hoje existe em `src/server.ts` `[09:11] Larissa`
- Novas tabelas no MySQL atual: outbox, configuração de webhook, histórico de entregas e dead letter `[09:06] Diego` / `[09:18] Diego`
- Ponto de integração crítico: `OrderService.changeStatus` em `src/modules/orders/order.service.ts` `[09:40] Bruno`

---

## 2. Problema e motivação

**Problema priorizado:** três clientes B2B — **Atlas Comercial, MaxDistribuição e Nova Cargo** — fizeram pedido formal para serem notificados em tempo real quando o status dos pedidos deles muda `[09:00] Marcos`.

- **Não existe push.** Hoje os clientes ficam batendo em `GET /orders` de tempos em tempos (`src/modules/orders/order.routes.ts`) para descobrir se algo mudou. Isso deixa a integração **lenta e cara para eles** `[09:00] Marcos`.
- **Latência percebida é ruim.** Para os clientes, "tempo real" é qualquer coisa **abaixo de 10 segundos**; o problema não é precisão de milissegundos, é a integração ficar "pendurada" exigindo atualização manual `[09:02] Marcos`.
- **Risco comercial concreto.** A Atlas sinalizou que pode **migrar para o concorrente** se a entrega não sair até o fim do trimestre `[09:00] Marcos`, com prazo pedido para **fim de novembro** `[09:45] Marcos`.
- **Clientes não têm como auditar.** Sem histórico de entregas, nem cliente nem suporte conseguem responder "esse evento chegou?" — necessidade levantada explicitamente pelo PM `[09:34] Marcos`.

**Por que agora:** o pedido é formal, de três contas B2B, com ameaça de churn em uma delas e prazo de trimestre `[09:00] Marcos`.

---

## 3. Público-alvo e cenários de uso

### Público-alvo

| Público | Necessidade |
| --- | --- |
| **Clientes B2B integradores** (Atlas Comercial, MaxDistribuição, Nova Cargo) | Receber mudança de status por push, em vez de fazer polling em `GET /orders` `[09:00] Marcos` |
| **Usuários da plataforma que representam o cliente** | Cadastrar e manter os endpoints de webhook pela nossa API, autenticados com JWT do nosso sistema `[09:32] Marcos` |
| **Operação / Admin** | Investigar falhas e reprocessar eventos mortos via endpoint administrativo `[09:18] Diego` |
| **Time de Pedidos** | Publicar o evento sem acoplar o `changeStatus` a chamadas HTTP externas `[09:04] Bruno` |
| **Time de Plataforma** | Operar o worker como processo separado, sem subir infraestrutura nova `[09:07] Diego` / `[09:11] Diego` |

### Cenários de uso chave

1. **Cadastro inicial** — o cliente chama o endpoint de criação informando a URL `https` e a lista de status que quer ouvir; a plataforma **gera a secret e a devolve na resposta de criação** `[09:31] Marcos`.
2. **Notificação no caminho feliz** — o pedido muda de `PENDING` para `PAID`; o evento entra na outbox dentro da transação e o worker entrega com ~2s de latência de fila `[09:40] Bruno` / `[09:09] Diego`.
3. **Assinatura seletiva de eventos** — o cliente declara "só quero saber quando vira `SHIPPED` e `DELIVERED`"; eventos de status fora da lista nem chegam a ser inseridos na outbox `[09:33] Marcos` / `[09:34] Bruno`.
4. **Cliente temporariamente fora do ar** — manutenção planejada de duas horas, cenário real já vivido com um cliente `[09:16] Diego`; o retry com backoff cobre a janela e a entrega acontece depois, sem intervenção.
5. **Cliente sumiu de vez** — esgotadas as 5 tentativas, o evento vai para a dead letter com payload e motivo da falha; o Admin reprocessa manualmente quando o cliente volta `[09:18] Diego`.
6. **Secret vazada** — o cliente vazou a secret em log de aplicação dele, o que também já aconteceu `[09:22] Diego`; ele pede rotação pela API e tem 24h de grace period para migrar os sistemas `[09:21] Sofia`.
7. **Auditoria de entregas** — o cliente consulta os últimos webhooks enviados para ele, com sucesso/falha, payload, resposta e tempo de resposta `[09:34] Marcos`.

---

## 4. Objetivos e métricas de sucesso

| # | Objetivo | Métrica | Meta |
| --- | --- | --- | --- |
| OBJ-01 | Entregar notificação dentro do que o cliente chama de "tempo real" | Latência entre o commit da mudança de status e a entrega HTTP aceita | **< 10 segundos** `[09:02] Marcos` |
| OBJ-02 | Manter a latência de fila previsível | Intervalo de polling do worker | **2 segundos**, com latência mínima de 2s aceita no pior caso `[09:09] Diego` / `[09:10] Larissa` |
| OBJ-03 | Nunca perder um evento de mudança de status | Casos de status alterado sem linha correspondente na outbox | **0** — falha na inserção causa rollback da transação inteira `[09:40] Bruno` / `[09:41] Diego` |
| OBJ-04 | Eliminar o polling dos clientes B2B sobre `GET /orders` | Clientes-alvo com endpoint de webhook ativo | **3 de 3** (Atlas, MaxDistribuição, Nova Cargo) `[09:00] Marcos` |
| OBJ-05 | Tolerar indisponibilidade prolongada do cliente sem perder evento | Janela coberta pela política de retry antes da DLQ | **~15 horas** entre a primeira falha e a última tentativa `[09:17] Diego` |
| OBJ-06 | Entregar dentro do prazo comercial acordado | Prazo de entrega | **Fim de novembro**, estimado em **3 sprints** incluindo a revisão de segurança `[09:45] Marcos` / `[09:46] Larissa` |
| OBJ-07 | Não introduzir infraestrutura nova | Novos componentes de infra provisionados | **0** — outbox no MySQL existente `[09:07] Diego` |

---

## 5. Escopo

### 5.1 Incluso

- Tabela de **outbox no MySQL**, escrita na mesma transação da mudança de status `[09:06] Diego`
- **Worker em processo separado**, com polling a cada 2 segundos, lendo os pendentes mais antigos em batch pequeno `[09:09] Diego` / `[09:11] Diego`
- **Retry com backoff exponencial** 1m / 5m / 30m / 2h / 12h, 5 tentativas no total `[09:17] Diego` / `[09:17] Larissa`
- **Dead letter em tabela separada**, com payload, motivo da falha e timestamp `[09:18] Diego`
- **Endpoint admin de replay** da dead letter, exigindo role `ADMIN` e registrando quem executou `[09:18] Diego` / `[09:36] Sofia`
- **CRUD de configuração de webhook** (criar, listar por customer, editar, remover) `[09:31] Marcos` / `[09:33] Bruno`
- **Filtro de status por endpoint**, aplicado no momento da inserção na outbox `[09:33] Marcos` / `[09:34] Bruno`
- **Assinatura HMAC-SHA256** sobre o corpo do request, com secret única por endpoint `[09:20] Sofia` / `[09:21] Sofia`
- **Rotação de secret** com grace period de 24h `[09:21] Sofia`
- **Histórico de entregas** consultável pelo cliente `[09:34] Marcos`
- **Payload snapshot** renderizado no momento da inserção na outbox `[09:52] Larissa` / `[09:52] Diego`
- **Headers de entrega**: `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json` `[09:44] Diego` / `[09:44] Sofia`

### 5.2 Fora de escopo

Itens **explicitamente descartados ou adiados durante a reunião** — não devem aparecer como requisito:

| Item | Decisão | Origem |
| --- | --- | --- |
| **Alerta por e-mail ao cliente quando o webhook falha** (ex.: 3 falhas seguidas) | **Adiado.** "Email tá fora de escopo dessa fase. Talvez próxima fase, depois que a gente medir o impacto." | `[09:37] Marcos` (pedido) / `[09:37] Larissa` (recusa) |
| **Dashboard / painel visual para o cliente** | **Descartado nesta fase.** "Não, agora não. Só endpoints. Painel é projeto separado do time de frontend." | `[09:39] Marcos` / `[09:40] Larissa` |
| **Rate limiting de saída** (evitar bombardear o cliente com 50 chamadas em um minuto) | **Adiado como ponto em aberto.** "A gente observa e implementa se virar problema." | `[09:38] Diego` / `[09:39] Larissa` |
| **Arquivamento das linhas já entregues da outbox** (após ~30 dias) | **Explicitamente fora do escopo desta feature.** | `[09:08] Diego` |
| **Webhooks inbound** (cliente enviando eventos para nós) | **Descartado na abertura.** "Só saindo da gente pra eles." | `[09:02] Marcos` / `[09:03] Sofia` |
| **Redis Streams ou qualquer broker / infra nova** | **Descartado.** "Subir Redis Cluster pra isso é overengineering." | `[09:07] Larissa` / `[09:07] Diego` |
| **Trigger de banco para notificação reativa** | **Descartado.** MySQL não tem `NOTIFY/LISTEN`; trigger não notifica processo externo. | `[09:09] Bruno` / `[09:09] Diego` |
| **Entrega exactly-once** | **Descartado.** Exigiria coordenação dos dois lados; adotado at-least-once com dedup pelo cliente. | `[09:25] Diego` |
| **Múltiplos workers em paralelo / ordering global** | **Adiado.** "Problema do futuro, não agora" — particionar por `order_id` ou usar lock pessimista fica para quando houver necessidade de escala. | `[09:12] Diego` / `[09:13] Diego` |
| **Envio dos `items` do pedido no payload** | **Descartado** para manter o payload enxuto; o cliente busca detalhe em `GET /orders/:id`. | `[09:43] Diego` / `[09:44] Bruno` |
| **Restrição por role no CRUD de configuração** (além da autenticação) | **Adiado.** "Por enquanto sim [qualquer role autenticada]. Mais pra frente a gente pode endurecer." | `[09:36] Marcos` / `[09:37] Sofia` |

---

## 6. Requisitos funcionais

### RF-001 — Cadastro de endpoint de webhook
Criar um endpoint de webhook para um customer, informando URL de destino e a lista de status que deseja receber.

- **Fluxo principal:** usuário autenticado chama o endpoint de criação → informa `url`, lista de status e o `customer_id` → a plataforma **gera a secret**, persiste a configuração e **devolve a secret na resposta de criação** `[09:31] Marcos`.
- **Regras:** a configuração armazena `url`, `secret`, `customer_id` e estado ativo `[09:21] Bruno`. O `customer_id` **não vem do JWT** — o JWT atual é do usuário operador, não do cliente — e por isso é passado no body ou no path `[09:32] Bruno` / `[09:32] Larissa`.
- **Exceções:** URL com esquema `http` é recusada com erro de validação; TLS é obrigatório `[09:23] Sofia`.
- **Prioridade:** alta

### RF-002 — Listagem de webhooks do customer
Listar os endpoints de webhook cadastrados para um customer `[09:33] Bruno`. **Prioridade:** alta

### RF-003 — Edição de webhook
Alterar a configuração de um endpoint existente — incluindo URL, lista de status e estado ativo — via `PATCH` `[09:33] Bruno` / `[09:21] Bruno`. **Prioridade:** alta

### RF-004 — Remoção de webhook
Remover um endpoint de webhook via `DELETE` `[09:33] Bruno`. **Prioridade:** média

### RF-005 — Filtro de eventos por endpoint
Cada endpoint declara quais status quer ouvir (ex.: "só quero saber quando vira `SHIPPED` e `DELIVERED`") `[09:33] Marcos`.

- **Regra:** o filtro é aplicado **na inserção na outbox**, não no envio. Se nenhum webhook do customer quer aquele status, a linha nem é inserida — economiza linha na tabela `[09:34] Bruno` / `[09:34] Diego`.
- **Prioridade:** alta

### RF-006 — Rotação de secret com grace period
O cliente consegue pedir uma nova secret pela API `[09:21] Sofia`.

- **Regra:** ao rotacionar, **a secret antiga permanece válida por 24 horas em paralelo**, para o cliente migrar os sistemas dele; depois disso, a antiga morre `[09:21] Sofia` / `[09:22] Sofia`.
- **Prioridade:** alta

### RF-007 — Publicação do evento na mudança de status
Toda mudança de status de pedido que interesse a algum webhook ativo gera um evento na outbox.

- **Fluxo:** dentro da mesma transação de `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) que hoje atualiza `orders`, insere em `order_status_history` e ajusta `stockQuantity`, passa a inserir também a linha na outbox `[09:40] Bruno`.
- **Regras:** se a inserção na outbox falhar, a transação inteira dá rollback — **não pode existir caso de status mudar e evento não sair** `[09:40] Bruno` / `[09:41] Diego`. O payload é gravado **renderizado (snapshot) no momento da inserção**, para que o evento reflita o estado de quando o status mudou, mesmo que o pedido mude depois `[09:52] Larissa` / `[09:52] Diego`.
- **Prioridade:** alta — é a alteração crítica da feature `[09:40] Bruno`

### RF-008 — Entrega HTTP assinada pelo worker
O worker lê os eventos pendentes mais antigos em batch, dispara o `POST` para a URL do cliente e marca o resultado `[09:09] Diego`.

- **Payload (JSON):** `event_id`, `event_type` (ex.: `order.status_changed`), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos da order como `total_cents`. **Sem `items`** `[09:43] Diego`.
- **Headers:** `X-Event-Id` (UUID do evento), `X-Signature` (HMAC), `X-Timestamp` (timestamp do envio, para o cliente detectar replay attack se quiser), `X-Webhook-Id` (id do cadastro que originou aquele envio) e `Content-Type: application/json` `[09:44] Diego` / `[09:44] Sofia`.
- **Prioridade:** alta

### RF-009 — Retry com backoff e encaminhamento para DLQ
Entrega que falha é retentada com backoff exponencial **1m / 5m / 30m / 2h / 12h**, totalizando **5 tentativas**; esgotadas, o evento é movido para a tabela de dead letter com payload, motivo da falha e timestamp `[09:17] Diego` / `[09:17] Larissa` / `[09:18] Diego`.

- **Regra:** resposta que ultrapassa o timeout de 10s é tratada como falha e marcada para retry `[09:42] Diego`.
- **Prioridade:** alta

### RF-010 — Replay manual da dead letter (admin)
Endpoint administrativo que recoloca um evento da dead letter na outbox como pendente `[09:18] Diego` / `[09:35] Diego`.

- **Regras:** exige **role `ADMIN`** do JWT — "mexer em fila de entrega de notificação não é coisa de operador" — reaproveitando o `requireRole` existente `[09:36] Sofia` / `[09:36] Larissa`. O endpoint **registra quem fez o replay, para auditoria** `[09:36] Sofia`.
- **Prioridade:** média

### RF-011 — Histórico de entregas
O cliente consulta as últimas entregas de um endpoint — "esses são os últimos 100 webhooks que vocês mandaram pra mim" — com **sucesso/falha, payload, response e tempo de resposta** `[09:34] Marcos`. **Prioridade:** média

---

## 7. Requisitos não funcionais

### Latência e performance
- Entrega dentro de **10 segundos** da mudança de status, limiar de "tempo real" definido pelo cliente `[09:02] Marcos`
- Polling do worker a cada **2 segundos**; latência mínima de 2s no pior caso é aceita formalmente `[09:09] Diego` / `[09:10] Larissa`
- **Timeout de 10 segundos** na chamada HTTP de saída; acima disso é falha `[09:42] Diego`
- A tabela de outbox tem **índice no campo de status** (pendente, processando, falhou, entregue) **e em `created_at`**; o worker lê apenas os pendentes, em **batch pequeno** `[09:08] Diego`

### Segurança
- **HMAC-SHA256** sobre o corpo do request, assinatura enviada em header; é o padrão de mercado e todo cliente sério tem biblioteca para isso `[09:20] Sofia`
- **Secret única por endpoint**, nunca uma secret global da plataforma — "se vaza uma, vaza tudo" `[09:21] Sofia`
- Secret **rotacionável** com grace period de 24h `[09:21] Sofia`
- **TLS obrigatório**: URL de webhook tem de ser `https`; `http` é recusado na validação de schema Zod `[09:23] Sofia`
- **Limite de payload de 64KB**; acima disso o evento **não é enviado e retorna erro** — não trunca `[09:23] Sofia` / `[09:24] Diego` / `[09:24] Larissa`
- Replay de DLQ restrito a `ADMIN`, com log de auditoria do executor `[09:36] Sofia`
- **Revisão de segurança obrigatória antes do deploy**, com pelo menos **2 dias úteis** reservados para Sofia revisar HMAC e geração de secret `[09:46] Sofia`

### Confiabilidade e consistência
- **Atomicidade:** a gravação do evento acontece na mesma transação SQL da mudança de status; se a transação principal commitou, o evento foi registrado; se deu rollback, o evento some junto `[09:06] Diego`
- **Garantia at-least-once:** o cliente pode receber o mesmo evento duas vezes e precisa estar preparado `[09:24] Diego`
- **Idempotência no lado do cliente:** dedup por `X-Event-Id`, UUID gerado quando o evento entra na outbox — mesmo padrão de Stripe e GitHub `[09:25] Diego`
- **Ordering:** garantido apenas **por `order_id`**, de forma implícita por `created_at` da outbox e **enquanto houver um único worker**. Não há garantia de ordering global — registrado como **limitação conhecida** `[09:12] Diego` / `[09:13] Larissa`. Os clientes nunca pediram ordering global `[09:14] Marcos`

### Arquitetura e operação
- O worker roda como **processo separado**, não dentro da instância da API: se a API reinicia, não pode levar o worker junto `[09:11] Diego`
- Mesmo banco e mesma `DATABASE_URL`, mas **`PrismaClient` próprio**, porque o client é por processo `[09:30] Bruno` / `[09:11] Diego`
- **Nenhuma infraestrutura nova** — outbox sobre o MySQL que já roda em produção, porque o time é pequeno `[09:07] Diego`

### Padrões do projeto (reuso máximo `[09:30] Larissa`)
- O webhook entra como **mais um módulo igual aos outros**, com controller, service, repository, routes e schemas; a lógica de processamento mora dentro do próprio módulo e a entry-point do worker apenas a invoca `[09:27] Bruno` / `[09:28] Bruno`
- Erros estendendo `AppError`, com **prefixo `WEBHOOK_`** em todos os códigos do módulo — ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED` `[09:28] Bruno` / `[09:29] Larissa`
- **Nada novo de logging:** o Pino já está no projeto inteiro `[09:29] Bruno`
- O **error middleware centralizado** já trata `AppError`, Zod e Prisma — vai pegar os erros de webhook **sem precisar mudar nada** `[09:29] Bruno`
- Validação de entrada com **schemas Zod**, padrão já usado nos `*.schemas.ts` `[09:30] Larissa`
- **IDs em UUID**, seguindo o padrão do resto do projeto — "tudo é uuid" `[09:51] Larissa`

---

## 8. Decisões e trade-offs principais

Cada decisão abaixo é registrada em um ADR próprio em [`docs/adrs/`](./adrs/); aqui ficam apenas a escolha e o trade-off que ela carrega.

| Decisão | Justificativa | Trade-off aceito |
| --- | --- | --- |
| **Padrão outbox no MySQL existente**, em vez de disparo síncrono no service de orders | A transação de mudança de status já é pesada (atualiza `orders`, insere em `order_status_history`, decrementa `stockQuantity`); um HTTP call no meio faria um cliente lento travar a mudança de status de outros pedidos, e não há como dar rollback na mudança de status porque o cliente caiu `[09:04] Bruno` / `[09:06] Diego` | A entrega deixa de ser imediata e passa a depender de um worker; a tabela cresce e exige índices mais arquivamento futuro `[09:08] Diego` |
| **Worker em polling de 2 segundos** | MySQL não tem listener nativo tipo `NOTIFY/LISTEN` do Postgres; trigger de banco não notifica processo externo e improvisar isso "fica esquisito". 2s atende o requisito de menos de 10s tranquilamente `[09:09] Diego` | Latência mínima de 2 segundos, aceita formalmente `[09:10] Larissa`; polling constante no banco |
| **Worker em processo separado** | Se a API reinicia, não pode perder o worker `[09:11] Diego` | Mais um processo para operar, com `PrismaClient` próprio `[09:30] Bruno` |
| **5 tentativas com backoff 1m/5m/30m/2h/12h** | 3 tentativas é pouco — morreria em 30 minutos, e já houve cliente com indisponibilidade de duas horas em manutenção planejada; retry indefinido deixaria o evento pendurado para sempre se o cliente sumisse `[09:16] Diego` / `[09:15] Diego` | Um evento pode levar ~15h até ser dado como perdido `[09:17] Diego`; se o cliente cai por mais que isso, "ele já tá com problema sério dele" `[09:17] Marcos` |
| **DLQ em tabela separada**, não um status `failed` na própria outbox | Mantém a leitura da outbox principal limpa e serve de evidência para debug e reprocessamento `[09:18] Diego` | Mais uma tabela e um endpoint administrativo para manter `[09:18] Diego` |
| **HMAC-SHA256 com secret por endpoint** | O cliente precisa validar que a requisição veio da gente e que ninguém adulterou o payload; secret global significaria que vazar uma é vazar todas `[09:19] Sofia` / `[09:21] Sofia` | Gestão de ciclo de vida de secret: geração, rotação e grace period de 24h `[09:21] Sofia` |
| **At-least-once com `X-Event-Id`**, em vez de exactly-once | Padrão de mercado — Stripe e GitHub fazem assim; exactly-once exigiria coordenação dos dois lados e muito mais complexidade `[09:25] Diego` | Joga a responsabilidade de dedup para o cliente `[09:25] Sofia`; mitigado com documentação destacada no portal do desenvolvedor `[09:26] Marcos` |
| **Payload snapshot na inserção**, em vez de renderizar na hora do envio | O evento reflete o estado de quando o status mudou; renderizar depois criaria "caso esquisito" se o pedido mudar no meio `[09:52] Larissa` | A linha da outbox carrega o payload inteiro, ocupando mais espaço _(derivado de `[09:52] Larissa` + `[09:08] Diego`)_ |
| **Filtro de status na inserção**, não no envio | Se nenhum webhook do customer quer aquele status, nem insere — economiza linha na tabela `[09:34] Bruno` | A configuração de webhook precisa ser consultada dentro da transação de mudança de status _(derivado de `[09:34] Bruno` + `[09:40] Bruno`)_ |
| **Reuso máximo dos padrões existentes** | `AppError`, Pino, error middleware, padrão de módulos, schemas Zod e códigos de erro já existem e funcionam; webhook entra como módulo igual aos outros `[09:30] Larissa` | Fica preso às convenções atuais do projeto, como ESM com import `.js` e injeção de dependência manual no bootstrap da aplicação |

---

## 9. Dependências

### Dependências técnicas
- **Nova entry-point e script de execução** — `src/worker.ts` mais `npm run worker`, espelhando `src/server.ts` `[09:11] Larissa`
- **Alteração em `OrderService.changeStatus`** (`src/modules/orders/order.service.ts`) — a publicação do evento precisa receber o `tx` da transação corrente, o que acopla o módulo de pedidos ao de webhooks. A forma acordada é uma função que recebe o `tx`, em vez de injetar o repository inteiro no `OrderService` — a assinatura exata fica no FDD `[09:41] Bruno` / `[09:41] Diego`
- **Novas tabelas no schema do banco**, com a migration correspondente, para outbox, configuração, entregas e dead letter `[09:06] Diego` / `[09:18] Diego`
- **`PrismaClient` separado para o worker**, apontando para a mesma `DATABASE_URL` `[09:30] Bruno`
- **MySQL existente** como única infraestrutura — nenhum broker, cache ou fila adicional `[09:07] Diego`

### Dependências organizacionais
- **Revisão de segurança da Sofia antes do deploy** — mínimo de 2 dias úteis, com foco em HMAC e geração de secret; é bloqueante para subir `[09:46] Sofia` / `[09:47] Larissa`
- **Sessão de revisão do design doc** com Bruno e Diego antes de começar a codar `[09:50] Larissa`
- **Documentação no portal do desenvolvedor**, pelo PM, cobrindo como integrar via API e destacando a semântica at-least-once `[09:26] Marcos` / `[09:40] Marcos`
- **Confirmação de prazo com a Atlas**, feita pelo PM `[09:47] Marcos`

### Dependências externas (lado do cliente)
- O cliente precisa **verificar a assinatura HMAC-SHA256** com a secret dele `[09:20] Sofia`
- O cliente precisa **deduplicar por `event_id`**, já que a garantia é at-least-once `[09:25] Diego`
- O cliente precisa expor um **endpoint `https`** `[09:23] Sofia`

---

## 10. Riscos e mitigação

### R-01 — Cliente indisponível além da janela de retry, evento morre na DLQ
- **Probabilidade:** média — já houve cliente com indisponibilidade de duas horas em manutenção planejada `[09:16] Diego`
- **Impacto:** alto — o cliente perde a notificação de uma mudança de status
- **Mitigação:** backoff de 1m/5m/30m/2h/12h cobre ~15h de indisponibilidade `[09:17] Diego`; evento esgotado vai para dead letter persistida com payload e motivo da falha, não é descartado `[09:18] Diego`
- **Plano de contingência:** replay manual via endpoint admin, recolocando o evento na outbox como pendente `[09:18] Diego`

### R-02 — Entrega duplicada por conta do at-least-once
- **Probabilidade:** alta — é consequência assumida do modelo `[09:24] Diego`
- **Impacto:** médio — o cliente pode processar o mesmo evento duas vezes
- **Mitigação:** `X-Event-Id` com UUID único por evento, gerado na inserção na outbox, para dedup do lado do cliente `[09:25] Diego`
- **Plano de contingência:** documentação destacada no portal do desenvolvedor, deixando a obrigação de dedup explícita para o cliente `[09:26] Marcos`

### R-03 — Vazamento da secret de um cliente
- **Probabilidade:** média — "a gente já teve cliente que vazou secret em log de aplicação dele uma vez" `[09:22] Diego`
- **Impacto:** alto — um terceiro conseguiria forjar eventos aceitos por aquele cliente
- **Mitigação:** secret única por endpoint, limitando o raio de explosão `[09:21] Sofia`; rotação pela API com grace period de 24h `[09:21] Sofia`; revisão de segurança da geração de secret antes do deploy `[09:46] Sofia`
- **Plano de contingência:** rotação imediata da secret do endpoint afetado, com a antiga expirando em 24h `[09:21] Sofia`

### R-04 — Acúmulo de eventos na outbox degradando o worker
- **Probabilidade:** média — levantado explicitamente por Bruno `[09:07] Bruno`
- **Impacto:** médio — a latência de entrega sobe e pode furar o alvo de 10s
- **Mitigação:** índices no campo de status e em `created_at`; worker lê só os pendentes em batch pequeno `[09:08] Diego`
- **Plano de contingência:** arquivamento das linhas entregues depois de ~30 dias — reconhecido, mas **fora do escopo desta feature** `[09:08] Diego`

### R-05 — Perda da garantia de ordering ao escalar workers
- **Probabilidade:** baixa no escopo atual — a decisão é single-worker `[09:12] Diego`
- **Impacto:** médio — o cliente poderia receber `SHIPPED` antes de `PROCESSING` em mudanças rápidas em sequência
- **Mitigação:** manter um único worker; ordering implícita por `created_at` da outbox, garantida por `order_id`; limitação documentada explicitamente `[09:13] Larissa`
- **Plano de contingência:** se houver necessidade de escala, particionar por `order_id` ou usar lock pessimista — "problema do futuro, não agora" `[09:13] Diego`

### R-06 — Churn da Atlas Comercial por atraso na entrega
- **Probabilidade:** média — a Atlas sinalizou migração para o concorrente se não houver entrega até o fim do trimestre `[09:00] Marcos`
- **Impacto:** alto, comercial — perda de uma das três contas B2B que pediram a feature
- **Mitigação:** escopo fechado em 3 sprints, com a revisão de segurança já contada no fim `[09:46] Larissa`; itens não essenciais (e-mail, dashboard, rate limiting) empurrados para fases seguintes `[09:37] Larissa` / `[09:40] Larissa` / `[09:39] Larissa`
- **Plano de contingência:** o PM confirma o prazo com o cliente e mantém a comunicação durante a execução `[09:47] Marcos`

### R-07 — Chamada HTTP travando a mudança de status
- **Probabilidade:** baixa, dado o desenho escolhido — seria a consequência direta do disparo síncrono, descartado na reunião `[09:04] Bruno`
- **Impacto:** alto — cliente lento bloquearia a mudança de status de outros pedidos
- **Mitigação:** nenhuma chamada HTTP dentro da transação; a transação só grava a linha na outbox `[09:06] Diego`; timeout de 10s isolado no worker `[09:42] Diego`
- **Plano de contingência:** o worker é processo separado, então sua degradação não afeta a API `[09:11] Diego`

---

## 11. Critérios de aceitação

Checklist objetivo do que define a feature como pronta.

- [ ] Uma mudança de status de pedido grava a linha da outbox **dentro da mesma transação** que atualiza `orders` e `order_status_history`; falha na inserção causa **rollback da mudança de status** `[09:40] Bruno`
- [ ] Se nenhum webhook ativo do customer assina aquele status, **nenhuma linha é inserida** na outbox `[09:34] Bruno`
- [ ] O payload gravado é um **snapshot renderizado no momento da inserção** e não muda se o pedido for alterado depois `[09:52] Larissa`
- [ ] O worker roda como **processo separado**, iniciável por script próprio, e faz polling a cada **2 segundos** `[09:11] Diego` / `[09:09] Diego`
- [ ] A entrega chega ao cliente em **menos de 10 segundos** após a mudança de status, no caminho feliz `[09:02] Marcos`
- [ ] Todo request de saída leva `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json` `[09:44] Diego` / `[09:44] Sofia`
- [ ] A assinatura é **HMAC-SHA256 sobre o corpo do request**, usando a secret **daquele endpoint** `[09:20] Sofia` / `[09:21] Sofia`
- [ ] O payload contém `event_id`, `event_type`, `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e `total_cents`, e **não contém `items`** `[09:43] Diego`
- [ ] Chamada que não responde em **10 segundos** é tratada como falha e marcada para retry `[09:42] Diego`
- [ ] Falhas são retentadas em **1m, 5m, 30m, 2h e 12h**, totalizando **5 tentativas** `[09:17] Diego`
- [ ] Esgotadas as tentativas, o evento é gravado na **tabela de dead letter** com payload, motivo da falha e timestamp `[09:18] Diego`
- [ ] O endpoint de replay de dead letter **exige role `ADMIN`** e **registra quem executou** `[09:36] Sofia`
- [ ] Um evento reprocessado volta para a outbox **como pendente** `[09:18] Diego`
- [ ] É possível criar, listar por customer, editar e remover endpoints de webhook `[09:31] Marcos` / `[09:33] Bruno`
- [ ] A secret é **gerada pela plataforma** e devolvida na **resposta de criação** `[09:31] Marcos`
- [ ] Cadastrar URL `http` é **recusado com erro de validação** `[09:23] Sofia`
- [ ] Rotacionar a secret mantém a **antiga válida por 24h** e a invalida depois `[09:21] Sofia`
- [ ] Payload acima de **64KB não é enviado** e produz erro, sem truncamento `[09:24] Larissa`
- [ ] O histórico de entregas devolve **sucesso/falha, payload, response e tempo de resposta** das últimas entregas do endpoint `[09:34] Marcos`
- [ ] Todos os códigos de erro do módulo usam **prefixo `WEBHOOK_`** e as classes estendem `AppError`, sendo tratadas pelo error middleware existente **sem alteração nele** `[09:29] Larissa` / `[09:29] Bruno`
- [ ] Nenhuma dependência de infraestrutura nova foi adicionada `[09:07] Diego`
- [ ] A revisão de segurança da Sofia (mínimo 2 dias úteis) aconteceu **antes do deploy** `[09:46] Sofia`

---

## 12. Estratégia de testes e validação

### Tipos de teste obrigatórios

- **Testes unitários**
  - Progressão de backoff (1m/5m/30m/2h/12h) e corte na 5ª tentativa `[09:17] Diego`
  - Geração e verificação da assinatura HMAC-SHA256 sobre o corpo do request `[09:20] Sofia`
  - Janela de grace period de 24h na rotação de secret: antiga e nova válidas em paralelo, antiga inválida depois `[09:21] Sofia`
  - Validação de schema Zod recusando URL `http` e payload acima de 64KB `[09:23] Sofia` / `[09:24] Larissa`
  - Filtro de status: evento de status não assinado não gera linha `[09:34] Bruno`

- **Testes de integração** — rodam contra **MySQL real**, reaproveitando o setup de testes que já existe no projeto: limpeza das tabelas antes de cada teste e execução sem paralelismo entre arquivos
  - Transição de status via `PATCH /orders/:id/status` gerando a linha na outbox dentro da mesma transação `[09:40] Bruno`
  - **Rollback:** falha na inserção da outbox desfaz a mudança de status, o registro em `order_status_history` e o ajuste de estoque `[09:40] Bruno` / `[09:41] Diego`
  - CRUD completo de configuração de webhook e consulta de entregas `[09:33] Bruno` / `[09:34] Marcos`
  - Replay de dead letter recolocando o evento como pendente na outbox `[09:18] Diego`

- **Testes de segurança e autorização**
  - Replay de dead letter negado para role `OPERATOR` e aceito para `ADMIN`, usando o `requireRole` existente `[09:36] Sofia`
  - Assinatura inválida ou payload adulterado detectáveis pelo verificador do lado do cliente `[09:19] Sofia`
  - Ausência de secret em logs — o Pino do projeto já redige campos sensíveis como `authorization`, `*.password` e `*.token`

- **Testes de resiliência (ponta a ponta com cliente simulado)**
  - Cliente que responde erro → evento retentado conforme a progressão e entregue quando o cliente volta `[09:15] Diego`
  - Cliente que não responde em 10s → tratado como falha, não como sucesso `[09:42] Diego`
  - Cliente permanentemente fora → evento chega à dead letter após a 5ª tentativa `[09:17] Larissa`
  - Entrega duplicada do mesmo evento → mesmo `event_id` nos dois envios, permitindo dedup `[09:25] Diego`
  - Mudanças rápidas em sequência no mesmo pedido (`PAID` → `PROCESSING` → `SHIPPED`) → entregues em ordem de `created_at` com um único worker `[09:12] Diego`

### Estratégia de validação

- **Revisão do design doc** com Bruno e Diego antes do início da implementação `[09:50] Larissa`
- **Revisão de segurança da Sofia** sobre HMAC e geração de secret, com pelo menos 2 dias úteis reservados, **antes do deploy** — bloqueante `[09:46] Sofia` / `[09:47] Larissa`
- **Validação funcional da integração** pelos clientes-piloto, apoiada pela documentação do portal do desenvolvedor produzida pelo PM `[09:26] Marcos` / `[09:40] Marcos`
- **Faseamento por sprint**, conforme a estimativa da reunião: modelagem de outbox e DLQ (1 sprint), worker e retry (1 sprint), CRUD de configuração e deliveries (½ sprint), integração no order service e testes ponta a ponta (½ sprint), HMAC, schemas e validações no restante, com a revisão da Sofia no fim `[09:46] Larissa`
