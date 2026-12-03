Dans Ossie Studio, rien de ce que vous modifiez n'est visible des autres tant que vous ne l'avez pas publié. Cette page explique la règle du brouillon, puis la page **Publier mes modifications**, geste par geste.

> **L'idée en 30 secondes.** Tout ce que vous créez, modifiez ou supprimez s'écrit dans **votre brouillon**, sur la branche où vous êtes. Vous seul le voyez. **Publier** envoie le brouillon dans le dépôt Git, en un commit, sous votre nom et avec votre jeton. On ne publie que ce qui est **valide** : une erreur, où qu'elle soit dans l'espace, bloque la publication.

## La règle : tout s'écrit dans votre brouillon

- Chaque personne a **son** brouillon, sur chaque branche.
- Les écrans vous montrent le contenu publié, avec vos modifications par-dessus (vue **Fusionnée**). Les pastilles **nouveau** et **non publié** des listes signalent ce qui n'existe encore que chez vous.
- Les autres ne voient rien de votre brouillon. Vous ne voyez pas le leur.
- Rien ne part avant que vous cliquiez sur **Publier**.

Ce qui écrit dans votre brouillon : vos saisies à l'écran, les imports, les collectes, mais aussi les modifications du compagnon une fois acceptées.

## Ouvrir la page de publication

Trois chemins y mènent :

- **Publier (N)**, dans votre menu personnel (votre adresse email, en haut à droite) ;
- **Voir les modifications**, dans la section **Mon brouillon** de l'écran d'un espace ;
- **voir le détail sur la page de publication**, dans la barre du brouillon.

La page s'intitule **Publier mes modifications** : « Vos modifications partent en un commit, sous votre nom, avec votre jeton. Seul ce qui est valide et conforme peut être publié. »

En haut à droite :

| Bouton | Ce qu'il fait |
|---|---|
| **Voir les modifications (N)** | Descend jusqu'à **Mes modifications**. |
| **Sauvegarder mon brouillon (.zip)** | Télécharge une archive de votre brouillon (voir plus bas). |
| **Restaurer une sauvegarde (.zip)** | Redépose une archive dans votre brouillon (voir plus bas). |

## La validation

À l'ouverture de la page, Ossie demande une passe de validation de votre vue : le contenu publié de la branche, plus votre brouillon. La page n'attend pas : elle se met à jour au fil de la passe.

| Élément | Ce qu'il dit |
|---|---|
| Titre | « Validation en cours — N fichiers validés sur N », « Validation en attente — N demandes avant la vôtre », « N fichiers à valider », « N fichiers en erreur » ou « Tout est valide ». |
| **dernière passe complète : …** | Quand la dernière passe complète a eu lieu, et pourquoi (après un import, après une collecte, page de publication…). |
| Barre colorée | La part de fichiers **valides**, **en erreur**, avec **information**, et **à valider**. |
| **Fichiers présents sur le disque : … · dans l'index : …** | Ossie compare le dépôt à ce qu'il connaît. Un fichier modifié hors de l'application est signalé **nouveau sur le disque**. |
| **File de validation : …** | Où en est votre demande de validation. |

« La dernière passe a échoué : la vue n'est pas validée. » : rouvrez la page pour en demander une autre.

### La liste des fichiers

Sous **Afficher**, des pastilles filtrent les fichiers, chacune avec son nombre : **Tous**, **À problème** (par défaut), **En erreur**, **Informations**, **À valider**, **Mes modifications**. La recherche **Rechercher un chemin, une clé…** affine la liste.

| Colonne | Contenu |
|---|---|
| **Fichier** | Le chemin du fichier. Un clic ouvre l'écran du document, quand il en a un. |
| **Type de document** | La nature du fichier (objet de cartographie, référentiel, domaine…). |
| **Brouillon** | **créé**, **modifié** ou **supprimé** si le fichier est dans votre brouillon ; **hors brouillon** sinon. |
| **Validation** | **valide**, **erreur**, **information**, **à valider** ou **supprimé**. |
| **Problèmes** | Les problèmes trouvés. Un clic les déplie, avec leur niveau et les liens **Ouvrir le document** ou **Voir le type et ses relations permises**. |

- Un problème est **bloquant** ou **informatif**. Seuls les problèmes bloquants empêchent de publier.
- **déjà en erreur dans la version publiée** : l'erreur existait avant votre brouillon. Elle bloque quand même (voir la règle d'or).
- **ne bloque pas (raw)** : les données brutes collectées n'ont aucune contrainte bloquante.

La liste montre au plus 200 fichiers : « N fichiers affichés sur N : affinez avec le filtre ou la recherche. »

### La règle d'or

