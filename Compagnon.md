Le **compagnon** est un agent IA avec qui vous conversez dans un volet, à droite de l'écran, sans quitter ce que vous faites. Il répond à vos questions et peut modifier vos données, toujours avec votre accord et toujours dans votre brouillon. Cette page explique comment le relier, l'ouvrir et converser avec lui, puis comment gérer les autres agents connectés à votre compte.

> **L'idée en 30 secondes.** Un administrateur accepte un compagnon (aujourd'hui GitHub Copilot) dans **Réglages › Compagnons**. Vous **reliez votre propre compte**, avec votre licence, et vous choisissez le **profil agent** qui dit ce que le compagnon peut faire. Il ne fait jamais plus que vous. Chaque modification qu'il propose vous est **demandée dans le volet** ; acceptée, elle s'écrit dans **votre brouillon**. Le compagnon ne publie jamais : la publication reste votre geste.

## Avant de commencer

Le compagnon n'apparaît que si un administrateur l'a accepté sur l'application (voir [[Réglages|Réglages]], section **Compagnons**). Sans compagnon accepté, l'icône du compagnon est absente de la barre du haut.

## Relier votre compte

Chaque personne relie son propre compte : le compagnon travaille avec votre licence, pas celle d'un autre.

1. Ouvrez le menu de votre compte (votre email, en haut à droite), puis **Mes connexions agents**.
2. Dans la section **Compagnons**, la carte du compagnon porte la pastille **Non relié**. Cliquez **Relier mon compte**.
3. GitHub vous demande d'autoriser l'application. Acceptez.
4. De retour dans Ossie, le message « Compte GitHub … relié. Choisissez maintenant le profil agent accordé au compagnon. » s'affiche, et la carte porte **Relié : …**.
5. Choisissez le **Profil agent accordé**.

