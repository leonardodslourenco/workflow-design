---
name: design-system-extractor
description: >-
  Extrai um sistema visual concreto para DESIGN.md a partir de capturas de
  ecrã, rascunhos, links de inspiração ou descrições visuais, gera um style
  tile interativo em design-preview.html e aguarda aprovação explícita. Ativar
  quando o utilizador fornecer referências visuais ou definir a direção visual
  do projeto; NÃO ativar para ajustes pontuais de CSS, bugs ou lógica backend.
---

# Design System Extractor

Transforma referências visuais ou descrições de produto num sistema visual verificável (`DESIGN.md`) e numa pré-visualização local (`design-preview.html`) antes de planear ecrãs ou escrever código de aplicação.

## Regras Fundamentais

- **Zero adjetivos vagos:** proibido descrever o visual com termos subjetivos ("moderno", "limpo", "minimalista", "bonito", "elegante"). Traduzir sempre cada intenção estética em valores numéricos, cores exatas, proporções e regras observáveis.
- **Stack-agnóstico na especificação, concreto no mapeamento:** definir tokens independentes de framework e incluir uma secção curta de mapeamento para a stack declarada em `AGENTS.md` (CSS Variables/Tailwind, Flutter `ThemeData`, React Native `StyleSheet`, etc.).
- **Gate obrigatório:** nunca criar código de aplicação nesta fase.

## Passos Obrigatórios

### 1. Analisar referências e alinhar lacunas críticas

1. Inspecionar integralmente todas as capturas de ecrã, rascunhos, links ou notas fornecidas pelo utilizador.
2. Identificar sinais visuais objetivos: fundo dominante, elevação de superfícies, contraste texto/fundo, hierarquia tipográfica, densidade de informação, estilo de bordas/sombras, uso de cor de destaque e iconografia.
3. Se faltar uma decisão estrutural impossível de inferir (ex.: modo claro vs. escuro, densidade compacta vs. espaçosa, stack alvo por preencher em `AGENTS.md`), fazer no máximo **3 perguntas objetivas** com opção recomendada antes de finalizar — ou registar suposições explícitas para validação na aprovação.

### 2. Criar `DESIGN.md` na raiz do repositório

Gerar `DESIGN.md` com valores concretos em todas as secções abaixo:

```markdown
# Design System — <Nome do Projeto>

## 1. Direção Visual Concreta
- **Tema e contraste:** <Light / Dark / Dual; nível de contraste alvo WCAG AA/AAA>
- **Densidade e ritmo:** <Unidade base (ex.: 4px/8px), largura máxima de conteúdo, estilo de grelha>
- **Superfícies e separação:** <Bordas 1px vs. sombras subtis vs. contraste tonal>

## 2. Paleta e Tokens Semânticos
| Token | Valor (HEX / OKLCH) | Uso Obrigatório | Contraste Mínimo |
| :--- | :--- | :--- | :--- |
| `bg-canvas` | `#...` | Fundo principal da página/ecrã | — |
| `bg-surface` | `#...` | Cards, painéis, barras | — |
| `bg-elevated` | `#...` | Modais, menus, popovers | — |
| `text-primary` | `#...` | Títulos e corpo principal | `>= 7:1` / `>= 4.5:1` |
| `text-muted` | `#...` | Metadados, legendas, placeholders | `>= 4.5:1` |
| `border-subtle` | `#...` | Divisórias e contornos padrão | — |
| `accent-primary` | `#...` | CTA principal e seleção ativa | `>= 4.5:1` c/ texto |
| `accent-hover` | `#...` | Estado hover/pressed do CTA | — |
| `status-success` / `warning` / `error` | `#...` | Feedback semântico (fundo + texto) | `>= 4.5:1` |

*(Incluir tabela equivalente de modo escuro se o produto suportar dual theme.)*

## 3. Tipografia
- **Famílias:** Display/Títulos, Corpo e Monospace (com fallbacks reais).
- **Escala:** tabela com `token`, `size`, `weight`, `line-height`, `letter-spacing` e uso (`display`, `h1`–`h3`, `body`, `body-sm`, `caption`, `code`).

## 4. Espaçamento, Layout, Raios, Sombras e Movimento
- **Espaçamento:** escala exata (`space-1` a `space-12`, ex.: `4px` a `64px`).
- **Layout e Breakpoints:** `mobile`, `tablet`, `desktop`, `max-width`, `gutter` e `margin`.
- **Raios (`radius-sm/md/lg/full`)** e **Elevação (`shadow-sm/md/lg` ou `none`)**.
- **Movimento:** durações exatas (`120ms`, `200ms`), curvas (`cubic-bezier(...)`) e regra para `prefers-reduced-motion`.

## 5. Componentes-Base e Estados
Especificar anatomia, dimensões, tokens e todos os estados (`default`, `hover`, `focus-visible`, `active`, `disabled`, `loading`, `empty`, `error`) para:
- Botões (`primary`, `secondary`, `ghost`, `destructive`);
- Inputs, selects e validação de erro inline;
- Cards / contentores de lista;
- Navegação principal (sidebar/topbar/bottom bar);
- Feedback (badges, alertas, toasts, skeletons, estado vazio).

## 6. Regras Explícitas: Fazer vs. Evitar (Do / Don't)
- **Fazer (Do):** <5 a 8 regras concretas e verificáveis>
- **Evitar (Don't):** <5 a 8 antipadrões proibidos (ex.: gradientes não listados, sombras pesadas, múltiplos CTAs primários no mesmo bloco)>

## 7. Mapeamento para a Stack Alvo
Bloco curto com convenção de implementação dos tokens para a stack em `AGENTS.md` (ex.: `@theme`/CSS vars, `ThemeData`, `StyleSheet`).
```

### 3. Gerar o *Style Tile* local (`design-preview.html`)

1. Confirmar que `design-preview.html` está listado em `.gitignore` (se não estiver, acrescentá-lo para nunca ser commitado).
2. Gerar `design-preview.html` na raiz como ficheiro HTML/CSS **autocontido** (sem dependências de build) que aplique fielmente os tokens de `DESIGN.md` e permita inspecionar visualmente:
   - Swatches de toda a paleta com códigos HEX e pares texto/fundo;
   - Amostra da escala tipográfica real;
   - Demonstração de espaçamentos, raios de borda e sombras;
   - Componentes-base interativos (botões em todos os estados, inputs normal/foco/erro, card de amostra, navegação, badge, skeleton `loading`, estado `empty` e alerta `error`);
   - Alternador Light/Dark se `DESIGN.md` definir ambos os temas.

### 4. Parar e aguardar aprovação explícita

- **Não criar `DESIGN_PLAN.md` nem escrever código de aplicação** antes de o utilizador aprovar.
- Apresentar um resumo curto dos tokens-chave, indicar como abrir `design-preview.html` no browser, sugerir preenchimento de campos `[PREENCHER POR PROJETO]` em `AGENTS.md` (se aplicável) e pedir explicitamente:
  1. Aprovação de `DESIGN.md` (ou lista de ajustes visuais pretendidos);
  2. Confirmação para avançar para `design-planner` (`DESIGN_PLAN.md`).
