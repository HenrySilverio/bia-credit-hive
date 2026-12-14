# Entrega workspace · init numa pasta com vários repositórios (frente B)

PR nova, a partir da `main` atualizada do repositório do plugin.

Zip: `workspace.zip` (16 arquivos, nenhum a remover). Os comandos supõem o zip em `~/Downloads`; se estiver em
outro lugar, troque o caminho em `ZIP=`.

O que muda para quem usa:

- `/bch-init` numa pasta fora de Git com repositórios um nível abaixo (a pasta da squad, com BFF, front e
  outros) deixa de dar "esta pasta não é um repositório Git": lista os repositórios, pergunta quais preparar e
  prepara cada um como se rodasse dentro dele. Um que falha não para os outros; o relatório final diz qual.
  A pasta de cima não ganha `.bchive/`.
- `/bch-doctor` na pasta mostra uma linha por repositório, o que saiu da pasta e o que o init ainda não preparou.
- Com a pasta aberta, as guardas, o mapa e o evento de uso são os do repositório do arquivo tocado. Arquivo fora
  de repositório preparado: sem fluxo. Portão humano continua negado ao agente no terminal.
- O discovery na pasta salva um briefing por repositório afetado, com o mesmo ticket e as linhas `Projeto:` e
  `Relacionado:`; o `bchive briefing` confere. O `/bch-start` na pasta aponta o plano de cada briefing, na ordem
  de dependência.
- Plano, implementação, revisão e canário seguem com a pasta do repositório aberta.
- README e passeio citam a pasta com vários repositórios.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/workspace.zip
git switch main && git pull --ff-only
git switch -c feat/workspace-init
unzip -o "$ZIP" -x ENTREGA.txt REMOVER.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `96/96 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira. Os dois passos novos
começam com `workspace:`; se um deles falhar só no Windows, a saída dele é o que eu preciso.

```bash
git status --short
```

Esperado: exatamente estes 16 arquivos com `M`:

```
 M README.md
 M com.github.copilot/agents/bchive-discovery.agent.md
 M scripts/core/bchive.mjs
 M scripts/core/hook.mjs
 M scripts/core/lib/comum.mjs
 M scripts/core/lib/validar.mjs
 M scripts/core/tour.mjs
 M skills/bch-doctor/SKILL.md
 M skills/bch-grill/SKILL.md
 M skills/bch-init/SKILL.md
 M skills/bch-init/assets/referencias/contrato.md
 M skills/bch-init/assets/referencias/molde-briefing.md
 M skills/bch-init/scripts/init.mjs
 M skills/bch-start/SKILL.md
 M skills/bch-triagem/SKILL.md
 M testes/smoke.mjs
```

## 3. Teste rápido na pasta de uma squad (opcional, antes do push)

Numa pasta fora de Git com dois clones (troque os nomes):

```bash
cd /c/caminho/da/pasta-da-squad
node /c/caminho/do/clone-do-plugin/skills/bch-init/scripts/init.mjs
node /c/caminho/do/clone-do-plugin/skills/bch-init/scripts/init.mjs --repo bff --repo front
node /c/caminho/do/clone-do-plugin/scripts/core/bchive.mjs doctor
```

Esperado: a primeira chamada lista os repositórios e não prepara nada; a segunda prepara os dois e fecha com o
bloco `=== pasta <nome> ===`; o doctor mostra uma linha por repositório. A pasta de cima continua sem `.bchive/`.

## 4. Commit e push

```bash
git add -A
git commit -F - <<'EOF'
feat: init prepares the repositories of a folder that holds several

Numa pasta fora de Git com repositórios um nível abaixo (a pasta da
squad), o init lista os repositórios e, com --repo <pasta> para cada um
escolhido, prepara cada repositório como se rodasse dentro dele. Um que
falha não para os outros; o relatório final diz qual. A pasta de cima
não ganha .bchive/: só um registro na máquina com os nomes dos
repositórios preparados.

O doctor na pasta resume cada repositório. Com a pasta aberta, o hook
usa o repositório do arquivo tocado para as guardas, o mapa e o evento
de uso; fora de repositório preparado não há fluxo, e portão humano
continua negado ao agente no terminal.

O discovery na pasta salva um briefing por repositório afetado, com o
mesmo ticket e as linhas Projeto e Relacionado, que o bchive briefing
confere. O start na pasta aponta o plano de cada briefing. Plano,
implementação, revisão e canário seguem com a pasta do repositório
aberta.
EOF
git push -u origin feat/workspace-init
```

## 5. PR

Título:

```
feat: init prepares the repositories of a folder that holds several
```

Descrição:

```
## Por quê

Devs abrem no VS Code a pasta da squad, com vários clones (BFF, front e outros), e o `/bch-init` respondia
"esta pasta não é um repositório Git".

## O que muda

- **Init.** Fora de Git, com repositórios um nível abaixo, o init lista os repositórios e não prepara nada. Com
  `--repo <pasta>` para cada um escolhido, prepara cada repositório como se rodasse dentro dele. Um que falha não
  para os outros, e o relatório final diz qual. Pasta sem repositório: erro pedindo a pasta de um repositório ou
  uma pasta que contenha repositórios. O comando continua um só (`/bch-init`); a skill pergunta quais preparar
  e pergunta dos hooks do Git uma vez para todos.
- **Registro.** A pasta de cima não ganha `.bchive/`. O init grava na máquina só os nomes dos repositórios
  preparados dela; cada repositório mantém o próprio registro.
- **Doctor.** Na pasta, uma linha por repositório com o resumo do doctor dele, mais o repositório que saiu da
  pasta e o que o init ainda não preparou.
- **Hook.** Com a pasta aberta, o repositório de cada evento é o registrado que contém os arquivos da chamada:
  guardas, limites dos agentes, atualização do mapa e evento de uso são os desse repositório. Arquivo fora de
  repositório preparado: sem fluxo. No terminal valem as guardas lidas do texto do comando; portão humano
  continua do dev.
- **Discovery.** Um pacote de contexto por repositório preparado. O briefing ganha `Projeto:` e `Relacionado:`
  (um briefing por repositório afetado, mesmo ticket); o `bchive briefing` avisa se o relacionado não existe e
  recusa se for de outro ticket. O `/bch-start` na pasta aponta o plano de cada briefing, na ordem de
  dependência.
- **Documentação.** README e passeio citam a pasta com vários repositórios.

## Limite desta versão

Na pasta da squad rodam init, doctor, start e discovery. Plano, implementação, revisão, archive e canário seguem
com a pasta do repositório aberta: os caminhos dessas fases são relativos ao repositório.

## Como foi verificado

- `node testes/smoke.mjs`: 96/96 no Git Bash do Windows (2 passos novos, `workspace:`).
- Passos novos: pasta com dois repositórios, uma pasta comum e um repositório que falha; listagem, preparo,
  registro, doctor da pasta, guardas pelo arquivo tocado, portão humano no terminal, evento de uso com o
  repositório certo, pacote do discovery por repositório, briefing relacionado e repositório que sai da pasta.
```

Sobre o tipo: `feat:` faz o release-please subir a versão menor. Não quebra quem usa o init dentro de um
repositório: esse caminho não mudou.

Depois do merge, me diga o commit para eu mover a tag `banco/main` e atualizar a passagem. Falta ainda o teste
real com o dev da squad (fatia 06 do plano).
