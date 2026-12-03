Le menu **Gouvernance** réunit le vocabulaire et les règles qui qualifient vos données : les tags, les niveaux de certification, les schémas de classification, et les règles qui les posent automatiquement. Cette page décrit chacun de ses onglets.

> **L'idée en 30 secondes.** Un **tag** est une étiquette hiérarchique (`gouvernance/donnees-personnelles`). Une **certification** est un niveau de qualité adossé à un tag. Une **classification** est un niveau de sensibilité, rangé dans un **schéma** (RGPD, TLP…). Les **règles** posent des tags sur les objets raw et classent leurs champs d'après ce que le code dit d'eux. Les règles et les profils de relations vivent dans le dépôt de l'espace : chaque changement passe par votre brouillon et se publie comme le reste.

## Ouvrir la gouvernance

**Gouvernance**, dans le menu du haut, ouvre l'onglet **Tags**. Les onglets suivent, dans cet ordre :

| Onglet | Ce qu'il gère |
|---|---|
| **Tags** | Le vocabulaire des tags gouvernés. |
| **Règles de tags** | Les règles qui posent des tags sur les objets raw. |
| **Certifications** | Les niveaux de qualité (Or, Argent, Bronze…). |
| **Classifications** | Les schémas de niveaux de sensibilité. |
| **Règles de classification** | Les règles qui classent les champs des objets raw. |
| **Profils de relations** | Les conventions de nommage qui relient les tables d'une source SQL. |
| **Valeurs invalides** | Les classifications devenues orphelines. |

Chaque onglet a le même cadre : un fil d'Ariane (« Gouvernance › … »), une phrase qui résume l'onglet, et les boutons d'action en haut à droite.

## Tags

Un vocabulaire de tags gouvernés, hiérarchique par « / ».

### Ce que montre l'écran

À gauche, l'**arbre des tags** ; à droite, le **détail** du tag choisi.

| Élément | Ce qu'il dit |
|---|---|
| **Filtrer les tags…** | Filtre l'arbre par préfixe : filtrer sur « gouvernance » ramène aussi « gouvernance/donnees-personnelles ». |
| Un nom dans l'arbre | Un tag géré. Un clic l'ouvre à droite. Un nom grisé est un niveau parent qui n'existe pas en tant que tag : c'est permis. |
| Nombre à côté d'un tag | Le nombre d'assets qui portent ce tag. |
| Pastille **posé par règle** | Le tag est posé par une règle active, mais n'est pas encore enregistré dans le vocabulaire. |
| **Tags non gérés** N | Le nombre de tags posés sur des assets sans être définis dans le vocabulaire. |

### Le détail d'un tag

- L'identifiant, la pastille **tag géré** ou **posé par règle**, et l'équipe propriétaire (« propriétaire : … (affichage) »). L'équipe est purement informative.
- « Posé par les règles : … » : les règles actives qui posent ce tag.
- La description, les **Liens** et les **Propriétés**.
- **Usages** : les assets qui portent ce tag, leur source et leurs autres tags. Un clic sur un asset l'ouvre dans la curation.
- **Tags non gérés** : chaque tag posé sans définition, avec son nombre d'assets. **Créer le tag géré** l'ajoute au vocabulaire, sans modifier les assets.

### Créer ou modifier un tag

1. **+ Nouveau tag** (en haut à droite), ou **Modifier** dans le détail.
2. Remplissez le formulaire :

| Champ | Usage |
|---|---|
| **Identifiant** | Le chemin du tag, par exemple `gouvernance/donnees-personnelles`. Il ne se modifie plus ensuite. |
| **Équipe propriétaire (informatif)** | Un nom d'équipe, affiché seulement. |
| **Description** | Une phrase. |
| **Liens** | Une ligne par lien, sous la forme « nom: url ». |
| **Propriétés** | Une ligne par propriété, sous la forme « clé: valeur ». |

3. **Créer le tag** ou **Enregistrer**. **Annuler** abandonne.

Modifier un tag **posé par règle** l'enregistre dans le vocabulaire.

### Supprimer un tag

**Supprimer**, dans le détail, puis confirmez. Seul le vocabulaire est touché, pas les assets. Un tag posé sur des assets ne peut pas être supprimé : retirez-le d'abord des assets. Un tag seulement posé par règle n'a pas de bouton **Supprimer** : il disparaît quand plus aucune règle active ne le pose.

### Importer et exporter

- **Exporter YAML** télécharge tout le vocabulaire dans un fichier `tags.yaml`.
- **Importer YAML** ouvre une zone où coller un vocabulaire YAML. **Importer** l'ajoute ; Ossie annonce « N tag(s) importé(s). ».

