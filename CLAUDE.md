# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

---

## Repository Status

This repository is currently **empty** — no source code, dependencies, tests, or CI/CD configuration exist yet. This CLAUDE.md was created as the first commit to establish baseline conventions for AI-assisted development.

When the project is bootstrapped, update each section below to reflect the actual stack and conventions.

---

## Development Branch

All development work should be committed to the designated feature branch and pushed to origin. Do not push directly to `main` without explicit permission.

---

## Project Overview

> **TODO:** Replace this section once the project is initialized.
>
> Describe what this project does, its primary language/framework, and its intended audience or use case.

---

## Repository Structure

> **TODO:** Update once source files exist.

Expected layout (update as the project grows):

```
/
├── CLAUDE.md          # This file
├── README.md          # Human-facing project documentation
├── src/               # Application source code
├── tests/             # Test suite
├── docs/              # Additional documentation
└── .github/
    └── workflows/     # CI/CD pipelines
```

---

## Getting Started

> **TODO:** Fill in setup steps once the project stack is chosen.

Typical setup pattern (adjust for actual toolchain):

```bash
# Install dependencies
<package-manager install>

# Run tests
<test command>

# Start development server / build
<dev/build command>
```

---

## Development Workflow

1. **Branch:** Work on the designated branch (see session instructions or repo settings).
2. **Small commits:** Prefer small, focused commits with clear messages.
3. **Test before commit:** Run the test suite before committing.
4. **No force-push to main:** Never `git push --force` to `main`/`master`.

### Commit Message Style

Use concise imperative-mood subject lines:

```
Add user authentication endpoint
Fix null pointer in payment processor
Refactor database connection pooling
```

---

## Code Conventions

> **TODO:** Update once a language and linter/formatter are chosen.

- Follow the style enforced by the project's linter/formatter (e.g., ESLint + Prettier, Black, rustfmt).
- Do not add comments unless the logic is non-obvious.
- Do not add docstrings or type annotations to code you did not change.
- Avoid speculative abstractions — write code for the current requirement, not hypothetical future ones.
- Validate input at system boundaries only (user input, external APIs); trust internal code.

---

## Testing

> **TODO:** Update once a test framework is chosen.

- Write tests for new functionality.
- Do not modify tests to make them pass; fix the underlying code instead.
- All tests must pass before pushing.

---

## AI Assistant Guidelines

When working in this repository, Claude (and other AI assistants) should:

1. **Read before editing:** Always read a file before modifying it.
2. **Minimal changes:** Only change what is necessary to fulfill the request. Do not refactor surrounding code, add extra error handling, or introduce new abstractions unless asked.
3. **No speculative features:** Do not add functionality beyond what was explicitly requested.
4. **Preserve conventions:** Match the existing code style, naming conventions, and file organization.
5. **Security:** Never introduce command injection, SQL injection, XSS, or other OWASP Top 10 vulnerabilities.
6. **Confirm destructive actions:** Ask before deleting files, dropping data, force-pushing, or any action that is hard to reverse.
7. **Update this file:** When the project stack or conventions are established, update the relevant sections of this CLAUDE.md to keep it accurate.

---

## CI/CD

> **TODO:** Describe CI/CD pipelines once `.github/workflows/` is configured.

---

## Environment Variables / Secrets

> **TODO:** List required environment variables once the project is initialized.

Never commit secrets, API keys, or credentials. Use `.env` files (gitignored) or a secrets manager.
