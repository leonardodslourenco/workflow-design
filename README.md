# Workflow de Design e UI — Template Base

Template reutilizável para projetos pessoais e de produto focados em **Design e UI** (Web e Mobile), compatível com **Google Antigravity** e **GitHub Copilot** através de `AGENTS.md` e `.agents/skills/` (sem duplicação de instruções).

---

## Fluxo de Trabalho

```text
1. Marca / URL / referências visuais / ideia
        │
        ▼  [design-system-extractor]
2. DESIGN.md + assets reais + design-preview.html (mini-Hero + tokens)
        │  ──▶ Aprovação explícita
        ▼  [design-planner]  (Modo Website/Landing ou Modo App/Dashboard)
3. DESIGN_PLAN.md (secções/ecrãs, componentes, fatias - [ ])
        │  ──▶ Aprovação explícita
        ▼  [ui-builder]      (implementação por fatia com craft visual)
4. Cada fatia / marco de UI concluído
        ├──▶  [ui-visual-audit]    (craft/composição, tokens, layout, estados, a11y)
        └──▶  [verify-before-done] (build, lint, testes, atualizar DESIGN_PLAN.md, commit local)
```

---

## Catálogo de Skills (`.agents/skills/`)

| Skill | Quando é ativada | Resultado principal |
| :--- | :--- | :--- |
| `design-system-extractor` | Ao enviar referências visuais, marca/URL ou descrição de tema | Pesquisa a marca (ou pergunta contexto), cria `DESIGN.md` + `design-preview.html` com mini-Hero real e aguarda aprovação |
| `design-planner` | Após `DESIGN.md` aprovado, para estruturar o projeto | Cria `DESIGN_PLAN.md` adaptado a **Website/Landing** ou **App/Dashboard** com fatias `- [ ]` |
| `ui-builder` | Ao implementar cada fatia visual de `DESIGN_PLAN.md` | Traduz `DESIGN.md` em UI real com hierarquia, ritmo visual, assets reais e animações cuidadas |
| `ui-visual-audit` | Ao fechar cada ecrã/secção (antes de `verify-before-done`) | Valida composição/craft visual, carregamento de media, tokens, responsividade, estados e a11y |
| `verify-before-done` | No fecho de cada marco ou fatia entregável | Corre build/typecheck/lint/testes de Web/Mobile, marca `[x]` em `DESIGN_PLAN.md` e cria commit local |
| `codebase-onboarding` | Ao abrir um repositório existente com código | Mapeia stack, tokens, fontes, animações, assets e comandos reais para `AGENTS.md` |
| `diagnosing-bugs` | Ao investigar bugs de UI (layout, consola, hydration, assets) ou lógica | Reprodução determinística, causa raiz, correção mínima e verificação |
| `handoff` | A pedido explícito ao mudar de sessão ou assistente | Resumo conciso de passagem de contexto (ex.: Antigravity ↔ GitHub Copilot) |

---

## Como Arrancar um Novo Projeto

1. **Copia** (não movas) `AGENTS.md`, `.gitignore` e a pasta `.agents/` para o novo repositório.
2. Preenche a secção **Contexto Específico do Projeto** em `AGENTS.md` (ou deixa o agente sugerir os valores na Fase 1).
3. Envia a tua ideia, o nome/URL da marca ou capturas de referência — o agente corre `design-system-extractor` e gera `DESIGN.md` + `design-preview.html` (ignorado no Git).
4. Abre `design-preview.html` no browser para avaliar o **mini-Hero real**, a paleta, a tipografia e os componentes; aprova ou pede ajustes.
5. Aprova `DESIGN_PLAN.md` e avança fatia a fatia com `ui-builder` → `ui-visual-audit` → `verify-before-done`.

---

## Compatibilidade Antigravity ↔ GitHub Copilot

- **Regras e skills:** Ambos leem `AGENTS.md` e `.agents/skills/*/SKILL.md` diretamente.
- **Pesquisa visual e auditoria:** No **Antigravity** (com browser e gerador de imagens), o agente abre sites reais para extrair identidade, gera/valida media e audita em 3 viewports com screenshots reais; no **GitHub Copilot** (ou sem browser), pede assets/contexto quando necessário e executa auditoria estática declarada sobre tokens, layout, estados e a11y.
