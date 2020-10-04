# Description
Une puce PCF8574 est au cœur de chacun des 4 sous-modules. Elle permet de contrôler 8 bits en entrée ou en sortie simplement en la connectant sur le bus I2C. De plus, ces sous-modules disposent d’un header de sélection d’adresse. Les 5 bits les plus significatifs de leur adresse esclave sont inchangeables et valent « 0b01000XXX », tandis que les trois bits les moins significatifs sont programmables à l’aide de cavaliers. 

Lorsqu’un cavalier est placé, le bit correspondant vaut un niveau logique haut « 1 ». Lorsque ce cavalier est retiré, ce bit vaut un niveau logique bas « 0 ». La plage d’adresses valides est donc de 0x40 à 0x47. L’octet de chaque PCF8574, ainsi que deux broches connectées à la masse sont disponibles sur le header de données correspondant. Ces headers sont disposés de façon à pouvoir facilement connecter un câble plat standard de 10 broches.

# Utilisation
Code...