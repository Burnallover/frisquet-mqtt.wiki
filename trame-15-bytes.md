| Byte | Valeur | Description | Commentaire |
|---|---|---|---|
| 1 | 0x80 | Adresse de destination | Chaudière |
| 2 | 0x08 | Adresse de source | Satellite |
| 3 |  | Request Id | accusé de reception |
| 4 | 0x10 | Numéro de message | Incrémenté à chaque nouvel échange |
| 5 | 0x01 | Type de message | demande=0x01, réponse=0x81 |
| 6-7 | 0x17 0x03 |  |  |
| 8 |  |  |  | 
| 9 |  | Année | `23` | 
| 10 |  | Mois | `03` | 
| 11 |  | Jour | `29` | 
| 12 |  | Heure | `16` | 
| 13 |  | Minute | `29` | 
| 14 |  | Seconde | `48` | 
| 15 |  | numéro séquentiel quotidien | change tous les jours a minuit|