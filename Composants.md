# Description
Idéalement, le circuit imprimé est manufacturé en entreprise. De cette façon, sa superficie est minimale et l’assemblage est très rapide puisqu’il n’est pas nécessaire d’installer les vias manuellement. Toutefois, [une version plus simple](https://github.com/alexdauph/IPS-100/tree/main/board/v2.0) (traces et espaces plus larges) est disponible si l’usager désire produire le circuit imprimé lui-même avec un procédé maison. Cette version n’a pas d’indicateurs lumineux pour les lignes TXD et RXD du UART1 et UART3.

## Liste des composants
La liste suivante contient le circuit imprimé et tous les composants requis pour assembler un module [IPS-100 v3.0](https://github.com/alexdauph/IPS-100/tree/main/board/v3.0) selon les recommandations. Cependant, certaines pièces ne sont pas essentielles au fonctionnement et peuvent être omises si elles ne sont pas disponibles. D’abord les diodes électroluminescentes ne servent seulement que de témoins lumineux du niveau de tension sur les lignes TXD et RXD des UART1 et UART3. Leur absence ne nuira pas au bon fonctionnement du module. Conséquemment, les comparateurs utilisés pour les alimenter peuvent eux aussi être omis. De plus, les connecteurs machinés femelles, servant de bases pour les circuits intégrés, sont recommandés pour faciliter le remplacement de composants potentiellement défectueux, mais ne sont pas essentiels.
Le prix des composants correspond au prix sur Digikey.ca lorsque les pièces sont achetées individuellement. Des économies substantielles pourraient être réalisées en achetant de grandes quantités.
<br/><br/>

| Qté | Valeur            | Mnémonique                                                            | Numero de pièce   | Boîtier           | Description                                                        | Prix  |
|-----|-------------------|-----------------------------------------------------------------------|-------------------|-------------------|--------------------------------------------------------------------|-------|
| 4   | PINHD-02X03M      | JP1, JP5, JP7, JP8                                                    | PINHD-02X03M      | 02X03M            | Connecteur non-machiné mâle                                        |       |
| 1   | PINHD-02X13M      | JP2                                                                   | PINHD-02X13M      | 02X13M            | Connecteur non-machiné mâle                                        |       |
| 2   | PINHD-01X02M      | JP4, JP13                                                             | PINHD-01X02M      | 01X02M            | Connecteur non-machiné mâle                                        |       |
| 4   | PINHD-02X05M      | JP9, JP10, JP11, JP12                                                 | PINHD-02X05M      | 02X05M            | Connecteur non-machiné mâle                                        |       |
| 2   | LED_BLEU          | LED1,LED4                                                             | LED_E             | LED_1206          | Diode électroluminescente bleue                                    | 1.78  |
| 2   | LED_JAUNE         | LED2,LED3                                                             | LED_E             | LED_1206          | Diode électroluminescente jaune                                    | 1.78  |
| 1   | LPC1769           | M1                                                                    | LPC1769           | LPC1769           | Plaquette LPC1769 d'Embedded Artists                               | 40.08 |
| 1   | MICR-USB_BREAKOUT | M2                                                                    | MICR-USB_BREAKOUT | MICR-USB_BREAKOUT | Adapteur Micro-USB vers trous espacés de 100mil                    | 2.26  |
| 1   | DB9_MALE _90      | M3                                                                    | DB9_MALE _90      | DB9_MALE _90      | Connecteur DB9 mâle 90 degrés                                      | 1.16  |
| 16  | 1K                | R1, R2, R3, R4, R5, R6, R7, R8, R9, R10, R11, R12, R13, R14, R15, R16 | R-US_R1206        | R1206             | Resistance                                                         | 1.57  |
| 4   | 330R              | R17, R18, R19, R20                                                    | R-US_R1206        | R1206             | Resistance                                                         | 0.64  |
| 1   | 24LC256P          | U1                                                                    | 24LC256P          | DIL08             | EEPROM 32K x 8 avec interface I2C                                  | 1.02  |
| 4   | PCF8574P          | U2, U3, U4, U5                                                        | PCF8574P          | DIL16             | Interface parallèle de 8 bits pour entrées/sorties sur bus I2C     | 10.24 |
| 2   | LM393D            | U6, U2                                                                | LM393D            | SO08              | Comparateur double                                                 | 1.16  |
| 2   | MAX233A           | U8, U9                                                                | MAX233ACPP        | DIL20             | Traducteurs de niveau 2x RS-232 à TTL/CMOS et 2x TTL/CMOS à RS-232 | 3.24  |
| 1   |                   |                                                                       | CIRCUIT_IMPRIME   |                   | Circuit imprimé conçu pour le module IPS-100                       | 5.00  |
| 5   |                   |                                                                       | PINHD-01X03F      | 01X03F            | Connecteur machiné femelle                                         |       |
| 3   |                   |                                                                       | PINHD-01X04F      | 01X04F            | Connecteur machiné femelle                                         |       |
| 8   |                   |                                                                       | PINHD-01X08F      | 01X08F            | Connecteur machiné femelle                                         |       |
| 4   |                   |                                                                       | PINHD-01X10F      | 01X10F            | Connecteur machiné femelle                                         |       |
| 2   |                   |                                                                       | PINHD-01X27F      | 01X27F            | Connecteur machiné femelle                                         |       |
|     |                   |                                                                       |                   |                   |                                                                    | 69.93 |

**_Liste des composants_**<br/><br/>

|     Composant      |     Lien Internet                                                                                          |
|--------------------|------------------------------------------------------------------------------------------------------------|
|     LPC1769        |     https://www.digikey.ca/product-detail/en/nxp-usa-inc/OM13085UL/568-12843-ND/5699853                    |
|     DB9            |     https://www.digikey.ca/product-detail/en/assmann-wsw-components/A-DS-09-A-KG-T2S/AE10968-ND/1241804    |
|     Resistances    |     https://www.digikey.ca/product-detail/en/yageo/RC1206JR-071KL/311-1-0KERDKR-ND/735080                  |
|     EEPROM         |     https://www.digikey.ca/product-detail/en/microchip-technology/24LC256-I-P/24LC256-I-P-ND/273431        |
|     PCF8574        |     https://www.digikey.ca/product-detail/en/texas-instruments/PCF8574N/296-13109-5-ND/484957              |
|     LM393          |     https://www.digikey.ca/product-detail/en/texas-instruments/LM393DR/296-1015-1-ND/404839                |
|     MAX233         |     https://www.digikey.ca/product-detail/en/maxim-integrated/MAX233CPP-G36/MAX233CPP-G36-ND/1091245       |
|     LED            |     https://www.digikey.ca/product-detail/en/kingbright/APTR3216PBC-A/754-1169-1-ND/1747886                |
|     USB Micro      |     https://www.digikey.ca/product-detail/en/adafruit-industries-llc/1833/1528-1383-ND/5629431             |

**_Lien Internet_**<br/><br/>

# Images