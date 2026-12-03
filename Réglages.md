Le menu **Réglages ▾**, à droite du menu du haut, regroupe l'administration de l'application : paramètres, secrets, mails, connexions, comptes et droits, agents. Cette page décrit chacune de ses entrées, dans l'ordre du menu.

> **L'idée en 30 secondes.** Chaque entrée du menu demande un droit. Vous ne voyez que les entrées permises par votre profil ; le profil **Administrateur** les voit toutes. Les droits sont rangés par domaine, avec deux cases le plus souvent : **Consulter** et **Modifier**. Avec **Consulter** seul, une page s'ouvre en lecture : les champs sont grisés et les boutons d'action absents. Les réglages vivent dans la base de l'application, pas dans le Git d'un espace : ils ne passent pas par le brouillon.

Dans cette page, un droit s'écrit « Domaine — Case », comme dans l'écran **Profils** : par exemple **Secrets — Modifier**.

## Paramètres

Les paramètres généraux de l'application. Une valeur posée ici prime sur la configuration du serveur, sans redémarrage.

**Qui la voit** : **Paramètres — Consulter**. Modifier une valeur demande **Paramètres — Modifier**.

Un tableau, une ligne par paramètre :

| Élément | Ce qu'il dit |
|---|---|
| Nom et explication | Ce que règle le paramètre. |
| « Par défaut : … » | La valeur par défaut. |
| « réglé sur cette page (…) » ou « valeur de la configuration » | D'où vient la valeur en vigueur, et qui l'a réglée ici. |
| **Valeur** | Un nombre entier, en Ko ou en minutes. Hors des bornes, Ossie affiche la plage permise. |

Deux paramètres existent aujourd'hui :

- **Intervalle de la passe de validation** (minutes) : toutes les N minutes, une passe de validation est demandée pour chaque brouillon et chaque branche publiée qui ont des fichiers à valider.
- **Taille maximale d'un document écrit par un agent** (Ko) : au-delà, l'écriture d'un agent est refusée.

**Enregistrer** garde la nouvelle valeur. **Valeur par défaut** retire la valeur posée ici ; elle n'apparaît que si la valeur vient de cette page.

## Secrets

Les mots de passe, jetons et clés dont l'application a besoin : jetons des forges, secrets OIDC, identifiants Listmonk, mots de passe des bases… La valeur d'un secret n'est jamais affichée : elle est chiffrée en base et utilisée côté serveur.

**Qui la voit** : **Secrets — Consulter**. Créer, renommer, remplacer et supprimer demandent **Secrets — Modifier**.

### La liste

| Colonne | Contenu |
|---|---|
| **Slug** | L'identifiant du secret, fixé à la création. |
| **Libellé** | Le nom lisible. Modifiez-le dans le champ, puis **Renommer**. |
| **Catégorie** | À quoi sert le secret (forge, OIDC, Listmonk…). Elle filtre les secrets proposés ailleurs. |
| **Utilisé par** | Le nombre d'objets qui s'en servent. |
| **Actions** | **Remplacer** la valeur, ou **Supprimer**. |

Pour **Remplacer**, saisissez la nouvelle valeur dans le champ masqué de la ligne. Un secret Listmonk demande aussi l'**Utilisateur d'API**.

**Supprimer** demande une confirmation sur la ligne : la valeur est perdue définitivement.

### Créer un secret

1. **+ Nouveau secret** (en haut à droite).
2. **Libellé**, **Slug** (non modifiable ensuite), **Catégorie**.
3. **Valeur**, dans un champ masqué. Pour la catégorie Listmonk : **Utilisateur d'API** (sans « : ») et **Jeton**.
4. **Enregistrer**.

> 💡 La plupart des écrans qui ont besoin d'un secret (forges, bases, OIDC, serveur de mail, compagnons) ont un bouton **+** pour le créer sur place, puis **Créer et sélectionner**.

## Serveur de mail

