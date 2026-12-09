# Trading Journal — Roman English (sab trades, shuru se ab tak)

Ye journal Roman English mein hai, taake Muhammad isko aasani se
parh sake. Har trade, har din, aur har lesson yahan hai — jo
trade jeeti, jo haari, aur kyun.

Account: Spotware demo **5944336**, EUR. Balance ab **€1,156.63**,
account flat hai, koi open position nahi.
Pehla account IC Markets demo **10128681** tha ($142.93) — wo ab
Claude ka account hai, Muse us par trade nahi karta.

System (abhi, v5, 8 Dec raat se): S01-S50 strategies, 11 pairs
(10 forex + gold XAUUSD), 0.01 lot per trade, SL/TP lazmi,
kam se kam 1:2 risk-reward, risk lagbhag €1 per trade. Gold ki
lot kam hai: 0.1 oz, SL $10 / TP $20. **Koi daily loss limit
nahi hai, koi equity floor nahi hai** — brake hata diya gaya
hai. Retest rule ab blocker nahi hai: clean trade pehle,
lekin setup ho to TEST trade bhi lo. Scans din mein 3 hain:
London 1:27 PM, afternoon 4:58 PM, New York 6:23 PM.

---

## Summary — ek nazar mein

| Din | Trades | Win / Loss | Net result | Balance |
|---|---|---|---|---|
| Fri 4 Dec 2026 | 1 strategy trade + 1 test trade + 1 purani trade close | 0 win, 1 loss | Strategy: -$1.67. Purani trade: -€212.67 | $142.93 (purana account), €1,157.91 (naya) |
| Mon 7 Dec 2026 | 1 | 0 win, 1 loss | -€1.28 | €1,156.63 |
| Tue 8 Dec 2026 | 0 | — | €0 | €1,156.63 |

Strategy trades total (Muse): **2 trades, 0 win, 2 loss, net -$1.67 aur -€1.28.**
Backtest (alag se): 3 setups checked, 2 win, 1 loss, net +30 pips.

---

## Fri 4 Dec 2026 — pehla din

### Test trade — connectivity ping (strategy trade nahi hai)

- EURUSD SELL 0.01 lot, entry 1.08194, SL 1.08294, TP 1.07994
- Band ki gayi user ke kehne par 1.08194 par hi. Gross $0,
  commission -$0.06, net **-$0.06**. Balance $144.66 se $144.60.
- Kyun li: sirf ye check karne ke liye ke cTrader se trade
  lagti hai ya nahi. Is mein koi strategy setup nahi tha, is
  liye backtest mein count nahi hoti.

### London trade — EURUSD BUY, S01/S04 — LOSS -$1.67

- Entry 1.08132, SL 1.07972 (16 pips), TP 1.08452 (32 pips), 1:2
- Order 1049502268, position 704631905
- SL hit 1.07971 par. Gross -$1.61, commission -$0.06,
  net **-$1.67**. Balance $144.60 se $142.93.
- Kyun li: price ne Asia / pehle H1 low 1.07980 ko sweep kiya
  (neeche wick 1.07980, swing low 1.08041 se neeche), phir
  mazbooti se wapas andar close hua — H1 candle +8.8 pips,
  58% body; M15 candle +6.6 pips, 62% body. Classic
  sweep-then-shift long, London open par.
- Kamzori (pehle se journal mein likhi thi): H4 trend DOWN tha
  (-77 pips / 20 bars), is liye ye long counter-trend tha.
  Entry sweep low se ~15 pips upar thi — aadhi move pehle hi
  ho chuki thi. SL 16 pips, risk ~$1.60, thoda zyada tha.
- Kyun haari: sweep low hold nahi hua — price ne 1.07980 ko
  dobara toda, aur SL ke baad 1.07899 tak lower low banaya.
  Jo sweep hold na kare, wo reversal nahi, continuation hai.
- Lesson: counter-trend long tabhi lo jab H1 sweep low ke
  upar hold kare, aur entry pullback par lo, shift candle
  ke peeche bhaag kar nahi.

