NEW
| Payload Type                    | Fields                                                                                                                          | Bytes |
|----------------------------------|----------------------------------------------------------------------------------------------------------------------------------|-------|
| ChaudiereAssociationBroadcast   | `unknown: u8`, `network_id: [u8; 4]`                                                                                            | 11    |
| ChaudiereSondeResponseMessage   | `unknown_start: u8`, `year: u8`, `month: u8`, `day: u8`, `hour: u8`, `minute: u8`, `second: u8`, `data: Vec<u8>`              | 15    |
| ChaudiereSetTemperatureMessageResponse | `unknown_start: [u8; 2]`, `temperature_exterieure: i16`, `unknown: u8`, `year: u8`, `month: u8`, `day: u8`, `hour: u8`, `minute: u8`, `second: u8`, `unknown_1: [u8; 3]`, `temperature: i16`, `consigne: i16`, `unknown_2: [u8; 2]`, `signature: [u8; 3]`, `static_part_2: [u8; 20]` | 49    |
| ChaudiereToSatelliteUnknownMessageResponse | `data: Vec<u8>`                                                                                                                 | 55    |
| ChaudiereUnknownMessage          | `data: Vec<u8>`                                                                                                                 | _     |


OLD
| Payload Type                                | Hexadecimal Code                                                                                                                                         | Number of Bytes |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|
| **ChaudiereAssociationBroadcast**           | `0b0080d3c802410405d7199e`                                                                                                                               | 11              |
| **ChaudiereSondeResponseMessage**           | `0f2080ba408117082304051131172803`                                                                                                                       | 15              |
| **ChaudiereSetTemperatureMessageResponse**  | `310880194881172a050a0000230423171012000000c000be002500c600c604f6000000000000000004f60000000000000000`                                             | 49              |
| **ChaudiereToSatelliteUnknownMessageResponse** | `_` (Pattern not provided)                                                                                                                             | Variable        |
| **ChaudiereUnknownMessage**                 | `310880194881172a050a0000230423171012000000c000be002500c600c604f6000000000000000004f60000000000000000` (Pattern not provided)                     | Variable        |

