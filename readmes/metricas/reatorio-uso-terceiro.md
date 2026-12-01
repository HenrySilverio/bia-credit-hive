Não é regressão do plugin. São duas coisas diferentes, e as duas vêm da máquina dele, não da versão.

**HTML:** o Hive nunca gerou HTML de uso. O `/uso` só roda `importar` e `relatorio` e mostra o texto. A tabela que ele viu é o agente formatando essa saída. O único painel em HTML que existe é o de exemplo na documentação. O painel pessoal do dev (X4) ainda não foi feito. Se aparecia HTML antes, foi gerado fora do plugin, por um agente na hora ou por você a partir do `exportar`.

**Tokens:** o relatório mostrava tokens porque a *sua* máquina tem telemetria configurada (variável de ambiente e/ou `otel.outfile` no `settings.json`). Na dele, o importador não achou arquivo nenhum. E vale lembrar o que a F9 provou em 26/11: no VS Code, as sessões do fluxo no harness Copilot não aparecem nessa telemetria. Os tokens que você via eram quase todos do chat do próprio VS Code e de tarefas de fundo, não das sessões do Hive.

**Pela saída, ele parece estar na 1.0.1-dev.4, antes do pacote das Ondas 0-2.** Os indícios: a coluna "Ticket / branch", a linha `main` contada como ticket e 27 sessões com 1 turno e 0,0 h. São sessões fantasma, que a 1.2.0 tira da conta. Ou seja, as 48 sessões estão infladas. O número real fica perto de 21.

### Para ele conferir (Git Bash, na raiz do repositório)

```bash
# 1. versão copiada para o repositório
cat .bchive/versao.json

# 2. o hook está gravando? o arquivo do mês tem que crescer a cada turno
ls -la "${BCHIVE_USO:-$HOME/.bchive/uso}/eventos/"

# 3. onde o importador procura tokens (lista os caminhos que tentou)
node .bchive/bin/uso.mjs importar
```

O passo 3 imprime `sem arquivo OTel (...)` com os quatro lugares que ele procura:
- o arquivo do Agent Host que a TI configura;
- a variável `COPILOT_OTEL_FILE_EXPORTER_PATH`;
- o `github.copilot.chat.otel.outfile` do `settings.json`;
- `~/.bchive/uso/otel/copilot-otel.jsonl`.

Quando a 1.2.0 chegar ao marketplace (F10), o `node .bchive/bin/bchive.mjs doctor` (ou `/doctor` no chat) faz tudo isso numa saída só. Ele inclui uma linha `tokens` e um bloco "Para o suporte" que dá para colar. Na versão dele esse comando ainda não existe.

### De onde dá para tirar tokens

| Onde | Sai token da sessão do Hive? | Como |
| --- | --- | --- |
| **GitHub Copilot app** | Sim. No teste de 26/11 a amostra era pequena, mas as chamadas ligaram ao id da sessão | `mkdir -p ~/.bchive/uso/otel && setx COPILOT_OTEL_FILE_EXPORTER_PATH "$(cygpath -w ~/.bchive/uso/otel/copilot-otel.jsonl)"`, fechar e abrir o app, depois `/uso` |
| **VS Code, harness Copilot** | Não. Só o chat do VS Code e chamadas de fundo, que caem em "não atribuído" | Não recomendo ligar só para isso: o arquivo passa de 500 MB com métricas e quase nada vira token da sessão |
| **Board da TI** | Sim, se guardar o id da conversa | É o caminho real da F9: perguntar à TI a granularidade (dev, dia, conversa) e se o id da conversa vem junto. Com ele, os tokens cruzam com o `sid` do hook sem mexer na máquina de ninguém |

Se ele usa o VS Code, a resposta honesta é: hoje não tem token local para as sessões do fluxo. Ou ele roda a extração no app, ou espera o board da TI.

Não mexi na passagem, porque nenhuma decisão mudou. Se ele mandar a saída dos três comandos, eu confirmo a versão e o que falta.