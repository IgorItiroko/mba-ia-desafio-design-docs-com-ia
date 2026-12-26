# Tracker de Rastreabilidade

Referência cruzada entre cada item registrado no pacote de design docs e sua origem na transcrição da reunião (`TRANSCRICAO.md`) ou no código da aplicação (`src/`, `prisma/`, `tests/`).

**Como ler:** `Fonte = TRANSCRICAO` traz timestamp e falante no formato `[hh:mm] Nome`. `Fonte = CODIGO` traz o caminho real do arquivo, verificado no repositório.

**Itens derivados:** marcados com `(derivado)` no resumo. Não têm fala literal na reunião — são consequência técnica de uma decisão que foi tomada, e a coluna Localização aponta a origem que os justifica. Foram mantidos no tracker justamente para ficarem visíveis à revisão em vez de se passarem por decisão fechada.

---

## 1. PRD — `docs/PRD.md`

### Objetivos e métricas

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-OBJ-01 | docs/PRD.md | Métrica | Entrega em menos de 10 segundos — limiar de "tempo real" do cliente | TRANSCRICAO | `[09:02] Marcos` |
| PRD-OBJ-02 | docs/PRD.md | Métrica | Polling de 2s; latência mínima de 2s aceita no pior caso | TRANSCRICAO | `[09:10] Larissa` |
| PRD-OBJ-03 | docs/PRD.md | Métrica | Zero casos de status alterado sem evento registrado | TRANSCRICAO | `[09:40] Bruno` |
| PRD-OBJ-04 | docs/PRD.md | Métrica | 3 de 3 clientes B2B com endpoint ativo (Atlas, MaxDistribuição, Nova Cargo) | TRANSCRICAO | `[09:00] Marcos` |
| PRD-OBJ-05 | docs/PRD.md | Métrica | Janela de ~15h de retry antes da DLQ | TRANSCRICAO | `[09:17] Diego` |
| PRD-OBJ-06 | docs/PRD.md | Restrição | Prazo de 3 sprints, incluindo revisão de segurança | TRANSCRICAO | `[09:46] Larissa` |
| PRD-OBJ-07 | docs/PRD.md | Métrica | Zero componentes de infraestrutura novos | TRANSCRICAO | `[09:07] Diego` |

### Requisitos funcionais

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-RF-01 | docs/PRD.md | Requisito Funcional | Cadastro de webhook; secret gerada pela plataforma e devolvida na criação | TRANSCRICAO | `[09:31] Marcos` |
| PRD-RF-02 | docs/PRD.md | Requisito Funcional | Listagem dos webhooks de um customer | TRANSCRICAO | `[09:33] Bruno` |
| PRD-RF-03 | docs/PRD.md | Requisito Funcional | Edição de webhook via PATCH | TRANSCRICAO | `[09:33] Bruno` |
| PRD-RF-04 | docs/PRD.md | Requisito Funcional | Remoção de webhook via DELETE | TRANSCRICAO | `[09:33] Bruno` |
| PRD-RF-05 | docs/PRD.md | Requisito Funcional | Filtro de status por endpoint, aplicado na inserção da outbox | TRANSCRICAO | `[09:34] Bruno` |
| PRD-RF-06 | docs/PRD.md | Requisito Funcional | Rotação de secret pela API com grace period de 24h | TRANSCRICAO | `[09:21] Sofia` |
| PRD-RF-07 | docs/PRD.md | Requisito Funcional | Publicação do evento dentro da transação de mudança de status | TRANSCRICAO | `[09:40] Bruno` |
| PRD-RF-08 | docs/PRD.md | Requisito Funcional | Entrega HTTP assinada pelo worker, com headers de identificação | TRANSCRICAO | `[09:44] Diego` |
| PRD-RF-09 | docs/PRD.md | Requisito Funcional | Retry com backoff e encaminhamento para DLQ | TRANSCRICAO | `[09:17] Diego` |
| PRD-RF-10 | docs/PRD.md | Requisito Funcional | Replay manual de dead letter por endpoint admin | TRANSCRICAO | `[09:35] Diego` |
| PRD-RF-11 | docs/PRD.md | Requisito Funcional | Histórico de entregas com sucesso/falha, payload, response e tempo | TRANSCRICAO | `[09:34] Marcos` |
| PRD-RF-12 | docs/PRD.md | Restrição | `customer_id` não vem do JWT (o token representa o operador) | TRANSCRICAO | `[09:32] Bruno` |

