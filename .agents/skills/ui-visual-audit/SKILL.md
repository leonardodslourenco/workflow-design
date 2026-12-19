---
name: ui-visual-audit
description: >-
  Audita cada ecrã, componente composto ou fatia visual concluída contra
  DESIGN.md, validando fidelidade de tokens, responsividade, estados (default,
  hover/focus, disabled, loading, empty, error) e acessibilidade básica antes
  de verify-before-done. Ativar ao concluir qualquer marco de UI ou quando o
  utilizador pedir revisão visual; NÃO ativar no planeamento nem em código puro
  de backend sem interface.
---

# UI Visual Audit

Valida a qualidade visual, estrutural e de acessibilidade de cada fatia de UI antes de avançar para `verify-before-done` e commit local.

## Passos Obrigatórios

### 1. Carregar contrato visual e escopo da fatia

1. Ler `DESIGN.md` (tokens, tipografia, espaçamentos, estados e regras *Do / Don't*) e a secção correspondente de `DESIGN_PLAN.md`.
2. Identificar os ficheiros de UI criados ou modificados nesta fatia (componentes, folhas de estilo, temas, ecrãs).

### 2. Escolher o modo de inspeção (Browser real + fallback estático)

- **Modo A — Inspeção real no browser (prioritário quando disponível, ex.: Antigravity em projetos Web):**
  1. Confirmar ou arrancar o servidor local de desenvolvimento definido em `AGENTS.md`.
  2. Abrir o ecrã/fluxo auditado e inspecionar visualmente em pelo menos **3 viewports**:
     - Mobile (`375x812`)
     - Tablet (`768x1024`)
     - Desktop (`1280x800` ou superior)
  3. Verificar renderização real: ausência de overflow horizontal, alinhamentos, quebras de texto, contraste visual, estados interativos e ausência de erros de consola.
- **Modo B — Auditoria estática estruturada (fallback obrigatório no GitHub Copilot, apps Mobile nativos sem preview web ou ambientes sem browser):**
  1. Inspecionar diretamente os ficheiros de estilos, tema, markup/JSX/templates ou widgets Flutter/RN da fatia.
  2. Indicar explicitamente no relatório final que a auditoria foi feita em **modo estático** (sem captura visual em runtime) para total transparência.

### 3. Executar a checklist dos 4 pilares

#### Pilar 1 — Fidelidade a `DESIGN.md`
- [ ] **Tokens exatos:** cores, fontes, tamanhos, espaçamentos, raios e sombras provêm dos tokens definidos (sem valores HEX/px arbitrários fora da escala).
- [ ] **Regras Do / Don't:** nenhum antipadrão listado em `DESIGN.md` foi introduzido (ex.: múltiplos CTAs primários no mesmo bloco, sombras ou gradientes não autorizados).
- [ ] **Coerência de assets e media:** logótipos, imagens e ilustrações respeitam o estilo definido em `DESIGN.md` (fotografia/imagens realistas em temas fotográficos; ilustrações intencionais em temas vetoriais — sem ícones inventados ou SVGs improvisados fora do tema).
- [ ] **Consistência de tema:** funciona corretamente no(s) tema(s) declarados (`light`, `dark` ou ambos).

#### Pilar 2 — Responsividade e Layout
- [ ] **Zero overflow horizontal** em mobile, tablet e desktop (ou tamanhos de ecrã alvo em mobile).
- [ ] **Hierarquia preservada:** grelhas, navegação e espaçamentos adaptam-se sem cortes de texto, sobreposições nem elementos esmagados.
- [ ] **Alvos táteis:** botões e controlos interativos em mobile cumprem área útil mínima (`>= 44x44px`).

#### Pilar 3 — Cobertura de Estados
- [ ] **Interação:** `default`, `hover`, `focus-visible`, `active` e `disabled` claramente diferenciados.
- [ ] **Dados:** estados `loading` (skeleton/indicador coerente), `empty` (mensagem clara + ação) e `error` (mensagem útil + recuperação/retry) implementados quando o ecrã consome dados ou submete formulários.
- [ ] **Conteúdo extremo:** textos longos, números grandes ou listas extensas truncam ou quebram linha com elegância.

#### Pilar 4 — Acessibilidade Básica (A11y)
- [ ] **Contraste:** texto normal e ícones funcionais cumprem o contraste definido em `DESIGN.md` (referência WCAG AA: `>= 4.5:1` texto normal, `>= 3:1` texto grande/componentes).
- [ ] **Semântica e labels:** landmarks/headings hierárquicos (`h1` único), inputs associados a `<label>` (ou equivalente nativo), botões só com ícone com `aria-label`/tooltip acessível e imagens com `alt`.
- [ ] **Teclado e movimento:** elementos interativos acessíveis por teclado com anel de foco visível; animações respeitam `prefers-reduced-motion` (quando aplicável).

### 4. Corrigir bloqueios e reportar veredito

1. Se existirem desvios bloqueantes (tokens errados, overflow, estados omissos, falhas de contraste ou falta de labels):
   - Corrigir antes de fechar a fatia (respeitando o limite de 3 ficheiros de `AGENTS.md`: apresentar plano curto e pedir confirmação se a correção exigir alterar mais de 3 ficheiros em simultâneo);
   - Revalidar os pontos corrigidos.
2. Apresentar um **Relatório de Auditoria Visual** conciso contendo:
   - **Modo usado:** `Browser real (3 viewports)` ou `Estático (código/tokens)`;
   - **Estado dos 4 pilares:** Fidelidade `DESIGN.md`, Responsividade, Estados e A11y (`OK` ou lista curta de ajustes feitos/pendentes);
   - **Veredito:** `Aprovado — pronto para verify-before-done` ou `Bloqueado — correções pendentes`.
3. Com veredito `Aprovado`, encaminhar imediatamente para a skill `verify-before-done`.
