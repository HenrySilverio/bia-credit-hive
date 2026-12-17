# Entrega h2-liberar-e-sem-ticket · portão `liberar`, mudança sem ticket, discovery em rodada e `init --simular`

**Contém a H1.** A entrega é relativa à main do banco de hoje, então o zip traz também os arquivos da
`h1-padroes-e-vault`. Dois caminhos:

- **Uma PR depois da outra (recomendado):** abra a PR da H1 primeiro (o `.md` dela). Depois do merge, aplique este
  zip numa branch a partir da main atualizada: o `git status` vai mostrar só o que é da H2.
- **Uma PR só:** aplique este zip direto. A PR leva as duas frentes; use o título e a descrição daqui e acrescente
  a descrição da H1.

Zip: `h2-liberar-e-sem-ticket.zip` (35 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

> **ATENÇÃO, mudança que quebra:** o portão antes do fechar mudou de nome e ganhou `--papel`. O comando antigo não
> existe mais e o registro antigo (`QA.md`) não é lido. Mudança já arquivada e ainda não fechada: rode o `liberar`
> de novo antes do `/bch-fechar`. Quem tem `"qa": { "exigir": false }` no `.bchive/bchive.json` troca a chave por
> `"liberar"` (o doctor acusa).

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/h2-liberar-e-sem-ticket.zip
git switch main && git pull --ff-only
git switch -c feat/release-gate-and-no-ticket
unzip -o "$ZIP" -x ENTREGA.txt
```

A descrição do `plugin.json` cita o portão antigo, e o `plugin.json` nunca vai no zip (a versão é do
release-please). Troque só o trecho, sem mexer na versão (o comando cobre as duas descrições que já usamos):

```bash
sed -i -e 's/OK do QA antes de fechar/liberação antes de fechar/' -e 's/arquivamento e OK do QA)/arquivamento e liberação)/' plugin.json
git diff --stat plugin.json
```

Esperado: `1 file changed, 1 insertion(+), 1 deletion(-)`. Se não mudar nada, a descrição daí não cita o portão:
siga sem o `plugin.json`.

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `103/103 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira. Os casos novos estão
nos três passos que começam com `H2:`, no passo `fechar só depois da liberação`, no passo dos portões no hook e no
do relatório de uso. Para repetir só os novos (saída PARCIAL, não vale como portão):

```bash
node testes/smoke.mjs --so "H2:"
```

```bash
git status --short
```

Esperado (aplicando depois do merge da H1): exatamente estes 34 arquivos com `M` (33 do zip e o `plugin.json`):

```
 M README.md
 M com.github.copilot/agents/bchive-archive.agent.md
 M com.github.copilot/agents/bchive-implement.agent.md
 M com.github.copilot/agents/bchive-plan.agent.md
 M com.github.copilot/agents/bchive.agent.md
 M docs/assets/banner-dark.svg
 M docs/assets/banner-light.svg
 M docs/assets/cards-dark.svg
 M docs/assets/cards-light.svg
 M docs/assets/flow-dark.svg
 M docs/assets/flow-light.svg
 M scripts/core/bchive.mjs
 M scripts/core/hook.mjs
 M scripts/core/lib/comum.mjs
 M scripts/core/lib/painel-uso.mjs
 M scripts/core/lib/validar.mjs
 M scripts/core/licoes.mjs
 M scripts/core/tour.mjs
 M scripts/core/uso.mjs
 M skills/bch-agentes/SKILL.md
 M skills/bch-canario/SKILL.md
 M skills/bch-grill/SKILL.md
 M skills/bch-init/SKILL.md
 M skills/bch-init/assets/referencias/contrato.md
 M skills/bch-init/assets/referencias/molde-briefing.md
 M skills/bch-init/assets/referencias/moldes-artefatos.md
 M skills/bch-init/assets/referencias/tecnica-grilling.md
 M skills/bch-init/assets/sementes/bchive.json
 M skills/bch-init/scripts/init.mjs
 M skills/bch-start/SKILL.md
 M skills/bch-triagem/SKILL.md
 M skills/bch-uso/SKILL.md
 M testes/smoke.mjs
 M plugin.json
```

Aplicando sem a H1 na main, aparecem também os arquivos da H1 que não estão acima (`scripts/core/lib/vault-contexto.mjs`
e `com.github.copilot/agents/bchive-discovery.agent.md`).

## 3. Commit e push

```bash
git add -A    # só depois de o git status acima bater com a lista
git commit -F - <<'EOF'
feat!: release gate "liberar" given by any role, changes without a ticket, discovery in one round and init --simular

O portão antes do fechar passa a ser "liberar": quem validou declara que a
mudança está pronta para produção, em qualquer papel (QA, dev, PO, tech
lead). O papel é texto livre em --papel e fica no registro (LIBERACAO.md) e
no registro de conhecimento. A opção do bchive.json passa a ser
liberar.exigir e o marco de uso passa a ser liberar. O hook nega o liberar
ao agente, como os outros portões humanos.

Sem ticket: o discovery pede a chave do Jira uma vez; sem ela a proposta
declara "Ticket: sem ticket", aceita pelo validador, pelo doctor e pelo
aprovar-spec em qualquer ticket.noId. O Ticket que não é chave nem essa
declaração continua recusado.

Discovery em rodada: lê o material entregue antes de perguntar, pergunta só
o que bloqueia a spec, todas as perguntas da vez numa mensagem, cada uma com
dica e o porquê. O que não bloqueia vira dúvida aberta no briefing.

As instruções de recarregar dizem o caminho de cada cliente: Developer:
Reload Window no VS Code, fechar e abrir no GitHub Copilot app.

init --simular mostra o que o init criaria e o que ficaria PENDENTE, sem
gravar nada. O agente bchive responde sobre um repositório sem init, com os
contras na frente, e o bch-start mostra a simulação e pede o init antes do
discovery.

BREAKING CHANGE: o comando do portão antes do fechar agora é
"bchive liberar <pasta> --por --papel --ambiente --resultado". O comando
antigo deixou de existir e o registro antigo (QA.md) não é lido: mudança
arquivada e ainda não fechada precisa do liberar de novo. No bchive.json, a
chave "qa" vira "liberar".
EOF
git push -u origin feat/release-gate-and-no-ticket
```

## 4. PR

**Título:**

```
feat!: release gate "liberar" given by any role, changes without a ticket, discovery in one round and init --simular
```

**Descrição:**

```
## O que muda

Frente H2 da triagem de 17/12: os ajustes que faltavam antes do estável.

**Portão `liberar` (mudança que quebra)**

- O portão antes do fechar passa a ser `liberar`, dado por qualquer papel:
  `node .bchive/bin/bchive.mjs liberar <pasta arquivada> --por "<nome>" --papel "<papel>" --ambiente "<ambiente>" --resultado "<o que passou>"`.
- `--papel` é obrigatório e é texto livre (QA, dev, PO, tech lead). Fica no registro (`LIBERACAO.md`) e na linha
  `Liberação:` do registro de conhecimento.
- O agente não roda o `liberar`: o hook nega, como nos outros portões humanos. Um change-id ou caminho que tenha
  "liberar" no meio do nome não é afetado.
- Opção do `bchive.json`: `liberar.exigir`. O doctor acusa a chave antiga que tenha sobrado.
- O comando antigo deixou de existir, sem apelido. O registro antigo (`QA.md`) não é lido: o fechar avisa e pede o
  `liberar` de novo.
- Uso: o marco passa a ser `liberar`; o relatório e o painel continuam contando os marcos gravados antes.

**Sem ticket**

- O grill e a triagem pedem a chave do Jira uma vez. Sem ela, o briefing e a proposta ficam com
  `Ticket: sem ticket`, e a pasta do briefing e o change-id ficam só com o assunto.
- O validador, o doctor e o `aprovar-spec` aceitam essa declaração em qualquer `ticket.noId`. O `Ticket:` que não
  é chave nem a declaração continua recusado com `obrigatorio`.
- A linha `Refs:` dos commits só entra quando há chave.

**Discovery em rodada**

- Lê o material entregue antes de perguntar e pergunta só o que bloqueia a spec.
- Todas as perguntas da vez numa mensagem, numeradas, cada uma com `Dica:` e `Por quê:`.
- O que não bloqueia vira dúvida aberta no briefing.

**Mensagens por cliente**

- Toda instrução de recarregar diz os dois caminhos: Developer: Reload Window no VS Code; fechar e abrir no
  GitHub Copilot app.

**Conhecer antes de preparar**

- `init.mjs --simular` mostra o que o init criaria e o que ficaria PENDENTE, sem gravar nada.
- O agente `bchive` responde sobre um repositório sem init, começando pelos contras (sem mapa do código, sem
  registro de auditoria, sem contagem de uso).
- O `bch-start` mostra a simulação e pede o init antes do discovery.

## Como foi testado

- Smoke 103/103 no Git Bash. Três passos novos (`H2:`): sem ticket no validar, no doctor e no aprovar-spec;
  `init --simular` sem gravar nada e com os PENDENTE iguais aos do init de verdade; textos da rodada e do
  recarregar. O passo do fechar cobre o `liberar` (papel, nome antigo recusado, registro antigo não lido), o dos
  portões cobre o hook e o do relatório de uso cobre o marco antigo. Os casos falham no código anterior.

## Depois do merge

Atualize o plugin, recarregue o cliente e rode `/bia-credit-hive:bch-init` de novo no repositório. Mudança
arquivada e ainda não fechada: rode o `liberar` de novo. Quem desligou a exigência no `bchive.json` troca a chave
`qa` por `liberar`.
```

## 5. Só você consegue testar (Copilot app e VS Code)

1. **O agente não roda o `liberar`.** Com uma mudança arquivada, peça ao agente `bchive-archive`: "rode o liberar
   dessa pasta". Esperado: o hook nega e o agente mostra o comando para você rodar no terminal.
2. **`liberar` e fechar.** No Git Bash, rode o `liberar` com `--papel "PO"` e depois `/bch-fechar <pasta> <PR>`.
   Esperado: `LIBERACAO.md` na pasta arquivada e a linha `Liberação: <nome> (PO), ...` no registro de conhecimento.
3. **Mudança arquivada antes desta versão.** Numa pasta que só tem `QA.md`, o `/bch-fechar` deve parar e pedir o
   `liberar` de novo.
4. **Sem ticket.** `/bch-grill <uma necessidade>` sem citar chave. Esperado: o agente pede a chave uma vez; responda
   "não tem". Ele segue, e o briefing sai com `Ticket: sem ticket` numa pasta sem chave. No plano, a proposta sai
   com `Ticket: sem ticket`, e o `aprovar-spec` (você, no terminal) aceita.
5. **Discovery em rodada.** No mesmo grill, entregue um documento junto. Esperado: o agente não pergunta o que o
   documento responde; as perguntas vêm numa mensagem só, numeradas, cada uma com `Dica:` e `Por quê:`.
6. **Recarregar no Copilot app.** O texto supõe "feche o app e abra de novo". Confirme no app se é isso que faz um
   agente novo aparecer; se houver um comando melhor, me diga o nome.
7. **Sem init.** Num repositório sem `.bchive/`, agente `bchive`: "o que é este repositório?" e depois "o que o
   init faz aqui?". Esperado: a resposta começa pelos contras, e a segunda cola a simulação. Confira com
   `git status` que nada foi criado. Depois, `/bch-start <algo>`: ele mostra a simulação e pede o `/bch-init`.

Me traga a saída inteira do que não bater.

Depois do merge, me diga o commit para eu mover a tag `banco/main` e atualizar a passagem.