L'encadré **Règle d'or**, en bas de page, la rappelle :

> On ne publie que ce qui est valide et conforme, dans tout l'espace. Une erreur bloque la publication, même si elle existait avant votre brouillon : sinon personne ne la corrige.

Chaque fichier est validé selon son type de document : le document lui-même, ses références, et les règles entre fichiers.

## Mes modifications

La section **Mes modifications** range votre brouillon en blocs, d'après la partie de l'espace concernée : **Cartographie**, **Contrats**, **Domaines**, **Gouvernance**, **Référentiels**, **Sources**, **Autres**. Chaque bloc est replié à l'ouverture de la page.

- L'en-tête d'un bloc donne son nombre de fichiers et le décompte par état (**créé**, **modifié**, **supprimé**). **en conflit** s'y affiche dès qu'un de ses fichiers l'est, même replié.
- Déplié, un bloc montre ses fichiers en arborescence de dossiers. Un dossier de plus de 20 fichiers est replié d'office.
- Le bloc **Sources** range les fichiers source par source : **Objets raw**, **Assets**, **Assets orphelins**, **Autres fichiers**.
- **Un clic sur un fichier** ouvre sa fenêtre de fusion (voir plus bas).

« Aucune modification en cours sur cette branche. » : votre brouillon est vide.

### Annuler une modification

Le bouton **↶** annule des modifications de votre brouillon. Il se trouve :

- sur un fichier : **Annuler la modification : …** ;
- sur un dossier : toutes les modifications du dossier ;
- sur un bloc : toutes celles du bloc ;
- à côté du titre **Mes modifications** : **Tout annuler**.

La fenêtre **Annuler des modifications** liste ce qui sera annulé : « N objets reviennent à la version publiée. » Si des objets ont été créés dans votre brouillon, elle prévient : « N objets ont été créés dans le brouillon : ils seront perdus définitivement. » Confirmez avec **Annuler N modifications**, ou renoncez avec **Annuler**.

> 💡 Annuler un dossier de source défait d'un coup la suppression de toute une source.

Pendant qu'une publication est en attente, votre brouillon est figé : les boutons d'annulation disparaissent.

## La fusion, en cas de conflit

Pendant que vous travaillez, d'autres publient. Quand un objet de votre brouillon a aussi changé côté publié, il est marqué **a changé côté publié**, et la barre du brouillon le signale.

Un clic sur l'objet ouvre la fenêtre **Fusion de …**, presque plein écran. Ce qu'elle montre dépend du cas :

| Cas | Ce que dit la fenêtre |
|---|---|
| Rien n'a changé côté publié | « Rien n'a changé côté publié : correspondance de vos modifications. » Lecture seule. |
| Nouveau fichier | « Nouveau fichier : il n'existe pas encore côté publié, rien à fusionner. Voici ce que vous allez publier. » |
| Objet collecté | « Objet collecté : sa fusion se consulte sans se modifier. Une nouvelle collecte le met à jour. » |
| Changements qui ne se chevauchent pas | « Les changements ne se chevauchent pas : fusion proposée, à valider. » |
| Conflit | « Certaines propriétés ont changé des deux côtés : choisissez. » |
| Suppression d'un côté | « Cet objet a été supprimé côté publié alors que vous l'avez modifié. » ou l'inverse. |

Pour fusionner, la fenêtre présente trois colonnes : **Publiée**, **Résultat** et **Mon brouillon**.

- Les flèches **Prendre la version publiée** et **Prendre votre version** recopient un bloc dans le résultat.
- La colonne **Résultat** se modifie aussi directement.
- **Afficher la base** montre en plus la **Départ** : l'état de l'objet au début de votre brouillon.
- Le compteur dit « N conflits à trancher », puis **Conflits résolus**.
- **Valider la fusion** enregistre le résultat dans votre brouillon. Elle n'est possible qu'une fois tous les conflits tranchés, quand le résultat ne contient plus de marque de conflit.

Pour une suppression, choisissez **Garder ma version**, **Garder la version publiée** ou **Accepter la suppression**, puis **Valider la fusion**.

**Annuler**, **Fermer**, Échap ou un clic autour de la fenêtre la referment sans rien enregistrer.

## Les impacts

Modifier un objet peut toucher d'autres objets qui le lisent, hors de votre brouillon. La section **Impacts à traiter : N** les liste :

- le chemin de l'objet touché, et **lit …** : l'objet modifié qu'il lit ;
- **Voir le changement** ouvre la fusion de l'objet modifié ;
- **Vérifié, rien à corriger** le marque comme vu ; il affiche alors **vérifié**.

