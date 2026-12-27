# Combo Search Aug–Dec 2026 — 200 Gold+Silver Setups

## Roman English summary (Muhammad ke liye)

**33,637 combos** proper simulation se test hue (greedy + random seed 20261227 + genetic). In mein se 25,015 combos har month positive rahe — lekin ye **in-sample** hai: combos isi Aug–Dec data par chune gaye hain.

Top combo ka average **+4.27%/month** aaya, account $10,000 se **$12,325** — lekin holdout test mein ye pattern toot gaya (neeche dekho). **Consistent ~3%/month proven nahi hai.** Ye numbers selection ka natija hain, edge ka saboot nahi.

## Rules / method
- Sessions: sirf London+NY overlap 18:00–22:00 PKT + New York 22:00–02:30 PKT (premium monthly work se comparability).
- Account $10,000 August start, month-to-month compounding balance par %; risk fixed $25/trade (balance ke saath scale nahi kiya).
- RR per setup 1:1.8–2.3, trend filter H1 EMA50 per symbol, max 2 trades open, −$50 daily stop (realized), halal close 02:30 PKT, Friday close-out.
- Data: cTrader XAUUSD+XAGUSD M15/H1/D1, wahi engine/definitions jo 200-setup backtest aur premium monthly replays mein thay. December 1–24 Dec tak.
- 200 setups mein se 42 untestable (news/COT/ETF/yields waghera), 158 testable (66 mechanical, 92 proxy). Overlap+NY trend-filtered trades 119 setups se aaye, kul 2,466 raw trades.
- Har combo proper simulation se evaluate hua (cap + daily stop interactions ke saath), sirf setup P/L jama nahi kiya.
- Objective: har month positive, average monthly $ zyada, worst month par bonus/penalty.

## Top 10 combos (deduped, har month positive, in-sample)

| # | Setups | Trades | Aug % | Sep % | Oct % | Nov % | Dec % | Avg %/mo | Final $ | Worst day $ |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 21 | 235 | +4.35% | +3.73% | +3.54% | +6.03% | +3.34% | +4.20% | $12,280.54 | $-64 |
| 2 | 24 | 252 | +4.73% | +3.45% | +3.39% | +5.77% | +4.02% | +4.27% | $12,324.76 | $-76 |
| 3 | 24 | 232 | +4.62% | +3.87% | +4.11% | +4.10% | +3.53% | +4.05% | $12,193.48 | $-77 |
| 4 | 24 | 247 | +4.41% | +3.86% | +3.57% | +5.26% | +3.49% | +4.12% | $12,234.09 | $-76 |
| 5 | 23 | 237 | +4.92% | +3.48% | +3.66% | +5.31% | +3.58% | +4.19% | $12,275.77 | $-77 |
| 6 | 21 | 228 | +4.21% | +3.72% | +3.75% | +5.44% | +3.32% | +4.09% | $12,215.83 | $-63 |
| 7 | 22 | 227 | +4.88% | +3.95% | +3.62% | +4.33% | +3.47% | +4.05% | $12,195.00 | $-77 |
| 8 | 24 | 237 | +4.68% | +3.89% | +3.90% | +4.03% | +3.50% | +4.00% | $12,164.76 | $-77 |
| 9 | 21 | 221 | +4.63% | +3.81% | +3.93% | +4.14% | +3.62% | +4.03% | $12,182.27 | $-77 |
| 10 | 23 | 231 | +3.99% | +3.71% | +3.70% | +5.61% | +3.35% | +4.07% | $12,206.59 | $-63 |

