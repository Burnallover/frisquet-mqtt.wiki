| Byte | Value | Description | Comment |
|---|---|---|---|
| 0 | | Nombre de bytes dans le message | 49 |
| 1 | 0x08 | Adresse de destination | Satellite=0x08 |
| 2 | 0x80 | Adresse de source | Chaudière=0x80 |
| 3 | 0x6E | Request Id | Échange chaudière/Satellite (valeur définie lors de la phase d'association) |
| 4 | 0x10 | Numéro de message | Incrémenté à chaque nouvel échange. Identique au précédent si c'est une réponse |
| 5 | 0x81 | | demande=0x01, réponse=0x81) |
| 6-7 | 0x17 0xnn | Type de message | 0x17=std 0x03=?? (à 1h00 du matin) (0x43=?? (à 4h00 du matin) |
| 8-9 | 0x00 0x61 | Température extérieure x10 | 0x61 = 9,7 (codé sur xx bits ???) |
| 10-11 | 0x00 0x00 | Inconnu | |
| 16-17 | 0x00 0xD6 | Température intérieure x10 | 0xD6 = 21,4 (codé sur xx bits ???) |
| 18-19 | 0x00 0xAF | Température consigne x10 | 0xAF = 17,5 |
| 20 | 0x00 | Inconnu |  |
| 21 | 0x20 | Mode | (0x20=) Mode auto, bit (0=IN), bit (1=OUT),bit 2=? bit 3= ? bit 4= Hors Gel bit 5= Auto |
| 22-23 | 0x00 0x00 | Inconnu | |

| Byte | Valeur | Description         | Commentaire          |
|------|--------|---------------------|----------------------|
| 1-2  | 0x2A05 | Unknown Start       | Two-byte value       |
| 3-4  | 0x0A00 | Outdoor Temperature | Two-byte value       |
| 5    | 0x00   | Unknown             | One-byte value       |
| 6-7  | 0x2304 | Year                | Two-byte value       |
| 8    | 0x23   | Month               | One-byte value       |
| 9    | 0x04   | Day                 | One-byte value       |
| 10   | 0x17   | Hour                | One-byte value       |
| 11   | 0x11   | Minute              | One-byte value       |
| 12   | 0x23   | Second              | One-byte value       |
| 13-15| 0x0000 | Unknown             | Three-byte value     |
| 16-17| 0xC000 | Indoor Temperature  | Two-byte value       |
| 18-19| 0xA000 | Setpoint            | Two-byte value       |
| 20-21| 0x2000 | Unknown             | Two-byte value       |
| 22-24| 0xC604F6 | Signature         | Three-byte value     |
| 25-44| 0x00000000000000000000 | Static Part 2 | Twenty-byte value |
| 45-49| ? | ? | ? |