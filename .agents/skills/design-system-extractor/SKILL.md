---
name: design-system-extractor
description: >-
  Extrai um sistema visual concreto para DESIGN.md a partir de uma marca/URL
  real (pesquisando a identidade oficial na web), capturas de ecrã, rascunhos
  ou ideia visual, organiza assets reais, gera um preview visual real em
  design-preview.html (mini-Hero + tokens) e aguarda aprovação. Ativar ao
  definir ou rever a direção visual do projeto; NÃO ativar para ajustes
  pontuais de CSS ou bugs.
---

# Design System Extractor

Transforma uma marca, referências visuais ou ideia de produto num sistema visual acionável (`DESIGN.md`) e numa pré-visualização visual real (`design-preview.html`) antes de escrever código de aplicação.

## Regras Fundamentais

- **Zero adjetivos vagos:** nunca descrever o visual com termos subjetivos ("moderno", "limpo", "bonito", "elegante"). Converter sempre cada intenção em cores exatas, escala tipográfica, proporções, ritmo e regras verificáveis.
- **Fidelidade a marcas reais:** se o utilizador mencionar uma empresa, marca ou URL existente, pesquisar e inspecionar primeiro o website oficial, logótipo, cores, slogan e fotografia reais — **nunca** inventar paletas "cliché" do setor nem trocar logótipos por ícones genéricos.
- **Assets coerentes com o tema:** adequar os recursos visuais ao estilo do tema (fotos/logótipos reais ou imagens geradas em temas fotográficos/realistas, evitando SVGs geométricos rudimentares; ilustrações vetoriais apenas quando o estilo for ilustrativo).
- **Gate obrigatório:** nunca gerar código de aplicação nesta fase.

## Passos Obrigatórios

### 1. Recolher contexto, marca e assets reais

1. **Pesquisa ativa de marca/URL (quando aplicável):** se o utilizador nomear uma marca, empresa ou site (mesmo sem anexar imagens):
   - Procurar o website oficial e a presença online da marca. Havendo browser disponível (ex.: Antigravity), **abrir o site no browser** para observar visualmente o logótipo, cores dominantes, tipografia, slogan e fotografia oficial.
   - Guardar ou referenciar os assets reais disponíveis (logótipo e fotos fornecidas/recolhidas, ou imagens realistas geradas pela ferramenta de imagem do agente) numa pasta limpa de assets (ex.: `public/images/` ou `assets/`) para reutilização no preview e na app.
2. **Pedir contexto quando faltar informação:** se não houver acesso web/browser, se a pesquisa não encontrar identidade fiável ou se o pedido for demasiado vago (tema, paleta, modo claro/escuro ou tipo de projeto por esclarecer), **perguntar diretamente ao utilizador** (3 a 4 perguntas curtas com opção recomendada) antes de avançar — nunca adivinhar o tema à sorte.
3. **Inspecionar anexos:** extrair de todas as capturas/rascunhos sinais concretos (fundo dominante, superfícies, contraste, hierarquia tipográfica, densidade, estilo fotográfico vs. ilustrativo e movimento).

### 2. Criar `DESIGN.md` na raiz do repositório

Manter `DESIGN.md` enxuto, concreto e diretamente traduzível em código:

```markdown
# Design System — <Nome do Projeto>

## 1. Direção Visual e Perfil
- **Perfil:** <Website/Landing | Web App | Mobile App> · **Tema:** <Light | Dark | Dual>
- **Identidade real:** <Nome, slogan, logótipo/assets base e atmosfera em termos concretos>
- **Ritmo e superfícies:** <Unidade base (4px/8px), separação por contraste tonal, bordas 1px ou sombras>

## 2. Paleta e Tokens Semânticos
| Token | Valor (HEX / OKLCH) | Uso Obrigatório | Contraste Mínimo |
| :--- | :--- | :--- | :--- |
| `bg-canvas` / `bg-surface` / `bg-elevated` | `#...` | Fundo principal, cards e camadas elevadas | — |
| `text-primary` / `text-muted` | `#...` | Títulos/corpo e textos secundários | `>= 7:1` / `>= 4.5:1` |
| `border-subtle` / `border-strong` | `#...` | Divisórias, contornos e estados ativos | — |
| `accent-primary` / `accent-hover` | `#...` | CTA principal, foco e seleção ativa | `>= 4.5:1` c/ texto |
| `status-success` / `warning` / `error` | `#...` | Feedback semântico (formulários/alertas) | `>= 4.5:1` |

*(Incluir secção alternativa Light/Dark se o projeto alternar entre fundos claros e escuros ou suportar dual theme.)*

## 3. Tipografia
- **Famílias:** Display/Títulos, Corpo e Monospace/Números tabulares (com fallbacks reais).
- **Escala:** tabela curta com `token`, `size` (mobile/desktop), `weight`, `line-height` e `letter-spacing`.

## 4. Layout, Espaçamento, Raios, Sombras e Movimento
- **Espaçamento e Grelha:** escala (`4px`–`96px`), `max-width`, `gutter` e breakpoints (`375px` / `768px` / `1280px`).
- **Raios e Elevação:** valores exatos de `radius-*` e `shadow-*`.
- **Movimento:** durações (`150ms`–`600ms`), curvas (`cubic-bezier(...)`), animações permitidas (ex.: parallax, reveal, cena hero) e fallback `prefers-reduced-motion`.

## 5. Estilo de Media, Assets e Componentes-Base
- **Media e Assets:** estilo fotográfico/ilustrativo, proporções, tratamento de overlays/gradientes e pasta de assets.
- **Componentes-base e estados:** especificações concisas de botões, inputs, cards, navegação e feedback (`default`, `hover`, `focus-visible`, `disabled`; e `loading`/`empty`/`error` quando aplicável).

## 6. Regras Explícitas: Fazer vs. Evitar (Do / Don't)
- **Fazer (Do):** <4 a 6 regras concretas>
- **Evitar (Don't):** <4 a 6 antipadrões proibidos>

## 7. Mapeamento para a Stack Alvo
Bloco curto com convenção de tokens para a stack em `AGENTS.md` (`@theme`/CSS vars, `ThemeData`, `StyleSheet`).
```

### 3. Gerar `design-preview.html` com Mini-Hero Real + Tokens

1. Confirmar que `design-preview.html` está no `.gitignore` (acrescentar se faltar).
2. Gerar `design-preview.html` autocontido na raiz que mostre a **vibe real do produto**, não apenas quadrados de cor:
   - **Bloco 1 — Mini-Hero real + 1 secção-chave:** composição real acima da dobra com logótipo/marca, tipografia, CTA, assets/imagens coerentes com o tema e demonstração funcional das animações previstas (respeitando `prefers-reduced-motion`);
   - **Bloco 2 — Tokens visuais:** swatches com HEX/contraste, escala tipográfica, raios/sombras e componentes-base interativos (botões, input normal/foco/erro e estados relevantes).
3. Em ambientes remotos onde o utilizador não consiga abrir o ficheiro local no browser, disponibilizar também o preview como artefacto/preview HTML.

### 4. Parar e aguardar aprovação explícita

- Apresentar um resumo curto dos tokens e assets recolhidos, indicar como abrir `design-preview.html` no browser (ou apontar o artefacto/preview HTML em ambientes remotos) e sugerir valores para `[PREENCHER POR PROJETO]` em `AGENTS.md`.
- Pedir aprovação explícita de `DESIGN.md` + `design-preview.html` antes de avançar para `design-planner`.
