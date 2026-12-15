# cda-harness

Harnais Claude Code pour préparer le titre **Concepteur Développeur d'Applications** (CDA, niveau 6, RNCP 37873) avec l'option **éco-conception ECODEV** de Simplon.

Il installe une commande, `/setup-foucauld-harness`, qui prépare ton projet pour les skills de Matt Pocock (`mattpocock-skills`). Ensuite, tu travailles normalement : grilling, spec, tickets, TDD, revue, PR. Les règles de la certification sont déjà dans les fichiers que ces skills lisent. Chaque ticket et chaque PR produisent les preuves du dossier projet, sans que tu aies à rappeler les exigences.

## Installation

Prérequis : Claude Code, `git` et le CLI GitHub `gh` connecté (`gh auth login`). Les skills Pocock créent et lisent les tickets avec `gh`.

Ajoute la marketplace officielle d'Anthropic, qui fournit `mattpocock-skills`. Sans elle, la dépendance ne s'installe pas et le plugin ne se charge pas. Si elle est déjà ajoutée, la commande ne change rien :

```bash
claude plugin marketplace add anthropics/claude-plugins-official
```

Ajoute la marketplace de ce dépôt, puis installe le plugin. `mattpocock-skills` s'installe avec lui, comme dépendance :

```bash
claude plugin marketplace add foucauldlecuyer/cda-harness
```

```bash
claude plugin install cda-harness@foucauld-cda
```

Redémarre Claude Code, ouvre le dossier de ton projet (vide ou débutant), puis lance :

```text
/setup-foucauld-harness
```

Si une autre commande porte déjà ce nom, utilise la forme complète `/cda-harness:setup-foucauld-harness`. Le setup te demande au plus le nom du projet et le dépôt GitHub. Il ne remplace aucun fichier existant sans ton accord.

### Partir du besoin, pas de la stack

Le harnais démarre **sans stack**. Le choix de la stack est une décision de conception : il découle du besoin métier. Dans un dossier neuf, le setup écrit donc les règles de la certification, mais il laisse l'outillage marqué « à définir avec la stack ». Il n'écrit pas encore la CI.

1. Cartographie le projet à partir du besoin :

   ```text
   /mattpocock-skills:wayfinder
   ```

   Pour un périmètre déjà petit et clair, utilise plutôt `/mattpocock-skills:grill-with-docs`.

2. Le grilling fait émerger la stack. Elle est consignée dans un ADR de `docs/adr/`, avec ses critères : besoins, architecture et sécurité (CP6), impact environnemental (C2, C3), hébergement, compétences.

3. Relance le setup. Il lit l'ADR et remplace uniquement les mentions « à définir avec la stack ». Il écrit ensuite la CI pour ta stack :

   ```text
   /cda-harness:setup-foucauld-harness
   ```

Un projet qui a déjà une stack (un `package.json`, un `pom.xml`…) est complété en une seule passe.

Mise à jour du harnais :

```bash
claude plugin marketplace update foucauld-cda
```

```bash
claude plugin update cda-harness@foucauld-cda
```

## Le flux

```mermaid
flowchart LR
    A["① Sources officielles<br/>REAC, RE CDA, référentiel ECODEV,<br/>trame du dossier<br/><i>lues une fois</i>"]
    B["② Règles du dépôt<br/>docs/certification.md, CODING_STANDARDS.md,<br/>docs/eco/, modèles de ticket et de PR<br/><i>préremplies par le setup, à toi d'ajuster</i>"]
    C["③ Boucle Pocock<br/>wayfinder ou grill-with-docs (dont l'ADR de stack)<br/>→ to-spec → to-tickets<br/>→ implement (tdd, code-review) → pr"]
    D["④ Garde-fous CI<br/>lint, types, tests et couverture,<br/>audit, accessibilité, mesure éco, build, déploiement"]
    E["⑤ Traces<br/>tickets, ADR, PR avec preuves,<br/>jeu d'essai, veille, rapports CI et éco"]
    F["⑥ Livrables d'examen<br/>dossier projet 40–60 p., diaporama,<br/>rapport et soutenance ECODEV"]
    A --> B --> C --> D --> E --> F
    D -. rouge .-> C
```

