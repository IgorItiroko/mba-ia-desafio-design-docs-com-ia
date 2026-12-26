# ADR-005 — Garantia de entrega at-least-once com idempotência por `X-Event-Id`

| Campo | Valor |
| --- | --- |
| **Status** | Aceito |
| **Data** | 2026-12-26 |
| **Decisores** | Diego (Eng. Sênior, Plataforma), Larissa (Tech Lead) |
| **Consultados** | Sofia (Eng. Segurança), Bruno (Eng. Pleno, Pedidos), Marcos (PM) |
| **Decisões relacionadas** | [ADR-001](./ADR-001-padrao-outbox-no-mysql.md), [ADR-003](./ADR-003-retry-com-backoff-e-dlq.md), [ADR-004](./ADR-004-hmac-sha256-com-secret-por-endpoint.md) |

## Contexto

O outbox com retry ([ADR-001](./ADR-001-padrao-outbox-no-mysql.md), [ADR-003](./ADR-003-retry-com-backoff-e-dlq.md)) torna a duplicidade inevitável: entre o cliente processar a requisição e nós registrarmos o resultado existe uma janela — timeout de rede, resposta perdida, worker reiniciado após o envio e antes da marcação — em que a entrega aconteceu mas consta como falha. A tentativa seguinte entrega de novo.

Diego nomeou a consequência antes que virasse surpresa:

> "Voltando à entrega: a gente vai garantir at-least-once. Pode acontecer de o cliente receber o mesmo evento duas vezes. Ele tem que estar preparado." `[09:24] Diego`

Bruno perguntou o essencial: *"E como ele diferencia?"* `[09:25] Bruno`. Sem um identificador estável por evento, o cliente não tem como saber se o POST que acabou de chegar é um evento novo ou a repetição de um já processado — dois pedidos distintos podem gerar transições idênticas, e a mesma transição pode ser reenviada.

Sofia registrou a objeção legítima: *"Isso joga responsabilidade pro cliente."* `[09:25] Sofia`

## Decisão

A garantia de entrega é **at-least-once**, e a deduplicação é feita **pelo cliente**, a partir de um identificador único por evento.

- **`event_id`** é um **UUID gerado no momento em que o evento entra na outbox** `[09:25] Diego`, e é, portanto, estável entre todas as tentativas de entrega do mesmo evento — inclusive após replay a partir da DLQ.
- Ele vai no corpo do payload e também no header **`X-Event-Id`** `[09:25] Diego` / `[09:44] Diego`.
- O cliente deduplica pelo `event_id` do lado dele `[09:25] Diego`.

A justificativa para não perseguir exactly-once:

> "Joga, mas é o padrão de mercado. Stripe faz assim, GitHub faz assim. Garantir exactly-once exigiria coordenação dos dois lados e fica muito mais complexo. At-least-once com event_id resolve 99% dos casos." `[09:25] Diego`

A objeção de Sofia foi endereçada por via de produto, não de engenharia: Marcos assumiu documentar a semântica de forma destacada no portal do desenvolvedor `[09:26] Marcos`. Larissa fechou a decisão `[09:26] Larissa` e a repetiu no resumo final da reunião `[09:48] Larissa`.

O id em formato UUID segue o padrão do resto do schema `[09:51] Larissa`.

## Alternativas consideradas

### A1 — Garantir exactly-once (descartada)

Assegurar que cada evento chegue exatamente uma vez ao cliente.

- **Por que foi descartada:** *"Garantir exactly-once exigiria coordenação dos dois lados e fica muito mais complexo."* `[09:25] Diego`. Na prática, exigiria um protocolo de confirmação em duas fases com o endpoint do cliente — algo que nenhum cliente de webhook implementa.
- **Trade-off que motivou o descarte:** eliminaria por completo a necessidade de dedup no cliente, ao custo de um protocolo que os clientes-alvo não suportam e que transformaria uma integração simples (receber um POST) em uma conversa com estado. O custo recai sobre os dois lados, e o benefício é marginal frente a dedup por id.

