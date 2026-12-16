# Entrega repositorio-de-plugin-revisao · os 3 apontamentos da revisão da PR #23

Vai na **mesma branch da PR #23** (`feat/plugin-repositories`), como commit novo. Não abre PR nova.

Zip: `repositorio-de-plugin-revisao.zip` (4 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/repositorio-de-plugin-revisao.zip
git switch feat/plugin-repositories && git pull --ff-only
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `99/99 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira.

Os casos novos estão todos no passo `repositório de plugin sem remoto (U4): ...`. Só rodaram no Mac até agora;
se esse passo falhar, estes são os três pontos a olhar:

- mapa: `explain scripts/run.mjs` tem de mostrar só a skill `pl-raiz` como quem usa, e `explain skills/comum/util.mjs` também;
- configurar num plugin com ESLint e Jest na raiz (`plugin-com-lint`): `agentes` sem verificação, `skills` e `scripts` só com `sintaxe`, `app` com `lint,testes`;
- `sintaxe.mjs` num `.cjs` com `export`: a linha do erro tem de ser 2 (no Windows o caminho vem com `C:\`, e o aviso do Node vem antes).

```bash
git status --short
```

Esperado: exatamente estes 4 arquivos com `M`:

```
 M scripts/core/bchivemap.mjs
 M scripts/core/configurar.mjs
 M scripts/core/sintaxe.mjs
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add scripts/core/bchivemap.mjs scripts/core/configurar.mjs scripts/core/sintaxe.mjs testes/smoke.mjs
git commit -F - <<'EOF'
fix: plugin citations keep the root anchor, layers skip root checks they cannot run and syntax errors keep their line

Mapa: a citação "$PLUGIN_ROOT/scripts/run.mjs" numa skill que tem o seu
scripts/run.mjs ligava no script da skill, e "../x" perdia o "../". A
variável antes do caminho passa a marcar caminho a partir da raiz do
plugin, procurado da raiz do repositório até a pasta de quem cita; o "../"
é resolvido a partir de quem cita.

configurar: num plugin com ESLint ou Jest na raiz, as camadas skills,
agentes e scripts herdavam lint e testes (.ts) e o --provar parava em
SEM ARQUIVO. Em repositório de plugin, verificação da raiz que lê arquivo
por extensão só vai à camada dona de um arquivo dessa extensão.

sintaxe.mjs: aviso do Node antes do local do erro ("export" num .cjs)
deixava a linha em 0.

Smoke com os três casos.
EOF
git push
```

## 4. Responder na PR e resolver as conversas

Não use o "Commit suggestions" do Copilot: as três correções já vão no zip, com teste, e duas delas são
diferentes da sugestão (na do `configurar.mjs` a sugestão sozinha não resolvia).

**`scripts/core/bchivemap.mjs`, linha 396 (âncora da raiz e `../` na citação) · Medium:**
Corrigido. A variável antes do caminho (`$PLUGIN_ROOT`, `$env:PLUGIN_ROOT`) marca caminho a partir da raiz do
plugin: o arquivo é procurado da raiz do repositório até a pasta de quem cita, então o script da raiz ganha do
script da skill com o mesmo caminho, e plugin numa subpasta do repositório continua resolvendo. O `../` fica na
citação e é resolvido a partir de quem cita. Sem arquivo nesses lugares, valem as regras de antes (caminho que
fecha com um arquivo só, depois nome único); dois candidatos continuam sem aresta.

**`scripts/core/configurar.mjs`, linha 126 (camada só de documentação herda verificação da raiz) · Medium:**
Corrigido de outro jeito. Reproduzi e a sugestão (`soDaPasta` na camada sem código) cobria só `agentes`: `skills`
e `scripts` têm `.mjs`, herdavam `lint` e `testes` (extensão `.ts`) e paravam no mesmo `SEM ARQUIVO`. A regra
ficou no ponto que distribui as verificações: em repositório de plugin, verificação da raiz que lê arquivo por
extensão só vai à camada dona de um arquivo dessa extensão. Camada com `.ts` continua com `lint` e `testes`.

**`scripts/core/sintaxe.mjs`, linha 28 (aviso do Node antes do local do erro) · Medium:**
Corrigido como sugerido (modo de várias linhas na expressão). Reproduzi no Node 22 também, não só no 24.

Depois do merge, me diga o commit para eu mover a tag `banco/main` e atualizar a passagem.
