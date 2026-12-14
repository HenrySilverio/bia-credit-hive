# Entrega nomes-do-hive · comando `adotar` sai e sigla de exemplo neutra

PR nova, a partir da `main` atualizada do repositório do plugin.

Zip: `nomes-do-hive.zip` (17 arquivos, 1 a remover). Os comandos supõem o zip em `~/Downloads`; se estiver em
outro lugar, troque o caminho em `ZIP=`.

O que muda para quem usa:

- Sai o comando `/bch-adotar` (e o `bchive adotar`): trazia specs e decisões de outra ferramenta que ninguém
  no banco usa. Com ele saem o aviso de branch no `estado` e a leitura da pasta dessa ferramenta no plano, no
  `ponto-de-partida`, no diff da revisão e no mapa. Ficam 24 comandos.
- A sigla de exemplo do ticket nos textos, moldes e mensagens passa a ser `BRDSC-10019` (cada tribo tem a sua;
  o código não fixa nenhuma).
- README e banner com a contagem nova.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/nomes-do-hive.zip
git switch main && git pull --ff-only
git switch -c fix/remove-adopt-command
unzip -o "$ZIP" -x ENTREGA.txt REMOVER.txt
unzip -p "$ZIP" REMOVER.txt | while IFS= read -r f; do git rm -q -- "$f"; done
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `94/94 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira.

```bash
git status --short
```

Esperado: exatamente estes 17 arquivos com `M` e 1 com `D`:

```
 M README.md
 M com.github.copilot/agents/bchive-plan.agent.md
 M com.github.copilot/agents/bchive.agent.md
 M docs/assets/banner-dark.svg
 M docs/assets/banner-light.svg
 M docs/assets/terminal-dark.svg
 M docs/assets/terminal-light.svg
 M scripts/core/bchive.mjs
 M scripts/core/bchivemap.mjs
 M scripts/core/lib/comum.mjs
 M scripts/core/lib/validar.mjs
 M skills/bch-grill/SKILL.md
 M skills/bch-init/assets/referencias/contrato.md
 M skills/bch-init/assets/referencias/molde-briefing.md
 M skills/bch-init/assets/referencias/moldes-artefatos.md
 M skills/bch-start/SKILL.md
 M testes/smoke.mjs
D  skills/bch-adotar/SKILL.md
```

## 3. Commit e push

```bash
git add -A
git commit -F - <<'EOF'
fix: remove the adopt command and use a neutral ticket example

Sai o comando adotar (skill e subcomando do bchive): trazia specs e
decisões de outra ferramenta que ninguém usa. Com ele saem o aviso de
branch no estado e a leitura da pasta dessa ferramenta no plano, no
ponto-de-partida, no diff da revisão e no mapa. Ficam 24 comandos.

A sigla de exemplo do ticket nos textos, moldes e mensagens passa a ser
BRDSC-10019. README e banner com a contagem nova.
EOF
git push -u origin fix/remove-adopt-command
```

## 4. PR

Título:

```
fix: remove the adopt command and use a neutral ticket example
```

Descrição:

```
## O que muda

- Sai o comando `/bch-adotar` (skill e subcomando `bchive adotar`). Ele copiava specs e decisões de outra
  ferramenta que ninguém no banco usa.
- Saem junto o aviso de branch no `bchive estado` (e o campo dele no `--json`) e a leitura da pasta dessa
  ferramenta no plano, no `ponto-de-partida`, no diff da revisão e no mapa.
- A sigla de exemplo do ticket passa a ser `BRDSC-10019` em agentes, skills, moldes e mensagens de erro.
  Nenhuma sigla é fixa no código: cada tribo usa a sua.
- README e banner: 24 comandos.

## Como foi verificado

- `node testes/smoke.mjs`: 94/94 no Git Bash do Windows.
- O passo do smoke que conta agentes e skills espera 24 skills.
```

Sobre o tipo: `fix:` gera uma versão de correção. Tirar um comando é, a rigor, quebra (`fix!:` faria o
release-please subir a versão maior); recomendo sem o `!` porque o comando não tem uso no banco. A decisão é sua.

Depois do merge, me diga o commit para eu mover a tag `banco/main` e atualizar a passagem.
