---
name: audit-de-parite
description: Audite la parité fonctionnelle entre plusieurs clients d'un même produit (web, mobile, autre) et leur serveur, puis produit ou actualise le rapport et le plan des écarts. À activer pour une comparaison complète, un domaine ciblé ou une vérification de parité après une livraison, dans un projet qui a au moins deux clients. Ce skill ne corrige rien et ne remplace ni une revue de qualité ni un audit de sécurité.
---

# Audit de parité entre clients et serveur

Comparer ce que les utilisateurs peuvent réellement faire dans chaque client avec le contrat et
les règles du serveur. Produire un audit argumenté et un plan actionnable, sans implémenter les
écarts.

## Périmètre et repères

<À REMPLIR en activant le skill : chemin de chaque client et du serveur, où se trouvent leurs
points d'entrée (navigation, pages, routes), leurs appels au serveur et les règles du serveur ;
chemin du rapport et du plan (par défaut `docs/projet/audit-de-parite.md` et
`docs/projet/plan-de-parite.md`).>

- Par défaut, comparer tous les projets dans les deux sens. Respecter une demande ciblée (« un
  seul domaine », « revérifie F07 »).
- Lire les instructions d'agent de chaque zone inspectée.
- Relever la révision git et les modifications locales de chaque projet pour situer les preuves.
- Ne demander une précision que si une ambiguïté de périmètre ou une décision de produit subsiste
  après inspection. Un client absent ou un service impossible à exercer est une limite à écrire,
  pas un trou à combler par une supposition.

## Enquête par action de l'utilisateur

### 1. Partir des parcours actifs

Inventorier les routes enregistrées, points d'entrée, écrans, boutons, formulaires et gardes par
rôle. Vérifier l'écran réellement monté : un nom de route diffère parfois du fichier, et un
ancien écran peut ne plus servir.

Regrouper par intention de l'utilisateur, pas par nombre de pages : lecture, création,
modification, suppression, avec leurs confirmations, annulations et suites asynchrones.

### 2. Suivre le branchement de bout en bout

`Point d'entrée → interface et garde → gestionnaire → appel → route du serveur → validation et
droits → traitement → réponse ou événement → résultat affiché`.

Comparer méthode, chemin, paramètres, corps, champs de réponse et leur transformation, et ce qui
change le résultat : rôle, statut, échéance, unité et arrondi, fichiers, quota, redirection.
Une fonction qui existe sans appel depuis un parcours accessible est une intégration partielle,
pas une fonctionnalité livrée.

### 3. Examiner le serveur courant

La route est-elle exposée, le traitement appelé est-il le bon, les droits permettent-ils le
parcours ? Le serveur décide des droits et des règles ; un client peut les anticiper pour le
confort, sans devenir l'autorité. Une divergence entre un client et le serveur ne se reproduit
pas dans l'autre client pour obtenir une fausse parité.

Classer à part les points d'entrée d'administration, les webhooks et les capacités sans
interface : leur présence n'impose pas de les porter dans chaque client. Une exposition qui
dépend d'une décision de produit est une décision ouverte, pas une exigence inventée.

### 4. Confirmer les écarts, chercher les équivalents

- Pour conclure à une absence, chercher les équivalents par comportement, route, action et champ
  dans tout le client, et citer les zones inspectées. Un nom de fichier introuvable ne suffit pas.
- Vérifier contre le code actuel les commentaires qui expliquent un report ou un blocage.
- Ne pas attribuer une fonctionnalité à un client d'après son manifeste, un composant isolé ou
  une mention dans sa documentation, sans parcours actif retrouvé.
- Ne pas exiger une copie visuelle : deux mises en page peuvent servir la même intention.
- Qualifier les différences de plateforme (caméra, partage, notifications) par le comportement
  prouvé.
- L'absence d'un contrôle anticipé côté client n'est pas une faille si le serveur applique la
  règle.

## Preuve et classification

Trois dimensions distinctes :

| Dimension | Valeurs |
| --- | --- |
| Couverture | **présente** · **partielle** (une étape, un rôle ou une variante manque) · **absente** (aucun équivalent après recherche) · **divergence fonctionnelle** · **capacité du serveur sans interface** · **différence de plateforme** |
| Validation | **vérifiée statiquement** (sources lues, parcours non exercé) · **exercée en exécution** (scénario, environnement et résultat décrits) · **à confirmer** |
| Cycle du constat | **ouvert** · **résolu** avec preuve · **invalidé** (ancien faux positif) · **exclu par décision de produit** |

Priorités : **P1** parcours important empêché ou incomplet, **P2** intégration ou usage dégradé,
**P3** confort. Justifier par l'impact sur l'utilisateur ; ce n'est pas une échelle de
vulnérabilités.

Une analyse statique établit qu'une action manque ou qu'un branchement existe ; elle ne certifie
pas un parcours en production. N'annoncer comme exécutés que les tests réellement lancés pendant
l'audit. Pas de pourcentage de parité : les fonctionnalités ne sont pas de taille égale.

## Rapport

1. Titre, date, périmètre, exclusions.
2. Verdict : la réponse à la question posée, sans pourcentage.
3. Références et méthode : révisions, sources, vérifications exécutées, limites.
4. Matrice de couverture, parcours déjà présents compris :

   | Action / acteurs / variante | Client A | Client B | Serveur | Conclusion | Validation et preuves |
   | --- | --- | --- | --- | --- | --- |

5. Constats ouverts, à identifiant stable :

   ```markdown
   ### Fxx — Intitulé de l'écart (P1/P2/P3)

   **Cycle :** ouvert. **Couverture :** catégorie et client concerné.
   **Validation :** niveau, date et scénario si exercé.
   **Action et conditions :** acteur, point d'entrée, variante.
   **Client A / Client B / Serveur :** comportement de chacun.
   **Preuves :** liens fichier et ligne ; pour une absence, zones et équivalents recherchés.
   **Mécanisme et impact :** pourquoi cela diverge, ce que l'utilisateur ne peut pas faire.
   **Correction proposée :** par projet, avec dépendances et décisions de produit.
   **Critères de fin :** comportements et cas d'erreur qui prouvent la correction.
   ```

6. Capacités du serveur et différences à qualifier.
7. Réserves de recette et décisions ouvertes.
8. Annexes : résolus, invalidés, exclusions décidées, périmètres non revérifiés.

## Plan

Mêmes identifiants que le rapport. Synthèse des tâches (priorité, projets, dépendances, état),
lots ordonnés par dépendances réelles sans chiffrage arbitraire, puis une fiche par tâche :
résultat attendu pour l'utilisateur, travail prévu, interfaces à réutiliser ou à faire évoluer,
décisions ouvertes, critères de fin.

## Audits suivants

- L'audit précédent est un point de départ à revérifier, pas une preuve de l'état courant.
- Conserver les identifiants ; un nouveau prend le numéro qui suit le plus grand, annexes
  comprises. Une régression rouvre le même identifiant.
- Un audit ciblé préserve les constats hors périmètre et les marque « non revérifiés ».
- Un ancien faux positif se corrige en donnant la preuve qui l'invalide.
- Ne pas convertir une recommandation en décision approuvée, ni marquer une fonctionnalité
  livrée pendant un simple audit.

## Limites

Le résultat est l'analyse et la documentation. Pas de correction, pas de migration, pas
d'opération financière ni de notification externe. Ne pas lancer une suite qui modifie des
données au motif qu'elle s'appelle « test » sans en lire les effets. Avant de livrer : liens et
lignes cités, cohérence des identifiants entre rapport et plan, séparation entre statique et
exécution.
