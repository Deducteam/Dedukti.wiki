Date: 5 December 2018, 10:00

Place: LSV library

# Program
- termination of rules in iProverModulo files? (G. Genestier, G. Burel)
- reduction engine competition (François)
- private definitions in Dedukti and Lambdapi (François, Guillaume)
- performances of lambdapi on ZenonModulo files (Rodolphe, Bruno)
- last release of Dedukti? (François, Gaspard)
- termination checking in lambdapi (G. Genestier)
- confluence checking in lambdapi (Rodolphe)
- rewriting modulo AC in lambdapi? (Gaspard)
- tactics in lambdapi (Franck)
- unification in lambdapi (Franck,Rodolphe)
- interface for lambdapi (Emilio)
- infix operators in lambdapi (Rodolphe)
- polarized rewriting in lambdapi? (G. Burel)
- other novelties in lambdapi? (Rodolphe,Franck)
- porting François's tools from Dedukti to Lambdapi? (François)
- internships and internship candidates?

# Compte rendu

## Termination of iProverModulo rules
Fichiers qui ne terminent pas: très peu.
Rodolphe a fait tourner avec un timeout de 10sec. (100/2000 ne passent pas)
Certains fichiers (30/100) devraient pourtant terminer selon Guillaume mais prennent plus de 10sec à typechecker.
Guillaume va envoyer une shortist à Rodolphe pour qu'il les fasse tourner avec un timeout plus long.
Dans les (70/2000) qui restent, Guillaume et Rodolphe sont en général d'accord sur la ligne qui pose problème (sauf pour 5/70 d'entre eux).

Frédéric : il existe aussi des outils pour prouver la non-terminaison : un autre moyen pour classifier les fichiers iProver. Problème: ils sont seulement premier ordre. Heureusement la plupart des fichiers de preuves sont simples et au premier ordre. Par exemple: orientation de clauses (pas forcément de Horn).

Guillaume Burel devrait utiliser ces outils pour n'envoyer à Dedukti que les fichiers qui sont terminants.


## Private
Feature utile pour la proof irrelevance et unsafe lift.
François / Guillaume / Gaspard -> Faire une PR pour lambdapi.


## Performance de lambdapi sur ZenonModulo
Pas de progrès pour l'instant. Les preuves passent mais sont 3/5 fois plus lentes que dans Dedukti.
Peut-être que Bruno a fait des progrès sur ce sujet. Le relancer.

## Release de Dedukti
En janvier, Dedukti devra passer en version 2.8 (dernière release).
lambdapi deviendra alors Dedukti 3.0
Chaque PR sur Dedukti doit être dupliquée vers lambdapi pour être sur que les deux outils coïncident sur l'ancienne syntaxe.


## Termination checking in lambdapi
Traduire l'outil de Dedukti vers lambdapi semble difficile (et pas forcément un "investissement rentable").
L'encodage des règles de réécriture lambdapi est difficile à comprendre.
Les efforts poursuivent dans cette direction. Guillaume  va travailler avec Rodolphe.
Frédéric: c'est important d'avoir un vérificateur de terminaison en lambdapi.
Guillaume: On a pas besoin de se brancher sur lambdapi directement, l'outil peut-être un "plugin" utilisable par Dedukti ou lambdapi. Éventuellement l'entrée pourrait être un format particulier.
Créer une "compétition" de vérificateur de terminaison pour Dedukti (ajouter type dépendant et réécriture niveau types).
Mettre la communauté Agda dans la boucle (Andreas Abel difficile à contacter).
Contacter peut-être Jasper Cox, Thierry, Norell, etc regarder les contribution récentes.

