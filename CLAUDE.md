# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is **not** a feature-development repo. It is an MBA challenge (`mba-ia-desafio-design-docs-com-ia`) whose deliverable is **purely documentation**: a design-doc package (PRD, RFC, FDD, 5–8 ADRs, traceability Tracker, process README) for a *Order Webhook Notification System* feature that does not exist in the code.

Two inputs are the only permitted sources of truth:

- `TRANSCRICAO.md` — verbatim transcript of a 55-minute technical meeting, `[hh:mm] Nome: fala` format, 5 participants (Larissa/Tech Lead, Marcos/PM, Bruno/Eng. Pleno, Diego/Eng. Sênior, Sofia/Eng. Segurança). Must not be modified.
- `src/`, `prisma/`, `tests/` — a working Order Management System API, used as architectural reference.

**Nothing in the docs may be invented.** Every requirement, decision, or constraint must be traceable to a transcript timestamp or a real file path. If a `docs/TRACKER.md` row cannot be given a source, the item is a hallucination and must be removed.

**Do not modify `src/`, `prisma/`, `tests/`, or config files.** The code is context only. The only files to write are `README.md` and everything under `docs/`.

Note: `README.md` no longer holds the challenge statement — it was replaced by the process documentation the challenge itself asks for (requirement 6). The original statement, including the **full acceptance-criteria checklist the deliverable is graded against**, is preserved in git: `git show e7f6311:README.md`. `TRANSCRICAO.md` is present in the working tree and must stay unmodified.

### Document boundaries

Each document operates at a distinct altitude; duplicated content between them is a signal something is in the wrong file.

| Doc | Answers | Altitude |
| --- | --- | --- |
| `docs/PRD.md` | why & what (problem, scope, metrics) | product |
| `docs/RFC.md` | what we propose, what's still open (2–4 pages, concise) | architecture |
| `docs/adrs/ADR-NNN-kebab-case.md` | why exactly this decision (MADR format) | single decision |
| `docs/FDD.md` | how to build it, in detail | implementation |
| `docs/TRACKER.md` | where each item came from | cross-cutting |

The FDD requires a mandatory **"Integração com o sistema existente"** section naming at least 4 real code paths, and an error matrix using `WEBHOOK_*` codes. Suggested production order: ADRs → RFC → FDD → PRD → Tracker → README.

## Commands

```bash
docker compose up -d          # MySQL 8 on :3306 (reads MYSQL_* from .env)
cp .env.example .env          # then set DATABASE_URL / JWT_SECRET
npm run db:migrate            # prisma migrate dev
npm run db:seed
npm run dev                   # tsx watch, loads .env via --env-file
npm run build && npm start    # tsc -p tsconfig.build.json → dist/
npm run lint                  # eslint . --ext .ts
npm run format                # prettier --write .
npm test                      # vitest run
npx vitest run tests/orders.test.ts                       # single file
npx vitest run tests/orders.test.ts -t 'transition name'   # single test
```

Tests hit a **real MySQL database** — `tests/setup.ts` clears every table in `beforeEach` with a sequence of `deleteMany` calls ordered to respect foreign keys (history → items → orders → sequence → products → customers → users), **not** `TRUNCATE`. Any new table must be added to that sequence in FK-safe order. The DB must be up and migrated, and never point `DATABASE_URL` at anything you care about. Vitest runs single-fork, no file parallelism, for this reason. `globals: false`, so `describe`/`it`/`expect` are imported explicitly from `vitest`.

## Architecture of the reference OMS

Express 4 + TypeScript ESM (`"type": "module"`, so **relative imports carry `.js` extensions**) + Prisma/MySQL. Node ≥ 20.

Dependency injection is manual and explicit — no container. `buildControllers(prisma)` in `src/app.ts` wires `Repository → Service → Controller` for every module, and `buildApp({ prisma })` returns a bare `Express` app. `src/server.ts` only adds `listen` + SIGINT/SIGTERM shutdown, which is why tests can construct the app in-process via `getTestApp()`.

Each module under `src/modules/<name>/` follows the same five-file shape:

- `*.routes.ts` — `buildXRouter(controller)`, composes `authenticate`, `requireRole('ADMIN')`, `validate({ body, query, params })`
- `*.schemas.ts` — Zod schemas, also the source of request types via `z.infer`
- `*.controller.ts` — arrow-function `RequestHandler` properties, `try/catch` → `next(err)`, no business logic
- `*.service.ts` — business rules, throws `AppError` subclasses; owns `prisma.$transaction` when multi-table
- `*.repository.ts` — only Prisma queries; returns `{ items, total }` for listings

Cross-cutting pieces:

- **Errors** (`src/shared/errors/`): `AppError` carries `statusCode` + `errorCode` + optional `details`. Subclasses in `http-errors.ts` (`NotFoundError`, `ConflictError`, `InvalidStatusTransitionError`, `InsufficientStockError`, …). `errorMiddleware` is the single translation point to `{ error: { code, message, details? } }`, and also maps `ZodError` and Prisma `P2002`/`P2025`. New error families extend `AppError` rather than touching the middleware.
- **Auth** (`src/middlewares/auth.middleware.ts`): JWT bearer, payload `{ sub, email, role }` hydrated onto `req.user`; `requireRole(...roles)` gates by `ADMIN` / `OPERATOR`.
- **Logging** (`src/shared/logger/index.ts`): Pino with redaction of exactly `req.headers.authorization`, `req.headers.cookie`, `*.password`, `*.passwordHash`, `*.token`, `*.accessToken` — note that `*.secret` and `*.signature` are **not** covered, which matters for any feature handling shared secrets. Event names are snake_case (`server_started`, `http_request`). `request-logger.middleware.ts` assigns `req.id` from `X-Request-Id` or a fresh UUID and echoes it back on the response.
- **Responses**: pagination via `paginated(data, page, pageSize, total)` from `src/shared/http/response.ts`; money is always integer cents.

### Order lifecycle — the part the webhook feature hooks into

`src/modules/orders/order.status.ts` holds the state machine as a frozen transition table (`PENDING → PAID|CANCELLED`, `PAID → PROCESSING|CANCELLED`, `PROCESSING → SHIPPED|CANCELLED`, `SHIPPED → DELIVERED`; `DELIVERED`/`CANCELLED` terminal) plus the stock-side predicates `shouldDebitStock` (only `PENDING→PAID`) and `shouldReplenishStock` (`PAID|PROCESSING → CANCELLED`).

`OrderService.changeStatus` (`src/modules/orders/order.service.ts`) runs the whole transition inside one `prisma.$transaction`: load order → validate transition → debit/replenish stock → update status → append an `OrderStatusHistory` row → reload with relations. This transaction is the natural insertion point for an outbox write, and `OrderStatusHistory` is the existing audit precedent. `OrderNumberSequence` is upserted inside the same transaction to mint `ORD-NNNNNN` numbers.

The application deliberately has **no events, queues, message broker, or outbound HTTP** anywhere. That vacuum is the feature's subject matter — do not treat its absence as a gap to fill in code.
