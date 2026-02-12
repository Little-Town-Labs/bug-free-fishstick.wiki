# Contributing

Thank you for your interest in contributing to RFP Automator.

---

## Development Workflow

1. Fork the repository and create a feature branch from `main`
2. Follow the setup steps in [[Getting Started]]
3. Make your changes with tests
4. Open a pull request against `main`

---

## Code Standards

- **TypeScript strict mode** — no implicit `any`, all types explicit
- **Tests required** — every feature needs unit tests; integration tests for API routes
- **Conventional Commits** — prefix with `feat:`, `fix:`, `refactor:`, `test:`, `chore:`, `docs:`
- **No secrets in commits** — use `.env.local` which is gitignored

---

## Running the Test Suite

```bash
npm test              # unit + integration (Vitest)
npm run type-check    # TypeScript
npm run lint:check    # ESLint
```

All three must pass before opening a PR.

---

## Branch Naming

```
feat/short-description
fix/issue-description
chore/task-name
```

---

## Reporting Issues

Please open a GitHub Issue with:
- Steps to reproduce
- Expected vs actual behavior
- Environment (Node version, browser if relevant)

---

## Security

If you find a security vulnerability, **do not open a public issue**. Please report it privately via GitHub's security advisory feature.
