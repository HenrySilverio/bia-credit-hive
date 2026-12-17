# Entrega h1-padroes-e-vault · análise de especialista em formato fixo e Vault do discovery às duas revisões

PR nova, a partir da main atualizada. É a primeira de duas de hoje: a `h2-liberar-e-sem-ticket` vem depois e
já contém esta (ver o `.md` dela).

Zip: `h1-padroes-e-vault.zip` (11 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/h1-padroes-e-vault.zip
git switch main && git pull --ff-only
git switch -c feat/specialist-analysis-and-vault-notes
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `100/100 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira. Os casos novos
estão no passo que começa com `H1:`; os passos `discovery com o Vault`, `discovery sem Vault` e `PR #11` mudaram
de verificação. Para repetir só o passo novo (saída PARCIAL, não vale como portão):

```bash
node testes/smoke.mjs --so "H1:"
```

```bash
git status --short
```

Esperado: exatamente estes 11 arquivos com `M`:

```
 M README.md
 M com.github.copilot/agents/bchive-discovery.agent.md
 M com.github.copilot/agents/bchive-plan.agent.md
 M scripts/core/bchive.mjs
 M scripts/core/lib/validar.mjs
 M scripts/core/lib/vault-contexto.mjs
 M skills/bch-grill/SKILL.md
 M skills/bch-init/assets/referencias/contrato.md
 M skills/bch-init/assets/referencias/molde-briefing.md
 M skills/bch-triagem/SKILL.md
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add README.md com.github.copilot/agents/bchive-discovery.agent.md com.github.copilot/agents/bchive-plan.agent.md scripts/core/bchive.mjs scripts/core/lib/validar.mjs scripts/core/lib/vault-contexto.mjs skills/bch-grill/SKILL.md skills/bch-init/assets/referencias/contrato.md skills/bch-init/assets/referencias/molde-briefing.md skills/bch-triagem/SKILL.md testes/smoke.mjs
git commit -F - <<'EOF'
feat: specialist analysis in a fixed format and Vault notes from discovery to both reviews

Análise de especialista: qualquer agente ou plugin do time entrega a análise
num arquivo da pasta do briefing, no formato fixo do Hive (o que foi
analisado, o padrão ou componente do time que casa, lacunas). O arquivo e
quem analisou ficam declarados nos Insumos. O Hive não fixa ferramenta,
stack nem nome de arquivo.

Vault: o discovery registra nos Insumos as notas do Vault que usou, com o
caminho e a versão do Vault. O briefing copia essas notas do plugin
instalado para a pasta do briefing, o plano lê e os pacotes das duas
revisões levam a análise e as notas.

Squad sem Vault é caso normal: a linha fica "não se aplica", com
"sem Vault", e as fases seguem. A pergunta sobre o Vault aparece numa
conversa só. Vault que existe e não pôde ser lido (caminho inválido, vários
instalados, falha de leitura) para o discovery com o motivo, nunca passa
como aprovação.

O smoke ganhou --so <trecho do nome do passo> para iterar numa área; a
saída é PARCIAL e não vale como portão.
EOF
git push -u origin feat/specialist-analysis-and-vault-notes
```

## 4. PR

**Título:**

```
feat: specialist analysis in a fixed format and Vault notes from discovery to both reviews
```

**Descrição:**

```
## O que muda

Dois pedidos da triagem de 17/12 (frente H1): o Hive receber a análise de qualquer especialista do time sem
depender de uma ferramenta, e o Vault valer do discovery até as duas revisões.

**Análise de especialista**

- Linha opcional `Análise de especialista` na tabela de Insumos do briefing, uma por especialista: o arquivo da
  pasta do briefing em `Onde` e quem analisou na `Observação`.
- Formato fixo do arquivo, três seções: `## O que foi analisado`, `## Padrão ou componente do time`,
  `## Lacunas`. O `bchive briefing` recusa a linha `ok` sem arquivo, sem quem analisou ou com seção vazia.
- O grill e a triagem pedem a análise nesse formato (o molde do briefing traz o texto pronto do pedido), o
  plano lê as lacunas e os pacotes das duas revisões (spec e código, eixos spec e padrões) levam o arquivo.
- Nenhum nome de arquivo, ferramenta ou stack é fixo.

**Vault**

- O pacote de contexto do discovery diz o Vault e a versão (`Fonte: Vault da tribo <nome> <versão>`), lidos do
  plugin instalado, sem clone.
- Linha opcional `Vault` nos Insumos: as notas usadas (`vault/...md`) e a versão. O `bchive briefing` copia
  essas notas do Vault para a pasta do briefing, onde o plano e o revisor isolado conseguem ler; se o Vault
  mudou de versão desde o discovery, avisa.
- Os pacotes das duas revisões levam as notas, como conhecimento do time em vigor.
- Squad sem Vault é caso normal: `não se aplica`, com `sem Vault`, e as fases seguem. A pergunta "a tribo tem
  Vault?" aparece numa conversa só; a marca fica em `.bchive/estado/`, e o `bchive.json` não é editado.
- Vault que existe e não pôde ser lido (caminho inválido, mais de um instalado, falha de leitura): o discovery
  para com `## ERRO` e o motivo. Com as notas já copiadas na pasta do briefing, o briefing só avisa; sem elas,
  o plano não segue.
- A cópia das notas confere o destino antes de gravar e não escreve através de link.

**Smoke**

- `node testes/smoke.mjs --so "<trecho do nome do passo>"` roda só os passos que casam. A saída é PARCIAL, sai
  com código 1 e não vale como portão.

## Como foi testado

- Smoke 100/100 no Git Bash. Passo novo `H1:` cobre a análise no formato fixo, as notas do Vault do briefing ao
  pacote do revisor, o caso sem Vault, a pergunta numa conversa só e o Vault que existe e não foi lido. Os casos
  falham no código anterior.

## Depois do merge

Atualize o plugin, recarregue a janela e rode `/bia-credit-hive:bch-init` de novo no repositório (as
referências copiadas mudaram). Briefing antigo continua válido: as duas linhas novas são opcionais.
```

## 5. Só você consegue testar (Copilot app e VS Code)

1. **Vault instalado como plugin, no Copilot app.** Num repositório preparado, agente `bchive-discovery`,
   `/bch-grill <uma necessidade>`. Esperado: o agente cita notas do Vault, e o briefing salvo tem a linha
   `Vault | ok` com os caminhos `vault/...md` e `<nome> <versão>` na Observação. Depois
   `node .bchive/bin/bchive.mjs briefing <caminho do briefing.md>`: as notas aparecem em
   `<pasta do briefing>/vault/`.
2. **O mesmo no VS Code.** A pasta de instalação de plugin do VS Code não é documentada: se o doctor disser
   `sem Vault` com o plugin instalado, grave `vault.caminho` no `.bchive/bchive.json` e me diga qual é a pasta.
3. **Squad sem Vault.** Repositório sem Vault instalado: a pergunta "a tribo tem Vault?" aparece na primeira
   conversa de discovery e não volta na segunda. O briefing sai com `Vault | não se aplica | | sem Vault`.
4. **Análise de especialista com o design-to-code.** Peça a análise com o texto pronto do molde
   (`.bchive/referencias/molde-briefing.md`, seção "Análise de especialista"), salve na pasta do briefing e rode
   o `bchive briefing`. Esperado: sem erro quando as três seções têm conteúdo.
5. **Revisor.** Depois do plano, abra `revisao-spec/pacote-*.md` da mudança: a análise e as notas do Vault
   estão na lista de leitura, e o veredito do revisor mostra que ele leu.

Me traga a saída inteira do que não bater.

Depois do merge, me diga o commit para eu mover a tag `banco/main` e atualizar a passagem.
