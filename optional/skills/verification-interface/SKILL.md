---
name: verification-interface
description: "Vérifie dans un vrai navigateur ou un vrai appareil chaque écran créé ou modifié, avant de le déclarer terminé : largeurs visées, langues, console, parcours complet, comparaison à la maquette. À activer dans un projet qui a une interface graphique, avant chaque commit qui touche un écran."
---

# Vérifier une interface

Des tests verts ne disent pas qu'un écran est juste. Chaque écran créé ou modifié est regardé et
manipulé avant d'être déclaré terminé, sur la version que les utilisateurs recevront.

## Réglages du projet

- Largeurs ou appareils visés : `<À REMPLIR : par exemple téléphone, tablette, ordinateur, avec leurs largeurs>`
- Langues : `<À REMPLIR>`
- Commande qui lance la version à vérifier (build de production de préférence, sur un port que
  les tests n'occupent pas) : `<À REMPLIR>`
- Outil de pilotage (navigateur automatisé, simulateur) : `<À REMPLIR>`
- Référence visuelle (maquettes, système de design) et où la lire : `<À REMPLIR, ou « aucune »>`

## Pour chaque écran touché

1. **Chaque largeur visée** : rien ne déborde, rien ne se chevauche, aucun défilement horizontal
   imprévu, texte lisible.
2. **Chaque langue** : aucun libellé manquant ou tronqué, aucune clé de traduction affichée.
3. **Console et réseau** : aucune erreur, aucun avertissement nouveau, aucune requête en échec.
4. **Parcours complet** : ouvrir et fermer les dialogues et les menus, envoyer les formulaires
   (cas valide et cas d'erreur), faire défiler, revenir en arrière, recharger.
5. **États** : vide, chargement, erreur, liste longue, contenu très long ; survol, focus,
   désactivé.
6. **Clavier et lecteur d'écran** : tout s'atteint et s'active au clavier, le focus est visible
   et dans un ordre logique, chaque contrôle a un nom, les contrastes tiennent.
7. **Comparaison à la référence** : écart relevé un par un. Un écart n'est ni corrigé ni accepté
   en silence : il se corrige, ou se consigne avec la décision qui l'admet. Un conflit entre deux
   sources se pose au propriétaire.

## Règles

- Vérifier ce qui tourne réellement, pas ce que le code laisse supposer. Ce qui n'a pas pu être
  exercé (service indisponible, appareil absent) s'écrit comme non vérifié.
- Aucune écriture contre un service réel pendant la vérification (`AGENTS.md`, § Environnements).
- Les captures et fichiers de travail de l'outil de pilotage ne sont jamais commités.

## Rapport

Une ligne par écran : largeurs et langues vérifiées, parcours exercés, écarts et suite donnée, ce
qui n'a pas pu l'être.
