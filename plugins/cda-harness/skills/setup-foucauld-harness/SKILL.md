---
name: setup-foucauld-harness
description: Scaffold a CDA + ECODEV certification project for mattpocock-skills (certification matrix, coding standards, eco-design docs, ticket and PR templates, CI). Run once in a new or early project.
disable-model-invocation: true
---

# Setup the CDA harness

Scaffold the learner's project so that `mattpocock-skills` produce, ticket after ticket, the **evidence** the CDA dossier projet and the ECODEV report need. The learner never restates the certification rules: they live in the files this skill writes, where the Pocock skills already look.

The files to write are in [`templates/`](templates/), mirroring their target paths. Placeholders and per-stack values are in [`stacks.md`](stacks.md).

Talk to the learner in French. Ask only what you cannot infer.

## 1. Check the prerequisite

`mattpocock-skills` must be installed and enabled: run `claude plugin list` and find `mattpocock-skills` in it. Your own skill list is not proof: `grill-with-docs`, `wayfinder` and the other user-invoked skills never appear there.

If it is missing, stop and give the learner these commands, then ask them to restart Claude Code and run this skill again:

```bash
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin install mattpocock-skills@claude-plugins-official
```

Done when `mattpocock-skills` is listed as enabled.

## 2. Explore

Read what exists; assume nothing:

- `git rev-parse --is-inside-work-tree` and `git remote -v`: a GitHub remote gives `owner/name`.
- Manifests that reveal the stack: `package.json`, `pom.xml`, `build.gradle`, `composer.json`, `*.csproj`, `pyproject.toml`, `requirements.txt`, `docker-compose.yml`.
- A brief or spec (`BRIEF.md`, `README.md`, `docs/`) for the project name and stack.
- Every target path from `templates/` (list them with `find templates -type f`): note which already exist.

Done when you can state, for each value in `stacks.md` § Project placeholders, either the inferred value or "unknown", and for each target path, "absent" or "exists".

## 3. Ask

In one `AskUserQuestion` call, ask only the unknowns, each with a recommended default first:

- **Project name**: default to the folder name.
- **Stack**: default to Node.js / TypeScript + PostgreSQL. The learner may answer "pas encore choisie": keep the defaults and say they are revisable.
- **GitHub repo**: default to `<gh user>/<folder name>`, or `à créer` (no remote yet).

Then, for each target that already exists, show what differs and ask: keep the learner's file, replace it, or merge (add the missing sections, keep theirs). For `CLAUDE.md`, merge is the default: add the sections it lacks and leave the learner's text untouched. Never overwrite without this answer.

Done when every placeholder has a value and every existing target has a decision.

## 4. Write

Write each template to the same relative path in the project, with every `{{UPPER_CASE}}` placeholder replaced (`stacks.md`). For a stack other than Node.js, also adapt the CI steps and the tooling table as `stacks.md` § Other stacks says.

- Skip a target whose content would be identical: the skill is idempotent.
- If the stack uses Node and `.nvmrc` is absent, create it with the major version of `node --version`, so CI runs the learner's local Node.
- If `{{GITHUB_REPO}}` is a real repo and `gh auth status` succeeds, create the five triage labels from `docs/agents/triage-labels.md` that the repo lacks (`gh label list`, then `gh label create <name>`).

Done when `grep -rnE '\{\{[A-Z_]+\}\}' <written files>` finds nothing (GitHub's `${{ … }}` expressions are not placeholders).

## 5. Hand over

Report in French, in this order:

1. Files written, merged, skipped.
2. What the learner owns from now on (single line each): filling `docs/eco/` as the ACV progresses, choosing the tools behind each CI command, keeping the journal des preuves in `docs/certification.md`.
3. The next command:
   - `/mattpocock-skills:grill-with-docs` to turn the idea into a shared vocabulary and first decisions;
   - `/mattpocock-skills:wayfinder` when the project is large enough to map before ticketing.

Suggest a first commit (`chore: set up CDA harness`); commit only if the learner says so.
