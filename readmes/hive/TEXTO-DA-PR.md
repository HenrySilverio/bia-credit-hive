**Título:** `feat: literal errors, doctor, next-step block, tour, project profile and reviewer evals`

**Branch:** `feat/ondas-1-e-2` → `main`

---

## O que muda

Experiência do dev e diagnóstico (Ondas 1 e 2 do checklist do Hive), mais uma correção do Vault achada no piloto. Nenhuma mudança no fluxo, nos portões humanos nem no formato dos artefatos; o que já está instalado continua funcionando.

**Erro sempre literal**
- Todo script do núcleo sai com 0 (ok), 1 (condição do fluxo), 2 (uso errado ou pré-condição) ou 3 (falha interna) e, fora do 0, termina com um bloco fixo: `ERRO bchive <comando>:`, `motivo:`, `o que fazer:`, `código:`. Sem pilha de erro e sem a pasta do usuário.
- Os agentes com terminal colam o bloco inteiro e param. Exceção: o código 1 que a fase trata como resultado (verificação REPROVA, `validar`, `briefing`, `okf checar`).

**Diagnóstico: `bchive doctor` e `/bia-credit-hive:doctor`**
- Só leitura. Usa as mesmas checagens do `init` (agora numa função única, `diagnosticar`), sem corrigir nem gravar nada.
- Acrescenta: terminal (Git Bash), núcleo copiado × plugin instalado, se os hooks do plugin estão rodando nesta janela (e quando pedir *Developer: Reload Window*), versões do VS Code, do Copilot Chat e do Hive, modelo por fase.
- Bloco "Para o suporte" só com versões e níveis.

**Comandos nas duas ferramentas e Próximo passo**
- No GitHub Copilot app os comandos não têm prefixo (`/plan`); no VS Code têm (`/bia-credit-hive:plan`). Toda saída de script mostra as duas formas; o hook aceita as duas.
- Toda fase termina com o mesmo bloco **Próximo passo** (`bchive proximo <id>`): o que terminou, quem faz o próximo passo e o comando.
- Na implementação, a lista de tarefas do chat mostra as fatias (`fatias <id> --todo`).

**Verificação fora do padrão**
- `"pasta"` por verificação no `verificacao.json`: o comando roda dentro da subpasta (front em `frontend/`) e os achados voltam com o caminho da raiz.
- O `configurar` propõe lint, tipos e testes para front em subpasta e a compilação para Maven e Gradle (com o wrapper do repositório).

**Métricas de uso**
- Agente ativo em todo evento, ticket da mudança aberta, sessão fora de repositório Git marcada, sessões sem início nem turno fora da conta, MCP do GitHub reconhecido, planos contados pelo agente.
- Tokens só entram numa sessão quando a chamada se liga a ela; o resto aparece como "não atribuído".

**Novos comandos**
- `/bia-credit-hive:tour`: passeio guiado numa mudança de exemplo, numa pasta temporária, sem tocar no repositório e sem rodar portão.
- `/bia-credit-hive:contexto`: perfil do projeto (stack, camadas, verificações, pastas) em `conhecimento/projeto/perfil.md`, gravado só com o "ok" do dev; o plano e o executor leem a parte das pastas da tarefa.
- `node .bchive/bin/eval-revisor.mjs montar | pontuar`: mede a revisão de código contra bugs plantados por eixo, para quem mexe nos agentes.

**Segurança dos limites (hook)**
- Ferramenta MCP que muda algo fora da máquina (arquivo ou PR no GitHub, issue) é negada ao agente de entrada e aos agentes do Vault.
- A isenção por nome de "todo/título" virou categoria: só vale para chamada sem caminho de arquivo.

**Correção do Vault (achada no piloto)**
- Numa sessão do `bchive-vault`, a primeira busca caía na regra "mapa antes de busca", que mandava rodar o `bchivemap.mjs`; os limites do agente negam esse comando e a extração travava. A regra não vale mais na sessão do Vault (o agente não localiza código: lê só os arquivos da extração pelo caminho), e o `bchive-vault` perdeu a ferramenta de busca. Para os outros agentes, a regra continua igual (o teste confere os dois lados).
- `/bia-credit-hive:vault-plan` sem squad agora explica o que é a squad (a pasta em `vault/squads/`, o mesmo nome do CODEOWNERS) e como informar: `squad: <nome>` no comando ou `"vault": { "squad": "<nome>" }` no `.bchive/bchive.json`.

**Documentação**
- README atualizado (comandos nas duas formas, erro literal, `doctor`, perfil do projeto, Vault com quem confirma e a configuração, monolito e Java, utilitários, modelo por fase, privacidade).

## Como testar

```bash
node testes/smoke.mjs        # 80/80 (13 passos novos; os 16 novos ou alterados falham contra a main)
```

No repositório de teste, depois de instalar a versão da branch pelo `bradesco-marketplace-unstable`:
1. `/bia-credit-hive:doctor` no chat: `plugin-vivo` em `ok`.
2. `node .bchive/bin/bchive.mjs validar NAO-1-existe` no Git Bash: bloco `ERRO` com `código: 2`.
3. `/bia-credit-hive:tour` até o passo 6; `git status` do repositório continua limpo.
4. No Copilot app: `/start` e `/init` sem prefixo.
5. Agente `bchive-vault`: `/bia-credit-hive:vault-plan <pasta>` sem squad pergunta a squad; com `squad: <nome>`, vai até o plano sem ser negado pelo mapa.

## Fora desta PR

- Importador de telemetria (só span `chat`): fica com a frente de tokens por sessão.
- Modelo por fase: só a configuração (vazia por padrão); nenhum modelo é fixado no plugin.
