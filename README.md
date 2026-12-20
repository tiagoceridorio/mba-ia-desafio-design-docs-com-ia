# Da reunião ao documento: design docs da feature de webhooks

Entrega do desafio «Da Reunião ao Documento: Design Docs Gerados por IA» do MBA Engenharia de Software com IA (Full Cycle). O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

Uma empresa que opera um sistema de gestão de pedidos decidiu, numa reunião de 55 minutos, construir webhooks para avisar clientes B2B quando o status de um pedido muda. Nada foi registrado além da transcrição. A tarefa foi transformar essa transcrição e o código da API existente (Node.js, Express, Prisma, MySQL) num pacote de documentação que um time consiga implementar: PRD, RFC, FDD, ADRs e um tracker que liga cada item à sua origem.

A regra que guiou tudo: **nada entra nos documentos sem origem identificável**. Toda afirmação aponta para uma fala `[hh:mm] Nome` da reunião ou para um arquivo real do código. O que a reunião não decidiu e a documentação precisou propor aparece marcado como proposta. A IA produziu a maior parte do texto; o meu papel foi de maestro: definir a ordem, aprovar os prompts, decidir os pontos ambíguos e não aceitar nenhuma revisão sem conferir.

## Como o curso entrou no processo

As escolhas de formato e de divisão entre os documentos seguem o que o módulo 07 (Design Docs com IA) ensina. Antes de escrever qualquer documento, montei um plano de resolução e uma lista de conferência dos critérios de aceite com base nessas aulas.

| O que apliquei do curso | Aulas do módulo 07 |
|---|---|
| O que cada documento responde e a cadeia PRD → RFC → ADR → FDD: o RFC propõe, o ADR registra a decisão fechada, o FDD detalha como construir | 01-004 · 04-001 · 04-002 |
| Seções e granularidade de um PRD de feature | 03-003 · 03-006 · 03-007 · 03-008 |
| FDD como especificação operacional, acionável para quem vai codar | 04-006 · 04-007 |
| ADR: modelo de Nygard, MADR com metadados e relações, status, quando uma decisão merece ADR | 06-002 · 06-003 · 06-004 · 06-005 · 06-006 |
| Prompts de geração de PRD e FDD com template de saída | 03-010 · 04-008 · 04-011 |
| Diagrama Mermaid de fluxo | 05-010 |

Dois exemplos de como isso pesou: a regra «decisão ainda em debate vai para o RFC, decisão fechada vai para o ADR» (04-002) decidiu o que ficou em cada documento; e a advertência da aula de MADR de não seguir o template «a ferro e fogo» (06-003) justificou adaptar o meu molde de ADR às seções que o enunciado confere.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
|---|---|
| **Claude Code** (modelo Claude Opus 5.5) | Autor principal: leitura do código e da transcrição, passadas de extração, redação dos documentos, triagem das revisões e scripts de conferência |
| Skills próprias do Claude Code: `decisoes-adr`, `requisitos-prd`, `feature-fdd` | Moldes de ADR (MADR), PRD e FDD que mantenho para o meu trabalho. Onde o molde divergia do enunciado, valeu o enunciado |
| **Codex CLI** (OpenAI, em modo só leitura) | Revisor independente: recebeu as fontes e o documento, nunca as conclusões do Claude. Revisou ADRs, RFC, FDD, PRD e uma amostra do tracker |
| Scripts Python simples (escritos pelo Claude, rodados localmente) | Conferência mecânica: toda citação `[hh:mm] Nome` existe na transcrição, todo caminho de código existe, links não quebram, IDs não se repetem; geração do tracker |
| VS Code | Leitura e revisão humana dos documentos lado a lado com a transcrição |

Nenhuma ferramenta executou o código da aplicação: a entrega é só documental, e `src/`, `prisma/` e `tests/` não foram alterados.

## Workflow adotado

