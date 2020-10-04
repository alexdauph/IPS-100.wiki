# Description
Le tableau suivant représente tous les codes de résultats possibles et leur cause. Ces informations permettent d’obtenir une meilleure idée de ce qui a causé l’erreur. Les codes de résultats ne sont pas considérés comme « panne » puisqu’ils dépendent du montage de l’utilisateur.

|     Code    |     Nom                 |     Résultat         |     Description                                                   |   |
|-------------|-------------------------|----------------------|-------------------------------------------------------------------|---|
|     0x00    |     COM_OK              |     SUCCES           |     Port   COM ouvert                                             |   |
|     0x01    |     COM_ERROR           |     ERREUR           |     Impossible d'ouvrir ce port COM                               |   |
|     0x02    |     COM_FAIL            |     ERREUR           |     Impossible   d'ouvrir le port COM reçu par le constructeur    |   |
|             |                         |                      |                                                                   |   |
|     0x10    |     LPC_RQST            |     SUCCES           |     Requête d'initialisation du LPC                               |   |
|     0x11    |     LPC_PING            |     SUCCES           |     Test pour vérifier la connexion avec le LPC                   |   |
|     0x11    |     LPC_READY           |     SUCCES           |     LPC prêt                                                      |   |
|     0x12    |     LPC_LOST            |     ERREUR           |     Connexion avec le LPC interrompue                             |   |
|     0x13    |     LPC_ERROR           |     ERREUR           |     Bris de protocole entre l'application pilote   et le LPC      |   |
|             |                         |                      |                                                                   |   |
|     0x20    |     I2C_RD              |     SUCCES           |     Lecture I2C                                                   |   |
|     0x21    |     I2C_WR              |     SUCCES           |     Écriture I2C                                                  |   |
|     0x22    |     I2C_READY           |     SUCCES           |     I2C prêt                                                      |   |
|     0x23    |     I2C_ABORT           |     ERREUR           |     Requête I2C annulée                                           |   |
|     0x24    |     I2C_OK              |     SUCCES           |     Requête I2C effectuée avec succès                             |   |
|     0x25    |     I2C_BAD_CNT         |     ERREUR           |     Le LPC n'a pas envoyé le bon nombre de données                |   |
|     0x26    |     I2C_ERROR           |     ERREUR           |     Erreur lors de la transmission des données                    |   |
|     0x27    |     I2C_FAIL            |     ERREUR           |                                                                   |   |
|     0x28    |     I2C_TIMEOUT         |     ERREUR           |                                                                   |   |
|     0x29    |     I2C_NACK            |     ERREUR           |     L'esclave I2C n'a pas répondu à la requête                    |   |
|     0x2A    |     I2C_NO_START        |     ERREUR           |     Impossible de générer une START sur le bus I2C                |   |
|     0x2B    |     I2C_NO_SLAVE        |     ERREUR           |     Aucun esclave I2C n'a répondu à cette adresse                 |   |
|     0x2C    |     I2C_OFLOW           |     ERREUR           |     Nombre d'octets trop élevé                                    |   |
|     0x2D    |     I2C_PTR_ERR         |     ERREUR           |     Erreur lors de placement du pointeur interne                  |   |
|             |                         |                      |                                                                   |   |
|     0x30    |     UART_RD             |     SUCCES           |     Lecture UART                                                  |   |
|     0x31    |     UART_WR             |     SUCCES           |     Écriture UART                                                 |   |
|     0x32    |     UART_MOD_PARAM      |     SUCCES           |     Paramètres UART modifiés                                      |   |
|     0x33    |     UART_MOD_LINES      |     SUCCES           |     Ligne de contrôles RS232 modifiée                             |   |
|     0x34    |     UART_READY          |     SUCCES           |     UART prêt                                                     |   |
|     0x35    |     UART_ABORT          |     ERREUR           |     Requête UART annulée                                          |   |
|     0x36    |     UART_OK             |     SUCCES           |     Requête UART effectuée avec succès                            |   |
|     0x37    |     UART_EMPTY          |     ERREUR           |     Aucune donnée disponible                                      |   |
|     0x38    |     UART_UFLOW          |     AVERTISSEMENT    |     Le FIFO contenait moins de données que demande                |   |
|     0x39    |     UART_OFLOW          |     ERREUR           |     Nombre d'octets trop élevé                                    |   |
|     0x3A    |     UART_BAD_CNT        |     ERREUR           |     Le LPC n'a pas envoyé le bon nombre de données                |   |
|     0x3B    |     UART_ERROR          |     ERREUR           |     Erreur lors de la transmission des données                    |   |
|     0x3C    |     UART_OVERRUN        |     ERREUR           |     Erreur d'écrasement des données ou FIFO plein                 |   |
|     0x3D    |     UART_PARITY         |     ERREUR           |     Erreur de parité                                              |   |
|     0x3E    |     UART_FRAMING        |     ERREUR           |     Erreur de cadrage                                             |   |
|     0x3F    |     UART_GET_CNT        |     ERREUR           |     Requête du nombre d'octets dans le FIFO                       |   |
|             |                         |                      |                                                                   |   |
|     0x40    |     MOTOROLA_RD         |     SUCCES           |     Lecture bus parallèle                                         |   |
|     0x41    |     MOTOROLA_WR         |     SUCCES           |     Écriture bus parallèle                                        |   |
|     0x44    |     MOTOROLA_READY      |     SUCCES           |     Bus parallèle prêt                                            |   |
|     0x45    |     MOTOROLA_ABORT      |     ERREUR           |     Requête bus parallèle annulée                                 |   |
|     0x46    |     MOTOROLA_OK         |     SUCCES           |     Opération effectuée avec succès                               |   |
|     0x48    |     MOTOROLA_UFLOW      |     AVERTISSEMENT    |                                                                   |   |
|     0x49    |     MOTOROLA_OFLOW      |     ERREUR           |                                                                   |   |
|     0x4A    |     MOTOROLA_BAD_CNT    |     ERREUR           |     Le LPC n'a pas envoyé le bon nombre de données                |   |
|     0x4B    |     MOTOROLA_ERROR      |     ERREUR           |     Erreur lors de la transmission des données                    |   |
|     0x4C    |     MOTOROLA_FAIL       |     ERREUR           |     Aucune réponse sur le bus parallèle                           |   |