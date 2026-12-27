# Combo Top-50 — Jan-Jul 2026 Unseen Test

Roman English summary: Aug-Dec 2026 par chune gaye top 50 combos ko fixed rakh kar Jan-Jul 2026 unseen data par test kiya gaya. Sirf 4 of 50 combos overall positive rahe, koi bhi combo saato mahinay positive nahi raha. Best average sirf +0.20%/month hai. Aug-Dec ka +4%/month in-sample tha, unseen mein sabit nahi hua.

## Method
- Fixed combos: Aug-Dec combo search ke top 50, koi re-selection Jan-Jul par nahi hui. Neeche ki ranking sirf in 50 ke andar consistency ki hai.
- Sessions overlap 18:00-22:00 PKT + New York 22:00-02:30 PKT har mahinay wahi PKT windows (Jan-Mar winter, Apr-Jul summer DST ke bawajood comparability ke liye same windows).
- $10,000 January start, compounding, fixed $25 risk/trade, trend filter H1 EMA50, max 2 open, -$50 daily stop, halal close 02:30 PKT, Friday close-out.
- Data cTrader XAUUSD+XAGUSD M15/H1/D1, warmup 15 Dec 2025 se. Trend-filtered overlap+NY trades 3,523, 115 setups se.
- All 33,637 combos Jan-Jul par evaluate nahi hue: un ki mukammal list save nahi thi, sirf top 200 save thay, aur Jan-Jul par re-rank karna in-sample hota. Main answer fixed top-50 unseen test hai.

## Top 10 by consistency (months positive, phir average %)

| # | Aug-Dec rank | Setups | Trades | W/L | Jan % | Feb % | Mar % | Apr % | May % | Jun % | Jul % | Avg %/mo | Positive months | Worst month % | Final $ |
|---:|---:|---:|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 38 | 24 | 323 | 132/191 | +0.41 | +0.34 | +2.66 | +1.14 | -4.01 | +0.53 | -1.70 | -0.09 | 5/7 | -4.01 | $9,923.01 |
| 2 | 46 | 22 | 334 | 138/196 | +1.89 | +0.67 | +3.47 | -0.55 | -2.49 | +0.50 | -2.10 | +0.20 | 4/7 | -2.49 | $10,126.98 |
| 3 | 7 | 22 | 336 | 137/199 | +1.75 | +0.35 | +3.48 | -0.59 | -2.50 | +0.40 | -2.08 | +0.12 | 4/7 | -2.50 | $10,067.91 |
| 4 | 6 | 23 | 330 | 135/195 | +1.05 | -0.09 | +3.18 | +1.13 | -3.61 | +0.97 | -2.17 | +0.07 | 4/7 | -3.61 | $10,030.62 |
| 5 | 2 | 24 | 332 | 137/195 | +0.61 | -0.08 | +3.46 | +1.13 | -3.52 | +0.26 | -1.68 | +0.03 | 4/7 | -3.52 | $10,003.56 |
| 6 | 24 | 23 | 327 | 132/195 | +1.15 | -0.14 | +2.66 | +0.15 | -3.45 | +1.22 | -2.38 | -0.11 | 4/7 | -3.45 | $9,908.10 |
| 7 | 40 | 24 | 325 | 132/193 | +0.80 | -0.18 | +3.43 | +0.61 | -3.65 | +0.44 | -2.25 | -0.11 | 4/7 | -3.65 | $9,905.22 |
| 8 | 32 | 24 | 330 | 133/197 | +0.93 | -0.21 | +2.93 | +0.18 | -3.51 | +0.59 | -1.89 | -0.14 | 4/7 | -3.51 | $9,890.82 |
| 9 | 14 | 22 | 313 | 127/186 | +0.15 | +0.08 | +2.65 | +0.86 | -3.81 | -0.01 | -1.96 | -0.29 | 4/7 | -3.81 | $9,785.97 |
| 10 | 10 | 24 | 318 | 128/190 | +0.15 | +0.08 | +2.40 | +0.61 | -4.07 | -0.01 | -1.78 | -0.37 | 4/7 | -4.07 | $9,729.40 |

