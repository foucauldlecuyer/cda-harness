# Certification : exigences et preuves

Ce fichier traduit les deux référentiels en preuves à produire dans ce dépôt. Il sert à trois choses : savoir quoi prouver, savoir où la preuve se trouve, et assembler le dossier projet à la fin.

Sources, paraphrasées et non reproduites (reproduction interdite, art. L122-4 CPI) :

- **CDA** : référentiel d'évaluation du titre professionnel Concepteur développeur d'applications, niveau 6, RE TP-01281, millésime 04, mis à jour le 24/05/2023 (RNCP 37873).
- **ECODEV** : Simplon, référentiel de compétences et d'évaluation « Appliquer une démarche d'éco-conception pour réduire l'empreinte environnementale d'un service numérique », juillet 2025.

Les originaux restent chez le formateur. En cas de doute, ils font foi, pas ce fichier.

## Comment le jury évalue

- **Projet présenté** (40 min) : le projet doit couvrir CP2 à CP9. Le jury lit le dossier imprimé avant l'oral.
- **Entretien technique** (45 min) : questions sur le dossier, plus CP1, CP10 et CP11.
- **Questionnaire professionnel** (30 min, sans internet) : CP1, CP7 et CP11, sur une documentation technique en anglais.
- **Entretien final** (20 min) : vision du métier, dossier professionnel.
- **Dossier projet** : 40 à 60 pages hors garde, sommaire et annexes ; 40 pages d'annexes au plus.
- **ECODEV** : un rapport professionnel et une soutenance orale sur un projet de réduction d'empreinte, réel ou fictif. Ce dépôt sert de projet.

CP1, CP10 et CP11 ne sont pas exigés dans le projet. Les prouver quand même donne des réponses concrètes à l'entretien.

## Section « Certification evidence » des tickets et des PR

Chaque ticket et chaque PR se termine par cette section. Elle est en anglais, comme les PR. Les codes renvoient aux tableaux ci-dessous.

```markdown
## Certification evidence

- **Competences:** CP3, CP8, C4 <!-- codes from docs/certification.md -->
- **Eco practice:** EP-03 <!-- id from docs/eco/bonnes-pratiques.md, or "none" -->
- **Evidence for the dossier:**
  - Code extract: `path/to/file.ts` lines 10-42, and why it matters
  - Screenshot: <image or "none">
  - Decisive test: `path/to/file.test.ts` > "test name", seen red then green
  - Test dataset: input / expected / obtained / gap
```