## Règles de tags

Une règle de tags pose des tags de gouvernance sur les objets raw d'après ce que le code dit d'eux : classe de base, attribut, nom, fichier, champ.

> 💡 Les règles sont des fichiers du dépôt de l'espace. Chaque changement s'écrit dans votre brouillon et se publie comme le reste.

### La liste

À gauche, les règles de l'espace, avec **Filtrer les règles** (par nom, identifiant ou tag). Chaque règle porte :

| Élément | Ce qu'il dit |
|---|---|
| **active** / **désactivée** | La règle pose ses tags, ou pas. |
| **invalide** | Le fichier de la règle est illisible ou incomplet ; le détail dit pourquoi. |
| **Ossie** | Une règle fournie par Ossie : non modifiable, mais désactivable pour cet espace. |
| **N objet(s) tagué(s)** | Le nombre d'objets que la règle tague actuellement. |

Un clic sur une règle ouvre son détail à droite.

### Le détail d'une règle

- **Types de source ciblés**, **Fichiers ciblés**, **Conditions** (en clair : « hérite de ControllerBase ou Controller »), **Tags posés**, **Transmis par héritage**.
- **Objets tagués actuellement** : le nombre d'objets, dont ceux tagués par héritage, et quelques exemples. Un clic sur un exemple l'ouvre dans l'explorateur de la source.
- Les boutons **Modifier la règle**, **Désactiver** ou **Activer**, et **Supprimer**. Une règle fournie par Ossie n'a que **Désactiver** / **Activer** ; son état est enregistré dans votre brouillon.

Supprimer une règle demande une confirmation : « Les tags qu'elle pose disparaîtront des objets. »

« Décompte indisponible (lecture des sources requise). » : le décompte demande le droit de consulter les sources.

### Créer ou modifier une règle

**+ Nouvelle règle** ouvre le formulaire.

| Champ | Usage |
|---|---|
| **Nom** | Le nom lisible. Il propose l'identifiant. |
| **Identifiant (nom du fichier)** | Le nom du fichier de la règle. Il ne se modifie plus ensuite. |
| **Description** | Facultative. |
| **Fichiers ciblés** | Des motifs séparés par des virgules. Sans « / », le motif porte sur le nom du fichier (`*.cs`) ; avec, sur le chemin dans le dépôt (`src/Api/*`). Facultatif si un type de source est coché. |
| **Types de source ciblés** | Facultatif. Une table Snowflake n'a pas d'extension de fichier : cochez « snowflake » et laissez **Fichiers ciblés** vide. Fichiers et types cochés se combinent : les deux doivent correspondre. |
| **Conditions** | Une ou plusieurs conditions (voir ci-dessous). **+ Condition** en ajoute une ; la croix la retire. **Il faut** : **l'une des conditions** ou **toutes les conditions**. |
| **Tags posés** | Les tags, séparés par des virgules. Le vocabulaire est proposé à la saisie. Un tag absent du vocabulaire y est ajouté automatiquement à l'enregistrement. |
| Case d'héritage | « Transmettre les tags aux classes qui en dérivent (ou implémentent l'interface), à toute profondeur ». |
| **Règle active** | Décochée, la règle est enregistrée mais ne pose rien. |

Les types de condition :

| Type de condition | Exemple de valeurs |
|---|---|
| **Nature de l'objet** | `model, enum` |
| **Hérite de / implémente** | `ControllerBase, DbContext` |
| **Porte l'attribut** | `ApiController, Table` |
| **Nom de la classe** | `*Dto, *Request` |
| **Fichier ou chemin** | `src/Domain/*` |
| **Contient le champ** | `Email, Iban, Phone*` |

Les valeurs sont des motifs en glob (`FACT_*`), ou une expression régulière entre barres obliques qui couvre tout le nom (`/FACT_[A-Z]+/`).

L'**Aperçu**, sous le formulaire, se met à jour pendant la saisie : il montre ce que la règle taguerait, sans rien écrire. Il demande des fichiers (ou un type de source), une condition et un tag.

**Enregistrer dans le brouillon** écrit la règle. Ossie confirme « Règle enregistrée dans le brouillon. », et cite les tags ajoutés au vocabulaire s'il y en a.

## Certifications

Des niveaux de qualité (Or, Argent, Bronze…), chacun adossé à un tag.

### Ce que montre l'écran

