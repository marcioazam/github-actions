# Contributing Guide

Thank you for contributing to this GitHub Actions template repository!

## Prerequisites

- Git 2.40+
- GitHub CLI (`gh`) 2.40+
- [actionlint](https://github.com/rhysd/actionlint) for workflow validation
- [act](https://github.com/nektos/act) for local testing (optional)

## Workflow

1. Fork and create a feature branch: `feat/`, `fix/`, `docs/`, `ci/`
2. Follow [Conventional Commits](https://www.conventionalcommits.org/)
3. Validate with `actionlint .github/workflows/*.yml`
4. Open PR against `main` using the PR template

## Commit Convention

```
<type>(<scope>): <description>
```

Types: `feat`, `fix`, `docs`, `ci`, `chore`, `refactor`, `test`, `perf`
Scopes: `workflow`, `action`, `security`, `release`, `deploy`, `bot`, `template`

## YAML Style Guide

- 2-space indentation, explicit `permissions` block (least privilege)
- Pin all actions to commit SHA, add `timeout-minutes` to every job
- Use `step-security/harden-runner` on every job
- Use `$GITHUB_OUTPUT` and `$GITHUB_STEP_SUMMARY` (never deprecated commands)

## Adding Workflows/Actions

1. Create in `.github/workflows/` or `.github/actions/<name>/`
2. Use `on: workflow_call` for reusable workflows
3. Update README.md with documentation
4. Test with `act` or create a test caller workflow

## Security

- Never hardcode secrets, use OIDC for cloud auth
- Report vulnerabilities via [SECURITY.md](.github/SECURITY.md)

## License

Contributions licensed under [MIT](LICENSE).
