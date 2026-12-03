L'écran **Objets** liste les objets de la cartographie de l'espace, et leurs relations. Cette page n'en décrit que la liste ; ce qu'on voit une fois un objet ouvert est expliqué dans [[Fiche d’un objet|Cartographie-Fiche-objet]], et les types eux-mêmes dans [[Types de la cartographie|Cartographie-Types]].

> **L'idée en 30 secondes.** Un **objet** est un élément de votre système d'information saisi à la main : une application, un processus métier, une capacité… Chaque objet a un **type** de l'espace et une **clé** unique dans ce type. Une **relation** relie deux objets ; elle est elle-même un objet, avec sa propre fiche. Cette liste sert à retrouver un objet et à l'ouvrir.

## Ce que montre l'écran

| Élément | Ce qu'il dit |
|---|---|
| **+ Nouvel objet** (en haut à droite) | Ouvre la fiche d'un nouvel objet. Visible si vous avez le droit de modifier. |
| Compteur **N objets · N relations** | Le nombre total d'objets et de relations de l'espace, quel que soit le filtre. |
| Pastilles de type | Un filtre rapide : **Tous**, puis un type par pastille, puis **Relations**. Chaque pastille porte son nombre d'objets. |
| Les objets | En **Vignettes** ou en **Liste**, selon votre choix. |

Par défaut, la liste montre les objets **sans les relations**. Pour voir les relations, choisissez la pastille **Relations**.

## Retrouver un objet

La barre du haut combine plusieurs réglages, qui se cumulent :

