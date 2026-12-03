La page **Historique** répond à la question « qui a fait quoi, quand ». Elle s'ouvre depuis le menu **Réglages ▾** → **Historique**. Elle se consulte seulement : rien ne s'y modifie.

> **L'idée en 30 secondes.** L'historique réunit deux sources, du plus récent au plus ancien : les réglages tenus par l'application (secrets, connexions, connecteurs OIDC, profils, clés d'API, équipes, utilisateurs…) et les publications de la gouvernance sur la branche choisie en haut à droite. Des filtres réduisent la liste par type d'objet, par auteur et par période.

## Ce que montre l'écran

Un tableau, une ligne par événement :

| Colonne | Contenu |
|---|---|
| **Quand** | La date et l'heure de l'événement. |
| **Qui** | La personne qui a agi, ou **Système** pour une action de l'application elle-même. |
| **Action** | **Créé**, **Modifié** ou **Supprimé**. |
| **Objet** | Le type de l'objet (Secret, Profil, Utilisateur, Tag géré, Certification, Référentiel…), puis son nom en gras. Une pastille **Git …** signale un commit publié de la gouvernance ; son auteur est l'auteur Git. |
| **Détail** | Les précisions enregistrées avec l'événement. |

Pour une exécution d'import qui a gardé des éléments encore utilisés, le lien **Éléments gardés car utilisés** ouvre l'exécution concernée.

« Aucun événement pour ces critères. » : élargissez les filtres.

## Filtrer

Les filtres se cumulent :

- **Type d'objet** : un type parmi ceux présents dans l'historique. **Tous les types** retire le filtre.
- **Auteur** : tapez une partie du nom affiché dans la colonne **Qui** ; la casse est ignorée.
- **Du** et **Au** : une période. Le jour choisi dans **Au** est compris.

La partie gouvernance suit l'espace et la branche choisis en haut à droite. Changez de branche pour voir l'historique d'une autre (voir [[Espaces et branches|Espaces-et-branches]]).

## Afficher plus d'événements

La liste montre les événements par paquets de 50. **Plus ancien**, en bas, charge le paquet suivant.

## Et l'historique du dépôt ?

L'histoire des branches, des commits et des versions d'un espace se lit ailleurs : dans l'onglet **Historique** de l'écran de l'espace, sous forme de **Diagramme des versions**. Voir [[Espaces et branches|Espaces-et-branches]].

## Droits

| Droit | Ce qu'il permet |
|---|---|
| Journal d'audit · Consulter | Voir l'entrée **Historique** des Réglages et ouvrir la page. |

Sans ce droit, l'entrée n'apparaît pas dans le menu.
