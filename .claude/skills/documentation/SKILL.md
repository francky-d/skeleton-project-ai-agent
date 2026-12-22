---
name: documentation
description: Met à jour docs/ (technique et fonctionnel), le README.md racine et AGENTS.md avant chaque commit, quand le changement touche une information documentée. À utiliser avant de proposer un commit, après un changement de dépendance, de commande, de variable d'environnement, d'architecture, de convention, de règle métier ou de statut d'une fonctionnalité, ou quand le propriétaire demande de « mettre à jour la doc », de « documenter ce changement » ou de vérifier la documentation.
---

# Tenir la documentation à jour

La documentation suit le code **dans le même commit** : on la met à jour avant de proposer le
commit, pas après. Si rien de documenté ne change, on ne touche à rien et on le dit.

Elle décrit uniquement **l'état observable** du système. Un TODO, une revue ancienne, un plan ou
un comportement qui n'existe que dans un client ne constitue pas une capacité livrée.

## 1. Lire le changement

Lancer `git status --short`, `git diff` et `git diff --cached`. Lister ce qui change réellement :
fichiers, commandes, dépendances, interfaces publiques, règles métier, écrans, statuts.

Puis poser ces questions au changement :

1. Modifie-t-il un comportement ou une capacité visible de l'utilisateur ?
2. Modifie-t-il une garantie, une condition d'accès ou un invariant ?
3. Modifie-t-il une dépendance, une frontière entre modules ou une convention ?
4. Modifie-t-il une donnée persistée (entité, relation, champ, format) ?
5. Modifie-t-il une variable d'environnement, une commande ou une procédure d'exploitation ?
6. Livre-t-il ou fait-il avancer une tâche du plan ?
7. Prend-il, applique-t-il ou ouvre-t-il une décision ?
8. A-t-il révélé un piège qu'un agent doit connaître à chaque session ?

Que des « non » : aucune documentation à mettre à jour, et la raison s'écrit dans le rapport (§ 5).

## 2. Trouver la seule place concernée

Chaque information a une place unique. Mettre à jour celle-là ; ailleurs, un lien suffit.

| Le changement touche… | Mettre à jour |
| --- | --- |
| une dépendance (ajout, retrait, version) | `docs/technique/technologies.md`, raison du choix comprise ; `docs/projet/decisions.md` seulement si le choix remplit son critère d'entrée |
| la pile : langage, runtime, front, back, tests, qualité, CI, hébergement | `docs/technique/technologies.md`, § La pile par couche |
| un prérequis, le lancement en local | le `README.md` racine ; `docs/technique/developpement.md` y renvoie |
| une commande, une variable d'environnement, une procédure | `docs/technique/developpement.md` |
| une couche, un module, un sens de dépendance, un flux, un modèle de données, un fichier généré, un niveau de test | `docs/technique/architecture.md` (diagrammes compris) |
| une convention de code, de test ou d'interface | `docs/technique/conventions.md`, ou la source qu'il cite (règles de `.claude/rules/`, skills) |
| une fonctionnalité visible : écran, règle métier, statut (prévu → en cours → disponible), question ouverte | `docs/fonctionnel/` : la section de la fonctionnalité et le tableau de `docs/fonctionnel/README.md` |
| une décision prise ou ouverte, si elle remplit le critère d'entrée du fichier | `docs/projet/decisions.md` |
| un document reçu (spécification, maquette, schéma) | `docs/sources/`, tel quel, et la liste de son `README.md` ; `AGENTS.md` (§ Sources) s'il fait foi |
| l'avancement d'une tâche du plan | `docs/projet/plan.md`, selon le skill `plan` (statut et ce qui a été livré) |
| un fait qu'un agent doit connaître à chaque session | `AGENTS.md` (voir § 4) |

Ajouter une ligne à ce tableau quand le projet crée un document d'un nouveau genre ; mettre à
jour les index (`docs/README.md`) quand un document est ajouté ou déplacé.

## 3. Écrire

