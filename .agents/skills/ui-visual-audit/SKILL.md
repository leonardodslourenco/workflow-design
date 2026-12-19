---
name: ui-visual-audit
description: >-
  Audita cada fatia visual, secção ou ecrã concluído contra DESIGN.md,
  avaliando impacto visual/composição (craft), carregamento real de media,
  fidelidade de tokens, responsividade, estados e acessibilidade básica antes
  de verify-before-done. Ativar ao concluir qualquer marco de UI ou a pedido de
  revisão visual; NÃO ativar no planeamento nem em código puro sem interface.
---

# UI Visual Audit

Garante que cada fatia de UI não cumpre apenas regras técnicas, mas também tem composição forte, media intacta e fidelidade real a `DESIGN.md` antes de avançar para `verify-before-done`.

## Passos Obrigatórios

### 1. Carregar contrato e escopo

1. Ler `DESIGN.md` (tokens, tipografia, movimento, estilo de media e regras *Do/Don't*) e a fatia correspondente em `DESIGN_PLAN.md`.
2. Identificar os componentes, ecrãs, estilos e assets tocados nesta fatia.

### 2. Executar no modo de inspeção disponível

- **Modo A — Inspeção real no browser (prioritário quando disponível, ex.: Antigravity em projetos Web):**
  1. Confirmar ou arrancar o servidor local de desenvolvimento definido em `AGENTS.md`.
  2. Abrir o ecrã/fluxo auditado e inspecionar visualmente (incluindo captura/verificação acima da dobra) em **3 viewports**: Mobile (`375x812`), Tablet (`768x1024`) e Desktop (`1280x800+`).
  3. Verificar em runtime:
     - **Consola limpa:** zero erros JS/hydration/rede ou 404 de assets;
     - **Media real carregada:** todas as `<img>` visíveis carregam com sucesso (`naturalWidth > 0`) e sem distorção de proporção;
     - **Animações e interações:** transições fluidas, sem elementos presos invisíveis (`opacity: 0`) nem *layout shift* brusco.
- **Modo B — Auditoria estática estruturada (fallback no GitHub Copilot, Mobile nativo sem preview web ou ambientes sem browser):**
  1. Inspecionar markup/JSX/widgets, folhas de estilo, tokens e caminhos de assets diretamente no código.
  2. Declarar explicitamente **Modo estático** no relatório final.

### 3. Validar os 5 pilares

#### Pilar 1 — Impacto Visual, Composição e Media (Craft)
- [ ] **Above-the-fold e hierarquia:** foco principal imediato, contraste nítido entre títulos/corpo e leitura confortável.
- [ ] **Ritmo e equilíbrio:** espaçamentos proporcionais, ausência de aspeto "template genérico repetitivo" e contraste legível em texto sobre imagem.
- [ ] **Qualidade de media:** logótipos, fotos e ilustrações carregam sem cortes errados nem distorção e respeitam o estilo do tema (sem SVGs improvisados fora do tema).

#### Pilar 2 — Fidelidade a `DESIGN.md`
- [ ] **Tokens exatos:** cores, fontes, tamanhos, espaçamentos, raios, sombras e durações provêm de `DESIGN.md` (zero valores mágicos soltos).
- [ ] **Regras Do / Don't e tema:** nenhum antipadrão introduzido; coerente no(s) tema(s) declarados (`light`, `dark` ou dual).

#### Pilar 3 — Responsividade e Layout
- [ ] **Zero overflow horizontal** em mobile, tablet e desktop (ou tamanhos de ecrã alvo em mobile).
- [ ] **Adaptação limpa:** navegação, grelhas e textos longos adaptam-se sem sobreposições; alvos táteis `>= 44x44px` em mobile.

#### Pilar 4 — Estados
- [ ] **Interação:** `default`, `hover`, `focus-visible`, `active` e `disabled` claramente diferenciados.
- [ ] **Fluxos dinâmicos e formulários:** `loading`, `empty` e `error` (com recuperação clara) presentes onde existem dados assíncronos ou formulários.

#### Pilar 5 — Acessibilidade Básica (A11y)
- [ ] **Contraste e semântica:** contraste conforme `DESIGN.md` (ref. WCAG AA), headings hierárquicos (`h1` único), `<label>` em inputs, `aria-label` em botões só com ícone e `alt` em imagens.
- [ ] **Teclado e movimento:** navegação por teclado com foco visível e respeito por `prefers-reduced-motion`.

### 4. Corrigir desvios e emitir veredito

1. Corrigir desvios bloqueantes (erros de consola, imagens partidas, overflow, tokens errados, falhas graves de composição/contraste) e revalidar. Se a correção exigir alterar mais de 3 ficheiros fora da fatia aprovada, pedir confirmação prévia (conforme `AGENTS.md`).
2. Apresentar **Relatório de Auditoria Visual** conciso:
   - **Modo:** `Browser real (3 viewports)` ou `Estático (código/tokens)`;
   - **Resultado dos 5 pilares:** Craft/Media, Fidelidade `DESIGN.md`, Responsividade, Estados e A11y (`OK` ou ajustes aplicados/pendentes);
   - **Veredito:** `Aprovado — pronto para verify-before-done` ou `Bloqueado — correções pendentes`.
3. Com veredito `Aprovado`, encaminhar para `verify-before-done` (ou continuar para a fatia seguinte se o utilizador estiver em ciclo rápido de prototipagem).