Ossie envoie ses mails (inscription, mot de passe oublié) par un serveur Listmonk. Cette page dit où le joindre, avec quel identifiant et sous quel expéditeur.

**Qui la voit** : **Paramètres — Consulter**. Modifier le réglage et utiliser les boutons de la page demandent **Paramètres — Modifier**.

### Connexion à Listmonk

| Champ | Usage |
|---|---|
| **Activé** | Désactivé, Ossie n'envoie aucun mail, et l'inscription comme le mot de passe oublié ne sont pas proposés. |
| **Adresse de Listmonk** | L'adresse du serveur. |
| **Identifiant d'API** | Un secret de catégorie Listmonk : utilisateur d'API et jeton. Le bouton **+** en crée un sur place ; **Gérer les secrets** ouvre la page des secrets. |
| **Adresse de l'expéditeur**, **Nom de l'expéditeur** | Ce que voit le destinataire. |

- **Tester la connexion** : « Connexion acceptée par Listmonk. » si tout va bien.
- **Enregistrer** garde le réglage.

### Modèles de messages

Les mails d'Ossie, en français et en anglais, sont poussés dans Listmonk comme modèles transactionnels « ossie-… ». Le compteur dit « N modèle(s) synchronisé(s) sur N ».

**Synchroniser les modèles** les crée ou les met à jour, sans les doubler. Enregistrez d'abord le réglage.

### Mail de test

Saisissez une **Adresse du destinataire**, puis **Envoyer un mail de test**. Le mail prouve toute la chaîne : connexion, modèle, expéditeur, délivrance. Le serveur doit être activé et le réglage enregistré.

## Inscriptions

Permettre aux personnes de créer elles-mêmes leur compte, éventuellement réservé à certains domaines, et de réinitialiser leur mot de passe par mail.

**Qui la voit** : **Paramètres — Consulter**. Modifier demande **Paramètres — Modifier**.

### Créer un compte

| Champ | Usage |
|---|---|
| **Accepter les inscriptions** | La page de connexion propose « Créer un compte ». Le compte n'est créé qu'après confirmation de l'adresse par un lien reçu par mail. |
| **Profil attribué** | Le profil donné à un compte créé par inscription. Le profil Administrateur n'est jamais proposé. |
| **Domaines permis** | Un domaine par ligne. Vide : tout domaine est accepté. Un sous-domaine n'est accepté que s'il est listé lui-même. La liste n'est jamais montrée aux visiteurs. |

### Mot de passe oublié

**Proposer « Mot de passe oublié ? »** : un compte local reçoit par mail un lien pour choisir un nouveau mot de passe. Un compte qui se connecte par un fournisseur d'identité (OIDC) reçoit un mail qui le lui rappelle.

### Liens envoyés par mail

- **Adresse publique de l'application** : elle sert aux liens des mails et à l'URL de retour OIDC. Vide, la configuration du serveur décide. La ligne d'aide dit quelle adresse est utilisée et d'où elle vient.
- **Durée de validité des liens (minutes)** : de 10 à 1 440 minutes (une journée).

**Enregistrer** garde le réglage ; **Annuler** revient aux valeurs enregistrées.

> ⚠️ Un bandeau prévient quand les inscriptions sont acceptées mais **suspendues** : serveur de mail désactivé (lien vers **Serveur de mail**), profil attribué disparu, ou adresse de l'application inconnue.

## Connecteurs OIDC

Les fournisseurs d'identité par lesquels les personnes se connectent. Chaque connecteur devient un bouton sur l'écran de connexion.

**Qui la voit** : **Connecteurs OIDC — Consulter**. Créer, modifier et supprimer demandent **Connecteurs OIDC — Modifier**.

### Ajouter un connecteur

1. **+ Nouveau connecteur**.
2. Remplissez :

