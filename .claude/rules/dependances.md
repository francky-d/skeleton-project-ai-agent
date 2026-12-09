# Dépendances : accord préalable obligatoire

Cette règle s'applique à tout le dépôt, à chaque étape, et prime sur toute initiative d'outillage.

## Règle

**Aucune dépendance n'est installée, ni exécutée sans installation (`npx`, `uvx`, `docker run`,
script téléchargé), sans l'accord explicite du propriétaire.** Cela vaut quel que
soit le gestionnaire (npm, pip, Composer, Cargo, Go modules, Maven, NuGet, gems, paquets
système, images Docker, actions de CI), pour la production comme pour le développement, pour
l'outillage (générateurs, plugins de lint, utilitaires) comme pour les bibliothèques.

Monter une dépendance d'une version majeure, ou la remplacer par une autre, demande le même accord.

## Avant d'installer

Présenter chaque dépendance candidate, puis attendre le « oui ». **D'abord, en langage simple, à
quoi elle va servir** : ce qu'elle permet de faire concrètement dans le projet, ce qui serait
impossible ou plus coûteux sans elle, et si elle part en production ou ne sert qu'au
développement. Ensuite seulement, les détails :

- nom et version exacte, vérifiée auprès du registre et non de mémoire ;
- rôle dans le projet et où elle sera déclarée ;
- éditeur, dépôt source, licence, état de la maintenance (dernière publication, alertes
  ouvertes), nombre de dépendances transitives ;
- code exécuté à l'installation ou à la compilation (scripts d'installation, hooks, scripts de
  build), lu avant de le laisser tourner ;
- pourquoi elle, et quelles alternatives sont écartées, y compris « sans dépendance » ;
- si une solution « officielle » existe pour le besoin, le dire, ou dire qu'il n'en existe pas.

Regrouper les dépendances d'une même étape dans une seule demande, avec une recommandation. Les
dépendances nommées dans la demande initiale restent à confirmer, version par version, au moment
de l'étape concernée.

## Après l'accord

- Installer en version exacte quand le gestionnaire le permet, et committer le fichier de
  verrouillage.
- Consigner le choix et son comparatif dans `docs/projet/decisions.md`, et la dépendance dans
  `docs/technique/technologies.md`.
- Un code d'installation, direct ou transitif, n'est autorisé qu'après lecture ; le verdict fait
  partie de la demande.
