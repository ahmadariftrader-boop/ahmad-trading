# Trading Journal — Roman English (sab trades, shuru se ab tak)

Ye journal Roman English mein hai, taake Muhammad isko aasani se
parh sake. Har trade, har din, aur har lesson yahan hai — jo
trade jeeti, jo haari, aur kyun.

Account: Spotware demo **5944336**, EUR. Balance ab **€1,148.37**
(Fri 11 Dec, shaam ki report), koi khuli position nahi — account
weekend ke liye flat hai.
Pehla account IC Markets demo **10128681** tha ($142.93) — wo ab
Claude ka account hai, Muse us par trade nahi karta.

System (abhi, v6, 10 Dec shaam se): S01-S150 strategies, 11 pairs
(10 forex + gold XAUUSD), 0.01 lot per trade, SL/TP lazmi,
kam se kam 1:2 risk-reward, risk lagbhag €1 per trade. Gold ki
lot 1 oz hai (0.1 oz cTrader ne reject kar diya — minimum 1 oz
hai). **Friday review (11 Dec) se: gold SL $4 / TP $8, risk
lagbhag $4 per gold trade — $2 SL 0 jeet / 3 haar ke baad
retire kar diya gaya.** **Koi daily loss limit
nahi hai, koi equity floor nahi hai** — brake hata diya gaya
hai. Retest rule ab blocker nahi hai: clean trade pehle,
lekin setup ho to TEST trade bhi lo. Scans din mein 5 hain:
morning ~9:34 AM, London 1:27 PM, afternoon 4:58 PM,
New York 6:23 PM, evening ~8:56 PM.

---

## Summary — ek nazar mein

| Din | Trades | Win / Loss | Net result | Balance |
|---|---|---|---|---|
| Fri 4 Dec 2026 | 1 strategy trade + 1 test trade + 1 purani trade close | 0 win, 1 loss | Strategy: -$1.67. Purani trade: -€212.67 | $142.93 (purana account), €1,157.91 (naya) |
| Mon 7 Dec 2026 | 1 | 0 win, 1 loss | -€1.28 | €1,156.63 |
| Tue 8 Dec 2026 | 0 | — | €0 | €1,156.63 |
| Wed 9 Dec 2026 | 6 | 1 win, 4 loss band, 1 khuli | -€3.38 realised | €1,153.25 |
| Thu 10 Dec 2026 | 9 (8 nayi + kal wali 1) | 1 win, 8 loss band, 1 khuli (AUDUSD) | -€6.59 realised | €1,146.66 |
| Fri 11 Dec 2026 | 17 nayi | 9 win, 9 loss band (18 band) | +€1.71 | €1,148.37 |

Strategy trades total (Muse, 5944336 par, Mon 7 Dec se Fri 11 Dec
shaam tak): **33 band, 11 win, 22 loss, net -€9.54.** Is ke ilawa
Fri 4 Dec purane account par 1 loss -$1.67. Koi trade khuli nahi
— account weekend ke liye flat hai. Clean 0 win / 1 loss; TEST 11 win /
21 loss band.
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

## Strategy ranking (ab tak, band trades, Thu 10 Dec NY tak)

- **S02: 1 win, 1 loss — net +€0.40.** EURJPY BUY jeeta +€1.05
  (breakeven move ne bachaya); USDJPY BUY haara −€0.65.
  Ab tak ki ek hi jeetne wali strategy — lekin sirf 2 trades
  se faisla nahi hota.
- **S01/S18: 0 win, 2 loss — net −€2.04.** GBPUSD BUY −€1.02,
  EURUSD BUY −€1.02 (dono TEST, dono break-entry).
- **S18 (gold, CLEAN): 0 win, 1 loss — net −€2.06.** $2 SL
  bohat tight tha.
- **S01/S04: 0 win, 1 loss — net −$1.67** (Fri 4 Dec, purana
  account).
- **S16/S18: 0 win, 1 loss — net −€1.28** (Mon 7 Dec USDCAD).
- **S03/S18/S46: 0 win, 1 loss — net −€0.73** (Thu 10 Dec USDCAD).
- **S03/S18: 0 win, 1 loss — net −€0.72** (Thu 10 Dec USDJPY,
  CPI par SL hit).
- **S02/S10: 0 win, 1 loss — net −€0.70** (GBPJPY, S02 ke
  saath gina gaya).
- **S41/S18: 0 win, 0 loss — 1 trade khuli hai** (USDCHF BUY,
  Thu 10 Dec NY).
- **Baaki strategies: 0 trades.** S05–S15, S17, S19–S25,
  S26–S40, S42–S45, S47–S50 (S03, S41, S46 sirf upar wale
  combos mein aaye) — v5 ke 2 din mein in par koi setup hi
  nahi bana. Friday review mein ye flag honge, aur jo 2 din
  mein setup na de, usko hata kar nayi strategy add hogi.
- Backtest mein: S01/S04 1 win, S02 1 win, S21 0 win / 1 loss
  (provisional — 30-min candles se check hua tha).

Koi strategy abhi drop nahi ki — 1-2 trades se faisla nahi
hota. Friday review mein ranking banegi, aur usi se top 10,
phir top 5 winning setups niklenge.

---

## Rules jo ab system mein hain (v5, 8 Dec raat se)

- Demo only, Spotware 5944336 (EUR). Live kabhi nahi,
  jab tak demo test pass na ho aur Muhammad alag se
  faisla na kare.
- Har trade 0.01 lot (gold 1 oz), SL/TP lazmi, kam se kam 1:2.
- Trade ki koi count limit nahi, **koi daily loss limit
  nahi, koi equity floor nahi** — brake hata diya gaya hai.
- Clean trade pehle; setup ho to TEST trade bhi lo, TEST
  likh kar. Retest rule ab blocker nahi hai.
- **Breakeven rule (Wed 9 Dec se):** trade jese hi +10 pips
  profit mein aaye, agle scan par SL breakeven par le jao.
- Gold: volume 100 (1 oz), SL $2 / TP $4 — 0.1 oz cTrader
  reject karta hai (minimum 1 oz).
- Har win aur har loss ki wajah journal mein likhi
  jayegi — usi se top 10, phir top 5 setups niklenge.
- Friday ko koi position weekend par hold nahi karni.

---

## Aage kya hai

- Fri 11 Dec: London 1:27 PM, afternoon ~5 PM, New York
  6:23 PM (Friday close-out — koi position weekend par nahi),
  report 9:52 PM **aur Friday review**: TEST vs CLEAN ka
  hisaab, strategy ranking, jo strategies 2 din mein setup
  na dein unko hata kar nayi add karna.
- Backtest chalega: 3 Dec ko cTrader M15 se dobara check
  karna hai (pehli batch provisional hai).
- Funded challenge ka target: FTMO 2-Step $10,000 (fee
  €89 / $99) — lekin khareedna tabhi hai jab 1-2 haftay
  ke demo results achhe hon aur system prove ho jaye.
  Challenge par lot size badhega (0.05-0.10 lot), demo
  par nahi.

Last update: Thu 10 Dec 2026, raat 9:52 PM PKT (shaam ki
report ke baad).
Aage se har din ka journal isi file mein Roman English
mein update hoga.

## Update — Thu 10 Dec raat, v6 system (maximum trades, asli wala)

Tum ne sahi kaha — 6 din mein sirf 9 trades band, 1 jeet,
ye kaafi nahi hai. Reason ye nikla:
- 50 strategies mein se sirf 7 ne 2 din mein setup diya.
  Baaki sab wahi sweep/break/retest ke mukhtalif naam hain —
  jab market range mein ho to koi bhi fire nahi karta.
- Din mein sirf 3 baar market dekhi ja rahi thi — beech
  mein banne wale setups miss ho jate the.
- Caps aur filter trades rok rahe the: 1 trade per pair
  per scan, same direction dobara nahi, aur "ek USD move
  = ek bet" filter ne Thu ko 5 shorts mein se 4 rok diye.
Ab v6 hai:
- Strategies S01-S150 (100 nayi: M5 scalping, indicator
  crosses, sessions, harmonics, mean reversion, breakouts,
  gold-specific)
- Scans din mein 5 (subah 9:34 AM, London 1:27 PM,
  afternoon 4:58 PM, New York 6:23 PM, evening 8:56 PM)
- Caps khatm: ek pair par ek scan mein 2 trades, baad wale
  scan mein dobara same direction bhi ho sakta hai
- Correlation filter khatm: har pair apne setup par, chahe
  teeno ek hi direction mein hon
- M5-only aur indicator signals bhi TEST ke tor par lo,
  H4 alignment ke baghair bhi
- Library S151+ se live setups se 500 ki taraf badhegi
- Imaandari wali baat: zyada trades ka matlab shuru mein
  zyada haar bhi ho sakta hai (TEST ab tak 1 jeet / 7 haar
  hai) — lekin data hi maqsad hai, aur data ab aayega.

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

---

## Update — Thu 10 Dec, London scan 1:27 PM PKT

- **Kal wala EURUSD trade (trade 6) raat ko band ho gaya: SL hit
  1.08723 par, net −€1.02.** Fed ne 25bp hike karke rate 4.00–4.25%
  kar diya (9 Dec raat), BoC ne bhi 2.75% kar diya — dollar mazboot
  hua aur EURUSD SL se neeche chala gaya. Trade kabhi +10 pips tak
  nahi pahuncha, is liye breakeven rule use bachane ka mauqa hi
  nahi mila. Balance €1,153.25 → **€1,152.23**. TEST trades is
  hafte ab 1 jeet / 5 haar band hain.
- Balance €1,152.23, equity €1,152.23, account flat — phir **1 trade
  liya: USDCAD BUY, S03/S18/S46, TEST trade.**
- Entry 1.43341, SL 1.43241 (10 pips), TP 1.43541 (20 pips), 0.01 lot,
  risk lagbhag €0.85, 1:2 R:R. Order 334167707, position 310061305.
- Kyun liya: din ki sab se mazboot trend alignment — H4 +98.2 pips,
  H1 +92.8, M15 +35.4, teeno up. Asia range 1.42874–1.43061 toota,
  08:00 wali M15 candle +22.3 pips body (97% body) ke saath band hui
  1.43349 par, pullback 1.43296 par hold kiya. Fed/BoC ke baad news
  momentum bhi saath hai. TEST is liye ke retest 1.43061 ka wait
  nahi kiya — entry break par hai, SL broken level se upar hai.
- **Sirf 1 trade kyun, 5 shorts kyun nahi:** EURUSD, GBPUSD, AUDUSD,
  NZDUSD aur EURJPY — paancho ne ek saath Asia low toda, lekin ye
  ek hi USD-strength move hai, 5 alag setups nahi. Paancho shorts
  break-entry hote, retest ke baghair, aur H4 trend ke khilaf
  (AUDUSD ke ilawa sab par H4 abhi up hai). Paancho lena ek dollar
  bet ×5 hota. Ranking rule (pehle trend alignment, phir body-close
  shift, phir valid zone/hold) par sirf USDCAD long pass hota hai.
- Baaki 10 pairs mein koi setup nahi tha: USDJPY Asia high 161.171
  ke neeche atka hai (break nahi hua); USDCHF par 08:30 wali spike
  SNB decision ki hai (08:30 UTC), technical setup nahi, aur H4/H1
  align bhi nahi; gold ($3,770) Fed crash ke baad mid-range hai, koi
  sweep/break/retest nahi — gold skip nahi hua, setup hi nahi tha;
  EURGBP dead flat (Asia range sirf 7.3 pips).
- News aaj: SNB decision 08:30 UTC (hold expected), **US CPI
  13:30 UTC (6:30 PM PKT)** — dopehar ke scan ke baad; USDCAD
  trade SL/TP ke saath usmein jayega.
- Trade ke baad: balance €1,152.23, equity €1,152.14, free margin
  €1,142.92. Aaj ki trades: 1 khuli. Agar USDCAD +10 pips
  (1.43441) tak pahunche to dopehar ke scan par SL breakeven par
  le jana hai — New York ka intezar nahi.
- Hafte ka total: 7 trades band, 1 jeet / 6 haar, realised net
  **−€5.68**; balance €1,157.91 → €1,152.23 (−0.49%).

- **Dopehar ka scan (4:58 PM PKT): London wala USDCAD trade SL par
  band ho gaya, net −€0.73.** Entry 1.43341, close 1.43240 — retest
  1.43061 ki taraf pullback aaya aur 10-pip SL uske upar tha, wahi
  TEST kamzori jo London mein likhi thi. TEST trades is hafte ab
  1 jeet / 6 haar band hain. Balance €1,152.23 → **€1,151.50**.
- **Phir 1 trade liya: USDJPY BUY, S03/S18, TEST trade.**
- Entry 161.186, SL 161.086 (10 pips), TP 161.386 (20 pips), 0.01
  lot, risk lagbhag €0.85, 1:2 R:R. Order 334202770, position
  310120534. JPY pairs par relative SL/TP 10000/20000 hote hain
  (digits=3, 10 pips = 0.10 × 100000).