### Account switch — raat 9:30 PM

- Muse IC Markets 10128681 se Spotware **5944336** par gaya,
  taake Claude ke system se mix na ho.
- Naye account mein ek purani trade khuli hui mili: EURUSD BUY
  0.05 lot, entry 1.11939, khuli thi 23 Oct 2026, koi SL/TP
  nahi tha, swap -€46.45.
- User ke kehne par band ki: close 1.08347, gross -€165.76,
  swap -€46.45, commission -€0.46, net **-€212.67**.
  Balance uske baad €1,157.91, account flat.
- Lesson: bina SL ke trade kabhi hold nahi karni, aur swap
  ko 6 haftay khane nahi dena.

---

## Mon 7 Dec 2026 — pehla din naye account par (v4 system)

### London trade — USDCAD SELL, S16/S18 — LOSS -€1.28

- Entry 1.42068, SL 1.42253 (18.5 pips), TP 1.41698 (37 pips), 1:2
- Order 333357275, position 308942514
- SL hit 1.42253 par. Gross -€1.20, commission -€0.08,
  net **-€1.28**. Balance €1,157.91 se €1,156.63.
- Kyun li: H4 downtrend mazboot tha (-53.7 pips / 20 bars,
  5 pairs mein sab se mazboot). H1 ne 1.42210 swing low ke
  neeche body close se break kiya (08:00 candle -17.7 pips,
  98% body). M15 momentum bhi neeche tha.
- Kamzori (pehle se likhi thi): **koi pullback/retest nahi
  tha** — entry lows par thi, seedha -18 pip H1 candle ke
  baad. SL retest level se sirf ~4 pips upar tha.
- Kyun haari: price ne 1.41984 low se bounce kiya, 1.42210
  level wapas le liya, 1.42380 tak gaya, aur retest par SL
  clip kar diya — uske baad neeche jaane se pehle. H4
  downtrend sahi tha, entry timing ghalat thi.
- Skip kiye gaye: EURUSD long (shift candle ke peeche
  bhaagna hota), GBPUSD long (wahi), AUDUSD long
  (counter-trend), USDJPY short (koi zone ya retest nahi).
- Lesson (hard rule ban gaya): **bina pullback/retest ke
  koi entry nahi, koi exception nahi.** Trend sahi ho ya
  ghalat, kharab entry wali trade phir bhi kharab trade hai.
  SL retest level ke peeche hona chahiye, us se 4 pips
  upar nahi.

### New York check — 6:23 PM

- Koi clean setup nahi bana, koi nayi trade nahi li.
  Saare 4 candidates mid-range chasing the — wahi ghalti
  jo subah €1.28 ki padi thi.
- Achhi discipline: loss ke baad koi revenge trade nahi li.

### Din ka total

- 1 trade, 0 win, 1 loss, net -€1.28. Balance €1,156.63.

---

## Tue 8 Dec 2026 — dead day, koi trade nahi

### London scan — 1:27 PM

- Koi clean S01-S25 setup nahi bana. Saare 5 pairs
  range-bound aur mid-range the.
- Sab se qareeb USDJPY long tha (S16/S02): H4 up tha,
  lekin pullback broken level 160.478 se ~12 pips neeche
  160.360 tak gaya — retest hold nahi hua. Entry lena
  bounce ke peeche bhaagna hota. Skip kiya.
- Baaki: EURUSD (no sweep, no break, no retest), GBPUSD
  (1.3000 ke neeche atka, no break), AUDUSD (sweep Asia
  mein ho chuka tha, ghanton pehle), USDCAD (no setup).

### New York check — 6:23 PM

- Phir koi clean setup nahi. USDJPY long dobara qareeb
  aaya, lekin 160.47-160.50 retest level phir fail ho
  gaya — price 160.649, retest low se ~29 pips upar.
  Entry lena chasing hota. Skip kiya.
