Le pendant du cours [[BPMN|BPMN-en-accéléré]] : tout ce qu'il faut pour lire et corriger une décision dans Ossie Studio, rien de plus. Le vocabulaire suit l'éditeur DMN d'urban-dmn (Apache KIE), dont les libellés sont en anglais.

> **L'idée en 30 secondes.** BPMN dit **qui fait quoi, dans quel ordre**. DMN dit **comment on décide**. Il a deux étages :
> - le **schéma des exigences** (DRD) montre de quoi dépend chaque décision ;
> - la **table de décision** écrit la règle elle-même, ligne par ligne.
>
> Pour lire un DRD, partez de la décision du haut et descendez le long des flèches jusqu'aux données. Pour lire une table, prenez un cas concret et cherchez la ligne qui lui correspond.

## Les 4 familles de formes

| Forme | Famille | Ça veut dire |
|---|---|---|
| **Rectangle** | Décision | Une question à laquelle on répond par un résultat : la remise, l'éligibilité, le niveau de risque. |
| **Ovale allongé** | Donnée d'entrée | Une information fournie de l'extérieur, qu'on ne calcule pas ici. |
| **Document** ou **coins coupés** | Connaissance | D'où vient la règle (un règlement, une politique) ou un savoir réutilisable. |
| **Flèche** | Exigence | « A besoin de ». Elle part de ce qui est utilisé et pointe vers ce qui l'utilise. |

## Votre palette, élément par élément

### Les nœuds

| Pictogramme | Élément | Usage |
|---|---|---|
| <img src="images/dmn/decision.svg" width="56" height="44" alt="Décision"> | **Décision** (Decision) | Un résultat qu'on détermine à partir d'autres éléments. Nommez-la par ce qu'elle produit : *« Remise accordée »*, *« Dossier éligible »*. Sa logique (souvent une table) s'ouvre depuis le nœud. |
| <img src="images/dmn/donnee-entree.svg" width="56" height="44" alt="Donnée d'entrée"> | **Donnée d'entrée** (Input Data) | Ce qu'on connaît déjà au moment de décider : *« Client »*, *« Montant commande »*. Elle ne dépend de rien, aucune flèche n'y entre.<br>Dans Ossie, c'est le premier élément à rattacher à votre carto : un objet métier, un dataset. |
| <img src="images/dmn/source-connaissance.svg" width="56" height="44" alt="Source de connaissance"> | **Source de connaissance** (Knowledge Source) | L'autorité qui justifie la règle : une politique commerciale, un texte de loi, un expert. Elle ne calcule rien ; elle dit **pourquoi** la décision est ainsi.<br>Rattachable elle aussi : un document de référence, un règlement. |
| <img src="images/dmn/modele-connaissance-metier.svg" width="56" height="44" alt="Modèle de connaissance métier"> | **Modèle de connaissance métier** (Business Knowledge Model, BKM) | Une règle réutilisable, comme une fonction : *« Barème de remise »*, appelé par plusieurs décisions. En atelier, on s'en passe au début. |
| <img src="images/dmn/service-decision.svg" width="56" height="44" alt="Service de décision"> | **Service de décision** (Decision Service) | Un groupe de décisions appelable d'un bloc depuis l'extérieur, par exemple par une tâche service du BPMN. Utile pour l'outillage ; rarement nécessaire pour comprendre. |
| <img src="images/dmn/annotation.svg" width="56" height="44" alt="Annotation"> | **Annotation** (Text Annotation) | Un commentaire libre, comme en BPMN. Notez-y les cas limites restés ouverts : *« et un client Pro sans montant ? »*. |

### Les trois flèches

| Pictogramme | Relation | Sens |
|---|---|---|
| <img src="images/dmn/exigence-information.svg" width="56" height="44" alt="Exigence d'information"> | **Exigence d'information** (pleine, pointe pleine) | « Cette décision a besoin de cette valeur ». Elle relie une donnée ou une autre décision à une décision. C'est la flèche principale. |
| <img src="images/dmn/exigence-connaissance.svg" width="56" height="44" alt="Exigence de connaissance"> | **Exigence de connaissance** (pointillée, pointe ouverte) | « Cette décision applique ce BKM ». |
| <img src="images/dmn/exigence-autorite.svg" width="56" height="44" alt="Exigence d'autorité"> | **Exigence d'autorité** (pointillée, rond plein) | « Cette règle vient de cette source ». Elle part d'une source de connaissance ; le rond est posé contre l'élément qu'elle justifie. |