### Top 10 ki setup lists
- **Combo 1** (21 setups): GS-015, GS-017, GS-037, GS-039, GS-049, GS-051, GS-054, GS-058, GS-066, GS-067, GS-071, GS-082, GS-083, GS-099, GS-109, GS-126, GS-128, GS-131, GS-133, GS-136, GS-147
- **Combo 2** (24 setups): GS-006, GS-015, GS-017, GS-025, GS-037, GS-039, GS-051, GS-053, GS-054, GS-058, GS-063, GS-066, GS-067, GS-071, GS-082, GS-083, GS-099, GS-100, GS-109, GS-118, GS-126, GS-128, GS-131, GS-147
- **Combo 3** (24 setups): GS-001, GS-013, GS-015, GS-017, GS-037, GS-039, GS-051, GS-054, GS-058, GS-063, GS-066, GS-067, GS-071, GS-082, GS-083, GS-099, GS-109, GS-118, GS-122, GS-126, GS-128, GS-131, GS-138, GS-147
- **Combo 4** (24 setups): GS-006, GS-013, GS-015, GS-017, GS-025, GS-037, GS-039, GS-051, GS-054, GS-058, GS-063, GS-066, GS-071, GS-082, GS-083, GS-099, GS-100, GS-109, GS-118, GS-122, GS-126, GS-128, GS-131, GS-147
- **Combo 5** (23 setups): GS-001, GS-015, GS-017, GS-037, GS-039, GS-051, GS-053, GS-054, GS-058, GS-063, GS-066, GS-067, GS-069, GS-071, GS-082, GS-083, GS-099, GS-109, GS-118, GS-126, GS-128, GS-131, GS-147
- **Combo 6** (21 setups): GS-013, GS-015, GS-017, GS-037, GS-039, GS-049, GS-051, GS-054, GS-058, GS-063, GS-066, GS-067, GS-071, GS-082, GS-083, GS-109, GS-126, GS-128, GS-131, GS-136, GS-147
- **Combo 7** (22 setups): GS-015, GS-017, GS-025, GS-037, GS-039, GS-051, GS-054, GS-058, GS-063, GS-066, GS-067, GS-071, GS-082, GS-083, GS-099, GS-109, GS-118, GS-122, GS-126, GS-128, GS-131, GS-147
- **Combo 8** (24 setups): GS-001, GS-015, GS-017, GS-037, GS-039, GS-051, GS-054, GS-058, GS-063, GS-066, GS-067, GS-071, GS-082, GS-083, GS-086, GS-099, GS-109, GS-118, GS-122, GS-126, GS-128, GS-131, GS-136, GS-147
- **Combo 9** (21 setups): GS-001, GS-015, GS-017, GS-025, GS-037, GS-039, GS-051, GS-054, GS-058, GS-066, GS-067, GS-071, GS-082, GS-083, GS-099, GS-109, GS-126, GS-128, GS-131, GS-136, GS-147
- **Combo 10** (23 setups): GS-015, GS-017, GS-037, GS-039, GS-049, GS-050, GS-051, GS-054, GS-058, GS-063, GS-066, GS-067, GS-071, GS-082, GS-083, GS-099, GS-109, GS-116, GS-126, GS-128, GS-131, GS-136, GS-147

## Holdout check — asal imtihan

Combos ko kuch months par chun kar baaki unseen months par check kiya gaya:

- **select Aug-Oct, holdout Nov-Dec** (29,696 combos): top combo months $ [515, 559, 543, 448, -161]
- **select Aug-Nov, holdout Dec** (31,483 combos): top combo months $ [495, 487, 524, 719, 19]
- **leave-Aug-out** (32,133 combos): top combo months $ [112, 454, 454, 917, 400]
- **leave-Sep-out** (32,447 combos): top combo months $ [559, -286, 589, 686, 697]
- **leave-Oct-out** (37,185 combos): top combo months $ [469, 419, -44, 888, 478]
- **leave-Nov-out** (30,350 combos): top combo months $ [542, 407, 416, -103, 550]
- **leave-Dec-out** (31,483 combos): top combo months $ [495, 487, 524, 719, 19]

Natija: Aug–Oct par chune gaye top combos November mein plus lekin **December mein minus** (−$161) rahe. Leave-one-month-out mein held-out month aksar minus raha (Sep −$286, Nov −$103, Oct −$44). Matlab in-sample +4%/month selection bias hai; unseen month mein wohi combo gir jata hai.

## Honest verdict
- Data mein aise combos maujood hain jo Aug–Dec har month positive aur average ~4%/month dikhate hain — lekin ye 33,000+ combos mein se chunne ka natija hai.
- Holdout par consistent ~3%/month **sabit nahi hua**. Koi combo proven nahi hai.
- Agar in mein se koi combo live test karna hai to chhota risk, alag monitoring, aur pehle se tay shuda review date ke saath — umeed in-sample number se kam rakhni chahiye.
- Commission model nahi hai (sirf spread kata hai), kuch setups proxy definitions hain, December sirf 1–24 Dec hai.

