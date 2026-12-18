# Entrega triagem-pelo-material · a triagem pergunta a partir do que você entregou

Ajuste da H2 depois do primeiro uso real (18/12). **PR nova**, a partir da main atualizada (com a H2 e a revisão dela).

Zip: `triagem-pelo-material.zip` (2 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`; se
estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/triagem-pelo-material.zip
git switch main && git pull --ff-only
git switch -c fix/triage-from-the-material
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `103/103 passos ok` (o número não muda: os casos novos estão dentro do passo `H2: discovery pergunta em
rodada ...`). Qualquer falha: pare, não faça push e me traga a saída inteira.

```bash
git status --short
```

Esperado: exatamente estes 2 arquivos com `M`:

```
 M skills/bch-triagem/SKILL.md
 M testes/smoke.mjs
```

## 3. Commit, push e PR

```bash
git add skills/bch-triagem/SKILL.md testes/smoke.mjs
git commit -F - <<'EOF'
fix: triage asks from the delivered material, cites the Vault note in the question and uses the map names

Primeiro uso real da H2: numa troca de layout a triagem perguntou quem
percebe a falha, repetiu limites que o dev já tinha escrito e devolveu o
Vault como "quais notas devem reger?".

O material passa a ser a primeira mensagem inteira: o que o dev escreveu
não é perguntado de novo e vence o ticket. O mapa da triagem começa pelo
tipo de demanda; em mudança do que já funciona, Problema é o que existe
hoje e por que muda.

Nota do Vault vira pergunta que cita a nota e diz o que ela diz. Nota
listada só pelo título é lida antes da rodada, e rascunho é premissa como
qualquer outra. Os nomes do mapa do código entram nas perguntas e nas
dicas, inclusive o caminho provável do contrato de API.

Restrições vira uma pergunta que lista os limites já ditos. Com Problema e
O que se espera cobertos, os insumos vão na primeira rodada. Com o
especialista já citado, o pedido pronto sai junto com o mapa.
EOF
git push -u origin fix/triage-from-the-material
```

Título da PR:

```
fix: triage asks from the delivered material, cites the Vault note in the question and uses the map names
```

Descrição da PR:

```markdown
## O que muda

Só o texto da skill `bch-triagem` (e o smoke). Nenhum script, nenhum hook, nenhuma referência copiada pelo init:
quem já rodou o init não precisa rodar de novo.

- O material é a primeira mensagem inteira: o ticket e o que o dev escreveu em volta. O que ele escreveu não é
  perguntado de novo e vence o ticket.
- O mapa da triagem começa pelo tipo de demanda (defeito, comportamento novo, mudança do que já funciona). Em
  mudança do que já funciona, `Problema` é o que existe hoje e por que muda; a triagem não pergunta quem percebe
  uma falha.
- Nota do Vault vira pergunta que cita a nota e diz o que ela diz. A triagem não pergunta "quais notas valem?".
  Nota listada só pelo título é lida antes da rodada. Rascunho é premissa como qualquer outra.
- Os nomes do mapa do código entram nas perguntas e nas dicas, inclusive o caminho provável do contrato de API.
- `Restrições` vira uma pergunta que lista os limites já ditos. Com `Problema` e `O que se espera` cobertos, os
  insumos vão na primeira rodada. Com o especialista já citado na primeira mensagem, o pedido pronto sai junto
  com o mapa, para a análise correr enquanto a entrevista segue.

## Por quê

Primeiro uso real da H2, num ticket de troca de layout com Vault e especialista de design: perguntas genéricas,
limites perguntados de novo e o Vault devolvido como pergunta aberta.

## Como foi verificado

- Smoke 103/103 no Mac e no Git Bash do Windows (casos dentro do passo `H2: discovery pergunta em rodada`).
- Falta: repetir a triagem do mesmo ticket com a versão nova.

## Não entra

- O mesmo ajuste no grill e na técnica de entrevista.
- Especialista chamado como subagente no discovery (H4, depende do canário de subagente).

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

## 4. Usar hoje, sem esperar o merge (opcional)

A skill é lida da pasta do plugin instalado. Para testar já, copie só o `SKILL.md` do zip por cima do instalado e
recarregue o cliente (VS Code: Developer: Reload Window; Copilot app: feche e abra de novo). A próxima atualização
do plugin escreve por cima, o que é o esperado.

```bash
ls ~/.copilot/installed-plugins/bradesco-marketplace-unstable/
```

Confira o nome da pasta do Hive na saída. Suponho `bia-credit-hive`: o pacote do discovery mostra o Vault em
`installed-plugins/bradesco-marketplace-unstable/`, mas o nome da pasta do Hive eu não vi. Depois:

```bash
unzip -o -j ~/Downloads/triagem-pelo-material.zip skills/bch-triagem/SKILL.md -d ~/.copilot/installed-plugins/bradesco-marketplace-unstable/bia-credit-hive/skills/bch-triagem/
```

## 5. Teste em uso real

Chat novo, agente `bchive-discovery`, o mesmo ticket e a mesma primeira mensagem. Esperado:

- o mapa começa pelo tipo de demanda (mudança de layout de uma tela que já existe);
- nenhuma pergunta sobre quem percebe a falha, nem sobre limite que você já escreveu;
- perguntas do Vault no formato "a nota X diz Y; vale para este ticket?", com o caminho da nota;
- o pedido para o design-to-code logo na primeira resposta, com o seu texto de inspeção na frente;
- a pergunta do contrato de API com um caminho do projeto na dica (por exemplo a pasta dos DTOs);
- insumos na mesma rodada.

Depois do merge, me diga o commit da main do banco para eu mover a tag `banco/main` e atualizar a passagem.
