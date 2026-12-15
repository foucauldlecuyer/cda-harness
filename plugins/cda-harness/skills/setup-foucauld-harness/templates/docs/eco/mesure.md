# Stratégie de mesure (C5)

## Stratégie

| Élément | Choix |
|---|---|
| Outil | <!-- ex. ecoindex-cli, lighthouse-plugin-ecoindex, GreenIT-Analysis --> |
| Justification | <!-- besoins, contraintes, intégration en CI --> |
| Environnement technique | <!-- navigateur et version, OS, connexion simulée, type de terminal --> |
| Unités fonctionnelles mesurées | UF-01 |
| Parcours | <!-- naviguer, charger, scroller, remplir un formulaire --> |
| Périodicité | À chaque push sur `main` et chaque PR, plus une mesure hebdomadaire |
| Déclencheurs automatiques | Push, PR, publication d'une version (job CI `eco`) |

Commande locale : `{{CMD_ECO}}`. Le rapport est conservé comme artefact du job `eco`.

## Résultats

Une ligne par mesure significative. La lecture explique la nature des impacts, leur répartition (terminal, réseau, serveur ; phases du cycle de vie), la cause d'une surconsommation et le composant en cause.

| Date | Version | UF | Indicateurs | Écart au budget | Lecture | Axe d'amélioration |
|---|---|---|---|---|---|---|
| | | | | | | |

## Progrès

Écart chiffré avec la mesure précédente, et niveau de conformité au référentiel mis à jour.