## L'étage du dessous : la table de décision

Dans le DRD, chaque décision est une boîte fermée. La table l'ouvre :
- **une colonne par entrée** ;
- **une colonne de sortie**, après le double trait (ici marqué ‖) ;
- **une ligne par règle**.

Une ligne se lit « *si* toutes ces cellules sont vraies, *alors* ce résultat ».

| **U** | Catégorie client<br><sub>string</sub> | Montant commande<br><sub>number</sub> | ‖ Remise<br><sub>number</sub> |
|:---:|:---:|:---:|:---:|
| 1 | `"Pro"` | `>= 1000` | ‖ `0.10` |
| 2 | `"Pro"` | `< 1000` | ‖ `0.05` |
| 3 | `"Partenaire"` | `-` | ‖ `0.08` |
| 4 | `"Particulier"` | `-` | ‖ `0` |

- **U** en coin : la politique de résultat (hit policy). Ici, une seule ligne peut s'appliquer.
- **Sous chaque titre** : le type attendu. Un texte se compare à un texte, un nombre à un nombre.
- **Le tiret `-`** : « peu importe ». Pour un Partenaire, le montant ne change rien.
- **Les bornes** `< 1000` et `>= 1000` se touchent sans se chevaucher : aucun montant n'est oublié ni compté deux fois.

Essayez avec le jeton :
- Un client **Pro** qui commande **1 200 €**. Ligne 1 : « Pro » oui, « ≥ 1000 » oui, donc remise **10 %**.
- Un client **Association** ? Aucune ligne ne correspond, donc la remise est **vide (null)**. La table a un trou, et c'est exactement ce qu'un atelier doit trancher.

### Les politiques de résultat (hit policy)

| Lettre | Nom | Quand plusieurs lignes correspondent |
|---|---|---|
| **U** | Unique | Interdit : les lignes ne doivent jamais se chevaucher. **Le bon choix par défaut.** |
| **F** | First | La première ligne gagne. Pratique, mais l'ordre devient une règle cachée. |
| **P** | Priority | La sortie la plus prioritaire gagne, selon l'ordre des valeurs autorisées de la sortie. |
| **A** | Any | Autorisé seulement si toutes donnent le même résultat. |
| **C** | Collect | Toutes les lignes comptent : liste des résultats, ou somme **C+**, nombre **C#**, minimum **C<**, maximum **C>**. Typique d'un score. |
| **R** / **O** | Rule order / Output order | Liste de tous les résultats, dans l'ordre des lignes ou par priorité. |

### FEEL, le strict nécessaire

Les cellules s'écrivent en FEEL, le petit langage d'expression de DMN. Dix formes couvrent l'essentiel :

| On écrit | Ça veut dire |
|---|---|
| `"Pro"` | Égal au texte Pro. **Les guillemets sont obligatoires** pour un texte. |
| `"Pro", "Partenaire"` | L'un ou l'autre. |
| `not("Particulier")` | Tout sauf Particulier. |
| `>= 1000`, `< 18` | Comparaison à un nombre (point décimal : `0.10`, pas `0,10`). |
| `[10..20]` | De 10 à 20 inclus ; `[10..20[` exclut 20. |
| `-` | N'importe quelle valeur. |
| `true`, `false` | Oui / non, sans guillemets. |
| `null` | Valeur absente. |
| `date("2026-12-01")` | Une date. |
| `Client.categorie` | Un champ d'une donnée structurée. |

### Les types de données (onglet Data types)

L'onglet **Data types** de l'éditeur définit le vocabulaire :
- *Client* est une structure (catégorie, ancienneté…) ;
- *Catégorie* est un texte limité à « Pro », « Partenaire », « Particulier ».

Déclarer ces **valeurs autorisées** évite les fautes de frappe dans les cellules (`"pro"` ne vaut pas `"Pro"`) et rend les trous de la table visibles d'un coup d'œil.

