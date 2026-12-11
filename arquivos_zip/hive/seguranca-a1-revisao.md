# Entrega seguranca-a1-revisao · os 2 apontamentos da revisão da PR da A1

Vai na **mesma branch da PR da A1** (`fix/hook-sem-codigo-do-projeto`), como commit novo. Não abre PR nova.

Zip: `seguranca-a1-revisao.zip` (2 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

Depois desta, use o `seguranca-a2.zip` **novo** (refeito em 11/12, 17h27): o antigo traz o `smoke.mjs` sem
esta correção e desfaria o apontamento 2.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/seguranca-a1-revisao.zip
git switch fix/hook-sem-codigo-do-projeto && git pull --ff-only
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `91/91 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira.

```bash
git status --short
```

Esperado: exatamente estes 2 arquivos com `M`:

```
 M scripts/core/lib/comum.mjs
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add scripts/core/lib/comum.mjs testes/smoke.mjs
git commit -F - <<'EOF'
fix: PATH pula arquivo sem permissão de execução e smoke confere os dois builds

A busca de git e jdeps no PATH só aceita arquivo com permissão de
execução, como o shell faz. O passo do smoke confere que o atualizar e o
build direto terminam bem antes de olhar o marcador.
EOF
git push
```

## 4. Responder na PR e resolver as duas conversas

**`scripts/core/lib/comum.mjs`, linha 191:**
Corrigido: o candidato do PATH agora precisa ter permissão de execução (`accessSync` com `X_OK`), mantendo a
restrição de pasta absoluta. O smoke ganhou o caso: um `git` sem permissão numa pasta anterior do PATH é pulado.

**`testes/smoke.mjs`, linhas 2480-2481:**
Corrigido: o passo confere que o `atualizar` termina com status 0 e que o build direto termina com status 0 e
informa `TS L1`, antes de olhar o marcador.
