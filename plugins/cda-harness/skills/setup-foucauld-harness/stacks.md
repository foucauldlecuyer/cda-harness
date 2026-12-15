# Placeholders and stack values

Every `{{UPPER_CASE}}` placeholder in `templates/` is replaced before writing; GitHub `${{ … }}` expressions stay as they are. A placeholder left in a written file is a bug.

## Project placeholders

| Placeholder | Value |
|---|---|
| `{{PROJECT_NAME}}` | The project name the learner confirmed |
| `{{GITHUB_REPO}}` | `owner/name`, or `à créer` when the repo does not exist yet |

## Stack placeholders

While the stack is open, each placeholder takes its **neutral value**. The stack pass finds these exact strings and replaces them, so keep them verbatim.

The Node.js / TypeScript column is one possible set of values, for a stack decided that way. Each command is a script the learner's tickets will create; a CI job stays red until its script exists.

| Placeholder | Neutral value | Node.js / TypeScript |
|---|---|---|
| `{{STACK}}` | `à définir (voir CLAUDE.md, section Stack)` | One line from the ADR, e.g. `TypeScript, React, Express, PostgreSQL` |
| `{{STACK_STATUS}}` | the paragraph below | `{{STACK}}, décidée dans <path of the stack ADR>.` |
| `{{NAMING_FUNCTIONS}}` | `_à définir avec la stack_` | camelCase, verbe pour une action |
| `{{NAMING_FILES}}` | `_à définir avec la stack_` | kebab-case, composants en PascalCase |
| `{{DOC_FORMAT}}` | `à définir avec la stack` | TSDoc |
| `{{CMD_LINT}}` | `_à définir avec la stack_` | `npm run lint` |
| `{{CMD_FORMAT}}` | `_à définir avec la stack_` | `npm run format:check` |
| `{{CMD_TYPECHECK}}` | `_à définir avec la stack_` | `npm run typecheck` |
| `{{CMD_AUDIT}}` | `_à définir avec la stack_` | `npm audit --audit-level=high` |
| `{{CMD_DB_RESET}}` | `_à définir avec la stack_` | `npm run db:reset` |
| `{{CMD_TEST}}` | `_à définir avec la stack_` | `npm run test:coverage` |
| `{{CMD_A11Y}}` | `_à définir avec la stack_` | `npm run test:a11y` |
| `{{CMD_ECO}}` | `_à définir avec la stack_` | `npm run eco` |
| `{{CMD_BUILD}}` | `_à définir avec la stack_` | `npm run build` |
| `{{CMD_DEPLOY}}` | `_à définir avec la stack_` | `npm run deploy` |

In `.github/workflows/ci.yml`, a command goes in bare, without its backticks.

Neutral value of `{{STACK_STATUS}}`, verbatim:

> Aucune stack n'est choisie. Elle émerge du besoin métier pendant `/mattpocock-skills:wayfinder` ou `/mattpocock-skills:grill-with-docs`, et se décide dans un ADR qui cite ses critères : besoins, architecture et sécurité (CP6), impact environnemental (C2, C3), hébergement, compétences de l'équipe. Une fois l'ADR écrit, relance `/cda-harness:setup-foucauld-harness` pour compléter l'outillage et la CI.

Tool suggestions to record in `docs/eco/mesure.md` and `docs/plan-de-tests.md` only once the learner picks them: Vitest or Jest with coverage thresholds; Playwright with `@axe-core/playwright` or `pa11y-ci` for `test:a11y`; `ecoindex-cli` or Lighthouse CI with `lighthouse-plugin-ecoindex` for `eco`.

## Other stacks

Translate each row to the stack's own tools, keeping the CI job names (`quality`, `test`, `a11y`, `eco`, `build`, `deploy`) and replacing the `setup-node` steps with the stack's setup action:

- **Java / Spring**: camelCase, Javadoc, `./mvnw` goals (Checkstyle, Spotless, `test` with JaCoCo `check`, OWASP `dependency-check`).
- **PHP / Symfony**: camelCase, PHPDoc, `composer` scripts (PHP-CS-Fixer, PHPStan, PHPUnit with coverage, `composer audit`).
- **C# / .NET**: PascalCase methods, XML doc comments, `dotnet format --verify-no-changes`, `dotnet test` with coverlet, `dotnet list package --vulnerable`.
- **Python**: snake_case, docstrings, `ruff`, `mypy`, `pytest --cov`, `pip-audit`.

The `a11y` and `eco` jobs measure the built front end, so they keep Node tooling whatever the back end.