1. **Estudo do enunciado e plano.** Antes de abrir o repositório, montamos um plano com a lista de conferência dos critérios de aceite.
2. **Mapa do código.** Leitura de `src/modules/orders/order.service.ts` (`changeStatus` e o `$transaction`), `order.status.ts` (máquina de estados e regras de estoque), erros em `src/shared/errors/`, middlewares e `prisma/schema.prisma`. Saída: uma tabela com os caminhos reais que os documentos poderiam citar, conferidos um a um.
3. **Seis passadas na transcrição**, cada uma com uma pergunta: (a) decisões fechadas; (b) requisitos funcionais; (c) números e regras; (d) fora de escopo e descartado; (e) adiado ou em aberto; (f) armadilhas, ou seja, onde a fala diverge do código ou deixa algo ambíguo. As 89 citações foram conferidas por script.
4. **ADRs primeiro**, porque as decisões já estavam fechadas na reunião. Depois o **RFC** (consolida a proposta e o que ficou em aberto), o **FDD** (o como construir) e o **PRD** por último, como o enunciado sugere: com o resto pronto, ele vira consolidação.
5. **Uma rodada de revisão por documento.** Depois de cada documento: conferência por script, revisão independente do Codex, triagem item a item pelo Claude contra a transcrição (aceitar, aceitar em parte, recusar com motivo) e decisão minha nos pontos de julgamento.
6. **Tracker gerado por script** a partir dos IDs e citações já presentes nos documentos e conferido por amostra.

As notas de trabalho (passadas, mapa, prompts, respostas do Codex e o registro de cada iteração) ficaram fora do repositório da entrega. O que importa delas está resumido abaixo.

## Prompts customizados

**Prompt 1: geração dos ADRs.** O Claude escreveu o rascunho a partir das passadas, eu li e aprovei. Foi rodado com a skill `decisoes-adr`.

```text
Você vai escrever os ADRs de uma feature de webhooks de notificação de pedidos. Use SÓ duas
fontes: a TRANSCRICAO.md, que é a reunião, e o código deste repositório. Se algo não estiver
em nenhuma das duas, escreva «não discutido na reunião» e não invente.

Entrada: a TRANSCRICAO.md; a lista de decisões já extraída e conferida, D1 a D6, com a origem
[hh:mm] Nome e as alternativas descartadas; o mapa do código, com os caminhos reais.

Saída: 6 arquivos em docs/adrs/, nomeados ADR-NNN-titulo-em-kebab-case.md, um por decisão.
Formato MADR, com estas seções nesta ordem: Status, Data, Contexto, Decisão, Alternativas
Consideradas, Consequências (positivas e negativas), Referências.

Regras:
1. Toda afirmação de fato leva a origem entre parênteses: [hh:mm] Nome ou o caminho do código.
2. As alternativas são as que a própria reunião discutiu e descartou, com o motivo dito nela.
   Só use uma alternativa «plausível» quando a reunião não discutiu nenhuma, e marque-a assim.
3. Uma decisão por ADR. Detalhe de implementação (schema, endpoints, payload) vai para o FDD.
4. Os números são os da reunião: 2 s, 1m/5m/30m/2h/12h, 24 h e 10 s.
5. O ADR-006 cita caminhos reais do código. O módulo src/modules/webhooks é PROPOSTO.
6. Não use metas que a reunião não deu (99,9%, p95) nem coisas que ela não pediu.
7. Cada ADR deve ter de 1 a 2 páginas.

Ao fim, liste as afirmações que você não conseguiu ligar a uma fonte.
```

**Prompt 2: revisão independente pelo Codex** (versão do FDD). A ideia de pedir a visão de outra IA foi minha. O prompt foi adaptado para cada documento, sempre com a mesma estrutura: fontes da verdade, o que o enunciado exige, o que procurar, formato da resposta e proibição de inventar achado.

