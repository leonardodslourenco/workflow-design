# Regras Permanentes do Repositório

Estas regras aplicam-se a todos os turnos neste repositório.

## Idioma e Convenções

- **Comunicação:** Responder sempre ao utilizador em **Português de Portugal (PT-PT)**.
- **Código e Git:** Escrever código-fonte, nomes de ficheiros, tokens, variáveis, funções, componentes, comentários técnicos e mensagens de commit em **Inglês**, salvo indicação explícita em contrário.

## Processo e Gates de Aprovação

- **Gate antes de código de aplicação:** Nunca escrever código de aplicação antes de existir um `DESIGN.md` (+ `design-preview.html` local com pré-visualização visual real) **explicitamente aprovado pelo utilizador**.
- **Gate de planeamento (adaptado à escala):**
  - **Apps multi-ecrã / produtos complexos:** após `DESIGN.md` aprovado, criar e aprovar `DESIGN_PLAN.md` antes de implementar o Marco 0.
  - **Websites / Landing pages simples (1–2 páginas):** `DESIGN_PLAN.md` deve manter-se enxuto (mapa de secções e fatias), podendo ser aprovado em conjunto ou de forma rápida antes do código.
- **Fluxo de trabalho com skills:**
  0. *(Opcional)* Se o projeto já tiver código existente, usar primeiro `codebase-onboarding`.
  1. Referências visuais, marca/URL ou ideia de tema → `design-system-extractor` (`DESIGN.md` + `design-preview.html`).
  2. Estrutura de secções, ecrãs, componentes e fatias → `design-planner` (`DESIGN_PLAN.md`).
  3. Implementação de cada fatia visual → `ui-builder`.
  4. Fecho de cada ecrã ou marco de UI → `ui-visual-audit` e, de seguida, `verify-before-done`.

## Fidelidade e Craft Visual

- **Fonte única de verdade:** Utilizar apenas os tokens definidos em `DESIGN.md` (cores, tipografia, espaçamentos, raios, sombras e movimento); evitar valores arbitrários soltos no código.
- **Evolução controlada:** Se durante a implementação faltar um token ou padrão visual, atualizar primeiro `DESIGN.md` (com aprovação do utilizador) em vez de introduzir valores arbitrários no código.
- **Regras Do / Don't e estilo de media:** Cumprir as diretrizes de `DESIGN.md` e adequar os assets ao tema (fotografia/logótipo real ou imagens geradas em temas fotográficos; ilustrações apenas quando o tema for ilustrativo).
- **Estados no sítio certo:** Aplicar `default`, `hover`/`focus-visible` e `disabled` em todos os controlos interativos; implementar `loading`, `empty` e `error` em vistas/componentes com **dados assíncronos ou formulários** (sem estados artificiais em secções estáticas).

## Segurança e Boas Práticas

- **Zero segredos hardcoded:** Nunca incluir passwords, tokens, chaves API ou credenciais no código-fonte ou em ficheiros versionados.
- **Gestão de ambiente e temporários:** Nunca commitar `.env*` reais nem artefactos locais como `design-preview.html`. Garantir que constam no `.gitignore` e fornecer `.env.example` sem valores sensíveis quando necessário.
- **Validação de inputs:** Validar e sanitizar sempre inputs externos ou de utilizador (formulários, URLs, pedidos HTTP, ficheiros) e tratar erros de forma explícita.

## Controlo de Alterações

- **Limite de impacto fora do plano:** Antes de criar, editar ou apagar **mais de 3 ficheiros em simultâneo fora de uma fatia já aprovada em `DESIGN_PLAN.md`** (ex.: refatorizações amplas ou correções inesperadas), apresentar um plano curto e aguardar confirmação. O Marco 0 e as fatias/ecrãs já aprovados no plano avançam sem travões artificiais.
- **Foco no escopo:** Limitar as alterações à fatia visual ou tarefa pedida; evitar refatorizações paralelas não solicitadas.

## Fluxo Git (Branches e PRs)

- **Nunca desenvolver em `main`/`master`:** Criar sempre uma branch dedicada a partir de `main` atualizado (`feat/<nome>`, `fix/<nome>`, `refactor/<nome>`, `docs/<nome>`); o setup inicial (`AGENTS.md`, `DESIGN.md` e `DESIGN_PLAN.md`) deve ficar em `docs/project-setup` antes do primeiro código.
- **Ritmo de entrega:** 1 branch + 1 PR por fatia visual ou marco, com commits locais atómicos em Inglês (Conventional Commits).
- **Zero automação remota sem confirmação:** Nunca executar `git push` nem `gh pr create` automaticamente — apresentar primeiro o resumo e pedir confirmação explícita do utilizador.

## Contexto Específico do Projeto

> Preencher os campos abaixo antes de iniciar a implementação do projeto.

- **Nome e Tipo do Projeto (ex.: Website Institucional, Landing Page, Web App, Mobile App):** `[PREENCHER POR PROJETO]`
- **Plataforma e Stack de UI (ex.: Vite + React, Next.js, Astro, Vue, Flutter, React Native):** `[PREENCHER POR PROJETO]`
- **Sistema de Estilos / Tokens (ex.: Tailwind CSS, CSS Variables, ThemeData, StyleSheet):** `[PREENCHER POR PROJETO]`
- **Bibliotecas de UI, Ícones e Animação (ex.: Lucide, Motion/Framer Motion, GSAP):** `[PREENCHER POR PROJETO]`
- **Alvos de Ecrã / Breakpoints Principais (ex.: Mobile-first 375px / 768px / 1280px):** `[PREENCHER POR PROJETO]`
- **Comandos de Dev, Build, Lint e Testes:** `[PREENCHER POR PROJETO]`
- **Restrições Adicionais do Produto (temas light/dark, acessibilidade, performance, idiomas):** `[PREENCHER POR PROJETO]`
