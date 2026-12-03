L'écran **Contrats** (menu **Contrats**) range les contrats d'API de l'espace et leurs versions. Une version vient d'un fichier que vous déposez, ou d'un contrat trouvé par la collecte et exposé depuis l'explorateur raw. Cette page décrit la liste des contrats et la fiche d'un contrat.

> **L'idée en 30 secondes.** Un **contrat** décrit une API dans un format : **OpenAPI**, **GraphQL** ou **WSDL**. Il porte une **clé** (`CTR-COMMANDES`), un nom, des **versions** et des **documents**. Une version **déposée** est un fichier rangé dans le contrat ; une version **exposée depuis raw** désigne un contrat collecté, sans copie, et suit les collectes de sa source. « Un fichier déposé ne produit rien dans raw. » Tout s'écrit dans votre brouillon, puis se publie depuis la page Publier (voir [[Brouillon et publication|Brouillon-et-publication]]).

## Ce que montre l'écran

| Élément | Ce qu'il dit |
|---|---|
| **Rechercher un contrat** | Filtre sur le nom et la clé ; la casse et les accents sont ignorés. |
| Pastilles de format | **Tous**, **OpenAPI**, **GraphQL**, **WSDL**. |
| Compteur **N contrat(s)** | Le nombre total de contrats, quel que soit le filtre. |
| Les vignettes | Un contrat par vignette, triées par nom. |
| **+ Nouveau contrat** | La dernière vignette. Visible si vous avez le droit de modifier. |

Si des fichiers de contrats sont illisibles, la liste de leurs problèmes s'affiche en haut.

« Aucun contrat ne correspond. » : élargissez la recherche ou le format.

## Une vignette

| Élément | Ce qu'il dit |
|---|---|
| Nom | Le nom du contrat. Un clic sur la vignette ouvre sa fiche. |
| Pastille **nouveau** | Le contrat a été créé dans votre brouillon, pas encore publié. |
| Pastille **non publié** | Le contrat a été modifié dans votre brouillon, pas encore publié. |
| Clé et format | La clé, puis OpenAPI, GraphQL ou WSDL. |
| **N version(s) déposée(s)** | Les fichiers déposés dans le contrat. |
| **N version(s) exposée(s) depuis raw** | Les versions qui désignent un contrat collecté. |
| **N document(s)** | Les documents rattachés. |
| **N flux** | Les relations Flux de la cartographie qui citent le contrat. |
| **N version(s) signalée(s)** | Des versions ont un problème (par exemple, le contrat exposé a disparu de raw). |

## Créer un contrat

1. **+ Nouveau contrat** ouvre la fenêtre **Nouveau contrat**.
2. Saisissez le **Nom** : la **Clé** se propose d'elle-même (`CTR-` suivi du nom). Vous pouvez la changer : « Majuscules, chiffres et tirets (CTR-COMMANDES). Figée une fois créée. »
3. Choisissez le **Format** : **OpenAPI**, **GraphQL** ou **WSDL**. Toutes les versions du contrat devront être de ce format.
4. **Créer le contrat** : la fiche s'ouvre.

## La fiche d'un contrat

L'en-tête montre le nom, la clé et le format. Avec le droit de modifier :

- **Renommer** : le nom devient un champ ; **Enregistrer** ou **Annuler**. La clé ne change pas.
- **Supprimer le contrat** : demande confirmation, « Supprimer le contrat et ses fichiers déposés ? Rien n'est retiré de raw. »

Les problèmes du contrat, s'il y en a, s'affichent sous l'en-tête. La fiche a ensuite trois blocs : **Versions**, **Flux qui l'utilisent** et **Documents**.

## Les versions

Le bloc **Versions** liste les versions du contrat :

| Colonne | Contenu |
|---|---|
| **Version** | Le nom de la version (`v1`, `2.1.0`…). |
| **Origine** | **Déposée**, ou « Depuis raw : *source* · *chemin* ». Les problèmes de la version s'affichent en dessous. |
| **Actions** | Selon l'origine et vos droits (voir plus bas). |

« Aucune version pour l'instant. » : le contrat est vide.

