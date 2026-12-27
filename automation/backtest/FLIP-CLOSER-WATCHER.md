# Flip-Closer Watcher — Backtest (2026-12-27 raat)

Muhammad ka system: ek watcher har 15 minute market check kare. Sirf wo trades jo
**1 ghantay se zyada open** hon, **0.5R se zyada profit** tak gayi hon, aur ab neeche
aa rahi hon — indicator confirmation ke saath ke opposite trend dominant ho gaya hai —
un ko wahin close kar do. Monday live plan unchanged, ye research hai.

## Variants (mechanical definitions)

Sab variants mein watcher har M15 bar close par check karta hai, trade ki umar
>= 1 ghanta aur MFE > 0.5R lazmi hai (C/D ke ilawa). Close us bar ke close price par.

- **A — EMA+RSI:** M15 close EMA20 ke opposite side par **aur** RSI14 50 ke opposite.
- **B — Simple:** price wapas entry ke neeche (current R <= 0).
- **C — Breakeven 1R:** MFE 1R par SL entry par; price entry par wapas aaye to 0R exit.
- **D — Partial 1R:** MFE 1R par aadhi position 1R par band, baaki original exit.
- **E — Muhammad spec:** current profit <= 0.25R ya MFE ke 50% se neeche, **aur**
  M15 close EMA20 ke opposite, **aur** RSI ya MACD histogram opposite — close.

Rules baaki wahi: $25 risk, max 2 open, -$50 daily stop, halal close, overlap+NY
(December all-setups pool uncapped hai jaisa original backtest tha). Early close se
cap free honay par nayi trades bhi simulate huin. Commission model nahi, sirf spread.

## Premium 6 — Aug–Nov, Daily Bias+H4 (44 trades, base +$349)

| Variant | Net $ | Avg %/mo | Early close | Bachaya $ | Khoya $ | TP hoti | Worst day | Max DD |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Base | +349 | +0.87% | 0 | — | — | — | -$54 | $108 |
| A EMA+RSI | +347 | +0.87% | 5 | -7 | -5 | 0 | -$54 | $108 |
| B Simple | +285 | +0.71% | 9 | +56 | +121 | 2 | -$54 | $83 |
| C Breakeven | +315 | +0.79% | 6 | +75 | +110 | 2 | -$54 | $83 |
| D Partial | +292 | +0.73% | 21 | +88 | +146 | 13 | -$54 | $83 |
| E Muhammad spec | +346 | +0.86% | 7 | +4 | +8 | 0 | -$54 | $108 |

## Random combo 12 — Jul–Dec, Daily Bias+H4 (base 138 trades, +$773)

| Variant | Trades | Net $ | Avg %/mo | Early close | Bachaya $ | Khoya $ | TP hoti | Worst day | Max DD |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Base | 138 | +773 | +1.29% | 0 | — | — | — | -$59 | $255 |
| A EMA+RSI | 151 | +683 | +1.14% | 49 | +224 | +300 | 5 | -$54 | $229 |
| B Simple | 147 | +651 | +1.09% | 30 | +150 | +337 | 2 | -$61 | $234 |
| C Breakeven | 142 | +716 | +1.19% | 18 | +162 | +129 | 1 | -$59 | $229 |
| D Partial | 139 | +736 | +1.23% | 57 | +182 | +215 | 24 | -$59 | $227 |
| E Muhammad spec | 149 | +731 | +1.22% | 42 | +189 | +330 | 3 | -$54 | $227 |

## December — saaray setups uncapped (1,240 trades, base -$2,523)

| Variant | Net $ | Early close | Bachaya $ | Khoya $ | TP hoti | Worst day | Max DD |
|---|---:|---:|---:|---:|---:|---:|---:|
| Base | -2,523 | 0 | — | — | — | -$964 | $3,547 |
| A EMA+RSI | -2,051 | 384 | +4,796 | +4,324 | 82 | -$790 | $2,529 |
| B Simple | -1,998 | 372 | +4,411 | +3,885 | 57 | -$824 | $2,899 |
| C Breakeven | -2,703 | 278 | +4,143 | +4,322 | 79 | -$896 | $3,707 |
| D Partial | -1,227 | 527 | +4,321 | +3,026 | 247 | -$821 | $2,126 |
| E Muhammad spec | -2,148 | 417 | +5,043 | +4,668 | 86 | -$780 | $2,712 |

"Bachaya" = early-closed trades jo asal mein loss par band hotin, un par kitna bacha.
"Khoya" = early-closed trades jo asal mein profit par band hotin, un ka kitna munafa gaya.
"TP hoti" = early-closed trades jo asal mein TP tak jatin.

## Verdict — seedha jawab

**Flip-closer quality pools mein faida nahi deta, net ghata deta hai.**
Premium par har variant base se peeche hai (E sab se qareeb: +$346 vs +$349).
Random combo par bhi har variant peeche hai (D partial sab se qareeb: +$736 vs +$773).

Wajah: watcher jin trades ko bachata hai, un se zyada munafa un trades ka khota hai
jo dip ke baad recover karke TP/profit par band hotin. December ke uncapped pool
mein (jahan har setup bina filter chal raha tha) flip-closer nuqsan kam karta hai —
D partial -$2,523 se -$1,227 — lekin wo pool phir bhi boht negative hai; wahan
masla management nahi, entry quality hai.

Ek asal faida har jagah mila: **drawdown kam hota hai** (random combo $255 se
$227-234, Premium $108 se $83 breakeven/partial par). Yani flip-closer munafa
barhane ka tool nahi, risk smooth karne ka tool hai — qeemat kuch munafa hai.

Recommendation: live mein abhi flip-closer na lagao. Agar agle weekend drawdown
smooth karna priority ho to partial-1R (D) sab se kam nuqsan wala option hai,
pehle live week ke data par dobara check karke.

Hadd: M15 bar close par check hai, intrabar MFE upper bound hai, sample chhota hai
(Premium 44 trades). Code/data: hidden_files/flip-closer/.
