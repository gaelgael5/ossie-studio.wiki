La fiche d'un objet s'ouvre depuis la [[liste des objets|Cartographie-Objets]] : un clic sur une vignette ou une ligne, ou **+ Nouvel objet** pour en créer un. Cette page décrit la fiche elle-même ; ce qu'elle affiche dépend du réglage de son type, décrit dans [[Types de la cartographie|Cartographie-Types]].

> **L'idée en 30 secondes.** La fiche réunit tout ce qu'on sait d'un objet : son **identité** (nom, clé, type), sa **documentation**, ses **propriétés** tirées du type, et ses **relations** avec les autres objets. Un objet existant s'ouvre **en lecture** ; le crayon **Modifier l'objet** le passe en édition. Tout s'écrit dans votre brouillon jusqu'à la publication.

## L'en-tête

- **← Retour aux objets** ramène à la liste, avec le filtre et la recherche que vous aviez. Si vous êtes arrivé depuis la fiche d'un autre objet, le bouton porte son nom (**← Nom**) et y ramène.
- Le **nom** de l'objet, précédé de l'icône de son type et, s'il en a une, de sa pastille de couleur.
- Sous le nom : la **clé**, le **type** de l'espace, « repose sur … (ArchiMate) », et les pastilles **nouveau** ou **non publié**.
- À droite, si vous avez le droit de modifier : le crayon **Modifier l'objet** et **Supprimer**. En édition, ils laissent place à **Annuler** et **Enregistrer**, avec un compteur « N modifications · N erreurs ».

## Créer un objet

1. **Nom** : saisissez-le d'abord. La **clé** se calcule toute seule depuis le nom (majuscules, chiffres et tirets, par exemple `APP-BOUTIQUE`). Corrigez-la si besoin.
2. **Type d'objet** : choisissez-le dans **Choisir un type…**. Les propriétés du type apparaissent alors. S'il n'y a qu'un type possible, il est choisi d'office.
3. Renseignez les propriétés obligatoires, et la documentation si vous le souhaitez.
4. **Créer** : l'objet est créé dans votre brouillon et sa fiche s'ouvre. **Annuler** revient à la liste sans rien créer.

> ⚠️ La clé et le type sont **figés après la création** (marqués 🔒) : les relations, modèles et vues désignent l'objet par sa clé. Une clé doit être unique dans son type ; « Cette clé est déjà prise dans ce type. » vous le signale.

## Identité et documentation

Le bloc **Identité** regroupe le **Nom**, la **Clé** et le **Type d'objet**, puis la **Documentation**.

- La documentation est un texte mis en forme (titres, listes, liens…). « Pas encore de documentation. » tant qu'elle est vide.
- En édition, **✎ Rédiger** ouvre l'éditeur dans une grande fenêtre. **Appliquer** reporte le texte dans la fiche, qui reste à enregistrer ; la mention **● modifiée** le rappelle.

Certains champs peuvent être **calculés** par une règle du type : ils ne se saisissent pas, et portent la mention « Champ calculé : la valeur est posée par la règle du type à l'enregistrement. »

## Propriétés

Le bloc **Propriétés · Type** montre les propriétés que le type définit, rangées par catégorie.