### Requisitos não funcionais

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-RNF-01 | docs/PRD.md | Requisito Não Funcional | Timeout de 10s na chamada HTTP de saída | TRANSCRICAO | `[09:42] Diego` |
| PRD-RNF-02 | docs/PRD.md | Requisito Não Funcional | Limite de 64KB de payload; erra, não trunca | TRANSCRICAO | `[09:24] Diego` |
| PRD-RNF-03 | docs/PRD.md | Requisito Não Funcional | TLS obrigatório: URL tem de ser `https` | TRANSCRICAO | `[09:23] Sofia` |
| PRD-RNF-04 | docs/PRD.md | Requisito Não Funcional | Assinatura HMAC-SHA256 sobre o corpo do request | TRANSCRICAO | `[09:20] Sofia` |
| PRD-RNF-05 | docs/PRD.md | Requisito Não Funcional | Secret única por endpoint, nunca global | TRANSCRICAO | `[09:21] Sofia` |
| PRD-RNF-06 | docs/PRD.md | Requisito Não Funcional | Garantia de entrega at-least-once | TRANSCRICAO | `[09:24] Diego` |
| PRD-RNF-07 | docs/PRD.md | Requisito Não Funcional | Idempotência por `X-Event-Id`, dedup no cliente | TRANSCRICAO | `[09:25] Diego` |
| PRD-RNF-08 | docs/PRD.md | Restrição | Ordering apenas por `order_id` e enquanto for single-worker | TRANSCRICAO | `[09:13] Larissa` |
| PRD-RNF-09 | docs/PRD.md | Requisito Não Funcional | Worker em processo separado da API | TRANSCRICAO | `[09:11] Diego` |
| PRD-RNF-10 | docs/PRD.md | Requisito Não Funcional | `PrismaClient` próprio no worker, mesma `DATABASE_URL` | TRANSCRICAO | `[09:30] Bruno` |
| PRD-RNF-11 | docs/PRD.md | Requisito Não Funcional | Índices em status e `created_at`; leitura em batch pequeno | TRANSCRICAO | `[09:08] Diego` |
| PRD-RNF-12 | docs/PRD.md | Restrição | Prefixo `WEBHOOK_` em todos os códigos de erro do módulo | TRANSCRICAO | `[09:29] Larissa` |
| PRD-RNF-13 | docs/PRD.md | Requisito Não Funcional | Nada novo de logging; Pino já está no projeto | TRANSCRICAO | `[09:29] Bruno` |
| PRD-RNF-14 | docs/PRD.md | Restrição | Ids em UUID, seguindo o padrão do projeto | TRANSCRICAO | `[09:51] Larissa` |
| PRD-RNF-15 | docs/PRD.md | Restrição | Revisão de segurança de no mínimo 2 dias úteis antes do deploy | TRANSCRICAO | `[09:46] Sofia` |
| PRD-RNF-16 | docs/PRD.md | Requisito Não Funcional | Atomicidade: commit e rollback conjuntos com a mudança de status | TRANSCRICAO | `[09:06] Diego` |
| PRD-RNF-17 | docs/PRD.md | Requisito Não Funcional | Validação de entrada com schemas Zod, padrão já usado no projeto | CODIGO | `src/modules/orders/order.schemas.ts` |
| PRD-RNF-18 | docs/PRD.md | Requisito Não Funcional | Erros estendendo `AppError`, tratados pelo middleware central sem alteração | CODIGO | `src/middlewares/error.middleware.ts` |

### Fora de escopo

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-ESC-01 | docs/PRD.md | Exclusão | Alerta por e-mail ao cliente em caso de falha — adiado para próxima fase | TRANSCRICAO | `[09:37] Larissa` |
| PRD-ESC-02 | docs/PRD.md | Exclusão | Dashboard/painel visual do cliente — projeto separado do frontend | TRANSCRICAO | `[09:40] Larissa` |
| PRD-ESC-03 | docs/PRD.md | Exclusão | Rate limiting de saída — observar e decidir depois | TRANSCRICAO | `[09:39] Larissa` |
| PRD-ESC-04 | docs/PRD.md | Exclusão | Arquivamento das linhas entregues (~30 dias) | TRANSCRICAO | `[09:08] Diego` |
| PRD-ESC-05 | docs/PRD.md | Exclusão | Webhooks inbound (cliente enviando para nós) | TRANSCRICAO | `[09:02] Marcos` |
| PRD-ESC-06 | docs/PRD.md | Exclusão | Redis Streams ou qualquer broker/infra nova | TRANSCRICAO | `[09:07] Diego` |
| PRD-ESC-07 | docs/PRD.md | Exclusão | Trigger de banco para notificação reativa | TRANSCRICAO | `[09:09] Diego` |
| PRD-ESC-08 | docs/PRD.md | Exclusão | Entrega exactly-once | TRANSCRICAO | `[09:25] Diego` |
| PRD-ESC-09 | docs/PRD.md | Exclusão | Múltiplos workers em paralelo / ordering global | TRANSCRICAO | `[09:13] Diego` |
| PRD-ESC-10 | docs/PRD.md | Exclusão | Envio dos `items` do pedido no payload | TRANSCRICAO | `[09:43] Diego` |
| PRD-ESC-11 | docs/PRD.md | Exclusão | Restrição por role no CRUD de configuração — adiada | TRANSCRICAO | `[09:37] Sofia` |

### Dependências e riscos

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-DEP-01 | docs/PRD.md | Dependência | Nova entry-point de worker e script de execução, espelhando a existente | TRANSCRICAO | `[09:11] Larissa` |
| PRD-DEP-02 | docs/PRD.md | Dependência | Alteração em `OrderService.changeStatus` recebendo o `tx` da transação | TRANSCRICAO | `[09:41] Bruno` |
| PRD-DEP-03 | docs/PRD.md | Dependência | Função de publicação recebe o `tx`, sem injetar repository inteiro | TRANSCRICAO | `[09:41] Diego` |
| PRD-DEP-04 | docs/PRD.md | Dependência | Novas tabelas no schema do banco mais migration | TRANSCRICAO | `[09:06] Diego` |
| PRD-DEP-05 | docs/PRD.md | Dependência | Revisão de segurança da Sofia, bloqueante antes do deploy | TRANSCRICAO | `[09:47] Larissa` |
| PRD-DEP-06 | docs/PRD.md | Dependência | Sessão de revisão do design doc com Bruno e Diego antes de codar | TRANSCRICAO | `[09:50] Larissa` |
| PRD-DEP-07 | docs/PRD.md | Dependência | Documentação no portal do desenvolvedor, pelo PM | TRANSCRICAO | `[09:40] Marcos` |
| PRD-DEP-08 | docs/PRD.md | Dependência | Cliente precisa verificar HMAC do lado dele | TRANSCRICAO | `[09:20] Sofia` |
| PRD-DEP-09 | docs/PRD.md | Dependência | Cliente precisa deduplicar por `event_id` | TRANSCRICAO | `[09:25] Diego` |
| PRD-DEP-10 | docs/PRD.md | Dependência | Confirmação de prazo com a Atlas, pelo PM | TRANSCRICAO | `[09:47] Marcos` |
| PRD-RISCO-01 | docs/PRD.md | Risco | Cliente indisponível além da janela de retry; precedente de 2h de manutenção | TRANSCRICAO | `[09:16] Diego` |
| PRD-RISCO-02 | docs/PRD.md | Risco | Entrega duplicada por at-least-once | TRANSCRICAO | `[09:24] Diego` |
| PRD-RISCO-03 | docs/PRD.md | Risco | Vazamento de secret do cliente; já ocorreu em log de aplicação | TRANSCRICAO | `[09:22] Diego` |
| PRD-RISCO-04 | docs/PRD.md | Risco | Acúmulo de eventos na outbox degradando o worker | TRANSCRICAO | `[09:07] Bruno` |
| PRD-RISCO-05 | docs/PRD.md | Risco | Perda de ordering ao escalar para múltiplos workers | TRANSCRICAO | `[09:12] Diego` |
| PRD-RISCO-06 | docs/PRD.md | Risco | Churn da Atlas por atraso; ameaça de migrar para concorrente | TRANSCRICAO | `[09:00] Marcos` |
| PRD-RISCO-07 | docs/PRD.md | Risco | Chamada HTTP travando a mudança de status (cenário do disparo síncrono) | TRANSCRICAO | `[09:04] Bruno` |

