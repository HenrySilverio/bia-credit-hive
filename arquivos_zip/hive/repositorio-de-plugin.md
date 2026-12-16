# Entrega repositorio-de-plugin · Hive em repositório de plugin, sem remoto ou fora do GitHub (U4)

PR nova, a partir da main atualizada (a main do banco já tem a U3 com a revisão, PR #21).

Zip: `repositorio-de-plugin.zip` (16 arquivos: 15 alterados e 1 novo, nada a remover). Os comandos supõem o zip em
`~/Downloads`; se estiver em outro lugar, troque o caminho em `ZIP=`.

## 0. Conferir que a U3 está na main (Git Bash, na raiz do clone do plugin)

```bash
git switch main && git pull --ff-only
grep -c "function queryFolder" scripts/core/bchivemap.mjs
```

Esperado: `1`. Se der `0`, a PR #21 não está na main: pare aqui.

## 1. Aplicar

```bash
ZIP=~/Downloads/repositorio-de-plugin.zip
git switch -c feat/plugin-repositories
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `99/99 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira. Os casos novos estão
todos no último passo, que começa com `repositório de plugin sem remoto (U4):`. Ele é o que mais depende do
Windows: roda `node --check` arquivo por arquivo e lê a linha do erro na saída do Node (`C:\...\arquivo.mjs:2`),
e cria uma branch e um commit num repositório de teste.

```bash
git status --short
```

Esperado: exatamente estes 16 arquivos, 15 com `M` e 1 com `??`:

```
 M README.md
 M com.github.copilot/agents/bchive-archive.agent.md
 M scripts/core/bchive.mjs
 M scripts/core/bchivemap.mjs
 M scripts/core/configurar.mjs
 M scripts/core/contexto.mjs
 M skills/bch-configurar/SKILL.md
 M skills/bch-fechar/SKILL.md
 M skills/bch-init/SKILL.md
 M skills/bch-init/assets/referencias/contrato.md
 M skills/bch-init/assets/referencias/mapa.md
 M skills/bch-init/scripts/init.mjs
 M skills/bch-mapa/SKILL.md
 M skills/bch-start/SKILL.md
 M testes/smoke.mjs
?? scripts/core/sintaxe.mjs
```

## 3. Commit e push

```bash
git add README.md com.github.copilot/agents/bchive-archive.agent.md scripts/core/bchive.mjs scripts/core/bchivemap.mjs scripts/core/configurar.mjs scripts/core/contexto.mjs scripts/core/sintaxe.mjs skills/bch-configurar/SKILL.md skills/bch-fechar/SKILL.md skills/bch-init/SKILL.md skills/bch-init/assets/referencias/contrato.md skills/bch-init/assets/referencias/mapa.md skills/bch-init/scripts/init.mjs skills/bch-mapa/SKILL.md skills/bch-start/SKILL.md testes/smoke.mjs
git commit -F - <<'EOF'
feat: plugin repositories with no remote get neutral seeds, plugin layers, plugin map and closing without a PR

Hive em repositório de plugin, sem remoto ou fora do GitHub.

Sementes: o init só deixa o molde de MFE Angular em repositório Angular. Nos
outros o verificacao.json nasce vazio, com a marca do init, e a conferência
aponta o configurar até o --gravar. O perfil só lista camada com arquivo
rastreado. O mapa só fala de Java quando há arquivo Java.

configurar: reconhece o plugin (plugin.json na raiz com skills/ ou pasta de
agentes) e propõe as camadas skills, agentes e scripts, antes das camadas por
pasta, com a verificação sintaxe nas camadas que têm script. node --check só
confere o primeiro arquivo que recebe, então a verificação roda o sintaxe.mjs
do núcleo, que confere cada arquivo e a versão da base.

Mapa: skill, agente e hooks/hooks.json são nós. As arestas vêm do que o texto
cita: outro agente ou skill pelo nome (uses), script pelo caminho (calls). No
resumo, skills, agentes e hooks vêm primeiro.

Fechar: conhecimento dispensa --pr só em repositório sem remoto, e o registro
diz "sem PR (repositório sem remoto)". Com remoto o número continua obrigatório.

Init em pasta sem Git: o erro traz git init e o primeiro commit.

README, skills de init, configurar, mapa, fechar e start, agente de archive,
contrato e referência do mapa dizem o que muda.
EOF
git push -u origin feat/plugin-repositories
```

## 4. PR

**Título:**

```
feat: plugin repositories with no remote get neutral seeds, plugin layers, plugin map and closing without a PR
```

**Descrição:**

```
## O que muda

O teste de 15/12 (uma cópia do pacote do Hive como repositório Git sem remoto) mostrou que o fluxo roda, mas trata
o repositório como MFE Angular: o `verificacao.json` nascia com lint, tipos e jest, o perfil listava camadas
`src/app/core/**` que não existem, o `configurar` não propunha camada para skill nem agente, o mapa ignorava
Markdown e o fechar exigia número de PR. Outro host (Azure DevOps, GitLab, Bitbucket) não muda nada: o núcleo só
lê Git local.

- **Sementes.** O init só deixa o molde de MFE Angular em repositório Angular (`angular.json` ou `@angular/core`
  no `package.json` da raiz). Nos outros o `verificacao.json` nasce sem verificações e sem camadas, com a marca
  do init, e o init e o doctor mostram `PENDENTE verificacao` apontando o `/bch-configurar`. O `--gravar` do
  configurar tira a pendência, mesmo quando não há o que verificar (repositório só de Markdown).
- **Perfil.** Só lista camada que tem arquivo rastreado.
- **configurar.** Reconhece o plugin (`plugin.json` na raiz com `skills/` ou pasta de agentes) e propõe as
  camadas `skills`, `agentes` e `scripts`, antes das camadas por pasta. Nas camadas que têm script entra a
  verificação `sintaxe`. `node --check a.mjs b.mjs` só confere o primeiro arquivo, então ela roda o
  `scripts/core/sintaxe.mjs` (novo), que confere cada arquivo e a versão da base, na mesma saída JSON que a
  verificação já lê do ESLint. Plugin sem script fica sem verificação automática.
- **Mapa.** Skill (`SKILL.md`), agente (`*.agent.md`, ou `agents/*.md` na raiz) e `hooks/hooks.json` são nós.
  As arestas vêm do que o texto cita: outro agente ou skill pelo nome (`uses`, sempre INFERRED) e script pelo
  caminho (`calls`). `explain <skill, agente ou script>` responde quem usa, e `affected` num script chega às
  skills, agentes e hooks que o citam. No resumo, skills, agentes e hooks vêm primeiro. O aviso "Java sem jdeps"
  só aparece com arquivo Java.
- **Fechar.** `bchive conhecimento <pasta>` dispensa `--pr` só quando o repositório não tem remoto, e o registro
  diz `PR: sem PR (repositório sem remoto)`. Com remoto o número continua obrigatório.
- **Init em pasta sem Git.** O erro traz `git init && git add . && git commit -m "chore: first commit"` e diz
  que não precisa de remoto.
- **README.** Seção "Repositório de plugin, sem remoto ou fora do GitHub", com `ticket.noId`, `ticket.padrao`
  e `qa.exigir`. Skills de init, configurar, mapa, fechar e start, agente de archive, contrato e referência do
  mapa atualizados.

## Como foi testado

- Smoke 99/99 no Git Bash. Passo novo `repositório de plugin sem remoto (U4):` init com código 0 e semente
  vazia; repositório Angular mantém o molde e o perfil só lista a camada que existe; mapa com skill, agente e
  hook, citação por nome e por caminho; configurar com as três camadas, `--provar` e `--gravar`; inventário do
  Vault; fechar sem PR e recusa com remoto; uma mudança reprovada pelo `verificar` por erro de sintaxe no
  segundo arquivo do diff; repositório só de Markdown; pasta sem Git. Os casos falham no código anterior.
- Numa cópia do pacote do Hive como repositório sem remoto: init com código 0, mapa de 190 para 231 nós,
  `explain` de skill, agente e script respondendo quem usa, `--provar` ok nas três camadas com script.

## Limites conhecidos

- Citação por nome é INFERRED: pode ligar por coincidência de nome.
- A versão da base de um `.js` é lida sem o `"type"` do `package.json` da pasta (o Node detecta a sintaxe de
  módulo).

## Depois do merge

Em repositório que não é Angular e ainda está com o molde: nada muda sozinho (o init não troca arquivo do time).
O init continua mostrando a pendência do molde e o `/bia-credit-hive:bch-configurar verificacao` resolve.
```

## 5. Teste manual da fatia 5.2 (depois do merge e da versão publicada)

Os dois casos que o smoke não cobre. Atualize o plugin, rode *Developer: Reload Window* e:

1. **`bchive-vault` num repositório de plugin.** Abra o clone de um plugin (o do próprio Hive serve), rode
   `/bia-credit-hive:bch-init` e depois, num chat novo com o agente **bchive-vault**, peça o inventário de um
   módulo (por exemplo `scripts/core`). Esperado: o inventário lista `.md` e `.mjs`, e o plano sai sem citar
   camada de Angular.
2. **Init dentro de um clone do Vault.** No clone do `reabilitai-vault`, rode `/bia-credit-hive:bch-init`.
   Esperado: código 0, `PENDENTE verificacao` apontando o configurar e, depois de
   `/bia-credit-hive:bch-configurar verificacao` com o `--gravar`, a pendência some (o configurar vai dizer
   "Sem verificação automática", que é o resultado certo ali).

Em qualquer um dos dois, se sair erro ou camada de MFE Angular, me traga a saída inteira.

Depois do merge, me diga o commit para eu mover a tag `banco/main`, avançar a `main` local e marcar a U4 na
passagem.