- À gauche, les niveaux, du plus haut au plus bas : nom, « rang N », tag, et le nombre d'assets certifiés.
- À droite, le détail du niveau choisi : **Rang** (« le plus haut » pour le rang 1), **Tag**, **Restreint**, **Description (badge)** et **Critères**.
- **Aperçu du badge** : les badges tels qu'ils apparaissent sur un asset. Le badge est cliquable vers cette page. Le tag `certification/…` ne s'affiche pas parmi les tags ordinaires.

### Démarrer

Sans aucun niveau, l'encadré **Installation sans certification** propose **Créer les niveaux par défaut (Or, Argent, Bronze)**. Vous pourrez les modifier ensuite.

### Créer ou modifier un niveau

**+ Nouvelle certification**, ou **Modifier** dans le détail.

| Champ | Usage |
|---|---|
| **Nom** et **Slug** | Le slug n'est plus modifiable ensuite. |
| **Rang (1 = le plus élevé)** | L'ordre des niveaux. |
| **Tag** | Le tag qui porte la certification, par exemple `certification/or`. |
| **Icône** | Un emoji ou un court texte, affiché sur le badge. |
| **Description (badge)** | Le texte du badge. |
| **Critères (Markdown)** | Ce qu'un asset doit remplir pour mériter ce niveau. |
| **Restreint** | L'assignation de ce niveau est réservée au droit **Gouvernance — Certifier**. |

**Créer le niveau** ou **Enregistrer**. **Supprimer** retire le niveau, après confirmation.

## Classifications

Des schémas de niveaux de sensibilité, posés ensuite sur les assets et leurs champs.

### La liste des schémas

À gauche, les schémas. Les pastilles **principal** et **multi-valeurs** signalent leur rôle. Les flèches **Monter** et **Descendre** changent l'ordre d'affichage des badges entre schémas.

### Ajouter un schéma

**+ Ajouter un schéma** ouvre un menu :

- **Schéma vide** : un formulaire de création.
- **Preset · …** : un schéma prêt à l'emploi, par exemple Classification (Public, Interne, Confidentiel, Restreint), RGPD, RGPD — catégories particulières, ou TLP 2.0.

**Importer YAML** permet aussi de coller un schéma YAML, puis **Importer un schéma (YAML)**.

Le formulaire de création :

| Champ | Usage |
|---|---|
| **Nom du schéma** et **Id** | L'id n'est plus modifiable ensuite. |
| **Préfixe de badge** | Par exemple « RGPD ». |
| **Description** | Facultative. |
| **Multi-valeurs** | Un champ peut porter plusieurs valeurs de ce schéma. Un schéma multi-valeurs n'est jamais principal. |
| **Schéma principal** | Le schéma de référence. |

### Modifier un schéma et ses niveaux

Un clic sur un schéma l'ouvre à droite. En tête : **Exporter YAML** et **Supprimer**. Si le schéma est utilisé, Ossie le dit avant de le supprimer : ses valeurs deviendront invalides.

Le tableau **Niveaux** liste les niveaux, du plus sensible au moins sensible :

| Colonne | Contenu |
|---|---|
| **Rang** | Plus le rang est élevé, plus le niveau est sensible. C'est lui qui l'emporte quand un asset est dérivé de ses champs. |
| **Badge** | L'aperçu du badge. |
| **Nom (valeur stockée dans les assets)** | La valeur écrite sur les assets. |
| **Court** | Le nom court, 12 caractères au plus. |
| **Description** | Facultative. |
| **Utilisé par** | Le nombre d'assets et de champs qui portent ce niveau. |

Les flèches changent le rang ; **Modifier** et **Supprimer** agissent sur un niveau. Le formulaire sous le tableau ajoute un niveau ou modifie celui choisi : **Nom**, **Libellé d'affichage**, **Nom court (≤ 12)**, **Rang**, **Couleur**, puis **Ajouter le niveau** ou **Enregistrer le niveau**.

> ⚠️ Renommer un niveau utilisé réécrit la valeur dans les assets qui le portent, dans le même enregistrement du brouillon. Supprimer un niveau utilisé rend ses valeurs invalides : elles n'affichent plus de badge et apparaissent dans **Valeurs invalides**. Ossie demande confirmation dans les deux cas.

## Règles de classification

Une règle de classification classe les propriétés des objets raw d'après leur nom, leur type, les tags de leur classe, la classe ou le fichier.

> 💡 Une valeur déclarée à la main sur un champ l'emporte toujours sur une règle. Si deux règles classent le même champ, la valeur la plus sensible l'emporte.

