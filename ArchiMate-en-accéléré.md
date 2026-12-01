Tout ce qu'il faut pour lire et corriger une cartographie dans Ossie Studio — rien de plus. Le vocabulaire suit la palette « atelier » d'urban-archimate.

> **L'idée en 30 secondes.** Une vue ArchiMate raconte **qui fait quoi, avec quoi** : le métier en haut, les applications au milieu, la technique en dessous. Chaque boîte est un objet réel de votre cartographie, chaque flèche une phrase courte : *« la Boutique en ligne **sert** la Prise de commande »*, *« le dataset Commandes **réalise** l'objet métier Commande »*. Si vous savez lire ces deux phrases dans le sens de la pointe, vous savez lire de l'ArchiMate.

## Les 3 couches et les 2 lectures

| Couche | Couleur | On y trouve |
|---|---|---|
| **Métier** | 🟨 jaune | Les gens et ce qu'ils font : acteurs, processus, objets métier. |
| **Application** | 🟦 bleu | Les logiciels : composants, services applicatifs, données. |
| **Technologie** | 🟩 vert | Ce qui fait tourner le tout : serveurs, équipements, artefacts. |

Deux réflexes de lecture :
- La **couleur** dit la couche, le **pictogramme** en haut à droite dit le type.
- Les coins parlent aussi :
  - coins **arrondis** = un comportement (processus, service — ça se déroule) ;
  - coins **droits** = une structure (acteur, composant, serveur — ça existe).

## Votre palette, élément par élément

### Couche métier — le jaune

| Pictogramme | Élément | Usage |
|---|---|---|
| <img src="images/archimate/acteur.svg" width="56" height="44" alt="Acteur"> | **Acteur** (bonhomme) | Une personne, une équipe, une organisation : *« Client »*, *« Service des ventes »*. Nommez-le par son nom stable, pas par un prénom. |
| <img src="images/archimate/processus-metier.svg" width="56" height="44" alt="Processus métier"> | **Processus métier** (chevron, coins arrondis) | Un enchaînement d'activités, nommé **verbe + complément** : *« Prendre la commande »*. Le détail de ses étapes vit dans un diagramme BPMN, pas ici. |
| <img src="images/archimate/service-metier.svg" width="56" height="44" alt="Service métier"> | **Service métier** (pilule, coins arrondis) | Ce que le métier **offre** à l'extérieur : *« Vente en ligne »*. Un service se consomme, un processus s'exécute. |
| <img src="images/archimate/objet-metier.svg" width="56" height="44" alt="Objet métier"> | **Objet métier** (rectangle à bandeau) | Une information dont le métier parle : *« Commande »*, *« Facture »*. C'est le concept, pas son stockage. |
| <img src="images/archimate/evenement-metier.svg" width="56" height="44" alt="Événement métier"> | **Événement métier** (fanion) | Un fait qui déclenche ou conclut : *« Commande reçue »*. Nommez-le comme un fait accompli. |

### Couche application — le bleu

| Pictogramme | Élément | Usage |
|---|---|---|
| <img src="images/archimate/composant-application.svg" width="56" height="44" alt="Composant d'application"> | **Composant d'application** (tenons) | Un logiciel ou un module : *« Boutique en ligne »*, *« Service de paiement »*. C'est l'unité qu'on déploie, qu'on achète, qu'on remplace. |
| <img src="images/archimate/service-applicatif.svg" width="56" height="44" alt="Service applicatif"> | **Service applicatif** (pilule) | Ce que le composant **rend** comme service : *« Consultation du catalogue »*, *« Encaissement »*. C'est lui qu'on relie au métier. |
| <img src="images/archimate/objet-de-donnees.svg" width="56" height="44" alt="Objet de données"> | **Objet de données** (table) | La donnée telle que l'application la stocke : *« Commandes »*, un dataset. Il **réalise** un objet métier — c'est cette flèche qui relie vos datasets à vos concepts. |

### Couche technologie — le vert

| Pictogramme | Élément | Usage |
|---|---|---|
| <img src="images/archimate/noeud.svg" width="56" height="44" alt="Nœud"> | **Nœud** (boîte 3D) | Ce qui exécute ou héberge : *« Serveur web »*, un cluster, un poste. On lui **affecte** les composants qu'il fait tourner. |

### Et les neutres

