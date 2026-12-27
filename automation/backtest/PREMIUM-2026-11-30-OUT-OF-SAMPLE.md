# Premium Setups — Out-of-Sample Test, 30 November 2026

## Roman English summary

Muhammad ne 30 November 2026 ka unseen data manga tha — ye din 9–24 December
backtest period se pehle ka hai, Premium Setups is data par select nahi hue thay.

**Result: sirf 1 trade lagi, −1.11R / −$27.85. $10,000 account day-end par
$9,972.15 par hota (−0.28%).**

Kul 3 raw signals aaye. Trend filter (H1 EMA50) ne 2 counter-trend signals
rok diye — un mein ek GS-139 gold SELL tha jo +1.97R jeet-ta, aur GS-146 ki
gold SELL leg thi jo −1.02R haarti. Jo ek trade lagi wo GS-146 ki silver BUY
leg thi, SL hit hua. GS-050, GS-053, GS-067 aur GS-128 ka us din koi signal
hi nahi bana.

Seedhi baat: ek din, ek trade — ye Premium Setups ke haq mein ya khilaf koi
saboot nahi hai. Drawdown rule kaam kar gaya: din ka loss −$50 ki hadd ke
andar raha.

## Rules (same as backtest)

- Account $10,000, risk $25/trade, RR per setup (1:1.8–2.3; is din teeno
  signals RR 2.0 thay)
- Sessions: London 13:00–18:00 PKT, London+NY overlap 18:00–22:00 PKT,
  New York 22:00–02:30 PKT
- Trend filter: H1 last closed close vs EMA50, per symbol; counter-trend skip
- Max 2 trades open at once; −$50 daily stop (realized loss −$50 ho jaye to
  nayi entries band)
- Halal close: sab positions 02:30 PKT tak band
- Premium Setups: GS-050, GS-053, GS-067, GS-128, GS-139, GS-146
- Engine: wahi code jo 9–24 Dec backtest mein use hua
  (`hidden_files/backtest-200/common.py` + group1/2/3 definitions), sirf date
  window badla. Closed-bar signal, next M15 open entry, same-bar SL+TP = loss,
  spread cost gold $0.20 / silver $0.03, commission model nahi.

## Data

- cTrader Spotware demo 5944336 se asal XAUUSD + XAGUSD M15/H1/D1 trendbars,
  2 Nov – 1 Dec 2026 (warmup shamil), 30 Nov ke liye pull kiya gaya.
- 30 Nov 2026 Monday tha. Gold din ki range: open $3,650.65, high $3,704.60,
  low $3,608.63, last close $3,633.07. Silver: open $43.56, high $44.97,
  low $42.69, last close $43.04.
- GS-146 gold/silver ratio pair setup hai, is liye silver data bhi use hua aur
  legs alag label hain. Baaki setups gold+silver dono par defined hain jaisa
  backtest mein tha.

## Trades taken

| Time PKT | Setup | Symbol | Dir | Session | Entry | SL dist | RR | Exit | Reason | Net R | Net $ |
|---|---|---|---|---|---:|---:|---:|---|---|---:|---:|
| 18:45 | GS-146 (silver leg) | XAGUSD | BUY | Overlap | 43.26 | 0.2636 | 2.0 | 19:00 | SL | −1.11 | −27.85 |

Silver H1 trend us waqt UP tha (H1 close 43.68 > EMA50 43.254), is liye BUY
trend ke saath thi.

## Signals skipped

Trend filter se skip (2):

| Time PKT | Setup | Symbol | Dir | Session | Entry | SL dist | RR | Agar lagti to | Net R |
|---|---|---|---|---|---:|---:|---:|---|---:|
| 18:30 | GS-139 | XAUUSD | SELL | Overlap | 3638.49 | 6.9536 | 2.0 | TP 18:45 | +1.97 |
| 18:45 | GS-146 (gold leg) | XAUUSD | SELL | Overlap | 3630.37 | 11.9507 | 2.0 | SL 19:45 | −1.02 |

Gold H1 trend us waqt UP tha, is liye dono SELL counter-trend theen aur rule ke
mutabiq skip huin.

- Cap (max 2 open) se skip: 0
- Daily stop se skip: 0
- GS-050, GS-053, GS-067, GS-128: koi signal nahi bana

## Session split

| Session | Trades | Net R | Net $ |
|---|---:|---:|---:|
| London | 0 | 0.00 | $0.00 |
| London+NY Overlap | 1 | −1.11 | −27.85 |
| New York | 0 | 0.00 | $0.00 |
| **Kul** | **1** | **−1.11** | **−27.85** |

Day-end account: **$10,000 − $27.85 = $9,972.15 (−0.28%)**.

## Limitations

- Ek din ka sample hai, sirf 1 executed trade — koi statistical matlab nahi.
- Premium Setups 9–24 Dec data par select hue thay; ye din unseen tha, lekin
  ek din se selection bias khatam ya sabit nahi hota.
- Kuch setups proxy definitions hain (GS-050, GS-067, GS-139, GS-146 proxy;
  GS-053, GS-128 mechanical) — bilkul waisi hi jaisi asal backtest mein theen.
- Commission model nahi hai; spread cost kata hai. Asal live result thoda aur
  bura hota.
- Daily stop realized loss par hai; open trade stop ke baad bhi SL hit kar
  sakti hai (is din aisa nahi hua).
