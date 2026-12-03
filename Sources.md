L'écran **Sources** (menu **Collecte › Sources**) déclare les endroits où Ossie va lire votre système d'information : des dépôts Git et des bases de données. Il a deux onglets : **Sources déclarées**, la liste, et **Explorateur raw**, pour parcourir ce que la collecte a lu. Cette page décrit aussi la page d'une source et la suppression d'une source.

> **L'idée en 30 secondes.** Une **source** est une déclaration : quel dépôt ou quelle base lire, avec quelle connexion, et quoi y lire. La **collecte** lit la source et range ce qu'elle trouve dans la **couche raw** : des objets (classes, tables, schémas…), des documents markdown et des contrats d'API. Rien de raw n'entre dans la curation tant que vous ne l'avez pas **retenu**. Toute déclaration, toute collecte et toute exclusion s'écrivent dans votre brouillon, puis se publient depuis la page Publier (voir [[Brouillon et publication|Brouillon-et-publication]]).

## La liste des sources

L'onglet **Sources déclarées** montre les sources de la branche regardée. Le fil d'Ariane, au-dessus du titre, rappelle l'espace et la branche.

| Colonne | Ce qu'elle dit |
|---|---|
| **Source** | Le libellé (lien vers la page de la source), le slug en dessous, et le niveau de classification de la source s'il y en a un. |
| **Type · connexion** | Le type (`git`, `postgres`, `sqlserver`, `snowflake`…) et la connexion utilisée. « Connexion introuvable » : la connexion nommée dans le manifeste n'existe plus. |
| **Ce qui est lu** | Pour Git : dépôt @ branche, répertoires lus (« tout le dépôt » par défaut), répertoires exclus. Pour une base : la base et ses schémas. « N règle(s) de tri » s'ajoute quand la source en a. |
| **État** | **Valide**, ou le message d'erreur du manifeste (« Manifeste invalide. » par défaut). |
| Actions | **Collecter** ouvre la page de la source. **Modifier** ouvre la fenêtre de la source. **Supprimer** ouvre la fenêtre de suppression. |

Un clic sur une ligne valide ouvre la page de la source.

« Aucune source déclarée sur cette branche. » : la liste est vide. Sans branche de travail, l'écran vous invite d'abord à en choisir une.

> 💡 « Le secret n'apparaît jamais dans un manifeste : il est porté par la connexion choisie. » Les connexions (forges et bases) se créent dans **Réglages › Forges**.

## Déclarer une source Git

1. **+ Déclarer une source ▾** (en haut à droite), puis **Dépôt Git**.
2. Remplissez la fenêtre **Nouvelle source Git** :

| Champ | Usage |
|---|---|
| **Libellé** et **Slug** | Le nom lisible, et l'identifiant déduit du libellé (corrigeable). Le slug ne se modifie plus ensuite. |
| **Connexion** | Une connexion de forge. Sans connexion : « Aucune connexion de forge — ajoutez-en une dans Réglages › Forges. » |
| **Dépôt** | Liste filtrable des dépôts de la connexion (« Filtrer les dépôts… »). |
| **Branche suivie** | Liste filtrable des branches. Sans choix, la branche par défaut du dépôt est prise. |
| **Répertoires à parcourir** | Séparés par des virgules. Vide = tout le dépôt. |
| **Répertoires exclus** | Séparés par des virgules. Un nom seul (`samples`) est exclu partout ; un chemin (`src/App.Samples`) seulement depuis la racine du dépôt. `node_modules`, `vendor` et `.git` sont toujours exclus. |
| **Parseurs** | Les parseurs à faire tourner, avec les fichiers qu'ils lisent. Tous sont cochés pour une nouvelle source. « Au moins un parseur doit être choisi. » |

À droite, **Manifeste qui sera écrit** montre le fichier tel qu'il sera enregistré.

3. Terminez par l'un des deux boutons :
   - **Déclarer** : écrit le manifeste dans votre brouillon ;
   - **Déclarer et collecter** : écrit le manifeste, lance la collecte et ouvre la page de la source pour la suivre.

