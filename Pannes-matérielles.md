# Description
Lorsque le module IPS-100 a été assemblé et testé, les pannes matérielles sont peu probables. Toutefois, une négligence physique ou une négligence des valeurs maximales en tension et en courant pourrait endommager les composants. Il est aussi possible d’avoir accidentellement installé la mauvaise version d’un composant. L’application de test est très utile pour vérifier le fonctionnement des périphériques. Les pièces susceptibles de subir des pannes matérielles sont présentées ci-dessous.

## EEPROM
Il existe plusieurs modèles de mémoires EEPROM « 24LCXX ». Puisqu’ils requièrent 2 octets pour leur pointeur interne, tous les modèles ayant une capacité se situant entre 2Kbit et 256Kbit sont compatibles avec le module IPS-100. Cependant, l’appareil est conçu pour être utilisé avec le modèle 24LC256 et ne dispose pas d’un mécanisme empêchant l’écriture à une adresse invalide. 

Pour s’assurer que la mémoire fonctionne correctement, il est possible d’écrire un octet à l’adresse 0xFFFF et d’ensuite lire la valeur présente à cette adresse. L’octet lu devrait égal à l’octet écrit. Si ce n’est pas le cas, la mémoire EEPROM n’a probablement pas une capacité de 256Kbit.  

## Connecteur DB9
Puisque les broches des connecteurs DB9 mâles et femelles sont inversées horizontalement, il est très important d’installer un connecteur mâle. Si la mauvaise pièce est choisie, des courts-circuits risquent de se produire et d’endommager les circuits intégrés MAX233.

## I/O expanders
Deux raisons peuvent expliquer pourquoi un I/O expander ne répond pas à son adresse I2C. Premièrement, il est possible qu’il y ait un conflit causé par un autre I/O expander ayant la même adresse I2C. Pour régler ce problème, il faut simplement modifier l’adresse de l’un des circuits intégrés à l’aide des cavaliers. Deuxièmement, un I/O expander pourrait être endommagé si une tension supérieure à 5.5V est appliquée sur une de ses broches. Dans ce cas, il faut simplement le remplacer.

## Bus Motorola
Contrairement aux autres périphériques, les broches du bus Motorola sont connectées directement au contrôleur central LPC1769. Puisque les broches du LPC1769 fonctionnent en logique 0-3.3V et sont résistantes à des tensions allant jusqu’à 5V, la marge d’erreur est mince. Conséquemment, la plaquette LPC1769 doit être remplacée pour réparer ce périphérique en cas de bris. 