Pour traiter un impact, corrigez l'objet touché (il entre dans votre brouillon) ou marquez-le vérifié. Tant qu'il en reste, la publication est bloquée.

## Publier

En bas de page :

1. Saisissez le **Commentaire du commit**. Il est obligatoire.
2. Lisez **Ce qui bloque la publication**, s'il s'affiche.
3. **Publier**.

Le bouton **Publier** n'est actif que si rien ne bloque. Chaque raison est dite :

| Message | Que faire |
|---|---|
| « Vous n'avez pas le droit de publier sur cet espace. » | Demander le droit « Publier ». |
| « Rien à publier : votre brouillon est vide. » | — |
| « Des objets sont en conflit : ouvrez-les pour fusionner. » | Ouvrir les fichiers **en conflit** et valider la fusion. |
| « Des impacts restent à corriger ou à marquer « vérifié ». » | Traiter les impacts. |
| « N fichiers en erreur, dont N hors de votre brouillon : il faut les corriger pour publier. » | Corriger les erreurs, même celles d'avant votre brouillon. |
| « La validation n'est pas terminée… » ou « Validation en cours… » | Attendre la fin de la passe. |
| « La dernière passe de validation a échoué : rouvrez la page pour en demander une autre. » | Rouvrir la page. |
| « Votre jeton personnel n'est pas saisi. » ou « … n'est pas valide (à tester). » | **Saisir le secret**, puis **Tester le secret**, juste au-dessus. |
| « Vous avez déjà une publication en attente… » | Voir **Publication en attente**. |
| « N publications attendent d'être traitées sur cette branche… » | Voir **La file des publications**. |
| « Une publication est en cours sur cette branche. » | Attendre qu'elle se termine. |

Quand le jeton manque ou n'est pas valide, la page affiche « Pour publier, saisissez puis testez votre jeton personnel. » et le bloc du jeton (voir [[Espaces et branches|Espaces-et-branches]]).

> 💡 Le serveur revérifie tout au moment de publier. Le bouton actif n'est qu'une indication.

### Ce que donne la publication

Vos modifications partent sur une branche Git à votre nom. La suite dépend de vos droits :

| Vos droits | Résultat |
|---|---|
| « Relire et fusionner » | Une pull request est ouverte et fusionnée aussitôt sur la base. « Publié et fusionné sur la base : N objets. » Ce qui a été publié sort de votre brouillon. |
| « Ouvrir une PR vers la base » | Une pull request est ouverte. « Publié sur votre branche … : N objets, en attente de relecture (pull request ouverte). » |
| Aucun des deux | Votre branche est marquée « prête pour la fusion ». « Publié sur votre branche … : N objets, marquée « prête pour la fusion ». » |

Le lien **Voir la pull request #N sur la forge** ouvre la pull request.

Si la forge refuse de fusionner tout de suite (une protection de branche, par exemple) : « La forge n'a pas fusionné tout de suite : … La publication attend dans la file. »

## Publication en attente

Tant qu'une publication n'est pas fusionnée, le panneau **Publication en attente** la décrit : la pull request ou la branche, la cible, la date, et votre commentaire.

- Ce qui a été publié reste figé dans votre brouillon tant que la publication attend.
- Vous ne pouvez pas publier à nouveau avant qu'elle soit fusionnée, refusée ou retirée.
- **Retirer ma publication** la reprend, après confirmation : « Retirer cette publication ? La pull request est fermée (ou la branche retirée) et le contenu publié revient dans votre brouillon. »

Quand la publication est fusionnée sur la forge, Ossie le constate à la réouverture de la page.

## Mettre de côté, rappeler

Vous voulez continuer à travailler pendant qu'une publication attend ? Le panneau **Mise de côté** est là pour ça.

1. **Mettre de côté (N)** : vos nouvelles modifications partent de côté. Votre vue repart de la base et de votre publication en attente. « N modifications mises de côté. »
2. Le panneau rappelle ensuite « Mise de côté : N fichiers, depuis le … ».
3. Une fois la publication traitée, **Rappeler mes modifications** les ramène dans votre brouillon.

Le compte rendu du rappel dit ce qui s'est passé :

- « N modifications rappelées dans votre brouillon. »
- « N étaient déjà identiques à la base : elles ne sont pas revenues. »
- « N ont été modifiées depuis la mise de côté : vos versions plus récentes sont gardées. »
- « N ont changé sur la base entre-temps : à fusionner. » La fenêtre de fusion s'ouvre sur la première.

**Mettre de côté** n'est proposé que lorsqu'une publication en attente bloque **Publier**. **Rappeler mes modifications** reste grisé tant que votre publication ou la file n'est pas traitée ; la raison est écrite dessous.

## La file des publications à traiter

