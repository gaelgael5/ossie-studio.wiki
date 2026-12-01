Tout ce qu'il faut pour lire et corriger un processus dans Ossie Studio — rien de plus. Le vocabulaire suit la palette « atelier » d'urban-bpmn.

> **L'idée en 30 secondes.** Un diagramme BPMN raconte **qui fait quoi, dans quel ordre**. Imaginez un jeton posé sur l'événement de début : il circule de flèche en flèche, s'arrête à chaque tâche, choisit sa route aux losanges, et le processus est fini quand il atteint un cercle épais. Si vous savez suivre le jeton du doigt, vous savez lire du BPMN.

## Les 4 familles de formes

| Forme | Famille | Ça veut dire |
|---|---|---|
| **Cercle** | Événement | Il se passe quelque chose : le processus démarre, attend, se termine. |
| **Rectangle arrondi** | Activité | Quelqu'un (ou un système) fait un travail. |
| **Losange** | Passerelle | Le chemin se sépare ou se rejoint. |
| **Flèche** | Flux | L'ordre des choses. Pleine = enchaînement ; pointillée = message ou donnée. |

## Votre palette, élément par élément

### Événements — les cercles

| Pictogramme | Élément | Usage |
|---|---|---|
| <img src="images/bpmn/evenement-debut.svg" width="56" height="44" alt="Début"> | **Début** (trait fin) | Ce qui déclenche le processus. Nommez-le comme un fait : *« Commande reçue »*. |
| <img src="images/bpmn/evenement-fin.svg" width="56" height="44" alt="Fin"> | **Fin** (trait épais) | L'état dans lequel on termine : *« Commande expédiée »*, *« Commande rejetée »*. Un processus peut avoir plusieurs fins. |
| <img src="images/bpmn/evenement-message.svg" width="56" height="44" alt="Intermédiaire message"> | **Intermédiaire message** (double cercle, enveloppe) | Le processus **attend** une réponse, un mail, un accusé avant de continuer. |
| <img src="images/bpmn/evenement-minuterie.svg" width="56" height="44" alt="Intermédiaire minuterie"> | **Intermédiaire minuterie** (horloge) | On attend un délai ou une échéance : *« 48 h sans réponse »*. |

### Activités — les rectangles arrondis

| Pictogramme | Élément | Usage |
|---|---|---|
| <img src="images/bpmn/tache.svg" width="56" height="44" alt="Tâche"> | **Tâche** | Un travail, nommé **verbe + complément** : *« Vérifier la commande »*. En atelier, c'est le bon réflexe par défaut. |
| <img src="images/bpmn/tache-utilisateur.svg" width="56" height="44" alt="Tâche utilisateur"> | **Tâche utilisateur** | Faite par une personne, dans un écran ou un outil. |
| <img src="images/bpmn/tache-service.svg" width="56" height="44" alt="Tâche service"> | **Tâche service** (engrenage) | Faite automatiquement par un système, sans intervention humaine. |
| <img src="images/bpmn/tache-manuelle.svg" width="56" height="44" alt="Tâche manuelle"> | **Tâche manuelle** (main) | Un geste physique, hors de tout système : *« Emballer le colis »*. |
| <img src="images/bpmn/sous-processus.svg" width="56" height="44" alt="Sous-processus"> | **Sous-processus** (petit +) | Un paquet d'étapes replié, détaillé ailleurs. L'arme anti-diagramme-spaghetti. |

### Passerelles — les losanges

| Pictogramme | Élément | Usage |
|---|---|---|
| <img src="images/bpmn/passerelle-exclusive.svg" width="56" height="44" alt="Passerelle exclusive"> | **Exclusive (X)** | **Un seul** chemin sort. Écrivez la question sur le losange (*« Commande valide ? »*) et la réponse sur chaque branche (*oui* / *non*). |
| <img src="images/bpmn/passerelle-parallele.svg" width="56" height="44" alt="Passerelle parallèle"> | **Parallèle (+)** | **Tous** les chemins partent en même temps (préparer le colis *et* éditer la facture). Refermez toujours avec un second « + » quand il faut tout attendre. |

### Qui fait quoi — piscines et couloirs

| Pictogramme | Élément | Usage |
|---|---|---|
| <img src="images/bpmn/piscine.svg" width="56" height="44" alt="Piscine"> | **Piscine** (pool) | Une organisation ou un système : vous, le client, « Boutique en ligne ». Ses **couloirs** (lanes) sont les rôles à l'intérieur : *Client*, *Service des ventes*. Une tâche posée dans un couloir = « c'est ce rôle qui la fait ».<br>Une piscine sans détail (bande fermée) est une « boîte noire » : on sait qu'on lui parle, pas comment elle travaille — parfait pour une application posée depuis la carto. |

### Les données — vos objets métier et datasets

