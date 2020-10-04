# Descrition
Afin de faciliter l’utilisation du IPS-100, un logiciel pilote, agissant comme traducteur entre l’application et le matériel, est fourni. Ce logiciel est construit en 3 couches distinctes. La puce LPC1769, quant à elle, est préalablement programmée pour rendre ses périphériques accessibles par logiciel pilote. Donc, il ne sera jamais nécessaire de modifier son contenu. 

## Couche supérieure
Cette couche contient les méthodes publiques offertes à l’utilisateur. Les méthodes qu’elle contient sont construites de façon à minimiser la complexité de leurs paramètres d’entrée. Par exemple, bien que la mémoire EEPROM soit connectée sur le bus I2C et ait une adresse esclave, les méthodes qui permettent d’interagir avec elle ne requièrent pas cette adresse en paramètre d’entrée. Dans ce cas, l’adresse esclave est ajoutée au début de chaque trame. Les autres méthodes de cette couche agissent de façon similaire. En d’autres mots, cette couche transforme les paramètres reçus en trames génériques avant de les relayer à la couche intermédiaire.

## Couche intermédiaire
Cette couche s’occupe du séquencement et de la temporisation des données. Par exemple, dans certains cas, une requête d’écriture provenant de la couche supérieure peut contenir jusqu’à 2048 octets. Afin de respecter les limitations du port COM virtuel (64 octets à la fois), cette trame est sectionnée en petits paquets. Ceux-ci sont ensuite relayés à la couche inférieure. La séquence inverse est utilisée pour reconstruire les trames lors d’une requête de lecture.

## Couche inférieure
Cette couche gère l’envoi et la réception des données sur le port COM virtuel. Elle appelle des méthodes de bas niveau fournies par le système d’exploitation Windows pour communiquer avec le IPS-100. Cette couche s’occupe aussi de détecter la présence d’un module IPS-100.

# Images
![Couches du logiciel pilote](https://i.imgur.com/aEZi5rr.png)
<br/>**_Couches du logiciel pilote_**<br/><br/>