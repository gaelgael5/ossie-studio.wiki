L'écran **Personnalisation des diagrammes DMN** règle, pour tout l'espace, deux choses dans l'éditeur des [[Décisions|Cartographie-Décisions]] : **quels objets de la cartographie** chaque élément DMN peut désigner, et **le style des formes** selon le type de l'objet.

> **L'idée en 30 secondes.** Dans un diagramme DMN, une donnée d'entrée, une source de connaissance, une décision ou un modèle de connaissance (BKM) peut être rattaché à un objet de votre cartographie. Par défaut, tous les objets sont proposés. Cet écran permet de restreindre : par exemple, « une donnée d'entrée ne désigne qu'un objet métier ou un objet de données ». Il permet aussi de donner une couleur et un trait aux formes selon le type de l'objet, pour que le diagramme se lise d'un coup d'œil.

## Où le trouver

Menu **Cartographie**, onglet **Décisions**, bouton **Personnalisation**. Le bouton **Aide** de l'écran ouvre cette page.

L'écran est réservé aux personnes qui peuvent modifier la cartographie. Le réglage s'enregistre dans votre brouillon et se publie avec le reste de la cartographie (voir [[Brouillon et publication|Brouillon-et-publication]]).

## Objets admis par élément DMN

Un tableau : une ligne par **type ArchiMate** présent dans votre espace, une colonne par élément DMN :

| Colonne | Élément DMN |
|---|---|
| Donnée d'entrée | Input Data |
| Source de connaissance | Knowledge Source |
| Décision | Decision |
| Modèle de connaissance | Business Knowledge Model (BKM) |

Cochez une case pour admettre ce type dans cet élément. **Une colonne sans aucune case cochée admet tous les objets** : c'est le réglage de départ.

Le réglage porte sur les **types ArchiMate** (BusinessObject, DataObject, Principle…), pas sur les types de votre espace : il vaut pour tous les types de l'espace bâtis sur le même type ArchiMate, y compris ceux que vous créerez plus tard.

Une relation n'est jamais proposée : ce n'est pas un objet qu'on pose dans un diagramme.

### Ce que le réglage change

Le même réglage s'applique partout dans l'éditeur des décisions :
- la **boîte à outils** ne propose que les objets admis ;
- la fenêtre **Rattacher** ne liste que les objets admis pour l'élément choisi ;
- la **grille de propriétés**, à droite de l'éditeur, ne propose que les objets admis dans la liste de la référence ;
- à l'**enregistrement**, un élément qui désigne un type que le réglage n'admet plus est **signalé par un avertissement**, sans bloquer : la décision s'enregistre, et l'avertissement reste affiché à chaque ouverture tant que la référence n'est pas corrigée. Une référence vers une relation, elle, reste refusée.

### Quel élément devient un objet posé depuis la boîte à outils

Un objet posé depuis la boîte à outils devient sa **nature habituelle**, si elle l'admet : source de connaissance pour une contrainte, un principe ou une représentation ; donnée d'entrée pour les autres objets.

Si sa nature habituelle ne l'admet pas, il devient le **premier élément qui l'admet**, dans cet ordre : donnée d'entrée, source de connaissance, décision, modèle de connaissance. Un objet qu'aucun élément n'admet n'est pas proposé dans la boîte à outils.

## Style des formes

Un second tableau : une ligne par type ArchiMate, avec :

| Réglage | Usage |
|---|---|
| **Fond** | Couleur de remplissage de la forme. |
| **Trait** | Couleur du contour. |
| **Police** | Couleur du texte. |
| **Motif de trait** | Plein, Tirets ou Pointillés. |

« Standard » laisse le rendu habituel de l'éditeur ; le bouton **Retirer** à côté d'un réglage le remet à « Standard ».

Le style s'applique **quand on pose** un objet de ce type dans un diagramme. Les couleurs sont écrites dans le fichier DMN de la décision : changer le réglage ne recolore pas les formes déjà posées. Le motif de trait, lui, n'est pas écrit dans le fichier : l'éditeur le réapplique à chaque ouverture, d'après le réglage du moment.

## Types réglés absents de la cartographie

Si plus aucun type de votre espace ne repose sur un type ArchiMate réglé, l'écran le liste sous « Types réglés absents de la cartographie » : son réglage est sans effet dans l'éditeur. **Retirer** l'efface du réglage.

## Enregistrer

**Enregistrer** écrit le réglage dans `cartographie/personnalisation/dmn.yaml`, dans votre brouillon. L'éditeur des décisions en tient compte à la prochaine ouverture d'un diagramme.

Si le fichier a été abîmé (modifié à la main, par exemple), les entrées illisibles sont ignorées et signalées en haut de l'écran (« Réglage ignoré : … ») : l'éditeur des décisions continue de fonctionner. Un enregistrement depuis l'écran réécrit un fichier propre.

## Voir aussi

- [[Décisions|Cartographie-Décisions]] — la liste des décisions et leur éditeur.
- [[DMN en accéléré|DMN-en-accéléré]] — la notation DMN.
