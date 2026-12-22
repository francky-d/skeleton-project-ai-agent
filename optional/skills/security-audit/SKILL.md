---
name: security-audit
description: Audit de sécurité du dépôt - OWASP Top 10, CVE connues de tout ce avec quoi l'application tourne ou se construit (dépendances, runtime, gestionnaire de dépendances, intégration continue, code tiers chargé à l'exécution), secrets en dur, authentification, autorisation, messages d'erreur qui renseignent un attaquant. À utiliser quand le propriétaire demande une revue ou un audit de sécurité, une recherche de vulnérabilités ou de CVE, ou veut vérifier la sécurité d'un changement.
---

# Audit de sécurité

Analyse des vulnérabilités du code, des risques de dépendances et des faiblesses de
configuration. Chaque constat cite un fichier et une ligne réels et un mécanisme vérifié ; un
doute s'écrit comme un doute.

## Déroulé

1. Chercher les vulnérabilités de l'OWASP Top 10 dans le code applicatif.
2. Vérifier les CVE connues de chaque couche (§ CVE), pas seulement des dépendances directes.
3. Détecter les secrets, clés et identifiants en dur, y compris dans l'historique git récent.
4. Relire l'authentification et l'autorisation.
5. Relire la validation des entrées et l'encodage des sorties.

Ne jamais lire ni afficher le contenu d'un fichier `.env` : la configuration se vérifie dans les
fichiers versionnés.

## Catégories

### Injection

- SQL ou requête construite par concaténation.
- Commande système construite avec une entrée.
- XSS : entrée non échappée dans un gabarit, HTML injecté tel quel, rendu de Markdown non assaini.
- Traversée de chemin dans les opérations sur les fichiers.
- Désérialisation d'une donnée non fiable.
- Réponse d'un service externe utilisée sans validation de sa forme.

### Authentification et autorisation

- Gestion de session faible ; jeton stocké là où un script peut le lire.
- Protection CSRF absente sur une action qui modifie.
- Contrôle d'accès cassé : accès à une ressource par son identifiant sans vérifier qu'elle
  appartient à l'appelant (IDOR), élévation de privilèges, affectation en masse de champs
  sensibles.
- **Un contrôle fait seulement côté client ne protège rien** : il cache un bouton. Tout code ou
  commentaire qui présente un contrôle d'interface comme une protection est un constat.
- Mots de passe : stockage, politique, réinitialisation.
- Valeur sensible fournie par le client (montant, prix, rôle) et non recalculée par le serveur.

### Messages d'erreur : rien pour qui n'a pas déjà accès

Un message d'erreur ne doit rien apprendre à quelqu'un qui n'a pas déjà accès à la ressource.
Tout message différencié est un oracle exploitable par balayage.

- **Refus d'accès** : réponse générique. Jamais « appartient à un autre utilisateur », ni le
  rôle attendu.
- **Ressource introuvable** : même réponse pour « n'existe pas » et « existe mais pas à vous ».
- **Authentification, mot de passe oublié, renvoi de code** : réponse identique que le compte
  existe ou non.
- **Validation** : une règle d'existence ou d'unicité dont le message confirme l'existence d'un
  compte tiers.
- **Erreur interne** : jamais le message, le fichier, la ligne ni la trace d'une exception
  générique au client ; journaliser le détail, renvoyer un texte fixe.

Un message explicite n'est admis que pour un refus de règle métier portant sur ce que l'appelant
possède ou vient d'envoyer.

### Configuration

