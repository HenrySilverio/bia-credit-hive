# Levar o pacote das Ondas 1 e 2 (com a correção do Vault) para o repositório do plugin

Tudo no **Git Bash**, com Node LTS 22 ou 24. Arquivos usados (deixe em `~/Downloads`):

- `bia-credit-hive-plugin.zip`: o pacote da marca, sem pasta de topo (igual à raiz do repositório)
- `atualizar-plugin-json.mjs`: ajusta só a descrição do `plugin.json` (comandos nas duas formas)

O pacote só **acrescenta e altera** arquivos; nada do repositório é apagado. O `plugin.json` do repositório fica:
a versão é do release-please.

## 1. Branch nova a partir da main

```bash
cd ~/caminho/do/clone/bia-credit-hive-plugin
git switch main
git pull
git status --short                      # tem de sair vazio; se não, guarde ou descarte antes
git switch -c feat/ondas-1-e-2
```

## 2. Descompactar por cima

```bash
unzip -o ~/Downloads/bia-credit-hive-plugin.zip -d .
```

Se o Git Bash disser `unzip: command not found`, use o PowerShell pelo próprio Git Bash:

```bash
powershell.exe -NoProfile -Command "Expand-Archive -LiteralPath '$(cygpath -w ~/Downloads/bia-credit-hive-plugin.zip)' -DestinationPath . -Force"
```

## 3. Manter o `plugin.json` do repositório e ajustar só a descrição

```bash
git checkout -- plugin.json
node ~/Downloads/atualizar-plugin-json.mjs
git diff plugin.json                    # muda a "description" (e a formatação, se o arquivo estava numa linha só); a "version" fica igual
```

## 4. Conferir antes do commit

```bash
node testes/smoke.mjs                                        # esperado: 80/80 passos ok
grep -rniE "hwk|henriworks|henrimap" . --exclude-dir=.git     # esperado: nada
git status --short | cut -c1-2 | sort | uniq -c              # esperado: cerca de 59 " M", 6 "??", nenhum " D"
git status --short | grep '^??'                              # esperado: skills/contexto, skills/doctor, skills/tour,
                                                             # scripts/core/contexto.mjs, eval-revisor.mjs, tour.mjs
```

Se aparecer `D` (arquivo apagado) ou um arquivo modificado que você não esperava (por exemplo `CHANGELOG.md` ou algo
em `.github/`), pare: alguém mexeu na main depois de 27/11 e o pacote passou por cima. Volte esse arquivo com
`git checkout -- <arquivo>` e me traga a diferença.

## 5. Commit e push

```bash
git add -A
git commit -m "feat: literal errors, doctor, next-step block, tour, project profile and reviewer evals"
git push -u origin feat/ondas-1-e-2
```

Abra a PR para a `main` com o título igual ao do commit (o release-please lê o título no merge squash; `feat:` sobe
a versão minor) e o texto de `TEXTO-DA-PR.md`.

## 6. Depois do merge

- Aprove o PR de release do release-please e publique (F10).
- No repositório de teste: `/bia-credit-hive:init` (no app, `/init`), depois `/bia-credit-hive:doctor` no chat e
  `node .bchive/bin/bchive.mjs doctor` no Git Bash. A lista do que validar em uso real está na passagem, item F10.