| Action | Effet |
|---|---|
| **Afficher** / **Masquer** | Montre la version sous le tableau. Grisé si son fichier est introuvable. |
| **Télécharger** | Récupère le fichier de la version. |
| **Remplacer** | Version déposée : dépose un nouveau fichier sous le même nom. |
| **Migrer dans l'espace Contrats** | Version exposée depuis raw : copie son contenu actuel dans le contrat, qui devient une version déposée. |
| **Retirer** | Demande **Confirmer le retrait**. |

### Déposer une version

Avec le droit de modifier, la zone **Déposez le fichier du contrat ici, ou cliquez pour le choisir** est sous le titre du bloc. Vous pouvez aussi passer par **Déposer une version**.

1. Glissez le fichier sur la zone, ou cliquez pour le choisir. Un seul fichier à la fois : un dossier, un fichier vide ou plusieurs fichiers sont refusés avec un message.
2. La fenêtre **Déposer une version** s'ouvre et analyse le fichier : « Un fichier … , analysé avant l'enregistrement. Il est rangé dans le contrat, sans collecte. »
3. Si le fichier est reconnu, l'écran l'annonce : « Contrat OpenAPI reconnu — *titre* (*version*) », avec le nombre d'opérations. Sinon, il dit pourquoi (par exemple, un fichier d'un autre format que celui du contrat).
4. Le **Nom de la version** est prérempli. La mention sous le champ dit d'où il vient :
   - « lue dans le fichier (info.version) » : la version déclarée dans un contrat OpenAPI ;
   - « proposée : version suivante » : la version qui suit la plus haute du contrat (`v2` donne `v3`, `1.4.0` donne `1.5.0`, `v1` pour un contrat vide).

   Vous pouvez le changer : « Minuscules, chiffres, points et tirets (v1, 2.1.0). »
5. **Déposer**.

Quelques cas :

- Le nom existe déjà parmi les versions déposées : cochez **Remplacer la version « … » existante**, et le bouton devient **Remplacer**.
- Le nom est celui d'une version exposée depuis raw : « La version « … » est exposée depuis raw : choisissez un autre nom. »
- **Remplacer**, sur la ligne d'une version, ouvre la même fenêtre (**Remplacer la version …**) avec le nom figé.

### Choisir une version dans les raws

**Choisir dans les raws** ajoute une version qui désigne un contrat déjà collecté depuis une source Git.

1. La fenêtre **Choisir un contrat dans les raws** s'ouvre. Seuls les contrats du format de la fiche sont proposés.
2. **Rechercher par mots-clés (nom d'origine, titre, version)** : tapez au moins 2 caractères.
3. Les **Contrats collectés** s'affichent : titre et version, chemin, « source … · N opération(s) ». Cliquez sur celui que vous voulez.
4. Le **Nom de la version** se propose ; changez-le si besoin. « Une version « … » existe déjà dans ce contrat : choisissez un autre nom. » bloque un doublon.
5. **Ajouter la version**.

« La version renvoie au contrat collecté : rien n'est copié, elle suit les collectes de sa source. »

### Exposer depuis l'explorateur raw

Le même geste se fait depuis l'explorateur raw (voir [[Sources|Sources]]) : sur la vue d'un contrat collecté, **Exposer…** ouvre **Exposer ce contrat**.

- « … reste dans raw : l'espace Contrats le désigne comme une version et suit ses changements. »
- Choisissez **Un contrat existant** (du même format seulement) ou **Un nouveau contrat** (saisissez alors son nom et sa clé). Sans contrat de ce format, seul le nouveau contrat est proposé.
- Vérifiez le **Nom de la version**, puis **Exposer**.

Le contrat collecté porte ensuite le badge **Exposé · CLÉ**, qui mène à la fiche. **Ne plus exposer** retire la version.

### Migrer dans l'espace Contrats

Une version exposée depuis raw dépend de sa source. Si la source disparaît, la version est signalée, et la publication est refusée : « la source « … » n'existe plus. Ouvrez le contrat pour « Migrer dans l'espace Contrats » ou retirer la version. »

**Migrer dans l'espace Contrats** copie le contenu actuel du contrat collecté dans le contrat : la version devient **Déposée** et ne dépend plus de la source. La même migration est proposée à la suppression d'une source (case **Migrer d'abord ces contrats dans l'espace Contrats**, voir [[Sources|Sources]]).

### Afficher une version

**Afficher** ouvre **Version *nom*** sous le tableau.

- **Lecture facile** (contrat OpenAPI lisible) : ce que l'API sait faire, en phrases simples (voir plus bas).
- **Texte brut** : le fichier tel quel. C'est le seul affichage pour un contrat GraphQL ou WSDL.

## Les opérations

En **Lecture facile**, la version annonce « Cette API sait faire N choses », avec sa version, ses adresses et le nombre d'objets décrits.

- Les opérations sont groupées et colorées par verbe : **Lire**, **Envoyer**, **Remplacer**, **Modifier**, **Supprimer**. **à ne plus utiliser** marque une opération dépréciée.
- Un clic sur une opération l'explique : une phrase (« On demande des informations à l'adresse … »), **Ce que tu donnes** (paramètres, obligatoires ou facultatifs, et où ils se placent), **Ce que tu reçois** (une réponse par code, par exemple « Ça a marché », « Introuvable »), et son **Nom technique**.
- **Le chemin des informations** dessine ce que l'on donne à gauche et ce que l'on reçoit à droite. Un clic sur un élément montre son modèle.
- **Les autres objets du contrat** : un clic sur un objet affiche ses propriétés à droite.

