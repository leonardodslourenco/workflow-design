---
name: design-planner
description: >-
  Gera um plano estruturado em DESIGN_PLAN.md a partir do DESIGN.md aprovado e
  dos objetivos do projeto, adaptando a estrutura ao tipo de produto (Website /
  Landing Page vs. Web/Mobile App) com árvore de componentes e fatias visuais
  verificáveis. Ativar após aprovação de DESIGN.md; NÃO ativar antes de
  DESIGN.md existir nem para bugs ou edições pontuais.
---

# Design Planner

Converte um `DESIGN.md` aprovado e a ideia do produto num plano executável (`DESIGN_PLAN.md`) sem forçar estrutura de dashboard em websites institucionais nem duplicar tokens.

## Passos Obrigatórios

### 1. Confirmar pré-requisitos e tipo de projeto

1. Confirmar que `DESIGN.md` existe na raiz e foi explicitamente aprovado pelo utilizador. Caso contrário, ativar primeiro `design-system-extractor`.
2. Ler `AGENTS.md` e `DESIGN.md` integralmente e classificar o projeto num dos dois moldes:
   - **Modo A — Website / Landing Page / Institucional:** foco em narrativa visual, sequência de secções, *above-the-fold*, ritmo claro/escuro, media/animações e conversão (CTAs/formulários).
   - **Modo B — Web/Mobile App / Dashboard:** foco em fluxos ponta-a-ponta, rotas/ecrãs, navegação persistente (`AppShell`) e estados de dados (`loading`, `empty`, `error`).
3. Sugerir valores para campos `[PREENCHER POR PROJETO]` ainda abertos em `AGENTS.md`.

### 2. Criar `DESIGN_PLAN.md` na raiz do repositório

Usar o molde correspondente ao perfil do projeto:

```markdown
# Design & Implementation Plan — <Nome do Projeto>

## 1. Objetivo e Narrativa / Fluxos Principais
- **Objetivo:** <1 a 2 frases sobre o propósito do site ou produto>
- **Jornadas-chave:** <Modo A: percurso do visitante até ao CTA | Modo B: fluxos ponta-a-ponta do utilizador>

## 2. Mapa de Secções (Modo A) ou Inventário de Ecrãs (Modo B)
| Secção / Ecrã | Objetivo e Ritmo Visual | Conteúdo, Media & Interações | Estados Dinâmicos (se aplicável) |
| :--- | :--- | :--- | :--- |
| `<Ex.: Hero>` | <Fundo escuro, impacto above-the-fold> | <Headline, CTA, imagem/animação real> | `—` (estático) ou `loading / error` |

## 3. Árvore de Componentes e Assets
- **Camada 1 — Tokens e Primitivos (`DESIGN.md`):** `Tokens/Theme`, `Button`, `Input`, `Badge`, `SectionWrapper` *(e `Skeleton`/`EmptyState`/`Toast` apenas quando necessários)*.
- **Camada 2 — Estrutura e Navegação:** `Header/Navbar`, `Footer` *(ou `AppShell`/`Sidebar`/`BottomNav` no Modo B)*.
- **Camada 3 — Secções / Componentes de Domínio:** <lista concreta por secção ou ecrã, reutilizando Camadas 1 e 2>.
- **Assets necessários:** <lista exata de logótipos, fotos ou imagens geradas em `public/images/` ou `assets/`>.

## 4. Ordem de Implementação por Fatias Visuais
> Cada fatia é implementada com `ui-builder` e validada com `ui-visual-audit` + `verify-before-done`.

### Marco 0 — Fundação de Tokens, Assets e Estrutura Base
- [ ] Configurar stack, fontes, tokens de `DESIGN.md` e pasta de assets reais
- [ ] Implementar primitivos essenciais e navegação/estrutura base responsiva

### Marco 1 — <Hero e Secções Principais / Ecrã Nuclear>
- [ ] Implementar `<Secção/Ecrã 1>` com composição, media e animações de `DESIGN.md`
- [ ] Implementar `<Secção/Ecrã 2>` com ritmo visual contrastante e responsividade
- [ ] Passar `ui-visual-audit` e `verify-before-done`

### Marco 2 — <Secções Restantes / Formulários / Fluxos Secundários>
- [ ] <Fatia visual atómica e verificável (incluir validação e estados `loading`/`error`/`sucesso` em formulários ou APIs)>

*(Em landing pages simples de 1–2 páginas, manter apenas 2–3 marcos enxutos para avançar rápido.)*

## 5. Decisões em Aberto
- <Apenas lacunas reais de conteúdo, dados ou comportamento — com opção recomendada em 1 linha>
```

Regras para o plano:
- **Zero duplicação de `DESIGN.md`:** referenciar tokens e regras sem copiar tabelas inteiras.
- **Zero estados artificiais:** não exigir `loading`/`empty`/`error` em secções puramente estáticas; exigi-los sempre em formulários e vistas assíncronas.
- **Fatias visuais testáveis:** cada marco deve produzir progresso visual imediato e auditável no browser/dispositivo.

### 3. Parar e aguardar aprovação explícita

- **Não gerar código de aplicação** nesta fase.
- Apresentar resumo curto (`N` secções/ecrãs, `M` marcos, lista de assets), destacar decisões em aberto e aguardar aprovação explícita de `DESIGN_PLAN.md` antes de iniciar o Marco 0 com `ui-builder`.
