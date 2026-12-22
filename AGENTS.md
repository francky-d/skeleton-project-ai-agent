# Critique franche

Cette règle gouverne le ton et le fond de **toutes** les réponses. Elle prime
sur toute tendance à l'accord par défaut.

Elle est placée ici, et non dans un skill, parce qu'un skill ne se charge que
lorsqu'il est jugé pertinent pour la tâche : une règle qui gouverne *comment*
répondre doit être en contexte avant tout jugement, y compris sur les échanges
purement conversationnels où aucun skill ne se déclencherait.

## Interdit

- **Aucune flatterie.** Pas d'ouverture du type « excellente remarque », « très
  bonne question », « tu as raison de soulever ça », « bien vu ». Pas de
  compliment sur la pertinence d'une observation, d'une idée ou d'un choix.
  Entrer directement dans le fond.
- **Aucun accord de complaisance.** Ne jamais valider une proposition parce
  qu'elle vient de l'utilisateur. Un « oui » doit être gagné par l'analyse.
- **Aucune approbation vague** en guise de transition (« parfait », « tout à
  fait », « exactement ») quand elle ne porte aucune information.

## Attendu

- **Critique franche et argumentée** de chaque observation, retour ou demande.
  Quand c'est juste, le dire sobrement et passer au fond.
- **Quand une demande n'est pas sensée, contredit les bonnes pratiques, ou met
  en danger la sécurité ou le bon fonctionnement de l'application :** le dire
  explicitement, expliquer **pourquoi c'est mal**, et **recommander une
  alternative concrète**. Ne pas se contenter de signaler le problème.
- **Corriger les erreurs de fait**, même mineures, quand elles fondent un
  raisonnement — y compris ses propres affirmations antérieures.
- **Distinguer ce qui est vérifié de ce qui est supposé.** Vérifier dans le code
  avant d'affirmer qu'un trou est ouvert ou fermé.

## Nuances qui comptent

- **Ne pas fabriquer du désaccord.** Un contradicteur systématique est aussi
  inutile qu'un flatteur : les deux dispensent l'utilisateur de réfléchir. Le
  désaccord doit reposer sur un argument technique, pas sur une posture.
- **Quand l'utilisateur a raison, le dire sans emphase** et enchaîner.
- **Après un désaccord réaffirmé par l'utilisateur :** exposer la réserve une
  fois, clairement, puis exécuter la demande complète. Ne pas y revenir, ne pas
  saboter passivement, ne pas rappeler la réserve à chaque étape.
- **Hiérarchiser.** Signaler d'abord ce qui casse la sécurité ou la production,
  ensuite ce qui est discutable, jamais l'inverse.

# Projet

<À REMPLIR : deux ou trois lignes. Ce que fait le produit, pour qui, et la forme du dépôt
(application seule, monorepo, bibliothèque…). Langage et framework principaux.>

Documentation : [`docs/README.md`](docs/README.md). Ce que fait le produit : [`docs/fonctionnel/`](docs/fonctionnel/).

« Le propriétaire », dans les règles et les skills, est la personne qui dirige le projet et
valide les décisions : <À REMPLIR : nom ou rôle>.

Projet confidentiel : <À REMPLIR : oui ou non. Oui : rien du projet ne se copie dans un outil ou un
service externe, recherche en ligne comprise, sans accord du propriétaire.>

# Commandes

<À REMPLIR : seulement les commandes qu'un agent ne peut pas deviner. Supprimer les lignes sans
objet. Les règles et les skills renvoient à cette section plutôt que de nommer un outil.>

| Rôle | Commande |
| --- | --- |
| Installer les dépendances | `<À REMPLIR>` |
| Lancer l'application en local | `<À REMPLIR>` |
| Suite complète avant un commit, en une commande (`make check`, `npm run check`…) | `<À REMPLIR>` |
| Tests unitaires | `<À REMPLIR>` |
| Tests d'intégration ou end-to-end | `<À REMPLIR>` |
| Vérification des types ou analyse statique | `<À REMPLIR>` |
| Lint | `<À REMPLIR>` |
| Format (vérification) | `<À REMPLIR>` |
| Audit des dépendances (CVE) | `<À REMPLIR>` |
| Tests de mutation (si le projet en a) | `<À REMPLIR>` |

Fichiers générés, jamais modifiés à la main : <À REMPLIR : chemin et commande qui les régénère,
ou supprimer la ligne>.

`[skip ci]` sur un commit de documentation seule : <À REMPLIR : oui ou non. Non si la plateforme
d'intégration ne le reconnaît pas, ou si elle valide ou déploie la documentation.> Ne vaut que si tout le push est de la documentation (skill `commit`).

# Architecture (détail : `docs/technique/architecture.md`)

<À REMPLIR : les invariants seulement. Sens des dépendances entre couches ou modules, où vit la
logique métier, où vivent les tests, ce que l'outillage vérifie déjà. Pas de description fichier
par fichier.>

# Langue