Les opérations d'un contrat servent aussi dans la cartographie : sur une relation Flux, on choisit un contrat puis, au besoin, l'une de ses opérations, toutes versions confondues (« Toutes les opérations (contrat entier) » sinon).

## Les flux qui l'utilisent

Le bloc **Flux qui l'utilisent** liste les relations Flux de la cartographie qui citent le contrat :

- le nom de la relation, en lien vers sa fiche ;
- l'opération citée, ou « (contrat entier) » ;
- un signalement si la référence ne tient plus : « contrat introuvable » ou « opération absente de toutes les versions du contrat ». Ce signalement ne bloque rien.

« Aucune relation Flux ne cite ce contrat. » : le bloc est vide. Les contrats d'un flux se choisissent sur la fiche de la relation, dans la cartographie (voir [[Fiche d’un objet|Cartographie-Fiche-objet]]).

## Les documents

Le bloc **Documents** rattache des textes au contrat : une documentation d'authentification, un guide de migration…

| Colonne | Contenu |
|---|---|
| **Clé** | La clé du document. |
| **Sujet** | Son titre. |
| **Version** | La version concernée, ou vide pour toutes. |
| **Origine** | **Rédigé**, ou « Depuis raw : *source* · *chemin* ». |
| **Actions** | **Afficher** / **Masquer**, **Migrer dans l'espace Contrats** (document depuis raw), **Retirer** (avec confirmation). |

### Rédiger un document

1. **Ajouter un document** ouvre la fenêtre du même nom.
2. **Clé** : « Minuscules, chiffres et tirets (authentification). Figée une fois créée. »
3. **Sujet**, puis **Version concernée** (**Toutes les versions** par défaut).
4. **Ajouter un document** : le document s'affiche, vide (« Document vide : rédigez-le. »).
5. **Rédiger** ouvre l'éditeur ; **Enregistrer** écrit le texte dans votre brouillon.

### Marquer un document depuis raw

Un document markdown collecté peut être exposé à côté d'un contrat, depuis l'explorateur raw : **Exposer à côté d'un contrat…** ouvre **Exposer à côté d'un contrat**.

- « … reste dans raw : le contrat le montre en lecture seule. »
- Choisissez le **Contrat**, vérifiez la **Clé** (déduite du nom du fichier) et le **Sujet** (le titre du document), puis la **Version concernée**.
- **Exposer**.

Dans la fiche, ce document porte le badge **Lecture seule (depuis raw)** : il ne se rédige pas. **Migrer dans l'espace Contrats** en fait un document du contrat.

## Droits

| Droit | Ce qu'il permet |
|---|---|
| Contrats · Consulter | Voir la liste, les fiches, afficher et télécharger les versions ; voir les badges **Exposé** dans l'explorateur raw. |
| Contrats · Modifier | En plus : créer, renommer, supprimer un contrat ; déposer, remplacer, choisir dans les raws, migrer et retirer des versions ; ajouter, rédiger et retirer des documents ; **Exposer…** depuis l'explorateur raw. |

Sans le droit de modifier, la zone de dépôt et les boutons d'action n'apparaissent pas.