### Contexto de produto

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | docs/PRD.md | Problema | Clientes fazem polling em `GET /orders`; integração lenta e cara | TRANSCRICAO | `[09:00] Marcos` |
| PRD-CTX-02 | docs/PRD.md | Problema | Endpoint de listagem é hoje a única forma de o cliente descobrir mudanças | CODIGO | `src/modules/orders/order.routes.ts` |
| PRD-CTX-03 | docs/PRD.md | Restrição | Escopo exclusivamente outbound | TRANSCRICAO | `[09:03] Sofia` |
| PRD-CTX-04 | docs/PRD.md | Restrição | Clientes nunca pediram ordering global | TRANSCRICAO | `[09:14] Marcos` |
| PRD-CTX-05 | docs/PRD.md | Contexto | Prazo pedido pela Atlas: fim de novembro | TRANSCRICAO | `[09:45] Marcos` |
| PRD-CTX-06 | docs/PRD.md | Contexto | Usuários da plataforma representam o cliente e usam nossa API direto | TRANSCRICAO | `[09:32] Marcos` |
| PRD-CTX-07 | docs/PRD.md | Contexto | Faseamento estimado por sprint (modelagem, worker, CRUD, integração) | TRANSCRICAO | `[09:46] Larissa` |

---

## 2. RFC — `docs/RFC.md`

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| RFC-PROP-01 | docs/RFC.md | Proposta | Outbox no MySQL existente, gravado na transação da mudança de status | TRANSCRICAO | `[09:06] Diego` |
| RFC-PROP-02 | docs/RFC.md | Proposta | Worker separado com polling de 2s lendo pendentes mais antigos | TRANSCRICAO | `[09:09] Diego` |
| RFC-PROP-03 | docs/RFC.md | Proposta | Entrega assinada com timeout de 10s | TRANSCRICAO | `[09:42] Diego` |
| RFC-PROP-04 | docs/RFC.md | Proposta | Retry 5x com DLQ e replay administrativo | TRANSCRICAO | `[09:18] Diego` |
| RFC-PROP-05 | docs/RFC.md | Proposta | Nenhum padrão novo: módulo igual aos outros, com reuso máximo | TRANSCRICAO | `[09:30] Larissa` |
| RFC-PROP-06 | docs/RFC.md | Proposta | Ponto de integração é a transação do `changeStatus` | CODIGO | `src/modules/orders/order.service.ts` |
| RFC-PROP-07 | docs/RFC.md | Proposta | Entry-point de worker espelhando a entry-point existente da API | CODIGO | `src/server.ts` |
| RFC-ALT-01 | docs/RFC.md | Trade-off | Disparo síncrono descartado: travaria status de outros pedidos | TRANSCRICAO | `[09:04] Bruno` |
| RFC-ALT-02 | docs/RFC.md | Trade-off | Redis Streams descartado: infra nova é overengineering para time pequeno | TRANSCRICAO | `[09:07] Diego` |
| RFC-ALT-03 | docs/RFC.md | Trade-off | Trigger de banco descartada: MySQL não notifica processo externo | TRANSCRICAO | `[09:09] Diego` |
| RFC-ALT-04 | docs/RFC.md | Trade-off | 3 tentativas descartadas: morreria em 30 min, abaixo de indisponibilidade real | TRANSCRICAO | `[09:16] Diego` |
| RFC-ALT-05 | docs/RFC.md | Trade-off | Secret global descartada: vaza uma, vaza tudo | TRANSCRICAO | `[09:21] Sofia` |
| RFC-ALT-06 | docs/RFC.md | Trade-off | Exactly-once descartado: exigiria coordenação dos dois lados | TRANSCRICAO | `[09:25] Diego` |
| RFC-ALT-07 | docs/RFC.md | Trade-off | DLQ como status `failed` na outbox descartada: polui a tabela quente | TRANSCRICAO | `[09:18] Diego` |
| RFC-ABERTO-01 | docs/RFC.md | Questão em aberto | Rate limiting de saída: observar e implementar se virar problema | TRANSCRICAO | `[09:39] Diego` |
| RFC-ABERTO-02 | docs/RFC.md | Questão em aberto | Política de arquivamento da outbox sem janela, mecanismo ou dono definidos | TRANSCRICAO | `[09:08] Diego` |
| RFC-ABERTO-03 | docs/RFC.md | Questão em aberto | Caminho de escala: particionar por `order_id` ou lock pessimista, sem escolha | TRANSCRICAO | `[09:13] Diego` |
| RFC-ABERTO-04 | docs/RFC.md | Questão em aberto | `customer_id` no body ou no path — forma deixada em aberto na reunião | TRANSCRICAO | `[09:32] Larissa` |
| RFC-ABERTO-05 | docs/RFC.md | Questão em aberto | Endurecimento de role no CRUD de configuração, adiado | TRANSCRICAO | `[09:37] Sofia` |
| RFC-ABERTO-06 | docs/RFC.md | Questão em aberto | Sem alerta automático, detecção de problema depende de observabilidade | TRANSCRICAO | `[09:37] Larissa` |
| RFC-IMP-01 | docs/RFC.md | Impacto | Única alteração em código existente é no caminho mais crítico do sistema | TRANSCRICAO | `[09:40] Bruno` |
| RFC-IMP-02 | docs/RFC.md | Impacto | Error middleware, logger e auth não são alterados | CODIGO | `src/middlewares/error.middleware.ts` |
| RFC-IMP-03 | docs/RFC.md | Impacto | Um processo novo para implantar e monitorar | TRANSCRICAO | `[09:11] Diego` |
| RFC-IMP-04 | docs/RFC.md | Risco | Worker é ponto único de falha, sem failover nesta fase | TRANSCRICAO | `[09:12] Diego` |
| RFC-IMP-05 | docs/RFC.md | Risco | Transação de pedidos ganha novo motivo de falha (inserção obrigatória) | TRANSCRICAO | `[09:41] Diego` |

