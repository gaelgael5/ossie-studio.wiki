La fiche d'un référentiel s'ouvre depuis la [[liste des référentiels|Référentiels]]. Elle a deux faces :

- les **valeurs** : ce qu'on consulte et saisit au quotidien ;
- le **paramétrage** (bouton **✎ Paramétrage**) : le modèle, les imports et l'historique. On y vient rarement.

> **L'idée en 30 secondes.** Le **modèle** dit quelles propriétés a chaque valeur et lesquelles forment la **clé**. Les **valeurs** suivent ce modèle : Ossie refuse une valeur qui ne le respecte pas. Les **imports** remplissent les valeurs depuis un fichier CSV ou Excel. Tout s'écrit dans votre brouillon jusqu'à la publication.

## L'en-tête

- **Le titre** du référentiel, et le chemin de son modèle dans le dépôt (`Modèle : referentiels/<slug>/…`).
- Les pastilles **non publié**, **lecture seule** et **interne**. Leur sens est expliqué dans la page [[Référentiels|Référentiels]].
- **✎ Paramétrage** ouvre le paramétrage ; **← Valeurs** en revient.
- Une pastille rouge **N erreurs** signale des valeurs qui ne respectent plus le modèle.

## Les valeurs

Une table, une ligne par valeur, une colonne par propriété du modèle.

- **Rechercher** : filtre les lignes sur tout leur texte.
- **Filtrer sur une propriété** : choisissez la propriété, puis la valeur cherchée.
- **+ Ajouter** : ouvre une nouvelle valeur dans le panneau de droite.
- Les valeurs s'affichent par pages de 50 : « Page N / M — N valeur(s) », avec **Précédente** et **Suivante**.
- **Un clic sur une ligne** l'ouvre dans le panneau de droite, propriété par propriété.
  - Un clic sur une propriété ouvre son champ. Le contrôle (texte, liste, date, oui/non…) suit le type déclaré dans le modèle.
  - Les propriétés de la **clé** sont marquées d'un astérisque. Elles sont obligatoires et ne se modifient plus une fois la valeur créée.
  - Les objets imbriqués et les listes s'ouvrent avec **ouvrir ›** ; **+ Ajouter un élément** complète une liste.
  - **Appliquer à la valeur** garde la modification ; **Supprimer** marque la valeur à supprimer.

Les modifications **s'accumulent** sans être écrites : chaque ligne touchée porte la mention *nouvelle*, *modifiée* ou *supprimée*, et un compteur rappelle « N modifications non enregistrées ».

- **Enregistrer** écrit toute la liste dans votre brouillon. Une valeur en *erreur* (requis manquant, mauvais type, valeur non permise, clé déjà présente…) bloque l'enregistrement : corrigez-la d'abord.
- **Annuler les modifications** revient à la dernière version enregistrée.

> ⚠️ Quitter la page avec des modifications non enregistrées les fait perdre : Ossie le demande avant de partir.

## Le paramétrage

Trois onglets. Un point ● sur un onglet signale des changements non enregistrés.

### Onglet Modèle

Le modèle décrit les propriétés des valeurs. Deux façons de l'éditer, qui restent synchronisées :

- l'**Éditeur visuel**, à gauche, propriété par propriété : nom, type, obligatoire, valeurs permises… ;
- à droite, deux onglets : l'**Inspecteur** règle la propriété choisie dans l'éditeur visuel, le **YAML** montre le modèle en texte. Si le YAML devient illisible, rien n'est perdu : corrigez-le, l'éditeur visuel reprend.

L'Inspecteur est le même que celui des types de la cartographie, sans la catégorie ni le masquage dans les fiches : libellé, aide, valeur par défaut, contrôle de la fiche (jauge à traits, lien, e-mail, lien par gabarit, date relative), unité, condition d'affichage et **Personnaliser l'affichage**. Leur détail est dans [[Propriétés d'un type|Cartographie-Type-Propriétés]]. Ces réglages s'enregistrent avec le modèle.

Au-dessus du modèle, trois réglages :

| Réglage | Usage |
|---|---|
| **Clé** | Une ou plusieurs propriétés simples (texte, date, liste, nombre, booléen), dans l'ordre. Elles deviennent obligatoires et identifient chaque valeur. **Modifier la clé**, puis **Appliquer**. |
| **Tags** | Des étiquettes libres pour classer le référentiel (« entreprise », « contrainte »…). Elles servent au filtre par tag de la liste. |
| **Usage interne de l'application** | Le référentiel est utilisé par Ossie lui-même. Le voir et le modifier demandent des droits dédiés ; cocher ou décocher la case aussi. |