## Confluence checking in lambdapi
Code de Dedukti porté dans lambdapi.
Appel au checker externe. Fonctionne. CSiHO est toujours aussi compliqué à installer.
L'équipe de CSiHO a été contactée pour qu'ils modifient leur makefile.
Le site de la compétition contient que des liens morts ou des confluence checker FO.
Il est très dommage qu'il n'existe pas de confluence checker HO qui passe des système non linéaire. En particulier aucune technique qui repose sur les paires critiques.
De manière générale on manque de spécialiste sur la confluence (JP n'est plus aussi actif).
Trouver un stagiaire ou un doctorant pour creuser ces problématiques.

## AC in lambdapi
Un stagiaire arrive de mi-février à juillet. (TODO: lui trouver un bureau).
Les arbres de décisions peuvent poser des problèmes quand on ajoute successivement plein de règles pour un même symbole (cf utilisation universo). Nécessité de développer un mécanisme pour incrémentalement augmenter l'arbre de décision avec une nouvelle règle.
Informer le stagiaire qu'il y a une certaine "hostilité" vis à vis des arbres de décisions dans l'équipe. L'enjeu du stage est d'expérimenter pour détruire cette septicité (ou la confirmer).


## Tactics in lambdapi
Nécessiter d'écrire la documentation pour chaque tactique.
Début de "user manual" par Rodolphe qui explique en détail les tactiques.
Faut-il un tutoriel pour Dedukti ?
-> Maintenant que c'est un prouveur interactif, il faudrait, oui.
Avant, il faudrait une bibliothèque minimale avec un encodage des entiers, des listes, etc.
Besoin d'une "induction du pauvre" pour pouvoir faire des preuves qui ressemblent à Coq.
-> Possibilité de stage: écrire une lib standard.
Peut-être partir d'une bibliothèque existante (premier chapitres du bouquin de Peirce, SSReflect, etc). Cela permet de montrer la puissance de la réécriture aux gens qui ont développé ces librairies.
Deux cas d'usage de l'écriture des preuves:
- voir les tactiques dont on a besoin pour être efficace dans la preuve modulo réécriture.
- avoir une lib standard pour que les utilisateurs puissent jouer avec lambdapi.
Guillaume: "Mais au fait, c'est quoi une preuve dans lambdapi ?"
Voir le système de Gilles et Werner (implémenté par Raphaël) -> on peut prouver False dans un système terminant confluent.
Long débat...


## Unification
Rodolphe a commencé une branche où il devine des prédicats pour l'induction avec quelques heuristiques qui marchent pour les cas simples.
Franck va essayer de reprendre le code.
Objectif: faire passer les arguments implicites et l'induction. Minimum vital pour faire une release.
Pour les arguments implicites: ajouts automatique d'underscores at lexing time.
Faire une session sur le papier de Norell.
Bruno, CTT : écrire des ensembles simpliciaux est très très difficile.
On voudrait pouvoir unifier automatiquement mais il faut pouvoir proposer des tactiques pour aider le système à unifier.

## Interface pour lambdapi
Emilio a avancé, c'est intégré dans lambapi.
Encore un peu de travail sur les tactiques. D'ici la semaine prochain ça pourrait être bon.
-> Une fois que c'est fait on peut faire une release opam.
A l'installation, un server LSP qui implémente le standard est installé. N'importe quel éditeur peut ensuite implémenter un client (Atom, Emacs, VSCode) pour avoir un mode interactif. Actuellement il existe seulement un client pour Atom mais on aura rapidement le même sous Emacs et un jour sous VSCode aussi. La proposition de mettre Alexis sur ce projet a été refusée.
Possibilité d'écrire rapidement un client minimal qui affiche les informations, même pas proprement.


## Opérateur infixes dans lambdapi
C'est bon, ça marche. Quelques problèmes d'ambiguïté mais pour des symboles raisonnables aucun problème. Possibilité de définir la priorité.
Que des symboles binaires pour l'instant mais c'est suffisant.
Possibilité d'avoir de l'unicode dans les fichiers mais c'est à l'utilisateur de se débrouiller pour les générer. Nécessité de développer un mode éditeur pour les générer facilement pour les gens qui savent pas faire.

