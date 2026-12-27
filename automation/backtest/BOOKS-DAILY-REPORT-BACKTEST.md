# Books + Daily Report Prototype — Backtest Jul–Dec 2026

Muhammad approved Sun 2026-12-27 22:55 PKT. Research/prototype only, Monday live plan unchanged.

## Classification
Trend (Buy+Sell) 104, Range 46, News/Fundamental 50. Detail: automation/BUY-SELL-RANGE-BOOKS.md. Evergreen core: GS-128, GS-084, GS-133, GS-051, GS-118, GS-057, GS-054, GS-147, GS-058 (Aug–Dec 4/5+ months positive, in-sample).

## Daily report % formula (roz 13:00 PKT, har symbol alag)
- H4 EMA50 trend: 30 points buy ya sell ko
- Previous day close vs Daily EMA20: 25 points
- H1 EMA50 trend: 20 points
- H1 ADX: <20 = range ko 15; ≥25 = H4 direction ko 15; darmiyan = 7.5/7.5
- Previous day range / ATR14: <0.8 = range ko 10; >1.2 = H4 direction ko 10; darmiyan = 5/5
- Kul 100. Ye score hai, probability nahi — invented precision nahi.

Allocation rule test: buy% ≥60 = Trend Book BUY only; sell% ≥60 = Trend Book SELL only; warna ranging/mixed din = Range Book setups (variant 1) ya no trade (variant 2).

## Sample daily report (Roman English)
### 2026-12-24 13:00 PKT
- XAUUSD: Buyers 50% / Sellers 25% / Ranging 25% (ADX 19.3, prev range/ATR 0.62)
- XAGUSD: Buyers 58% / Sellers 25% / Ranging 18% (ADX 21.7, prev range/ATR 0.67)

### 2026-09-15 13:00 PKT
- XAUUSD: Buyers 0% / Sellers 88% / Ranging 12% (ADX 24.9, prev range/ATR 0.94)
- XAGUSD: Buyers 0% / Sellers 95% / Ranging 5% (ADX 25.7, prev range/ATR 0.82)

### 2026-11-25 13:00 PKT
- XAUUSD: Buyers 0% / Sellers 100% / Ranging 0% (ADX 25.6, prev range/ATR 1.23)
- XAGUSD: Buyers 0% / Sellers 100% / Ranging 0% (ADX 26.8, prev range/ATR 1.43)

## Backtest Jul–Dec 2026 (overlap+NY, $10,000 July start compounding, $25 risk, max 2 open, −$50 daily stop, halal close)

| Variant | Trades | Jul % | Aug % | Sep % | Oct % | Nov % | Dec % | Avg %/mo | Final $ | Worst day | Max DD |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| H1 baseline (all setups) | 407 | +3.30 | +0.80 | -4.85 | -0.13 | +4.52 | +1.68 | +0.89 | $10,516.46 | $-85.48 | $823.96 |
| DailyBias+H4 (all setups) | 240 | +0.31 | +3.68 | +2.97 | +1.56 | -1.24 | -3.03 | +0.71 | $10,414.70 | $-85.48 | $487.39 |
| Books % allocation (range trades) | 389 | -1.53 | +2.86 | +0.03 | -0.59 | -0.24 | -1.40 | -0.14 | $9,906.00 | $-85.48 | $432.48 |
| Books % allocation (range = no trade) | 364 | -1.04 | +1.62 | +1.52 | -0.94 | -0.01 | -0.86 | +0.05 | $10,024.16 | $-85.48 | $338.2 |
| Books majority (range only if max) | 378 | -0.81 | +1.64 | +0.30 | -0.93 | -0.84 | -0.04 | -0.11 | $9,930.16 | $-85.48 | $459.33 |
| Books+Evergreen only | 180 | +0.22 | +1.37 | +3.00 | -0.45 | +0.51 | -1.31 | +0.56 | $10,332.51 | $-69.63 | $417.38 |

Reference: random combo + daily bias base +1.27%/mo (12 setups). All-setups daily bias baseline upar table mein hai.

## Verdict (honest)
- Books % allocation ne daily bias se behtari NAHI di. Range-book trades walay variant ka avg negative raha; range=no-trade variant takreeban flat. Wajah wahi purani: ranging setups spread/false-break mein marte hain, aur % allocation zyada dinon mein trade karwata hai jabke daily bias ranging din bilkul rok deta hai.
- Evergreen-only books variant behtar raha lekin evergreen Aug–Dec data se chune gaye (in-sample), July mein sirf +0.22% — proven nahi.
- Daily report ka % score direction samajhne ke liye useful hai, lekin allocation rule ke tor par daily bias (buy-only/sell-only/range-no-trade) ab bhi mazboot hai.
- Sample 6 months, commission model nahi sirf spread, kuch setups proxy definitions hain, news/fundamental setups backtest trades mein shamil nahi (untestable).
- Recommendation: daily report roz banao information ke liye, lekin live allocation daily bias par rakho. Books classification monitoring ke liye useful hai.