Avant d'enregistrer, Ossie **vérifie le modèle contre les valeurs existantes** et l'affiche :

- « Les N valeurs existantes restent valides » : tout va bien ;
- « Retirer « x » la retirerait de N valeur(s) » : une propriété supprimée emporte ses données ;
- « N problème(s) dans les valeurs » ou « La clé n'est plus unique » : l'enregistrement sera refusé ;
- « Modèle invalide : N problème(s). » : le modèle lui-même est mal écrit. Chaque problème est listé en rouge, avec l'endroit (la propriété en cause, ou **Modèle**) et ce qui ne va pas, par exemple « aucun type : choisissez texte, entier, nombre, booléen, objet ou liste ». Les références (`$ref`) et les définitions ne sont pas prises en charge dans un référentiel : décrivez l'objet directement à cet endroit.

Une propriété qui fait partie de la clé ne peut ni être supprimée, ni devenir facultative, ni devenir un objet ou une liste : retirez-la d'abord de la clé.

### Onglet Imports

Un import décrit comment transformer un fichier (CSV ou Excel) en valeurs du référentiel. On le prépare une fois, on le rejoue à chaque nouveau fichier.

1. **Ajouter un import**, et choisir son format.
2. **Fichier d'exemple** : déposez un fichier représentatif. Pour un CSV, réglez le séparateur, l'encodage et « Première ligne = en-tête » ; pour un classeur Excel, choisissez la feuille. L'**Aperçu** montre les lignes lues, avec des filtres (texte, colonne, numéros de ligne).
3. **Colonnes du fichier et propriétés du modèle** : pour chaque colonne, choisissez la propriété qu'elle remplit. **Ajouter au modèle** crée la propriété manquante à partir d'une colonne.
4. **Template JSLT** : **Résoudre le template** l'écrit à partir des correspondances. Vous pouvez l'ajuster à la main ; la documentation du langage JSLT est en lien sous l'éditeur.
5. **Tester l'exécution** (Ctrl+Entrée) : le résultat sur le fichier d'exemple, sans rien écrire. Vous voyez les lignes nouvelles, modifiées, inchangées et en erreur. Les erreurs sont regroupées par cause, avec un **Diagnostic** pour les clés introuvables.
6. **Importer** : le fichier d'exemple ou un autre fichier.

La **stratégie de suppression** dit ce que deviennent les valeurs absentes du fichier :

| Stratégie | Effet |
|---|---|
| **On garde les éléments existants** | Le fichier ajoute et corrige, il ne supprime jamais. |
| **On supprime les éléments absents que cet import a créés** | Seul ce que cet import avait créé disparaît. Ce qui a été saisi à la main ou par un autre import n'est jamais touché. |
| **On supprime tous les éléments absents** | Le fichier fait foi pour tout le référentiel. |

Dans tous les cas, une valeur encore utilisée ailleurs est gardée et signalée. Une ligne dont une valeur est absente d'un référentiel lié est **taguée** : Ossie s'arrête sur **Lignes taguées à vérifier** avant d'écrire. Cochez **Refuser** pour ne pas importer une ligne, ou **Ajouter au référentiel** pour y ajouter la valeur manquante : les lignes qui n'ont plus de valeur absente disparaissent aussitôt de la liste. Le détail est le même que pour la cartographie, voir [[Imports d'un type|Cartographie-Type-Imports]].

L'import s'écrit dans votre brouillon : « il reste à les publier ».

### Onglet Historique

Les publications qui ont touché ce référentiel : date, auteur, message, commit. Vide tant que rien n'a été publié.

### Supprimer le référentiel

Le bouton **Supprimer le référentiel** est dans le paramétrage, loin de la saisie : c'est un geste rare. Il supprime le référentiel, ses valeurs et ses imports, après confirmation. Les liens d'assets vers lui seront signalés comme cassés.

## Droits

| Droit | Ce qu'il permet |
|---|---|
| Consulter les référentiels | Voir la liste et les valeurs. |
| Modifier les référentiels | Créer, saisir, importer, paramétrer, supprimer. |
| Consulter / Modifier les référentiels internes | La même chose, pour les référentiels marqués **interne**. |

Sans le droit de modifier, la fiche est en **lecture seule** : les boutons d'action n'apparaissent pas.