- USDCAD ne 1.42712 sweep kiya lekin retest abhi tak
  nahi aaya. EURUSD ka retest ghanton pehle ho chuka
  tha. GBPUSD aur AUDUSD flat.

### Din ka total

- **0 trades, €0 loss.** Balance €1,156.63, account flat.
- Lesson: dead day par koi trade force nahi ki — yehi
  discipline hai. USDJPY 160.47-160.50 level do baar
  retest fail kar chuka hai, is liye usko long zone se
  hata diya hai, jab tak naya structure na bane.
- Aaj 10 pair-scans hue (5 London + 5 New York), saare
  skip kiye, har ek ki wajah journal mein likhi hai.

---

## Backtest — 500 setups ki taraf (alag se)

Pehli batch: EURUSD, 3 Dec 2026, 3 setups — **2 win, 1 loss,
net +30 pips** (10-pip SL / 20-pip TP).

1. S01/S04 LONG, London, **WIN +20 pips**. Asia low sweep,
   retest, phir shift upar, TP 1.0840 hit hua.
2. S02 SHORT, trend pullback, **WIN +20 pips**. London high
   1.08411 se reject hua, TP 1.0810 hit hua.
3. S21 LONG, New York, **LOSS -10 pips**. Asia low sweep
   hua lekin bounce hold nahi hua, SL hit hua.

Sab se bara sabak: Asia-low sweep long ek hi din mein do
baar bana — London mein jeeta, New York mein haara.
Pattern akela edge nahi hai, session aur retest farq
banate hain.

Imaandari wali baat: ye batch 30-minute public candles se
check hui thi, cTrader M15 se nahi (cTrader ke bars us
waqt block ho gaye the). Is liye ye counts provisional
hain — agle batch mein yehi din cTrader se dobara check
hoga, us se pehle inko final mat samajhna.

Total backtest ab tak: **3 / 500 setups.**

---

## Strategy ranking (ab tak)

- S01/S04: 0 win, 1 loss (-$1.67)
- S16/S18: 0 win, 1 loss (-€1.28)
- S02: backtest mein 1 win, 0 loss
- S21: backtest mein 0 win, 1 loss
- Baaki S03, S05-S15, S17, S19-S25: live mein abhi 0 trades

Koi strategy abhi drop nahi ki — 1-1 trade se faisla
nahi hota. Friday review mein ranking banegi, aur usi
se top 10, phir top 5 winning setups niklenge.

---

## Rules jo ab system mein hain

- Demo only, Spotware 5944336 (EUR). Live kabhi nahi,
  jab tak demo test pass na ho aur Muhammad alag se
  faisla na kare.
- Har trade 0.01 lot, SL/TP lazmi, kam se kam 1:2.
- Trade ki koi count limit nahi — jo clean setup bane,
  wo lo. Practical limit: ek scan mein ek pair par
  1 trade.
- **Hard rule: bina pullback/retest ke koi entry nahi,
  koi exception nahi. SL retest level ke peeche hoga.**
- Daily loss limit €20. Equity €1,000 se neeche to
  trading ruk jayegi.
- Har win aur har loss ki wajah journal mein likhi
  jayegi — usi se top 10, phir top 5 setups niklenge.
- Friday ko koi position weekend par hold nahi karni.

---

## Aage kya hai

- Wed 9 Dec: London 1:27 PM, New York 6:23 PM, report 9:52 PM.
- Backtest chalega: agle batch mein 3 Dec ko cTrader M15
  se dobara check karna hai.
- Funded challenge ka target: FTMO 2-Step $10,000 (fee
  €89 / $99) — lekin khareedna tabhi hai jab 1-2 haftay
  ke demo results achhe hon aur system prove ho jaye.
  Challenge par lot size badhega (0.05-0.10 lot), demo
  par nahi.

Last update: Tue 8 Dec 2026, raat 10:36 PM PKT.
Aage se har din ka journal isi file mein Roman English
mein update hoga.

## Update — Tue 8 Dec raat, v5 system