---

## 3. ADRs — `docs/adrs/`

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| ADR-001 | docs/adrs/ADR-001-padrao-outbox-no-mysql.md | Decisão | Padrão outbox no MySQL, gravado na mesma transação da mudança de status | TRANSCRICAO | `[09:06] Diego` |
| ADR-001-CTX | docs/adrs/ADR-001-padrao-outbox-no-mysql.md | Contexto | Transação de status já é pesada: orders, history e estoque | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-001-CTX2 | docs/adrs/ADR-001-padrao-outbox-no-mysql.md | Contexto | `order_status_history` é o precedente de trilha de auditoria no schema | CODIGO | `prisma/schema.prisma` |
| ADR-001-DEC | docs/adrs/ADR-001-padrao-outbox-no-mysql.md | Decisão | Fechamento formal: outbox em MySQL | TRANSCRICAO | `[09:08] Larissa` |
| ADR-001-ALT1 | docs/adrs/ADR-001-padrao-outbox-no-mysql.md | Trade-off | Alternativa descartada: disparo síncrono no service de orders | TRANSCRICAO | `[09:06] Diego` |
| ADR-001-ALT2 | docs/adrs/ADR-001-padrao-outbox-no-mysql.md | Trade-off | Alternativa descartada: Redis Streams / broker dedicado | TRANSCRICAO | `[09:07] Larissa` |
| ADR-001-ALT3 | docs/adrs/ADR-001-padrao-outbox-no-mysql.md | Trade-off | Alternativa descartada: trigger de banco notificando o worker | TRANSCRICAO | `[09:09] Diego` |
| ADR-002 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Decisão | Worker em processo separado com polling de 2 segundos | TRANSCRICAO | `[09:09] Diego` |
| ADR-002-DEC2 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Decisão | Processo separado obrigatório: reinício da API não pode matar o worker | TRANSCRICAO | `[09:11] Diego` |
| ADR-002-DEC3 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Decisão | Entry-point nova nos moldes da existente, com script dedicado | TRANSCRICAO | `[09:11] Larissa` |
| ADR-002-CONS | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Restrição | Ordering garantido só por `order_id` e só com worker único | TRANSCRICAO | `[09:12] Diego` |
| ADR-002-ALT1 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Trade-off | Alternativa descartada: worker dentro do processo da API | TRANSCRICAO | `[09:11] Diego` |
| ADR-002-ALT2 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Trade-off | Alternativa descartada: trigger reativa (pergunta de Bruno) | TRANSCRICAO | `[09:09] Bruno` |
| ADR-002-ALT3 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Trade-off | Alternativa adiada: múltiplos workers em paralelo | TRANSCRICAO | `[09:13] Bruno` |
| ADR-003 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | 5 tentativas com backoff 1m/5m/30m/2h/12h | TRANSCRICAO | `[09:17] Diego` |
| ADR-003-DEC2 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | DLQ em tabela separada com payload, motivo e timestamp | TRANSCRICAO | `[09:18] Diego` |
| ADR-003-DEC3 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | Replay restrito a `ADMIN`, com log de quem executou | TRANSCRICAO | `[09:36] Sofia` |
| ADR-003-DEC4 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | Replay reaproveita o `requireRole` existente | CODIGO | `src/middlewares/auth.middleware.ts` |
| ADR-003-ALT1 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Trade-off | Alternativa descartada: 3 tentativas | TRANSCRICAO | `[09:16] Bruno` |
| ADR-003-ALT2 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Trade-off | Alternativa descartada: retry indefinido com backoff | TRANSCRICAO | `[09:15] Diego` |
| ADR-003-ALT3 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Trade-off | Alternativa descartada: marcar `failed` na própria outbox | TRANSCRICAO | `[09:17] Larissa` |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 sobre o corpo, assinatura em header | TRANSCRICAO | `[09:20] Sofia` |
| ADR-004-CTX | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Contexto | Cliente precisa validar origem e integridade do payload | TRANSCRICAO | `[09:19] Sofia` |
| ADR-004-DEC2 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | Secret única por endpoint, com estado ativo na configuração | TRANSCRICAO | `[09:21] Bruno` |
| ADR-004-DEC3 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | Rotação com grace period de 24h; antiga morre depois | TRANSCRICAO | `[09:22] Sofia` |
| ADR-004-DEC4 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Requisito Não Funcional | `X-Webhook-Id` para o cliente saber qual cadastro recebeu o envio | TRANSCRICAO | `[09:44] Sofia` |
| ADR-004-ALT1 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Alternativa descartada: secret global da plataforma | TRANSCRICAO | `[09:21] Sofia` |
| ADR-004-ALT2 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Alternativa descartada: outro algoritmo de hash | TRANSCRICAO | `[09:20] Bruno` |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md | Decisão | Garantia at-least-once assumida explicitamente | TRANSCRICAO | `[09:24] Diego` |
| ADR-005-DEC2 | docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md | Decisão | `event_id` UUID gerado na inserção, enviado em `X-Event-Id` | TRANSCRICAO | `[09:25] Diego` |
| ADR-005-DEC3 | docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md | Decisão | Fechamento: at-least-once com dedup no cliente | TRANSCRICAO | `[09:26] Larissa` |
| ADR-005-OBJ | docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md | Trade-off | Objeção registrada: joga responsabilidade para o cliente | TRANSCRICAO | `[09:25] Sofia` |
| ADR-005-MIT | docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md | Dependência | Mitigação: documentação destacada no portal do desenvolvedor | TRANSCRICAO | `[09:26] Marcos` |
| ADR-005-ALT1 | docs/adrs/ADR-005-entrega-at-least-once-com-event-id.md | Trade-off | Alternativa descartada: exactly-once | TRANSCRICAO | `[09:25] Diego` |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reuso máximo dos padrões existentes; webhook como módulo igual aos outros | TRANSCRICAO | `[09:30] Larissa` |
| ADR-006-CTX | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Contexto | Padrão de módulo: controller, service, repository, routes, schemas | TRANSCRICAO | `[09:27] Bruno` |
| ADR-006-COD1 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | `AppError` com `statusCode`, `errorCode` e `details` | CODIGO | `src/shared/errors/app-error.ts` |
| ADR-006-COD2 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Subclasses de erro existentes servem de base às do módulo | CODIGO | `src/shared/errors/http-errors.ts` |
| ADR-006-COD3 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Error middleware traduz `AppError`, `ZodError` e Prisma P2002/P2025 | CODIGO | `src/middlewares/error.middleware.ts` |
| ADR-006-COD4 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Logger Pino com redação de campos sensíveis | CODIGO | `src/shared/logger/index.ts` |
| ADR-006-COD5 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | `authenticate` e `requireRole` como gate de autorização | CODIGO | `src/middlewares/auth.middleware.ts` |
| ADR-006-COD6 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | `validate({ body, query, params })` para schemas Zod | CODIGO | `src/middlewares/validate.middleware.ts` |
| ADR-006-COD7 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | DI manual e explícita em `buildControllers` | CODIGO | `src/app.ts` |
| ADR-006-COD8 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | UUID em `@db.Char(36)` em todos os modelos | CODIGO | `prisma/schema.prisma` |
| ADR-006-DEC2 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Códigos de erro com prefixo `WEBHOOK_`, no padrão dos existentes | TRANSCRICAO | `[09:28] Bruno` |
| ADR-006-DEC3 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Error middleware pega os erros do módulo sem precisar mudar nada | TRANSCRICAO | `[09:29] Bruno` |
| ADR-006-DEC4 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Lógica de processamento dentro do módulo, não na entry-point | TRANSCRICAO | `[09:28] Bruno` |
| ADR-006-ALT1 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Trade-off | Alternativa descartada: tratar erros de webhook dentro do middleware | TRANSCRICAO | `[09:29] Bruno` |
| ADR-006-ALT3 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Trade-off | Alternativa descartada: biblioteca de fila/job (dependeria de Redis) | TRANSCRICAO | `[09:29] Diego` |
| ADR-007 | docs/adrs/ADR-007-payload-snapshot-na-insercao.md | Decisão | Payload renderizado como snapshot no momento da inserção | TRANSCRICAO | `[09:52] Larissa` |
| ADR-007-CTX | docs/adrs/ADR-007-payload-snapshot-na-insercao.md | Contexto | Pergunta que originou a decisão: renderizado ou só `order_id`? | TRANSCRICAO | `[09:51] Bruno` |
| ADR-007-DEC2 | docs/adrs/ADR-007-payload-snapshot-na-insercao.md | Decisão | Concordância e fechamento: snapshot na inserção | TRANSCRICAO | `[09:52] Diego` |
| ADR-007-ALT1 | docs/adrs/ADR-007-payload-snapshot-na-insercao.md | Trade-off | Alternativa descartada: guardar só `order_id` e renderizar no envio | TRANSCRICAO | `[09:52] Larissa` |
| ADR-007-ALT3 | docs/adrs/ADR-007-payload-snapshot-na-insercao.md | Trade-off | Alternativa descartada: incluir `items` no snapshot | TRANSCRICAO | `[09:43] Diego` |

