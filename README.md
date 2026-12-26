# Da Reunião ao Documento: Design Docs Gerados por IA

Pacote de design docs para o **Sistema de Webhooks de Notificação de Pedidos**, produzido a partir da transcrição de uma reunião técnica de 55 minutos e do código de um Order Management System em produção.

> O enunciado original deste desafio está no repositório base: [devfullcycle/mba-ia-desafio-design-docs-com-ia](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia). Este README foi substituído pela documentação do meu processo de produção, conforme pedido no requisito 6.

---

## Sobre o desafio

O ponto de partida é um cenário que acontece o tempo todo: uma decisão técnica relevante foi tomada em uma call, todo mundo saiu alinhado, e o único registro que sobrou foi a gravação. A tarefa era transformar essa transcrição — cinco participantes, 55 minutos, formato `[hh:mm] Nome: fala` — em um pacote de documentação técnica acionável o suficiente para um time começar a codar: PRD, RFC, FDD, sete ADRs, um tracker de rastreabilidade e este README.

A restrição que define o exercício é que **nada pode ser inventado**. Cada requisito, decisão ou restrição precisa ser rastreável a um timestamp da transcrição ou a um caminho real do código — e a entrega é puramente documental, sem tocar em `src/`, `prisma/` ou `tests/`. Na prática isso inverte o desafio: o difícil não é gerar texto sobre webhooks, é impedir que a IA preencha as lacunas com plausibilidade. Boa parte do trabalho foi menos "escrever" e mais **filtrar**: a reunião descartou ideias explicitamente, adiou outras e deixou pelo menos uma pergunta sem resposta. Identificar o que **não** entra no escopo custou mais atenção do que redigir o que entra.

---

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
| --- | --- |
| **Claude Code** (Opus 5) | Única ferramenta usada, do começo ao fim. Leu a transcrição e o código-fonte diretamente do repositório, produziu todos os documentos e executou as verificações de consistência via shell (validação de citações contra `TRANSCRICAO.md`, de caminhos contra o filesystem e de links internos entre documentos). |

Escolhi trabalhar com uma ferramenta só, e com acesso direto ao repositório, por um motivo específico: a exigência de rastreabilidade só se sustenta se a IA puder **ler o código de verdade** e **verificar o que afirma**. Colar trechos em um chat produziria referências de memória — que é exatamente a origem da maior parte das alucinações de caminho de arquivo.

---

## Workflow adotado

### Ordem de produção

Segui a ordem sugerida no enunciado, com uma inversão deliberada no começo:

1. **Contextualização** — leitura da transcrição inteira e varredura do código: máquina de estados dos pedidos, transação do `changeStatus`, hierarquia de erros, middlewares e convenções de módulo.
2. **PRD** — produzido primeiro, contra a sugestão do enunciado de deixá-lo por último. Foi uma escolha consciente: eu queria o escopo e a lista de descartes fechados antes de entrar em decisão arquitetural, para que os ADRs não puxassem itens que a reunião já tinha rejeitado. O custo foi um passe de revisão posterior.
3. **ADRs** — sete decisões, numeradas na ordem em que foram fechadas na reunião. **A numeração foi aprovada antes de qualquer ADR ser escrito** (ver prompt 2).
4. **RFC** — consolidação da proposta em cima dos ADRs já escritos, com foco nas alternativas descartadas e nas questões em aberto.
5. **FDD** — o documento mais pesado, com contratos de endpoint, matriz de erros e a seção obrigatória de integração com o código existente.
6. **Tracker** — varredura dos dez documentos prontos.
7. **README** — por último, com o processo já completo.

### Como organizei a interação

Três hábitos que fizeram diferença:

- **Pedir o plano antes do artefato.** Antes dos ADRs, pedi a numeração proposta com a justificativa de cada corte. Revisar uma tabela de sete linhas é barato; revisar sete documentos escritos na direção errada, não.
- **Separar as alturas explicitamente.** Sempre que um documento começava a invadir o território de outro, eu cortava. O PRD foi o caso mais claro (ver iteração 1).
- **Exigir verificação executada, não afirmada.** Ao fim de cada documento, pedi a validação das citações e dos caminhos rodando comandos de verdade contra os arquivos — não uma declaração de que estava tudo certo.

### Fronteira entre documentos

