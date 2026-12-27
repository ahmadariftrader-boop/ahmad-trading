# Profit Flip Analysis — 2026-12-27

Sawal: backtests mein kitni losing trades achay profit tak ja kar reverse/flip huin?

Method: har trade ke entry se exit tak M15 bars ka max favourable excursion (MFE) R mein, SL distance ke hisaab se. Half profit ke do matlab: 0.5R, aur TP (~2R) ka aadha = 1R. Hadd: M15 intrabar high/low se MFE thoda zyada gin sakta hai (exit wali candle bhi shamil), is liye numbers upper bound hain.

## December — saaray setups (1,240 trades, 461W / 779L, net -$2,523)

| Losing trades ka MFE | Trades | Losses ka % | Loss $ |
|---|---:|---:|---:|
| 0.25R se kam | 244 | 31% | -$5,925 |
| 0.25–0.5R | 148 | 19% | -$3,569 |
| 0.5–1R | 188 | 24% | -$4,544 |
| 1R+ (TP ka aadha) | 199 | 26% | -$5,117 |

0.5R+ ja kar flip: 387 trades, losses ka 50%.

## Premium 6 — Aug–Nov overlap+NY (101 trades, 36W / 65L, net -$166)

| Losing trades ka MFE | Trades | Losses ka % | Loss $ |
|---|---:|---:|---:|
| 0.25R se kam | 18 | 28% | -$462 |
| 0.25–0.5R | 13 | 20% | -$267 |
| 0.5–1R | 20 | 31% | -$464 |
| 1R+ | 14 | 22% | -$267 |

0.5R+ ja kar flip: 34 trades, losses ka 53%.

## Random combo — September (45 trades, 16W / 29L, net -$108)

29 losses mein se 20 kabhi 0.5R se zyada favour mein nahi gayin, sirf 3 trades 1R+ ja kar flip huin (10%). Yahan masla entry timing tha, profit flip nahi.

## Winning trades pehle against gayin (MAE)

December wins: 38% seedha favour mein, 28% 0.25–0.5R against, 34% 0.5–1R against ja kar jeeteen. Premium wins: 36% / 31% / 33%. Koi win 1R+ against nahi gayi (SL wahi tha).

## Verdict

Haan, bari tadaad hai: December aur Premium data mein takreeban aadhi losing trades 0.5R+ profit tak ja kar flip huin, aur takreeban chothai 1R+ (TP ke aadhe) tak gayin. Is ka matlab breakeven/partial-profit management par test banta hai — lekin September random combo mein ye masla chhota tha, wahan entries hi ghalat theen. MFE upper bound hai, asal capturable profit is se kam hoga.
