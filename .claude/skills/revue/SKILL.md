---
name: revue
description: "Fait relire le changement par un relecteur indépendant et présente la synthèse des constats : avant le commit si le changement est critique ou complexe, en revue groupée avant le push s'il est courant. À utiliser avant de proposer un commit, à la fin d'une tâche ou d'un lot, avant un push, ou quand le propriétaire demande une revue, une relecture ou une review du changement."
---

# Revue du changement

Un changement n'est pas relu par celui qui l'a écrit : l'auteur relit ce qu'il a voulu écrire,
pas ce qui est écrit. La revue porte sur le **diff**, après la mise à jour de la documentation et les
contrôles rapides (`.claude/rules/verification-avant-commit.md`). Pour une revue de tout le code
suivie dans le temps : skill `revue-complete`, s'il est activé.

## 1. Choisir l'effort de relecture et le moment selon le risque du diff

Tout changement est relu avant d'être poussé, sauf un lockfile modifié seul. Pas d'exception pour un
correctif « évident » ou urgent : l'urgence ne baisse pas le niveau, seul ce que touche le diff le fixe. Un
diff mixte prend le niveau le plus élevé de ce qu'il touche ; un élément qui relève de deux
lignes, ou dont le classement fait douter, prend la plus élevée. Le niveau dépend du sujet, pas du
type de fichier : code, configuration, CI et scripts se classent de la même façon.

| Niveau | Ce que touche le diff |
| --- | --- |
| Critique | Contrôle d'accès, authentification et session ; argent ; secrets ; exposition, export ou suppression de données personnelles ; migrations et suppressions de données ; politique de sécurité (CSP, CORS, en-têtes) ; droits et secrets de la CI ; contrôle de sécurité désactivé ou assoupli (audit des dépendances, règle de lint, test) ; <À REMPLIR : ce qui coûte le plus cher au projet en cas d'erreur> |
| Complexe | Logique métier, concurrence et état partagé, intégrations externes ; champ personnel lu, saisi ou affiché sans changer qui le voit ; fichiers qui pilotent les agents (`AGENTS.md`, `.claude/`, une décision prise ou changée) ; <À REMPLIR> |
| Courant | Écran ou composant sans logique, styles, textes ; documentation descriptive (README, `docs/`, plan, question ouverte ajoutée) ; configuration et CI qui ne touchent aucun sujet critique |

| Niveau | Quand | Relecteur | Avec Claude Code |
| --- | --- | --- | --- |
| Critique | chaque tâche, avant son commit | le modèle le plus performant, raisonnement très élevé | sous-agent `model: "fable"`, `effort: "xhigh"` |
| Complexe | chaque tâche, avant son commit | le même, raisonnement élevé | sous-agent `model: "fable"`, `effort: "high"` |
| Courant | revue groupée, avant le push | le même, raisonnement par défaut | sous-agent `model: "fable"` |

Le raisonnement maximal (`effort: "max"`) allonge beaucoup la revue : seulement quand le
propriétaire le demande.

Le relecteur est le modèle le plus performant à tous les niveaux ; le niveau règle son effort et le
moment. Ce tableau est la seule place où un niveau rencontre un modèle. Jamais de numéro de version de
modèle, ni dans ce skill ni dans un appel : un alias de famille suit les sorties, un numéro périme.