| Profil agent accordé | Effet |
|---|---|
| **— aucun (pas d'accès) —** | Le compagnon converse, mais ne peut rien lire ni modifier dans l'application. |
| Un profil agent | Le compagnon peut appeler les primitives de ce profil, jamais au-delà de vos propres droits. Le changement vaut dès son prochain appel d'outil, sans relancer la conversation. |

Les profils agents sont décrits dans [[Réglages|Réglages]], section **Profils agents**.

Sur la même carte :

- **Relier un autre compte** recommence la liaison avec un autre compte GitHub.
- **Délier** demande une confirmation. Le jeton est supprimé ; la conversation stockée est gardée.

Si GitHub refuse ou si vous abandonnez, Ossie l'affiche en haut de la section : rien n'est enregistré, recommencez.

## Ouvrir le volet

Cliquez l'**icône robot-bulle** de la barre du haut, à côté des choix d'espace et de branche. L'info-bulle dit « Ouvrir la conversation avec … ».

- Le volet s'ouvre à droite ; la page se partage, et chaque côté défile seul.
- La **séparation** se fait glisser pour élargir ou réduire le volet. Au clavier : flèches gauche et droite. Un double-clic revient à la largeur par défaut.
- Le volet reste ouvert quand vous changez d'écran.
- Le **×** (**Fermer le volet**), ou un nouveau clic sur l'icône, le ferme.

> 💡 Votre navigateur retient si le volet était ouvert, et sa largeur, d'une visite à l'autre.

Si votre compte n'est pas encore relié, le volet le dit et propose **Relier mon compte**, qui mène à **Mes connexions agents**.

## Converser

Écrivez dans la zone du bas, puis **Envoyer**.

- **Entrée** envoie ; **Maj+Entrée** passe à la ligne.
- Le compteur sous la zone donne le nombre de caractères et la limite. Au-delà, le message ne part pas.
- Pendant la réponse, le bouton affiche « Réponse en cours… ». Le compagnon répond au fur et à mesure.
- Le compagnon sait sur quel écran vous êtes. Sur la fiche d'un objet de la cartographie, il sait aussi quel objet vous regardez : « décris cette propriété » vise ce que vous avez sous les yeux.
- Quand il consulte l'application, chaque outil appelé s'affiche dans sa réponse, avec son état : **en cours…**, **✓ réussi** ou **✗ refusé**.

La conversation est gardée : vous la retrouvez à votre prochaine visite.

Quelques messages possibles :

| Message | Ce qu'il faut faire |
|---|---|
| « Le compagnon répond encore au message précédent. » | Attendez la fin de la réponse. |
| « La liaison de votre compte au compagnon a expiré » ou « … plus ce compagnon (accès révoqué) » | Reliez à nouveau votre compte. |
| « Votre compte n'a pas de licence pour ce compagnon. » | Votre compte GitHub n'a pas la licence nécessaire. |
| « Le service du compagnon ne répond pas ; réessayez dans un moment. » | Réessayez plus tard. |

## Les demandes de modification

Le compagnon ne modifie rien sans votre accord. Quand il veut écrire, une carte **Le compagnon demande à modifier** s'affiche dans sa réponse :

| Élément | Ce qu'il dit |
|---|---|
| Le nom de l'action | Ce que le compagnon veut faire. |
| Pastille **Destructif** | L'action supprime ou écrase quelque chose. Lisez-la avec attention. |
| Les arguments | Les valeurs qu'il veut écrire, une par ligne. |
| « La modification ira dans votre brouillon ; rien n'est publié. » | Le rappel de ce qu'implique l'accord. |

- **Accepter** : la modification s'écrit dans votre brouillon. La carte affiche **✓ Acceptée**, et l'écran de gauche se met à jour.
- **Refuser** : rien n'est écrit. La carte affiche **✗ Refusée**.

Quelques règles à connaître :

- Une **lecture** ne vous est jamais demandée.
- Une écriture que le profil agent accordé ne permet pas n'est pas demandée non plus : elle est refusée d'office, et l'outil s'affiche **✗ refusé**.
- Si vous rechargez ou fermez la page sans répondre, la demande est **annulée**, jamais acceptée par défaut.
- Le compagnon **ne publie jamais**. Ses modifications attendent dans votre brouillon, comme les vôtres : relisez-les et publiez-les vous-même.

### La pastille « ! »

Une pastille **!** sur l'icône du compagnon signale qu'une modification attend votre accord. Elle est utile volet fermé : rouvrez le volet pour répondre.

## Repartir de zéro

**Nouvelle conversation**, en haut du volet, demande « Effacer la conversation ? Le compagnon repartira sans les échanges précédents. ». **Effacer** confirme, **Annuler** renonce. Le bouton est grisé pendant une réponse, ou quand la conversation est vide.

## Vos connexions d'agents

La page **Mes connexions agents** (menu de votre compte) liste aussi les clients que vous avez connectés à Ossie, par exemple Claude. Chacun agit pour vous avec son profil agent, jamais au-delà de vos propres droits.

| Colonne | Contenu |
|---|---|
| **Client** | Le client connecté. |
| **Profil agent** | Le profil accordé. Choisissez-en un autre, puis **Appliquer**. |
| **Connecté le** et **Dernier usage** | Les dates. |
| **État** | **active** ou **révoquée**. |

**Révoquer** demande une confirmation : le client est refusé dès son appel suivant et devra se reconnecter. Une connexion révoquée disparaît de la liste 24 heures plus tard.

Avec le droit **Connexions d'agents — Consulter**, la section **Toutes les connexions** montre aussi les connexions des autres personnes (colonne **Personne**). Les révoquer demande **Connexions d'agents — Modifier**.

## Connecter un client : le consentement

Quand vous connectez un client (Claude…) à Ossie depuis ce client, Ossie ouvre la page **Connecter un agent à Ossie-studio** :

1. La page dit quel client demande à agir pour vous, et vers quelle adresse il reviendra (« Retour vers : … »).
2. Choisissez le **Profil agent** à lui accorder.
3. **Ce qui sera accordé** liste les primitives du profil. « Non accordé (vous n'avez pas la capacité) : … » liste celles que vos droits ne permettent pas : le client ne les aura pas.
4. **Autoriser** renvoie vers le client, connecté. **Refuser** le renvoie sans accès.

« Cette demande de connexion n'existe plus » : la demande a expiré ou a déjà été traitée. Relancez la connexion depuis le client. Si aucun profil agent ne vous donne accès à quoi que ce soit, la page le dit : demandez des droits à un administrateur.
