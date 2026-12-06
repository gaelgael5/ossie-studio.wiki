L'écran **Domaines** (menu **Modèles**) regroupe des assets retenus en modèles sémantiques. Chaque domaine est un modèle Ossie : des **datasets**, les **liens** entre eux et des **métriques**. Cette page décrit la liste des domaines et la page d'un domaine.

> **L'idée en 30 secondes.** Un **domaine** rassemble des assets qui vont ensemble (les commandes, les clients…). Chaque asset retenu y devient un **dataset dérivé** : il suit son asset, et le travail humain se fait sur l'asset, dans la [[Curation|Curation]]. Vous pouvez aussi construire un **dataset manuel**. Les **relations** et **références** relient les datasets ; les **métriques** se calculent dessus. Un domaine est rangé dans les fichiers `domaines/<nom>.*` de votre brouillon, puis se publie depuis la page Publier (voir [[Brouillon et publication|Brouillon-et-publication]]).

## La liste des domaines

| Colonne | Ce qu'elle dit |
|---|---|
| **Nom** | Le libellé du domaine (lien), son slug en dessous, et « N avertissement(s) » en rouge s'il y a lieu. |
| **Description** | La description du domaine. |
| **Consultables** | Le nombre de datasets consultables (une table, une vue ou une requête à interroger). |
| **Virtuels** | Le nombre de datasets virtuels (tirés de classes de code ou de contrats, sans table à interroger). |
| **Actions** | **Éditer** : visible si vous avez le droit de modifier. |

Un clic sur une ligne ouvre le domaine.

« Aucun domaine. Regroupez des assets depuis la Curation, ou créez un domaine. » : suivez le lien **Aller à la Curation**.

## Créer un domaine

Deux chemins.

**Depuis la liste.**

1. **+ Nouveau domaine** (en haut à droite).
2. Saisissez le **Libellé** : le **Slug** s'en déduit, et reste corrigeable. Ajoutez une **Description** si vous le souhaitez.
3. **Créer** : la page du domaine s'ouvre.

**Depuis la Curation ou l'explorateur raw**, en regroupant des assets : la fenêtre **Regrouper dans un domaine** crée le domaine s'il est nouveau (voir plus bas).

## Éditer un domaine

**Éditer** (sur la ligne, ou en haut de la page du domaine) ouvre **Éditer le domaine …** : vous modifiez le **Libellé** et la **Description**. Le slug est affiché mais figé : « il nomme les fichiers et ne se modifie pas. » **Enregistrer** écrit dans votre brouillon.

## Regrouper des assets dans un domaine

La fenêtre **Regrouper dans un domaine** s'ouvre de trois façons :

- dans la Curation, après avoir coché des assets : **Ajouter à un domaine…** ;
- dans la Curation, sur un asset : **Ajouter avec ses références à un domaine…** (l'asset et les assets retenus qu'il référence, récursivement) ;
- dans l'explorateur raw, après **Ajouter avec ses enfants** : **Regrouper dans un domaine**.

Elle se déroule en deux temps.

1. **Choisir le domaine.** Dans **Domaine**, prenez un domaine existant, ou **— nouveau domaine —** : saisissez alors son libellé, son slug et sa description. « Un domaine avec ce slug existe déjà. » signale un doublon.
2. **Voir ce qui sera ajouté.** L'écran montre le plan, sans rien écrire :
   - les datasets ajoutés, **Consultables** ou **Virtuels**, avec leur nombre de champs ;
   - « Déjà dans le domaine : … » pour ceux qui y sont déjà ;
   - **Liens déduits (décochez ceux à ne pas écrire)** : les relations et références trouvées entre les datasets ;
   - « Références vers des objets non retenus, ignorées : … ».
3. **Regrouper** écrit le tout dans votre brouillon ; **Retour** revient au choix du domaine. Une fois fait, **Ouvrir le domaine** y mène.

Un domaine neuf n'est créé qu'à cette confirmation.

## La page d'un domaine

L'en-tête montre le libellé, le slug et la description. En haut à droite :

| Bouton | Effet |
|---|---|
| **Ajouter des assets** | Ouvre la Curation, d'où l'on regroupe. |
| **+ Dataset manuel** | Ouvre la fenêtre de création d'un dataset manuel. |
| **Éditer** | Modifie le libellé et la description. |
| **Supprimer le domaine** | Demande confirmation (voir plus bas). |

« Ce domaine n'a pas encore de dataset. » : suivez le lien **Aller à la Curation**.

À gauche, les datasets, les liens et les métriques ; à droite, le **Graphe du domaine**.

## Les datasets

Ils sont rangés en deux blocs : **Datasets consultables (N)** et **Datasets virtuels (N)**. Les virtuels sont « tirés de classes de code ou de contrats : pas de table à interroger ».

Chaque dataset montre :

| Élément | Ce qu'il dit |
|---|---|
| ▸ *nom* | Un clic déplie ses champs. |
| **dérivé** ou **manuel** | D'où vient le dataset. |
| **N champ(s)** | Son nombre de champs. |
| **Objet raw disparu** | L'objet raw de l'asset a disparu de la source. Le dataset est gardé tel quel. |
| **Asset absent** | L'asset n'est plus retenu dans la Curation. Le dataset est gardé tel quel. |
| **N champ(s) disponible(s)** | L'asset a des propriétés que le dataset ne reprend pas. |
| **Voir l'asset** | Ouvre l'asset dans la Curation (dataset dérivé). |
| **Éditer** | Modifie un dataset manuel. Un dataset dérivé ne s'édite pas ici. |
| **Retirer** | Retire le dataset du domaine. |

