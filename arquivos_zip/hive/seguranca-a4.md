# Entrega seguranca-a4 · hooks do Git do mapa só com o dev pedindo

Quarta e última correção da mudança A. Base: main do banco com a PR da A3.

Zip: `seguranca-a4.zip` (7 arquivos, nada a remover). Os comandos abaixo supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/seguranca-a4.zip
git switch main && git pull --ff-only
git switch -c fix/git-hooks-opt-in
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do PR)

```bash
node testes/smoke.mjs
```

Esperado: `94/94 passos ok`. Qualquer falha: pare, não abra a PR e me traga a saída inteira.

Teste extra no Windows, num repositório de teste (é o que o Mac não prova: caminho com `C:\` dentro do hook):

1. `/bch-init` sem pedir os hooks: `.git/hooks/post-commit` não é criado nem alterado; a linha `git-hooks` da
   conferência sai `ok` e diz que são opcionais.
2. Rode o init com `--git-hooks` (o agente pergunta antes): `cat .git/hooks/post-commit` mostra o bloco
   `# >>> bchive` com `node 'C:/.../scripts/core/bchivemap.mjs' atualizar` (pasta do plugin, barras `/`, nada de
   `.bchive/bin`).
3. Faça um commit qualquer e confira que o commit termina normal e o mapa atualiza
   (`node .bchive/bin/bchivemap.mjs status`).
4. `node .bchive/bin/bchive.mjs doctor --remover-git-hooks`: os três arquivos somem (ou voltam ao que eram, se
   já existiam).

```bash
git status --short
```

Esperado: exatamente estes 7 arquivos com `M`:

```
 M README.md
 M scripts/core/bchive.mjs
 M scripts/core/bchivemap.mjs
 M skills/bch-doctor/SKILL.md
 M skills/bch-init/SKILL.md
 M skills/bch-init/scripts/init.mjs
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add README.md scripts/core/bchive.mjs scripts/core/bchivemap.mjs skills/bch-doctor/SKILL.md skills/bch-init/SKILL.md skills/bch-init/scripts/init.mjs testes/smoke.mjs
git commit -F - <<'EOF'
fix: git hooks of the map only when the developer asks

O init não mexe mais em .git/hooks. Os hooks do Git do mapa são opcionais
e só entram com init --git-hooks (a skill bch-init pergunta ao dev). O
bloco instalado chama o script do plugin, nunca um arquivo do
repositório. doctor --remover-git-hooks tira só os blocos do mapa e deixa
o resto de cada hook. Hooks ausentes deixam de ser pendência no init e no
doctor. Passo novo no smoke.
EOF
git push -u origin fix/git-hooks-opt-in
```

## 4. PR

**Título:** `fix: git hooks of the map only when the developer asks`

**Descrição:**

```markdown
## O que muda

- O `/bch-init` não cria nem altera nada em `.git/hooks`. Os hooks do Git do mapa (atualização em checkout,
  merge e commit) viraram opcionais: o mapa já se atualiza antes de cada consulta.
- Quem quiser os hooks pede no init (`--git-hooks`); a skill `bch-init` pergunta ao dev antes de passar a flag.
- O bloco instalado chama o script do mapa na pasta do plugin, por caminho absoluto. Bloco instalado por versão
  anterior é trocado quando o dev pede.
- `bchive doctor --remover-git-hooks` tira só os blocos `# >>> bchive` e deixa o resto de cada hook como estava.
- No `init` e no `doctor`, hooks ausentes deixam de ser PENDENTE. Bloco de versão anterior, ou que aponta para
  uma pasta do plugin que não existe mais, aparece como aviso com o que fazer.

## Como testar

- `node testes/smoke.mjs`: 94/94 no Git Bash do Windows. Passo novo: "hooks do Git só com o dev pedindo".
- Num repositório de teste: init sem a flag não toca em `.git/hooks`; com `--git-hooks` o bloco aponta para a
  pasta do plugin; `doctor --remover-git-hooks` devolve os hooks ao que eram.

## Impacto

- Quem já tem os hooks de uma versão anterior continua com eles até escolher: o `doctor` avisa e mostra os dois
  caminhos (init com `--git-hooks` para trocar, `doctor --remover-git-hooks` para tirar).
- Depois de atualizar o plugin, se a pasta de instalação mudar, o bloco deixa de fazer efeito (sem erro no
  Git) até o dev rodar o init com `--git-hooks` de novo; o `doctor` avisa.
- Repositório com `core.hooksPath` (Husky): nada é instalado; o init com `--git-hooks` mostra o bloco para
  acrescentar à mão.
```

Depois:
- Avise o Lucas na PR.
- Me diga o commit do merge para eu mover a tag `banco/main` e atualizar a passagem.
