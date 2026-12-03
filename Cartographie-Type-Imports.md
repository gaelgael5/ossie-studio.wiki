L'onglet **Imports** de la page d'un type sert à créer ou mettre à jour les objets de ce type à partir d'un fichier (CSV, Excel ou JSON). Cette page décrit l'onglet ; le détail d'une exécution qui a gardé des éléments est expliqué dans [[Exécution d'un import|Cartographie-Exécution-import]].

> **L'idée en 30 secondes.** Un import se prépare une fois et se rejoue à chaque nouveau fichier. Vous déposez un **fichier d'exemple**, vous dites quelle colonne remplit quelle propriété, Ossie écrit un **template JSLT** qui transforme chaque ligne en un objet du type. Vous l'essayez avec **Tester l'exécution**, sans rien écrire, puis vous **importez** : les objets sont créés ou modifiés dans votre brouillon. **Une ligne = un objet**, reconnu par sa **clé**.

## La liste des imports

À gauche, les imports déclarés pour ce type. Chaque ligne donne le libellé, le format et la date du dernier import (« jamais importé » sinon). Un clic ouvre l'import.

Pour en créer un :

1. **+ Ajouter** (visible avec le droit de modifier).
2. Saisissez le **Libellé** ; le **Slug** se remplit seul.
3. Choisissez le **Format** : CSV, JSON ou Excel (xlsx).
4. **Créer** : l'import s'ouvre, vide.

En tête de l'import ouvert : son libellé, son format, son slug et « dernier import le … par … ». **Renommer** change le libellé ; **Supprimer** retire la déclaration, le template et le fichier d'exemple, après confirmation.

L'import se règle en trois sous-onglets numérotés.

## 1. Fichier d'exemple

| Élément | Usage |
|---|---|
| **Stratégie de suppression** | Ce que deviennent les objets absents du fichier (voir plus bas). Le texte à côté explique le choix courant. |
| **Déposer un fichier d'exemple** / **Remplacer le fichier d'exemple** | Un fichier représentatif. Ses réglages de lecture sont devinés au dépôt. |
| **Lecture du CSV** | **Séparateur**, **Encodage**, **Première ligne = en-tête**. |
| **Lecture du classeur** | Pour Excel : la **Feuille** à lire (si le classeur en a plusieurs) et l'en-tête. |
| **Colonnes du fichier et propriétés du modèle** | Pour chaque colonne, la propriété du type qu'elle remplit (**— Aucune —** sinon). |

- **Ajouter au modèle (nom)** : crée dans le type la propriété manquante d'une colonne. Vous pouvez cliquer plusieurs colonnes à la suite, elles sont traitées une par une.
- La propriété choisie pour chaque colonne est reprise par **Résoudre le template**.

## 2. Aperçu

Les lignes du fichier d'exemple, numérotées comme dans le fichier.

- Trois filtres, appliqués sur tout le fichier : un texte, une colonne, des numéros de ligne (`120, 100-150, 3, 7`). **Effacer les filtres** les retire.
- Une valeur de plus de 50 caractères est coupée : un clic l'affiche en entier.
- **Chemins détectés** : les chemins (`$.colonne`…) que le template peut utiliser.
- **Nettoyer** retire le fichier d'exemple, après confirmation. Le template et les correspondances sont gardés.

## 3. Template JSLT

À gauche, l'éditeur du template. Après `$.`, il propose les colonnes du fichier. Le template rend, pour chaque ligne : `cle`, `nom`, `documentation` (facultative) et `proprietes`. Pour un **type de relation**, il rend aussi `source` et `cible` : une clé `type/CLÉ`, ou une clé seule si elle n'existe que dans un type.

Les actions sont des icônes, sur la ligne des sous-onglets :

| Icône | Effet |
|---|---|
| **Tester l'exécution** (Ctrl+Entrée) | Passe le fichier d'exemple dans le template, sans rien écrire. |
| **Résoudre le template** | Écrit un template à partir des correspondances. Il remplace le texte de l'éditeur, sans l'enregistrer. |
| **Importer le fichier d'exemple** | Lance l'import sur le fichier d'exemple. |
| **Importer un fichier…** | Lance l'import sur un autre fichier, choisi sur votre poste. |
| **Supprimer les éléments créés par cet import** | Après confirmation, supprime ce que cet import a créé. Ce qui a été créé à la main ou par un autre import n'est pas touché ; ce qui est encore utilisé est gardé. |

La documentation du langage JSLT est en lien sous les icônes.

## Lire le résultat

À droite, **Résultat sur le fichier d'exemple** (après **Tester l'exécution**) ou le compte rendu de l'import :