## L'exemple fil rouge : la remise accordée

![Exemple DMN : décider de la remise accordée à une commande](images/dmn/exemple-remise.svg)

Lisez de haut en bas :
- La **Remise accordée** a besoin de la **Catégorie client** et du **Montant commande** (flèches pleines).
- La catégorie est elle-même une décision : elle se déduit de la donnée **Client** (ici, simplement `Client.categorie`).
- La **Politique commerciale** ne fournit aucune valeur : elle dit d'où vient le barème (rond plein, flèche d'autorité).
- Les deux ovales en bas sont rattachés à la carto.

Un DRD se lit vers le haut, il s'exécute vers le bas.

## Les 7 règles d'or

1. Une décision se nomme par son **résultat** (« Remise accordée », « Dossier éligible ») et répond à **une seule question**. Deux questions, deux décisions reliées.
2. Une donnée d'entrée est **fournie**, jamais calculée. Si on la calcule, c'est une décision.
3. Restez en **U** (Unique) tant que possible. Deux lignes qui se chevauchent en Unique, c'est une erreur ; le passage en First pour la faire taire cache le problème.
4. Une table doit être **complète** : chaque combinaison possible tombe sur une ligne. Sinon, le résultat est vide sans que personne ne le voie. Une dernière ligne « tout le reste » (`-` partout) est une décision, pas une facilité.
5. Les bornes se **touchent sans se chevaucher** : `< 1000` puis `>= 1000`, jamais `<= 1000` puis `>= 1000`.
6. Toute règle a une **source** : reliez une source de connaissance avec une flèche d'autorité. Dans six mois, on demandera « qui a décidé ça ? ».
7. Une table lisible tient en **3 à 5 entrées** et une vingtaine de lignes. Au-delà, découpez en décisions intermédiaires, comme un sous-processus en BPMN.

## Et dans Ossie Studio, concrètement

- **Le schéma (DRD)** : posez décisions, données et sources depuis la palette de l'éditeur, puis tirez les flèches depuis le nœud de départ. Double-clic pour nommer.
- **Rattacher à la carto** :
  - Sélectionnez une **donnée d'entrée** ou une **source de connaissance** ; la commande **Rattacher** apparaît au-dessus du schéma.
  - Choisissez l'objet de votre cartographie : l'élément prend son nom, et le lien est enregistré dans le fichier DMN lui-même.
  - Les décisions ne se rattachent pas : elles sont le savoir propre du modèle.
- **La table** :
  - Sélectionnez une décision et ouvrez sa logique (bouton **Edit** sur le nœud).
  - **Back to Diagram**, en haut à gauche, ramène au schéma.
  - Clic droit sur une ligne pour en insérer ou en supprimer.
- **Les onglets** : **Editor** pour le schéma et les tables, **Data types** pour le vocabulaire, **Included models** pour réutiliser un autre fichier DMN.

> ⚠️ Pour relire une décision proposée par l'IA à partir d'un atelier : prenez trois cas réels, dont un cas limite (pile sur une borne, catégorie inattendue), et passez-les dans la table à la main. Chaque cas doit tomber sur une ligne, et une seule en Unique. C'est aux bornes et dans les catégories oubliées que se cachent la plupart des erreurs.

Pour s'entraîner sans risque : la [page de démonstration d'urban-dmn](https://gaelgael5.github.io/urban-dmn/), qui contient cet exemple de remise.

## Mini-glossaire FR ↔ EN

| Ici | Dans l'éditeur et la littérature DMN |
|---|---|
| Schéma des exigences | DRD (Decision Requirements Diagram) |
| Décision / donnée d'entrée | Decision / Input Data |
| Source de connaissance | Knowledge Source |
| Modèle de connaissance métier | Business Knowledge Model (BKM) |
| Exigence d'information / de connaissance / d'autorité | Information / Knowledge / Authority requirement |
| Table de décision, règle | Decision table, rule |
| Politique de résultat | Hit policy |
| Langage des cellules | FEEL (Friendly Enough Expression Language) |
| Types de données, valeurs autorisées | Data types, constraints (allowed values) |
