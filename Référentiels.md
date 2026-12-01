L'écran **Référentiels** liste les référentiels de l'espace et permet d'en créer. Cette page n'en décrit que la liste ; une fois un référentiel ouvert, le bouton **Aide** mène à [[Fiche d’un référentiel|Fiche-référentiel]].

> **L'idée en 30 secondes.** Un référentiel est une **liste de valeurs de référence partagées** : les transporteurs, les niveaux de criticité, les opérateurs… Chaque valeur a une **clé** stable et des propriétés décrites par un **modèle**. Les autres objets d'Ossie (assets, objets de la cartographie) s'y réfèrent au lieu de recopier la valeur, et Ossie signale ce qui n'existe pas dans le référentiel.

## Ce que montre la liste

Chaque référentiel occupe une ligne :

| Élément | Ce qu'il dit |
|---|---|
| **Titre** (lien) | Le nom lisible du référentiel. Un clic ouvre ses valeurs. |
| Slug, sous le titre | Le nom technique, qui nomme son dossier dans le dépôt. Il ne change jamais. |
| **N valeurs** | Le nombre de valeurs enregistrées. |
| Pastille **non publié** | Le référentiel a des modifications dans votre brouillon, pas encore publiées. Les autres personnes ne les voient pas encore. |
| Pastille **interne** | Un référentiel dont l'application se sert elle-même (les icônes de la cartographie, par exemple). Le voir demande le droit « Consulter les référentiels internes », le modifier celui de « Modifier les référentiels internes ». |
| Pastille **lecture seule** | Vous le consultez sans pouvoir le modifier (vue publiée, ou droits insuffisants). |
| Crayon ✎ | Ouvre directement le **paramétrage** du référentiel (modèle, imports, historique). Visible si vous avez le droit de modifier. |

Sans référentiel ouvert, la partie droite invite à en choisir un ou à en créer un.

## Retrouver un référentiel

- **Filtrer les référentiels** : tapez une partie du titre ou du slug ; la casse et les accents sont ignorés.
- **Filtrer par tag** : apparaît dès qu'un référentiel porte un tag. Les tags sont des étiquettes libres (« entreprise », « contrainte »…) posées dans le paramétrage, onglet Modèle.
- Les deux filtres se cumulent. « Aucun référentiel ne correspond » : élargissez l'un des deux.

## Créer un référentiel

1. **+ Nouveau référentiel** (visible avec le droit de modifier).
2. Saisissez le **libellé** : le **slug** se remplit tout seul à partir du libellé. Corrigez-le si besoin avant de créer.
3. **Créer** : le référentiel est créé dans votre brouillon, vide, et s'ouvre.

> ⚠️ Le slug nomme le dossier du référentiel : il ne change plus une fois créé. Choisissez-le court et stable (`transporteurs`, pas `liste-transporteurs-2026`).

Étape suivante : décrire ses propriétés et sa clé dans le paramétrage, puis saisir ou importer les valeurs — voir [[Fiche d’un référentiel|Fiche-référentiel]].

## Brouillon et publication

Tout ce que vous faites ici s'écrit dans **votre brouillon** : rien n'est visible des autres tant que ce n'est pas publié. La pastille **non publié** vous rappelle ce qui reste à publier.
