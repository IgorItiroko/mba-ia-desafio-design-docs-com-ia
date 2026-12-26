# ADR-004 — Autenticação por HMAC-SHA256 com secret única por endpoint

| Campo | Valor |
| --- | --- |
| **Status** | Aceito |
| **Data** | 2026-12-26 |
| **Decisores** | Sofia (Eng. Segurança), Larissa (Tech Lead) |
| **Consultados** | Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma) |
| **Decisões relacionadas** | [ADR-005](./ADR-005-entrega-at-least-once-com-event-id.md), [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md), [ADR-007](./ADR-007-payload-snapshot-na-insercao.md) |

## Contexto

Sofia abriu o bloco de segurança delimitando o problema:

> "A gente tá expondo eventos com dados de pedidos pra um endpoint fora da nossa infra. O cliente tem que conseguir validar que a requisição veio realmente da gente, e que ninguém adulterou o payload no meio." `[09:19] Sofia`

São duas propriedades distintas e ambas necessárias: **autenticidade da origem** e **integridade do conteúdo**. TLS sozinho protege o transporte, mas não dá ao cliente nenhuma forma de distinguir um POST nosso de um POST de qualquer outra origem que conheça a URL dele.

Há também um histórico interno relevante: *"A gente já teve cliente que vazou secret em log de aplicação dele uma vez."* `[09:22] Diego` — ou seja, comprometimento de credencial do lado do cliente é cenário observado, não hipotético.

Por fim, uma restrição herdada de [ADR-007](./ADR-007-payload-snapshot-na-insercao.md): como o payload é renderizado e congelado no momento da inserção na outbox, a assinatura é calculada sobre um corpo estável, que não muda entre tentativas.

## Decisão

### Assinatura

**HMAC-SHA256 sobre o corpo do request**, com a assinatura transmitida em header `X-Signature`; o cliente verifica do lado dele `[09:20] Sofia` / `[09:22] Sofia`.

Bruno perguntou qual algoritmo e Sofia fechou: *"SHA-256. HMAC-SHA256 é o padrão de mercado, todo cliente sério tem biblioteca pra isso."* `[09:20] Sofia`

### Escopo da secret

**Uma secret única por endpoint de webhook**, nunca uma secret global da plataforma:

> "cada endpoint de webhook do cliente tem que ter uma secret única. Não é uma secret global da nossa plataforma. Senão se vaza uma, vaza tudo." `[09:21] Sofia`

A secret é **gerada pela plataforma** e devolvida ao cliente **na resposta de criação** do webhook `[09:31] Marcos`. A configuração persistida guarda `url`, `secret`, `customer_id` e estado ativo `[09:21] Bruno`.

### Rotação

A secret é **rotacionável pela API**, e a rotação tem **grace period de 24 horas**: a secret antiga continua válida em paralelo durante esse período, para o cliente migrar os sistemas dele; depois disso, a antiga morre `[09:21] Sofia`.

### Controles complementares decididos no mesmo bloco

- **TLS obrigatório.** A URL cadastrada tem de ser `https`; `http` é recusado com erro de validação. Sofia classificou isso como validação de schema, não decisão arquitetural: *"Isso na verdade nem é decisão arquitetural, é só uma validação no schema Zod."* `[09:23] Sofia`
- **Limite de payload de 64KB.** Acima disso o evento **não é enviado e gera erro** — não trunca: *"Se chegou nesse tamanho, tem algo errado."* `[09:23] Sofia` / `[09:24] Diego`. Larissa registrou como requisito não funcional, não como ADR próprio `[09:24] Larissa`.
- **`X-Timestamp` no envio**, permitindo que o cliente detecte replay attack se quiser `[09:44] Diego`.
- **`X-Webhook-Id`** identificando qual cadastro originou o envio, útil para o cliente que mantém vários endpoints `[09:44] Sofia`.

### Revisão obrigatória

O código de HMAC e de geração de secret passa por revisão de segurança antes do deploy, com no mínimo dois dias úteis reservados: *"HMAC e geração de secret eu quero olhar com calma."* `[09:46] Sofia`

## Alternativas consideradas

### A1 — Secret global da plataforma (descartada)

Uma única secret compartilhada, usada para assinar todos os envios a todos os clientes.

- **Por que foi descartada:** *"Senão se vaza uma, vaza tudo."* `[09:21] Sofia`
- **Trade-off que motivou o descarte:** eliminaria toda a gestão de ciclo de vida de secret (geração, armazenamento, rotação, grace period) ao custo de um raio de explosão total: o vazamento em um único cliente permitiria forjar eventos aceitos por todos os outros. Dado o precedente de vazamento em log `[09:22] Diego`, o risco é concreto.