## Appendix: Top 50 combos (raw ranking, near-duplicates shamil)

| # | Setups | Trades | Aug % | Sep % | Oct % | Nov % | Dec % | Avg %/mo | Final $ | Worst day $ |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 21 | 235 | +4.35% | +3.73% | +3.54% | +6.03% | +3.34% | +4.20% | $12,280.54 | $-64 |
| 2 | 24 | 252 | +4.73% | +3.45% | +3.39% | +5.77% | +4.02% | +4.27% | $12,324.76 | $-76 |
| 3 | 22 | 230 | +4.58% | +3.70% | +3.64% | +5.50% | +3.31% | +4.15% | $12,251.58 | $-63 |
| 4 | 21 | 229 | +4.58% | +3.72% | +3.64% | +5.50% | +3.25% | +4.14% | $12,246.18 | $-63 |
| 5 | 24 | 232 | +4.62% | +3.87% | +4.11% | +4.10% | +3.53% | +4.05% | $12,193.48 | $-77 |
| 6 | 23 | 246 | +4.69% | +3.62% | +3.85% | +5.23% | +3.40% | +4.16% | $12,257.66 | $-76 |
| 7 | 22 | 230 | +3.97% | +3.82% | +3.70% | +5.60% | +3.34% | +4.09% | $12,216.33 | $-63 |
| 8 | 22 | 230 | +4.62% | +3.89% | +4.09% | +4.10% | +3.47% | +4.03% | $12,186.09 | $-77 |
| 9 | 23 | 231 | +4.62% | +3.87% | +4.09% | +4.10% | +3.53% | +4.04% | $12,191.49 | $-77 |
| 10 | 24 | 247 | +4.41% | +3.86% | +3.57% | +5.26% | +3.49% | +4.12% | $12,234.09 | $-76 |
| 11 | 23 | 237 | +4.65% | +3.72% | +3.64% | +4.63% | +3.88% | +4.10% | $12,227.69 | $-77 |
| 12 | 22 | 236 | +4.33% | +3.73% | +3.70% | +6.03% | +3.12% | +4.18% | $12,270.57 | $-64 |
| 13 | 21 | 229 | +4.60% | +3.70% | +3.46% | +5.51% | +3.53% | +4.16% | $12,258.78 | $-63 |
| 14 | 22 | 244 | +4.23% | +3.87% | +3.67% | +5.19% | +3.38% | +4.07% | $12,203.54 | $-76 |
| 15 | 23 | 237 | +4.68% | +3.89% | +4.01% | +4.02% | +3.49% | +4.02% | $12,176.46 | $-77 |
| 16 | 24 | 238 | +4.68% | +3.87% | +4.01% | +4.02% | +3.55% | +4.03% | $12,181.86 | $-77 |
| 17 | 23 | 230 | +4.62% | +3.89% | +3.98% | +4.10% | +3.48% | +4.01% | $12,174.39 | $-77 |
| 18 | 23 | 235 | +4.65% | +3.72% | +3.66% | +4.87% | +3.54% | +4.09% | $12,217.83 | $-78 |
| 19 | 20 | 228 | +4.60% | +3.72% | +3.46% | +5.51% | +3.47% | +4.15% | $12,253.38 | $-63 |
| 20 | 22 | 244 | +4.23% | +3.87% | +3.67% | +5.15% | +3.36% | +4.06% | $12,198.29 | $-78 |
| 21 | 24 | 247 | +4.41% | +3.86% | +3.59% | +5.23% | +3.36% | +4.09% | $12,217.55 | $-78 |
| 22 | 22 | 235 | +4.65% | +3.72% | +3.64% | +4.90% | +3.51% | +4.08% | $12,216.02 | $-77 |
| 23 | 22 | 234 | +4.65% | +3.72% | +3.64% | +4.87% | +3.55% | +4.09% | $12,215.84 | $-78 |
| 24 | 23 | 237 | +4.92% | +3.48% | +3.66% | +5.31% | +3.58% | +4.19% | $12,275.77 | $-77 |
| 25 | 22 | 230 | +4.64% | +3.89% | +3.92% | +4.10% | +3.48% | +4.01% | $12,170.64 | $-77 |
| 26 | 23 | 238 | +4.40% | +3.73% | +4.11% | +4.67% | +3.51% | +4.08% | $12,214.56 | $-77 |
| 27 | 21 | 229 | +4.64% | +3.89% | +3.91% | +4.10% | +3.48% | +4.00% | $12,168.65 | $-77 |
| 28 | 22 | 230 | +4.64% | +3.87% | +3.91% | +4.10% | +3.55% | +4.01% | $12,174.05 | $-77 |
| 29 | 20 | 227 | +4.23% | +3.72% | +3.56% | +5.44% | +3.54% | +4.10% | $12,223.03 | $-63 |
| 30 | 20 | 227 | +4.60% | +3.70% | +3.46% | +5.78% | +3.17% | +4.14% | $12,246.89 | $-63 |
| 31 | 21 | 228 | +4.21% | +3.72% | +3.75% | +5.44% | +3.32% | +4.09% | $12,215.83 | $-63 |
| 32 | 24 | 246 | +4.70% | +3.25% | +3.68% | +5.62% | +4.21% | +4.29% | $12,333.96 | $-77 |
| 33 | 23 | 247 | +4.41% | +3.86% | +3.57% | +5.26% | +3.33% | +4.09% | $12,215.74 | $-76 |
| 34 | 23 | 246 | +4.41% | +3.86% | +3.57% | +5.23% | +3.36% | +4.09% | $12,215.56 | $-78 |
| 35 | 22 | 227 | +4.88% | +3.95% | +3.62% | +4.33% | +3.47% | +4.05% | $12,195.00 | $-77 |
| 36 | 24 | 237 | +4.68% | +3.89% | +3.90% | +4.03% | +3.50% | +4.00% | $12,164.76 | $-77 |
| 37 | 22 | 228 | +4.88% | +3.88% | +3.65% | +4.33% | +3.47% | +4.04% | $12,189.54 | $-77 |
| 38 | 24 | 254 | +4.73% | +3.45% | +3.39% | +5.81% | +3.60% | +4.20% | $12,278.40 | $-76 |
| 39 | 22 | 228 | +4.88% | +3.86% | +3.63% | +4.33% | +3.53% | +4.05% | $12,192.95 | $-77 |
| 40 | 24 | 240 | +4.64% | +4.02% | +3.58% | +4.69% | +3.44% | +4.07% | $12,207.61 | $-76 |
| 41 | 21 | 221 | +4.63% | +3.81% | +3.93% | +4.14% | +3.62% | +4.03% | $12,182.27 | $-77 |
| 42 | 21 | 234 | +4.35% | +3.71% | +3.54% | +6.31% | +3.04% | +4.19% | $12,274.05 | $-63 |
| 43 | 23 | 241 | +4.70% | +3.72% | +3.56% | +4.89% | +3.53% | +4.08% | $12,212.17 | $-77 |
| 44 | 19 | 225 | +4.23% | +3.71% | +3.56% | +5.44% | +3.48% | +4.08% | $12,214.90 | $-63 |
| 45 | 23 | 230 | +4.64% | +3.89% | +3.81% | +4.11% | +3.49% | +3.99% | $12,158.94 | $-77 |
| 46 | 22 | 231 | +3.97% | +3.82% | +3.53% | +5.61% | +3.57% | +4.10% | $12,223.90 | $-63 |
| 47 | 21 | 227 | +4.88% | +3.88% | +3.63% | +4.33% | +3.47% | +4.04% | $12,187.55 | $-77 |
| 48 | 21 | 225 | +4.51% | +3.88% | +3.73% | +4.26% | +3.59% | +3.99% | $12,162.27 | $-77 |
| 49 | 22 | 237 | +4.65% | +3.65% | +3.64% | +4.63% | +3.88% | +4.09% | $12,220.24 | $-77 |
| 50 | 22 | 229 | +4.64% | +3.89% | +3.79% | +4.11% | +3.49% | +3.98% | $12,156.95 | $-77 |

Code/data: hidden_files/combo-search/ (build_data.py, search.py, holdout.py, search_results.json, holdout_results.json).
