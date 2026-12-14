# Entrega seguranca-a3 · hooks só valem na pasta que o init desta máquina registrou

Terceira correção de segurança (versão seguinte à da A1 e A2). Base: main do banco com as PRs #13 e #14.

Zip: `seguranca-a3.zip` (9 arquivos, nada a remover). Os comandos abaixo supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/seguranca-a3.zip
git switch main && git pull --ff-only
git switch -c fix/pasta-registrada-pelo-init
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do PR)

```bash
node testes/smoke.mjs
```

Esperado: `93/93 passos ok`. Qualquer falha: pare, não abra a PR e me traga a saída inteira.

Teste extra no Windows, num repositório que já tinha o Hive preparado pela versão anterior:

1. Abra um chat novo: o início da sessão deve pedir o `/bch-init` uma vez (pasta sem registro).
2. Rode o `/bch-init`: a saída traz a linha `registro     pasta registrada nesta máquina` e existe um arquivo
   em `~/.bchive/confianca/`.
3. Chat novo: o aviso some e o fluxo volta (mapa recomendado, guardas ativas).

```bash
git status --short
```

Esperado: exatamente estes 9 arquivos com `M`:

```
 M README.md
 M scripts/core/bchive.mjs
 M scripts/core/configurar.mjs
 M scripts/core/hook.mjs
 M scripts/core/lib/comum.mjs
 M scripts/core/verificar.mjs
 M skills/bch-init/SKILL.md
 M skills/bch-init/scripts/init.mjs
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add README.md scripts/core/bchive.mjs scripts/core/configurar.mjs scripts/core/hook.mjs scripts/core/lib/comum.mjs scripts/core/verificar.mjs skills/bch-init/SKILL.md skills/bch-init/scripts/init.mjs testes/smoke.mjs
git commit -F - <<'EOF'
fix: hooks só valem na pasta que o init desta máquina registrou

O init registra a pasta na máquina do dev (versão e hash dos arquivos de
bin/ e do verificacao.json). Sem registro os hooks ignoram a pasta do
repositório e o início da sessão pede o init. Arquivo de bin/ alterado
depois do init deixa de ser recomendado. O hook não grava em estado/ por
link. Comando de verificação com programa que o plugin não propõe espera
o aceite do dev (init --aceitar-verificacao). Passo novo no smoke.
EOF
git push -u origin fix/pasta-registrada-pelo-init
```

## 4. PR

**Título:** `fix: hooks só valem na pasta que o init desta máquina registrou`

**Descrição:**

```markdown
## O que muda

- O `/bch-init` registra a pasta na máquina do dev, em `~/.bchive/confianca/`: versão do plugin e hash de cada
  arquivo copiado para `.bchive/bin/` e do `verificacao.json`.
- Sem esse registro os hooks ignoram a `.bchive/` do repositório: não leem a configuração dela, não aplicam
  guarda e não recomendam script. O início da sessão diz, em uma linha, para rodar o `/bch-init`.
- Arquivo de `.bchive/bin/` diferente do que o init copiou: o hook deixa de recomendar o mapa e pede o init.
- O hook não grava em `.bchive/estado/` quando a pasta ou o arquivo é link para outro lugar.
- Comando do `verificacao.json` com programa que o plugin não propõe (fora de `npx`, `node`, `tsc`, `eslint`,
  `jest`, `ng`, Maven e Gradle) ou que encadeia outro comando: o init mostra o comando e a verificação só roda
  depois que o dev confere e o init roda com `--aceitar-verificacao`. A skill `bch-init` pergunta antes.
- O `doctor` diz quando a pasta não está registrada.

## Como testar

- `node testes/smoke.mjs`: 93/93 no Git Bash do Windows. Passo novo: "só vale a pasta que o init desta máquina
  registrou".
- Num repositório preparado pela versão anterior: chat novo pede o init; depois do init, o fluxo volta.

## Impacto

- **Todo repositório roda o `/bch-init` uma vez depois de atualizar** (não há migração automática). Até lá o
  fluxo fica desligado nele e o chat avisa.
- Quem move a pasta do repositório de lugar roda o init de novo.
- `verificacao.json` gerado pelo `bch-configurar` não muda de comportamento.
```

Depois:
- Avise o Lucas na PR.
- No aviso da release: todo repositório roda o `/bch-init` uma vez.
- Me diga o commit do merge para eu mover a tag `banco/main` e atualizar a passagem.
