| Byte | Valeur | Description | Commentaire |
|---|---|---|---|
| 1 | 0x80 | Adresse de destination | Chaudière |
| 2 | 0x08 | Adresse de source | Satellite |
| 3 | 0x6E | Request Id | échange chaudière satellite définie lors de la phase d'association |
| 4 | 0x10 | Numéro de message | Incrémenté à chaque nouvel échange |
| 5 | 0x01 | Type de message | demande=0x01, réponse=0x81 |
| 6-7 | 0x17 0x03 | Type de message | 0x17=std 0x03=?? (à 1h00 du matin) |
| 8-15 | 0x29 0x00 0x15 0xA0 0x2F 0x00 0x04 0x08 | Inconnu | |
| 16-17 | 0x00 0xD6 | Température intérieure x10 | (codé sur xx bits ???) |
| 18-19 | 0x00 0xAF | Température consigne x10 | (codé sur xx bits ???) |
| 20 | 0x00 | Inconnu | |
| 21 | 0x20 | Mode | 0x20= mode auto, bit 0=IN, bit 1 =OUT,bit 2=?, bit 3= ?, bit 4= Hors Gel, bit 5= Auto |
| 22-23 | 0x00 0x00 | Inconnu | |