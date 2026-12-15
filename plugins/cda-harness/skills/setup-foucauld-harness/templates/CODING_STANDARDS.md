# Standards de code

Règles que tout code livré dans ce dépôt respecte. Elles traduisent les critères du titre CDA et de l'option ECODEV (voir [`docs/certification.md`](docs/certification.md)). `/code-review` lit ce fichier ; `/tdd` et `/implement` le lisent avant d'écrire du code.

Une règle marquée _(outillé)_ est vérifiée en CI : un job rouge suffit à la signaler. La relecture se concentre sur les autres.

Pile : {{STACK}}.

## Architecture en couches (CP6)

- Une requête traverse les couches dans un seul sens : routes → contrôleurs → services → accès aux données → base.
- Les routes authentifient et valident les entrées. Les contrôleurs traduisent HTTP en appel de service, puis le résultat en réponse.
- Les services portent les règles métier. Ils ne dépendent ni du framework HTTP ni du client de base : ils reçoivent leurs dépendances.
- Seule la couche d'accès aux données écrit des requêtes.
- Un écart à un ADR de `docs/adr/` est signalé dans la PR.

## Sécurité (CP3, CP8)

- L'autorisation est vérifiée côté serveur, dans le service, à chaque action. Le front masque un bouton pour le confort, jamais pour la sécurité.
- Toute entrée (corps, paramètres, query, en-têtes utilisés) passe par un schéma de validation avant le contrôleur.
- Requêtes paramétrées uniquement, via l'ORM ou le query builder.
- Mots de passe hachés avec un algorithme lent (argon2 ou bcrypt). Sessions ou jetons avec expiration ; cookies `HttpOnly`, `Secure`, `SameSite`.
- Les erreurs renvoyées au client sont neutres ; le détail va dans les journaux.
- Secrets dans les variables d'environnement. Ni secret ni donnée personnelle dans le code, les tests versionnés ou les journaux.
- L'application se connecte à la base avec un rôle limité aux droits dont elle a besoin.
- Dépendances sans vulnérabilité haute ou critique connue _(outillé : audit en CI)_.

## Tests (CP2, CP3, CP8, CP9)

- Chaque test a été vu rouge avant l'implémentation, pour la raison attendue.
- Il vérifie un comportement observable (réponse d'API, état en base, rendu), pas un détail interne.
- Il ne recalcule pas le résultat avec la logique testée et ne se limite pas à vérifier qu'un mock a été appelé.
- Chaque composant métier et chaque composant d'accès aux données a au moins un test unitaire **et** un test de sécurité (accès refusé, entrée malveillante, injection, données d'un autre utilisateur).
- Chaque composant d'interface a un test unitaire.
- Pour une écriture refusée, le test vérifie que la base est inchangée.
- Les tests d'intégration tournent sur une base de test recréée par migrations et seed : la base est restaurable à tout moment _(outillé)_.
- Couverture des services et de l'accès aux données ≥ 80 % en lignes _(outillé)_.
- Le jeu d'essai de la fonctionnalité la plus représentative est tenu dans [`docs/plan-de-tests.md`](docs/plan-de-tests.md) : entrée, attendu, obtenu, écart.

## Nommage et documentation (CP3, CP7)

Le code est en anglais, le domaine suit [`GLOSSARY.md`](GLOSSARY.md).

| Élément | Convention |
|---|---|
| Variables, fonctions | {{NAMING_FUNCTIONS}} _(outillé)_ |
| Types, classes, composants | PascalCase _(outillé)_ |
| Fichiers | {{NAMING_FILES}} |
| Tables, colonnes | snake_case, tables au pluriel |
| Routes | noms au pluriel, kebab-case |
| Variables d'environnement | MAJUSCULES_SNAKE |

- Les fonctions publiques des services et de l'accès aux données ont un commentaire de documentation ({{DOC_FORMAT}}) : rôle, paramètres, erreurs levées, règle métier concernée.
- Pas de code mort, pas de duplication, pas d'erreur avalée.

## Interface, accessibilité et réglementation (CP2)

- L'interface suit les maquettes et la charte de `docs/conception/`.
- Mobile d'abord : chaque écran est utilisable de 320 px à la largeur bureau.
- Niveau visé : WCAG 2.1 AA, référentiel RGAA. Aucune violation axe sérieuse ou critique sur les pages testées _(outillé : job `a11y`)_.
- Chaque action est faisable au clavier, avec un focus visible. Chaque champ a un libellé. Un état n'est jamais signalé par la seule couleur.
- RGPD : seules les données nécessaires sont collectées ; leur finalité et leur durée de conservation sont écrites dans un ADR.

## Éco-conception (C3, C4, CP6)

- Le référentiel du projet est [`docs/eco/bonnes-pratiques.md`](docs/eco/bonnes-pratiques.md). Toute pratique au statut « implémentée » a au moins un test automatisé qui échoue si la pratique est retirée.
- Une PR qui touche une pratique cite son identifiant (`EP-xx`) dans sa section « Certification evidence ».
- Une nouvelle dépendance est justifiée dans la PR : poids, alternative plus légère écartée.
- Le budget de [`docs/eco/budget-environnemental.md`](docs/eco/budget-environnemental.md) est vérifié à chaque push _(outillé : job `eco`)_.

## Outillage

| Contrôle | Commande | Job CI |
|---|---|---|
| Lint | {{CMD_LINT}} | `quality` |
| Format | {{CMD_FORMAT}} | `quality` |
| Types | {{CMD_TYPECHECK}} | `quality` |
| Audit des dépendances | {{CMD_AUDIT}} | `quality` |
| Tests et couverture | {{CMD_TEST}} | `test` |
| Accessibilité | {{CMD_A11Y}} | `a11y` |
| Mesure environnementale | {{CMD_ECO}} | `eco` |
| Build | {{CMD_BUILD}} | `build` |
