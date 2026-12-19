---
name: ui-builder
description: >-
  Implementa fatias visuais, secções e ecrãs aprovados em DESIGN_PLAN.md com
  fidelidade estrita a DESIGN.md e alto nível de craft visual (hierarquia,
  ritmo entre secções, assets reais, responsividade e micro-interações). Ativar
  ao construir qualquer componente, secção ou ecrã de UI após aprovação do
  plano; NÃO ativar antes de DESIGN.md aprovado nem para diagnóstico de bugs.
---

# UI Builder

Traduz `DESIGN.md` e `DESIGN_PLAN.md` em interface real com qualidade de produção, evitando layouts genéricos e desalinhamentos de estilo.

## Passos Obrigatórios

### 1. Carregar contrato e preparar fundação (antes do primeiro ecrã)

1. Confirmar que `DESIGN.md` e `DESIGN_PLAN.md` existem e estão aprovados e que a branch ativa é dedicada (`feat/<nome>` ou `fix/<nome>`, nunca `main`/`master`), conforme `AGENTS.md`.
2. Ler a fatia alvo em `DESIGN_PLAN.md` e os tokens, regras *Do/Don't* e diretrizes de media/movimento em `DESIGN.md`.
3. No **Marco 0**, criar primeiro a camada real de tokens (ex.: variáveis CSS / `@theme` Tailwind / `ThemeData` Flutter / constantes RN), carregar as fontes reais definidas e confirmar que todos os assets necessários existem na pasta de media do projeto (sem links partidos nem placeholders improvisados).

### 2. Construir com Craft Visual (anti-template genérico)

Ao implementar cada secção ou ecrã da fatia:

- **Tokens como única fonte de verdade:** aplicar exclusivamente cores, fontes, espaçamentos, raios, sombras e curvas de movimento de `DESIGN.md`. Zero valores mágicos soltos.
- **Hierarquia e contraste de escala:** diferenciar claramente `display`/títulos, subtítulos, corpo e metadados; garantir que o bloco *above-the-fold* comunica imediatamente o valor e a ação principal.
- **Variedade de ritmo entre secções:** evitar repetir o mesmo padrão "título centrado + 3 cards idênticos" em secções consecutivas. Alternar composições intencionais (ex.: split editorial assimétrico, destaque de imagem/mídia em largura total, faixa de métricas com números tabulares, lista estruturada, alternância controlada de superfícies).
- **Tratamento cuidado de media e assets:**
  - Usar as fotografias/logótipos reais da marca ou imagens geradas coerentes com o tema;
  - Garantir `aspect-ratio` consistente, `object-cover` (evitando distorção ou cortes de cabeças/logótipos) e overlays/gradientes onde haja texto sobre imagem para preservar contraste;
  - Usar SVG apenas para ícones de UI, logótipos vetoriais ou quando o tema for explicitamente ilustrativo — nunca desenhar objetos fotográficos com polígonos rudimentares.
- **Movimento com propósito:** animar propriedades performantes (`transform`, `opacity`, `clip-path`), respeitar as durações/easings de `DESIGN.md` e envolver sempre em suporte a `prefers-reduced-motion`.
- **Responsividade real:** construir *mobile-first* ou validar mentalmente os 3 breakpoints principais (`375px`, `768px`, `1280px+`), mantendo alvos táteis `>= 44x44px` em mobile e zero *overflow* horizontal.

### 3. Cobrir estados e acessibilidade durante a escrita (não no fim)

- **Controlos interativos:** estilizar `default`, `hover`, `focus-visible`, `active` e `disabled` desde o início.
- **Vistas dinâmicas e formulários:** implementar validação clara de inputs e estados `loading`, `empty` e `error` (com mensagem útil e ação de recuperação) sempre que houver chamadas assíncronas, filtros ou submissão de dados.
- **Semântica e A11y:** usar landmarks HTML/semântica nativa corretos, `h1` único por página, `<label>` associado a cada campo, `aria-label` em botões só com ícone e `alt` descritivo em imagens informativas (`alt=""` em decorativas).

### 4. Respeitar escopo e avançar para auditoria

- Manter a implementação focada na fatia atual de `DESIGN_PLAN.md` (não alterar código fora da fatia sem confirmar, respeitando o limite de 3 ficheiros de `AGENTS.md` para alterações fora do plano).
- Ao concluir a fatia visual, ativar imediatamente `ui-visual-audit` para validação real antes de executar `verify-before-done`.
