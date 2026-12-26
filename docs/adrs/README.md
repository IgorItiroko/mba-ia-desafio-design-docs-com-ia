# Architectural Decision Records

Este diretório armazena os ADRs (Architecture Decision Records) do Sistema de Webhooks de Notificação de Pedidos.

Cada arquivo registra **uma decisão fechada**, no formato MADR, com as seções Status, Contexto, Decisão, Alternativas consideradas e Consequências (positivas, negativas e trade-off explícito). Nomenclatura: `ADR-NNN-titulo-em-kebab-case.md`, numerados na ordem em que as decisões foram fechadas na reunião técnica (`TRANSCRICAO.md`).

ADR registra decisão tomada: não se reescreve o conteúdo de um ADR aceito. Quando uma decisão muda, cria-se um novo ADR e o anterior passa a `Substituído por ADR-NNN`.

## Índice

| ADR | Decisão | Status |
| --- | --- | --- |
| [ADR-001](./ADR-001-padrao-outbox-no-mysql.md) | Padrão outbox no MySQL, escrito na mesma transação da mudança de status | Aceito |
| [ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md) | Worker em processo separado, com polling de 2 segundos | Aceito |
| [ADR-003](./ADR-003-retry-com-backoff-e-dlq.md) | Retry com backoff exponencial (5 tentativas) e DLQ em tabela separada | Aceito |
| [ADR-004](./ADR-004-hmac-sha256-com-secret-por-endpoint.md) | Autenticação por HMAC-SHA256 com secret única por endpoint | Aceito |
| [ADR-005](./ADR-005-entrega-at-least-once-com-event-id.md) | Entrega at-least-once com idempotência por `X-Event-Id` | Aceito |
| [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões existentes do projeto no módulo de webhooks | Aceito |
| [ADR-007](./ADR-007-payload-snapshot-na-insercao.md) | Payload renderizado como snapshot no momento da inserção na outbox | Aceito |

## O que deliberadamente não virou ADR

Nem toda definição técnica da reunião é decisão arquitetural. Os itens abaixo foram discutidos e fechados, mas vivem como requisito não funcional ou contrato no [FDD](../FDD.md):

- **Timeout de 10s na chamada HTTP** e **limite de 64KB de payload** — a própria Tech Lead classificou como requisito não funcional, não decisão arquitetural separada `[09:24] Larissa`
- **`https` obrigatório na URL do webhook** — *"nem é decisão arquitetural, é só uma validação no schema Zod"* `[09:23] Sofia`
- **Formato do payload e lista de headers de envio** — contrato de implementação `[09:43] Diego` / `[09:44] Diego`
- **UUID como tipo de id** — seguir convenção já existente no schema, absorvido pelo [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md) `[09:51] Larissa`
- **Filtro de status aplicado na inserção da outbox** — fechado em reunião `[09:34] Bruno`, registrado como consequência de modelagem no [ADR-001](./ADR-001-padrao-outbox-no-mysql.md) e detalhado no FDD

## Rastreabilidade

Toda afirmação dos ADRs tem origem em um timestamp de `TRANSCRICAO.md` ou em um caminho real do código. Alternativas que não foram levantadas na reunião, mas que um revisor esperaria ver avaliadas, estão marcadas como **"alternativa plausível, não discutida na reunião"** — nunca atribuídas a um participante. O mapa completo está em [`docs/TRACKER.md`](../TRACKER.md).
