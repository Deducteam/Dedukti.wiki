## Générateurs

  * **Objectif** : Que tous les générateurs produisent du Dedukti version 2.5.1

  * **Krajono** (François) : Génère du Dedukti 2.5.1 qui type-checke et est compatible avec Matita actuel. François nettoie un peu le code avant de s'entendre avec Claudio pour intégrer la sortie Dedukti dans Matita.

  * **Holide** (François) : Il fonctionne mais la syntaxe des fichiers générés est obsolète puisqu'elle contient des accolades autour des définitions opaques et non le mot-clé thm. Ce projet doit être passé sous GitHub

  * **Focalide** : On n'a pas trop la main sur ce qu'il se passe avec Focalize.

  * **ZenonModulo** (Olivier) : Fonctionne et génère du Dedukti qui type-checke, mais en version 2.3, il faut le mettre à jour.

  * **iProverModulo** (Guillaume Burel) : Génère probablement du Dedukti compatible avec la version 2.5.1, mais cela n'a pas été vérifié.

## Opam

  * **Liens** (Moi) : Il faut vérifier que tous les liens pointent bien vers la version 2.5.1 et permettent d'installer facilement Dedukti

  * **Repo officiel** (Rodolphe et moi) : On doit proposer Dedukti sur le repo officiel d'Opam, seulement la version 2.5.1.

## Build-system (François et Rodolphe)

  * **On se passe d'Oasis** qui est une dépendance bien grosse pour un projet aussi petit que Dedukti et on se limite à Menhir comme dépendance (+ OCamlBuild et OCamlFind qui sont les dépendances de Menhir de toute façon)

  * La **documentation** concernant l'installation n'avait pas été mise à jour sur la branche develop qui utilisait Oasis. Il faudra s'assurer dès le changement de build-system effectué que la documentation est à jour.

## Propreté de l'arbre d'historique

  * On voudrait se ramener à un état dans lequel il y a une branche master (sur laquelle develop actuel a été mergé) ainsi qu'une branche v2.5 qui parte du tag de la version 2.5 et qui contient le tag de la version 2.5.1.

  * On a créé un **fichier BRANCHES.md** qui décrit la motivation qui a poussé à la création de chaque branche. Tout le monde est invité à le compléter et à supprimer les branches dont il est certain qu'elles peuvent être détruites.

  * François rappelle que GitHub est pratique pour **forker Dedukti** sur son compte personnel et créer des branches, qui alors n'apparaissent pas sur le dépôt officiel géré par l'équipe, ce qui évite de "polluer" l'arbre avec nos petites expériences.

## Intégration Continue

  * Il n'est pas raisonnable de tester Dedukti à chaque commit sur les fichiers qui mettent trop de temps à compiler. Il est donc décidé dans un premier temps de ne tester que les librairies DkLib, Matita et Focalide et de ne le faire que sur l'une des version d'OCaml pour lesquelles la compilation est testée. Pour Matita, il est décidé de supprimer le fichier factorial qui met 10 minutes à type-checker, ainsi que ses dépendances. Cette décision suscite un débat, j'argue que si ce fichier met bien plus longtemps que les autres à type-checker, c'est sans doute que la preuve est foncièrement différente des autres.

## Documentation

  * **Installation sous Mac** (Yacine) :  Le fichier où Dedukti s'installe par défaut ne convient pas pour un Mac. Il est refusé de modifier le Makefile, en revanche, la documentation doit mentionnée que pour Mac il faut faire : make install INSTALL_DIR=/usr/local/bin ou quelque chose d'approchant.

(compte-rendu par Guillaume)