## Top 10 combo setup lists
- #1 (Aug-Dec rank 38): GS-006, GS-015, GS-017, GS-025, GS-037, GS-039, GS-051, GS-053, GS-054, GS-058, GS-063, GS-066, GS-071, GS-082, GS-083, GS-099, GS-100, GS-109, GS-118, GS-122, GS-126, GS-128, GS-131, GS-147
- #2 (Aug-Dec rank 46): GS-015, GS-017, GS-037, GS-039, GS-049, GS-050, GS-051, GS-054, GS-058, GS-066, GS-067, GS-071, GS-082, GS-083, GS-099, GS-109, GS-126, GS-128, GS-131, GS-136, GS-138, GS-147
- #3 (Aug-Dec rank 7): GS-015, GS-017, GS-037, GS-039, GS-049, GS-050, GS-051, GS-054, GS-058, GS-063, GS-066, GS-067, GS-071, GS-082, GS-083, GS-099, GS-109, GS-126, GS-128, GS-131, GS-136, GS-147
- #4 (Aug-Dec rank 6): GS-001, GS-015, GS-017, GS-037, GS-039, GS-051, GS-053, GS-054, GS-058, GS-063, GS-066, GS-067, GS-071, GS-082, GS-083, GS-099, GS-100, GS-109, GS-118, GS-126, GS-128, GS-131, GS-147
- #5 (Aug-Dec rank 2): GS-006, GS-015, GS-017, GS-025, GS-037, GS-039, GS-051, GS-053, GS-054, GS-058, GS-063, GS-066, GS-067, GS-071, GS-082, GS-083, GS-099, GS-100, GS-109, GS-118, GS-126, GS-128, GS-131, GS-147
- #6 (Aug-Dec rank 24): GS-001, GS-015, GS-017, GS-037, GS-039, GS-051, GS-053, GS-054, GS-058, GS-063, GS-066, GS-067, GS-069, GS-071, GS-082, GS-083, GS-099, GS-109, GS-118, GS-126, GS-128, GS-131, GS-147
- #7 (Aug-Dec rank 40): GS-013, GS-015, GS-017, GS-037, GS-039, GS-051, GS-054, GS-058, GS-063, GS-066, GS-067, GS-071, GS-082, GS-083, GS-099, GS-100, GS-109, GS-118, GS-122, GS-126, GS-128, GS-131, GS-138, GS-147
- #8 (Aug-Dec rank 32): GS-001, GS-006, GS-015, GS-017, GS-037, GS-039, GS-051, GS-053, GS-054, GS-058, GS-063, GS-066, GS-067, GS-069, GS-071, GS-082, GS-083, GS-099, GS-109, GS-118, GS-126, GS-128, GS-131, GS-147
- #9 (Aug-Dec rank 14): GS-006, GS-015, GS-017, GS-025, GS-037, GS-039, GS-051, GS-054, GS-058, GS-063, GS-066, GS-071, GS-082, GS-083, GS-100, GS-109, GS-118, GS-122, GS-126, GS-128, GS-131, GS-147
- #10 (Aug-Dec rank 10): GS-006, GS-013, GS-015, GS-017, GS-025, GS-037, GS-039, GS-051, GS-054, GS-058, GS-063, GS-066, GS-071, GS-082, GS-083, GS-099, GS-100, GS-109, GS-118, GS-122, GS-126, GS-128, GS-131, GS-147

## Overall
- Positive overall Jan-Jul: 4 of 50
- All 7 months positive: 0 of 50
- Median final balance: $9,746.30
- May aur July takreeban har combo ke liye negative rahe; March takreeban har combo ke liye positive raha. Ye month effect hai, combo edge nahi.
- Verdict: consistent ~3%/month unseen data mein sabit nahi hua. Best combo bhi sirf +0.20%/month average hai aur 3 mahinay negative hain.