- Kyun liya: is scan ki ek hi full alignment — H4 +52.1, H1 +10.3,
  M15 +24.0, M5 +6.9, chaaro up. Asia high 161.171 toota: 11:00 wali
  M15 161.170 par band hui, 161.141 tak dip aaya, phir 11:45 wali
  M15 (+4.7 body) 161.187 par band hui — London wala watch level
  aakhir toota. TEST is liye ke clean retest hold nahi hua, dip
  level se neeche gaya tha. Magar SL 161.086 broken Asia high se
  neeche hai, is liye 161.171 ka retest humein stop out nahi karega
  — subah wale USDCAD TEST se behtar SL placement hai.
- Baaki 10 pairs mein koi setup nahi tha: EURUSD aur GBPUSD Asia
  low ke neeche gir rahe hain, retest nahi, H4 ke khilaf — short
  lena chasing hota; USDCHF SNB spike se 44 pips upar hai
  (0.85878 vs Asia high 0.85439), pullback nahi, 24h high 0.85929
  ke neeche — chase karna hota; USDCAD aaj pehle hi trade ho chuka
  (dobara same direction nahi); gold ($3,782) mid-range, koi
  sweep/break nahi — gold skip nahi hua, setup hi nahi tha;
  AUDUSD, GBPJPY, EURJPY, NZDUSD, EURGBP mid-range ya flat.
- News: **US CPI 13:30 UTC (6:30 PM PKT)** — is scan ke baad;
  USDJPY trade SL/TP ke saath usmein jayega. New York scan par
  dekhna hai ke idea bacha ya nahi. Agar USDJPY +10 pips
  (161.286) tak pahunche to SL breakeven par le jana hai.
- Trade ke baad: balance €1,151.50, equity €1,151.37, free margin
  €1,142.16. Aaj ki trades: 2 (1 band loss, 1 khuli).
- Hafte ka total: 8 trades band, 1 jeet / 7 haar, realised net
  **−€6.41**; balance €1,157.91 → €1,151.50 (−0.55%).

- **New York check (6:23 PM PKT, trade 6:47 PM par): USDJPY trade
  CPI par SL par band, net −€0.72 — aur naya TEST trade USDCHF
  par liya.**
- 6:23 PM wale scan par balance €1,151.50, equity €1,151.41, 1
  khuli trade (USDJPY BUY). **US CPI 6:30 PM PKT par tha** — scan
  15-minute news blackout ke andar tha, is liye scan par koi naya
  trade nahi liya. Blackout khatam hone ka intezar kiya aur 6:47
  PM par do watch levels dobara check kiye.
- **USDJPY (trade 2) CPI ke release second par SL par band ho
  gaya.** Close 161.074, 13:30:01 UTC — SL 161.086 tha, 1.2 pips
  slippage ke saath fill hua. Entry 161.186, gross −€0.64,
  commission −€0.08, net **−€0.72**. Balance €1,151.50 →
  **€1,150.78**. 6:23 PM par price 161.182 thi (entry se −0.4
  pips) — profit mein nahi thi, is liye breakeven move nahi hua;
  idea zinda tha (161.171 se upar hold kar rahi thi), SL/TP ke
  saath CPI mein chhoda tha. Sabak: Asia-high break din bhar
  hold karta raha, magar 10-pip SL CPI spike candle ko nahi jhel
  sakta — USDCHF ki CPI candle ki range 43.6 pips thi
  (0.85565–0.86001). SL ko level se neeche rakhna subah wale
  trade se behtar tha, magar news volatility aam pullback se
  alag scale hai. TEST trades is hafte ab 1 jeet / 7 haar band
  hain.
- **Phir 1 trade liya: USDCHF BUY, S41/S18, TEST trade.**
- Entry 0.85910, SL 0.85810 (10 pips), TP 0.86110 (20 pips),
  0.01 lot, risk lagbhag €0.85, 1:2 R:R. Order 334236774,
  position 310170934, clientOrderId MUSE-DAILY-20261210-03.
  relative SL/TP 100/200 (USDCAD jaisi hi 5-digit pair hai).
- Kyun liya: dopehar wala watch trigger bilkul waisa hi fire hua
  jaisa set kiya tha — 0.8582–0.8589 ki consolidation jo ghanto
  se hold kar rahi thi, upar tooti; CPI candle uske upar band hui
  (0.85933); agli M15 uske upar hold ki (low 0.85917, close
  0.85947). H4 +46.5, H1 +38.3, M15 +58.8 — teeno up. SL 0.85810
  toote hue level 0.8589 se neeche hai, is liye level ka retest
  humein stop out nahi karega. Entry 6:47 PM par li, CPI
  blackout khatam hone ke baad. TEST is liye ke entry news-spike
  break par hai, 0.8589 ka clean retest hold nahi hua.
- Kya ghalat ho sakta hai: CPI ke baad whipsaw — CPI candle ki
  range 43.6 pips thi, aftershock abhi bhi 10-pip SL le sakta hai.
  TP 0.86110 CPI spike high 0.86001 se upar hai, is liye asli
  continuation chahiye, sirf spike high ka retest nahi.
- Gold ka setup khatam: 6:23 PM par gold $3,797.71 tha
  (chaaro timeframes up, $3,782 watch level se upar) magar
  entry $3,756 low se ~$42 upar chase hoti aur $2 SL CPI ko nahi
  jhel sakta — blackout mein entry nahi li. 6:47 PM par dobara
  check kiya to gold **$3,778.42 — $3,782 se neeche, setup
  khatam**. Gold skip nahi hua, CPI ke baad setup hi nahi raha.
- Baaki pairs mein koi setup nahi tha: EURUSD gir raha hai, retest
  nahi, H4 ke khilaf; GBPUSD mixed, koi break nahi; AUDUSD
  mid-range choppy; USDCAD aaj pehle hi trade ho chuka (dobara
  same direction nahi); GBPJPY aur EURJPY conflicting, mid-range;
  NZDUSD flat; EURGBP dead flat.
- Trade ke baad: balance €1,150.78, equity €1,150.49, free margin
  €1,104.40. Aaj ki trades: 3 (2 band loss, 1 khuli — USDCHF).
- **Kal Juma hai — Friday close-out rule lagega:** New York check
  par koi bhi khuli position band karni hai, weekend par hold nahi
  karna, jab tak breakeven par aur TP se chand pips door na ho.
- Hafte ka total: 9 trades band, 1 jeet / 8 haar, realised net
  **−€7.13**; balance €1,157.91 → €1,150.78 (−0.61%). Clean 0
  jeet / 1 haar; test 1 jeet / 7 haar band, 1 test khuli (USDCHF).

## Shaam ka scan — Jumerat 10 Dec 2026, 8:56 PM PKT

- Session active, login **5944336**, demo. Scan se pehle balance
  €1,152.85, equity €1,152.85, koi khuli position nahi.
- **USDCHF BUY (trade 3, New York) TP par band hui:** close
  0.86110, gross +€2.15, commission −€0.08, net **+€2.07**.
  Balance €1,150.78 → **€1,152.85**. Hafte ki doosri jeet, aur
  Budh ke baad pehli TEST jeet. TEST trades band ab **2 jeet /
  7 haar**.
- Aaj poora din ek hi dollar-mazbooti ki move thi (Fed hike +
  US CPI). Shaam tak H4 bhi H1/M15 se mil gaya — subah H4
  abhi up tha is liye shorts skip kiye the, ab woh wajah
  khatam ho gayi.

### 6 trades li — sab TEST

| # | Strategy | Pair | Dir | Entry | SL | TP | Order / Position |
|---|----------|------|-----|-------|----|----|------------------|
| 4 | S10/S18/S127 | USDCAD | BUY | 1.43983 | 1.43883 | 1.44183 | order 334287614, position 310269341 |
| 5 | S18/S41 | USDCHF | BUY | 0.86398 | 0.86298 | 0.86598 | order 334287639, position 310269377 |
| 6 | S10/S18 | EURUSD | SELL | 1.07874 | 1.07974 | 1.07674 | order 334287657, position 310269412 |
| 7 | S10/S18 | GBPUSD | SELL | 1.29371 | 1.29471 | 1.29171 | order 334287675, position 310269445 |
| 8 | S10/S18 | AUDUSD | SELL | 0.65331 | 0.65431 | 0.65131 | order 334287705, position 310269493 |
| 9 | S144/S10 | XAUUSD | SELL | 3742.70 | 3744.70 ($2) | 3738.70 ($4) | order 334287794, position 310269544 — **7 second mein SL hit, net −€2.22** |

- USDCAD sab se mazboot setup: H4 +183.5, H1 +98.7, M15 +87.9,
  M5 +67.1; aakhri 3 H1 candles ki bodies 53%, 82%, 91% — S10
  saaf fire hua; 24h high 1.43544 taaza break hua. TEST is liye
  ke entry break par hai, koi retest hold nahi hua.
- USDCHF: CPI spike high 0.86001 toota aur hold kiya, price
  0.86416 — subah wale trade ka TP 0.86110 ab 30 pips neeche hai,
  ye NAYA setup hai, purane trade ki dobara entry nahi. TEST
  (0.86001 ka clean retest nahi hua).
- EURUSD, GBPUSD, AUDUSD shorts: chaaro timeframes down, H1
  mein 3 mazboot down candles; Asia low subah toota tha, price
  ab din ke low par hai. TEST — entry break level se 40–80
  pips door hai, koi retest nahi.
- Gold: $3,750 round level toota (S144), chaaro timeframes
  down. Spot check par $3,737.06 tha, magar fill tak gold $5.6
  bounce kar gaya — entry **$3,742.70** mili; phir 7 second
  mein SL $3,744.70 hit (close 3744.90). Net **−€2.22**.
- Skip kiye: USDJPY (161.701 high se 0.4 pips neeche, close
  upar nahi hua — watch level); GBPJPY aur EURJPY (H4 abhi
  align nahi, conflicting); NZDUSD (S10 saaf fire nahi hua,
  sirf 1 H1 body 50% se upar, M5 momentum khatam); EURGBP
  dead flat.
- **Correlation note:** 6 trades mein se 6 hi ek hi dollar
  move hain — 2 USD long, 3 USD short, 1 gold short. v6 ke
  mutabiq correlation filter khatam hai, har pair apne setup
  par liya gaya — magar saaf likh raha hoon: agar dollar
  raat ko palat gaya to 5 khuli trades ek saath haarengi
  (max ~€4.25 + commission). Friday review dekhega ke "ek
  move, kayi pairs" behtar hai ya "ek move, ek pair".

### Gold ka sabak — $2 SL nahi chal sakta (doosra saboot)

- Gold trade 9 $2 SL par doosri haar hai (pehli bhi isi wajah
  se thi). Saboot: spot check se fill tak gold $5.6 chala,
  phir 7 second mein $2.2 aur. M5 ki range $6+ hai — $2 SL
  normal gold noise bhi nahi jhel sakta. **Friday review:
  ya gold SL bara karo (~$5 risk), ya sirf retest wali gold
  entries lo — har trade $2 de kar wahi sabak mat dohrao.**

### Trade ke baad

- get_positions: 5 khuli positions (USDCAD, USDCHF, EURUSD,
  GBPUSD, AUDUSD — SL/TP bilkul waisi jaisi lagayi thi), koi
  pending order nahi. Gold pehle hi SL par band (get_deals se
  confirm).
- Balance €1,150.63, equity €1,148.87, free margin €1,065.20.
- Aaj ki trades: 9 (5 band, 5 khuli). Koi breakeven move nahi —
  koi bhi khuli trade abhi +10 pips par nahi.
- **Kal Juma hai — Friday close-out rule:** New York check par
  koi bhi khuli position band karni hai, weekend par hold nahi.
  **Friday shaam ke scan par koi nayi trade nahi.**
- Hafte ka total: 11 trades band, 2 jeet / 9 haar, realised net
  **−€7.28**; balance €1,157.91 → €1,150.63 (−0.63%). Clean 0
  jeet / 1 haar; test 2 jeet / 8 haar band, 5 test khuli.
- Backtest: is scan mein 11 pair-scans, 6 setups liye, 5 skip
  wajah ke saath. Hafte mein 97 pair-scans, 16 setups liye.

## Shaam ki report — 21:52 PKT (demo, Spotware 5944336)

- Session active, login **5944336**. Balance **€1,146.66**,
  equity **€1,147.41**, free margin €1,141.35. Koi pending
  order nahi.
- **Shaam ke scan ke baad 5 mein se 4 trades SL par band ho
  gayin** — 20:56 wali correlation warning aik ghante ke andar
  sach ho gayi. Chaaro ek hi post-CPI dollar pullback ki
  shikaar huin, entries break level se 40–95 pips door thi:

| # | Strategy | Pair | Dir | Entry | Exit (SL) | Net | Kitni jaldi |
|---|----------|------|-----|-------|-----------|-----|-------------|
| 4 | S10/S18/S127 | USDCAD | BUY | 1.43983 | 1.43882 | −€0.73 | ~2 minute mein (deal 349069628) |
| 7 | S10/S18 | GBPUSD | SELL | 1.29371 | 1.29472 | −€1.04 | ~2 minute mein (deal 349069702) |
| 5 | S18/S41 | USDCHF | BUY | 0.86398 | 0.86297 | −€1.16 | ~18 minute mein (deal 349074030) |
| 6 | S10/S18 | EURUSD | SELL | 1.07874 | 1.07975 | −€1.04 | ~18 minute mein (deal 349074058) |

