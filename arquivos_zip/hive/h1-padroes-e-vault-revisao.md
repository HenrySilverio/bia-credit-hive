# Entrega h1-padroes-e-vault-revisao · os 7 apontamentos da revisão da PR #24

Vai na **mesma branch da PR #24** (`feat/specialist-analysis-and-vault-notes`), como commit novo. Não abre PR nova.

Zip: `h1-padroes-e-vault-revisao.zip` (3 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

**Atenção à H2:** o `h2-liberar-e-sem-ticket.zip` desta pasta foi gerado de novo (17/12, 18:57) e já contém estas
correções. O zip anterior da H2 trazia o `bchive.mjs`, o `vault-contexto.mjs` e o `smoke.mjs` de antes e desfaria
a revisão: use só o novo. O `h2-liberar-e-sem-ticket.md` continua valendo (mesma lista de arquivos, `103/103`).

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/h1-padroes-e-vault-revisao.zip
git switch feat/specialist-analysis-and-vault-notes && git pull --ff-only
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `100/100 passos ok` (o número não muda: os casos novos estão dentro do passo `H1: análise de
especialista em formato fixo e notas do Vault ...`). Qualquer falha: pare, não faça push e me traga a saída inteira.

Para repetir só esse passo enquanto olha uma falha (saída PARCIAL, não vale como portão):

```bash
node testes/smoke.mjs --so "H1: análise"
```

Os casos novos só rodaram no Mac. Se o passo da H1 falhar no Windows, estes são os pontos a olhar:

- **`o fluxo não escreve através de link` num briefing normal** (sem link nenhum): a cópia das notas agora compara o
  caminho real da pasta com o caminho escrito a partir da raiz do repositório. Se o Windows devolver o caminho real
  com outra grafia (nome curto `ABC~1`, letra da unidade), a comparação acusa link onde não há. Me traga a mensagem.
- **`pasta do briefing como link`**: o teste troca a pasta do briefing por uma junção para fora do repositório e
  espera a recusa, sem nada escrito do outro lado. Sem permissão para criar junção, o smoke avisa
  `(link simbólico indisponível nesta máquina: parte do teste pulada ...)` e segue: é esperado.
- **nota sem permissão de leitura**: no Windows o `chmod` não tira a leitura, então o smoke avisa
  `(esta máquina lê arquivo sem permissão de leitura: parte do teste pulada)` e pula os casos 3 e 4 abaixo. É
  esperado; esses dois ficam cobertos só no Mac.

```bash
git status --short
```

Esperado: exatamente estes 3 arquivos com `M`:

```
 M scripts/core/bchive.mjs
 M scripts/core/lib/vault-contexto.mjs
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add scripts/core/bchive.mjs scripts/core/lib/vault-contexto.mjs testes/smoke.mjs
git commit -F - <<'EOF'
fix: Vault note copy refuses any link on the way, read failures stop discovery and the reviewer package resolves files like the validator

Revisão do Copilot na PR #24 (3 High e 4 Medium), um caso no smoke para
cada, dentro do passo da H1.

Cópia das notas do Vault (bchive briefing): recusa link em qualquer ponto
entre a raiz do repositório e o destino, a pasta do briefing e as pastas
acima dela incluídas. A nota é copiada para um temporário ao lado e
trocada no fim: cópia que falha mantém a nota já copiada e só avisa. As
notas são copiadas antes da conferência dos caminhos, então outra linha
dos Insumos que cita a nota passa na primeira rodada.

Pacote do discovery: o pacote de erro começa com o marcador "## ERRO" na
primeira linha, que é o que grill, triagem e o agente do discovery
conferem para parar. Nota do Vault que não pode ser lida vira pacote de
erro, e não mais "Vault sem notas" com queda para a codebase.

Pacote do revisor: sem briefing de origem, linha Vault não é resolvida
na pasta da mudança (para com código 2 e manda rodar briefing --de). A
análise é procurada como no validador, pasta do briefing e depois raiz
do repositório: um arquivo de mesmo nome na pasta da mudança não é
entregue como análise.
EOF
git push
```

## 4. Responder na PR e resolver as conversas

Não use o "Commit suggestions" do Copilot: as sete correções já vão no zip, com teste, e o botão escreveria por
cima de um arquivo que o zip já trocou. Os sete apontamentos procedem. Respostas prontas, na ordem da revisão:

**`scripts/core/bchive.mjs`, linha 328 (rejeite links na pasta do briefing e nos pais) · High:**
Corrigido, de outro jeito. Em vez de subir pasta por pasta, a cópia compara o caminho real da pasta mais funda que
já existe com o caminho escrito a partir da raiz do repositório: qualquer link no meio (a pasta do briefing, uma
pasta acima dela ou uma abaixo) muda o caminho real e a cópia é recusada antes de criar pasta. O destino que já é
link, mesmo apontando para onde não há nada, segue recusado. Caso no smoke: a pasta do briefing como junção para
fora do repositório.

**`scripts/core/lib/vault-contexto.mjs`, linha 238 (marcador de erro na primeira linha) · High:**
Corrigido como sugerido: `## ERRO: o Vault da tribo não pôde ser lido` é a primeira linha do pacote de erro. O
smoke confere o começo do arquivo, não só a presença do título.

**`scripts/core/lib/vault-contexto.mjs`, linha 265 (propague erros de I/O das notas) · High:**
Corrigido. A leitura das notas não engole mais falha de `statSync`/`readFileSync`: ela chega ao tratamento que já
existia e vira o pacote de erro, com o motivo. Continua descartada só a nota malformada (sem frontmatter ou com
YAML inválido), a maior que o limite, a obsoleta e a de fora do escopo da squad.

**`scripts/core/bchive.mjs`, linhas 331-333 (preserve a nota existente se a cópia falhar) · Medium:**
Corrigido. A nota é copiada para um temporário ao lado do destino e só então troca de lugar com a anterior. Se a
cópia falha, a nota que já estava na pasta do briefing fica e o comando avisa (`vale a nota já copiada`); sem nota
copiada, continua sendo erro. O temporário é apagado nos dois casos.

**`scripts/core/bchive.mjs`, linha 348 (copie as notas antes de validar os caminhos) · Medium:**
Corrigido. A cópia roda antes da validação; a ordem das mensagens na saída ficou a mesma (validação, depois Vault).

**`scripts/core/bchive.mjs`, linha 686 (pasta da mudança como fallback para linhas Vault) · Medium:**
Corrigido. Sem briefing de origem, a linha `Vault` não tem onde ser resolvida: o `pacote-revisao` para com código 2
e manda rodar `briefing --de <id>`, que é quem diz que a origem não foi achada. Reaproveitei a parada que já
existia em vez de uma mensagem nova. Os demais anexos mantêm o fallback.

**`scripts/core/bchive.mjs`, linha 690 (mesma precedência ao resolver a análise) · Medium:**
Corrigido como sugerido: pasta do briefing e depois raiz do repositório, igual ao validador.

Depois do merge, me diga o commit para eu mover a tag `banco/main` e atualizar a passagem.
