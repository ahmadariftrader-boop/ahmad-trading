# Premium Setups — Out-of-Sample Test, Full November 2026

## Roman English summary

Muhammad ne poora November 2026 unseen data par test manga tha — ye month
9–24 December backtest period se pehle ka hai, Premium Setups is data par
select nahi hue thay. Account November ke start par $10,000 assume kiya.

**Result: 54 trades, 19 jeet / 35 haar (35% win), net −0.30R / −$7.51.
November ke end par account $9,992.49 par hota (−0.08%).**

Seedhi baat: December backtest mein Premium Setups +8.2% thay, November
unseen month mein takreeban flat (−$7.51). Ye selection bias ki nishani hai —
setups December data dekh kar chune gaye thay, is liye December result zyada
acha tha. November mein koi edge sabit nahi hua, lekin bara nuqsan bhi nahi
hua. Sab se bura din 3 Nov −$81 tha: daily stop ke bawajood pehle se open
trade SL hit kar gayi, is liye −$50 hadd cross hui. Max drawdown $213
(trade-level) raha.

## Rules (same as backtest)

- Account $10,000 (1 Nov), risk $25/trade, RR per setup 1:1.8–2.3
- Sessions: London 13:00–18:00 PKT, London+NY overlap 18:00–22:00 PKT,
  New York 22:00–02:30 PKT; entries sirf Mon–Fri, Friday 18:23 PKT close-out,
  weekend entries nahi
- Trend filter: H1 last closed close vs EMA50, per symbol; counter-trend skip
- Max 2 trades open at once; −$50 daily stop (realized loss −$50 ho jaye to
  nayi entries band; open trades band nahi hotin)
- Halal close: sab positions 02:30 PKT tak band, 02:30–03:15 entries nahi
- Premium Setups: GS-050, GS-053, GS-067, GS-128, GS-139, GS-146
  (GS-146 ratio pair hai, gold/silver legs alag label hain)
- Engine: wahi code jo 9–24 Dec backtest aur 30 Nov test mein use hua
  (`hidden_files/backtest-200/common.py` + group definitions), sirf date
  window badla. Closed-bar signal, next M15 open entry, same-bar SL+TP = loss,
  spread cost gold $0.20 / silver $0.03, commission model nahi.

## Data

- cTrader Spotware demo 5944336 se asal XAUUSD + XAGUSD M15/H1/D1 trendbars,
  15 Oct – 2 Dec 2026 pull kiye (warmup mid-October se), entries sirf
  2–30 Nov 2026 trading days (21 din; 1 Nov Sunday tha).
- Raw signals 119, trend filter se skip 48,
  2-trade cap se skip 10, daily stop se skip
  7, trades lageen 54.
- Exits: {'SL': 32, 'halal-close': 3, 'TP': 16, 'friday-close': 3}.
  Symbols: {'XAUUSD': 30, 'XAGUSD': 24}.

## Day-by-day trail

Din entry date ke hisaab se hai (raat 12 ke baad wali New York entry aglay
calendar din mein gini gayi hai).

| Date | Trades | W | L | Din net $ | Account $ |
|---|---:|---:|---:|---:|---:|
| 2026-11-02 Mon | 2 | 0 | 2 | -50.64 | 9,949.36 |
| 2026-11-03 Tue | 3 | 0 | 3 | -81.00 | 9,868.36 |
| 2026-11-04 Wed | 3 | 1 | 2 | +25.57 | 9,893.93 |
| 2026-11-05 Thu | 2 | 0 | 2 | -52.19 | 9,841.74 |
| 2026-11-06 Fri | 1 | 0 | 1 | -25.56 | 9,816.18 |
| 2026-11-09 Mon | 5 | 2 | 3 | +16.73 | 9,832.91 |
| 2026-11-10 Tue | 5 | 3 | 2 | +54.19 | 9,887.10 |
| 2026-11-11 Wed | 3 | 2 | 1 | +71.97 | 9,959.07 |
| 2026-11-12 Thu | 2 | 2 | 0 | +101.92 | 10,060.99 |
| 2026-11-13 Fri | 2 | 0 | 2 | -26.34 | 10,034.65 |
| 2026-11-16 Mon | 2 | 0 | 2 | -53.27 | 9,981.38 |
| 2026-11-17 Tue | 3 | 0 | 3 | -79.55 | 9,901.83 |
| 2026-11-18 Wed | 2 | 2 | 0 | +82.81 | 9,984.64 |
| 2026-11-19 Thu | 2 | 0 | 2 | -51.58 | 9,933.06 |
| 2026-11-20 Fri | 3 | 3 | 0 | +110.44 | 10,043.50 |
| 2026-11-23 Mon | 2 | 0 | 2 | -52.73 | 9,990.77 |
| 2026-11-24 Tue | 2 | 0 | 2 | -51.31 | 9,939.46 |
| 2026-11-25 Wed | 5 | 4 | 1 | +175.35 | 10,114.81 |
| 2026-11-26 Thu | 2 | 0 | 2 | -54.34 | 10,060.47 |
| 2026-11-27 Fri | 2 | 0 | 2 | -40.13 | 10,020.34 |
| 2026-11-30 Mon | 1 | 0 | 1 | -27.85 | 9,992.49 |

