# Dépendances : accord préalable obligatoire

Cette règle s'applique à tout le dépôt, à chaque étape, et prime sur toute initiative d'outillage.

## Règle

**Aucune dépendance n'est installée, ni exécutée sans installation (`npx`, `uvx`, `docker run`,
script téléchargé), sans l'accord explicite du propriétaire.** Cela vaut quel que
soit le gestionnaire (npm, pip, Composer, Cargo, Go modules, Maven, NuGet, gems, paquets
système, images Docker, actions de CI), pour la production comme pour le développement, pour
l'outillage (générateurs, plugins de lint, utilitaires) comme pour les bibliothèques.

Monter une dépendance d'une version majeure, ou la remplacer par une autre, demande le même accord.

Ce qu'un outil télécharge de lui-même (images, binaires, navigateurs, greffons) est aussi une
dépendance : même accord, nommée avec sa version et sa source.

## Trois catégories

« Développement » ne veut pas dire « hors production ». Chaque dépendance est rangée selon ce
qu'elle peut toucher :

- **livrée** : embarquée dans ce que reçoivent les utilisateurs ou le serveur ;
- **fabrication** : exécutée pendant la construction du livrable (compilateur, outil de build et ses
  plugins, image de construction, action de CI). Elle a la main sur le livrable : même exigence que
  pour une dépendance livrée, même déclarée en dépendance de développement ;
- **poste** : lint, tests, serveur local ; rien de ce qu'elle produit n'est livré.

## Avant d'installer

Présenter chaque dépendance candidate, puis attendre le « oui ». **D'abord, en langage simple, à
quoi elle va servir** : ce qu'elle permet de faire concrètement dans le projet, ce qui serait
impossible ou plus coûteux sans elle, et sa catégorie. Ensuite seulement, les détails :

- nom et version exacte, vérifiée auprès du registre et non de mémoire : la dernière version à
  support long, sinon la dernière stable ; pour une image, une version fixe, jamais `latest` ;
- rôle dans le projet et où elle sera déclarée ;
- éditeur, dépôt source, licence, état de la maintenance (dernière publication, alertes ouvertes) ;
- l'arbre complet, pas la seule candidate : nombre de paquets, résultat de l'audit, dépendances de
  pair (`peerDependencies`) non optionnelles que le gestionnaire installe d'office. Il s'obtient sur
  une copie du manifeste et du fichier de verrouillage, dans un dossier jetable hors du dépôt (dans
  le `/tmp` du conteneur, quand le gestionnaire ne tourne que là), par la résolution seule, sans rien
  installer ni exécuter de script : `npm install <paquet> --package-lock-only --ignore-scripts`,
  `composer require <paquet> --no-install --no-scripts --no-plugins`… Cette résolution, avec le
  gestionnaire déjà en place, ne demande pas d'accord ;
- code exécuté à l'installation ou à la compilation (scripts d'installation, hooks, scripts de
  build), lu avant de le laisser tourner ; dire si le gestionnaire bloque ces scripts par défaut,
  et sinon comment les bloquer avec une liste nominative de paquets autorisés ;
- pourquoi elle, et quelles alternatives sont écartées, y compris « sans dépendance » ;
- si une solution « officielle » existe pour le besoin, le dire, ou dire qu'il n'en existe pas.

Regrouper les dépendances d'une même étape dans une seule demande, avec une recommandation. Les
dépendances nommées dans la demande initiale restent à confirmer, version par version, au moment
de l'étape concernée. Une dépendance acceptée s'installe avec la tâche qui s'en sert, pas en bloc
au début du projet.

## Après l'accord

- Installer en version exacte quand le gestionnaire le permet, et committer le fichier de
  verrouillage.
- Inscrire la dépendance dans `docs/technique/technologies.md`, avec sa catégorie et la raison du
  choix en une phrase. Une entrée dans `docs/projet/decisions.md` seulement si le choix remplit le
  critère de ce fichier (difficile à défaire, structurant).
- Un code d'installation, direct ou transitif, n'est autorisé qu'après lecture ; le verdict fait
  partie de la demande.
