# Entrega saidas-com-acao-revisao · os 4 apontamentos da revisão da PR #20

Vai na **mesma branch da PR #20** (`feat/outputs-with-full-action`), como commit novo. Não abre PR nova.

Zip: `saidas-com-acao-revisao.zip` (3 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/saidas-com-acao-revisao.zip
git switch feat/outputs-with-full-action && git pull --ff-only
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `97/97 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira.

Os casos novos estão no passo `canário: recusa é INCONCLUSIVO; ...` e no primeiro passo `workspace:`. Dois deles
só rodaram no Mac até agora, então olhe com atenção se o primeiro passo `workspace:` falhar:

- o caso do doctor renomeia `bff/.bchive` e desfaz em seguida (no Windows, arquivo preso pode dar `EPERM`);
- o caso do init simula o núcleo que não carrega com `NODE_OPTIONS=--require "<arquivo>"`.

```bash
git status --short
```

Esperado: exatamente estes 3 arquivos com `M`:

```
 M scripts/core/bchive.mjs
 M skills/bch-init/scripts/init.mjs
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add scripts/core/bchive.mjs skills/bch-init/scripts/init.mjs testes/smoke.mjs
git commit -F - <<'EOF'
fix: init and doctor actions stay correct per repository, review type and failed run

A ação do canário que falhou dizia que a mesma mensagem servia à revisão
da spec e à de código; sem "spec" a skill faz a de código. A mensagem
fica a de código e o passo traz a da spec inteira.

Agente do repositório com ajuste saía como "uma vez nesta máquina" na
pasta com vários repositórios, com o texto do primeiro. Agora só os
agentes que não são do repositório levam a marca; os do repositório saem
com o nome de cada um.

O comando de conferir do doctor da pasta chamava a cópia do núcleo no
repositório, que pode ser justamente o que falta. Usa o script do plugin,
o mesmo da conferência, com aspas nos dois caminhos.

O init de um repositório da pasta calava a conferência com código 1 mesmo
quando ela não gravou o init.json (o Node não carregou o núcleo), e a
pasta apontava para um bloco que não foi impresso. Só cala quando a
rodada gravou o init.json.

Smoke com os quatro casos.
EOF
git push
```

## 4. Responder na PR e resolver as conversas

Não use o "Commit suggestions" do Copilot: as quatro correções já vão no zip, com teste, e três delas são
diferentes da sugestão.

**`scripts/core/bchive.mjs`, linha 1475 (revisão estrita sem `spec`) · Medium:**
Corrigido. A mensagem da ação é a da revisão de código (`/bch-review estrito <change-id>`, no `bchive-implement`)
e o `passo` traz a da spec inteira (`/bch-review estrito spec <change-id>`, no `bchive-plan`), nas duas formas de
chat. Uma ação só, em vez de duas, porque o item do canário é um só.

**`scripts/core/bchive.mjs`, linha 1505 (agentes como ação da máquina) · Medium:**
Corrigido, sem tirar a marca de todos os casos: `maquina` só vale quando nenhum agente com ajuste é do
repositório. Agente de `.github/agents/` sai por repositório ("em bff, front (um por vez)", com o texto de cada
um); agente do usuário continua "uma vez nesta máquina", que é o certo para ele.

**`scripts/core/bchive.mjs`, linha 1720 (comando de conferir do doctor da pasta) · Medium:**
Corrigido. O comando usa o script do plugin, o mesmo da conferência logo acima, e não a cópia do repositório.
Aspas duplas nos dois caminhos; não precisei da função de escape da sugestão.

**`skills/bch-init/scripts/init.mjs`, linha 185 (`mudo` com código 1) · Medium:**
Corrigido. O init de um repositório da pasta só cala a conferência quando esta rodada gravou o `init.json`
(conferido pela data). Código 1 sem conferência gravada sai inteiro, e a linha "o bloco dele acima diz o motivo"
passa a ter o bloco.

Depois do merge, me diga o commit para eu mover a tag `banco/main` e atualizar a passagem.