```text
Você é revisor independente de um FDD (Feature Design Document). Não altere nenhum arquivo;
não rode npm, testes nem a aplicação. Só leia.

Fontes da verdade: TRANSCRICAO.md (uma reunião) e o código em src/, prisma/ e tests/.
Contexto já revisado: docs/RFC.md e docs/adrs/.
Objeto da revisão: docs/FDD.md. Ele marca como «(proposta do FDD)» o que a reunião não
decidiu; isso é permitido, desde que esteja marcado.

[lista do que o enunciado exige no FDD]

Procure:
1. Afirmação sobre o código existente que está errada (confira no arquivo).
2. Escolha que a reunião não fez e que NÃO está marcada como proposta.
3. Citação [hh:mm] Nome que não diz o que o FDD atribui.
4. Contradição com a reunião, o RFC ou os ADRs.
5. Furo técnico: fluxo que não fecha, condição de corrida, caso de borda sem tratamento,
   critério de aceite que não dá para testar, erro da matriz que nunca seria lançado.
6. Requisito do enunciado não atendido.

Responda em português, em lista: gravidade, trecho, problema, evidência. No fim, 3 linhas
sobre o que está bom. Se não achar problema num item, diga «nada encontrado»; não invente
achado.
```

**Prompt 3: conferência do tracker por amostra.** O script garante que a fala citada existe; este prompt verifica se ela sustenta o item.

```text
Abaixo estão 30 linhas sorteadas de docs/TRACKER.md. Para cada linha:
1. Abra o item no documento indicado e confira se o «Conteúdo» resume o item com fidelidade.
2. Se Fonte = TRANSCRICAO, diga se a fala em «Localização» SUSTENTA o item (não basta
   mencionar o assunto). Se outra fala sustentaria melhor, indique qual.
3. Se Fonte = CODIGO, confira se o arquivo existe e tem relação direta com o item.
Responda uma linha por item: ID, veredito (OK / FRACA / ERRADA), motivo curto.
```

## Iterações e ajustes

Foram **6 iterações principais** depois da primeira versão de cada documento: uma por revisão do Codex (ADRs, RFC, FDD, PRD e tracker) e uma decisão minha sobre a contagem de tentativas. Em cada revisão, o Claude conferiu cada apontamento contra a transcrição antes de aplicar.

| # | Documento | O que estava errado | O que mudou |
|---|---|---|---|
| 1 | ADRs | Afirmações além da reunião: «cada mudança gera exatamente um evento» ignorava o filtro por status; «os clientes esperam ordem» distorcia [09:14] Marcos, que diz o contrário; o snapshot do payload ([09:52]) e o UUID ([09:51]) estavam ausentes. **9 de 12 apontamentos aceitos.** | Textos reescritos com a fonte certa. Recusados com motivo: `X-Webhook-Id` e 64 KB não viram ADR, porque o enunciado manda headers e limites para o FDD e [09:24] Larissa diz que os 64 KB «não é decisão arquitetural separada» |
| 2 | ADR-003 | **A reunião se contradiz**: [09:17] Diego lista 5 intervalos que somam «quase 15 horas»; [09:48] Larissa resume «total 5 tentativas». Com 5 chamadas no total só cabem 4 intervalos (~2 h 36 min), o que derruba o próprio argumento contra 3 tentativas. A primeira versão escolheu uma leitura sem avisar | **Decisão minha**: 1 envio inicial + 5 retentativas, no máximo 6 chamadas. O ADR-003 mostra a ambiguidade e a escolha, e os 4 documentos usam a mesma frase |
| 3 | RFC (e ADRs 002 e 005) | **Erro de raciocínio**: com um worker só, «os eventos de um pedido chegam em ordem». Com retentativa, isso quebra: o PROCESSING espera 1 minuto e o SHIPPED do mesmo pedido sai antes. A própria reunião deixou passar ([09:12] Diego), e a IA repetiu. Também: uma «questão em aberto» sobre o timestamp na assinatura já estava decidida em [09:22] Sofia; três perguntas da IA estavam atribuídas a falas que não as continham. **13 de 15 aceitos** | Ordem com retentativa virou risco no RFC e consequência no ADR-002. Questões criadas na revisão foram para uma seção separada, «Pontos novos desta revisão», para não parecer que vieram da reunião. O detalhe de implementação saiu do RFC |
| 4 | FDD | **Furos de engenharia**: selecionar o lote e marcar como «processando» eram dois passos (corrida com dois processos); dois replays simultâneos reenviariam duas vezes; uma URL https podia apontar para a rede interna (SSRF); o status FAILED tinha dois sentidos; dois códigos de erro da matriz nunca seriam lançados. **20 apontamentos, todos aceitos ou parcialmente aceitos** | Aquisição atômica do lote com `claim_id`; replay com `UPDATE … WHERE replayed_at IS NULL`; bloqueio de destinos internos; FAILED sempre com DLQ; caminho de lançamento para cada erro; métricas acionáveis sem biblioteca nova. Tudo marcado como proposta do FDD |
| 5 | PRD | **Plano afirmado como fato**: «prazo de 3 sprints confirmado com a Atlas ([09:47] Marcos)», quando a fala é «Eu confirmo prazo com eles», no futuro, e os 3 sprints foram um «chute» da Larissa ([09:46]). Metas sem fonte (p95, «3 de 3 clientes») sem marcação. **14 de 15 aceitos** | Prazo como estimativa a confirmar; metas propostas marcadas como tal; um requisito que prometia ordem foi reescrito |
| 6 | Tracker | A conferência por amostra de 30 linhas achou **0 erradas e 9 fracas**: itens que juntam duas falas mostravam só a primeira | A localização passou a trazer até duas falas, separadas por «;», cada uma no formato `[hh:mm] Nome` |

