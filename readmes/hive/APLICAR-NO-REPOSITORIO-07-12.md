# Aplicar o pacote 2.0.0 no repositório do plugin

Pacote único das três frentes de 07/12: comandos com o prefixo `bch-` (C1), agentes enxutos e `/bch-agentes` (A1 e A2),
discovery lendo o Vault e fechar em OKF (V1 e V2). A base é a `main` atual, que já tem a telemetria 2 e as correções
da PR #10.

- Branch: `feat/bch-comandos-agentes-vault`
- Commit: `feat!:`. O release-please faz a 2.0.0.
- Smoke esperado: **88/88**. Lint: zero aviso.

Arquivos, todos em `vault-discovery/`:

- `bia-credit-hive-plugin.zip`: o pacote com a marca. É o que vai para o repositório.
- `bia-credit-hive-fonte-completa.zip`: a fonte (núcleo, marca, ferramentas e passagem). Daqui só sai o
  `atualizar-plugin-json.mjs`.
- `bia-credit-hive-docs.zip`: o site da documentação. **Não vai para o repositório do plugin.**

Todos os comandos abaixo são para o Git Bash, com Node 22 ou 24. Troque `CLONE` pela pasta do seu clone do plugin.

## 1. Descompactar

```bash
cd ~/Downloads
rm -rf hive-pacote && mkdir hive-pacote
unzip -q bia-credit-hive-plugin.zip -d hive-pacote
unzip -q -j -o bia-credit-hive-fonte-completa.zip ferramentas/atualizar-plugin-json.mjs -d ~/Downloads
ls hive-pacote/bia-credit-hive-plugin
# esperado: README.md  com.github.copilot  docs  plugin.json  scripts  skills  testes
```

## 2. Branch a partir da main

```bash
CLONE=~/repos/bia-credit-hive-plugin      # ajuste
cd "$CLONE"
git switch main
git pull --ff-only
git status --short                         # tem que sair vazio
git switch -c feat/bch-comandos-agentes-vault
```

## 3. Levar os arquivos

As skills mudaram de pasta (`skills/<nome>` virou `skills/bch-<nome>`), dois agentes saíram (`bchive-prototipo` e
`bchive-review`) e há um arquivo novo no núcleo. Por isso as quatro pastas do plugin saem inteiras e entram as do
pacote. O `plugin.json` do repositório fica: a versão é do release-please, e o script muda só a descrição e o autor.

```bash
git rm -r -q com.github.copilot scripts skills testes
P=~/Downloads/hive-pacote/bia-credit-hive-plugin
cp -r "$P/com.github.copilot" "$P/scripts" "$P/skills" "$P/testes" .
mkdir -p docs && cp -r "$P/docs/." docs/
cp "$P/README.md" README.md
node ~/Downloads/atualizar-plugin-json.mjs
git add -A
```

Antes de seguir, confira o que saiu:

```bash
git diff --cached --name-status --diff-filter=D
```

Só podem aparecer os agentes que saíram, `com.github.copilot/agents/bchive-prototipo.agent.md` e
`com.github.copilot/agents/bchive-review.agent.md`. Um deles pode não aparecer, porque o Git o mostra como renomeado
para a skill que o substituiu. As pastas antigas das skills aparecem como `R` (renomeadas), e não como `D`. Se sair
outro arquivo como `D`, pare: ele existia só no repositório. Traga de volta com
`git restore --source=HEAD --staged --worktree <arquivo>`.

## 4. Validar

O teste de fumaça não usa rede nem dependência:

```bash
node testes/smoke.mjs
# última linha esperada: 88/88 passos ok.
```

O lint usa `no-undef` e `no-unused-vars` nos scripts. A configuração fica fora do repositório:

```bash
cat > ~/eslint-hive.config.mjs <<'EOF'
const g = Object.fromEntries(['process', 'console', 'Buffer', 'URL', 'URLSearchParams', 'setTimeout', 'clearTimeout',
  'setInterval', 'clearInterval', 'setImmediate', 'structuredClone', 'TextEncoder', 'TextDecoder', 'AbortController',
  'fetch', 'globalThis', 'queueMicrotask', 'performance', 'Intl'].map((k) => [k, 'readonly']));
export default [{
  files: ['**/*.mjs'],
  languageOptions: { ecmaVersion: 2024, sourceType: 'module', globals: g },
  rules: { 'no-undef': 'error', 'no-unused-vars': ['warn', { varsIgnorePattern: '^_', argsIgnorePattern: '^_' }] },
}];
EOF
npx --yes eslint@9 -c ~/eslint-hive.config.mjs scripts skills/*/scripts testes && echo "lint ok"
find . -name '*.mjs' -not -path './node_modules/*' -print0 | xargs -0 -n1 node --check && echo "sintaxe ok"
```

Se a rede do banco bloquear o `npx`, rode só o `node --check` e diga isso na PR. O lint já passou no pacote, com zero
aviso.

## 5. Commit e push