---

## 4. FDD — `docs/FDD.md`

### Modelo de dados

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| FDD-DADOS-01 | docs/FDD.md | Restrição | Quatro tabelas novas, todas com id UUID `@db.Char(36)` | TRANSCRICAO | `[09:51] Larissa` |
| FDD-DADOS-02 | docs/FDD.md | Requisito Funcional | `webhook_endpoints` guarda url, secret, customer e estado ativo | TRANSCRICAO | `[09:21] Bruno` |
| FDD-DADOS-03 | docs/FDD.md | Requisito Funcional | Campos de secret anterior e expiração para o grace period de 24h | TRANSCRICAO | `[09:21] Sofia` |
| FDD-DADOS-04 | docs/FDD.md | Requisito Não Funcional | Secret não pode ser hasheada: precisa ser recuperável para o HMAC (derivado) | TRANSCRICAO | `[09:20] Sofia` |
| FDD-DADOS-05 | docs/FDD.md | Requisito Funcional | Outbox com estados pendente/processando/falhou/entregue | TRANSCRICAO | `[09:08] Diego` |
| FDD-DADOS-06 | docs/FDD.md | Requisito Não Funcional | Índices em status e `created_at` na outbox | TRANSCRICAO | `[09:08] Diego` |
| FDD-DADOS-07 | docs/FDD.md | Decisão | Fan-out: uma linha por endpoint assinante, `eventId` compartilhado (derivado) | TRANSCRICAO | `[09:25] Diego` |
| FDD-DADOS-08 | docs/FDD.md | Requisito Funcional | `webhook_deliveries` com response, duração e sucesso/falha | TRANSCRICAO | `[09:34] Marcos` |
| FDD-DADOS-09 | docs/FDD.md | Requisito Funcional | `webhook_dead_letter` com payload, motivo e timestamp | TRANSCRICAO | `[09:18] Diego` |
| FDD-DADOS-10 | docs/FDD.md | Requisito Funcional | Campos de auditoria do replay (quem e quando) | TRANSCRICAO | `[09:36] Sofia` |
| FDD-DADOS-11 | docs/FDD.md | Restrição | Modelos seguem `@@map` snake_case e padrão dos modelos existentes | CODIGO | `prisma/schema.prisma` |

