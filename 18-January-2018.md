**Introduction**

Gilles souligne que le document que j'ai envoyé hier est fort mal nommé puisqu'un ordre du jour doit correspondre à ce qu'il est possible de faire en un jour. De plus, il faut distinguer clairement ce qui relève d'un point de développement et ce qui relève de la recherche. En particulier, les méta-variables et ACU constituent des points de recherche et n'ont que peu leur place dans une réunion comme celle d'aujourd'hui. S'ensuit une discussion dont il ressort que méta-variables n'a pas le même sens pour tous les membres de l'équipe.


## Site web

   * Une réunion a lieu jeudi prochain entre Gilles, François (un troisième de l'équipe peut-être) et Jean-Daniel Fekete pour réfléchir à un site web permettant pour un certain ensemble de lemme d'avoir accès à son énoncé et sa preuve dans un certain nombre de système (Dk, Coq, Matita...).

  * **ADT** : Du coup, il semble peu réaliste de faire une demande d'ingénieur avant la deadline du 31 janvier, puisqu'en fonction du résultat de la réunion, on ne sait pas ce qu'on aimerait que l'ingénieur fasse.

  * **Interpréteur en ligne** (respo Rodolphe et Raphaël) : Pour la visibilité de Dedukti, il serait bien que les gens à qui l'on en parle puisse le tester en ligne. Rodolphe est en train de développer ça (en utilisant JSofOCaml). François signale que Raphaël a déjà fait un truc similaire.

## Les outils

  * **Krajono** (respo François) : Il y a un peu de travail pour le faire fonctionner avec la version actuelle de Matita. Une fois ce travail fait, il est possible de s'entendre avec les développeurs de Matita pour qu'ils le maintiennent de leur côté, puisqu'il s'agit d'un fork de Matita qui ne compte que 5 fichiers de plus. (De notre côté, on s'engage à faire des pull requests si Dedukti évolue). Voir aussi si c'est installable sur Opam.

  * **Holide** (respo François) : Open Theory bouge peu, on met Holide sur GitHub comme un projet à nous et on le maintient.

  * **Focalide** (respo Raphaël et François) : Il semble que Raphaël avait négocié avec François Pessaux qui acceptait de maintenir une sortie Dedukti. Voir ce qu'il en est. Focalize n'est pas sur GitHub mais sur la Forge, voir quel processus on met en place en cas d'évolution de Dedukti (je ne sais pas s'il est possible de faire des pull requests sur la Forge).

  * **Zenon Modulo** (respo Olivier et Guillaume Bury) : Actuellement il n'est pas maintenu. Olivier avait une potentielle stagiaire sur le sujet qui s'est désistée. Il serait bien d'avoir les fichier BWare et d'être capable de regénérer les .dk. Ce projet est critique puisqu'il représente plus de 80% des .dk existants.

  * **CoqInE** (respo Gaspard) : C'est un plug-in de Coq, actuellement on ne traduit plus la librairie standard. Le code est sur GitHub. Une fois qu'il sera fonctionnel, Emilio signalait qu'il existait une possibilité offerte par les développeurs de Coq de faire inclure notre plug-in dans leurs tests, de façon à ce que lorsqu'un changement intervient sur Coq, la modification du plug-in soit faite par eux.

  * **iProver Modulo** (respo Guillaume Burel) : Actuellement la sortie Dedukti ne fonctionne pas, mais c'est en cours de réparation. Il s'agit d'un fork d'iProver qui a beaucoup divergé donc il n'est pas possible de demander aux développeurs de maintenir la sortie Dedukti. En revanche, il est peut-être possible de copier les fichiers générant du Dedukti dans iProver Modulo et de les adapter pour avoir une sortie Dedukti dans iProver directement, qui elle intéressera peut-être Korovin. Il semble pertinent que iProverModulo soit sur le GitHub de l'équipe.

  * **Sigmaid** (respo Raphael) : Raphaël maintient le projet s'il le souhaite.

  * **Verine** (respo Yacine) : On n'en a pas discuté pendant la réunion, l'outil semble connu de peu de membres de l'équipe.