- **Rechercher par nom ou par clé…** : tapez une partie du nom ou de la clé ; la casse et les accents sont ignorés.
- **Type d'objet** : la même chose que les pastilles, en liste déroulante. **Tous les types** retire le filtre.
- **Trier** : **Nom A → Z**, **Nom Z → A** ou **Modifiés récemment**.
- **Regrouper** : **En vrac**, ou **Par type** (une section par type, avec son titre et son nombre d'objets).
- **Affichage** : **Vignettes** ou **Liste**.
- **Filtres** : un filtre sur n'importe quelle propriété (voir plus bas).
- **Colonnes** : en **Liste** seulement, ajoute des propriétés en colonnes (voir plus bas).

« Aucun objet ne correspond au filtre. » : élargissez la recherche ou le type. Si des filtres avancés sont actifs, le bouton **Retirer les filtres** les enlève tous d'un coup.

> 💡 Le tri, le regroupement, l'affichage, les colonnes ajoutées et les filtres sont retenus par votre navigateur d'une visite à l'autre. Le type filtré et la recherche figurent dans l'adresse de la page : vous pouvez la partager ou la mettre en favori. Et **← Retour aux objets**, depuis une fiche, vous ramène à la liste telle que vous l'aviez laissée.

## Filtrer sur une propriété

Le bouton **Filtres** ouvre un petit formulaire :

1. **Propriété** : choisissez-la dans **— Choisir une propriété —**. Sont proposés le **Nom**, la **Clé**, le **Type d’objet**, puis toutes les propriétés des types de l'espace, même si elles n'existent que sur certains types.
2. **Opérateur** : il dépend du genre de la propriété.

   | Genre | Opérateurs |
   |---|---|
   | Texte | **est égal à**, **contient**, **commence par**, **n’est pas égal à** |
   | Nombre | **est égal à**, **<**, **>**, **entre** |
   | Date | **avant**, **après**, **entre** |
   | Oui/Non | **est vrai**, **est faux** |
   | Liste de valeurs (et **Type d’objet**) | **est parmi** : cochez une ou plusieurs valeurs |
   | Tous | **est vide**, **n’est pas vide** |

3. **Valeur** : les valeurs déjà saisies dans les objets sont suggérées. Pour **entre**, une seconde borne **Jusqu’à** apparaît.
4. **Ajouter le filtre**.

Chaque filtre actif s'affiche en pastille sous la barre (« Propriété opérateur valeur »). La croix d'une pastille retire ce filtre.

- Les filtres se cumulent : un objet doit les remplir tous.
- Le texte se compare sans tenir compte de la casse ni des accents : « hamdi » trouve « EL HAMDI ».
- Pour une propriété à plusieurs valeurs, il suffit qu'une des valeurs remplisse la condition.
- Une propriété retirée de son type fait tomber son filtre, sans erreur.

## En vignettes

Chaque vignette résume un objet :

| Élément | Ce qu'il dit |
|---|---|
| Icône et type | L'icône ArchiMate du type et le titre du type de l'espace. |
| Pastille **nouveau** | L'objet a été créé dans votre brouillon et n'est pas encore publié. |
| Pastille **non publié** | L'objet a été modifié dans votre brouillon, pas encore publié. |
| **Nom**, puis **clé** | Le nom lisible, et la clé qui identifie l'objet dans son type. |
| Extrait | Le début de sa documentation, s'il en a une. |
| Propriétés | Quelques propriétés renseignées, sous forme de puces. |
| **N relations** | Le nombre de relations qui touchent l'objet. |
| Date | « créé le … » ou « modifié le … » ; « non publié » si l'objet n'existe encore que dans votre brouillon. |

- **Un clic sur la vignette** ouvre la fiche de l'objet.
- **Relier…** apparaît au survol de la vignette, si vous avez le droit de modifier. Il ouvre directement la fenêtre **Nouvelle relation**, avec cet objet pour source (voir [[Fiche d’un objet|Cartographie-Fiche-objet]]).
- La dernière vignette, **+ Nouvel objet** (« Choisir un type, saisir la clé et le nom »), fait la même chose que le bouton du haut. Elle n'apparaît pas quand le filtre **Relations** est actif.

## En liste

Un tableau, une ligne par objet :

| Colonne | Contenu |
|---|---|
| **Clé** | La clé de l'objet. |
| **Nom** | Le nom, avec les pastilles **nouveau** ou **non publié**. |
| **Type d'objet** | L'icône et le titre du type. |
| **Relations** | Le nombre de relations qui touchent l'objet. |
| **Modifié le** | La date de dernière modification, ou « — » si l'objet n'existe encore que dans votre brouillon. |

### Ajouter des colonnes

En **Liste**, le bouton **Colonnes** (suivi du nombre de colonnes ajoutées) liste toutes les propriétés des types de l'espace, chacune suivie des types qui la portent. Cochez celles à afficher : elles s'ajoutent après les colonnes fixes. Un objet dont le type n'a pas la propriété garde une case vide.

Un clic sur l'en-tête d'une colonne ajoutée trie la liste sur cette propriété (▲) ; un second clic inverse l'ordre (▼). Les objets sans valeur restent en bas. Ce tri l'emporte sur le réglage **Trier**.

Un clic sur une ligne (ou Entrée) ouvre la fiche de l'objet.

## Afficher plus d'objets

La liste montre les objets par paquets de 24. En bas, « N objets affichés sur N » et **Afficher N de plus** chargent le paquet suivant. Changer de type remet la liste au premier paquet.

## Créer un objet

1. **+ Nouvel objet**, en haut à droite ou en fin de vignettes.
2. Saisissez le nom, choisissez le type : la fiche se remplit à mesure.
3. **Créer**.

Le détail de la saisie (clé proposée, propriétés, documentation) est décrit dans [[Fiche d’un objet|Cartographie-Fiche-objet]]. Une relation, elle, ne se crée pas d'ici : on relie deux objets avec **Relier…**.

## Brouillon et publication

Tout ce que vous créez ou modifiez s'écrit dans **votre brouillon**. Les pastilles **nouveau** et **non publié** vous rappellent ce qui reste à publier ; les autres personnes ne le voient pas encore.

## Droits

| Droit | Ce qu'il permet |
|---|---|
| Cartographie · Consulter | Voir la liste et ouvrir les fiches. |
| Cartographie · Modifier | En plus : **+ Nouvel objet** et **Relier…**. |

Sans le droit de modifier, ou en consultant la version publiée, ces boutons n'apparaissent pas.
