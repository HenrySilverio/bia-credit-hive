```bash
git checkout feat/telemetria-2 && git pull
unzip -o ~/Downloads/pr10-correcoes.zip -d .
git status              # só os 5 arquivos
node testes/smoke.mjs   # esperado 82/82
grep -rniE "hwk|henriworks|henrimap" --exclude-dir=.git .   # esperado: nada
git add scripts/core testes/smoke.mjs
git commit -m "fix: escape imported usage panel data and correct telemetry counts"
git push
```

```bash
unzip -q -j -o ~/Downloads/bia-credit-hive-fonte-completa.zip ferramentas/atualizar-plugin-json.mjs -d ~/Downloads
ls ~/Downloads/atualizar-plugin-json.mjs
node ~/Downloads/atualizar-plugin-json.mjs
```