- **Sirf 1 trade khuli hai: AUDUSD SELL (trade 8, S10/S18)**,
  entry 0.65331, SL 0.65431, TP 0.65131. Price ab 0.65252,
  floating **+€0.75**. Shaam ki 6 trades mein se akeli bachi
  hui — AUDUSD sab se zyada gira tha, is liye uska pullback
  SL tak nahi pahuncha. get_positions aur get_spot_prices se
  confirm.
- Saari closing details get_deals se verify ki hain; overnight
  EURUSD close bhi dobara check kiya (deal 348726037, close
  1.08723, net −€1.02).

### Aaj ka final — Jume-raat 2026-12-10

- Aaj 9 trades li (trades 1–5, 9; trade 6 Budh ki thi, raat ko
  band hui). Aaj band hui: **9, 1 jeet, 8 haar, net −€6.59**.
  - EURUSD BUY (trade 6, overnight), SL, net −€1.02.
  - USDCAD BUY (trade 1, London), SL, net −€0.73.
  - USDJPY BUY (trade 2, afternoon), CPI par SL, net −€0.72.
  - USDCHF BUY (trade 3, New York), **TP hit, net +€2.07** —
    aaj ki akeli jeet.
  - XAUUSD SELL (trade 9, evening), 7 second mein SL, net −€2.22.
  - USDCAD BUY (trade 4, evening), ~2 min mein SL, net −€0.73.
  - GBPUSD SELL (trade 7, evening), ~2 min mein SL, net −€1.04.
  - USDCHF BUY (trade 5, evening), ~18 min mein SL, net −€1.16.
  - EURUSD SELL (trade 6, evening), ~18 min mein SL, net −€1.04.
- Balance €1,153.25 → **€1,146.66** (−€6.59). 1 trade khuli
  (AUDUSD, +€0.75 floating).

### Aaj ka sabak — chase entries ek saath haar gayin