- Mode débogage actif en production.
- CORS trop permissif.
- En-têtes de sécurité absents (politique de contenu, type, cadre, référent).
- Détails d'erreur exposés.
- Secrets dans une variable livrée au client (variable « publique » d'un bundle).
- Données personnelles envoyées à un service tiers de supervision ou d'analyse.
- Service de développement publié sur toutes les interfaces : un port de conteneur se publie sur
  `127.0.0.1` seulement, car Docker peut contourner le pare-feu de l'hôte.
- Image tierce qui reçoit le socket Docker : l'équivalent d'un accès root à l'hôte, à signaler.

### Points d'entrée sans interface

- Webhooks et rappels : signature vérifiée, traitement idempotent.
- Limitation de débit sur l'authentification, les paiements, la recherche.
- Téléversements : type et taille vérifiés par le serveur, jamais le type annoncé par le client.

## CVE connues de chaque couche

Pour chaque couche, rapporter la version installée, la dernière version corrigée et les avis
entre les deux. Une CVE corrigée seulement dans une version que le projet n'a pas est un constat,
même quand l'outil d'audit se tait : les éditeurs publient souvent avant les bases d'avis.

1. **Dépendances**, directes et transitives, outils de développement compris. Lancer la commande
   d'audit de `AGENTS.md` (§ Commandes). À défaut, celle de l'écosystème :

   | Écosystème | Audit |
   | --- | --- |
   | npm | `npm audit`, `npm audit --omit=dev`, `npm audit signatures` |
   | Python | `pip-audit` |
   | PHP (Composer) | `composer audit` |
   | Rust | `cargo audit` |
   | Go | `govulncheck ./...` |
   | Ruby | `bundle-audit check --update` |
   | .NET | `dotnet list package --vulnerable --include-transitive` |
   | Tous | `osv-scanner` |

   Un outil qui n'est pas installé se demande au propriétaire (`.claude/rules/dependances.md`),
   il ne s'installe pas d'office. Distinguer ce qui part en production de ce qui ne tourne qu'en
   développement et en intégration. Lire aussi les avis de sécurité publiés par les éditeurs des
   bibliothèques qui tournent en production ou traitent des entrées non fiables.

   Politique par défaut, à ajuster dans `docs/projet/decisions.md` : aucune alerte haute ou
   critique ; une alerte modérée sans correctif est consignée avec sa raison. Un correctif passe
   par une montée dans la plage déclarée, sinon par une version forcée et consignée, jamais par
   une correction automatique qui franchit une version majeure. Sans version corrigée, le
   propriétaire décide de retirer ou de remplacer la dépendance.
2. **Runtime et langage** : version locale, version de l'intégration continue et version de
   production comparées à la dernière version de sécurité de la même branche et à sa fin de vie
   (<https://endoflife.date>). Le gestionnaire de dépendances lui-même a ses avis.
3. **Intégration continue et chaîne d'approvisionnement** : chaque action ou image tierce épinglée
   par un condensat complet (SHA de commit, digest), sa version en commentaire, car une étiquette
   peut être déplacée ; permissions minimales des jetons ; alertes et demandes de fusion de
   sécurité ouvertes ; code exécuté à l'installation des dépendances. Cache de dépendances : un
   pipeline de demande de fusion ne doit pas pouvoir écrire un cache que relit une branche de
   confiance. GitHub l'isole par référence ; GitLab ne sépare par défaut que branches protégées et
   non protégées : vérifier que ce réglage est actif.
4. **Outils de test et navigateurs** embarqués, quand ils téléchargent leur propre binaire.
5. **Code tiers chargé à l'exécution**, hors fichier de verrouillage (scripts servis par un
   tiers) : version demandée, intégrité, présence dans la politique de contenu.
6. **Infrastructure décrite dans le dépôt** : images de base, modules, droits accordés. Mesurer les
   vulnérabilités d'une image avant de la choisir, puis à chaque montée, avec un analyseur fixé par
   condensat, validé comme toute dépendance, qui lit l'image exportée en archive et non le socket
   Docker. Retirer de l'image finale ce qui ne sert qu'à la construire (gestionnaire de paquets,
   compilateur).

Rapporter cette partie en tableau : couche · outil · version installée · dernière version
corrigée · avis · action.

## Contrôles propres au projet

<À REMPLIR en activant le skill. Sources : `AGENTS.md`, `docs/technique/architecture.md`,
`docs/projet/decisions.md`. Une puce par règle que seul ce projet connaît, avec le fichier qui
la porte et la décision qui la fonde. Exemples de sujets : où vivent les jetons, quel état est
partagé entre deux requêtes, ce qu'un poste de développement a le droit de faire contre les
services réels, quelles données ne doivent jamais partir vers la supervision, quelles exceptions
sont admises et à quelle condition elles deviennent un constat.>

## Sortie

- Constats classés par gravité (critique, élevée, moyenne, faible).
- Fichier et ligne de chacun, mécanisme, scénario d'exploitation.
- Correctif recommandé pour chacun.
- Tableau des CVE par couche.
- Synthèse : ce qui bloque une mise en production, ce qui a été vérifié, ce qui n'a pas pu l'être.
