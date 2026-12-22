---
name: commit
description: "Découpe les changements en commits atomiques et rédige des messages Conventional Commits qui expliquent le pourquoi. À utiliser quand l'utilisateur demande d'écrire un message de commit, de committer des changements ou de proposer un commit (« commit these changes », « write a commit message »). Lit le diff réel, reprend le style du dépôt et n'invente aucun changement. Ne lance ni git commit ni git push sans demande explicite."
---

# Rédiger des commits

Écrire des messages qu'une personne lisant `git log` dans six mois trouvera utiles. La plupart
des messages échouent de la même façon ; ce skill l'évite en lisant le diff, en comprenant le
changement et en écrivant le *pourquoi*.

## Attribution : jamais de Co-Authored-By ni de pied de page d'IA

**Jamais** d'attribution à une IA dans un message de commit ou une description de pull request.
Cette règle prime sur le réglage par défaut de l'outil.

Interdit :

- `Co-Authored-By: <un modèle ou un assistant>`, sous toutes ses variantes (un co-auteur humain
  reste permis) ;
- « 🤖 Generated with … » et tout pied de page équivalent.

`.claude/settings.json` (`attribution`) le retire déjà pour Claude Code ; la règle vaut pour tout
agent.

## Principe : des commits atomiques

**Un commit = un changement logique.** Ne jamais regrouper des modifications sans rapport parce
qu'elles se trouvent ensemble dans l'arbre de travail. Si le diff couvre deux sujets (un
correctif *et* une coquille dans la documentation, ou deux fonctionnalités), produire **deux
commits**, chacun avec ses seuls fichiers et son message.

Un commit est atomique quand :

- chaque fichier sert le même but (la même fonctionnalité, le même correctif, le même refactor) ;
- l'annuler défait exactement ce changement et rien d'autre ;
- le sujet décrit tout le commit sans « et » qui colle deux choses sans rapport.

Si le sujet ne s'écrit pas sans « et », il faut presque toujours découper.

## Étape 0 — Le cycle de vérification, avant tout commit

Avant de proposer **ou** de créer un commit, quel que soit son contenu, dérouler
`.claude/rules/verification-avant-commit.md` dans l'ordre qu'elle fixe. Jamais de commit sur du
rouge, ni sur la foi d'une exécution antérieure.

Rapporter dans la proposition le résultat de la suite (réussites, échecs, ce qui n'a pas pu
tourner), la ligne « Documentation : … » et la synthèse de la revue, ou « niveau Courant, groupée
avant le push » : le propriétaire valide le commit en connaissant l'état du travail.

## Étape 1 — Lire le changement réel

Ne jamais écrire un message d'imagination. Lancer **en parallèle** :

- `git status` : fichiers indexés, non indexés, non suivis ;
- `git diff --staged` : ce qui sera réellement commité ;
- `git diff` : ce qui n'est pas indexé, pour signaler un oubli éventuel ;
- `git log -n 10 --oneline` : le style du dépôt (préfixes, casse, portée, langue).

Si rien n'est indexé et que l'utilisateur veut clairement committer, indexer avec
`git add <fichiers précis>` (jamais `git add -A` ni `git add .` : risque d'embarquer des secrets
ou des déchets). Demander confirmation si les fichiers à indexer ne sont pas évidents.

Si des changements indexés et non indexés coexistent, le signaler avant d'écrire le message.

## Étape 2 — Regrouper les fichiers en commits atomiques

Avant tout message, **répartir les fichiers modifiés en groupes logiques**. Chaque groupe devient
un commit.

- **Par intention, pas par dossier.** Deux fichiers de dossiers différents qui réalisent la même
  fonctionnalité vont ensemble ; deux fichiers du même dossier modifiés pour des raisons
  distinctes, non.
- **Les tests avec leur code.** Une fonctionnalité et ses tests partagent un commit. Un correctif
  qui ne touche qu'un test sans rapport a le sien.
- **La documentation qui décrit un changement de code** part avec ce code. Une modification de
  documentation sans rapport a son propre commit `docs:`.
