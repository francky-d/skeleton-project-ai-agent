# Conception : SOLID, sans échafaudage

Cette règle s'applique à tout code nouveau ou modifié, en objets comme en fonctions. Elle va avec
`code-lisible.md` : l'une dit comment une ligne se lit, l'autre comment le code se découpe.

Le but est qu'un changement probable touche peu d'endroits. Les principes SOLID y servent ; ils ne
sont pas une fin, et une abstraction qui ne facilite aucun changement réel est un défaut.

## Les cinq principes

| Principe | Ce qu'on attend | Signe d'un écart |
| --- | --- | --- |
| **S**, responsabilité unique | un module, une classe ou une fonction n'a qu'une raison de changer | un nom en « et », `Manager`, `Utils` ; règle métier, accès aux données et présentation dans le même corps |
| **O**, ouvert à l'ajout | un cas de plus s'ajoute à un seul endroit | la même suite de `if` ou de `switch` sur un type, recopiée dans plusieurs fichiers |
| **L**, substitution | une implémentation tient toutes les promesses de son contrat : mêmes entrées admises, mêmes erreurs | un `instanceof` chez l'appelant ; une méthode qui lève « non pris en charge » ; une doublure de test plus permissive que la vraie |
| **I**, contrats étroits | on ne dépend que de ce qu'on utilise | une doublure obligée d'écrire des méthodes inutiles ; un objet entier passé pour un seul champ (sauf à un prédicat du métier, qui reçoit son entité) |
| **D**, dépendances reçues | la logique métier dépend d'un contrat écrit dans ses termes, et reçoit ce dont elle a besoin (service extérieur, horloge, configuration) | un client HTTP construit dans une règle métier ; un test qui doit joindre le réseau |

## Ce qui prime sur les principes

- **Une interface se justifie** par deux implémentations réelles, par une frontière avec un service
  extérieur (la doublure de test compte alors comme la seconde), ou par l'architecture du projet.
  Sinon, la classe ou la fonction concrète suffit.
- **Rien « au cas où »** : pas de paramètre, de couche, de fabrique ni de point d'extension pour un
  besoin que personne n'a demandé.
- **Une règle métier n'a qu'un corps**, dès la première répétition. Pour le reste, deux passages qui
  se ressemblent ne sont pas un doublon tant qu'ils changent pour des raisons différentes.
- **Un `switch` exhaustif, écrit une fois et vérifié par l'outillage, est ouvert à l'ajout** : pas
  besoin d'une hiérarchie de classes pour le remplacer.
- **Les usages du langage et du framework priment** : on ne les cache pas derrière une couche pour
  la seule pureté du découpage.
- **Le code existant** ne se restructure pas au passage : un refactor est sa propre tâche.

## Dans ce dépôt

<À REMPLIR : où vivent les contrats et leurs implémentations, qui les assemble, ce que l'outillage
vérifie déjà. Ou supprimer cette section.>

## Test

Nommer le prochain changement probable, puis compter les fichiers qu'il toucherait. Beaucoup pour
une seule raison : découper autrement. Un seul, mais il faut traverser trois couches pour le
trouver : en retirer.