- Les propriétés obligatoires et celles qui sont renseignées sont visibles. Les facultatives vides sont repliées : « N propriétés non renseignées ». En édition, **+ Renseigner une propriété** en ouvre une.
- En édition, un clic sur une valeur ouvre son champ. Le contrôle (texte, liste, date, oui/non…) suit le type de la propriété.
- Une propriété calculée porte la mention **calculé** et ne se modifie pas.
- **Valeurs contraintes** : les propriétés liées à un référentiel (ou à un autre type d'objet) se choisissent dans une liste (**Choisir une valeur…**). L'état s'affiche dessous (« présente dans le référentiel », « absente du référentiel… », « lien cassé… »), avec un lien **Voir dans le référentiel** ou **Voir l'objet**.
- « À renseigner avant d'enregistrer : … » liste les obligatoires encore vides.
- **Modifier le type ↗** ouvre la fiche du type, pour ajouter ou changer des propriétés.
- Une icône ⓘ à côté du nom d'une propriété montre son aide, quand le type en a réglé une.
- Une propriété peut s'afficher ou se cacher selon les autres valeurs de l'objet (condition d'affichage réglée dans le type) : la fiche suit la saisie en direct. La valeur d'un champ caché reste dans l'objet.
- L'horloge au bout de la ligne d'une propriété ouvre son historique : chaque changement avec sa date, son auteur et la valeur avant → après ; **Non commitée** pour ce que votre brouillon change encore ; **Voir plus** pour les plus anciens.

## Historique

Le bloc **Historique**, sous les propriétés, est replié : un clic sur son titre le déplie. Il liste les changements de l'objet, un par publication, du plus récent au plus ancien : la date, l'auteur, le message, puis chaque propriété changée (« propriété : avant → après »). Un texte long s'affiche « modifiée » : un clic déplie le texte **Avant** et **Après**. Ce que votre brouillon change encore figure en tête, marqué **Non commitée**. Vingt changements s'affichent d'abord ; **Voir plus** charge la suite. « Aucun changement enregistré » pour un objet sans historique.

## Enregistrer

- **Enregistrer** (ou Ctrl+S) écrit la fiche dans votre brouillon, puis la repasse en lecture. Le bouton reste grisé tant qu'il manque un nom ou une obligatoire, ou qu'une valeur est en erreur.
- **Annuler** rend les valeurs enregistrées et repasse en lecture.

> ⚠️ Quitter la fiche avec des modifications non enregistrées : Ossie vous propose **Rester**, **Quitter sans enregistrer** ou **Enregistrer et quitter**.

## Relations

Le bloc **Relations · N** liste les relations qui touchent l'objet, en deux groupes : **Sortantes** (l'objet est la source) et **Entrantes** (il est la cible).

- Chaque ligne montre le type de relation, son verbe ou son attribut (« écriture »…), puis l'objet lié.
- **Un clic sur la ligne** ouvre la fiche de la relation : une relation se modifie dans sa propre fiche.
- **Un clic sur le nom de l'objet lié** ouvre à droite le panneau **Règle : relation → objet**. On y règle les champs calculés de cette relation seule : cette règle l'emporte sur celle du couple de types et du type de relation, et la relation est réécrite à l'enregistrement (**Enregistrer la règle**). Le panneau propose aussi **Ouvrir la relation** et **Ouvrir** l'objet lié.
- L'œil déplie sous la ligne la description de la relation.
- **Filtrer les relations…** et, s'il y a plusieurs types de relation, une pastille par type pour n'en garder que certains.
- **Diagramme relation · N** (un bouton par type de relation) dessine l'objet au centre, ceux qui le relient à gauche, ceux qu'il relie à droite. Un clic sur une boîte ou une flèche en montre la description ; un double-clic ouvre sa fiche. Un panneau **Sources** / **Cibles** permet de décocher des objets pour alléger le dessin, le temps de la fenêtre.

### Relier l'objet à un autre

**+ Relier…** (droit de modifier) ouvre la fenêtre **Nouvelle relation**, en trois étapes :

1. **Cible** : cherchez l'objet (ou la relation) à relier. Seuls les types que l'objet peut relier sont proposés. Si la cible n'existe pas encore, **+ Créer un objet** (ou « créez-la ») ouvre une fiche de création ; une fois l'objet créé, vous revenez ici avec lui pour cible.
2. **Type de relation** : les types permis par ArchiMate entre les deux objets. S'il n'y en a qu'un, il est coché d'office.
3. **La relation** : le **Nom** est proposé (verbe + nom de la cible), la **Clé** suit le nom ; renseignez les propriétés obligatoires.

**Créer la relation** l'enregistre dans votre brouillon et ouvre sa fiche. Sa documentation se rédige ensuite dans cette fiche.

## Présentations et vues des relations

Le type peut régler des **présentations** : elles s'affichent en bandeau, sur toute la largeur, sous l'identité. Les relations qu'une présentation montre **sortent de la liste des relations**.

| Format | Ce qu'il montre |
|---|---|
| Chevrons | Les objets reliés en une rangée de chevrons, dans l'ordre d'une propriété (les étapes d'une chaîne de valeur). |
| Tableau | Les objets reliés en lignes, avec des colonnes choisies. Un clic sur un en-tête trie ; **Filtrer le tableau…** apparaît pour les longues listes. |
| Arbre | La même relation suivie de niveau en niveau. **Tout déplier**, **Tout replier** ; « déjà présent plus haut » signale une répétition. |
| Carte de capacités | Une rangée de chevrons, et sous chacun une colonne de cartes (les sous-capacités) avec leurs étiquettes. |
| Treemap | Une surface découpée en blocs proportionnels, un par objet relié, et dedans un bloc par objet du niveau suivant. |

Un clic sur un élément (chevron, ligne, nœud, carte, bloc) affiche sa documentation sous le bandeau, avec **Ouvrir la fiche ↗**.

Le type peut aussi régler des **vues**, affichées sous les présentations. Elles croisent plusieurs relations ou plusieurs niveaux, et laissent les relations dans la liste :

- **Matrice** : un tableau croisé d'objets, chaque case comptant les relations (modes **Couverture** et **Échanges**). Un clic sur une case liste les relations comptées.
- **Sankey** : à gauche les objets qui arrivent sur celui-ci, à droite ceux vers qui il part, en rubans d'épaisseur proportionnelle.
- **Voisinage** : l'objet au centre, ses voisins en cercles concentriques. Le sélecteur **Profondeur** change le nombre de niveaux ; **Simuler l'indisponibilité de …** montre les objets impactés, directement ou non.

## Les autres blocs

| Bloc | Quand il apparaît | Ce qu'il permet |
|---|---|---|
| **Détail BPMN** | Le type se détaille en BPMN. | Les processus qui détaillent l'objet. Voir [[Processus|Cartographie-Processus]]. |
| **Détail DMN** | Le type se détaille en DMN. | Les décisions qui détaillent l'objet. Voir [[Décisions|Cartographie-Décisions]]. |
| **Détail séquence** | Le type se détaille en séquence. | Les diagrammes de séquence qui détaillent l'objet. Voir [[Séquences|Cartographie-Séquences]]. |
| **Modèles** | L'objet figure dans des modèles. | La liste des [[modèles|Cartographie-Modèles]] qui le retiennent, chacun cliquable. |
| **Fichier** | Toujours. | Le fichier de l'objet dans le dépôt (nommé d'après son type et sa clé), ses dates et auteurs de création et de modification, ou « pas encore publié : seulement dans votre brouillon ». |

### Les documents de détail

Un objet peut être détaillé par plusieurs documents du même standard : plusieurs processus BPMN, plusieurs décisions DMN ou plusieurs diagrammes de séquence. Le titre du bloc donne leur nombre ; chaque document est un lien qui l'ouvre, suivi de sa clé.

Avec le droit de modifier :

- **+ Nouveau** ouvre la fenêtre de création du document, déjà rattaché à cet objet.
- **Rattacher un existant…** : choisissez le document dans **Choisir un document…**, puis **Rattacher**. Un document qui détaille déjà un autre objet porte la mention « détaille déjà … » : le rattacher ici le retire de l'autre, car un document ne détaille qu'un objet. « Aucun autre document à rattacher. » si tous sont déjà là.

Sans le droit de modifier, un objet sans document affiche « Aucun détail BPMN. », « Aucun détail DMN. » ou « Aucun détail séquence. ».

## La fiche d'une relation

Une relation a la même fiche, avec quelques différences :

- un bandeau **Source** → **Cible**, où un clic sur un nom ouvre la fiche de l'objet. Source, cible et type sont figés : pour changer d'extrémité, supprimez la relation et créez-en une autre ;
- un bloc **Règle ArchiMate** : les relations qu'ArchiMate permet entre ces deux types ;
- le bloc des relations s'appelle **Relations sur cette relation** : une relation peut elle-même être reliée.

## Supprimer l'objet

1. **Supprimer**, dans l'en-tête (fiche en lecture, droit de modifier).
2. **Confirmer la suppression**, ou **Annuler**.

L'objet est supprimé dans votre brouillon et vous revenez à la liste. Le bouton est grisé tant que l'objet est utilisé : une note dit par quelles relations ou quels modèles. Supprimez d'abord ces relations, ou retirez l'objet de ces modèles.

## Droits

| Droit | Ce qu'il permet |
|---|---|
| Cartographie · Consulter | Ouvrir les fiches et les lire. |
| Cartographie · Modifier | Créer, modifier, relier, régler les champs calculés d'une relation, supprimer. |

Sans le droit de modifier, la fiche reste en lecture : ni crayon, ni **Supprimer**, ni **+ Relier…**.
