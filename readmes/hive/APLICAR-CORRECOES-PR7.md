# Aplicar as correções da PR #7

> Arquivo de trabalho, não entra em commit.

## 1. Copiar os arquivos para a branch (Git Bash)

Só 10 arquivos mudaram em relação ao pacote da PR. O `plugin.json` **não** vai: o da branch já está em 1.2.0 e quem
cuida da versão é o release-please (o do zip também está em 1.2.0, só para o smoke bater).

```bash
cd <clone do bia-credit-hive-plugin>
git checkout feat/ondas-1-e-2 && git pull

rm -rf /tmp/pr7 && mkdir -p /tmp/pr7 && unzip -q ~/Downloads/bia-credit-hive-plugin.zip -d /tmp/pr7
for f in \
  README.md \
  com.github.copilot/agents/bchive-review.agent.md \
  scripts/core/bchive.mjs \
  scripts/core/configurar.mjs \
  scripts/core/contexto.mjs \
  scripts/core/eval-revisor.mjs \
  scripts/core/hook.mjs \
  scripts/core/lib/comum.mjs \
  skills/init/assets/referencias/contrato.md \
  testes/smoke.mjs
do cp "/tmp/pr7/bia-credit-hive-plugin/$f" "$f"; done

git status --short          # esperado: só os 10 acima
node testes/smoke.mjs       # esperado: 80/80
```

## 2. Commit e push

Um commit só: os itens dividem arquivos (`bchive-review.agent.md` nos itens 1 e 2, `hook.mjs` nos itens 4 e 8 e o
`smoke.mjs` em todos), então separar por item exigiria `git add -p` sem ganho para o squash.

```bash
git add README.md com.github.copilot scripts skills testes
git commit -F - <<'EOF'
fix: address Copilot review findings on PR #7

- review agent: strict mode no longer requires a subagent
- round cap (pacote-revisao) and refused verdict format (gravar-veredito) exit with 1, handled by the phase
- contexto --perfil --gravar writes the developer's draft instead of regenerating it
- hook: MCP tools classified by verb as whole word (reads with commit/comment pass, add/run/star/request deny)
- doctor: plugin version from the sessionStart of the same session as the last event
- reviewer eval: multi-line findings, footer stop, defect-specific clues, cited line within 2 lines
- configurar: nested Node projects and root Java build detected with a root package.json (workspaces excluded)
- active agent window down from 30 s to 10 s
EOF
git push
```

## 3. Respostas das threads

Troque `<sha>` pelo hash do commit (`git log -1 --format=%h`) e resolva cada thread depois de responder.

| Thread | Resposta |
|---|---|
| r4746391970 (modo estrito) | Corrigido em `<sha>`: a pré-condição voltou a valer só fora do modo estrito ("If strict mode was not requested and you cannot create a subagent…"). O estrito roda `bchive.mjs estrito` pelo terminal e não delega. |
| r4746392015 (código 2 que manda parar) | Corrigido em `<sha>`: `pacote-revisao` no teto de rodadas e `gravar-veredito` com resposta fora do formato saem com 1, que pela taxonomia é condição do fluxo. A seção 14 do contrato e o `bchive-review` nomeiam os dois casos e o que fazer (seguir com os outros estágios ou eixos; delegar de novo uma vez). Hash que não bate, árvore suja e alvo inválido continuam 2. O mesmo defeito existia no formato recusado, que a revisão não apontou: entrou junto. |
| r4746392166 (`--gravar` ignora o rascunho) | Corrigido em `<sha>`: `--perfil --gravar` grava o rascunho de `.bchive/estado/perfil-projeto.md` como o dev deixou, com a mesma proteção de edição e o `--substituir`. Sem rascunho, sai com 2 e o passo `contexto --perfil`. Smoke: linha acrescentada ao rascunho chega ao `perfil.md`. |
| r4746392353 (MCP por substring) | Corrigido em `<sha>`: a classificação é pelo verbo, por palavra inteira. Palavra de escrita forte (create, update, write, push, delete, merge…) nega em qualquer posição; senão vale o primeiro verbo conhecido (get/list/search/read… passam; add/run/star/request/mark… negam); sem verbo conhecido, passa. `commit` e `comment` saíram por serem substantivos. O smoke cobre os 20 nomes da revisão nos dois agentes com limite. Nome com segmento `-mcp-` passou a contar como MCP. |
| r4746392397 (`doctor` mistura sessões) | Corrigido em `<sha>`: a versão vem do `sessionStart` da mesma sessão do último evento; sem ele nos dois arquivos mensais, fica desconhecida. Smoke: sessão A antiga com o último evento e sessão B nova abrindo depois dá `PENDENTE plugin-vivo` com a versão de A. |
| r4746392224 (linhas de continuação) | Corrigido em `<sha>`: as linhas sem etiqueta seguintes são juntadas ao achado até o próximo item, parando no rodapé do veredito (`Revisão local:`, `Arquivos revisados:`, `Régua:`) para hash nenhum casar com pista. |
| r4746392278 (pista genérica) | Corrigido em parte em `<sha>`: `limite` saiu de S1, e `extra`, `zero`, `decimal` e `logger` deram lugar a pistas que descrevem o defeito; a pista começa palavra (`nan` não casa com "financiamento"). Ficou de fora exigir a linha exata do gabarito, que deixaria o eval frágil; no lugar disso, quando o achado cita `parcelas.ts:<n>`, só casa a até 2 linhas do bug plantado. |
| r4746392100 (monolito com `package.json` na raiz) | Corrigido em `<sha>`: com `package.json` na raiz, os projetos Node de subpasta (o mais externo de cada árvore, até 5) e o build Java da raiz também são detectados, e a pasta deles ganha camada só com as próprias verificações. Pacotes de `workspaces`/`pnpm-workspace.yaml`, projetos do `angular.json` e pastas dentro da raiz do código continuam do projeto da raiz. O caso reproduzido agora propõe `lint/tipos/testes-frontend` e `compilacao`; MFE Angular, workspaces e repositório sem `package.json` na raiz saem com a proposta idêntica à anterior. |
| r4746392324 (janela de 30 s) | Corrigido em `<sha>` com a correção barata: janela de 10 s, porque os dois hooks do prompt têm `timeoutSec: 5`. Correlação exata por turno fica para quando o canário mostrar se o `userPromptSubmitted` traz um id de turno. Impacto era só métrica. |