## Déclarer une source base de données

1. **+ Déclarer une source ▾**, puis **Base de données (SQL)**.
2. Remplissez la fenêtre **Nouvelle source — base de données** :

| Champ | Usage |
|---|---|
| **Libellé** et **Slug** | Comme pour une source Git. |
| **Connexion** | Une connexion de base (son moteur est indiqué). Elle ne se change plus une fois la source déclarée. |
| **Base** | Le nom de la base à lire. |
| **Schémas à inclure** | **Rafraîchir** liste les schémas de la base, avec leur nombre de tables. Vous pouvez aussi les saisir, séparés par des virgules. Vide = tous. |
| **Exclusions** | Séparées par des virgules. |
| **Profils de relations** | Visible quand des profils existent dans la gouvernance : « Relations déduites des noms de colonnes, ajoutées aux clés étrangères déclarées. » |

3. **Déclarer**, ou **Déclarer et collecter**.

## Modifier une source

**Modifier**, sur la ligne de la source, rouvre la même fenêtre (**Modifier la source Git** ou **Modifier la source — base de données**). Le slug est figé. Les boutons deviennent **Enregistrer** et **Enregistrer et collecter**.

En modification, la fenêtre propose aussi les **Règles de tri** : « Écartent du tri les objets et champs bruyants (ex. classes \*Dto, schémas STAGING). Ne suppriment rien de raw/. »

| Réglage d'une règle | Choix |
|---|---|
| **Cible** | **Nom d'objet**, **Type d'objet**, **Nom de champ**, **Chemin du fichier** ou **Schéma SQL**. |
| **Genre de motif** | **Joker (glob)** ou **Expression régulière**. |
| **Motif** | Le motif lui-même. |
| **Libellé (optionnel)** | Un nom pour reconnaître la règle. |

**Ajouter une règle** en ajoute une ligne ; **Retirer** la supprime. Les règles s'enregistrent avec la source. Dans l'explorateur raw, un objet écarté porte le badge **écarté par une règle**.

## Les plugins de parsing de l'espace

Les parseurs proposés sont fournis par l'application ; leur usage est écrit dans le manifeste de chaque source. Pour voir quels plugins un espace utilise, ouvrez l'espace (menu **Espaces**), onglet **Plugins** : **Plugins utilisés par l'espace**.

| Colonne | Ce qu'elle dit |
|---|---|
| **Plugin** | Le nom du plugin et son identifiant. |
| **Version** | Sa version. |
| **Origine** | Par exemple **natif**. |
| **Utilisé par** | Les sources qui le choisissent ; chaque nom ouvre l'explorateur raw sur cette source. |

En dessous, « Installés, non utilisés : » liste les autres plugins.

## La page d'une source

Elle s'ouvre depuis la liste. L'en-tête montre le libellé et un résumé : slug, type, connexion, dépôt @ branche ou base.

En haut à droite :

- **Collecte complète forcée** : cochée, la collecte relit tous les fichiers, et pas seulement ceux qui ont changé depuis la collecte précédente.
- **Modifier** : vous ramène à la liste des sources, où le bouton **Modifier** de la ligne ouvre la fenêtre.
- **Collecter** : lance la collecte. Le bouton affiche « Collecte en cours depuis … » tant qu'elle tourne.

La collecte tourne en tâche de fond : vous pouvez recharger la page ou y revenir plus tard, elle continue.

### Suivre une collecte

Pendant la collecte, une liste d'étapes s'affiche, avec ✓ pour les étapes franchies :

1. **Descente du code source** (pour une base : **Lecture du catalogue de la base**) ;
2. **Référencement des fichiers dans la table de travail** (Git seulement), avec « N fichier(s) référencé(s) » ;
3. **Traitement par les parseurs**, avec une barre « N / N fichiers traités (N %) » ;
4. **Résolution des références croisées** ;
5. **Écriture dans le brouillon**.

### Les onglets