Trades kam ho rahi thin (Tue 8 Dec: 0 trades), is liye
system badal diya hai:
- Strategies S01-S50 (25 nayi: EMA, RSI, MACD, Bollinger,
  ATR, Fibonacci, H&S, wedge, flag, channel, news, aur bhi)
- Pairs 5 se 10 (GBPJPY, EURJPY, USDCHF, NZDUSD, EURGBP add)
- Scans din mein 3 (London 1:27 PM, afternoon ~5 PM,
  New York 6:23 PM)
- Retest rule ab blocker nahi hai: clean trade pehle,
  lekin setup ho to TEST trade bhi lo, TEST likh kar.
  Is se pata chalega ke retest rule waqai madad karta
  hai ya nahi.
- Daily loss limit €20 se €50, equity floor €1,000 se
  €500 — sirf is liye ke account test karte karte khatm
  na ho jaye. Agar tum ye bhi hatana chahte ho to bata do.
- **Update, raat 11:10 PM: brake hata diya gaya hai.**
  Tumhare kehne par ab koi daily loss limit nahi hai,
  koi equity floor nahi hai. Demo account hai, maximum
  trades, maximum data — haar wale din bhi trading
  chalegi, jab tak account mein trade kholne ki margin
  hai. Is ka matlab ye bhi hai ke kharab haftay mein
  account bohat neeche ja sakta hai, wo tumhara faisla hai.
- **Update, raat 11:13 PM: gold add kar diya hai.**
  XAUUSD ab 11th pair hai, gold skip nahi hoga. Gold ki
  lot kam kar di hai: 0.1 oz (forex ki 0.01 lot se 10x
  chhoti), SL $10 / TP $20, risk lagbhag $1 per trade,
  baaki pairs ki lot waisi hi 0.01 hai. Gold ka price
  abhi lagbhag $3,772.75 per oz hai. Account kam ho
  jaye to tum khud demo account top up kar loge.
- Jo strategy 2 din mein koi setup na de, Friday review
  mein usko hata kar nayi add kar dunga.

---

## Update — Wed 9 Dec, London scan 1:27 PM PKT

- Balance €1,156.63, equity €1,156.63, account flat — phir **1 trade
  liya: GBPUSD BUY, S01/S18, TEST trade.**
- Entry 1.30272, SL 1.30172 (10 pips), TP 1.30472 (20 pips), 0.01 lot,
  risk lagbhag €0.92, 1:2 R:R. Order 333895544, position 309650142.
- Kyun liya: H4 aur H1 dono up, Asia low 1.30008 se 07:00 H1 candle
  ne zor se wapas shift kiya (+20 pips, 87% body), phir price ne
  kal ka high 1.30192 aur Asia high 1.30276 dono ko body-close se
  toda aur upar hold kiya. TEST is liye ke entry break par hai,
  retest ka wait nahi kiya — retest abhi bhi aa sakta hai.
- Baaki 10 pairs mein koi setup nahi tha: USDJPY, GBPJPY, EURJPY
  teeno uptrend mein hain lekin pullback chal raha hai, abhi koi
  hold ya shift nahi; gold ($3,757) mid-range, koi sweep nahi;
  EURUSD, AUDUSD, USDCAD, USDCHF, NZDUSD, EURGBP sab range mein
  ya choppy.
- **Galti jo isi scan mein pakdi aur fix ki:** pehle create_order
  mein relativeStopLoss 1000 likha tha — is se SL 100 pips ban gaya
  (1.29272), 10 pips nahi. Asal hisaab: 10 pips = 0.0010 x 100000
  = **100**, 20 pips = **200**. Foran amend_position se SL 1.30172
  aur TP 1.30472 kar diya, get_positions se verify bhi kiya. 2 minute
  ke liye wide SL tha, price us ke qareeb nahi aaya, koi nuksan nahi.
  Agli baar 5-digit forex pair par 1000/2000 kabhi nahi likhna.
  JPY pairs par 10 pips = **10000** (dopehar ko live verify hua:
  USDJPY par 10000 likhne se SL entry se theek 10 pips neeche
  bana, 161.277 → 161.177), gold par $10 = 1,000,000.
