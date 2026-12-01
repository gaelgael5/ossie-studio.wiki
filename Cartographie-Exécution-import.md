La page d'une exécution d'import liste les objets qu'un import aurait dû supprimer mais qu'il a **gardés parce qu'ils sont encore utilisés**. On y arrive par le lien **voir le détail** du compte rendu d'un import. La préparation et le lancement d'un import sont décrits dans [[Imports d'un type|Cartographie-Type-Imports]].

> **L'idée en 30 secondes.** Avec une stratégie qui supprime les absents, un objet absent du fichier devrait disparaître. Mais si une relation le vise encore, le supprimer la casserait : Ossie le **garde** et le signale ici. Pour chaque objet, la page dit pourquoi il devait partir, pourquoi il est resté, quelles relations le retiennent, et ce que vous pouvez faire.

## L'en-tête

**← Retour à l'import** ramène à la page du type. **Aide** ouvre cette page.

Le titre « Éléments gardés car utilisés — *nom de l'import* » est suivi des faits de l'exécution :

| Élément | Ce qu'il dit |
|---|---|
| **Pour** | Le type de cartographie visé par l'import (son nom technique). |
| **Date** | Le moment de l'exécution. |
| **Par** | La personne qui a lancé l'import. |
| **Fichier intégré** | Le nom du fichier importé. |
| **Stratégie de suppression** | La stratégie appliquée lors de cette exécution. |

Si rien n'a été gardé, la page l'indique : « Cette exécution n'a gardé aucun élément pour cause d'utilisation. »

## Un bloc par objet gardé

Chaque objet gardé a son propre bloc :

- **Son nom** (sa clé), en titre. Un clic ouvre sa [[fiche|Cartographie-Fiche-objet]].
- **Pourquoi il aurait dû être supprimé :** il est absent du fichier, et la stratégie prévoit de supprimer les éléments absents (tous, ou ceux créés par cet import).
- **Pourquoi il a été gardé :** il est encore utilisé par une ou plusieurs relations.
- **Les utilisations**, une par ligne : le type de relation, le nom de la relation, puis **vers** ou **depuis** l'objet à l'autre bout, avec son type. Chaque nom mène à sa fiche.
- **Ce qu'on peut faire**, rappelé en bas du bloc.

Un objet compte comme utilisé quand une relation qui reste le vise, en source ou en cible. Sa présence dans un modèle (diagramme) ne le retient pas.

## Que faire

Le reste de l'import s'est appliqué normalement : seuls ces objets attendent une décision.

1. Ouvrez chaque relation listée, depuis son lien.
2. Supprimez-la, ou modifiez-la pour qu'elle vise un autre objet.
3. Puis, au choix :
   - relancez l'import : l'objet, n'étant plus utilisé, sera supprimé ;
   - ou supprimez l'objet à la main depuis sa fiche.

Si l'objet doit en fait rester, rien n'oblige à agir : remettez-le dans le fichier, ou choisissez la stratégie **On garde les éléments existants qui ne sont pas dans la liste** pour les prochains imports.

## Bon à savoir

- Chaque import est journalisé, y compris un import refusé. Cette page relit ce journal : elle montre l'état au moment de l'exécution, pas l'état actuel des relations.
- Tout ce que l'import a écrit est dans **votre brouillon**, jusqu'à la publication.
- Consulter cette page demande le droit de lire la cartographie.
