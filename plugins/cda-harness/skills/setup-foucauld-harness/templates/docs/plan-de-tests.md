# Plan de tests (CP9)

## Stratégie

| Niveau | Outil | Ce qui est testé | Environnement | Job CI |
|---|---|---|---|---|
| Unitaire | | Composants d'interface, services, accès aux données | Local et CI | `test` |
| Intégration | | API et base de test restaurée | Base de test | `test` |
| Sécurité | | Accès refusés, entrées malveillantes, injection | Base de test | `test` |
| Accessibilité | | Pages principales | Navigateur headless | `a11y` |
| Bout en bout | | Parcours principaux | Application buildée | |
| Éco-conception | | Une pratique `EP-xx` par test, budget par parcours | Application buildée | `eco` |

## Couverture des fonctionnalités

| Fonctionnalité | Tests | Statut |
|---|---|---|
| | | |

## Jeu d'essai de la fonctionnalité la plus représentative

Fonctionnalité : <!-- nom -->

| # | Type | Donnée en entrée | Donnée attendue | Donnée obtenue | Écart et analyse |
|---|---|---|---|---|---|
| 1 | Unitaire | | | | |
| 2 | Intégration | | | | |
| 3 | Sécurité | | | | |

## Évolutions et sécurité

Ce que le plan prend en compte des évolutions des outils et des risques propres aux tests (données de test, secrets, isolation).
