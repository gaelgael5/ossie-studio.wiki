L'onglet **Propriétés** de la page d'un type décrit les données que portent ses objets. Cette page ne couvre que cet onglet ; l'en-tête de la page (renommer, **Enregistrer**, **Supprimer le type**) est décrit dans [[Résumé d'un type|Cartographie-Type-Résumé]].

> **L'idée en 30 secondes.** Chaque objet a déjà les propriétés de base d'ArchiMate (clé, nom, documentation). Ici, vous **ajoutez vos propres propriétés** : un texte, un nombre, une liste… À gauche, la liste des propriétés ; à droite, l'**Inspecteur** règle celle que vous avez choisie : catégorie, contrainte, calcul, contrôle, affichage, condition d'affichage. Rien n'est écrit avant **Enregistrer**, en haut de la page.

## Les deux parties de l'écran

| Partie | Contenu |
|---|---|
| Gauche : **Propriétés** | Les propriétés **Ajoutées sur ce type**, puis les **Catégories**, puis les **Propriétés de base ArchiMate · lecture seule**. |
| Droite : **Inspecteur** et **YAML** | Deux onglets. L'Inspecteur règle la propriété choisie ; le YAML montre le fichier du type. |

Une barre verticale sépare les deux parties : faites-la glisser pour élargir l'une ou l'autre. Ossie retient l'onglet de droite choisi.

## Ajouter et modifier des propriétés

La liste **Ajoutées sur ce type** montre une carte par propriété.

1. **Ajouter un champ** ouvre le formulaire d'ajout.
2. Saisissez le **Nom du champ** et choisissez le **Type de champ** : **Texte**, **Nombre**, **Oui/Non**, **Groupe** (des champs regroupés) ou **Liste**.
3. Cochez **Champ obligatoire** si chaque objet doit la renseigner.
4. Validez, puis **Enregistrer** en haut de la page.

Le nom technique s'écrit en minuscules, chiffres et `_`, et commence par une lettre. Si vous saisissez un nom hors de cette règle (« Date de mise en service »), Ossie en tire le nom technique et garde votre saisie comme libellé.

**Supprimer le champ** retire une propriété. Si des objets la renseignent, l'enregistrement demande une confirmation : « La propriété … est renseignée dans N objets : leurs valeurs seront retirées. ». **Retirer les valeurs et enregistrer** confirme ; **Annuler** renonce.

## Les catégories

Les catégories sont les sections de la fiche d'un objet. Une propriété ajoutée a au plus une catégorie ; sans catégorie, elle s'affiche en dernier, dans « Sans catégorie ».

- **+ Nouvelle catégorie** : saisissez le **Libellé** (le **Slug** suit), puis **Créer**.
- Sur chaque catégorie : le nombre de propriétés rangées, un crayon pour la renommer, des flèches pour la monter ou la descendre, une corbeille pour la supprimer. La corbeille demande confirmation sur la ligne : **Supprimer** confirme, **Annuler** renonce. Ses propriétés passent alors « Sans catégorie ».
- On range une propriété dans une catégorie depuis l'Inspecteur.

## Les propriétés de base ArchiMate

Elles viennent du type ArchiMate et ne se modifient pas (cadenas 🔒) :

- **cle**, **nom** et **documentation**, pour tout type ;
- **source** et **cible**, en plus, pour un type de relation ;
- les propriétés propres au type ArchiMate, s'il en a, avec leurs valeurs permises.

Un clic sur **cle**, **nom** ou **documentation** ouvre l'Inspecteur. Seul leur **calcul** s'y règle (voir plus bas). Une pastille **calculé** signale celles qui ont un calcul.

## L'Inspecteur

Choisissez une propriété dans la liste de gauche : l'Inspecteur montre son nom, son type et ses réglages. Sans choix, il affiche « Choisissez une propriété dans la liste pour voir ses réglages. ».

