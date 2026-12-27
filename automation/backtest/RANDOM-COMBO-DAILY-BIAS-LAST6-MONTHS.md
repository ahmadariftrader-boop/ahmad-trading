# Random Combo + Daily Bias/H4 — Last 6 Months (Jul–Dec 2026)

Muhammad ki request 2026-12-27: random combo (12 setups: GS-016, GS-023, GS-024, GS-051, GS-052, GS-057, GS-060, GS-073, GS-081, GS-090, GS-116, GS-127) mein Daily Bias + H4 trend filter add karke last 6 months ka month-over-month result, fresh market ki tarah, fixed definition, koi tuning nahi.

**Filter definition (TREND-FILTER-BEST-PRACTICE.md se, bilkul waisi):** roz 13:00 PKT bias fix — H4 EMA50 trend + previous day close vs Daily EMA20 dono up = buy-only din, dono down = sell-only din, conflict ya H1 ADX<20 = ranging din, koi trade nahi. Entry par H4 EMA50 bhi direction se agree kare.

**Rules:** sirf overlap 18:00–22:00 PKT + New York 22:00–02:30 PKT, $10,000 account July start compounding, $25 fixed risk/trade, max 2 open, −$50 daily stop, halal close 02:30 PKT. December 1–24 tak (25 Dec market band).

## Result

| Month | Trades | W/L | Win% | Net $ | Growth % | Account $ |
|---|---:|---|---:|---:|---:|---:|
| July | 19 | 12/6 | 66.7 | +122.84 | +1.23 | 10,122.84 |
| August | 25 | 18/7 | 72.0 | +466.76 | +4.61 | 10,589.60 |
| September | 25 | 13/12 | 52.0 | +306.19 | +2.89 | 10,895.79 |
| October | 22 | 9/12 | 42.9 | −7.25 | −0.07 | 10,888.54 |
| November | 33 | 17/16 | 51.5 | +81.32 | +0.75 | 10,969.86 |
| December (1–24) | 14 | 4/10 | 28.6 | −196.37 | −1.79 | **10,773.49** |
| **Kul** | **138** | **73/63** | **53.7** | **+773.49** | **+7.73 kul** | |

Kuch trades breakeven theen, is liye W+L kul trades se kam hai. Average takreeban +1.25%/month, lekin har mahina positive nahi raha — October takreeban flat, December negative.

## Honesty — unseen kitna hai

- **September unseen nahi hai** is combo ke liye; combo September par pehle test ho chuka tha. September ka +$306.19 puranay trend-filter test se bilkul match karta hai, jo engine consistency ki tasdeeq hai.
- **Daily bias ki definition Aug–Nov data par test/select hui thi**, is liye August–November ke numbers mein selection bias mumkin hai.
- **July aur December is definition ke liye unseen thay:** July +1.23% aaya, December −1.79%. Yani unseen mahinon mein ek plus, ek minus.
- Definition in mahinon par tune nahi ki gayi — bilkul fixed rakhi gayi.
- Commission model nahi, sirf spread kata hai. Kuch setups proxy definitions hain.

## Matlab

Daily Bias+H4 ne is random combo ko 6 mahinon mein kul +7.73% diya, lekin consistency sabit nahi hui: December negative raha aur October flat. Ye ek combo, 138 trades ka sample hai — edge ka final saboot nahi.
