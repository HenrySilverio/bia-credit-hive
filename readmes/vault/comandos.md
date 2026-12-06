Achei a causa. Os dois ERROs de `index.md:3` não vêm do seu rascunho. Vêm do texto de introdução que **já está** nos índices do clone, nas duas linhas que o `grep` mostrou. Ali tem o nome do repositório entre crases (`recr-fed-agc-posvenda`). A publicação regenera as entradas das notas, mas preserva essa introdução, e a regra "sem código em linha" pega a crase. Aquele `grep` no topo da foto foi em `resumos/`, não em `rascunhos/`, e o `exit=1` ali só diz que o resumo está limpo. Dá para ignorar essa busca.

A correção é tirar as crases dessa linha 3 nos dois índices, direto no clone:

```bash
cd /c/Users/i459249/Documents/Projetos/AI_plugins/reabilitai-vault-plugin
sed -i '3s/`//g' \
  vault/squads/cockpit-das-agencias/projetos/frontend-posvenda/index.md \
  vault/squads/cockpit-das-agencias/projetos/frontend-posvenda/implementacao/index.md

# confira: tem que dar exit=1 (nenhuma crase sobrando)
grep -n '`' vault/squads/cockpit-das-agencias/projetos/frontend-posvenda/index.md vault/squads/cockpit-das-agencias/projetos/frontend-posvenda/implementacao/index.md; echo "exit=$?"
```

O `grep` anterior mostrou crase só na linha 3 de cada arquivo, então o `sed` na linha 3 não mexe em mais nada. O texto fica `recr-fed-agc-posvenda` sem as crases, que é o que a regra pede ("escreva o nome como texto comum").

Depois volte ao chat do `bchive-vault` e rode de novo:

```
/vault-publish dashboard vault: C:\Users\i459249\Documents\Projetos\AI_plugins\reabilitai-vault-plugin
```

Os 4 avisos das notas antigas (`gestao-de-estado-da-renegociacao` e `glossario-da-renegociacao`) continuam e não bloqueiam. O `.vscode` já foi removido, então o ERRO 3 deve ter sumido.

A edição manual dos índices vai entrar na mesma PR, junto com as entradas novas. Como a PR carrega correção e nota nova, o título `feat:` continua valendo. Se o `publicar` ainda recusar, cole a saída nova, porque aí o erro é outro.

> [!TIP]
> Seu conteúdo do tip aqui

O progresso é real. Agora só sobrou 1 ERRO, o `.vscode`, e os dois de `index.md` sumiram. Seu ajuste nos índices funcionou.

O `.vscode` voltou porque há um VS Code aberto na pasta do clone (o título da janela é `reabilitai-vault-plugin`). Com a pasta aberta, o editor ou uma extensão recria a pasta `.vscode` sozinho. Dá para ver quem escreve ali com `ls -la .vscode`, que mostra os arquivos e a hora. Jest, Antigravity e Copilot costumam gravar `settings.json`.

**Opção rápida:** feche a janela do VS Code que tem o clone aberto, apague a pasta fora do editor e publique em seguida.

```bash
# no Git Bash fora do VS Code, ou no terminal de outra janela
cd /c/Users/i459249/Documents/Projetos/AI_plugins/reabilitai-vault-plugin
rm -rf .vscode
ls -a
```

Depois rode o `/vault-publish` de uma janela aberta no repositório do produto, não no clone.

**Opção robusta**, que acaba com o problema de vez: um clone só para publicar, nunca aberto em editor. Como as notas anteriores e a correção dos índices estão na sua branch e não na `main`, clone direto nela:

```bash
cd /c/Users/i459249/Documents/Projetos/AI_plugins
git clone --branch feature/extrair-okf-feature-dashboard https://github.com/Bradesco-Automation/reabilitai-vault-plugin.git reabilitai-vault-publicar
```

Use `vault: C:\Users\i459249\Documents\Projetos\AI_plugins\reabilitai-vault-publicar` no comando. Depois do `publicar`, os `git add`, `commit` e `push` você faz nesse clone.

A skill pede o clone na branch padrão. Aqui continuar na sua branch é intencional, porque ela tem o trabalho que ainda não foi mergeado. Só confirme que a PR dessa branch está aberta ou será aberta.

Se `.vscode` sumir e ainda assim aparecer ERRO, cole a saída nova. Com 0 erros, o `publicar` grava as notas, os índices e o log no clone e imprime os comandos de commit.

node .bchive/bin/uso.mjs painel --de 2026-11-26 --ate 2026-12-04 --saida ~/Downloads/painel-uso.html