Si des datasets ont perdu leur objet raw ou leur asset, un bandeau le rappelle en haut de page, avec « Rien n'est supprimé. »

Retirer un dataset qui a des liens ou des métriques demande confirmation : « Retirer *nom* retire aussi ses N relation(s), référence(s) et métrique(s). Confirmer ? »

### Les champs d'un dataset

Déplié, un dataset montre ses champs : **Champ**, **Type**, **Référentiel**.

- **Dataset dérivé** : le lien de référentiel est hérité de l'asset (« hérité de l'asset ») et se lit seulement. Pour le changer, liez la propriété dans la Curation.
- **Dataset manuel** : **+ Lier**, **Modifier** et **Délier** fonctionnent comme dans la [[Curation|Curation]].

### Ajouter les champs disponibles

Un dataset dérivé suit son asset. Quand l'asset gagne des propriétés, le dataset ne les prend pas tout seul : la section **Champs disponibles dans l'asset** les propose. « Rien n'est ajouté sans votre accord. » Cochez les champs voulus, puis **Ajouter au dataset**.

> 💡 Quand vous modifiez un asset (revue appliquée, champ retiré…), les datasets dérivés suivent dans le même enregistrement. Un avis le dit : « Domaines : N changement(s) suit(vent) l'asset ».

## Créer ou modifier un dataset manuel

**+ Dataset manuel** ouvre **Nouveau dataset manuel** ; **Éditer** sur un dataset manuel ouvre **Modifier le dataset …**.

1. **Nom** et **Description**.
2. **Consultable (une table, une vue ou une requête SQL à interroger)** :
   - cochée, renseignez la **Source** : « Nom qualifié de la table ou de la vue (base.schema.table), ou requête SQL » ;
   - décochée, le dataset est virtuel, avec la source `manuel:<domaine>/<nom>`.
3. **Champs** : une ligne par champ, avec **Champ**, **Expression (colonne ou SQL)** (dataset consultable), **Type** (« — sans type — » possible), **Description** et **Clé primaire**. Les flèches montent ou descendent un champ ; **+ Champ** en ajoute un.
4. **Clés d'unicité** : **+ Clé d'unicité**, puis cochez les champs qui la composent.
5. **Créer le dataset** (ou **Enregistrer**).

Si la modification touche des liens du domaine, l'écran les liste avant d'écrire (**Cette modification touche des liens du domaine**) : un lien « suit le renommage », ou est « retiré (le champ qu'elle utilise disparaît) ». **Enregistrer quand même** confirme ; **Annuler** revient à la saisie.

## Les liens

Le bloc **Liens (N)** liste les liens entre datasets :

- une **relation** : `dataset.champ → dataset (relation, cardinalité)`, c'est une clé étrangère ;
- une **référence** : `dataset.champ → dataset (référence, cardinalité)`, c'est une référence d'objet.

« Aucun lien entre ces datasets. » : le bloc est vide.

**Créer une relation.** **+ Nouvelle relation** ouvre un formulaire :

| Champ | Usage |
|---|---|
| **Nom de la relation** | Son nom. |
| **Dataset côté plusieurs (porte la clé étrangère)** | Le dataset qui pointe. |
| **Dataset côté un** | Le dataset pointé. |
| Paires de champs | Pour chaque paire, le champ côté plusieurs et le champ côté un. **+ Ajouter une paire de champs (clé composée)** en ajoute une. |

**Enregistrer** écrit la relation. Une relation se crée et se modifie même entre datasets dérivés.

Sur chaque relation, **Éditer** et **Retirer**. Une référence, elle, se retire seulement.

## Les métriques

Le bloc **Métriques (N)** : « Une métrique se calcule sur un ou plusieurs datasets d'un même document (consultables, ou virtuels). »

**+ Nouvelle métrique** ouvre un formulaire :

| Champ | Usage |
|---|---|
| **Nom** | Le nom de la métrique. |
| **Datasets** | Les datasets sur lesquels elle porte. |
| **Expression SQL** | Le calcul. |
| **Type** | Facultatif (« — Aucun — »). |
| **Description** | Ce que mesure la métrique. |

**Enregistrer** l'écrit. Chaque métrique affiche « sur *datasets* », avec **Éditer** et **Retirer**.

Tout le détail (exemples d'expressions, règle consultable / virtuel, effet d'un renommage) : [[Métriques d'un domaine|Domaine-Métriques]]. Le bouton **Aide** du bloc y mène.

## Le graphe du domaine

Les datasets en cercle, reliés par leurs liens. « Trait plein coloré : relation Ossie (clé étrangère). Trait gris : référence d'objet. Cercle en pointillés : dataset virtuel. »

## Supprimer un domaine

**Supprimer le domaine** demande confirmation : « Ses fichiers sont retirés de votre brouillon (récupérables dans l'historique Git) ; les assets restent retenus. »

## Droits

| Droit | Ce qu'il permet |
|---|---|
| Curation · Consulter | Voir la liste et les domaines. |
| Curation · Modifier | Créer, éditer et supprimer un domaine ; regrouper des assets ; gérer les datasets, les liens et les métriques. |

Sans le droit de modifier, les boutons d'action n'apparaissent pas.
