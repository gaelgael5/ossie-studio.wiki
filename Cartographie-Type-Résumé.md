La page d'un type s'ouvre depuis la [[liste des types|Cartographie-Types]]. Elle a quatre onglets : **Résumé**, **Propriétés**, **Relations** et **Imports**. Cette page décrit l'en-tête commun et l'onglet **Résumé**, ouvert en premier. Les autres onglets ont leur page : [[Propriétés|Cartographie-Type-Propriétés]], [[Relations|Cartographie-Type-Relations]] et [[Imports|Cartographie-Type-Imports]].

> **L'idée en 30 secondes.** Le **Résumé** répond à deux questions : sur quel type ArchiMate ce type repose-t-il, et quels objets en font partie ? Vous y parcourez les objets du type, vous en consultez un sans quitter la page, vous corrigez une valeur sur place, et vous supprimez des objets un par un ou plusieurs à la fois.

## L'en-tête de la page

Il reste le même quel que soit l'onglet ouvert.

| Élément | Ce qu'il dit ou fait |
|---|---|
| Fil d'Ariane | **Cartographie › Types › slug du type**. Le lien **Types** ramène à la liste. |
| **Titre** | Le libellé du type. |
| Crayon ✎ (**Modifier le libellé**) | Ouvre le libellé en saisie. Visible si vous avez le droit de modifier. |
| Pastille de couche | La couche ArchiMate du type (Métier, Application…), ou **Relations** pour un type de relation. |
| **Aide** | Ouvre la page du wiki de l'onglet ouvert. |
| **Annuler** | Abandonne toutes les modifications non enregistrées. Grisé s'il n'y a rien à annuler. |
| **Enregistrer** | Écrit les modifications dans votre brouillon. Grisé s'il n'y a rien à enregistrer, ou si une erreur bloque. |
| **Supprimer le type** | Supprime le type de votre brouillon, après confirmation. |
| Ligne sous le titre | « repose sur … (ArchiMate) », le chemin du fichier du type et le nombre d'objets. Puis la pastille **nouveau** ou **non publié** le cas échéant. |
| **← Retour aux types** | Revient à la liste des types. |

### Renommer le type

1. Cliquez sur le crayon ✎ à droite du titre.
2. Saisissez le nouveau libellé. **Entrée** valide, **Échap** abandonne.
3. **Enregistrer**. Le renommage part avec les autres modifications.

Seul le libellé change. Le slug et le type ArchiMate restent figés.

### Supprimer le type

1. **Supprimer le type**. La question « Supprimer définitivement ce type de votre brouillon ? » s'affiche.
2. **Supprimer** confirme ; **Annuler** renonce.
3. Vous revenez à la liste des types.

> ⚠️ Un type qui a encore des objets ne se supprime pas : le bouton est grisé, avec la mention « Refusé tant que le type a N objets. ». Supprimez d'abord ses objets, par exemple depuis le Résumé.

### Messages sous l'en-tête

- **Fichier du type : …** signale un problème dans le fichier du type.
- Si le fichier garde des écarts de relations devenus caducs, un bouton **Corriger : retirer cet écart du fichier du type** les retire. Tant qu'ils restent, l'enregistrement du type est refusé.

## Le bandeau ArchiMate

En tête de l'onglet, un bandeau **Type ArchiMate** montre l'icône et le nom du type ArchiMate, puis le libellé de votre type. Il rappelle que la notation et les relations permises sont celles du type ArchiMate.

## Les objets du type

Le titre donne le compte : « N objets de ce type », ou « N objets sur M » quand un filtre est actif.

- **Rechercher par nom ou par clé…** : filtre les lignes ; la casse et les accents sont ignorés.
- La table a deux colonnes, **Clé** et **Nom**, triées par clé.
- Au bout de chaque ligne :
  - le crayon ✎ ouvre la fiche complète de l'objet, voir [[Fiche d'un objet|Cartographie-Fiche-objet]] ;
  - la corbeille supprime l'objet, après **Confirmer la suppression** sur la ligne même.
- Un type sans objet affiche « Aucun objet de ce type pour l'instant. ».

Une barre verticale sépare la table de la partie droite. Faites-la glisser pour élargir l'une ou l'autre.

## Consulter et corriger un objet sur place

Un clic sur une ligne affiche l'objet dans la partie droite. Sans sélection, elle invite : « Cliquez sur une ligne pour afficher l'objet. ».

- En tête : le nom, la clé et la documentation de l'objet.
- Les propriétés sont rangées par **catégories**, celles définies dans l'onglet [[Propriétés|Cartographie-Type-Propriétés]].
- Un clic sur une valeur l'ouvre en saisie.
- L'horloge au bout de la ligne d'une propriété ouvre son **Historique** : chaque changement, du plus récent au plus ancien, avec sa date, son auteur et la valeur avant → après. Ce que votre brouillon change encore figure en tête, marqué **Non commitée**. **Voir plus** charge les changements plus anciens.
- Un compteur indique « N modifications » et, s'il y a lieu, « N erreurs ».
- **Annuler** et **Enregistrer** apparaissent dès qu'une valeur a changé. Une valeur obligatoire manquante ou une erreur bloque l'enregistrement.
- **YAML** montre le fichier de l'objet ; **Fiche** revient aux propriétés.
- **Ouvrir la fiche** mène à la fiche complète de l'objet.

Les propriétés liées à un référentiel portent la marque « référentiel ». Elles restent en lecture seule ici : on les choisit sur la fiche complète de l'objet.

Si vous changez de ligne ou d'onglet avec des modifications non enregistrées, Ossie vous demande quoi en faire.

## Supprimer plusieurs objets

1. Cochez les objets voulus. La case de l'en-tête (**Tout sélectionner**) coche les seules lignes affichées par le filtre.
2. **Supprimer (N)**, puis **Confirmer la suppression**.
3. Ossie indique « N objets supprimés, dans vos modifications : il reste à les publier. ».

Certains objets peuvent être gardés. Ils restent cochés, avec leur raison : **utilisé par une relation**, **retenu par un modèle** ou **introuvable**.

## Droits et lecture seule

Sans le droit de modifier la cartographie, la page se consulte seulement : pas de crayon sur le titre, ni d'**Enregistrer**, d'**Annuler** ou de **Supprimer le type**. Le Résumé n'a ni cases à cocher ni corbeilles, et les valeurs ne s'ouvrent pas en saisie. Sur la version publiée, la liste des objets est aussi en lecture seule.

## Brouillon et publication

Tout ce que vous enregistrez ici s'écrit dans **votre brouillon**. Les autres ne le voient qu'après publication.
