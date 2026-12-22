---
name: plan
description: "Découpe un projet, un lot ou une fonctionnalité en petites tâches suivies dans docs/projet/plan.md, chacune avec un statut (à faire, en cours, fait). À utiliser au démarrage d'un projet, quand le propriétaire demande de planifier, de découper ou de lister les tâches, avant d'entamer une fonctionnalité qui n'a pas encore de tâche, et pour dire quelle est la prochaine tâche ou où en est le projet."
---

# Découper le travail en tâches et suivre leur statut

`docs/projet/plan.md` est la seule liste des tâches du projet. On y lit ce qui est fait, ce qui
est en cours et ce qui reste, sans ouvrir le code ni l'historique. Une tâche qui n'y figure pas ne
se commence pas : elle s'y ajoute d'abord.

## Statuts

⬜ **À faire** · 🟡 **En cours** · ✅ **Fait**

- **🟡 En cours** dit ce qui est livré et ce qui reste : « 🟡 liste et filtre faits ; reste :
  pagination ». Une tâche écrite mais en attente d'une validation du propriétaire reste 🟡 :
  « 🟡 fait ; reste : validation des textes ».
- **✅ Fait** veut dire vérifié (`.claude/rules/verification-avant-commit.md`) et commité, pas
  « écrit ». La cellule dit en une phrase ce qui a été livré, avec les fichiers clés, et tout
  écart à ce qui était prévu.
- **(revue groupée à faire)** s'ajoute à la cellule, ✅ ou 🟡, dès qu'un commit de niveau Courant (skill
  `revue`) y a contribué, et reste jusqu'à cette revue.
- Pas de statut « bloqué » : une tâche qui attend reste ⬜ (ou 🟡 si elle est commencée), et la
  colonne « Dépend de » nomme ce qu'elle attend : une autre tâche, une décision ouverte (`D-n` de
  `docs/projet/decisions.md`) ou quelqu'un d'extérieur.

Le statut change dans le commit qui fait avancer la tâche, jamais après coup. Le plan naît donc
avec le dépôt, intégration du squelette comprise ; s'il arrive plus tard, le commit qui le crée y
marque ✅ ce qui est déjà commité.

## 1. Partir des sources

Avant de découper, lire ce qui fait foi dans l'ordre fixé par `AGENTS.md` (§ Sources et
priorité) : décisions du propriétaire, spécifications, maquettes, contrat. Chaque tâche vient
d'une source qu'elle cite. Rien n'est planifié qui ne soit demandé ; une idée de l'agent se
propose au propriétaire, elle ne s'inscrit pas d'office.

Ce qui manque pour découper (règle floue, deux sources qui se contredisent) devient une question
ouverte dans `docs/projet/decisions.md`, que la tâche concernée cite dans « Dépend de ».

## 2. Découper

Du plus gros au plus petit : **lot** (un ensemble cohérent pour l'utilisateur, ou une étape du
socle) → **tâche**.

Une tâche a la bonne taille quand :

- elle tient dans **un commit atomique** : s'il en faut deux, ce sont deux tâches. Un refactor
  préalable, que le skill `commit` sépare du changement de comportement, est sa propre tâche ;
- son résultat se vérifie seul (un test, un écran, une commande), et son énoncé dit comment ;
- son titre commence par un verbe ou nomme un résultat, sans « et » qui en cache deux ;
- elle ne dépend que de tâches placées avant elle.

Trop grosse si l'on ne sait pas dire quand elle est finie ; trop petite si elle n'a aucun
résultat observable seule (un renommage, un fichier de configuration isolé).

Chaque tâche porte sa vérification et sa documentation, et se termine par son commit, après accord
du propriétaire. Sa revue la précède si elle est critique ou complexe ; sinon elle est groupée, au
plus tard à la fin du lot. Pas de tâche de fin de lot pour vérifier, documenter, relire ou
committer.

Ordonner par dépendance, pas par envie : ce qui débloque le plus de tâches d'abord, ce qui
attend une décision à la fin.

## 3. Écrire dans `docs/projet/plan.md`

Un titre de niveau 2 et un tableau par lot. Colonnes : identifiant, tâche, source, dépend de, statut.

```markdown
## Lot 2 · Inscription à un événement

| # | Tâche | Source | Dépend de | Statut |
| --- | --- | --- | --- | --- |
| 2.1 | Afficher les places restantes sur la fiche d'un événement | spécification § 4.2 | 1.3 | ✅ Fait : `event-page.tsx`, places lues du serveur |
| 2.2 | Inscrire une personne connectée, avec confirmation | spécification § 4.3 | 2.1 | 🟡 formulaire et cas nominal faits ; reste : événement complet |
| 2.3 | Refuser l'inscription après la date limite | spécification § 4.4 | 2.2, D-12 (quelle date limite ?) | ⬜ À faire |
```

- L'identifiant (`2.3`, ou `T4` pour une tâche transverse) est stable : jamais renuméroté,
  jamais réemployé. Une tâche abandonnée reste, barrée, avec sa raison. Le code, les commits et
  les décisions peuvent le citer.
- Une tâche qui grossit en route se découpe : la tâche d'origine garde son numéro et son
  périmètre réduit, les nouvelles prennent les numéros suivants du lot.
- Le document commence par un paragraphe qui dit ce qu'il contient et rappelle les statuts.

## 4. Travailler avec le plan

- **Avant de commencer** : lire le plan, prendre la première tâche ⬜ dont les dépendances sont
  ✅ et les décisions prises, la passer 🟡. Une seule tâche 🟡 à la fois par personne ou par
  agent ; une deuxième ne s'ouvre que si la première attend quelqu'un d'autre.
- **En cours de route** : ce qu'on découvre et qui n'était pas prévu devient une nouvelle tâche
  ou une question ouverte, pas un ajout silencieux à la tâche en cours.
- **À la fin** : passer la tâche ✅ dans le commit qui la livre, avec ce qui a été fait. Si une
  partie reste, elle reste 🟡 avec le reste nommé, ou le reste devient une tâche.
- **Quand on demande où en est le projet** : répondre depuis le plan, lot par lot (faites, en
  cours, en attente et de quoi, revue groupée à faire, prochaine tâche), après avoir vérifié que les 🟡 et les ✅
  récents correspondent à l'état du dépôt.

## 5. Avant de rendre un découpage

- Chaque tâche cite sa source et dit comment on la vérifie.
- Aucune tâche ne dépend d'une tâche placée après elle.
- Aucune règle, aucun écran, aucun rôle inventé.
- Les questions restées sans réponse sont dans `docs/projet/decisions.md`, et leurs tâches les
  citent dans « Dépend de ».
- Chaque champ du squelette encore vide est rattaché à une tâche. Pour les lister :
  `git grep -n --untracked 'À REMPLI[R]' -- ':!optional'`.
- Le découpage est présenté au propriétaire avant que la première tâche ne commence.