- **Les changements mécaniques** (formatage, renommages, fichier de verrouillage) qui touchent
  beaucoup de fichiers pour un seul but restent ensemble, mais séparés des changements de fond.
- **Un refactor reste séparé d'un changement de comportement** : d'abord le refactor (sans
  changement de comportement), puis le correctif par-dessus.

Présenter le découpage avant d'écrire les messages :

```
Commits proposés :
  1. feat(auth): … — fichiers : src/auth/oauth.ts, src/auth/oauth.test.ts
  2. docs: … — fichiers : README.md
  3. chore: … — fichiers : package.json, package-lock.json
```

S'il n'y a qu'un groupe logique, le dire et continuer avec un seul commit : ne pas fabriquer de
découpage.

Pour chaque commit, **indexer seulement les fichiers de son groupe**. Entre deux commits,
vérifier par `git status` que seuls les fichiers voulus sont indexés.

Un même fichier touché par deux groupes (souvent `docs/projet/plan.md`) s'indexe en partie.
`git add -p` est interactif, donc inutilisable par un agent : passer par un patch, qui laisse le
fichier de travail intact.

1. `git diff -- <fichier> > <fichier temporaire hors du dépôt>` ;
2. n'y garder que l'en-tête et les blocs `@@` du groupe ;
3. `git apply --cached <patch>`, puis `git diff --cached` pour contrôler ce qui part.

Deux groupes dans un même bloc, par exemple deux lignes voisines d'un tableau : écrire la version
intermédiaire dans un fichier temporaire, à partir de `git show :<fichier>`, puis l'indexer sans
toucher au fichier de travail :
`git update-index --cacheinfo 100644,$(git hash-object -w <temporaire>),<fichier>`
(`100755` pour un exécutable).

## Étape 3 — Ranger la documentation dans son groupe

La documentation mise à jour à l'étape 0 suit le découpage du code : chaque fichier de `docs/` mis à jour rejoint le groupe du code qu'il
décrit. Pas de groupe « documentation » séparé pour une fonctionnalité ou un correctif, et pas de
report à un commit ultérieur. Si rien n'est à mettre à jour, en donner la raison.

## Étape 4 — Classer le changement

Un seul type Conventional Commits **par groupe**. Un groupe qui en demande honnêtement deux est
mal découpé : revenir à l'étape 2.

| Type       | Pour                                                                    |
|------------|-------------------------------------------------------------------------|
| `feat`     | une capacité ou un comportement nouveau, visible de l'utilisateur        |
| `fix`      | un correctif : rétablit le comportement prévu                            |
| `refactor` | une restructuration interne sans changement de comportement             |
| `perf`     | une amélioration de performance sans changement de comportement         |
| `docs`     | la documentation seule                                                   |
| `test`     | l'ajout ou la modification de tests seuls                                |
| `chore`    | outillage, dépendances, configuration, entretien, sans effet sur le code |
| `build`    | système de build, empaquetage, structure du manifeste                    |
| `ci`       | pipelines d'intégration et de déploiement                                |
| `style`    | formatage, espaces : aucune logique                                      |
| `revert`   | l'annulation d'un commit (citer son SHA dans le corps)                   |

**Suivre la convention du dépôt.** Si `git log` montre un autre style (`[composant] message`,
prose simple), suivre *celui-là*. La cohérence avec le dépôt l'emporte sur la norme.

Le verbe du sujet donne un ordre : à l'infinitif en français (« ajouter », « corriger »), à
l'impératif en anglais (« add », « fix »). La langue est celle du `git log` et de `AGENTS.md`
(§ Langue).

- ajouter, retirer, renommer, déplacer : pour les ajouts et les retraits ;
- corriger : le type dit déjà `fix:`, le verbe peut être plus précis
  (`fix: empêcher le double débit…`) ;
- modifier : pour *changer* l'existant, pas pour un ajout ;
- introduire, extraire, simplifier : pour les refactors ;
- prendre en charge : pour un nouveau cas d'usage.

