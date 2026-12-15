# Placeholders and stack defaults

Every `{{UPPER_CASE}}` placeholder in `templates/` is replaced before writing; GitHub `${{ … }}` expressions stay as they are. A placeholder left in a written file is a bug.

## Project placeholders

| Placeholder | Value |
|---|---|
| `{{PROJECT_NAME}}` | The project name the learner confirmed |
| `{{GITHUB_REPO}}` | `owner/name`, or `à créer` when the repo does not exist yet |
| `{{STACK}}` | One line: languages, frameworks, database (e.g. `TypeScript, React, Express, PostgreSQL`) |

## Stack placeholders

Defaults for a Node.js / TypeScript stack. Each command is an npm script the learner's first tickets will create; the CI stays red on a job until its script exists.

| Placeholder | Node.js / TypeScript default |
|---|---|
| `{{NAMING_FUNCTIONS}}` | camelCase, verbe pour une action |
| `{{NAMING_FILES}}` | kebab-case, composants en PascalCase |
| `{{DOC_FORMAT}}` | TSDoc |
| `{{CMD_LINT}}` | `npm run lint` |
| `{{CMD_FORMAT}}` | `npm run format:check` |
| `{{CMD_TYPECHECK}}` | `npm run typecheck` |
| `{{CMD_AUDIT}}` | `npm audit --audit-level=high` |
| `{{CMD_DB_RESET}}` | `npm run db:reset` |
| `{{CMD_TEST}}` | `npm run test:coverage` |
| `{{CMD_A11Y}}` | `npm run test:a11y` |
| `{{CMD_ECO}}` | `npm run eco` |
| `{{CMD_BUILD}}` | `npm run build` |
| `{{CMD_DEPLOY}}` | `npm run deploy` |

Tool suggestions to record in `docs/eco/mesure.md` and `docs/plan-de-tests.md` only once the learner picks them: Vitest or Jest with coverage thresholds; Playwright with `@axe-core/playwright` or `pa11y-ci` for `test:a11y`; `ecoindex-cli` or Lighthouse CI with `lighthouse-plugin-ecoindex` for `eco`.

## Other stacks

Translate each row to the stack's own tools, keeping the CI job names (`quality`, `test`, `a11y`, `eco`, `build`, `deploy`) and replacing the `setup-node` steps with the stack's setup action:

- **Java / Spring**: camelCase, Javadoc, `./mvnw` goals (Checkstyle, Spotless, `test` with JaCoCo `check`, OWASP `dependency-check`).
- **PHP / Symfony**: camelCase, PHPDoc, `composer` scripts (PHP-CS-Fixer, PHPStan, PHPUnit with coverage, `composer audit`).
- **C# / .NET**: PascalCase methods, XML doc comments, `dotnet format --verify-no-changes`, `dotnet test` with coverlet, `dotnet list package --vulnerable`.
- **Python**: snake_case, docstrings, `ruff`, `mypy`, `pytest --cov`, `pip-audit`.

The `a11y` and `eco` jobs measure the built front end, so they keep Node tooling whatever the back end.
