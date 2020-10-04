# Description
D’abord, le circuit intégré LPC1769 émule un port COM en créant une pile USB basée sur la classe CDC « Communication Device Class ». Ce port virtuel est ensuite détectable par l’ordinateur lorsqu’une connexion physique est établie via le connecteur USB. Enfin, la couche inférieure du logiciel pilote fourni avec le module IPS-100 « ouvre » ce port COM pour établir un lien (voir annexe 1.3.1.a). Le transfert de données entre l’ordinateur et le IPS-100 est alors réalisable.

# Images
![Port COM virtuel](https://i.imgur.com/61UVK1t.png)
<br/>**_Port COM virtuel_**<br/><br/>