- Shaam ke scan mein 6 trades li gayin jo asal mein ek hi bet
  thi: dollar ka move pehle hi 40–95 pips chal chuka tha,
  entries din ke extreme par thi, 10-pip SL, koi retest nahi.
  CPI ke baad dollar ne normal pullback liya — reversal nahi,
  sirf noise — aur 5 forex trades mein se 4 18 minute ke andar
  mar gayin. 20:56 wali warning ("agar dollar raat ko palat
  gaya to 5 khuli trades ek saath haarengi") sahi thi, bas
  ye raat ko nahi, chand minute mein ho gaya.
- **Dohraya gaya ghalti, phir se likh raha hoon:** break par
  entry, retest ke baghair, SL wahi jahan pullback aata hai.
  Yehi shape is hafte ki aksar TEST haaro ke peeche hai — ab
  **TEST trades 2 jeet / 12 haar** band hain. Is hafte ki 2
  jeetein (Budh EURJPY, aaj USDCHF) dono mein SL toote hue
  level ke NEECHE tha, is liye retest unhe nahi maar saka.
  Shaam ki trades 4–7 mein bhi SL level ke neeche tha, phir
  bhi haar gayin — kyunke entries level se itni door thi ke
  pullback chhota retest nahi, 40–95 pips ka wapas aana tha.
  Level se faasla utna hi zaroori hai jitni SL ki jagah.
- Gold: $2 SL aik hi din mein doosri dafa fail hua (7-second
  haar). Friday review faisla karega: gold SL bara karo ya
  gold momentum trades band karo.

### Kal ke liye tabdeeli — Juma 2026-12-11

- **Friday close-out rule:** AUDUSD trade New York check par
  band karni hai, weekend par hold nahi. **Friday shaam ke
  scan par koi nayi trade nahi.**
- **Friday review kal shaam:** hafte ki strategy ranking
  (S01–S150), kis strategy ne setup diya aur kis ne kabhi
  nahi diya, gold $2 SL ka faisla, aur "ek move, kayi pairs"
  ka sawaal — saath ye bhi ke S10 momentum-chase entries
  (break level se door) band kar dein ya sirf retest par lein.

### Hafte ka total (Peer 2026-12-07 se)

- 5944336 par: **15 trades band, 2 jeet, 13 haar, realised
  net −€11.25**; 1 trade khuli (AUDUSD, +€0.75).
  - Peer: 1 band, 0 jeet / 1 haar, net −€1.28.
  - Mangal: koi trade nahi, net €0.
  - Budh: 5 band, 1 jeet / 4 haar, net −€3.38.
  - Jume-raat: 9 band, 1 jeet / 8 haar, net −€6.59.
- Balance €1,157.91 → **€1,146.66** (−€11.25, −0.97%).
- Clean vs test: clean 0 jeet / 1 haar; test 2 jeet / 12 haar
  band, 1 test khuli (AUDUSD).
- Backtest: hafte mein 97 pair-scans, 16 setups liye.

## Juma 2026-12-11 — Subah ka scan (09:34 PKT)

- **Raat ko AUDUSD trade 8 TP par band: net +€1.79.** Entry
  0.65331, close 0.65131, gross +€1.85, commission −€0.06.
  Balance €1,146.66 → **€1,148.45**. Is hafte ki teesri TEST
  jeet (Budh EURJPY, Jume-raat USDCHF, ab AUDUSD). TEST trades
  band ab **3 jeet / 12 haar**.
- Session active, login **5944336**, demo. Balance €1,148.45.
  Scan se pehle koi khuli trade nahi.
- **USDJPY BUY liya — S18/S127, TEST.** Entry **161.695**,
  SL **161.595** (10 pips), TP **161.895** (20 pips), 0.01 lot,
  order 334440888, position 310410877, clientOrderId
  MUSE-DAILY-20261211-01, commission −€0.04. Risk ~€0.85,
  reward ~€1.70, 1:2 R:R.
- Kyun liya: kal ke journal mein likha watch level tha —
  04:30 wali M15 candle **161.704** par band hui, 20-bar high
  **161.701** ke upar. H4 +102.1, H1 +69.8, M15 teen up closes,
  M5 paanch up closes, EMA 9 EMA 21 ke upar — chaaro timeframe
  up. TEST is liye ke entry break par hai, level se sirf 0.3
  pips upar, retest nahi hua. Lekin SL achhi jagah hai:
  161.595 toote hue level 161.701 ke NEECHE hai, is liye retest
  humein nahi maarega — wahi placement jo is hafte ki dono
  jeeton mein thi.
- Kya ghalat ho sakta hai: break sirf 0.3 pips ka hai, Asia high
  161.707 abhi nahi toota — price wapas 161.701 ke neeche aa
  sakta hai. Dollar ka pullback 10-pip SL le sakta hai. TP
  161.895 ko asli continuation chahiye.
- Pehli create_order call fail hui (orderType missing) — dobara
  orderType MARKET ke saath ki, fill exact mila. Aage se
  orderType hamesha bhejna hai.
- Baaki 10 pairs skip, wajah ke saath: USDCHF level nahi toota
  (0.86528, Asia high 0.86535 ke neeche); EURUSD/GBPUSD Asia
  low ke paas magar break nahi; AUDUSD mid-range; USDCAD
  extended, koi fresh break nahi; GBPJPY/EURJPY timeframe
  conflict; NZDUSD flat; EURGBP dead flat; **gold ka koi setup
  nahi** — raat ko $3,742 se $3,641.54 tak gira, ab $3,649.50
  bounce kar raha hai; short lena $200 girawat ko chase karna
  hota, long ka koi sweep+shift nahi. Gold skip nahi kiya gaya
  pair ke tor par — setup hi nahi tha.
- Verify kiya: 1 khuli position (USDJPY BUY, SL/TP exact),
  balance €1,148.45, equity €1,148.34, free margin €1,139.05.
- Aaj Friday close-out rule hai: New York check par khuli
  trade band karni hai, weekend hold nahi. Shaam ke scan par
  koi nayi trade nahi.
- Hafte ka total ab: **16 trades band, 3 jeet, 13 haar,
  realised net −€9.46**; 1 trade khuli (USDJPY). Balance
  €1,157.91 → **€1,148.45** (−€9.46, −0.82%). Backtest: hafte
  mein 108 pair-scans, 17 setups liye.

## Juma 2026-12-11 — London scan (13:27 PKT)

- Session active, login **5944336**, demo. Balance €1,147.78.
  Scan se pehle koi khuli trade nahi.
- **Subah wala USDJPY BUY (trade 1) SL par band ho gaya scan se
  pehle: close 161.593, net −€0.67** (gross −€0.59, commission
  −€0.08). Entry 161.695 tha, 0.3-pip wala marginal break fail
  hua — price ne 161.701 retest kiya aur SL tod diya. Balance
  €1,148.45 → **€1,147.78**. TEST trades band ab **3 jeet /
  13 haar**.
- Subah se market poori tarah palat gaya: 07:00 UTC se dollar
  neeche aaya — EURUSD Asia low 1.07618 se 1.08293 (+67 pips),
  GBPUSD 1.28970 se 1.29604, USDJPY 161.707 se 161.058, gold
  $3,641.54 se $3,709.98 (+$68). Subah ka scan is ka aaina tha.
- **9 trades liye — sab TEST, S03/S18 Asia-range breakout
  (London open momentum S20 bhi, jahan laga):**

| # | Pair | Dir | Entry | SL | TP | Order |
|---|------|-----|-------|----|----|-------|
| 2 | EURUSD | BUY | 1.08244 | 1.08144 | 1.08444 | 334484773 |
| 3 | GBPUSD | BUY | 1.29560 | 1.29460 | 1.29760 | 334484785 |
| 4 | USDJPY | SELL | 161.128 | 161.228 | 160.928 | 334484793 |
| 5 | USDCAD | SELL | 1.43547 | 1.43647 | 1.43347 | 334484796 |
| 6 | USDCHF | SELL | 0.85750 | 0.85850 | 0.85550 | 334484813 |
| 7 | NZDUSD | BUY | 0.53879 | 0.53779 | 0.54079 | 334484823 |
| 8 | EURJPY | BUY | 174.429 | 174.329 | 174.629 | 334484844 |
| 9 | GBPJPY | BUY | 208.785 | 208.685 | 208.985 | 334484849 |
| 10 | XAUUSD | BUY | 3713.07 | 3711.07 ($2) | 3717.07 ($4) | 334484855 |

- Sab forex 0.01 lot, SL 10 pips / TP 20 pips, 1:2 R:R, risk
  ~€0.85 har trade. Gold volume 100 (1 oz), SL $2 / TP $4,
  risk ~$2. Sab orderType MARKET se ek hi baar mein fill hue
  — subah wali ghalti nahi dohrayi.
- Kyun liye: har pair ne apna Asia range toda body close ke
  saath, London open par staircase candles (EURUSD 07:00
  +11.4, 07:30 +13.7, 08:15 +10.2). TEST is liye ke kisi mein
  retest nahi hua — entry break par hai. USDCHF sab se door
  hai, level se 27 pips neeche; baaki 5–16 pips.
- **Masla, saaf likha:** 9 mein se 6 trades mein SL toote hue
  level ke ghalat taraf hai (EURUSD, USDJPY, USDCAD, USDCHF,
  EURJPY, gold) — normal retest aate hi SL mar jayega. Yehi
  shape is hafte ki 14 TEST haaron mein se 13 ke peeche hai.
  Sirf GBPUSD, NZDUSD aur GBPJPY mein SL level ke sahi taraf
  hai — un ke jeetne ka chance sab se zyada hai.
- **Correlation:** ye 9 trades ek hi bet hain — dollar ka
  pullback. v6 ke mutabiq filter nahi lagaya, sab liye, lekin
  likha ja raha hai: agar dollar wapas chadha to 9 ke 9 ek
  saath haar jayenge (max ~€8.50 forex + ~€2 gold + commission).
  Kal shaam bhi yehi hua tha (6 trades, 5 haare 18 minute
  mein). Farq aaj: entry level se 5–16 pips door hain, 40–95
  nahi. Aaj shaam ki Friday review ko ye data milega.
- **Gold teesri baar $2 SL par:** $2 wala SL is hafte do baar
  fail ho chuka hai (kal 7 second mein). Aaj fill $3,713.07
  mila — scan ke $3,709.98 se $3.09 upar, placement ke dauraan
  gold phir tezi se hila. Rule ke mutabiq liya gaya; aaj raat
  ki Friday review ko faisla karna hai — SL bada karein ya
  gold momentum trades band karein.
- 2 pairs skip, wajah ke saath: AUDUSD — 07:30 wala break
  purana ho gaya, price 45 minute se 0.6513–0.6519 par ruka
  hai, full-range high 0.65198 abhi nahi toota (08:15 close
  exactly level par). 0.65198 ke upar close aaye to dopahar
  wale scan par long hoga. EURGBP — dead flat, Asia range
  sirf 7.1 pips, koi setup nahi.
- Koi breakeven move nahi — subah wali trade band ho chuki,
  nayi trades abhi khuli hain, koi +10 pips par nahi.
- Verify kiya: 9 khuli positions, sab mein SL/TP exact jaisa
  lagaya tha, koi pending order nahi. Balance €1,147.78,
  equity €1,148.64, free margin €1,000.75.
- Aaj Friday close-out rule hai: New York check par khuli
  trades band karni hain, weekend hold nahi. Shaam ke scan
  par koi nayi trade nahi.
- Hafte ka total ab: **17 trades band, 3 jeet, 14 haar,
  realised net −€10.13**; 9 trades khuli. Balance €1,157.91
  → **€1,147.78** (−€10.13, −0.87%). Backtest: hafte mein
  119 pair-scans, 26 setups liye.

## Dopahar scan — 2026-12-11, 16:58 PKT
- Session active, login 5944336, demo. Balance €1,150.39,
  equity €1,150.67, free margin €1,133.72. 2 khuli positions
  (GBPUSD, NZDUSD — London wali bachi hui), koi pending nahi.
- **London trades band hui — 4 TP jeet, 3 SL haar, net +€2.61:**
  EURUSD TP +€1.76, USDCAD TP +€1.21, USDCHF TP +€2.11,
  EURJPY TP +€1.05; USDJPY SL −€0.68, GBPJPY SL −€0.67,
  gold SL −€2.17. Pehla scan is hafte mein jis mein TP
  haar se zyada (4-3). Jo 3 haare, un mein SL level ke
  ghalat taraf tha — aur gold ka $2 SL teesri baar fail.
  Bachi hui 2 (GBPUSD, NZDUSD) dono mein SL sahi taraf tha.
- Hafte ka total ab: **24 band, 7 jeet, 17 haar, net −€7.52**.
  TEST band: 7 jeet / 16 haar; clean 0 jeet / 1 haar.
- London wala pullback ruk kar ulta ho raha hai: EURUSD
  1.08499 se 1.08234, GBPUSD 1.29729 se 1.29566, USDJPY
  160.962 se wapas 161.228, gold $3,738.37. Is scan mein
  zyada tar M5 EMA cross (S54) pullback par liye.
- **7 nayi trades, sab TEST:** AUDUSD BUY 0.65339, SL
  0.65239, TP 0.65539 (S03/S18 — London watch level 0.65198
  toota, entry level se 14 pips door, SL level ke ghalat
  taraf); USDJPY BUY 161.205, SL 161.105, TP 161.405 (S04
  — Asia low 161.163 sweep hua, phir close wapas upar, SL
  level ke sahi taraf); EURUSD SELL 1.08234, SL 1.08334,
  TP 1.08034 (S54 — M5 EMA cross neeche); USDCAD BUY
  1.43543, SL 1.43443, TP 1.43743 (S54 — M5 EMA cross upar);
  EURJPY SELL 174.470, SL 174.570, TP 174.270 (S54);
  USDCHF BUY 0.85900, SL 0.85800, TP 0.86100 (S54 — fill
  scan se 2.9 pips kharab); EURGBP SELL 0.83542, SL 0.83642,
  TP 0.83342 (S54 — sab se flat pair, M5 bodies chhoti).
- **Skip, wajah ke saath:** GBPUSD — koi naya setup nahi,
  long pehle se khula; NZDUSD — M5 cross sirf 0.08 pips
  ka (flat), aur long pehle se khula hai, short hedge
  banta, nahi liya; GBPJPY — koi fresh cross/break nahi;
  gold — $3,740 level par hai, us ke upar close nahi hua,
  watch: $3,740.18 ke upar close aaye to S143/S18 long.
- **Correlation:** 7 mein se 5 ek hi bet hain — dollar
  pullback ka ulta (fade). v6 ke mutabiq filter nahi lagaya,
  sab liye, lekin likha ja raha hai: agar dollar phir girne
  laga to 5 ek saath haar jayenge (max ~€4.25 + commission).
- **Breakeven move nahi:** GBPUSD +0.6 pips, NZDUSD +4.2
  pips — koi +10 par nahi pahuncha.
- **Friday close-out:** New York check par SAB khuli trades
  band karni hain, weekend hold nahi. Shaam ke scan par
  koi nayi trade nahi.
- Verify kiya: 9 khuli positions, sab mein SL/TP exact jaisa
  lagaya tha, koi pending order nahi. Balance €1,150.39,
  equity €1,149.71, free margin €1,032.04. Aaj 17 trades
  (8 band, 9 khuli).
- **Gold $2 SL ab 0 jeet / 3 haar:** Friday review aaj raat
  ko faisla kare — SL bada karein ya gold momentum trades
  band karein. S54 ke results bhi review mein.
- Hafte ka total: **24 band, 7 jeet, 17 haar, net −€7.52**;
  9 trades khuli. Balance €1,157.91 → **€1,150.39**
  (−€7.52, −0.65%). Backtest: hafte mein 130 pair-scans,
  33 setups liye.

## New York check — 2026-12-11, 18:23 PKT (Friday close-out)
- Session active, login 5944336, demo. Balance €1,147.84,
  equity €1,148.28. 6 khuli positions, koi pending nahi.
- **Dopahar wali 3 S54 trades SL par band hui — net −€2.55:**
  USDCAD BUY SL 1.43443, net −€0.72; EURJPY SELL SL 174.57,
  net −€0.67; USDCHF BUY SL 0.85800, net −€1.16. Teeno M5 EMA
  cross (S54) pullback fade par thi — teeno ~1.5 ghante mein
  SL kha gayi. S54 ab tak: 0 TP jeet, 3 SL haar.
- **Breakeven move nahi:** koi trade +10 pips par nahi
  pahuncha. Sab se qareeb EURUSD SELL (trade 13) +8.7 pips.
  Koi amend nahi kiya.
- **Friday close-out — SAB 6 band kar di:** koi bhi trade
  breakeven par AUR TP ke qareeb nahi thi, is liye koi
  exception nahi. GBPUSD BUY 1.29506, net −€0.60; NZDUSD BUY
  0.53902, net +€0.17; AUDUSD BUY 0.65313, net −€0.30;
  USDJPY BUY 161.25, net +€0.18; EURUSD SELL 1.08147, net
  +€0.70 (sab se achi, lekin TP se 11.3 pips door thi, is
  liye rule ne band kar di); EURGBP SELL 0.83502, net +€0.38.
  Close-out net **+€0.53** (4 jeet, 2 haar).
- Verify kiya: koi khuli position nahi, koi pending order
  nahi. Balance **€1,148.37**, equity €1,148.37, free margin
  €1,148.37. Account weekend ke liye flat hai. Shaam ke scan
  par bhi koi nayi trade nahi.
- **Naye setups ka scan — kisi pair par koi setup nahi:**
  EURUSD mid-range, koi break nahi; GBPUSD mid-range, M15
  whipsaw; USDJPY M15 3 rising closes lekin chhoti, 161.395
  nahi toota; AUDUSD day high 0.65393 ke neeche ruka; USDCAD
  whipsaw; GBPJPY whipsaw; EURJPY whipsaw; USDCHF 0.86012 ke
  neeche, close upar nahi hua; NZDUSD M5 bilkul flat; EURGBP
  dead flat; gold $3,726.95 — $3,740.18 ke upar close nahi
  hua, watch trigger nahi hua. Friday close-out ki wajah se
  waise bhi koi nayi trade nahi leni thi — nayi trade
  weekend hold hoti.
- **S54 ka faisla review ke liye:** dopahar mein 5 li, 3 SL
  haar, 2 sirf close-out ki wajah se bachi (+€0.70, +€0.38)
  — zero TP. 10-pip SL M5 noise ke andar hai. Review aaj
  raat: S54 drop karein, ya sirf retest par lein / SL bada
  karein.
- **Gold $2 SL ab 0 jeet / 3 haar:** review aaj raat faisla
  kare — SL bada karein ya gold momentum trades band karein.
- **Hafte ka FINAL total:** **33 band, 11 jeet, 22 haar,
  net −€9.54**; 0 khuli. Aaj: 18 band, 9 jeet / 9 haar,
  net +€1.71 (subah ke balance se −€0.08). Balance
  €1,157.91 → **€1,148.37** (−€9.54, −0.82%). Clean 0 jeet
  / 1 haar; test 11 jeet / 22 haar. Backtest: hafte mein
  141 pair-scans, 33 setups liye.

## Shaam ka scan — Juma 11 Dec 2026, 8:56 PM PKT (koi nayi trade nahi)

- Session active, login 5944336, demo. Balance **€1,148.37**,
  equity €1,148.37, free margin €1,148.37. Koi khuli position
  nahi, koi pending order nahi. Account weekend ke liye flat
  hai — Friday close-out New York check par ho chuka tha.
- **Friday rule ki wajah se koi nayi trade nahi li.** Nayi trade
  ab weekend hold hoti, jo rule mana karta hai. Scan log kiya,
  trade nahi li.
- Aaj ke deals verify kiye: **35 deals (17 open + 18 close),
  commission total −€1.57.** Balance journal se bilkul match
  karta hai (€1,148.37) — aaj ka hisaab confirm hai.
- Scan (11 pairs, H1 / M15): EURUSD 1.07847 mid-range, neeche
  gir raha; GBPUSD 1.29267 whipsaw; USDJPY 161.280, 161.395
  nahi toota; AUDUSD 0.65244, day high 0.65393 ke neeche ruka;
  USDCAD 1.43674 whipsaw; GBPJPY 208.48 whipsaw; EURJPY
  173.937, Asia high se neeche gir gaya; USDCHF 0.86085 —
  Asia low 0.86012 reclaim kar liya, 7.3 pips upar, lekin M15
  chhoti candles, koi shift nahi, aur Friday rule waise bhi
  trade rokta hai — **Monday ke liye watch: 0.86012 ke upar
  hold + shift ho to S43 long hai**; NZDUSD 0.53825 flat;
  EURGBP 0.83428 dead flat; gold $3,697.70 — $3,740.18 ke
  upar close nahi hua, watch trigger nahi hua. Gold skip
  nahi hai — bas is scan par koi setup nahi tha.
- Week total FINAL (New York check se tabdeel nahi hua):
  **33 band, 11 jeet, 22 haar, net −€9.54**; 0 khuli.
  Balance €1,157.91 → **€1,148.37** (−0.82%). Backtest:
  hafte mein **152 pair-scans, 33 setups liye**.

## Shaam ki report — Juma 11 Dec 2026, 9:52 PM PKT (live verify kiya)

- Session active, login 5944336, demo. Balance **€1,148.37**,
  equity €1,148.37, free margin €1,148.37. Koi khuli position
  nahi. Account weekend ke liye flat hai.
- Aaj ke deals cTrader se verify kiye (2026-12-10 19:00 UTC se
  2026-12-11 17:00 UTC): **35 deals — 17 open + 18 close,
  commission −€1.57.** Har close scan sections se bilkul
  match karta hai.

### Aaj ki trades — final (18 band, 9 jeet / 9 haar, net +€1.71)

| # | Trade | Strategy | Entry | SL | TP | Exit | Result |
|---|-------|----------|-------|----|----|------|--------|
| 8* | AUDUSD SELL | S10/S18 TEST | 0.65331 | 0.65431 | 0.65131 | 0.65131 (TP, raat mein) | net **+€1.79 — jeet** |
| 1 | USDJPY BUY | S18/S127 TEST | 161.695 | 161.595 | 161.895 | 161.593 (SL) | net **−€0.67 — haar** |
| 2 | EURUSD BUY | S03/S18/S20 TEST | 1.08244 | 1.08144 | 1.08444 | 1.08446 (TP) | net **+€1.76 — jeet** |
| 3 | GBPUSD BUY | S03/S18/S20 TEST | 1.29560 | 1.29460 | 1.29760 | 1.29506 (close-out) | net **−€0.60 — haar** |
| 4 | USDJPY SELL | S03/S18/S10 TEST | 161.128 | 161.228 | 160.928 | 161.233 (SL) | net **−€0.68 — haar** |
| 5 | USDCAD SELL | S03/S18 TEST | 1.43547 | 1.43647 | 1.43347 | 1.43347 (TP) | net **+€1.21 — jeet** |
| 6 | USDCHF SELL | S03/S18/S10 TEST | 0.85750 | 0.85850 | 0.85550 | 0.85547 (TP) | net **+€2.11 — jeet** |
| 7 | NZDUSD BUY | S03/S18/S10 TEST | 0.53879 | 0.53779 | 0.54079 | 0.53902 (close-out) | net **+€0.17 — jeet** |
| 8 | EURJPY BUY | S03/S18 TEST | 174.429 | 174.329 | 174.629 | 174.629 (TP) | net **+€1.05 — jeet** |
| 9 | GBPJPY BUY | S03/S18 TEST | 208.785 | 208.685 | 208.985 | 208.685 (SL) | net **−€0.67 — haar** |
| 10 | XAUUSD BUY | S03/S18 TEST | 3713.07 | 3711.07 | 3717.07 | 3710.91 (SL) | net **−€2.17 — haar** |
| 11 | AUDUSD BUY | S03/S18 TEST | 0.65339 | 0.65239 | 0.65539 | 0.65313 (close-out) | net **−€0.30 — haar** |
| 12 | USDJPY BUY | S04 TEST | 161.205 | 161.105 | 161.405 | 161.25 (close-out) | net **+€0.18 — jeet** |
| 13 | EURUSD SELL | S54 TEST | 1.08234 | 1.08334 | 1.08034 | 1.08147 (close-out) | net **+€0.70 — jeet** |
| 14 | USDCAD BUY | S54 TEST | 1.43543 | 1.43443 | 1.43743 | 1.43443 (SL) | net **−€0.72 — haar** |
| 15 | EURJPY SELL | S54 TEST | 174.470 | 174.570 | 174.270 | 174.57 (SL) | net **−€0.67 — haar** |
| 16 | USDCHF BUY | S54 TEST | 0.85900 | 0.85800 | 0.86100 | 0.85800 (SL) | net **−€1.16 — haar** |
| 17 | EURGBP SELL | S54 TEST | 0.83542 | 0.83642 | 0.83342 | 0.83502 (close-out) | net **+€0.38 — jeet** |

- \*Trade 8 Jumerat ki trade thi, raat mein TP par band hui —
  aaj ki band list aur hafte ke total mein gini jati hai, lekin
  subah ke balance (€1,148.45) se aaj ka move sirf −€0.08 hai.
- **Jeet kyun mili:** London ke 4 TP (EURUSD +€1.76, USDCAD
  +€1.21, USDCHF +€2.11, EURJPY +€1.05) — dollar pullback seedha
  TP tak gaya, pullback aane se pehle hi; AUDUSD raat wali
  +€1.79 sab se neeche gayi aur pullback SL tak nahi pahuncha;
  NZDUSD +€0.17, USDJPY +€0.18, EURUSD S54 +€0.70, EURGBP
  +€0.38 — ye chaaro Friday close-out ki wajah se bache, TP
  nahi — close-out ke baghair shayad haar jati.
- **Haar kyun hui:** USDJPY subah −€0.67 — 0.3-pip ka halka
  break fail hua, price 161.701 retest karke SL tak gir gaya;
  USDJPY short −€0.68, GBPJPY −€0.67, gold −€2.17 — teeno ka
  SL level ki ghalat taraf tha aur retest ne le liya; GBPUSD
  −€0.60 aur AUDUSD −€0.30 — close-out haar, dono London move
  ki taraf thi lekin close ke waqt entry se neeche thi; S54
  teeno −€0.72 / −€0.67 / −€1.16 — M5 EMA cross pullback fade
  par, teeno ~1.5 ghante mein SL kha gayi, 10-pip SL M5 noise
  ke andar hai.

### Aaj ka sabak

- **Hafte ka behtareen din jeet ki ginti mein (9 jeet) aur waahid
  din jiska band net positive raha (+€1.71) — lekin jeet do
  alag shapes se aayi, aur sirf ek asli hai.** London break
  entries jo level se 5–16 pips door li gayi, wo 4 TP / 3 SL
  gayi. Dopahar ki S54 pullback-fade trades 0 TP / 3 SL gayi,
  aur unki 2 "jeet" sirf close-out ki meherbani thi. Ek hi
  din, ek hi account, ulta natija — entry ki doori aur signal
  ki quality faisla karti hai, kismat nahi.
- **SL placement wali baat ko sudhaarna hai, dohrana nahi.**
  Poora hafta journal kehta raha "SL sahi taraf ho to trade
  bach jati hai". Aaj ye do jagah sahi rahi (London ke bache
  hue GBPUSD, NZDUSD) — lekin GBPJPY ka SL sahi taraf tha
  (level 208.746 ke neeche) phir bhi haari, aur Jumerat dopahar
  USDJPY ka SL bhi sahi taraf tha phir bhi CPI par haari. Aur
  chaar London trades jinka SL GHALAT taraf tha, phir bhi jeet
  gayi (EURUSD, USDCAD, USDCHF, EURJPY), kyunki move seedha
  TP tak gaya, pullback aaya hi nahi. Saaf baat ye hai:
  **SL placement dheele, choppy dinon par sab se zyada kaam
  aata hai, taqatwar trend dinon par kam; level se doori
  placement jitni hi ahem hai.** Jumerat shaam entries level
  se 40–95 pips door thi, minute mein mar gayi; Juma London
  entries 5–16 pips door thi, zyada tar bach gayi. Yehi finding
  Friday review mein rule ban gayi (neeche dekho).
