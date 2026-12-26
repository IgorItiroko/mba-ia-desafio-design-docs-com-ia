# ADR-007 — Payload renderizado como snapshot no momento da inserção na outbox

| Campo | Valor |
| --- | --- |
| **Status** | Aceito |
| **Data** | 2026-12-26 |
| **Decisores** | Larissa (Tech Lead), Diego (Eng. Sênior, Plataforma), Bruno (Eng. Pleno, Pedidos) |
| **Consultados** | — (decidido ao final da call, após a saída de Marcos e Sofia) |
| **Decisões relacionadas** | [ADR-001](./ADR-001-padrao-outbox-no-mysql.md), [ADR-004](./ADR-004-hmac-sha256-com-secret-por-endpoint.md), [ADR-005](./ADR-005-entrega-at-least-once-com-event-id.md) |

## Contexto

Definido que a outbox guarda o evento ([ADR-001](./ADR-001-padrao-outbox-no-mysql.md)), restava uma pergunta de modelagem que Bruno levantou já no encerramento da reunião:

> "o evento da outbox guarda o payload renderizado já, ou guarda só order_id e renderiza na hora do envio?" `[09:51] Bruno`

A pergunta importa porque existe uma defasagem entre a inserção e o envio. Com polling de 2 segundos ([ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md)) a defasagem é pequena no caminho feliz, mas com retry de até ~15 horas ([ADR-003](./ADR-003-retry-com-backoff-e-dlq.md)) e replay manual de DLQ ela pode ser de dias. Nesse intervalo o pedido continua vivo: pode mudar de status outras vezes, ser cancelado ou ter o estoque reposto.

O payload acordado carrega campos que mudam com o tempo — `from_status`, `to_status`, `total_cents` e os campos básicos da order `[09:43] Diego` — então "renderizar na hora do envio" significaria enviar o estado **atual** do pedido sob o rótulo de um evento **passado**.

## Decisão

A outbox guarda o **payload JSON já renderizado, no momento da inserção** — um snapshot do estado em que o pedido estava quando o status mudou.

Larissa decidiu e justificou:

> "Eu prefiro renderizado já, na hora da inserção. Se o pedido mudar depois, o evento ainda reflete o estado de quando o status mudou. Senão tem caso esquisito." `[09:52] Larissa`

Diego concordou — *"snapshot na inserção"* `[09:52] Diego` — e Bruno fechou: *"Beleza, snapshot. Decidido."* `[09:52] Bruno`

Consequências diretas:

- A renderização do payload acontece **dentro da transação de mudança de status**, junto com a inserção da linha `[09:40] Bruno`.
- O worker, ao entregar, **não consulta a tabela de pedidos**: ele lê a linha da outbox, assina o corpo e envia.
- O corpo assinado por HMAC ([ADR-004](./ADR-004-hmac-sha256-com-secret-por-endpoint.md)) é exatamente o mesmo em todas as tentativas, incluindo as retentativas e o replay a partir da DLQ.
- O conteúdo do snapshot é o payload acordado na reunião: `event_id`, `event_type`, `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos da order como `total_cents`, **sem os `items`** `[09:43] Diego`.

## Alternativas consideradas

### A1 — Guardar apenas `order_id` e renderizar na hora do envio (descartada)

A outra metade da pergunta de Bruno `[09:51] Bruno`: a linha da outbox guardaria referências mínimas e o worker montaria o payload consultando o pedido no momento da entrega.

- **Por que foi descartada:** *"Se o pedido mudar depois, o evento ainda reflete o estado de quando o status mudou. Senão tem caso esquisito."* `[09:52] Larissa`. O caso esquisito é concreto: um pedido que foi para `PAID` e, horas depois, foi cancelado, geraria uma notificação de `PAID` carregando dados de um pedido já cancelado — ou, pior, uma notificação de transição que não bate com o estado enviado junto.
- **Trade-off que motivou o descarte:** linhas de outbox muito menores e flexibilidade para mudar o formato do payload sem migração, ao custo de o evento deixar de ser um fato histórico e virar uma consulta tardia. Para notificação de mudança de status, o valor está justamente em descrever o que aconteceu naquele instante.

### A2 — Abordagem híbrida: snapshot dos campos voláteis mais consulta dos estáveis (alternativa plausível, não discutida na reunião)

- **Por que não foi adotada:** reintroduz a mesma incerteza da A1 em uma fração dos campos, com a desvantagem adicional de tornar a assinatura HMAC dependente de dados montados em tempo de envio — isto é, o corpo poderia variar entre tentativas. Complexidade maior, garantia menor.

### A3 — Snapshot incluindo os `items` do pedido (descartada)

- **Por que foi descartada:** o payload foi deliberadamente mantido enxuto. *"Não manda items pra não inflar. Se o cliente quiser detalhes, ele bate no GET /orders/:id depois."* `[09:43] Diego`, com concordância de Bruno `[09:44] Bruno`.
- **Trade-off que motivou o descarte:** o cliente teria o detalhe completo sem precisar de uma segunda chamada, ao custo de inflar cada linha da outbox e aproximar o payload do teto de 64KB `[09:24] Diego` — em uma tabela que já cresce sem arquivamento nesta fase `[09:08] Diego`.

## Consequências

### Positivas

- **O evento é um fato imutável.** O que o cliente recebe descreve o estado do pedido no instante da transição, independente de quando a entrega aconteceu `[09:52] Larissa`.
- **Replay reproduz o original.** Um evento recuperado da DLQ dias depois entrega exatamente o mesmo conteúdo da primeira tentativa, o que torna o reprocessamento ([ADR-003](./ADR-003-retry-com-backoff-e-dlq.md)) previsível.
- **Assinatura estável entre tentativas.** Como o corpo não muda, o HMAC calculado é sempre o mesmo, e a dedup por `X-Event-Id` do cliente ([ADR-005](./ADR-005-entrega-at-least-once-com-event-id.md)) opera sobre conteúdo idêntico — duas entregas do mesmo evento são bit a bit iguais.
- **O worker não lê a tabela de pedidos.** Menos consultas no caminho de entrega e nenhum acoplamento do processo de envio com o schema de `orders`.
- **Depuração direta.** A linha da outbox mostra literalmente o que foi (ou será) enviado, sem necessidade de reconstruir o payload mentalmente.

### Negativas

- **Linhas maiores na outbox.** O payload inteiro é persistido por evento, o que agrava o crescimento da tabela — e o arquivamento das linhas entregues está fora do escopo desta fase `[09:08] Diego`.
- **Duplicação de dados do pedido no banco.** Os mesmos valores passam a existir em `orders` e, em forma serializada, na outbox: é desnormalização consciente, mas é desnormalização.
- **Dados de pedido persistidos em mais um lugar.** Do ponto de vista de segurança e privacidade, a superfície de exposição aumenta: um dump da outbox contém dados de negócio dos clientes, não apenas referências.
- **Mudança de formato de payload não se aplica retroativamente.** Eventos já inseridos e ainda pendentes serão entregues no formato antigo. Qualquer alteração no contrato precisa considerar a coexistência dos dois formatos durante a janela de retry.
- **Erro de renderização derruba a mudança de status.** Como a serialização acontece dentro da transação `[09:40] Bruno`, um defeito ao montar o payload falha a transição inteira — coerente com a garantia de [ADR-001](./ADR-001-padrao-outbox-no-mysql.md), mas amplia o que pode dar errado dentro da transação mais crítica do sistema.
- **Custo adicional na transação quente.** Serializar o payload é trabalho feito com a transação aberta, ainda que pequeno.

### Trade-off explícito

Trocamos **espaço em disco e flexibilidade de formato** por **fidelidade histórica do evento**. A decisão é barata enquanto o payload é enxuto — razão pela qual manter os `items` fora `[09:43] Diego` e o teto de 64KB `[09:24] Diego` não são detalhes isolados, mas parte do que torna este ADR sustentável. Se o payload crescer, esta decisão passa a pesar diretamente no tamanho da outbox, e o arquivamento adiado `[09:08] Diego` deixa de ser opcional.
