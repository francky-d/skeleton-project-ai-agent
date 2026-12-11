---
name: revue
description: "Fait relire le diff en cours par un relecteur indépendant avant chaque commit et présente la synthèse des constats. À utiliser avant de proposer un commit, à la fin d'une tâche, ou quand le propriétaire demande une revue, une relecture ou une review du changement."
---

# Revue avant commit

Un changement n'est pas relu par celui qui l'a écrit : l'auteur relit ce qu'il a voulu écrire,
pas ce qui est écrit. La revue porte sur le **diff à committer**, après la mise à jour de la
documentation et la suite de vérification (`.claude/rules/verification-avant-commit.md`). Pour
une revue de tout le code suivie dans le temps : skill optionnel `revue-complete`.

## 1. Choisir le relecteur selon le risque du diff

La revue a lieu avant chaque commit, sans exception pour un correctif « évident » ni pour un
correctif urgent : l'urgence ne baisse pas le niveau, seul ce que touche le diff le fixe. Un
diff mixte prend le niveau le plus élevé de ce qu'il touche ; un lockfile modifié avec du code
garde en plus ses propres vérifications.

| Niveau | Ce que touche le diff | Relecteur |
| --- | --- | --- |
| Critique | Contrôle d'accès, authentification et session ; argent ; données personnelles et secrets ; migrations et suppressions de données ; <À REMPLIR : ce qui coûte le plus cher au projet en cas d'erreur> | le modèle le plus performant, raisonnement maximal |
| Complexe | Logique métier, concurrence et état partagé, intégrations externes ; <À REMPLIR> | un modèle performant, raisonnement élevé |
| Courant | Écran ou composant sans logique, styles, textes, documentation, configuration, CI | un modèle rapide |
| Lockfile seul | lockfile sans autre fichier | pas de relecteur : installation propre depuis le lockfile, build, audit des dépendances (<À REMPLIR : commandes de l'écosystème>), et chaque paquet ajouté ou changé doit être attendu |

Avec Claude Code : sous-agent `model: "fable"` et `effort: "max"` (critique), `model: "opus"` et
`effort: "xhigh"` (complexe), `model: "sonnet"` (courant). Relecteur critique indisponible ou
limite atteinte : repli sur celui du niveau complexe.

- Un sous-agent neuf quand l'outil le permet. À défaut, une relecture en deux temps dans la
  même session : relire le diff brut de bout en bout, sans s'appuyer sur ce dont on se souvient
  avoir fait.
- Annoncer au propriétaire le niveau retenu avant de lancer la revue.

## 2. Lui donner la matière, pas les conclusions

Le relecteur reçoit :

- le diff (`git diff`, `git diff --staged`) et les fichiers concernés, lus en entier quand le
  contexte autour du diff compte ;
- les règles du dépôt : `AGENTS.md`, `.claude/rules/`, les skills de conventions et de sécurité
  que le projet a activés ;
- la tâche : ce qui était demandé, tel que le propriétaire ou le plan l'ont écrit.

Il ne reçoit **pas** l'avis de l'auteur (« j'ai vérifié que… », « le point délicat est… ») : une
lecture orientée confirme l'hypothèse qu'on lui tend.

## 3. Ce qu'il cherche, dans cet ordre

1. **Ce qui casse la sécurité ou la production** : contrôle d'accès absent ou fait du mauvais
   côté, entrée non validée, secret ou donnée personnelle exposés, perte ou corruption de
   données, régression d'un comportement existant, cas d'erreur non traité, migration ou
   changement d'interface sans retour arrière.
2. **Les écarts aux invariants d'architecture et aux conventions** du dépôt : sens des
   dépendances, place de la logique métier, code déprécié.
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

Chaque constat cite un fichier et une ligne réels, et le mécanisme : quelle entrée, quel état,
quel résultat faux. Un doute s'écrit comme un doute, pas comme un fait.

## 4. Traiter chaque constat

- Le vérifier dans le code avant de le croire : un relecteur se trompe aussi.
- Le corriger, ou l'écarter **avec une raison écrite**. Aucun constat ne disparaît en silence.
- Après toute correction, relancer la suite complète de vérification.
- Un bug confirmé, quand il est testable, devient un test de régression dans le même commit.

## 5. Présenter la synthèse

Avec la proposition de commit, avant l'accord du propriétaire :

```
Revue :
  1. [sécurité] src/…:42 — <constat> → corrigé (<comment>)
  2. [convention] src/…:10 — <constat> → écarté : <raison>
  3. [tests] … → corrigé
Aucun constat ouvert. Suite complète relancée après corrections : verte.
```

« Aucun constat » est un résultat légitime ; il se dit tel quel, avec ce que le relecteur a lu.