- des compteurs : lignes, **nouvelle(s)**, **modifiée(s)**, **inchangée(s)**, **supprimée(s)**, **absent(s) gardé(s)**, **gardé(s) car utilisé(s)**, **en erreur**, **taguée(s)** ;
- les **différences** ligne par ligne : nouvelle valeur, propriété avant → après, absent supprimé ou gardé (avec la raison). Une clé mène à la fiche de l'objet ;
- les **erreurs regroupées** par cause, avec les valeurs en cause ; **Voir les lignes** déplie le détail ;
- **Télécharger les erreurs (CSV)** : numéro de ligne, message, puis la ligne complète du fichier.

Une erreur dans le template lui-même s'affiche à part, avec la ligne en cause et une piste de correction.

### Les modèles qui citent un objet supprimé

Si l'import va supprimer des objets encore cités par des modèles (diagrammes), le résultat l'annonce : « N modèles citent un objet que cet import va supprimer », avec, pour chaque modèle, un lien qui l'ouvre et les clés des objets en cause. C'est un avertissement : la présence dans un modèle ne retient pas un objet, et l'import ne réécrit jamais un modèle. Ces modèles ne s'enregistreront plus tant que vous n'aurez pas retiré ces éléments. Pour l'éviter, corrigez le fichier ou le template (une clé qui change crée un autre objet), ou choisissez de garder les absents.

Après l'import, le compte rendu le rappelle (« N modèles citaient un objet que cet import a supprimé ») : ouvrez chaque modèle et utilisez **Retirer les éléments disparus et enregistrer**, voir [[Modèles|Cartographie-Modèles]].

### Le diagnostic des clés

Quand beaucoup de lignes échouent parce qu'une extrémité (source, cible) est introuvable, un bloc **Diagnostic** compare les **Clés produites par le template** aux **Clés existantes dans l'espace**. Il propose des **Rapprochements** et nomme l'écart commun : un préfixe en trop, la casse, une clé qui existe dans un autre type (désignez-la alors par `type/CLÉ`), ou le nom de l'objet utilisé à la place de sa clé.

## Importer

L'import applique **ce que l'écran montre** (template, réglages, fichier), même non enregistré. Il écrit dans votre brouillon :

- un objet absent est **créé**, un objet présent est **modifié** — jamais sa clé, ni la source ou la cible d'une relation ;
- les lignes en erreur sont **écartées**, les autres importées ; un objet visé par une ligne en erreur n'est pas supprimé ;
- seuls un template illisible ou un fichier sans aucune ligne valide refusent l'import : rien n'est écrit ;
- un fichier sans changement n'écrit rien.

### Les lignes taguées

Si une valeur manque au référentiel lié à une propriété, la ligne n'est pas refusée mais **taguée**. Avant d'écrire, Ossie s'arrête et affiche **Lignes taguées à vérifier**. Chaque ligne dit sa clé, son numéro, et pour chaque valeur en cause « propriété : valeur absente du référentiel … ».

- **Refuser** : cochez cette case sur les lignes à ne pas importer. Une ligne refusée n'est pas écrite, et l'élément existant de même clé n'est pas supprimé.
- **Ajouter au référentiel** : à côté d'une valeur en cause, ajoute cette valeur, telle qu'écrite dans la ligne, comme nouveau code du référentiel, dans votre brouillon. Ossie revérifie aussitôt toutes les lignes taguées : celles qui n'ont plus de valeur absente disparaissent de la liste, avec leur case **Refuser**. Quand il n'en reste aucune, « Plus aucune ligne taguée : l'import peut être relancé sans avertissement. » ; relancez l'import. Rien n'est écrit dans les objets à ce moment-là.
- L'ajout est impossible, avec la raison, pour un référentiel à clé composée, un référentiel à usage interne de l'application, ou un référentiel dont d'autres propriétés obligatoires devraient être remplies. Il demande le droit de modifier les référentiels.

Puis **Importer toutes les lignes** ou **Importer (N lignes refusées)** ; **Annuler** renonce. Les lignes non refusées sont importées, et l'objet est signalé sur sa fiche.

Si des objets à supprimer sont encore utilisés, ils sont gardés : « N éléments gardés car utilisés — **voir le détail** » mène à la page de l'exécution.

## La stratégie de suppression

| Stratégie | Effet |
|---|---|
| **On garde les éléments existants qui ne sont pas dans la liste** | Le fichier ajoute et corrige, il ne supprime jamais. |
| **On supprime les éléments absents que cet import a créés** | Seul ce que cet import avait créé disparaît. |
| **On supprime tous les éléments absents** | Le fichier fait foi pour tout le type, quelle que soit l'origine des objets. |

Dans les deux derniers cas, un objet encore visé par une relation est **gardé et signalé**.

## Enregistrer

Le fichier d'exemple, la lecture, la stratégie, les correspondances et le template restent **en attente** jusqu'au bouton **Enregistrer** en haut de la page (ou Ctrl+S). Changer d'import ou quitter la page avec des modifications en attente vous le demande.

Sans le droit de modifier la cartographie, l'onglet se consulte, et **Tester l'exécution** reste possible : pas d'ajout, pas d'import, réglages grisés.
