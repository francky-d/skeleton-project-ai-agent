---
name: code-conventions
description: Conventions de code du projet - valeurs métier déclarées une seule fois (pas de chaînes magiques), conditions métier portées par des prédicats nommés, vocabulaire du métier, frontière entre confort d'interface et sécurité. À activer pour tout travail sur les entités, statuts, rôles, règles métier, cas d'usage, présentation des données ou doublures de test.
---

# Conventions de code : valeurs métier, prédicats et frontières

Ces règles complètent `AGENTS.md`. Elles ne dépendent d'aucun langage ; les exemples sont en
pseudo-code, identifiants en anglais. En activant ce skill, remplacer les `<À REMPLIR>` par les chemins et les
constructions du projet, et les exemples par des extraits réels du dépôt.

- Où vit la logique métier : `<À REMPLIR : dossier ou module>`
- Construction du langage pour une valeur métier : `<À REMPLIR : énumération, union de
  littéraux, type scellé, schéma de validation…>`
- Où vivent les tests et les doublures : `<À REMPLIR>`

## 1. Une valeur métier se déclare une seule fois

Toute valeur porteuse de sens métier (statut, rôle, type, catégorie) est déclarée **en un seul
endroit**, avec la logique métier, sous une forme que l'outillage vérifie.

- ❌ Jamais de seconde liste parallèle (constantes recopiées dans un autre module) : deux sources
  de vérité divergent.
- ❌ Jamais de paramètre typé « chaîne quelconque » pour un statut, un rôle ou un type : toujours
  le type métier.
- ❌ Jamais de type issu d'un contrat externe (schéma généré, réponse d'un service) hors de la
  couche qui parle à ce service : elle traduit le contrat vers le métier, le reste du code ne
  connaît que le métier.
- ✅ Toute valeur recopiée d'un contrat externe (liste de statuts, longueur maximale) est
  couverte par un **test d'alignement**, placé là où l'on voit les deux côtés. Quand le contrat
  change, ce test casse avant la production.
- ✅ Les états purement d'interface (onglet actif, étape d'un formulaire) ne sont pas du métier :
  un type local au fichier suffit.
- Quand des champs n'existent que dans certains états, discriminer le type sur l'état plutôt que
  multiplier les champs facultatifs.

## 2. Toute condition métier passe par un prédicat nommé

**Comparer `entity.status == '…'` hors de la logique métier est une violation.** Le code appelant
utilise un prédicat ; s'il n'existe pas, on le crée avec l'entité.

```
// ❌ la règle « une demande en attente se traite » est réécrite sur place
canAnswer = request.status == 'pending'

// ✅ la règle a un nom et un seul corps
if isAwaitingDecision(request) { … }
```

Quand « en attente » devient « en attente et pas encore commencée », un seul endroit change. De
même pour les rôles : un rôle se **déduit** des champs de l'utilisateur dans un prédicat, il ne
se teste pas à la main.

- **Les prédicats vivent avec l'entité**, jamais dans l'interface : ils y seraient recopiés, puis
  divergeraient.
- **Nommer l'intention, pas l'implémentation** : ✅ `canCancelRegistration` · ❌
  `hasStatusPending`. Un habillage d'une ligne qui paraphrase la valeur n'apporte rien.
- Préfixes booléens (`is`, `has`, `can`, `should` en anglais). Un prédicat renvoie un **booléen
  strict**. La négation se fait à l'appel, pas de `isNotX`.
- Une **fonction de classification** qui renvoie une valeur parmi plusieurs
  (`upcoming | ongoing | past`) vaut mieux que trois booléens.
- **Fonctions pures** : ni réseau, ni état global, ni horloge cachée. L'heure est un paramètre
  (`now`). Sinon le prédicat est intestable.
- **Chaque prédicat est testé unitairement** : logique pure et isolée, le meilleur rapport valeur
  sur effort.
- La **correspondance statut → présentation** (libellé, couleur, icône) n'est pas une règle
  métier : elle vit dans la couche de présentation, sous une forme **exhaustive** que l'outillage
  vérifie, pour qu'un nouveau statut fasse échouer la compilation ou les tests tant qu'il n'est
  pas présenté.
- Les composants d'affichage élémentaires reçoivent des données de présentation, jamais une
  entité ; ils ne comparent pas un statut.

## 3. Nommage et lisibilité

La règle générale est `.claude/rules/code-lisible.md` (noms, phrases, arguments nommés) ; elle
n'est pas recopiée ici. S'y ajoutent, pour le métier :

- Le vocabulaire du code est celui des spécifications, traduit une fois pour toutes :
  `<À REMPLIR : glossaire métier, terme → nom dans le code, termes exclus>`.
- **Les doublures de test se construisent par des phrases** : un constructeur lisible
  (`anEvent().startingOn(tomorrow).withNoSeatLeft()`), immuable, sans état partagé entre tests.
- Pas d'entité-objet à enchaîner dans le métier : les entités sont des données et des fonctions
  pures (§ 2), la lisibilité vient des noms.

## 4. Frontière entre confort d'interface et sécurité

L'autorité est le serveur (ou la couche qui détient les données), jamais l'interface.

- Un prédicat qui masque un bouton **n'autorise rien** : un appel forgé doit être refusé par le
  serveur. Ne jamais présenter un contrôle d'interface comme une protection.
- Masquer une donnée à l'écran est du confort. Si elle ne doit pas être lisible, c'est au serveur
  de la refuser : signaler l'écart au lieu de le compenser dans l'interface.
- **La règle ne se duplique pas pour autant** : le même prédicat sert à l'affichage conditionnel
  et au cas d'usage.
- Un prédicat d'un client est un **miroir partiel** d'une règle du serveur : son commentaire cite
  sa source et ce que le serveur garde pour lui. Dans le doute, vérifier moins côté client et
  laisser le serveur trancher.
- **Les valeurs chiffrées ne s'inventent pas** : ce que le serveur calcule est lu tel quel ; une
  limite vient du contrat (et du test d'alignement) ou de la spécification, citée en commentaire.