| Champ | Usage |
|---|---|
| **Libellé (affiché sur le bouton)** et **Slug** | Le slug n'est plus modifiable ensuite. |
| **Issuer (URL de découverte OIDC)** | L'adresse du fournisseur. |
| **client_id** | L'identifiant du client déclaré chez le fournisseur. |
| **Client secret (secret OIDC)** | Un secret de catégorie OIDC, à choisir ou à créer avec **+**. |
| **Scopes** | Les scopes demandés. |

3. **Vérifier la découverte** contrôle que l'issuer répond. « Découverte impossible : rien ne sera enregistré. » sinon.
4. Déclarez chez le fournisseur l'**URL de retour** affichée sous le formulaire.
5. **Vérifier et enregistrer**.

### La liste

**Libellé**, **Issuer**, **Client secret** (le slug seulement ; pour remplacer la valeur : Réglages › Secrets), **Comptes rattachés**. Une pastille **Découverte OK** ou **Découverte injoignable** suit le libellé.

**Supprimer** demande de saisir le libellé du connecteur pour confirmer. Les comptes rattachés ne sont pas supprimés. Le bouton disparaît de l'écran de connexion ; la connexion locale reste ouverte. Une case propose de supprimer aussi le secret, s'il ne sert à rien d'autre.

### Réglages de chaque connecteur

Sous la liste, trois blocs par connecteur :

- **Connexion par domaine** : les **Domaines d'email attendus** (séparés par des virgules) et la **Phrase sur l'écran de connexion**. Les personnes dont l'email appartient à ces domaines sont envoyées vers ce fournisseur.
- **Profil selon les rôles du jeton** : le **Chemin du claim des rôles** (par exemple `groups`), puis des correspondances **Valeur du rôle** → **Profil attribué**. **+ Ajouter une correspondance** ; les flèches changent l'ordre. La première correspondance qui s'applique l'emporte. Un rôle choisit un profil, il n'accorde jamais une capacité. Un profil fixé à la main n'est jamais remplacé, et le dernier administrateur actif ne perd jamais son profil.
- **Équipe** (affichage seulement, ne donne aucun droit) : le **Chemin du claim de l'équipe**. Une valeur inconnue crée l'équipe. Si le claim porte plusieurs valeurs, la première l'emporte. Une équipe fixée à la main n'est pas remplacée.

## Forges et connexions

Les connexions de l'application aux forges Git (GitHub, GitLab, Azure DevOps) et aux bases de données (PostgreSQL, SQL Server, Snowflake). Une connexion sert à lire des sources et à rattacher des espaces Git. Le jeton ou le mot de passe est rangé dans les secrets ; la connexion n'en garde que la référence.

**Qui la voit** : **Forges et connexions — Consulter**. Ajouter, modifier, **Tester** et supprimer demandent **Forges et connexions — Modifier**.

### Ajouter une forge

1. **+ Ajouter une forge**, puis choisissez la forge dans la liste (**Rechercher une forge…**).
2. La fenêtre **Nouvelle connexion …** s'ouvre :

| Champ | Usage |
|---|---|
| **Libellé** et **Slug** | Le slug n'est plus modifiable ensuite. |
| **URL de la forge ou de l'organisation** | Pré-remplie pour github.com et gitlab.com. Obligatoire pour Azure DevOps (l'adresse de l'organisation). |
| **Jeton d'accès personnel** | Un secret de la catégorie de la forge, à choisir ou à créer avec **+**. |

3. Le tableau **Portées à donner au jeton selon l'usage** dit quels droits donner au jeton chez la forge : pour **Lire des dépôts sources**, et pour **Rattacher un espace Git**.
4. **Vérifier et enregistrer** : Ossie interroge la forge avant d'enregistrer.

### Ajouter une base de données

Même geste dans la section **Bases de données** : **+ Ajouter une base**, puis le moteur (**Rechercher un moteur…**).

