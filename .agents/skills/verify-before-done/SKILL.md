---
name: verify-before-done
description: >-
  Confirma a passagem de ui-visual-audit em marcos de UI, deteta e executa os
  comandos reais de build, type-check, linter e testes (Web e Mobile), corrige
  erros, atualiza DESIGN_PLAN.md, garante branch dedicada com commit local de
  checkpoint e propõe push/PR após confirmação. Ativar ao concluir um marco ou
  fatia entregável; NÃO ativar durante planeamento inicial, extração de
  DESIGN.md ou micro-ajustes intermédios a meio de uma fatia.
---

# Verify Before Done

Garante que cada marco ou fatia entregável fica validado visual e tecnicamente antes de ser dado por concluído.

## Passos Obrigatórios

### 1. Confirmar auditoria visual e detetar comandos de UI/Mobile

- Se a etapa incluiu alterações de interface, confirmar que `ui-visual-audit` passou com veredito `Aprovado` (caso contrário, executá-la primeiro).
- Ler a secção de contexto em `AGENTS.md` e os manifestos do repositório para identificar os comandos reais de **build/type-check**, **linter** e **testes**:

| Indicador no Repositório | Build / Type-check | Linter | Testes |
| :--- | :--- | :--- | :--- |
| `package.json` (Vite/Next/Astro/Vue/Svelte/RN) | `npm run build` / `npx tsc --noEmit` | `npm run lint` / `biome check` | `npm test` / `npx playwright test` |
| `pubspec.yaml` (Flutter/Dart) | `flutter build` / `dart analyze` | `flutter analyze` | `flutter test` |
| HTML/CSS/JS estático (sem bundler) | Validação de assets/links e consola | ESLint/Stylelint (se configurado) | Inspeção no browser (`ui-visual-audit`) |

- Confirmar sempre os scripts realmente existentes (ex.: `scripts` em `package.json`) — nunca inventar comandos.
- Se não houver linter ou suite de testes configurada, indicar explicitamente essa lacuna no resumo final.

### 2. Executar e corrigir erros ou avisos

1. Correr os comandos detetados pela ordem: **type-check/build → linter → testes**.
2. Se existir qualquer erro de compilação, tipagem, lint ou teste falhado:
   - Diagnosticar a causa raiz (nunca silenciar regras nem apagar testes para forçar sucesso);
   - Corrigir o código (pedir confirmação prévia se a correção exigir alterar mais de 3 ficheiros fora da fatia aprovada, conforme `AGENTS.md`);
   - **Reexecutar toda a verificação** até passar sem erros.
3. Não declarar o marco concluído enquanto alguma verificação estiver a falhar.

### 3. Atualizar `DESIGN_PLAN.md`

- Abrir `DESIGN_PLAN.md` na raiz (se existir).
- Marcar `- [x]` **apenas** nas fatias totalmente implementadas e confirmadas nesta etapa; manter itens parciais como `- [ ]`.

### 4. Garantir branch dedicada e criar commit local de checkpoint

- Se o projeto estiver num repositório Git e existirem alterações prontas:
  1. Verificar a branch atual (`git branch --show-current`): **nunca** commitar diretamente em `main`/`master`; se estiver numa delas, criar primeiro uma branch dedicada (`feat/<nome>`, `fix/<nome>`, `refactor/<nome>` ou `docs/<nome>`).
  2. Inspecionar `git status` e fazer `git add` apenas dos ficheiros da etapa e de `DESIGN_PLAN.md` (**nunca** incluir `.env*`, `design-preview.html`, segredos ou ficheiros temporários).
  3. Criar um commit local em Inglês usando Conventional Commits (`feat: ...`, `fix: ...`, `style: ...`, `refactor: ...`).
  4. **Nunca** executar `git push` nem `gh pr create` automaticamente; aguardar confirmação explícita do utilizador.

### 5. Apresentar resumo curto e propor push/PR

- **Ficheiros alterados:** lista breve dos ficheiros criados ou modificados.
- **Verificações executadas:** estado de `ui-visual-audit` e comandos corridos com resultado real (ex.: `tsc` OK, build OK, 0 erros de lint, `8/8` testes passados).
- **Progresso no plano:** itens marcados `[x]` em `DESIGN_PLAN.md`.
- **Branch e commit local:** nome da branch, hash curto e mensagem do commit criado.
- **Proposta de PR:** sugerir o título do PR e perguntar explicitamente ao utilizador se pode executar `git push -u origin <branch>` e `gh pr create --base main`.
