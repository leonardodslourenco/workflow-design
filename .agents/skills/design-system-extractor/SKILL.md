---
name: design-system-extractor
description: >-
  Extrai um sistema visual concreto para DESIGN.md a partir de capturas de
  ecrã, rascunhos, links de inspiração, descrições visuais ou nome/URL de uma
  marca real (pesquisando a identidade oficial online), gera um style tile
  interativo em design-preview.html e aguarda aprovação explícita. Ativar
  quando o utilizador fornecer referências visuais, indicar uma marca ou
  definir a direção visual; NÃO ativar para ajustes pontuais de CSS ou bugs.
---

# Design System Extractor

Transforma referências visuais ou descrições de produto num sistema visual verificável (`DESIGN.md`) e numa pré-visualização local (`design-preview.html`) antes de planear ecrãs ou escrever código de aplicação.

## Regras Fundamentais

- **Zero adjetivos vagos:** proibido descrever o visual com termos subjetivos ("moderno", "limpo", "minimalista", "bonito", "elegante"). Traduzir sempre cada intenção estética em valores numéricos, cores exatas, proporções e regras observáveis.
- **Fidelidade a marcas reais:** se o projeto for para uma empresa ou marca existente, pesquisar e inspecionar primeiro o website oficial, logótipo, cores e fotografia reais na web — **nunca** inventar paletas "cliché" do setor nem substituir logótipos oficiais por ícones genéricos.
- **Fotografia e realismo (zero SVGs poligonais):** nunca desenhar objetos reais (veículos, pessoas, produtos, cenários) com polígonos/retângulos SVG rudimentares. Usar, por ordem: (1) fotos/logótipos reais da marca ou do utilizador; (2) imagens realistas geradas pela ferramenta de imagem do agente alinhadas a `DESIGN.md` e animadas em camadas; (3) se o ambiente não tiver assets nem gerador de imagens, pedir os ficheiros ao utilizador ou usar um *placeholder* fotográfico claramente sinalizado.
- **Stack-agnóstico na especificação, concreto no mapeamento:** definir tokens independentes de framework e incluir uma secção curta de mapeamento para a stack declarada em `AGENTS.md` (CSS Variables/Tailwind, Flutter `ThemeData`, React Native `StyleSheet`, etc.).
- **Gate obrigatório:** nunca criar código de aplicação nesta fase.

## Passos Obrigatórios

### 1. Recolher e analisar referências reais (anexos + web)

1. **Pesquisa ativa de marca/URL (obrigatório quando aplicável):** se o utilizador mencionar uma empresa, marca, produto existente ou URL (mesmo sem anexar imagens):
   - Procurar o website oficial e presença online da marca. Quando houver browser disponível (ex.: Antigravity), **abrir o site no browser** para observar visualmente o logótipo real, cores reais, tipografia, slogan e fotografia oficial (produtos, frota, espaço).
   - Extrair os tokens a partir dessa identidade real (nunca ignorar a marca para usar cores estereotipadas do setor).
   - Se o ambiente não tiver acesso web/browser, se a pesquisa não encontrar referências fiáveis ou se a identidade continuar ambígua, **parar e pedir ao utilizador contexto sobre o tema, o logótipo ou capturas reais** antes de criar `DESIGN.md`.
2. **Inspecionar anexos e sinais objetivos:** analisar todas as capturas, rascunhos, links e páginas visitadas para extrair fundo dominante, elevação de superfícies, contraste texto/fundo, hierarquia tipográfica, densidade, estilo de bordas/sombras, fotografia vs. ilustração e iconografia.
3. **Pedir contexto de tema quando faltar informação:** em circunstâncias de falta de contexto visual ou temático (ex.: ideia sem referências, marca sem identidade definida, tema/paleta por esclarecer, modo claro vs. escuro ou stack alvo em falta), **perguntar diretamente ao utilizador** pelo contexto do tema e preferências essenciais (no máximo **3 a 4 perguntas curtas**, com opção recomendada quando útil) antes de gerar `DESIGN.md` — nunca adivinhar à sorte quando o tema não estiver claro.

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
   - Identidade e media fiéis à marca: usar o logótipo e fotografia reais da marca (ou imagens realistas geradas pelo agente e animadas em camadas — ex.: estrada, luzes e veículo real) — proibido usar ícones inventados ou SVGs geométricos/poligonais rudimentares para representar objetos reais;
   - Alternador Light/Dark se `DESIGN.md` definir ambos os temas.

### 4. Parar e aguardar aprovação explícita

- **Não criar `DESIGN_PLAN.md` nem escrever código de aplicação** antes de o utilizador aprovar.
- Apresentar um resumo curto dos tokens-chave, indicar como abrir `design-preview.html` no browser, sugerir preenchimento de campos `[PREENCHER POR PROJETO]` em `AGENTS.md` (se aplicável) e pedir explicitamente:
  1. Aprovação de `DESIGN.md` (ou lista de ajustes visuais pretendidos);
  2. Confirmação para avançar para `design-planner` (`DESIGN_PLAN.md`).
