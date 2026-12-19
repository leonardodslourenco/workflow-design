---
name: diagnosing-bugs
description: >-
  Conduz um ciclo disciplinado de diagnóstico para bugs de UI/frontend (layout,
  overflow, z-index, consola/hydration, imagens partidas, animações presas) ou
  bugs de lógica/estado: reproduzir de forma determinística, isolar a causa
  raiz, corrigir e validar sem regressões. Ativar quando o utilizador reportar
  um bug, erro visual ou comportamento inesperado; NÃO ativar para erros
  triviais de sintaxe nem durante planeamento inicial.
---

# Diagnosing Bugs

Resolve bugs visuais e de lógica com reprodução concreta em vez de tentativas aleatórias de CSS ou código.

## Passos Obrigatórios

### 1. Garantir branch dedicada e reproduzir o bug

Antes de alterar código ou criar testes de reprodução:

0. **Branch dedicada obrigatória:** confirmar que a branch ativa não é `main`/`master` e criar/usar `fix/<descricao>` a partir de `main` atualizado (conforme `AGENTS.md`).
1. **Bugs visuais / UI / Frontend:**
   - Identificar rota/ecrã, viewport (ex.: `375px`, `768px`, `1280px`), tema (`light`/`dark`) e interação exata que dispara o problema;
   - Verificar consola do browser (erros JS, hydration mismatch, 404 de assets/fontes), estilos computados (`overflow`, `z-index`/stacking context, `position`, `aspect-ratio`) e estados de animação (`opacity: 0` preso, *layout shift*).
2. **Bugs de lógica / estado / API:**
   - Criar preferencialmente um teste automatizado a falhar ou um caso mínimo reproduzível com inputs/datas fixos.
3. **Sem reprodução, não adivinhar:** se não for possível reproduzir com a informação disponível, listar o que foi verificado e pedir ao utilizador o viewport, passos exatos, captura ou logs.
4. **Segurança:** redigir sempre segredos/tokens como `<REDACTED>` ao mostrar logs ou pedidos.

### 2. Isolar a causa raiz

1. Reduzir o problema ao menor componente, regra CSS ou função onde o sintoma ainda ocorre.
2. Testar **uma hipótese concreta de cada vez** (leitura de código, inspeção DOM/styles, logs temporários ou `git bisect` em regressões).
3. Nunca mascarar sintomas com hacks frágeis (`!important` indiscriminado, `z-index: 99999`, `overflow: hidden` global para esconder layout partido ou `try/catch` vazio).

### 3. Corrigir e limpar instrumentação

1. Aplicar a correção mínima na causa raiz respeitando os tokens de `DESIGN.md` (se a correção exigir tocar em mais de 3 ficheiros fora de uma fatia planeada, apresentar plano curto e confirmar antes, conforme `AGENTS.md`).
2. Remover todos os `console.log`, estilos de debug (`border: 1px solid red`), breakpoints ou scripts temporários.

### 4. Validar correção e delegar o fecho

1. Confirmar que o cenário do passo 1 está resolvido (revalidar visualmente no viewport afetado para bugs de UI; manter teste de regressão para bugs de lógica/estado).
2. Registar de forma curta a **causa raiz** e a **correção aplicada**.
3. Delegar o fecho completo para **`ui-visual-audit`** (sempre que houver impacto na UI) e, de seguida, **`verify-before-done`** para build/lint/testes, commit local em `fix/<descricao>` e proposta de push/PR.
