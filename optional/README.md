# Skills optionnels

Skills qui ne conviennent pas à tous les projets. Tant qu'ils restent dans ce dossier, aucun
agent ne les charge. Pour en activer un : le déplacer dans [`.claude/skills/`](../.claude/skills/), remplir ses
`<À REMPLIR>`, puis l'ajouter au tableau « Règles et skills » d'[`AGENTS.md`](../AGENTS.md).

```bash
mv optional/skills/security-audit .claude/skills/security-audit
```

| Skill | À activer quand |
| --- | --- |
| `security-audit` | le projet a des utilisateurs, des données ou des dépendances : presque toujours |
| `code-conventions` | le projet porte une logique métier (statuts, rôles, règles) ; à adapter au langage |
| `revue-complete` | on veut une revue de tout le code, suivie dans `review/code-review.md` |
| `verification-interface` | le projet a une interface graphique |
| `audit-de-parite` | le produit a au moins deux clients (web, mobile…) pour un même serveur |
| `plusieurs-depots` | le produit est réparti sur plusieurs dépôts (front et API séparés) |

Les skills propres à un framework ou à un langage (bonnes pratiques, tests) ne sont pas ici :
ils viennent de l'éditeur du framework ou s'écrivent dans le projet.
