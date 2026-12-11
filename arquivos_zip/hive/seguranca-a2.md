# Entrega seguranca-a2 · verificação roda sem shell

Segunda das duas PRs do prazo de seg 14/12, 12h. **Aplique só depois do merge da `seguranca-a1` na main**:
esta entrega usa a função que a A1 criou em `lib/comum.mjs` e o `smoke.mjs` dela já traz o passo da A1.

Zip: `seguranca-a2.zip` (3 arquivos, nada a remover). Refeito em 11/12, 17h27, com a revisão da A1 dentro do `smoke.mjs`:
descarte o zip anterior. Os comandos abaixo supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/seguranca-a2.zip
git switch main && git pull --ff-only
git log --oneline -5 | grep "hook não carrega código do projeto aberto" || echo "PARE: a A1 ainda não está na main"
git switch -c fix/verificacao-sem-shell
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do PR)

```bash
node testes/smoke.mjs
```

Esperado: `92/92 passos ok`. Qualquer falha: pare, não abra a PR e me traga a saída inteira.

Teste extra no Windows, num repositório com ESLint e o Hive preparado (o smoke testa com `node`, não com `npx`):
crie um arquivo `.ts` com espaço e `&` no nome (ex.: `src/a & b.ts`), faça uma mudança que o toque e rode
`node .bchive/bin/verificar.mjs <change-id>`. Esperado: o ESLint analisa esse arquivo e nada além dele roda.

```bash
git status --short
```

Esperado: exatamente estes 3 arquivos com `M`:

```
 M scripts/core/verificar.mjs
 M skills/bch-configurar/SKILL.md
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add scripts/core/verificar.mjs skills/bch-configurar/SKILL.md testes/smoke.mjs
git commit -F - <<'EOF'
fix: verificação roda sem shell

Comando com nome de arquivo roda sem shell: cada nome chega à ferramenta
como um argumento. node e npx rodam no próprio Node; no Windows outro
programa precisa ser .exe. Nome que começa com "-" é recusado. Nome que o
Git devolve entre aspas volta a entrar na verificação. Passo novo no smoke.
EOF
git push -u origin fix/verificacao-sem-shell
```

## 4. PR

**Título:** `fix: verificação roda sem shell`

**Descrição:**

```markdown
## O que muda

- Comando do `verificacao.json` com `{arquivos}`, `{arquivo}`, `{raizes}` ou `{saida}` roda sem shell: cada nome
  de arquivo chega à ferramenta como um argumento, do jeito que está.
- `node` e `npx` rodam no próprio Node (no Windows, o `npx` sai pelo `npx-cli.js` do npm). No Windows, outro
  programa precisa ser `.exe`; se não for, a verificação para e pede `npx <ferramenta>` ou `node <script>`.
- Comando sem esses marcadores (compilação Maven/Gradle, `tsc -p`) segue como estava.
- Nome de arquivo que começa com `-` é recusado com mensagem (seria lido como opção da ferramenta).
- Arquivo com `"` no nome, que o Git lista entre aspas, volta a entrar na verificação.
- A skill `bch-configurar` explica as regras novas do comando.

## Como testar

- `node testes/smoke.mjs`: 92/92 no Git Bash do Windows. Passo novo: "verificação sem shell".
- Verificação real com `npx eslint` num arquivo com espaço e `&` no nome.

## Impacto

- `verificacao.json` gerado pelo `bch-configurar` não muda. Um comando escrito à mão com pipe, `&&` ou
  redirecionamento junto de `{arquivos}` deixa de funcionar; no Windows, um que chame `eslint` direto
  (sem `npx`) também.
```

Depois:
- Avise o Lucas na PR.
- Com as duas na main, o release-please atualiza a PR #8; só então aprove a #8 e confira a versão no catálogo
  antes das 12h.
- Me diga o commit do merge para eu mover a tag `banco/main` e atualizar a passagem.
