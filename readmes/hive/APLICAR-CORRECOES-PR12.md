# Correções da PR #12 na branch `feat/reusable-ai-validator`

Os dois apontamentos da revisão do Copilot foram corrigidos (1 High e 1 Medium), cada um com um caso novo no teste de
fumaça.

- Smoke: **90/90** no pacote. Lint: sem erro. `node --check` passou nos dois arquivos.
- Mudam 2 arquivos: `scripts/core/lib/reusable-ai.mjs` e `testes/smoke.mjs`. Os dois estão em `pr12-correcoes.zip`,
  com os caminhos a partir da raiz do plugin. O `smoke.mjs` já inclui a correção do Windows sem link simbólico.

Comandos para o Git Bash. Troque `CLONE` pela pasta do clone do plugin.

## 1. Aplicar

```bash
CLONE=~/repos/bia-credit-hive-plugin      # ajuste
cd "$CLONE"
git switch feat/reusable-ai-validator
git pull --ff-only
git status --short                         # tem que sair vazio
unzip -o ~/Downloads/pr12-correcoes.zip -d .
git status --short
```

Saída esperada do `git status`:

```
 M scripts/core/lib/reusable-ai.mjs
 M testes/smoke.mjs
```

Se o `smoke.mjs` do Windows ainda não estava no commit, ele aparece aqui também. Está certo: é o mesmo arquivo.

## 2. Validar

```bash
node testes/smoke.mjs
# última linha esperada: 90/90 passos ok.
npx --yes eslint@9 -c ~/eslint-hive.config.mjs scripts skills/*/scripts testes && echo "lint ok"
node --check scripts/core/lib/reusable-ai.mjs && node --check testes/smoke.mjs && echo "sintaxe ok"
```

## 3. Commit e push

```bash
git add scripts/core/lib/reusable-ai.mjs testes/smoke.mjs
git commit -F - <<'EOF'
fix: address PR #12 review (validator crash detection, extensionless paths)

- Fall back to the internal catalog copy only when the reusable-ai CLI crashes
  (Node's own error output and no finding); any other nonzero exit is a refusal,
  even when a finding mentions TypeError or SyntaxError.
- Read extensionless paths (.github/CODEOWNERS, vault) after the rule code as the file.
- Smoke: links skipped where Windows does not allow creating them.
EOF
git push
```

## 4. O que responder em cada apontamento

| # | Apontamento | Correção | Caso no smoke |
| --- | --- | --- | --- |
| 1 | High: palavra de erro na saída vira falha de execução | Só cai na cópia interna quando o stderr traz a saída de erro do próprio Node (pilha, `node:internal`, `Error [ERR_…]`) e o validador não mostrou nenhum achado. Qualquer outra saída diferente de 0 é recusa, mesmo sem achado legível: uma interface mudada bloqueia, nunca aprova. | CLI que sai com 1 e cita `TypeError.md` e `SyntaxError` nos achados: recusa com 2 erros. CLI com código 2 e sem achado: recusa. CLI que lança `TypeError`: cai na cópia interna, com o motivo. |
| 2 | Medium: caminho sem extensão | Depois do código da regra, qualquer token antes de `: ` é o arquivo. Sem o código, só um token com `/` ou `.` conta, para que `Missing: x` continue na mensagem. | Achados em `vault/x.md`, `.github/CODEOWNERS` e `vault` ficam cada um no grupo do seu arquivo. |

Para resolver as conversas da revisão, responda em cada uma com a linha da tabela e o hash do commit.
