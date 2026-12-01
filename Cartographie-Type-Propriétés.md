L'onglet **Propriétés** de la page d'un type décrit les données que portent ses objets. Cette page ne couvre que cet onglet ; l'en-tête de la page (renommer, **Enregistrer**, **Supprimer le type**) est décrit dans [[Résumé d'un type|Cartographie-Type-Résumé]].

> **L'idée en 30 secondes.** Chaque objet a déjà les propriétés de base d'ArchiMate (clé, nom, documentation). Ici, vous **ajoutez vos propres propriétés** : un texte, un nombre, une liste… À gauche, la liste des propriétés ; à droite, l'**Inspecteur** règle celle que vous avez choisie : catégorie, contrainte, calcul, valeur par défaut. Rien n'est écrit avant **Enregistrer**, en haut de la page.

## Les deux parties de l'écran

| Partie | Contenu |
|---|---|
| Gauche : **Propriétés** | Les propriétés **Ajoutées sur ce type**, puis les **Catégories**, puis les **Propriétés de base ArchiMate · lecture seule**. |
| Droite : **Inspecteur** et **YAML** | Deux onglets. L'Inspecteur règle la propriété choisie ; le YAML montre le fichier du type. |

Une barre verticale sépare les deux parties : faites-la glisser pour élargir l'une ou l'autre. Ossie retient l'onglet de droite choisi.

## Ajouter et modifier des propriétés

La liste **Ajoutées sur ce type** montre une carte par propriété.

1. **Ajouter un champ** ouvre le formulaire d'ajout.
2. Saisissez le **Nom du champ** et choisissez le **Type de champ** : **Texte**, **Nombre**, **Oui/Non**, **Groupe** (des champs regroupés) ou **Liste**.
3. Cochez **Champ obligatoire** si chaque objet doit la renseigner.
4. Validez, puis **Enregistrer** en haut de la page.

Le nom technique s'écrit en minuscules, chiffres et `_`, et commence par une lettre. Si vous saisissez un nom hors de cette règle (« Date de mise en service »), Ossie en tire le nom technique et garde votre saisie comme libellé.

**Supprimer le champ** retire une propriété. Si des objets la renseignent, l'enregistrement demande une confirmation : « La propriété … est renseignée dans N objets : leurs valeurs seront retirées. ». **Retirer les valeurs et enregistrer** confirme ; **Annuler** renonce.

## Les catégories

Les catégories sont les sections de la fiche d'un objet. Une propriété ajoutée a au plus une catégorie ; sans catégorie, elle s'affiche en dernier, dans « Sans catégorie ».

- **+ Nouvelle catégorie** : saisissez le **Libellé** (le **Slug** suit), puis **Créer**.
- Sur chaque catégorie : le nombre de propriétés rangées, un crayon pour la renommer, des flèches pour la monter ou la descendre, une corbeille pour la supprimer. Ses propriétés passent alors « Sans catégorie ».
- On range une propriété dans une catégorie depuis l'Inspecteur.

## Les propriétés de base ArchiMate

Elles viennent du type ArchiMate et ne se modifient pas (cadenas 🔒) :

- **cle**, **nom** et **documentation**, pour tout type ;
- **source** et **cible**, en plus, pour un type de relation ;
- les propriétés propres au type ArchiMate, s'il en a, avec leurs valeurs permises.

Un clic sur **cle**, **nom** ou **documentation** ouvre l'Inspecteur. Seul leur **calcul** s'y règle (voir plus bas). Une pastille **calculé** signale celles qui ont un calcul.

## L'Inspecteur

Choisissez une propriété dans la liste de gauche : l'Inspecteur montre son nom, son type et ses réglages. Sans choix, il affiche « Choisissez une propriété dans la liste pour voir ses réglages. ».

| Réglage | Ce qu'il fait |
|---|---|
| **Catégorie** | La section de la fiche où la propriété s'affiche. **+ Nouvelle catégorie…** la crée sur place. |
| **Contrainte** | Les valeurs admises : **Aucune**, **Référentiel…** (puis lequel), un type de la cartographie (la valeur est la clé d'un objet de ce type) ou un domaine (la valeur est le nom d'un dataset de ce domaine). |
| **Champ calculé** | **Calculer cette valeur** : un template JSLT calcule la valeur à partir de l'objet et de ses relations. |
| **Libellé** | Le libellé affiché de la propriété. |
| **Valeur par défaut** | La valeur proposée à la saisie. Elle doit respecter les règles de la propriété. |
| **Plusieurs lignes** | Pour un texte : saisie dans une zone de plusieurs lignes. |
| **Contrôle de la fiche** | Le contrôle qu'aura la fiche d'un objet (Liste, Date, Interrupteur…), déduit des réglages. Lecture seule. |
| **Masquer dans les fiches** | Les fiches des objets ne montrent plus ce champ ; ses valeurs restent dans les objets. Impossible pour une propriété obligatoire. |

Un réglage modifié porte un trait de couleur jusqu'à l'enregistrement.

### Contrainte vers un référentiel

Seuls les référentiels à clé simple sont proposés. Un référentiel dont la clé n'a pas le même type que la propriété apparaît grisé. Sur la fiche d'un objet, la valeur se choisit alors dans le référentiel.

### Champ calculé

1. Cochez **Calculer cette valeur**.
2. Écrivez le template JSLT. L'aide rappelle les données disponibles : clé, nom, documentation, propriétés et relations de l'objet.
3. Choisissez le **Recalcul** : **À chaque enregistrement** (la valeur est alors en lecture seule sur la fiche) ou **Une seule fois, à la création** (modifiable ensuite).

### Boutons de l'Inspecteur

Pour une propriété déjà enregistrée :

- **Voir l'exhaustivité de la propriété** : les valeurs distinctes saisies dans les objets, avec leur nombre d'objets. Vous pouvez cocher des valeurs et **Créer le référentiel** : la contrainte de la propriété est alors pré-remplie vers ce nouveau référentiel, à enregistrer avec le type.
- **Personnaliser l'affichage** : une fois enregistrée une contrainte vers un référentiel. Pour chaque valeur du référentiel, choisissez une **Icône** et sa **Couleur** : elle s'affiche devant la valeur sur la fiche des objets.

### Autres réglages

Les réglages écrits à la main dans le YAML apparaissent sous **Autres réglages, à modifier dans le YAML**, marqués **YAML**. Ils se modifient dans l'onglet YAML.

## L'onglet YAML

Il montre le fichier du type, qui suit chaque modification de la liste ou de l'Inspecteur, et inversement. **Copier** copie son texte. Si le YAML devient illisible, la liste et l'Inspecteur l'indiquent : corrigez-le, rien n'est perdu.

## Ce qui bloque l'enregistrement

- Un réglage refusé dans l'Inspecteur, comme une valeur par défaut hors des règles.
- Un libellé de type vide, un type ArchiMate modifié dans le YAML, ou une clé que le fichier d'un type ne garde pas.
- Un changement qui rendrait des objets invalides : « Refusé à l'enregistrement : ces objets deviendraient invalides. », avec les objets concernés regroupés.

## Droits et lecture seule

Sans le droit de modifier la cartographie, l'onglet se consulte seulement : la liste, l'Inspecteur et le YAML ne se modifient pas. **Créer le référentiel**, depuis l'exhaustivité, demande en plus le droit de modifier les référentiels.

## Depuis la fiche d'un objet

La fenêtre **Modifier le type « … »**, ouverte depuis la fiche d'un objet, reprend cet onglet tel quel, avec ses propres boutons **Annuler**, **Enregistrer** et **Fermer**.
