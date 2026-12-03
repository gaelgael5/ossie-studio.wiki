L'écran **Types** de la cartographie liste les types d'objets de l'espace et permet d'en ajouter. Cette page n'en décrit que la liste ; une fois un type ouvert, voir [[Résumé d'un type|Cartographie-Type-Résumé]] et [[Propriétés d'un type|Cartographie-Type-Propriétés]]. Les objets eux-mêmes sont décrits dans [[Objets|Cartographie-Objets]].

> **L'idée en 30 secondes.** Un **type** dit quelle sorte d'objets vous décrivez dans la cartographie : « Application », « Serveur », « Processus de facturation »… Chaque type **repose sur un type ArchiMate 3.2** : il en reprend la notation et les relations permises. Plusieurs types de l'espace peuvent reposer sur le même type ArchiMate. Vous ajoutez ensuite vos propres propriétés à chaque type. Pour découvrir ArchiMate, voir [[ArchiMate en accéléré|ArchiMate-en-accéléré]].

## Ce que montre la liste

Chaque type occupe une vignette. Un clic sur la vignette ouvre la page du type.

| Élément | Ce qu'il dit |
|---|---|
| **Titre** | Le libellé du type. |
| Icône et nom ArchiMate | Le type ArchiMate sur lequel le type repose (« Composant applicatif », « Nœud »…). |
| **N propriétés** | Le nombre de propriétés ajoutées sur ce type. |
| **N objets** | Le nombre d'objets de ce type dans l'espace. |
| Pastille **nouveau** | Le type a été créé dans votre brouillon et n'est pas encore publié. |
| Pastille **non publié** | Le type existe déjà, mais vous l'avez modifié dans votre brouillon sans publier. |

En haut à droite, le bouton **Aide** ouvre cette page.

## Deux façons de ranger les vignettes

Le réglage **Vue** propose deux boutons :

- **En vrac** : toutes les vignettes à la suite.
- **Par type ArchiMate** : une section par type ArchiMate, avec son icône et le nombre de types entre parenthèses. Les sections suivent l'ordre des couches (Stratégie, Métier, Application, Technologie…), les relations en dernier. Un type ArchiMate sans type de l'espace n'a pas de section.

Ossie retient votre choix dans votre navigateur : vous le retrouvez à la visite suivante.

## Retrouver un type

La barre de filtres apparaît dès que l'espace a au moins un type.

- **Filtrer par nom…** : tapez une partie du libellé ou du slug ; la casse et les accents sont ignorés.
- **Couche** : un bouton par couche ArchiMate (Stratégie, Métier, Application, Technologie, Physique, Motivation, Mise en œuvre et migration, Autres), plus **Relations**. Vous pouvez en activer plusieurs ; un second clic désactive un bouton.
- **Type ArchiMate** : une liste des seuls types ArchiMate utilisés par l'espace. **Tous** retire ce filtre.

Les filtres se cumulent. « Aucun type ne correspond au filtre. » : élargissez l'un d'eux.

## Ajouter un type

Le bouton **+ Ajouter** figure en haut à droite, et aussi sous forme de vignette en fin de liste.

1. **+ Ajouter** ouvre la fenêtre **Ajouter un type**.
2. À gauche, choisissez le **Type d'objet ArchiMate** dans la liste, rangée par couche. Le champ **Rechercher un type…** la filtre.
3. À droite s'affiche ce que vous obtenez : la définition du type ArchiMate, la **Structure de données** de base, les **Propriétés propres à ce type ArchiMate**, les **Relations permises** et le **Fichier créé** (son chemin et son contenu).
4. Le **libellé** se remplit avec le nom du type ArchiMate tant que vous n'avez rien saisi. Corrigez-le si besoin ; le **slug** suit le libellé.
5. Pour certains types ArchiMate, un champ **Document de détail** apparaît : il dit quel document détaille les objets du type.
   - Sur **Processus métier** : **Aucun**, **BPMN (processus)** ou **DMN (décision)**. BPMN est proposé par défaut.
   - Sur **Interaction métier** ou **Interaction applicative** : **Aucun** ou **Séquence (diagramme de séquence)**. Séquence est proposé par défaut.
6. **Ajouter** crée le type dans votre brouillon. Le bouton reste grisé tant qu'il manque le type ArchiMate, le libellé ou le slug.

> ⚠️ Le slug devient le nom du fichier du type : il ne change plus après la création. Un slug déjà pris par un type de l'espace est refusé. Le type ArchiMate et le document de détail sont figés eux aussi.

Étape suivante : ouvrir le type pour lui ajouter des propriétés, voir [[Propriétés d'un type|Cartographie-Type-Propriétés]].

## Les structures de base

Tout objet a une **clé** (saisie, unique, figée) et un **nom** (le libellé affiché). Il peut avoir une **documentation** libre. Un type de relation ajoute la **source** et la **cible** : les clés des deux objets reliés. La fenêtre **Ajouter un type** les montre dans la **Structure de données**.

## Droits et lecture seule

- Sans le droit de modifier la cartographie, vous consultez la liste : ni bouton **+ Ajouter**, ni vignette d'ajout.
- Sur la version publiée, la liste est aussi en lecture seule.
- En lecture seule, un espace sans aucun type affiche « Aucun type pour l'instant. ». Avec le droit de modifier, vous voyez seulement la vignette **+ Ajouter**.

## Brouillon et publication

Tout ce que vous faites ici s'écrit dans **votre brouillon** : rien n'est visible des autres tant que ce n'est pas publié. Les pastilles **nouveau** et **non publié** vous rappellent ce qui reste à publier.
