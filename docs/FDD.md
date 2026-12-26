# FDD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Versão** | v1 |
| **Data** | 2026-12-26 |
| **Autor** | Larissa (Tech Lead) |
| **Status** | Pronto para implementação, pendente da revisão de segurança da Sofia `[09:46] Sofia` |
| **Documentos relacionados** | [PRD](./PRD.md) (problema e escopo) · [RFC](./RFC.md) (proposta e questões em aberto) · [ADRs](./adrs/) (decisões fechadas) |

> **Convenções deste documento.** Itens marcados como _(derivado)_ não têm fala literal na reunião: são consequência técnica de decisões que foram tomadas, e estão sinalizados para que a revisão os valide explicitamente. Tudo o mais é rastreável a um timestamp de `TRANSCRICAO.md` ou a um caminho real do código, mapeado em [`docs/TRACKER.md`](./TRACKER.md).
>
> Nos exemplos de payload, ids e timestamps são valores de demonstração; secrets aparecem como texto entre `<>`, nunca como valor concreto — justamente para não serem confundidas com credencial real nem por quem lê, nem por scanner de segredo.

---

## 1. Contexto e motivação técnica

A aplicação não possui hoje nenhum caminho de saída: não há cliente HTTP, fila, broker, scheduler ou processo de background em lugar nenhum do código. A única entry-point é `src/server.ts`, que sobe o Express e encerra em `SIGINT`/`SIGTERM`. Toda a execução acontece dentro do ciclo requisição-resposta.

A feature precisa introduzir três coisas inéditas na base: **persistência de evento** (tabela outbox), **processo de background** (worker) e **chamada HTTP de saída autenticada** (entrega assinada). O desafio técnico não é nenhuma das três isoladamente, e sim fazê-las conviver com a transação mais crítica do sistema — `OrderService.changeStatus` — sem afrouxar as garantias que ela já oferece.

O ponto de partida é o que já existe em `src/modules/orders/order.service.ts`: um `prisma.$transaction` que carrega o pedido, valida a transição contra `src/modules/orders/order.status.ts`, debita ou repõe estoque, atualiza `orders` e grava `order_status_history`. A feature acrescenta um quinto passo a esse bloco, com a exigência de que ele seja atômico junto com os demais `[09:40] Bruno`.

As decisões arquiteturais estão fechadas nos [ADRs](./adrs/). Este documento especifica **como construir**.

---

## 2. Objetivos técnicos

1. Registrar o evento de mudança de status **na mesma transação** da transição, de forma que commit e rollback sejam conjuntos `[09:06] Diego`.
2. Entregar a notificação em **menos de 10 segundos** no caminho feliz, com polling de 2 segundos `[09:02] Marcos` / `[09:09] Diego`.
3. Tolerar indisponibilidade do destinatário por até **~15 horas** sem perder o evento `[09:17] Diego`.
4. Permitir que o cliente **verifique origem e integridade** de cada requisição recebida `[09:19] Sofia`.
5. Não introduzir **nenhuma dependência de runtime nem infraestrutura nova** `[09:07] Diego` / `[09:30] Larissa`.
6. Não exigir **nenhuma alteração** no error middleware, no logger ou no middleware de autenticação `[09:29] Bruno`.

### Não-objetivos técnicos

Ordering global entre pedidos distintos `[09:13] Larissa`; entrega exactly-once `[09:25] Diego`; escala horizontal do worker `[09:13] Diego`; rate limiting de saída `[09:39] Larissa`; arquivamento da outbox `[09:08] Diego`.

---

## 3. Escopo e exclusões

**No escopo deste documento:** modelo de dados das quatro tabelas novas, fluxo de publicação dentro da transação, loop do worker, política de retry e DLQ, contratos HTTP de entrada (API) e de saída (entrega), matriz de erros, observabilidade e pontos de integração com o código existente.

**Fora do escopo deste documento:** justificativa das decisões (está nos ADRs), métricas de produto (PRD), e os itens explicitamente adiados na reunião — alerta por e-mail `[09:37] Larissa`, dashboard `[09:40] Larissa`, rate limiting `[09:39] Larissa`, arquivamento `[09:08] Diego` e multi-worker `[09:13] Diego`.

---

## 4. Modelo de dados

Quatro tabelas novas em `prisma/schema.prisma`, todas com id **UUID** em `@db.Char(36)`, seguindo o padrão de todos os modelos existentes `[09:51] Larissa`.

### `webhook_endpoints` — configuração do cliente

| Campo | Tipo | Observações |
| --- | --- | --- |
| `id` | `Char(36)` PK | UUID |
| `customerId` | `Char(36)` FK → `customers.id` | Informado no path, não no JWT `[09:32] Larissa` |
| `url` | `VarChar(500)` | Obrigatoriamente `https` `[09:23] Sofia` |
| `secret` | `VarChar(128)` | Secret ativa, única por endpoint `[09:21] Sofia` |
| `previousSecret` | `VarChar(128)?` | Secret anterior durante o grace period `[09:21] Sofia` |
| `previousSecretExpiresAt` | `DateTime?` | `rotatedAt + 24h` `[09:21] Sofia` |
| `subscribedStatuses` | `Json` | Lista de `OrderStatus` que o endpoint assina `[09:33] Marcos` |
| `active` | `Boolean` | Estado ativo `[09:21] Bruno` |
| `createdAt` / `updatedAt` | `DateTime` | Padrão do schema |

