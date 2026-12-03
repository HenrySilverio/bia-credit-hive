# Backlog do Hive: pendências e ideias

Dec 3, 2026 · @Henrique Silvério

Este backlog junta o que estava em aberto no Hive com as 8 ideias do doc "Hive mais enxuto e autônomo: ideias". É para discutir com a par, então cada item diz o que é, de onde veio, do que depende e quando está pronto.

**Fontes:** a passagem de 01/12 (a mais recente), o doc de ideias de 02/12 e os chats do projeto de 02 e 03/12. A tabela de ordem de execução de 30/11 está defasada: ela ainda manda abrir a PR `feat:`, que já teve merge em 01/12 (PR #7), e não traz o X6 nem a PR do README. Onde ela e a passagem divergem, valeu a passagem.

## Resumo em uma linha por onda

- **Onda 0, fechar a 1.2.0:** confirmar correções na main, PR do README, release e canário.
- **Onda 1, medir e pilotar:** linha de base antes de mexer, piloto do Vault, ajustes que o piloto mostrou.
- **Onda 2, enxugar:** limites por fase e menos agentes.
- **Onda 3, mais autônomo:** implement em laço, guarda de parada, revisão por fatia, contexto no subagente.
- **Estacionados:** itens que dependem de outra pessoa ou de dado que ainda não existe.

A regra que amarra tudo: nada da Onda 2 ou 3 entra sem a linha de base da Onda 1, porque é ela que diz se o Hive ficou melhor ou só diferente.

## Como ler as tabelas

- **Origem:** Passagem (pendência antiga), Ideia N (doc de 02/12) ou Novo (achado nos chats de 02 e 03/12).
- **Esforço e risco:** baixo, médio ou alto. É estimativa minha, para a conversa, não medida.
- **Pronto quando:** o critério para fechar o item.

## Onda 0: fechar a 1.2.0

| ID | Item | Origem | Esforço / risco | Depende de | Pronto quando |
| --- | --- | --- | --- | --- | --- |
| B01 | Confirmar que as correções da rodada 2 estão na main; se não estiverem, PR `fix:` | Passagem | baixo / baixo | nada | main conferida ou PR `fix:` aberta |
| B02 | PR `docs:` do README, com os textos de QA e PO | Passagem | baixo / baixo | OK do time nos textos | PR com merge |
| B03 | F10: aprovar o release, publicar e rodar o canário no Windows com a versão publicada | Passagem | baixo / médio | B01, B02 | versão estável no marketplace e canário verde |
| B04 | Acrescentar ao canário do B03 duas perguntas: os hooks `agentStop` e `subagentStart` disparam no VS Code com o harness Copilot e no app do Copilot? | Ideias 5 e 8 | baixo / baixo | B03 | resposta registrada na passagem, sim ou não por ambiente |
| B05 | Apagar ou regenerar a tabela de ordem de execução a partir da passagem | Novo | baixo / baixo | nada | uma fonte só para a ordem |

## Onda 1: medir e pilotar

| ID | Item | Origem | Esforço / risco | Depende de | Pronto quando |
| --- | --- | --- | --- | --- | --- |
| B06 | O1 + linha de base: rodar o eval-revisor e montar de 5 a 10 casos ponta a ponta no repositório do tour (X3), do ticket à PR, anotando turnos, paradas do dev e retrabalho | Passagem + Ideia 1 | baixo / baixo | B03 | números de antes gravados; os mesmos casos rodam de novo depois de cada onda |
| B07 | F1 piloto: primeira PR no `reabilitai-vault` (tira a entrada "Replace with" do índice). Pelos chats, a publicação de notas do dashboard já está em andamento | Passagem | médio / baixo | B03 | PR aberta e números do piloto anotados (alimentam F2 e P4) |
| B08 | Publicar validando só o que o Git enxerga: o `publicar` passa a checar uma cópia sem os arquivos ignorados (`git ls-files --cached --others --exclude-standard`). Hoje a pasta `.vscode` criada pelo editor dá erro falso | Novo (chat de 03/12) | baixo / baixo | nada | `.vscode`, `.idea` e `.DS_Store` deixam de bloquear; teste de fumaça cobre o caso |
| B09 | F11: confirmar com o banco a regra para `conhecimento/projeto/*.md` | Passagem | baixo / baixo | pessoa do banco | regra escrita na passagem |
| B10 | P4: decidir, com a saída do `doctor`, por que às vezes o chat não reconhece o Hive com o agente selecionado | Passagem | baixo / médio | dados do `doctor` de mais de uma máquina | causa confirmada ou item fechado como não reproduzível |
| B11 | Lições propostas a partir dos sinais da sessão, com aprovação humana mantida | Ideia 7 | baixo / baixo | nada (pode correr em paralelo) | o Hive sugere lições e o dev aprova ou descarta |

## Onda 2: enxugar

| ID | Item | Origem | Esforço / risco | Depende de | Pronto quando |
| --- | --- | --- | --- | --- | --- |
| B12 | Limites por fase, não por agente: o hook lê a fase em `.bchive/estado/`, que só os scripts escrevem. Uma versão com as duas regras valendo juntas antes de tirar a antiga | Ideia 2 | médio / médio | B06 | casos da linha de base passam com a regra nova; nenhum portão humano liberado |
| B13 | Dobrar `prototipo` e `archive` como skills do agente de entrada e tirar os shims deles | Ideia 3, parte 1 | médio / médio | B12, B06 | os casos dessas fases empatam ou melhoram contra a linha de base |
| B14 | Dobrar as demais fases no agente de entrada. Ficam como subagentes `gf`, `implementador` e `vault-extrator`; o `vault-revisor` vira uma lente do goldfish. De 12 agentes para cerca de 4 | Ideia 3, parte 2 | alto / médio | B13 | os 9 shims somem; quem piorar no eval volta a ser subagente |
| B15 | O2: decidir o mapa de modelos por fase no `bchive.json`, com dados da F7 | Passagem | baixo / baixo | B14 (menos agentes muda a lista) e dados de uso | mapa decidido ou mantido vazio de propósito |

## Onda 3: mais autônomo

| ID | Item | Origem | Esforço / risco | Depende de | Pronto quando |
| --- | --- | --- | --- | --- | --- |
| B16 | Implement em laço até o próximo portão humano, com até 2 tentativas por fatia | Ideia 4 | médio / médio | B12, B06 | o dev para só nos portões; decisão de commit tomada (ver pontos para a par) |
| B17 | Hook `agentStop` que não deixa o agente parar antes da hora | Ideia 5 | baixo a médio / médio | B04 com resposta sim | o agente não encerra com fatia pela metade nos casos da linha de base |
| B18 | Revisão curta por fatia: lente do goldfish com spec e padrões, ligada por configuração | Ideia 6 | médio / baixo | B14 | achados por fatia aparecem antes do review final |
| B19 | Contexto entregue ao subagente pelo `subagentStart` | Ideia 8 | médio / baixo | B04 com resposta sim; conversa com F3 | o subagente começa com o contexto sem o agente pedir |
| B20 | Mapa: aviso do `doctor` quando o grafo for mais antigo que o último commit, e registro de falha do `atualizar` em segundo plano (hoje falha em silêncio) | Novo (chat de 02/12) | baixo / baixo | nada | o `doctor` mostra o aviso e a falha fica num log |

## Estacionados: dependem de outra pessoa ou de dado

| ID | Item | O que falta para andar |
| --- | --- | --- |
| F9 | Tokens e modelo por sessão; o importador deve ler só os spans de chat | dado de telemetria da TI |
| F2 | Curador: manter o Vault em dia quando a mudança foi feita sem o Hive | números do piloto (B07) |
| F13 | Converter documentos do PM em notas | testar antes o Reusable AI Companion com fontes reais e construir só o que faltar |
| F3 | Consumo do Vault pelo grafo (hoje só o índice) | rever junto com B19 |
| F4 | Fluxo de aprovação por mudança (QA, PM ou os dois) | 2 ou 3 exemplos reais |
| F5 | Agente de segurança | checklist com o time de Segurança |
| X4 | Painel pessoal do dev | nada técnico; vem depois do F5 na ordem atual |
| F8 | Visão central do uso por squad | destino definido (não é o Jira) |
| F6 | Linha do tempo visual do caminho dos agentes | nada técnico; prioridade baixa |
| F12 | Hive no Claude, Kiro e Antigravity | canário de isolamento do revisor em cada ferramenta; fica mais simples depois de B12 e B14 |

## Como as ideias se ligam ao que já existia

- **Ideia 1 e O1/X3:** são o mesmo trabalho. O eval-revisor e o repositório do tour viram a linha de base.
- **Ideia 2 e F12/E2:** limite por fase não depende do nome do agente, o que ajuda a levar o Hive para outras ferramentas.
- **Ideia 3 e O2:** com menos agentes, o mapa de modelos fica menor; vale decidir o O2 depois.
- **Ideia 8 e F3/F11:** entregar contexto ao subagente é o caminho natural para o consumo do Vault.

## Pontos para discutir com a par

1. **Ordem das ondas:** a linha de base (B06) antes de qualquer enxugamento faz sentido para vocês, ou o piloto (B07) vem primeiro?
2. **Commit no implement em laço (B16):** o dev faz um commit no fim, o agente faz commit local atrás de uma configuração, ou um commit agrupado por portão?
3. **Até onde enxugar (B14):** 4 agentes é o alvo, ou vocês preferem parar depois de B13 e olhar os números?
4. **Regra dupla no B12:** quanto tempo as duas regras ficam valendo juntas antes de tirar a antiga, uma versão ou mais?
5. **Donos dos itens externos:** quem fala com o banco (B09), com a TI (F9) e com Segurança (F5)?
6. **Itens novos (B08 e B20):** entram já, por serem baratos, ou esperam a Onda 1 fechar?

## O que eu não consegui ver

- Se as correções da rodada 2 já estão na main (B01). A passagem de 01/12 ainda marca como pendente.
- O estado atual do piloto além do que aparece no chat de 03/12.
- Se os hooks `agentStop` e `subagentStart` disparam no ambiente do banco. Por isso B17 e B19 dependem do canário.
