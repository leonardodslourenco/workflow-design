---
name: codebase-onboarding
description: >-
  Mapeia um projeto de UI/produto existente (arquitetura, stack, sistema de
  estilos/tokens, fontes, bibliotecas de animação, pasta de assets e comandos
  reais de dev/build/testes) e sugere o preenchimento de AGENTS.md. Ativar ao
  abrir um repositório existente com código; NÃO ativar em repositórios vazios
  nem para edições ou bugs pontuais.
---

# Codebase Onboarding

Constrói um mapa técnico e visual fiável de um repositório existente antes de planear ou alterar qualquer interface.

## Passos Obrigatórios

### 1. Reconhecimento estrutural

Inspecionar o repositório sem ler dependências nem saídas de build (`node_modules/`, `.git/`, `.next/`, `dist/`, `build/`, `.dart_tool/`, `ios/Pods/`):

1. Listar a árvore de diretórios de topo (2 a 3 níveis) e identificar a organização de páginas/ecrãs, componentes, estilos e media.
2. Ler manifestos e configurações existentes (`package.json`, `pubspec.yaml`, `tsconfig.json`, `vite.config.*`, `next.config.*`, `tailwind.config.*`, `postcss.config.*`, `.env.example`, `.gitignore`).
3. Consultar o histórico recente (`git log -n 10 --oneline`) para perceber convenções e ritmo de commits.

### 2. Mapear arquitetura de UI, media e estado

Documentar brevemente:

- **Pontos de entrada e rotas:** entrypoints (`main.*`, `app/`, `pages/`, `router`) e principais ecrãs/secções já existentes.
- **Sistema visual e tokens:** Tailwind (`@theme`/config), variáveis CSS, ficheiros de tema (`ThemeData`, `StyleSheet`), fontes carregadas e biblioteca de componentes/ícones.
- **Animação e assets:** bibliotecas de movimento presentes (`motion`/`framer-motion`, `gsap`, `lottie`, animações CSS) e pasta real de imagens/logótipos (`public/`, `assets/`).
- **Dados, ambiente e testes:** integração com APIs/estado, variáveis de ambiente necessárias (sem expor `.env`) e framework de testes configurada.

### 3. Confirmar comandos reais

- Extrair os comandos exatos de **instalação, dev server, build, type-check, linter e testes** a partir dos manifestos reais (nunca inventar comandos).
- Registar convenções de código já adotadas (estrutura de componentes, nomenclatura, imports, padrões de CSS).

### 4. Propor preenchimento de `AGENTS.md` (sem escrever código)

- **Não alterar nem gerar código de aplicação** durante o onboarding.
- Propor os valores exatos detetados para os campos `[PREENCHER POR PROJETO]` em `AGENTS.md` e perguntar se o utilizador pretende aplicá-los.
- Recordar o fluxo de `AGENTS.md`: caso ainda não exista `DESIGN.md` aprovado, sugerir correr `design-system-extractor` (extraindo a identidade da UI/marca atual) antes de criar novas fatias.

### 5. Apresentar resumo conciso

Entregar em Markdown curto:
- **Stack, versões, fontes e libs de animação/UI detetadas;**
- **Mapa de pastas** (ecrãs, componentes, estilos e assets);
- **Comandos verificados** (instalar, dev, build, lint, testar);
- **Pontos de atenção:** lacunas evidentes (ex.: tokens inconsistentes, imagens sem otimização, falta de linter, `.env` fora do `.gitignore`) e proposta para `AGENTS.md`.