**O que aprendi com as iterações.** O tipo de erro mudou conforme o documento ficava mais consolidado. Nos ADRs, foram citações imprecisas. No FDD, furos de engenharia que nenhuma citação resolveria. No PRD, o risco foi afirmar como fato o que ainda era plano. A revisão por uma segunda IA foi útil justamente por não estar ancorada nas conclusões da primeira, mas não foi aceita às cegas: 4 apontamentos foram recusados com motivo, e as decisões de julgamento ficaram comigo.

Decisões minhas registradas durante o trabalho:
- a DLQ é uma tabela separada, `webhook_dead_letter`, como a reunião fixou em [09:18] e [09:48];
- a contagem de tentativas, descrita na linha 2 da tabela acima;
- pedir a revisão independente do Codex;
- rodar os documentos nas skills que mantenho.

## Como navegar a entrega

| Ordem | Arquivo | Para quê |
|---|---|---|
| 1 | [docs/PRD.md](docs/PRD.md) | O problema, quem usa, metas, escopo e requisitos |
| 2 | [docs/RFC.md](docs/RFC.md) | A proposta técnica, as alternativas descartadas e o que ficou em aberto |
| 3 | [docs/adrs/](docs/adrs/) | Seis decisões, uma por arquivo: [001 outbox](docs/adrs/ADR-001-outbox-no-mysql.md) · [002 worker](docs/adrs/ADR-002-worker-separado-em-polling.md) · [003 retry e DLQ](docs/adrs/ADR-003-retry-com-backoff-e-dlq.md) · [004 at-least-once](docs/adrs/ADR-004-at-least-once-com-x-event-id.md) · [005 HMAC](docs/adrs/ADR-005-hmac-sha256-secret-por-endpoint.md) · [006 padrões do projeto](docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |
| 4 | [docs/FDD.md](docs/FDD.md) | Como construir: dados, fluxos, contratos, erros, resiliência, observabilidade e integração com o código |
| 5 | [docs/TRACKER.md](docs/TRACKER.md) | De onde veio cada item: 182 itens, 94% com fonte na reunião ou no código, e os 10 que são propostas, listados à parte |

**Convenções.**
- `[hh:mm] Nome` remete à [TRANSCRICAO.md](TRANSCRICAO.md).
- «(proposta do FDD)» ou «proposta por este PRD» marca o que a reunião não decidiu.
- IDs como `PRD-FR-03`, `RFC-ALT-02` e `FDD-CONTRATO-05` são os mesmos nos documentos e no tracker.
- Os únicos caminhos citados que ainda não existem são os arquivos novos da feature, `src/modules/webhooks/*` e `src/worker.ts`, sempre marcados como «a criar».