**Lockfile** : modifié seul, il n'a pas de relecteur ; avec du code, ces vérifications s'ajoutent à
la revue. Installation propre depuis le lockfile, build, audit des dépendances
(<À REMPLIR : commandes de l'écosystème>), et chaque paquet ajouté ou changé doit être attendu.

- **Relecteur indisponible ou limite atteinte** : attendre. Si l'attente bloque le travail, un seul
  repli, annoncé au propriétaire : le modèle performant suivant (avec Claude Code, `model: "opus"`), au
  même effort.
- **Un sous-agent neuf** quand l'outil le permet. À défaut, une session neuve qui ne reçoit que la
  matière du § 2. En dernier recours, sans l'un ni l'autre et au niveau Courant seulement, l'auteur
  relit son propre diff de bout en bout, sans s'appuyer sur ce qu'il se souvient avoir fait, et
  l'annonce au propriétaire.
- Annoncer au propriétaire le niveau retenu avant de lancer la revue.

### Revue groupée du niveau Courant

Une tâche courante est commitée après les contrôles rapides et la suite complète, puis relue avec
les autres. La trace de ce qui reste à relire est dans `docs/projet/plan.md` : la cellule de statut
porte « (revue groupée à faire) », mot pour mot, que la tâche soit ✅ ou encore 🟡 avec un commit
déjà fait. Le hook `scripts/git-hooks/pre-push` refuse le push tant que cette mention existe. Un
changement hors plan se marque de même, sur une ligne du lot.

- **Quand**, à la première de ces limites : la fin du lot, cinq tâches en attente, environ 400
  lignes de diff, ou un push demandé.
- **Matière** : le diff des commits marqués et la liste des autres commits du lot. Pour les trouver :
  - commits non poussés : `git log HEAD --not --remotes` ;
  - parmi eux, ceux d'une tâche marquée (ignorer un commit qui ne fait que retirer une mention) :
    `git log HEAD --not --remotes -G'revue groupée à faire' -- docs/projet/plan.md`.
- **En plus du § 3**, le relecteur cherche ce qu'une revue par tâche ne voit pas : doublons d'une
  tâche à l'autre, deux noms pour un même concept, incohérences.
- **Un commit marqué qui touche en fait un sujet critique ou complexe** est relu à son vrai niveau.
- **Ensuite** : les corrections partent dans leurs propres commits, selon le § 4, et les mentions
  sont retirées du plan. Ni ces commits ni celui qui retire les mentions n'ouvrent une nouvelle
  revue groupée.

## 2. Lui donner la matière, pas les conclusions

Le relecteur reçoit :

- le diff (`git diff HEAD`) **et les fichiers neufs**, que `git diff` ne montre pas
  (`git ls-files --others --exclude-standard`), à lire en entier. Les fichiers concernés aussi, quand
  le contexte autour du diff compte. Au premier commit d'un dépôt, `git diff HEAD` n'existe pas :
  `diff -r <squelette> <dépôt>` donne ce qui diffère du squelette ;
- les règles du dépôt : `AGENTS.md`, `.claude/rules/`, les skills de conventions et de sécurité
  que le projet a activés ;
- la tâche : ce qui était demandé, tel que le propriétaire ou le plan l'ont écrit ;
- la sortie des contrôles rapides, pour ne pas les relancer.

Seulement les règles, skills et documents utiles à ce que touche le diff : tout donner allonge la
revue sans la rendre meilleure.

Il ne reçoit **pas** l'avis de l'auteur (« j'ai vérifié que… », « le point délicat est… ») : une
lecture orientée confirme l'hypothèse qu'on lui tend.

## 3. Ce qu'il cherche, dans cet ordre

1. **Ce qui casse la sécurité ou la production** : contrôle d'accès absent ou fait du mauvais
   côté, entrée non validée, secret ou donnée personnelle exposés, perte ou corruption de
   données, régression d'un comportement existant, cas d'erreur non traité, migration ou
   changement d'interface sans retour arrière.
2. **Les écarts aux invariants d'architecture et aux conventions** du dépôt : sens des
   dépendances, place de la logique métier, code déprécié. Et **la conception** (`conception.md`) :
   un écart à SOLID se montre par son signe concret et par le changement qu'il rendra plus cher,
   jamais par « viole SOLID » seul ; une abstraction sans besoin réel est un constat au même titre.
3. **La lisibilité** (`code-lisible.md`, `commentaires.md`) : chaque ligne ajoutée se lit-elle
   sans ouvrir une déclaration ? Chaque commentaire ajouté dit-il ce que le code ne peut pas
   dire ? Un commentaire qui paraphrase, décrit un paramètre ou raconte l'historique est un
   constat : le supprimer, ou renommer ce qu'il expliquait.
4. **Les tests** : la logique nouvelle est-elle couverte, les tests échoueraient-ils si le code
   était faux, un test a-t-il été affaibli pour passer ?
5. **La demande** : le changement fait-il ce qui était demandé, tout, et rien de plus ? Une
   règle, un écran ou un rôle a-t-il été inventé ?
6. **La documentation** : dit-elle encore vrai après ce changement ?
7. **Le reste** : simplification, duplication. Une optimisation se justifie par une mesure ; pas
   de constat « au cas où », sans mécanisme.

**Une seule passe, complète** : tous les constats d'un coup, pas les premiers trouvés. Ne pas
chercher ce qu'un outil vérifie déjà (format, types, règles de lint).

Chaque constat cite un fichier et une ligne réels, et porte une classe :

- **bloquant** : un cas concret, avec l'entrée ou l'état et le résultat faux, la faille ou la perte
  qui en sort ; ou un invariant d'architecture rompu, une demande non satisfaite ou dépassée, une
  logique nouvelle sans test ;
- **qualité** : un écart à une règle écrite du dépôt (lisibilité, commentaires, conception,
  conventions, documentation). Il cite la règle et **donne la correction** : le nom, le découpage ou
  la phrase à écrire, pour que l'auteur l'applique sans aller-retour ;
- **suggestion** : tout le reste, préférences comprises.

Un doute s'écrit comme un doute : l'auteur le vérifie dans le code, et il devient bloquant ou
disparaît avec sa raison.

## 4. Traiter chaque constat, sans ping-pong

Vérifier chaque constat dans le code avant de le croire : un relecteur se trompe aussi. Aucun ne
disparaît en silence.

| Classe | Suite |
| --- | --- |
| Bloquant | corrigé avant le commit (avant le push, en revue groupée), ou écarté avec une raison écrite que le propriétaire valide |
| Qualité | corrigé au même moment, en une fois, ou écarté avec une raison d'une ligne ; jamais relu une seconde fois |
| Suggestion | prise ou laissée par l'auteur ; ce qui mérite une tâche se propose au propriétaire |

- **Un test remplace la relecture** : un bloquant est clos quand un test échoue avant la correction
  et passe après, dans le même commit.
- **Une correction de qualité ne change pas le comportement** : les tests restent verts sans
  qu'aucune attente ne change. Y répercuter un renommage ou un déplacement est permis. Sinon, elle
  se traite comme un bloquant.
- **Seconde passe** dans deux cas seulement : une correction change la logique sans qu'un tel test la
  prouve, ou les corrections réécrivent une part importante du diff, testées ou non, car c'est là
  que de nouveaux défauts apparaissent. Une seule, limitée au diff des corrections, par **le même
  relecteur** : il a déjà le contexte (dans
  Claude Code, lui écrire par `SendMessage` plutôt que d'en lancer un neuf). Si la correction fait
  monter le niveau du diff, un relecteur neuf la relit, à l'effort du nouveau niveau.
- **Pas de troisième passe, pas de débat** : un bloquant qui reste, ou un désaccord entre l'auteur et
  le relecteur, se présente au propriétaire, qui tranche.
- La suite complète tourne une fois, après la dernière correction.
- Un constat qui revient d'une revue à l'autre se propose au propriétaire comme règle de lint ou
  test : la machine le verra avant le relecteur.

## 5. Présenter la synthèse

Avec la proposition de commit, avant l'accord du propriétaire :

```
Revue : niveau Complexe, une passe, <durée si l'outil la donne>
  1. [bloquant] src/…:42 — <constat> → corrigé, test <nom> rouge puis vert
  2. [qualité] src/…:10 — <constat, règle> → corrigé
  3. [suggestion] src/…:7 — <constat> → laissée : <raison>
Aucun bloquant ouvert. Suite complète après la dernière correction : verte.
```

Un bloquant écarté vient en tête. Au niveau Courant, la proposition de commit dit seulement :
« Revue : niveau Courant, groupée avant le push ».

« Aucun constat » est un résultat légitime ; il se dit tel quel, avec ce que le relecteur a lu.
