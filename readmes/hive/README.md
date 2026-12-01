<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/bia-credit-logo-escuro.svg">
    <img src="docs/assets/bia-credit-logo.svg" height="64" alt="b.IA Credit">
  </picture>
</p>

# bia-credit-hive

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
    <img src="docs/assets/banner-light.svg" width="900" alt="b.IA Credit Hive, plugin do GitHub Copilot: do ticket do Jira à PR com plano em fatias, revisor sem contexto e OK do QA antes de fechar. Um favo com as etapas discovery, plano, fatias, revisão, QA e lições em volta do Hive; 12 agentes, 24 comandos e 8 portões humanos.">
  </picture>
</p>

**b.IA Credit Hive** é um plugin do GitHub Copilot que leva uma demanda **do ticket do Jira até a PR** com método.
Primeiro entende o problema, depois planeja em fatias pequenas e implementa uma fatia por vez, com o agente da sua stack.
A revisão é feita por um agente que não viu a conversa, e a mudança só fecha **depois do OK do QA**.

Funciona em front-end, BFF, backend e legado (COBOL, mainframe). Quem decide é sempre uma pessoa: os agentes nunca rodam os oito portões humanos.

## Por onde começar

| Você é | Leia primeiro | Depois |
| --- | --- | --- |
| Estagiário ou júnior | [Instalação](#instalação) e o passeio `/bia-credit-hive:tour` | [O fluxo](#o-fluxo) e [Quando algo dá errado](#quando-algo-dá-errado) |
| Dev pleno ou sênior | [Instalação](#instalação) e [O fluxo](#o-fluxo) | [Recursos avançados](#recursos-avançados) |
| Especialista ou tech lead | [Como funciona](#como-funciona-a-colmeia) e [Para cada papel](#para-cada-papel) | [Preparar um agente seu](#preparar-um-agente-seu-para-executar-fatias) e [Uso e privacidade](#uso-e-privacidade) |
| QA | [Para cada papel](#para-cada-papel) (QA) | [Se o QA achar erro depois do archive](#se-o-qa-achar-erro-depois-do-archive) |
| PO ou PM | [Para cada papel](#para-cada-papel) (PO ou PM) | [Vault de conhecimento](#vault-de-conhecimento-do-código-para-o-vault-da-tribo) |
| Gestão | Este resumo e [Uso e privacidade](#uso-e-privacidade) | A documentação completa, na visão de gestão |

**Documentação completa:** os Fundamentos de IA e a documentação do Hive, com uma trilha de leitura por perfil e a
visão de gestão ou técnica, estão no zip `bia-credit-hive-docs` distribuído no Teams da BU Crédito. Descompacte e abra
`ABRIR-AQUI.html`; não precisa de internet nem de instalação. A documentação não fica neste repositório.

<details>
<summary><strong>Sumário</strong></summary>

- [Onde usar e requisitos](#onde-usar-e-requisitos)
- [Instalação](#instalação)
- [O fluxo](#o-fluxo)
- [Quando algo dá errado](#quando-algo-dá-errado)
- [Para cada papel](#para-cada-papel)
- [Como funciona: a colmeia](#como-funciona-a-colmeia)
- [Recursos avançados](#recursos-avançados)
- [Uso e privacidade](#uso-e-privacidade)
- [Atualizar e remover](#atualizar-e-remover)
- [Estrutura do plugin](#estrutura-do-plugin)
- [Feedback](#feedback) · [Como contribuir](#como-contribuir)

</details>

## Onde usar e requisitos

O melhor uso hoje é no **VS Code**, com o chat no harness Copilot, ou no **GitHub Copilot app**.

O harness Local não é suportado: nele o revisor recebe ferramentas que não deveria, e o canário reprova. Outras
superfícies, como o Copilot CLI, ainda não foram validadas com o fluxo.

Requisitos:

- VS Code com o GitHub Copilot (chat no harness Copilot) ou o GitHub Copilot app.
- Node LTS atual (22 ou 24) no PATH do VS Code. Quem não tem pede a instalação pelo catálogo de software e depois
  fecha e abre o VS Code. Abaixo do 22, o `init` e o `configurar` param; versão ímpar ou acima de 24 só avisa.
- Repositório Git aberto pela raiz.
- Git Bash para os comandos de terminal.

**Os comandos nas duas ferramentas.** No GitHub Copilot app os comandos aparecem sem prefixo (`/init`, `/plan`).
No VS Code, aparecem com o prefixo do plugin (`/bia-credit-hive:init`, `/bia-credit-hive:plan`).

Este README usa a forma do VS Code; no app, tire o `bia-credit-hive:`. O que o Hive escreve para você (o bloco
**Próximo passo** e as mensagens dos scripts) já traz as duas formas.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/divider-dark.svg">
    <img src="docs/assets/divider-light.svg" width="900" alt="">
  </picture>
</p>

## Instalação

**[Instalar no GitHub Copilot app][install-app]** · **[Instalar no VS Code][install-vscode]**

Antes da primeira release estável, o plugin só está no `bradesco-marketplace-unstable`. Para testar por lá, veja
[Teste antes da release](CONTRIBUTING.md#teste-antes-da-release).

Leva uns 10 minutos, a maior parte esperando o mapa do projeto ser montado. Nada disso exige `npm install`, rede
ou permissão de administrador, e nada vai para o Git do produto além de `conhecimento/`.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/terminal-dark.svg">
    <img src="docs/assets/terminal-light.svg" width="900" alt="Primeiros 10 minutos no chat do Copilot, com o agente bchive: /bia-credit-hive:init prepara o repositório (núcleo em .bchive/bin, mapa do projeto e canário); /bia-credit-hive:tour faz o passeio numa mudança de exemplo; /bia-credit-hive:start com o pedido responde o próximo passo, por exemplo /bia-credit-hive:triagem GPCNLS-10019 no agente bchive-discovery.">
  </picture>
</p>

1. **Abra a pasta raiz do repositório** no VS Code (ou no Copilot app) e um **chat novo** no harness Copilot.
2. **Confira se o plugin carregou.** O seletor de agentes tem que mostrar `bchive`, `bchive-discovery`, `bchive-plan`,
   `bchive-review`, `bchive-implement`, `bchive-archive`, `bchive-prototipo` e `bchive-vault`. Ao digitar
   `/bia-credit-hive:` (no app, só `/`), aparecem os 24 comandos.

   Se não aparecerem, rode *Developer: Reload Window*. Se continuar, veja [Quando algo dá errado](#quando-algo-dá-errado).
3. **Prepare o repositório**, com o agente **bchive** selecionado:

   ```
   /bia-credit-hive:init
   ```

   Ele copia o núcleo para `.bchive/bin/`, cria os arquivos do time que faltam e põe `.bchive/` no
   `.git/info/exclude`. Depois monta o mapa do projeto e roda o canário, a prova de que o revisor não recebe a conversa.

   Termina com a lista de verificações, e item **GRAVE** vem com o que fazer. Rode de novo depois de cada
   atualização do plugin.
4. **Ajuste ao repositório**, em qualquer agente com terminal:

   ```
   /bia-credit-hive:configurar
   ```

   Propõe o `verificacao.json` (lint, tipos e testes por camada, provando cada comando) e um rascunho de `padroes.md`.
   Só grava com o seu "ok".
5. **Primeira vez?** Faça o passeio numa mudança de exemplo, fora do seu repositório. Nenhum portão roda e nada do
   seu repositório muda.

   ```
   /bia-credit-hive:tour
   ```
6. **Primeiro pedido.** O `start` diz por onde começar e a mensagem exata para o próximo chat:

   ```
   /bia-credit-hive:start quero mostrar o saldo projetado na confirmação (GPCNLS-10019)
   ```
7. **(Recomendado) Audite a sua personalização**, no agente `bchive`:

   ```
   /bia-credit-hive:squad-audit
   ```

   Mostra quanto as suas instruções, agentes e hooks custam em tokens por pedido e o que conflita com o fluxo.

<details>
<summary>Outras ferramentas (não validadas com o fluxo)</summary>

O Copilot CLI e o Claude Code instalam o plugin, mas o fluxo ainda não foi validado neles. Rode o canário antes de
confiar na revisão isolada.

No Copilot CLI:

```sh
copilot plugin install bia-credit-hive@bradesco-marketplace
```

O Claude Code não recebe o `bradesco-marketplace` da empresa, então adicione-o antes:

```text
/plugin marketplace add Bradesco-Automation/bradesco-marketplace
/plugin install bia-credit-hive@bradesco-marketplace
```

</details>

## O fluxo

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/flow-dark.svg">
    <img src="docs/assets/flow-light.svg" width="900" alt="Fluxo em seis alvéolos: 1 Discovery (:triagem ou :grill), 2 Plano (:plan), 3 Spec aprovada (portão humano), 4 Fatias (:implement), 5 Revisão (:review), 6 Fechar depois do OK do QA.">
  </picture>
</p>

**Uma fase por chat.** Cada fase tem o seu agente, e o comando só funciona com o agente certo selecionado. O estado
fica em arquivos dentro de `.bchive/`, então outro dev (ou você amanhã) continua de onde parou.

**O id da mudança e o caminho do briefing vêm prontos** no bloco **Próximo passo** da fase anterior: copie de lá.

| Fase | Agente | Comando |
| --- | --- | --- |
| Entender a dor ou o ticket | `bchive-discovery` | `/bia-credit-hive:grill <a necessidade>` ou `/bia-credit-hive:triagem <ticket>` |
| Decidir vendo funcionar (opcional) | `bchive-prototipo` | `/bia-credit-hive:prototipo <a pergunta>` |
| Planejar | `bchive-plan` | `/bia-credit-hive:plan <caminho do briefing.md>` |
| Revisar a spec | `bchive-review` | `/bia-credit-hive:review spec <change-id>` |
| **Aprovar a spec** | **você, no Git Bash** | `node .bchive/bin/bchive.mjs aprovar-spec <change-id> --por "<seu nome>"` |
| Implementar (uma fatia por chat) | `bchive-implement` | `/bia-credit-hive:implement <change-id>` |
| Revisar o código | `bchive-review` | `/bia-credit-hive:review <change-id>` |
| Arquivar e escrever a descrição da PR | `bchive-archive` | `/bia-credit-hive:archive <change-id>` |
| **OK de quem testou** | **QA ou você, no Git Bash** | `node .bchive/bin/bchive.mjs qa-ok <pasta arquivada> --por "<nome>" --ambiente "<ambiente>" --resultado "<o que passou>"` |
| Registro de conhecimento | `bchive-archive` | `/bia-credit-hive:fechar <pasta arquivada> <número da PR>` |

Na dúvida, `/bia-credit-hive:start <o que você quer fazer>` diz o próximo passo. Ajuste pequeno (teste quebrado,
texto, configuração) não passa pelo fluxo: faça no chat normal, e o `start` avisa quando é o caso.

Os agentes nunca rodam os oito portões humanos, porque o hook nega:

- aprovar a spec;
- aceitar uma revisão reprovada;
- liberar uma rodada extra;
- dar o OK do QA;
- descartar uma mudança;
- aprovar uma lição;
- no Vault, aprovar o plano de extração e confirmar uma nota.

Toda fase termina com o mesmo bloco, para você não ter de adivinhar o que vem depois:

```text
Próximo passo
  terminou:   spec aprovada
  quem faz:   agente bchive-implement, num chat novo
  no chat:    /implement GPCNLS-10019-saldo-projetado   (GitHub Copilot app)
              /bia-credit-hive:implement GPCNLS-10019-saldo-projetado   (VS Code)
```

Quando o próximo passo é seu (um portão), o bloco diz `o dev, no terminal (Git Bash)` e traz o comando pronto. A
qualquer momento, `node .bchive/bin/bchive.mjs proximo` mostra o bloco da mudança da branch.

Na implementação, a lista de tarefas do chat mostra a fatia em andamento, as feitas e as que faltam.

### Se o QA achar erro depois do archive

Não reabra a mudança arquivada. Abra uma mudança nova e pequena na mesma branch e na mesma PR
(`/bia-credit-hive:start` com o erro) e siga o fluxo dela.

Quando o teste passar, o `qa-ok` cobre as duas pastas arquivadas de uma vez. Depois, rode `/bia-credit-hive:fechar`
em cada uma.

### Se a spec mudar no meio, ou a prioridade mudar

- **Descobriu uma decisão durável durante a implementação:** pare o `implement`, rode `/bia-credit-hive:plan`
  com `replanejar: <change-id>` e revise a spec de novo.
- **Desistiu da mudança:** `node .bchive/bin/bchive.mjs descartar <change-id>` mostra o que seria apagado. Só você
  aplica, com `--aplicar`.

## Quando algo dá errado

Todo comando do Hive que falha termina com o mesmo bloco, com o motivo real (nunca uma pilha de erro):

```text
ERRO bchive validar: mudança GPCNLS-1-x não existe
motivo: abertas: GPCNLS-10019-saldo-projetado
o que fazer: rode de novo com o id de uma mudança aberta
código: 2
```

| Código | Quer dizer | O que fazer |
| --- | --- | --- |
| `1` | Condição do fluxo não atendida | Siga o `o que fazer` |
| `2` | Uso errado ou pré-condição que falta | Confira o comando e os argumentos |
| `3` | Falha interna do Hive | Mande o bloco ao time, sem editar |

Os agentes colam o bloco inteiro e param, sem resumir nem tentar outro caminho. A exceção é o código 1 que a própria
fase trata como resultado (por exemplo, uma verificação que reprova): aí o agente mostra a saída e segue o passo
previsto, sem trocar de comando.

Se o chat não reconhece o Hive, ou um comando não aparece logo depois de instalar ou atualizar, rode
`/bia-credit-hive:doctor` no chat ou, no Git Bash, da raiz do repositório:

```sh
node .bchive/bin/bchive.mjs doctor
```

Só lê, nada é gravado. Confere o mesmo que o `init` e mais:

- se o terminal é o Git Bash;
- se o núcleo copiado está igual ao plugin instalado;
- se os hooks do plugin estão rodando nesta janela;
- as versões do VS Code, do Copilot Chat e do Hive.

Se a janela está com o plugin antigo, ele manda rodar *Developer: Reload Window*. O bloco **Para o suporte** só tem
versões e níveis: pode colar no chat do time.

<details>
<summary>Outros problemas comuns</summary>

| Sintoma | O que fazer |
| --- | --- |
| O comando responde "selecione o agente…" | Abra um chat novo, escolha o agente indicado e repita o comando. |
| Canário: "NENHUM evento registrado" | Os hooks não rodaram nesta janela: *Developer: Reload Window* e `/bia-credit-hive:canario`. |
| Canário: ferramentas "FORA DO PERMITIDO" | O chat está no harness Local. Troque para o harness Copilot e rode o canário de novo. |
| "núcleo em .bchive/bin é x e o plugin instalado é y" | O plugin foi atualizado: rode `/bia-credit-hive:init` uma vez no repositório. |
| "NÃO COMMITADO" no implement ou na revisão | `node .bchive/bin/bchive.mjs arvore` mostra o que conta. Personalização em `.github/` não conta. |
| No Copilot app, o `/init` abriu outra coisa | Em validação: o app pode ter um `/init` próprio. A saída do Hive começa com `b.IA Credit Hive … preparado em`. Confira se o agente `bchive` está selecionado e mande a saída do `/doctor` ao time. |
| O relatório de uso sai sem tokens | Veja [Uso e privacidade](#uso-e-privacidade): no app, ligue a telemetria local; no VS Code, depende da TI. |

</details>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/divider-dark.svg">
    <img src="docs/assets/divider-light.svg" width="900" alt="">
  </picture>
</p>

## Para cada papel

**Dev.** Pede no chat o que precisa e recebe um plano revisado antes da primeira linha de código. Implementa uma
fatia por chat, revisa o diff e commita. O Hive nunca commita nem abre PR por você: sugere a mensagem de commit e
escreve a descrição da PR.

**Tech lead.** Aprova uma spec curta em vez de ler um diff gigante. Vê os achados de revisão por eixo:

- **spec:** fez o combinado;
- **padroes:** segue as regras do time;
- **plantao:** não tem bug, risco nem problema de carga.

Na revisão de padrões, só bloqueia regra declarada do time (`.bchive/padroes.md`, arquivos listados em
`instrucoes.doTime` ou lição aprovada do tipo regra). Aceitar uma reprovação é seu, com motivo:
`aceitar-revisao <id> --por "<nome>" --apesar "<motivo>"`, e o motivo vai para a PR.

**QA.** Recebe na PR um **Como testar** escrito a partir dos critérios de aceite. O registro da entrega só nasce
depois do seu OK, uma declaração com quem testou, o ambiente e o resultado, sem print, vídeo ou link.

Quem testou e não tem o repositório dá o OK por escrito (na task ou na PR) e o dev roda o `qa-ok` com o nome dessa
pessoa em `--por`. O Hive registra a declaração; não confere a identidade de quem declarou.

**PO ou PM.** Responde ao discovery na língua do negócio. O `/bia-credit-hive:grill` faz até quatro rodadas de
perguntas sobre a dor, e a `/bia-credit-hive:triagem` pergunta só o que falta no ticket. Depois, valida o resultado
na PR.

No Vault de conhecimento, confirma as notas de regra de negócio, comportamento e decisão. Quando o PO ou PM não tem
Copilot nem clone do Vault, quem roda a confirmação por ele ainda está em definição.

**Gestão.** Acompanha adoção por time, ticket e período com contagens auditáveis, sem conteúdo de conversa. Veja
[Uso e privacidade](#uso-e-privacidade). Sessões e tempo medem uso da ferramenta, não produtividade.

## Como funciona: a colmeia

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/cards-dark.svg">
    <img src="docs/assets/cards-light.svg" width="900" alt="A colmeia: Rainha, os agentes de fase que planejam e coordenam; Operárias, que executam uma fatia por vez com o executor do Hive ou o agente da sua stack; Peixinho, o revisor que não viu a conversa; Humano, que aprova a spec, aceita risco, dá o OK do QA, commita e abre a PR.">
  </picture>
</p>

Cada papel tem só o contexto e as ferramentas de que precisa:

- a **rainha** (os agentes de fase) planeja e coordena;
- as **operárias** executam uma fatia por vez, num contexto limpo;
- o **peixinho** revisa sem ter visto a conversa;
- o **humano** decide o que é de gente: aprovar a spec, aceitar risco, dar o OK do QA, commitar e abrir a PR.

O que não pode falhar está em script e no hook, não só em instrução ao modelo. É o caso do formato dos artefatos, do
escopo de cada fatia, dos vereditos e dos portões.

## Recursos avançados

### Agentes de outros plugins

Se a sua máquina tem agentes de outras iniciativas (Java, Liberty, observabilidade, Angular, React, Swift…), o plano
lista os que encontrar e propõe um executor por fatia pela stack. Só usa com o seu sim; sem confirmação, a fatia fica
com o executor padrão do fluxo.

Os portões (arquivos permitidos, verificação e revisão isolada) continuam do fluxo para qualquer executor.
`node .bchive/bin/bchive.mjs executores` mostra os registrados e os descobertos.

### Preparar um agente seu para executar fatias

Exemplo: um codificador Java. `node .bchive/bin/bchive.mjs executores conferir` diz se cada agente está pronto.

<details>
<summary>O que o agente precisa</summary>

1. Estar onde o harness Copilot enxerga: num plugin, em `~/.copilot/agents/` ou em `.github/agents/` do
   repositório. A pasta de prompts do perfil do VS Code só serve ao harness Local.
2. Poder ser chamado como subagente: `disable-model-invocation: false` (ou sem a chave).
3. `description` dizendo a stack e a camada, por exemplo `"Implementa BFF em Java 21 / Spring Boot com testes JUnit"`:
   é por ela que o plano propõe o agente para a fatia.
4. Ferramentas de leitura, edição e terminal (`tools: ["read", "search", "edit", "execute"]`).
5. Sem `agents`, `handoffs` ou `argument-hint` no frontmatter (o harness Copilot recusa).
6. No corpo, o bloco abaixo, para que as regras dele não passem na frente da fatia:

```markdown
## When called with a slice file
If the message points to a slice file (`.bchive/changes/<id>/tarefas/NN-*.md`), read it and only the
files in its `## Ponteiros`. Change only the paths in `Toca:`. Run the tests of what you changed. Do not
commit, push or create branches, and do not edit anything in `.bchive/`. End with: files changed;
whether the `Demonstra:` behavior happens; what you could not do or verify.
```

Para o time inteiro receber a proposta do mesmo agente, registre-o em `.bchive/executores.json`.

</details>

### Legado: COBOL, mainframe e outros

O fluxo não depende da linguagem. Em COBOL, JCL, PL/I, Natural, RPG, Delphi ou VB, o mapa do projeto não lê os
arquivos, então:

- as fatias dessas stacks vão para o agente que o time já usa para elas (prepare-o como na seção acima);
- a verificação roda os comandos do time (compilação e teste, inclusive remotos) configurados no `verificacao.json`;
- em Java com Maven ou Gradle, o `/bia-credit-hive:configurar` propõe a compilação (com o wrapper do repositório,
  se houver), e os testes ficam com o pipeline do time;
- o `init` avisa quantos arquivos de legado o mapa não cobre. Quando eles são maioria, desliga o "mapa antes de
  busca" naquele repositório.

### Monolito com o front numa subpasta

Com `frontend/package.json` (ou outra subpasta), o `/bia-credit-hive:configurar` propõe lint, tipos e testes que
rodam dentro dessa pasta (`"pasta": "frontend"` no `verificacao.json`). Os arquivos vão relativos a ela, e os achados
voltam com o caminho da raiz. O `--provar` roda cada comando antes de você gravar.

### Personalização que você já tem (AGENTS.md, `.github/`)

O fluxo convive com o que já existe no repositório e na sua máquina: `AGENTS.md`, `.github/instructions/`,
`.github/copilot-instructions.md`, agentes, skills, prompts e hooks seus. Nada disso é exigido, criado ou editado
pelo plugin, e nada disso trava o fluxo:

- arquivo não versionado em `.github/`, `.vscode/` e qualquer `AGENTS.md`/`CLAUDE.md` não versionado nunca conta como
  "alteração não commitada" (`node .bchive/bin/bchive.mjs arvore` mostra o que conta);
- em processo (fases, portões, Git, onde escrever, idioma dos artefatos), o fluxo vence; no jeito de escrever o
  código, valem as suas instruções;
- na revisão de padrões, só bloqueia regra declarada do time: `.bchive/padroes.md` ou os arquivos listados em
  `"instrucoes": { "doTime": [".github/instructions/time-*.instructions.md"] }` no `.bchive/bchive.json`. O resto
  pode ser preferência sua e vira no máximo `[importante]`.

O `/bia-credit-hive:squad-audit` (agente `bchive`) lê a sua personalização: o repositório, `~/.copilot/` e os plugins
instalados. Depois estima o custo fixo em tokens por pedido e aponta verbosidade, ambiguidade e conflitos entre
arquivos. Também mostra o que falta para um resultado melhor e os riscos em hooks, agentes e executores.

O relatório fica em `.bchive/estado/auditoria/<data>/relatorio.md`, com o texto `Antes`/`Depois` de cada sugestão.
Só lê: quem aplica é você.

### Lições de uso: o que o time aprende fica

O que o uso ensina vira uma **lição**, nunca sozinho. Por exemplo: o achado de revisão que se repete, o defeito que o
QA pegou, a causa de um replanejamento ou a correção que você fez no agente.

1. **Proposta.** No `/bia-credit-hive:fechar`, o agente lê os sinais da mudança e propõe até três lições. A qualquer
   momento, `/bia-credit-hive:lembrar <o que lembrar>` propõe uma.
2. **Aprovação humana**, no Git Bash: `node .bchive/bin/bchive.mjs licoes aprovar P-1 --por "<nome>"`. O agente
   não consegue rodar.
3. **Versionada** em `conhecimento/licoes/`, um arquivo por lição, com tipo, escopo (pastas), origem, quem aprovou e
   data de revisão. Entra na PR como o registro de conhecimento.
4. **Lida só onde vale.** O plano e o executor consultam `contexto <pastas da tarefa>` (o perfil do projeto e as
   lições daquelas pastas), com teto de tokens. Na revisão de padrões, a lição do tipo regra é regra do time.
5. **Revisada:** `licoes revisar` e o `/bia-credit-hive:squad-audit` mostram lição vencida ou de pasta que não existe mais.

Preferência pessoal não é lição: fica nas suas instruções ou no Copilot Memory.

### Perfil do projeto

`/bia-credit-hive:contexto perfil` monta um rascunho do perfil do projeto a partir do repositório: stack, camadas e
verificações, pastas e os títulos do `padroes.md`. Só traz nomes e contagens, nunca código.

O rascunho fica em `.bchive/estado/`. Você completa o que faltar e, com o seu "ok", ele vai para
`conhecimento/projeto/perfil.md` e entra na PR como o resto do conhecimento. O plano e o executor leem só as partes
das pastas da tarefa (`contexto <pastas>`).

É Markdown neutro: Copilot, Claude, Kiro e Antigravity leem o mesmo arquivo. Para levá-lo ao Vault, use o fluxo do
Vault com `conhecimento/projeto/` como escopo.

### Vault de conhecimento: do código para o Vault da tribo

O agente `bchive-vault` extrai do código o que é conhecimento, nunca o código: arquitetura lógica e regra de
camadas, padrões de código, regras de negócio, comportamento, versões que o time decidiu manter, glossário e
decisões. As notas seguem o OKF 0.2 e o template do Vault da tribo, e vão para o Vault por pull request.

<details>
<summary>Os quatro passos e a configuração</summary>

1. **Plano em fatias.** `/bia-credit-hive:vault-plan <pasta> squad: <squad>`. O inventário tira configuração,
   pipeline e lock, estima os tokens e agrupa por pasta abaixo do teto de cada fatia. O agente escreve o plano
   (fatias e notas previstas), e você aprova no Git Bash: `node .bchive/bin/okf.mjs aprovar-plano <id> --por <login>`.
2. **Extração.** `/bia-credit-hive:vault-extract <id>`. Cada fatia vai para um subagente novo, que lê só o pacote
   dela. Ele escreve as notas com uma fonte por afirmação (`caminho#linhas`) e a seção "Perguntas em aberto". O
   coordenador junta pelos resumos, sem ler o código, e um revisor isolado confere cada nota contra as linhas citadas.
3. **Publicação.** `/bia-credit-hive:vault-publish <id> vault: <clone do Vault>`. Aplica as notas, os índices e o log
   numa cópia e roda as regras do CI do Vault (o mesmo código do catálogo) e as do Hive, que são mais duras. Só então
   grava no seu clone. Você abre a PR (`feat:`), e um colega da unidade aprova.
4. **Confirmação.** Quem conferiu a nota na fonte roda `node .bchive/bin/okf.mjs confirmar <nota> --por <login>`:
   grava `verified`, e a nota passa a `stable`. O agente não consegue rodar.

   Quem confirma depende do tipo: o PM para regra de negócio, comportamento e decisão; o tech lead para arquitetura,
   padrão de código e baseline de dependências.

A configuração fica em `.bchive/bchive.json`, na chave `"vault"`:

- `clone`: a pasta do seu clone do Vault;
- `squad`: o nome da pasta da squad em `vault/squads/`, o mesmo do CODEOWNERS;
- `tetoTokensFatia`: 30.000 por padrão;
- `staleMeses` (6) e `staleMesesDependencias` (3): quando a nota precisa ser revista.

Nunca entra no Vault: bloco ou trecho de código (só diagrama Mermaid), credencial, hostname, IP, cluster, bucket,
endpoint, dado de cliente ou pessoal, nome de pessoa. O Vault vira interno ao banco com todo o histórico.

Para conferir um clone do Vault a qualquer momento: `node .bchive/bin/okf.mjs checar-vault <clone>`.

</details>

### Modelo por fase (opcional)

Por padrão, cada agente usa o modelo escolhido no chat. O time pode indicar um modelo por fase em
`.bchive/bchive.json`, por exemplo `"modelos": { "plano": "<modelo>", "revisao": "<modelo>" }`. As fases são
`discovery`, `plano`, `revisao`, `implementacao`, `arquivo` e `vault`.

O bloco **Próximo passo** passa a dizer qual modelo escolher no seletor do chat; o agente nunca troca de modelo
sozinho. Use só modelos que a política do banco libera.

### Utilitários (qualquer agente com terminal)

| Comando | Para quê |
| --- | --- |
| `/bia-credit-hive:start <pedido>` | diz o próximo passo e para |
| `/bia-credit-hive:tour` | passeio guiado numa mudança de exemplo, fora do seu repositório |
| `/bia-credit-hive:doctor` | diagnóstico só de leitura da instalação e do chat |
| `/bia-credit-hive:mapa <termos>` | onde fica, quem chama, o que quebra |
| `/bia-credit-hive:configurar` | ajusta `verificacao.json` e `padroes.md` ao repositório |
| `/bia-credit-hive:contexto [perfil \| <pastas>]` | perfil do projeto em `conhecimento/projeto/` e o que ele diz das pastas |
| `/bia-credit-hive:uso` | relatório de uso e adoção |
| `/bia-credit-hive:ticket` | mostra ou fixa o ticket do Jira da sessão |
| `/bia-credit-hive:canario` | repete a prova de isolamento do revisor |
| `/bia-credit-hive:lembrar <a lição>` | propõe uma lição de uso para o time aprovar |
| `/bia-credit-hive:adotar` | copia specs e decisões do `.sdd/` do HenriSpec, uma vez |
| `/bia-credit-hive:squad-audit` (agente `bchive`) | qualidade e custo da sua personalização do Copilot |

## Uso e privacidade

Os hooks do plugin rodam em todo chat do harness Copilot, com ou sem o fluxo no repositório. Gravam em
`~/.bchive/uso/`, fora de qualquer repositório:

- sessão, turnos do agente principal e de subagentes, tempo total e ativo;
- nome de comando, skill, agente, subagente e ferramenta, e se é do plugin, de outro plugin, do dev ou chat solto;
  cada ferramenta e skill leva o agente ativo da sessão;
- repositório, branch e ticket (da mudança aberta; sem ela, do nome da branch), inclusive `main`. Sessão fora de
  qualquer repositório Git conta como "fora de projeto";
- a versão do plugin em cada sessão (só o número), que o `doctor` usa para saber se a janela precisa recarregar;
- versões da spec revisadas por mudança (replanejamentos);
- tokens por sessão, só quando a telemetria estiver ligada e a chamada se ligar à sessão. O que não se liga aparece
  como "não atribuído", nunca como tokens de uma sessão ou ticket.

**Nunca grava** prompt, resposta, código, argumento de ferramenta nem comando de terminal. Nenhum valor em dinheiro,
crédito ou preço de modelo.

**Tokens.** No GitHub Copilot app, vêm da telemetria da própria máquina. Aponte a variável de usuário
`COPILOT_OTEL_FILE_EXPORTER_PATH` para um arquivo e, depois de usar, rode `node .bchive/bin/uso.mjs importar`.

Se o `settings.json` do VS Code também tiver `github.copilot.chat.otel.outfile`, os dois têm que apontar para o mesmo
arquivo. No VS Code com o harness Copilot, as sessões do fluxo só aparecem se a TI ligar a telemetria do harness por
configuração gerenciada.

**Integridade e exportação.** Os dias fechados são selados numa cadeia de hash, e
`node .bchive/bin/uso.mjs verificar-selos` acusa evento alterado. `node .bchive/bin/uso.mjs exportar --de AAAA-MM-DD --ate AAAA-MM-DD`
gera o JSON agregado do período; o envio para uma visão central ainda está em definição.

Para tirar um repositório do relatório: `"uso": { "coletar": false }` em `.bchive/bchive.json`.

## Atualizar e remover

- **Atualizou o plugin:** rode `/bia-credit-hive:init` em cada repositório. O chat avisa quando o núcleo copiado
  está atrás da versão instalada, e os arquivos do time não são tocados.
- **Remover de um repositório:** apague `.bchive/` e o bloco `# >>> bchive` do `.git/info/exclude`. Apague também o
  mesmo bloco em `.git/hooks/post-checkout`, `post-merge` e `post-commit`. O que já foi commitado em `conhecimento/`
  fica.
- **Desinstalar da máquina:** remova o plugin na lista de plugins do Copilot (VS Code ou Copilot app). O relatório de
  uso local fica em `~/.bchive/uso/`; apague a pasta se não quiser guardá-lo.

## Estrutura do plugin

| Pasta | Conteúdo |
| --- | --- |
| `com.github.copilot/agents/` | os 12 agentes (`bchive-gf`, `bchive-implementador`, `bchive-vault-extrator` e `bchive-vault-revisor` só como subagentes) |
| `com.github.copilot/hooks/hooks.json` | 6 eventos, todos para `scripts/core/hook.mjs` |
| `skills/` | os 24 comandos; `init` traz o script de preparação, os moldes do time e as referências do fluxo |
| `scripts/core/` | o núcleo determinístico, copiado para `.bchive/bin/` pelo `init`. `vendor/okf-catalogo/` traz as regras do CI do Vault, sem alteração, e `eval-revisor.mjs` mede a revisão de código contra bugs plantados (para quem mantém os agentes) |
| `testes/smoke.mjs` | teste de fumaça: `node testes/smoke.mjs` (sem rede, numa pasta temporária) |
| `docs/assets/` | as imagens deste README (SVG local, sem serviço externo) |

As instruções para os agentes estão em inglês; artefatos, respostas e este README, em português.

## Feedback

Se o plugin não funcionar ou faltar algo nele, conte ao [Reusable AI Creator](https://github.com/Bradesco-Automation/reusable-ai/tree/main/tech/reusable-ai)
em uma conversa: ele leva o seu feedback aos responsáveis pelo plugin.

## Como contribuir

Está criando ou alterando este plugin? Veja o [CONTRIBUTING.md](CONTRIBUTING.md).

Mudou um agente ou uma referência da revisão? Meça antes de abrir a PR, com a mesma mudança de exemplo e os mesmos
bugs plantados por eixo (spec, padroes, plantao):

```sh
node .bchive/bin/eval-revisor.mjs montar ../eval-revisor     # monta o exemplo; o gabarito fica fora dele
# aprove a spec no terminal, rode a revisão de código no chat (o montar mostra os comandos) e então:
node .bchive/bin/eval-revisor.mjs pontuar ../eval-revisor    # achados por eixo e falsos positivos
```

Cada pontuação vai para `../eval-revisor.resultados.jsonl`, com a versão do plugin: compare com a rodada anterior.

[install-app]: https://github.com/copilot/app/launch?open=ghapp%3A%2F%2Fplugins%2Finstall%3Fsource%3Dbia-credit-hive%2540bradesco-marketplace
[install-vscode]: https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall%3Fsource%3DBradesco-Automation%252Fbradesco-marketplace%2526plugin%253Dbia-credit-hive
