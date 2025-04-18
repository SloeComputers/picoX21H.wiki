|Offset|Field|Bits|Dimensions|Description|
|---|---|---|---|---|
| 01 | TEST | |
| 08 | KON CH# | |
| 0F | NE x NFRQ | |
| 10 | CLKA1 | |
| 11 | CLKA2 | |
| 12 | CLKB | |
| 20-3C | `RL xxxxxx` | 2 | 8 | |
| 20-3C | `xx FB xxx` | 3 | 8 | |
| 20-3C | `xxxx CONECT` | 3 | 8 | |
| 21-3D | `x KC` | 7 | 8 | |
| 22-3E | `KF xx` | 6 | 8 | |
| 23-3F | ` x PMS xxxx` | 3 | 8 | |
| 23-3F | ` xxxxxx AMS` | 2 | 8 | |
| 40-5F | `x DT1 xxxx` | 3 | 4 x 8 | Detune 1 |
| 40-5F | `xxxx MUL` | 4 | 4 x 8 | Phase multiply |
| 60-7F | `x TL` | 7 | 4 x 8 | EG Total level |
| 80-9F | `KS xxxxxx` | 2 | 4 x 8 | EG Key scaling |
| 80-9F | `xxx AR` | 5 | 4 x 8 | EG Attack rate |
| A0-BF | `AMS-EN xxxxxxx` | 1 | 4 x 8 | EG Amplitude modulation enable |
| A0-BF | `xxx D1R `| 5 | 4 x 8 | EG First decay rate |
| C0-DF | `DT2 xxxxxx` | 2 | 4 x 8 | Detune 2 |
| C0-DF | `xxx D2R` | 5 | 4 x 8 | EG Second decay rate |
| E0-FF | `D1L xxxx` | 4 | 4 x 8 | EG First decay level (3 dB) |
| E0-FF | `xxxx RR` | 4 | 4 x 8 | EG Release rate |