- Trade ke baad: balance €1,156.63, equity €1,155.57, free margin
  €1,144.58. Aaj ki trades: 1. Dopehar aur New York scan mein
  GBPUSD par dobara long nahi — sirf baaki pairs dekhenge.

---

## Update — Wed 9 Dec, afternoon scan ~5 PM PKT

- Balance €1,155.61, equity €1,155.61, account flat.
- **London wala GBPUSD trade band ho gaya: SL hit 1.30172 par,**
  net **−€1.02**. Price pehle SL se neeche 1.30040 tak gaya, phir
  zor se wapas 1.30359 tak rally ki — retest SL hit hone ke BAAD
  aaya, aur idea sahi tha lekin entry jaldi thi. Ye teesri
  break-entry haar hai lagatar (Fri 4 Dec EURUSD, Mon 7 Dec
  USDCAD, aaj GBPUSD). TEST trades ab 0 jeet / 3 haar.
- **4 naye trades liye (1 clean, 3 test):**
  - **XAUUSD BUY, S18, CLEAN** — entry 3777.48, SL 3775.48 ($2),
    TP 3781.48 ($4). Asia high $3,784.53 toda, phir $3,775 level
    ka retest hold kiya, M5/M15 upar shift hue. Order 333930279,
    position 309698723.
  - **USDJPY BUY, S02, TEST** — entry 161.277, SL 161.177,
    TP 161.477. Subah ka pullback 161.10–161.15 hold kiya aur
    M15 upar shift hua. TEST is liye ke SL pullback zone se
    upar hai. Order 333930294, position 309698761.
  - **GBPJPY BUY, S02/S10, TEST** — entry 210.225, SL 210.125,
    TP 210.425. Pullback 209.89 hold kiya, naye highs. Order
    333930303, position 309698788.
  - **EURJPY BUY, S02, TEST** — entry 175.322, SL 175.222,
    TP 175.522. Pullback 175.035 hold kiya, naye highs. Order
    333930310, position 309698819.
- Sab 0.01 lot, market, label MUSE-DAILY, 1:2 R:R. Forex risk
  lagbhag €0.85 per trade, gold risk lagbhag $2.
- **Gold lot ka asal rule verify hua:** volume 10 (0.1 oz) REJECT
  hua — "minimum allowed volume = 1.00". Ab gold hamesha volume
  100 (0.01 lot = 1 oz), SL $2 / TP $4 se trade hoga. Volume 10
  par dobara call waste nahi karni.
- Correlation note: USDJPY + GBPJPY + EURJPY teeno long ek hi
  JPY-weakness bet hain x3, aur gold long bhi partly USD-weakness
  bet hai. Agar chaaro SL hit hon to total loss lagbhag €4.50.
- Baaki pairs mein koi setup nahi tha: EURUSD 1.08771 resistance
  ke neeche (6 pips door), GBPUSD par dobara long ka rule rokta
  hai, AUDUSD/USDCAD/USDCHF/NZDUSD/EURGBP choppy ya mid-range.
- Trades ke baad: balance €1,155.61, equity €1,155.31, free margin
  €1,089.37. Aaj ki trades: 5 (1 band haar −€1.02, 4 khuli).
- Aaj raat BoC 7:45 PM PKT aur Fed aadhi raat ko — tum ne news
  guardrail mana kar diya tha, v5 waisa hi chalega, news bhi data hai.

---

## Update — Wed 9 Dec, New York scan 6:23 PM PKT

- Balance €1,152.20, equity €1,152.73, account par sirf 1 trade
  khula tha. Wednesday hai — Friday close-out nahi.