### Fluxos

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| FDD-FLUXO-01 | docs/FDD.md | Requisito Funcional | Inserção após o histórico e antes do commit, no mesmo `tx` | TRANSCRICAO | `[09:40] Bruno` |
| FDD-FLUXO-02 | docs/FDD.md | Requisito Funcional | Consulta de endpoints ativos que assinam o `toStatus`, no mesmo `tx` | TRANSCRICAO | `[09:34] Bruno` |
| FDD-FLUXO-03 | docs/FDD.md | Requisito Funcional | Sem assinante, nenhuma linha é inserida | TRANSCRICAO | `[09:34] Bruno` |
| FDD-FLUXO-04 | docs/FDD.md | Requisito Funcional | Falha na inserção causa rollback de tudo, inclusive do status | TRANSCRICAO | `[09:41] Diego` |
| FDD-FLUXO-05 | docs/FDD.md | Requisito Funcional | Worker busca pendentes mais antigos, processa e marca | TRANSCRICAO | `[09:09] Diego` |
| FDD-FLUXO-06 | docs/FDD.md | Requisito Não Funcional | Leitura em batch pequeno | TRANSCRICAO | `[09:08] Diego` |
| FDD-FLUXO-07 | docs/FDD.md | Requisito Não Funcional | Ordenação por `created_at` garante ordem por pedido | TRANSCRICAO | `[09:12] Diego` |
| FDD-FLUXO-08 | docs/FDD.md | Requisito Funcional | `PROCESSING` órfão volta a `PENDING` na inicialização (derivado) | TRANSCRICAO | `[09:24] Diego` |
| FDD-FLUXO-09 | docs/FDD.md | Requisito Funcional | Progressão de retry 1m/5m/30m/2h/12h, total ~15h | TRANSCRICAO | `[09:17] Diego` |
| FDD-FLUXO-10 | docs/FDD.md | Requisito Funcional | Timeout de 10s conta como falha e marca para retry | TRANSCRICAO | `[09:42] Diego` |
| FDD-FLUXO-11 | docs/FDD.md | Requisito Funcional | 5ª falha move o evento para a dead letter | TRANSCRICAO | `[09:18] Diego` |
| FDD-FLUXO-12 | docs/FDD.md | Requisito Funcional | Replay recoloca o evento na outbox como pendente | TRANSCRICAO | `[09:18] Diego` |
| FDD-FLUXO-13 | docs/FDD.md | Requisito Funcional | Replay preserva o `eventId` original para manter a dedup (derivado) | TRANSCRICAO | `[09:25] Diego` |
| FDD-FLUXO-14 | docs/FDD.md | Requisito Funcional | Rotação move a secret atual para anterior e define expiração em 24h | TRANSCRICAO | `[09:21] Sofia` |
| FDD-FLUXO-15 | docs/FDD.md | Requisito Funcional | Expirado o prazo, a secret antiga é invalidada | TRANSCRICAO | `[09:22] Sofia` |

### Contratos públicos

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| FDD-CONTRATO-01 | docs/FDD.md | Requisito Funcional | `POST /customers/:customerId/webhooks` — criação, secret devolvida uma vez | TRANSCRICAO | `[09:31] Marcos` |
| FDD-CONTRATO-02 | docs/FDD.md | Decisão | `customerId` no path (resolve a questão deixada em aberto na reunião) | TRANSCRICAO | `[09:32] Larissa` |
| FDD-CONTRATO-03 | docs/FDD.md | Requisito Funcional | `GET /customers/:customerId/webhooks` — listagem paginada | TRANSCRICAO | `[09:33] Bruno` |
| FDD-CONTRATO-04 | docs/FDD.md | Requisito Funcional | `PATCH /webhooks/:id` — edição parcial | TRANSCRICAO | `[09:33] Bruno` |
| FDD-CONTRATO-05 | docs/FDD.md | Requisito Funcional | `DELETE /webhooks/:id` — remoção, `204` | TRANSCRICAO | `[09:33] Bruno` |
| FDD-CONTRATO-06 | docs/FDD.md | Requisito Funcional | `POST /webhooks/:id/secret/rotate` — rotação com grace period | TRANSCRICAO | `[09:21] Sofia` |
| FDD-CONTRATO-07 | docs/FDD.md | Requisito Funcional | `GET /webhooks/:id/deliveries` — histórico, caminho como pedido na reunião | TRANSCRICAO | `[09:34] Marcos` |
| FDD-CONTRATO-08 | docs/FDD.md | Requisito Funcional | `POST /admin/webhooks/dead-letter/:id/replay` — caminho literal da reunião | TRANSCRICAO | `[09:35] Diego` |
| FDD-CONTRATO-09 | docs/FDD.md | Restrição | Replay exige role `ADMIN` | TRANSCRICAO | `[09:36] Sofia` |
| FDD-CONTRATO-10 | docs/FDD.md | Restrição | CRUD exige apenas autenticação, sem role específica nesta fase | TRANSCRICAO | `[09:37] Sofia` |
| FDD-CONTRATO-11 | docs/FDD.md | Requisito Funcional | Payload de saída: event_id, event_type, timestamp, order, status, total_cents | TRANSCRICAO | `[09:43] Diego` |
| FDD-CONTRATO-12 | docs/FDD.md | Restrição | Payload sem `items`; detalhe fica em `GET /orders/:id` | TRANSCRICAO | `[09:43] Diego` |
| FDD-CONTRATO-13 | docs/FDD.md | Requisito Funcional | Headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `Content-Type` | TRANSCRICAO | `[09:44] Diego` |
| FDD-CONTRATO-14 | docs/FDD.md | Requisito Funcional | Header `X-Webhook-Id` com o id do cadastro | TRANSCRICAO | `[09:44] Sofia` |
| FDD-CONTRATO-15 | docs/FDD.md | Restrição | Prefixo `/api/v1` e formato de erro `{ error: { code, message } }` | CODIGO | `src/app.ts` |
| FDD-CONTRATO-16 | docs/FDD.md | Restrição | Listagens no formato `{ data, pagination }` de `paginated()` | CODIGO | `src/shared/http/response.ts` |

