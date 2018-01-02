L'architecture électronique est présentée ci-dessous :

[[elec.png]]


### µC (microcontrôleur)
Le microcontrôleur doit être un *STM32F302C8T6* pour des raison de compatibilité avec le code existant.

L'USB impose l'utilisation d'un quartz de 8MHz.

### Capteurs fin de course (limit switches)

L'utilisation d'un connecteur micromatch 4 pins est recommandée (un connecteur pour les deux capteurs).
Les pull-ups sont internes au µC.

### Pilote moteur pas à pas

Les pilotes seront amovibles sans soudure car ils sont susceptibles de griller (surtout s'ils sont chinois de source douteuse).

Nice to have : sous-pas. La taille des sous pas pourra être commandée par le microcontrôleur ou avec des contacts à fermer avec soudure.

### Moteur pas à pas

connecteur compatible sur la carte.

### Pilote AX12

Les AX12 utilisent un protocole série half-duplex. Un circuit simple peut être trouvé [sur cette carte](https://github.com/TelecomParistoc/Wall-e/blob/master/doc/wall-e_schematic.pdf).
Un seul connecteur AX12 suffit ici.

### USB

connecteur mini-USB (préférable à micro-USB). La pull-up sur D+ doit être pilotée par une sortie du µC.

### Interface utilisateur (UI)

*à discuter*. Il pourrait être intéressant de contrôler la machine sans ordi comme certaines imprimmantes 3D.

### Capteur de pression relatif

Permet d'asservir approximativement la pression dans la cuve à pâte à crêpe pour avoir un flux régulier en sortie d'extrudeur. Il serait préférable qu'il soit relatif pour ne pas être sensible aux variations de pression atmosphérique.

Faisabilité à établir.

### Pilote de pompe

Avec les P-MOSFET dorés.

### Pilote élément chauffant

Prévoir un connecteur avec une sortie numérique et une entrée analogique ainsi que l'alim pour une carte d'extension si ce sous-système se révèle nécessaire.

### Régulateurs DC/DC

Il faut au moins 3.3V et 5V.