### A2 — Outro algoritmo de hash na assinatura (descartada)

A pergunta de Bruno sobre qual algoritmo `[09:20] Bruno` deixa implícitas as opções (SHA-1, SHA-512, variantes).

- **Por que foi descartada:** SHA-256 é o padrão de mercado e *"todo cliente sério tem biblioteca pra isso"* `[09:20] Sofia`. SHA-1 está obsoleto para uso criptográfico; SHA-512 não agrega segurança prática aqui e reduz a disponibilidade de bibliotecas prontas do lado do cliente.
- **Trade-off que motivou o descarte:** a escolha é por interoperabilidade — qualquer desvio do padrão transfere custo de integração para o cliente, que é exatamente o atrito que a feature quer eliminar.

### A3 — Confiar apenas em TLS, sem assinatura (alternativa plausível, não discutida na reunião)

- **Por que não foi adotada:** TLS garante que o canal não foi observado nem adulterado em trânsito, mas não prova ao cliente **quem** originou a requisição. Sem assinatura, qualquer um que descubra a URL do webhook pode injetar eventos falsos, e o cliente não teria como distinguir. Isso contraria diretamente o requisito colocado por Sofia `[09:19] Sofia`.
- **Trade-off:** integração trivial para o cliente (nenhuma verificação a implementar) em troca de nenhuma autenticidade de origem.

### A4 — Rotação imediata, sem grace period (alternativa plausível, não discutida na reunião)

- **Por que não foi adotada:** invalidar a secret antiga no mesmo instante provocaria falha de verificação em todos os eventos em trânsito e obrigaria o cliente a trocar a configuração dele sem janela. As 24 horas existem precisamente *"pra ele ter tempo de migrar os sistemas dele"* `[09:21] Sofia`.
- **Trade-off:** fechar na hora a janela de uma secret comprometida, ao custo de transformar toda rotação de rotina em incidente de integração.

## Consequências

### Positivas

- **O cliente consegue verificar origem e integridade** com uma primitiva padrão, disponível em qualquer linguagem `[09:20] Sofia`.
- **Raio de explosão limitado a um endpoint.** O comprometimento de uma secret não afeta nenhum outro cliente nem nenhum outro cadastro do mesmo cliente `[09:21] Sofia`.
- **Rotação sem downtime do lado do cliente**, graças às 24 horas de validade paralela `[09:21] Sofia`.
- **Resposta a incidente já prevista no produto.** O cenário de vazamento tem caminho de remediação definido pela própria API, sem intervenção nossa `[09:22] Diego`.
- **`https` obrigatório e teto de payload** fecham dois vetores baratos — dados em claro no transporte e envio de corpo anômalo `[09:23] Sofia`.
- **Sem dependência nova.** HMAC-SHA256 é nativo do Node (módulo `crypto`), então a decisão não adiciona biblioteca ao projeto, coerente com [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md).

### Negativas

- **Ciclo de vida de secret vira responsabilidade nossa:** geração com entropia adequada, armazenamento, exposição única na criação, rotação e expiração da antiga — tudo código novo e sensível, por isso a revisão obrigatória `[09:46] Sofia`.
- **Durante 24 horas existem duas secrets válidas para o mesmo endpoint.** Se a rotação foi motivada por vazamento, a secret comprometida continua aceita durante a janela inteira — o grace period que protege a migração também adia a contenção.
- **Secrets em repouso no banco.** A tabela de configuração passa a guardar material criptográfico, o que a torna um alvo e exige cuidado específico com acesso, backup e dump de banco.
- **A secret é devolvida uma vez, na criação** `[09:31] Marcos`. Cliente que a perder depende de rotação para recuperar o acesso.
- **Carga cognitiva transferida ao cliente.** Verificar HMAC corretamente — comparação em tempo constante, codificação exata do corpo, mesma serialização — é fonte conhecida de erro de integração; o portal do desenvolvedor precisa cobrir isso `[09:40] Marcos`.
- **A assinatura cobre o corpo, não a URL nem os headers.** `X-Timestamp` é enviado para que o cliente possa detectar replay *se quiser* `[09:44] Diego`, mas a proteção contra replay não é imposta por nós.

### Trade-off explícito

Trocamos **simplicidade de operação de credenciais** por **isolamento entre clientes**. Uma secret global tornaria o sistema trivial de operar e inaceitável de defender; secret por endpoint inverte isso. O custo é um subsistema de gestão de secrets — a parte mais delicada da feature, e a razão de existir um gate formal de revisão de segurança antes do deploy `[09:46] Sofia`.
