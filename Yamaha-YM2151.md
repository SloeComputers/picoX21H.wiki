|Offset|Field|Bits|Dimension|Name|Description|
|---|---|---|---|---|---|
| 00    | `........` |||||
| 01    | `XXXXXXXX` | 8 |-| TEST | |
| 02-07 | `........` |||||
| 08    | `.XXXX...` | 5 |-| SN  | C2 M2 C1 M1 operator key on/off |
| 08    | `.....XXX` | 3 |-| CH# | Voice number for key on/off |
| 09-0E | `........` |||||
| 0F    | `X.......` | 1 |-| NE | Noise enable |
| 0F    | `...XXXXX` | 5 |-| NFRQ | Noise frequency |
| 10    | `XXXXXXXX` | 8 |-| CLKA1 | |
| 11    | `......XX` | 2 |-| CLKA2 | |
| 12    | `XXXXXXXX` | 8 |-| CLKB | |
| 13    | `........` |||||
| 15-17 | `........` |||||
| 18    | `XXXXXXXX` | 8 |-| LFRQ | |
| 19    | `XXXXXXXX` | 8 |-| PMD/AMD | |
| 1A    | `........` |||||
| 1B    | `X.......` | 1 |-| CT2 | Control output 2 |
| 1B    | `.X......` | 1 |-| CT1 | COntrol output 1 |
| 1B    | `......XX` | 2 |-| W | LFO waveform |
| 1C-1F | `........` |||||
| 20-27 | `XX......` | 2 | 8 | RL | |
| 20-27 | `..XXX...` | 3 | 8 | FB | Feedback level |
| 20-27 | `.....XXX` | 3 | 8 | CONECT | Algorithm |
| 28-2F | `.XXXXXXX` | 7 | 8 | KC | Key code |
| 30-37 | `XXXXXX..` | 6 | 8 | KF | Key fraction |
| 38-3F | `.XXX....` | 3 | 8 | PMS | Phase Modulation Sensitivity |
| 38-3F | `......XX` | 2 | 8 | AMS | Amplitude Modulation Sensitivity |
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