| Onglet | Contenu |
|---|---|
| **Vue d'ensemble** | Le résumé de la source. Pour une source Git, en plus : les **Répertoires exclus** et les **Contrats du dépôt** (voir plus bas). |
| **Collectes** | Ouvert par défaut. À gauche, la **Dernière collecte** de la session ; à droite, l'**Historique des collectes** (date, auteur, commit, message). |
| **Scan** | « Index de travail de la dernière collecte : les fichiers vus et leur statut de traitement. » Colonnes **Fichier**, **Cible**, **Statut** (**traité**, **inchangé**, **erreur**, **ignoré**, **en attente**) et **Empreinte**. |
| **Manifeste** | « Résumé de ce que la collecte maintient dans raw/ » : le nombre de schémas suivis. |
| **Explorateur raw** | Ouvre l'onglet **Explorateur raw** de la page Sources, sur cette source. |

### Le compte rendu de collecte

La carte **Dernière collecte** reprend les étapes (**Branche de travail à jour**, **Source descendue**, **Lecture incrémentale**, **Commit local**), puis des compteurs : **ajoutés**, **modifiés**, **supprimés**, **inchangés**, **en erreur**.

- Les fichiers **en erreur** sont listés avec leur cause.
- Les **Avertissements** listent des fichiers lus dont « un point n'a pas pu être suivi ».
- **Ouvrir l'explorateur raw** montre le résultat.
- **Publier la branche** apparaît quand la collecte a écrit un commit : il ouvre la page Publier.

« Aucun changement » : la collecte n'a rien trouvé de nouveau.

### Répertoires exclus

Dans **Vue d'ensemble** d'une source Git, ce panneau liste les exclusions de la source, et rappelle les exclusions par défaut (« Toujours exclus : »).

- « Exclure un répertoire retire aussitôt de votre brouillon les objets qui en viennent, et la collecte ne les reprend plus. »
- **Retirer l'exclusion** l'enlève du manifeste. Les objets ne reviennent pas tout seuls : le bandeau propose **Relancer la collecte**.

### Contrats du dépôt

Toujours pour une source Git, **Rechercher les contrats** liste les contrats que la collecte prendrait, sans rien écrire dans votre brouillon : OpenAPI, GraphQL et WSDL 1.1.

| Colonne | Ce qu'elle dit |
|---|---|
| **Chemin** | L'emplacement du fichier dans le dépôt. |
| **Titre** et **Version** | Lus dans le contrat. |
| **Format** | OpenAPI (avec sa version), GraphQL ou WSDL. |
| **État** | **Pris en charge**, **Non pris en charge (Swagger 2.0)**, **Non pris en charge (WSDL 2.0)** ou **Mal formé**. |

Si le parseur d'un format n'est pas choisi sur la source, la ligne le dit : « Son parseur n'est pas choisi sur cette source : non collecté. »

## L'explorateur raw

L'onglet **Explorateur raw** parcourt la couche raw comme un explorateur de fichiers. À gauche, l'arbre des sources ; au centre, le contenu du dossier ; à droite, l'aperçu de l'objet sélectionné.

> 💡 L'adresse de la page retient la source, le dossier, l'objet sélectionné, la vue et les filtres : vous pouvez la partager, et le bouton retour du navigateur revient au dossier précédent.

### L'arbre et le fil d'Ariane

- **Afficher par** range l'arbre de trois façons : **Arborescence d'origine** (les dossiers du dépôt), **Type d'objet** (Classes, Tables, Documents…) ou **Parseur**.
- Chaque source est une racine. Un compteur donne le nombre d'éléments.
- Seule la branche du dossier ouvert est dépliée.
- La largeur de l'arbre se règle à la souris (ou aux flèches gauche et droite) ; elle est retenue d'une visite à l'autre.
- Le fil d'Ariane, en haut, ramène à un dossier parent. **↑ Dossier parent**, en bas, aussi.
- Sous la barre, une ligne rappelle « Dernière collecte : date · N objet(s) · N erreur(s) ».

« Cette source n'a jamais été collectée : sa couche raw est vide. » : suivez le lien **Ouvrir la source pour la collecter →**.

### Les vues

