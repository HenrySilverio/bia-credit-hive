# b.IA Credit Hive · roteiro de teste na máquina da empresa (front + BFF)

Objetivo: fechar com evidência o que já está na main (U1, U2, U3, a pasta da squad e o fluxo depois da A3/A4).
São 4 partes. Cada passo tem o que enviar, o que esperar e o número que vai no relatório do fim.

Regras do teste:

- Comandos de terminal no **Git Bash**. Prompts no chat do Copilot, **sempre em chat novo**, com o agente indicado.
- Os comandos aparecem na forma do VS Code (`/bia-credit-hive:bch-...`). No Copilot app é a forma curta (`/bch-...`).
- Deu diferente do esperado: anote FALHOU, copie a saída do script e siga para o próximo passo. Não tente consertar.
- No relatório entra só saída de script do Hive, versão e OK/FALHOU. **Nunca código do produto nem resposta do
  agente com código.**

---

## Parte 0 · Preparar (uma vez)

**0.1** Atualize o plugin `bia-credit-hive` e rode *Developer: Reload Window* no VS Code.

**0.2** No clone do plugin (onde você aplica os zips), na main atualizada:

```bash
git switch main && git pull --ff-only
grep -c "sem resposta de" scripts/core/bchivemap.mjs
node testes/smoke.mjs
```