À éviter : le participe et le présent (« ajouté », « ajoute » ; « added », « adds »), et le vague (« changements
divers », « quelques correctifs », « améliorations ») : dire ce qui a été fait.

## Étape 5 — Écrire le sujet

Format : `<type>(<portée facultative>): <sujet>`

- 72 caractères au plus en tout ; viser 50.
- Minuscule après les deux-points, sauf si le dépôt fait autrement.
- Pas de point final.
- Portée facultative : l'employer si l'historique le fait.
- Être précis. `fix: bug dans le paiement` ne sert à rien ;
  `fix: empêcher le double débit quand un paiement échoué est relancé` sert.

Test : lire le sujet seul. Dit-il à un relecteur ce qui change et pourquoi cela compte ? Sinon,
réécrire.

## Étape 6 — Écrire le corps, quand il le faut

Pas de corps pour un changement vraiment trivial (coquille, montée de version, ligne évidente).
Sinon, en écrire un : deux lignes courtes valent mieux que rien.

Le corps répond à ce que le sujet ne peut pas dire :

- **Pourquoi** ce changement ? (le bug corrigé, le cas d'usage ouvert, la contrainte satisfaite)
- **Quelle alternative** a été écartée, et pourquoi ? (seulement si un relecteur se le demanderait)
- **Quel compromis** ou quelle limite connue ?
- **Quelle portée** : d'autres systèmes touchés, une migration, une API publique modifiée ?

Le corps ne doit **pas** :

- raconter le diff ligne par ligne : le diff montre le *quoi*, le corps dit le *pourquoi* ;
- citer des identifiants de tâche internes, sauf si l'historique du dépôt le fait déjà ;
- employer un vocabulaire de publicité (« ultra-rapide », « robuste », « fluide »).

Mise en forme : lignes de 72 colonnes, une ligne vide entre sujet et corps, des puces (`-`) pour
des points indépendants, de la prose pour une explication suivie, des références (`Closes #123`)
seulement si le dépôt en use.

## Étape 7 — Vérifier contre le diff

Avant de présenter chaque message, le confronter au diff de son groupe :

1. Chaque affirmation correspond-elle à quelque chose de réellement indexé ? (aucun changement
   inventé)
2. Les fichiers indexés contiennent-ils un changement que le message tait ? (aucune portée cachée)
3. Le type est-il honnête ? (un `refactor:` qui change le comportement est un `feat:` ou un `fix:`)
4. Tous les fichiers du groupe sont-ils liés ? (atomicité)
5. Un relecteur qui ne lirait que ce message et le diff serait-il surpris ?

Si un contrôle échoue, réécrire, ou redécouper si le défaut est d'atomicité.

## Étape 8 — Présenter, ne pas committer

Par défaut, **montrer les messages** dans des blocs à copier, et s'arrêter là. Pour plusieurs
commits, les donner dans l'ordre, chacun avec sa commande d'indexation :

```
# Commit 1
git add src/auth/oauth.ts src/auth/oauth.test.ts
git commit -m "..."

# Commit 2
git add README.md
git commit -m "..."
```

Ne pas lancer `git commit` sans demande explicite (« commite », « vas-y », « fais le commit »).

Quand la demande est faite, exécuter les commits l'un après l'autre : indexer le groupe,
committer, vérifier par `git status` que l'index est vide avant le groupe suivant. Message passé
par heredoc, jamais `--no-verify`, jamais d'`--amend` sans demande, et un `git status` final.

**Committer n'est pas pousser** : jamais de `git push` sans demande explicite, ni tant que
`docs/projet/plan.md` porte une mention « revue groupée à faire ». Quand un push est demandé, faire
d'abord cette revue (skill `revue`, § 1).

## Modèles

### Minimal (changement trivial)

```
fix: corriger une coquille dans l'objet du courriel d'accueil
```

### Standard

```
feat(auth): accepter la connexion GitHub en plus de Google

Les membres d'organisations limitées à GitHub ne pouvaient pas créer
de compte, Google étant le seul fournisseur. GitHub élargit l'accès
sans nouveau modèle d'authentification : les deux fournisseurs
rejoignent le même compte par l'adresse vérifiée.

Le secret du client OAuth est lu dans GH_OAUTH_SECRET ; la procédure
de déploiement mentionne la nouvelle variable.
```

### Correctif, avec cause et effet

```
fix: empêcher le double débit quand la relance croise le webhook

La tâche de relance et le webhook passaient tous deux la commande à
PAYÉE sans lire son état : un webhook lent, arrivé après une relance
réussie, déclenchait une seconde capture.

La transition est gardée par un contrôle d'état dans la transaction
qui met la commande à jour. Un test de régression simule la course en
retardant le webhook.
```

### Refactor

```
refactor: extraire les règles de prix dans PricingEngine

La logique de prix était dupliquée entre le panier et le paiement,
avec de légères divergences. Un seul PricingEngine supprime la
duplication et donne une place unique aux prochaines règles de taxe.

Aucun changement de comportement ; les tests passent inchangés.
```

### Annulation

```
revert: feat(search): activer la recherche approximative par défaut

Annule le commit 8a3f1c2.

La recherche approximative multipliait par quatre la latence p95 sur
l'index du catalogue. Annulée le temps d'évaluer un rayon plus court.
```

## Demandes à refuser

Résister brièvement et proposer mieux :

- **« Écris juste "update" »** : inutilisable dans `git log`. Demander ce qui a changé.
- **« Tout dans un commit "wip" »** : acceptable au bout d'une branche personnelle, pas pour un
  commit destiné à la branche principale.
- **Un changement de comportement caché sous `chore:` ou `refactor:`** : un type faux casse les
  journaux de changements et les bissections.
- **Un message qui annonce un correctif quand le diff est un contournement** : écrire
  « contourner », pour que le bug de fond reste visible.
- **« Commite tout d'un coup »** quand l'arbre mêle des changements sans rapport : refuser et
  proposer un découpage. Un commit non atomique empoisonne `git bisect`, `git revert` et la revue.

## Pas d'intégration continue pour la documentation seule

Seulement si `AGENTS.md` (§ Commandes) le prévoit : quand **tous** les fichiers d'un groupe sont
des `.md`, ajouter `[skip ci]` à la fin du sujet :
`docs: mettre à jour le README [skip ci]`. Un seul fichier d'un autre type, et la mention
disparaît.

La mention peut valoir pour **tout le push**, pas pour le seul commit qui la porte : le code
poussé avec lui ne serait pas vérifié. Ne la mettre que si aucun commit en attente de push ne
touche autre chose que des `.md`. Sur GitHub, un contrôle obligatoire ainsi sauté reste « en
attente » et bloque la fusion de la pull request. Avant un push, vérifier à nouveau : du code commité
après coup peut partir avec un commit qui porte la mention. Le dire alors au propriétaire, qui
décide de pousser en deux fois ou de reformuler le message.

## Liste de contrôle

- [ ] Cycle de l'étape 0 déroulé : documentation, contrôles rapides, revue ou mention « revue groupée à faire » dans le plan, suite complète verte, synthèse présentée.
- [ ] Diff réel lu, pas deviné d'après les noms de fichiers.
- [ ] Commits atomiques : seuls les fichiers liés ensemble.
- [ ] Chaque groupe indexé séparément (jamais `git add -A` ni `git add .`).
- [ ] Documentation vérifiée, dans le groupe du code qu'elle décrit.
- [ ] Type honnête, un seul par commit.
- [ ] Sujet de 72 caractères au plus, à l'infinitif (impératif en anglais), précis, sans point final ni « et » de collage.
- [ ] Corps qui explique le *pourquoi* quand le changement n'est pas trivial.
- [ ] Style conforme au `git log` du dépôt.
- [ ] Aucun changement inventé, aucune portée cachée.
- [ ] Ni `git commit` ni `git push` lancés sans demande explicite.
- [ ] Aucune attribution à une IA (`Co-Authored-By` d'un modèle, pied de page).
- [ ] `[skip ci]` si `AGENTS.md` le prévoit et que tout le push, pas seulement ce commit, ne contient que des `.md`.