| Réglage | Ce qu'il fait |
|---|---|
| **Catégorie** | La section de la fiche où la propriété s'affiche. **+ Nouvelle catégorie…** la crée sur place. |
| **Contrainte** | Les valeurs admises : **Aucune**, **Référentiel…** (puis lequel), un type de la cartographie (la valeur est la clé d'un objet de ce type) ou un domaine (la valeur est le nom d'un dataset de ce domaine). |
| **Champ calculé** | **Calculer cette valeur** : un template JSLT calcule la valeur à partir de l'objet et de ses relations. |
| **Libellé** | Le libellé affiché de la propriété. |
| **Aide** | Ce que doit savoir celui qui remplit la fiche : un texte court, sans mise en forme, de 300 caractères au plus. Il s'affiche par l'icône ⓘ à côté du nom de la propriété, dans les fiches et les en-têtes de colonne. |
| **Valeur par défaut** | La valeur proposée à la saisie. Elle doit respecter les règles de la propriété. |
| **Plusieurs lignes** | Pour un texte : saisie dans une zone de plusieurs lignes. |
| **Affichage** | Pour un texte : **Texte**, ou **Icône (tracé SVG)** quand la valeur est le tracé d'une icône SVG 24×24. |
| **Contrôle de la fiche** | Le contrôle qu'aura la fiche d'un objet (Liste, Date, Interrupteur…). Pour un texte ou un nombre, il se choisit (voir plus bas) ; sinon il est déduit des réglages, en lecture seule. |
| **Unité** et **Position de l'unité** | Pour un nombre : un texte libre affiché avec la valeur (« j », « € », « % »), de 12 caractères au plus, **Après la valeur** ou **Avant la valeur**. |
| **Condition d'affichage (JSLT)** | Quand la propriété s'affiche sur la fiche (voir plus bas). |
| **Masquer dans les fiches** | Les fiches des objets ne montrent plus ce champ ; ses valeurs restent dans les objets. Impossible pour une propriété obligatoire. |

Un réglage modifié porte un trait de couleur jusqu'à l'enregistrement.

### Contrainte vers un référentiel

Seuls les référentiels à clé simple sont proposés. Un référentiel dont la clé n'a pas le même type que la propriété apparaît grisé. Sur la fiche d'un objet, la valeur se choisit alors dans le référentiel.

### Champ calculé

1. Cochez **Calculer cette valeur**.
2. Écrivez le template JSLT. L'aide rappelle les données disponibles : clé, nom, documentation, propriétés et relations de l'objet.
3. Choisissez le **Recalcul** : **À chaque enregistrement** (la valeur est alors en lecture seule sur la fiche) ou **Une seule fois, à la création** (modifiable ensuite).

### Choisir le contrôle de la fiche

Pour une propriété texte ou numérique, **Contrôle de la fiche** propose, en plus du contrôle déduit (marqué « (auto) ») :

| Contrôle | Pour | Réglages qui apparaissent |
|---|---|---|
| **Jauge à traits** | un nombre entier | **Minimum**, **Maximum** (entiers) et **Coloration** : **Risque (plus grand = rouge)** ou **Amélioration (plus grand = vert)**. Un **Aperçu** montre la jauge. |
| **Lien (URL)** | un texte | **Ouvrir dans** : **Nouvel onglet** ou **Même onglet**. Seules les adresses http et https deviennent cliquables. |
| **E-mail** | un texte | Aucun. Une adresse de la forme nom@domaine devient cliquable. |
| **Lien par gabarit** | un texte ou un nombre | **Gabarit** : une adresse http(s) dont les emplacements `{$.champ}` prennent les valeurs de l'objet (chemins imbriqués : `{$.contact.equipe}`) ; et **Ouvrir dans**. Un aperçu montre l'adresse obtenue. |
| **Date relative** | un texte au format date ou date et heure | Aucun. La date s'affiche en relatif (« il y a 3 mois », « dans 12 jours »). |

### Condition d'affichage

Une expression JSLT décide si la propriété s'affiche sur la fiche d'un objet. Elle reçoit l'objet entier : ses propriétés (`$.statut`), et `$.cle`, `$.nom`, `$.documentation`.

- Vide : la propriété est toujours affichée.
- Résultat vrai : affichée ; faux, `null` ou absent : cachée. La valeur d'un champ caché reste dans l'objet.
- Pour vérifier l'expression, choisissez un objet dans **Tester sur…** puis cliquez **Tester** : le résultat dit **Affichée** ou **Cachée**, ou l'erreur.
- Une propriété obligatoire est toujours affichée : pas de condition.
- Si la propriété est masquée dans les fiches, le masquage l'emporte sur la condition.
- Une propriété renommée n'est pas réécrite dans les expressions : l'Inspecteur signale les conditions qui citent une propriété qui n'existe plus.

### Voir l'exhaustivité de la propriété

Pour une propriété déjà enregistrée dans le type, ce bouton ouvre la fenêtre **Exhaustivité de « … »** :

- en tête, le nombre d'objets du type et de valeurs distinctes, puis, le cas échéant, le nombre d'objets sans valeur ou avec une valeur composée (non listée) ;
- une table : chaque valeur distincte (**Valeur**) et son nombre d'objets (**Objets**), avec une case à cocher. Toutes sont cochées au départ ; la case de l'en-tête coche ou décoche tout.

