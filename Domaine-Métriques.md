Le bloc **Métriques** de la page d'un domaine (menu **Modèles**, puis un domaine) décrit les indicateurs que l'on calcule sur les datasets du domaine. Cette page explique ce qu'est une métrique, comment la créer, et ce qu'elle devient quand les datasets changent.

> **L'idée en 30 secondes.** Une **métrique** est un indicateur métier : « Nombre de colis livrés », « Délai moyen de livraison », « Taux de retour ». Elle porte un **nom**, une **expression SQL** qui dit comment la calculer, et les **datasets** sur lesquels elle porte. Elle fait partie du modèle sémantique du domaine, comme les datasets et les relations : elle documente une fois pour toutes la bonne façon de calculer l'indicateur.

## Où se trouve le bloc

Sur la page d'un domaine, sous les datasets et les liens : **Métriques (N)**, où N est le nombre de métriques du domaine. Le bloc rappelle la règle principale : « Une métrique se calcule sur un ou plusieurs datasets d'un même document (consultables, ou virtuels). »

Le bouton **+ Nouvelle métrique** n'apparaît que si le domaine contient au moins un dataset et que vous avez le droit de modifier la Curation. Le bouton **Aide** ouvre cette page.

## Créer une métrique

**+ Nouvelle métrique** ouvre un formulaire dans le bloc :

| Champ | Obligatoire | Usage |
|---|---|---|
| **Nom** | oui | Le nom de l'indicateur, unique dans le domaine. Exemple : `nb_colis_livres`. |
| **Datasets** | oui, au moins un | Les datasets sur lesquels porte le calcul. Le premier dataset du domaine est coché par défaut. |
| **Expression SQL** | oui | Le calcul, écrit en SQL. Exemple : `COUNT(DISTINCT colis_id)`. |
| **Type** | non | Le type du résultat : String, Integer, Decimal, Float, Boolean, Date, Time, DateTime, DateTimeTz ou Opaque. « — Aucun — » si vous ne le précisez pas. |
| **Description** | non | Ce que mesure l'indicateur, en mots simples. C'est elle que liront ceux qui utilisent le modèle. |

**Enregistrer** écrit la métrique dans votre brouillon. **Annuler** ferme le formulaire sans rien écrire.

### Exemples d'expressions

| Indicateur | Datasets | Expression SQL | Type |
|---|---|---|---|
| Nombre de commandes | Order | `COUNT(*)` | Integer |
| Chiffre d'affaires | Order | `SUM(montant)` | Decimal |
| Panier moyen | Order | `SUM(montant) / COUNT(DISTINCT order_id)` | Decimal |
| Clients actifs | Order, Customer | `COUNT(DISTINCT Customer.customer_id)` | Integer |

L'expression est enregistrée telle que vous l'écrivez : l'application vérifie qu'elle n'est pas vide, mais ne l'exécute pas et ne contrôle pas sa syntaxe.

## La règle des datasets : consultables ou virtuels, pas les deux

Un domaine range ses datasets dans deux documents Ossie :
- les datasets **consultables**, adossés à une vraie table, une vue ou une requête (cercle plein dans le graphe) ;
- les datasets **virtuels**, tirés de classes de code ou de contrats, sans table à interroger (cercle en pointillés).

Une métrique va dans le document de ses datasets. Elle porte donc soit sur des datasets tous consultables, soit sur des datasets tous virtuels. Si vous cochez les deux natures, l'enregistrement est refusé : « Une métrique ne peut pas mélanger datasets consultables et virtuels ».

Sur un domaine dont tous les datasets viennent du code (par exemple des classes C#), les métriques sont virtuelles : elles décrivent le calcul, sans base sur laquelle l'exécuter.

## Les métriques affichées

Chaque métrique s'affiche sur une ligne : son **nom**, son **type** s'il est donné, « sur *datasets* », son **expression** et sa **description**. Deux boutons :
- **Éditer** rouvre le formulaire avec les valeurs de la métrique ;
- **Retirer** supprime la métrique de votre brouillon, sans confirmation ; elle reste récupérable dans l'historique Git.

## Quand les datasets changent

- **Un dataset est renommé** : la métrique suit le nouveau nom dans sa liste de datasets. Son **expression SQL n'est pas réécrite** : si elle cite l'ancien nom (par exemple `Pudo.distance`), corrigez-la à la main. La fenêtre de renommage liste les métriques touchées avant de confirmer.
- **Un dataset est retiré du domaine** : les métriques qui portent sur lui sont retirées avec lui. La confirmation le dit : « Retirer *nom* retire aussi ses N relation(s), référence(s) et métrique(s). Confirmer ? »
- **Un dataset dérivé suit son asset** (champ retiré, type changé) : la métrique ne change pas. Vérifiez son expression si un champ qu'elle utilise a disparu.

## Messages d'erreur

| Message | Ce qu'il faut faire |
|---|---|
| « Donnez un nom à la métrique. » | Remplir le nom. |
| « Une métrique porte déjà ce nom. » | Choisir un autre nom : il est unique dans le domaine. |
| « L'expression SQL de la métrique est obligatoire. » | Écrire le calcul. |
| « Choisissez au moins un dataset pour la métrique. » | Cocher au moins un dataset. |
| « Une métrique ne peut pas mélanger datasets consultables et virtuels. » | Ne cocher que des datasets de même nature. |
| « La métrique porte sur un dataset absent du domaine. » | Le dataset a été retiré entre-temps : rouvrez le formulaire et décochez-le. |

## Où la métrique est rangée

Dans le fichier du domaine, `domaines/<domaine>.domain.yaml`, dans votre brouillon. Le nom, l'expression et la description gardent la forme standard d'Ossie ; les datasets et le type sont des extensions de l'application, rangées à côté. Comme le reste du domaine, la métrique se publie depuis la page **Publier** (voir [[Brouillon et publication|Brouillon-et-publication]]).

## Droits

Voir les métriques demande le droit de lire la Curation ; les créer, les modifier ou les retirer, le droit de la modifier.

Voir aussi : [[Domaines (Modèles)|Domaines]].