Índice em `customerId` e em `(customerId, active)` _(derivado: suporta a consulta feita dentro da transação de mudança de status)_.

> **A secret não pode ser hasheada** _(derivado)_. Diferente de senha, ela precisa ser recuperável em texto claro para calcular o HMAC a cada envio. Isso faz da tabela um alvo sensível e é parte do que a revisão de segurança precisa olhar `[09:46] Sofia`.

### `webhook_outbox` — a fila

| Campo | Tipo | Observações |
| --- | --- | --- |
| `id` | `Char(36)` PK | UUID da linha |
| `eventId` | `Char(36)` | UUID **do evento**, enviado em `X-Event-Id` `[09:25] Diego` |
| `webhookEndpointId` | `Char(36)` FK | Destino desta linha |
| `orderId` | `Char(36)` | Referência ao pedido |
| `payload` | `Json` | Snapshot renderizado na inserção `[09:52] Larissa` |
| `status` | `Enum` | `PENDING` / `PROCESSING` / `DELIVERED` / `FAILED` `[09:08] Diego` |
| `attempts` | `Int` | Tentativas já consumidas, de 0 a 5 `[09:17] Diego` |
| `nextAttemptAt` | `DateTime` | Quando o evento fica elegível de novo _(derivado do backoff)_ |
| `lastError` | `VarChar(500)?` | Motivo da última falha |
| `requestId` | `Char(36)?` | `req.id` da requisição que originou o evento _(derivado: correlação entre API e worker)_ |
| `createdAt` / `updatedAt` | `DateTime` | Ordenação do worker por `createdAt` `[09:12] Diego` |

Índices: `(status, nextAttemptAt)` e `createdAt` `[09:08] Diego`; `orderId` _(derivado: suporte a investigação por pedido)_.

> **Fan-out na inserção** _(derivado)_. Uma mudança de status gera **uma linha por endpoint assinante**, porque cada endpoint tem url, secret e `X-Webhook-Id` próprios `[09:44] Sofia`. O `eventId` é **o mesmo** em todas as linhas da mesma transição — ele identifica o evento, não a entrega — enquanto `id` identifica a linha. Isso preserva a semântica de *"único por evento"* `[09:25] Diego` sem impedir o fan-out. **Ponto a confirmar na revisão.**

### `webhook_deliveries` — histórico de tentativas

`id`, `outboxId`, `webhookEndpointId`, `attempt`, `responseStatus`, `responseBody` (truncado), `durationMs`, `success`, `createdAt`. Atende ao requisito de *"sucesso/falha, payload, response e tempo de resposta"* `[09:34] Marcos`. Índice em `(webhookEndpointId, createdAt desc)`.

### `webhook_dead_letter` — eventos mortos

`id`, `eventId`, `webhookEndpointId`, `payload`, `failureReason`, `attempts`, `createdAt`, `replayedAt?`, `replayedById?`. Guarda **payload, motivo da falha e timestamp** `[09:18] Diego`; os dois últimos campos registram o replay para auditoria `[09:36] Sofia`.

---

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox

Acontece inteiramente dentro do `prisma.$transaction` de `OrderService.changeStatus`, **após** a gravação do histórico e **antes** do commit.

1. A transação executa o que já faz hoje: valida a transição, ajusta estoque, atualiza `orders`, insere em `order_status_history`.
2. Com o mesmo `tx`, consulta os endpoints do customer do pedido que estejam `active` **e** cujo `subscribedStatuses` contenha o `toStatus`.
3. **Se não houver nenhum, nada é inserido** e a transação segue normalmente — o filtro é na inserção, não no envio `[09:34] Bruno`.
4. Gera um `eventId` (UUID) único para esta transição `[09:25] Diego`.
5. Renderiza o payload uma vez (snapshot) `[09:52] Larissa`.
6. Insere uma linha `PENDING` por endpoint assinante, com `attempts = 0` e `nextAttemptAt = now()`.
7. Commit. A partir daqui o evento existe e será entregue; se qualquer passo falhar, **rollback de tudo**, inclusive da mudança de status `[09:40] Bruno` / `[09:41] Diego`.

A chamada a partir do order service é uma função que **recebe o `tx` da transação corrente**, sem injetar o repository de webhooks no `OrderService` `[09:41] Bruno` / `[09:41] Diego`.

### 5.2 Processamento pelo worker

```mermaid
flowchart TD
    A["Tick a cada 2s"] --> B["SELECT ... WHERE status = PENDING<br/>AND nextAttemptAt <= now()<br/>ORDER BY createdAt ASC LIMIT N"]
    B --> C{"Há eventos?"}
    C -->|Não| A
    C -->|Sim| D["Marca lote como PROCESSING"]
    D --> E["Para cada evento:<br/>monta corpo, assina HMAC,<br/>POST com timeout 10s"]
    E --> F{"2xx?"}
    F -->|Sim| G["status = DELIVERED<br/>+ linha em webhook_deliveries"]
    F -->|Não / timeout| H["attempts++<br/>+ linha em webhook_deliveries"]
    H --> I{"attempts >= 5?"}
    I -->|Não| J["status = PENDING<br/>nextAttemptAt = now + backoff[attempts]"]
    I -->|Sim| K["status = FAILED<br/>+ insere em webhook_dead_letter"]
    G --> A
    J --> A
    K --> A
```

