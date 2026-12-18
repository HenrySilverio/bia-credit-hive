# Entrega h2-liberar-e-sem-ticket-revisao · os 5 apontamentos da revisão da PR da H2

Vai na **mesma branch da PR da H2** (`feat/release-gate-and-no-ticket`), como commit novo. Não abre PR nova.

Zip: `h2-liberar-e-sem-ticket-revisao.zip` (7 arquivos, nada a remover). Os comandos supõem o zip em
`~/Downloads`; se estiver em outro lugar, troque o caminho em `ZIP=`.

O `h2-liberar-e-sem-ticket.zip` desta pasta também foi gerado de novo (17/12, 21:03) e já contém estas correções:
serve só para quem for aplicar a H2 do zero. Na PR que já está aberta, use este zip de revisão.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/h2-liberar-e-sem-ticket-revisao.zip
git switch feat/release-gate-and-no-ticket && git pull --ff-only
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `103/103 passos ok` (o número não muda: os casos novos estão dentro de passos que já existiam).
Qualquer falha: pare, não faça push e me traga a saída inteira.

Onde estão os casos novos:

- Hook e `liberar` em chamada indireta: passo `vault (4ª revisão do Copilot): portões e okf.mjs lidos como o shell
  entrega ...`. Esse passo depende dos anteriores, então só roda no smoke inteiro.
- Sem ticket (doctor, ticket da sessão, hook e relatório de uso) e `init --simular` (cópia da `.bchive/` e dois
  Vaults): nos passos `H2:`. Para repetir só esses enquanto olha uma falha (saída PARCIAL, não vale como portão):

```bash
node testes/smoke.mjs --so "H2:"
```

Os casos novos só rodaram no Mac. Se algum falhar no Windows, me traga a mensagem inteira; os pontos mais
prováveis:

- **`a sessão guardou a chave da branch depois da declaração`** ou **`o uso foi para a task da branch`**: o teste
  cria a branch `feature/BRDSC-123-parcelas` no repositório de teste e roda o hook nela.
- **`com dois Vaults a simulação previu [...] e o init deixou [...]`**: a simulação e o init procuram o Vault nas
  mesmas pastas de instalação; se a lista divergir, quero ver as duas.

```bash
git status --short
```

Esperado: exatamente estes 7 arquivos com `M`:

```
 M scripts/core/bchive.mjs
 M scripts/core/hook.mjs
 M scripts/core/lib/comum.mjs
 M scripts/core/lib/validar.mjs
 M scripts/core/uso.mjs
 M skills/bch-init/scripts/init.mjs
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add scripts/core/bchive.mjs scripts/core/hook.mjs scripts/core/lib/comum.mjs scripts/core/lib/validar.mjs scripts/core/uso.mjs skills/bch-init/scripts/init.mjs testes/smoke.mjs
git commit -F - <<'EOF'
fix: release gate denies indirect calls, the no-ticket declaration wins over the branch key and init --simular reads this machine

Revisão do Copilot na PR da H2 (2 High e 3 Medium), um caso no smoke para
cada.

Hook: com a palavra "liberar" no comando, o bchive.mjs só passa como
comando simples próprio, "node <caminho>bchive.mjs <subcomando literal>".
Dentro da string de outro programa (node -e, sh -c) ou depois de um
lançador (xargs) o hook nega. Change-id, caminho e texto de argumento com
a palavra seguem passando.

init --simular: "já está preparado" só com o registro desta máquina; a
.bchive/ que veio numa cópia ou num clone cai na simulação, com o aviso de
não rodar o núcleo dela antes do init. A lista de PENDENTE soma o Vault
quando há vários instalados ou o vault.caminho não é um Vault.

Sem ticket: o doctor acusa "Ticket: sem ticket" em pasta que começa por
chave, como o validador. A declaração vence a chave no nome da branch no
ticket da sessão, no hook (que larga a chave guardada) e no relatório de
uso.
EOF
git push
```

## 4. Responder na PR e resolver as conversas

Não use o "Commit suggestions" do Copilot: as correções já vão no zip, com teste, e o botão escreveria por cima de
um arquivo que o zip já trocou. Os cinco apontamentos procedem. Respostas prontas, na ordem da revisão:

**`scripts/core/hook.mjs`, linhas 250-252 (chamadas indiretas do `liberar`) · High:**
Corrigido. Com a palavra `liberar` no comando, o `bchive.mjs` só passa como comando simples próprio, na forma
`node <caminho>bchive.mjs <subcomando literal>`. O hook passa a ler o comando com as aspas: `bchive.mjs` dentro da
string entregue a outro programa (`node -e`, `sh -c`) ou depois de um lançador (`xargs`) é negado. A regra anterior
continua valendo junto. Seguem passando o change-id, o caminho e o texto de argumento que só citam a palavra
(`validar liberar`, `mapa query "liberar limite"`, a lição com "liberar" no texto, separador dentro de aspas).
Casos dos dois lados no smoke.

**`skills/bch-init/scripts/init.mjs`, linha 61 (registro local antes de tratar como preparado) · High:**
Corrigido como sugerido, com `lerConfianca(RAIZ)`. A `.bchive/` sem o registro desta máquina cai na simulação, que
ganha uma linha dizendo que ela não foi preparada aqui e que nada de `.bchive/bin/` deve rodar antes do init; a
orientação final continua sendo o init do plugin. Caso no smoke: a `.bchive/` de um repositório copiada para outro.

**`scripts/core/bchive.mjs`, linha 1582 (declaração de sem ticket em pasta com chave) · Medium:**
Corrigido. O doctor aplica a mesma restrição do validador e fica pendente, com mensagem própria para o caso (pôr a
chave no `Ticket:` ou renomear a pasta sem a chave), em vez da mensagem de "sem a chave no nome", que mandaria
acrescentar uma chave a uma pasta que já tem. Caso no smoke: a mesma `BRDSC-77-limitar-juros` do validador.

**`scripts/core/lib/validar.mjs`, linhas 178-180 (declaração explícita antes do fallback da branch) · Medium:**
Corrigido nos dois resolvedores do `comum.mjs` e na sessão do hook. Com `Ticket: sem ticket` na mudança, a busca
para sem ticket em vez de cair no nome da branch. O hook confere a cada prompt e larga a chave que a sessão tinha
guardado da branch. Como os eventos de antes da declaração já saíram com a chave, os eventos seguintes levam
`noTicket: true` e o relatório de uso tira a chave da sessão. O ticket fixado pelo dev (`bchive ticket <chave>`)
continua na frente. Caso no smoke: sessão aberta na branch `feature/BRDSC-123-...` antes de a mudança existir.

**`skills/bch-init/scripts/init.mjs`, linhas 68-72 (pendências que dependem do ambiente) · Medium:**
Corrigido para o Vault, com a mesma busca do doctor: vários Vaults instalados, ou `vault.caminho` que não é um
Vault, entram como `PENDENTE vault`. O título da lista passou a dizer que ela é o que dá para saber sem gravar e
que a conferência no fim do init é a lista completa: agentes da máquina com ajuste e pastas locais grandes só
aparecem lá. Caso no smoke: dois Vaults instalados, simulação e init de verdade com a mesma lista.

Depois do merge, me diga o commit para eu mover a tag `banco/main` e atualizar a passagem.
