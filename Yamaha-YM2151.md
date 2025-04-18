|Offset|Field|Bits|Offset|Name|Description|
|---|---|---|---|---|---|
| 00    | `........` |||||
| 01    | `XXXXXXXX` | 8 |-| TEST | |
| 02-07 | `........` |||||
| 08    | `XXXXX...` | 5 || SM KON | |
| 08    | `.....XXX` | 3 |-| CH# |
| 09-0E | `........` |||||
| 0F    | `X.......` | 1 |-| NE | Noise enable |
| 0F    | `...XXXXX` | 5 |-| NFRQ | Noise frequency |
| 10    | `XXXXXXXX` | 8 |-| CLKA1 | |
| 11    | `......XX` | 2 |-| CLKA2 | |
| 12    | `XXXXXXXX` | 8 |-| CLKB | |
| 13    | `........` |||||
| 15-17 | `........` |||||
| 20-3C | `XX......` | 2 | 4v | RL | |
| 20-3C | `..XXX...` | 3 | 4v | FB | |
| 20-3C | `.....XXX` | 3 | 4v | CONECT | |
| 21-3D | `.XXXXXXX` | 7 | 4v | KC | |
| 22-3E | `XXXXXX..` | 6 | 4v | KF | |
| 23-3F | `.XXX....` | 3 | 4v | PMS | |
| 23-3F | `......XX` | 2 | 4v | AMS | |
| 40-5F | `.XXX....` | 3 | 4 x 8 | DT1    | Detune 1 |
| 40-5F | `....XXXX` | 4 | 4 x 8 | MUL    | Phase multiply |
| 60-7F | `.XXXXXXX` | 7 | 4 x 8 | TL     | EG total level |
| 80-9F | `XX......` | 2 | 4 x 8 | KS     | EG Key scaling |
| 80-9F | `...XXXXX` | 5 | 4 x 8 | AR     | EG attack rate |
| A0-BF | `X.......` | 1 | 4 x 8 | AMS-EN | EG amplitude modulation enable |
| A0-BF | `...XXXXX` | 5 | 4 x 8 | D1R    | EG first decay rate |
| C0-DF | `XX......` | 2 | 4 x 8 | DT2    | Detune 2 |
| C0-DF | `...XXXXX` | 5 | 4 x 8 | D2R    | EG second decay rate |
| E0-FF | `XXXX....` | 4 | 4 x 8 | D1L    | EG first decay level (3 dB) |
| E0-FF | `....XXXX` | 4 | 4 x 8 | RR     | EG release rate |