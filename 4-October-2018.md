# Program:
- termination of rules in iProverModulo files? (G. Genestier, G. Burel)
- new release of Dedukti?
- SizeChangeTool in lambdapi (G. Genestier)
- confluence checking in lambdapi?
- rewriting modulo AC in lambdapi? (Gaspard)
- tactics in lambdapi (Aris, Franck)
- interface for lambdapi (Emilio)
- internship proposals

# CR
## New release of Dedukti?

Quelques dernière PR a merger avant de faire la prochaine (et dernière) release de l' "ancien Dedukti".

François a besoin d'une API bien précise pour faire marcher ses outils (Universo, DkMeta).
Faut-il créer la même API dans le "nouveau Dedukti" ? La charge de travail est estimée à quelques jours.
-> François et Franck se portent volontaires pour créer les features manquantes à lambdapi (règle de réécriture nommées, réécriture paramétrisable, etc)

Syntaxe: Faut-il garder l'ancienne syntaxe et continuer à être capable de la parser ?
Faut-il migrer tous les outils, tous les traducteurs vers la nouvelle syntaxe qui sera la seule à être supportée ?

Gilles: intérêt à avoir deux syntaxes: une "user friendly" pour l'écriture manuelle de preuves et une autre pour la génération automatique de preuve.



