# Roteiro do canário de subagente (H3)

Para o dev rodar no Copilot do banco, uma vez em cada cliente: **VS Code (harness Copilot)** e **GitHub Copilot app**.
Não muda código. Usa o que o plugin já grava: o registro do canário (`.bchive/estado/canario-hooks.jsonl`) e os
eventos de uso (`~/.bchive/uso/eventos/`), que só têm nomes e contagens, nunca prompt, resposta ou código.

## O que precisamos saber, por cliente

| # | Pergunta | Por que importa |
| --- | --- | --- |
| P1 | Os hooks do plugin rodam no chat principal? Quais eventos chegam? | Sem eles não há guarda nem contagem |
| P2 | O `subagentStart` chega? Com quais campos? | É onde daria para aplicar limite por subagente (H4, H6) |
| P3 | A chamada de ferramenta feita **pelo subagente** passa pelo `preToolUse` do plugin? | Se não passa, subagente com terminal ou edição roda sem guarda |
| P4 | O hook do agente pai (o limite do `bchive`, `escopo: bchive`) roda nas ferramentas do subagente, só nas do pai, ou em nenhuma? | Define se o limite por fase pode ficar no agente ou tem de ir para o hook do plugin |
| P5 | O `tools:` do subagente vale? (o revisor só lista leitura e busca) | Limite do próprio subagente |
| P6 | O subagente aparece com sessão própria (`sid`) ou na sessão do pai? Vem o nome dele (`sub`)? | Sem isso o hook não sabe de quem é a chamada |

Fora deste roteiro (precisaria de código): `agentStop` e `subagentStop` não estão registrados no `hooks.json`, então
não há como observá-los hoje; e negar uma ação **dentro** do subagente não dá para provar com o revisor, que só lê.
Se P3 der "passa", o próximo passo é um agente de canário com terminal; se der "não passa", nem precisa.

## Antes

- Plugin atualizado e cliente recarregado (VS Code: Developer: Reload Window; Copilot app: feche e abra de novo).
- Um repositório de teste já preparado (`/bch-init` feito), com uma mudança que já tenha plano. Serve a de um
  repositório de rascunho; não use mudança de entrega.
- Anote a versão do cliente e a do Copilot Chat (`node .bchive/bin/bchive.mjs doctor` mostra as do VS Code).

## Parte A · canário (P1, P2, P5 e a chamada do subagente)

Chat novo, agente **bchive**:

```
/bch-canario
```

(no VS Code: `/bia-credit-hive:bch-canario`). O registro para de crescer quando o canário é conferido, então leia
logo depois, no Git Bash, na raiz do repositório:

```bash
cat .bchive/estado/canario-hooks.jsonl
```

Guarde a saída inteira e a saída do `/bch-canario` (as linhas `hooks:`, `chamada de subagente vista pelo
preToolUse`, `limites do agente de entrada` e `ferramentas do revisor`).

Como ler:

- P1: os valores de `ev` que aparecem. Esperado: `sessionStart`, `userPromptSubmitted`, `preToolUse`,
  `postToolUse`, `subagentStart`.
- P2: existe linha com `"ev":"subagentStart"`? O campo `campos` dela é a lista de nomes que o cliente manda.
- P5: a linha `ferramentas do revisor` do `/bch-canario`.
- Linha com `"subagente":true`: é a chamada do pai ao revisor (ferramenta e campos).
- Linhas `preToolUse` com `"escopo":"bchive"`: o hook do agente `bchive` rodou naquela chamada.

## Parte B · uma revisão de verdade (P3, P4, P6)

No canário o revisor não chama ferramenta. Numa revisão ele lê arquivos, e é aí que se vê se o hook enxerga o
subagente. Anote a hora (`date +%H:%M:%S`), abra um chat novo com o agente **bchive-plan** e rode, na mudança de teste:

```
/bch-review spec <change-id>
```

Quando o primeiro revisor responder, pode parar (não precisa terminar a revisão nem aprovar nada). Depois, no Git Bash:

```bash
node -e '
const fs = require("fs"), os = require("os"), p = require("path");
const d = p.join(process.env.BCHIVE_USO || p.join(os.homedir(), ".bchive", "uso"), "eventos");
const f = p.join(d, fs.readdirSync(d).sort().pop());
const desde = Date.now() - 20 * 60e3;
for (const l of fs.readFileSync(f, "utf8").split("\n").filter(Boolean)) {
  const e = JSON.parse(l);
  if (Date.parse(e.t) < desde) continue;
  console.log([e.t.slice(11, 19), e.ev, "sid=" + String(e.sid || "").slice(0, 6), "agente=" + (e.agente || "-"), "sub=" + (e.sub || "-"),
    e.ferramenta ? "ferramenta=" + e.ferramenta + "/" + e.cat : "", e.chama ? "chama=" + e.chama : "", e.subagente ? "subagente=" + e.subagente : "", e.turno || ""].filter(Boolean).join("  "));
}'
```

Ele imprime os eventos dos últimos 20 minutos: hora, evento, o começo do id da sessão, agente, subagente e o nome
da ferramenta. Não imprime repositório, branch nem ticket. Guarde a saída inteira.

Como ler, olhando as linhas **entre** a chamada ao revisor (`chama=bchive-gf`) e a volta dele (a próxima linha do
pai, em geral uma escrita em `revisao-spec/`):

| O que aparece nesse intervalo | Conclusão |
| --- | --- |
| Nenhuma linha `preToolUse` | P3 = não: a ferramenta do subagente não passa pelo hook do plugin |
| Linhas `preToolUse` com `ferramenta=.../leitura` ou `/busca` | P3 = sim |
| Essas linhas têm outro `sid`, ou `sub=bchive-gf` | P6 = o hook sabe que é o subagente |
| Essas linhas têm o mesmo `sid` e `sub=-` | P6 = o hook não distingue o subagente do pai |
| Linha `subagentStart` com `subagente=bchive-gf` | P2 confirmado numa revisão real |

Para a P4, rode o canário de novo **sem conferir** e repita a revisão com ele ativo: `node .bchive/bin/bchive.mjs
canario preparar`, depois o `/bch-review spec <change-id>` num chat novo do **bchive-plan**, e
`cat .bchive/estado/canario-hooks.jsonl`. Linhas `preToolUse` com `"escopo":"bchive-plan"` no intervalo em que o
revisor estava lendo = o hook do agente pai roda nas ferramentas do subagente. Só linhas sem `escopo` nesse
intervalo = roda só o hook do plugin. No fim, rode `/bch-canario` inteiro de novo para o canário voltar a ficar
conferido (o `preparar` zera a conferência).

## O que me trazer

Para cada cliente (VS Code e Copilot app):

1. Versão do cliente e do Copilot Chat.
2. Saída do `/bch-canario` e o `cat` do `canario-hooks.jsonl` (Parte A).
3. Saída do comando de coleta (Parte B) e a hora em que a revisão começou.
4. O `cat` do `canario-hooks.jsonl` da revisão com o canário ativo (P4).
5. Qualquer coisa que o cliente tenha recusado ou feito diferente (subagente que não abriu, comando que não apareceu).

Com isso eu preencho a tabela P1 a P6 por cliente na passagem e decido a H4 e a H6: limite por fase no hook do
plugin (se P3 = sim e P6 distingue), ou subagente só de leitura (se P3 = não).
