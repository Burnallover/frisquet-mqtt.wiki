| Byte | Valeur | Description | Commentaire |
|---|---|---|---|
| 1 | 0x80 | Adresse de destination | Chaudière |
| 2 | 0x20| Adresse de source | Sonde |
| 3 |  | Request Id | Défini lors de la phase d'association |
| 4 | 0x10 | Numéro de message | Incrémenté à chaque nouvel échange |
| 5 | 0x01 | Type de message | demande=0x01, réponse=0x81 |
| 6 | 0x17 |  |  |
| 7 | 0x03 |  |  |
| 8 |  | Année | `23` | 
| 9 |  | Mois | `03` | 
| 10 |  | Jour | `29` | 
| 11 |  | Heure | `16` | 
| 12 |  | Minute | `29` | 
| 13 |  | Seconde | `48` | 
| 14 |  | Mode de chauffe | 20= réduit, 28= confort | 
| 15 |  | numéro séquentiel quotidien | change tous les jours a minuit|
| 16 |  | Signe temp |  | 
| 17 |  | Température | `48` | 