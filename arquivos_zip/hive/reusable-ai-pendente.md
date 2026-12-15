# Entrega reusable-ai-pendente · reusable-ai instalado não trava o init nem o doctor

PR nova, a partir da main atualizada.

Zip: `reusable-ai-pendente.zip` (5 arquivos, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/reusable-ai-pendente.zip
git switch main && git pull --ff-only
git switch -c fix/reusable-ai-not-blocking
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `96/96 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira. Os casos novos estão
no passo que começa com `reusable-ai:`.

```bash
git status --short
```

Esperado: exatamente estes 5 arquivos com `M`:

```
 M README.md
 M scripts/core/bchive.mjs
 M scripts/core/lib/comum.mjs
 M scripts/core/lib/reusable-ai.mjs
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add README.md scripts/core/bchive.mjs scripts/core/lib/comum.mjs scripts/core/lib/reusable-ai.mjs testes/smoke.mjs
git commit -F - <<'EOF'
fix: reusable-ai installed without the catalog validator no longer blocks init and doctor

O item reusable-ai saía GRAVE com o plugin instalado, porque só era
reconhecido pelo validador do catálogo e a instalação do marketplace não
traz esse arquivo (só manifesto, agentes e skills). Instalado e com
validador viram duas perguntas: ok quando o plugin está instalado, com ou
sem validador; PENDENTE quando está ausente ou quando reusableAi.caminho
não tem o validador. O reusable-ai deixa de ser pré-requisito (só o fluxo
do Vault usa): init e doctor nunca param por ele. A cópia interna do
catálogo fica e o aviso do Vault diz o motivo de cada caso. Casos novos
no passo reusable-ai do smoke.
EOF
git push -u origin fix/reusable-ai-not-blocking
```

## 4. PR

**Título:**

```
fix: reusable-ai installed without the catalog validator no longer blocks init and doctor
```

**Descrição:**

```
## O que muda

No teste real numa pasta com seis repositórios, o `init` e o `doctor` marcaram `reusable-ai` como GRAVE nos seis,
com o plugin instalado. O Hive só reconhecia o reusable-ai pela presença do validador do catálogo
(`.github/actions/catalog/cli.mjs`) na pasta instalada, e a instalação do marketplace não traz esse arquivo:
só manifesto, agentes e skills.

- Instalado e com validador viram duas perguntas. O plugin instalado é a pasta `reusable-ai` nas pastas de
  instalação (ou o `name` do manifesto, para ferramenta que instala numa pasta de versão).
- No `init` e no `doctor`: `ok` com o plugin instalado, com ou sem validador (sem validador, a linha diz que o
  Vault usa a cópia interna); PENDENTE quando está ausente ou quando `reusableAi.caminho` não tem o validador.
  Nunca GRAVE: o reusable-ai deixa de ser pré-requisito, porque só o fluxo do Vault usa.
- `reusableAi.caminho` passa a ser descrito como um clone do repositório do reusable-ai (onde o validador existe).
- A cópia interna do catálogo fica: hoje é o validador que roda na máquina do dev. O aviso do Vault diz o motivo
  em cada caso (não instalado, instalado sem validador, validador que não rodou).
- README: o reusable-ai sai dos requisitos do fluxo e fica como requisito de quem publica no Vault.

## Como foi testado

- Smoke 96/96 no Git Bash. Casos novos no passo `reusable-ai:`: instalação como a do marketplace (sem `.github/`)
  dá `ok` no doctor e init com código 0; plugin ausente dá PENDENTE e init com código 0; pasta de versão é
  reconhecida pelo manifesto; `checar-vault` avisa que a instalação não traz o validador. Os casos falham no
  código anterior.

## Depois do merge

Quem já rodou o init e viu o GRAVE: atualize o plugin, recarregue a janela e rode `/bia-credit-hive:bch-init` de
novo. Nada a apagar.
```

## 5. Depois do merge e da versão publicada (na pasta da squad)

Atualize o plugin, rode *Developer: Reload Window* e, num chat novo com o agente **bchive**, na pasta Cockpit
Agências:

```
/bia-credit-hive:bch-init
```

Responda `todos` para os seis repositórios. Esperado: `reusable-ai` como `ok` em cada um (plugin instalado, sem o
validador), nenhum GRAVE e a última seção com os seis como `preparado`. Se aparecer GRAVE, me traga a linha inteira.

Depois do merge, me diga o commit para eu mover a tag `banco/main` e atualizar a passagem.
