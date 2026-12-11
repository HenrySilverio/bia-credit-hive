# Entrega seguranca-a2-revisao · os 4 apontamentos da revisão da PR #14 (A2)

Vai na **mesma branch da PR #14** (`fix/verificacao-sem-shell`), como commit novo. Não abre PR nova.

Zip: `seguranca-a2-revisao.zip` (2 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

O `smoke.mjs` deste zip já traz a correção da revisão da A1 (PR #13). Se a `seguranca-a1-revisao` ainda não
entrou na main, aplique-a antes na PR #13: sem ela, fora do Windows, o caso do `git` sem permissão de execução
falha no smoke (no Git Bash do Windows esse caso é pulado).

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/seguranca-a2-revisao.zip
git switch fix/verificacao-sem-shell && git pull --ff-only
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `92/92 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira.

```bash
git status --short
```

Esperado: exatamente estes 2 arquivos com `M`:

```
 M scripts/core/verificar.mjs
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add scripts/core/verificar.mjs testes/smoke.mjs
git commit -F - <<'EOF'
fix: verificação sem shell entende aspas, .exe no nome e comando sem marcador

O comando com marcador é separado em palavras respeitando aspas. Programa
escrito com .exe é achado no PATH do Windows. A recusa de nome que começa
com "-" só vale para os nomes que o comando recebe: comando sem marcador
roda como antes. O smoke cobre os três casos e volta a conferir que os
dois builds do mapa terminam bem.
EOF
git push
```

## 4. Responder na PR e resolver as quatro conversas

**`scripts/core/verificar.mjs`, linha 274 (raízes sem marcador):**
Corrigido: só entram na conferência os nomes cujo marcador está no comando. Comando sem marcador roda como
antes. O smoke cobre o caso.

**`scripts/core/verificar.mjs`, linha 281 (aspas):**
Corrigido: o comando é separado em palavras respeitando aspas simples e duplas, e as aspas saem do argumento;
continua sem shell. O smoke passou a usar um script com espaço no nome (`node "eco 2.mjs" --x {arquivos}`).

**`scripts/core/verificar.mjs`, linha 289 (`.exe` duplicado):**
Corrigido: o `.exe` do nome é retirado antes da busca no PATH do Windows; caminho explícito não muda.

**`testes/smoke.mjs`, linhas 2480-2481:**
Corrigido: o passo volta a conferir status 0 do `atualizar` e status 0 com `TS L1` do build direto, antes do
marcador (mesma correção da revisão da PR #13).
