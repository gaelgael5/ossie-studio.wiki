L'écran **Curation** (menu **Collecte › Curation**) rassemble les **assets retenus** de toutes les sources de la branche, pour les consulter, les décrire et les gouverner. On n'y retient rien : on retient un objet depuis l'explorateur raw (voir [[Sources|Sources]]).

> **L'idée en 30 secondes.** La collecte lit tout dans la couche raw. Vous **retenez** les objets utiles : chacun devient un **asset**, avec ses champs exposés. Dans la Curation, vous donnez à l'asset et à ses propriétés une description métier, vous les liez à des référentiels, vous les classez et les certifiez. Le brut reste intact : le travail humain est rangé à côté. Tout s'écrit dans votre brouillon, puis se publie depuis la page Publier (voir [[Brouillon et publication|Brouillon-et-publication]]).

## Ce que montre l'écran

| Élément | Ce qu'il dit |
|---|---|
| À gauche, la liste | Les **Assets retenus**, groupés par source, avec leur nombre. |
| À droite, l'asset ouvert | Son en-tête et quatre onglets. « Choisissez un asset dans la liste. » tant que rien n'est ouvert. |

« Aucun asset retenu sur cette branche. » : suivez le lien **Retenir des objets depuis l'Explorateur raw**.

## Retrouver un asset

- **Rechercher un asset, une propriété…** : cherche dans le titre, le fichier et les noms des propriétés (noms raw et métier).
- Les pastilles de filtre :
  - **Tous (N)** ;
  - **Sans description (N)** : au moins une propriété reste à décrire ;
  - **Modifiés dans raw (N)** : le brut a changé depuis la revue ;
  - **Orphelins (N)** : l'objet raw de l'asset a disparu. Cette pastille n'apparaît que s'il y en a.
- **Filtrer par niveau de classification**, **Filtrer par certification** et **Filtrer par domaine** : visibles quand l'espace en a.

Une source montre ses 8 premiers assets ; **+ N autre(s)** déplie la suite. Une recherche déplie tout.

Chaque ligne de la liste montre :

| Élément | Ce qu'il dit |
|---|---|
| Le glyphe | Le langage ou le parseur d'origine (C#, J, TS, Py, T pour SQL…), ou E pour une énumération. |
| Le titre | Le nom de l'objet. |
| **orphelin** | L'objet raw a disparu. |
| Certification, classification | Le niveau de certification et le premier niveau de classification. |
| **N à décrire** ou **décrit** | Le nombre de propriétés sans description. |

> 💡 Le filtre, l'asset ouvert et l'onglet figurent dans l'adresse de la page : vous pouvez la partager.

## L'en-tête d'un asset

- Le **nom métier** de l'asset (à défaut, son nom), ses badges de certification et de classification.
- Une ligne de rappel : « Asset de `sources/<source>/assets/` · retenu depuis l'Explorateur raw (*fichier*) », puis « N propriété(s) sur N champ(s) raw ». S'y ajoutent, le cas échéant, « objet raw disparu », « modifié dans raw depuis la revue » et « N lien(s) de référentiel à reprendre ».
- **Domaines :** les domaines qui contiennent l'asset, chacun en lien.
- **Ajouter avec ses références à un domaine…** : voir [[Domaines|Domaines]].
- **Voir dans l'Explorateur raw** : ouvre l'objet d'origine. Absent pour un asset orphelin.

## Onglet Propriétés

Un tableau, une ligne par propriété retenue :

| Colonne | Contenu |
|---|---|
| **Propriété** | Le nom métier (à défaut, le nom raw), et « raw : *nom* » en dessous. « disparu du raw » signale un champ qui n'existe plus dans la source. |
| **Type** | Le type. Si la propriété pointe vers un autre objet, son nom s'affiche : un lien si cet objet est retenu, sinon « Objet référencé non retenu » au survol. |
| **Description** | Le début de la description rédigée (badge **mermaid** si elle contient un diagramme). À défaut, la description lue dans la source, marquée **de la source**. Sinon « — à décrire ». |
| **Référentiel** | Le lien vers un référentiel (voir plus bas). |
| Actions | **Rédiger** ouvre la fenêtre de rédaction de la propriété. |

