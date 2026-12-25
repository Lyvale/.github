# Contributing to Lyvale

[简体中文](CONTRIBUTING.zh-CN.md)

Thank you for your interest in contributing to **Lyvale** repositories! These guidelines apply to all repositories under [`github.com/Lyvale`](https://github.com/Lyvale) unless a repository provides its own `CONTRIBUTING.md`.

## Ground Rules

1. **Zero built-in WebView / Electron**: Do not introduce WebView2, Chromium, Node.js, or bundled script runtimes into native apps.
2. **Respect upstream dependencies**: Keep vendored/upstream directories read-only. Report upstream defects to the upstream repository and wrap platform extensions in the designated internal crate/package.
3. **Minimal, focused changes**: Each Pull Request should solve one cohesive problem. Avoid unrelated reformatting or drive-by refactoring.
4. **Security & privacy first**: Never commit secrets, tokens, private keys, or real user data. Validate all external inputs and file paths.
5. **Licensing & attribution**: Retain `LICENSE` and `NOTICE` files when distributing or repackaging, and follow applicable trademark guidelines.

## Branch & Commit Conventions

- **Branch naming**: `<type>/<short-kebab-slug>` (or `<type>/<issue-id>-<short-slug>` when linked to an issue)
  - Allowed `type`: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `chore`, `ci`
  - Examples: `feat/12-clipboard-pin`, `fix/empty-filter`, `docs/update-roadmap`
- **Commit messages**: Follow [Conventional Commits](https://www.conventionalcommits.org/):
  ```text
  <type>(<optional scope>): <short imperative summary>

  <optional body explaining why>

  Fixes #123
  ```
- **One logical change per commit** where practical.

## Pull Request Process

1. Fork or branch from the repository's default branch (`main`).
2. Keep documentation and relative links in sync with your change.
3. Complete the Pull Request template honestly:
   - **Why & What**: motivation, summary, and linked issue (`Fixes #id` / `Refs #id`).
   - **Impact**: affected module, IPC/schema/permission boundaries.
   - **Verification**: explicitly distinguish **Actually ran & passed**, **Static check only**, and **Not verified (reason)**.
4. Ensure CI checks pass before requesting final review.

## Code & Testing Expectations

- Prefer compile-time checks, strict types, and lint rules over redundant tests.
- Keep pure logic (parsers, state machines, algorithms) decoupled from UI and heavy I/O so it remains fast to test.
- Write focused tests for high-risk boundaries:
  1. Data loss prevention (save, overwrite, encoding, rollback)
  2. Wrong-target protection (paths, tables, branches, environments)
  3. State corruption (state transitions, async races, parser edge cases)
  4. Crashes & deadlocks (bounds, deep nesting, leaks, cancellation)
  5. Security & contract boundaries (auth, injection, traversal, limits, OS differences)
- Do not leave `TODO` stubs, temporary debug logs, or swallowed errors.

## Documentation & Language

- Public governance and org-level documents are maintained in both **English** and **简体中文**.
- Code identifiers, CLI flags, and API names stay in English.
- Keep comments concise and neutral—explain *what* and *why*, not history.

## Questions?

See [SUPPORT.md](SUPPORT.md) or email [`hello@lyvale.com`](mailto:hello@lyvale.com).
