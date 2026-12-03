L'écran **Séquences** (menu **Cartographie**) montre les diagrammes de séquence de l'espace, en vignettes, et permet d'en créer ou d'en importer. Cette page décrit la liste, puis la page d'une séquence ouverte et son éditeur.

> **L'idée en 30 secondes.** Un diagramme de séquence montre **qui échange avec qui, dans quel ordre**. C'est le **détail** d'une interaction de la cartographie : on le **rattache** à l'objet qu'il détaille. Ses **participants** peuvent représenter des objets de la cartographie (une application, un acteur…), et ses **messages** porter une **relation Flux** existante entre ces objets. Le diagramme est rangé au format Mermaid.

## Ce que montre une vignette

Un clic n'importe où sur la vignette ouvre la séquence.

| Élément | Ce qu'il dit |
|---|---|
| Aperçu | Le dessin de la séquence, en réduction. |
| Nom | Le nom de la séquence. |
| Pastille **nouveau** | Créée dans votre brouillon, jamais publiée. |
| Pastille **non publié** | Déjà publiée, mais modifiée dans votre brouillon. |
| Clé | L'identifiant de la séquence (ex. `SEQ-PASSAGE-COMMANDE`). |
| **Détaille …** (lien) | L'objet détaillé. Le lien ouvre sa [[fiche|Cartographie-Fiche-objet]]. |
| **Non rattachée à un objet de la cartographie** | La séquence ne dit pas ce qu'elle détaille. |
| **N problèmes à corriger** | Le fichier comporte des erreurs ; ouvrez-le pour les voir. |
| **N participants**, **N messages** | La taille du dessin. |
| **N participants reliés**, **N messages reliés** | Combien de participants représentent un objet de la cartographie, et combien de messages portent une relation Flux. |
| **créé le** / **modifié le** | La date de la dernière modification publiée, et son auteur. **non publié** si aucune date publiée. |
| **Rattacher…** | À la place de l'auteur, sur une séquence non rattachée. Visible avec le droit de modifier. |
| **…** | Le menu d'actions (suppression). Visible avec le droit de modifier. |
| **Ouvrir** | Ouvre la séquence dans l'éditeur. |

## Retrouver une séquence

- **Rechercher une séquence…** : une partie du nom, de la clé ou du nom de l'objet détaillé ; casse et accents ignorés.
- **Toutes / Rattachées / Non rattachées** : filtre sur le rattachement à un objet. **Non rattachées** montre ce qui reste à ranger.
- À droite, le nombre total de séquences. La liste est triée par nom.

« Aucune séquence ne correspond aux filtres. » : élargissez la recherche ou repassez sur **Toutes**.

## Ce qu'une séquence détaille

Une séquence détaille une **interaction** : un objet dont le type repose sur ArchiMate **Interaction applicative** ou **Interaction métier**, et a pour document de détail **Séquence**. Ce document de détail se choisit à la création du type (voir [[Types|Cartographie-Types]]) et ne se change plus : un type existant ne peut pas le prendre.

Si aucun type de votre cartographie ne se détaille en séquence, la fenêtre **Rattacher** le dit et donne la marche à suivre : créer le type depuis **Cartographie › Types › « + Ajouter »**, créer l'objet de l'interaction dans ce type, puis revenir rattacher la séquence. Le lien **Aller aux types** y mène.

## Créer une séquence

Avec le droit de modifier la cartographie : **+ Nouvelle séquence** en haut à droite, ou la dernière vignette de la liste.

1. Saisissez le **Nom** : la **Clé** se remplit toute seule (`SEQ-` suivi du nom). Vous pouvez la corriger ; elle ne suit plus le nom ensuite.
2. La clé n'admet que des **majuscules, chiffres et tirets simples**, et doit être libre (« Une séquence porte déjà cette clé. »). Sous le champ, Ossie indique le fichier où la séquence sera rangée.
3. **Objet détaillé** (facultatif) : choisissez l'interaction que cette séquence détaille. Si la liste affiche « Aucun objet dont le type se détaille en séquence n'existe », créez d'abord un tel objet.
4. **Créer et ouvrir** : la séquence est créée dans votre brouillon et s'ouvre dans l'éditeur.

Depuis la fiche d'une interaction, le bloc **Détail séquence** propose aussi **+ Nouveau** : la séquence créée est déjà rattachée à l'objet.

