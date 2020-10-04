# Descrption
Les pannes logicielles correspondent à un bris de protocole entre l’application et le module IPS-100. C'est-à-dire que l’un des deux côtés n’a pas reçu le bon nombre de données, n’a pas reçu les données dans les délais établis ou n’a pas reçu les données dans l’ordre attendu. Un mécanisme de correction pour ce type de pannes est implémenté dans le logiciel pilote. Il permet de rétablir la connexion avec l’appareil sans interrompre les autres processus en cours. Les pannes logicielles peuvent être causées de deux façons. Des captures d’écrans sont disponibles.

## Déconnexion de l'appareil
Il est possible que l’usager déconnecte accidentellement le module IPS-100. Les étapes du mécanisme de rétablissement du lien virtuel sont les suivantes. 
1. Rebrancher le module IPS-100 via son connecteur Micro-USB.
2. Interagir avec l’appareil en effectuant n’importe quelle requête.
3. Entrer le numéro du port COM virtuel utilisé lorsque la console affiche « Entrez le numéro du port COM : ».

Une fois ces étapes complétées, la connexion est rétablie et l’application peut continuer. Il est important de noter que **la commande envoyée à l’étape 2 ne sera pas complétée** et aura toujours le code de résultat « 0x12 (LPC_LOST) » de type « ERREUR ». 

## Erreur de temporisation
Les erreurs de temporisation correspondent à une mauvaise temporisation du flux des données entre l’application et le matériel. Bien que ce type d’erreur soit très rare, un mécanisme de correction est implémenté dans le logiciel pilote. Ce mécanisme est presque identique à celui utilisé pour les déconnexions accidentelles. Les étapes sont pareilles, mais le code de résultat est « 0x13 (LPC_ERROR) » de type « ERREUR ».

# Images
![Déconnexion accidentelle](https://i.imgur.com/77cyGlU.png)
<br/>**_Déconnexion accidentelle_**<br/><br/>

![Code de résultat « 0x12 (LPC_LOST) »](https://i.imgur.com/tJWUEgZ.png)
<br/>**_Code de résultat « 0x12 (LPC_LOST) »_**<br/><br/>

![Erreur de temporisation](https://i.imgur.com/3cpHLdH.png)
<br/>**_Erreur de temporisation_**<br/><br/>