Les publications qui attendent sur la branche forment une file, visible de tous : **Publications en attente sur …**. Elles se traitent dans l'ordre d'arrivée.

Chaque ligne donne le numéro, le commentaire, l'auteur, la branche, la date et le nombre de fichiers. Elle indique aussi **PR #N** (avec son lien) ou **prête pour la fusion**, et **en cours de traitement par …** si quelqu'un s'en occupe.

Seule la première se traite, avec **Traiter**. Il faut pour cela :

- le droit « Relire et fusionner » ;
- ne pas avoir soi-même de publication en attente ;
- avoir mis de côté ses propres modifications : la publication se traite dans votre vue ;
- que personne d'autre ne soit déjà en train de la traiter.

Si l'une de ces conditions manque, la raison est écrite sous la file.

### Traiter une publication

**Traiter** charge la publication dans votre vue (la base, plus la branche de la publication) et ouvre le panneau **Traitement de la publication**.

| Élément | Ce qu'il dit |
|---|---|
| En-tête | Le commentaire, l'auteur, la branche et la base visée. |
| Règle d'or | « Règle d'or satisfaite sur la vue « base + branche ». », ou **Ce qui empêche de fusionner**. La validation de la page porte alors sur cette vue. |
| Tableau | Chaque **Fichier**, son **Type de document** et son **Changement**. **Voir** montre la différence avec la base ; **Éditer** ouvre l'écran du document. |

1. Corrigez si besoin depuis **Éditer** : vos corrections se font sur votre vue. Une ligne corrigée porte **corrigé**.
2. **Enregistrer mes corrections sur la branche (N)** les ajoute à la publication.
3. Puis, au choix :
   - **Accepter et fusionner sur …** : actif quand la règle d'or est satisfaite. « Publication fusionnée sur … » ;
   - **Refuser** : saisissez au besoin un **Commentaire pour l'auteur (facultatif)**, puis **Refuser la publication**. Son contenu revient dans le brouillon de son auteur ;
   - **Arrêter le traitement** : vous rendez la main. Avec des corrections non enregistrées, Ossie demande confirmation : elles seraient perdues.

## Archive du brouillon

### Télécharger

**Sauvegarder mon brouillon (.zip)** télécharge une archive de votre brouillon seul : les fichiers créés ou modifiés, et la liste de vos modifications, suppressions comprises. Rien n'est publié ni effacé.

### Restaurer

**Restaurer une sauvegarde (.zip)** redépose une archive faite avec **Sauvegarder mon brouillon**.

1. Choisissez le fichier `.zip`.
2. Confirmez : « Restaurer « … » dans votre brouillon ? Pour un même fichier, la version sauvegardée remplace celle de votre brouillon ; vos autres modifications sont gardées. »

Le compte rendu dit combien de modifications sont restaurées, combien ont remplacé votre version, combien étaient déjà publiées telles quelles, et combien ont changé sur la base depuis la sauvegarde. Pour ces dernières, la fenêtre de fusion s'ouvre.

La restauration est refusée si l'archive touche un domaine où vous n'avez pas le droit d'écrire.

## Revenir à une version

Sur l'écran d'un espace, onglet **Branches**, la section **Versions** liste les versions enregistrées de la branche regardée (voir [[Espaces et branches|Espaces-et-branches]]).

1. **Revenir à cette version**, sur la ligne voulue.
2. Confirmez : « Revenir à la version N ? Un nouveau commit remet son arbre ; rien n'est effacé, l'historique et les versions suivantes restent. Le commit est à publier ensuite. »
3. « Retour à la version N préparé : un commit est à publier. » Le contenu de la version est remis dans votre brouillon.
4. Publiez-le comme toute modification.

« Déjà à la version N. » : la branche est déjà dans cet état.

## Historique

Deux endroits montrent ce qui a été publié :

- l'onglet **Historique** de l'écran d'un espace : le **Diagramme des versions**, avec les branches, les commits et les versions (voir [[Espaces et branches|Espaces-et-branches]]) ;
- la page **Historique** des Réglages : qui a fait quoi, et quand (voir [[Historique|Historique]]).

## Droits

| Droit (Espaces Git) | Ce qu'il permet |
|---|---|
| Consulter | Ouvrir la page de publication. |
| Publier | Publier son brouillon. Sans lui, la page le dit dans **Ce qui bloque la publication**. |
| Ouvrir une PR vers la base | Publier par pull request. |
| Relire et fusionner | Voir sa publication fusionnée aussitôt, et traiter la file des publications. |
| Enregistrer une version | Enregistrer une version, et revenir à une version. |

Publier demande aussi un jeton personnel **valide** pour la forge de l'espace.