1. La fenêtre demande les champs propres au moteur.
2. **Secret (mot de passe ou clé)** : choisissez un secret, ou créez-le avec **+**. Pour Snowflake, le nouveau secret prend un **Fichier de clé privée (facultatif)** et sa **Phrase de passe**, ou à défaut un mot de passe ou un jeton d'accès programmatique ; la paire de clés reste la méthode recommandée. **Tester et créer** essaie la connexion avec ce secret avant de le créer, et affiche « Connexion réussie : … » avec l'identité et la version du serveur.
3. **Vérifier et enregistrer** : Ossie vérifie la connexion avant de l'enregistrer.

### Les erreurs dans la fenêtre

Un refus de la forge, de la base ou de la création d'un secret s'affiche **dans la fenêtre**, au-dessus du formulaire : corrigez et réessayez sans perdre la saisie. **Annuler**, une nouvelle ouverture ou un enregistrement réussi effacent le message. Un refus de suppression, lui, s'affiche en haut de la page.

### Les listes

| Colonne | Contenu |
|---|---|
| **Libellé** | Le nom et le slug. |
| **Forge** / **Moteur** | Le service. |
| **URL** / **Cible** | L'adresse de la forge, ou la base visée. |
| **Identité** | Le compte vu par le service. |
| **Version** | La version du serveur (bases seulement). |
| **État** | **valide**, **en erreur** ou **jamais testé**. |
| **Dernière vérification** | La date de la dernière vérification, ou « jamais ». |

- **Un clic sur une ligne** ouvre la fenêtre de modification. Pour une forge, un panneau montre aussi « Connecté en tant que … », les sources et espaces qui utilisent la connexion, et les **Dépôts lisibles**, avec **Filtrer les dépôts…**.
- **Tester** refait la vérification et met à jour l'état.
- **Supprimer** demande une confirmation sur la ligne. Si le secret ne sert à rien d'autre, une case propose de le supprimer aussi ; sinon, Ossie précise qu'il est conservé.

## Plugins de parsing

Les plugins installés qui lisent les fichiers des sources, et leurs paramètres globaux. Ces valeurs s'appliquent à toutes les collectes.

**Qui la voit** : **Plugins de parsing — Consulter**. Enregistrer une valeur demande **Plugins de parsing — Gérer les paramètres**.

Un panneau par plugin : son nom, sa version, sa cible, et les **Motifs** de fichiers qu'il lit. Le tableau des paramètres donne pour chacun son nom, son explication et sa valeur. Modifiez la valeur, puis **Enregistrer**. « Aucun paramètre réglable. » : le plugin n'a rien à régler.

## Profils

Un profil donne accès à des fonctions de l'application. Chaque utilisateur a un seul profil ; le profil **Administrateur** a toutes les capacités.

**Qui la voit** : **Profils — Consulter**. Créer, modifier et supprimer demandent **Profils — Modifier**.

### La liste

**Nom du profil**, nombre d'**Utilisateurs**, nombre de **Capacités**. Deux pastilles :

- **🔒 administrateur** : le profil Administrateur. Il ne se modifie pas et ne se supprime pas.
- **⭐ par défaut** : le profil donné à un compte créé lors d'une première connexion par OIDC.

Les actions : **Modifier**, **Dupliquer**, **Voir les utilisateurs** (la page Utilisateurs filtrée sur ce profil), **Définir par défaut**, **Supprimer** (après confirmation).

### Créer ou modifier un profil

**+ Nouveau profil**, ou **Modifier**.

1. **Nom du profil**, **Slug**, **Description**.
2. **Capacités** : un groupe de cases par domaine (Espaces Git, Référentiels, Cartographie, Gouvernance, Secrets…). Les cases sont indépendantes, jamais une échelle : **Consulter**, **Modifier**, et parfois des cases propres au domaine (**Publier**, **Certifier**, **Collecter**…).
3. **Créer le profil** ou **Enregistrer le profil**.

« Ce profil ne donne accès à rien. » : aucune case n'est cochée.

## Équipes

