# Entrega nomes-do-hive-revisao · o apontamento da revisão da PR da R

Vai na **mesma branch da PR** (`fix/remove-adopt-command`), como commit novo. Não abre PR nova.

Zip: `nomes-do-hive-revisao.zip` (3 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/nomes-do-hive-revisao.zip
git switch fix/remove-adopt-command && git pull --ff-only
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `94/94 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira.

```bash
git status --short
```

Esperado: exatamente estes 3 arquivos com `M`:

```
 M scripts/core/bchive.mjs
 M scripts/core/lib/comum.mjs
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add scripts/core/bchive.mjs scripts/core/lib/comum.mjs testes/smoke.mjs
git commit -F - <<'EOF'
fix: old adopt usage events keep counting under the flow

O nome adotar volta à lista de apelidos históricos do relatório de uso:
evento antigo adotar (até a 1.x) conta junto com bch-adotar, e sessão
antiga só com /bch-adotar não vira "skill do dev". O inventário de
skills do init e do doctor pula esse nome; o comando continua fora
(24 skills). O smoke cobre os dois casos.
EOF
git push
```

## 4. Responder na PR e resolver a conversa

Não use o "Commit suggestions" do Copilot: a correção já vai no zip e cobre mais que o apontado (a
classificação da sessão, além da contagem).

**`scripts/core/lib/comum.mjs`, linha 757 (apelido histórico da `adotar`):**
Corrigido como sugerido: `adotar` voltou à lista de apelidos históricos e o inventário de skills do
`bchive.mjs` pula esse nome (o comando continua fora, 24 skills). Além da contagem separada de `adotar` e
`bch-adotar`, a falta do apelido fazia uma sessão antiga só com `/bch-adotar` entrar como "skill do dev" no
relatório; o smoke cobre os dois casos.

Depois do merge, me diga o commit para eu mover a tag `banco/main` e atualizar a passagem.
