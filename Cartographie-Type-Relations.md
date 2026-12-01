L'onglet **Relations** de la page d'un type dit comment les objets de ce type se relient aux autres, et comment ces relations s'affichent. Son contenu change selon que le type est un **type d'objet** (une application, un processus…) ou un **type de relation** (un flux, une composition…). Les propriétés du type sont décrites dans [[Propriétés d'un type|Cartographie-Type-Propriétés]], la création des relations entre objets dans [[Fiche d'un objet|Cartographie-Fiche-objet]].

> **L'idée en 30 secondes.** ArchiMate fixe quelles relations sont permises entre deux types. Ici, vous **ajustez** cette règle pour votre espace : vous désactivez une cible permise, ou vous en ajoutez une hors ArchiMate. Pour un type d'objet, vous réglez aussi la façon dont la fiche montre ses objets reliés. Pour un type de relation, vous réglez son texte d'aide et ses étiquettes dans les diagrammes.

## Relations permises (tous les types)

Le bloc principal liste, pour chaque type de relation de l'espace, les types cibles acceptés depuis ce type. Chaque ligne se lit de gauche à droite :

| Élément | Ce qu'il dit |
|---|---|
| Carte **Source** | Le type que vous regardez, avec son icône ArchiMate. |
| Bloc du milieu | Le type de relation. Sa case active ou désactive **toute** la relation d'un coup. |
| **Cibles acceptées** | Les types vers lesquels la relation est permise, une case par type. |
| Pastille **désactivée** | Une cible permise par ArchiMate, que vous avez décochée. Elle reste visible, grisée. |
| Pastille **hors ArchiMate** | Une cible que vous avez ajoutée, qu'ArchiMate ne prévoit pas. |
| Pastille **calculé** | Ce couple porte au moins un champ calculé (voir plus bas). |

- Les cibles d'ArchiMate sont **cochées par défaut**. Décochées, elles ne disparaissent jamais : vous pouvez les recocher.
- **+ Ajouter une cible…** : ajoute un type cible hors ArchiMate à cette relation.
- **+ Ajouter une relation…** (sous la liste) : fait apparaître un type de relation qu'ArchiMate ne permet pas depuis ce type. Ajoutez-lui ensuite une cible.
- « Aucun type de relation dans l'espace » : aucune ligne à montrer pour l'instant.

Ces choix s'enregistrent avec le type, par le bouton **Enregistrer** en haut de la page. Le serveur vérifie la règle à l'enregistrement : si des relations existantes deviennent interdites, il refuse et les liste.

> ⚠️ Si la page signale des écarts devenus caducs (un type supprimé, par exemple), le bouton **Corriger : retirer ces écarts du fichier du type** les nettoie.

### Champs calculés d'un couple

Un clic sur le **nom** d'une cible (pas sur sa case) ouvre à droite le panneau **Champs calculés : relation → cible**. Il concerne les propriétés des **relations** de ce couple, pas celles des objets reliés.

1. Le panneau liste la clé, le nom, la documentation et les propriétés du type de relation.
2. Cochez **Calculer …** sur une propriété, puis écrivez son template JSLT.
3. Choisissez le **Recalcul** : **À chaque enregistrement** (la valeur est alors en lecture seule sur la fiche) ou **Une seule fois, à la création** (modifiable ensuite).
4. **Enregistrer** en haut de la page : la règle s'enregistre avec ce type (le type source).

Si le type de relation porte déjà une règle pour cette propriété, le panneau l'indique (« Sans règle ici, celle du type de relation s'applique »). La règle du couple l'emporte sur elle. **Fermer** referme le panneau.

## Pour un type d'objet

Au-dessus des relations permises, deux blocs règlent la fiche des objets de ce type. Chacun a son propre bouton d'enregistrement.

### Présentation dans la fiche des objets

Une présentation montre les objets reliés par un type de relation **sous la description de la fiche**. Ces relations ne figurent plus alors dans la liste des relations de la fiche. Jusqu'à 5 présentations.