Detalhes de execução:

- **Intervalo fixo de 2 segundos** entre ciclos `[09:09] Diego`. O tick seguinte só começa após o anterior terminar _(derivado: evita sobreposição em um worker único)_.
- **Batch pequeno** `[09:08] Diego`, parametrizável por variável de ambiente, com padrão sugerido de 50 _(derivado)_.
- **Ordenação por `createdAt` ascendente**, o que entrega as transições de um mesmo pedido em ordem `[09:12] Diego`.
- **Processo único** — não há lock distribuído nesta fase `[09:12] Diego`. O estado `PROCESSING` existe para tornar visível um evento em voo e permitir recuperação após queda do processo _(derivado)_.
- **Recuperação de `PROCESSING` órfão** _(derivado)_: na inicialização, o worker devolve para `PENDING` as linhas que ficaram em `PROCESSING` de uma execução anterior. Como a garantia é at-least-once `[09:24] Diego`, reprocessar um evento possivelmente entregue é aceitável e coberto pela dedup do cliente.

### 5.3 Retry

| Tentativa | Espera até a próxima | Acumulado |
| --- | --- | --- |
| 1ª falha | 1 minuto | ~1 min |
| 2ª falha | 5 minutos | ~6 min |
| 3ª falha | 30 minutos | ~36 min |
| 4ª falha | 2 horas | ~2h36 |
| 5ª falha | — vai para DLQ | ~14h36 |

Progressão exata de `[09:17] Diego`, totalizando *"quase 15 horas entre primeira falha e última tentativa"*.

**O que conta como falha:** resposta fora da faixa `2xx`, erro de conexão/DNS/TLS, e **resposta que ultrapassa o timeout de 10 segundos** `[09:42] Diego`.

**O que não é retentado** _(derivado)_: falhas permanentes por configuração — payload acima de 64KB `[09:24] Larissa` ou endpoint inativo/removido entre a inserção e o envio. Vão direto para a DLQ, porque retentar não muda o resultado.

### 5.4 DLQ e replay

Na 5ª falha, o evento é marcado `FAILED` e copiado para `webhook_dead_letter` com payload, motivo e timestamp `[09:18] Diego`. A linha permanece na outbox como `FAILED` para rastreabilidade, e deixa de ser elegível ao polling _(derivado)_.

O replay `[09:35] Diego`:

1. Exige role `ADMIN`, via `requireRole('ADMIN')` `[09:36] Sofia` / `[09:36] Larissa`.
2. Insere **nova linha** na outbox como `PENDING`, com `attempts = 0`, **mantendo o `eventId` original** — a dedup do cliente continua funcionando `[09:25] Diego` _(derivado quanto à preservação do id)_.
3. Grava `replayedAt` e `replayedById` na linha da dead letter, atendendo ao requisito de auditoria `[09:36] Sofia`.
4. Emite log `webhook_dead_letter_replayed` com o id do usuário `[09:36] Sofia`.

### 5.5 Rotação de secret

1. Gera nova secret criptograficamente aleatória.
2. Move a atual para `previousSecret` e define `previousSecretExpiresAt = now() + 24h` `[09:21] Sofia`.
3. Devolve a nova secret **uma única vez** na resposta _(derivado do padrão de criação, `[09:31] Marcos`)_.
4. Durante a janela, os envios continuam assinados com a **secret nova**; a antiga permanece válida para que o cliente aceite o que já estiver em trânsito e conclua a migração dos sistemas dele `[09:21] Sofia`.
5. Expirado o prazo, os campos de secret anterior são limpos — *"Depois disso, a antiga morre"* `[09:21] Sofia`.

---

## 6. Contratos públicos

Prefixo da API: `/api/v1`, conforme o mount em `src/app.ts`. Todos os endpoints exigem `Authorization: Bearer <jwt>` via `authenticate` `[09:32] Marcos`. Erros saem no formato `{ "error": { "code", "message", "details?" } }`, produzido pelo error middleware existente `[09:29] Bruno`.

### 6.1 `POST /api/v1/customers/:customerId/webhooks`

Cria um endpoint de webhook. O `customerId` vem no path `[09:32] Larissa`.

**Request**

```json
{
  "url": "https://api.atlascomercial.com.br/webhooks/oms",
  "subscribedStatuses": ["SHIPPED", "DELIVERED"]
}
```

**Response `201 Created`** — a secret é gerada pela plataforma e devolvida **apenas aqui** `[09:31] Marcos`:

```json
{
  "id": "8f3c1e20-6b7a-4f2e-9d41-2c5b8a0e7d19",
  "customerId": "3a9f7c11-02de-4b88-91cf-6d2a4e5b7c80",
  "url": "https://api.atlascomercial.com.br/webhooks/oms",
  "subscribedStatuses": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "<secret gerada pela plataforma, exibida apenas nesta resposta>",
  "createdAt": "2026-12-26T13:04:22.118Z"
}
```

**Status codes:** `201` criado · `400` `WEBHOOK_INVALID_URL` (esquema não é `https`) ou `VALIDATION_ERROR` (schema Zod) · `401` sem token · `404` `NOT_FOUND` (customer inexistente) · `409` `WEBHOOK_DUPLICATE_URL`.