> 💡 **de la source** : « Description lue dans la source (commentaire de la base, documentation du contrat ou du code). Une description rédigée la remplace à l'affichage. » Elle n'est jamais effacée.

## Onglet Description de l'asset

La description de l'asset lui-même, en lecture. Si rien n'est rédigé, la description de la source s'affiche avec le badge **de la source**. **Rédiger** ouvre la fenêtre de rédaction.

## Rédiger une description

**Rédiger** (sur une propriété ou sur l'asset) ouvre une fenêtre d'édition :

1. Si la source porte déjà une description, elle reste affichée en haut (« Description de la source : »).
2. Écrivez dans l'éditeur. « Tapez « / » pour insérer un bloc (titre, liste, tableau, code…). Un bloc de code en langage Mermaid affiche le diagramme. »
3. **Enregistrer** écrit la description dans votre brouillon ; **Annuler** ferme sans rien écrire.

## Enrichir un asset

L'enrichissement complet se fait dans l'onglet **Enrichissement** de l'aperçu de l'objet, dans l'explorateur raw (voir [[Sources|Sources]]). Il faut d'abord un asset : sinon l'onglet dit « Créez d'abord un asset (bouton « Créer un asset ») ».

Le panneau **Enrichir *objet*** propose, pour l'objet puis pour chacun de ses champs :

| Champ | Usage |
|---|---|
| **Nom métier** | Le nom affiché à la place du nom technique. |
| **Description métier** | Une description courte. Si la source en porte une, elle est montrée, marquée **de la source**, sans être recopiée. |
| **Concept métier** | Le concept auquel se rattache l'objet ou le champ. |
| **Étiquettes (séparées par des virgules)** | Des étiquettes libres. |

Des clés en **Lecture seule** peuvent s'afficher sous un champ. **Enregistrer** écrit l'enrichissement dans le brouillon (« Enrichissement enregistré dans le brouillon. »).

## Lier une propriété à un référentiel

La colonne **Référentiel** de l'onglet **Propriétés** relie une propriété de l'asset à une propriété d'un référentiel (voir [[Référentiels|Référentiels]]). Une propriété n'est liée qu'à un seul référentiel.

1. **+ Lier** ouvre la fenêtre **Lier à un référentiel**.
2. Choisissez le **Référentiel**, puis sa **Propriété**. Les propriétés de la clé portent la mention « CLÉ 1/2 », « CLÉ 2/2 »…
3. **Clé composée.** Si la propriété choisie fait partie d'une clé à plusieurs propriétés, l'écran l'exige : « Une valeur n'est identifiée que par le couple … : associez aussi les autres propriétés de la clé. » Pour chaque autre propriété de la clé, choisissez la propriété de l'asset qui la porte (celle qui a le **même nom** est proposée en premier).
4. **Lier**. Le bouton reste grisé tant qu'une propriété de la clé manque : « Associez une propriété de l'asset à : … »

Une fois liée, la cellule montre une étiquette `référentiel · propriété` :

| Couleur | Sens |
|---|---|
| Verte | Le lien est complet. |
| Orange, « clé N/N » | **Lien partiel** : « la clé demande aussi … ». |
| Rouge, **cassé** | « Référentiel ou propriété introuvable : à relier ou délier. » |

Un clic sur l'étiquette propose **Modifier** et **Délier**. Si la propriété fait partie d'un groupe de clé, délier demande confirmation : « Délier aussi … : tout le groupe de la clé est délié en une fois. » (**Délier le groupe**).

Sous l'étiquette, Ossie compare les valeurs que la source déclare pour cette propriété avec celles du référentiel :

- « La valeur déclarée existe dans le référentiel. » : tout va bien ;
- « N valeur déclarée absente du référentiel : … » : en avertissement ;
- « N valeur du référentiel jamais utilisée : … » : pour information.

Cette comparaison est refaite à chaque lecture, donc après chaque collecte.

## Onglet Gouvernance

| Bloc | Contenu |
|---|---|
| **Tags de l'asset** et **Tags des propriétés** | Les tags posés, en lecture. « Les tags se posent dans l'onglet « Enrichissement » de l'objet », avec le lien **Voir dans l'Explorateur raw**. |
| **Certification** | Un seul niveau par asset. Cliquez sur un niveau pour le poser ; **Retirer le niveau** l'enlève. Un niveau restreint demande la capacité « Gouvernance : certifier » : sans elle, il est grisé. « Aucune certification définie. » renvoie vers **Définir les niveaux**. |
| **Classification de l'asset** | Par schéma : la **Valeur effective** (**déclarée**, ou « dérivée des champs ») et **Déclarer sur l'asset** pour imposer un niveau (« — dérivée — » revient à la valeur calculée). |
| **Classification des champs** | Un niveau par champ et par schéma. **+ classer** pose un niveau ; un clic sur un badge le change. |

Quelques cas particuliers de la classification :

- **Écart** : « l'asset est déclaré « … » alors que le champ … est « … ». La valeur déclarée l'emporte. »
- Une valeur posée **par règle** s'affiche avec cette mention. **Déclarer une autre valeur** la remplace ; **Retirer** (avec le droit de gouvernance) la retire.
- « Trait plein : valeur déclarée. Pointillés : valeur dérivée (infobulle). »

Chaque choix est enregistré tout de suite dans votre brouillon.

## Onglet Historique

Les commits publiés qui ont touché l'asset, « par *auteur*, le *date* ». « Aucun commit publié n'a encore touché cet asset (le brouillon n'a pas d'histoire). »

## Regrouper des assets dans un domaine

Avec le droit d'écrire la curation, chaque ligne de la liste porte une case à cocher.

1. Cochez les assets voulus : un bandeau affiche « N sélectionné(s) ».
2. **Ajouter à un domaine…** ouvre la fenêtre **Regrouper dans un domaine**.

La suite est décrite dans [[Domaines|Domaines]].

## Les assets orphelins

Deux situations portent ce nom.

**L'objet raw a disparu.** L'asset existe, mais son objet n'est plus dans la couche raw (fichier supprimé, répertoire exclu…). L'asset porte le badge **orphelin** et la pastille **Orphelins** permet de les lister. Il n'est pas supprimé : une nouvelle collecte peut retrouver l'objet ; sinon retirez l'asset.

**La source n'existe plus.** Des fichiers d'assets peuvent rester sous une source supprimée avant que la suppression n'emporte les assets. Un bandeau le dit : « La source « … » n'existe plus : N fichier(s) d'asset(s) reste(nt) orphelin(s). » et précise « Redéclarer la source au même nom les retrouve ; sinon, supprimez-les. »

- **Supprimer les assets orphelins** liste les fichiers concernés et demande confirmation.
- **Supprimer** les retire de votre brouillon. Ce bouton demande le droit de déclarer des sources.

Le même bandeau s'affiche sur la page Publier.

### Un domaine pointe vers un asset absent

Si un domaine référence des assets qui ne sont plus retenus, un bandeau orange le signale : « *Domaine* : N asset référencé absent de la Curation ». Ses datasets restent, mais ne se rafraîchissent plus. Pour chaque asset :

- **Retenir à nouveau** ouvre l'objet dans l'explorateur raw, s'il y existe encore ;
- **Retirer du domaine** ouvre le domaine, pour en retirer le dataset.

## Droits

| Droit | Ce qu'il permet |
|---|---|
| Curation · Consulter | Voir la liste et les assets. |
| Curation · Modifier | **Rédiger**, **+ Lier**, classer, certifier, cocher des assets pour un domaine. |
| Gouvernance · Certifier | Poser un niveau de certification restreint. |
| Gouvernance · Modifier | Retirer une valeur de classification posée par règle. |
| Sources · Déclarer | **Supprimer les assets orphelins** d'une source qui n'existe plus. |

Sans le droit de modifier, les boutons **Rédiger** sont grisés : « Lecture seule : droit d'écriture de la curation requis. »