| Réglage | Usage |
|---|---|
| Format | **Chevrons**, **Tableau**, **Arbre**, **Carte de capacités** ou **Treemap**. |
| Relation | Le type de relation montré (**Choisir une relation…**). |
| Sens | **sortantes (l'objet est la source)** ou **entrantes (l'objet est la cible)**. |
| Objets | Les types d'objet montrés ; par défaut **Objets : tous les types**. |
| Ordre | **Ordre : par nom**, ou une propriété de la relation, ou de l'objet relié. |
| Titre du bloc | Facultatif. Vide, la fiche garde le nom du type de relation. |

Selon le format, d'autres réglages apparaissent :

- **Tableau** : les colonnes après le nom (**+ Colonne…**), à déplacer ou retirer.
- **Arbre** : la **Profondeur** (3 par défaut, 5 au plus) et des **Étiquettes** sur les nœuds (**+ Étiquettes**).
- **Carte de capacités** : les étiquettes, avec une couleur, et le texte d'une carte sans étiquette (par défaut « en amélioration continue »).
- **Treemap** : le texte d'un bloc sans valeur, la taille des blocs (identique, nombre d'objets reliés, ou propriété numérique) et leur couleur.

**+ Ajouter une présentation**, puis **Enregistrer la présentation**. Le bouton reste grisé tant qu'une ligne n'a pas de relation choisie. **Annuler** revient à la version enregistrée.

### Vues des relations

Des vues qui croisent plusieurs relations ou plusieurs niveaux : **Matrice**, **Sankey**, **Voisinage**. Elles s'affichent sous les présentations dans la fiche ; les relations qu'elles montrent restent dans la liste des relations.

- **+ Ajouter une vue**, choisissez le format, puis réglez ses champs. Jusqu'à 5 vues.
- Un titre facultatif remplace le nom du format.
- Les flèches changent l'ordre d'affichage ; la croix retire la vue.
- **Enregistrer les vues** garde le tout.

## Pour un type de relation

Deux blocs s'ajoutent au-dessus des relations permises.

### Définition

Le texte montré sous ce type dans les fenêtres **Relier**, pour aider à choisir la bonne relation. Vide, c'est la définition d'ArchiMate qui s'affiche ; la page la rappelle. 500 caractères au plus. **Enregistrer la définition**.

### Étiquettes dans les diagrammes

Ce qui s'écrit sur les liens de ce type dans les diagrammes ArchiMate. Sans étiquette, le nom de la relation s'affiche. Jusqu'à 10 étiquettes, dans l'ordre : **la première au-dessus du trait, les suivantes en dessous**.

| Réglage | Usage |
|---|---|
| Valeur | **Nom de la relation**, **Clé**, une propriété du type, ou **Texte fixe…** |
| **Couleur** | Cochée, choisissez la couleur du texte. |
| **Fond** | Cochée, choisissez une couleur de fond (jaune pâle par défaut). |
| **Marge haute** / **Marge basse** | Un écart en pixels entre l'étiquette et ce qui la précède ou la suit : le trait ou l'étiquette voisine (200 au plus). |
| **Largeur** | La largeur de l'étiquette en pixels, de 40 à 600 (90 si vide). Un texte long tient sur moins de lignes. Une étiquette élargie à la souris dans un diagramme garde sa propre largeur. |

- Les flèches montent ou descendent une étiquette ; la croix la retire.
- L'**Aperçu** montre la pile autour du trait, avec couleurs, fonds, marges et largeurs.
- **+ Ajouter une étiquette**, puis **Enregistrer les étiquettes**.

Une étiquette dont la valeur est vide n'est pas dessinée. Dans le diagramme, chaque étiquette se déplace à la souris.

## Droits

Sans le droit de modifier la cartographie, l'onglet se consulte : cases et listes sont grisées, les boutons d'ajout et d'enregistrement n'apparaissent pas. Tout ce que vous enregistrez va dans **votre brouillon**, jusqu'à la publication.