| Pictogramme | Élément | Usage |
|---|---|---|
| <img src="images/archimate/jonction.svg" width="56" height="44" alt="Jonction"> | **Jonction** (point) | Assemble ou sépare plusieurs branches **d'une même relation** : deux processus déclenchent la suite (*Et*), ou l'un *ou* l'autre (*Ou*). Ce n'est pas une passerelle BPMN : pas de question dessus. |
| <img src="images/archimate/note.svg" width="56" height="44" alt="Note"> | **Note** | Un commentaire libre. En atelier, notez-y les doutes : *« périmètre à confirmer »*. |
| <img src="images/archimate/cadre.svg" width="56" height="44" alt="Cadre"> | **Cadre** (groupe) | Un rectangle pour ranger visuellement : un domaine, une zone. On peut y glisser des éléments ; il ne change rien au modèle. |

## Les flèches — le cœur d'ArchiMate

Chaque flèche se lit **dans le sens de la pointe**, comme une phrase. Les quatre premières suffisent à 90 % des vues.

| Pictogramme | Relation | Sens |
|---|---|---|
| <img src="images/archimate/sert.svg" width="56" height="44" alt="Sert"> | **Sert** (pleine, pointe ouverte) | « Rend service à » : *la Boutique en ligne **sert** la Prise de commande*. Du fournisseur vers le bénéficiaire. |
| <img src="images/archimate/realise.svg" width="56" height="44" alt="Réalise"> | **Réalise** (pointillée, pointe creuse) | « Donne corps à » : *le dataset Commandes **réalise** l'objet métier Commande*. Toujours du concret vers l'abstrait. |
| <img src="images/archimate/affecte-a.svg" width="56" height="44" alt="Affecté à"> | **Affecté à** (boule au départ, pointe pleine) | « Est chargé de », « exécute » : *le Serveur web est **affecté à** la Boutique en ligne*, *l'acteur au processus*. |
| <img src="images/archimate/accede.svg" width="56" height="44" alt="Accède"> | **Accède** (petits pointillés) | Lit ou écrit une donnée : *la Prise de commande **accède** à la Commande*. Le sens lecture/écriture se règle dans les propriétés. |
| <img src="images/archimate/declenche.svg" width="56" height="44" alt="Déclenche"> | **Déclenche** (pleine, pointe pleine) | « Puis » : l'ordre entre deux processus ou événements. La seule flèche qui parle de temps. |
| <img src="images/archimate/flux.svg" width="56" height="44" alt="Flux"> | **Flux** (pointillée, pointe pleine) | « Envoie à » : un échange d'information, sans dire qui commande qui. |
| <img src="images/archimate/compose-de.svg" width="56" height="44" alt="Composé de"> | **Composé de** (losange plein côté tout) | « Fait partie de, et n'existe pas sans » : le module dans son application. |
| <img src="images/archimate/regroupe.svg" width="56" height="44" alt="Regroupe"> | **Regroupe** (losange creux) | Un rassemblement plus lâche : le programme regroupe des projets qui vivraient sans lui. |
| <img src="images/archimate/est-une-sorte-de.svg" width="56" height="44" alt="Est une sorte de"> | **Est une sorte de** (pleine, grand triangle creux) | La spécialisation : *« Vente en ligne » est une sorte de « Vente »*. |
| <img src="images/archimate/association.svg" width="56" height="44" alt="Association"> | **Association** (trait simple) | Un lien dont on ne sait rien dire de plus. Le choix de repli honnête, à préciser plus tard. |

## L'exemple fil rouge : la boutique en ligne

![Exemple ArchiMate : la boutique en ligne sur trois couches](images/archimate/exemple-boutique.svg)

Lisez flèche par flèche, dans le sens de la pointe :

- Le **Serveur web** est **affecté à** la Boutique en ligne : il l'héberge.
- La **Boutique en ligne** **sert** le processus « Prise de commande ».
- « Prise de commande » **sert** le **Client** et **écrit** l'objet métier **Commande**.
- Le dataset **Commandes** **réalise** cet objet métier — voilà le pont entre vos données et vos concepts.
- « Prise de commande » **déclenche** « Préparation » (*puis*).

Trois couleurs = trois couches ; on traverse les couches avec *sert*, *réalise* et *affecté à*.

## Les 7 règles d'or