**Semântica:** a secret não é recuperável depois; cliente que a perder precisa rotacionar _(derivado)_.

### 6.2 `GET /api/v1/customers/:customerId/webhooks`

Lista os endpoints do customer `[09:33] Bruno`. Paginação no formato de `paginated()` em `src/shared/http/response.ts`.

**Response `200 OK`** — a secret **nunca** aparece em listagem ou detalhe _(derivado)_:

```json
{
  "data": [
    {
      "id": "8f3c1e20-6b7a-4f2e-9d41-2c5b8a0e7d19",
      "url": "https://api.atlascomercial.com.br/webhooks/oms",
      "subscribedStatuses": ["SHIPPED", "DELIVERED"],
      "active": true,
      "secretRotatedAt": null,
      "createdAt": "2026-12-26T13:04:22.118Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

**Status codes:** `200` · `400` `VALIDATION_ERROR` · `401` · `404` customer inexistente.

### 6.3 `PATCH /api/v1/webhooks/:id`

Edita url, lista de status e estado ativo `[09:33] Bruno` / `[09:21] Bruno`. Campos opcionais, aplicados parcialmente.

**Request**

```json
{ "subscribedStatuses": ["PAID", "SHIPPED", "DELIVERED"], "active": false }
```

**Response `200 OK`**

```json
{
  "id": "8f3c1e20-6b7a-4f2e-9d41-2c5b8a0e7d19",
  "url": "https://api.atlascomercial.com.br/webhooks/oms",
  "subscribedStatuses": ["PAID", "SHIPPED", "DELIVERED"],
  "active": false,
  "updatedAt": "2026-12-26T14:11:03.402Z"
}
```

**Status codes:** `200` · `400` `WEBHOOK_INVALID_URL` / `WEBHOOK_INVALID_STATUS_FILTER` / `VALIDATION_ERROR` · `401` · `404` `WEBHOOK_NOT_FOUND`.

**Semântica:** desativar não cancela eventos já na outbox; eles falham como permanentes no envio _(derivado, ver 5.3)_.

### 6.4 `DELETE /api/v1/webhooks/:id`

Remove o endpoint `[09:33] Bruno`.

**Response `204 No Content`**, sem corpo. **Status codes:** `204` · `401` · `404` `WEBHOOK_NOT_FOUND`.

### 6.5 `POST /api/v1/webhooks/:id/secret/rotate`

Rotaciona a secret com grace period de 24h `[09:21] Sofia`. Sem corpo de request.

**Response `200 OK`**

```json
{
  "id": "8f3c1e20-6b7a-4f2e-9d41-2c5b8a0e7d19",
  "secret": "<nova secret, exibida apenas nesta resposta>",
  "previousSecretExpiresAt": "2026-12-27T14:30:00.000Z"
}
```

**Status codes:** `200` · `401` · `404` `WEBHOOK_NOT_FOUND` · `409` `WEBHOOK_ROTATION_IN_PROGRESS` (já há grace period ativo) _(derivado)_.

### 6.6 `GET /api/v1/webhooks/:id/deliveries`

Histórico de entregas, com o caminho tal como pedido na reunião `[09:34] Marcos`. Query: `page`, `pageSize` (padrão 20, máx. 100, igual às demais listagens), `success` opcional.

**Response `200 OK`**

```json
{
  "data": [
    {
      "id": "c1d2e3f4-5a6b-4c7d-8e9f-0a1b2c3d4e5f",
      "eventId": "b7e4a9c2-1f3d-4a6b-8c9e-2d5f7a1b3c4d",
      "attempt": 2,
      "success": true,
      "responseStatus": 200,
      "responseBody": "{\"received\":true}",
      "durationMs": 342,
      "createdAt": "2026-12-26T13:04:26.771Z",
      "payload": {
        "event_id": "b7e4a9c2-1f3d-4a6b-8c9e-2d5f7a1b3c4d",
        "event_type": "order.status_changed",
        "timestamp": "2026-12-26T13:04:24.002Z",
        "order_id": "d4c3b2a1-9f8e-4d7c-6b5a-3e2f1a0b9c8d",
        "order_number": "ORD-000417",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "customer_id": "3a9f7c11-02de-4b88-91cf-6d2a4e5b7c80",
        "total_cents": 1899000
      }
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

**Status codes:** `200` · `401` · `404` `WEBHOOK_NOT_FOUND`.

**Semântica:** `responseBody` é truncado antes de persistir, para não armazenar resposta arbitrária de terceiro sem limite _(derivado)_.

### 6.7 `POST /api/v1/admin/webhooks/dead-letter/:id/replay`

Caminho exatamente como definido na reunião `[09:35] Diego`. Exige role `ADMIN` `[09:36] Sofia`. Sem corpo.

**Response `202 Accepted`**

```json
{
  "deadLetterId": "f0e9d8c7-6b5a-4938-2716-5d4c3b2a1f0e",
  "eventId": "b7e4a9c2-1f3d-4a6b-8c9e-2d5f7a1b3c4d",
  "requeuedOutboxId": "9a8b7c6d-5e4f-4a3b-2c1d-0e9f8a7b6c5d",
  "replayedAt": "2026-12-26T15:22:40.900Z"
}
```

**Status codes:** `202` reenfileirado · `401` · `403` `FORBIDDEN` (role insuficiente, erro já existente em `src/shared/errors/http-errors.ts`) · `404` `WEBHOOK_DEAD_LETTER_NOT_FOUND` · `409` `WEBHOOK_ALREADY_REPLAYED` _(derivado)_.

### 6.8 Contrato de saída — o POST que enviamos ao cliente

**Headers** `[09:44] Diego` / `[09:44] Sofia`:

| Header | Conteúdo |
| --- | --- |
| `Content-Type` | `application/json` |
| `X-Event-Id` | UUID do evento, chave de deduplicação do cliente `[09:25] Diego` |
| `X-Webhook-Id` | Id do cadastro que originou o envio `[09:44] Sofia` |
| `X-Signature` | HMAC-SHA256 do corpo, em hexadecimal, com a secret do endpoint `[09:20] Sofia` |
| `X-Timestamp` | Instante do envio, ISO 8601, para detecção de replay pelo cliente `[09:44] Diego` |

**Corpo** `[09:43] Diego` — sem `items`, deliberadamente:

```json
{
  "event_id": "b7e4a9c2-1f3d-4a6b-8c9e-2d5f7a1b3c4d",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-26T13:04:24.002Z",
  "order_id": "d4c3b2a1-9f8e-4d7c-6b5a-3e2f1a0b9c8d",
  "order_number": "ORD-000417",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "3a9f7c11-02de-4b88-91cf-6d2a4e5b7c80",
  "total_cents": 1899000
}
```

**Semântica para o cliente:**

- Responder `2xx` em até 10 segundos; acima disso tratamos como falha e retentamos `[09:42] Diego`.
- **Deduplicar por `event_id`** — a garantia é at-least-once `[09:24] Diego` / `[09:25] Diego`.
- Verificar `X-Signature` sobre o **corpo exato recebido**, sem reserializar _(derivado: reserializar quebra a verificação)_.
- O payload descreve o pedido **no instante da transição**, não o estado atual `[09:52] Larissa`. Para o estado atual, consultar `GET /api/v1/orders/:id` `[09:43] Diego`.
- Durante uma rotação, assinaturas feitas com a secret anterior permanecem válidas por 24h `[09:21] Sofia`.

---

## 7. Matriz de erros

Todos os códigos do módulo usam o prefixo `WEBHOOK_` `[09:29] Larissa` e as classes estendem `AppError` (`src/shared/errors/app-error.ts`), sendo traduzidos pelo `errorMiddleware` existente **sem nenhuma alteração nele** `[09:29] Bruno`.

| Código | HTTP | Classe base | Quando ocorre | Origem |
| --- | --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | `NotFoundError` | Endpoint de webhook inexistente | `[09:28] Bruno` |
| `WEBHOOK_INVALID_URL` | 400 | `BadRequestError` | URL não é `https` ou é malformada | `[09:23] Sofia` / `[09:28] Bruno` |
| `WEBHOOK_SECRET_REQUIRED` | 400 | `BadRequestError` | Operação que exige secret sem secret ativa | `[09:28] Bruno` |
| `WEBHOOK_INVALID_STATUS_FILTER` | 400 | `BadRequestError` | Lista de status vazia ou com valor fora de `OrderStatus` | _(derivado de `[09:33] Marcos`)_ |
| `WEBHOOK_DUPLICATE_URL` | 409 | `ConflictError` | Mesma URL já cadastrada e ativa para o customer | _(derivado)_ |
| `WEBHOOK_ROTATION_IN_PROGRESS` | 409 | `ConflictError` | Rotação pedida com grace period ainda ativo | _(derivado de `[09:21] Sofia`)_ |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | `UnprocessableEntityError` | Payload acima de 64KB — não envia, erra | `[09:23] Sofia` / `[09:24] Diego` |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | `NotFoundError` | Id de dead letter inexistente no replay | _(derivado de `[09:35] Diego`)_ |
| `WEBHOOK_ALREADY_REPLAYED` | 409 | `ConflictError` | Dead letter já reprocessada | _(derivado)_ |
| `WEBHOOK_DELIVERY_TIMEOUT` | — (worker) | `AppError` | Cliente não respondeu em 10s | `[09:42] Diego` |
| `WEBHOOK_DELIVERY_FAILED` | — (worker) | `AppError` | Resposta fora de `2xx` ou erro de conexão | _(derivado de `[09:15] Diego`)_ |
| `WEBHOOK_ENDPOINT_INACTIVE` | — (worker) | `AppError` | Endpoint desativado entre a inserção e o envio | _(derivado)_ |

Os dois últimos grupos (worker) não viram resposta HTTP: alimentam `lastError`, a linha de `webhook_deliveries` e o `failureReason` da dead letter.

**Erros reaproveitados, sem código novo:** `VALIDATION_ERROR` (schemas Zod, via `validate`), `UNAUTHORIZED` (sem token), `FORBIDDEN` (`requireRole`), `NOT_FOUND` (customer inexistente). Criar variantes `WEBHOOK_*` para esses casos duplicaria semântica já existente `[09:29] Bruno`.

---

## 8. Estratégias de resiliência

| Mecanismo | Configuração | Origem |
| --- | --- | --- |
| **Timeout de saída** | 10s por tentativa, via `AbortSignal.timeout()` no `fetch` nativo | `[09:42] Diego` |
| **Retry** | 5 tentativas, backoff 1m/5m/30m/2h/12h | `[09:17] Diego` |
| **Teto de payload** | 64KB verificados **no envio**; acima disso não envia e marca falha permanente | `[09:23] Sofia` / `[09:24] Diego` |
| **DLQ** | Tabela separada após a 5ª falha, com replay manual | `[09:18] Diego` |
| **Atomicidade** | Inserção dentro da transação; falha ao inserir derruba a transição | `[09:40] Bruno` |
| **Recuperação de queda do worker** | `PROCESSING` órfão volta a `PENDING` na inicialização | _(derivado)_ |
| **Shutdown gracioso** | `SIGINT`/`SIGTERM` terminam o ciclo corrente antes de sair, no mesmo padrão de `src/server.ts` | _(derivado)_ |

**Por que o teto de 64KB é verificado no envio e não na inserção** _(derivado)_: Sofia colocou o requisito em termos de envio — *"Se por algum motivo o evento tiver 500KB, a gente não envia"* `[09:23] Sofia`. Validar na inserção significaria que um payload anômalo **derrubaria a mudança de status do pedido**, já que a inserção é obrigatória dentro da transação `[09:41] Diego`. Verificar no envio isola a consequência: o evento vai para a DLQ sem retry e o fluxo de pedidos segue intacto. Como o payload não carrega `items` `[09:43] Diego`, o cenário é remoto — *"Nenhum evento nosso vai chegar perto disso"* `[09:24] Diego`.

**Fallback que não existe nesta fase:** não há notificação automática ao cliente nem ao time quando eventos chegam à DLQ. O e-mail foi adiado `[09:37] Larissa`, então a detecção depende inteiramente da observabilidade da seção 9.

---

## 9. Observabilidade

### Métricas

| Métrica | Tipo | Para que serve |
| --- | --- | --- |
| `webhook_outbox_pending_total` | gauge | Tamanho da fila; crescimento sustentado indica worker parado ou lento |
| `webhook_outbox_oldest_pending_age_seconds` | gauge | **SLI principal**: mede diretamente o objetivo de entrega abaixo de 10s `[09:02] Marcos` |
| `webhook_delivery_total{outcome}` | counter | Volume por desfecho: `success`, `failed`, `timeout` |
| `webhook_delivery_duration_ms` | histograma | Latência do endpoint do cliente; alimenta a discussão adiada de rate limiting `[09:39] Larissa` |
| `webhook_dead_letter_total` | counter | Eventos desistidos; sem alerta por e-mail, é o principal sinal de problema `[09:37] Larissa` |
| `webhook_worker_poll_cycle_duration_ms` | histograma | Se o ciclo passar de 2s, o intervalo real de polling degrada `[09:09] Diego` |

### Logs

Pino já existente (`src/shared/logger/index.ts`), com nomes de evento em snake_case seguindo a convenção do projeto (`server_started`, `http_request`) `[09:29] Bruno`:

`webhook_event_enqueued` · `webhook_delivery_attempted` · `webhook_delivery_succeeded` · `webhook_delivery_failed` · `webhook_event_dead_lettered` · `webhook_secret_rotated` · `webhook_dead_letter_replayed` (com `userId`, exigido para auditoria `[09:36] Sofia`) · `worker_started` · `worker_poll_cycle`.

Campos padrão em todo log do módulo: `eventId`, `webhookEndpointId`, `orderId`, `attempt`, `requestId`.

> **Risco verificado no código** _(derivado)_: a lista de redação do logger cobre `authorization`, `cookie`, `*.password`, `*.passwordHash`, `*.token` e `*.accessToken` — **mas não `*.secret` nem `*.signature`**. Logar um objeto de configuração de webhook hoje vazaria a secret em texto claro, exatamente o incidente que Diego relatou do lado do cliente `[09:22] Diego`. **Ação obrigatória:** acrescentar `*.secret`, `*.previousSecret` e `*.signature` a `redactPaths`. Item para a revisão de segurança `[09:46] Sofia`.

### Tracing

O projeto **não tem tracing distribuído** — nenhuma dependência de OpenTelemetry em `package.json`. O que existe é correlação por id de requisição: `request-logger.middleware.ts` gera ou aproveita `X-Request-Id`, popula `req.id` e devolve o header na resposta.

A estratégia desta fase é **estender essa correlação através da fronteira de processo** _(derivado)_: o `requestId` da requisição que causou a mudança de status é persistido na linha da outbox e reemitido em todos os logs do worker para aquele evento. Isso permite reconstruir a cadeia `PATCH /orders/:id/status` → inserção → tentativas → entrega ou DLQ a partir de um único id, sem introduzir dependência nova — coerente com [ADR-006](./adrs/ADR-006-reuso-dos-padroes-do-projeto.md). Tracing distribuído de verdade (OpenTelemetry, spans, propagação `traceparent`) fica como evolução, não como requisito desta entrega.

---

## 10. Integração com o sistema existente

Esta seção nomeia os pontos de contato reais com o código atual. **Apenas o primeiro item altera código existente**; todos os demais são reuso.

### 10.1 `src/modules/orders/order.service.ts` — **alteração obrigatória**

É a única mudança em código existente, e é a crítica `[09:40] Bruno`. O método `changeStatus` hoje executa, dentro de um único `prisma.$transaction`: `findUnique` do pedido, validação de transição, `debitStock`/`replenishStock`, `tx.order.update`, `tx.orderStatusHistory.create` e o reload com relações.

A extensão acrescenta um passo entre a criação do histórico e o reload: a chamada à função de publicação, **recebendo o mesmo `tx`** `[09:41] Bruno` / `[09:41] Diego`. Nada de injetar o repository de webhooks no `OrderService` — *"função pura recebendo o tx. Não precisa injetar repository inteiro"* `[09:41] Diego`. O `userId` que o método já recebe segue para o histórico; o `requestId` para correlação vem por parâmetro _(derivado)_.

Como a função roda dentro da transação, qualquer exceção nela aborta a transição inteira — comportamento desejado `[09:41] Diego`.

### 10.2 `src/modules/orders/order.status.ts` — leitura, sem alteração

A tabela de transições congelada e `canTransition` continuam sendo a autoridade sobre o que é uma mudança válida. O módulo de webhooks **não reimplementa** regra de status: os valores de `from_status` e `to_status` do payload são os que a transição já validou, e o `OrderStatus` do Prisma é a fonte do enum usado nos schemas Zod de assinatura de eventos _(mesmo padrão de `z.nativeEnum(OrderStatus)` já usado em `src/modules/orders/order.schemas.ts`)_.

### 10.3 `src/shared/errors/` — extensão por herança

`app-error.ts` define `AppError` com `statusCode`, `errorCode` e `details`; `http-errors.ts` traz `NotFoundError`, `BadRequestError`, `ConflictError` e `UnprocessableEntityError`, que são exatamente as bases da matriz da seção 7. As classes de webhook seguem o padrão de `InvalidStatusTransitionError` e `InsufficientStockError`: subclasse que fixa mensagem, código e `details` `[09:28] Bruno`. Nenhum arquivo existente é editado — só se acrescentam classes novas no módulo.

### 10.4 `src/middlewares/error.middleware.ts` — reuso sem tocar

O middleware já traduz qualquer `AppError` para `{ error: { code, message, details? } }` usando os campos da própria classe, e também trata `ZodError` e os códigos Prisma `P2002`/`P2025`. Por isso todos os erros `WEBHOOK_*` são atendidos **sem uma linha de alteração** `[09:29] Bruno`. O worker, por não ser Express, precisa do seu próprio tratamento no topo do loop, reaproveitando as mesmas classes e o logger.

### 10.5 `src/middlewares/auth.middleware.ts` — reuso direto

`authenticate` valida o bearer e popula `req.user` com `{ id, email, role }`; `requireRole('ADMIN')` é aplicado **apenas** na rota de replay `[09:36] Sofia` / `[09:36] Larissa`. O `req.user.id` é o que fica gravado em `replayedById` para auditoria `[09:36] Sofia`. O CRUD de configuração usa somente `authenticate`, sem restrição de role nesta fase `[09:37] Sofia`.

### 10.6 `src/middlewares/validate.middleware.ts` e padrão `*.schemas.ts` — reuso direto

`validate({ body, params, query })` já converte falha de schema em `ValidationError`. É nele que mora a recusa de URL `http`, como Sofia definiu — *"é só uma validação no schema Zod"* `[09:23] Sofia`. Os schemas do módulo seguem o formato de `src/modules/orders/order.schemas.ts`, inclusive derivando os tipos de entrada por `z.infer`.

### 10.7 `src/app.ts` e `src/routes/index.ts` — registro do módulo

`buildControllers(prisma)` ganha a fiação `WebhookRepository → WebhookService → WebhookController`, no mesmo estilo manual e explícito dos cinco módulos atuais, e o tipo `Controllers` ganha a entrada correspondente. Em `buildApiRouter`, somam-se os mounts das rotas de webhook — as aninhadas em customer usam `Router({ mergeParams: true })` para enxergar `:customerId` _(derivado)_. Nenhuma rota existente muda.

### 10.8 `src/shared/logger/index.ts` e `src/shared/http/response.ts` — reuso, com um ajuste

O logger é reaproveitado sem nova dependência `[09:29] Bruno`, **com a adição obrigatória de `*.secret`, `*.previousSecret` e `*.signature` à lista de redação** (ver seção 9) — é a segunda e última alteração em código existente. As listagens usam `paginated()`, mantendo o formato `{ data, pagination }` de toda a API.

### 10.9 `prisma/schema.prisma` e `src/config/database.ts` — extensão

Quatro modelos novos, com `@@map` em snake_case e `@db.Char(36)` nos ids, seguindo o padrão de `Order` e `OrderStatusHistory`. `src/config/database.ts` continua exportando o client usado pela API; o worker instancia o **seu próprio** `PrismaClient`, porque o client é por processo `[09:30] Bruno`.

### 10.10 `tests/setup.ts` — impacto nos testes

O setup limpa as tabelas com `deleteMany` em `beforeEach`, em ordem que respeita as dependências de chave estrangeira. As quatro tabelas novas precisam entrar nessa limpeza, **antes** de `order` e `customer` _(derivado)_. Sem isso, os testes existentes passam a falhar por violação de FK — é a armadilha mais provável da implementação.

---

## 11. Dependências e compatibilidade

- **Nenhuma dependência nova.** HMAC-SHA256 vem do `crypto` nativo; a chamada HTTP usa o `fetch` nativo do Node (>= 20, já exigido pelo projeto) com `AbortSignal.timeout()`; UUID usa o pacote `uuid` já presente; validação usa o Zod já presente `[09:30] Larissa`.
- **Mesma stack de dados:** Prisma 5.22 e MySQL 8, mesma `DATABASE_URL`, instância de client separada no worker `[09:30] Bruno`.
- **ESM:** o projeto é `"type": "module"`, então todos os imports relativos do módulo novo carregam a extensão `.js`.
- **Compatibilidade de API:** nenhuma rota, payload ou código de erro existente muda. A feature é puramente aditiva do ponto de vista de contrato.
- **Compatibilidade de dados:** as quatro tabelas são novas e a única FK para tabelas existentes é `webhook_endpoints.customerId` → `customers.id`. Nenhuma tabela existente é alterada.
- **Ordem de implantação** _(derivado)_: migration → API → worker. A API pode rodar antes do worker: eventos se acumulam como `PENDING` e são entregues quando o worker sobe, sem perda.
- **Build:** `tsconfig.build.json` compila `src/` para `dist/`, então a entry-point do worker vira `dist/worker.js` e o script de produção o executa no mesmo padrão de `npm start`.

---

## 12. Critérios de aceite técnicos

- [ ] Em uma transição que interessa a algum endpoint ativo, a linha da outbox é criada **na mesma transação**; forçar erro na inserção faz `orders`, `order_status_history` e `stockQuantity` **todos** voltarem ao estado anterior `[09:40] Bruno`
- [ ] Transição cujo `toStatus` não é assinado por nenhum endpoint ativo do customer **não gera linha** `[09:34] Bruno`
- [ ] O `payload` persistido é idêntico ao corpo enviado, byte a byte, inclusive após retry e replay `[09:52] Larissa`
- [ ] Dois endpoints do mesmo customer assinando o mesmo status recebem **duas entregas com o mesmo `event_id`** e `X-Webhook-Id` distintos (ver seção 4) _(derivado)_
- [ ] `X-Signature` confere com `HMAC-SHA256(corpo, secret_do_endpoint)` em hexadecimal `[09:20] Sofia`
- [ ] Durante o grace period, assinatura verificada com a secret anterior é aceita; após 24h, não `[09:21] Sofia`
- [ ] URL `http` é rejeitada com `WEBHOOK_INVALID_URL` na criação e na edição `[09:23] Sofia`
- [ ] Cliente que responde após 10s é contabilizado como falha, não como sucesso `[09:42] Diego`
- [ ] Os intervalos de retry são 1m, 5m, 30m, 2h e 12h, e a 5ª falha grava em `webhook_dead_letter` com payload e motivo `[09:17] Diego` / `[09:18] Diego`
- [ ] Replay sem role `ADMIN` retorna `403`; com `ADMIN`, cria linha `PENDING` com o `eventId` original e grava `replayedById` `[09:36] Sofia`
- [ ] Matar o worker no meio de um lote e reiniciá-lo não perde evento: `PROCESSING` órfão volta a `PENDING` _(derivado)_
- [ ] Nenhum log contém secret ou assinatura em texto claro, com a lista de redação ampliada (seção 9) _(derivado)_
- [ ] `src/middlewares/error.middleware.ts` **não foi alterado** e ainda assim todos os `WEBHOOK_*` saem no formato padrão `[09:29] Bruno`
- [ ] A suíte de testes existente continua verde após a inclusão das novas tabelas na limpeza de `tests/setup.ts` _(derivado)_
- [ ] `npm run lint` e `npm run build` passam sem erro

---

## 13. Riscos e mitigação (nível técnico)

O registro de riscos de produto está no [PRD](./PRD.md#10-riscos-e-mitigação). Aqui ficam apenas os que se materializam na implementação.

| Risco | Mitigação |
| --- | --- |
| **FK das novas tabelas quebra a suíte existente**, por ordem de `deleteMany` em `tests/setup.ts` | Incluir as quatro tabelas antes de `order`/`customer` e rodar a suíte completa já no primeiro commit de schema (seção 10.10) |
| **Secret vazada em log**, já que a lista de redação atual não cobre `*.secret` | Ampliar `redactPaths` e cobrir com teste que serializa um endpoint e verifica a ausência da secret (seção 9) |
| **Consulta de configuração dentro da transação quente** aumenta o tempo da transação de pedidos | Índice em `(customerId, active)`; a consulta é por chave indexada e retorna poucas linhas (seção 4) |
| **Worker reprocessa lote inteiro após queda**, gerando duplicidade em massa | Marcação `PROCESSING` por lote com recuperação na inicialização; duplicidade é coberta pela dedup via `X-Event-Id` `[09:25] Diego` |
| **Verificação de assinatura falha no cliente por reserialização** do corpo | Documentar no portal que a verificação é sobre o corpo bruto `[09:40] Marcos`; manter a serialização do payload estável por ser snapshot `[09:52] Larissa` |
| **Crescimento da outbox sem arquivamento** `[09:08] Diego` | Fora do escopo; mitigado nesta fase por índices e pela métrica `webhook_outbox_pending_total` (seção 9) |
| **Worker morto sem ninguém perceber**, dado que não há alerta `[09:37] Larissa` | `webhook_outbox_oldest_pending_age_seconds` como SLI de alarme; é o indicador que cruza o limite de 10s antes de o cliente notar |