L'écran fonctionne comme celui des **Règles de tags**, plus haut : la liste à gauche avec **Filtrer les règles de classification**, le détail à droite, les règles fournies par Ossie seulement désactivables, et un enregistrement dans votre brouillon.

### La liste et le détail

Chaque règle porte son état (**active**, **désactivée**, **invalide**, **Ossie**), le badge de la classification qu'elle pose, et « N champ(s) classé(s) ». Un compteur **N retraits** signale les champs où une personne a retiré la valeur de cette règle : la règle ne la repose plus.

Le détail montre les **Fichiers ciblés** (« tous les fichiers » par défaut), les **Conditions**, la **Classification posée** et les **Champs classés actuellement**.

### Créer ou modifier une règle

**+ Nouvelle règle** (visible avec le droit **Gouvernance — Modifier**).

| Champ | Usage |
|---|---|
| **Nom**, **Identifiant (nom du fichier)**, **Description** | Comme pour une règle de tags. |
| **Conditions** | **Nom du champ** (`*email*, *phone*, iban`), **Type du champ** (`string, date-time, int32`), **Tag de la classe** (`technique/dto`), **Classe** (`*Dto, Customer`). Motifs séparés par des virgules (`*` et `?`), sans tenir compte des majuscules. Un tag reconnaît aussi ses sous-tags. |
| **Fichiers ciblés** | Facultatif : sans motif, la règle regarde tous les fichiers. |
| **Schéma de classification** | Un schéma de l'onglet **Classifications**. |
| **Valeur** (ou **Valeurs** pour un schéma multi-valeurs) | Le niveau à poser. |
| **Règle active** | Décochée, la règle ne classe rien. |

L'**Aperçu** annonce « N champ(s) dans N objet(s). ». **Enregistrer dans le brouillon** écrit la règle.

## Profils de relations

Un profil de relations décrit une convention de nommage qui relie les tables d'une source SQL quand la base ne déclare pas ses clés étrangères. Exemple Data Vault : `ACCOUNT_HK` → `ACCOUNT_HUB.ACCOUNT_HK`.

### La liste

Un tableau, une ligne par profil : **Nom** et **Règles**. La pastille **fourni par Ossie** marque un profil livré ; **modifié** signale qu'il a été adapté dans cet espace. Un clic sur une ligne ouvre le profil.

Une source SQL choisit ses profils dans sa fenêtre **Modifier**. Les relations se calculent à l'affichage : modifier un profil ne demande pas de recollecter.

### Modifier un profil

**+ Nouveau profil**, ou un clic sur une ligne.

- **Nom**, **Identifiant (nom du fichier)**, **Description**.
- **Règles** : chaque règle a trois champs. **Colonne reconnue** est une expression régulière sur le nom entier, avec un groupe nommé `(?<nom>…)`. **Table visée** et **Colonne visée** sont des gabarits qui reprennent ce groupe (`{nom}`). La première règle qui trouve sa cible l'emporte. **+ Ajouter une règle** en ajoute une.
- **Aperçu sur la source** : choisissez une source SQL, puis **Aperçu**. Ossie annonce le nombre de relations trouvées et liste les colonnes reconnues sans cible.
- **Enregistrer** écrit le profil dans votre brouillon.

Enregistrer un profil fourni par Ossie crée la version de cet espace, sous le même identifiant : les sources qui l'ont coché la suivent. **Rétablir l'original** revient au profil fourni. Pour un profil de l'espace, le bouton est **Supprimer**. Les deux demandent une confirmation sur la ligne.

## Valeurs invalides

Les valeurs de classification portées par des assets dont le niveau a été supprimé ou renommé.

| Colonne | Contenu |
|---|---|
| **Asset** | L'asset concerné. |
| **Champ** | Le champ, ou « (asset) » pour une valeur posée sur l'asset lui-même. |
| **Schéma** et **Valeur** | La valeur orpheline. |
| **Motif** | **niveau inconnu**, **schéma inconnu**, ou **plusieurs valeurs pour un schéma à valeur unique**. |

« Aucune valeur invalide. » : tout est en ordre.

## Droits

| Droit | Ce qu'il permet |
|---|---|
| Gouvernance — Consulter | Voir le menu **Gouvernance** et tous ses onglets. |
| Gouvernance — Modifier | Créer, modifier, activer et supprimer tags, règles, niveaux, schémas et profils. |
| Gouvernance — Certifier | Assigner un niveau de certification **restreint**. |

Sans le droit de modifier, les boutons **+ Nouvelle règle** et **+ Nouveau profil** n'apparaissent pas, ni les actions du détail d'une règle.