```bash
git commit -F - <<'EOF'
feat!: bch- command prefix, leaner agents and Vault-aware discovery

- Every skill is now bch-<name> (/bch-init in the Copilot app, /bia-credit-hive:bch-init in VS Code),
  because the app's own /init, /plan and /review hid the Hive commands.
- 12 to 10 agents: the prototype is a skill of bchive-discovery and the review is a skill that runs
  at the end of bchive-plan and bchive-implement; the isolated bchive-gf reviewer is unchanged.
- /bch-agentes finds, fixes (preview and backup) and creates the squad's agents as subagents.
- Discovery reads the tribe's Vault (OKF 0.2) through a context package written by the hook on every
  message; without a Vault it uses the project profile, standards, team rules and the code map summary.
- Closing a change writes OKF 0.2 notes to conhecimento/notas/, checked with the Vault rules
  (bchive.mjs notas); init drafts the project profile.

BREAKING CHANGE: commands were renamed from /<name> to /bch-<name> (VS Code: /bia-credit-hive:bch-<name>);
the agents bchive-prototipo and bchive-review were removed (use /bch-prototipo in bchive-discovery and
/bch-review in bchive-plan or bchive-implement). Run /bch-init once in each repository to refresh the core.
EOF
git push -u origin feat/bch-comandos-agentes-vault
```

## 6. A PR

Título: `feat!: bch- command prefix, leaner agents and Vault-aware discovery`

Descrição:

```markdown
## Resumo

Três frentes num pacote só, todas por cima da main com a telemetria 2:

1. **Comandos `bch-` (quebra).** As 24 skills viraram `bch-<nome>`. O GitHub Copilot app tem `/init`, `/plan` e
   `/review` próprios, e eles escondiam os do Hive. Agora são `/bch-init` no app e `/bia-credit-hive:bch-init`
   no VS Code. No relatório de uso, o histórico antigo conta com o nome novo.
2. **Agentes enxutos: de 12 para 10.** O protótipo virou a skill `bch-prototipo` do `bchive-discovery`. A revisão
   virou a skill `bch-review`, que roda no fim do `bchive-plan` (spec) e, depois do commit da última fatia, no
   `bchive-implement` (código). Quem julga continua sendo o `bchive-gf`, em subagente novo e com o pacote literal.
   O fluxo cai de 7 chats para 4. O `/bch-agentes` acha, corrige (com prévia e cópia) e cria os agentes da squad
   como subagentes.
3. **Vault no discovery e no fechar.**
   - A cada mensagem do discovery (`bch-grill`, `bch-triagem`, `bch-prototipo`), o hook grava
     `.bchive/estado/contexto-discovery.md`. Ele traz as notas do Vault da squad e da área comum da tribo mais
     ligadas à conversa, o glossário e o resumo do mapa por pasta.
   - O Vault é procurado no `vault.caminho`, no plugin instalado e no `vault.clone`, nessa ordem.
   - Sem Vault, entram o perfil do projeto, os padrões e as regras do time, e o discovery pergunta uma vez se a
     tribo tem um Vault. `vault.tribo: "sem-vault"` encerra a pergunta.
   - Cada nota vira uma pergunta de confirmação, nunca uma resposta, e só entra no briefing com o "sim" do dev e
     a origem.
   - O texto que o dev digita só serve para ordenar as notas e não é gravado.
   - No fechar, o registro da mudança continua (PR, QA, uso) e nunca vai ao Vault. As regras e decisões duráveis
     viram notas OKF 0.2 em `conhecimento/notas/`, validadas pelo `bchive.mjs notas` com o mesmo normalizador e
     as mesmas regras da extração do Vault. Elas seguem para o Vault pelo fluxo de sempre
     (`/bch-vault-plan conhecimento/notas`).
   - O `init` passa a gerar o rascunho do perfil do projeto.

## Quebra e migração

- Os comandos mudaram de `/<nome>` para `/bch-<nome>`. Avisar as squads antes do release.
- Saíram os agentes `bchive-prototipo` e `bchive-review`.
- Cada repositório roda `/bch-init` uma vez, para copiar o núcleo novo.

## Como foi testado

- Teste de fumaça: 88/88 no núcleo e no pacote da marca. Os passos novos falham no código anterior.
- Lint (`no-undef`, `no-unused-vars`): zero aviso. `node --check` em todo `.mjs` do pacote.
- Nenhum termo proibido no pacote.

## A validar na F10

- `/bch` no app lista só os comandos do Hive.
- O plano dispara a revisão da spec no mesmo chat, e o `/bch-review` roda no `bchive-implement` depois do commit.
- O hook do frontmatter do `bchive-discovery` grava o contexto antes da primeira leitura, no app e no VS Code.
- A pasta real do plugin do Vault instalado em cada ferramenta (no VS Code, a saída é o `vault.caminho`).
- Um agente corrigido pelo `/bch-agentes` aparece como subagente depois do Reload Window, no Windows.
```

## Depois do merge

- O release-please abre a PR da 2.0.0. Com o merge dela, avise as squads da troca de `/init` para `/bch-init`.
- O site da documentação (`bia-credit-hive-docs.zip`) segue pelo canal de sempre, fora do repositório do plugin.
