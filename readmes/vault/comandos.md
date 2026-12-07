```bash
git checkout main && git pull
git checkout -b feat/telemetria-2

rm -rf ~/hive-pkg && mkdir -p ~/hive-pkg
unzip -q ~/Downloads/bia-credit-hive-plugin.zip -d ~/hive-pkg
P=~/hive-pkg/bia-credit-hive-plugin

for f in scripts/core/bchive.mjs scripts/core/hook.mjs scripts/core/uso.mjs \
         scripts/core/lib/comum.mjs scripts/core/lib/painel-uso.mjs \
         skills/uso/SKILL.md testes/smoke.mjs README.md; do
  cp "$P/$f" "$f"
done

git diff README.md      # só a seção "Uso e privacidade" deve mudar
node testes/smoke.mjs   # esperado 81/81
grep -rniE "hwk|henriworks|henrimap" --exclude-dir=.git .   # esperado: nada
git status              # só os 8 arquivos, nada em .github/

git add scripts/core skills/uso/SKILL.md testes/smoke.mjs README.md
git commit -m "feat: usage telemetry milestones, friction report and local usage panel"
git push -u origin feat/telemetria-2
```