- **Gold: $2 SL ab hafte ka sab se bara nuksan hai.** Teen gold
  trades, teen haar: Budh −€2.06, Jumerat −€2.22 (7 second
  mein), Juma −€2.17 — kul **−€6.45**, hafte ke poore −€9.54
  ka do-tihai. Jo stop normal noise par mar jaye, wo risk
  control nahi hai, wo pakki chhoti haar hai. Friday review ne
  isko retire kar diya (neeche dekho).
- **Aaj koi nayi ghalti nahi hui jo hafte mein pehle log na hui
  ho** — break entry baghair retest ke, SL wahan jahan pullback
  jata hai, M5 noise mein 10-pip stop. Nayi cheez sirf doori
  wali finding hai (5–16 pips bachi, 40–95 pips mari) aur ye
  saboot ke taqatwar London move ghalat-side SL ko bhi TP tak
  le ja sakta hai. Dono rules mein daal diye gaye hain.

### Kal (Monday 14 Dec) ke liye tabdeeli

- **Gold SL $4 / TP $8 Monday se** (volume 100, 1 oz, risk
  lagbhag $4 per trade). $2 SL retire — Friday review dekho.
- **S54 standalone entry se hata diya gaya** — M5 EMA 9/21
  cross sirf confirmation hai jab H1 raazi ho aur entry kisi
  level par ho.
- **S10/S18 break entries sirf level se 20 pips ke andar** —
  is se zyada door ho to retest ka intezar karo ya setup
  chhor do.
- Monday watch: USDCHF 0.86012 reclaim (S43 shape — upar hold
  + shift ho to S43 long); USDJPY 161.701 ke upar body close
  (S18/S127 long); gold $3,740 round level (upar close ho to
  S143/S18 long).

## FRIDAY WEEKLY REVIEW — hafta Mon 7 Dec se Fri 11 Dec 2026

### Hafte ka FINAL

- Strategy trades 5944336 par: **33 band, 11 jeet, 22 haar,
  net −€9.54**; 0 khuli. Balance €1,157.91 →
  **€1,148.37** (−€9.54, −0.82%).
  - Mon: 1 band, 0-1, −€1.28. Tue: koi trade nahi, €0.
  - Wed: 5 band, 1-4, −€3.38. Thu: 9 band, 1-8, −€6.59.
  - Fri: 18 band, 9-9, +€1.71.
- Clean vs test: clean **0 jeet / 1 haar** (−€2.06, gold Budh);
  test **11 jeet / 21 haar** (−€7.48). Test win rate 33%.
  Poore hafte mein sirf 1 clean trade hui — clean-vs-test
  muqabla abhi khula hai, week 2 mein faisla hoga.
- Backtest: **152 pair-scans, 33 setups liye** (21.7% scans
  se trade bani), 119 skip kiye gaye wajah ke saath.

### Strategy ranking — S01-S150, net ke hisaab se (sirf band trades)

| Rank | Strategy | W-L | Net | Notes |
|------|----------|-----|-----|-------|
| 1 | S41/S18 | 1-0 | +€2.07 | USDCHF Jumerat TP — SL level ke neeche, CPI ke baad hold. Sirf 1 trade. |
| 2 | S03/S18/S10 | 2-1 | +€1.60 | USDCHF Juma TP +€2.11, NZDUSD close-out +€0.17, USDJPY SL −€0.68. |
| 3 | S03/S18/S20 | 1-1 | +€1.16 | EURUSD Juma TP +€1.76, GBPUSD close-out −€0.60. |
| 4 | S02 | 1-1 | +€0.40 | EURJPY Budh TP +€1.05 (breakeven ne bachaya), USDJPY Budh SL −€0.65. |
| 5 | S04 | 1-0 | +€0.18 | USDJPY Juma close-out jeet — sweep + wapas andar close. Sirf 1 trade. |
| 6 | S10/S18 | 1-2 | −€0.29 | AUDUSD Jumerat raat TP +€1.79; EURUSD/GBPUSD Jumerat shaam SL −€1.04 har ek. |
| 7 | S18/S127 | 0-1 | −€0.67 | USDJPY Juma subah — 0.3-pip ka halka break fail. |
| 8 | S02/S10 | 0-1 | −€0.70 | GBPJPY Budh SL. |
| 9 | S03/S18/S46 | 0-1 | −€0.73 | USDCAD Jumerat London SL. |
| 10 | S10/S18/S127 | 0-1 | −€0.73 | USDCAD Jumerat shaam SL ~2 min mein. |
| 11 | S18/S41 | 0-1 | −€1.16 | USDCHF Jumerat shaam SL ~18 min mein. |
| 12 | S16/S18 | 0-1 | −€1.28 | USDCAD Mon SL — hafte ki pehli trade, break entry, retest nahi. |
| 13 | S54 | 2-3 | −€1.47 | 5 mein 0 TP — dono jeet sirf Friday close-out ki wajah se. Neeche faisla dekho. |
| 14 | S03/S18 | 2-4 | −€1.60 | USDCAD/EURJPY Juma TP +€1.21/+€1.05; USDJPY Jumerat −€0.72, GBPJPY Juma −€0.67, gold Juma −€2.17, AUDUSD Juma close-out −€0.30. |
| 15 | S01/S18 | 0-2 | −€2.04 | GBPUSD Budh −€1.02, EURUSD Budh −€1.02 — dono break entry, SL ke baad retest aaya. |
| 16 | S18 (gold) | 0-1 | −€2.06 | Gold Budh clean trade, $2 SL bahut tight. |
| 17 | S144/S10 | 0-1 | −€2.22 | Gold Jumerat, 7 second mein SL. |

- **Top 10 / top 5: abhi faisla nahi ho sakta.** Aage wale
  (S41/S18, S03/S18/S10, S03/S18/S20) ke paas 1–3 trades
  hain — ek trade saboot nahi hoti, aur ye ranking abhi
  sirf watchlist hai. 500-setup pool se asli top 10 ke liye
  aur hafte chahiye. Is hafte kisi ko taaj nahi pehnaya ja
  raha.
- **Kitni strategies chali: 150 mein se 13.** Hafte ki 33 trades
  mein ye strategy numbers aaye: S01, S02, S03, S04, S10,
  S16, S18, S20, S41, S46, S54, S127, S144. **150 mein se 137
  ne poore hafte mein ek bhi setup nahi banaya.** Unko zero
  data par drop nahi kiya ja raha — week 2 ke liye flagged
  rehne do, aur sirf tab drop karo jab do poore hafte ke baad
  bhi khamosh rahein. 137 ek saath drop karne se sirf 13
  strategies bachti — ye maximum-data maqsad ke khilaaf hai.
  Library ek hafte mein test karne ke liye bahut bari hai:
  S51-S150 mein se zyada tar sirf khaas halat mein banti hain,
  aur is hafte M5 family mein se sirf S54 hi chali.

### Flagged strategies — 2 trading din mein koi setup nahi

- Upar wali 137 strategies (S05-S09, S11-S15, S17, S19,
  S21-S40, S42-S45, S47-S53, S55-S126, S128-S143, S145-S150)
  ne poore hafte mein koi setup nahi banaya. Flagged hain,
  dropped nahi — wajah upar likhi hai. Week 2 mein jin par
  nazar rakhni hai, wo near-miss hain jo scan notes mein
  baar-baar aaye baghair chale: S05/S06 (pichle din ka sweep),
  S43 (S/R flip — USDCHF 0.86012 reclaim Monday ke liye live
  hai), S143 (gold $10 level), S127 (ek baar chal chuki),
  S59 (M5 momentum, teen 50%+ bodies).
- S54 hi waahid strategy hai jo is hafte drop hui, aur wo
  data par drop hui hai (5 trades, 0 TP), khamoshi par nahi.

### Week 2 ke faisle (Monday 14 Dec se)

1. **Gold $2 SL retire. Gold SL $4 / TP $8 Monday se**
   (volume 100, 1 oz, risk lagbhag $4 per trade). Saboot:
   0 jeet / 3 haar, −€6.45, jin mein 7-second stop-out bhi
   hai aur ek fill jo order lagte-lagte $5.60 hil gaya. M5
   gold range $6+ hai; $2 stop normal noise mein nahi bach
   sakta. Gold pair ke tor par skip nahi hai — trade hoti
   rahegi, aise stop ke saath jiske bachne ka chance ho. Agar
   $4 bhi teen baar lagatar fail hua, to agli review gold
   momentum trades band karke sirf retest entries legi.
2. **S54 standalone entry se hata diya gaya.** Saboot: 5 trades,
   0 TP, 3 SL haar ~1.5 ghante mein, 2 jeet sirf Friday
   close-out ki wajah se. 10-pip SL pullback fade par M5 noise
   ke andar hai. Monday se M5 EMA 9/21 cross sirf tab
   confirmation hai jab H1 raazi ho aur entry kisi level par
   ho — khud se trade nahi kholega. S51-S53, S55-S60 (baaki
   M5 signals) test mein rehte hain: is hafte M5 family mein
   se sirf S54 ke paas data tha.
3. **Break entries sirf level se 20 pips ke andar.** Saboot:
   Jumerat shaam entries level se 40–95 pips door thi, 2–18
   minute mein mar gayi (5 mein se 4 forex trades); Juma
   London entries 5–16 pips door thi, 4 TP / 3 SL gayi.
   Monday se S10/S18 break entry jo level se 20 pips se zyada
   door ho, skip hogi — retest ka intezar karo ya setup chhor
   do. Ye rule S03/S18/S10/S20/S127 break entries par bhi
   lagta hai.
