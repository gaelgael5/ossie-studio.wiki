Tout le travail fait dans Ossie Studio vit dans un **espace**, et dans une **branche** de cet espace. Cette page explique ce que sont ces deux notions, comment choisir celles sur lesquelles vous travaillez, et ce que dit la barre du brouillon.

> **L'idée en 30 secondes.** Un **espace** rattache un dépôt Git à Ossie Studio. Une **branche** est une ligne de travail dans ce dépôt : la **branche de base**, et d'éventuelles **branches filles** tirées d'elle. En haut à droite, **Espace : …** et **Branche : …** disent où vous travaillez. Sur chaque branche, vous avez votre propre brouillon.

## Choisir son espace et sa branche

À droite du menu, deux listes :

- **Espace : …** : choisissez l'espace. La branche se règle alors sur une branche de ce nouvel espace.
- **Branche : …** : choisissez la branche.

Les écrans de travail (Sources, Curation, Référentiels, Cartographie, Contrats, Gouvernance…) montrent le contenu de la branche choisie. Votre navigateur retient votre choix d'une visite à l'autre ; la branche choisie est aussi enregistrée sur votre compte.

- **Espace : —** et **Branche : —** grisés : aucun espace n'existe encore. « Aucun espace — créez-en un dans « Espaces ». »
- Sur un espace sans branche, les écrans affichent « Aucune branche de travail dans cet espace. » et le lien **Choisir la branche de base →**.

> 💡 Les **Réglages** ne dépendent ni de l'espace ni de la branche : ils valent pour toute l'application.

## La liste des espaces

Le menu **Espaces** ouvre l'écran **Espaces Git**. Un espace Git rattache un dépôt où Ossie Studio pourra écrire, pousser et taguer.

| Colonne | Contenu |
|---|---|
| **Libellé** | Le nom de l'espace, et son slug dessous. |
| **Connexion** | La connexion à la forge qui donne accès au dépôt. |
| **Dépôt** | L'adresse du dépôt. |
| **État** | **valide** ou **en erreur**, selon la dernière épreuve. |
| **Dernière épreuve** | La date de la dernière vérification des droits. |
| **Actions** | **Éprouver** et **Supprimer**. |

- **Un clic sur une ligne** ouvre l'espace.
- **Éprouver** vérifie à nouveau que l'application a bien ses droits sur le dépôt.
- **Supprimer** retire l'espace après confirmation : « Supprimer cet espace ? Le dépôt n'est pas touché. »

« Aucun espace déclaré. » : la liste est vide.

### Créer un espace

1. **+ Nouvel espace**, en haut à droite.
2. Saisissez le **Nom de l'espace** ; le **Slug** se déduit du nom. Il ne se modifie plus ensuite.
3. Choisissez la **Connexion**, puis le **Dépôt** dans la liste de cette connexion.
4. **Éprouver les cinq droits et créer**.

Avant d'enregistrer, Ossie éprouve réellement ses cinq droits sur le dépôt : il pose une branche et un tag de vérification, puis les retire. Sur un dépôt vide, il pose la branche « main » ; c'est le seul effet durable. Si un droit manque, l'espace n'est pas créé et le message dit lequel : « Épreuve échouée — droit « … » : … ». Si un élément de vérification n'a pas pu être retiré, Ossie l'indique : « À supprimer à la main sur la forge : … ».

Les connexions aux forges se déclarent dans les [[Réglages|Réglages]] (**Forges**).

## L'écran d'un espace

L'écran **Branches de travail** a trois onglets : **Branches**, **Historique** et **Plugins**.

### La branche de base

La **branche de base** est celle sur laquelle l'espace travaille. Tant qu'elle n'existe pas, l'écran propose **Nouvelle branche de base** :

- choisissez une **Branche existante** du dépôt, la racine comprise (marquée « (racine) »), puis **Utiliser cette branche** ;
- ou **+ Créer une nouvelle branche** : saisissez le **Nom de la nouvelle branche** (par exemple `work/documentation`), tirée de la racine, puis **Créer la branche de base**. **Choisir plutôt une branche existante** revient au premier choix.

### Les branches filles

Une fois la base posée, **+ Nouvelle branche**, en haut à droite, crée une **branche fille**. Saisissez le **Nom de la branche** (par exemple `work/ma-fonctionnalite`), puis **Créer une branche fille**. La fille est tirée de la tête de la branche de base.

### Onglet Branches

