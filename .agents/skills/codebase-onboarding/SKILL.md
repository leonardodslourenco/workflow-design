---
name: codebase-onboarding
description: >-
  Mapeia uma base de código existente (arquitetura, pontos de entrada, stack,
  sistema de estilos/tokens, convenções e comandos reais de build/testes) e
  sugere o preenchimento de AGENTS.md. Ativar quando o utilizador abrir um
  repositório existente ou pedir para compreender o projeto; NÃO ativar em
  repositórios vazios criados do zero nem para edições ou bugs pontuais.
---

# Codebase Onboarding

Analisa sistematicamente um repositório já existente para construir um mapa mental fiável antes de planear ou alterar qualquer código.

## Passos Obrigatórios

### 1. Reconhecimento estrutural

Inspecionar o repositório sem ler ficheiros gerados ou dependências (`node_modules/`, `.git/`, `venv/`, `.venv/`, `dist/`, `build/`, `target/`, `__pycache__/`):

1. Listar a árvore de diretórios de topo (2 a 3 níveis) e identificar a organização do projeto.
2. Ler os manifestos e ficheiros de configuração existentes (`package.json`, `pubspec.yaml`, `pyproject.toml`, `tailwind.config.*`, `tsconfig.json`, `Makefile`, `Dockerfile`, `.env.example`, `.gitignore`).
3. Consultar o histórico recente (`git log -n 10 --oneline`) para perceber o ritmo e as convenções do repositório.

### 2. Mapear arquitetura e pontos de entrada

Identificar e documentar brevemente:

- **Pontos de entrada (entrypoints):** ficheiros principais de arranque (ex.: `main.*`, `app.*`, `index.*`, `cmd/`, `src/`).
- **Módulos e fluxo de dados:** responsabilidade de cada pasta/camada principal e como os dados fluem entre elas.
- **Sistema visual e estilos existentes:** biblioteca de componentes/ícones, ficheiros de tema, variáveis CSS, configuração Tailwind ou tokens já presentes (para alinhar com `DESIGN.md`).
- **Estado, persistência e ambiente:** base de dados, APIs ou variáveis de ambiente necessárias (sem nunca expor valores de `.env` reais).
- **Suite de testes existente:** framework usada, localização dos testes e nível de cobertura aparente.

### 3. Confirmar comandos e convenções reais

- Extrair os comandos exatos de **instalação, build, execução, linter e testes** a partir dos manifestos reais (nunca inventar comandos).
- Registar convenções já presentes no código (estrutura de imports, estilo de nomes, tratamento de erros, organização de testes) para manter consistência nas alterações futuras.

### 4. Propor atualização de `AGENTS.md` (sem escrever código)

- **Não alterar nem gerar código de aplicação** durante o onboarding.
- Se `AGENTS.md` tiver campos `[PREENCHER POR PROJETO]`, propor os valores exatos detetados no repositório (plataforma/stack de UI, sistema de estilos, bibliotecas de UI/ícones e comandos de dev/build/lint/testes) e perguntar ao utilizador se pretende aplicá-los.
- Recordar o gate de `AGENTS.md`: caso ainda não existam `DESIGN.md` e `DESIGN_PLAN.md` aprovados, sugerir avançar com `design-system-extractor` (ou extrair o sistema visual a partir da UI já existente) antes de implementar novas fatias.

### 5. Apresentar resumo de onboarding

Entregar um guia conciso em Markdown contendo:

- **Stack e versão detetadas;**
- **Mapa de pastas e arquitetura** (responsabilidade de cada diretório principal);
- **Pontos de entrada e fluxo principal;**
- **Comandos verificados** (instalar, correr, testar, lint);
- **Pontos de atenção:** lacunas evidentes (ex.: falta de testes, `.env` fora do `.gitignore`, código legado sensível) e proposta de preenchimento para `AGENTS.md`.