4. **Correlation: lete raho, likhte raho.** "Ek move, kai pairs"
   dono taraf gaya is hafte: Juma London ka 9-trade cluster ek
   dollar pullback par +€2.61 band hua (7 trades), Jumerat
   shaam ka 6-trade cluster ek dollar move par 6 mein se 5
   haara. Data mila-jula hai, faisla nahi. v6 ke hisaab se
   filter band hi rehta hai — har pair apne setup par judge
   hoga, aur har cluster journal mein ek bet ke tor par likha
   jayega. Koi tabdeeli nahi.
5. **Breakeven rule rehta hai — ye hafte ka sab se zyada
   sabit-shuda rule hai.** Juma se pehle ki dono TEST jeet
   (EURJPY Budh, USDCHF Jumerat) ka SL level ki sahi taraf
   tha; EURJPY ki jeet +10 pips par breakeven move ki wajah
   se mili. Jo trade +10 pips par pahunche, uska SL agle scan
   par breakeven par le jao, intezar mat karo.
6. **Clean vs test khula rehta hai.** Poore hafte mein sirf 1
   clean trade hui (gold, $2 SL par haari) vs 32 test trades.
   Week 2 mein clean trades bhi chahiye — retest entry jo
   hold kare, wo ab bhi pasandeeda entry hai, aur muqable ke
   liye dono taraf data chahiye.

### Hafte ka FINAL total

- Strategy trades 5944336 par: **33 band, 11 jeet, 22 haar,
  net −€9.54**; 0 khuli.
- Balance €1,157.91 → **€1,148.37** (−€9.54, −0.82%).
- Clean vs test: clean 0 jeet / 1 haar; test **11 jeet /
  21 haar** band, 0 khuli. (Test total 11-21 hai, 11-22 nahi:
  22nd haar clean gold trade hai.)
- Backtest: **152 pair-scans, 33 setups liye**.
- Friday review ke faisle DAILY-SYSTEM.md (gold SL $4/$8, S54
  sirf confirmation, 20-pip break-entry limit) aur
  STRATEGIES.md (S54 note) mein likh diye gaye, taake Monday
  ke scans un par chalein.

## Update — Sat 12 Dec 2026, raat 1 AM PKT — dono extra rules lag gaye

Muhammad ne luck-vs-strategy analysis ke baad dono extra rules
lagane ko kaha, aur wo lag gaye hain — Monday 14 Dec se scans
in par chalenge:

1. **Marginal break rule:** break level se 1 pip se kam ho to
   trade mat lo, skip karo. (Fri 11 Dec subah USDJPY ne 161.701
   ko sirf 0.3 pips se toda aur haara −€0.67.)
2. **Wrong-side SL rule:** agar 10-pip SL toote hue level ki
   ghalat side par ho — matlab level ka normal retest SL ko
   maar de — to break entry mat lo, skip karo ya retest ka
   wait karo aur clean entry lo. (Is hafte ki zyada tar TEST
   haar isi shape se hui thin.)

Ye rules DAILY-SYSTEM.md, RULEBOOK.md, STRATEGIES.md (S18 note)
aur paanchon trading crons (morning, London, afternoon, New
York, evening) mein likh diye gaye hain, aur grep se verify kiye
gaye hain.

**Ek aur cheez jo is kaam mein pakdi gayi:** paanchon trading
crons mein Friday review ke faisle abhi tak likhe hi nahi gaye
the — gold abhi bhi $2/$4 par tha, S54 aur 20-pip limit ka zikr
hi nahi tha. Is liye Monday ke scans ghalat rules par chalte.
Ab crons mein bhi gold SL $4 / TP $8, S54 confirmation-only,
20-pip limit aur dono naye rules likh diye gaye hain. Report
cron mein koi change nahi — wo trade nahi karta.

## Mon 14 Dec 2026 — Morning scan BLOCKED (cTrader 401), koi trade nahi

- Scheduled 09:34 PKT, run 12:09 PKT. Week 2 ke rules ready the:
  gold SL $4 / TP $8, S54 sirf confirmation, break entry 20 pips
  ke andar, 1 pip se kam break skip, wrong-side SL skip.
- `get_session_status`, `get_balance`, `get_positions` teeno par
  HTTP 401 aaya, retry par bhi 401 — cTrader session expire,
  reconnect chahiye. Account 5944336, balance aur positions
  verify nahi ho sakin, 11 pairs ka scan nahi ho saka, is liye
  **koi trade nahi lagayi gayi**.
- Aakhri maloom halat Fri 11 Dec: balance €1,148.37, 0 khuli
  trades (sirf reference, aaj ki halat nahi).
- Muhammad ko cTrader reconnect karna hai, authorisation mein
  Spotware demo 5944336 select karke. Uske baad London scan
  13:27 PKT normal chalega.

## Mon 14 Dec 2026 — London scan bhi BLOCKED (cTrader disconnected), koi trade nahi

- Scheduled 13:27 PKT. `get_session_status`, `get_balance`,
  `get_positions` teeno fail:
  `missing access_token surrogate for credential custom.ctrader`.
  Subah wala session expiry abhi tak theek nahi hua.
- Login 5944336, balance aur positions verify nahi ho sakin,
  11 pairs ka scan nahi ho saka, is liye **koi trade nahi
  lagayi gayi**. Ye setup na milna nahi, connection blocked hai.
- Week 2 rules ready hain aur confirm kiye: gold SL $4 / TP $8,
  S54 sirf confirmation, break entry 20 pips ke andar, 1 pip se
  kam break skip, wrong-side SL skip. Cron body mein gold ka
  purana $2/$4 text mila — DAILY-SYSTEM ka naya rule hi chalega.
- Aakhri maloom halat Fri 11 Dec: balance €1,148.37, 0 khuli
  (sirf reference). Muhammad ko cTrader reconnect karna hai,
  Spotware demo 5944336 select karke; uske baad afternoon scan
  ~16:58 PKT normal chalega.

## Mon 14 Dec 2026 — Afternoon scan bhi BLOCKED (cTrader disconnected), koi trade nahi

- Scheduled 16:58 PKT, aaj ka teesra blocked scan.
  `get_session_status`, `get_balance`, `get_positions` teeno fail:
  `missing access_token surrogate for credential custom.ctrader`.
- Login 5944336, balance aur positions verify nahi ho sakin,
  11 pairs ka scan nahi ho saka, is liye **koi trade nahi
  lagayi gayi**. Ye setup na milna nahi, connection blocked hai.
- Week 2 rules ready hain: gold SL $4 / TP $8, S54 sirf
  confirmation, break entry 20 pips ke andar, 1 pip se kam
  break skip, wrong-side SL skip. Cron body mein gold ka purana
  $2/$4 text abhi bhi hai — DAILY-SYSTEM ka naya rule hi chalega.
- Aakhri maloom halat Fri 11 Dec: balance €1,148.37, 0 khuli
  (sirf reference). Muhammad ko cTrader reconnect karna hai,
  Spotware demo 5944336 select karke; uske baad New York scan
  ~18:23 PKT normal chalega.

## Mon 14 Dec 2026 — New York scan bhi BLOCKED (cTrader disconnected), koi trade nahi

- Scheduled 18:23 PKT, aaj ka chautha blocked scan.
  `get_session_status`, `get_balance`, `get_positions` teeno fail:
  `missing access_token surrogate for credential custom.ctrader`.
- Login 5944336, balance aur positions verify nahi ho sakin,
  11 pairs ka scan nahi ho saka, is liye **koi trade nahi
  lagayi gayi**. Ye setup na milna nahi, connection blocked hai.
- Week 2 rules ready hain: gold SL $4 / TP $8, S54 sirf
  confirmation, break entry 20 pips ke andar, 1 pip se kam
  break skip, wrong-side SL skip. Cron body mein gold ka purana
  $2/$4 text abhi bhi hai — DAILY-SYSTEM ka naya rule hi chalega.
- Aakhri maloom halat Fri 11 Dec: balance €1,148.37, 0 khuli
  (sirf reference). Muhammad ko cTrader reconnect karna hai,
  Spotware demo 5944336 select karke; uske baad evening scan
  ~20:56 PKT normal chalega.

## Update — Mon 14 Dec 2026, ad-hoc evening scan (~18:46 PKT)

Aaj ke 4 scheduled scans (morning, London, afternoon, New York)
cTrader session expire hone ki wajah se blocked rahe. 18:45 PKT
par reconnect ho gaya — login 5944336, balance €1,148.37, flat
verify kiya — aur Muhammad ke kehne par foran scan chalaya.

**4 trades li gayin, sab TEST:**
- EURUSD SELL S18, entry 1.07573, SL 1.07673, TP 1.07373 —
  Asia low break, retest level ke neeche hold, SL sahi side.
- EURJPY BUY S08/S52, entry 174.126, SL 174.026, TP 174.326 —
  low ke paas M15/M5 engulfing.
- GBPJPY BUY S08/S52, entry 208.491, SL 208.391, TP 208.691 —
  low ke paas engulfing; EURJPY ke saath JPY correlation log ki.
- Gold BUY S141, entry 3705.17, SL 3701.17 ($4), TP 3713.17 ($8) —
  Asia low sweep, wapas andar close. Naya $4 SL pehli baar use hua.

Skip: GBPUSD/AUDUSD/USDJPY wrong-side SL rule par, USDCAD 20-pip
limit + Canada CPI whipsaw par, USDCHF S43 shift nahi bana,
NZDUSD whipsaw, EURGBP dead range. Balance €1,148.37,
equity €1,147.84, 4 positions khuli. Evening scan 20:56 PKT
par manage karega.

## Update — Mon 14 Dec 2026, live watcher wake (18:55 PKT)

Live watcher ne 5 asia_break triggers bheje (EURUSD/GBPUSD/AUDUSD
SELL, USDJPY/USDCAD BUY). cTrader par verify kiya — login 5944336,
balance €1,148.37.

- **Gold breakeven:** gold BUY 3705.17 se 3710.60 gaya (+$5.43,
  1R se zyada), SL entry 3705.17 par le aaye, TP 3713.17.
  Ab ye trade lose nahi kar sakti.
- **GBPUSD SELL S18 TEST li gayi:** entry 1.28837, SL 1.28937,
  TP 1.28637. Ad-hoc scan mein wrong-side SL par skip hui thi;
  price retest ki taraf wapas aaya (M5 high 1.28865 stall),
  blocker clear ho gaya, is liye li. EURUSD SELL ke saath
  dollar-long correlation log ki. Ek ghalti hui: pehli order
  mein relative SL/TP 1000/2000 (100/200 pips) chala gaya,
  fill ke foran baad amend karke 10/20 pips kar diya.
- Baaki triggers skip: EURUSD pehle se open, USDJPY/AUDUSD/USDCAD
  wrong-side SL rule par (USDCAD par CPI whipsaw bhi).
- Halat: 5 positions khuli, balance €1,148.37, equity €1,152.20.

## Update — Mon 14 Dec 2026, live watcher wake (19:00 PKT)

Triggers: USDCHF SELL sweep aur NZDUSD SELL asia_break.
cTrader verify: login 5944336, balance €1,148.37, 5 positions
khuli, koi trade +10 pips par nahi thi.

- **Gold breakeven par band:** BUY 3705.17, price +$5.43 tak
  gaya, phir wapas breakeven SL 3705.17 par band hua
  (fill 3705.12), net **-€0.23**. Breakeven rule ne $4 loss
  se bachaya — ye jeet nahi, bachaav hai.
- **USDCHF SELL S04/S01 TEST li gayi:** entry 0.86435,
  SL 0.86535, TP 0.86235. Asia high 0.86475 sweep hokar
  0.86598 gaya, phir H1 wapas level ke neeche close hua aur
  M15 shift down confirm hua. Ad-hoc scan ka S43 long watch
  ab dead hai — material change par direction ulta liya.
  TEST is liye ke din ka H4/H1 trend up hai (counter-trend).
- **NZDUSD SELL S18/S06 CLEAN li gayi:** entry 0.53662,
  SL 0.53762, TP 0.53462. Asia low 0.53709 ke retest par
  M5 high bilkul 0.53708 bana aur reject ho gaya — whipsaw
  wala skip ab clean retest mein badal gaya. H4/H1 down.
- Baaki pairs: USDJPY/AUDUSD wrong-side SL par skip, USDCAD
  20-pip limit se bahar, EURGBP dead range, gold par fresh
  setup nahi, baaki 4 pehle se open. Correlation: EURUSD/
  GBPUSD/NZDUSD dollar-long, USDCHF dollar-short — log ki.
- Halat: 6 positions khuli, sab SL/TP 10/20 pips sahi,
  balance **€1,148.14**, equity €1,147.49.

## 14 Dec 2026 — live watcher wake 19:18 PKT, 20 triggers, 1 trade

20 triggers aaye (RSI-50 cross, divergence, FVG return, BB
mean reversion, pin bar, swing break, EMA cross, gold round
number). cTrader par 11 pairs M15/H1 verify kiye: session
login 5944336, balance €1,148.14, 6 positions khuli, koi
trade +10 pips par nahi thi, breakeven move nahi hua.

