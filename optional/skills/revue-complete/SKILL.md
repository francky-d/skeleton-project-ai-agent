---
name: revue-complete
description: Produit ou met à jour la revue de tout le code dans review/code-review.md - constats numérotés, classés par gravité, regroupés par section, suivis d'une feuille de route. À activer quand le propriétaire demande une revue complète du code, un audit de qualité et de sécurité, ou la mise à jour de la revue existante. Pour relire le seul changement en cours avant un commit, utiliser le skill `revue`.
---

# Revue complète du code

Produire une revue actionnable dans **un seul fichier** : `review/code-review.md`, mis à jour
**en place** à chaque passage (pas de fichiers datés : l'historique vit dans git). Il représente
toujours l'**état courant** : les constats ouverts restent dans leur section avec leur
identifiant, revérifiés ; les nouveaux s'ajoutent ; les résolus rejoignent une annexe en pied de
document.

## Règles d'or

- **Ne jamais inventer.** Chaque constat cite un fichier et une ligne réels et un mécanisme
  vérifié. Un doute s'écrit comme un doute.
- **Réutiliser** : la sécurité relève du skill `security-audit`, les conventions du skill
  `code-conventions`, quand le projet les a activés.
- Le résultat est l'analyse. Ce skill ne corrige pas le code.

## Échelle de gravité

| Niveau | Critère |
| --- | --- |
| 🔴 **Critique** | perte ou vol de données ou de fonds, élévation de privilèges, fuite massive de données personnelles : bloque la mise en production |
| 🟠 **Élevé** | faille exploitable sous condition, performance catastrophique, autorisation manquante non triviale |
| 🟡 **Moyen** | dette d'architecture, incohérence, risque modéré |
| 🟢 **Faible** | hygiène, lisibilité, confort |

## Étape 1 — Cadrer le périmètre

Lire d'abord `review/code-review.md` s'il existe : format, numérotation, constats connus.

- **Revue complète** : aucune revue antérieure, ou refonte majeure. Parcourir le code domaine par
  domaine.
- **Revue différentielle** (par défaut quand le fichier existe) : ne relire que ce qui a bougé
  depuis la date du titre de la revue précédente.

```bash
git log --since=<date-de-la-revue> --oneline | wc -l
git log --since=<date-de-la-revue> --name-only --pretty=format: | grep -v '^$' | sort | uniq -c | sort -rn
```

En différentiel : revérifier chaque constat existant (résolu ou encore ouvert ?), relire à neuf
les zones les plus modifiées et tout domaine non couvert, puis mettre à jour le document et la
feuille de route.

## Étape 2 — S'appuyer sur des faits

Avant de conclure, lancer les commandes de `AGENTS.md` (§ Commandes) : audit des dépendances,
analyse statique, tests. Leurs sorties nourrissent des constats réels plutôt que des suppositions.
Ne jamais lire ni afficher un fichier `.env`.

## Étape 3 — Inspecter par dimension

Couvrir toutes ces dimensions, plus celles du projet :

1. **Sécurité** : contrôle d'accès à chaque ressource, valeurs sensibles recalculées par le
   serveur, affectation en masse, signature et idempotence des webhooks, données personnelles
   exposées, messages d'erreur qui renseignent, configuration de production.
2. **Interfaces exposées** : validation exhaustive des entrées, format uniforme des réponses et
   des erreurs, pagination, limitation de débit, gestion des versions.
3. **Qualité et architecture** : invariants de `AGENTS.md` respectés, classes ou modules
   fourre-tout, duplication, chaînes magiques, code mort, code déprécié.
4. **Performance** : requêtes en boucle, chargements massifs, travail synchrone qui devrait être
   différé, absence de cache ou cache faux.
5. **Données** : index manquants, contraintes d'intégrité, types cohérents, migrations réversibles.
6. **Tests** : code critique non couvert, cas limites manquants, tests qui ne peuvent pas échouer.

<À REMPLIR en activant le skill : les points chauds du projet (ce qui touche à l'argent, aux
données personnelles, aux droits) et les conventions transverses que tout fichier doit suivre.>

## Étape 4 — Écrire au format

```markdown
# Revue de code — <AAAA-MM-JJ>

## Résumé
<Verdict (prêt ou non pour la production), principaux risques en une phrase, sections, points
forts, identifiants bloquants.>

# SECTION 1 — <domaine ou composant>
Périmètre : <liens vers les dossiers>
## 🔴 Critique
## 🟠 Élevé
## 🟡 Moyen
## 🟢 Faible

# SECTION n — Transverse (configuration, dépendances, outillage)
# SECTION n+1 — Tests

## 🗺️ Feuille de route
## ✅ Résolus (historique)
```

### Identifiants

Chaque constat a un identifiant stable `<PRÉFIXE>-<n>`, un préfixe par section (trois lettres).
**Ne jamais réemployer ni renuméroter** un identifiant. Un nouveau constat prend le numéro qui
suit le plus grand de son préfixe, annexe comprise.

### Gabarit d'un constat

```markdown
- [ ] **API-1 — Titre court et actionnable**
  - **Problème :** <le fait technique et le mécanisme exact.>
  - **Pourquoi c'est mal :** <le principe violé.>
  - **Impact :** <conséquence concrète, en une ligne.>
  - **Risques :** <scénario d'exploitation ; classification OWASP pour un constat de sécurité.>
  - **Correctif :** <action précise, extrait corrigé si utile.>
  - **Fichiers :** [chemin/fichier:12-20](../chemin/fichier#L12-L20)
  - **Documentation :** <lien vers la référence qui fonde le correctif.>
```

`Impact`, `Risques` et `Documentation` ne sont obligatoires que pour la sécurité. Le fichier vivant dans
`review/`, les liens vers le code commencent par `../`.

### Constat résolu

Le retirer de sa section et ajouter une ligne dans l'annexe :

```markdown
- **API-3 — <titre>** — corrigé le AAAA-MM-JJ (`<sha>`)
```

### Feuille de route

Tableaux par échéance, une ligne par lot d'identifiants et son action, dans cet ordre :
correctifs bloquants → sécurité et performance → qualité et dette → hygiène. Aucun chiffrage
arbitraire.

## Parallélisation : seulement sur demande

Une revue complète d'un gros dépôt peut se découper en sous-agents, un par section, chacun
vérifiant ses constats avant de les rendre. Coût élevé : ne le faire que si le propriétaire le
demande explicitement, et garder la main sur le fichier plutôt que de le faire régénérer.
