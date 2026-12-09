# Validador do reusable-ai, saídas do validar e do fechar, e commit em heredoc

O que muda no plugin:

- **Validação do Vault pelo reusable-ai.** No `publicar` e no `checar-vault`, a camada do catálogo roda o validador
  do plugin reusable-ai (`.github/actions/catalog/cli.mjs validate-plugin --plugin-dir <pasta>`), o mesmo que o CI do
  Vault usa. Se ele recusa, nada é escrito. A cópia interna só entra quando o reusable-ai não é achado ou não roda,
  e sempre com um aviso que explica o motivo.
- **`init` e `doctor`** ganham o item `reusable-ai`. Sem o plugin, o item fica GRAVE e o texto diz como resolver.
  No VS Code, se o plugin está instalado e o Hive não o acha, grave `"reusableAi": { "caminho": "<pasta>" }` no
  `.bchive/bchive.json`.
- **Saídas do validar e do fechar.** `concluir`, `checar`, `revisao`, `publicar`, `checar-vault` e `notas` passam
  a usar um formato só. Os achados vêm agrupados por arquivo, com a linha na frente e a regra no fim. O que o Hive e o
  catálogo acusam juntos aparece uma vez. Quando não há erro, a saída termina com `Resultado:` e `Próximo passo:`. O
  registro da mudança passa a listar as notas com tipo e status.
- **Commit em heredoc** (`git commit -F - <<'EOF'` … `EOF`) no implement, no fechar, no publicar do Vault e nas
  lições, no lugar de vários `-m`.

Resultado: smoke **90/90** no pacote (um passo novo), lint sem erro, `node --check` passou em todo `.mjs` e não sobrou
nenhum termo proibido. Mudam 15 arquivos: 12 alterados e 3 novos (`lib/instalacao.mjs`, `lib/relatorio-okf.mjs`, `lib/reusable-ai.mjs`),
todos em `reusable-ai-commit-delta.zip`, com os caminhos a partir da raiz do plugin.

Os comandos são para o Git Bash. Troque `CLONE` pela pasta do clone do plugin.

## 1. Aplicar

Parta da `main` atualizada: a PR #11 já entrou nela (merge em 08/12).

```bash
CLONE=~/repos/bia-credit-hive-plugin      # ajuste
cd "$CLONE"
git switch main && git pull --ff-only
git status --short                         # tem que sair vazio
git switch -c feat/reusable-ai-validator
unzip -o ~/Downloads/reusable-ai-commit-delta.zip -d .
git status --short
```

Saída esperada do `git status`:

```
 M README.md
 M com.github.copilot/agents/bchive-archive.agent.md
 M com.github.copilot/agents/bchive-implement.agent.md
 M scripts/core/bchive.mjs
 M scripts/core/lib/comum.mjs
 M scripts/core/lib/okf.mjs
 M scripts/core/lib/vault-contexto.mjs
 M scripts/core/licoes.mjs
 M scripts/core/okf.mjs
 M scripts/core/vendor/okf-catalogo/ORIGEM.md
 M skills/bch-vault-publish/SKILL.md
 M testes/smoke.mjs
?? scripts/core/lib/instalacao.mjs
?? scripts/core/lib/relatorio-okf.mjs
?? scripts/core/lib/reusable-ai.mjs
```

## 2. Validar

```bash
node testes/smoke.mjs
# última linha esperada: 90/90 passos ok.
npx --yes eslint@9 -c ~/eslint-hive.config.mjs scripts skills/*/scripts testes && echo "lint ok"
find . -name '*.mjs' -not -path './node_modules/*' -print0 | xargs -0 -n1 node --check && echo "sintaxe ok"
```

O smoke usa um reusable-ai falso. Para conferir o validador de verdade, rode o teste abaixo num clone do Vault da tribo,
numa máquina que tenha o reusable-ai instalado. É também o teste da versão do OKF:

```bash
cd ~/repos/<clone do Vault>
node "$CLONE/scripts/core/okf.mjs" checar-vault .
# esperado: "Catálogo: validador do reusable-ai" (sinal de que ele rodou) e o mesmo resultado do CI do Vault
```

Se aparecer `Catálogo: cópia interna (fallback)` com `plugin reusable-ai não encontrado`, passe `--reusable-ai <pasta do plugin>` e me mande a pasta, para eu
incluí-la na busca automática.

## 3. Commit e push

```bash
git add README.md com.github.copilot/agents/bchive-archive.agent.md com.github.copilot/agents/bchive-implement.agent.md \
  scripts/core/bchive.mjs scripts/core/lib/comum.mjs scripts/core/lib/instalacao.mjs scripts/core/lib/okf.mjs scripts/core/lib/relatorio-okf.mjs \
  scripts/core/lib/reusable-ai.mjs scripts/core/lib/vault-contexto.mjs scripts/core/licoes.mjs scripts/core/okf.mjs \
  scripts/core/vendor/okf-catalogo/ORIGEM.md skills/bch-vault-publish/SKILL.md testes/smoke.mjs
git commit -F - <<'EOF'
feat: validate Vault notes with the reusable-ai catalog validator

- The catalog layer of publicar and checar-vault runs the reusable-ai CLI
  (validate-plugin --plugin-dir), the same check as the Vault CI; a refusal writes nothing.
- The vendored catalog copy is only a fallback, with a warning, when reusable-ai is
  missing or its CLI does not run.
- init and doctor report reusable-ai as a prerequisite (GRAVE when missing);
  reusableAi.caminho covers installs with no documented path.
- One output for every note validation (concluir, checar, revisao, publicar, checar-vault,
  notas): grouped by file, line first and rule last, catalog findings that repeat the Hive's
  shown once, and a result with the next step.
- Commit messages are printed as a quoted heredoc (git commit -F - <<'EOF').
EOF
git push -u origin feat/reusable-ai-validator
```

## 4. Descrição da PR

**Título:** `feat: validate Vault notes with the reusable-ai catalog validator`

> O validador do Vault passa a ser o do reusable-ai, que é pré-requisito do Hive e define a regra OKF. O Hive o chama
> como comando (`validate-plugin --plugin-dir`), então uma versão nova do reusable-ai não pede mudança aqui. A cópia
> interna fica como fallback, com aviso, por uma versão. `init` e `doctor` passam a exigir o reusable-ai. A camada do
> Hive (sem código, exposição, normalizador, `generated.by`) não muda. As saídas de validação (extração, publicação,
> `checar-vault` e notas do fechar) ganham um formato só, agrupado por arquivo, sem achado repetido e com resultado e
> próximo passo. As mensagens de commit sugeridas passam para heredoc. Smoke 90/90.