| Pictogramme | Élément | Usage |
|---|---|---|
| <img src="images/bpmn/objet-de-donnees.svg" width="56" height="44" alt="Objet de données"> | **Objet de données** | Une information qui circule : la commande, la facture. |
| <img src="images/bpmn/stockage-de-donnees.svg" width="56" height="44" alt="Stockage de données"> | **Stockage de données** (cylindre) | Là où ça vit durablement : une base, un dataset. Reliez-le à une tâche en pointillé pour dire *« cette étape lit/écrit ce dataset »* — c'est exactement votre objectif de maîtrise des domaines. |
| <img src="images/bpmn/annotation.svg" width="56" height="44" alt="Annotation"> | **Annotation** | Un commentaire libre, accroché à n'importe quoi. En atelier, notez-y les doutes : *« à confirmer avec la compta »*. |

### Les trois flèches

| Pictogramme | Élément | Usage |
|---|---|---|
| <img src="images/bpmn/flux-sequence.svg" width="56" height="44" alt="Flux de séquence"> | **Flux de séquence** (pleine) | « Ensuite ». Uniquement **à l'intérieur** d'une piscine. |
| <img src="images/bpmn/flux-message.svg" width="56" height="44" alt="Flux de message"> | **Flux de message** (pointillée, pointe creuse) | Un échange **entre deux piscines** : mail, appel d'API, courrier. |
| <img src="images/bpmn/association.svg" width="56" height="44" alt="Association"> | **Association** (pointillée simple) | Relie une donnée ou une annotation à une étape. Pas de notion d'ordre. |

## L'exemple fil rouge : traiter une commande

![Exemple BPMN : traiter une commande en ligne](images/bpmn/exemple-commande.svg)

Lisez avec le jeton :

- La **Boutique en ligne** (boîte noire, rattachée à un objet de la carto) envoie un **message** qui déclenche le début « Commande passée ».
- Le **Client** confirme son adresse.
- Le **Service des ventes** vérifie la commande, en lisant le dataset **Commandes** (association pointillée).
- La passerelle **X** tranche :
  - *oui* → tâche service « Expédier » → fin « expédiée » ;
  - *non* → fin « rejetée ».

Deux couloirs = deux rôles ; deux fins = deux issues possibles.

## Les 7 règles d'or

1. Un seul début par processus, et des fins qui nomment un **état** (« Commande expédiée »), pas une action.
2. Les tâches se nomment **verbe + complément** : « Vérifier la commande », jamais « Commande » ni « Vérification ».
3. Une passerelle X porte une **question**, ses branches portent les **réponses**. Si vous ne savez pas écrire la question, l'atelier n'a pas fini de répondre.
4. Ce qu'un « + » ouvre, un « + » le referme (sinon personne ne sait quand tout est terminé).
5. **Jamais** de flèche pleine entre deux piscines : entre organisations, on s'envoie des **messages** (pointillé).
6. Décrivez le **quoi**, pas l'outil : « Vérifier la solvabilité », pas « Ouvrir l'écran 12 de l'ERP ». L'outil, c'est le rattachement à la carto qui le dit.
7. Un diagramme lisible tient en **5 à 9 éléments** par niveau. Au-delà, repliez dans un sous-processus.

## Et dans Ossie Studio, concrètement

- **La palette du milieu** dessine le squelette.
  - Glissez une forme sur le canevas, ou cliquez un élément existant et étirez depuis son menu contextuel.
  - Double-clic pour nommer.
- **La boîte à outils de gauche** pose les objets réels de votre cartographie.
  - Cliquez l'outil puis le canevas, ou **glissez-le directement**.
  - Ossie décide de la forme créée : application → piscine boîte noire, rôle → couloir, dataset → stockage.
  - L'élément est **rattaché** : la pastille bleue en haut à gauche en témoigne, son survol montre la clé.
- **Le panneau de droite** porte le nom, la documentation (notez-y le verbatim d'atelier !) et le type de tâche.
  - Le bouton **Rattacher…** lie un élément existant à un objet de la carto.
  - Sans sélection, il rattache le diagramme entier.

> ⚠️ Pour relire un processus proposé par l'IA à partir d'un atelier : suivez le jeton du début à chaque fin, et à chaque losange demandez-vous « la question et ses réponses sont-elles vraies ? ». C'est là que se cachent 80 % des erreurs de dépouillement.

Pour s'entraîner sans risque : la [page de démonstration d'urban-bpmn](https://gaelgael5.github.io/urban-bpmn/).

## Mini-glossaire FR ↔ EN

| Ici | Dans la littérature BPMN |
|---|---|
| Piscine / couloir | Pool / lane (swimlane) |
| Passerelle exclusive / parallèle | Exclusive (XOR) / parallel (AND) gateway |
| Flux de séquence / de message | Sequence flow / message flow |
| Objet / stockage de données | Data object / data store |
| Événement de début / fin / intermédiaire | Start / end / intermediate event |
| Le jeton qu'on suit du doigt | Token |