## Intégration continue

  * **Stockage des librairies** (respo François et moi) : Plusieurs propositions ont émergées : faire un dépôt à part sur GitHub, les héberger sur le Cloud du LSV ou utiliser Zenodo (voir le mail d'Emilio)

  * **de Dedukti** (respo moi) : On aimerait une vérification chaque jour où il y a un commit, que Dedukti s'installe sur différentes distributions avec différentes versions d'OCaml et sur l'une d'entre-elle que tous les .dk sont acceptés. Tous c'est sans doute trop, un sous-ensemble des librairies les plus grosses paraît plus raisonnable, mais dans ces cas-là, Gilles souligne que pour des soucis de reproductibilité de l'expérience, il ne faut pas choisir de façon entièrement aléatoire ce sous-ensemble.

  * **des outils tiers** (respo identique à celui de l'outil) : Chaque jour où il y a un commit sur l'un des outils, on veut vérifier que les fichiers que cet outil génèrent sont toujours acceptés par Dedukti. (Mais il ne faut pas mélanger ce test avec le précédent pour pouvoir remonter à la source du problème et le corriger).

  * **Retro-compatibilités des .dk** : La priorité est de réparer les générateurs, l'idée de faire des scripts pour pallier les changements de syntaxe directement dans les .dk est abandonnée, les générateurs doivent s'adapter. Olivier rappelle cependant qu'il est nécessaire d'écrire ces scripts si l'on veut continuer à type-checker le code écrit à la main.

  * **Nouvelle release** : Il est décidé qu'il était prioritaire de réparer les outils avant de faire une nouvelle release et de discuter d'évolution de syntaxe. Rodolphe souligne que cela signifie que les personnes maintenant les outils devront faire le travail 2 fois.

## Installation de Dedukti

  * **Opam** (respo Rodolphe et moi) : On met la dernière release de Dedukti sur le repo officiel d'Opam. D'après Frédéric, il y a des critères stricts pour être acceptés, pas d'après Rodolphe.

  * **Build system** : Rodolphe trouve qu'Oasis est une dépendance trop grosse pour un projet de la taille de Dedukti. François trouve qu'OCamlBuild n'offrait pas autant de possibilité qu'Oasis, d'où le changement qu'il a fait en août.

## Les branches sur GitHub

   * Les releases, la branche master et la branche develop, ça fait 3 "dernières versions" de Dedukti. Il ne me semble pas qu'une décision ferme ait été prise, si ce n'est qu'il faut éviter que master et develop diverge trop et qu'il faudrait donc faire des releases plus fréquentes. Frank signale que pour regarder le code il a cloné master et est surpris d'apprendre qu'il ne s'agit pas du code sur lequel on travaille au quotidien, Rodolphe a vécu la même expérience.

  * **Multiplicité des branches** : Un consensus se dégage sur le fait qu'il y a trop de branches et que cela n'est pas pertinent, beaucoup d'entre-elles étant inactives. Personne n'a été désigné pour le nettoyage et aucune discussion n'a eu lieu pour savoir ce que l'on faisait des branches inactives qui n'ont jamais été mergées.

  * **Code reviewing** : Les membres de l'équipe sont suffisamment responsable pour juger s'il doivent faire une pull-request ou poussé directement, il n'est pas utile de renforcer les contrôles à ce niveau-là.

  * **Mailing lists** : Chacun est responsable de "watch" les repositories qu'il veut (ceux de Dedukti, du site web, de l'implémentation de Rodolphe, des divers outils) et de régler ses emails de notification. Rien n'est envoyé sur une mailing-list par GitHub. Les deux mailing-lists sont cependant conservées pour organiser les réunions notamment, certaines personnes étant sur la mailing-list de l'équipe sans être sur celle de développement et le cas contraire se produit pour les anciens de l'équipe.

## Bindlib

  * **Compatibilité avec le passé** (respo Rodolphe) : Il faudrait s'assurer que tous les fichiers acceptés par Dedukti le sont par l'implémentation utilisant BindLib de Rodolphe (ça semble être le cas) et voir quelles sont les différences en termes de performance.

  * **Compatibilité avec le futur** (respo Gaspard et François) : Il est postulé que si Gaspard arrive à implémenter ACU et François Universo au dessus de l'implémentation utilisant BindLib, c'est que l'usage de BindLib ne freinera pas les développements que l'on souhaitera faire dans le futur.

  * **Maintenir deux implémentations** : Actuellement une implémentation possède des arbres de décision et l'autre BindLib, pendant un temps les deux doivent cohabiter, même si cela demande un peu plus de travail. Rodolphe souligne que son implémentation est bien plus commentée que celle "officielle". Gaspard et François soulignent qu'il n'existe pas de document analogue à la thèse de Ronan pour l'implémentation utilisant BindLib, en particulier au niveau de la stratégie de réduction. Frédéric signale qu'utiliser explicitement la stratégie de réduction Dedukti est un détournement de l'outil.

**Conclusion**

Il reste beaucoup de choses à dire, donc il est proposé de rendre cette réunion bimensuelle en l'organisant un jeudi sur 2 de 13h30 à 15h (c'est-à-dire sur le créneau du séminaire d'équipe).

(compte-rendu par Guillaume)