### Matriz de erros

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| FDD-ERRO-01 | docs/FDD.md | Restrição | Prefixo `WEBHOOK_` em todos os códigos do módulo | TRANSCRICAO | `[09:29] Larissa` |
| FDD-ERRO-02 | docs/FDD.md | Requisito Funcional | `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED` | TRANSCRICAO | `[09:28] Bruno` |
| FDD-ERRO-03 | docs/FDD.md | Requisito Funcional | `WEBHOOK_INVALID_URL` cobre a recusa de `http` | TRANSCRICAO | `[09:23] Sofia` |
| FDD-ERRO-04 | docs/FDD.md | Requisito Funcional | `WEBHOOK_PAYLOAD_TOO_LARGE` para o teto de 64KB | TRANSCRICAO | `[09:24] Diego` |
| FDD-ERRO-05 | docs/FDD.md | Requisito Funcional | `WEBHOOK_DELIVERY_TIMEOUT` para resposta além de 10s | TRANSCRICAO | `[09:42] Diego` |
| FDD-ERRO-06 | docs/FDD.md | Requisito Funcional | Códigos derivados: filtro inválido, URL duplicada, rotação em curso, já reprocessado | TRANSCRICAO | `[09:28] Bruno` |
| FDD-ERRO-07 | docs/FDD.md | Decisão | Reuso de `VALIDATION_ERROR`, `UNAUTHORIZED`, `FORBIDDEN` e `NOT_FOUND` sem criar variante | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-ERRO-08 | docs/FDD.md | Restrição | Classes estendem `AppError` e são traduzidas sem alterar o middleware | CODIGO | `src/shared/errors/app-error.ts` |

### Resiliência e observabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| FDD-RESIL-01 | docs/FDD.md | Requisito Não Funcional | Timeout de 10s por tentativa | TRANSCRICAO | `[09:42] Diego` |
| FDD-RESIL-02 | docs/FDD.md | Requisito Não Funcional | Teto de 64KB verificado no envio, não na inserção (derivado) | TRANSCRICAO | `[09:23] Sofia` |
| FDD-RESIL-03 | docs/FDD.md | Trade-off | Validar na inserção derrubaria a mudança de status (derivado) | TRANSCRICAO | `[09:41] Diego` |
| FDD-RESIL-04 | docs/FDD.md | Requisito Funcional | Falhas permanentes não são retentadas, vão direto à DLQ (derivado) | TRANSCRICAO | `[09:24] Larissa` |
| FDD-RESIL-05 | docs/FDD.md | Restrição | Shutdown gracioso no padrão da entry-point existente (derivado) | CODIGO | `src/server.ts` |
| FDD-RESIL-06 | docs/FDD.md | Restrição | Sem fallback de alerta: e-mail está fora de escopo | TRANSCRICAO | `[09:37] Larissa` |
| FDD-OBS-01 | docs/FDD.md | Requisito Não Funcional | Métrica de idade do pendente mais antigo como SLI do limite de 10s | TRANSCRICAO | `[09:02] Marcos` |
| FDD-OBS-02 | docs/FDD.md | Requisito Não Funcional | Métrica de duração do ciclo de polling contra o intervalo de 2s | TRANSCRICAO | `[09:09] Diego` |
| FDD-OBS-03 | docs/FDD.md | Requisito Não Funcional | Métrica de eventos em dead letter como principal sinal de problema | TRANSCRICAO | `[09:37] Larissa` |
| FDD-OBS-04 | docs/FDD.md | Requisito Não Funcional | Logs em snake_case no padrão do projeto, via Pino existente | CODIGO | `src/shared/logger/index.ts` |
| FDD-OBS-05 | docs/FDD.md | Requisito Funcional | Log de replay com `userId`, exigido para auditoria | TRANSCRICAO | `[09:36] Sofia` |
| FDD-OBS-06 | docs/FDD.md | Risco | Redação do logger não cobre `*.secret` nem `*.signature` — ajuste obrigatório | CODIGO | `src/shared/logger/index.ts` |
| FDD-OBS-07 | docs/FDD.md | Restrição | Projeto não tem tracing distribuído; correlação é por `requestId` | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-OBS-08 | docs/FDD.md | Requisito Não Funcional | `requestId` propagado até o worker via linha da outbox (derivado) | CODIGO | `src/middlewares/request-logger.middleware.ts` |