Une équipe porte un profil : ses membres en héritent les capacités, en plus de leur profil personnel.

**Qui la voit** : **Utilisateurs — Consulter**. Créer, renommer et supprimer demandent **Utilisateurs — Modifier**. Associer un profil à une équipe demande **Profils — Modifier**.

- **+ Nouvelle équipe** : un nom et un slug, puis **Créer**.
- Le tableau : **Équipe**, **Profil** (une liste, « — aucun — » par défaut), **Actions**. La pastille **OIDC** signale une équipe venue de l'annuaire.
- **Renommer** demande le nouveau nom. **Supprimer** retire l'équipe et ses rattachements, après confirmation.

## Utilisateurs

Les comptes connus de l'application, c'est-à-dire ceux qui se sont déjà connectés. Un changement vaut dès la requête suivante de la personne.

**Qui la voit** : **Utilisateurs — Consulter**. Changer un profil ou une équipe demande **Utilisateurs — Modifier**.

### Retrouver une personne

**Rechercher (nom ou email)**, **Filtrer par profil**, **Filtrer par équipe**. **Précédent** et **Suivant** parcourent les pages ; le total s'affiche à côté.

### Le tableau

| Colonne | Contenu |
|---|---|
| **Nom / email** | La personne. |
| **Compte** | **OIDC** ou **Local**. |
| **Dernière connexion** | La date. |
| **Profil** | Une liste : choisir un profil l'applique aussitôt. La pastille **📌 fixé à la main** dit que les correspondances OIDC ne remplacent pas ce profil ; **Retirer la marque** les laisse à nouveau décider. |
| **Équipe** | Les équipes de la personne, avec **OIDC** (venue de l'annuaire) ou **manuel** (la synchronisation OIDC ne la retire pas). **Retirer** l'enlève ; **Ajouter une équipe…** en ajoute une, ou **+ Créer une équipe…**. Les droits obtenus par équipe dans un espace sont rappelés dessous. |

## Profils agents

Un profil agent dit quelles primitives MCP un agent peut appeler. Il se choisit à l'émission d'une clé d'API, à la connexion d'un client (Claude…) ou pour un compagnon, jamais pour une personne. Connecté pour une personne, un agent reste toujours borné par les droits de cette personne.

**Qui la voit** : **Profils agents — Consulter**. Créer, modifier et supprimer demandent **Profils agents — Modifier**.

### La liste

**Nom**, **Primitives** (leur nombre, ou « toutes les lectures »), **Utilisé par** (clés et connexions). La pastille **livré** marque un profil fourni avec l'application. Un clic sur une ligne ouvre le profil.

Les actions : **Dupliquer**, et **Supprimer** avec confirmation sur la ligne. Un profil supprimé n'est plus proposé ; les clés et connexions révoquées qui l'ont porté le gardent dans leur historique.

### Créer ou modifier un profil agent

**+ Nouveau profil agent**, ou un clic sur une ligne.

- **Nom**, **Slug**, **Description**.
- La case **Toutes les primitives de lecture, y compris celles ajoutées plus tard**.
- **Primitives** : une case par primitive, marquée **lecture** ou **écriture**. « suppose : … » rappelle le droit que la personne doit avoir pour que la primitive fonctionne ; « agent connecté pour une personne seulement » signale une primitive inutilisable par une clé d'API.
- **Créer le profil** ou **Enregistrer**.

Un profil **livré** ne se modifie pas : il garde sa promesse (toutes les primitives de lecture). **Dupliquer** permet de l'adapter.

## Clés d'API

Une clé d'API est un compte de service : personne derrière, elle n'ouvre que la surface MCP, avec exactement les droits de son profil agent.

**Qui la voit** : **Clés d'API — Consulter**. Émettre, changer le profil et révoquer demandent **Clés d'API — Modifier**.

### Émettre une clé

1. **+ Nouvelle clé**.
2. **Libellé** : pour la reconnaître, l'outil ou l'usage qui la porte.
3. **Profil agent**. Un profil marqué « au-delà de vos droits » ne peut pas être choisi : vous ne pouvez donner à une clé que des primitives dont vous avez vous-même la capacité, sur tous les espaces. Les **Primitives accordées** s'affichent dessous.
4. **Émettre**.

La clé s'affiche **une seule fois** : copiez-la aussitôt. Perdue, elle se révoque et se réémet. **C'est noté, masquer la clé** la retire de l'écran.

> 💡 L'encadré **Brancher une clé dans un client MCP** donne l'**Adresse de la surface MCP** et la commande à lancer dans Claude Code, la clé remplacée par `<clé>`.

### La liste

**Libellé**, **Préfixe** (le début de la clé, pour la reconnaître), **Profil agent** (une liste et **Appliquer** pour le changer), **Émise** (date et auteur), **Dernier usage**, **État** (**active** ou **révoquée**).

**Révoquer** demande une confirmation : les clients qui utilisent la clé sont refusés dès leur appel suivant. C'est définitif. Une clé révoquée disparaît de la liste 24 heures plus tard.

## Compagnons

Les agents IA avec lesquels les utilisateurs peuvent converser dans un volet latéral (voir [[Compagnon|Compagnon]]). Aucun n'est proposé tant qu'il n'a pas été accepté ici ; chacun vient avec sa propre licence.

**Qui la voit** : **Compagnons — Consulter**. Régler, accepter et refuser demandent **Compagnons — Modifier**.

Un panneau par compagnon, avec la pastille **Accepté** ou **Non accepté**.

### Régler l'application OAuth

Pour GitHub Copilot, chaque utilisateur relie son propre compte GitHub par une application OAuth GitHub, à créer dans les paramètres développeur de GitHub.

1. Copiez l'**URL de retour à déclarer chez GitHub** dans le champ « Authorization callback URL » de l'application OAuth.
2. Saisissez l'**Identifiant client (Client ID)**.
3. Choisissez le **Secret client (Client secret)** parmi les secrets « Application OAuth GitHub », ou créez-le avec **+**.
4. **Enregistrer**.

Tant qu'il manque quelque chose, la liste « Pour l'accepter : » le dit.

### Accepter ou refuser

- **Accepter** : le compagnon est proposé aux utilisateurs. Enregistrez d'abord le réglage.
- **Refuser** demande une confirmation. Les conversations en cours ne peuvent plus envoyer de message ; les conversations et les liaisons de compte des utilisateurs sont conservées.

## Historique

Qui a fait quoi, quand : les réglages tenus en base (secrets, connexions, OIDC, profils, clés d'API, équipes, utilisateurs…) et la gouvernance publiée de la branche regardée.

**Qui la voit** : **Journal d'audit — Consulter**.

- Les filtres : **Type d'objet**, **Auteur**, **Du** et **Au**.
- Le tableau : **Quand**, **Qui** (« Système » pour une action de l'application elle-même), **Action**, **Objet**, **Détail**. Une ligne de gouvernance publiée porte son commit (« Git … »), avec l'auteur Git.
- **Plus ancien** charge les événements précédents.

## Licences

Ossie Studio est distribué sous licence MIT. Il embarque des composants tiers, chacun sous sa propre licence, reproduite en entier sur cette page.

**Qui la voit** : tout le monde. La page est publique : elle s'ouvre depuis le menu **Réglages**, et aussi par le lien **Licences** de l'écran de connexion, sans être connecté.

- Les images de base des conteneurs sont citées en tête.
- **Rechercher par nom ou par licence** filtre les composants. Les boutons du compteur par licence lancent la même recherche.
- Deux tableaux : **Serveur** et **Interface**. Colonnes **Composant**, **Version**, **Licence**, **Texte**. **Lire la licence** déplie le texte intégral.
- Les pastilles **licence à vérifier** et **copyleft, à examiner** signalent les licences à regarder de près.