## Importer un fichier Mermaid ou PlantUML

Pour reprendre un diagramme fait dans un autre outil : **⇪ Importer un fichier Mermaid ou PlantUML** en haut, ou **ou importer un fichier Mermaid ou PlantUML** sur la dernière vignette.

1. **Choisir un fichier .mmd, .puml ou .plantuml** (un `.txt` est aussi accepté ; il est lu comme PlantUML s'il commence par `@startuml`). Ossie le vérifie aussitôt, sans rien écrire.
2. Lisez les **Vérifications** :

   | Vérification | Si elle échoue |
   |---|---|
   | **Diagramme de séquence Mermaid (sequenceDiagram)** | « Fichier refusé : … » avec la raison. |
   | **Diagramme de séquence PlantUML converti en Mermaid** (fichier PlantUML) | « PlantUML illisible (ligne N) : … ». |
   | Constructions PlantUML non converties | Simple avertissement : « N constructions PlantUML non converties, ignorées : », avec la ligne et le motif de chacune. |

3. Vérifiez la **Clé** proposée et le **Nom** (repris du fichier ; modifiable).
4. **Objet détaillé** : facultatif, un fichier importé peut rester non rattaché.
5. **Importer et ouvrir**, actif seulement si le fichier est valide et que la clé est correcte et libre.

Un fichier Mermaid est gardé tel quel ; le nom et l'objet détaillé vont dans son annexe. Un fichier PlantUML est converti en Mermaid : c'est le Mermaid obtenu qui est rangé, le fichier PlantUML n'est pas gardé.

## Rattacher une séquence

Sur une vignette **Non rattachée à un objet de la cartographie**, cliquez **Rattacher…**, choisissez l'**Objet détaillé**, puis **Rattacher**. La fenêtre rappelle ce qu'on peut rattacher et nomme les types qui se détaillent en séquence.

Depuis la fiche d'une interaction, **Rattacher un existant…** fait la même chose dans l'autre sens, voir [[Fiche d'un objet|Cartographie-Fiche-objet]].

## Supprimer une séquence

**…** puis **Supprimer la séquence**, et **Confirmer la suppression** (ou **Annuler**). Seule la séquence disparaît, dans votre brouillon ; les objets et les relations qu'elle désignait restent.

## La page d'une séquence

On y arrive par **Ouvrir**, après une création ou un import, ou depuis le bloc **Détail séquence** de la fiche d'un objet.

### L'en-tête

- Fil d'Ariane **Cartographie › Séquences › nom**, puis le nom, la clé, les pastilles **nouveau** ou **non publié**, et **lecture seule** sans le droit de modifier.
- **Détaille …** (lien vers la fiche de l'objet), ou **Non rattachée à un objet de la cartographie**.
- **Aide** ouvre cette page ; **← Séquences** revient à la liste.
- Avec le droit de modifier :
  - **Rattacher…** (ou **Changer l'objet détaillé…** si la séquence est déjà rattachée) ouvre la fenêtre de rattachement ;
  - **Détacher** retire le rattachement ;
  - **Supprimer la séquence**, puis **Confirmer la suppression** : vous revenez à la liste ;
  - **Enregistrer** (ou Ctrl+S), grisé tant que rien n'a changé. La mention **modifié, non enregistré** rappelle qu'il reste à enregistrer.

Un bloc **Problèmes** liste les erreurs trouvées à la lecture du fichier.

### Dessin ou source

Deux boutons au-dessus de l'éditeur : **Dessin** montre le diagramme, **Source Mermaid** son texte. Les deux restent synchronisés : vous pouvez aussi modifier le texte Mermaid directement. Une action de la boîte à outils ramène sur le dessin.

L'écran a trois parties : la **Boîte à outils** à gauche, le diagramme au centre, le panneau **Propriétés** à droite. Faites glisser les barres de séparation pour élargir l'une ou l'autre ; Ossie retient les largeurs.

### La boîte à outils

Visible avec le droit de modifier.

- **Ajouter** :
  - **+ Participant** et **+ Acteur** ajoutent un participant libre (« Participant 1 », « Acteur 1 »…), qui ne représente aucun objet ;
  - pour un message, choisissez l'**Émetteur du message** et le **Destinataire du message**, puis **+ Message**. Les participants sélectionnés sur le dessin remplissent ces deux listes. Le message se place après l'élément sélectionné, sinon à la fin ;
  - **+ Note** pose une note sur les participants sélectionnés (par-dessus s'il y en a deux), sinon sur l'émetteur du message sélectionné, sinon sur le premier participant.

  Les boutons de message et de note sont grisés tant qu'il n'y a aucun participant (« Ajoutez d'abord un participant. »).
- **Encadrer la sélection** : sélectionnez sur le dessin des messages ou des notes qui se suivent, puis choisissez le bloc : **Si / sinon**, **Optionnel**, **Boucle**, **Parallèle**, **Critique**, **Interruption** ou **Zone**. « Seuls des éléments qui se suivent s'encadrent dans un bloc. » si la sélection a des trous.
- **Objets de la cartographie** : tous les objets de l'espace, rangés par type dans des groupes repliés (un clic sur un groupe l'ouvre). **Rechercher un objet…** filtre par nom, clé ou type et ouvre les groupes où il trouve. Un clic sur un objet ajoute un participant qui le représente. La mention **déjà dans le diagramme** signale un objet déjà représenté.

### Le panneau Propriétés

Sans sélection, il montre **La séquence** : le nombre de participants et de messages, le **Fichier** du diagramme, l'**Annexe** (où vont le nom, l'objet détaillé et les liens vers la cartographie ; « Pas d'annexe. » s'il n'y en a pas encore) et les dates de création et de modification.

Un clic sur un élément du dessin affiche ses propriétés. Chaque changement s'applique aussitôt au dessin ; il n'est écrit qu'à **Enregistrer**.

| Élément | Propriétés |
|---|---|
| **Participant** | **Identifiant** (lecture seule), **Libellé**, **Type** (**Participant** ou **Acteur**), **Objet de la cartographie** : l'objet qu'il représente, de n'importe quel type, ou **Aucun objet**. |
| **Message** | **Émetteur**, **Destinataire**, **Libellé**, **Flèche** (trait plein ou pointillé, fléché, croix, asynchrone…), **Relation Flux** : la relation qu'il porte, ou **Aucune relation**. |
| **Note** | **Position** (**À gauche**, **À droite**, **Par-dessus**), **Participants** (lecture seule), **Texte**. |
| **Bloc** | **Type de bloc**, et le libellé de chaque **Branche**. |

**La relation Flux d'un message.** La liste propose les relations dont le type repose sur ArchiMate Flux, affichées « nom (source → cible) ». Quand l'émetteur et le destinataire représentent chacun un objet de la cartographie, seules les relations entre ces deux objets sont proposées, dans un sens ou dans l'autre (une réponse remonte la même relation). Si l'un des deux ne représente aucun objet, toutes les relations Flux sont proposées. Une relation ou un objet qui n'existe plus reste affiché, suivi de « (introuvable) ».

En tête du panneau, **Ouvrir la fiche de …** mène à l'objet représenté par un participant, et **Ouvrir la relation Flux …** à la relation portée par un message.

Sous les propriétés, la **Description** de l'élément se rédige en texte mis en forme ; « Pas de description. » en lecture seule quand elle est vide.

Au bas du panneau :

- **+ Branche** ajoute une branche à un bloc **Si / sinon**, **Parallèle** ou **Critique** ;
- **Retirer le cadre** supprime un bloc en gardant ce qu'il contient ;
- **Supprimer l'élément**, puis **Confirmer la suppression**.

Quand plusieurs éléments sont sélectionnés, le panneau en donne le nombre : la boîte à outils les encadre dans un bloc s'ils se suivent.

### Enregistrer

**Enregistrer** (ou Ctrl+S) écrit la séquence dans votre brouillon. Ossie la contrôle avant de l'écrire : en cas de refus, les problèmes (une référence inconnue, par exemple) s'affichent sous l'en-tête. Quitter la page avec des modifications non enregistrées vous propose **Rester**, **Quitter sans enregistrer** ou **Enregistrer et quitter**.

## Droits et brouillon

- Sans le droit de modifier la cartographie, ou en consultant la version publiée, vous voyez et ouvrez les séquences, sans boutons de création, d'import, de rattachement ni de suppression. La page d'une séquence s'ouvre en lecture seule : ni boîte à outils, ni **Enregistrer** ; le panneau montre les propriétés sans les modifier.
- Tout s'écrit dans **votre brouillon** ; les pastilles **nouveau** et **non publié** rappellent ce qui reste à publier.