| Élément | Ce qu'il dit |
|---|---|
| **Branche regardée** | La branche que vous regardez dans cet espace. La changer ici revient à la changer dans l'en-tête. |
| Tableau des branches | Le **Libellé**, le **Type** (**base** ou **fille**) et le nom Git de chaque branche. |
| **Mon brouillon** | Vos modifications sur la branche regardée, pas encore publiées. « N objet(s) modifié(s). » et **Voir les modifications**, qui ouvre la page de publication. Sinon : « Aucune modification en cours sur cette branche. » |
| **Versions** | Les versions enregistrées de la branche (voir plus bas). |
| **Mon identifiant de publication** | Votre jeton personnel pour la forge de l'espace (voir plus bas). |
| **Équipes de l'espace** | Les équipes rattachées à l'espace, et le profil qu'elles y reçoivent. |

### Les versions

Une **version** fige l'état publié de la branche regardée : un numéro, un libellé, un auteur, une date.

- **Enregistrer une version** : saisissez le **Libellé de la version**, puis cliquez. « Version N enregistrée. » Si rien n'a changé depuis une version de même libellé : « Version N : déjà enregistrée (même état, même libellé). »
- **Revenir à cette version**, sur une ligne du tableau : voir la section « Revenir à une version » de [[Brouillon et publication|Brouillon-et-publication]].

« Aucune version enregistrée sur cette branche. » : le tableau est vide.

### Mon identifiant de publication

Pour publier, Ossie utilise **votre** jeton personnel sur la forge : vos modifications partent sous votre nom.

| Élément | Ce qu'il dit |
|---|---|
| **Mon jeton pour …** | La forge concernée. |
| État | **à saisir**, **jamais testé**, **valide** ou **refusé**. |
| **jeton du compte …** | Le compte de forge auquel appartient le jeton, connu après **Tester le secret**. |

1. **Saisir le secret** : collez votre jeton, puis **Enregistrer**. Le jeton n'est jamais réaffiché.
2. **Tester le secret** : Ossie vérifie que le jeton a le droit d'écrire sur le dépôt.

Tant que le jeton n'est pas **valide**, la publication est bloquée.

### Onglet Historique

Le **Diagramme des versions** montre l'histoire du dépôt façon réseau ferroviaire : chaque branche est une ligne, les commits des arrêts, les versions des gares.

- Le survol d'un point en donne le détail.
- Un clic sur une gare sélectionne la version : sa ligne est encadrée dans le tableau des versions.
- **Versions seulement** n'affiche que les versions ; **Tout afficher** revient au détail.
- **Plus ancien** charge la suite de l'histoire.

### Onglet Plugins

**Plugins utilisés par l'espace** : les plugins de lecture utilisés par les sources de la branche regardée.

## La barre du brouillon

Sous le menu, sur les écrans d'une branche, une barre parle de **votre brouillon**. Elle ne s'affiche que si elle a quelque chose à dire :

- « N objet(s) ont changé côté publié depuis votre brouillon. » : quelqu'un a publié, entre-temps, des objets que vous avez aussi modifiés. **Voir les objets** passe en vue **Brouillon** pour les lister.
- En vue **Brouillon**, la barre liste vos objets modifiés :
  - le chemin de chaque objet et son état (**créé**, **modifié**, **supprimé**) ;
  - **a changé côté publié** quand l'objet a aussi changé chez les autres ;
  - **Ouvrir**, qui ouvre la fenêtre de fusion de l'objet ;
  - les **Impacts à traiter** ;
  - le nombre de fichiers en erreur ou à valider, et le lien **voir le détail sur la page de publication**.

Ces notions sont détaillées dans [[Brouillon et publication|Brouillon-et-publication]].

La barre n'apparaît pas dans les Réglages, qui ne dépendent d'aucune branche.

### La vue de la branche

La liste **Vue : …**, à droite du menu, change ce que montrent les écrans de la branche. Elle n'apparaît que si votre brouillon contient des modifications.

| Vue | Ce qu'on voit |
|---|---|
| **Fusionnée** | Le contenu publié, avec vos modifications par-dessus. C'est la vue par défaut. |
| **Publiée** | Le contenu publié seul, sans votre brouillon : ce que voient les autres. |
| **Brouillon** | Comme **Fusionnée**, et la barre du brouillon détaille vos modifications. |

Le choix est retenu par votre navigateur, branche par branche.

## Droits

| Droit (Espaces Git) | Ce qu'il permet |
|---|---|
| Consulter | Voir les espaces, leurs branches, et ouvrir la page de publication. |
| Créer un espace | Créer un espace, l'éprouver et le supprimer. |
| Travailler dans une branche | Poser la branche de base et créer des branches filles. |
| Publier | Publier son brouillon. |
| Ouvrir une PR vers la base | Publier par pull request. |
| Relire et fusionner | Voir sa publication fusionnée aussitôt, et traiter les publications des autres. |
| Enregistrer une version | Enregistrer une version, et revenir à une version. |

Une équipe rattachée à un espace donne à ses membres, sur cet espace seulement, les droits du profil choisi, en plus de leur profil de base.
