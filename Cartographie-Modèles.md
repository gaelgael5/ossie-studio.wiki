L'écran **Modèles** (menu **Cartographie**) montre les diagrammes ArchiMate de l'espace, en vignettes, et permet d'en créer. Cette page couvre la liste, et les éléments disparus qu'un modèle ouvert peut signaler ; pour dessiner dans un modèle ouvert, voir [[ArchiMate en accéléré|ArchiMate-en-accéléré]].

> **L'idée en 30 secondes.** Un modèle est un **diagramme ArchiMate** qui **retient des objets existants** de la cartographie, sans les recopier. Il contient une ou plusieurs **vues**. Supprimer un modèle ne supprime jamais ses objets : ils restent dans [[Objets|Cartographie-Objets]] et dans les autres modèles.

## Ce que montre une vignette

Chaque modèle occupe une vignette. Un clic n'importe où sur la vignette ouvre le modèle.

| Élément | Ce qu'il dit |
|---|---|
| Aperçu | Le dessin de la première vue, en réduction. |
| **N vues**, sur l'aperçu | Le nombre de vues du modèle. |
| Nom | Le nom du modèle. |
| Pastille **nouveau** | Le modèle a été créé dans votre brouillon et n'a jamais été publié. |
| Pastille **non publié** | Le modèle existe déjà, mais vous l'avez modifié dans votre brouillon sans publier. |
| Clé, sous le nom | L'identifiant du modèle, quand il en a un. |
| Description | Les premières lignes de la description. |
| **N documents chargés sans objet retenu** | Le modèle charge des fichiers d'objets dont il ne retient plus rien. À nettoyer depuis l'éditeur. |
| **N problèmes à corriger** | Le modèle comporte des erreurs (référence cassée, fichier illisible…). Ouvrez-le pour les voir. |
| **N objets**, **N relations** | Ce que le modèle retient. |
| **règles : …** | Le fichier de règles du modèle (voir plus bas). |
| **créé le** / **modifié le** | La date de la dernière modification publiée, et son auteur. **non publié** si le modèle n'a encore aucune date publiée. |
| **…** | Le menu d'actions (suppression). Visible avec le droit de modifier. |
| **Ouvrir** | Ouvre le modèle dans l'éditeur. |

## Retrouver un modèle

La barre de filtre, en haut, se lit de gauche à droite :

- **Rechercher un modèle…** : tapez une partie du nom, de la clé, du slug ou de la description ; la casse et les accents sont ignorés.
- **Contient l'objet** : ne garde que les modèles qui retiennent cet objet. La liste ne propose que des objets retenus par au moins un modèle. **Tous** retire le filtre.
- **Trier** : **Modifiés récemment** (par défaut), **Nom A → Z** ou **Nom Z → A**.
- À droite, le nombre total de modèles de l'espace.

Les filtres se cumulent. « Aucun modèle ne correspond au filtre. » : élargissez l'un d'eux.

## Créer un modèle

Avec le droit de modifier la cartographie, deux entrées ouvrent la même fenêtre (son bouton **Aide** ramène à cette section) : le bouton **+ Nouveau modèle** en haut à droite, et la dernière vignette de la liste (« Un nom, un fichier de règles, une première vue »).

1. Saisissez le **Libellé** : le **Slug** se remplit tout seul. Corrigez-le si besoin. Un slug déjà pris est refusé (« Ce slug est déjà pris par un modèle. »).
2. Ajoutez une **Description** si vous le souhaitez.
3. Choisissez le **Fichier de règles**. `standard.rules.yaml` est proposé par défaut. Ce fichier dit comment les objets de la cartographie deviennent des éléments ArchiMate (nom, documentation, propriétés). S'il n'existe pas encore, il est créé vide, et la règle par défaut d'Ossie s'applique.
4. Nommez la **Première vue** (« Vue principale » par défaut) et, si besoin, choisissez son **Point de vue** ArchiMate (**aucun** par défaut).
   - Survolez un point de vue dans la liste : sa raison s'affiche à côté (à quoi il sert, pour qui), sans le choisir. Un clic le choisit ; sa raison reste écrite sous la liste.
   - Un point de vue limite les types d'éléments et de relations proposés dans la vue. **aucun** laisse la vue libre.
5. Vérifiez les **Fichiers créés** : le modèle, son fichier graphique et, le cas échéant, le nouveau fichier de règles.
6. **Créer et ouvrir** : le modèle est créé dans votre brouillon et s'ouvre dans l'éditeur.

> ⚠️ Le slug nomme les fichiers du modèle. Choisissez-le court et stable.

## Supprimer un modèle

1. Sur la vignette, cliquez **…** puis **Supprimer le modèle**.
2. **Confirmer la suppression**, ou **Annuler**.

Seuls le modèle et son fichier graphique disparaissent, dans votre brouillon. Les objets, les relations et le fichier de règles restent.

## Éléments disparus de la cartographie

Un objet ou une relation peut disparaître de la cartographie alors qu'un modèle le cite encore, par exemple supprimé par un import. Le modèle s'ouvre quand même, et un bandeau le signale en tête de l'éditeur : « N éléments de ce modèle n'existent plus dans la cartographie ».

- Le bandeau liste chaque élément disparu, par son type et sa clé : **élément** ou **relation**, avec la mention « une de ses extrémités a disparu » pour une relation dont un objet n'existe plus, et « dessinée dans aucune vue » pour une relation qui n'est que citée.
- Sur le dessin, un élément disparu porte le nom « ⚠ Disparu : CLÉ ».
- Le modèle ne s'enregistre pas tant qu'il en cite. Retirez-les un par un sur le dessin, ou tous d'un geste avec **Retirer les éléments disparus et enregistrer**, puis posez à leur place les objets actuels.

Ossie ne remplace jamais un élément disparu par un autre objet : c'est à vous de choisir lequel le remplace. Le même bandeau apparaît si un objet est supprimé pendant que le modèle est ouvert, au moment d'enregistrer.

Sans le droit de modifier la cartographie, le bandeau s'affiche sans bouton : une personne qui peut modifier la cartographie peut retirer ces éléments.

## Droits et lecture seule

- Sans le droit de modifier la cartographie, ou en consultant la version publiée, vous voyez les vignettes et pouvez ouvrir les modèles, mais ni **+ Nouveau modèle** ni le menu **…** n'apparaissent.
- Un espace sans modèle affiche alors « Aucun modèle dans l'espace. ».

## Brouillon et publication

Créations et suppressions s'écrivent dans **votre brouillon** : les autres ne les voient qu'après publication. Les pastilles **nouveau** et **non publié** rappellent ce qui reste à publier.