| Documento | Pergunta que responde | O que foi proibido de entrar |
| --- | --- | --- |
| `docs/PRD.md` | Por que e o quê | Caminhos de implementação, contratos de API |
| `docs/RFC.md` | O que propomos e o que está em aberto | Payloads, códigos de erro, modelo de dados |
| `docs/adrs/*.md` | Por que exatamente assim | Detalhe de construção |
| `docs/FDD.md` | Como construir | Justificativa de decisão (fica nos ADRs) |
| `docs/TRACKER.md` | De onde veio cada coisa | Conteúdo novo |

---

## Prompts customizados

### 1. Produção do PRD com estrutura e filtro de escopo explícitos

```
Seguindo a ordem sugerida no README, vamos começar a montar o PRD baseado na
transcrição da reunião em @TRANSCRICAO.md. O PRD deve ter a estrutura mínima de:
- Resumo e contexto da feature
- Problema e motivação
- Público-alvo e cenários de uso
- Objetivos e métricas de sucesso
- Escopo (incluso e fora de escopo)
- Requisitos funcionais
- Requisitos não funcionais
- Decisões e trade-offs principais
- Dependências
- Riscos e mitigação
- Critérios de aceitação
- Estratégia de testes e validação

A seção "Fora de escopo" deve listar explicitamente itens descartados ou adiados
durante a reunião. Tem um exemplo não formatado de PRD em @exemplo-prd.md.
```

O que fez esse prompt funcionar não foi a lista de seções — foi a última instrução. Pedir explicitamente os **itens descartados** obriga a IA a reler a transcrição procurando recusas ("não", "fora de escopo", "próxima fase", "problema do futuro"), em vez de só colher requisitos. Resultado: 11 itens fora de escopo, cada um com a fala de quem recusou.

### 2. Gate de aprovação antes de gerar os ADRs

```
pode mostrar a numeração proposta antes de escrever
```

Prompt curto, de maior retorno no processo inteiro. A resposta foi uma tabela com os sete ADRs, a faixa de timestamps de cada decisão, quais das seis decisões obrigatórias cada um cobria, e — a parte mais útil — **o que deliberadamente não viraria ADR**, com a citação de quem classificou aquilo como não-arquitetural. Isso me deixou revisar o recorte antes de existir qualquer texto, e me deu a chance de incluir ou não um oitavo ADR.

### 3. Correção de altitude no PRD

```
Pode fazer esse enxugamento agora e depois partimos para o próximo passo (ADRs).
```

Precedido de uma pergunta minha sobre se PRDs costumam ter paridade com código. A resposta foi que não — PRD é documento de produto, lido por PM, design e liderança, e caminhos de arquivo sinalizam altitude errada. O enxugamento que se seguiu removeu 20 das 27 menções a arquivo, preservando as afirmações e seus timestamps, e moveu o detalhe de implementação para o FDD.

### 4. Verificação de rastreabilidade

```
Valide cada citação [hh:mm] Nome dos documentos contra a string literal em
TRANSCRICAO.md e cada caminho de arquivo contra o filesystem. Liste o que
não conferir.
```

Rodado após cada documento. É o prompt que transforma "parece rastreável" em "está rastreado": as citações viram comandos `grep` contra a transcrição e os caminhos viram testes de existência. Foi assim que o erro da iteração 2 apareceu.

---

## Iterações e ajustes

Quatro correções concretas ao longo da produção.

### 1. O PRD nasceu com excesso de código

A primeira versão do PRD tinha **27 menções a caminhos de arquivo**: `vitest.config.ts`, redação de campos do Pino, error middleware, `src/config/env.ts`. Tecnicamente rastreável, e errado mesmo assim — nada disso tem lugar em um documento de produto.

A causa foi o incentivo do próprio desafio: como tudo precisa ter origem identificável, a IA passou a citar arquivo como prova, inclusive onde a afirmação era de negócio. O ajuste reduziu para **7 menções**, mantendo só as que são fronteira da feature (o ponto de integração no `changeStatus` e o endpoint que os clientes consultam hoje), e acrescentou uma nota de altitude no cabeçalho declarando a regra. O detalhe migrou para o FDD, que é onde o critério de aceite realmente cobra caminhos reais.

### 2. Uma afirmação factualmente errada sobre os testes

O PRD afirmava que `tests/setup.ts` *"trunca as tabelas a cada teste"*. Ao abrir o arquivo, o que existe é uma sequência de `deleteMany` em `beforeEach`, em ordem que respeita as chaves estrangeiras. Detalhe pequeno, mas é exatamente o tipo de erro que o desafio penaliza — uma afirmação plausível sobre o código, não verificada.

