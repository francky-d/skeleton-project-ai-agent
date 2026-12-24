# Vérification avant chaque commit, revue selon le risque

Ces règles s'appliquent à chaque commit et à chaque fin de tâche, sans exception. Elles
complètent le skill `commit`. Les commandes sont celles de `AGENTS.md` (§ Commandes) ; une ligne
qui n'y figure pas est sans objet pour ce projet, et on le dit dans le rapport ; une ligne que
le projet n'a pas encore remplie se demande au propriétaire, elle ne se devine pas. Exception :
tant que le dépôt n'a pas de code applicatif et qu'aucune commande n'est définie, il n'y a pas de
suite à lancer ; le rapport le dit.

## Ordre

1. documentation (§ 2) ;
2. contrôles rapides et relecture par l'auteur (ci-dessous) ;
3. revue indépendante (§ 3), aux niveaux Critique et Complexe ; au niveau Courant, elle est
   groupée et se fait avant le push ;
4. corrections ;
5. suite complète (§ 1), **une seule fois**, sur le code tel qu'il sera commité ;
6. commit (skill `commit`), sur demande du propriétaire.

### Contrôles rapides et relecture par l'auteur

Ce qu'une machine ou l'auteur peuvent voir n'attend pas le relecteur :

- format, lint, types ou analyse statique, et les tests des fichiers touchés. Rien ne part en revue
  sur du rouge. Au niveau Courant, sans revue entre les deux, ils se confondent avec la suite
  complète ;
- l'auteur relit son diff ligne à ligne contre `code-lisible.md`, `commentaires.md` et
  `conception.md`, et corrige. Cette lecture allège la revue ; elle ne la remplace pas.

## 1. Suite complète, juste avant le commit

Immédiatement avant de proposer ou de faire un commit, et avant de déclarer une tâche terminée,
lancer et rapporter :

- les tests unitaires ;
- les tests d'intégration ou end-to-end, dès qu'ils existent ; tant qu'ils n'existent pas, le
  dire explicitement ;
- la vérification des types ou l'analyse statique, le lint, la vérification du format ;
- les fichiers générés : à jour par rapport à leur source ;
- l'audit des dépendances, quand la tâche en ajoute, en retire ou en monte une ;
- aucun code déprécié : ni méthode, ni fonction, ni type, ni option de configuration ou de ligne
  de commande, ni dépendance marqués dépréciés. Lire les avertissements de dépréciation de la
  compilation, des tests et du gestionnaire de dépendances, et la documentation de la version
  installée avant d'écrire du code. Une API dépréciée se remplace par celle que sa documentation
  indique, jamais par une désactivation de la règle qui la signale ;
- les tests de mutation, si le projet en a, sur la logique que la tâche crée ou modifie : chaque
  mutant survivant d'un fichier touché est tué par un test, ou écarté avec sa raison dans la
  synthèse ;
- ce qui se voit ou s'exécute (écran, commande, point d'entrée d'API) : exercé réellement, pas
  seulement couvert par les tests. Une interface se vérifie aux largeurs que le projet vise,
  dans chaque langue, console sans erreur, parcours complet (skill optionnel
  `verification-interface`).

Ne jamais committer sur la foi d'une exécution antérieure, contrôles rapides compris : les fichiers
bougent entre la dernière vérification et le commit. Un échec bloque le commit ; il est signalé tel quel, avec sa
sortie. Jamais de test désactivé, supprimé ou isolé pour passer, jamais de seuil abaissé, jamais
de contournement des hooks (`--no-verify`).

Un test qui échoue : corriger le code s'il révèle une régression ; corriger le test seulement
s'il est lui-même faux, et dire lequel des deux dans le rapport.

### Un garde-fou se voit échouer

Un test ou une règle d'outillage qui protège un invariant de sécurité ou d'architecture est vu en
échec au moins une fois. Les tests de mutation le font ; sans eux, casser le code exprès :

1. **témoin** : lancer la commande sur le code sain ; elle doit être verte, sinon l'essai ne prouve
   rien ;
2. casser ou retirer ce que le test protège, et relancer : l'erreur compte comme détectée si **ce
   test** échoue pour cette raison, pas si la commande échoue ;
3. restaurer, relancer, et vérifier par `git diff` qu'il ne reste rien de la casse.

Le rapport dit ce qui a été cassé et quel test l'a vu.

### En parallèle, dès que c'est possible

Ce qui est indépendant est lancé en même temps (tests unitaires, types, lint, format). Ce qui
consomme tout le processeur ou partage une ressource (suite end-to-end, build, port, base de
données) tourne seul. Un échec apparu pendant une exécution en parallèle se relance seul avant
d'être rapporté : un délai dépassé par manque de processeur n'est pas un défaut du code, un échec
qui se reproduit seul en est un.

## 2. Documentation à jour

Avant les contrôles rapides, appliquer le skill `documentation` : il met à jour `docs/`, le `README.md`
racine et `AGENTS.md` quand le changement touche une information documentée, dans le même commit.
La revue (§ 3) relit aussi ces fichiers.

## 3. Revue indépendante

Tout changement, sauf un lockfile modifié seul, est relu selon le skill `revue`, par un relecteur qui
n'a pas écrit le code et qui reçoit le diff et les règles du dépôt, pas les conclusions de l'auteur.
Le risque de ce que touche le diff fixe l'effort de relecture et le moment : avant le commit aux niveaux Critique et Complexe, en revue
groupée au niveau Courant. **Rien n'est poussé sans avoir été relu.**

Le skill dit quels constats retiennent le commit et lesquels demandent une seconde passe. La
synthèse est présentée au propriétaire avec le message de commit, avant son accord.

Si la suite complète (§ 1) impose ensuite une correction du code, elle suit la même règle qu'un
constat bloquant : le test qui échouait et qui passe en est la preuve ; sans test, une seconde
passe la relit.