- **USDCAD SELL S70/S55/S31 TEST li gayi:** entry 1.44180,
  SL 1.44280, TP 1.43980 (order 334895794, position
  310912229). Canada CPI spike 1.44373 reject hua, H1 RSI
  ~74.7 overbought, M15 lower highs, BB upper band se
  wapas — overbought fade. TEST is liye ke H1 trend up hai
  aur SL spike high se neeche hai. USDCAD BUY pin trigger
  isi candle ki wick thi — dono direction nahi li, fade
  chuna.
- Baaki 19 triggers skip, wajah ke saath: EURUSD/GBPUSD/
  USDJPY RSI-50 cross H1 trend ke khilaf the (S69 ki
  definition fail); GBPJPY neckline break sirf 0.8 pip
  past tha (marginal break rule); EURJPY EMA/RSI cross aur
  GBPJPY RSI cross cTrader par hue hi nahi; AUDUSD dono
  triggers adhoore aur ek dusre ke khilaf; USDCHF/NZDUSD
  pehle se open trades ke duplicate/khilaf; EURGBP RSI
  neeche aa raha tha, cross up nahi hua.
- **Gold feed ghalat tha:** public trigger price 3726.3,
  cTrader asal ~3700.1 — 26 dollar ka farq. Gold ke teeno
  triggers ghalat price par bane the; cTrader par gold
  Asia low 3699.23 ke paas tha, shift up confirm nahi —
  valid setup nahi tha, gold force nahi kiya.
- Halat: 7 positions khuli, sab SL/TP sahi, balance
  **€1,148.14**, equity €1,145.94. Lesson: watcher sirf
  detector hai, cTrader verification hi asal decision hai.

## 14 Dec 2026 — live watcher wake 19:33 PKT, 16 triggers, 3 trades

16 triggers aaye (RSI50 cross, equal-highs sweep, engulfing,
pin bar, EMA cross, FVG return, round-number rejection).
cTrader par 11 pairs M15/H1 verify kiye: session login
5944336, balance €1,147.45, 6 positions khuli, koi trade
+10 pips par nahi thi, breakeven move nahi hua. GBPJPY BUY
(trade 3) SL par band hui, net **-€0.69**.

- **USDJPY BUY S23 TEST li gayi:** entry 161.818, SL 161.718,
  TP 162.018 (order 334901001, position 310914844). M15 pin
  bar 161.758 low se reject, H1 trend up. TEST is liye ke
  Asia high retest nahi hua aur SL Asia high se upar hai.
- **GBPJPY SELL S08 TEST li gayi:** entry 208.370, SL 208.470,
  TP 208.170 (order 334901056, position 310914864). M15
  bearish engulfing ne 208.51 level tora, H1 down. RSI50
  trigger confirm nahi hua, engulfing asal tha. TEST is liye
  ke retest nahi hua, SL level se neeche hai.
- **EURGBP BUY S35 TEST li gayi:** entry 0.83545, SL 0.83445,
  TP 0.83745 (order 334901071, position 310914873). Round
  number 0.8350 baar baar reject, shift up, H1 RSI ~58.
  SELL sweep confirm nahi hua, dono direction nahi li.
- Baaki triggers skip: EURUSD/GBPUSD/NZDUSD pehle se open
  SELL ke duplicate aur RSI cross cTrader par hue hi nahi;
  AUDUSD din ke low par chase + wrong-side SL; USDCAD/EURJPY
  open trades ke khilaf hedge aur EMA/RSI cross confirm nahi;
  gold public price 3721.9 vs cTrader ~3691.3, RSI cross nahi
  hua aur entry Asia low se 7 dollar neeche chase hoti —
  valid gold setup nahi tha.
- Halat: 9 positions khuli, sab SL/TP 10/20 pips sahi,
  balance **€1,147.45**, equity €1,146.20. Lesson: is wake
  ke 6 RSI50 triggers mein se ek bhi cTrader par asal cross
  nahi tha; candle/structure triggers zyada reliable nikle.

## 14 Dec 2026 — live watcher wake 19:37 PKT, 2 triggers, 1 trade, 2 breakeven

Triggers: EURGBP BUY asia_break (level 0.83540) aur XAUUSD
SELL asia_break (level 3720.70). cTrader verify: session
login 5944336, balance €1,146.78, 8 positions khuli.
EURJPY BUY (trade 2) SL 174.026 par band hui, net
**-€0.67** — JPY cross par low engulfing dusri baar fail.

- **GBPUSD breakeven:** SELL 1.28837, +11.3 pips par SL
  entry par le aaya, TP 1.28637 resend. **GBPJPY
  breakeven:** SELL 208.370, +12.2 pips par SL entry par,
  TP 208.170 resend. Dono ab lose nahi kar sakti.
- **EURJPY SELL S08 TEST li gayi:** entry 173.979,
  SL 174.079, TP 173.779 (order 334903705, position
  310915894). M15 bearish engulfing 174.17 se, swing low
  174.052 toota. Pichli wake mein ye open BUY ke khilaf
  hedge par skip tha; BUY band hone ke baad material
  change par liya. TEST is liye ke retest nahi hua aur
  TP din ke low se neeche hai.
- **EURGBP trigger skip:** price 0.83554 level se sirf
  1.4 pips upar, lekin level aaj baar baar cross hua hai
  aur EURGBP BUY pehle se open hai isi price par —
  duplicate, fresh break nahi.
- **Gold trigger skip:** public level 3720.70, cTrader
  asal 3687.3 — feed ~31 dollar ghalat. Gold Asia low
  3699.23 se ~12 dollar neeche tha, SELL chase hoti aur
  $4 SL wrong-side parta. Valid gold setup nahi tha.
- AUDUSD din ke low par, Asia low se ~25 pips neeche —
  20-pip limit se bahar, chase nahi kiya.
- Halat: 9 positions khuli, sab SL/TP sahi, balance
  **€1,146.78**, equity €1,148.49. Lesson: gold feed
  lagataar 26-31 dollar upar hai; EURGBP Asia level
  range ke andar whipsaw deta hai.

### 14 Dec 19:41 PKT — live watcher wake, koi trade nahi

- Triggers: GBPJPY SELL asia_break S03/S18 (level
  208.218) aur USDCHF BUY asia_break S03/S18 (level
  0.86475). cTrader verify: login 5944336 demo, balance
  **€1,146.78**, equity €1,148.31, 9 positions khuli.
  Koi nayi breakeven move nahi (GBPUSD/GBPJPY pehle se
  breakeven, EURUSD +6.2 pips), koi close nahi.
- GBPJPY SELL skip: SELL pehle se open hai (entry
  208.370, breakeven, TP 208.170) — duplicate; price
  208.187 se wapas 208.216 aa gaya, break ~0.2 pip
  marginal reh gaya.
- USDCHF BUY skip: level din bhar cross hota raha
  (high 0.86598, closes dono taraf), fresh break nahi;
  10-pip SL level ke neeche parta (wrong-side), aur
  USDCHF SELL pehle se open hai SL intact ke saath.
- AUDUSD Asia low se ~29 pips neeche (20-pip limit se
  bahar) aur gold Asia low se ~$6 neeche wrong-side SL
  par — dono chase nahi kiye. Baaki pairs par trades
  open hain, naya setup nahi bana.

### 14 Dec 20:04 PKT — live watcher wake, 18 triggers, 1 trade

- cTrader verify: login 5944336 demo, balance
  **€1,147.71**, equity €1,148.55, 5 positions khuli.
  Koi trade +10 pips par nahi thi, breakeven move ya
  close nahi hua.
- **Trade 13 — USDCHF BUY S02/S35 TEST:** entry
  0.86608, SL 0.86508, TP 0.86808, order 334922012,
  position 310922639, clientOrderId
  MUSE-DAILY-20261214-13. Pichli wake mein BUY
  whipsaw level aur open SELL ki wajah se skip hua
  tha; ab SELL band hai, M15 swing level 0.8655 ke
  upar body close aur hold hai, M5 higher lows ban
  rahe hain, H1 trend up (RSI ~61.8). Entry level se
  ~5.8 pips upar, SL level ke neeche taake retest SL
  na le. TEST is liye ke saaf retest nahi hua aur TP
  din ke high se upar hai. EURUSD/NZDUSD SELL ke saath
  teesri dollar-long bet hai — log kar diya.
- Baaki 17 triggers skip: EURUSD BUY pin aur USDJPY
  SELL EMA/pin open trades ke khilaf hedge the (H1 bhi
  against); GBPUSD swing break hold nahi hua, price
  wapas level 1.28702 ke upar aa gaya; GBPJPY bounce
  mein tha, broken level 208.354 par retest rejection
  nahi bani; EURJPY/NZDUSD/EURGBP triggers open
  trades ke duplicate the aur MACD flips cTrader par
  fresh confirm nahi hue; gold public feed ~25 dollar
  ghalat tha, cTrader 3681.6 Asia low se ~18 dollar
  neeche — SELL chase hoti, $4 SL wrong-side parta.
  AUDUSD din ke low par chase nahi kiya, USDCAD par
  break nahi bana.
- Halat: 6 positions khuli, sab SL/TP sahi, balance
  **€1,147.71**, equity €1,148.44. Lesson: triggers
  ki tadaad setups ki tadaad nahi hoti — duplicate,
  hedge aur unconfirmed feed signals nikaal kar asal
  naya setup sirf USDCHF tha.

### 14 Dec 20:05 PKT — live watcher wake, USDJPY FVG, koi trade nahi

- Trigger: USDJPY SELL fvg_return S13/S57, level
  161.81. cTrader verify: login 5944336 demo, balance
  **€1,147.71**, equity €1,148.40, 6 positions khuli,
  koi pending order nahi. Koi trade +10 pips par nahi
  thi (NZDUSD +8.3 sab se aage), breakeven move ya
  close nahi hua.
- **USDJPY SELL skip:** cTrader price 161.790 level ke
  paas hai aur M15 bearish displacement asal hai,
  lekin FVG fill ke baad market shift confirm nahi
  hua, aur USDJPY BUY S23 TEST pehle se open hai
  entry 161.818 par (-2.8 pips, SL 161.718 intact,
  H1 structure up) — SELL hedge hota. 20:04 wali wake
  mein bhi USDJPY SELL isi wajah se skip hua tha,
  material change nahi aaya.
- Baaki pairs: GBPUSD 1.28703 swing level 1.28702 par
  marginal break hai, trade nahi. AUDUSD aur gold
  (3681.98, Asia low se ~$17 neeche) chase/wrong-side
  SL par nahi liye — gold skip nahi kiya, valid setup
  nahi tha. Baaki pairs par trades open hain ya naya
  setup nahi bana.
- Lesson: FVG return ke baad shift confirm hona
  zaroori hai, aur open trade ke khilaf hedge dono
  ideas ko kaat deta hai.

### 14 Dec 20:28 PKT — live watcher wake, 9 triggers, 2 trades, 2 breakeven

- Triggers: EURUSD SELL swing break/double top,
  GBPUSD SELL MACD + pin bar aur BUY Bollinger,
  USDJPY BUY RSI50, AUDUSD SELL pin bar, GBPJPY BUY
  Bollinger mean reversion, USDCHF BUY MACD. cTrader
  verify: login 5944336 demo, balance **€1,147.71**,
  equity €1,151.07, 6 positions khuli.
- **Breakeven (2):** EURUSD SELL +11.8 pips par SL
  entry 1.07573 par, NZDUSD SELL +13.9 pips par SL
  entry 0.53662 par — dono ab haar nahi sakteen.
- **Trade 14 — AUDUSD SELL S23 TEST:** entry 0.64642,
  SL 0.64742, TP 0.64442. M15 pin bar 0.64702 se
  reject, H1 down, SL pin high ke upar. TEST kyun ke
  din ke low ke paas entry aur RSI oversold hai.
- **Trade 15 — GBPJPY BUY S31 TEST:** entry 208.175,
  SL 208.075, TP 208.375. Lower Bollinger band tag
  208.105 ke baad M15 close band ke andar 208.201.
  TEST kyun ke counter-trend fade hai, H1 down hai.
- Skip: EURUSD/USDCHF/USDJPY triggers open trades ke
  duplicate the. GBPUSD SELL retest rejection asal thi
  lekin price level se 11 pips door tha, SL wrong-side
  parta. GBPUSD BUY Bollinger close band ke andar
  wapas nahi aaya. Gold 3674.79 Asia low se ~$24
  neeche, $4 SL wrong-side — valid setup nahi tha.
- Verify: 8 positions khuli, balance **€1,147.71**,
  equity €1,150.95. Lesson: retest entry ka window
  chhota hota hai — GBPUSD setup sahi tha lekin wake
  ke waqt price door ja chuka tha.

### 14 Dec 20:33 PKT — live watcher wake, 7 triggers, koi trade nahi

- Triggers: EURUSD SELL MACD flip S29/S71, USDJPY BUY
  EMA cross S66/S54, GBPJPY BUY pin bar S23, EURJPY
  BUY Bollinger + engulfing S31/S08, XAUUSD BUY
  Bollinger aur SELL pin bar. cTrader verify: login
  5944336 demo, balance **€1,147.71**, equity
  €1,149.65, 8 positions khuli, koi nayi breakeven
  nahi (EURUSD/NZDUSD pehle se breakeven par hain).
