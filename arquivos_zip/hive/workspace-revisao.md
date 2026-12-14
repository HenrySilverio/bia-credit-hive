# Entrega workspace-revisao · os 4 apontamentos da revisão da PR da B

Vai na **mesma branch da PR da B** (`feat/workspace-init`), como commit novo. Não abre PR nova.

Zip: `workspace-revisao.zip` (5 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/workspace-revisao.zip
git switch feat/workspace-init && git pull --ff-only
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `96/96 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira. Os casos novos estão
nos dois passos que começam com `workspace:`.

```bash
git status --short
```

Esperado: exatamente estes 5 arquivos com `M`:

```
 M scripts/core/bchive.mjs
 M scripts/core/hook.mjs
 M scripts/core/lib/comum.mjs
 M scripts/core/lib/validar.mjs
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add scripts/core/bchive.mjs scripts/core/hook.mjs scripts/core/lib/comum.mjs scripts/core/lib/validar.mjs testes/smoke.mjs
git commit -F - <<'EOF'
fix: workspace writes across repositories denied and removed repositories left out

Na pasta com vários repositórios, escrita que junta arquivo de um
repositório preparado com outro lugar é negada: cada chamada de escrita
fica dentro de um repositório, com as guardas dele. Repositório que saiu
da pasta deixa de contar no hook mesmo com o registro ainda na máquina
(contexto da sessão, repositório do evento e pacote do discovery). O
doctor da pasta responde em JSON com --json. Relacionado: de outro ticket
é erro mesmo quando o outro briefing ainda não existe. O smoke cobre os
quatro casos.
EOF
git push
```

## 4. Responder na PR e resolver as quatro conversas

Não use o "Commit suggestions" do Copilot: as correções já vão no zip, com teste, e duas delas ficam num lugar
só em vez de repetidas (a lista de repositórios prontos).

**`scripts/core/hook.mjs`, linha 513 (escrita que junta repositórios) · High:**
Corrigido: escrita na pasta que toca um repositório preparado e não cabe inteira nele (outro repositório, pasta
comum, fora da pasta) é negada, pelo caminho escrito ou pelo real; a mensagem pede uma chamada por repositório.
Escrita só fora dos preparados segue sem fluxo, como antes. O smoke manda um patch com o veredito do `front`
junto de um arquivo do `bff`, da pasta comum e de fora da pasta.

**`scripts/core/bchive.mjs`, linha 1623 (`doctor --json` na pasta) · Medium:**
Corrigido: com `--json` a pasta responde `{ em, somenteLeitura, pasta, registrados, repos }`, e cada item de
`repos` tem `repo`, `nivel`, `txt` e o `resumo` do doctor daquele repositório. Sem `--json` o texto é o mesmo.
O código de saída continua 1 quando algum repositório tem item grave.

**`scripts/core/hook.mjs`, linha 343 (repositório removido) · Medium:**
Corrigido na leitura do registro da pasta (`lerWorkspace`, em `lib/comum.mjs`): ela devolve `prontos`, os
registrados que ainda estão na pasta com `.git`, `.bchive/` e registro próprio. O hook usa só essa lista nos
três pontos (repositório do evento, contexto da sessão e pacote do discovery), então a pasta removida não é
recriada nem anunciada. O doctor continua lendo a lista completa para dizer o que saiu da pasta.

**`scripts/core/lib/validar.mjs`, linhas 106-107 (ticket antes do aviso de arquivo ausente) · Medium:**
Corrigido: a chave do ticket é comparada antes; `Relacionado:` de outro ticket é erro, exista o outro briefing ou
não. Mesmo ticket e arquivo ausente continua aviso.

Depois do merge, me diga o commit para eu mover a tag `banco/main` e atualizar a passagem.
