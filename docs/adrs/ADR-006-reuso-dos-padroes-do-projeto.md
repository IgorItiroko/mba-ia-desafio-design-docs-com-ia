# ADR-006 — Reuso dos padrões existentes do projeto no módulo de webhooks

| Campo | Valor |
| --- | --- |
| **Status** | Aceito |
| **Data** | 2026-12-26 |
| **Decisores** | Larissa (Tech Lead), Bruno (Eng. Pleno, Pedidos) |
| **Consultados** | Diego (Eng. Sênior, Plataforma), Sofia (Eng. Segurança) |
| **Decisões relacionadas** | [ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md), [ADR-003](./ADR-003-retry-com-backoff-e-dlq.md), [ADR-004](./ADR-004-hmac-sha256-com-secret-por-endpoint.md) |

> Este é o ADR que ancora a feature no código existente. Todos os caminhos citados abaixo foram verificados no repositório.

## Contexto

A feature introduz um domínio novo (webhooks), um processo novo (o worker, [ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md)) e um tipo de operação que a aplicação nunca fez (chamada HTTP de saída). Era legítimo perguntar se isso justifica convenções próprias.

A codebase, porém, tem um padrão explícito e uniforme, que Bruno trouxe para a mesa:

> "A gente tem um padrão claro na codebase. Cada domínio é um módulo em src/modules com controller, service, repository, routes e schemas. Webhook vai seguir igual." `[09:27] Bruno`

O que já existe e é diretamente reaproveitável:

| Peça existente | Onde | O que oferece |
| --- | --- | --- |
| `AppError` | `src/shared/errors/app-error.ts` | Erro com `statusCode`, `errorCode` e `details` opcional |
| Subclasses de erro | `src/shared/errors/http-errors.ts` | `NotFoundError`, `ConflictError`, `UnprocessableEntityError`, `InvalidStatusTransitionError`, `InsufficientStockError` e outras, todas estendendo `AppError` |
| `errorMiddleware` | `src/middlewares/error.middleware.ts` | Ponto único de tradução para `{ error: { code, message, details? } }`; já trata `AppError`, `ZodError` e os códigos Prisma `P2002`/`P2025` |
| Logger Pino | `src/shared/logger/index.ts` | Logs estruturados com redação de `authorization`, `*.password`, `*.token` e afins |
| `authenticate` / `requireRole` | `src/middlewares/auth.middleware.ts` | JWT bearer com `{ sub, email, role }` em `req.user` e gate por `ADMIN`/`OPERATOR` |
| `validate` | `src/middlewares/validate.middleware.ts` | Validação de `body`, `query` e `params` por schema Zod |
| DI manual | `src/app.ts` (`buildControllers`) | Fiação explícita `Repository → Service → Controller`, sem container |
| Shape de módulo | `src/modules/orders/`, `src/modules/products/` etc. | Cinco arquivos por domínio: `*.routes.ts`, `*.schemas.ts`, `*.controller.ts`, `*.service.ts`, `*.repository.ts` |
| Convenção de ids | `prisma/schema.prisma` | UUID em `@db.Char(36)` em todos os modelos |

Bruno também trouxe o padrão de códigos de erro já em uso — `INSUFFICIENT_STOCK`, `INVALID_STATUS_TRANSITION` — e propôs seguir igual para webhooks `[09:28] Bruno`.

## Decisão

**Reuso máximo do que já existe.** Larissa fechou nestes termos:

> "Decisão: reuso máximo do que já existe. AppError, Pino, error middleware, padrão de módulos, padrão de schemas Zod, padrão de códigos de erro. Webhook fica como módulo igual aos outros." `[09:30] Larissa`

Em concreto:

1. **Módulo igual aos outros.** Criar `src/modules/webhooks/` com controller, service, repository, routes e schemas `[09:27] Bruno`.
2. **Worker como entry-point separada, lógica dentro do módulo.** A entry-point a criar em `src/worker.ts` apenas inicializa; o processamento vive em um arquivo do próprio módulo, do tipo `webhook.worker.ts` ou `webhook.processor.ts` `[09:28] Bruno`.
3. **Erros estendendo `AppError`, com prefixo `WEBHOOK_`** em todos os códigos do módulo — `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED` e os demais `[09:28] Bruno`. Larissa padronizou: *"Prefixo WEBHOOK_ pra tudo do módulo."* `[09:29] Larissa`
4. **Nada novo de logging.** O Pino já está no projeto inteiro e não se acrescenta nada `[09:29] Bruno`.
5. **Error middleware intocado.** Como ele já trata `AppError`, Zod e Prisma, os erros de webhook são capturados *"sem precisar mudar nada"* `[09:29] Bruno`. Novas famílias de erro entram estendendo `AppError`, não editando o middleware.
6. **Validação com Zod**, no mesmo formato dos `*.schemas.ts` existentes — é lá que mora, por exemplo, a recusa de URL `http` `[09:23] Sofia` / `[09:30] Larissa`.
7. **Autorização reaproveitando `requireRole`** para o endpoint de replay restrito a `ADMIN` `[09:36] Larissa`.
8. **UUID como id** em todas as tabelas novas, *"segue o padrão do resto do projeto. Tudo é uuid"* `[09:51] Larissa`.
9. **`PrismaClient` próprio no worker**, mesma `DATABASE_URL` — o client é por processo `[09:30] Bruno`, e a infraestrutura de conexão já existe `[09:29] Diego`.

