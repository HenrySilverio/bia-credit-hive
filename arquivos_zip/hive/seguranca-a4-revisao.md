# Entrega seguranca-a4-revisao · os 2 apontamentos da revisão da PR da A4

Vai na **mesma branch da PR da A4** (`fix/git-hooks-opt-in`), como commit novo. Não abre PR nova.

Zip: `seguranca-a4-revisao.zip` (2 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/seguranca-a4-revisao.zip
git switch fix/git-hooks-opt-in && git pull --ff-only
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `94/94 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira.

Teste extra no Windows, num repositório de teste já preparado (é o que o Mac não prova: a raiz do Git como `C:/...`):

```bash
cd src && node ../.bchive/bin/bchivemap.mjs git-hooks; cd ..
```

Esperado: `AVISO hooks do Git do mapa não instalados: este script é a cópia do repositório...` e nada novo em
`.git/hooks`.

```bash
git status --short
```

Esperado: exatamente estes 2 arquivos com `M`:

```
 M scripts/core/bchivemap.mjs
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add scripts/core/bchivemap.mjs testes/smoke.mjs
git commit -F - <<'EOF'
fix: repository copy refused from any folder and line endings kept outside the block

A conferência "este arquivo é do repositório?" usa a raiz do Git, não a
pasta atual: a cópia de bin/ chamada de uma subpasta também recusa
instalar os hooks do Git, e o TypeScript do repositório também não é
carregado de lá. Instalar e remover os hooks não normalizam mais o
arquivo: fora do bloco do mapa cada byte fica como estava, CRLF incluído.
O smoke cobre os dois casos.
EOF
git push
```

## 4. Responder na PR e resolver as duas conversas

Não use o "Commit suggestions" do Copilot: as correções já vão no zip e cobrem mais que o sugerido (a primeira
vale também para a conferência do TypeScript; a segunda vale também para a instalação, não só para a remoção).

**`scripts/core/bchivemap.mjs`, linhas 703-704 (cópia do repositório, de qualquer pasta):**
Corrigido: a conferência compara os caminhos reais com a raiz do Git (`git rev-parse --show-toplevel`), não com
a pasta atual; chamada de `src/`, a cópia de `.bchive/bin/` também recusa instalar. A conferência do
TypeScript usava a mesma comparação e passou a usar o mesmo helper. O smoke chama a cópia de uma subpasta nos
dois casos.

**`scripts/core/bchivemap.mjs`, linhas 693-695 (fim de linha fora do bloco):**
Corrigido: o arquivo não é mais normalizado, nem ao remover nem ao instalar; fora do bloco `>>> bchive` cada
byte fica como estava. O bloco é achado com LF ou CRLF e continua sendo gravado com LF. O smoke usa um hook com
CRLF (e um CRLF dentro de um `printf`), instala, remove e compara o arquivo inteiro; e um hook que um editor
passou inteiro para CRLF, que tem o bloco tirado.

Depois do merge, me diga o commit para eu mover a tag `banco/main` e atualizar a passagem.
