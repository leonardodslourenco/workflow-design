---
name: handoff
description: >-
  Gera um documento conciso de passagem de contexto para continuar o trabalho
  numa nova conversa ou noutro assistente (ex.: Antigravity para GitHub
  Copilot) sem perder decisões visuais nem estado do projeto. Ativar apenas
  quando o utilizador pedir explicitamente um handoff, resumo de passagem ou
  mudança de sessão/ferramenta; NÃO ativar automaticamente durante trabalho
  normal.
---

# Session Handoff

Compila um resumo estruturado e verificável para que um agente numa sessão limpa consiga retomar o projeto sem perder contexto visual nem duplicar trabalho.

## Passos Obrigatórios

### 1. Recolher o estado real do repositório

Antes de escrever o resumo, verificar no repositório:
- Branch ativa, alterações por commitar (`git status`) e últimos commits (`git log -n 5 --oneline`);
- Estado atual de `DESIGN.md` (aprovado / em revisão) e de `DESIGN_PLAN.md` (fatias concluídas vs. pendentes, se existir);
- Localização dos assets principais (logótipo, fotos/imagens geradas);
- Último resultado conhecido de `ui-visual-audit`, build, linter e testes (indicar explicitamente se não foi executado recentemente).

Não copiar conteúdo extenso de ficheiros do repositório — referenciar sempre pelos caminhos relativos e hashes de commit.

### 2. Redigir o documento de handoff

Produzir o resumo em Markdown conciso com esta estrutura:

```markdown
# Handoff — <Nome do Projeto>
*Gerado em: <YYYY-MM-DD HH:MM>*

> Nota para o próximo agente: verificar sempre o estado atual do Git, dos ficheiros e das verificações antes de assumir que nada mudou desde este resumo.

## Objetivo da Próxima Sessão
- <Foco indicado pelo utilizador ou próxima fatia visual imediata>

## Estado Atual
- **Branch / Último commit:** `<branch>` (`<hash>`)
- **Alterações pendentes:** <limpo ou lista curta de ficheiros modificados>
- **Estado do design:** `DESIGN.md` (<aprovado/pendente>) · `DESIGN_PLAN.md`: `X/Y` concluídos
- **Assets principais:** <pasta/ficheiros de media em uso>
- **Auditoria visual / Build / Testes:** <último estado verificado>

## Decisões Já Aprovadas
- <Decisões visuais, de stack, media/animação ou escopo confirmadas pelo utilizador>

## Bloqueios ou Questões em Aberto
- <Bugs pendentes, ajustes visuais ou decisões por fechar (ou "Nenhum")>

## Ponto de Entrada Recomendado
- **Ler primeiro:** `AGENTS.md`, `DESIGN.md`, `DESIGN_PLAN.md`, <ficheiros-chave>
- **Skills sugeridas:** `<design-system-extractor | design-planner | ui-builder | ui-visual-audit | verify-before-done>`
```

### 3. Segurança e entrega

- **Zero segredos:** remover ou redigir quaisquer chaves API, passwords, tokens ou dados pessoais antes de apresentar o texto.
- Entregar o documento diretamente na resposta em bloco Markdown pronto a copiar para a nova sessão.
- Se o utilizador pedir para guardar num ficheiro, gravar numa pasta temporária **fora do repositório** — **nunca commitar** notas temporárias de handoff no projeto.