| Bouton | Vue |
|---|---|
| **Vignettes** | Des sections **Dossiers**, **Contrat OpenAPI complet** (contrats de tout format), **Objets** et **Documents**. |
| **Liste** | Un tableau : **Nom**, **Nature**, **Champs**, **Fichier d'origine**, **État**, **Référencé par**. Un clic sur un en-tête trie la colonne. |
| **Graphe** | Le graphe des références de l'objet sélectionné (voir plus bas). |
| **Application** | Les modules de la source et leurs dépendances, lus dans les fichiers de projet. Grisé quand la source n'a aucun module. |

**⌃ Mode lecture** replie le haut de page pour travailler sur toute la hauteur ; **⌄ Déplier** le réaffiche.

Sur une vignette d'objet, vous voyez sa nature, son nombre de champs, son fichier d'origine et ses badges. Au survol, s'ajoutent ses autres tags, son espace de noms et son parseur. Le compteur à côté de la vignette (« Référencé par N objet(s) ») ouvre la liste des objets qui le citent.

- **Un clic** sur un objet le sélectionne et l'affiche dans l'aperçu.
- **Un double-clic** l'ouvre en pleine page.
- **Un clic** sur un document ou un contrat l'ouvre en pleine page.

Les badges d'un objet :

| Badge | Sens |
|---|---|
| **retenu** | L'objet a un asset : il est dans la curation. |
| **nouveau** | Apparu depuis la dernière revue. |
| **modifié depuis la revue** | Son brut a changé depuis la dernière revue. |
| **écarté par une règle** | Une règle de tri de la source l'écarte (le nom de la règle s'affiche au survol). |
| **en erreur** | Sa lecture a échoué. |
| Visibilité | **public**, **internal**, **protected**, **private** ou **visibilité inconnue**. |
| Tags | Les tags de gouvernance posés par règle. |
| **Exposé · CLÉ** | Sur un contrat ou un document : un contrat de l'espace Contrats l'expose. |

### Rechercher et filtrer

La barre de filtres combine plusieurs critères :

- **Rechercher un objet** : du texte, cherché après une courte pause.
- **Sources** : la source ouverte par défaut ; cochez **Toutes les sources** ou plusieurs sources pour chercher plus large. Une source au moins reste cochée.
- **Type** : **Tous les types**, **Schémas**, **Documents markdown**, **Contrats OpenAPI**, **Contrats GraphQL** ou **Contrats WSDL**. Ce filtre réduit aussi l'arbre.
- **Nature**, **État**, **Filtrer par tag de gouvernance**, **Visibilité** : ils n'apparaissent que s'il y a des valeurs à proposer dans le dossier ouvert et ses sous-dossiers (pour **Nature**, au moins deux).
- **Objets modifiés** : seulement les objets nouveaux ou modifiés depuis la revue.
- **masquer les écartés** : cache les objets écartés par une règle. Ce choix est retenu par votre navigateur.

Dès qu'un critère est posé, la grille montre les objets trouvés dans toute la portée, et l'arbre ne garde que les dossiers qui en contiennent :

- « N objet(s) trouvé(s) », éventuellement « et N contrat(s) complet(s) » ;
- la puce « dans *dossier* » borne la recherche au dossier où vous l'avez lancée ; sa croix (**Chercher dans toute la source**) l'élargit ;
- **Effacer les critères** revient au dossier.

Au-delà d'un certain nombre de résultats, l'écran dit « Les N premiers objets trouvés (précisez la recherche pour voir les autres) ».

### Exclure un répertoire depuis l'explorateur

En **Arborescence d'origine**, sur un dossier d'une source Git, le bouton **Exclure ce répertoire de la source** demande confirmation : « Ses objets et documents sortent aussitôt de votre brouillon, et la collecte ne les reprendra plus. » **Exclure** confirme.

Un dossier exclu porte le badge **exclu** et, dans l'arbre, l'infobulle « Exclu de la source : retiré à la prochaine collecte ». Dans ce dossier, **Réinclure** retire l'exclusion. Une exclusion par défaut, elle, ne se retire pas.

