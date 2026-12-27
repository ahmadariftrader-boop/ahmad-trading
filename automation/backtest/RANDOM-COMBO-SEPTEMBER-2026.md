# Random Combo — September 2026

Muhammad ki request 2026-12-27: ek random combo September 2026 data par, trades takreeban 45–55 per month, result negative ho ya positive, koi farq nahi.

## Combo selection (result dekhe baghair)

- Pool: 119 testable setups jin ki overlap+NY trend-filtered trades maujood theen (200 mein se 42 untestable, baaki kuch ka is window mein koi signal nahi).
- Tareeqa: Python `random.Random(20260930)` seed se setup list shuffle ki, pehle setups liye. Sirf trade **count** check kiya gaya taake 45–55 range mein aaye: size 10 par 43 trades, 11 par 43, **12 par 45 trades** — wahi combo rakha. P/L selection ke waqt nahi dekha gaya, koi cherry-picking nahi.
- **Combo (12 setups):** GS-016, GS-023, GS-024, GS-051, GS-052, GS-057, GS-060, GS-073, GS-081, GS-090, GS-116, GS-127.

## Rules

Overlap 18:00–22:00 PKT + New York 22:00–02:30 PKT, account $10,000 September start, risk $25/trade, trend filter H1 EMA50, max 2 trades open, −$50 daily stop, halal close 02:30 PKT, Friday close-out.

## Result — September 2026

| Measure | September 2026 |
|---|---:|
| Trades | 45 |
| W / L | 16 / 29 |
| Win % | 35.6% |
| Net R | −4.31R |
| Net $ | −$107.67 |
| Growth % | −1.08% |
| Final balance | $9,892.33 |
| Worst day | −$55.73 (15 Sep) |
| Max drawdown | $246.83 |
| Overlap | 35 trades, +$35.22 |
| New York | 10 trades, −$142.89 |

Exits: halal-close 20, SL 16, TP 6, Friday-close 3. Gold 28 trades, silver 17.

## Day-by-day trail

| Date | Trades | Din net $ | Account $ |
|---|---:|---:|---:|
| 1 Sep | 2 | +39.56 | 10,039.56 |
| 3 Sep | 2 | −19.91 | 10,019.65 |
| 7 Sep | 4 | −10.14 | 10,009.51 |
| 8 Sep | 3 | +72.46 | 10,081.97 |
| 9 Sep | 4 | −9.53 | 10,072.44 |
| 10 Sep | 1 | −25.93 | 10,046.51 |
| 11 Sep | 2 | +2.80 | 10,049.31 |
| 14 Sep | 3 | −17.13 | 10,032.18 |
| 15 Sep | 3 | −55.73 | 9,976.45 |
| 16 Sep | 2 | −50.75 | 9,925.70 |
| 17 Sep | 2 | −39.25 | 9,886.45 |
| 18 Sep | 1 | −2.21 | 9,884.24 |
| 21 Sep | 2 | −24.20 | 9,860.04 |
| 22 Sep | 2 | −18.67 | 9,841.37 |
| 23 Sep | 1 | −6.23 | 9,835.14 |
| 24 Sep | 4 | +22.70 | 9,857.84 |
| 28 Sep | 2 | +65.70 | 9,923.54 |
| 29 Sep | 2 | −50.71 | 9,872.83 |
| 30 Sep | 3 | +19.50 | **9,892.33** |

## Note

Ye ek random combo ka ek mahinay ka result hai — kisi edge ka saboot nahi. Overlap plus raha, New York session ne saara nuqsan kiya, wahi pattern jo pehle tests mein bhi aaya.