Pour une propriété texte, la coche **Sensible à la casse** est cochée par défaut. Décochée, les valeurs qui ne diffèrent que par la casse (« Java » et « JAVA ») sont regroupées en une ligne : la graphie la plus fréquente, suivie de « aussi : … » pour les autres, et la somme des objets. Les accents comptent toujours.

Avec le droit de modifier les référentiels, la section **Référentiel**, sous la table, fait des valeurs cochées un référentiel :

- **Créer un référentiel** : saisissez le **Libellé du référentiel** (l'**Identifiant** suit), puis **Créer le référentiel (N valeurs)**. Les valeurs cochées en deviennent les codes. La fenêtre se ferme et la contrainte de la propriété est pré-remplie vers ce nouveau référentiel, à enregistrer avec le type.
- **Compléter un référentiel existant** : choisissez le **Référentiel à compléter**. Sont proposés les référentiels dont la clé tient en une seule propriété, du type de la propriété ; un référentiel dont d'autres propriétés obligatoires devraient être remplies est grisé. La table gagne une colonne **Dans le référentiel** (« présente » ou « à ajouter ») et un compteur dit combien de valeurs cochées sont déjà présentes ou manquantes. **Ajouter les valeurs manquantes (N)** les ajoute, puis indique « Ajouté au référentiel : … ». La contrainte de la propriété vise désormais ce référentiel, à enregistrer avec le type. « Rien à ajouter. » si toutes y sont déjà.

Si aucun référentiel ne convient, **Compléter un référentiel existant** est grisé, avec la raison. Quand **Sensible à la casse** est décochée, une valeur déjà présente avec une autre casse compte comme présente.

### Personnaliser l'affichage

Ce bouton apparaît pour une propriété enregistrée dont les valeurs sont connues : une liste de valeurs permises, une propriété Oui/Non, une contrainte vers un référentiel enregistrée, ou un nombre entier. Il ouvre la fenêtre **Affichage de « … »** :

1. Choisissez le **Rendu** : **Icône + texte**, **Badge** ou **Icône dans un badge**.
2. Pour chaque valeur, choisissez une **Icône** et sa **Couleur** (en badge, l'icône est facultative). Pour une propriété Oui/Non, vous pouvez aussi changer le **Libellé affiché** ou cocher **Ne rien afficher**. L'**Aperçu** montre le résultat.
3. **Appliquer**, puis **Enregistrer** en haut de la page.

Le réglage vaut dans les fiches et dans les listes. Une valeur sans règle s'affiche comme avant. Les icônes viennent du référentiel d'icônes de l'espace ; s'il n'existe pas encore, la fenêtre propose **Créer le référentiel d'icônes** (avec le droit de modifier les référentiels).

Pour un nombre entier, la fenêtre se règle en **masque de bits** : chaque bit allumé de l'entier est une valeur, affichée en badge. Ajoutez des lignes avec **+ Ajouter un bit** : le **Bit** (de 0 à 31, une seule fois chacun), le **Libellé affiché** (obligatoire), l'icône et la couleur. Les flèches changent l'ordre des badges. Les bits allumés non déclarés s'affichent en un badge neutre.

### Autres réglages

Les réglages écrits à la main dans le YAML apparaissent sous **Autres réglages, à modifier dans le YAML**, marqués **YAML**. Ils se modifient dans l'onglet YAML.

## L'onglet YAML

Il montre le fichier du type, qui suit chaque modification de la liste ou de l'Inspecteur, et inversement. **Copier** copie son texte. Si le YAML devient illisible, la liste et l'Inspecteur l'indiquent : corrigez-le, rien n'est perdu.

## Ce qui bloque l'enregistrement

- Un réglage refusé dans l'Inspecteur, comme une valeur par défaut hors des règles.
- Un libellé de type vide, un type ArchiMate modifié dans le YAML, ou une clé que le fichier d'un type ne garde pas.
- Un changement qui rendrait des objets invalides : « Refusé à l'enregistrement : ces objets deviendraient invalides. », avec les objets concernés regroupés.

## Droits et lecture seule

Sans le droit de modifier la cartographie, l'onglet se consulte seulement : la liste, l'Inspecteur et le YAML ne se modifient pas. L'exhaustivité d'une propriété reste consultable ; créer ou compléter un référentiel depuis elle demande en plus le droit de modifier les référentiels.

## Depuis la fiche d'un objet

La fenêtre **Modifier le type « … »**, ouverte depuis la fiche d'un objet, reprend cet onglet tel quel, avec ses propres boutons **Annuler**, **Enregistrer** et **Fermer**.
