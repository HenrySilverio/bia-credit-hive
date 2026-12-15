# Entrega pasta-da-squad-revisao · os 2 apontamentos da revisão da PR #21

Vai na **mesma branch da PR #21** (`feat/squad-folder-data`), como commit novo. Não abre PR nova.

Zip: `pasta-da-squad-revisao.zip` (3 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/pasta-da-squad-revisao.zip
git switch feat/squad-folder-data && git pull --ff-only
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `98/98 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira.

Os dois casos novos estão no passo `pasta da squad (U3)` e só rodaram no Mac até agora:

- o da marca cria `front/graphify-out/graph.json` inválido para o `front` não responder e apaga a pasta em
  seguida (no Windows, arquivo preso pode dar `EPERM` no `rmSync`);
- o do resumo cria 100 pastas de repositório no temporário e chama `writeFolderSummary` direto.

```bash
git status --short
```

Esperado: exatamente estes 3 arquivos com `M`:

```
 M scripts/core/bchivemap.mjs
 M scripts/core/lib/comum.mjs
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add scripts/core/bchivemap.mjs scripts/core/lib/comum.mjs testes/smoke.mjs
git commit -F - <<'EOF'
fix: folder map mark waits for every repository and folder summary keeps its ceiling

A consulta do mapa na pasta da squad deixava a marca "mapa-consultado"
quando um repositório só respondia, e a busca seguinte passava sem a
regra do mapa também nos que não responderam. A marca agora só sai quando
todos os repositórios preparados respondem. Com resposta parcial a saída
dos que responderam continua (código 0) e um aviso nomeia os que faltaram,
com o comando de build.

O resumo do mapa da pasta passava do teto de 6.000 caracteres com muitos
repositórios: o aviso de corte entrava inteiro mesmo quando a parte de
cada um era menor que ele (100 repositórios davam 7.089 caracteres).
Nesse caso o bloco é cortado na parte dele, sem o aviso.

Smoke com os dois casos.
EOF
git push
```

## 4. Responder na PR e resolver as conversas

Não use o "Commit suggestions" do Copilot: as duas correções já vão no zip, com teste, e a primeira é
diferente da sugestão.

**`scripts/core/bchivemap.mjs`, linhas 758 a 761 (marca com um repositório só) · Medium:**
Corrigido. A marca `mapa-consultado` da pasta só é gravada quando todos os repositórios preparados respondem.
Diferente da sugestão: a resposta parcial continua saindo com código 0, porque a resposta dos outros repositórios
vale; sem a marca, e com um `AVISO sem resposta de <repositórios>` que traz o comando de `build`. Código 1 segue
só para quando nenhum responde. Caso no smoke (passo `pasta da squad (U3)`).

**`scripts/core/lib/comum.mjs`, linha 908 (aviso de corte acima do teto) · Medium:**
Corrigido como sugerido: quando a parte de cada repositório é menor que o aviso de corte, o bloco é cortado na
parte dele, sem o aviso, e o `resumo.md` fica dentro dos 6.000 caracteres. Caso no smoke com 100 repositórios
(antes: 7.089 caracteres).
