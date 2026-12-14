# Entrega seguranca-a3-revisao · os 3 apontamentos da revisão da PR da A3

Vai na **mesma branch da PR da A3** (`fix/pasta-registrada-pelo-init`), como commit novo. Não abre PR nova.

Zip: `seguranca-a3-revisao.zip` (3 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/seguranca-a3-revisao.zip
git switch fix/pasta-registrada-pelo-init && git pull --ff-only
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `93/93 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira.

```bash
git status --short
```

Esperado: exatamente estes 3 arquivos com `M`:

```
 M scripts/core/hook.mjs
 M scripts/core/lib/comum.mjs
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add scripts/core/hook.mjs scripts/core/lib/comum.mjs testes/smoke.mjs
git commit -F - <<'EOF'
fix: estado sem link solto, núcleo inteiro conferido antes do mapa e wrapper da raiz em subpasta

O hook não grava em estado/ por link cujo destino ainda não existe.
Qualquer arquivo de bin/ alterado depois do init tira a recomendação do
mapa antes de busca, não só o script do mapa. O wrapper da raiz chamado
de uma subpasta, como o configurar propõe, não espera o aceite do dev.
O smoke cobre os três casos.
EOF
git push
```

## 4. Responder na PR e resolver as três conversas

Não use o "Commit suggestions" do Copilot: as correções já vão no zip (a terceira é mais restrita que a sugerida).

**`scripts/core/hook.mjs`, linha 342 (link sem destino):**
Corrigido: além do caminho real, o hook confere com `lstat` o arquivo, a `estado/` e a `.bchive/`; se qualquer
um for link, nada é gravado. Arquivo novo comum continua sendo criado. O smoke cobre a `estado/` e o
`agentes.json` como link para destino que não existe.

**`scripts/core/hook.mjs`, linhas 588-589 (núcleo inteiro):**
Corrigido: a negação "mapa antes de busca" confere todos os arquivos registrados de `bin/`, igual ao início da
sessão. O smoke altera `bin/lib/comum.mjs` (e não o script do mapa) e confere que o mapa não é recomendado.

**`scripts/core/lib/comum.mjs`, linha 843 (wrapper da raiz):**
Corrigido: `../mvnw` e `../gradlew` (e `.cmd`/`.bat`, com `/` ou `\`) não esperam aceite quando a verificação
tem `pasta` de subprojeto, que é como o `configurar` os propõe. Com `pasta` vazia, com outro nome de programa
ou com mais de um `..`, o aceite continua sendo pedido. O smoke cobre os dois lados.
