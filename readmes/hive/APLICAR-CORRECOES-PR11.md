# Correções da PR #11 na branch `feat/bch-comandos-agentes-vault`

Aqui estão os 12 apontamentos da revisão do Copilot (commit `baf8dc1`) corrigidos: 2 High e 10 Medium. Cada um tem um
caso no teste de fumaça, que falha no código revisado.

- Smoke: **89/89** no pacote. Lint: zero aviso. `node --check` passou em todo `.mjs`.
- Mudam 7 arquivos. Todos estão em `pr11-correcoes.zip`, com os caminhos a partir da raiz do plugin.
- Nada da fonte completa vai para o computador da empresa.

Os comandos são para o Git Bash. Troque `CLONE` pela pasta do clone do plugin.

## 1. Aplicar na branch

```bash
CLONE=~/repos/bia-credit-hive-plugin      # ajuste
cd "$CLONE"
git switch feat/bch-comandos-agentes-vault
git pull --ff-only
git status --short                         # tem que sair vazio
unzip -o ~/Downloads/pr11-correcoes.zip -d .
git status --short
```

O `git status` tem que mostrar exatamente estes 7 arquivos, como `M`:

```
 M com.github.copilot/agents/bchive-archive.agent.md
 M scripts/core/bchive.mjs
 M scripts/core/lib/personalizacao.mjs
 M scripts/core/lib/vault-contexto.mjs
 M scripts/core/uso.mjs
 M skills/bch-agentes/SKILL.md
 M testes/smoke.mjs
```

## 2. Validar

```bash
node testes/smoke.mjs
# última linha esperada: 89/89 passos ok.
npx --yes eslint@9 -c ~/eslint-hive.config.mjs scripts skills/*/scripts testes && echo "lint ok"
find . -name '*.mjs' -not -path './node_modules/*' -print0 | xargs -0 -n1 node --check && echo "sintaxe ok"
```

O `~/eslint-hive.config.mjs` é o mesmo da aplicação do pacote. Se a rede bloquear o `npx`, rode só o `node --check`.

## 3. Commit e push

```bash
git add com.github.copilot/agents/bchive-archive.agent.md scripts/core/bchive.mjs scripts/core/lib/personalizacao.mjs \
  scripts/core/lib/vault-contexto.mjs scripts/core/uso.mjs skills/bch-agentes/SKILL.md testes/smoke.mjs
git commit -F - <<'FIM'
fix: address PR #11 review (symlinks, notes scope, agent backups, discovery context, usage names)

- notas never reads or writes through a symbolic link, takes only the notes of the change
  (explicit paths, or pending ones no other closed change claimed); archive adds each note, not the folder.
- Agent repair never writes through a link (a .github/agents link to a plugin agent stays untouched),
  backups keep the whole path, and /bch-agentes applies only to the agent asked for.
- Discovery: Vault found under COPILOT_HOME, notes without valid frontmatter left out, team rule files
  outside Git included, scores kept per session with a notice when another chat wrote the package.
- Usage: tokens of the merged bchive-prototipo agent count under bchive-discovery; an unprefixed skill is renamed
  only inside a flow agent.
FIM
git push
```

## 4. O que responder em cada apontamento

| # | Apontamento | Correção | Caso no smoke |
| --- | --- | --- | --- |
| 1 | High: a normalização de notas segue o link simbólico | Link em qualquer parte do caminho (a nota, a pasta dela ou `conhecimento/notas/`) é erro, e nada é lido nem escrito. O registro também não é escrito por link. | nota que é link para fora do repositório: o arquivo de fora não muda |
| 2 | High: o reparo de agentes escreve através de link | O inventário marca `link` (arquivo que é link, ou com caminho real fora da pasta do escopo) e o `corrigir` não escreve nele. Ele confere de novo na hora de gravar. | `.github/agents/travado-link.agent.md` apontando para um agente de plugin: o plugin não muda |
| 3 | `git add conhecimento/notas/` sem notas | O agente lista cada nota no `git add` e nunca adiciona a pasta. | o texto do `bchive-archive` |
| 4 | `notas` mistura mudanças | Recebe os caminhos das notas da mudança. Sem caminhos, pega só as pendentes que nenhum outro fechar registrou. | nota registrada por outra mudança fica intocada; com caminho, só ele |
| 5 | Cópias de agentes se sobrescrevem | O nome da cópia leva o caminho inteiro. | `java/implement` e `angular/implement` geram duas cópias |
| 6 | `COPILOT_HOME` | A busca do plugin instalado usa `COPILOT_HOME` quando a variável existe. | Vault instalado sob um `COPILOT_HOME` próprio |
| 7 | Nota sem frontmatter válido | Nota sem frontmatter, ou com YAML inválido, fica fora do pacote e da contagem. | duas notas malformadas não aparecem |
| 8 | Regra do time fora do Git | Cada glob é percorrido a partir da pasta fixa dele. Glob que começa com curinga usa o Git, contando os não rastreados. | `.github/` ignorado e `**/regras-*.md` não rastreado entram |
| 9 | Sessões compartilham o pacote | Os pontos ficam por sessão (até 20). O pacote avisa quando outra conversa mandou mensagem nos últimos 15 min. O pacote continua um arquivo só, porque o agente não sabe o id da sessão: o risco fica na janela de segundos entre o hook e a leitura. | conversas A e B intercaladas: A mantém os pontos e recebe o aviso |
| 10 | Tokens no agente removido | A chamada com o agente antigo conta no atual, como os turnos. | 70 tokens do protótipo contam no `bchive-discovery` |
| 11 | Skill do dev vira do Hive | Skill sem prefixo só é renomeada quando rodou dentro de um agente do fluxo. | `review` fora do fluxo continua `review`; `plan` no `bchive-plan` vira `bch-plan` |
| 12 | `corrigir <nome>` aplica em todos | A prévia e o `--aplicar` usam o nome pedido. `--todos` só entra quando o dev pede todos. | o texto da `bch-agentes` |

Para resolver as conversas da revisão, responda em cada uma com a linha da tabela e o hash do commit.