- **Dopehar ke 4 trades mein se 3 band ho gaye — teeno SL hit:**
  - Gold BUY: SL 3775.44 par, net **−€2.06**.
  - USDJPY BUY: SL 161.177 par, net **−€0.65**.
  - GBPJPY BUY: SL 210.12 par, net **−€0.70**.
  - Aaj ka realised total: **−€4.43** (GBPUSD −€1.02 bhi shamil).
- **EURJPY BUY abhi bhi khula hai aur profit mein hai** — price
  175.437, entry 175.322 (+11.5 pips). Rule ke mutabiq SL ko
  breakeven par le aaya: SL ab 175.322 (entry), TP 175.522 waisa
  hi. Verify kar liya — ab worst case sirf −€0.05 commission hai,
  trade free mein TP ki taraf chalega.
- Phir wahi pattern: GBPJPY SL hit hone ke baad 210.307 tak wapas
  rally ki, USDJPY 161.177 se bounce hua, gold bhi $3,770–$3,782
  mein hold kiya. Teeno TEST trades ka SL pullback zone se upar
  tha, aur retest stop-out ke BAAD aaya. TEST trades aaj 0 jeet /
  4 haar. Gold CLEAN tha lekin uska $2 SL itna tight tha ke
  $3,775 level hold karne ke bawajood SL hit ho gaya.
- **1 naya trade liya: EURUSD BUY, S01/S18, TEST trade.**
  Entry 1.08823, SL 1.08723 (10 pips), TP 1.09023 (20 pips),
  0.01 lot, risk lagbhag €0.92, 1:2 R:R. Order 333945386,
  position 309727293.
- Kyun liya: dopehar wala watch level toot gaya — 8 Dec high
  1.08771 ke upar do H1 candles body-close se band hui
  (1.08814, 1.08820), H4 aur H1 dono up, M15 dips level ke upar
  hold hue. TEST is liye ke entry break par hai, poora H1
  retest nahi hua. SL broken level se neeche hai (1.08723).
- Baaki 10 pairs mein koi naya setup nahi: GBPUSD, USDJPY,
  GBPJPY, EURJPY aur gold par rule rokta hai (aaj pehle hi
  usi direction mein trade ho chuka); AUDUSD, USDCAD, USDCHF,
  NZDUSD, EURGBP choppy ya mid-range, koi sweep ya break nahi.
- Aakhir mein: 2 trades khule hain — EURJPY BUY (breakeven SL,
  TP 175.522) aur EURUSD BUY (SL 1.08723, TP 1.09023). Balance
  €1,152.20, equity €1,152.54, free margin €1,132.54.
  Aaj ki trades: 6 (4 band haar −€4.43, 2 khuli).
- **Friday review ke liye sab se bara sawal:** TEST trades
  (retest ke baghair entry) pichle 3 trading days mein 0 jeet /
  7 haar hain. Retest rule data mein baar baar sahi sabit ho
  raha hai — lekin v5 ke mutabiq TEST trades lete rehna hai
  taake comparison imaandari se ho. Asal sawal ye hai ke kya
  10-pip SL retest se pehle hi bahut tight hai, na ke TEST
  trades band karne chahiye. Gold ka $2 SL bhi review mein
  dekhna hai — shayad $4 SL chahiye.
- Aaj raat BoC 7:45 PM aur Fed aadhi raat ko — dono khule trades
  par SL/TP lage hue hain.

---

## Update — Wed 9 Dec, shaam ki report 9:52 PM PKT (live verify kiya)

- Session active, plant ctrader, demo, login **5944336**.
- Balance **€1,153.25**, equity **€1,152.69**, free margin €1,142.69.
- **EURJPY BUY (trade 5) band ho gaya — TP HIT.** 175.523 par close
  hua (deal 348678257), entry 175.322, gross +€1.15, net **+€1.05**.
  New York scan mein breakeven move ne kaam kar dikhaya: trade
  breakeven SL se free chal kar TP tak pahunch gaya, kabhi wapas
  nahi aaya. **Hafte ki pehli jeet, aur pehli TEST-trade jeet** —
  TEST trades ab is hafte 1 jeet / 4 haar hain (band), 1 abhi khula hai.
