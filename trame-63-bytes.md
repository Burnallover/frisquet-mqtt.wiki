Format de la trame 63 octets Satellite (08h)  vers Chaudière (80h) à destination de Connect (7Eh):

| Dest| Src| Id |inc |Dest |Type |4 u8          |4 u8           |nb data        |Confort  |Réduit    |H.Gel  |Mode |00  |Dimanche  |Lundi  |Mardi |Mercredi         |Jeudi               | Vendredi          |Samedi|
|------|----|---|----|------|------|-----------|-------------|--------------|---------|----------|-------|--------|----|------------|------|---|----|----|----|---|
| 80  | 08  |1A |F8 | 7E  | 17    | A1540015 | A1540018  | 30 (48 datas) | 9B (20.5) | 7D (17.5) | 64 (15) | 0525 | 00 |0700E0FFFFFF |0300060080FF |0300060080FF |0300060080FF |0300060080FF |0300060080FF |0700E0FFFFFF |


Codage de la programmation hebdomadaire :

exemple Lundi : 6 octets par jour = 48bits => 0.5heure/bit  (ex: Confort 8h30-9h30 + 19h30-1h):

03 00 06 00 80 FF => Lecture de chaque mot en **LSB first** : 
|11000000 |00000000 |01100000 |00000000 |00000001 |11111111|
|-----------|------------|-----------|------------|-----------|----------|
|1h             |                 |8h30/9h30|               |       19h30|                |



| Bytes|  valeur  |     Description     | Commentaire|
|-----------|------------|-----------|------------|
|    01   |   80    |Adresse de destination|           |
|    02   |   7E    |Adresse source|           |
|    03   |   4B    |Request Id|           |
|    04   |   D8    |Numéro de message|           |
|    05   |   08    |Destinataire final|           |
|    06   |   17    |Types ?|           |
|    07 - 10  |   A1540015    |     ?                |           |
|    11 - 14 |   A1540018    |      ?               |           |
|    15   |   30    |      nb de bytes restant      |           |
|    16   |   8C    |                     |           |
|    17   |   78    |                     |           |
|    18   |   46    |                     |           |
|    19   |   05    |                     |           |
|    20   |   25    |                     |           |
|    21   |   00    |                     |           |
|    22   |   00    |                     |           |
|    23   |   00    |                     |           |
|    24   |   FF    |                     |           |
|    25   |   FF    |                     |           |
|    26   |   FF    |                     |           |
|    27   |   1F    |                     |           |
|    28   |   00    |                     |           |
|    29   |   C0    |                     |           |
|    30   |   FF    |                     |           |
|    31   |   FF    |                     |           |
|    32   |   FF    |                     |           |
|    33   |   1F    |                     |           |
|    34   |   00    |                     |           |
|    35   |   C0    |                     |           |
|    36   |   FF    |                     |           |
|    37   |   FF    |                     |           |
|    38   |   FF    |                     |           |
|    39   |   1F    |                     |           |
|    40   |   00    |                     |           |
|    41   |   C0    |                     |           |
|    42   |   FF    |                     |           |
|    43   |   FF    |                     |           |
|    44   |   FF    |                     |           |
|    45   |   1F    |                     |           |
|    46   |   00    |                     |           |
|    47   |   C0    |                     |           |
|    48   |   FF    |                     |           |
|    49   |   FF    |                     |           |
|    50   |   FF    |                     |           |
|    51   |   3F    |                     |           |
|    52   |   00    |                     |           |
|    53   |   80    |                     |           |
|    54   |   FF    |                     |           |
|    55   |   FF    |                     |           |
|    56   |   FF    |                     |           |
|    57   |   3F    |                     |           |

