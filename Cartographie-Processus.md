L'écran **Processus** (menu **Cartographie**) montre les processus BPMN de l'espace, en vignettes, et permet d'en créer ou d'en importer. Cette page ne couvre que la liste ; pour dessiner dans un processus ouvert, voir [[BPMN en accéléré|BPMN-en-accéléré]].

> **L'idée en 30 secondes.** Un processus BPMN est le **détail** d'un processus métier de la cartographie : qui participe, qui fait quoi, quelles données circulent. On le **rattache** à l'objet processus métier qu'il détaille. Les éléments du dessin (participants, couloirs, données…) peuvent à leur tour être rattachés à des objets de la cartographie.

## Ce que montre une vignette

Un clic n'importe où sur la vignette ouvre le processus.

| Élément | Ce qu'il dit |
|---|---|
| Aperçu | Le dessin du processus, en réduction. |
| Nom | Le nom du processus. |
| Pastille **nouveau** | Créé dans votre brouillon, jamais publié. |
| Pastille **non publié** | Déjà publié, mais modifié dans votre brouillon. |
| Clé | L'identifiant du processus (ex. `PRC-PRISE-COMMANDE-DETAIL`). |
| **détail de …** (lien) | Le processus métier détaillé. Le lien ouvre sa [[fiche|Cartographie-Fiche-objet]]. |
| **Non rattaché à un processus métier** | Le processus ne dit pas ce qu'il détaille. |
| **N problèmes à corriger** | Le fichier comporte des erreurs ; ouvrez-le pour les voir. |
| **N participants**, **N couloirs**, **N objets rattachés** | La taille du dessin, et combien de ses éléments désignent un objet de la cartographie. |
| **créé le** / **modifié le** | La date de la dernière modification publiée, et son auteur. **non publié** si aucune date publiée. |
| **Rattacher…** | À la place de l'auteur, sur un processus non rattaché. Visible avec le droit de modifier. |
| **…** | Le menu d'actions (suppression). Visible avec le droit de modifier. |
| **Ouvrir** | Ouvre le processus dans l'éditeur. |

## Retrouver un processus

- **Rechercher un processus…** : une partie du nom, de la clé ou du nom du processus métier détaillé ; casse et accents ignorés.
- **Tous / Rattachés / Non rattachés** : filtre sur le rattachement à un processus métier. **Non rattachés** montre ce qui reste à ranger.
- **Participant** : ne garde que les processus où figure ce participant (BPMN « pool »). **Tous** retire le filtre.
- À droite, le nombre total de processus. La liste est triée par nom.

« Aucun processus ne correspond au filtre. » : élargissez l'un des filtres.

## Créer un processus

Avec le droit de modifier la cartographie : **+ Nouveau processus** en haut à droite, ou la dernière vignette de la liste.

1. Saisissez le **Nom** : la **Clé** se remplit toute seule (`PRC-` suivi du nom). Vous pouvez la corriger ; elle ne suit plus le nom ensuite.
2. La clé n'admet que des **majuscules, chiffres et tirets simples**, et doit être libre. Sous le champ, Ossie indique le fichier où le processus sera rangé.
3. **Détail du processus métier** (facultatif) : choisissez l'objet que ce processus détaille.
4. **Créer et ouvrir** : le processus est créé dans votre brouillon et s'ouvre dans l'éditeur.

> 💡 La liste **Détail du processus métier** propose les objets dont le type se détaille en BPMN (réglage **Document de détail** du type, voir [[Types|Cartographie-Types]]). Si elle affiche « Aucun objet basé sur un type de processus métier n'existe », créez d'abord un tel objet.

## Importer un fichier BPMN

Pour reprendre un dessin fait dans un autre outil : **⇪ Importer un fichier BPMN** en haut, ou **ou importer un fichier BPMN** sur la dernière vignette.

1. **Choisir un fichier .bpmn** (un `.xml` est aussi accepté). Ossie le vérifie aussitôt, sans rien écrire.
2. Lisez les **Vérifications** :

   | Vérification | Si elle échoue |
   |---|---|
   | **XML BPMN 2.0 valide** | « Fichier refusé : … » avec la raison. |
   | **Dessin présent (section bpmndi)** | Un fichier sans dessin est refusé. |
   | Nombre de participants, couloirs, éléments, flux | — (information) |
   | Éléments rattachés à des objets de la cartographie | Simple avertissement si aucun. |

3. Regardez l'**Aperçu**, à droite.
4. Vérifiez la **Clé** proposée et le **Nom** (repris du fichier ; modifiable).
5. **Détail du processus métier** : facultatif maintenant ; il sera demandé à la première ouverture.
6. **Importer et ouvrir**, actif seulement si le fichier est valide, a un dessin et que la clé est correcte et libre.

Le fichier est gardé tel quel : éléments, identifiants et dessin. Les couloirs pourront ensuite être rattachés aux rôles de la cartographie depuis l'éditeur.

## Rattacher un processus

Sur une vignette **Non rattaché à un processus métier**, cliquez **Rattacher…**, choisissez le processus métier détaillé, puis **Rattacher**.

À l'ouverture d'un processus non rattaché, l'éditeur propose aussi de le rattacher (**Rattacher et ouvrir**) ou de **Continuer sans**.

## Supprimer un processus

**…** puis **Supprimer le processus**, et **Confirmer la suppression** (ou **Annuler**). Seul le fichier du processus disparaît, dans votre brouillon ; les objets qu'il désignait restent.

## Droits et brouillon

- Sans le droit de modifier la cartographie, ou en consultant la version publiée, vous voyez et ouvrez les processus, sans boutons de création, d'import, de rattachement ni de suppression.
- Tout s'écrit dans **votre brouillon** ; les pastilles **nouveau** et **non publié** rappellent ce qui reste à publier.