## Alternativas consideradas

### A1 — Tratar os erros de webhook dentro do error middleware (descartada)

Acrescentar ramos no `errorMiddleware` para os casos do módulo novo.

- **Por que foi descartada:** desnecessário por construção — o middleware já resolve qualquer `AppError` pelo `statusCode` e `errorCode` que a própria classe carrega `[09:29] Bruno`. Mexer nele criaria acoplamento entre o ponto central de tradução de erros e um módulo específico.
- **Trade-off que motivou o descarte:** permitiria formatos de resposta sob medida para webhooks, ao custo de transformar o middleware em um `switch` que cresce a cada módulo novo — exatamente o que a hierarquia de `AppError` existe para evitar.

### A2 — Convenções próprias para o módulo de webhooks (descartada)

Aproveitar o domínio novo para adotar outro estilo — por exemplo, erros com formato próprio, logger dedicado ou organização de arquivos diferente.

- **Por que foi descartada:** a reunião converge em direção oposta, com Bruno propondo seguir o padrão `[09:27] Bruno` e Larissa consolidando em "módulo igual aos outros" `[09:30] Larissa`.
- **Trade-off que motivou o descarte:** liberdade para modelar o domínio sem as restrições atuais (notadamente DI manual e ausência de abstração de job), ao custo de duas convenções coexistindo na mesma base — pior legibilidade, revisão mais cara e nenhum ganho funcional.

### A3 — Introduzir uma biblioteca de fila/job (BullMQ, Agenda ou similar) (descartada)

- **Por que foi descartada:** está coberta pela recusa de infraestrutura nova em [ADR-001](./ADR-001-padrao-outbox-no-mysql.md) — as opções dessa categoria dependem de Redis, e *"subir Redis Cluster pra isso é overengineering"* `[09:07] Diego`. Diego reforçou no bloco de padrões que a infraestrutura compartilhada já existente (pool do Prisma) é o que se usa `[09:29] Diego`.
- **Trade-off que motivou o descarte:** retry, agendamento e DLQ viriam prontos da biblioteca, ao custo de uma dependência de runtime externa e de perder a atomicidade entre mudança de status e registro do evento, que é a propriedade central do outbox.

## Consequências

### Positivas

- **Curva de entrada próxima de zero.** Quem conhece `src/modules/orders/` sabe navegar `src/modules/webhooks/` no primeiro dia.
- **O error middleware não precisa de alteração alguma.** Basta que as novas classes estendam `AppError` para que as respostas saiam no formato `{ error: { code, message, details? } }` já usado pela API inteira `[09:29] Bruno`.
- **Códigos de erro previsíveis para os clientes.** O prefixo `WEBHOOK_` segue a mesma gramática de `INSUFFICIENT_STOCK` e `INVALID_STATUS_TRANSITION`, então a API não fica com dois dialetos `[09:28] Bruno` / `[09:29] Larissa`.
- **Nenhuma dependência nova.** HMAC-SHA256 vem do `crypto` nativo, o logging vem do Pino que já existe e a persistência vem do Prisma que já está configurado `[09:29] Bruno` / `[09:29] Diego`.
- **Segurança por herança.** A redação de campos sensíveis do logger existente vale automaticamente para os logs do módulo, o que importa num domínio que manipula secrets ([ADR-004](./ADR-004-hmac-sha256-com-secret-por-endpoint.md)).
- **Autorização sem código novo.** O gate de `ADMIN` no replay é o `requireRole` existente `[09:36] Larissa`.
- **Revisão mais barata.** O revisor avalia a lógica de webhook, não convenções inéditas — relevante porque há um gate formal de segurança antes do deploy `[09:46] Sofia`.

### Negativas

- **A feature herda as limitações atuais do projeto.** A DI manual em `buildControllers` (`src/app.ts`) cresce a cada módulo, e o ESM do projeto exige a extensão `.js` nos imports relativos — atrito conhecido, agora estendido a mais um domínio.
- **Não há abstração de job ou scheduler na casa.** O padrão de módulos foi desenhado para o ciclo requisição-resposta; o worker é o primeiro processo de background, então parte da sua estrutura (loop, shutdown, backoff) não tem precedente para copiar e será inventada aqui.
- **O repository é "só queries Prisma" por convenção**, o que deixa sem lugar óbvio a parte do módulo que não é persistência nem regra de negócio: o cliente HTTP de saída. A decisão de onde ele mora fica para o FDD.
- **Alinhamento depende de disciplina, não de ferramenta.** Nada impede, tecnicamente, um código de erro sem o prefixo `WEBHOOK_` ou um log fora do padrão; a garantia é revisão de código.
- **Reuso do error middleware cobre a API, não o worker.** O middleware é Express; o processo do worker precisa do seu próprio tratamento de erro no topo do loop, reaproveitando apenas o logger e as classes de erro.

### Trade-off explícito

Trocamos **liberdade de desenho no módulo novo** por **consistência e velocidade**. O custo concreto é que a feature nasce acoplada a convenções que não foram pensadas para processos de background, e o worker vai ter de preencher essas lacunas sem precedente interno. O ganho é que todo o resto — erros, logs, validação, autorização, persistência, formato de resposta — já está resolvido e revisado, o que é o que torna a estimativa de três sprints plausível `[09:46] Larissa`.