### L'aperçu d'un objet

À droite, l'aperçu montre le titre, l'espace de noms, la nature, la visibilité, les tags et les badges. **Ouvrir dans la forge** et **Voir les changements** sont des raccourcis. **Replier l'aperçu** le ferme ; **‹ Aperçu** le rouvre. Sans objet sélectionné, l'aperçu résume le contenu du dossier par nature.

| Onglet | Contenu |
|---|---|
| **Résumé** | Description, valeurs (énumérations), tags de gouvernance, champs (avec l'œil d'exposition), références, annotations, origine. |
| **Référencé par** | Les objets qui citent celui-ci : objet, champ, lien, cardinalité. |
| **Changements** | Ce qui a changé dans le brut depuis la dernière revue, avec les décisions à prendre. |
| **Enrichissement** | Nom métier, description, concept et étiquettes de l'asset (voir [[Curation|Curation]]). |
| **YAML** | Le schéma raw complet. |
| **Documents** | Les documents de la source qui citent l'objet. |
| **Technique** | Espace de noms, fichier d'origine, identifiant raw, empreinte, parseur, branche de mise à jour, emplacement dans raw/. |
| **Historique** | Les commits publiés qui ont touché ce schéma. |

Le double-clic ouvre la même chose en pleine page, avec les onglets **Vue d'ensemble**, **Champs**, **Changements**, **Enrichissement**, **Documentation**, **Références**, **YAML**, **Technique** et **Historique**. **‹ Objet précédent** et **Objet suivant ›** parcourent les objets du dossier ; **← Retour aux vignettes** revient à l'explorateur.

### Retenir un objet

Retenir un objet, c'est lui créer un **asset** : il entre alors dans la [[Curation|Curation]]. Cela se fait depuis l'aperçu ou la pleine page, si vous avez le droit d'écrire la curation.

- **Créer un asset** retient l'objet avec tous ses champs.
- Si l'objet référence d'autres objets pas encore retenus, le bouton devient un menu : **Ajouter seul**, ou **Ajouter avec ses enfants (+N objet(s))**. Après un ajout avec les enfants, un bandeau propose **Regrouper dans un domaine** (voir [[Domaines|Domaines]]).
- **L'œil** d'un champ l'expose ou le masque dans l'asset. Sur un objet pas encore retenu, cliquer sur l'œil d'un champ crée l'asset avec ce seul champ.
- Une fois l'objet retenu : **Ouvrir dans la Curation**, et **Retirer l'asset**.

Retirer l'asset demande confirmation : « Son enrichissement (noms métier, descriptions) et sa gouvernance (tags) seront perdus — récupérables dans l'historique Git. » Masquer le dernier champ exposé revient à retirer l'asset : la même confirmation s'affiche.

Sans le droit d'écrire la curation, l'œil est un simple indicateur et le bouton n'apparaît pas.

### Retirer un tag de gouvernance

Dans **Résumé**, la section **Tags de gouvernance (posés par règle)** montre chaque tag avec sa règle et sa raison (« hérite de … », « nom … », « fichier … »…). Avec le droit de modifier la gouvernance, **retirer** demande confirmation : « Une nouvelle collecte ne le remettra pas. » Les tags retirés restent listés, avec **remettre**.

### Les changements depuis la revue

L'onglet **Changements** liste ce qui a changé dans le brut de l'objet (champ ajouté, champ retiré, type modifié…). Vous cochez les décisions, puis **Appliquer les décisions de cet objet** les écrit dans le brouillon ; **Abandonner** les décoche. « Les décisions s'appliquent à cet objet seul. » Sans le droit de valider une revue, l'onglet est en lecture seule.

### Le graphe des références

La vue **Graphe** centre le graphe sur l'objet sélectionné. « Sélectionnez un objet (vignette ou liste) pour voir le graphe de ses références. »