### A2 — Deduplicar do nosso lado, prometendo no máximo uma entrega (at-most-once) (alternativa plausível, não discutida na reunião)

Nunca reenviar: em caso de dúvida sobre o resultado, considerar entregue e seguir.

- **Por que não foi adotada:** inverteria o modo de falha, trocando duplicidade por **perda silenciosa** de evento. Isso contraria o requisito central da feature, afirmado na reunião como inegociável: *"Não pode ter caso de status mudar e evento não sair"* `[09:40] Bruno`. Entre entregar duas vezes e não entregar, a escolha é óbvia para notificação de mudança de status.
- **Trade-off:** cliente nunca precisaria deduplicar, ao custo de poder nunca saber que um pedido mudou de status.

### A3 — Dedup no nosso lado por janela de tempo (alternativa plausível, não discutida na reunião)

Manter registro de entregas confirmadas e suprimir reenvio dentro de uma janela.

- **Por que não foi adotada:** não resolve o caso que origina a duplicidade — a incerteza é justamente sobre se a entrega anterior chegou. Sem confirmação confiável, suprimir o reenvio vira at-most-once (A2); mantê-lo vira at-least-once com estado adicional do nosso lado e nenhuma garantia nova para o cliente.

## Consequências

### Positivas

- **Nenhum evento é perdido para preservar unicidade.** Em caso de dúvida, o sistema reenvia, que é o modo de falha correto para notificação de status `[09:24] Diego`.
- **Contrato familiar para integradores.** Stripe e GitHub operam assim; um cliente B2B que já integra com qualquer um dos dois reconhece o padrão e provavelmente já tem código de dedup `[09:25] Diego`.
- **Implementação barata do nosso lado.** O `event_id` é o próprio identificador da linha da outbox — não exige armazenamento nem coordenação adicional `[09:25] Diego`.
- **Id estável sobrevive a replay.** Um evento reprocessado a partir da DLQ ([ADR-003](./ADR-003-retry-com-backoff-e-dlq.md)) carrega o mesmo `event_id`, então a dedup do cliente continua funcionando mesmo em recuperação manual.
- **Combina com a assinatura.** O `X-Event-Id` viaja em header e dentro do corpo assinado ([ADR-004](./ADR-004-hmac-sha256-com-secret-por-endpoint.md)), então o cliente pode confirmar que o id não foi adulterado antes de usá-lo como chave de dedup.

### Negativas

- **A responsabilidade de correção se desloca para o cliente** `[09:25] Sofia`. Um cliente que não deduplica vai processar o mesmo evento duas vezes, e o efeito disso no negócio dele está fora do nosso controle.
- **A qualidade da integração passa a depender de documentação.** A mitigação acordada é um texto no portal do desenvolvedor `[09:26] Marcos` — se ele não for lido, a decisão falha silenciosamente, e a falha aparece como problema do cliente, não nosso.
- **Custo de suporte.** "Recebi o mesmo evento duas vezes" tende a virar chamado recorrente, e a resposta será sempre a mesma explicação sobre at-least-once.
- **"Resolve 99% dos casos"** `[09:25] Diego` é, por definição, um reconhecimento de que existe 1% não coberto — cenários de corrida no lado do cliente que a dedup por id não elimina sozinha.
- **Nenhum mecanismo nosso verifica se o cliente deduplica.** Não há como medir, do nosso lado, se a garantia está sendo honrada na ponta.

### Trade-off explícito

Trocamos **garantia de unicidade** por **garantia de não perda**, com o custo da diferença pago pelo cliente. É uma transferência deliberada de responsabilidade, feita com os olhos abertos — a objeção foi levantada em reunião `[09:25] Sofia` e respondida com precedente de mercado e compromisso de documentação `[09:25] Diego` / `[09:26] Marcos`, não ignorada. O limite da decisão é claro: ela vale enquanto os clientes forem integradores B2B capazes de manter uma tabela de ids processados. Para um cliente incapaz disso, a plataforma não oferece alternativa nesta fase.
