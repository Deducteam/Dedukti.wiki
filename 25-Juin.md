Version 2.6 de Dedukti:

Release sur OPAM effectuée,
Gilles: Pourquoi garder lampdapi et Dedukti ?
- Problèmes de performances
Tant que lambdapi ne type-checke pas les mêmes choses que Dedukti et à peu près à la même vitesse, on ne passe pas à lambdapi
Problèmes à garder deux systèmes
- Duplication du travail
- Risque de perdre tout le code lambdapi et les développements associés (variable d'unification) quand Rodolphe part.
  - Les membres capables de potentiellement reprendre le développement : Franck, Bruno, Frédéric

Quels outils de l'équipe sont sur Github ? Lesquelles
- Zenon est encore sur la forge, les fichiers générés sont sur le site de l'équipe. Ils mettent 1h à être vérifiés. Le lien est sur la page de Dedukti.
- Focalize : c'est pas notre problème, c'est le projet d'une autre équipe. Trop de systèmes ("des milliers", -Gilles) génèrent du Dedukti, on ne peut pas s'occuper de tous.
- iProverModulo est sur le compte de Guillaume -> à déplacer sur le repo de l'équipe. Le lien est sur la page de Dedukti. Quelques petites corrections à effectuer (dans les Makefile, etc).
- Holide, Matita, Coqine, etc génèrent des fichiers typecheckable par Dedukti mais pas d'intégration continue mise en place. Les bibliothèques générées pas ces fichiers sont stockés quelque part et sont type checkés de temps en temps manuellement par Dedukti.

-> Modifier la page de l'équipe pour afficher l'adresse OPAM de Dedukti.


