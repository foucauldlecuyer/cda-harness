---
name: setup-foucauld-harness
description: Scaffold a CDA + ECODEV certification project for mattpocock-skills (certification matrix, coding standards, eco-design docs, ticket and PR templates, CI). Run once in a new folder, then again once the stack is decided.
disable-model-invocation: true
---

# Setup the CDA harness

Scaffold the learner's project so that `mattpocock-skills` produce, ticket after ticket, the **evidence** the CDA dossier projet and the ECODEV report need. The learner never restates the certification rules: they live in the files this skill writes, where the Pocock skills already look.

The harness starts **stack-neutral**. The stack is a design decision: it emerges from the business need during `/wayfinder` or `/grill-with-docs` and is recorded in an ADR. This skill then runs a second time to fill in the stack-specific parts.

The files to write are in [`templates/`](templates/), mirroring their target paths. Placeholders, their neutral values and per-stack values are in [`stacks.md`](stacks.md).

Talk to the learner in French. Ask only what you cannot infer.

## 1. Check the prerequisite

`mattpocock-skills` must be installed and enabled: run `claude plugin list` and find `mattpocock-skills` in it. Your own skill list is not proof: `grill-with-docs`, `wayfinder` and the other user-invoked skills never appear there.

If it is missing, stop and give the learner these commands, then ask them to restart Claude Code and run this skill again:

```bash
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin install mattpocock-skills@claude-plugins-official
```

Done when `mattpocock-skills` is listed as enabled.

## 2. Explore and pick the pass

Read what exists; assume nothing:

- `git rev-parse --is-inside-work-tree` and `git remote -v`: a GitHub remote gives `owner/name`.
- `docs/adr/`: an ADR that decides the stack (languages, frameworks, database, hosting).
- Manifests: `package.json`, `pom.xml`, `build.gradle`, `composer.json`, `*.csproj`, `pyproject.toml`, `requirements.txt`, `docker-compose.yml`.
- Every target path from `templates/` (list them with `find templates -type f`): note which already exist.
- In existing targets, the neutral values of `stacks.md` § Stack placeholders.

Then pick exactly one pass:

- **Initial pass**: the harness is absent (no `docs/certification.md`). The stack is **known** only if a stack ADR or a manifest exists; otherwise it is **open**. Never ask the learner for a stack and never default one.
- **Stack pass**: the harness is present, its files still hold neutral values, and a stack ADR or manifest now exists.
- **Nothing to do**: the harness is present, no neutral value is left, or no stack is decided yet. Say which, and point to step 5.

Done when you can name the pass, the stack (or "open") with the file that decides it, and, for each target, "absent" or "exists".

## 3. Ask

In one `AskUserQuestion` call, ask only the unknowns, each with a recommended default first:

- **Project name** (initial pass): default to the folder name.
- **GitHub repo** (initial pass): default to `<gh user>/<folder name>`, or `à créer` (no remote yet).
- **Stack details** (stack pass, or a known stack in the initial pass): only what the ADR or manifests leave open among the stack placeholders, such as the test or measurement tool. Offer `stacks.md` defaults first.

Initial pass only: for each target that already exists, show what differs and ask: keep the learner's file, replace it, or merge (add the missing sections, keep theirs). For `CLAUDE.md`, merge is the default: add the sections it lacks and leave the learner's text untouched. Never overwrite without this answer.

Done when every placeholder has a value and every existing target has a decision.

## 4. Write

### Initial pass

Write each template to the same relative path in the project, with every `{{UPPER_CASE}}` placeholder replaced (`stacks.md`):

- **Stack open**: stack placeholders take their neutral value. Skip `.github/workflows/ci.yml` and `.nvmrc`: they cannot exist without a stack.
- **Stack known**: stack placeholders take the stack's values; write the CI as in the stack pass.
- Skip a target whose content would be identical: the skill is idempotent.
- If `{{GITHUB_REPO}}` is a real repo and `gh auth status` succeeds, create the five triage labels from `docs/agents/triage-labels.md` that the repo lacks (`gh label list`, then `gh label create <name>`).

### Stack pass

The learner has edited these files since the initial pass: change only what still holds a neutral value.

- In every target, replace each neutral value with the stack's value for the same placeholder. Align with the template line to know which placeholder a neutral value stands for. Leave every other line as it is.
- Write `.github/workflows/ci.yml` from its template with the stack's commands; for a stack other than Node.js, adapt its steps as `stacks.md` § Other stacks says. If the file already exists, show the diff and ask before replacing it.
- If the stack uses Node and `.nvmrc` is absent, create it with the major version of `node --version`, so CI runs the learner's local Node.
- If the GitHub repo exists by now, create the triage labels it lacks, as in the initial pass.

Done when `grep -rnE '\{\{[A-Z_]+\}\}' <written files>` finds nothing (GitHub's `${{ … }}` expressions are not placeholders), and, after a stack pass, no neutral value is left.

## 5. Hand over

Report in French, in this order:

1. Files written, merged, skipped; in a stack pass, the neutral values replaced.
2. What the learner owns from now on (single line each): filling `docs/eco/` as the ACV progresses, choosing the tools behind each CI command, keeping the journal des preuves in `docs/certification.md`.
3. The next step:
   - **Stack open**: `/mattpocock-skills:wayfinder` to map the project from the business need; `/mattpocock-skills:grill-with-docs` instead when the scope is already small and clear. The stack is decided there, in an ADR; then run `/cda-harness:setup-foucauld-harness` again.
   - **Stack known**: push, check which CI jobs are red (each one names a script to create), then turn the map or spec into tickets with `/mattpocock-skills:to-tickets`.

Suggest a commit (`chore: set up CDA harness`, or `chore: fill in CDA harness for <stack>` after a stack pass); commit only if the learner says so.
