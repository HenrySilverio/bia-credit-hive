# Entrega seguranca-a1 · hook não carrega código do projeto aberto

Primeira das duas PRs do prazo de seg 14/12, 12h. A `seguranca-a2` só entra **depois do merge desta**.

Zip: `seguranca-a1.zip` (6 arquivos, nada a remover). Os comandos abaixo supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/seguranca-a1.zip
git switch main && git pull --ff-only
git switch -c fix/hook-sem-codigo-do-projeto
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do PR)

```bash
node testes/smoke.mjs
```

Esperado: `91/91 passos ok`. Qualquer falha: pare, não abra a PR e me traga a saída inteira.

```bash
git status --short
```

Esperado: exatamente estes 6 arquivos com `M`:

```
 M scripts/core/bchivemap.mjs
 M scripts/core/hook.mjs
 M scripts/core/lib/comum.mjs
 M scripts/core/lib/vault-contexto.mjs
 M skills/bch-init/assets/referencias/mapa.md
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add scripts/core/bchivemap.mjs scripts/core/hook.mjs scripts/core/lib/comum.mjs \
  scripts/core/lib/vault-contexto.mjs skills/bch-init/assets/referencias/mapa.md testes/smoke.mjs
git commit -F - <<'EOF'
fix: hook não carrega código do projeto aberto

O mapa carrega o compilador TypeScript só da pasta do plugin (hoje não vem
com ele: TS fica no L1). git e jdeps rodam por caminho absoluto do PATH,
nunca da pasta atual. Passo novo no smoke.
EOF
git push -u origin fix/hook-sem-codigo-do-projeto
```

## 4. PR

**Título:** `fix: hook não carrega código do projeto aberto`

**Descrição:**

```markdown
## O que muda

- O mapa (`bchivemap`) carrega o compilador TypeScript só da pasta do plugin, nunca do repositório aberto
  nem da cópia em `.bchive/bin/`. O plugin não traz o TypeScript hoje, então o mapa de TS fica no L1 (regex);
  o `status` e o `build` dizem isso. Java segue no L2 com o `jdeps`.
- `git` e `jdeps` chamados pelo hook, pelo mapa e pelo contexto do discovery rodam pelo caminho absoluto
  achado no PATH, nunca de um arquivo com o mesmo nome na pasta atual.
- Referência do mapa (`mapa.md`) atualizada.

## Como testar

- `node testes/smoke.mjs`: 91/91 no Git Bash do Windows. Passo novo: "nenhum código do projeto aberto roda".

## Impacto

- Quem usava o L2 de TypeScript passa a ter o mapa de TS no L1. Nada mais muda para o dev.
```

Depois:
- Avise o Lucas na PR (ele se ofereceu para revisar).
- Depois do merge, me diga o commit para eu mover a tag `banco/main` e seguir com a `seguranca-a2`.
