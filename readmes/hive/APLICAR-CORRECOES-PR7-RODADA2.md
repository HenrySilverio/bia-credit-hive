# Aplicar a rodada 2 de correções da PR #7

> Arquivo de trabalho, não entra em commit.

## 1. Copiar os arquivos para a branch (Git Bash)

Só 5 arquivos mudaram em relação ao commit `dcc90d2`. README, `plugin.json` e CHANGELOG não mudam.

```bash
cd <clone do bia-credit-hive-plugin>
git checkout feat/ondas-1-e-2 && git pull

rm -rf /tmp/pr7 && mkdir -p /tmp/pr7 && unzip -q ~/Downloads/bia-credit-hive-plugin.zip -d /tmp/pr7
for f in \
  scripts/core/tour.mjs \
  scripts/core/contexto.mjs \
  scripts/core/verificar.mjs \
  scripts/core/configurar.mjs \
  testes/smoke.mjs
do cp "/tmp/pr7/bia-credit-hive-plugin/$f" "$f"; done

git status --short          # esperado: só os 5 acima
node testes/smoke.mjs       # esperado: 80/80
```

## 2. Commit e push

Um commit só. Os itens 4, 5 e 6 mexem no mesmo trecho do `configurar.mjs` (o `montar` ganhou o sufixo sem colisão
e a camada dona do arquivo ao mesmo tempo), e todos os itens mexem no `smoke.mjs`. Separar por item exigiria
`git add -p` sem ganho, porque o merge é squash.

```bash
git add scripts testes
git commit -F - <<'EOF'
fix: address second Copilot review round on PR #7

- tour: a failing flow script ends the tour with its own exit code and ERRO block
- contexto --perfil: tracked files deleted from the working tree are skipped (was an internal failure)
- verificar: "pasta" normalized after refusing "..", and "." means the root (the check was skipped)
- configurar: the layer of a nested Node project is its own, placed before a broader layer;
  folder checks go only to the layer that owns the file
- configurar: a folder Java build is dropped only when it is a module of the root build,
  and the root compile never covers an independent build
- configurar: folders whose suffix collides get a short hash of the path
EOF
git push
```

## 3. Respostas das threads

Troque `<sha>` pelo hash do commit (`git log -1 --format=%h`) e resolva cada thread depois de responder.

| Thread | Resposta |
|---|---|
| r4753161628 (tour descarta o erro) | Corrigido em `<sha>`: quando o script do fluxo sai com código diferente de 0, o passeio escreve a saída dele como veio e sai com o mesmo código (`passThrough`); o bloco ERRO é a última coisa da saída e o "Próximo passo do passeio" não aparece. No passo 4, sem a linha `Review package:`, o passeio sai com 3 em vez de mostrar a última linha. Smoke: briefing apagado no repositório do passeio dá código 1, bloco e nenhum próximo passo. |
| r4753161576 (`contexto --perfil` com build apagado) | Corrigido em `<sha>`: a lista de arquivos rastreados só fica com o que existe na árvore de trabalho (o que também acerta as contagens por pasta), e o `pom.xml`/`build.gradle` é lido com `try`, como o `package.json`. Smoke: `pom.xml` rastreado e apagado dá código 0 e perfil sem a linha `Java (Maven)`. |
| r4753161464 (`"pasta": "."`) | Corrigido em `<sha>`: `..` continua recusado antes de normalizar; depois, `posix.normalize` e sem barra no fim, então `frontend/.` e `./frontend/` viram `frontend`, e `.` ou `./` querem dizer a raiz (a verificação roda sem `pasta`). Smoke: `"."` e `"./"` acham o erro do lint falso, `"frontend/."` dá o mesmo que `"frontend"`, `"../fora"` continua com 2. |
| r4753161506 (camada reaproveitada) | Corrigido em `<sha>`: a camada de um projeto Node aninhado é sempre dele (só as verificações da pasta). Se já existe camada com o mesmo glob, ela é marcada; se a pasta está dentro de uma camada mais ampla, a camada nova vem antes dela, porque o `verificar` dá o arquivo à primeira camada que casa. O `montar` usa a mesma regra: verificação de pasta só vai à camada dona do arquivo. Pasta que só tem Java não toma camada existente. Os dois cenários da revisão estão no smoke; as propostas de todos os repositórios que o smoke já tinha (MFE, `raiz-node-front-back`, workspaces…) saem idênticas. |
| r4753161359 (build Java aninhado) | Corrigido em `<sha>`: com build na raiz, o de subpasta só é descartado quando é módulo dele (mesma ferramenta e listado em `<module>` do `pom.xml`, fora de comentário, ou num `include` do `settings.gradle[.kts]`); senão compila sozinho. A compilação da raiz não vale para arquivo dentro de build independente. Smoke: Maven na raiz + Gradle em `backend/`, módulo Maven (com um `<module>` comentado), Maven sem módulos e `include` do Gradle. |
| r4753161401 (nome de verificação repetido) | Corrigido em `<sha>`: o sufixo das pastas é calculado de uma vez; quando duas pastas dão o mesmo sufixo (ou ele sai vazio), cada uma ganha os 6 primeiros hex do SHA-1 do caminho (`testes-front-a-bfdebe`). Sem colisão, os nomes ficam como antes. Sem contador, para não depender da ordem. Smoke: `front/a` e `front-a`, cada camada com a verificação da sua pasta. |