## Session split

| Session | Trades | Net R | Net $ |
|---|---:|---:|---:|
| London | 39 | -2.45 | -61.17 |
| Overlap | 13 | +4.26 | +106.36 |
| New York | 2 | -2.11 | -52.70 |
| **Kul** | **54** | **-0.30** | **-7.51** |

## Per-setup results

| Setup | Trades | W | L | Net R | Net $ |
|---|---:|---:|---:|---:|---:|
| GS-050 Inside-Bar Compression Break | 12 | 5 | 7 | +2.54 | +63.62 |
| GS-053 EMA Perfect Order Pullback | 16 | 7 | 9 | +4.43 | +110.83 |
| GS-067 Bollinger Squeeze Breakout | 4 | 0 | 4 | -4.28 | -106.91 |
| GS-128 Camarilla R3/S3 Fade, R4/S4 Breakout | 9 | 3 | 6 | -0.91 | -22.74 |
| GS-139 Inside-Bar Mother-Candle Breakout | 9 | 4 | 5 | +2.24 | +55.91 |
| GS-146 Gold/Silver Ratio Z-Score +2 Pairs | 4 | 0 | 4 | -4.33 | -108.22 |

GS-067 aur GS-146 November mein 0 jeet / 4 haar rahe. GS-053 sab se acha
raha (+4.43R), phir GS-050 (+2.54R) aur GS-139 (+2.24R).

## Saari trades

