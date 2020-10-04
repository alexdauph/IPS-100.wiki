# Description
La mémoire morte présente sur le module IPS-100 est une puce 24LC256 dont la capacité est de 256 Kbit. Tout comme les PCF8574, la puce 24LC256 est connectée au bus I2C0. Toutefois, son adresse esclave est statique et vaut 0xA0. Les 3 bits d’adresse normalement configurables sont connectés à la masse.

Il est important de noter que les « pages d’écriture » du 24LC256 sont de 64 bits. Une tentative d’écriture supérieure à 64 octets résultera en une perte de données (voir la fiche technique du 24LC256, page 9, section 6.2). À des fins éducatives et pour laisser l’utilisateur développer ses propres algorithmes, le logiciel pilote ne prend pas compte de cette contrainte. Les lectures, quant à elles, ne requièrent aucune intervention particulière. 

# Utilisation
Code...