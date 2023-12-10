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