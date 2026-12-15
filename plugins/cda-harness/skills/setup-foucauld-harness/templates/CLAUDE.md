# {{PROJECT_NAME}}

Projet de titre CDA (Concepteur Développeur d'Applications, RNCP 37873) avec l'option éco-conception ECODEV. Le dépôt doit produire, au fil du travail, les preuves du dossier projet.

## Règles et références

- **Standards de code** : `CODING_STANDARDS.md`. Lis-le avant d'écrire ou de tester du code, y compris dans `/tdd` et `/implement`.
- **Certification** : `docs/certification.md` donne, par compétence (CP1–CP11, C1–C5), la preuve attendue et son emplacement. Lis-le quand tu rédiges une spec, un ticket ou une PR.
- **Éco-conception** : `docs/eco/` (ACV, budget, référentiel de bonnes pratiques `EP-xx`, stratégie de mesure).
- **Veille** : `docs/veille/`, où `/research` enregistre ses notes.
- **Conception** : `docs/conception/` (maquettes, MCD, diagrammes) et `docs/plan-de-tests.md`.

## Stack

{{STACK_STATUS}}

## Preuves

Chaque ticket et chaque PR se termine par une section `## Certification evidence` au format de `docs/certification.md` : compétences visées, pratique éco, preuves pour le dossier.

## Langue

Docs en français. Code, commits, tickets et PR en anglais.

## Git workflow

- `main` est la branche d'intégration et de production. Elle ne reçoit que des PR.
- Chaque ticket part d'un `main` à jour, sur une branche `type/<issue>-<slug>` (ex. `feat/12-create-account`).
- La PR vise `main` et contient `Closes #<issue>`. Fusion après CI verte et relecture.
- Commits au format Conventional Commits.

## Agent skills

### Issue tracker

Issues et specs dans GitHub Issues ({{GITHUB_REPO}}), via `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
