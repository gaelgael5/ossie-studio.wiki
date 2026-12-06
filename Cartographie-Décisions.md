L'écran **Décisions** (menu **Cartographie**) montre les décisions DMN de l'espace, en vignettes, et permet d'en créer ou d'en importer. Cette page ne couvre que la liste ; pour modifier une décision ouverte, voir [[DMN en accéléré|DMN-en-accéléré]].

> **L'idée en 30 secondes.** Une décision DMN est le **détail** d'une décision métier : ses règles, ses données d'entrée et ses sources d'autorité. On la **rattache** à l'objet de la cartographie qu'elle détaille. Ses données d'entrée peuvent à leur tour être rattachées à des objets de la cartographie.

## Ce que montre une vignette

Un clic n'importe où sur la vignette ouvre la décision.

| Élément | Ce qu'il dit |
|---|---|
| Aperçu | Le dessin de la décision, en réduction. |
| Nom | Le nom de la décision. |
| Pastille **nouveau** | Créée dans votre brouillon, jamais publiée. |
| Pastille **non publié** | Déjà publiée, mais modifiée dans votre brouillon. |
| Clé | L'identifiant de la décision (ex. `DMN-REMISE-CLIENT`). |
| **Détaille …** (lien) | L'objet détaillé. Le lien ouvre sa [[fiche|Cartographie-Fiche-objet]]. |
| **Non rattachée à un objet de la cartographie** | La décision ne dit pas ce qu'elle détaille. |
| **N problèmes à corriger** | Le fichier comporte des erreurs ; ouvrez-le pour les voir. |
| **N décisions**, **N données d'entrée**, **N sources d'autorité** | Le contenu du dessin. |
| **N données d'entrée non rattachées** | Des données d'entrée ne désignent encore aucun objet de la cartographie. |
| **créé le** / **modifié le** | La date de la dernière modification publiée, et son auteur. **non publié** si aucune date publiée. |
| **Rattacher…** | À la place de l'auteur, sur une décision non rattachée. Visible avec le droit de modifier. |
| **…** | Le menu d'actions (suppression). Visible avec le droit de modifier. |
| **Ouvrir** | Ouvre la décision dans l'éditeur. |

## Retrouver une décision

- **Rechercher une décision…** : une partie du nom, de la clé ou du nom de l'objet détaillé ; casse et accents ignorés.
- **Toutes / Rattachées / Non rattachées** : filtre sur le rattachement à un objet. **Non rattachées** montre ce qui reste à ranger.
- À droite, le nombre total de décisions. La liste est triée par nom.

« Aucune décision ne correspond aux filtres. » : élargissez la recherche ou repassez sur **Toutes**.

## Créer une décision

Avec le droit de modifier la cartographie : **+ Nouvelle décision** en haut à droite, ou la dernière vignette de la liste.

1. Saisissez le **Nom** : la **Clé** se remplit toute seule (`DMN-` suivi du nom). Vous pouvez la corriger ; elle ne suit plus le nom ensuite.
2. La clé n'admet que des **majuscules, chiffres et tirets simples**, et doit être libre. Sous le champ, Ossie indique le fichier où la décision sera rangée.
3. **Objet détaillé** (facultatif) : choisissez l'objet que cette décision détaille.
4. **Créer et ouvrir** : la décision est créée dans votre brouillon et s'ouvre dans l'éditeur.

> 💡 La liste **Objet détaillé** propose les objets dont le type se détaille en DMN (réglage **Document de détail** du type, voir [[Types|Cartographie-Types]]). Si elle affiche « Aucun objet basé sur un type de décision n'existe », créez d'abord un tel objet.

## Importer un fichier DMN

Pour reprendre une décision faite dans un autre outil : **⇪ Importer un fichier DMN** en haut, ou **ou importer un fichier DMN** sur la dernière vignette.

1. **Choisir un fichier .dmn** (un `.xml` est aussi accepté). Ossie le vérifie aussitôt, sans rien écrire.
2. Lisez les **Vérifications** :

   | Vérification | Si elle échoue |
   |---|---|
   | **XML DMN … lisible** (avec la version) | « Fichier refusé : … » avec la raison. |
   | **Dessin présent (DMNDI)** | Sans dessin, la décision ne s'afficherait pas : l'import est bloqué. |
   | Nombre de décisions, données d'entrée, sources d'autorité | — (information) |
   | Données d'entrée non rattachées | Simple avertissement. |

3. Regardez l'**Aperçu**, à droite.
4. Vérifiez la **Clé** proposée et le **Nom** (repris du fichier ; modifiable).
5. **Objet détaillé** : facultatif, un fichier importé peut rester non rattaché.
6. **Importer et ouvrir**, actif seulement si le fichier est lisible, a un dessin et que la clé est correcte et libre.

Le fichier est gardé tel quel : éléments, identifiants, expressions FEEL et dessin. Les données d'entrée pourront ensuite être rattachées aux objets de la cartographie.

## Rattacher une décision

Sur une vignette **Non rattachée à un objet de la cartographie**, cliquez **Rattacher…**, choisissez l'**Objet détaillé**, puis **Rattacher**.

À l'ouverture d'une décision non rattachée, l'éditeur propose aussi de la rattacher (**Rattacher et ouvrir**) ou de **Continuer sans**.

## Supprimer une décision

**…** puis **Supprimer la décision**, et **Confirmer la suppression** (ou **Annuler**). Seul le fichier de la décision disparaît, dans votre brouillon ; les objets qu'elle désignait restent.

## Droits et brouillon

- Sans le droit de modifier la cartographie, ou en consultant la version publiée, vous voyez et ouvrez les décisions, sans boutons de création, d'import, de rattachement ni de suppression.
- Tout s'écrit dans **votre brouillon** ; les pastilles **nouveau** et **non publié** rappellent ce qui reste à publier.

## Personnalisation

Le bouton **Personnalisation** de l'onglet Décisions règle, pour tout l'espace, les objets admis par chaque élément DMN et le style des formes : voir [[Personnalisation des diagrammes DMN|Cartographie-Personnalisation-DMN]].
