# Workflow de Design e UI — Template Base

Template reutilizável para projetos pessoais e de produto focados em **Design e UI**, compatível com **Google Antigravity** e **GitHub Copilot** através dos ficheiros padrão `AGENTS.md` e `.agents/skills/` (sem duplicação de instruções).

---

## Fluxo de Trabalho

O repositório impõe um **gate em cadeia** antes de escrever código de aplicação:

```text
1. Referências visuais / ideia
        │
        ▼  [design-system-extractor]
2. DESIGN.md + design-preview.html  ──▶  Aprovação explícita
        │
        ▼  [design-planner]
3. DESIGN_PLAN.md (ecrãs, fluxos, componentes, fatias)  ──▶  Aprovação explícita
        │
        ▼  Implementação por fatias visuais (opcional: [tdd] na lógica)
4. Cada ecrã / marco concluído
        ├──▶  [ui-visual-audit]    (tokens, layout, estados, a11y)
        └──▶  [verify-before-done] (build, lint, testes, atualizar DESIGN_PLAN.md, commit local)
```

---

## Catálogo de Skills (`.agents/skills/`)

| Skill | Quando é ativada | Resultado principal |
| :--- | :--- | :--- |
| `design-system-extractor` | Ao enviar capturas de ecrã, rascunhos, links de inspiração ou descrição visual | Cria `DESIGN.md` concreto + `design-preview.html` local e aguarda aprovação |
| `design-planner` | Após `DESIGN.md` aprovado, para planear o produto | Cria `DESIGN_PLAN.md` com fluxos, ecrãs, árvore de componentes e fatias `- [ ]` |
| `ui-visual-audit` | Ao fechar cada ecrã ou fatia visual (antes de `verify-before-done`) | Valida fidelidade ao `DESIGN.md`, responsividade, estados e a11y (browser ou estático) |
| `verify-before-done` | No fecho de cada fatia ou marco | Corre build/lint/testes, marca `[x]` em `DESIGN_PLAN.md` e cria commit local |
| `codebase-onboarding` | Ao abrir um repositório existente com código | Mapeia arquitetura, stack, tokens de estilo e comandos reais para `AGENTS.md` |
| `tdd` | Ao desenvolver lógica, estado ou hooks testáveis passo a passo | Ciclo `red → green → refactor` por fatia vertical |
| `diagnosing-bugs` | Ao investigar bugs difíceis ou regressões | Reprodução determinística, causa raiz, correção mínima e teste de regressão |
| `handoff` | A pedido explícito ao mudar de sessão ou assistente | Resumo curto de passagem de contexto (ex.: Antigravity ↔ GitHub Copilot) |

---

## Como Arrancar um Novo Projeto

1. Copia este template para o novo repositório do projeto (e inicializa Git, se necessário).
2. Preenche a secção **Contexto Específico do Projeto** em `AGENTS.md` (stack Web ou Mobile, sistema de estilos, bibliotecas e comandos).
3. Envia as tuas referências visuais (capturas de ecrã, rascunhos, links ou descrição da direção visual) e deixa o agente correr `design-system-extractor`.
4. Abre `design-preview.html` no browser (ignorado automaticamente no `.gitignore`), revê `DESIGN.md` e aprova ou pede ajustes.
5. Descreve as funcionalidades e ecrãs pretendidos para gerar e aprovar `DESIGN_PLAN.md`.
6. Avança fatia a fatia: cada ecrã passa por `ui-visual-audit` e `verify-before-done`.

---

## Exemplos de Prompts por Fase

- **Fase 1 (Sistema Visual):** *"Aqui estão 3 capturas de referência e a ideia da minha app de finanças pessoais. Extrai o sistema visual para `DESIGN.md` e gera o `design-preview.html`."*
- **Fase 2 (Plano de Ecrãs):** *"`DESIGN.md` aprovado. Agora cria o `DESIGN_PLAN.md` para uma app em Next.js + Tailwind com Dashboard, Transações, Orçamentos e Definições."*
- **Fase 3 (Fatia Visual):** *"`DESIGN_PLAN.md` aprovado. Implementa o Marco 0 (tokens e componentes primitivos) e valida antes de avançar."*
- **Troca de Assistente:** *"Gera um handoff para eu continuar o Marco 2 no GitHub Copilot."*

---

## Compatibilidade Antigravity ↔ GitHub Copilot

- **Regras e skills:** Ambos carregam `AGENTS.md` e `.agents/skills/*/SKILL.md` diretamente.
- **Auditoria visual (`ui-visual-audit`):** Quando há browser/preview disponível (ex.: Antigravity), valida visualmente em 3 viewports; sem browser (ex.: GitHub Copilot em modo editor ou apps Mobile sem preview web), executa a auditoria estática estruturada sobre tokens, layout, estados e acessibilidade.
