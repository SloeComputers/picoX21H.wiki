|Offset|Field|Bits|Dimensions|Description|
|---|---|---|---|---|
| 01 | TEST | |
| 08 | KON CH# | |
| 0F | NE x NFRQ | |
| 10 | CLKA1 | |
| 11 | CLKA2 | |
| 12 | CLKB | |
| 40-5F | `x DT1 xxxx` | 3 | 4 x 8 | |
| 40-5F | `xxxx MUL` | 4 | 4 x 8 | |
| 60-7F | `x TL` | 7 | 4 x 8 | Total level |
| 80-9F | `KS xxxxxx` | 2 | 4 x 8 | Key scaling |
| 80-9F | `xxx AR` | 5 | 4 x 8 | |
| A0-BF | `AMS-EN xxxxxxx` | 1 | 4 x 8 | |
| A0-BF | `xxx D1R `| 5 | 4 x 8 | |
| C0-DF | `DT2 xxxxxx` | 2 | 4 x 8 | |
| C0-DF | `xxx D2R` | 5 | 4 x 8 | Second decay rate |
| E0-FF | `D1L xxxx` | 4 | 4 x 8 | First decay level (3 dB) |
| E0-FF | `xxxx RR` | 4 | 4 x 8 | Release rate |