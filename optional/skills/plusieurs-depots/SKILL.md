---
name: plusieurs-depots
description: "Règles d'un produit réparti sur plusieurs dépôts (front et API séparés, bibliothèque partagée) : où vit la documentation commune, qui numérote les décisions, comment garder un contrat sans code partagé, comment figer un dépôt. À activer quand le produit a plus d'un dépôt, et à suivre au moment de scinder un dépôt, d'écrire une décision commune ou de changer le contrat."
---

# Un produit, plusieurs dépôts

Chaque dépôt garde ses règles, son plan et sa documentation technique. Ce qui vaut pour tous a une
seule place, sinon les copies divergent.

- Dépôt de référence : `<À REMPLIR : nom et adresse>`
- Autres dépôts, avec leur préfixe de décision : `<À REMPLIR : par exemple API (API), front (WEB)>`

## 1. Documentation commune

La documentation fonctionnelle, les documents sources et les décisions communes vivent dans le
dépôt de référence. Les autres y renvoient par une adresse complète, sans rien recopier.

## 2. Numéros de décision

Un numéro n'est attribué que par un seul dépôt. Les décisions communes sont des `D-n`, écrites dans
le dépôt de référence ; celles d'un seul dépôt portent son préfixe (`WEB-D-4`). Les numéros publiés
avant la séparation restent au dépôt de référence, et les nouveaux suivent la règle. Des `D-n` nés
dans deux dépôts distincts gardent leur numéro chez eux ; ailleurs, ils se citent avec le préfixe
(`WEB-D-4`, `API-D-4`), et les décisions propres à ce dépôt poursuivent sa numérotation : après D-4,
`WEB-D-5`.

## 3. Contrat sans code partagé

Le contrat (schéma d'API, exemples de requêtes et de réponses qui servent de vecteurs de test) est
écrit dans le dépôt qui l'expose. L'autre le lit **à une version fixée** (étiquette ou SHA de
commit), jamais à la tête d'une branche, et un test d'alignement échoue quand il en diverge. Monter
cette version est une tâche du plan, avec son commit.

Un changement incompatible se fait en deux temps : le serveur accepte l'ancien et le nouveau, le
client passe au nouveau, puis l'ancien est retiré.

## 4. Figer un dépôt

Un dépôt remplacé reste lisible, mais ne reçoit plus de travail. En tête de son `README.md` et de son
`AGENTS.md` :

```markdown
> **Dépôt figé le <AAAA-MM-JJ>.** Remplacé par <adresse>. Aucune modification ici, hors <exception,
> ou « aucune »>. Dernier commit de référence : `<sha>`.
```

Un agent qui lit cet avertissement s'arrête et le dit au propriétaire avant toute modification.
L'archiver sur la forge rend la règle effective ; c'est au propriétaire de le faire.