- Langue : celle de `AGENTS.md` (§ Langue). Code, commandes et chemins entre backticks.
- **Chaque fichier ou dossier du dépôt cité est un lien relatif cliquable**, qui l'ouvre depuis le
  document, dans l'éditeur comme sur la forge. Depuis un document de `docs/technique/` :
  ``[`src/app.ts`](../../src/app.ts)``.
  - Le chemin du lien part du dossier du document. Un lien qui commence par `/` dépend de la
    racine que retient l'outil (le dépôt sur GitHub, l'espace de travail dans VS Code) et casse
    quand on ouvre un sous-dossier ; le chemin relatif marche partout. Le texte du lien est le
    chemin tel qu'on le lit, en backticks.
  - Un chemin qui contient des parenthèses ou des espaces s'écrit entre chevrons :
    ``[`page.tsx`](<../../app/(site)/page.tsx>)``.
  - Quand une ligne précise compte, un ancrage la vise : `#L24`, ou `#L24-L30` pour un bloc
    (``[`start()`](../../src/app.ts#L12)``). GitHub et VS Code mènent à la
    ligne ; un autre éditeur ouvre au moins le fichier. Jamais d'ancrage vers un `.md`, que
    GitHub affiche rendu, sans numéros de ligne. Un numéro de ligne ne suit pas le fichier : à
    chaque modification d'un fichier, chercher `nom-du-fichier#L` dans la documentation et
    corriger les ancrages.
  - Un nom porté par plusieurs fichiers (`package.json`, `src/index.ts`) se lie à celui dont on
    parle, chemin complet en texte du lien quand le contexte ne suffit pas à le désigner.
  - Restent en backticks sans lien : une adresse web ou une route (`/v1/users/`), une commande,
    un motif (`src/**`) ou un chemin générique qui vaut pour chaque package (« le `src/tests/` de
    chaque package »),
    un fichier qui n'est pas dans le dépôt (`.env`), et tout chemin dans un titre, un bloc de
    code ou un diagramme.
  - `AGENTS.md` suit la même règle : le propriétaire le lit aussi. Ne sont pas concernés
    `CLAUDE.md` et `.claude/` (règles et skills), qui gardent des chemins nus en backticks.
- Chaque document commence, sous son titre, par un paragraphe qui dit ce qu'il contient et
  comment il est organisé ; un nouveau document aussi, et ce paragraphe suit le contenu quand il
  change.
- Ne documenter que **ce qui existe**, au présent. Pas de section « à venir » ni « pas encore
  disponible » : ce qui est prévu s'écrit dans la tâche du plan qui le livrera. Seule exception,
  le tableau de `docs/fonctionnel/README.md`, qui liste une fonctionnalité prévue en une ligne.
- Le `README.md` racine s'adresse à qui découvre le projet : introduction, prérequis, lancement en
  local, liens. Il renvoie à `docs/projet/decisions.md` sans citer d'identifiant `D-n`.
- Dans un diagramme, ce que la source ne dit pas est marqué « hypothèse » et renvoie à la question
  ouverte qui le tranchera. Un échange entre plusieurs composants se montre par un diagramme de
  séquence Mermaid.
- Les documents de `docs/sources/` ne se modifient pas et sont exclus des formateurs.
- Vérifier chaque affirmation dans le code avant de l'écrire : la commande existe, le chemin
  existe, la version est celle du fichier de verrouillage. Ne rien supposer.
- Ne jamais recopier un paragraphe d'un document dans un autre : renvoyer par un lien.
- Documentation fonctionnelle : aucun mot technique (pas d'API, de composant, de route, de
  champ, de code d'erreur), des récits « En tant que… je veux… afin de… », la légende de statut
  du `docs/fonctionnel/README.md`, et aucune règle inventée : chaque règle vient d'une
  spécification, d'une maquette validée ou d'une décision prise.
- Les identifiants publiés (décisions `D-…`, tâches du plan) ne sont jamais renumérotés ni
  réemployés.
- Supprimer ce qui est devenu faux plutôt que l'annoter.

### Cas particulier d'un correctif

Documenter l'hypothèse fonctionnelle qui s'est révélée fausse comme une règle du présent, pas
comme le journal du correctif. Un test de régression protège cette règle ; s'il n'y en a pas, le
signaler explicitement comme une intention non protégée.

## 4. AGENTS.md : seulement l'indispensable

`AGENTS.md` est chargé à chaque session ; chaque ligne coûte du contexte et dilue les autres.

- **Garder** : commandes qu'un agent ne peut pas deviner, règles de code qui diffèrent des
  usages, consignes de test, étiquette du dépôt, décisions d'architecture propres au projet,
  particularités de l'environnement, pièges non évidents.
- **Exclure** : ce que la lecture du code révèle, les conventions standard du langage, la
  documentation détaillée (mettre un lien), ce qui change souvent, les longues explications, la
  description fichier par fichier.
- Test de chaque ligne : « La retirer ferait-elle commettre une erreur à l'agent ? » Sinon, ne
  pas l'ajouter, ou la retirer.
- Moins de 200 lignes. Une procédure va dans un skill ; une règle qui ne vaut que pour une
  partie du code va dans `.claude/rules/` avec un champ `paths`.
- Ne jamais toucher à la section « Critique franche » en tête du fichier.
- `CLAUDE.md` ne contient que l'import `@AGENTS.md` : rien ne s'y ajoute qui vaille pour tous
  les agents.
- Pas d'emphase sur plusieurs lignes : elle ne marche que si elle est rare.

## 5. Vérifier et rapporter

- Liens relatifs valides : chaque lien mène à un fichier ou un dossier qui existe, et chaque
  ancrage de ligne vise encore l'endroit dont parle le texte.
- Aucun chemin du dépôt cité sans lien dans un document lu par une personne, hors des exceptions
  du § 3. Se relit à chaque document écrit, pas seulement au moment du commit.
- Les liens cassés se cherchent par un contrôle automatique de la suite de vérification, quand le
  projet en a un ; dès qu'il a du code, en proposer un.
- L'en-tête `description` d'un skill ou d'une règle modifiés dit encore vrai.
- Diagrammes confrontés au code qu'ils décrivent.
- Dans le message qui propose le commit, une ligne : « Documentation : … mise à jour » avec les
  fichiers et ce qui change dans chacun, ou « Documentation : aucun changement nécessaire » avec
  la raison précise.
- Les fichiers de documentation modifiés partent dans le commit du code qu'ils décrivent (skill
  `commit`), jamais dans un commit ultérieur.