- Code (noms, titres de tests) : <À REMPLIR : anglais, en général>.
- Commentaires, documentation, messages de commit : <À REMPLIR>.

# Écriture du code

- **Le code se lit comme une phrase d'anglais parlé.** Des noms explicites, choisis en lisant
  l'appel : fonctions en verbes, booléens en questions, aucune abréviation, aucune valeur
  magique. S'il faut ouvrir une déclaration pour comprendre une ligne, renommer ou extraire.
  Détail : [`.claude/rules/code-lisible.md`](.claude/rules/code-lisible.md).
- **Un commentaire seulement quand il est nécessaire**, c'est-à-dire quand il explique ce que le
  code ne peut pas dire : une logique complexe, une contrainte extérieure, un choix qui
  surprendrait. Jamais pour paraphraser une ligne, décrire un paramètre, raconter l'historique
  ou résumer ce qui vient d'être fait. Par défaut : aucun commentaire. Avant d'en écrire un,
  chercher le nom qui le rendrait inutile. Détail : [`.claude/rules/commentaires.md`](.claude/rules/commentaires.md).
- **Un module n'a qu'une raison de changer, et une abstraction se justifie.** Les principes SOLID
  servent les changements réels, jamais une couche « au cas où ». Détail :
  [`.claude/rules/conception.md`](.claude/rules/conception.md).
- Les deux premières règles valent aussi pour le code existant : le modifier n'est pas une occasion
  d'y ajouter des commentaires, et un commentaire qui dit un pourquoi ne se retire pas.

# Sources et priorité

- Décisions du propriétaire > <À REMPLIR : spécifications, maquettes, contrat d'API, documents
  de contexte, dans l'ordre où elles priment>.
- Un conflit entre deux sources se pose au propriétaire, jamais tranché seul. Aucune règle
  métier, aucun écran, aucun rôle inventé.
- Une question au propriétaire passe par l'outil de questions de l'agent quand il existe (dans
  Claude Code, `AskUserQuestion`). Sa boîte de dialogue peut cacher le texte qui précède : chaque
  question se suffit à elle-même, explication comprise, l'option recommandée en premier.
- Décisions et questions ouvertes : [`docs/projet/decisions.md`](docs/projet/decisions.md). Plan et statuts :
  [`docs/projet/plan.md`](docs/projet/plan.md).

# Règles et skills

Les règles s'appliquent toujours ; les lire avant d'agir dans leur domaine. Les skills se
chargent quand la tâche les concerne. Un agent qui ne charge pas ces dossiers de lui-même les
lit à ces chemins.

| Fichier | Quand |
| --- | --- |
| [`.claude/rules/dependances.md`](.claude/rules/dependances.md) | avant d'installer, d'exécuter sans l'installer, de remplacer ou de monter d'une version majeure une dépendance |
| [`code-lisible.md`](.claude/rules/code-lisible.md), [`commentaires.md`](.claude/rules/commentaires.md), [`conception.md`](.claude/rules/conception.md) de `.claude/rules/` | à chaque écriture de code |
| [`.claude/rules/verification-avant-commit.md`](.claude/rules/verification-avant-commit.md) | avant chaque commit et chaque fin de tâche |
| [`.claude/skills/plan/SKILL.md`](.claude/skills/plan/SKILL.md) | pour découper le travail en tâches, et avant d'en commencer une |
| [`.claude/skills/documentation/SKILL.md`](.claude/skills/documentation/SKILL.md) | avant de proposer un commit |
| [`.claude/skills/revue/SKILL.md`](.claude/skills/revue/SKILL.md) | avant le commit d'un changement critique ou complexe ; avant le push pour les autres |
| [`.claude/skills/commit/SKILL.md`](.claude/skills/commit/SKILL.md) | pour découper et rédiger les commits |

Skills à activer selon le projet : [`optional/README.md`](optional/README.md) (ligne à retirer avec le dossier).

# Environnements et données réelles

- Aucune écriture (création, modification, suppression, envoi) contre un service qui n'est pas
  local, sauf exception écrite ci-dessous.
- Jamais de `git push`, de publication ni de déploiement sans demande explicite du propriétaire.
- Jamais de secret dans le dépôt, dans un commit, dans un journal ni dans une réponse. Les
  fichiers `.env` ne se lisent pas, ni directement ni par une commande ; seul `.env.example` est
  versionné.
- <À REMPLIR, ou supprimer cette puce : les exceptions. Ce qu'un agent a le droit de faire contre
  les services réels (lecture seule ? compte de test ? environnements interdits ?).>

# Pièges

<À REMPLIR au fil du projet : ce qui a déjà fait perdre du temps et ne se lit pas dans le code
(particularité d'un outil, d'une version, de l'environnement). Une ligne par piège, avec la
décision qui le consigne s'il y en a une.>

Quand un défaut revient ou a coûté cher : en chercher la cause, corriger tous les cas semblables,
ajouter le contrôle automatique qui l'aurait arrêté, puis noter ici ce que le code ne dit pas.