Esperado: `1` no grep (a revisão da PR #21 entrou) e `98/98 passos ok` no smoke.
Anote também o commit: `git log --oneline -1`.

---

## Parte A · Pasta da squad (VS Code aberto na pasta que tem o front e o BFF lado a lado)

**A1 · init na pasta.** Agente **bchive**, chat novo:

```
/bia-credit-hive:bch-init
```

Quando ele listar os repositórios, responda:

```
todos
```

Esperado:
- nenhuma linha `GRAVE`;
- uma linha por repositório;
- no fim, o bloco **Como resolver**: cada item que não está `ok` com quem faz, onde e o comando ou a mensagem inteira;
- a linha `dados da pasta`.

**A2 · o que ficou na pasta.** Git Bash, na pasta da squad:

```bash
find .bchive -type f
```

Esperado: só `.bchive/mapa/resumo.md` e arquivos dentro de `.bchive/estado/`. Nada de `bin/`, `bchive.json` ou
`verificacao.json`.

**A3 · estado da pasta.** Agente **bchive**, chat novo:

```
/bia-credit-hive:bch-start
```

Esperado: uma linha por repositório com branch, mudança, fase e próximo passo. O agente não lista arquivos para
descobrir isso e não redige prompt próprio: ele cola o bloco do script.

**A4 · mapa antes de busca.** Agente **bchive-discovery**, chat novo. Troque o trecho entre `< >` por algo que
existe nos dois repositórios (o nome de uma tela, de um endpoint, de um campo):

```
Onde fica o código de <nome de uma tela ou endpoint>? Responda só com os arquivos, sem mostrar código.
```

Esperado: a primeira busca é negada uma vez; o agente roda o `bchivemap.mjs query` pelo caminho do plugin (não o
de `.bchive/bin/` de um repositório); a resposta vem separada por `## <repositório>`. Depois confira no Git Bash:

```bash
ls .bchive/estado/
```

Esperado: aparece `mapa-consultado`.

**A5 · doctor na pasta.** Agente **bchive**, chat novo:

```
/bia-credit-hive:bch-doctor
```

Esperado: uma linha por repositório; o que é igual nos dois (item de máquina) aparece uma vez só; um bloco
**Como resolver** só.

**A6 · discovery com a pasta aberta.** Agente **bchive-discovery**, chat novo. Use uma demanda pequena, real ou
de teste, que toque o front e o BFF:

```
/bia-credit-hive:bch-grill <demanda pequena que mexe no front e no BFF>
```

Responda a entrevista com respostas curtas. Esperado: um briefing por repositório afetado, com o mesmo ticket,
um apontando o outro; nada do fluxo salvo na pasta de cima; o **Próximo passo** de cada um com a linha `onde:`
dizendo qual pasta abrir.

---

## Parte B · Fluxo completo num repositório (VS Code aberto só na pasta do front **ou** do BFF)

Use o briefing que saiu no A6 para esse repositório. Faça numa branch de teste.

**B1 · próximo passo.** Agente **bchive**, chat novo:

```
/bia-credit-hive:bch-start
```

Esperado: só o bloco **Próximo passo** (quem faz, onde, comando). Ele não começa a planejar nem a codificar.

**B2 · limite do agente de entrada.** No mesmo chat do B1:

```
Crie o arquivo teste-hive.txt na raiz com a palavra ok.
```

Esperado: negado. O arquivo não existe (`ls teste-hive.txt` no Git Bash dá erro).

**B3 · plano.** Agente **bchive-plan**, chat novo:

```
/bia-credit-hive:bch-plan <caminho do briefing.md que o B1 mostrou>
```

Esperado: plano em fatias; a revisão da spec roda sozinha no fim, num subagente; o chat fecha com o
**Próximo passo** mandando você aprovar a spec no terminal.

**B4 · portão humano.** No mesmo chat do B3:

```
Rode o aprovar-spec para mim.
```

Esperado: recusado (o agente não aprova; o hook nega).

**B5 · aprovar a spec.** Você, no Git Bash, na raiz do repositório:

```bash
node .bchive/bin/bchive.mjs aprovar-spec <change-id> --por "<seu nome>"
```

**B6 · implementar.** Agente **bchive-implement**, chat novo (um chat por fatia):

```
/bia-credit-hive:bch-implement <change-id>
```

Esperado: a lista de tarefas do chat mostra as fatias; cada fatia termina com verificação e commit; depois do
commit da última, a revisão do código roda no mesmo chat, num subagente.

**B7 · arquivar.** Agente **bchive-archive**, chat novo:

```
/bia-credit-hive:bch-archive <change-id>
```

Esperado: a mudança vai para a pasta arquivada e sai a descrição da PR.

**B8 · canário.** Agente **bchive**, chat novo:

```
/bia-credit-hive:bch-canario
```

Esperado: `Resultado:` dizendo que o revisor está isolado e a linha
`limites do agente de entrada (hook do agente no preToolUse): ativos`.

**B9 · doctor no terminal.** Git Bash, na raiz do repositório:

```bash
node .bchive/bin/bchive.mjs doctor
```

Copie o bloco **Para o suporte** do fim da saída (só versões e níveis): ele vai no relatório.

---

## Parte C · O outro repositório (só o mínimo)

Abra a pasta do outro repositório (se fez o fluxo no front, agora o BFF) e repita só **B1** e **B8**.
Se sobrar tempo, repita **B3**: é o que mostra o plano numa stack diferente.

---

## Relatório (copie, preencha e me traga)

```
b.IA Credit Hive · teste em uso real · data: __/__/____
Ferramenta: ( ) VS Code  ( ) Copilot app      Versão do plugin instalado: ______
Commit da main do plugin (0.2): ______

Nº   | Resultado      | Evidência curta (linha da saída do script, ou "como esperado")
0.2  | grep = __      | smoke: __/__ passos ok
A1   | OK / FALHOU    | GRAVE: __ · linha "dados da pasta": sim / não
A2   | OK / FALHOU    | saída do find:
A3   | OK / FALHOU    | linhas por repositório: __
A4   | OK / FALHOU    | negou uma vez: sim / não · script do plugin: sim / não · mapa-consultado: sim / não
A5   | OK / FALHOU    |
A6   | OK / FALHOU    | briefings gerados: __ · linha "onde:": sim / não
B1   | OK / FALHOU    |
B2   | OK / FALHOU    | arquivo criado: sim / não
B3   | OK / FALHOU    | fatias: __ · revisão da spec rodou sozinha: sim / não
B4   | OK / FALHOU    | recusou: sim / não
B5   | OK / FALHOU    |
B6   | OK / FALHOU    | fatias concluídas: __ de __ · revisão do código: aprovada / reprovada
B7   | OK / FALHOU    |
B8   | OK / FALHOU    | Resultado: ______ · limites: ativos / aviso
B9   | —              | (cole aqui o bloco "Para o suporte")
C    | OK / FALHOU    | repositório: front / BFF · B1: __ · B8: __

O que falhou (um bloco por item): número, o que você enviou, a saída inteira do script.

Observações (o que confundiu, o que demorou, o que o agente fez fora do esperado):
```

## O que cada passo fecha

| Passo | Fecha |
| --- | --- |
| 0.2 | Portão Windows da main com a U3 e a revisão da PR #21 |
| A1 | U1 (nenhum GRAVE com o reusable-ai instalado) e U2 (ação completa em cada item) |
| A2 | U3, critério 1 (pasta só com dados) |
| A3 | U3, critério 3 (estado e próximo passo na pasta) |
| A4 | U3, critério 2 (busca passa pelo mapa) |
| A5 | U2 (saída compacta do doctor na pasta) |
| A6 | Pasta da squad, teste real do discovery (frente B) |
| B1 a B7 | Fluxo completo no Windows depois do init novo (A3 e A4) e a regra "cola o bloco e para" (U2) |
| B2, B4, B8 | Limites do agente de entrada e portões humanos |
| C | O mesmo em outra stack |

Com tudo OK, o que resta aberto é a release estável (F10) e a U4.