- **Profondeur** règle le nombre de niveaux (1 à 3).
- Les catégories de liens (**sortantes**, **entrantes**, **héritage**, **types externes**) se cochent et se décochent.
- Légende : **référence**, **héritage**, **type externe**.
- **Un clic** sur un objet le sélectionne ; **un double-clic** recentre le graphe sur lui. Un type externe n'est pas navigable.
- Sous le graphe, un tableau reprend les liens : **Champ**, **Objet**, **Objet cible**, **Cardinalité**, **Sens**.

Le bandeau le rappelle : « Couche raw — références lues dans la source, non validées. »

### L'aperçu d'un contrat

Un clic sur un contrat ouvre sa vue en pleine page : titre, nom du fichier, « copie intégrale de *source* ».

- **Lecture facile** : ce que l'API sait faire, en phrases simples. Les actions sont groupées et colorées par verbe (**Lire**, **Envoyer**, **Remplacer**, **Modifier**, **Supprimer**). Un clic sur une action montre **Ce que tu donnes** et **Ce que tu reçois**, avec le graphe **Le chemin des informations**. Un clic sur un objet montre ses propriétés à droite.
- **Texte complet (YAML)** : le fichier tel quel.

Avec le droit de modifier les contrats, **Exposer…** fait apparaître ce contrat dans l'espace Contrats (voir [[Contrats|Contrats]]). Un badge **Exposé · CLÉ** mène au contrat ; **Ne plus exposer** retire le lien.

### L'aperçu d'un document

Un clic sur un document markdown l'ouvre en pleine page. Avec le droit de modifier les contrats, **Exposer à côté d'un contrat…** le rattache à un contrat de l'espace Contrats, en lecture seule.

## Supprimer une source

**Supprimer**, sur la ligne de la source, ouvre la fenêtre **Supprimer la source « … »**. Elle cherche d'abord ce qui dépend de la source (« Recherche de ce qui dépend de la source… »), puis l'affiche :

> « Son manifeste, ses schémas raw/ et ses assets seront retirés de votre brouillon. »

| Section | Ce qu'elle dit |
|---|---|
| **N assets supprimés avec la source** | La liste des assets, avec le badge **enrichi** pour ceux qui ont été enrichis à la main. Chaque nom ouvre l'asset dans la Curation. |
| **N éléments de contrat pointeront vers une source absente** | Les versions et documents de contrats exposés depuis cette source. Chaque nom ouvre le contrat. |
| **N datasets de domaine seront signalés** | Les datasets de domaine construits sur ses assets. Chaque nom ouvre le domaine. |

**Les contrats.** Avec le droit de modifier les contrats, la case **Migrer d'abord ces contrats dans l'espace Contrats (leur contenu actuel y est copié)** est cochée par défaut. Laissez-la cochée : le contenu est gardé, et la publication reste possible. Décochée (ou sans ce droit), l'écran prévient : « Sans migration, la publication sera refusée tant que ces contrats pointeront vers la source supprimée. »

**Les domaines.** « La suppression reste possible : ces domaines seront signalés (sans bloquer la publication). Corrigez-les dans le même brouillon. »

**Supprimer la source** confirme ; **Annuler** ferme la fenêtre.

> 💡 « Rien ne part de la branche avant votre publication : d'ici là, « Publier › Mes modifications » permet d'annuler la suppression. Une fois publiés, les fichiers restent dans l'historique Git. »

## Droits

| Droit | Ce qu'il permet |
|---|---|
| Sources · Consulter | Voir la liste, la page d'une source et l'explorateur raw. |
| Sources · Déclarer | Déclarer, modifier et supprimer une source ; exclure ou réinclure un répertoire. |
| Sources · Collecter | Lancer une collecte ; **Rechercher les contrats**. |
| Curation · Modifier | Dans l'explorateur : **Créer un asset**, l'œil des champs, **Retirer l'asset**, l'onglet **Enrichissement**. |
| Curation · Valider une revue | Décider dans l'onglet **Changements**. |
| Gouvernance · Modifier | **retirer** et **remettre** un tag posé par règle. |
| Contrats · Consulter / Modifier | Voir les badges **Exposé** ; **Exposer…**, **Ne plus exposer**, migrer les contrats à la suppression d'une source. |
