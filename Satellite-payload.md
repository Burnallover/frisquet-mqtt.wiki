NEW

| Payload Type                     | Hexadecimal Payload                                      | Field Descriptions                                                  | Bytes |
| -------------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------- | ----- |
| Satellite Init Message            | 17800819E40117A0290015A02F00040800B200AA002400C6           | Static Part: [u8; 7], Message Part: [u8; 3]                         | 19    |
| Satellite Init Empty Message      | 08808012380A0002C80A03C80000210C80                          | Data: Vec<u8>                                                       | Variable |
| Satellite Association Announce    | 0A8080D3C802410405D7199E                               | Unknown: u8, Version: [u8; 3]                                       | 11    |
| Satellite Set Temperature Message | 1780801910E8017A0290015A02F00040800B200AA002400C6           | Static Part: [u8; 3], Unknown1: u8, Static Part End: [u8; 3], Unknown2: u8, Message Static Part: [u8; 2], Temperature: i16, Consigne: i16, Unknown Mode1: u8, Hors Gel: bool, Unknown Mode2: u8, Derogation: bool, Soleil: bool, Signature: [u8; 2] | 27    |
| Satellite Unknown Message         | 10A080D3C802410405D7199E                               | Data: Vec<u8>                                                       | Variable |

OLD
| Payload Type                                | Hexadecimal Code                                   | Number of Bytes |
|---------------------------------------------|----------------------------------------------------|-----------------|
| **SatelliteInitMessage**                    | `17800819E40117A0290015A02F00040800B200AA002400C6` | 17              |
| **SatelliteInitEmptyMessage**               | `0800`                                             | 8               |
| **SatelliteAssocationAnnounceMessage**      | `0A000000`                                         | 10              |
| **SatelliteSetTemperatureMessage**          | `170800`                                           | 23              |
| **SatelliteUnknowMessage**                  | `01020304` (Placeholder data)                      | 6               |

