# Entrega reusable-ai-pendente-revisao · o apontamento da revisão da PR #19

Vai na **mesma branch da PR #19** (`fix/reusable-ai-not-blocking`), como commit novo. Não abre PR nova.

Zip: `reusable-ai-pendente-revisao.zip` (1 arquivo, nada a remover). Os comandos supõem o zip em `~/Downloads`;
se estiver em outro lugar, troque o caminho em `ZIP=`.

## 1. Aplicar (Git Bash, na raiz do clone do plugin)

```bash
ZIP=~/Downloads/reusable-ai-pendente-revisao.zip
git switch fix/reusable-ai-not-blocking && git pull --ff-only
unzip -o "$ZIP" -x ENTREGA.txt
```

## 2. Portão (obrigatório antes do push)

```bash
node testes/smoke.mjs
```

Esperado: `96/96 passos ok`. Qualquer falha: pare, não faça push e me traga a saída inteira.

Nesse Windows o reusable-ai está instalado, então vale conferir o caso do apontamento com o `COPILOT_HOME`
apontando para a pasta do Copilot (é onde o plugin está):

```bash
COPILOT_HOME="$USERPROFILE/.copilot" node testes/smoke.mjs
```

Esperado: `96/96 passos ok` de novo. No código anterior essa chamada dava `95/96`, com a falha
`instalação por nome do manifesto` no passo `reusable-ai:`.

```bash
git status --short
```

Esperado: exatamente este arquivo com `M`:

```
 M testes/smoke.mjs
```

## 3. Commit e push

```bash
git add testes/smoke.mjs
git commit -F - <<'EOF'
test: smoke lookups no longer read the developer's COPILOT_HOME

As buscas diretas de localizarReusableAi no passo reusable-ai rodam no
processo do smoke e liam o COPILOT_HOME de quem roda; o ambiente isolado
do teste só vale para os processos filhos. Com o reusable-ai instalado
nessa pasta, o caso "instalação por nome do manifesto" falhava com o
código certo. O smoke tira a variável do próprio processo no início.
EOF
git push
```

## 4. Responder na PR e resolver a conversa

Não use o "Commit suggestions" do Copilot: a correção já vai no zip e fica num lugar só (o início do smoke), em
vez de um `try/finally` em volta de uma linha.

**`testes/smoke.mjs`, linha 2471 (`COPILOT_HOME` nas buscas diretas) · Medium:**
Corrigido: o smoke tira o `COPILOT_HOME` do próprio processo logo no início, antes de montar o ambiente isolado.
Vale para estas duas buscas e para qualquer outra feita no processo do teste; os processos filhos já recebiam a
variável vazia. Não precisa restaurar: o smoke é um processo só e termina. Conferido com `COPILOT_HOME` apontando
para uma instalação do reusable-ai: 95/96 antes, 96/96 depois.

Depois do merge, me diga o commit para eu mover a tag `banco/main` e atualizar a passagem.