1. Lisez toujours **couleur puis pictogramme puis nom** : la couche, le type, l'objet. Le nom seul ment facilement.
2. Une flèche se lit **dans le sens de la pointe** : « sert » va du fournisseur au bénéficiaire, « réalise » du concret vers l'abstrait. Une pointe à l'envers, et la vue dit le contraire du vrai.
3. **Déclenche** est la seule flèche qui parle d'ordre. Les pointillés (réalise, accède, flux) n'ont jamais le sens de « ensuite ».
4. Objet **métier** ≠ objet de **données** : « Commande » (le concept, jaune) et « Commandes » (le dataset, bleu), reliés par **réalise**. Ne posez jamais le dataset dans la couche métier.
5. **Composé de** pour « n'existe pas sans », **regroupe** pour un rassemblement lâche. Dans le doute, une simple **association** — honnête et corrigeable.
6. Une vue = **une question** (un point de vue) : « qui utilise quoi ? », « qu'est-ce qui tourne où ? ». On ne met pas toute la cartographie sur un dessin : 5 à 9 éléments par vue, le reste dans d'autres vues du même modèle.
7. Le détail d'un processus (étapes, décisions) se raconte en **BPMN** ; ArchiMate dit seulement qu'il existe, qui s'en charge et sur quoi il s'appuie. Les deux diagrammes se rattachent aux mêmes objets de la carto.

## Et dans Ossie Studio, concrètement

- **La boîte à outils de gauche** pose les objets réels de votre cartographie, rangés par groupes repliables.
  - Cliquez l'outil puis le canevas, ou **glissez-le directement**.
  - La forme, la couleur et le pictogramme suivent le type de l'objet.
  - Le panneau se replie d'un clic pour dessiner en grand.
- **Relier deux éléments** : survolez un élément et étirez depuis son contour vers la cible.
  - Ossie propose **les relations permises** entre ces deux types ; une liaison interdite par les règles ArchiMate est refusée d'office.
  - La pointe et le trait se dessinent tout seuls : à vous de vérifier le **sens**.
- **Le panneau de droite** montre les propriétés de l'objet sélectionné, pilotées par le schéma de son type. C'est aussi là que se règlent les détails d'une relation (par exemple le sens d'un accès).
- **Les étiquettes des relations** affichent le nom et, si le type le configure, des valeurs de l'objet, avec couleur, fond, marges et largeur. Elles s'empilent autour du trait sans se chevaucher.
  - Déplacez-les à la souris : elles gardent leur place à l'enregistrement.
  - Élargissez-en une par sa poignée quand son texte est coupé sur trop de lignes : sa largeur est gardée elle aussi.
- **Sélectionner plusieurs éléments** :
  - **Ctrl + clic** (**Cmd + clic** sur Mac) ou **Maj + clic** ajoute un élément à la sélection, ou l'en retire ;
  - **Maj + glisser** sur le fond trace un lasso, et la touche **L** l'active aussi ;
  - la sélection se déplace d'un bloc.
- **Les vues** sont des onglets au-dessus du canevas : ajoutez, renommez, supprimez. Retirer un élément d'une vue ne le supprime pas de la cartographie : il reste posable ailleurs.

> ⚠️ Pour relire une vue proposée par l'IA à partir d'un atelier : suivez chaque flèche dans le sens de sa pointe et demandez-vous « cette phrase est-elle vraie ? ». Une « Commande » posée en bleu ou un « sert » à l'envers — c'est là que se cachent 80 % des erreurs de dépouillement.

Pour s'entraîner sans risque : la [page de démonstration d'urban-archimate](https://gaelgael5.github.io/urban-archimate/).

## Mini-glossaire FR ↔ EN

| Ici | Dans la littérature ArchiMate |
|---|---|
| Couche métier / application / technologie | Business / application / technology layer |
| Acteur, rôle | Business actor, business role |
| Processus / service / objet métier | Business process / service / object |
| Composant / service applicatif / objet de données | Application component / service / data object |
| Nœud, artefact | Node, artifact |
| Sert / réalise / affecté à / accède | Serving / realization / assignment / access |
| Déclenche / flux | Triggering / flow |
| Composé de / regroupe / est une sorte de | Composition / aggregation / specialization |
| Jonction (Et / Ou) | Junction (and / or) |
| Vue, point de vue | View, viewpoint |
