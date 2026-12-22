# Squelette de projet pour agents de code

Point de départ d'un nouveau dépôt, quel que soit le langage ou le framework : instructions
d'agent ([`AGENTS.md`](AGENTS.md), [`CLAUDE.md`](CLAUDE.md)), règles de travail, skills et gabarits de documentation. Il ne
contient aucun code applicatif et ne suppose aucun outil hors de git : chaque projet y inscrit ses
commandes.

## Démarrer un projet

À faire en tout premier, avant d'essayer ou d'installer le moindre outil : la règle des dépendances
s'applique dès l'intégration.

1. Copier le squelette dans le nouveau dépôt, dossiers cachés compris, sans son `.git` :

   ```bash
   rsync -a --exclude .git <chemin-du-squelette>/ <nouveau-dépôt>/
   ```

   Dans un dépôt qui contient déjà des fichiers, ne rien écraser, puis lister ce qui diffère et le
   fusionner à la main ([`README.md`](README.md), [`.gitignore`](.gitignore)…) :

   ```bash
   rsync -a --ignore-existing --exclude .git <chemin-du-squelette>/ <dépôt>/
   diff -rq --exclude .git <chemin-du-squelette> <dépôt> | grep '^Files'
   ```

   Ranger les documents déjà présents (spécification, maquettes, schémas) dans [`docs/sources/`](docs/sources/).

2. Compléter [`.gitignore`](.gitignore) pour le langage et les outils du projet.
3. Remplir les champs, en commençant par [`AGENTS.md`](AGENTS.md) (§ Projet, Commandes, Architecture, Langue,
   Sources). Pour les trouver tous (ce fichier-ci en sort aussi, il est remplacé à l'étape 5) :

   ```bash
   grep -rn "À REMPLIR" --exclude-dir=.git --exclude-dir=optional .
   ```

   Un champ qui ne peut pas encore être rempli est rattaché à une tâche de
   [`docs/projet/plan.md`](docs/projet/plan.md) : aucun ne reste sans tâche.

4. Activer les skills optionnels utiles ([`optional/README.md`](optional/README.md)), puis supprimer [`optional/`](optional/) et la
   ligne d'[`AGENTS.md`](AGENTS.md) qui y renvoie.
5. Remplacer ce [`README.md`](README.md) par celui du projet, depuis son gabarit
   [`README.template.md`](README.template.md) : `mv README.template.md README.md`, puis le remplir.
6. Activer le hook qui refuse un push non relu, une fois par clone :

   ```bash
   git config core.hooksPath scripts/git-hooks
   ```

7. Committer, tâche 0.1 du plan passée à ✅ dans ce même commit. Sa revue ne porte que sur ce qui
   diffère du squelette, déjà relu.

## Contenu

| Chemin | Rôle |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | Source unique des instructions, pour les agents qui suivent la convention `AGENTS.md` : ton des réponses (« Critique franche »), projet, commandes, architecture, priorité des sources, pièges. |
| [`CLAUDE.md`](CLAUDE.md) | Une seule ligne, `@AGENTS.md` : Claude Code charge ainsi le même fichier. |
| [`.claude/settings.json`](.claude/settings.json) | Pour Claude Code : interdit la lecture des `.env` à toute profondeur (sauf `.env.example`) et retire l'attribution à une IA des commits. N'arrête ni un `grep` ni un script qui ouvre le fichier. |
| [`.claude/rules/`](.claude/rules/) | Règles que Claude Code charge à chaque session, et que les autres agents trouvent par le tableau d'[`AGENTS.md`](AGENTS.md) : code lisible, conception (SOLID, sans échafaudage), commentaires réduits au nécessaire, dépendances soumises à accord, vérification avant commit. |
| [`.claude/skills/`](.claude/skills/) | Skills actifs : `plan`, `documentation`, `revue`, `commit`. |
| [`optional/skills/`](optional/skills/) | Skills à activer selon le projet, non chargés tant qu'ils restent ici. |
| [`docs/`](docs/) | Gabarits de la documentation que le skill `documentation` tient à jour, et les documents reçus ([`docs/sources/`](docs/sources/)). |
| [`scripts/git-hooks/pre-push`](scripts/git-hooks/pre-push) | Refuse le push tant que le plan porte « revue groupée à faire ». |
| [`README.template.md`](README.template.md) | Gabarit du README du projet : introduction, prérequis, documentation. |

## Le cycle avant chaque commit

Skill `documentation` → contrôles rapides → skill `revue` → corrections → suite complète → skill
`commit`, qui propose les messages et ne commite ni ne pousse sans demande. Un changement courant
est relu plus tard, en revue groupée, toujours avant le push. L'ordre est fixé par [`.claude/rules/verification-avant-commit.md`](.claude/rules/verification-avant-commit.md), seule source.

## Ajouter une règle ou un skill

- Une consigne valable partout et à chaque session : une ligne dans [`AGENTS.md`](AGENTS.md).
- Une règle longue, ou qui ne vaut que pour une partie du code : un fichier dans
  [`.claude/rules/`](.claude/rules/), avec un champ `paths` dans son en-tête s'il faut la restreindre.
- Une procédure : un skill, `.claude/skills/<nom>/SKILL.md`, avec `name` et `description` dans
  son en-tête ; la description dit quand l'activer.

Dans les trois cas, l'ajouter au tableau « Règles et skills » d'[`AGENTS.md`](AGENTS.md) : c'est par lui que
les agents qui ne chargent pas [`.claude/`](.claude/) trouvent ces fichiers.