Seul le bloc ② dépend de chaque apprenant. Le setup en préremplit l'essentiel.

## Ce que le setup écrit

| Fichier | Rôle | Qui le lit |
|---|---|---|
| `CLAUDE.md` | Index : où sont les règles, langue, workflow git | Claude, à chaque session |
| `CODING_STANDARDS.md` | Couches, sécurité, validation, tests, nommage, accessibilité, éco-conception | `/code-review` (automatiquement), `/tdd` et `/implement` (via `CLAUDE.md`) |
| `docs/certification.md` | Matrice compétence → critère → preuve → emplacement, CP1–CP11 et C1–C5 ; plan du dossier ; journal des preuves | `/to-spec`, `/to-tickets`, `/pr` (via `CLAUDE.md`), toi |
| `docs/eco/` | ACV simplifiée, cadrage, budget environnemental, référentiel `EP-xx` avec un test par pratique, stratégie de mesure | toi, les tickets éco |
| `docs/agents/` | Tracker GitHub, labels de triage, docs du domaine | tous les skills Pocock |
| `docs/conception/`, `docs/plan-de-tests.md`, `docs/deploiement.md` | Emplacements des maquettes, MCD, diagrammes, jeu d'essai, procédure | toi, le dossier |
| `docs/veille/`, `docs/adr/`, `GLOSSARY.md` | Emplacements remplis par `/research`, `/grill-with-docs`, `/domain-modeling` | les skills Pocock |
| `.github/ISSUE_TEMPLATE/`, `.github/pull_request_template.md` | Section « Certification evidence » : compétences, pratique éco, extrait de code, capture, test décisif, jeu d'essai | toi, les relecteurs |
| `.github/workflows/ci.yml` | Squelette de CI : un job par critère vérifiable. Écrit au second passage, une fois la stack choisie | GitHub Actions |

Pourquoi ces emplacements : `/code-review` inclut d'office `CODING_STANDARDS.md` ; `/tdd` ne lit que `GLOSSARY.md` et les ADR, d'où le renvoi dans `CLAUDE.md`. Ce qu'un outil peut vérifier est vérifié en CI plutôt que par une consigne.

## Ce qui reste à faire toi-même

- **Lire les référentiels.** Ils ne sont pas dans ce dépôt : leur reproduction est interdite (art. L122-4 CPI). `docs/certification.md` les paraphrase et cite leurs versions (RE TP-01281 millésime 04 du 24/05/2023 ; ECODEV Simplon, juillet 2025). En cas d'écart, l'original fait foi.
- **Ajuster les règles** de `CODING_STANDARDS.md` à ta pile et à tes choix. Tu les défends à l'oral.
- **Brancher la CI.** Chaque job appelle un script que tes premiers tickets créent. Un job rouge indique ce qu'il reste à brancher.
- **Conduire l'ACV, le cadrage et la mesure** dans `docs/eco/`. Le setup fournit la structure et des pratiques candidates, pas les chiffres.
- **Tenir le journal des preuves** de `docs/certification.md` au fil des PR.
- **Rédiger le dossier projet, le diaporama et le rapport ECODEV.** Le tableau « Du dépôt au dossier projet » indique où trouver chaque partie.

## Contenu du dépôt

```text
.claude-plugin/marketplace.json        marketplace "foucauld-cda"
plugins/cda-harness/
├── .claude-plugin/plugin.json         plugin "cda-harness", dépend de mattpocock-skills
└── skills/setup-foucauld-harness/
    ├── SKILL.md                       étapes du setup
    ├── stacks.md                      placeholders, valeurs neutres et commandes par stack
    └── templates/                     fichiers écrits dans ton projet
```

Les fichiers `docs/agents/*.md` sont adaptés des modèles de [mattpocock/skills](https://github.com/mattpocock/skills) (licence MIT).