- Skip sab: EURUSD MACD flip asal tha lekin SELL
  pehle se open (breakeven) — duplicate. USDJPY EMA
  cross sirf 0.36 pip ka tha, S54 confirmation-only
  hai, BUY pehle se open — duplicate. GBPJPY pin bar
  asal tha lekin wahi bounce hai jis par 5 minute
  pehle S31 BUY li gayi thi — duplicate. EURJPY
  engulfing/Bollinger asal the lekin open SELL ke
  khilaf hedge hota, H1 down hai. Gold public feed
  3700.7 vs cTrader 3680.56 (~$20 farq) — BUY chase
  hoti, $4 SL wrong-side parta, SELL pin cTrader par
  hai hi nahi; gold skip nahi kiya, valid setup nahi
  tha. GBPUSD retest rejection abhi bani nahi,
  USDCAD break nahi bana.
- Lesson: watcher har candle par jagata hai, lekin
  material change ke baghair doosri entry data nahi,
  dohra risk hai. Gold ka faisla sirf cTrader price
  par hoga, public feed ~$20 ghalat hai.

### 14 Dec 20:45 PKT — live watcher wake, 6 triggers, koi nayi trade nahi, 1 breakeven

- Triggers: EURUSD SELL pin bar S23, AUDUSD BUY
  Bollinger S31/S56, GBPJPY BUY sweep S01/S04, NZDUSD
  BUY Bollinger + SELL pin bar, XAUUSD BUY engulfing
  S08/S15. cTrader verify: login 5944336 demo,
  balance **€1,147.71**, equity €1,151.62, 8
  positions khuli.
- **Breakeven:** USDCHF BUY entry 0.86608 price
  0.86739 par +13.1 pips thi — SL breakeven 0.86608,
  TP 0.86808 resend. EURUSD/NZDUSD pehle se breakeven
  par hain — ab 3 trades risk-free hain.
- Skip sab: EURUSD pin asal lekin SELL open
  (breakeven) — duplicate. AUDUSD BUY open SELL ke
  khilaf hedge hota, bullish shift bhi nahi. GBPJPY
  sweep wahi bounce hai jis par S31 BUY open hai
  (+7.9) — duplicate. NZDUSD SELL duplicate, BUY
  hedge. Gold public 3700.6 vs cTrader 3673.94
  (~$27 farq) — bullish engulfing cTrader par hai hi
  nahi, M15 bearish band hui, price Asia low se ~$25
  neeche; gold skip nahi kiya, valid setup nahi tha.
  GBPUSD retest rejection abhi nahi, USDCAD break
  nahi bana.
- Verify: 8 positions, USDCHF SL breakeven confirm,
  balance **€1,147.71**, equity €1,151.82. Lesson:
  8 positions khuli hon to watcher zyada tar wahi
  levels dobara dikhata hai — is wake ka asal kaam
  breakeven move tha.

### 14 Dec 20:56 PKT — evening scan, 3 trades, 1 breakeven

- Live watcher primary, ye scan management + backstop tha.
  cTrader verify: login 5944336 demo, balance **€1,147.71**,
  equity €1,152.68, 8 positions khuli. Aaj 15 trades pehle
  lag chuki theen, sequence -16 se aage badhaya.
- **Breakeven:** USDJPY BUY +10.3 pips par SL entry
  161.818 par move hua. EURUSD/NZDUSD/USDCHF pehle se
  breakeven par hain — ab 4 trades risk-free hain.
- **Trade 16 — USDCAD BUY S02/S126 TEST:** entry 1.44447,
  SL 1.44347, TP 1.44647. Swing high 1.44398 saaf toota
  (20:45 par break nahi bana tha — material change), H1
  up, SL level ke neeche. TEST kyun ke retest nahi hua
  aur RSI overbought hai.
- **Trade 17 — GBPUSD BUY S31/S56 TEST:** entry 1.28614,
  SL 1.28514, TP 1.28814. Din ka low 1.28537, lower
  Bollinger band tag ke baad M15 close band ke andar —
  20:28 par ye confirmation nahi thi. TEST kyun ke
  counter-trend fade hai, H1 down hai.
- **Trade 18 — Gold BUY S31/S56 TEST:** entry 3668.12,
  SL 3664.12 ($4), TP 3676.12 ($8), volume 100. Din ka
  low 3665.11, lower band tag, close band ke andar,
  RSI oversold. TEST kyun ke H1 trend sakht down hai.
  Gold skip nahi kiya.
- Baaki 8 pairs par trades open hain, koi nayi family
  setup material change ke saath nahi bana.
- Verify: 11 positions khuli, sab SL/TP sahi, balance
  **€1,147.71**, equity €1,154.11. Lesson: backstop
  scan tab kaam ka hai jab aakhri wake ke baad level
  asal mein toote ya confirmation aaye.

### 14 Dec 21:00 PKT — live watcher wake, 8 triggers, koi trade nahi

- cTrader verify: login 5944336 demo, balance
  **€1,147.71**, equity €1,154.79, 11 positions khuli.
  Chaar trades pehle se breakeven par hain (EURUSD,
  NZDUSD, USDJPY, USDCHF), gold BUY +$3.62 par hai
  (+$4 threshold se neeche) — nayi breakeven move
  nahi hui, koi close nahi ki.
- EURUSD SELL S35, USDCAD BUY S24/S02, USDCHF BUY
  S16: teeno open trades ke duplicate (USDCAD wali
  4 minute pehle li gayi thi; USDCHF par wrong-side
  SL rule bhi laga).
- USDJPY BUY S08/S02: engulfing + swing break asal
  the, lekin price retest par level 161.922 ke
  neeche gir gaya (161.910) — hold confirm nahi,
  open BUY breakeven par hai, doosri entry nahi li.
- EURGBP SELL S23 aur gold SELL S16: dono open BUY
  trades ke khilaf hedge hote; gold ka public level
  cTrader price se ~$25 door tha. Gold skip nahi
  kiya — valid setup nahi tha.
- Lesson: evening scan ke foran baad ki wake zyada
  tar unhi open trades ko dobara dikhati hai;
  material change ke baghair doosri entry sirf
  dohra risk hai.

### Live watcher wake 21:09 PKT (14 Dec) — gold TP jeet + nayi gold BUY

- Evening scan wali gold BUY S31/S56 (entry 3668.12)
  TP 3676.12 hit kar gayi: net **+€7.27**. Gold ke
  $4 SL / $8 TP ki pehli jeet — $2 SL retire karna
  sahi faisla nikla. Balance **€1,154.98**.
- Watcher trigger XAUUSD BUY pin bar S23 (public feed
  cTrader se ~$18 upar hai, level cTrader se dobara
  parha). M15 pin bar asal: din ka low 3665.11, wick
  body se 2x, agli candle bullish confirm. **Trade
  #19: XAUUSD BUY S23 TEST, entry 3674.33, SL 3670.33
  ($4), TP 3682.33 ($8)**, order 334942794, position
  310935341. TEST is liye ke H4/H1 trend down hai aur
  $4 SL pin ki wick ke andar hai, low ke neeche nahi.
- Baaki 10 pairs par trades open hain, koi nayi family
  setup nahi bana; koi nayi breakeven move nahi hui
  (GBPJPY +9.0 sab se qareeb). Kul 11 positions khuli,
  equity €1,156.44.

### 14 Dec 21:14 PKT live watcher — GBPUSD SELL FVG skip, GBPJPY breakeven

- Trigger GBPUSD SELL fvg_return S13/S57 level 1.28761
  tha, lekin cTrader par price 1.28711 level se ~5 pips
  neeche tha, aakhri M15 candle bullish band hui
  (close 1.28720) aur bearish shift bana hi nahi.
  GBPUSD BUY S31/S56 TEST entry 1.28614 par +9.7 pips
  profit mein open hai, is liye SELL hedge hota — skip.
- GBPJPY BUY entry 208.175 price 208.321 par +14.6 pips
  thi, SL breakeven 208.175 par move kar diya, TP
  208.375 resend, position 310927004 confirm. Ab 4
  trades risk-free hain: EURUSD SELL, NZDUSD SELL,
  USDJPY BUY, GBPJPY BUY.
- USDCHF BUY breakeven par band ho chuki hai, balance
  €1,154.90, equity €1,157.75, 10 positions khuli.
  Baaki pairs par koi naya valid setup nahi bana, gold
  BUY open hai is liye naya gold setup nahi liya.

## 14 Dec 2026 — live watcher wake 21:35 PKT, 2 trades, 1 breakeven

- 9 triggers aaye. EURJPY SELL +13.4 pips par thi, SL
  breakeven 173.979 par move kiya — ab EURUSD, NZDUSD
  aur EURJPY teenon risk-free hain. Gold BUY S23 ka
  $4 SL laga, USDJPY/GBPJPY BUY breakeven par band
  huin, balance €1,150.80.
- **USDJPY SELL S69 TEST** entry 161.818, SL 161.918,
  TP 161.618 — M15 RSI 50 ke neeche cross verify kiya
  (51.9 → 47.3), entry retest par mili. H1 RSI abhi
  up hai is liye TEST.
- **GBPJPY SELL S08/S15 TEST** entry 208.159, SL
  208.259, TP 207.959 — M15 bearish engulfing asal
  hai, entry bounce/retest par mili, din ke low par
  chase nahi kiya.
- Skip: AUDUSD/EURJPY/EURGBP duplicate open trades,
  EURJPY BUY hedge hota, USDCHF pin bar cTrader par
  confirm nahi hua, gold SELL level public feed ka
  ghalat tha aur price din ke low par thi.
- Verify: 9 positions khuli, balance €1,150.80,
  equity €1,152.65. Teen JPY SELL bets ek saath hain
  — correlation log hai, filter cancelled hai.

## 14 Dec 2026 — live watcher wake 21:40 PKT, GBPJPY retest skip

- Trigger GBPJPY SELL retest S06/S18, level 208.218
  tha. cTrader par session active, login 5944336,
  balance €1,150.08, equity €1,151.49, 8 positions
  khuli. USDCAD BUY band ho chuki hai.
- Skip ki wajah: GBPJPY SELL S08/S15 TEST 5 minute
  pehle hi li ja chuki hai (entry 208.159, SL 208.259,
  TP 207.959) — doosri SELL duplicate hoti. Retest
  hold bhi nahi kar raha tha: M5 low 208.092 se bounce
  karke price level 208.218 reclaim kar raha tha, saaf
  rejection nahi bani. Nayi entry ka SL recent swing
  highs 208.33-208.349 ke neeche parta.
- Koi breakeven move nahi (EURUSD, NZDUSD, EURJPY
  pehle se breakeven par), koi close nahi. Baaki pairs
  par ya trades open hain ya saaf naya setup nahi bana
  — USDCAD flip, USDCHF chase aur gold low par SELL
  teeno valid nahi the. Gold skip nahi kiya, setup
  nahi tha.
- Lesson: retest trigger sirf price ka level par aana
  hai; clean tab hai jab retest reject ho, aur open
  trade ke hote hue doosri entry duplicate risk hai.

## Mon 14 Dec 2026 — evening report, din ka FINAL

- Subah se New York scan tak cTrader session expired tha —
  4 scans blocked, koi trade nahi. Reconnect ke baad shaam ko
  live watcher + evening scan se **21 trades** (20 TEST,
  1 CLEAN), **13 band, 8 khuli**.
- Band net **+€1.71**, balance €1,148.37 → **€1,150.08**,
  equity €1,153.36 (8 khuli trades par floating +€3.28).
- 3 TP wins (+€10.11): GBPUSD SELL S18 +€1.76, GBPJPY SELL
  S08 +€1.08, aur gold BUY S31/S56 **+€7.27** — naya gold
  SL $4 / TP $8 pehli baar kaam kar gaya, $2 SL ye trade
  noise mein maar deta.
- 6 SL losses (−€11.02): EURJPY BUY −€0.67 aur GBPJPY BUY
  −€0.69 (ek hi JPY counter-trend signal do pairs par —
  repeat mistake, note kar liya), USDCHF SELL −€1.18 (sweep
  breakout nikla), USDCAD SELL −€0.73 (CPI spike fade),
  USDCAD BUY −€0.72 (break hold nahi hua, wahi pair flip),
  gold BUY S23 **−€3.93** (TP jeet ke foran baad chase
  re-entry — din ka sab se bara loss, wajah timing).
- 4 breakeven band (−€0.38 sirf commission): gold S141,
  USDCHF S02/S35, USDJPY S23, GBPJPY S31. Breakeven rule ne
  4 SL losses bachaye.
- Khuli 8: EURUSD SELL S18 (BE), NZDUSD SELL S18/S06 CLEAN
  (BE), EURGBP BUY S35, EURJPY SELL S08 (BE), AUDUSD SELL
  S23, GBPUSD BUY S31/S56, USDJPY SELL S69, GBPJPY SELL
  S08/S15. Teen JPY SELL ek saath — correlation log hai.
- **Kal ki tabdeeli: TP/SL band hone ke baad usi pair, usi
  direction ki re-entry sirf fresh level/zone par — jeet ke
  peeche chase nahi.** Correlated cluster journal mein alag
  ginna jayega.
- Week 2 din 1: +€1.71. Kul ab tak −€7.83 (shuru €1,157.91).
