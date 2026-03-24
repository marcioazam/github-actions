# GitHub Actions — State of the Art Template (2026)

> Production-ready, reusable GitHub Actions workflows, composite actions, and automation configurations following 2026 best practices.

[![CI](https://github.com/<owner>/<repo>/actions/workflows/on-push.yml/badge.svg)](https://github.com/<owner>/<repo>/actions/workflows/on-push.yml)
[![Security](https://github.com/<owner>/<repo>/actions/workflows/security.yml/badge.svg)](https://github.com/<owner>/<repo>/actions/workflows/security.yml)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/<owner>/<repo>/badge)](https://securityscorecards.dev/viewer/?uri=github.com/<owner>/<repo>)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Features

### Reusable Workflows

| Workflow                                         | Purpose                                                   | Trigger         |
| ------------------------------------------------ | --------------------------------------------------------- | --------------- |
| [`ci.yml`](.github/workflows/ci.yml)             | Lint, test, build with multi-language matrix              | `workflow_call` |
| [`security.yml`](.github/workflows/security.yml) | CodeQL, dependency review, SBOM, SLSA, secrets scan       | `workflow_call` |
| [`release.yml`](.github/workflows/release.yml)   | Semantic versioning, changelog, publish (npm/PyPI/Docker) | `workflow_call` |
| [`deploy.yml`](.github/workflows/deploy.yml)     | Multi-cloud deploy (AWS/Azure/GCP/K8s) with OIDC          | `workflow_call` |

### Caller Workflows

| Workflow                                               | Purpose                                   | Trigger                |
| ------------------------------------------------------ | ----------------------------------------- | ---------------------- |
| [`on-push.yml`](.github/workflows/on-push.yml)         | CI + security on push/PR                  | `push`, `pull_request` |
| [`on-pr.yml`](.github/workflows/on-pr.yml)             | PR automation (labels, reviewers, checks) | `pull_request`         |
| [`on-release.yml`](.github/workflows/on-release.yml)   | Full release + deploy pipeline            | `push: tags: v*`       |
| [`on-schedule.yml`](.github/workflows/on-schedule.yml) | Weekly security scans + maintenance       | `schedule`             |

### Composite Actions

| Action                                          | Purpose                                                    |
| ----------------------------------------------- | ---------------------------------------------------------- |
| [`setup-node`](.github/actions/setup-node/)     | Node.js setup with auto-detected package manager + caching |
| [`setup-python`](.github/actions/setup-python/) | Python setup with uv/poetry/pip + virtualenv + caching     |
| [`docker-build`](.github/actions/docker-build/) | Multi-arch Docker build + push + signing + SBOM            |
| [`cache-deps`](.github/actions/cache-deps/)     | Universal dependency caching (auto-detects from lockfiles) |
| [`notify`](.github/actions/notify/)             | Slack / Discord / Teams notifications                      |

### Bot & Automation Configs

| Config                                                             | Purpose                                      |
| ------------------------------------------------------------------ | -------------------------------------------- |
| [`dependabot.yml`](.github/dependabot.yml)                         | Automated dependency updates (10 ecosystems) |
| [`renovate.json5`](.github/renovate.json5)                         | Advanced dependency management with grouping |
| [`release-please-config.json`](.github/release-please-config.json) | Conventional commit-based releases           |
| [`labels.yml`](.github/labels.yml)                                 | Comprehensive label taxonomy                 |
| [`labeler.yml`](.github/labeler.yml)                               | Path-based auto-labeling                     |
| [`stale.yml`](.github/stale.yml)                                   | Stale issue/PR management                    |
| [`auto-merge.yml`](.github/auto-merge.yml)                         | Auto-merge rules for bots                    |
| [`CODEOWNERS`](.github/CODEOWNERS)                                 | Code ownership definitions                   |

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    Caller Workflows                       │
│  on-push.yml │ on-pr.yml │ on-release.yml │ on-schedule  │
└──────┬───────┴─────┬─────┴───────┬───────┴──────┬───────┘
       │             │             │              │
       ▼             ▼             ▼              ▼
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐
│  ci.yml  │  │security  │  │release   │  │  deploy.yml  │
│          │  │  .yml    │  │  .yml    │  │              │
│ • lint   │  │ • CodeQL │  │ • semver │  │ • AWS (OIDC) │
│ • test   │  │ • SBOM   │  │ • CHANGE │  │ • Azure      │
│ • build  │  │ • SLSA   │  │ • npm    │  │ • GCP        │
│ • matrix │  │ • trivy  │  │ • PyPI   │  │ • K8s/Helm   │
└────┬─────┘  │ • secret │  │ • Docker │  │ • rollback   │
     │        │ • score  │  │ • sign   │  └──────────────┘
     │        └──────────┘  └──────────┘
     ▼
┌──────────────── Composite Actions ─────────────────┐
│ setup-node │ setup-python │ docker-build │ cache    │
│            │              │              │ notify   │
└────────────────────────────────────────────────────┘
```

## Security Stack

Every workflow includes these security measures:

- **`step-security/harden-runner`** — Runtime security monitoring on every job
- **Minimum permissions** — `permissions: read-all` default, elevated per-job only
- **Action pinning** — All third-party actions pinned to commit SHA
- **OIDC authentication** — Keyless cloud auth (no long-lived secrets)
- **SLSA provenance** — Build attestation with `actions/attest-build-provenance`
- **Sigstore signing** — Artifact and container signing with cosign
- **SBOM generation** — CycloneDX/SPDX with `anchore/sbom-action`
- **CodeQL scanning** — Semantic code analysis
- **Dependency review** — CVE checks on every PR
- **Secret scanning** — TruffleHog + gitleaks in CI
- **OpenSSF Scorecard** — Repository security health checks

## Quick Start

### 1. Copy to your repository

```bash
# Clone this template
git clone https://github.com/<owner>/github-actions-template.git
cp -r github-actions-template/.github your-project/.github
cp github-actions-template/.editorconfig your-project/
```

### 2. Configure secrets

Set up these repository secrets (Settings > Secrets and variables > Actions):

| Secret              | Required          | Purpose                                    |
| ------------------- | ----------------- | ------------------------------------------ |
| `CODECOV_TOKEN`     | For coverage      | Codecov upload token                       |
| `SLACK_WEBHOOK_URL` | For notifications | Slack incoming webhook                     |
| `NPM_TOKEN`         | For npm publish   | npm automation token                       |
| `PYPI_TOKEN`        | For PyPI publish  | PyPI API token (or use trusted publishers) |
| `DOCKER_USERNAME`   | For DockerHub     | DockerHub username                         |
| `DOCKER_PASSWORD`   | For DockerHub     | DockerHub access token                     |

### 3. Configure OIDC for cloud providers

For keyless deployment (recommended over static credentials):

- **AWS**: [Configure OIDC provider](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
- **Azure**: [Configure federated credentials](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-azure)
- **GCP**: [Configure Workload Identity Federation](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-google-cloud-platform)

### 4. Configure environments

Set up environments in Settings > Environments:

| Environment   | Protection Rules                                                              |
| ------------- | ----------------------------------------------------------------------------- |
| `development` | None                                                                          |
| `staging`     | Required reviewers (1)                                                        |
| `production`  | Required reviewers (2), wait timer (10 min), branch restriction (`main` only) |

### 5. Enable GitHub features

- **Settings > Code security**: Enable Dependabot alerts, Dependabot security updates, secret scanning
- **Settings > Branches**: Configure branch protection for `main`
- **Settings > Actions > General**: Set workflow permissions to "Read repository contents and packages" (default)

## Customization

### Using reusable workflows from another repo

```yaml
# your-project/.github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  ci:
    uses: your-org/github-actions-template/.github/workflows/ci.yml@main
    with:
      node-version: "22"
      enable-lint: true
      enable-test: true
      enable-build: true
    secrets: inherit
```

### Calling composite actions

```yaml
steps:
  - uses: your-org/github-actions-template/.github/actions/setup-node@main
    with:
      node-version: "22"
      package-manager: pnpm

  - uses: your-org/github-actions-template/.github/actions/notify@main
    if: failure()
    with:
      status: failure
      slack-webhook-url: ${{ secrets.SLACK_WEBHOOK_URL }}
```

### Choosing between Dependabot and Renovate

| Feature          | Dependabot           | Renovate                   |
| ---------------- | -------------------- | -------------------------- |
| Setup complexity | Zero (GitHub-native) | Low (config file)          |
| PR grouping      | Basic                | Advanced                   |
| Dashboard        | None                 | Dependency Dashboard issue |
| Auto-merge       | Via workflow         | Built-in                   |
| Custom managers  | No                   | Yes (regex)                |
| Best for         | Simple repos         | Monorepos, complex deps    |

**Recommendation**: Use Dependabot for simple repos, Renovate for monorepos or complex dependency graphs. Both configs are provided — enable one and disable the other.

## File Structure

```
.github/
├── actions/
│   ├── cache-deps/action.yml      # Universal dependency caching
│   ├── docker-build/action.yml    # Multi-arch Docker build + sign
│   ├── notify/action.yml          # Slack/Discord/Teams notifications
│   ├── setup-node/action.yml      # Node.js setup + caching
│   └── setup-python/action.yml    # Python setup + caching
├── ISSUE_TEMPLATE/
│   ├── bug_report.yml             # Bug report form
│   ├── feature_request.yml        # Feature request form
│   └── config.yml                 # Issue template config
├── PULL_REQUEST_TEMPLATE/
│   └── default.md                 # PR template
├── workflows/
│   ├── ci.yml                     # Reusable CI pipeline
│   ├── deploy.yml                 # Reusable deploy pipeline
│   ├── on-pr.yml                  # PR automation
│   ├── on-push.yml                # Push/PR trigger
│   ├── on-release.yml             # Release trigger
│   ├── on-schedule.yml            # Scheduled maintenance
│   ├── release.yml                # Reusable release pipeline
│   └── security.yml               # Reusable security pipeline
├── auto-merge.yml                 # Auto-merge rules
├── CODEOWNERS                     # Code ownership
├── dependabot.yml                 # Dependabot config
├── FUNDING.yml                    # Sponsorship config
├── labels.yml                     # Label definitions
├── labeler.yml                    # Auto-labeling rules
├── release-please-config.json     # Release automation
├── .release-please-manifest.json  # Version manifest
├── renovate.json5                 # Renovate config
├── SECURITY.md                    # Security policy
└── stale.yml                      # Stale management
.editorconfig                      # Editor configuration
.gitignore                         # Git ignore patterns
CONTRIBUTING.md                    # Contributing guide
LICENSE                            # MIT License
README.md                         # This file
```

## Workflow Metrics

| Metric             | Target                       |
| ------------------ | ---------------------------- |
| CI pipeline time   | < 5 min (with caching)       |
| Security scan time | < 10 min                     |
| Release pipeline   | < 15 min (including signing) |
| Cache hit rate     | > 90%                        |
| Concurrency        | Cancel-in-progress on PRs    |

## Standards Compliance

- [x] **SLSA Level 3** — Build provenance with `actions/attest-build-provenance`
- [x] **OpenSSF Scorecard** — Automated security health checks
- [x] **CISA SBOM Mandate** — CycloneDX SBOM generation on every release
- [x] **SOC 2** — Environment protection rules as change management controls
- [x] **OWASP** — SAST (CodeQL), SCA (dependency-review), secret scanning
- [x] **Conventional Commits** — Enforced for automated versioning

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development workflow and guidelines.

## License

[MIT](LICENSE)
