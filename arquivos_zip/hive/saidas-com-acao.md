# Entrega saidas-com-acao · toda saída do init e do doctor traz a ação completa

PR nova, a partir da main atualizada (já com a PR #19).

Zip: `saidas-com-acao.zip` (10 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/saidas-com-acao.zip
git switch main && git pull --ff-only
git switch -c feat/outputs-with-full-action
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `97/97 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira. Os casos novos estão
no passo que começa com `saídas (U2):` e no primeiro passo `workspace:`.

```bash
git status --short
```

Esperado: exatamente estes 10 arquivos com `M`:

```
 M README.md
 M com.github.copilot/agents/bchive.agent.md
 M scripts/core/bchive.mjs
 M scripts/core/lib/comum.mjs
 M skills/bch-doctor/SKILL.md
 M skills/bch-init/SKILL.md
 M skills/bch-init/assets/referencias/contrato.md
 M skills/bch-init/scripts/init.mjs
 M skills/bch-start/SKILL.md
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add README.md com.github.copilot/agents/bchive.agent.md scripts/core/bchive.mjs scripts/core/lib/comum.mjs skills/bch-doctor/SKILL.md skills/bch-init/SKILL.md skills/bch-init/assets/referencias/contrato.md skills/bch-init/scripts/init.mjs skills/bch-start/SKILL.md testes/smoke.mjs
git commit -F - <<'EOF'
feat: init and doctor outputs carry the whole action for every item that is not ok

Todo item fora de ok do init e do doctor leva quem faz, onde e o comando,
a mensagem de chat ou o passo inteiro, no texto e no --json. As duas saídas
fecham com o bloco "Como resolver", por ordem GRAVE, PENDENTE, aviso, e o
bloco de erro nomeia os itens GRAVE em vez de "corrija os itens GRAVE".

Na pasta com vários repositórios, o init e o doctor imprimem uma linha por
repositório e um "Como resolver" só: o que é igual em vários aparece uma vez
e o que é da máquina diz "uma vez nesta máquina". O detalhe fica no
estado/init.json de cada repositório.

O Próximo passo ganha a linha "onde:" com a pasta a abrir quando o
repositório está numa pasta preparada pelo init.

Agente bchive, contrato e skills bch-init, bch-doctor e bch-start: colar o
bloco sem editar e parar, nunca redigir prompt e nunca mandar trocar de
agente no mesmo chat.
EOF
git push -u origin feat/outputs-with-full-action
```

## 4. PR

**Título:**

```
feat: init and doctor outputs carry the whole action for every item that is not ok
```

**Descrição:**

```
## O que muda

No teste real numa pasta com seis repositórios, as saídas diziam o que estava errado e não o que colar e onde
("corrija os itens GRAVE", "rode o doctor dentro de cada um", "grave em bchive.json"). O agente `bchive` improvisou
prompts e mandou trocar de chat, e o init dos seis gerou 24 KB de saída, que foi para arquivo temporário.

- Todo item fora de `ok` do `init` e do `doctor` traz a ação: quem faz, onde e o comando de terminal, a mensagem
  de chat (nas duas formas) ou o passo inteiro. Vale no texto e no `--json` (campo `acao`).
- As duas saídas fecham com o bloco "Como resolver", por ordem GRAVE, PENDENTE, aviso.
- O bloco de erro deixa a frase genérica e nomeia os itens:
  `o que fazer: bloco "Como resolver" acima, itens GRAVE (plugin, hooks)`.
- Editar o `bchive.json` é do dev: o item traz o texto a gravar e diz que o agente não edita esse arquivo.
- Pasta com vários repositórios: o init e o doctor imprimem uma linha por repositório e um "Como resolver" só.
  O que é igual em vários aparece uma vez (`em bff, front (um por vez)`), e o que é da máquina diz
  `uma vez nesta máquina`. Seção própria só para o repositório que tem algo a mostrar (erro ou `ATENÇÃO`).
  O detalhe fica no `.bchive/estado/init.json` de cada repositório.
- O doctor da pasta dá o comando inteiro do detalhe (`cd <repositório> && node .bchive/bin/bchive.mjs doctor`)
  e leva `foraDeOk` no `--json`.
- O "Próximo passo" ganha a linha `onde:` com a pasta a abrir quando o repositório está numa pasta preparada
  pelo init. Fora dela o bloco não muda.
- Agente `bchive`, contrato (seção 8) e skills `bch-init`, `bch-doctor` e `bch-start`: colar o bloco sem editar e
  parar; nunca redigir prompt, nunca preencher `<...>` por conta própria e nunca mandar trocar de agente no mesmo
  chat (outro agente é sempre chat novo).
- README: o bloco "Como resolver" e a saída da pasta.

## Como foi testado

- Smoke 97/97 no Git Bash. Passo novo `saídas (U2):` todo item fora de `ok` do init, do doctor e do doctor da
  pasta tem a ação completa; o bloco segue a ordem dos níveis; com GRAVE, o erro nomeia os itens; o "Próximo
  passo" diz a pasta só em repositório de pasta preparada; os textos do agente, do contrato e das skills trazem
  a regra. No passo `workspace:` a saída do init na pasta fica abaixo de um teto e o item de máquina aparece uma
  vez. Os casos falham no código anterior.

## Depois do merge

Atualize o plugin, recarregue a janela e rode `/bia-credit-hive:bch-init` de novo no repositório (ou na pasta da
squad). Nada a apagar.
```

## 5. Depois do merge e da versão publicada (na pasta da squad)

Atualize o plugin, rode *Developer: Reload Window* e, num chat novo com o agente **bchive**, na pasta Cockpit
Agências:

```
/bia-credit-hive:bch-init
```

Responda `todos` para os seis repositórios. Esperado:

- a saída cabe no chat, sem ir para arquivo temporário;
- uma linha por repositório e um bloco "Como resolver" só, com os itens iguais ditos uma vez;
- o agente cola o bloco e para: não escreve prompt próprio e não manda trocar de agente no mesmo chat.

Se o agente improvisar instrução ou a saída ainda for para arquivo, me traga a saída inteira e a resposta dele.

Depois do merge, me diga o commit para eu mover a tag `banco/main` e atualizar a passagem.