A correção foi trivial; a consequência foi maior: passei a rodar a verificação do prompt 4 ao fim de cada documento. Foi o que depois revelou que a redação de logs do projeto **não cobre `*.secret`** — achado que virou alteração obrigatória no FDD, porque logar uma configuração de webhook vazaria a secret em texto claro.

### 3. Uma ambiguidade da transcrição que eu precisei decidir

Em `[09:32]`, a tech lead fecha que o `customer_id` não vem do JWT e diz: *"o customer_id é passado no body ou no path"*. A reunião nunca escolheu. Isso não é detalhe de estilo — define o contrato de quatro endpoints.

O comportamento certo aqui foi **não escolher sozinho**: a questão virou **Q4** nas questões em aberto do RFC, marcada como bloqueante para o FDD. Decidi **no path**, e só então os contratos foram congelados em `POST /customers/:customerId/webhooks`. É a diferença entre uma IA que preenche a lacuna silenciosamente e um processo que a traz para decisão.

### 4. Os números do tracker estavam errados

A primeira versão do Tracker declarava 164 itens e 73% de origem na transcrição. Ao contar de fato — somando as linhas por prefixo de ID e por valor da coluna Fonte —, os números reais eram **241 itens e 81,7%**. A estimativa tinha sido escrita antes da contagem.

Ironia proveitosa: o documento que existe para conferir os outros foi o que mais precisou ser conferido. A seção de cobertura hoje traz os valores medidos, a distribuição por documento e a declaração do que ficou deliberadamente de fora.

---

## Como navegar a entrega

```
.
├── README.md                    ← você está aqui: o processo
├── TRANSCRICAO.md               ← fonte primária (não alterada)
└── docs/
    ├── PRD.md                   ← problema, escopo, métricas
    ├── RFC.md                   ← proposta técnica e questões em aberto
    ├── FDD.md                   ← contratos, erros, integração com o código
    ├── TRACKER.md               ← rastreabilidade de 241 itens
    └── adrs/
        ├── README.md            ← índice e o que não virou ADR
        ├── ADR-001-padrao-outbox-no-mysql.md
        ├── ADR-002-worker-em-processo-separado-com-polling.md
        ├── ADR-003-retry-com-backoff-e-dlq.md
        ├── ADR-004-hmac-sha256-com-secret-por-endpoint.md
        ├── ADR-005-entrega-at-least-once-com-event-id.md
        ├── ADR-006-reuso-dos-padroes-do-projeto.md
        └── ADR-007-payload-snapshot-na-insercao.md
```

### Ordem sugerida de leitura

1. **[`docs/PRD.md`](./docs/PRD.md)** — entenda o problema, quem pediu e o que ficou de fora. A seção "Fora de escopo" é a mais informativa: mostra o que a reunião recusou e por quê.
2. **[`docs/RFC.md`](./docs/RFC.md)** — a proposta em três páginas, com as alternativas descartadas e as seis questões em aberto. É o documento que um revisor leria primeiro em um fluxo real.
3. **[`docs/adrs/`](./docs/adrs/)** — comece pelo [índice](./docs/adrs/README.md), que traz também o que deliberadamente **não** virou ADR. Depois leia na ordem numérica: ela segue a sequência em que as decisões foram fechadas na reunião, então os ADRs se leem como a narrativa da call.
4. **[`docs/FDD.md`](./docs/FDD.md)** — o "como construir". Se você for implementar, comece pela seção 10, *Integração com o sistema existente*: ela nomeia os dez pontos de contato com o código atual e identifica as duas únicas alterações necessárias em arquivos existentes.
5. **[`docs/TRACKER.md`](./docs/TRACKER.md)** — consulte sob demanda, para conferir a origem de qualquer item. Itens marcados `(derivado)` são consequência técnica de uma decisão, não fala literal da reunião — são os pontos que mais merecem olhar crítico.

### Atalhos por interesse

- **Avaliar a filtragem de escopo:** `docs/PRD.md` seção 5.2 e `docs/adrs/README.md`, "O que deliberadamente não virou ADR".
- **Avaliar a integração com o código:** `docs/FDD.md` seção 10 e `docs/adrs/ADR-006`.
- **Avaliar o que ficou sem resposta:** `docs/RFC.md` seção 5.
- **Checar rastreabilidade de ponta a ponta:** `docs/TRACKER.md` seção 5, "Cobertura".
