Version 2.6 de Dedukti:

Release sur OPAM effectuée,
Gilles: Pourquoi garder lampdapi et Dedukti ?
- Problèmes de performances
Tant que lambdapi ne typechecke pas les mêmes choses que Dedukti et à peu près à la même vitesse, on ne passe pas à lambdapi
Problèmes à garder deux systèmes
- Duplication du travail
- Risque de perdre tout le code lambdapi et les développements associés (variable d'unification) quand Rodolphe part.
  - Les membres capables de potentiellement reprendre le développemnt : Franck, Bruno, Frédéric

Quels outils de l'équipe sont sur github ?
- Zenon est encore sur la forge
- Focalize : c'est pas notre problème, c'est le projet d'une autre équipe
- iProverModulo est sur le compte de Guillaume -> à déplacer sur le repo de l'équipe.
- Holide, Matita, Coqine, etc génèrent des choses typecheckable par Dedukti mais pas d'intégration continue 