- **EURUSD BUY (trade 6) abhi bhi khula hai** — entry 1.08823,
  SL 1.08723, TP 1.09023, position 309727293. Floating −€0.56
  (equity balance se €0.56 neeche). SL/TP lage hue hain; ye raat
  ko Fed decision (aadhi raat PKT) se guzrega. Koi action nahi chahiye.
- Aaj ke deals (get_deals / get_order_history se verify, 8 Dec
  7:00 PM UTC se 9 Dec 5:00 PM UTC): kul 11 deals — 6 opens aur
  5 closes, neeche wali table ke mutabiq. Koi aur trade nahi, kuch
  aur khula nahi hai. Numbers London, dopehar aur New York entries
  se bilkul match karte hain.

### Aaj ki trades — aakhri natija

| # | Trade | Strategy | Entry | SL | TP | Exit | Natija |
|---|-------|----------|-------|----|----|------|--------|
| 1 | GBPUSD BUY 0.01 | S01/S18 TEST | 1.30272 | 1.30172 | 1.30472 | 1.30172 (SL) | Net **−€1.02**. Haar. |
| 2 | Gold BUY 1 oz | S18 CLEAN | 3777.48 | 3775.48 | 3781.48 | 3775.44 (SL) | Net **−€2.06**. Haar. |
| 3 | USDJPY BUY 0.01 | S02 TEST | 161.277 | 161.177 | 161.477 | 161.177 (SL) | Net **−€0.65**. Haar. |
| 4 | GBPJPY BUY 0.01 | S02/S10 TEST | 210.225 | 210.125 | 210.425 | 210.12 (SL) | Net **−€0.70**. Haar. |
| 5 | EURJPY BUY 0.01 | S02 TEST | 175.322 | 175.322 (BE) | 175.522 | 175.523 (TP) | Net **+€1.05**. **Jeet.** |
| 6 | EURUSD BUY 0.01 | S01/S18 TEST | 1.08823 | 1.08723 | 1.09023 | — abhi khula hai | Floating −€0.56. |

- Aaj ka realised total: **−€3.38**. Balance €1,156.63 → €1,153.25.
- Clean vs test aaj: clean 0 jeet / 1 haar (gold, $2 SL bahut tight);
  test 1 jeet / 3 haar band, 1 test abhi khula hai (EURUSD).

### Sabak aur ghalti

- **Jeet se bhi utna hi sabak mila jitna haaron se.** EURJPY bhi
  TEST trade tha, bilkul doosre JPY longs jaisa — wahi pullback-hold
  shape, wahi zone se upar SL wali kamzori. Ise kya bachaya: +11.5
  pips par New York scan ne SL ko breakeven par le aaya, is liye
  trade free chal kar TP tak gaya, retest par SL hit hone ke bajaye.
  Teen haarne wale TEST trades ko ye mauqa kabhi mila hi nahi — unke
  SL price ke 10 pips favour mein jaane se pehle hi hit ho gaye.
  Sabak: **TEST trade jese hi +10 pips profit mein aaye, SL foran
  breakeven par le jao** — retest-after-entry wali shape se jeetne
  ka yahi ek rasta hai.
- **Ghalti aaj phir chaar baar dohrai gayi, aur ab ye ek maloom
  pattern hai, hairani nahi:** break par entry / pullback zone se
  upar entry, 10-pip SL jo retest ke andar baitha ho. GBPUSD,
  USDJPY, GBPJPY — teeno SL hit hue, phir retest aaya aur move
  hamare baghair chal gaya. Gold wahi ghalti doosri shakal mein
  hai — CLEAN trade haar gaya kyunke $2 SL (1 oz minimum ki
  majboori) normal noise ke andar tha: $3,775 level $3,773.48 par
  hold kar gaya, phir bhi 3775.48 wala SL hit ho gaya. Paancho
  band trades mein entry ka idea sahi tha; SL ki jagah masla thi.
