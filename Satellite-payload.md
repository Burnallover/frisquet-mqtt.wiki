NEW

| Payload Type                    | Fields                                     | Bytes |
|----------------------------------|--------------------------------------------|-------|
| SatelliteInitMessage             | `static_part: [u8; 7]`, `message_part: [u8; 3]`                     | 17    |
| SatelliteInitEmptyMessage        | `data: Vec<u8>`                           | 8     |
| SatelliteAssocationAnnounceMessage | `unknown: u8`, `version: [u8; 3]`                                 | 10    |
| SatelliteSetTemperatureMessage   | Various fields representing temperature-related data | 23    |
| SatelliteUnknowMessage           | `data: Vec<u8>`                           | _     |

OLD
| Payload Type                                | Hexadecimal Code                                   | Number of Bytes |
|---------------------------------------------|----------------------------------------------------|-----------------|
| **SatelliteInitMessage**                    | `17800819E40117A0290015A02F00040800B200AA002400C6` | 17              |
| **SatelliteInitEmptyMessage**               | `0800`                                             | 8               |
| **SatelliteAssocationAnnounceMessage**      | `0A000000`                                         | 10              |
| **SatelliteSetTemperatureMessage**          | `170800`                                           | 23              |
| **SatelliteUnknowMessage**                  | `01020304` (Placeholder data)                      | 6               |

