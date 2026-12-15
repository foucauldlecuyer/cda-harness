# Référentiel d'éco-conception du projet (C3, C4)

Bonnes pratiques retenues pour ce projet, tirées de référentiels reconnus : [RGESN](https://ecoresponsable.numerique.gouv.fr/publications/referentiel-general-ecoconception/) (Arcep, Arcom, ADEME, DINUM), [GR491](https://gr491.isit-europe.org/) (INR), [115 bonnes pratiques](https://github.com/cnumr/best-practices) (collectif Green IT).

Une pratique **implémentée** a au moins un test automatisé qui échoue si on la retire (C4). Sa PR cite son identifiant.

## Pratiques

Les lignes ci-dessous sont des candidates fréquentes pour une application web. Garde celles qui servent tes objectifs de réduction, rattache chacune au critère exact de sa source, supprime les autres.

| ID | Pratique | Source | Objectif servi | Gain | Effort | Priorité | Implémentation | Test qui la valide | Statut |
|---|---|---|---|---|---|---|---|---|---|
| EP-01 | Paginer les listes côté serveur | RGESN, backend | Données transférées | Fort | Faible | | | Test d'API : une liste renvoie au plus N éléments et un curseur | Proposée |
| EP-02 | Compresser les réponses (gzip ou brotli) | 115 BP | Poids transféré | Fort | Faible | | | Test d'intégration : en-tête `Content-Encoding` présent | Proposée |
| EP-03 | Mettre en cache les ressources statiques versionnées | RGESN, frontend | Requêtes répétées | Fort | Faible | | | Test : `Cache-Control` long sur les fichiers hachés | Proposée |
| EP-04 | Charger à la demande le code des écrans secondaires | RGESN, frontend | Poids initial | Moyen | Moyen | | | Test de build : taille du bundle initial sous le budget | Proposée |
| EP-05 | Servir des images dimensionnées et en format moderne | RGESN, contenus | Poids de page | Fort | Faible | | | Test : aucune image au-delà de N Ko, format WebP ou AVIF | Proposée |
| EP-06 | Limiter les polices à une famille système ou sous-ensemble | 115 BP | Poids de page | Moyen | Faible | | | Test : nombre de fichiers de police ≤ 1 | Proposée |
| EP-07 | Ne sélectionner que les colonnes utiles en base | 115 BP | Charge serveur | Moyen | Faible | | | Test d'accès aux données : la requête ne renvoie que les champs du contrat | Proposée |
| EP-08 | Définir une durée de conservation et purger les données | RGESN, stratégie | Stockage | Moyen | Moyen | | | Test : la purge supprime les données expirées | Proposée |
| EP-09 | Respecter le budget environnemental par parcours | RGESN, stratégie | Tous | Fort | Faible | | | Job CI `eco` sous les seuils | Proposée |

Statuts : Proposée, Retenue, Implémentée, Adaptée (implémentation modifiée, voir ci-dessous), Écartée (avec la raison).

## Objectifs non couverts

Objectifs de réduction qu'aucune pratique ne sert, et pratiques complémentaires proposées.

## Plan d'action technique

Ordre d'implémentation tiré de la priorité (gain croisé avec l'effort), moyens nécessaires, tickets associés.

## Indicateurs de conformité

- Taux de pratiques implémentées et testées : implémentées / retenues.
- Parcours sous budget : voir `budget-environnemental.md`.

## Blocages et adaptations

Pour chaque pratique adaptée ou bloquée : le blocage, à qui il a été communiqué, l'implémentation retenue.