- **Triple-JPY correlation, aakhri hisaab:** USDJPY −€0.65 +
  GBPJPY −€0.70 + EURJPY +€1.05 = **−€0.30** teeno par. Ek
  JPY-weakness bet ×3 lagbhag barabar raha, EURJPY ke breakeven
  move ne bacha liya. Us move ke baghair lagbhag −€2.40 hota.
  Dopehar wali correlation warning sahi thi — aur breakeven rule
  ne nuksan sasta rakha.
- **Aaj koi nayi ghalti nahi hui jo is hafte pehle log na hui ho**
  — retest ke baghair entry wali shakal ne Fri 4 Dec, Mon 7 Dec
  aur aaj nuksan diya. Nayi cheez ye hai ke jo fix kaam kiya
  (breakeven +10 pips par) aur ye saboot ke TEST trade jeet bhi
  sakta hai.

### Kal ke liye tabdeeli (Thu 10 Dec)

- **Breakeven rule, kal se: koi bhi khula trade jese hi +10 pips
  profit mein aaye, agle scan par uska SL breakeven par le jao
  — New York check ka intezar nahi.** EURJPY ne aaj saboot diya:
  +11.5 pips → breakeven → TP hit, net +€1.05, warna mumkin
  −€0.92 stop-out hota. London, dopehar aur New York — teeno
  scans par ye rule lagega.
- Gold: $2 SL maloom kamzori hai — kal gold ka setup sirf tab
  lena hai jab entry us level se kam se kam $3 upar ho jis par
  trade ho raha hai, taake aam $2 dip SL na kaat de. $4 wala
  bara gold SL ka sawal Friday review ke liye rehne do.
- EURUSD (abhi khula hai): TP 1.09023 / SL 1.08723. Agar London
  scan par +10 pips (1.08923) tak pahunch gaya to naye rule ke
  mutabiq SL breakeven par le jao.

### Hafte ka total ab tak (Mon 7 Dec se)

- 5944336 par strategy trades: 6 band, 1 jeet, 5 haar, realised
  net **−€4.66**; 1 trade abhi khula hai (EURUSD).
  - Mon 7 Dec: USDCAD SELL S16/S18, SL hit, net −€1.28.
  - Tue 8 Dec: koi trade nahi, net €0.
  - Wed 9 Dec: 5 band (1 jeet +€1.05, 4 haar −€4.43), realised
    net −€3.38; EURUSD abhi khula hai.
- Balance €1,157.91 → €1,153.25 (−€4.66, −0.40%).
- Strategy ranking is hafte (sirf band trades):
  - S02: 1 jeet / 2 haar (EURJPY jeet; USDJPY, GBPJPY haar) — net −€0.30.
  - S01/S18: 0 jeet / 2 haar (GBPUSD, USDCAD) — net −€2.30; EURUSD abhi khula hai.
  - S18 (gold): 0 jeet / 1 haar — net −€2.06.
  - S02/S10: 0 jeet / 1 haar (GBPJPY, S02 ke saath gina gaya) — net −€0.70.
  - S16/S18: 0 jeet / 1 haar (USDCAD, S01/S18 ke saath gina gaya).
  - S03–S15, S17, S19–S50 (upar walon ke ilawa): is hafte ab tak 0 trades.
- Clean vs test is hafte: clean 0 jeet / 1 haar; test 1 jeet /
  4 haar band, 1 test abhi khula hai.
- Backtest: aaj 33 pair-scans (11 pairs × 3 scans), 6 setups liye,
  27 wajah ke saath skip. Hafte mein kul 53 pair-scans, 7 setups
  liye (aaj 6 + Monday 1).
- Friday review mein ye dekhna hai: TEST trades is hafte 1 jeet /
  4 haar band hain; breakeven-at-+10-pips rule pehli tabdeeli hai
  jis ne TEST trade ko jeet mein badla; gold ka $2 SL aur
  triple-JPY correlation — dono par faisla chahiye.
