# Minerva-Scholar — `.github`

Repositório central da organização **Minerva-Scholar** para automações compartilhadas (GitHub Actions Reusable Workflows).

## Onde fica cada coisa

- `.github/workflows/` — workflows reutilizáveis (`workflow_call`) consumidos pelos microsserviços e bibliotecas.
- `.github/PULL_REQUEST_TEMPLATE.md` — template padrão de Pull Request herdado automaticamente pelos repositórios da organização.

> **Nota:** caso este repositório seja privado, habilite o acesso interno em *Settings → Actions → General → Access → Accessible from repositories in the 'Minerva-Scholar' organization*.

---

## Como consumir em um microsserviço Java

### 1. CI e validação de título de PR (`.github/workflows/ci.yml`)

```yaml
name: CI

on:
  push:
    branches: [develop]
  pull_request:
    branches: [develop, main]
    types: [opened, edited, synchronize, reopened]

concurrency:
  group: ci-${{ github.event_name }}-${{ github.head_ref || github.ref_name }}
  cancel-in-progress: true

jobs:
  pr-title:
    if: github.event_name == 'pull_request'
    uses: Minerva-Scholar/.github/.github/workflows/pr-title-lint.yml@main

  verify:
    if: github.event_name == 'push' || !(github.base_ref == 'main' && github.head_ref == 'develop')
    uses: Minerva-Scholar/.github/.github/workflows/java-service-ci.yml@main
```

### 2. Release e publicação no GHCR (`.github/workflows/release.yml`)

```yaml
name: Release

on:
  pull_request:
    branches: [main]
    types: [closed]

permissions:
  contents: write
  packages: write

jobs:
  release:
    if: github.event.pull_request.merged == true
    uses: Minerva-Scholar/.github/.github/workflows/java-service-release.yml@main
```

> **Documentação completa:** consulte os padrões de [Gitflow e PRs](https://minerva-scholar.github.io/platform-docs/contributing/gitflow/) e [CI/CD](https://minerva-scholar.github.io/platform-docs/devops/ci-cd/).

---

## Como consumir em projetos Web (Angular + `pnpm`)

- **Bibliotecas npm (`web-ui`, `web-contracts`):** `web-library-ci.yml@main` e `web-library-release.yml@main` (publicação no GitHub Packages sob o escopo `@minerva-scholar`).
- **Aplicações executáveis (`web-shell`, `<modulo>-web`):** `web-app-ci.yml@main` e `web-app-release.yml@main` (build, testes, validação/publicação de imagem Docker no GHCR com segredo BuildKit `npmrc` para acesso ao registry `@minerva-scholar`).
