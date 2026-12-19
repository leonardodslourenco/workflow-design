# Regras Permanentes do Repositório

Estas regras aplicam-se a todos os turnos neste repositório.

## Idioma e Convenções

- **Comunicação:** Responder sempre ao utilizador em **Português de Portugal (PT-PT)**.
- **Código e Git:** Escrever código-fonte, nomes de ficheiros, tokens, variáveis, funções, componentes, comentários técnicos e mensagens de commit em **Inglês**, salvo indicação explícita em contrário.

## Processo Obrigatório

- **Gate de design e planeamento:** Nunca escrever nem gerar código de aplicação antes de existirem `DESIGN.md` e `DESIGN_PLAN.md` na raiz do repositório, ambos **explicitamente aprovados pelo utilizador** por esta ordem:
  1. `DESIGN.md` (+ `design-preview.html` local para validação visual) aprovado;
  2. `DESIGN_PLAN.md` aprovado;
  3. Implementação incremental por fatias visuais.
- **Fluxo de trabalho com skills:**
  1. Ao receber capturas de ecrã de referência, rascunhos, links de inspiração ou descrição visual da ideia, usar `design-system-extractor`.
  2. Após `DESIGN.md` aprovado, usar `design-planner` para estruturar ecrãs, fluxos, componentes e ordem de implementação em `DESIGN_PLAN.md`.
  3. Ao concluir cada ecrã, componente composto ou fatia visual de UI, usar `ui-visual-audit` e, de seguida, `verify-before-done`.

## Fidelidade Visual e UI

- **Fonte única de verdade:** Utilizar apenas os tokens definidos em `DESIGN.md` (cores, tipografia, espaçamentos, raios, sombras e movimento); evitar valores arbitrários soltos no código.
- **Regras Do / Don't:** Cumprir rigorosamente as diretrizes explícitas de fazer/evitar definidas em `DESIGN.md`.
- **Estados obrigatórios:** Toda a vista ou componente interativo com dados deve contemplar os estados `default`, `hover`/`focus-visible`, `disabled`, `loading`, `empty` e `error`.

## Segurança e Boas Práticas

- **Zero segredos hardcoded:** Nunca incluir passwords, tokens, chaves API ou credenciais no código-fonte ou em ficheiros versionados.
- **Gestão de ambiente:** Nunca commitar ficheiros `.env` reais nem artefactos temporários como `design-preview.html`. Garantir que estão no `.gitignore` e fornecer `.env.example` apenas com chaves sem valores sensíveis quando necessário.
- **Validação de inputs:** Validar e sanitizar sempre todos os inputs externos ou de utilizador (formulários, URLs, pedidos HTTP, ficheiros, queries) e tratar erros de forma explícita.

## Controlo de Alterações

- **Limite de impacto:** Antes de criar, editar ou apagar **mais de 3 ficheiros em simultâneo**, apresentar um plano curto (ficheiros afetados e objetivo de cada alteração) e aguardar confirmação do utilizador.
- **Foco no escopo:** Limitar as alterações à fatia visual ou tarefa pedida; evitar refatorizações paralelas não solicitadas.

## Contexto Específico do Projeto

> Preencher os campos abaixo antes de iniciar a implementação do projeto.

- **Nome do Projeto / Produto:** `[PREENCHER POR PROJETO]`
- **Plataforma e Stack de UI (ex.: Next.js 15 + React, Vue 3, HTML/CSS, Flutter, React Native):** `[PREENCHER POR PROJETO]`
- **Sistema de Estilos / Tokens (ex.: Tailwind CSS, CSS Variables, ThemeData, StyleSheet):** `[PREENCHER POR PROJETO]`
- **Bibliotecas de UI e Ícones (permitidas / preferidas):** `[PREENCHER POR PROJETO]`
- **Alvos de Ecrã / Breakpoints Principais (ex.: Mobile-first 375px / 768px / 1280px):** `[PREENCHER POR PROJETO]`
- **Comandos de Dev, Build, Lint e Testes:** `[PREENCHER POR PROJETO]`
- **Restrições Adicionais do Produto (acessibilidade, performance, temas light/dark, suporte offline):** `[PREENCHER POR PROJETO]`
