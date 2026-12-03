Ossie Studio sert à décrire et gouverner le système d'information d'une organisation : ses sources de données, ses modèles, ses référentiels, sa cartographie et ses contrats. Cette page explique comment entrer dans l'application et s'y repérer.

> **L'idée en 30 secondes.** Tout ce que vous saisissez dans Ossie Studio est rangé dans un dépôt Git, au sein d'un **espace** et d'une **branche**. Vos modifications s'écrivent d'abord dans **votre brouillon**, que vous seul voyez. Elles ne deviennent visibles des autres qu'une fois **publiées**. Le menu du haut donne accès à chaque module ; à droite, vous choisissez votre espace et votre branche.

## Se connecter

La page **Connexion** se fait en deux temps.

1. Saisissez votre **Adresse email**, puis cliquez sur la flèche (**Continuer**).
2. Ossie regarde votre adresse et vous propose la suite :
   - un champ **Mot de passe**, puis **Se connecter** ;
   - ou, si votre organisation passe par un fournisseur d'identité (connecteur OIDC), sa page de connexion. S'il n'y en a qu'un pour votre adresse, Ossie vous y envoie directement. S'il y en a plusieurs, choisissez-le dans la liste (**Se connecter avec …**) ;
   - parfois les deux : le mot de passe, puis, sous **ou**, les boutons des fournisseurs.

**Changer d'email**, à côté de l'adresse rappelée, vous ramène au premier temps.

« Saisissez une adresse email valide. » : l'adresse n'a pas la forme d'un email. Si la connexion par fournisseur échoue, vous revenez sur cette page avec le message d'erreur.

> 💡 Ossie ne dit jamais si une adresse a un compte. Le champ du mot de passe s'affiche donc pour toute adresse qui ne relève pas d'un fournisseur d'identité.

### Mot de passe oublié

Le lien **Mot de passe oublié ?** apparaît sous le mot de passe, si l'administrateur l'a activé.

1. Vérifiez l'**Adresse email**, puis **Envoyer le lien**.
2. « Si un compte existe pour cette adresse, un mail vient d'être envoyé. » Ouvrez ce mail et cliquez sur le lien.
3. Sur la page **Nouveau mot de passe**, saisissez-le deux fois (au moins 12 caractères), puis **Enregistrer le mot de passe**.
4. Vous revenez à la connexion : « Mot de passe modifié : connectez-vous avec le nouveau. »

Une fois le nouveau mot de passe enregistré, vos autres sessions sont fermées. Un lien déjà utilisé ou expiré affiche « Ce lien n'est plus valable : il a déjà servi ou il a expiré. » : **Demander un nouveau lien**.

### Créer un compte

Si l'inscription est ouverte, la page de connexion propose « Pas encore de compte ? **Créer un compte** ».

1. Renseignez **Adresse email**, **Nom**, **Mot de passe** et **Confirmer le mot de passe** (au moins 12 caractères, les deux identiques).
2. **Créer mon compte**.
3. « Un mail de confirmation a été envoyé à … » : ouvrez-le et cliquez sur le lien. Pensez à regarder dans les indésirables.
4. Le compte est créé au clic sur le lien, et vous êtes connecté.

Un nouveau compte n'a accès à rien tant qu'un administrateur ne lui a pas attribué un profil. L'accueil l'indique : « Vous n'avez accès à aucune fonction pour l'instant. »

### La toute première connexion

Sur une installation neuve, aucun compte n'existe. L'écran **Bienvenue dans Ossie Studio** demande de créer le compte administrateur (**Créer le compte administrateur**). Il disparaît dès que ce compte existe. Utilisez votre adresse email réelle : c'est elle qui reliera plus tard votre identité OIDC à ce compte.

## L'accueil

Après la connexion, l'accueil rappelle « Connecté en tant que … », avec votre rôle. Il propose des raccourcis vers les écrans auxquels vous avez droit, et le bouton **Se déconnecter**.

L'encadré **Bugs et demandes d'évolution** donne l'adresse où signaler un problème ou une idée. Décrivez l'écran concerné et ce que vous attendiez.

## La barre de menu

Le menu du haut n'affiche que les modules auxquels vos droits donnent accès. Une entrée suivie de ▾ ouvre une liste.

