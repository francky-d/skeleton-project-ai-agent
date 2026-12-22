# Commentaires dans le code

Cette règle s'applique à tout le code du dépôt, tests compris.

Le code se lit par ses noms. Un commentaire n'est écrit que s'il dit ce que le code ne peut pas
dire, en une ou deux lignes, dans la langue fixée par `AGENTS.md` (§ Langue).

## Écrire un commentaire seulement pour

- une logique complexe dont le pourquoi ne se lit pas (calcul, ordre d'appels imposé, cas limite) ;
- une contrainte extérieure au code : comportement d'une plateforme, d'une bibliothèque ou d'un
  service, avec la décision qui la consigne s'il y en a une (`D-12`, voir
  `docs/projet/decisions.md`) dans le code applicatif ; dans l'outillage (`Dockerfile`, `Makefile`, CI, configuration), le pourquoi seul,
  sans numéro de décision ;
- un choix qui surprendrait un relecteur et qu'il serait tenté de « corriger », sauf si un test
  échoue quand on le corrige ou si la documentation technique l'explique : alors aucun
  commentaire. Ce que fait une option d'outil ne s'explique pas ; la contrainte qu'elle impose, si.

## Ne pas écrire

- ce que le nom ou la ligne disent déjà (paraphrase) ;
- un commentaire par paramètre, champ ou constante dont le nom suffit ;
- le récit de la demande d'origine, de sa date ou de l'écran qui l'a motivée : `docs/` et git les
  gardent. Citer la source d'une valeur ou d'une règle (« limite fixée par la spécification,
  § 4 ») reste permis : c'est une contrainte extérieure ;
- l'historique (« remplace… », « ajouté pour… ») ;
- dans les tests, ce que le titre dit déjà.

Un commentaire qui devient nécessaire pour comprendre un nom signale un nom à changer : renommer
d'abord. Un commentaire de documentation (docstring, bloc `/** */`) ne se pose que sur un élément
public dont le rôle ne se déduit pas du nom.

## Ne sont pas visés

- les annotations et directives qu'un outil lit (types portés par un bloc de documentation,
  directives du compilateur, du lint ou du formateur) ;
- les commentaires de documentation que le langage, le lint ou la convention du projet exigent
  sur les éléments publics : ils s'écrivent, en une ligne quand le nom dit déjà l'essentiel ;
- les en-têtes de licence.
