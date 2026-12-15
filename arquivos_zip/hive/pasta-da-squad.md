# Entrega pasta-da-squad · `.bchive/` de dados na pasta da squad (U3)

PR nova, a partir da main atualizada. **Só depois do merge da PR #20** (U2, com a revisão dela): este zip foi
gerado por cima da U2 e os arquivos dele já trazem o que a U2 mudou.

Zip: `pasta-da-squad.zip` (14 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 0. Conferir que a U2 está na main (Git Bash, na raiz do clone do plugin)

```bash
git switch main && git pull --ff-only
grep -c "Actions the scripts print" com.github.copilot/agents/bchive.agent.md
```

Esperado: `1`. Se der `0`, a PR #20 ainda não entrou: pare aqui e aplique esta entrega só depois do merge dela.

## 1. Aplicar

```bash
ZIP=~/Downloads/pasta-da-squad.zip
git switch -c feat/squad-folder-data
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `98/98 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira. Os casos novos estão
no passo que começa com `pasta da squad (U3):`; os dois passos `workspace:` tiveram três conferências trocadas
(a pasta de cima agora tem `.bchive/`).

```bash
git status --short
```

Esperado: exatamente estes 14 arquivos com `M`:

```
 M README.md
 M com.github.copilot/agents/bchive-discovery.agent.md
 M scripts/core/bchive.mjs
 M scripts/core/bchivemap.mjs
 M scripts/core/hook.mjs
 M scripts/core/lib/comum.mjs
 M scripts/core/tour.mjs
 M skills/bch-doctor/SKILL.md
 M skills/bch-init/SKILL.md
 M skills/bch-init/assets/referencias/contrato.md
 M skills/bch-init/scripts/init.mjs
 M skills/bch-mapa/SKILL.md
 M skills/bch-start/SKILL.md
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add README.md com.github.copilot/agents/bchive-discovery.agent.md scripts/core/bchive.mjs scripts/core/bchivemap.mjs scripts/core/hook.mjs scripts/core/lib/comum.mjs scripts/core/tour.mjs skills/bch-doctor/SKILL.md skills/bch-init/SKILL.md skills/bch-init/assets/referencias/contrato.md skills/bch-init/scripts/init.mjs skills/bch-mapa/SKILL.md skills/bch-start/SKILL.md testes/smoke.mjs
git commit -F - <<'EOF'
feat: squad folder keeps a data-only .bchive/ with map summary, map query, state and next step

A pasta com vários repositórios (fora de Git) ganha uma .bchive/ só com dados:
mapa/resumo.md (um bloco por repositório preparado, dentro de um teto) e
estado/workspace.json (o que o init achou em cada um). Nunca bin/, bchive.json
nem verificacao.json: na pasta os scripts são sempre os do plugin.

O mapa na pasta, pelo script do plugin: query, explain, resumo e status
perguntam a cada repositório preparado e respondem com o nome dele, com o
orçamento dividido. Os outros comandos rodam dentro do repositório.

Hook: o contexto da sessão cita o resumo e recomenda a consulta do mapa e o
estado pelo script do plugin, por caminho absoluto. "Mapa antes de busca"
vale na pasta, uma vez por sessão. Pasta com .bchive/ sem registro nesta
máquina continua ignorada.

bchive estado e proximo na pasta: uma linha por repositório com branch,
mudança, fase e próximo passo. O proximo ganhou --json dentro do repositório.
Na pasta o bchive só responde estado, proximo, doctor e mapa, e a cópia de um
repositório não responde por ela.

Skills bch-start, bch-mapa, bch-doctor e bch-init, agente de discovery,
contrato, README e passeio dizem o que a pasta guarda e qual script roda nela.
EOF
git push -u origin feat/squad-folder-data
```

## 4. PR

**Título:**

```
feat: squad folder keeps a data-only .bchive/ with map summary, map query, state and next step
```

**Descrição:**

```
## O que muda

No teste real numa pasta com seis repositórios, a pasta da squad não tinha nada próprio: sem resumo do mapa, sem
"mapa antes de busca", e `estado` e `proximo` não rodavam nela. O agente listava arquivos para descobrir onde
cada repositório estava.

- O init na pasta grava uma `.bchive/` só com dados: `mapa/resumo.md` (um bloco por repositório preparado, com
  um teto para a pasta inteira) e `estado/workspace.json` (o que o init achou em cada repositório). A pasta nunca
  ganha `bin/`, `bchive.json` nem `verificacao.json`: nela os scripts são sempre os do plugin. Se o init achar
  um desses na `.bchive/` da pasta, avisa que não criou e que nada disso é lido.
- Mapa na pasta, pelo script do plugin: `query`, `explain`, `resumo` e `status` perguntam a cada repositório
  preparado e respondem com `## <repositório>`, com o orçamento dividido entre eles. Os outros comandos do mapa
  rodam dentro do repositório. A cópia de `.bchive/bin/` de um repositório não responde pela pasta: recusa e
  mostra o comando do plugin.
- Hook, com a pasta aberta: o contexto da sessão cita o `resumo.md` e traz, por caminho absoluto, o comando do
  plugin para consultar o mapa e para ver o estado. "Mapa antes de busca" passa a valer na pasta: um agente do
  fluxo que busca sem consultar é negado uma vez por sessão, com o comando do plugin. Pasta com `.bchive/` que o
  init desta máquina não registrou continua ignorada.
- `bchive estado` e `bchive proximo` na pasta: uma linha por repositório com branch, mudança, fase e próximo
  passo (quem faz, a pasta a abrir e o comando nas duas formas), com `--json`. Dentro do repositório os dois
  seguem como eram; o `proximo` ganhou `--json`.
- Na pasta o `bchive.mjs` só responde `estado`, `proximo`, `doctor` e `mapa`; os outros comandos recusam com
  código 2 e mostram o comando do repositório. O doctor da pasta passa a reconhecer a pasta pelo registro, não
  pela falta de `.bchive/`.
- `bch-start` na pasta roda o `estado` do plugin no lugar de listar arquivos. `bch-mapa`, `bch-doctor`,
  `bch-init`, o agente `bchive-discovery` (lê o `resumo.md` da pasta) e o contrato (seção 4) dizem o que a pasta
  guarda. README e passo 1 do passeio atualizados.
- Plano, implementação, revisão e canário continuam por repositório, com a pasta dele aberta.

## Como foi testado

- Smoke 98/98 no Git Bash. Passo novo `pasta da squad (U3):` conteúdo da `.bchive/` da pasta (só os dados);
  consulta do mapa devolvendo dos dois repositórios, com o orçamento dividido; negação da busca uma vez e
  liberação depois da consulta; `estado` e `proximo` com uma linha por repositório; comandos de repositório e a
  cópia de um repositório recusando na pasta; pasta com `.bchive/` sem registro ignorada pelo hook. Os casos
  falham no código anterior.

## Depois do merge

Atualize o plugin, recarregue a janela e rode `/bia-credit-hive:bch-init` na pasta da squad, escolhendo os
repositórios: é esse init que grava os dados da pasta. Nada a apagar.
```

## 5. Depois do merge e da versão publicada (na pasta da squad)

Atualize o plugin, rode *Developer: Reload Window* e, num chat novo com o agente **bchive**, na pasta Cockpit
Agências:

```
/bia-credit-hive:bch-init
```

Responda `todos` para os seis repositórios. Esperado:

- a linha `dados da pasta` no fim da saída, e na pasta só `.bchive/mapa/resumo.md` e `.bchive/estado/`
  (sem `bin/`, `bchive.json` nem `verificacao.json`);
- num chat novo, `/bia-credit-hive:bch-start`: uma linha por repositório com branch, mudança, fase e próximo
  passo, sem o agente listar arquivos;
- pedindo ao agente para localizar código: a primeira busca é negada uma vez e ele consulta o mapa pelo script
  do plugin, com a resposta separada por repositório.

Se o agente rodar script de dentro de `.bchive/bin/` de um repositório a partir da pasta, ou listar arquivos
no lugar do `estado`, me traga a saída inteira e a resposta dele.

Depois do merge, me diga o commit para eu mover a tag `banco/main` e atualizar a passagem.