| Entry PKT | Setup | Symbol | Dir | Session | Exit | Net R | Net $ |
|---|---|---|---|---|---|---:|---:|
| 2026-11-02 13:15 | GS-050 | XAUUSD | SELL | London | SL | -1.01 | -25.23 |
| 2026-11-02 13:30 | GS-053 | XAUUSD | SELL | London | SL | -1.02 | -25.41 |
| 2026-11-03 13:00 | GS-128 | XAGUSD | SELL | London | SL | -1.08 | -26.91 |
| 2026-11-03 13:45 | GS-139 | XAGUSD | SELL | London | SL | -1.15 | -28.75 |
| 2026-11-03 16:30 | GS-053 | XAUUSD | SELL | London | SL | -1.01 | -25.34 |
| 2026-11-04 13:15 | GS-050 | XAGUSD | BUY | London | halal-close | -0.16 | -3.93 |
| 2026-11-04 14:15 | GS-139 | XAUUSD | BUY | London | SL | -1.01 | -25.36 |
| 2026-11-04 18:45 | GS-053 | XAUUSD | BUY | Overlap | TP | +2.19 | +54.86 |
| 2026-11-05 13:00 | GS-053 | XAUUSD | BUY | London | SL | -1.01 | -25.23 |
| 2026-11-05 19:45 | GS-146 (silver leg) | XAGUSD | BUY | Overlap | SL | -1.08 | -26.96 |
| 2026-11-06 16:00 | GS-128 | XAUUSD | BUY | London | SL | -1.02 | -25.56 |
| 2026-11-09 13:15 | GS-128 | XAGUSD | SELL | London | SL | -1.15 | -28.75 |
| 2026-11-09 16:15 | GS-053 | XAUUSD | BUY | London | TP | +2.14 | +53.43 |
| 2026-11-09 16:30 | GS-128 | XAGUSD | BUY | London | SL | -1.15 | -28.75 |
| 2026-11-09 17:30 | GS-139 | XAUUSD | BUY | London | TP | +1.96 | +49.10 |
| 2026-11-09 21:15 | GS-067 | XAGUSD | BUY | Overlap | SL | -1.13 | -28.30 |
| 2026-11-10 13:00 | GS-146 (silver leg) | XAGUSD | BUY | London | SL | -1.12 | -28.04 |
| 2026-11-10 17:45 | GS-128 | XAGUSD | SELL | London | TP | +1.88 | +46.91 |
| 2026-11-10 19:00 | GS-053 | XAUUSD | SELL | Overlap | halal-close | +0.53 | +13.30 |
| 2026-11-10 19:45 | GS-139 | XAUUSD | SELL | Overlap | TP | +1.98 | +49.47 |
| 2026-11-10 22:00 | GS-139 | XAGUSD | SELL | New York | SL | -1.10 | -27.45 |
| 2026-11-11 13:00 | GS-128 | XAGUSD | BUY | London | SL | -1.08 | -27.08 |
| 2026-11-11 17:00 | GS-050 | XAUUSD | SELL | London | TP | +1.99 | +49.77 |
| 2026-11-11 20:30 | GS-139 | XAUUSD | SELL | Overlap | TP | +1.97 | +49.28 |
| 2026-11-12 16:15 | GS-053 | XAUUSD | SELL | London | TP | +2.19 | +54.73 |
| 2026-11-12 18:15 | GS-128 | XAGUSD | SELL | Overlap | TP | +1.89 | +47.19 |
| 2026-11-13 13:30 | GS-050 | XAGUSD | SELL | London | friday-close | -0.02 | -0.50 |
| 2026-11-13 14:30 | GS-053 | XAUUSD | SELL | London | SL | -1.03 | -25.84 |
| 2026-11-16 13:00 | GS-128 | XAGUSD | SELL | London | SL | -1.11 | -27.77 |
| 2026-11-16 14:30 | GS-053 | XAUUSD | SELL | London | SL | -1.02 | -25.50 |
| 2026-11-17 13:15 | GS-050 | XAUUSD | SELL | London | SL | -1.01 | -25.28 |
| 2026-11-17 13:15 | GS-067 | XAUUSD | SELL | London | SL | -1.02 | -25.52 |
| 2026-11-17 14:15 | GS-139 | XAGUSD | SELL | London | SL | -1.15 | -28.75 |
| 2026-11-18 13:15 | GS-050 | XAGUSD | SELL | London | halal-close | +1.12 | +28.06 |
| 2026-11-18 15:00 | GS-053 | XAUUSD | SELL | London | TP | +2.19 | +54.75 |
| 2026-11-19 13:45 | GS-053 | XAUUSD | SELL | London | SL | -1.04 | -25.97 |
| 2026-11-19 15:00 | GS-067 | XAUUSD | SELL | London | SL | -1.02 | -25.61 |
| 2026-11-20 16:45 | GS-139 | XAGUSD | SELL | London | TP | +1.88 | +47.12 |
| 2026-11-20 17:00 | GS-053 | XAUUSD | SELL | London | TP | +2.18 | +54.47 |
| 2026-11-20 18:15 | GS-050 | XAGUSD | SELL | Overlap | friday-close | +0.35 | +8.85 |
| 2026-11-23 18:45 | GS-067 | XAGUSD | SELL | Overlap | SL | -1.10 | -27.48 |
| 2026-11-23 23:15 | GS-053 | XAUUSD | BUY | New York | SL | -1.01 | -25.25 |
| 2026-11-24 13:30 | GS-050 | XAUUSD | SELL | London | SL | -1.01 | -25.21 |
| 2026-11-24 13:30 | GS-050 | XAGUSD | SELL | London | SL | -1.04 | -26.10 |
| 2026-11-25 13:15 | GS-146 (gold leg) | XAUUSD | SELL | London | SL | -1.01 | -25.37 |
| 2026-11-25 14:15 | GS-053 | XAUUSD | SELL | London | TP | +2.19 | +54.65 |
| 2026-11-25 16:30 | GS-050 | XAGUSD | SELL | London | TP | +1.93 | +48.26 |
| 2026-11-25 16:45 | GS-050 | XAUUSD | SELL | London | TP | +1.99 | +49.83 |
| 2026-11-25 19:30 | GS-128 | XAGUSD | SELL | Overlap | TP | +1.92 | +47.98 |
| 2026-11-26 14:45 | GS-053 | XAUUSD | BUY | London | SL | -1.02 | -25.59 |
| 2026-11-26 19:30 | GS-139 | XAGUSD | BUY | Overlap | SL | -1.15 | -28.75 |
| 2026-11-27 13:15 | GS-050 | XAUUSD | BUY | London | friday-close | -0.60 | -14.90 |
| 2026-11-27 18:00 | GS-053 | XAUUSD | BUY | Overlap | SL | -1.01 | -25.23 |
| 2026-11-30 18:45 | GS-146 (silver leg) | XAGUSD | BUY | Overlap | SL | -1.11 | -27.85 |

## Limitations

- Ek month, 54 trades — sample chota hai, koi setup proven ya disproven nahi.
- Premium Setups 9–24 Dec data par select hue thay; November unseen tha aur
  result flat raha, jo selection bias ki taraf ishara hai.
- Kuch setups proxy definitions hain (GS-050, GS-067, GS-139, GS-146 proxy;
  GS-053, GS-128 mechanical) — bilkul waisi hi jaisi asal backtest mein theen.
- Commission model nahi hai; spread cost kata hai. Asal live result thoda aur
  bura hota.
- Daily stop realized loss par hai; open trade stop ke baad bhi SL hit kar
  sakti hai — 3 Nov (−$81) aur 17 Nov (−$79.55) isi wajah se −$50 se zyada
  gaye. Agar daily stop par open trades bhi band kar dein to ye ruk sakta hai.
- 30 Nov ka result is report mein wahi hai jo alag 30 Nov test mein tha
  (1 trade, −$27.85) — engine consistency check pass.