| Entrée | Ce qu'on y fait |
|---|---|
| **Espaces** | Les espaces Git, leurs branches et leurs versions. Voir [[Espaces et branches|Espaces-et-branches]]. |
| **Référentiels** | Les listes de valeurs de référence (pays, entités, statuts…). Voir [[Référentiels|Référentiels]]. |
| **Cartographie ▾** | Les objets du système d'information et leurs relations, en **Types**, **Objets**, **Modèles**, **Séquences**, **Processus** et **Décisions**. Voir [[Cartographie|Cartographie-Objets]]. |
| **Collecte ▾** → **Sources** | Déclarer les sources de données et les collecter. Voir [[Sources|Sources]]. |
| **Collecte ▾** → **Curation** | Trier ce qui a été collecté et retenir les assets utiles. Voir [[Curation|Curation]]. |
| **Modèles** | Les domaines : les assets retenus, regroupés en modèles sémantiques. Voir [[Domaines|Domaines]]. |
| **Contrats** | Les contrats d'interface et leurs versions. Voir [[Contrats|Contrats]]. |
| **Gouvernance** | Tags, règles, certifications et classifications. Voir [[Gouvernance|Gouvernance]]. |
| **Réglages ▾** | Les réglages de l'application : paramètres, secrets, connecteurs, profils, utilisateurs, compagnons, **Historique**… Voir [[Réglages|Réglages]] et [[Historique|Historique]]. |

À droite du menu :

| Élément | Ce qu'il dit |
|---|---|
| **Espace : …** et **Branche : …** | L'espace et la branche sur lesquels vous travaillez. Voir [[Espaces et branches|Espaces-et-branches]]. |
| Icône du compagnon | Ouvre la conversation avec le compagnon (voir plus bas). |
| **Vue : …** | La vue de la branche : **Fusionnée**, **Publiée** ou **Brouillon**. Elle n'apparaît que si votre brouillon contient des modifications. Voir [[Brouillon et publication|Brouillon-et-publication]]. |
| Votre adresse email ▾ | Votre menu personnel. Une pastille chiffrée indique le nombre d'objets à publier. |

Votre menu personnel contient :

- **Publier (N)**, quand votre brouillon contient des modifications : il ouvre la page de publication ;
- **Accueil** ;
- **Mes connexions agents** ;
- le choix de la **Culture** ;
- **Se déconnecter**.

## Langue et culture

Vous ne choisissez pas seulement une langue, mais une **culture** : elle fixe la langue de l'écran et le format des nombres et des dates.

| Culture | Langue de l'écran |
|---|---|
| Français — France, Belgique, Suisse, Canada | Français |
| English — United Kingdom, United States | Anglais |

- Avant la connexion, le choix **Culture** est en haut de la page.
- Une fois connecté, il est dans votre menu personnel.

Le changement s'applique tout de suite, sans perdre une saisie en cours. Votre navigateur le retient ; une fois connecté, il est aussi enregistré sur votre compte. À la première visite, Ossie part de la langue de votre navigateur.

## Le bouton Aide

Plusieurs écrans portent un bouton **Aide** : les écrans de la Cartographie, les éditeurs ArchiMate, BPMN et DMN, la liste et la fiche des référentiels. Il ouvre la page correspondante de ce manuel dans un nouvel onglet : votre travail en cours reste ouvert.

## Le compagnon

Le **compagnon** est un agent IA avec lequel vous pouvez converser dans un volet latéral. Son icône, un petit robot dont la tête est une bulle de dialogue, se trouve à droite du menu.

- Un clic ouvre le volet ; un second clic le ferme. L'info-bulle le rappelle : « Ouvrir la conversation avec … » ou « Fermer la conversation avec … ».
- Un **!** sur l'icône signale qu'une modification demandée par le compagnon attend votre accord, même volet fermé.
- Changer de page ne ferme pas le volet et ne coupe pas la conversation.

L'icône n'apparaît que si un administrateur a accepté un compagnon. Tout ce que le compagnon modifie va dans votre brouillon, jamais publié sans vous. Le détail est dans [[Compagnon|Compagnon]].

## Pour aller plus loin

- [[Espaces et branches|Espaces-et-branches]] : où vit votre travail.
- [[Brouillon et publication|Brouillon-et-publication]] : comment vos modifications deviennent visibles.
- [[Historique|Historique]] : qui a fait quoi, et quand.