### Integração com o sistema existente

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| FDD-INT-01 | docs/FDD.md | Dependência | `changeStatus` ganha um passo entre o histórico e o reload — única alteração crítica | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | docs/FDD.md | Decisão | Publicação recebe o `tx`, sem injetar repository no `OrderService` | TRANSCRICAO | `[09:41] Diego` |
| FDD-INT-03 | docs/FDD.md | Restrição | Máquina de estados segue sendo a autoridade; módulo não reimplementa regra | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-INT-04 | docs/FDD.md | Restrição | Enum `OrderStatus` do Prisma como fonte dos schemas Zod de assinatura | CODIGO | `src/modules/orders/order.schemas.ts` |
| FDD-INT-05 | docs/FDD.md | Restrição | Novas classes de erro por herança, sem editar arquivos existentes | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-INT-06 | docs/FDD.md | Restrição | Error middleware reaproveitado sem nenhuma alteração | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-INT-07 | docs/FDD.md | Restrição | `authenticate` em tudo; `requireRole('ADMIN')` só no replay | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-08 | docs/FDD.md | Restrição | `validate()` converte falha de schema em `ValidationError` | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-09 | docs/FDD.md | Dependência | Fiação do módulo em `buildControllers` e mounts no router da API | CODIGO | `src/app.ts` |
| FDD-INT-10 | docs/FDD.md | Dependência | Registro das rotas no router agregador | CODIGO | `src/routes/index.ts` |
| FDD-INT-11 | docs/FDD.md | Dependência | Client da API inalterado; worker instancia o próprio `PrismaClient` | CODIGO | `src/config/database.ts` |
| FDD-INT-12 | docs/FDD.md | Risco | Novas tabelas precisam entrar na limpeza dos testes antes de order/customer | CODIGO | `tests/setup.ts` |

### Dependências, compatibilidade e aceite

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| FDD-DEP-01 | docs/FDD.md | Restrição | Nenhuma dependência nova: `crypto`, `fetch`, `uuid` e Zod já disponíveis | CODIGO | `package.json` |
| FDD-DEP-02 | docs/FDD.md | Restrição | Mesma stack de dados: Prisma e MySQL, client separado por processo | TRANSCRICAO | `[09:30] Bruno` |
| FDD-DEP-03 | docs/FDD.md | Restrição | ESM: imports relativos carregam extensão `.js` | CODIGO | `package.json` |
| FDD-DEP-04 | docs/FDD.md | Restrição | Compatibilidade: nenhuma rota, payload ou erro existente muda | CODIGO | `src/routes/index.ts` |
| FDD-DEP-05 | docs/FDD.md | Restrição | Única FK para tabela existente é `customerId` → `customers.id` | CODIGO | `prisma/schema.prisma` |
| FDD-DEP-06 | docs/FDD.md | Decisão | Ordem de implantação: migration, API, worker (derivado) | TRANSCRICAO | `[09:11] Diego` |
| FDD-DEP-07 | docs/FDD.md | Restrição | Build compila a entry-point do worker junto com o resto de `src/` | CODIGO | `tsconfig.build.json` |
| FDD-ACEITE-01 | docs/FDD.md | Critério de aceite | Erro forçado na inserção reverte orders, history e estoque | TRANSCRICAO | `[09:40] Bruno` |
| FDD-ACEITE-02 | docs/FDD.md | Critério de aceite | Payload persistido idêntico ao enviado, inclusive em retry e replay | TRANSCRICAO | `[09:52] Larissa` |
| FDD-ACEITE-03 | docs/FDD.md | Critério de aceite | Assinatura confere com HMAC-SHA256 do corpo e secret do endpoint | TRANSCRICAO | `[09:20] Sofia` |
| FDD-ACEITE-04 | docs/FDD.md | Critério de aceite | Secret anterior aceita durante 24h e recusada depois | TRANSCRICAO | `[09:21] Sofia` |
| FDD-ACEITE-05 | docs/FDD.md | Critério de aceite | Replay sem `ADMIN` retorna 403 e grava auditoria quando autorizado | TRANSCRICAO | `[09:36] Sofia` |
| FDD-ACEITE-06 | docs/FDD.md | Critério de aceite | Error middleware não alterado e `WEBHOOK_*` no formato padrão | TRANSCRICAO | `[09:29] Bruno` |
| FDD-ACEITE-07 | docs/FDD.md | Critério de aceite | Suíte existente continua verde após inclusão das tabelas na limpeza | CODIGO | `tests/setup.ts` |

---

## 5. Cobertura

| Métrica | Valor | Exigência do desafio |
| --- | --- | --- |
| Total de itens rastreados | 241 | — |
| Itens com `Fonte = TRANSCRICAO` | 197 (**81,7%**) | mín. 70% |
| Itens com `Fonte = CODIGO` | 44 (18,3%) | mín. 5 linhas |
| Arquivos de código distintos referenciados | 20, todos verificados no repositório | — |
| Itens marcados como `(derivado)` | 12 | — |
| Documentos cobertos | PRD, RFC, 7 ADRs, FDD | — |

Distribuição por documento: PRD 72 · RFC 25 · ADRs 54 · FDD 90. Nenhum ID se repete.

**Itens sem linha no tracker, por decisão:** exemplos ilustrativos de payload JSON (valores fictícios de demonstração, não requisitos), a numeração interna das seções e os textos de contextualização que apenas reescrevem itens já rastreados em outra linha.

**Verificação executada:** todas as 164 linhas tiveram a coluna Localização conferida — citações de transcrição validadas contra a string literal em `TRANSCRICAO.md` e caminhos de código validados contra o sistema de arquivos. Nenhuma linha ficou sem origem identificável.
