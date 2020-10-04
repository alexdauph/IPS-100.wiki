# Description
Le transfert de données se fait selon un protocole de communication sur mesure. Toutes les requêtes sont initiées à partir de l’application programmée par l’utilisateur. Le module IPS-100 ne fait que répondre à ces requêtes. D’abord, l’application envoie une requête au IPS-100, lui indiquant son intention. Si le module reconnaît celle-ci, il envoie un accusé de réception. Les données sont ensuite transférées. Un [code de résultat](https://github.com/alexdauph/IPS-100/wiki/Codes-de-résultat), indiquant le succès ou l’erreur rencontrée, est inséré dans chaque transaction à des fins de déverminage. Un diagramme du protocole de communication est disponible.

# Images
![Algorithme](https://i.imgur.com/K5v9sqJ.png)
<br/>**_Algorithme_**<br/><br/>