Un ticket annonce les preuves attendues. La PR qui le ferme les fournit. Les preuves retenues pour le dossier sont recopiées dans le [journal des preuves](#journal-des-preuves).

## Compétences CDA

Les critères sont résumés. « Où » indique l'emplacement de la preuve dans ce dépôt.

### Activité 1 — Développer une application sécurisée

| Code | Compétence | Critères (résumé) | Preuve attendue | Où |
|---|---|---|---|---|
| CP1 | Installer et configurer son environnement de travail | Outils de développement, de versionnement et de collaboration installés ; conteneurs fournissant les services requis ; documentation lue en français ou en anglais (B1) | Fichier de conteneurs, procédure d'installation reproductible, ADR des choix d'outils | `README.md`, `docker-compose.yml` ou équivalent, `docs/adr/` |
| CP2 | Développer des interfaces utilisateur | Interface conforme à la conception ; adaptée au support (taille, type, disposition) ; charte respectée ; réglementation respectée (accessibilité, RGPD) ; tests unitaires des composants | Captures mobile et bureau avec le code correspondant, test de composant, rapport d'accessibilité | PR, tests front, job CI `a11y` |
| CP3 | Développer des composants métier | Bonnes pratiques objet ; composants serveur sécurisés ; nommage conforme ; code documenté ; tests unitaires ; tests de sécurité | Extrait d'un service métier documenté, test unitaire et test de sécurité associés | `CODING_STANDARDS.md`, PR, tests back |
| CP4 | Contribuer à la gestion d'un projet informatique | Tâches planifiées selon le délai ; suivi comparé au planning, retards signalés ; procédures qualité appliquées ; environnement cohérent avec l'architecture ; outils collaboratifs adaptés à la méthode | Tableau de tickets, jalons, PR relues, CI comme procédure qualité | GitHub Issues et Projects, `.github/` |

### Activité 2 — Concevoir et développer une application sécurisée organisée en couches

| Code | Compétence | Critères (résumé) | Preuve attendue | Où |
|---|---|---|---|---|
| CP5 | Analyser les besoins et maquetter une application | Besoins couvrant toutes les exigences ; maquettes conformes au cahier des charges ; enchaînement des maquettes schématisé ; dossier de conception structuré | Expression des besoins, récits utilisateur, maquettes, schéma d'enchaînement | Spec publiée par `/to-spec`, `docs/conception/` |
| CP6 | Définir l'architecture logicielle | Architecture multicouche répartie et sécurisée ; rôle de chaque couche défini selon la stratégie de sécurité ; besoins d'éco-conception identifiés | Schéma d'architecture, ADR, section éco-conception de l'architecture | `docs/adr/`, `docs/conception/`, `docs/eco/` |
| CP7 | Concevoir et mettre en place une base de données relationnelle | Schéma conceptuel conforme au relationnel ; schéma physique conforme aux besoins ; nommage respecté ; intégrité, sécurité et confidentialité assurées ; base de test avec jeu d'essai complet et restaurable ; documentation comprise (B1) | MCD (entités-associations), modèle physique, script de création ou migrations, seed, procédure de restauration | `docs/conception/`, migrations, seed, job CI `test` |
| CP8 | Développer des composants d'accès aux données SQL et NoSQL | Traitements conformes à la conception ; cas d'exception gérés ; intégrité et confidentialité maintenues ; toutes les entrées validées côté serveur ; tests unitaires et de sécurité pour chaque composant | Extrait d'un repository, schéma de validation, test d'injection ou d'accès refusé | Code d'accès aux données, tests |

### Activité 3 — Préparer le déploiement d'une application sécurisée

| Code | Compétence | Critères (résumé) | Preuve attendue | Où |
|---|---|---|---|---|
| CP9 | Préparer et exécuter les plans de tests | Plan couvrant toutes les fonctionnalités retenues ; environnement de test créé ; tests exécutés conformes au plan ; résultats cohérents avec l'attendu ; plan tenant compte des évolutions et de la sécurité | Plan de tests, jeu d'essai (entrée, attendu, obtenu, écart), rapport de couverture | `docs/plan-de-tests.md`, job CI `test` |
| CP10 | Préparer et documenter le déploiement | Procédure de déploiement rédigée ; scripts écrits et documentés ; environnements de test et procédure des tests d'intégration, système et acceptation rédigés ; veille sur l'évolution et la sécurité du déploiement | Procédure, scripts commentés, notes de veille | `docs/deploiement.md`, `scripts/`, `docs/veille/` |
| CP11 | Contribuer à la mise en production DevOps | Outils de qualité de code utilisés ; tests automatisés ; scripts d'intégration continue sans erreur ; serveur d'automatisation paramétré pour livrables et tests ; rapports de CI interprétés ; documentation des outils comprise (B1) | Workflow CI vert, rapport commenté dans une PR, artefacts | `.github/workflows/ci.yml`, PR |

### Compétences transversales

Évaluées à travers les compétences ci-dessus : communiquer en français et en anglais, résoudre un problème, apprendre en continu. Les notes de `docs/veille/` et les ADR en sont la trace.

## Compétences ECODEV

| Code | Compétence | Critères (résumé) | Preuve attendue | Où |
|---|---|---|---|---|
| C1 | Conduire une ACV simplifiée | Méthode de simplification choisie et justifiée (données, contraintes, cycle de vie) ; unités fonctionnelles définies ; données collectées dans le respect du RGPD ; externalités et impacts quantifiés par unité fonctionnelle et par composant ; résultats par phase, unité et composant, priorisés ; démarche documentée, partagée, accessible | ACV simplifiée | `docs/eco/acv-simplifiee.md` |
| C2 | Contribuer au cadrage d'un projet d'éco-conception | Maturité des parties prenantes mesurée ; plan d'accompagnement adapté (objectifs, modalités, planning) ; axes de réduction stratégiques et techniques tirés de l'ACV, priorisés et argumentés ; objectifs en budget environnemental ; conditions de réussite et plan de charge ; appui sur une veille ; cadrage documenté, partagé, accessible | Cadrage, plan d'accompagnement, budget | `docs/eco/cadrage.md`, `docs/eco/budget-environnemental.md` |
| C3 | Élaborer un référentiel d'éco-conception | Bonnes pratiques issues de référentiels reconnus (RGESN, GR491, 115 bonnes pratiques Green IT) ; appui sur une veille ; pratiques cohérentes avec les objectifs ; objectifs non couverts identifiés et pratiques complémentaires proposées ; chaque pratique précise conditions, implémentation, test et validation ; priorisation gain/effort ; plan d'action technique ; indicateurs de conformité ; évaluation continue définie | Référentiel du projet et plan d'action | `docs/eco/bonnes-pratiques.md` |
| C4 | Optimiser un service numérique | Implémentation suivie pour chaque pratique ; blocages documentés et communiqués ; implémentation adaptée et référentiel mis à jour si besoin ; **au moins un test intégré par pratique implémentée**, qui valide la pratique ; appui sur une veille | PR par pratique, test de la pratique | PR, tests, `docs/eco/bonnes-pratiques.md` |
| C5 | Évaluer l'empreinte environnementale | Stratégie de mesure : outil, environnement technique, unités fonctionnelles, parcours, périodicité, **déclencheurs automatiques (push, version, contenu)** ; outil justifié, intégré au projet, sans erreur ; résultats collectés et lus (parties du service, phases du cycle de vie) ; causes de surconsommation identifiées ; progrès quantifiés ; axes d'amélioration ; conformité mise à jour ; résultats partagés et accessibles | Stratégie de mesure, rapports CI, historique | `docs/eco/mesure.md`, job CI `eco` |

Chaque livrable ECODEV est documenté de façon accessible (WCAG) : titres structurés, tableaux simples, textes alternatifs.

## Du dépôt au dossier projet

Plan du dossier (projet réalisé en formation ou en entreprise) et source de chaque partie.

| Partie du dossier | Source dans le dépôt |
|---|---|
| Compétences mises en œuvre | Ce fichier, journal des preuves |
| Expression des besoins, contraintes, livrables | Spec publiée par `/to-spec`, carte `/wayfinder` |
| Gestion de projet : planning, suivi, qualité | Tickets, jalons, PR, CI |
| Environnement technique | `README.md`, ADR, `docker-compose.yml` |
| Architecture logicielle | `docs/conception/`, ADR |
| Maquettes et enchaînement | `docs/conception/` |
| MCD, modèle physique, script de création | `docs/conception/`, migrations |
| Diagrammes de cas d'utilisation et de séquence | `docs/conception/` |
| Spécifications techniques et sécurité | `CODING_STANDARDS.md`, ADR |
| Extraits de code par couche (interface, métier, accès aux données, autres) | Journal des preuves |
| Éléments de sécurité | Tests de sécurité, journal des preuves |
| Plan de tests | `docs/plan-de-tests.md` |
| Jeu d'essai de la fonctionnalité la plus représentative | `docs/plan-de-tests.md` |
| Veille sécurité, vulnérabilités trouvées et corrigées | `docs/veille/` |
| Rapport ECODEV | `docs/eco/` |

## Journal des preuves

Une ligne par preuve retenue pour le dossier. Le lien pointe vers la PR qui la fournit.

| Date | Code | Preuve | Lien |
|---|---|---|---|
| | | | |
