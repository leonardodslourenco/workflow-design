---
name: design-planner
description: >-
  Gera um plano estruturado de produto e UI em DESIGN_PLAN.md a partir do
  DESIGN.md aprovado e da ideia/requisitos do utilizador, definindo fluxos,
  ecrãs, árvore de componentes e ordem de implementação por fatias visuais.
  Ativar após aprovação de DESIGN.md para planear a interface e implementação;
  NÃO ativar antes de DESIGN.md existir nem para correções ou bugs pontuais.
---

# Design Planner

Converte um `DESIGN.md` aprovado e a ideia do produto num plano executável (`DESIGN_PLAN.md`) organizado por fluxos, ecrãs, componentes reutilizáveis e fatias visuais verificáveis.

## Passos Obrigatórios

### 1. Verificar pré-requisitos e contexto

1. Confirmar que `DESIGN.md` existe na raiz e foi explicitamente aprovado pelo utilizador. Se não existir, parar e ativar primeiro `design-system-extractor`.
2. Ler `AGENTS.md` (stack alvo, sistema de estilos, bibliotecas de UI/ícones e alvos de ecrã) e `DESIGN.md` integralmente.
3. Se `AGENTS.md` ainda tiver campos `[PREENCHER POR PROJETO]` que possam ser definidos com a informação do utilizador, listar os valores sugeridos para confirmação.

### 2. Estruturar `DESIGN_PLAN.md` na raiz do repositório

Criar `DESIGN_PLAN.md` com as 5 secções abaixo, mantendo cada item concreto e verificável:

```markdown
# Design & Implementation Plan — <Nome do Projeto>

## 1. Visão do Produto e Fluxos Principais
- **Objetivo:** <1 a 2 frases sobre o problema que o produto resolve>
- **Fluxos críticos (ponta-a-ponta):**
  1. <Fluxo A: ponto de entrada → ações principais → resultado>
  2. <Fluxo B: ...>

## 2. Inventário de Ecrãs / Vistas
| Ecrã / Rota | Objetivo | Dados / Ações Principais | Estados Obrigatórios (`loading` / `empty` / `error`) |
| :--- | :--- | :--- | :--- |
| `<Nome>` (`/rota`) | <Função do ecrã> | <Leituras e ações> | <Skeleton / CTA vazio / alerta + retry> |

## 3. Árvore e Reutilização de Componentes
- **Camada 1 — Tokens e Primitivos (`DESIGN.md`):** `Theme/Tokens`, `Button`, `Input`, `Card`, `Badge`, `Toast`, `Skeleton`, `EmptyState`, `ErrorBanner`.
- **Camada 2 — Layout e Navegação:** `AppShell`, `NavBar/Sidebar`, `PageHeader`, `Modal/Drawer`.
- **Camada 3 — Componentes Compostos de Domínio:** <lista agrupada por domínio/ecrã, reutilizando Camadas 1 e 2>.

## 4. Ordem de Implementação por Fatias Visuais
> Cada fatia entrega UI funcional e verificável via `ui-visual-audit` + `verify-before-done`.

### Marco 0 — Fundação Visual e Primitivos
- [ ] Configurar tokens de `DESIGN.md` na stack alvo (cores, tipografia, espaçamentos, raios, sombras)
- [ ] Implementar primitivos base com todos os estados (`Button`, `Input`, `Card`, `EmptyState`, `ErrorBanner`, `Skeleton`)
- [ ] Montar `AppShell` responsivo e navegação principal

### Marco 1 — <Fluxo / Ecrã Principal>
- [ ] Implementar ecrã `<Nome>` com layout responsivo e dados mock/reais
- [ ] Cobrir estados `loading`, `empty`, `error` e validação de inputs
- [ ] Passar `ui-visual-audit` e `verify-before-done`

### Marco 2 — <Próximo Fluxo / Ecrã>
- [ ] <Fatia visual atómica e verificável>

*(Adicionar tantos marcos quantos necessários, do núcleo de maior valor para o detalhe secundário.)*

## 5. Decisões em Aberto e Restrições
- <Ambiguidade funcional, de dados ou de navegação — com opção recomendada em 1 linha>
```

Regras para o plano:
- **Zero duplicação de `DESIGN.md`:** não repetir paletas nem tabelas de tokens em `DESIGN_PLAN.md`; referenciar `DESIGN.md` como fonte única.
- **Fatias verticais pequenas:** cada checkbox deve corresponder a uma entrega concreta que respeite o controlo de alterações (evitando PRs/marcos gigantes difíceis de auditar).
- **Cobertura explícita de estados:** nenhum ecrã com dados pode omitir `loading`, `empty` e `error`.

### 3. Parar e aguardar aprovação explícita

- **Não gerar código de aplicação, scaffolding nem alterações de projeto** nesta fase.
- Apresentar um resumo curto do plano criado (`N` ecrãs, `M` marcos e principais componentes), destacar as decisões em aberto com opções recomendadas e pedir explicitamente ao utilizador:
  1. Aprovação de `DESIGN_PLAN.md` (ou ajustes à ordem/escopo das fatias);
  2. Resposta às decisões em aberto e confirmação dos campos de `AGENTS.md` (se pendentes).
- Só iniciar o Marco 0 após confirmação explícita do utilizador.
