Ok, então a próxima PR leva só o README, a partir da `main`.

Na raiz do clone, no Git Bash (ajuste o caminho do zip):

```bash
git checkout main && git pull
git checkout -b docs/readme-por-perfil
rm -rf /tmp/hive-readme && unzip -q ~/Downloads/bia-credit-hive-readme.zip -d /tmp/hive-readme
cp /tmp/hive-readme/README.md .
cp /tmp/hive-readme/docs/assets/terminal-light.svg /tmp/hive-readme/docs/assets/terminal-dark.svg docs/assets/
git status        # esperado: README.md modificado e os 2 terminal-*.svg novos, mais nada
git add README.md docs/assets/terminal-*.svg
git commit -m "docs: README por perfil, instalação no topo e primeiros 10 minutos"
git push -u origin docs/readme-por-perfil
```

Por que só esses três arquivos: o banner, o fluxo, a colmeia e o divisor que já estão na `main` são iguais aos do zip. O banner foi regerado e muda um detalhe no arquivo sem mudar nada na imagem, então copiá-lo só sujaria a PR. Com título `docs:`, o release-please não gera versão nova.

Atualizei a passagem no projeto e a cópia dentro da fonte:
- **Resumo do topo:** PR #7 com merge na `main` e o README numa PR `docs:` própria.
- **Linha do pacote das Ondas 0-2:** agora diz "merge na main" no lugar de "PR aberta".
- **Ordem de execução:** PR do README → conferir a rodada 2 na `main` → F10.

Deixei registrado como "a confirmar" se as 6 correções da rodada 2 entraram no merge. Para conferir: `git log --oneline main -- scripts/core/verificar.mjs` precisa mostrar o commit da rodada 2. Uma das correções foi o `"pasta": "."` no `verificar`. Se não entraram, elas vão numa PR `fix:` separada.

O documento duplicado no projeto continua lá. Apague no claude.ai o `bia-credit-hive-passagem.md` das 11:23.