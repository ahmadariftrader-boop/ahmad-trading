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

## 2026-12-14 Live watcher wake (21:52 PKT) — 5 triggers, 1 trade USDCAD SELL

- Triggers: GBPUSD BUY MACD flip S29/S71, USDCAD SELL
  RSI bounce S55/S70 + RSI divergence S28, EURJPY SELL
  M15 swing break S02/S16, NZDUSD BUY RSI bounce
  S55/S70. Session active, login 5944336 demo, balance
  **€1,150.08**, 8 positions khuli. EURUSD/NZDUSD/
  EURJPY SELL pehle se breakeven par (+10.7/+12.0/
  +13.8), GBPJPY SELL +8.7 threshold se neeche —
  breakeven move nahi hua, koi close nahi ki.
- **Trade 22 — USDCAD SELL S28/S70 TEST:** entry
  1.44314, SL 1.44414, TP 1.44114, order 334954638,
  position 310941399, clientOrderId
  MUSE-DAILY-20261214-22. cTrader RSI verify: M15 RSI
  high 1.44481 par 74.2, lower high 1.44441 par RSI
  66.9 (divergence), ab 58.7; H1 RSI 74.6 se 66.2.
  TEST is liye ke H1 trend sakht up hai, ye
  counter-trend fade hai aur SL din ke high ke neeche
  hai. 21:40 par yehi SELL bina signal ke skip hua
  tha — ab divergence + shift material change hai.
  Correlation dollar-short side par log kar di.
- Skip: GBPUSD BUY aur EURJPY SELL open trades ke
  duplicate; NZDUSD BUY open breakeven SELL ke khilaf
  hedge hota, M15 shift up bhi nahi bana. USDCHF
  SELL chase hota, gold low ke qareeb bina
  confirmation ke tha — gold skip nahi kiya, valid
  setup nahi tha.
- Verify: 9 positions khuli, USDCAD SL/TP sahi, koi
  pending order nahi. Balance **€1,150.08**, equity
  €1,153.40.
- Lesson: skip ka matlab hamesha ke liye mana nahi —
  21:40 par signal nahi tha, 21:52 par RSI divergence
  ne wahi direction asal setup bana di.

## 2026-12-14 22:00 PKT live watcher — GBPJPY breakeven, EURJPY TP, nayi trade nahi

7 triggers aaye (USDJPY BUY BB/pin, AUDUSD SELL swing
break, USDCAD BUY pin, GBPJPY SELL swing break, USDCHF
SELL FVG return, EURGBP BUY round number). cTrader par
verify kiya: 5 triggers open trades ke duplicate ya
hedge the, is liye skip. USDCHF FVG level 0.86678 tak
price gaya hi nahi tha (0.86649) aur rejection bhi nahi
bani thi — SL FVG ke andar parta, is liye skip. Gold
3665.41 din ke low ke qareeb, valid setup nahi tha.
Management: **GBPJPY SELL +16.7 pips par SL breakeven
208.159 kar diya** (TP 207.959), aur wake ke doran
**EURJPY SELL TP par band ho gayi, +€1.07**. Balance
**€1,151.15**, equity €1,154.78, 8 positions khuli.

## 2026-12-14 22:09 PKT live watcher — 3 triggers, dono duplicate, nayi trade nahi

Triggers: NZDUSD SELL M15 swing break S02/S16 (level
0.53533), EURGBP BUY MACD flip S29/S71 aur engulfing
S08/S15 (0.8357). cTrader par verify kiya: dono signals
asal hain, lekin NZDUSD SELL CLEAN (entry 0.53662,
breakeven, +15.6 pips) aur EURGBP BUY S35 (entry
0.83545) pehle se open hain — ye triggers unhi trades
ki confirmation hain, duplicate entry nahi li. AUDUSD
SELL +9.6 pips par thi, +10 se neeche is liye breakeven
move nahi hua. 22:00 ke baad EURUSD/GBPUSD/GBPJPY band
ho chuki hain, 5 positions reh gayin. Baaki pairs din
ke low par chase hote, gold 3663.96 low ke qareeb bina
confirmation ke — valid setup nahi tha. Balance
**€1,152.94**, equity €1,155.74.

## Live watcher wake (22:15 PKT) — 8 triggers, 2 trades, AUDUSD breakeven

- Triggers (public feed): EURUSD BUY pin bar S23 (1.0745),
  USDJPY SELL engulfing S08/S15 + pin bar S23 (161.774),
  USDCAD SELL MACD flip S29/S71 (1.4426), GBPJPY SELL
  round number rejection S35 (208.0, 207.901), EURJPY BUY
  pin bar S23 (173.776), EURGBP BUY M15 swing break
  S02/S16 + double bottom neckline S22 (0.8359).
- cTrader verify: session active, login 5944336 demo,
  balance **€1,152.94**, equity €1,156.06, 5 positions
  khuli. Manage: **AUDUSD SELL S23 +11.9 pips par thi
  (entry 0.64642, price 0.64523) — SL breakeven 0.64642
  par move kar diya, TP 0.64442 waisa hi** (amend order
  334930402). NZDUSD SELL pehle se breakeven par thi.
  Koi trade close nahi ki, kisi ka idea dead nahi tha.

### Trades li gayin — 2, dono TEST

| # | Strategy | Pair | Dir | Entry | SL | TP | Order / Position |
|---|----------|------|-----|-------|----|----|------------------|
| 23 | S23 TEST | EURUSD | BUY | 1.07423 | 1.07323 | 1.07623 | order 334965734, position 310944592, clientOrderId MUSE-DAILY-20261214-23 |
| 24 | S23 TEST | EURJPY | BUY | 173.775 | 173.675 | 173.975 | order 334965835, position 310944597, clientOrderId MUSE-DAILY-20261214-24 |

- **EURUSD BUY S23 TEST:** M15 pin asal hai — open
  1.07414, low 1.07369 (din ka low), close 1.07411,
  body sirf 0.3 pip, lower wick 4.2 pips. M5 closes
  1.07376, 1.07395, 1.07411 higher bounce dikha rahe
  hain. 20:04 par yehi pin is liye skip hua tha ke
  EURUSD SELL open thi (hedge hota) — ab SELL band hai
  aur pin naye din ke low par hai, material change hai.
  TEST is liye ke H1 trend sakht down hai (1.07569 se
  1.07414), ye counter-trend fade hai, clean retest
  nahi. SL pin low ke neeche hai, TP 1.07623 purani
  M15 range ke andar hai.
- **EURJPY BUY S23 TEST:** M15 pin asal hai — open
  173.790, low 173.740 (din ka low), close 173.776,
  body 1.4 pips, lower wick 3.6 pips (body se dugna
  se zyada). M5 closes 173.767, 173.776, 173.781.
  TEST is liye ke H1 sakht down hai (174.30 se
  173.78) aur aaj counter-trend JPY BUY do baar SL
  kha chuki hai — ye risk log hai, lekin pin din ke
  low par saaf hai aur maximum-data rule mein TEST
  lena hai. Correlation: EURUSD BUY ke saath ye doosri
  EUR-long / dollar-short bet hai, aur open USDJPY
  SELL ke saath JPY-short bhi double hai — log kar
  diya, filter cancelled hai.

### Baaki triggers skip — wajah ke saath

- **USDJPY SELL S08/S15 + S23:** USDJPY SELL S69
  pehle se open hai entry 161.818 par — same
  pair/direction duplicate, engulfing/pin usi trade
  ki confirmation hai.
- **USDCAD SELL S29/S71:** USDCAD SELL S28/S70
  pehle se open hai entry 1.44314 par, price 1.44263
  TP ki taraf hai — duplicate, MACD flip confirmation
  hai nayi entry nahi.
- **GBPJPY SELL S35:** 208.0 rejection asal hai (M15
  high 208.016, close 207.898), lekin price ab 207.89
  hai, level se ~11 pips neeche — yahan 10-pip SL
  ~207.99 level 208.0 ke neeche parta, normal retest
  SL le leta (wrong-side SL shape). 22:09 par bhi
  GBPJPY day low par SELL chase judge hua tha, fresh
  retest rejection ke baghair wajah nahi badli.
- **EURGBP BUY S02/S16 + S22:** EURGBP BUY S35 pehle
  se open hai entry 0.83545 par, price 0.83594 din
  ke high par hai — swing break/double bottom usi
  trade ki confirmation hai, duplicate skip.
- Baaki pairs glance: GBPUSD 1.28508 din ke low
  1.28482 ke qareeb hai lekin pin/shift confirm nahi
  hua. USDCHF 0.86619, FVG level 0.86678 se neeche,
  rejection nahi bani. Gold 3656.57 naya din ka low
  bana raha hai — SELL low par chase hota, BUY pin
  confirmation nahi; gold skip nahi kiya, valid
  setup nahi tha.

### Verify

- get_positions: 7 positions khuli, EURUSD BUY
  1.07423 / SL 1.07323 / TP 1.07623 aur EURJPY BUY
  173.775 / SL 173.675 / TP 173.975 bilkul sahi,
  AUDUSD SL breakeven 0.64642 confirm, koi pending
  order nahi.
- Balance **€1,152.94**, equity €1,156.13, free
  margin €1,096.51.
- Lesson: 8 triggers mein se 4 open trades ke
  duplicate/confirmation the, 1 wrong-side SL chase
  tha, aur 2 asal naye pin-bar TEST bane. Pin bar
  din ke low par counter-trend hai — result batayega
  ke S23 fade H1 down mein chalta hai ya nahi.

## Live watcher wake (22:35 PKT) — 7 triggers, 2 trades

- Triggers (public feed): EURUSD BUY Bollinger mean
  reversion S31/S56 (level 1.07407, 1.0747), GBPUSD
  SELL round number S35 (1.285, 1.2847), USDJPY SELL
  M15 swing break S02/S16 (level 161.746) + double top
  neckline S22 (level 161.764, 161.747), USDCHF SELL
  MACD flip S29/S71 + BUY pin bar S23 (level 0.86606,
  0.8663), NZDUSD SELL engulfing S08/S15 (level
  0.53527, 0.535).
- cTrader verify: session active, login 5944336 demo,
  balance **€1,152.94**, equity €1,156.94, 7 positions
  khuli. Manage: NZDUSD SELL aur AUDUSD SELL pehle se
  breakeven par theen. EURGBP BUY +9.1 se +9.6 pips
  tak gayi lekin +10 threshold cross nahi hua, is liye
  breakeven move nahi hua. USDJPY SELL +7.9 pips.
  Koi trade close nahi ki, kisi ka idea dead nahi tha.

### Trades li gayin — 2, dono TEST

| # | Strategy | Pair | Dir | Entry | SL | TP | Order / Position |
|---|----------|------|-----|-------|----|----|------------------|
| 25 | S35 TEST | GBPUSD | SELL | 1.28473 | 1.28573 | 1.28273 | order 334974764, position 310947303, clientOrderId MUSE-DAILY-20261214-25 |
| 26 | S29/S71/S13 TEST | USDCHF | SELL | 0.86640 | 0.86740 | 0.86440 | order 334974768, position 310947305, clientOrderId MUSE-DAILY-20261214-26 |

- **GBPUSD SELL S35 TEST:** round number 1.2850 ke
  neeche M15 body close asal hai — candle open
  1.28538, high 1.28558, low 1.28482, close 1.28503,
  phir agli M15 close 1.28436 (level se ~6.4 pips
  neeche, marginal nahi, 20-pip limit ke andar).
  H1 trend down hai (1.28890 se 1.28537). Entry
  1.28473 level se sirf ~2.7 pips neeche hai, SL
  1.28573 level ke upar hai — wrong-side SL nahi.
  TEST is liye ke retest abhi nahi hua. 22:15 par
  shift confirm nahi tha, ab M15 close ne material
  change kar diya. Correlation: USDCHF SELL ke saath
  ye doosri dollar-long bet hai, aur open EURUSD
  BUY ke khilaf bhi hai — log kar diya, filter
  cancelled hai.
- **USDCHF SELL S29/S71/S13 TEST:** MACD flip down
  ke saath FVG level 0.86678 ki rejection ab ban
  gayi hai — M15 highs 0.86680, 0.86653, 0.86661
  level ke upar close nahi kar sakin, price 0.86640
  par flat hai. Pichli H1 candle 0.86768 se 0.86648
  down band hui thi, direction H1 ke saath hai.
  TEST is liye ke ye indicator/FVG signal hai, clean
  retest entry nahi, aur saamne BUY pin bhi tha.
  SL 0.86740 FVG aur din ke high 0.86805 ke neeche
  hai — ye risk log hai.

### Baaki triggers skip — wajah ke saath

- **EURUSD BUY S31/S56:** EURUSD BUY S23 TEST pehle
  se open hai entry 1.07423 par — Bollinger mean
  reversion usi trade ki confirmation hai, duplicate
  entry nahi li.
- **USDJPY SELL S02/S16 + S22:** USDJPY SELL S69
  pehle se open hai entry 161.818 par — swing break
  aur double top neckline usi trade ki confirmation
  hain, duplicate skip.
- **USDCHF BUY S23:** pin kamzor aur mid-range hai
  (M15 open 0.86638, low 0.86610, close 0.86644,
  body 0.6 pip), koi saaf supply/demand zone nahi,
  aur MACD flip + FVG rejection SELL ki taraf hain.
  Ek hi pair par dono taraf hedge nahi liya; H1
  direction wala SELL chuna.
- **NZDUSD SELL S08/S15:** NZDUSD SELL CLEAN pehle
  se open hai entry 0.53662 par, breakeven par, TP
  0.53462 ke qareeb (price 0.53485) — duplicate hai,
  nayi SELL TP ke bilkul qareeb chase bhi hoti.
- Baaki pairs glance: GBPJPY 207.779 din ke low
  207.675 se bounce kar raha hai lekin pin/engulfing
  confirm nahi (aakhri M15 body bari, lower wick
  choti). Gold par pin + confirmation bana tha
  (M15 low 3654.40, close 3659.58, phir bullish
  close 3662.12) lekin order se pehle price 3664.40
  tak bhaag gaya — din ke low se $10 upar entry chase
  hoti aur $4 SL pin low ke upar parta, is liye gold
  entry nahi li; gold skip nahi kiya, entry late ho
  gayi thi. AUDUSD, EURJPY, EURGBP, USDCAD par
  trades open hain, nayi family setup nahi bana.

### Verify

- get_positions: 9 positions khuli, GBPUSD SELL
  1.28473 / SL 1.28573 / TP 1.28273 aur USDCHF SELL
  0.86640 / SL 0.86740 / TP 0.86440 bilkul sahi,
  koi pending order nahi.
- Balance **€1,152.94**, equity €1,156.89, free
  margin €1,038.78.
- Lesson: 7 triggers mein se 3 open trades ke
  duplicate the, 1 kamzor conflicting pin tha, aur
  2 asal naye TEST bane. Gold par setup sahi tha
  lekin confirmation ke baad price bhaag gaya —
  chase na karna hi sahi tha, agli wake mein pullback
  par dobara judge hoga.

## Live watcher wake (22:45 PKT) — 14 triggers, 2 trades

- Triggers (public feed): EURUSD BUY RSI divergence S28 +
  MACD flip S29/S71 (1.075), GBPUSD BUY Bollinger mean
  reversion S31/S56 (1.2851), AUDUSD BUY round number S35
  (0.6455), GBPJPY BUY RSI bounce S55/S70 + Bollinger
  S31/S56 (207.84), EURJPY BUY RSI bounce + Bollinger +
  engulfing S08/S15 aur SELL FVG return S13/S57 (173.823),
  USDCHF SELL engulfing S08/S15 (0.8662), XAUUSD BUY RSI
  bounce + engulfing + round number S144 (public 3684.1).
- cTrader verify: session active, login 5944336 demo,
  balance **€1,152.94**, equity €1,156.96, 9 positions
  khuli. Public gold price cTrader se ~$22 upar tha
  (public 3684.1, cTrader 3661.6) — S144 round 3680
  cTrader par exist hi nahi karta, gold sirf cTrader
  ki asal M15 engulfing par judge kiya.
- Manage: NZDUSD SELL aur AUDUSD SELL pehle se
  breakeven par theen. EURGBP BUY +8.7 pips tak gayi,
  +10 threshold cross nahi hua, breakeven move nahi
  hua. Koi trade close nahi ki, kisi ka idea dead
  nahi tha.

### Trades li gayin — 2, dono TEST

| # | Strategy | Pair | Dir | Entry | SL | TP | Order / Position |
|---|----------|------|-----|-------|----|----|------------------|
| 27 | S55/S70/S31/S56 TEST | GBPJPY | BUY | 207.844 | 207.744 | 208.044 | order 334977131, position 310948105, clientOrderId MUSE-DAILY-20261214-27 |
| 28 | S08/S15 TEST | XAUUSD | BUY | 3662.14 | 3658.14 | 3670.14 | order 334977133, position 310948106, clientOrderId MUSE-DAILY-20261214-28 |

- **GBPJPY BUY S55/S70/S31/S56 TEST:** din ke low
  207.675 se M15 bounce asal hai — aakhri band M15
  open 207.685, close 207.870, M5 closes 207.793,
  207.868, 207.870 higher. RSI bounce + Bollinger
  mean reversion dono trigger hue, ek hi bounce event
  hai is liye ek trade li, do nahi. TEST is liye ke
  H1 sakht down hai (208.75 se 207.84), counter-trend
  fade hai, clean retest nahi, aur 10-pip SL 207.744
  din ke low 207.675 ke upar parta hai — normal
  retest SL le sakta hai, ye risk log hai. TP 208.044
  purani 208.0 rejection ke bilkul upar hai.
  Correlation: open EURJPY BUY aur USDJPY SELL ke
  saath JPY-short exposure teesri baar double hai —
  log kar diya, filter cancelled hai.
- **XAUUSD BUY S08/S15 TEST:** cTrader par M15
  engulfing asal hai — candle open 3659.49, low
  3657.71, close 3663.29, pichli bearish body cover,
  din ka low 3654.40. 22:35 par yehi setup is liye
  skip hua tha ke price 3664.40 tak bhaag gaya tha
  (low se $10 upar chase); ab price pullback par
  3662.14 par mila, material change hai. TEST is
  liye ke H1 sakht down hai (3710 se 3662) aur $4 SL
  3658.14 din ke low 3654.40 ke upar hai. Volume 100
  (1 oz), SL $4 / TP $8 Friday review rule ke mutabiq.
  Gold skip nahi kiya.

### Baaki triggers skip — wajah ke saath

- **EURUSD BUY S28 + S29/S71:** EURUSD BUY S23 TEST
  pehle se open hai entry 1.07423 par — RSI divergence
  aur MACD flip usi trade ki confirmation hain,
  duplicate entry nahi li.
- **GBPUSD BUY S31/S56:** GBPUSD SELL S35 sirf 10
  minute pehle li gayi hai entry 1.28473 par, H1 down
  hai aur us ka idea dead nahi — BUY hedge hota.
  Bollinger bounce din ke low 1.28431 se hai lekin
  open SELL ke khilaf nahi liya.
- **AUDUSD BUY S35:** AUDUSD SELL S23 pehle se open
  hai entry 0.64642 par, breakeven par, TP 0.64442
  ki taraf hai — 0.6450 round BUY hedge hota, nahi
  liya.
- **EURJPY BUY S55/S70 + S31/S56 + S08/S15:** EURJPY
  BUY S23 TEST pehle se open hai entry 173.775 par —
  teeno triggers usi trade ki confirmation hain.
  **EURJPY SELL S13/S57 FVG** open BUY ke khilaf hedge
  hota, aur FVG level 173.824 price ke bilkul upar
  hai, rejection bani nahi — skip.
- **USDCHF SELL S08/S15:** USDCHF SELL S29/S71/S13
  pehle se open hai entry 0.86640 par — engulfing
  usi trade ki confirmation hai, duplicate skip.
- Baaki pairs glance: USDJPY, USDCAD, NZDUSD, EURGBP
  par trades open hain, nayi family setup nahi bana.

### Verify

- get_positions: 11 positions khuli, GBPJPY BUY
  207.844 / SL 207.744 / TP 208.044 aur XAUUSD BUY
  3662.14 / SL 3658.14 / TP 3670.14 bilkul sahi,
  koi pending order nahi.
- Balance **€1,152.94**, equity €1,156.18, free
  margin €992.03.
- Lesson: 14 triggers mein se 10 open trades ke
  duplicate, confirmation ya hedge the. Asal naye
  setup sirf 2 the — GBPJPY aur gold, dono din ke
  low se counter-trend bounce TEST. Public feed ka
  gold price cTrader se $22 mukhtalif tha — watcher
  trigger sirf ishara hai, faisla hamesha cTrader
  ki candle par hoga.

# Tue 15 Dec 2026

## Live watcher wake (09:33 PKT) — 11 triggers, 6 trades

- Triggers (public feed): EURUSD BUY MACD flip S29/S71,
  GBPUSD BUY RSI divergence S28, AUDUSD BUY MACD flip
  S29/S71 + SELL previous-day break S05/S19, USDCAD SELL
  RSI divergence S28 + BUY pin bar S23, GBPJPY BUY pin
  bar S23, EURJPY SELL pin bar S23, USDCHF SELL RSI
  divergence S28, NZDUSD SELL RSI50 cross S69, XAUUSD
  BUY engulfing S08/S15 (public 3719.3).
- cTrader verify: session active, login 5944336 demo,
  balance **€1,159.65**, equity €1,159.40, 4 positions
  kal se open (EURGBP BUY 0.83545 +6 pips, USDCAD SELL
  1.44314, EURUSD BUY 1.07423, GBPUSD SELL 1.28473).
  Koi trade +10 pips par nahi thi, breakeven move nahi
  hua, koi idea dead nahi tha. Public gold price
  cTrader se ~$20 upar tha (public 3719.3, cTrader
  ~3698.7) — gold sirf cTrader ki candle par judge kiya.

### Trades li gayin — 6, sab TEST

| # | Strategy | Pair | Dir | Entry | SL | TP | Order / Position |
|---|----------|------|-----|-------|----|----|------------------|
| 1 | S05/S19 TEST | AUDUSD | SELL | 0.64415 | 0.64515 | 0.64215 | order 335072232, position 310992577, clientOrderId MUSE-DAILY-20261215-01 |
| 2 | S23 TEST | GBPJPY | BUY | 207.730 | 207.630 | 207.930 | order 335072245, position 310992593, clientOrderId MUSE-DAILY-20261215-02 |
| 3 | S23 TEST | EURJPY | SELL | 173.674 | 173.774 | 173.474 | order 335072248, position 310992603, clientOrderId MUSE-DAILY-20261215-03 |
| 4 | S28 TEST | USDCHF | SELL | 0.86777 | 0.86877 | 0.86577 | order 335072251, position 310992609, clientOrderId MUSE-DAILY-20261215-04 |
| 5 | S69 TEST | NZDUSD | SELL | 0.53468 | 0.53568 | 0.53268 | order 335072254, position 310992618, clientOrderId MUSE-DAILY-20261215-05 |
| 6 | S08/S15 TEST | XAUUSD | BUY | 3696.68 | 3692.68 | 3704.68 | order 335072256, position 310992625, clientOrderId MUSE-DAILY-20261215-06 |

- **AUDUSD SELL S05/S19 TEST:** previous-day low
  0.64524 ke neeche price, entry level se ~11 pips
  neeche (20-pip limit ke andar, 1 pip se zyada break),
  H1 down hai (0.64593 se 0.64438). SL 0.64515 level ke
  bilkul neeche hai — retest level tak aaye to SL ko
  choo sakta hai, ye risk log hai. TEST is liye ke
  clean retest nahi hua. **AUDUSD BUY MACD flip** usi
  pair par ulta signal tha, H1 down + break ke khilaf
  hedge hota — nahi liya.
- **GBPJPY BUY S23 TEST:** pin bar 207.70 ke paas,
  din ke low 207.613 se bounce, M15 closes upar.
  TEST: H1 abhi bhi neeche ki taraf hai, counter-trend
  bounce hai, clean retest nahi.
- **EURJPY SELL S23 TEST:** pin bar, H1 down
  (173.875 se 173.688), M15 closes neeche. Kal wali
  EURJPY BUY raat ko SL par band hui (-€0.83) — ye
  ulta direction fresh setup hai, chase nahi. TEST:
  clean retest nahi.
- **USDCHF SELL S28 TEST:** RSI divergence din ke
  high 0.86777 par. Kal wali USDCHF SELL SL par band
  hui thi (-€1.72), lekin ye naya high fresh level
  hai. TEST: H1 sakht up hai, counter-trend fade hai.
- **NZDUSD SELL S69 TEST:** RSI 50 cross down,
  M15 par 0.53532 rejection. TEST: H1 flat hai, koi
  clean level retest nahi.
- **XAUUSD BUY S08/S15 TEST:** cTrader M15 bullish
  engulfing asal hai, H1 up hai (3661 se 3698).
  Volume 100 (1 oz), SL $4 / TP $8. TEST: din ke high
  3700.54 ke qareeb entry hai, clean retest nahi.
  Gold skip nahi kiya.
- Correlation log: AUDUSD/NZDUSD SELL + USDCHF SELL +
  open GBPUSD/USDCAD SELL = USD-long exposure kai
  guna hai; GBPJPY BUY aur EURJPY SELL JPY par aik
  doosre ko partially offset karte hain. Filter
  cancelled hai, log kar diya.

### Baaki triggers skip — wajah ke saath

- **EURUSD BUY S29/S71:** EURUSD BUY S23 TEST pehle se
  open hai entry 1.07423 par — MACD flip usi trade ki
  confirmation hai, duplicate nahi liya.
- **GBPUSD BUY S28:** GBPUSD SELL S35 pehle se open
  hai entry 1.28473 par, H1 down hai, idea dead nahi
  — BUY hedge hota, nahi liya.
- **USDCAD SELL S28:** USDCAD SELL pehle se open hai
  entry 1.44314 par — duplicate. **USDCAD BUY S23 pin**
  open SELL ke khilaf hedge hota, nahi liya.
- Baaki pairs glance: USDJPY flat hai, koi setup
  nahi; EURGBP par trade open hai, nayi family setup
  nahi bana.

### Verify

- get_positions: 10 positions khuli (4 purani + 6
  nayi), sab ke SL/TP bilkul sahi, koi pending order
  nahi.
- Balance **€1,159.65**, equity €1,158.75, free
  margin €1,003.55.
- Lesson: 11 triggers mein se 5 open trades ke
  duplicate/hedge/conflicting the, 6 asal naye TEST
  bane. Public feed ka gold price phir cTrader se
  ~$20 mukhtalif tha — faisla hamesha cTrader par.

## 2026-12-15 Morning scan (09:34 PKT) — 2 breakeven, nayi trade nahi

Balance **€1,159.65**, equity €1,158.67, login 5944336 demo
verify. Raat ki closings: EURJPY −€0.83, AUDUSD +€1.59,
USDJPY −€0.79, USDCHF −€1.72. Open trades 4: EURGBP BUY
0.83545, USDCAD SELL 1.44314, EURUSD BUY 1.07423, GBPUSD
SELL 1.28473. EURGBP (+10.5 pips high) aur GBPUSD (+10.8
pips low) ke SL breakeven par move kar diye, TP resend.
USDCAD +11.4 pips gaya tha lekin price wapas entry ke upar
aa gaya, cTrader ne breakeven SL reject kar diya — agli
scan/wake mein dobara try hoga. EURUSD −5 pips par hai,
breakeven threshold nahi aaya. Live watcher isi waqt wake
hua tha (AUDUSD prev-day break SELL, gold engulfing BUY,
EURUSD MACD flip, GBPUSD RSI divergence, GBPJPY pin,
EURJPY pin, USDCHF RSI divergence, NZDUSD RSI50 cross,
USDCAD pin/divergence) — ye setups watcher judge karega,
morning scan ne anti-duplicate ke tehet doosri entry nahi
li. Backstop par alag saaf setup nahi bana: USDJPY flat
range ke beech mein, EURJPY ka break sirf ~1 pip marginal,
USDCHF kal ke high ke munh par RSI 70 ke saath chase hoti,
gold 3700 round ke neeche $46 ki move ke baad chase hoti
aur rejection bhi nahi bani, NZDUSD ki engulfing sirf 0.3
pip body ki thi. Poori tafseel journal/2026-12-15.md mein.
Correction: isi darmiyan watcher ne 6 TEST trades leen
(AUDUSD SELL 0.64415, GBPJPY BUY 207.730, EURJPY SELL
173.674, USDCHF SELL 0.86777, NZDUSD SELL 0.53468,
XAUUSD BUY 3696.68), total 10 positions khuli hain,
balance €1,159.65, equity €1,159.33 final verify par.

### 15 Dec 2026, 09:37 PKT — watcher wake: GBPUSD S05/S19 skip, USDCAD breakeven band

- Trigger GBPUSD SELL prev-day break S05/S19 level
  1.28422 (public 1.2841). cTrader par bid
  1.28424–1.28426 level ke upar wapas tha — 1 pip
  se zyada ka break confirm nahi, marginal-break
  rule par skip. GBPUSD SELL S35 entry 1.28473
  pehle se open aur breakeven par hai, doosri SELL
  duplicate hoti. Baaki pairs par positions open
  the ya (USDJPY) flat the, koi naya setup nahi,
  gold BUY pehle se open hai.
- USDCAD SELL 1.44314 (pehle +11.4 pips gaya tha)
  ka SL breakeven 1.44314 par move kiya, TP 1.44114
  resend — SL foran hit, position band gross €0,
  net −€0.11 (commission/swap). Breakeven rescue,
  jeet nahi.
- Balance **€1,159.54**, equity €1,159.20,
  9 positions open, koi pending order nahi.

### 15 Dec 2026, 09:38 PKT — watcher wake: EURJPY S13/S57 FVG skip

- Trigger EURJPY SELL fvg_return S13/S57 level
  173.717 (public 173.715). cTrader par bid
  173.723 level ke upar tha, M15/M5 closes upar
  ja rahe the — FVG se bearish rejection confirm
  nahi hua, zone fill ho raha tha. EURJPY SELL
  S23 TEST entry 173.674 pehle se open hai
  (SL 173.774, TP 173.474), doosri SELL usi idea
  par stacking hoti — skip. Fresh rejection/shift
  par dobara judge hoga.
- Management: koi trade +10 pips par nahi,
  EURGBP/GBPUSD pehle se breakeven par, koi close
  nahi. Baaki pairs par positions open ya USDJPY
  flat, gold BUY open — naya setup nahi bana.
- Balance **€1,159.54**, equity €1,158.26,
  9 positions open, koi pending order nahi.

### 15 Dec 2026, 10:39 PKT — watcher wake: 5 nayi TEST, GBPJPY breakeven, USDCHF close

- 12 triggers: EURUSD SELL S16+S05/S19, GBPUSD SELL
  engulfing, USDJPY BUY EMA cross, USDCAD BUY MACD flip,
  GBPJPY SELL RSI50, USDCHF BUY pin+prev-day break,
  NZDUSD SELL engulfing, gold SELL BB/pin/round (public
  3724.5, cTrader ~3695.7 — faisla cTrader par, 3700
  round rejection asal tha).
- Management: GBPJPY BUY 207.730 (+17.6 pips high) SL
  breakeven par. USDCHF SELL 0.86777 idea dead (prev-day
  high 0.86805 break, H1 up) — close 0.86819, net −€0.53.
- Nayi trades (sab TEST): EURUSD SELL S16 1.07340
  SL 1.07440 TP 1.07140; USDJPY BUY S66 161.821
  SL 161.721 TP 162.021; USDCAD BUY S29/S71 1.44335
  SL 1.44235 TP 1.44535; USDCHF BUY S05/S19 0.86818
  SL 0.86718 TP 0.87018; XAUUSD SELL S144 3697.53
  SL 3701.53 TP 3689.53 (volume 100, $4/$8).
  clientOrderId MUSE-DAILY-20261215-07 se -11.
- Skip: GBPUSD SELL duplicate (open, BE), GBPJPY SELL
  hedge (BUY open, BE), NZDUSD SELL duplicate +
  cTrader M15 par engulfing confirm nahi. AUDUSD/EURJPY
  flat, EURGBP open/BE.
- Verify: 9 positions open, sab SL/TP sahi, koi pending
  nahi. Balance **€1,163.36**, equity €1,162.20.

### 2026-12-15 10:41 PKT watcher — GBPJPY SELL FVG S13/S57 skip

Trigger GBPJPY SELL fvg_return level 207.841, public
207.827. cTrader: login 5944336, balance €1,163.36,
equity €1,165.07, 9 positions open. GBPJPY bid
207.814/ask 207.841 — price FVG level par tha, M5
closes upar the (207.782 se 207.824), bearish shift
confirm nahi hua. GBPJPY BUY 207.730 pehle se open
aur breakeven par hai, TP 207.930, price ~+8.4 pips
favour mein — SELL hedge hota, aur 10:39 par S69
SELL isi wajah se skip hua tha, koi material change
nahi. Koi nayi trade, breakeven move ya close nahi
hua; baaki pairs par bhi naya setup nahi bana, gold
SELL open hai.

### 2026-12-15 10:43 PKT watcher — XAUUSD SELL engulfing S08/S15 skip

Trigger XAUUSD SELL engulfing level 3727.70, public
3717.5. cTrader: login 5944336, balance €1,163.36,
equity €1,163.38, 9 positions open. Public gold
cTrader se ~$21 upar tha (cTrader 3696.21/3696.33).
M15 bearish engulfing asal tha (3702.82 se 3696.06)
lekin ye wahi 3700 round rejection hai jis par
10:39 mein XAUUSD SELL S144 TEST 3697.53, SL 3701.53,
TP 3689.53 pehle se open hai — engulfing usi move ki
confirmation hai, naya level/material change nahi,
doosri SELL stacking aur chase hoti. Koi nayi trade,
breakeven move ya close nahi hua; AUDUSD/EURJPY flat,
baaki pairs par positions open aur koi naya setup
nahi bana.

### 2026-12-15 10:45 PKT — Live watcher wake, 1 trade

- Triggers: EURUSD BUY S23, USDJPY SELL S24, GBPJPY BUY
  S69, EURJPY BUY S23, USDCHF SELL S31/S56 + S08/S15,
  XAUUSD SELL S55/S70. Session active, login 5944336,
  balance €1,163.36, 9 positions open. Koi naya
  breakeven move ya close nahi (EURGBP/GBPUSD/GBPJPY
  pehle se breakeven par).
- **Trade #12 — EURJPY BUY S23 TEST:** entry 173.727,
  SL 173.627, TP 173.927, order 335080706, position
  310996732, MUSE-DAILY-20261215-12. M15 pin bar 173.67
  support par, H1 recovery; TEST kyun ke clean retest
  confirm nahi.
- Skip wajah: EURUSD BUY / USDJPY SELL / USDCHF SELL
  open trades ke khilaf hedge the (USDCHF engulfing
  cTrader par confirm bhi nahi hua); GBPJPY BUY S69 aur
  XAUUSD SELL S55/S70 open trades ki confirmation the,
  doosri entry stacking hoti. Gold skip nahi kiya,
  duplicate nahi liya. AUDUSD flat, baaki pairs par
  positions open, naya setup nahi.
- Verify: 10 positions khuli, sab SL/TP sahi, koi
  pending order nahi. Balance **€1,163.36**, equity
  €1,164.30, free margin €1,005.74.

## 2026-12-15 Live watcher wake (10:46 PKT) — AUDUSD BUY TEST, gold SL hit

- Triggers: AUDUSD BUY prev_day_sweep S05/S19 +
  round_number_rejection S35 (0.645), NZDUSD BUY
  round_number_rejection S35 (0.535). Session active,
  login 5944336 demo, balance €1,163.36, 10 positions.
- Trade #13: **AUDUSD BUY S05/S19+S35 TEST** entry
  0.64570, SL 0.64470, TP 0.64770, order 335081194,
  position 310996956, MUSE-DAILY-20261215-13. Din ka
  low 0.64382 sweep ke baad 0.645 round reclaim, H1
  up, entry level se ~7 pips upar, SL level ke neeche
  sahi taraf. TEST: clean retest hold confirm nahi.
- Ghalti: relative SL/TP 1000/2000 gaya (100/200
  pips), fill par SL 0.63570/TP 0.66570 laga — foran
  amend karke 0.64470/0.64770 (10/20 pips) kar diya,
  verify OK. 5-digit forex par relative 100 = 10 pips.
- **XAUUSD SELL 3697.53 SL 3701.53 par band** — 3700
  rejection fail, balance €1,163.36 se €1,159.37.
- NZDUSD BUY skip: NZDUSD SELL 0.53468 open hai,
  rejection level 0.53532/34 toota nahi, BUY hedge
  hota. Koi naya breakeven move nahi hua.
- Verify: 10 positions open, balance **€1,159.37**,
  equity €1,158.48, free margin €1,028.35.

### 2026-12-15 10:47 PKT watcher — XAUUSD BUY S13/S57 TEST (#14)

Trigger gold BUY FVG return S13/S57 (public 3720.2,
cTrader 3699.17 — public feed ~$21 upar, faisla cTrader
par). H1 up, M15 dip 3693.54 FVG fill, M5 shift up.
Trade #14: **XAUUSD BUY TEST entry 3700.79, SL 3696.79,
TP 3708.79**, volume 100, $4/$8, MUSE-DAILY-20261215-14.
TEST: clean retest hold confirm nahi, entry 3700 round
ke upar. Koi naya breakeven/close nahi; baaki 10 pairs
par positions open, duplicate nahi liya. Verify: 11
positions, balance **€1,159.37**, equity €1,158.10.
## Live watcher wake (11:56 PKT) — 10 triggers, 4 trades (GBPUSD/AUDUSD/GBPJPY/EURJPY, sab TEST)

- Triggers (public feed): EURUSD SELL pin_bar S23, GBPUSD SELL
  macd_flip S29/S71, USDJPY BUY bb_squeeze_break S30 + SELL
  pin_bar S23, AUDUSD BUY fvg_return S13/S57, USDCAD BUY
  pin_bar S23, GBPJPY SELL pin_bar S23, EURJPY SELL pin_bar
  S23 + BUY morning_star S24, NZDUSD SELL macd_flip S29/S71.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,153.39**, equity €1,154.57, 6 positions open
  pehle se (EURGBP BUY breakeven par, NZDUSD/EURUSD SELL,
  USDJPY/USDCAD/USDCHF BUY), koi pending order nahi.
- Management: koi open trade +10 pips par nahi thi jo pehle
  se breakeven par na ho (USDJPY BUY sab se qareeb +8.2 pips,
  EURUSD SELL +4.8, EURGBP BUY +5.3 pehle se breakeven par),
  koi idea dead nahi tha, breakeven move ya close nahi hua.

### Trades li gayin — 4, sab TEST, 0.01 lot, SL 10 / TP 20 pips

| # | Strategy | Pair | Dir | Entry | SL | TP | Order / Position |
|---|----------|------|-----|-------|----|----|------------------|
| 15 | S29/S71 TEST | GBPUSD | SELL | 1.28332 | 1.28432 | 1.28132 | order 335093722, position 311001342, MUSE-DAILY-20261215-15 |
| 16 | S13/S57 TEST | AUDUSD | BUY | 0.64505 | 0.64405 | 0.64705 | order 335093725, position 311001344, MUSE-DAILY-20261215-16 |
| 17 | S23 TEST | GBPJPY | SELL | 207.764 | 207.864 | 207.564 | order 335093731, position 311001347, MUSE-DAILY-20261215-17 |
| 18 | S23 TEST | EURJPY | SELL | 173.698 | 173.798 | 173.498 | order 335093734, position 311001349, MUSE-DAILY-20261215-18 |

- **GBPUSD SELL S29/S71 TEST:** MACD flip down, cTrader M15
  1.28478 se gir kar 1.28327 close, H1 candle bhi down.
  Subah wali GBPUSD SELL band ho chuki thi, ye fresh setup
  hai. TEST: indicator signal, clean retest nahi.
- **AUDUSD BUY S13/S57 TEST:** price FVG level 0.64495 par
  wapas aa kar bounce (M15 low 0.64484, closes 0.64509 ke
  aas paas reclaim), entry level ke bilkul paas. Subah wali
  AUDUSD BUY SL par band ho chuki thi, ye fresh FVG level
  hai, chase nahi. TEST: clean retest hold confirm nahi.
- **GBPJPY SELL S23 TEST:** M15 pin bar high 207.914 se
  rejection, closes 207.847 phir 207.771 down. GBPJPY par
  koi open trade nahi thi. TEST: pin bar hai, clean
  retest/shift confirm nahi, H1 range mein hai.
- **EURJPY SELL S23 TEST:** M15 pin bar high 173.775 se
  rejection, closes 173.719 phir 173.693 down. Subah wali
  EURJPY BUY SL par band ho chuki thi, ye fresh opposite
  setup hai. TEST: pin bar hai, clean retest confirm nahi.
- Correlation log: GBPUSD SELL + EURUSD SELL + NZDUSD SELL
  = USD-long teen guna, GBPJPY/EURJPY SELL = JPY-long do
  guna; AUDUSD BUY aur USDJPY/USDCAD/USDCHF BUY is ko
  partially offset karte hain. Filter cancelled hai, log
  kar diya.

### Baaki triggers skip — wajah ke saath

- **EURUSD SELL S23:** EURUSD SELL entry 1.07340 pehle se
  open hai — pin bar usi idea ki confirmation hai, duplicate.
- **USDJPY BUY S30 + SELL S23:** USDJPY BUY entry 161.821
  open hai aur +8.2 pips favour mein hai, M15 closes lagatar
  upar (161.899, 161.909) — BB squeeze usi move ki
  confirmation hai (duplicate), pin bar SELL hedge hota,
  idea dead nahi.
- **USDCAD BUY S23:** USDCAD BUY entry 1.44335 pehle se
  open hai — duplicate.
- **EURJPY BUY S24:** morning star cTrader par confirm nahi
  hua, M15 closes neeche the (173.719, 173.693) aur pin bar
  SELL setup zyada saaf tha — BUY hedge/unconfirmed, skip.
- **NZDUSD SELL S29/S71:** NZDUSD SELL entry 0.53468 pehle
  se open hai — duplicate.
- Baaki pairs glance: USDCHF BUY aur EURGBP BUY open hain,
  naya setup nahi; gold XAUUSD 3696.65 range mein hai,
  subah wali BUY band ho chuki, koi fresh trigger/setup
  nahi bana — gold skip nahi kiya, chase nahi kiya.

### Verify

- get_positions: 10 positions khuli (6 purani + 4 nayi),
  sab ke SL/TP sahi (5-digit 100/200, JPY 10000/20000
  relative units), koi pending order nahi.
- Balance **€1,153.39**, equity €1,154.29, free margin
  €1,024.16.
- Lesson: 10 triggers mein asal naye setups 4 bane, baaki
  open trades ke duplicate/hedge ya cTrader par unconfirmed
  the. Conflicting triggers (USDJPY, EURJPY) par cTrader
  M15 closes ne direction decide kiya.

### 2026-12-15 12:00 PKT watcher — 13 triggers, 0 nayi trade, 2 breakeven

- Session active login 5944336 demo, balance €1,152.71,
  equity €1,155.58, 9 positions open.
- GBPJPY SELL #17 SL par band (entry 207.764, close
  207.865, net −€0.68), phir price 207.496 tak gira.
- Management: GBPUSD SELL #15 (+10.2 pips) aur USDJPY
  BUY #08 (+11.1 pips) dono ke SL breakeven par move,
  TP resend, verify ho gaya. EURGBP BUY pehle se
  breakeven par hai.
- Saare 13 triggers skip: EURUSD/USDCAD/USDCHF/GBPUSD
  BUY wale open trades ke hedge, GBPUSD/NZDUSD/EURGBP
  wale open trades ke duplicate (EURGBP prev-day break
  usi BUY ki confirmation), GBPJPY SELL SL ke baad
  level se ~22 pips neeche chase. Gold 3698.40 range
  mein, fresh setup nahi — skip nahi kiya, chase nahi.
- Lesson: confirmation ko doosri entry banana stacking
  hai; breakeven rule ne do trades risk-free kar diye.

### 2026-12-15 12:01 PKT watcher — 3 triggers, 0 nayi trade

- Session active login 5944336 demo, balance €1,152.71,
  equity €1,156.00, 9 positions open.
- AUDUSD BUY engulfing S08/S15 open AUDUSD BUY #16
  (0.64505) ki confirmation/duplicate, AUDUSD SELL
  fvg_return S13/S57 usi BUY ke khilaf hedge, NZDUSD
  BUY engulfing S08/S15 open NZDUSD SELL (0.53468) ke
  khilaf hedge — teeno skip, koi idea dead nahi.
- Management: EURGBP/GBPUSD/USDJPY pehle se breakeven
  par, koi naya +10 pips breakeven nahi. GBPJPY SL ke
  baad chase zone mein hai, gold 3699.19 par 3700
  resistance ke neeche forming candle hai — fresh
  closed setup nahi, chase nahi kiya.

### 2026-12-15 12:04 PKT watcher — XAUUSD SELL S29/S71 skip, 0 trade

- Public feed gold 3715.9 par SELL MACD flip diya, lekin
  cTrader par gold 3701.96 tha (~$14 farq) aur M15/H1/H4
  closes upar the (M15 3696.32, current 3700.82, 3700
  round level ke upar push). S29/S71 ko H4/H1 trend ki
  direction chahiye — SELL counter-trend aur cTrader par
  unconfirmed tha, is liye skip. Gold skip nahi kiya,
  feed-only signal par trade nahi li.
- Management: 9 positions open, EURGBP/GBPUSD/USDJPY
  pehle se breakeven par, koi naya breakeven/close nahi.
  Balance €1,152.71, equity €1,154.62.

### 2026-12-15 12:05 PKT watcher — XAUUSD BUY S24 TEST (#19)

- Trigger: XAUUSD BUY morning_star S24, public level
  3715 / price 3717. cTrader par gold 3702.94 tha
  (feed ~$14 upar) — faisla cTrader candle par hua.
  Session active login 5944336, balance €1,152.03,
  8 positions open (EURJPY SELL #18 SL par band,
  −€0.68). Koi naya breakeven nahi (EURGBP/GBPUSD/
  USDJPY pehle se breakeven par).
- **Trade #19 — XAUUSD BUY S24 TEST:** entry 3703.05,
  SL 3699.05, TP 3711.05, volume 100 (1 oz), $4/$8,
  order 335099329, position 311002485,
  MUSE-DAILY-20261215-19. Base 3691–3696 ke baad
  M15 shift up aur 3700 round reclaim, H1/H4 up —
  purani gold BUY #14 ke SL ke baad fresh level.
  TEST: morning star closed M15 par classic confirm
  nahi, TP din ke high 3708.34 se upar hai, clean
  retest hold nahi bana.
- Baaki pairs: 8 par positions open (duplicate/hedge
  banta), GBPJPY/EURJPY SL ke baad chase banta.
  Verify: 9 positions, sab SL/TP sahi, balance
  **€1,152.03**, equity €1,154.45.

### 2026-12-15 13:27 PKT watcher — 26 triggers, 6 trades (#20–#25)

- Session active login 5944336, balance €1,156.24,
  3 positions open theen (EURGBP BUY breakeven par,
  NZDUSD SELL, AUDUSD BUY). Koi naya breakeven nahi.
  Gold public 3724.7, cTrader 3705.57 (~$19 off).
- **#20 EURUSD BUY S69 TEST** 1.07401, SL 1.07301,
  TP 1.07601, order 335115237, position 311009714.
  M15 closes upar shift, H1 up; clean retest nahi.
- **#21 GBPUSD BUY S24+S55/S70 TEST** 1.28409,
  SL 1.28309, TP 1.28609, order 335115259,
  position 311009727. Morning star + RSI bounce,
  M15 reversal 1.28152 low se.
- **#22 USDJPY SELL S69+S29/S71 TEST** 161.778,
  SL 161.878, TP 161.578, order 335115273,
  position 311009736. M15 closes lagatar neeche.
- **#23 GBPJPY BUY S08/S15+S31/S56 TEST** 207.747,
  SL 207.647, TP 207.947, order 335115287,
  position 311009744. 207.60 base se engulfing bounce.
- **#24 EURJPY BUY S08/S15+S69 TEST** 173.765,
  SL 173.665, TP 173.965, order 335115301,
  position 311009750. Engulfing + RSI50 cross up.
- **#25 USDCHF SELL S03/S18 TEST** 0.86658,
  SL 0.86758, TP 0.86458, order 335115319,
  position 311009760. Asia level 0.86647 break down
  confirm, H1 down, fill retest bounce par hua.
  BUY sweep/pin closes ke khilaf skip.
- Skip: AUDUSD/NZDUSD/EURGBP open trades ke hedge/
  duplicate; USDCAD asia break cTrader par confirm
  nahi (price level 1.44160 ke upar wapas); gold SELL
  counter-trend unconfirmed (3730 level feed ka tha),
  gold BUY #19 ke baad chase hoti.
- Verify: 9 positions, sab SL/TP sahi, balance
  **€1,156.24**, equity €1,156.66.

## 2026-12-15 London scan (13:27 PKT) — 1 backstop trade

- Balance **€1,156.24**, equity €1,156.60, login 5944336
  demo. Gold BUY #19 TP +€7.30 par band hua; EURUSD/
  USDCHF/USDCAD SL par, USDJPY/GBPUSD breakeven par
  band hue. Koi naya breakeven move nahi (EURGBP BUY
  pehle se breakeven par hai).
- Watcher ne isi waqt #20–#25 liye (EURUSD/GBPUSD/
  GBPJPY/EURJPY BUY, USDJPY/USDCHF SELL, sab TEST);
  scan ne duplicate nahi liya.
- **#26 USDCAD SELL S16/S02 TEST:** entry 1.44203,
  SL 1.44303, TP 1.44003, 0.01 lot. M15 closes neeche,
  1.442 break ka retest entry. Gold TP ke baad ~3705
  par chase hota aur SL 3700 level ke galat taraf
  betha, is liye gold ka fresh retest intezar hai.
- Verify: 10 positions open, sab SL/TP sahi, koi
  pending nahi.

## 2026-12-15 Live watcher wake (13:30 PKT) — 13 triggers, 0 nayi trade

- cTrader verify: session active, login 5944336 demo,
  balance **€1,156.24**, equity €1,156.59, 10
  positions open, koi pending nahi. Koi naya
  breakeven nahi (EURGBP +9.4 pips pehle se
  breakeven par, baaki sab +3 se neeche), koi close
  nahi.
- Skip wajah: EURUSD/GBPUSD/USDJPY/GBPJPY/EURJPY
  triggers 13:27 par li gayi #20–#24 ki confirmation
  the (stacking hoti; EURUSD swing break level se
  sirf ~0.2 pip upar tha, marginal-break rule);
  USDCAD BUY abhi khuli SELL #26 ke khilaf hedge
  hota; NZDUSD BUY open SELL ke khilaf hedge, range
  high 0.53542 toota nahi; gold SELL S28 divergence
  sirf public feed par thi (feed 3722.1, cTrader
  3706.05, level 3733.40 feed ka), H1/H4 up hain aur
  3700 support ke qareeb counter-trend SELL
  unconfirmed tha — gold skip nahi kiya, feed par
  trade nahi liya.
- Verify: 10 positions, sab SL/TP sahi, balance
  **€1,156.24**.

## 2026-12-15 Live watcher wake (13:31 PKT) — 1 trigger, 0 nayi trade

- Trigger: GBPJPY SELL fvg_return S13/S57, level
  207.7445, feed price 207.741.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,156.24**, equity €1,156.10, 10
  positions open, koi pending nahi. GBPJPY cTrader
  spot 207.788, M15 closes upar (207.613, 207.705,
  207.797), H1 up — FVG ke baad neeche ka shift
  confirm nahi hua. Koi naya breakeven nahi (EURGBP
  +9.1 pips pehle se breakeven par), koi close nahi.
- Skip wajah: GBPJPY BUY #23 entry 207.747 abhi open
  aur +4.1 pips par hai — SELL usi level par hedge
  hota, BUY idea dead nahi. Baaki 9 forex pairs par
  positions open hain; gold 3705.20 par 13:27/13:30
  wale faisle mein material change nahi (SELL
  unconfirmed, BUY TP ke baad chase) — gold skip
  nahi kiya, fresh retest ka intezar hai.
- Verify: 10 positions, sab SL/TP sahi, balance
  **€1,156.24**.

## 2026-12-15 Live watcher wake (13:34 PKT) — 2 triggers, 1 trade (#27 gold BUY TEST)

- Triggers: NZDUSD BUY fvg_return S13/S57 (level
  0.53516), XAUUSD BUY pin_bar S23 (feed 3724.2,
  cTrader ~3704.5 — feed ~$20 off, faisla cTrader
  par). Session active, login 5944336 demo, balance
  **€1,156.24**, 10 positions open. Koi naya
  breakeven nahi (EURGBP pehle se breakeven par),
  koi close nahi.
- **#27 XAUUSD BUY S23 TEST:** entry **3705.06**, SL
  **3701.06**, TP **3713.06**, volume 100 (1 oz),
  $4/$8, order 335116341, position 311010152,
  MUSE-DAILY-20261215-27. cTrader M15 ne 3700.29
  tak dip karke 3700 zone se rejection dikhaya,
  H1/H4 up hain — 13:27–13:31 par chase keh kar
  skip hua tha, ab retest ho gaya, material change
  hai. TEST kyun ke upper wick bhi lambi hai, clean
  shift confirm nahi, fill 3705.06 par hua jis se
  SL 3701.06 level 3700 ke upar hai — doosra retest
  SL choo sakta hai, risk log hai. Gold skip nahi
  kiya.
- **NZDUSD BUY S13/S57 skip:** NZDUSD SELL 0.53468
  open hai, spot 0.53521, high 0.53542 toota nahi,
  M15 closes range mein hain — BUY hedge hota,
  shift confirm nahi, SELL idea dead nahi.
- Baaki 9 forex pairs par positions open hain,
  13:27–13:31 par judge ho chuke, naya setup nahi.
  Correlation log: gold BUY + 6 forex BUY open,
  4 SELL partially offset karte hain; filter
  cancelled hai, log kar diya.
- Verify: 11 positions khuli, sab SL/TP sahi, koi
  pending nahi. Balance **€1,156.24**, equity
  €1,156.07.

### 2026-12-15 13:35 PKT — Live watcher wake, 0 nayi trade

- Trigger: XAUUSD BUY S144 round_number_rejection
  (feed level 3720.0, feed 3725.4). cTrader par gold
  3704.58 tha — feed ka 3720 level yahan hai hi nahi,
  asal $50 round level 3700 hai aur usi rejection par
  13:34 par gold BUY #27 (S23 TEST, entry 3705.06,
  SL 3701.06, TP 3713.06) open ho chuki thi. Doosri
  BUY stacking hoti, material change nahi — skip.
- Management: EURGBP BUY +10.3 pips par pehle se
  breakeven par, baaki sab +6.7 ya neeche, koi naya
  breakeven/close nahi. 11 positions open, balance
  **€1,156.24**, equity €1,157.37.
- Lesson: gold feed level cTrader se ~$20 shift hota
  hai — trigger ko cTrader ke asal level se map karo.

## 2026-12-15 Live watcher wake (14:00 PKT) — 16 triggers, 0 nayi trade

- cTrader verify: session active, login 5944336 demo,
  balance **€1,152.27**, equity €1,150.43, 10 positions
  open, koi pending order nahi. Gold BUY #27 ab open
  nahi hai, final result deals/evening report mein
  confirm hoga.
- Management: EURGBP BUY +12.3 pips par pehle se
  breakeven par hai, koi naya breakeven ya close nahi.
  Baaki trades −8.2 se +2.7 pips ke darmiyan hain.
- Triggers skip: EURUSD SELL, GBPUSD SELL/BUY, AUDUSD
  SELL, USDCAD BUY, GBPJPY SELL, EURJPY SELL aur
  USDCHF BUY sab open positions ke khilaf hedge ya
  duplicate the; USDJPY SELL open SELL ki duplicate
  thi. Kisi open trade ka SL hit nahi hua aur idea
  dead confirm nahi hua, is liye stacking/hedge nahi
  liya.
- Gold XAUUSD spot 3699.58, M15 close 3699.30 — 3700
  ke neeche marginal break hai, retest rejection
  confirm nahi, is liye S144 SELL abhi nahi liya.
  Gold skip nahi kiya, fresh confirmation ka intezar
  hai.
- Lesson: har pair par position open ho to reversal
  triggers hedge/duplicate hote hain; faisla SL/TP
  ya material change par hoga, har trigger par nahi.

### 2026-12-15 14:28 PKT watcher — 3 trades (#28–#30 SELL TEST)

- Triggers: USDJPY BUY S69, USDCAD SELL S69, GBPJPY
  SELL S23, EURJPY SELL S23, XAUUSD SELL S23.
  Session active 5944336, balance €1,149.83, 7
  positions open, koi naya breakeven nahi (EURGBP
  pehle se breakeven par).
- **#28 GBPJPY SELL S23 TEST** entry 207.53, SL
  207.63, TP 207.33 (order 335125295, position
  311014507): 207.729 rejection zone ke neeche M15
  breakdown, purani BUY band ho chuki thi. TEST —
  entry pin level se ~20 pips neeche, SL retest
  zone mein hai.
- **#29 XAUUSD SELL S23/S144 TEST** entry 3697.93,
  SL 3701.93, TP 3689.93, volume 100 (order
  335125299, position 311014513): 3700 ka retest
  reject ho kar price neeche — 14:00 wali shart
  poori, material change. Feed gold ~$24 upar tha,
  faisla cTrader par hua.
- **#30 GBPUSD SELL S02 TEST** entry 1.28228, SL
  1.28328, TP 1.28028 (order 335125306, position
  311014517): glance setup, M15 break 1.28283 ke
  neeche, retest nahi hua is liye TEST.
- Skip: USDJPY BUY S69 (open SELL ke khilaf hedge,
  SL hit nahi), USDCAD SELL S69 (cTrader par M15
  upar, RSI cross confirm nahi, SL ke baad chase),
  EURJPY SELL S23 (open BUY ke khilaf hedge).
- Verify: 8 positions open, sab SL/TP sahi, koi
  pending nahi. Balance **€1,148.11**, equity
  €1,147.17. Correlation log: nayi teeno SELL ek
  hi GBP/JPY/gold weakness move hain, filter
  cancelled hai.

## Live watcher wake (14:31 PKT) — 12 triggers, 3 trades (#31 EURUSD, #32 EURJPY, #33 USDCAD TEST)

- Triggers (public feed): EURUSD SELL rsi50 S69;
  GBPUSD SELL macd S29/S71; AUDUSD SELL ema9_21
  S66/S54; USDCAD BUY macd S29/S71; EURJPY SELL
  ema9_21 S66/S54 + rsi50 S69 + rsi_divergence S28
  + m15_swing_break S02/S16 (level 173.681) +
  double_top_neckline S22; NZDUSD SELL rsi50 S69 +
  macd S29/S71 + m15_swing_break S02/S16
  (level 0.53513).
- cTrader verify: session active, login 5944336 demo,
  balance **€1,148.11**, equity €1,145.73, 8 positions
  open, koi pending order nahi.
- Management: koi naya breakeven nahi — EURGBP BUY
  +14.3 pips par pehle se breakeven par hai, baaki
  sab +0.7 pips ya negative the (NZDUSD +0.7,
  GBPUSD −0.7, GBPJPY −1.8, USDCHF −4.8, AUDUSD
  −5.8, USDJPY −7.3, gold −$2.17). Koi close nahi.

### Trades li gayeen — 3, sab TEST

| # | Strategy | Pair | Dir | Entry | SL | TP | Order / Position |
|---|----------|------|-----|-------|----|----|------------------|
| 31 | S69 TEST | EURUSD | SELL | 1.07330 | 1.07430 | 1.07130 | order 335125788, position 311014841, MUSE-DAILY-20261215-31 |
| 32 | S66/S69/S28 TEST | EURJPY | SELL | 173.700 | 173.800 | 173.500 | order 335125792, position 311014842, MUSE-DAILY-20261215-32 |
| 33 | S29/S71 TEST | USDCAD | BUY | 1.44298 | 1.44198 | 1.44498 | order 335125796, position 311014844, MUSE-DAILY-20261215-33 |

- **EURUSD SELL S69 TEST:** cTrader spot 1.07321,
  M15 closes 1.07436, 1.07389, 1.07371, 1.07303 —
  1.07451 high se lagatar girna, H1 bhi neeche.
  Purani EURUSD BUY band ho chuki thi, ye fresh
  direction hai. TEST kyun ke retest nahi hua,
  indicator signal hai. 0.01 lot, SL 10 / TP 20
  pips (relative 100/200), SL 1.07430 girne wale
  closes ke upar hai.
- **EURJPY SELL S66/S69/S28 TEST:** cTrader spot
  173.697, M15 closes 173.834, 173.760, 173.754,
  173.675, forming candle wapas 173.685–173.697 —
  neckline/swing level 173.681 ka retest zone hai,
  EMA cross + RSI50 + divergence teeno SELL keh
  rahe hain. 14:28 par ye SELL is liye skip hua
  tha ke EURJPY BUY open thi; woh band ho chuki
  hai, ye material change hai. Note: S02 break
  close 173.675 level se sirf ~0.6 pip neeche tha
  (marginal), is liye entry break par nahi,
  indicator confluence + neckline retest par li
  gayi. TEST kyun ke retest hold confirm nahi.
  0.01 lot, SL 10 / TP 20 pips (relative
  10000/20000), SL 173.800 level ke upar sahi taraf.
- **USDCAD BUY S29/S71 TEST:** cTrader spot
  1.44306, M15 closes 1.44193, 1.44211, 1.44287,
  1.44295, 1.44328 — lagatar upar, MACD flip up
  confirm. Purani USDCAD SELL band ho chuki thi,
  ye opposite fresh direction hai, chase re-entry
  nahi. TEST kyun ke retest nahi hua. 0.01 lot,
  SL 10 / TP 20 pips (relative 100/200), SL
  1.44198 broken level 1.44287 ke neeche sahi taraf.
- Correlation log: EURUSD/EURJPY/GBPUSD/GBPJPY/
  NZDUSD/USDCHF/USDJPY SELL aur gold SELL ek hi
  risk-off/USD-up move hain; USDCAD BUY, AUDUSD
  BUY aur EURGBP BUY partially offset karte hain.
  Filter cancelled hai, log kar diya.

### Baaki triggers skip — wajah ke saath

- **GBPUSD SELL S29/S71:** GBPUSD SELL #30 entry
  1.28228 pehle se open hai — duplicate/stacking.
- **AUDUSD SELL S66/S54:** AUDUSD BUY entry 0.64505
  open hai, spot 0.64447 (−5.8 pips), M15 close
  0.64432 — SELL hedge hota, BUY SL 0.64405 hit
  nahi hua. S54 waise bhi standalone entry nahi.
- **NZDUSD SELL S69/S29/S71/S02:** NZDUSD SELL entry
  0.53468 pehle se open hai, spot 0.53461 —
  duplicate/stacking.
- **Gold XAUUSD glance:** spot cTrader par 3700.10,
  gold SELL #29 entry 3697.93 open hai (−$2.17),
  price 3700 par wapas hai lekin SL 3701.93 hit
  nahi — naya setup nahi, manage sirf. Gold skip
  nahi kiya.
- Baaki pairs: USDJPY/USDCHF/GBPJPY SELL aur
  EURGBP BUY open hain, naya fresh setup nahi bana.

### Verify

- get_positions: 11 positions khuli (har pair par
  ek), sab ke SL/TP sahi, koi pending order nahi.
- Balance **€1,148.11**, equity €1,146.04, free
  margin €981.51.
- Lesson: ek hi pair par paanch triggers (EURJPY)
  ek hi setup hote hain — confluence entry ko
  mazboot karta hai, lekin paanch trades stacking
  hoti. Marginal S02 break ko indicator/retest
  entry se alag likhna zaroori hai.

## Live watcher wake (14:32 PKT) — 2 triggers, 0 nayi trade

- Triggers (public feed): AUDUSD SELL round_number_rejection
  S35 (level 0.645, feed 0.6446), NZDUSD SELL
  round_number_rejection S35 (level 0.535, feed 0.5347).
- cTrader verify: session active, login 5944336 demo,
  balance **€1,148.11**, equity €1,145.56, free margin
  €981.03, 11 positions open (har pair par ek), koi
  pending order nahi.
- Management: koi naya breakeven nahi — EURGBP BUY
  +14.8 pips par pehle se breakeven par hai, baaki sab
  +0.8 pips ya negative the (NZDUSD +0.8, USDCAD +0.1,
  EURUSD −0.6, EURJPY −1.7, GBPUSD −2.1, GBPJPY −3.3,
  USDCHF −4.4, AUDUSD −5.7, USDJPY −6.6, gold −$1.16).
  Koi idea dead confirm nahi, koi close nahi kiya.
- **AUDUSD SELL S35 skip — hedge, pehle skip ho chuka:**
  cTrader spot 0.64448, M15 closes 0.64576 se gir kar
  0.64432 tak — 0.645 round rejection asal hai, lekin
  AUDUSD BUY entry 0.64505 pehle se open hai aur SL
  0.64405 hit nahi hua. 14:31 wake par AUDUSD SELL isi
  wajah se skip hua tha; S35 usi girawat ki doosri
  nishani hai, material change nahi — SELL open BUY ke
  khilaf hedge hota. BUY band ho jaye to fresh SELL
  dobara judge hoga.
- **NZDUSD SELL S35 skip — duplicate:** cTrader spot
  0.53460, M15 closes 0.53536 se gir kar 0.53446 tak —
  0.535 rejection asal hai, lekin NZDUSD SELL entry
  0.53468 pehle se open hai. Ye usi idea ki
  confirmation hai, doosri SELL stacking hoti.
- Baaki 9 pairs glance (cTrader spot): sab par
  positions open hain aur 14:28/14:31 wakes par judge
  ho chuke the, material change nahi. Gold XAUUSD
  SELL 3697.93 open hai, spot 3699.09, SL 3701.93 hit
  nahi — gold skip nahi kiya, naya setup nahi bana.
- Verify: get_positions 11 positions, sab ke SL/TP
  sahi, koi pending order nahi. Balance **€1,148.11**.
- Lesson: round-number rejection confirm hona kaafi
  nahi — usi pair par open trade ho to woh setup
  nahi, hedge ya duplicate hai.

## 2026-12-15 16:58 PKT — Live watcher, 6 trades (#34–#39 TEST)

Balance €1,137.89, login 5944336 demo, 3 positions open theen
(EURGBP BUY breakeven par, NZDUSD SELL, USDCAD BUY), koi naya
breakeven nahi. 9 triggers mein se 6 trades li gayeen, sab TEST:
#34 EURUSD SELL S29/S71 entry 1.07317 SL 1.07417 TP 1.07117;
#35 USDJPY BUY S02/S16 entry 161.939 SL 161.839 TP 162.139
(swing break 161.914, SL level ke neeche sahi taraf);
#36 GBPJPY SELL S29/S71+S23 entry 207.580 SL 207.680 TP 207.380
(macd+pin ek hi trade, entry pin level se ~16 pips neeche,
SL retest zone mein — risk log);
#37 EURJPY SELL S69 entry 173.787 SL 173.887 TP 173.587
(BUY fvg skip, momentum neeche);
#38 GBPUSD SELL S02 glance entry 1.28183 SL 1.28283 TP 1.27983;
#39 XAUUSD BUY S31/S56 entry 3696.82 SL 3692.82 TP 3704.82
(feed 3719 cTrader se ~$21 off tha, entry cTrader ke 3692.68
bounce par li, gold skip nahi kiya).
Skip: USDCAD BUY pin (BUY pehle se open, duplicate), EURGBP
SELL engulfing (BUY breakeven par open, hedge), EURJPY BUY fvg.
Correlation: EUR/GBP SELLs ek hi weakness move hain, log kar
diya, filter cancelled hai. Verify: 9 positions open, sab
SL/TP sahi, balance €1,137.89, equity €1,139.19.

Afternoon scan 15 Dec 16:58 PKT: 11 pairs H4/H1/M15/M5 scan,
balance €1,137.89. Watcher ne usi minute #34–#39 (6 TEST)
laga diye the; scan ki orders ke clientOrderId takra gaye,
koi duplicate position nahi bani, kul 9 positions open,
sab SL/TP sahi. EURGBP breakeven par, USDCAD/NZDUSD +10
pips par nahi — koi naya breakeven ya close nahi. Scan se
0 nayi trade, wajah journal 2026-12-15.md mein hai.

## 2026-12-15 17:00 PKT — Live watcher, 9 triggers, 0 nayi trade

Balance €1,137.89, login 5944336 demo, 9 positions open
(16:58 wali #34–#39 + EURGBP BUY breakeven par, NZDUSD SELL,
USDCAD BUY). Koi naya breakeven nahi (EURGBP +17.3 pehle se
breakeven par, USDCAD +8.4, baaki +10 se neeche), koi close
nahi. Sab triggers skip: EURUSD SELL S66/S54, GBPUSD SELL
S23, EURJPY SELL S23, NZDUSD SELL S69 aur EURGBP BUY
S08/S15+S22 same-direction open trades ke duplicate/
confirmation the (EURGBP spot 0.83718 TP ke qareeb tha);
USDJPY SELL S31/S56, USDCAD SELL S23 aur XAUUSD SELL
S66/S54 open BUY trades ke khilaf hedge the, ideas dead
nahi theen. Gold cTrader spot 3697.61 feed ke 3718.1 se
~$20 neeche tha, M15 bounce upar tha — gold skip nahi
kiya, hedge nahi liya. Glance: AUDUSD flat range, USDCHF
din ke high 0.86878 ke neeche, break confirm nahi. Verify:
9 positions, sab SL/TP sahi, koi pending nahi.

## 2026-12-15 17:01 PKT — Live watcher, 1 trigger, 0 nayi trade

Balance €1,137.89, equity €1,141.30, login 5944336 demo,
9 positions open, koi pending nahi. Koi naya breakeven
nahi (EURGBP BUY +18.7 pips pehle se breakeven par,
USDCAD BUY +8.6, baaki +10 se neeche), koi close nahi.
Trigger GBPUSD SELL m15_swing_break S02/S16 (level
1.28202) cTrader par confirm hua — spot 1.28133, M15
closes lagatar neeche — lekin GBPUSD SELL #38 entry
1.28183 (16:58 S02 TEST) pehle se open hai aur 17:00
par bhi yahi skip hua tha; ye usi move ki continuation
hai, material change nahi, doosri SELL stacking hoti.
Glance: AUDUSD flat range, USDCHF din ke high 0.86878
ke neeche (17:00 par judge ho chuka), gold BUY #39
3696.82 open, spot 3697.64 bounce jaari — gold skip
nahi kiya. Verify: 9 positions, sab SL/TP sahi.

## 2026-12-15 Live watcher wake (17:02 PKT) — NZDUSD macd skip, 2 breakeven, 1 nayi trade #40

- Trigger: NZDUSD SELL macd_flip S29/S71 (feed 0.535).
  cTrader: session active, login 5944336 demo, balance
  €1,137.89, 9 positions open.
- Breakeven: USDCAD BUY 1.44298 (+11.3 pips, spot
  1.44411) SL 1.44298, TP 1.44498; USDJPY BUY #35
  161.939 (+10.4 pips, spot 162.043) SL 161.939, TP
  162.139. EURGBP pehle se breakeven par.
- NZDUSD SELL S29/S71 skip — duplicate: spot 0.53471,
  M15 0.53521 se 0.53473 tak gira, lekin NZDUSD SELL
  entry 0.53468 pehle se open hai.
- USDCHF BUY S02 TEST #40 (glance): M15 close 0.86889
  ne swing high 0.86871 / din ka high 0.86878 break
  kiya, entry 0.86890, SL 0.86790, TP 0.87090, order
  335153659, position 311037182,
  MUSE-DAILY-20261215-40. TEST kyun ke retest nahi.
- AUDUSD range mein, gold BUY #39 open (spot 3697.90),
  GBPJPY SELL #36 isi darmiyan band ho gayi. Verify:
  9 positions, koi pending nahi, balance **€1,137.18**,
  equity €1,140.55.

### 2026-12-15 17:05 PKT watcher — gold S24 duplicate, GBPJPY #41

- Trigger XAUUSD BUY morning_star S24 (feed 3719.5);
  cTrader gold 3698.76 (feed ~$20.7 off). Bounce asal
  tha lekin XAUUSD BUY #39 entry 3696.82 pehle se open
  hai — morning star usi ki confirmation, duplicate
  skip. Koi naya breakeven nahi (EURGBP/USDCAD/USDJPY
  pehle se breakeven par).
- **#41 GBPJPY BUY S08 TEST (glance):** M5 bullish
  engulfing low 207.539 se bounce par, entry 207.701,
  SL 207.601, TP 207.901, order 335154536, position
  311038023. TEST kyun ke H1 neeche hai, retest nahi.
- AUDUSD 0.64397 range low 0.64403 se ~0.6 pip neeche
  — marginal break, skip. Balance **€1,137.18**,
  equity €1,140.21, 10 positions open.

### 2026-12-15 17:06 PKT watcher — 0 nayi trade
GBPUSD SELL asia_break S03/S18 skip: SELL #38 entry
1.28183 open hai aur cTrader spot 1.28168 level
1.28161 ke upar / M15 close sirf ~0.4 pip neeche —
duplicate + marginal. USDCAD SELL engulfing S08/S15
skip: BUY 1.44298 breakeven par open hai, cTrader
M15 1.44426 tak upar, bearish engulfing confirm
nahi — hedge hoti. AUDUSD 0.64398 range low se sirf
~0.5 pip neeche, marginal. Koi naya breakeven nahi,
10 positions open, balance €1,137.18.

## 2026-12-15 Live watcher wake (18:02 PKT) — 15 triggers, 1 breakeven, 2 nayi trades #42–#43

- cTrader verify: session active, login 5944336 demo,
  balance **€1,142.66**, equity €1,144.13. Gold feed
  3731.5 tha, cTrader spot 3706.34 — faisla cTrader
  par hua.
- **Breakeven:** GBPJPY BUY #41 entry 207.701 (+15.0
  pips) — SL 207.701, TP 207.901 resend. EURGBP aur
  USDJPY BUY pehle se breakeven par hain.
- **USDCAD SELL S31/S56 TEST (#42):** M15 high 1.44462
  rejection, shift down confirm. Entry 1.44324, SL
  1.44424, TP 1.44124, order 335163981, position
  311045940, MUSE-DAILY-20261215-42. TEST: retest
  nahi hua.
- **XAUUSD BUY S29/S71+S30 TEST (#43):** cTrader M15/H1
  momentum up confirm (closes 3706.10/3705.55), nayi
  family, gold #39 TP ke baad fresh continuation.
  Entry 3708.72, SL 3704.72, TP 3716.72 ($4/$8),
  volume 100, order 335163992, position 311045944,
  MUSE-DAILY-20261215-43. TEST: retest nahi hua.
- Skip: EURUSD/USDCHF/NZDUSD/GBPJPY triggers open
  trades ke duplicate; USDJPY teeno BUY triggers open
  BUY ki confirmation; EURGBP SELL hedge aur BUY
  duplicate; AUDUSD S35 range mein, 0.6450 rejection
  confirm nahi; EURJPY S49 sweep cTrader par confirm
  nahi, price naye highs (173.954) bana raha tha;
  GBPUSD glance choppy, fresh setup nahi.
- Verify: 8 positions open, sab SL/TP sahi, koi
  pending order nahi. Balance **€1,142.66**.
- Lesson: asal naye setup wohi the jahan purani trade
  band ho chuki thi aur cTrader par fresh shift
  confirm hua; feed sweep (EURJPY) cTrader par
  breakout nikla.

## 2026-12-15 18:07 PKT — Live watcher: gold S23 pin bar skip

- Trigger: XAUUSD SELL pin_bar S23, feed level 3731.70,
  feed price 3728.1. cTrader spot 3707.60 tha (feed se
  ~$20.5 neeche, level din ke high 3711.85 se bhi upar).
- cTrader M15 aakhri candle (open 3705.62, high 3709.89,
  low 3701.70, close 3707.94) bullish rejection hai,
  bearish pin bar confirm nahi; H1 closes upar hain.
  XAUUSD BUY #43 entry 3708.72 pehle se open hai, SELL
  hedge hoti — is liye skip. Gold skip nahi kiya.
- Management: koi naya breakeven nahi (EURGBP/USDJPY/
  GBPJPY pehle se breakeven par); baaki pairs par fresh
  setup nahi bana. 8 positions open, balance **€1,142.66**.

## 2026-12-15 18:08 PKT — Live watcher wake, gold S31/S56 skip, 0 nayi trade

- Trigger: XAUUSD SELL bb_mean_reversion S31/S56,
  feed level 3729.33, feed 3728.5. cTrader par gold
  3708.82 tha (feed se ~$19.7 neeche, level din ke
  high 3711.85 se upar), M15/H1 momentum upar tha —
  neeche ka shift confirm nahi hua. XAUUSD BUY #43
  entry 3708.72 pehle se open hai, SELL hedge hoti,
  aur ye soorat 18:07 par judge ho chuki thi,
  material change nahi. Is liye skip.
- Management: koi naya breakeven/close nahi; EURGBP,
  USDJPY, GBPJPY BUY pehle se breakeven par hain.
  Baaki pairs mein AUDUSD/GBPUSD range mein choppy,
  EURJPY ka break close se confirm nahi; 7 pairs par
  positions open hain.
- Verify: 8 positions, sab SL/TP sahi, koi pending
  order nahi. Balance **€1,142.66**, equity €1,143.14.

## 2026-12-15 18:23 PKT — Live watcher wake, 12 triggers, 0 nayi trade

- Triggers: AUDUSD BUY S69/S29/S71/S08/S15/S02/S16,
  USDCAD SELL S69/S29/S71, EURJPY BUY S02/S16, USDCHF
  SELL S08/S15, NZDUSD BUY S26/S22/S35, XAUUSD BUY
  S08/S15 (feed 3731.6, cTrader 3708.72).
- cTrader verify: session active login 5944336 demo,
  balance **€1,142.66**, equity €1,143.27, 8 positions
  open. Koi naya breakeven/close nahi (EURGBP, USDJPY,
  GBPJPY BUY pehle se breakeven par).
- Skip wajah: AUDUSD spot 0.64424 swing level 0.64458
  ke neeche, M15 highs 0.64459 do baar reject, range
  choppy — break/engulfing confirm nahi, pehle judge
  ho chuki soorat. EURJPY M15 close 173.954 ne prior
  high sirf 1 pip toda phir price 173.904 par wapas
  andar — marginal break fail, retest hold nahi.
  USDCAD SELL aur gold BUY open trades (#42, #43) ke
  duplicate; USDCHF SELL aur NZDUSD BUY open trades
  ke khilaf hedge, NZDUSD neckline 0.53530 bhi close
  se nahi tooti. GBPUSD glance choppy, fresh setup
  nahi.
- Lesson: triggers ki tadaad confirmation nahi — level
  ke upar close hi confirmation hai.

## 2026-12-15 18:23 PKT — New York scan, 2 nayi trades #44–#45

- cTrader verify: session active login 5944336 demo,
  balance **€1,142.66**, 8 positions open scan start
  par. Management: koi naya breakeven/close nahi —
  EURGBP, USDJPY, GBPJPY BUY pehle se breakeven par
  hain, USDCAD SELL sab se qareeb +7.9 pips tha,
  baaki +10 se neeche, koi idea dead nahi. Tuesday
  hai, Friday close-out nahi.
- **#44 GBPUSD SELL S08/S15 TEST:** entry 1.28225,
  SL 1.28325, TP 1.28025, order 335168883, position
  311048463, MUSE-DAILY-20261215-44. H4/H1 down,
  bounce 1.28295 par reject, M15 bearish engulfing
  aur M5 closes neeche. TEST: clean retest nahi,
  TP din ke low 1.28131 se neeche hai.
- **#45 EURJPY SELL S08/S15 TEST:** entry 173.892,
  SL 173.992, TP 173.692, order 335168906, position
  311048480, MUSE-DAILY-20261215-45. 173.958 par
  teen baar rejection ke baad M5/M15 bearish
  engulfing, price 173.918 ke neeche shift. TEST:
  H1/H4 up ke khilaf counter-trend fade hai.
- Baaki pairs: AUDUSD range 0.64373–0.64459 mein
  choppy, fresh setup nahi; 8 pairs par positions
  open hain, duplicate/hedge nahi liya; gold BUY
  #43 open hai, gold skip nahi kiya.
- Verify: 10 positions open, sab SL/TP sahi, koi
  pending order nahi. Balance **€1,142.66**, equity
  €1,141.99.

## 2026-12-15 Live watcher wake (18:26 PKT) — GBPUSD FVG BUY skip, 0 nayi trade

- Trigger: GBPUSD BUY fvg_return S13/S57, level 1.28201,
  feed price 1.2822. cTrader spot 1.28224, session active
  login 5944336 demo, balance **€1,142.66**, equity
  €1,143.36, 10 positions open, koi pending nahi.
- Management: koi naya breakeven nahi (EURGBP/USDJPY/
  GBPJPY pehle se breakeven par; USDCAD SELL +9.3 pips,
  +10 abhi nahi), koi close nahi.
- GBPUSD BUY skip: FVG fill ke baad upar ka market shift
  cTrader par bana hi nahi — H4/H1 down, M15/M5 closes
  lagatar neeche (M5 1.28270 se 1.28220 tak), aur GBPUSD
  SELL #44 entry 1.28225 pehle se open hai, BUY hedge
  hoti. AUDUSD glance: range 0.64373-0.64459 mein
  choppy, fresh setup nahi; baaki 10 pairs par positions
  open hain, gold BUY #43 bhi.
- Lesson: FVG return sirf gap mein wapas aana hai, S13
  ki shart us ke baad ka shift hai — woh confirm na ho
  to trade nahi, khaas kar open opposite trade ke khilaf.

## 2026-12-15 Live watcher wake (19:28 PKT) — 3 nayi TEST trades #46–#48

- 18 triggers aaye; cTrader (login 5944336 demo) par
  verify ke baad 3 TEST trades li gayin: #46 AUDUSD BUY
  S31/S56+S49 entry 0.64456, SL 0.64356, TP 0.64656;
  #47 NZDUSD BUY S13/S57 entry 0.53529, SL 0.53429,
  TP 0.53729; #48 XAUUSD BUY S55/S70 entry 3686.97,
  SL 3682.97, TP 3694.97 (volume 100, $4/$8). Sab TEST:
  AUDUSD H1 down/range top ke qareeb, NZDUSD choppy,
  gold H1 downtrend ke khilaf bounce. Gold feed 3702.3
  tha, cTrader ~3686 — faisla cTrader par hua.
- Skip: EURUSD/GBPJPY SELL cTrader par confirm nahi
  (price upar gaya); GBPUSD/USDJPY/USDCHF duplicate ya
  hedge; EURJPY Asia break 20-pip limit se bahar
  (~23 pips past); EURGBP/USDCAD break wrong-side SL.
  USDJPY BUY pehle se breakeven par hai, naya breakeven
  move nahi. GBPUSD SELL #44 verify ke dauran SL par
  band ho gayi.
- Verify: 5 positions open, sab SL/TP sahi, koi pending
  order nahi. Balance **€1,137.52**, equity €1,137.09.

### 2026-12-15 19:30 PKT watcher — 5 TEST trades #49–#53

- 18 triggers, cTrader verify login 5944336 demo, balance
  €1,136.37, 4 positions pehle se open (USDJPY breakeven par).
  Koi naya breakeven/close nahi.
- #49 EURUSD BUY S22+S69/S29 TEST entry 1.07505 SL 1.07405
  TP 1.07705; #50 GBPUSD BUY S08/S15+S29/S71 TEST 1.28337 /
  1.28237 / 1.28537; #51 USDCAD SELL S26 TEST 1.44072 /
  1.44172 / 1.43872; #52 GBPJPY BUY S02/S16+S69 TEST 207.922 /
  207.822 / 208.122; #53 USDCHF SELL S24+S05/S19 TEST 0.86797 /
  0.86897 / 0.86597. Sab 0.01 lot, SL 10 / TP 20 pips, TEST
  kyun ke clean retest nahi hua.
- Skip: USDJPY/XAUUSD duplicate (trades open), NZDUSD SELL
  open BUY ke khilaf hedge, EURJPY break 20-pip limit se
  bahar, EURGBP wrong-side SL. Gold feed cTrader se ~$18
  upar tha, feed se trade nahi kiya.
- Verify: 9 positions open, sab SL/TP sahi, balance
  **€1,136.37**, equity €1,133.83.

## 2026-12-15 19:31 PKT watcher — NZDUSD duplicate skip, EURGBP BUY #54 TEST

- Trigger NZDUSD BUY S69 RSI50 + S24 morning star tha,
  lekin NZDUSD BUY #47 entry 0.53529 pehle se open
  thi — wohi bounce, duplicate skip. cTrader spot
  0.53581, bounce confirm tha magar naya setup nahi.
- Management: koi naya breakeven nahi, koi trade
  +10 pips par nahi thi; USDJPY pehle se breakeven
  par hai. Koi close nahi.
- Glance se EURGBP BUY #54 S02/S16 TEST li gayi:
  H1 high 0.83750 break hold hua, entry 0.83805,
  SL 0.83705, TP 0.84005, 0.01 lot, order 335194824,
  position 311069161. TEST: clean retest nahi, entry
  din ke high par hai. EURJPY ~21 pips past level
  tha — 20-pip limit se bahar, skip.
- Verify: 10 positions open, sab SL/TP sahi, koi
  pending order nahi. Balance **€1,136.37**,
  equity €1,139.56.

## 2026-12-15 19:32 PKT watcher — EURUSD/XAUUSD duplicate skip

EURUSD BUY Asia break S03/S18 (level 1.07481, cTrader
1.07537) aur XAUUSD BUY morning star S24 (feed 3707.1,
cTrader 3687.46 — feed ~$20 upar) dono skip hue: EURUSD
BUY #49 entry 1.07505 aur gold BUY #48 entry 3686.97
usi bounce par pehle se open hain, ye triggers unhi ki
doosri nishaniyan theen. Koi naya breakeven nahi (koi
trade +10 pips par nahi), koi close nahi. EURJPY
wrong-side SL ki wajah se aur GBPJPY #52 ke SL ke baad
fresh level na hone par skip raha. 9 positions open,
balance **€1,135.68**, equity €1,135.62.

### 2026-12-15 Live watcher wake (19:33 PKT) — 0 nayi trade
- Triggers: USDCHF BUY fvg_return S13/S57 (level 0.86771),
  NZDUSD BUY asia_break S03/S18 (level 0.53550).
- cTrader (login 5944336): balance €1,135.68, equity
  €1,132.64, 9 positions open, koi naya breakeven nahi.
- USDCHF BUY skip: M15 closes neeche hain, FVG ke baad
  upar shift nahi bana, aur USDCHF SELL #53 entry
  0.86797 pehle se open hai — BUY hedge hoti.
- NZDUSD BUY skip: cTrader spot 0.53543 Asia level
  0.53550 ke neeche hai, break hold nahi hua, aur
  NZDUSD BUY #47 entry 0.53529 pehle se open hai —
  duplicate.
- Baaki glance: EURJPY wrong-side SL par skip, retest
  wait; GBPJPY fresh level nahi, chase nahi; gold BUY
  #48 open hai, duplicate nahi liya. Balance €1,135.68.

## 2026-12-15 live watcher wake (19:34 PKT) — USDJPY FVG duplicate skip, 0 nayi trade

- Trigger: USDJPY BUY fvg_return S13/S57, level 161.977,
  feed price 162.005.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,131.68**, equity €1,129.95, 8 positions
  open, koi pending order nahi. Gold BUY #48 (entry
  3686.97, SL 3682.97) SL par band ho chuki hai — M5
  low 3680.33, balance €1,135.68 se €1,131.68.
- Management: koi naya breakeven nahi (koi trade +10
  pips par nahi, USDJPY pehle se breakeven par), koi
  close nahi.
- **USDJPY BUY S13/S57 skip — duplicate + shift nahi:**
  spot 162.004, M15 162.138 high se gir kar 161.980
  close, M5 closes neeche — FVG level par wapas aane
  ke baad upar ka shift bana nahi, jo S13 ki shart hai.
  USDJPY BUY entry 161.939 (S02/S16 TEST, breakeven)
  pehle se open bhi hai.
- Glance: EURJPY 174.122 Asia level 173.961 se ~16 pips
  past, wrong-side SL aur high se rejection — skip.
  GBPJPY 207.784 par #52 ke SL ke baad fresh level
  nahi — chase nahi. Gold 3681.13 par #48 ke SL ke
  baad M5 neeche, shift nahi, fresh level nahi — chase
  re-entry nahi li, gold skip nahi kiya.
- Correlation log: EURUSD/GBPUSD/AUDUSD/NZDUSD/EURGBP/
  USDJPY BUY aur USDCAD/USDCHF SELL sab USD-short
  exposure hain. Filter cancelled hai, sirf log kiya.
- Verify: 8 positions, sab SL/TP sahi, balance
  **€1,131.68**.
- Lesson: FVG return akela setup nahi — shift chahiye;
  yahan rejection aaya aur open trade pehle se usi
  idea par thi.

## Live watcher wake (20:55 PKT) — 21 triggers, 3 nayi TEST trades #55–#57

- Triggers (public feed): EURUSD BUY H1 BOS S16 + FVG S13/S57;
  GBPUSD SELL BB S31/S56; USDJPY SELL RSI divergence S28;
  USDCAD BUY BB S31/S56 + pin S23 + round number S35 aur SELL
  H1 BOS S16; GBPJPY SELL RSI divergence S28 + BB S31/S56 aur
  BUY pin S23; EURJPY BUY pin S23 + H1 BOS S16; USDCHF SELL
  BB S31/S56; NZDUSD BUY H1 BOS S16; EURGBP SELL sweep
  S01/S04 + MACD S29/S71 + BB S31/S56 + pin S23; XAUUSD SELL
  EMA20/50 S26 + BUY pin S23 (feed 3714.3).
- cTrader verify: session active, login 5944336 demo, balance
  **€1,127.02**, equity €1,127.06 start par, 3 positions open
  (NZDUSD BUY #47 0.53529, EURUSD BUY #49 1.07505, USDCAD
  SELL #51 1.44072), koi pending order nahi. Management: koi
  trade +10 pips par nahi thi (NZDUSD ~+4, USDCAD ~+1,
  EURUSD ~−1), is liye koi naya breakeven nahi, koi idea dead
  nahi, koi close nahi. Gold feed cTrader ~3701.5 se ~$13
  upar tha — gold feed se trade nahi kiya.

### Trades li gayin — 3, sab TEST, 0.01 lot, SL 10 / TP 20 pips

| # | Strategy | Pair | Dir | Entry | SL | TP | Order / Position |
|---|----------|------|-----|-------|----|----|------------------|
| 55 | S28 TEST | USDJPY | SELL | 161.981 | 162.081 | 161.781 | order 335223757, position 311083213, MUSE-DAILY-20261215-55 |
| 56 | S02/S16 TEST | GBPJPY | BUY | 208.034 | 207.934 | 208.234 | order 335223765, position 311083219, MUSE-DAILY-20261215-56 |
| 57 | S31/S56 TEST | USDCHF | SELL | 0.86825 | 0.86925 | 0.86625 | order 335223773, position 311083222, MUSE-DAILY-20261215-57 |

- **USDJPY SELL TEST:** 162.138 high se M15 closes 162.017 se
  161.933/161.921 tak neeche aaye — divergence ke baad shift
  down asal hai, SL 162.081 divergence high ke neeche sahi
  taraf hai. TEST: clean retest nahi, H1 abhi flat hai.
- **GBPJPY BUY TEST:** M15 close 208.011 ne purana H1 high
  207.994 toda, entry level se ~4 pips past (20-pip limit ke
  andar), SL 207.934 level ke neeche sahi taraf hai. #52 ke
  SL ke baad ye fresh level hai, chase re-entry nahi. SELL
  divergence/BB triggers ke khilaf koi shift down nahi tha,
  is liye woh nahi liye. TEST: clean retest nahi, entry din
  ke high par hai.
- **USDCHF SELL TEST:** 0.86941 high / band level 0.86921 se
  M15 close 0.86868 aur M5 closes neeche — band rejection ke
  baad shift back asal hai, SL 0.86925 level ke upar hai.
  TEST: clean retest nahi, H1 abhi upar ki taraf hai.
- Correlation log: EURUSD/NZDUSD/GBPJPY BUY ek taraf,
  USDCAD/USDCHF/USDJPY SELL bhi USD-short hain — exposure
  kai guna hai. Filter cancelled hai, sirf log kiya.

### Baaki triggers skip — wajah ke saath

- **EURUSD BUY S16 + S13/S57:** EURUSD BUY #49 entry 1.07505
  usi bounce par pehle se open hai — duplicate.
- **GBPUSD SELL S31/S56:** price 1.28418 din ke high ke
  qareeb hai aur M15/M5 closes lagatar upar hain — band tag
  ke baad shift back bana hi nahi, jo S31 ki asal shart hai.
- **USDCAD saaray triggers:** USDCAD SELL #51 entry 1.44072
  open hai — BUY triggers hedge hotay, SELL BOS duplicate.
- **EURJPY BUY S23 + S16:** price 174.122 BOS level 173.960
  se ~16 pips past hai, 10-pip SL level ke upar parta
  (wrong-side SL) — skip, retest wait. Din bhar yahi judge
  hua, material change nahi.
- **NZDUSD BUY S16:** NZDUSD BUY #47 entry 0.53529 pehle se
  open hai — duplicate.
- **EURGBP SELL S01/S04 + S29/S71 + S31/S56 + S23:** shift
  down asal hai (0.83825 high se 0.83708), lekin entry par
  10-pip SL 0.83718 sweep level 0.83724 ke neeche parta —
  normal retest SL ko hit karti (wrong-side SL). Skip,
  retest par clean entry ka wait.
- **XAUUSD SELL S26 + BUY S23:** feed 3714.3 cTrader ~3701.5
  se ~$13 upar tha. cTrader par M15 3692.68 se 3701.12 tak
  tez upar hai — EMA cross down confirm nahi hua, aur BUY
  pin ka level 3705 cTrader par break/retest nahi hua, entry
  $8+ ki candle ke beech chase hoti. Gold skip nahi kiya,
  fresh level/retest ka wait hai.
- Baaki pair glance: AUDUSD 0.64422 par M5 bounce hai lekin
  koi level break/shift confirm nahi — setup nahi bana.

### Verify

- get_positions: 6 positions khuli (3 purani + 3 nayi), sab
  ke SL/TP sahi (5-digit 100/200, JPY 10000/20000 relative
  units), koi pending order nahi.
- Balance **€1,127.02**, equity €1,126.40, free margin
  €1,034.35.
- Lesson: 21 triggers mein asal naye setups 3 bane — aik
  pair ke kai triggers aik hi idea hote hain, aur jahan
  shift ya sahi-side SL nahi tha (GBPUSD, EURGBP, EURJPY,
  gold) wahan trigger akela trade nahi bana.

## Evening scan Tue 15 Dec 2026 (20:55 PKT schedule) — management + backstop, 0 nayi trade scan se

- Session active, login 5944336 demo, balance
  **€1,127.02**, equity €1,126.08, 6 positions open
  (#47 NZDUSD BUY, #49 EURUSD BUY, #51 USDCAD SELL,
  #55 USDJPY SELL, #56 GBPJPY BUY, #57 USDCHF SELL),
  koi pending order nahi. Aaj #57 tak trades huin,
  agli clientOrderId -58 hogi.
- Saari 11 pairs gold samet H4/H1/M15/M5 par scan
  huin. Koi trade +10 pips par nahi thi, is liye
  breakeven move nahi hua, koi close nahi.
- Scan se nayi trade nahi bani: 20:55 watcher wake
  ne isi waqt #55–#57 le liye aur baaki setups
  (EURJPY/EURGBP wrong-side SL, gold chase, GBPUSD
  shift nahi, AUDUSD confirm nahi, EURUSD/NZDUSD/
  USDCAD duplicate) judge kar diye — anti-duplicate
  rule se scan ne wohi setups dobara nahi liye.
  Gold scan ke doran 3701 se 3697.76 wapas aaya,
  chase skip sahi raha.

## 2026-12-15 20:57 PKT — Live watcher: GBPJPY Asia break skip, 0 nayi trade

- Trigger: GBPJPY BUY asia_break S03/S18, level
  208.013, feed 208.043. cTrader: session active,
  login 5944336 demo, balance **€1,127.02**, equity
  €1,126.10, 6 positions open.
- Management: koi trade +10 pips par nahi (NZDUSD
  +2.6, baaki minus), koi breakeven/close nahi.
- **Skip — duplicate + break hold nahi:** GBPJPY BUY
  #56 entry 208.034 (S02/S16 TEST, 20:55 wake) usi
  break par open hai. cTrader spot 208.000 Asia level
  208.013 ke neeche, M15 close 207.998, high 208.049
  se rejection — feed ka break confirm nahi hua.
- Glance: GBPUSD/AUDUSD par setup nahi, EURJPY/EURGBP
  wrong-side SL, gold 3697.66 par fresh level nahi.
  Correlation log kiya, filter cancelled hai.
- Lesson: aik hi GBPJPY move do strategy naamon se
  trigger hua — duplicate skip sahi hai.

### 2026-12-15 20:59 PKT — Live watcher: EURJPY BUY S13/S57 TEST #58

- Trigger EURJPY BUY fvg_return, FVG level 174.066.
  cTrader par H4/H1 upar, M15 impulse 174.236 ke
  baad pullback FVG mein aaya, higher lows aur
  M5/M15 shift up confirm hua. Din bhar 174.12+
  par wrong-side SL se skip hota raha; pullback
  ke baad SL level ke sahi side par hai — material
  change. TEST trade li: entry **174.041**,
  SL **173.941**, TP **174.241**, 0.01 lot,
  order 335225173, position 311083834,
  MUSE-DAILY-20261215-58.
- Management: koi trade +10 pips par nahi, koi
  breakeven/close nahi. Baaki pairs: 6 par
  positions open (duplicate), GBPUSD high par
  shift nahi, AUDUSD break confirm nahi, EURGBP
  judged, gold 3697.17 par fresh level nahi —
  chase nahi li. Correlation log kiya, filter
  cancelled hai.
- Balance **€1,127.02**, equity €1,126.34,
  7 positions open, koi pending order nahi.

## 2026-12-15 Live watcher wake (21:00 PKT) — 2 nayi TEST trades #59–#60

20 triggers aaye. cTrader (login 5944336 demo, balance
**€1,127.02**) par verify karke 2 nayi TEST trades li gayin,
0.01 lot, SL 10 / TP 20 pips: **#59 AUDUSD BUY 0.64422**
(S01/S04+S69 TEST, SL 0.64322, TP 0.64622, order 335225917,
position 311084055) — 0.64314 sweep ke baad M15 shift up;
**#60 EURGBP SELL 0.83699** (S69 TEST, SL 0.83799, TP
0.83499, order 335225927, position 311084060) — 0.83825
rejection ke baad shift down, SL ab recent highs se oopar
hai (material change). Baaki triggers open trades (#47,
#51, #55–#58) ke duplicate/hedge thay; gold feed 3721.4
cTrader 3695.38 se ~$26 oopar tha, cross confirm nahi hua,
chase nahi li. Koi trade +10 pips par nahi thi, koi
breakeven move nahi. Verify: 9 positions open, sab SL/TP
sahi, balance **€1,127.02**, equity €1,125.76.

## 2026-12-15 Live watcher wake (21:01 PKT) — EURUSD SELL FVG skip, 0 nayi trade

Trigger EURUSD SELL fvg_return S13/S57, FVG level
1.07533, feed price 1.07530. cTrader verify: session
active, login 5944336 demo, balance **€1,126.32**
(GBPJPY BUY #56 band ho chuka, balance €0.70 kam),
equity €1,124.95, 8 positions open, koi pending order
nahi. Koi trade +10 pips par nahi thi, koi breakeven
move ya close nahi. EURUSD SELL skip: EURUSD BUY #49
entry 1.07505 pehle se open hai aur idea dead nahi
(spot 1.07481) — SELL hedge hota; upar se price FVG
level se ~5 pips neeche nikal chuka hai aur M5 closes
mixed hain, bearish shift confirm nahi bana. Baaki
glance: GBPUSD 1.28389 din ke high ke qareeb, shift
back nahi; GBPJPY 207.946 par rejection hai lekin
SELL ka 10-pip SL sweep high 208.049 par parta
(wrong-side SL) — retest wait; gold 3696.75 range ke
beech mein, fresh level nahi, chase nahi li. Verify:
8 positions, sab SL/TP sahi, balance **€1,126.32**.
Lesson: FVG return tab hi trade hai jab shift confirm
ho aur opposite trade open na ho — warna hedge hai.

## 2026-12-15 21:06 PKT watcher — USDCAD SELL retest duplicate skip

- Trigger USDCAD SELL retest S06/S18 level 1.44160.
  cTrader: login 5944336 demo, balance €1,126.32,
  equity €1,125.04, 8 positions open. Koi trade
  +10 pips par nahi, koi breakeven/close nahi.
- Skip wajah: USDCAD SELL #51 entry 1.44072
  (SL 1.44172, TP 1.43872) pehle se open hai; price
  level chhoo kar 1.44132 par wapas aaya, lekin ye
  open trade ke SL ke qareeb hai — duplicate, nayi
  trade nahi. GBPUSD high ke qareeb shift back
  nahi, GBPJPY idea pehle judge ho chuka material
  change nahi, gold 3696.27 range ke beech mein
  fresh level nahi. 0 nayi trade.

## 2026-12-15 Evening report — din ka final hisaab

- cTrader login 5944336 demo verify. Balance
  **€1,126.06**, equity €1,127.76, 6 positions open,
  koi pending order nahi. Report run mein nayi
  trade nahi li.
- Aaj 60 nayi trades khuli (sab TEST). 54 band:
  5 jeet, 43 SL, 6 breakeven, net **−€34.07**.
  Kal ki bachi 8 trades aaj band huin, net −€1.27.
  Kul aaj band 62, 7 jeet, net **−€35.34**.
- Hafta ab tak: 82 band, 15 jeet, net **−€22.31**
  (balance €1,148.37 se €1,126.06). Monday +€13.03,
  Tuesday −€35.34.
- Jeetain: gold S08/S15 +€7.28, S24 +€7.30,
  S31/S56 +€7.27, GBPUSD S31/S56 +€1.22,
  EURJPY S13/S57 +€1.05 — sab level/extreme par
  entry theen.
- Haarain: S23 pin bar 1 jeet / 9 band (−€8.00),
  S69 RSI50 cross 0/6, S29/S71 MACD flip 0/4,
  S02/S16 break entries 0/6, gold SL 6 baar.
  Level ke baghair indicator signal beech range
  mein haarta hai — yehi din ka sab se bara lesson
  hai. Gold chase re-entry (18:30, −€4.16) Monday
  wali ghalti (−€3.93) ka repeat hai, note kar liya.
- Kal ka change: har trade comment mein fresh level
  ki price lazmi likhi jayegi; level-less TEST alag
  tag hoga taake Friday review mein level wali vs
  level-less ka result alag ginna ja sakay. Gold
  re-entry sirf naye level ke saath.
- Poori 62 trades ki table (entry/SL/TP/exit/gross/
  net/result) aaj ki journal file
  automation/journal/2026-12-15.md ke evening
  report section mein hai.

## Live watcher wake (21:55 PKT) — EURUSD breakeven, 14 triggers skip, 0 nayi trade

- Triggers (public feed): USDJPY BUY S69 + S24; AUDUSD SELL
  S69; GBPJPY SELL S23 + S35 (208.00); USDCHF BUY S69 +
  S31/S56 + S24 aur SELL S28; NZDUSD SELL S31/S56; XAUUSD
  SELL S69 + S08/S15 + S144 (3720) aur BUY S13/S57
  (feed 3715.1).
- cTrader verify: session active, login 5944336 demo,
  balance **€1,126.06**, equity €1,127.29 final verify par,
  free margin €1,041.20, 6 positions open, koi pending
  order nahi. EURJPY #58 aur EURGBP #60 ab open nahi hain.
- **Management — EURUSD BUY #49 breakeven:** spot 1.07610
  par trade entry 1.07505 se ~+10.5 pips par thi, is liye
  amend_position se SL **1.07505** (breakeven) kar diya,
  TP **1.07705** dobara bheja aur verify hua (position
  311067952). NZDUSD BUY #47 ~+8.8 pips par thi, +10 se
  neeche, is liye us ka SL abhi nahi badla. Baaki:
  USDJPY SELL ~+6.7, USDCHF SELL ~+0.5, AUDUSD BUY ~+0.1,
  USDCAD SELL ~−2.9. Koi idea dead nahi, koi close nahi.
- **USDJPY BUY, AUDUSD SELL, NZDUSD SELL, USDCHF BUY
  triggers skip — hedge:** in chaaron pairs par opposite
  direction ki trades pehle se open hain (#55 USDJPY SELL
  161.981, #59 AUDUSD BUY 0.64422, #47 NZDUSD BUY 0.53529,
  #57 USDCHF SELL 0.86825) aur koi idea dead nahi.
  **USDCHF SELL S28** usi open SELL ki doosri nishani hai
  — duplicate; cTrader par USDCHF 0.86820 range
  0.86771–0.86941 ke beech hai, koi shift nahi bana.
- **GBPJPY SELL S23/S35 skip — wrong-side SL, judged
  setup:** cTrader spot 207.910, M15 closes 207.953 →
  207.928 → 207.917 → 207.916, highs baar baar
  207.96–207.997 aur sweep high 208.049. SELL entry par
  10-pip SL ~208.010 sweep high ke neeche parta — 208.00
  ka normal retest SL hit karta. Yehi idea 21:01 aur
  21:06 wakes mein judge ho chuka tha; price level se
  aur door gaya hai, material change behtar nahi hua.
- **Gold skip nahi kiya, lekin koi trade nahi bani:**
  feed 3715.1 cTrader 3699.85 se ~$15 oopar tha. cTrader
  par gold 3691–3704 H1 range ke beech hai, M15 close
  3700.09 oopar aur M5 bounce 3692.70 se 3701.57 tak aaya
  — SELL engulfing/round-number shift cTrader par confirm
  nahi, aur $4 SL ~3703.85 recent high 3704.25 ke neeche
  parta (wrong-side). BUY FVG level feed ka hai, cTrader
  par fresh level/retest nahi — mid-range chase nahi li.
- Baaki pairs glance: GBPUSD 1.28409 din ke high 1.28495
  ke qareeb, shift back nahi. EURJPY 174.238 high
  174.247 ke qareeb — TP ke baad chase re-entry nahi.
  EURGBP 0.83803 high 0.83825 ke qareeb — SL ke baad
  usi level par dobara SELL nahi, fresh level nahi bana.
  EURUSD/USDCAD par positions open hain.
- Correlation log: EURUSD/NZDUSD/AUDUSD BUY ek taraf,
  USDCAD/USDCHF/USDJPY SELL zyada tar USD-short/JPY-long
  exposure badhatay hain. Filter cancelled hai, sirf
  log kiya.
- Verify: get_positions 6 positions, sab ke SL/TP sahi
  (EURUSD SL ab breakeven 1.07505 / TP 1.07705), koi
  pending order nahi. Balance **€1,126.06**, equity
  €1,127.29. Agli clientOrderId -61 hogi.
- Lesson: 14 triggers mein asal kaam breakeven move tha —
  baaki ya open trades ke hedge/duplicate thay, ya
  GBPJPY/gold ki tarah entry level se itni door thi ke
  SL level ke ghalat side par parta tha. Feed aur
  cTrader ka gold farq (~$15) phir saamne aaya; feed
  trigger hai, entry nahi.

### 2026-12-15 21:59 PKT watcher — AUDUSD FVG duplicate, 0 trade

AUDUSD BUY S13/S57 FVG trigger (level 0.644226, feed
0.6443) cTrader par verify hua: spot 0.64418/0.64420,
aur usi level par #59 BUY 0.64422 (SL 0.64322 /
TP 0.64622) pehle se open hai — anti-duplicate par
skip. EURUSD #49 pehle se breakeven par, NZDUSD +8.2
pips (+10 se neeche), koi naya breakeven/close nahi.
Gold 3702.42 range ke beech, GBPJPY 207.958 par 208.00
rejection shift nahi. Balance €1,126.06, equity
€1,127.80, 6 positions open. Agli clientOrderId -61.

### 2026-12-15 22:00 watcher — NZDUSD breakeven, EURGBP + gold TEST BUY

- NZDUSD BUY #47 +10.2 pips par SL breakeven 0.53529
  (TP 0.53729) kar diya; EURUSD pehle se breakeven par.
- #61 EURGBP BUY S29/S71 TEST 0.83785, SL 0.83685,
  TP 0.83985 — MACD flip, level 0.83803 H1 close,
  clean retest nahi is liye TEST.
- #62 XAUUSD BUY S08/S15 TEST 3704.74, SL 3700.74,
  TP 3712.74 (1 oz, $4/$8) — M15 engulfing, level 3700
  reclaim, entry level se ~$4.7 oopar is liye TEST.
- Skip: GBPUSD S23 pin cTrader par confirm nahi (M15/H1
  rising); USDJPY aur USDCHF SELL triggers open trades
  ke duplicate thay. Balance €1,126.06, equity €1,128.71,
  8 positions open.

### 15 Dec 22:01 watcher — gold duplicate skip, GBPUSD BUY #63
- Trigger XAUUSD BUY S66/S54 EMA cross (feed 3721, level
  3716.59) cTrader par confirm nahi: spot ~3702, feed se
  ~$19 neeche, aur gold BUY #62 3704.74 pehle se open hai
  — duplicate/chase skip, S54 confirmation-only hai.
- Trade #63 GBPUSD BUY S02 TEST entry 1.28482, SL 1.28382,
  TP 1.28682 (level 1.28464 previous high comment mein).
  M15 pullback ke baad previous high ke oopar close;
  TEST kyun ke clean retest nahi, din ke high ke qareeb hai.
- Unit ghalti: SL/TP pehle 100/200 pips lagay, fill verify
  par pakray aur foran amend karke 10/20 pips kar diye,
  verify hua. 14 Dec wali ghalti repeat — note kar liya.
- GBPJPY 208 ke oopar lekin swing high 208.049 break nahi,
  EURJPY TP ke baad chase nahi. Balance €1,126.06,
  equity €1,127.09, 9 positions open.

## Live watcher wake (2026-12-15 22:08 PKT) — USDJPY breakeven, GBPUSD Asia break duplicate/marginal skip, 0 nayi trade

- Trigger (public feed): GBPUSD BUY asia_break S03/S18,
  Asia level 1.284885, feed price 1.285.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,126.06**, equity €1,127.54 final verify par,
  free margin €985.10, 9 positions open, koi pending
  order nahi.
- **Management — USDJPY SELL #55 breakeven:** spot 161.840
  par trade entry 161.981 se ~+14.1 pips par thi, is liye
  amend_position se SL **161.981** (breakeven) kar diya,
  TP **161.781** dobara bheja aur verify hua (position
  311083213). EURUSD BUY aur NZDUSD BUY pehle se
  breakeven SL par hain. Baaki koi trade +10 pips par
  nahi, koi idea dead nahi, koi close nahi.
- **GBPUSD BUY S03/S18 skip — duplicate + marginal break:**
  cTrader spot 1.28491, Asia level 1.284885 se sirf
  ~0.3 pip oopar — marginal break rule (<1 pip) par
  trade nahi banti. Usi pair/direction par #63 S02 TEST
  BUY 1.28482 (SL 1.28382 / TP 1.28682) pehle se open
  hai, koi fresh level/material change nahi.
- Baaki pairs glance: GBPJPY 207.948 ab bhi 208.00 ke
  neeche (judged), EURJPY 174.258 TP ke baad chase nahi,
  gold 3704.06 par #62 BUY open hai. Baaki pairs par
  positions open hain, koi naya setup nahi bana.
- Correlation log: EURUSD/GBPUSD/NZDUSD/AUDUSD/EURGBP/
  gold BUY, USDCAD/USDCHF/USDJPY SELL — USD-short
  exposure. Filter cancelled hai, sirf log kiya.
- Verify: 9 positions, sab SL/TP sahi, balance
  **€1,126.06**, equity €1,127.54. Agli clientOrderId
  -64 hogi.
- Lesson: feed ka 1.285 cTrader par asal break nahi
  tha (sirf ~0.3 pip past level) aur wohi level open
  trade ka tha — duplicate aur marginal rules ne sahi
  roka; asal kaam USDJPY breakeven tha.
## Live watcher wake (22:15 PKT) — EURJPY S23 TEST SELL #64, 5 triggers duplicate/skip

- Triggers (public feed): GBPUSD BUY morning_star S24 +
  m15_swing_break S02/S16, EURJPY SELL pin_bar S23,
  USDCHF SELL ema9_21_cross S66/S54, NZDUSD BUY
  morning_star S24, XAUUSD BUY round_number_rejection S144
  (feed level 3720, feed price 3725.8).
- cTrader verify: session active, login 5944336 demo,
  balance **€1,126.06**, equity €1,128.61 final verify par,
  free margin €976.17, 10 positions open (1 nayi mila kar),
  koi pending order nahi. Ek verify call par 401 aaya tha,
  dobara check par session active confirm hua — transient tha.
- Management: EURUSD BUY, NZDUSD BUY aur USDJPY SELL
  pehle se breakeven SL par hain (+10 se oopar). Baaki:
  USDCHF SELL ~+6.3, GBPUSD BUY ~+0.7, EURGBP BUY ~+0.6,
  AUDUSD BUY ~-0.7, USDCAD SELL ~-2.6 pips, gold BUY
  ~-$0.12. Koi naya breakeven nahi, koi idea dead nahi,
  koi close nahi.
- **Trade #64 — EURJPY SELL S23 TEST** entry **174.225**,
  SL **174.325**, TP **174.025** (0.01 lot, 10/20 pips,
  position 311103228). Level comment mein likha: 174.303
  day high. cTrader M15 pin bar: high 174.303, close
  174.249, body chhota aur oopar wick lambi — day high se
  rejection, phir current M15 174.217 tak neeche. SL pin
  high ke oopar sahi side par hai. TEST is liye: H1 trend
  ab bhi oopar hai, ye counter-trend fade hai, clean
  retest/shift H1 par nahi bana; #58 BUY TP ke baad ye
  fresh pin level hai, chase re-entry nahi.
- **GBPUSD BUY S24 + S02/S16 skip — duplicate:** usi pair/
  direction par #63 S02 TEST BUY 1.28482 pehle se open hai;
  cTrader spot 1.28489, M15 close 1.28504 ke baad wohi
  move hai, fresh level nahi.
- **USDCHF SELL S66/S54 skip — duplicate:** usi pair/
  direction par #57 S31/S56 TEST SELL 0.86825 open hai;
  spot 0.86762, koi fresh level nahi. S54 waisay bhi
  confirmation-only hai.
- **NZDUSD BUY S24 skip — duplicate:** #47 BUY 0.53529
  breakeven SL par open hai; spot 0.53630 wohi move hai.
- **Gold BUY S144 skip — duplicate, feed level cTrader par
  nahi:** feed 3725.8 / level 3720, cTrader spot 3704.62 —
  ~$21 ka farq, 3720 level cTrader chart par hai hi nahi.
  Usi direction par #62 S08/S15 TEST BUY 3704.74 open hai.
- Baaki pairs glance: GBPJPY 207.923, highs 208.025/208.049
  ke neeche — SELL par SL ~208.023 sweep high ke neeche
  parta (wrong-side, judged setup, material change nahi).
  EURUSD/AUDUSD/EURGBP BUY aur USDCAD SELL positions open
  hain, koi naya S01-S150 setup nahi bana.
- Correlation log: EURUSD/GBPUSD/NZDUSD/AUDUSD/EURGBP/gold
  BUY ek taraf, USDCAD/USDCHF/USDJPY/EURJPY SELL — zyada
  tar USD-short/JPY-long exposure. Filter cancelled hai,
  sirf log kiya.
- Verify: get_positions 10 positions, sab ke SL/TP sahi
  (EURJPY SL 174.325 / TP 174.025), koi pending order
  nahi. Balance **€1,126.06**, equity €1,128.61.
  Agli clientOrderId -65 hogi.
- Lesson: 6 triggers mein sirf EURJPY asal fresh setup tha
  — baaki sab open trades ke duplicate thay aur gold ka
  feed level phir cTrader se ~$21 door tha. Pin S23 ka
  record aaj kamzor raha hai, is liye ye TEST counter-trend
  fade Friday review mein alag ginna hoga.

## Live watcher wake (22:55 PKT) — USDCHF breakeven, 9 triggers duplicate/chase/wrong-side skip, 0 nayi trade

- Triggers (public feed): EURUSD BUY engulfing S08/S15,
  USDCAD SELL engulfing S08/S15, GBPJPY SELL RSI50 S69 +
  MACD flip S29/S71 + double-top neckline S22, EURJPY SELL
  RSI bounce S55/S70, EURGBP BUY engulfing S08/S15 +
  morning star S24, XAUUSD BUY M15 swing break S02/S16
  (feed level 3726, feed price 3728.2).
- cTrader verify: session active, login 5944336 demo,
  balance **€1,136.34**, equity €1,139.62 final verify par,
  free margin €1,040.90, 7 positions open, koi pending
  order nahi. EURUSD BUY, USDJPY SELL aur gold BUY apne
  TP levels ke paar ja kar band ho chuki hain (positions
  list mein nahi, balance €1,126.06 se €1,136.34).
- **Management — USDCHF SELL #57 breakeven:** spot 0.86694
  par trade entry 0.86825 se ~+13.1 pips par thi, is liye
  amend_position se SL **0.86825** (breakeven) kar diya,
  TP **0.86625** dobara bheja aur verify hua (position
  311083222). NZDUSD BUY pehle se breakeven par hai
  (+13.1 pips). Baaki: GBPUSD BUY ~+8.7 (+10 se neeche),
  USDCAD SELL ~+3.4, EURGBP BUY ~+2.6, AUDUSD BUY ~+0.3,
  EURJPY SELL ~-2.0 pips. Koi idea dead nahi, koi close nahi.
- **EURUSD BUY S08/S15 skip — TP ke baad chase:** cTrader
  spot 1.07753, M15 closes 1.07648 → 1.07684 → 1.07751,
  din ka high 1.07763. Pehli EURUSD BUY ka TP 1.07705
  hit ho chuka hai; ye wohi move hai, fresh level ya
  pullback/retest nahi bana — chase re-entry rule par skip.
- **USDCAD SELL S08/S15 skip — duplicate:** usi pair/
  direction par S26 TEST SELL 1.44072 pehle se open hai;
  spot 1.44038, M15 closes neeche hain lekin ye wohi
  move hai, fresh level nahi.
- **GBPJPY SELL S69/S29/S71/S22 skip — neckline hold nahi,
  wrong-side SL:** cTrader spot 207.899; M15 low 207.785
  ke baad close 207.898 neckline 207.852 ke oopar wapas
  aa gaya, yani double-top neckline break hold nahi hua.
  SELL par 10-pip SL ~207.999 sweep highs 208.025/208.049
  ke neeche parta (wrong-side). Aaj baar baar judged setup
  hai, material change nahi.
- **EURJPY SELL S55/S70 skip — duplicate:** #64 S23 TEST
  SELL 174.225 pehle se open hai; spot 174.240, M15
  174.168 se bounce kar ke 174.239 close — doosri SELL
  averaging hoti.
- **EURGBP BUY S08/S15 + S24 skip — duplicate:** #61
  S29/S71 TEST BUY 0.83785 open hai; spot 0.83811 din ke
  high 0.83825 ke qareeb, wohi move hai.
- **Gold BUY S02/S16 skip — feed level cTrader par nahi,
  TP ke baad chase:** feed level 3726 / price 3728.2,
  cTrader spot 3717.39 — ~$11 ka farq, 3726 level cTrader
  chart par hai hi nahi. #62 gold BUY ka TP 3712.74 hit
  ho chuka hai aur price us se ~$4.6 oopar hai baghair
  fresh level/retest ke — gold chase re-entry pehle bhi
  mehngi pari hai, skip.
- Baaki pairs glance: GBPUSD 1.28569 (#63 BUY open, +8.7),
  USDJPY 161.704 TP ke neeche, fresh setup nahi, AUDUSD/
  NZDUSD par positions open hain. Koi naya S01-S150 setup
  nahi bana.
- Correlation log: GBPUSD/NZDUSD/AUDUSD/EURGBP BUY ek taraf,
  USDCAD/USDCHF/EURJPY SELL — zyada tar USD-short/JPY-long
  exposure. Filter cancelled hai, sirf log kiya.
- Verify: get_positions 7 positions, sab ke SL/TP sahi
  (USDCHF SL ab breakeven 0.86825 / TP 0.86625), koi
  pending order nahi. Balance **€1,136.34**, equity
  €1,139.62. Agli clientOrderId -65 hogi.
- Lesson: 9 triggers mein asal kaam USDCHF breakeven tha —
  baaki ya open trades ke duplicate thay, ya EURUSD/gold
  ki tarah TP hit honay ke baad wohi move chase karne ki
  dawat thi. GBPJPY neckline break close par hold nahi
  hua; feed trigger hai, entry nahi.

## Live watcher wake (23:00 PKT) — GBPUSD breakeven, USDJPY SELL #65 + GBPJPY BUY #66, 9 triggers duplicate/skip

- Triggers (public feed): GBPUSD BUY h1_bos S16 +
  round_number_rejection S35, USDJPY SELL ema20_50_cross
  S26 + h1_bos S16, AUDUSD BUY morning_star S24, USDCAD
  BUY pin_bar S23, GBPJPY BUY rsi50_cross S69, EURJPY BUY
  engulfing S08/S15 + fvg_return S13/S57, USDCHF SELL
  h1_bos S16 + double_top_neckline S22.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,136.34**, equity €1,138.96 final verify par,
  free margin €1,019.02, 9 positions open (2 nayi mila kar),
  koi pending order nahi.
- **Management — GBPUSD BUY #63 breakeven:** spot 1.28592
  par trade entry 1.28482 se +11.0 pips par thi, is liye
  amend_position se SL **1.28482** (breakeven) kar diya,
  TP **1.28682** dobara bheja aur verify hua (position
  311099272). NZDUSD BUY aur USDCHF SELL pehle se
  breakeven SL par hain. Baaki: USDCAD SELL ~+4.2,
  AUDUSD BUY ~+1.8, EURGBP BUY ~+0.4, EURJPY SELL
  ~-2.4 pips. Koi idea dead nahi, koi close nahi.
- **Trade #65 — USDJPY SELL S16/S26 TEST** entry **161.734**,
  SL **161.834**, TP **161.534** (0.01 lot, 10/20 pips,
  position 311123639). Level comment mein likha: 161.761
  H1 BOS. cTrader M15 closes 161.931 → 161.844 → 161.817
  → 161.738 → 161.686, H1 close 161.686 level ke neeche,
  EMA20/50 cross bhi SELL. Entry level se sirf ~2.7 pips
  past hai, SL 161.834 level ke oopar sahi side par hai.
  TEST is liye: clean retest hold nahi bana. Pehli USDJPY
  SELL ka TP 161.781 hit ho chuka tha; ye us ke baad
  fresh BOS level hai, material change, chase nahi.
- **Trade #66 — GBPJPY BUY S69 TEST** entry **207.979**,
  SL **207.879**, TP **208.179** (0.01 lot, 10/20 pips,
  position 311123688). Level comment mein likha: 208.049
  high. cTrader M15 closes 207.828 → 207.904 → 207.968,
  H1 close oopar, RSI50 cross up confirm. TEST is liye:
  indicator signal hai, clean retest nahi, aur entry
  208.025/208.049 rejection highs ke bilkul neeche hai —
  TP ke liye woh highs break honay hain, note kar liya.
  Aaj pehle GBPJPY SELL judged tha (wrong-side SL), ab
  direction flip + fresh RSI trigger material change hai.
- **GBPUSD BUY S16/S35 skip — duplicate:** #63 BUY
  1.28482 pehle se open hai (ab breakeven SL par); spot
  1.28592 wohi move hai, fresh level nahi.
- **AUDUSD BUY S24 skip — duplicate:** AUDUSD BUY 0.64422
  pehle se open hai; spot 0.64440 wohi move hai.
- **USDCAD BUY S23 skip — cTrader par confirm nahi:**
  spot 1.44030, M15 closes 1.44111 → 1.44098 → 1.44116
  → 1.44070 → 1.44048 neeche ja rahe hain, pin rejection
  shift cTrader par nahi bana. Upar se usi pair par SELL
  1.44072 open hai — counter pin baghair shift ke nahi liya.
- **EURJPY BUY S08/S15 + S13/S57 skip — open SELL ka hedge,
  day high ke bilkul neeche:** spot 174.249-174.266, din ka
  high 174.303 sirf ~4 pips oopar hai, TP us high ke paar
  parta. #64 S23 TEST SELL 174.225 open hai aur pin high
  abhi break nahi hua, yani SELL idea dead nahi; BUY
  lena hedge hota. 174.303 break ho to fresh setup hoga.
- **USDCHF SELL S16/S22 skip — duplicate:** #57 SELL
  0.86825 breakeven SL par open hai; spot 0.86685 wohi
  move hai, fresh level nahi.
- Baaki pairs glance: gold 3721.96, #62 ka TP 3712.74 hit
  honay ke baad wohi move hai, fresh level/retest nahi —
  chase re-entry nahi (22:55 par bhi judged). EURUSD
  1.07746 TP ke baad wohi move, NZDUSD/EURGBP par
  positions open hain. Koi naya S01-S150 setup nahi bana.
- Correlation log: GBPUSD/NZDUSD/AUDUSD/EURGBP/GBPJPY BUY
  ek taraf, USDCAD/USDCHF/EURJPY/USDJPY SELL — zyada tar
  USD-short/JPY-mixed exposure. Filter cancelled hai,
  sirf log kiya.
- Verify: get_positions 9 positions, sab ke SL/TP sahi
  (GBPUSD SL ab breakeven 1.28482, USDJPY 161.834/161.534,
  GBPJPY 207.879/208.179), koi pending order nahi.
  Balance **€1,136.34**, equity €1,138.96.
  Agli clientOrderId -67 hogi.
- Lesson: 11 triggers mein 2 asal fresh TEST setups thay
  (USDJPY BOS+EMA, GBPJPY RSI flip) — baaki open trades
  ke duplicate, ek feed pin jo cTrader par tha hi nahi,
  aur ek EURJPY BUY jo open SELL ko day high ke neeche
  hedge karta. GBPJPY entry rejection highs ke neeche hai;
  agar SL gaya to wajah wahi hogi, Friday review mein
  level-distance ke saath ginna hoga.

## Live watcher wake (23:09 PKT) — GBPJPY breakeven, EURJPY BUY #67, gold feed trigger cTrader par nahi

- Triggers (public feed): XAUUSD BUY asia_break S03/S18
  (feed level 3733.40, feed price 3741.0) + h1_bos S16
  (feed level 3734.5).
- cTrader verify: session active, login 5944336 demo,
  balance **€1,135.02**, equity €1,140.07 final verify par,
  free margin €1,029.41, 8 positions open (1 nayi mila kar),
  koi pending order nahi. #64 EURJPY SELL aur #65 USDJPY
  SELL positions list mein nahi — dono ke SL levels
  (174.325 / 161.834) M15 highs (174.360 / 161.844) se
  paar ho chuke hain, balance €1,136.34 se €1,135.02.
- **Management — GBPJPY BUY #66 breakeven:** spot 208.112
  par trade entry 207.979 se ~+13.3 pips par thi, is liye
  amend_position se SL **207.979** (breakeven) kar diya,
  TP **208.179** dobara bheja aur verify hua (position
  311123688). NZDUSD BUY, USDCHF SELL aur GBPUSD BUY
  pehle se breakeven SL par hain. Baaki: USDCAD SELL
  ~+5.2, AUDUSD BUY ~+4.3, EURGBP BUY ~-0.5 pips.
  Koi idea dead nahi, koi close nahi.
- **Gold BUY S03/S18 + S16 skip — feed level cTrader par
  nahi, TP ke baad chase:** feed 3741.0 / levels
  3733.40-3734.5, cTrader spot 3725.39 — ~$15.6 ka farq,
  dono levels cTrader chart par bane hi nahi. cTrader par
  gold M15 closes 3707.80 → 3719.75 → 3723.78 ke saath
  oopar hai lekin #62 ka TP 3712.74 hit honay ke baad ye
  wohi move hai; 3720 round level 23:00 par bhi paar tha
  aur wahan chase judged tha, ab price aur oopar hai,
  koi fresh pullback/retest nahi bana — material change
  nahi, gold chase re-entry nahi li.
- **Trade #67 — EURJPY BUY S02/S16 TEST** entry **174.346**,
  SL **174.246**, TP **174.546** (0.01 lot, 10/20 pips,
  position 311127448). Level comment mein likha: 174.303
  day high. cTrader M15 close 174.352 day high 174.303 ke
  oopar, entry level se sirf ~4.3 pips past hai, SL
  174.246 level ke neeche sahi side par hai. TEST is liye:
  clean retest hold nahi bana. 23:00 par EURJPY BUY is
  liye skip hua tha ke pin high 174.303 break nahi hua
  tha aur #64 SELL open thi — ab high break ho gaya aur
  SELL SL par band ho chuki hai, ye wohi material change
  hai jo wahan likha tha, chase nahi.
- Baaki pairs glance: EURUSD 1.07763 din ke high 1.07778
  ke qareeb, TP ke baad wohi move, fresh level nahi.
  USDJPY 161.80, #65 SL ke baad bounce hai, koi fresh
  BUY/SELL level nahi bana. GBPUSD/NZDUSD/AUDUSD/EURGBP/
  GBPJPY BUY aur USDCAD/USDCHF SELL positions open hain,
  koi naya S01-S150 setup nahi bana.
- Correlation log: GBPUSD/NZDUSD/AUDUSD/EURGBP/GBPJPY/
  EURJPY BUY ek taraf, USDCAD/USDCHF SELL — zyada tar
  USD-short/JPY-short exposure. Filter cancelled hai,
  sirf log kiya.
- Verify: get_positions 8 positions, sab ke SL/TP sahi
  (GBPJPY SL ab breakeven 207.979 / TP 208.179, EURJPY
  174.246/174.546), koi pending order nahi.
  Balance **€1,135.02**, equity €1,140.07.
  Agli clientOrderId -68 hogi.
- Lesson: gold feed phir cTrader se ~$15.6 oopar tha aur
  us ke Asia/H1 levels chart par thay hi nahi — feed
  trigger hai, entry nahi. Asal kaam GBPJPY breakeven
  aur EURJPY day-high break tha, jo 23:00 wali shart
  (174.303 break) poori honay par liya gaya.

## Live watcher wake (23:15 PKT) — USDJPY BUY #68 TEST, 8 triggers duplicate/hedge skip

- Triggers (public feed): USDJPY BUY RSI bounce S55/S70 +
  BB mean reversion S31/S56 + engulfing S08/S15, AUDUSD BUY
  EMA cross S66/S54 + RSI50 S69 + RSI divergence S28 +
  double-bottom neckline S22, USDCAD SELL MACD flip S29/S71,
  GBPJPY BUY MACD flip S29/S71, EURGBP SELL engulfing
  S08/S15 + evening star S24.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,135.02**, equity €1,139.25 final verify par,
  free margin €1,019.31, 9 positions open (1 nayi mila kar),
  koi pending order nahi.
- Management: koi naya breakeven nahi — NZDUSD BUY +14.8,
  USDCHF SELL +14.0, GBPUSD BUY +13.3 pehle se breakeven SL
  par hain, GBPJPY BUY +8.3 bhi breakeven par hai. Baaki
  USDCAD SELL +5.4, AUDUSD BUY +2.7, EURGBP BUY +0.6,
  EURJPY BUY -0.6 pips. Koi idea dead nahi, koi close nahi.
- **Trade #68 — USDJPY BUY S08/S15+S55 TEST** entry
  **161.753**, SL **161.653**, TP **161.953** (0.01 lot,
  10/20 pips, position 311129557). Level comment mein
  likha: 161.669 sweep low. cTrader M15 low 161.669 sweep
  ke baad engulfing close 161.769, RSI bounce aur BB mean
  reversion bhi BUY — teen families ek hi move par, is
  liye ek hi trade, baaki do duplicate ginay. SL sweep
  low ke neeche sahi side par hai. TEST is liye: H4 trend
  neeche hai (162.138 se gira), ye counter-trend bounce
  hai, clean retest hold nahi bana, aur TP 161.953 ke
  qareeb 161.93-161.97 resistance cluster hai — note kar
  liya. #65 SELL SL ke baad direction flip + closed
  engulfing material change hai, chase nahi.
- **AUDUSD BUY x4 skip — duplicate:** AUDUSD BUY 0.64422
  pehle se open hai; spot 0.64449 wohi move hai. Neckline
  0.64466 cTrader par abhi break bhi nahi hua, aur S54
  confirmation-only hai.
- **USDCAD SELL S29/S71 skip — duplicate:** SELL 1.44072
  open hai, spot 1.44018 wohi move hai.
- **GBPJPY BUY S29/S71 skip — duplicate:** #66 BUY 207.979
  breakeven SL par open hai, spot 208.062 wohi move hai.
- **EURGBP SELL S08/S15 + S24 skip — open BUY ka hedge:**
  M15 bearish engulfing close 0.83784 highs 0.83817 par
  bana, lekin H1/H4 trend oopar hai aur #61 BUY 0.83785
  open hai, idea dead nahi (spot 0.83791). SELL lena
  hedge hota; BUY ka SL 0.83685 jaye to fresh setup hoga.
- Baaki pairs glance: EURUSD 1.07770 din ke high 1.07778
  ke qareeb, TP ke baad wohi move (23:09 par judged).
  Gold 3725.53, TP ke baad wohi move, fresh level/retest
  nahi — chase nahi. GBPUSD/NZDUSD/EURJPY BUY aur USDCHF
  SELL positions open hain. Koi naya S01-S150 setup nahi.
- Correlation log: GBPUSD/NZDUSD/AUDUSD/EURGBP/GBPJPY/
  EURJPY/USDJPY BUY ek taraf, USDCAD/USDCHF SELL — zyada
  tar USD-short/JPY-mixed exposure. Filter cancelled hai,
  sirf log kiya.
- Verify: get_positions 9 positions, sab ke SL/TP sahi
  (USDJPY 161.653/161.953), koi pending order nahi.
  Balance **€1,135.02**, equity €1,139.25.
  Agli clientOrderId -69 hogi.
- Lesson: 11 triggers mein ek asal fresh setup tha
  (USDJPY sweep + engulfing) — baaki open trades ke
  duplicate ya EURGBP ki tarah open BUY ko hedge karne
  wali counter candle thi. USDJPY TP resistance cluster
  ke bilkul neeche hai; agar wahan ruk gaya to wajah wahi
  hogi, Friday review mein ginna hoga.

## Live watcher wake (23:30 PKT) — EURJPY SELL #69, GBPJPY SELL #70, gold SELL #71, 7 triggers hedge skip

- Triggers (public feed): GBPUSD SELL RSI bounce S55/S70 +
  BB mean reversion S31/S56, AUDUSD SELL S31/S56 + round
  number S35, USDCAD BUY MACD flip S29/S71 + S31/S56 + S35,
  GBPJPY SELL S31/S56, EURJPY SELL S31/S56, USDCHF BUY
  pin bar S23, XAUUSD SELL S55/S70 + S31/S56 (feed 3740.9).
- cTrader verify: session active, login 5944336 demo,
  balance **€1,134.24**, equity €1,136.33 final verify par,
  free margin €981.91, 10 positions open (3 nayi mila kar),
  koi pending order nahi. #66 GBPJPY BUY (breakeven SL
  207.979) aur #67 EURJPY BUY (SL 174.246) positions list
  mein nahi — dono band ho chuki hain, balance €1,135.02
  se €1,134.24.
- Management: koi naya breakeven nahi — NZDUSD BUY +14,
  USDCHF SELL +14.3, GBPUSD BUY +9.1 pehle se breakeven SL
  par hain. Baaki AUDUSD BUY ~+0.5, EURGBP BUY +2,
  USDCAD SELL -3.7, USDJPY BUY -1 pip. Koi idea dead nahi,
  koi close nahi.
- **Trade #69 — EURJPY SELL S31/S56 TEST** entry **174.266**,
  SL **174.366**, TP **174.066** (0.01 lot, 10/20 pips,
  position 311134717). Level comment mein likha: 174.361
  spike high. cTrader M15 high 174.361 close 174.340, phir
  bearish close 174.262 — 174.303 day high ke neeche wapas,
  failed break + BB mean reversion. SL spike high ke oopar
  sahi side par hai. TEST is liye: H1 trend oopar hai, ye
  counter-trend fade hai, clean retest hold nahi bana.
  #67 BUY SL ke baad direction flip + bearish close
  material change hai.
- **Trade #70 — GBPJPY SELL S31/S56 TEST** entry **207.922**,
  SL **208.022**, TP **207.722** (0.01 lot, 10/20 pips,
  position 311134725). Level comment mein likha: 208.049
  rejection high. cTrader M15 spike 208.118 close 208.075,
  phir bearish close 207.954 — 208.025/208.049 highs ke
  neeche wapas. Note: entry neeche fill honay se SL 208.022
  rejection high 208.049 se thora neeche hai, retest SL ko
  choo sakta hai — Friday review mein ginna hoga. TEST is
  liye: counter-trend fade, clean retest hold nahi bana.
  #66 BUY breakeven band honay ke baad direction flip
  material change hai.
- **Trade #71 — XAUUSD SELL S31/S56+S55 TEST** entry
  **3716.25**, SL **3720.25**, TP **3708.25** (volume 100,
  1 oz, SL $4 / TP $8, position 311134737). Level comment
  mein likha: 3726.61 spike high. Feed 3740.9 cTrader se
  ~$25 oopar tha, is liye feed level nahi liya — trade
  cTrader par verify ki: M15 spike 3726.61 close 3723.52,
  phir bearish close 3716.49, RSI/BB rejection shift asal
  chart par bana. TEST is liye: H1 trend oopar hai, counter-
  trend fade hai, aur $4 SL spike high 3726.61 se neeche
  hai — retest risk note kar liya.
- **GBPUSD SELL S55/S70 + S31/S56 skip — open BUY ka hedge:**
  spot 1.28569, #63 BUY 1.28482 breakeven SL par +9.1 pips
  par hai, idea dead nahi. SELL lena hedge hota.
- **AUDUSD SELL S31/S56 + S35 skip — open BUY ka hedge:**
  spot 0.64417, M15 high 0.64485 round 0.645 ke neeche
  raha; AUDUSD BUY 0.64422 open hai, idea dead nahi.
- **USDCAD BUY S29/S71 + S31/S56 + S35 skip — open SELL ka
  hedge:** spot 1.44124, M15 close 1.44102 round 1.44 ke
  oopar wapas aaya lekin SELL 1.44072 open hai aur us ka
  SL 1.44172 abhi break nahi hua — BUY hedge hota.
- **USDCHF BUY S23 skip — open SELL ka hedge:** spot
  0.86684, pin low 0.86653; #57 SELL 0.86825 breakeven SL
  par +14.3 pips par hai, idea dead nahi.
- Baaki pairs glance: EURUSD 1.07752 din ke high 1.07789
  ke qareeb, TP ke baad wohi move, fresh level nahi.
  USDJPY/NZDUSD/EURGBP par positions open hain. Koi naya
  S01-S150 setup nahi bana.
- Correlation log: NZDUSD/EURGBP/GBPUSD/AUDUSD/USDJPY BUY
  ek taraf, USDCAD/USDCHF/EURJPY/GBPJPY/gold SELL — JPY
  aur gold fade ek hi spike-rejection move hai. Filter
  cancelled hai, sirf log kiya.
- Verify: get_positions 10 positions, sab ke SL/TP sahi
  (EURJPY 174.366/174.066, GBPJPY 208.022/207.722, gold
  3720.25/3708.25), koi pending order nahi.
  Balance **€1,134.24**, equity €1,136.33.
  Agli clientOrderId -72 hogi.
- Lesson: 12 triggers mein 3 asal fresh setups thay —
  teeno spike high se rejection ke baad direction flip
  thay (EURJPY/GBPJPY/gold), baaki open trades ke opposite
  hedge thay. Gold feed phir ~$25 oopar tha; trade sirf
  cTrader ke apne 3726.61 rejection par li gayi.

## Live watcher wake (23:32 PKT) — XAUUSD BUY pin bar S23 skip, koi trade nahi

- Trigger (public feed): XAUUSD BUY pin_bar S23, level
  3740.20, feed price 3743.8.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,134.24**, equity €1,135.41, free margin
  €980.99, 10 positions open, koi pending order nahi.
- Management: koi naya breakeven nahi — NZDUSD BUY +14.1,
  USDCHF SELL +13.3, GBPUSD BUY +8.1 pehle se breakeven SL
  par hain. Baaki AUDUSD BUY +0.6, EURGBP BUY +2.3,
  USDCAD SELL -5.2, USDJPY BUY -1.0, EURJPY SELL -0.9,
  GBPJPY SELL -1.8 pips, gold SELL -$1.40. Koi idea dead
  nahi, koi close nahi.
- **XAUUSD BUY S23 skip — feed level cTrader par nahi,
  open SELL ka hedge:** feed 3743.8 cTrader spot 3717.65
  se ~$26 oopar hai, level 3740.20 chart par bana hi nahi
  (din ka high 3726.61 hai). cTrader par pin bar bhi nahi
  bana: aakhri band M15 3723.72 se 3716.49 bearish
  rejection close tha (usi par 23:30 par SELL #71 liya
  gaya), chalti M15/M5 candle 3716.28 open, 3715.01 low,
  3717.43 close — neeche wick body se dugni nahi, S23 ki
  shart poori nahi hoti. BUY lena open gold SELL #71
  (entry 3716.25, SL 3720.25, TP 3708.25) ka hedge hota,
  aur us ka idea dead nahi — SL abhi hit nahi hua.
  Gold kabhi public feed se akela trade nahi hota.
- Baaki pairs glance: sirf EURUSD par position nahi hai;
  spot 1.07748 din ke high 1.07789 ke qareeb hai, M15
  closes 1.07763 / 1.07769 / 1.07751 — TP ke baad wohi
  move hai, fresh level/break nahi bana (23:09 aur 23:30
  par judged). Baaki 9 pairs par positions open hain aur
  koi naya S01-S150 setup nahi bana; USDCAD BUY wali
  harkat 23:30 par open SELL ke hedge ke tor par judged
  thi, SL 1.44172 abhi break nahi hua.
- Correlation log: NZDUSD/AUDUSD/EURGBP/GBPUSD/USDJPY BUY
  ek taraf, USDCAD/USDCHF/EURJPY/GBPJPY/gold SELL doosri
  taraf. Filter cancelled hai, sirf log kiya.
- Verify: get_positions 10 positions, sab ke SL/TP sahi,
  koi pending order nahi. Balance **€1,134.24**,
  equity €1,135.41. Agli clientOrderId -72 hogi.
- Lesson: gold feed phir cTrader se ~$26 oopar tha aur
  us ka pin-bar level chart par tha hi nahi — feed sirf
  trigger hai, entry nahi. Asal chart par rejection
  candle ke baad SELL #71 chal raha hai; us ke khilaf
  BUY hedge hota, setup nahi.
# 2026-12-16 journal

## Live watcher wake (00:15 PKT) — management only, session rule, koi nayi entry nahi

- Triggers (public feed, entries_allowed=false): EURUSD SELL
  rsi_bounce S55/S70, EURUSD BUY pin_bar S23, GBPUSD BUY
  pin_bar S23, USDCAD SELL rsi50_cross S69, USDCAD SELL
  equal_highs_sweep S49, XAUUSD SELL round_number_rejection
  S144, XAUUSD BUY fvg_return S13/S57.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,133.42**, equity €1,134.82, free margin
  €1,001.63, 8 positions open, koi pending order nahi.
- Management: koi naya breakeven nahi — NZDUSD BUY 0.53529
  +10.1 pips aur EURGBP SELL 0.86825 +14.0 pips pehle se
  breakeven SL par hain. Baaki USDJPY BUY +6.7, USDCHF BUY
  +2.0, EURJPY SELL +1.7, GBPJPY SELL -0.5, AUDUSD BUY
  -1.3 pips, gold SELL 3716.25 +$1.29 (gold breakeven
  +$4 par lagta hai). Koi idea dead nahi, koi close nahi.
- **Sab 7 triggers skip — session rule:** 00:15 PKT entry
  window 12:30-23:00 PKT se bahar hai, entries_allowed
  false hai, is liye setup kitna bhi acha ho nayi entry
  nahi li gayi. Gold feed 3732.9 cTrader spot 3714.83 se
  ~$18 oopar bhi tha — gold feed se akela kabhi trade
  nahi hota.
- Verify: get_positions 8 positions, sab ke SL/TP sahi,
  koi pending order nahi. Balance **€1,133.42**,
  equity €1,134.82.

## Live watcher wake (2026-12-16 07:27 PKT) — management only, session rule, koi nayi entry nahi

- Triggers (public feed, entries_allowed=false): USDJPY BUY
  bb_mean_reversion S31/S56, USDJPY BUY equal_lows_sweep S49,
  AUDUSD SELL h1_bos S16, AUDUSD SELL prev_day_break S05/S19,
  USDCAD BUY m15_swing_break S02/S16, EURJPY SELL
  ema20_50_cross S26, EURJPY SELL round_number_rejection S35,
  USDCHF BUY m15_swing_break S02/S16, NZDUSD SELL
  m15_swing_break S02/S16, EURGBP SELL rsi50_cross S69,
  XAUUSD SELL m15_swing_break S02/S16, XAUUSD SELL
  round_number_rejection S144.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,128.17**, equity €1,128.14, free margin
  €1,108.86, 2 positions open, koi pending order nahi.
- Management: koi breakeven move nahi — USDJPY BUY 161.753
  spot bid 161.814 par +6.1 pips (< +10), EURGBP BUY 0.83785
  bid 0.83788 par +0.3 pips. Dono ke SL/TP sahi hain.
  Koi idea dead nahi, koi close nahi.
- **Sab 12 triggers skip — session rule:** 07:27 PKT entry
  window 12:30-23:00 PKT se bahar hai, entries_allowed
  false hai, is liye nayi entry nahi li gayi.
- Verify: get_positions 2 positions, koi pending order
  nahi. Balance **€1,128.17**, equity €1,128.14.

## Live watcher wake (2026-12-16 08:27 PKT) — management only, session rule, koi nayi entry nahi

- Triggers (public feed, entries_allowed=false): USDJPY BUY
  engulfing S08/S15, AUDUSD BUY rsi_divergence S28,
  USDCAD BUY engulfing S08/S15, GBPJPY BUY macd_flip
  S29/S71, USDCHF BUY h1_bos S16.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,129.23**, equity €1,128.82, free margin
  €1,118.82, 1 position open, koi pending order nahi.
  Spot check feed se qareeb tha: USDJPY 161.926,
  AUDUSD 0.64267, USDCAD 1.44366, GBPJPY 207.666,
  USDCHF 0.86931.
- Management: koi breakeven move nahi — EURGBP BUY
  0.83785 bid 0.83775 par -1.0 pip hai (< +10), SL
  0.83685 / TP 0.83985 sahi hain. Idea dead nahi,
  koi close nahi.
- **Sab 5 triggers skip — session rule:** 08:27 PKT entry
  window 12:30-23:00 PKT se bahar hai, entries_allowed
  false hai, is liye nayi entry nahi li gayi.
- Verify: get_positions 1 position, koi pending order
  nahi. Balance **€1,129.23**, equity €1,128.82.

## Live watcher wake (2026-12-16 09:33 PKT) — management only, session rule, koi nayi entry nahi

- Triggers (public feed, entries_allowed=false): GBPUSD SELL
  m15_swing_break S02/S16, USDJPY BUY pin_bar S23, USDJPY
  SELL round_number_rejection S35, AUDUSD SELL rsi50_cross
  S69, USDCAD SELL rsi_divergence S28, USDCAD BUY pin_bar
  S23, GBPJPY SELL rsi50_cross S69, GBPJPY SELL engulfing
  S08/S15, EURJPY SELL round_number_rejection S35, USDCHF
  BUY engulfing S08/S15, USDCHF BUY prev_day_break S05/S19,
  NZDUSD BUY rsi_divergence S28, EURGBP BUY rsi50_cross S69,
  EURGBP BUY engulfing S08/S15, XAUUSD SELL pin_bar S23.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,129.23**, equity €1,129.03, free margin
  €1,119.03, 1 position open, koi pending order nahi.
  Spot check feed se qareeb tha; gold cTrader 3687.27,
  feed 3711.0 se ~$23.7 neeche tha.
- Management: koi breakeven move nahi — EURGBP BUY
  0.83785 bid 0.83793 par +0.8 pip hai (< +10), SL
  0.83685 / TP 0.83985 sahi hain. Idea dead nahi,
  koi close nahi.
- **Sab 15 triggers skip — session rule:** 09:33 PKT entry
  window 12:30-23:00 PKT se bahar hai, entries_allowed
  false hai, is liye nayi entry nahi li gayi.
- Verify: get_positions 1 position, koi pending order
  nahi. Balance **€1,129.23**, equity €1,129.03.

## Morning scan (2026-12-16 09:34 PKT) — management only, session rule, koi nayi entry nahi

- cTrader verify: session active, login 5944336 demo,
  balance **€1,129.23**, equity €1,129.01, free margin
  €1,119.01, 1 position open, koi pending order nahi.
  Aaj (Wed) nayi entries: **0** — session rule ke tehat
  entries sirf 12:30-23:00 PKT, ye scan management-only hai.
- Overnight band trades (deals se verify, Wed 00:03-08:15
  PKT, 8 band, net **-€4.91**): USDCAD SELL 1.44072 SL
  -€0.72; gold SELL 3716.25 SL 3720.30 par -€3.94;
  GBPJPY SELL 207.922 SL -€0.87; AUDUSD BUY 0.64422 SL
  -€0.98; EURJPY SELL 174.266 TP +€0.98; USDCHF SELL
  0.86825 breakeven -€0.41 (swap/commission); NZDUSD BUY
  0.53529 breakeven -€0.03; USDJPY BUY 161.753 TP
  161.955 par +€1.06. Matlab: 2 TP, 4 SL, 2 breakeven.
  Gold ka ek SL (-€3.94) raat ka sab se bara nuqsan tha —
  baaki sab mila kar sirf -€0.97.
- Management: sirf EURGBP BUY 0.83785 (S29/S71 TEST, level
  0.83803) open hai, spot bid 0.83793 par +0.8 pips —
  +10 pips wali breakeven shart poori nahi, SL 0.83685 /
  TP 0.83985 sahi hain. Idea dead nahi, koi close nahi,
  koi breakeven move nahi.
- **Koi nayi entry nahi — session rule:** 09:34 PKT entry
  window 12:30-23:00 PKT se bahar hai. Agli entry window
  12:30 PKT par khulegi, London scan 13:27 PKT hai.
- Verify: get_positions 1 position, koi pending order
  nahi. Balance **€1,129.23**, equity €1,129.01.
- Lesson: raat bhar ke purane trades mein TP sirf 2 aaye,
  gold SL ne raat ka result kharab kiya. Session rule ka
  faida saaf hai — dead session mein nayi entries nahi,
  sirf purane trades manage hue.

## Live watcher wake (13:27 PKT) — London window, 11 trades liye

- Triggers (public feed, entries_allowed=true, 28): EURUSD
  SELL asia_break/bb_squeeze/evening_star/m15_swing, GBPUSD
  SELL prev_day_break, USDJPY BUY asia_break + SELL
  rsi_divergence, AUDUSD SELL asia_break, USDCAD BUY
  asia_break/bb_squeeze/h1_bos/prev_day_break, GBPJPY SELL
  h1_bos/prev_day_break, EURJPY SELL rsi50/bb_mean_reversion/
  engulfing, USDCHF BUY macd_flip/bb_squeeze, NZDUSD SELL
  asia_break/prev_day_break + BUY rsi_divergence, EURGBP
  SELL sweep + BUY pin_bar/h1_bos/prev_day_break, XAUUSD
  BUY sweep + SELL round_number_rejection.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,131.31**, 0 positions open (purani EURGBP
  BUY band ho chuki thi), koi pending order nahi. Sab 11
  pairs ke spot + M15/H1 trendbars check kiye. Gold
  cTrader par 3670.83 tha, feed 3693.3 se ~$22.5 neeche —
  gold triggers feed par thay, cTrader par nahi.
- **11 trades liye** (forex 0.01 lot, sab SL 10 / TP 20
  pips, 1:2 R:R, label MUSE-DAILY, numbering
  MUSE-DAILY-20261216-01 se -11):
  1. EURUSD SELL S24 TEST evening_star, level 1.07446,
     entry 1.07228, SL 1.07328, TP 1.07028.
  2. USDJPY BUY S03/S18 CLEAN asia_break, level 162.124,
     entry 162.144, SL 162.044, TP 162.344 — M15 retest
     low 162.127 level ke oopar hold hua.
  3. AUDUSD SELL S03/S18 TEST asia_break, level 0.64115,
     entry 0.64034, SL 0.64134, TP 0.63834.
  4. USDCAD BUY S03/S18 TEST asia_break, level 1.44507,
     entry 1.44544, SL 1.44444, TP 1.44744.
  5. USDCAD BUY S16 TEST h1_bos, level 1.44463,
     entry 1.44546, SL 1.44446, TP 1.44746.
  6. EURJPY SELL S08/S15 TEST engulfing, level 174.133,
     entry 173.853, SL 173.953, TP 173.653.
  7. EURJPY SELL S31/S56 TEST bb_mean_reversion,
     level 174.072, entry 173.864, SL 173.964, TP 173.664.
  8. USDCHF BUY S29/S71 TEST macd_flip, level-less,
     entry 0.87132, SL 0.87032, TP 0.87332.
  9. NZDUSD SELL S03/S18 TEST asia_break, level 0.53405,
     entry 0.53356, SL 0.53456, TP 0.53156.
  10. NZDUSD SELL S05/S19 TEST prev_day_break,
      level 0.53416, entry 0.53355, SL 0.53455, TP 0.53155.
  11. EURGBP SELL S01/S04 TEST sweep, level 0.84029,
      entry 0.83967, SL 0.84067, TP 0.83767 — price ne
      0.84043 sweep karke wapas neeche close diya.
  Correlation note: USD-strong basket hai (EURUSD/AUDUSD/
  NZDUSD SELL, USDCAD/USDCHF BUY) — rule ke mutabiq log
  kiya, skip nahi kiya. 1 CLEAN, 10 TEST (1 level-less).
- **Skip kiye gaye triggers, wajah ke saath:** EURUSD
  asia_break/m15_swing/bb_squeeze SELL — price level se
  10+ pips neeche ja chuka tha, 10-pip SL broken level
  ke ghalat side par parta (wrong-side SL rule), sirf
  evening_star TEST liya. GBPUSD prev_day_break SELL —
  level 1.28139 se ~38 pips neeche, 20-pip limit se
  bahar. GBPJPY h1_bos/prev_day_break SELL — level se
  22-28 pips neeche, 20-pip limit se bahar. USDJPY SELL
  rsi_divergence aur NZDUSD BUY rsi_divergence — liye
  gaye break trades ke opposite hedge thay, skip.
  USDCAD bb_squeeze/prev_day_break aur EURJPY rsi50 —
  2 trades/pair cap poora ho gaya tha. USDCHF
  bb_squeeze BUY — level 0.87109 se sirf ~0.3 pip oopar,
  marginal break rule. EURGBP BUY h1_bos/prev_day_break
  — 12-13 pips past level, SL level ke ghalat side par;
  pin_bar BUY cTrader M15 par confirm nahi hua (rejection
  candle thi). XAUUSD dono triggers — cTrader gold
  3670.83 feed levels 3690.5/3700 se bohat door, gold
  feed se akela kabhi trade nahi hota; cTrader par koi
  saaf gold setup nahi tha.
- Verify: get_positions 11 positions, sab ke SL/TP sahi
  (10/20 pips), koi pending order nahi. Balance
  **€1,131.31**, equity €1,130.08, free margin €999.54.

## Live watcher wake (13:28 PKT, Wed 2026-12-16) — GBPUSD SELL liya

- Trigger (public feed, entries_allowed=true): GBPUSD SELL
  asia_break S03/S18, Asia level 1.27778, feed price 1.2776.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,131.31**, 11 positions open (13:27 wale),
  koi pending order nahi. GBPUSD cTrader spot 1.27705 —
  level se 7.3 pips neeche (20-pip limit ke andar, 1 pip
  se zyada, marginal nahi). M15 closes level ke neeche
  thay (1.27696, 1.27747), M5 retest high 1.27791 reject
  hua, H1/H4 downtrend. SL 1.27803 level ke oopar
  (sahi side) parta hai, normal retest SL nahi marega.
- Management: koi breakeven nahi — sab 11 open trades
  +10 pips se neeche thay (sab se zyada USDCHF BUY
  +4.7 pips). Koi idea dead nahi, koi close nahi.
- **Trade liya:** GBPUSD SELL S03/S18 TEST asia_break,
  level 1.27778, entry 1.27703, SL 1.27803 (10 pips),
  TP 1.27503 (20 pips), 0.01 lot, label MUSE-DAILY,
  clientOrderId MUSE-DAILY-20261216-12. TEST is liye ke
  entry retest par nahi, break ke 7.5 pips baad hai.
  Correlation: USD-strong basket mein ek aur SELL —
  log kiya, skip nahi kiya. Baaki 10 pairs abhi 13:27
  wake par judge ho chuke thay, koi naya setup nahi;
  gold cTrader 3672.19 par koi saaf setup nahi.
- Verify: get_positions 12 positions, sab ke SL/TP sahi,
  koi pending order nahi. Balance **€1,131.31**,
  equity €1,130.88, free margin €988.43.

## London scan (13:27 PKT, Wed 2026-12-16) — watcher ke 12 trades, scan ne duplicate nahi liya

- Balance **€1,131.31**, equity €1,130.96, login
  5944336 demo. Purani EURGBP BUY TP par band hui,
  net +€2.08. Sab 11 pairs H4/H1/M15/M5 scan kiye —
  London mein USD strong move tha.
- Live watcher usi waqt 12 trades le chuka tha (IDs
  MUSE-DAILY-20261216-01 se -12: EURUSD SELL 1.07228,
  USDJPY BUY 162.144 CLEAN, AUDUSD SELL 0.64034,
  USDCAD BUY 1.44544/1.44546, EURJPY SELL
  173.853/173.864, USDCHF BUY 0.87132, NZDUSD SELL
  0.53356/0.53355, EURGBP SELL 0.83967, GBPUSD SELL
  1.27703; sab SL 10 / TP 20 pips, 1 CLEAN + 11 TEST).
  Mere scan candidates inhi pair/direction par thay,
  anti-duplicate rule par scan ne koi nayi entry nahi
  li. EURUSD order koshish par clientOrderId watcher
  ke -01 se takraya — cTrader ne original order wapas
  diya, duplicate nahi bana.
- GBPJPY Asia low se 33+ pips neeche (20-pip limit se
  bahar) aur gold Asia low/prev day low ke paas
  wrong-side SL ke saath tha — dono par valid setup
  nahi, skip. Management: koi trade +10 pips par nahi
  tha, koi breakeven/close nahi. Verify: 12 positions
  open, sab SL/TP sahi, koi pending order nahi.

## Live watcher wake (13:30 PKT) — 4 TEST trades liye

- Triggers (public feed, entries_allowed=true, 20): EURUSD
  SELL macd_flip S29/S71 + pin_bar S23, GBPUSD BUY
  bb_mean_reversion S31/S56, USDJPY SELL rsi_bounce
  S55/S70, AUDUSD BUY bb_mean_reversion S31/S56, USDCAD
  BUY macd_flip S29/S71, GBPJPY BUY sweep S01/S04 +
  bb_mean_reversion S31/S56 + round_number_rejection S35,
  EURJPY SELL ema9_21_cross S66/S54 + m15_swing_break
  S02/S16, USDCHF SELL sweep/rsi_bounce/bb_mean_reversion,
  NZDUSD BUY rsi_bounce/bb_mean_reversion, EURGBP SELL
  rsi_bounce/bb_mean_reversion/engulfing S08/S15, XAUUSD
  SELL pin_bar S23.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,131.31**, 12 positions open (13:27/13:28
  walay), koi pending order nahi. Sab 11 pairs ke spot
  check kiye; EURUSD, GBPJPY, EURGBP, XAUUSD ke M15
  trendbars bhi. Gold cTrader par 3671.48 tha, feed
  3693.1 / level 3695.5 se ~$22-24 neeche.
- Management: koi breakeven nahi — sab 12 open trades
  +10 pips se neeche thay (sab se zyada USDCHF BUY
  +4.8 pips). Koi idea dead nahi, koi close nahi.
- **4 trades liye** (forex 0.01 lot, sab SL 10 / TP 20
  pips, 1:2 R:R, label MUSE-DAILY, numbering
  MUSE-DAILY-20261216-13 se -16, sab TEST):
  13. EURUSD SELL S29/S71 TEST macd_flip, level-less,
      entry 1.07243, SL 1.07343, TP 1.07043.
  14. GBPJPY BUY S35 TEST round_number_rejection,
      level 207.000, entry 207.055, SL 206.955,
      TP 207.255 — M15 low 206.992 ne 207 round number
      reject kiya, counter-trend TEST hai.
  15. GBPJPY BUY S31/S56 TEST bb_mean_reversion,
      level 207.067, entry 207.051, SL 206.951,
      TP 207.251.
  16. EURGBP SELL S08/S15 TEST engulfing, level
      0.84040, entry 0.83962, SL 0.84062, TP 0.83762 —
      M15 bearish engulfing 0.84043 high se confirm hua.
  Correlation note: GBPJPY BUY, GBPUSD SELL aur EURJPY
  SELL ke khilaf JPY-weak side hai — log kiya, skip
  nahi kiya. 0 CLEAN, 4 TEST (1 level-less).
- **Skip kiye gaye triggers, wajah ke saath:** EURUSD
  pin_bar SELL — level 1.07354 se price 11+ pips neeche
  ja chuka tha, 10-pip SL level ke ghalat side par
  parta (wrong-side SL rule), macd TEST liya. GBPUSD
  BUY, USDJPY SELL, AUDUSD BUY, USDCHF SELL (teeno),
  NZDUSD BUY (dono) — sab open trades ke opposite
  hedge thay, skip. USDCAD BUY macd, EURJPY SELL
  (dono) — 2 trades/pair cap poora ho gaya tha; EURJPY
  ema cross S66/S54 waisay bhi S54 confirmation-only
  hai. GBPJPY sweep BUY — 2 trades/pair cap poora,
  round + bb liye. EURGBP rsi_bounce/bb SELL — cap
  poora, engulfing liya. XAUUSD pin_bar SELL — cTrader
  gold 3671.48 feed level 3695.5 se bohat door, gold
  feed se akela kabhi trade nahi hota; cTrader M15 par
  koi saaf gold setup nahi tha.
- Verify: get_positions 16 positions, sab ke SL/TP
  sahi (10/20 pips), koi pending order nahi. Balance
  **€1,131.31**, equity €1,130.65, free margin €944.38.

## 2026-12-16 Live watcher wake (13:31 PKT) — 2 TEST trades liye

- Triggers (entries_allowed=true): EURUSD SELL prev_day_break
  S05/S19 level 1.07285, GBPJPY SELL asia_break S03/S18 level
  207.085, USDCHF BUY asia_break S03/S18 level 0.87114,
  XAUUSD SELL asia_break S03/S18 level 3690.5.
- cTrader verify: login 5944336 demo, balance **€1,131.31**,
  16 positions open. EURUSD 1.07232, GBPJPY 207.067, USDCHF
  0.87171, gold 3669.80 (feed level se ~$20.7 neeche).
  Management: koi trade +10 pips par nahi tha, koi breakeven
  ya close nahi.
- **Trades liye** (0.01 lot, SL 10 / TP 20 pips, dono TEST):
  17. EURUSD SELL S05/S19 prev_day_break, level 1.07285,
      entry 1.07219, SL 1.07319, TP 1.07019.
  18. USDCHF BUY S03/S18 asia_break, level 0.87114,
      entry 0.87181, SL 0.87081, TP 0.87381.
  Correlation: USD-strong basket — log kiya, skip nahi kiya.
- **Skip:** GBPJPY SELL — open GBPJPY BUY trades ke opposite
  hedge. XAUUSD SELL — cTrader gold feed level se bohat door,
  koi saaf setup nahi.
- Verify: 18 positions, SL/TP sahi, koi pending order nahi.
  Balance **€1,131.31**, equity €1,131.78.

## 2026-12-16 Live watcher wake (13:32 PKT) — XAUUSD BUY trigger skip, koi trade nahi

- Trigger (entries_allowed=true): XAUUSD BUY bb_mean_reversion
  S31/S56, level 3691.12, feed price 3690.6.
- cTrader verify: login 5944336 demo, balance **€1,131.31**,
  equity €1,132.58, 18 positions open, koi pending order
  nahi. Gold cTrader par 3666.17 — feed level se ~$25
  neeche; gold feed se akela kabhi trade nahi hota. cTrader
  M15/M5/H1 neeche thay, last M15 close 3666.17 aur low
  3665.89 naya low tha, koi mean-reversion shift candle
  confirm nahi hui.
- Management: koi trade +10 pips par nahi tha (sab se zyada
  GBPJPY BUY takreeban +5.5 pips), koi breakeven ya close nahi.
- **Skip:** XAUUSD BUY — feed/cTrader farq aur cTrader par
  setup confirm nahi. Baaki 10 pairs 13:27-13:31 wakes par
  judge ho chuke thay, koi naya setup nahi.
- Verify: 18 positions, SL/TP sahi, balance **€1,131.31**.

## 2026-12-16 Live watcher wake (13:33 PKT) — USDCAD pin_bar skip

- Trigger: USDCAD BUY pin_bar S23, level 1.44440, feed
  1.44560, entries_allowed=true.
- cTrader: login 5944336 demo, balance **€1,131.31**,
  equity €1,132.58, 18 positions open. USDCAD 1.44567,
  M15 pin candle confirm (low 1.44476), H1/H4 up.
- Management: koi breakeven nahi (sab +10 pips se neeche,
  sab se zyada EURJPY SELL +7.1 pips), koi close nahi.
- **Skip:** USDCAD BUY S23 — 2 USDCAD BUY trades pehle se
  open hain (1.44544, 1.44546), ye usi move ka pin bar
  hai, naya fresh level nahi; anti-duplicate/no-chase par
  skip. Baaki pairs judge ho chuke thay, gold 3664.18 par
  koi saaf setup nahi. Koi trade nahi liya.
## Live watcher wake (14:27 PKT) — USDCAD breakeven, 2 EURJPY TEST trades liye

- Triggers (public feed, entries_allowed=true, 12): EURUSD
  SELL h1_bos S16, GBPUSD BUY engulfing S08/S15, USDJPY
  SELL macd_flip S29/S71 + pin_bar S23, GBPJPY BUY
  rsi_bounce S55/S70, EURJPY SELL rsi_divergence S28 +
  h1_bos S16, USDCHF BUY engulfing S08/S15 + SELL
  pin_bar S23, EURGBP SELL rsi50_cross S69 + macd_flip
  S29/S71, XAUUSD SELL h1_bos S16.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,132.10**, equity €1,135.22, 14 positions
  open, koi pending order nahi. Sab 11 pairs ke spot +
  M15/H1 trendbars check kiye: EURUSD 1.07185, GBPUSD
  1.27744, USDJPY 162.083, GBPJPY 207.049, EURJPY
  173.729, USDCHF 0.87164, EURGBP 0.83906, gold
  3653.93 (feed 3680.6 se ~$27 neeche).
- Management: **USDCAD dono BUY breakeven par** —
  1.44544 wala +10.7 pips par SL 1.44544 / TP 1.44744,
  1.44546 wala +10.5 pips par SL 1.44546 / TP 1.44746.
  Baaki sab +10 pips se neeche thay, koi idea dead
  nahi, koi close nahi.
- **2 trades liye** (forex 0.01 lot, SL 10 / TP 20 pips,
  1:2 R:R, label MUSE-DAILY, numbering -19 se -20,
  dono TEST):
  19. EURJPY SELL S16 TEST h1_bos, level 173.812,
      entry 173.747, SL 173.847 (level ke oopar, sahi
      side), TP 173.547 — price level se ~6.5 pips
      neeche tha, 20-pip limit ke andar.
  20. EURJPY SELL S28 TEST rsi_divergence, level
      174.133, entry 173.742, SL 173.842, TP 173.542.
  Correlation note: EUR-weak/JPY side, EURUSD/EURGBP
  SELL basket ke saath hai — log kiya, skip nahi kiya.
- **Skip kiye gaye triggers, wajah ke saath:** EURUSD
  S16 SELL — 3 EURUSD SELL pehle se open hain aur
  10-pip SL level 1.07285 par hi parta (wrong-side
  SL rule), duplicate/chase. GBPUSD BUY engulfing,
  USDJPY SELL dono, USDCHF SELL pin_bar — open trades
  ke opposite hedge, skip. USDCHF BUY engulfing — 2
  USDCHF BUY pehle se open, cTrader M15 par engulfing
  confirm bhi nahi hua. EURGBP SELL dono — 2 EURGBP
  SELL pehle se open, usi move ka duplicate. GBPJPY
  BUY rsi_bounce — 13:30 wale GBPJPY BUY trades usi
  207.00 level par SL ho chuke thay, fresh level ke
  baghair chase re-entry nahi li. XAUUSD SELL h1_bos
  — cTrader gold 3653.93 feed level 3690.5 se bohat
  door, gold feed se akela kabhi trade nahi hota;
  cTrader par price girne ke baad bounce mein tha,
  koi saaf fresh gold setup nahi. Baaki pairs
  (AUDUSD/USDCAD/NZDUSD) par open trades usi setup
  ke thay, koi naya setup nahi.
- Verify: get_positions 16 positions, sab ke SL/TP
  sahi (10/20 pips, USDCAD breakeven), koi pending
  order nahi. Balance **€1,132.10**, equity €1,133.12,
  free margin €914.04.

## 2026-12-16 Live watcher wake (14:30 PKT) — GBPJPY SELL TEST liya

- Triggers (entries_allowed=true, 9): EURUSD BUY S31/S56 +
  S08/S15, GBPUSD BUY S23, USDCAD SELL S31/S56, GBPJPY SELL
  S23 pin_bar level 207.130, EURJPY BUY S55/S70 + S31/S56,
  USDCHF SELL S08/S15, EURGBP BUY S69.
- cTrader verify: login 5944336 demo, balance **€1,132.10**,
  16 positions open. GBPJPY M15 pin high 207.131 close
  207.052 confirm hua, H1 downtrend. Gold 3658.85, koi saaf
  setup nahi.
- Management: koi naya breakeven nahi (USDCAD dono pehle se
  breakeven), koi close nahi.
- **Trade liya:** 21. GBPJPY SELL S23 TEST pin_bar, level
  207.131, entry 207.043, SL 207.143, TP 206.843, 0.01 lot,
  MUSE-DAILY-20261216-21. Correlation log kiya, skip nahi.
- **Skip:** baaki 8 triggers open trades ke opposite hedge
  thay. USDJPY/AUDUSD/NZDUSD par koi naya setup nahi.
- Verify: 17 positions, sab SL/TP sahi, balance
  **€1,132.10**, equity €1,134.80, free margin €903.80.

## 2026-12-16 Live watcher wake (14:31 PKT) — AUDUSD/XAUUSD skip, koi trade nahi

- Triggers (entries_allowed=true): AUDUSD BUY rsi_bounce
  S55/S70, AUDUSD BUY round_number_rejection S35 level
  0.64000, XAUUSD SELL prev_day_break S05/S19 level 3677.10.
- cTrader verify: login 5944336 demo, balance **€1,132.10**,
  equity €1,133.12, 17 positions open, koi pending order
  nahi. AUDUSD 0.64028, gold 3660.79; dono ke H4/H1/M15/M5
  aur sab 11 pairs ke spot check kiye.
- Management: koi naya breakeven nahi (USDCAD dono pehle se
  breakeven, baaki sab +10 pips se neeche), koi close nahi.
- **Skip:** AUDUSD BUY dono open AUDUSD SELL 0.64034 ke
  opposite hedge thay. XAUUSD SELL par cTrader gold level
  3677.10 se takreeban $16.3 neeche tha — $4 SL level ke
  ghalat side par parta, entry chase hoti, aur price
  3648.28 low se bounce mein tha; koi fresh retest/shift
  nahi. Baaki pairs par koi naya setup nahi.
- Verify: 17 positions, sab SL/TP sahi, balance
  **€1,132.10**, equity €1,133.12.

## Live watcher wake (2026-12-16 14:33 PKT) — GBPUSD/GBPJPY retest skip

- Triggers: GBPUSD SELL retest S06/S18 level 1.27778, GBPJPY
  SELL retest S06/S18 level 207.085 (entries_allowed=true).
- cTrader verify: session active, login 5944336 demo,
  GBPUSD 1.27783 aur GBPJPY 207.141 — dono price apne retest
  level ke oopar wapas thay, retest hold nahi hua. GBPUSD
  SELL (1.27703) aur GBPJPY SELL (207.043) isi doran SL par
  band hue. Koi naya breakeven nahi (USDCAD dono pehle se
  breakeven), koi close nahi kiya.
- **Skip:** dono triggers — level reclaim ho chuka tha aur
  fresh level ke baghair SL ke baad chase re-entry rule ke
  khilaf hai. Baaki pairs par koi naya setup nahi, gold
  3666.09 par koi saaf setup nahi.
- Verify: 15 positions open, SL/TP sahi, koi pending order
  nahi. Balance **€1,130.39**, equity €1,130.09.

## Live watcher wake (2026-12-16 14:34 PKT) — XAUUSD BUY triggers skip

- Triggers: XAUUSD BUY pin_bar S23 level 3667.70 aur BUY
  prev_day_sweep S05/S19 level 3677.10, feed price 3677.3
  (entries_allowed=true).
- cTrader verify: session active, login 5944336 demo, gold
  3660.89 — feed se takreeban $16.4 neeche, sweep level se
  takreeban $16.2 neeche. M15 par pin bar confirm nahi hua
  (pichli candle low 3648.28 close 3656.23 bearish, maujooda
  candle 3666.83 high se wapas 3660.91), H1/H4 downtrend.
  Koi naya breakeven nahi (USDCAD dono pehle se breakeven,
  baaki sab +10 pips se neeche), koi close nahi.
- **Skip:** dono gold triggers — feed wala setup cTrader par
  confirm nahi, 3648.28 low se takreeban $12.6 oopar bounce
  chase hoti aur koi fresh retest/shift level nahi tha;
  gold feed se akela kabhi trade nahi hota. Baaki pairs par
  koi naya setup nahi.
- Verify: 15 positions open, SL/TP sahi, koi pending order
  nahi. Balance **€1,130.39**, equity €1,131.34.

## 2026-12-16 Live watcher wake (14:36 PKT) — EURJPY retest skip, koi trade nahi

- Trigger (public feed, entries_allowed=true): EURJPY SELL
  retest S06/S18, level 173.812, feed price 173.798.
- cTrader verify: session active, login 5944336 demo, balance
  **€1,130.39**, equity €1,131.30, free margin €924.13, 15
  positions open, koi pending order nahi. Sab 11 pairs ke
  spot check kiye: EURUSD 1.07198, GBPUSD 1.27809, USDJPY
  162.100, AUDUSD 0.64053, USDCAD 1.44634, GBPJPY 207.176,
  EURJPY 173.767, USDCHF 0.87152, NZDUSD 0.53374, EURGBP
  0.83874, gold 3660.20. EURJPY ke H4/H1/M15/M5 trendbars
  bhi check kiye: H1/H4 downtrend, maujooda M15 candle high
  173.807, close 173.774 — price level 173.812 ke qareeb
  wapas aaya tha lekin retest rejection/hold abhi confirm
  nahi hua tha.
- Management: koi naya breakeven nahi — USDCAD dono BUY pehle
  se breakeven par thay, baaki sab +10 pips se neeche thay
  (sab se zyada EURGBP SELL takreeban +9.2 pips). Koi idea
  dead nahi, koi close nahi.
- **Skip:** EURJPY SELL S06/S18 retest — isi level 173.812
  par 14:27 wala S16 SELL (entry 173.747, SL 173.847, TP
  173.547) pehle se open hai, aur dusra EURJPY SELL S28
  (entry 173.742) bhi open hai. Ye usi move/setup ka
  duplicate hai, koi fresh level nahi — anti-duplicate /
  no-chase rule par teesri same-direction entry nahi li.
  Baaki 10 pairs 14:27-14:34 wakes par judge ho chuke thay,
  spot par koi naya S01-S150 setup nahi bana. Gold 3660.20
  par koi saaf fresh setup nahi; gold feed se akela kabhi
  trade nahi hota.
- Verify: 15 positions, sab ke SL/TP sahi (10/20 pips,
  USDCAD breakeven), koi pending order nahi. Balance
  **€1,130.39**, equity €1,131.30.

## 2026-12-16 Live watcher wake (16:58 PKT) — 4 TEST trades liye

- Triggers (entries_allowed=true, 12): USDJPY SELL S69,
  AUDUSD SELL S13/S57 level 0.64045, USDCAD SELL S29/S71 +
  S24 aur BUY S13/S57 level 1.44612, EURJPY SELL S05/S19
  level 173.561 + S35 level 173.500, EURGBP BUY S23,
  XAUUSD BUY S55/S70 + S28 + S29/S71 aur SELL S13/S57.
- cTrader verify: login 5944336 demo, balance **€1,135.95**,
  7 positions open thay, koi pending order nahi. Gold
  cTrader par 3657.48 tha, feed 3677.5 se takreeban $20
  neeche; M15 bounce 3648.28 low se confirm kiya. Koi naya
  breakeven nahi (USDCAD BUY pehle se breakeven), koi close
  nahi.
- **Trades liye (sab TEST, MUSE-DAILY-20261216-22 se -25):**
  22. USDJPY SELL S69 rsi50_cross level-less swing 162.137,
      entry 161.955, SL 162.055, TP 161.755.
  23. AUDUSD SELL S13/S57 fvg_return level 0.64045,
      entry 0.64011, SL 0.64111, TP 0.63811.
  24. USDCAD BUY S13/S57 fvg_return level 1.44612,
      entry 1.44619, SL 1.44519, TP 1.44819.
  25. XAUUSD BUY S29/S71 macd_flip level 3648.28,
      entry 3657.25, SL 3653.25, TP 3665.25 (volume 100).
  Correlation log kiya, skip nahi kiya.
- **Skip:** USDCAD SELL dono aur EURGBP BUY open trades ke
  opposite hedge thay. EURJPY SELL dono par price levels
  se 13.8-19.9 pips neeche tha aur 10-pip SL level ke
  ghalat side par parta (wrong-side SL rule). Gold SELL
  liye gaye BUY ke opposite tha aur feed level cTrader se
  door tha; baaki gold BUY triggers usi bounce ke thay.
  Baaki pairs par koi naya fresh setup nahi bana.
- Verify: 11 positions open, sab SL/TP sahi, koi pending
  order nahi. Balance **€1,135.95**, equity €1,135.56,
  free margin €984.85.

## Live watcher wake (17:00 PKT) — 2 TEST trades liye

- Triggers (public feed, entries_allowed=true, 9): EURUSD BUY
  pin_bar S23 level 1.07043, USDJPY SELL m15_swing_break
  S02/S16 level 162.016, AUDUSD BUY round_number_rejection
  S35 level 0.64000, USDCAD BUY pin_bar S23 level 1.44560,
  GBPJPY SELL m15_swing_break S02/S16 level 206.800,
  NZDUSD SELL fvg_return S13/S57 level 0.53377, EURGBP BUY
  rsi50_cross S69 + engulfing S08/S15 level 0.83846,
  XAUUSD SELL round_number_rejection S144 level 3680.0.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,135.95**, equity €1,135.77, 11 positions
  open, koi pending order nahi. Sab 11 pairs ke spot +
  EURUSD/USDJPY/GBPJPY/XAUUSD ke M15/H1/M5 check kiye:
  EURUSD 1.07024 (M15 pin candle low 1.07011, close
  1.07035, day low ke qareeb; H1 downtrend, is liye TEST),
  USDJPY 161.942 (level 162.016 se takreeban 7.4 pips
  neeche, M15/H1 neeche), GBPJPY 206.494 (level 206.800
  se takreeban 30.6 pips neeche), gold 3656.68 (feed
  level 3680 se takreeban $23 neeche).
- Management: koi naya breakeven nahi — USDCAD pehla BUY
  pehle se breakeven par tha, baaki sab +10 pips se
  neeche thay. Koi idea dead nahi, koi close nahi.
- **2 trades liye** (forex 0.01 lot, SL 10 / TP 20 pips,
  1:2 R:R, label MUSE-DAILY, numbering -26 se -27, dono
  TEST — retest/zone confirm ke baghair):
  26. EURUSD BUY S23 TEST pin_bar, level 1.07011
      (cTrader pin low), entry 1.07017, SL 1.06917
      (level ke neeche sahi side), TP 1.07217.
  27. USDJPY SELL S02/S16 TEST m15_swing_break, level
      162.016, entry 161.946, SL 162.046 (level ke
      oopar sahi side), TP 161.746. Ye 16:58 wale
      USDJPY SELL S69 se alag family aur fresh level
      hai, is liye dusri entry li.
  Correlation note: EURUSD BUY aur USDJPY SELL dono
  USD-weak side hain — log kiya, skip nahi kiya.
- **Skip kiye gaye triggers, wajah ke saath:** AUDUSD
  BUY S35 aur EURGBP BUY dono (S69, S08/S15) — open
  AUDUSD/EURGBP SELL trades ke opposite hedge. USDCAD
  BUY S23 aur NZDUSD SELL S13/S57 — dono pairs mein 2
  same-direction trades pehle se open hain, usi move
  ka duplicate, fresh level nahi. GBPJPY SELL S02/S16
  — price broken level se takreeban 30.6 pips neeche
  tha, 20-pip break-distance limit se bahar aur
  10-pip SL level ke ghalat side par parta
  (wrong-side SL rule), chase entry hoti. XAUUSD SELL
  S144 — cTrader gold 3656.68 feed level 3680 se
  takreeban $23 neeche, gold feed se akela kabhi
  trade nahi hota, aur open gold BUY ke opposite
  hedge banta; cTrader par koi saaf fresh gold SELL
  setup nahi tha. Baaki pairs (GBPUSD/EURJPY/USDCHF)
  par spot check mein koi naya fresh S01-S150 setup
  nahi bana jo open trades se alag ho.
- Verify: get_positions 13 positions, sab ke SL/TP
  sahi (forex 10/20 pips, gold $4/$8, USDCAD pehla
  BUY breakeven), koi pending order nahi. Balance
  **€1,135.95**, equity €1,133.01, free margin €962.96.

## 2026-12-16 Afternoon scan (16:58 PKT) — watcher 6 trades, scan 3 breakeven

- cTrader verify: login 5944336 demo, balance
  **€1,135.95**. Scan ke doran watcher ne 6 TEST trades
  liye (IDs -22 se -27: USDJPY SELL S69 161.955,
  AUDUSD SELL S13/S57 0.64011 level 0.64045, USDCAD BUY
  S13/S57 1.44619 level 1.44612, gold BUY S29/S71
  3657.25 level 3648.28, EURUSD BUY S23 1.07017 level
  1.07011, USDJPY SELL S02/S16 161.946 level 162.016).
  Aaj kul 27 entries, next ID -28.
- Scan: sab 11 pairs H4/H1/M15/M5 + spot check kiye.
  Scan ke candidates watcher trades ke opposite hedge
  thay, anti-duplicate par koi nayi entry nahi li.
  GBPUSD/GBPJPY/EURJPY SELL breaks par SL level ke
  ghalat side par parta tha (wrong-side SL rule).
- **Management:** AUDUSD SELL 0.64034 aur EURGBP SELL
  0.83967/0.83962 breakeven par kiye (teeno +10 pips
  se oopar gaye thay, TP waisay hi). USDCAD pehle se
  breakeven. USDCHF BUY +13.6 pips gaya tha lekin
  price entry se neeche aa chuka tha, is liye original
  SL/TP rakha — breakeven wala lamha watcher se miss
  hua, lesson note kiya.
- Verify: 13 positions open, sab SL/TP sahi, koi
  pending order nahi. Balance **€1,135.95**, equity
  €1,132.78, free margin €962.73.

## Live watcher wake (2026-12-16 17:01 PKT) — EURUSD SELL fvg_return skip, koi trade nahi

- Trigger (public feed, entries_allowed=true): EURUSD SELL
  fvg_return S13/S57, level 1.07101, feed price 1.07080.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,135.95**, equity €1,132.88, free margin
  €962.83, 13 positions open, koi pending order nahi.
  Sab 11 pairs ke spot check kiye: EURUSD 1.07029,
  GBPUSD 1.27495, USDJPY 161.957, AUDUSD 0.64000,
  USDCAD 1.44599, GBPJPY 206.485, EURJPY 173.340,
  USDCHF 0.87082, NZDUSD 0.53342, EURGBP 0.83947,
  gold 3654.29. EURUSD ke H4/H1/M15/M5 trendbars bhi
  check kiye: H1/H4 downtrend, lekin M15 price din ke
  low 1.07011 ke oopar 1.07015-1.07053 range mein base
  bana raha tha, FVG level 1.07101 tak return confirm
  nahi hua.
- Management: koi naya breakeven nahi — AUDUSD pehla
  SELL, USDCAD pehla BUY aur dono EURGBP SELL pehle se
  breakeven par thay, baaki sab +10 pips se neeche thay
  (sab se zyada USDCAD pehla BUY takreeban +5.5 pips).
  Koi idea dead nahi, koi close nahi.
- **Skip:** EURUSD SELL S13/S57 — cTrader price 1.07029
  level 1.07101 se takreeban 7.2 pips neeche aur din ke
  low 1.07011 ke qareeb tha, yani FVG return par
  rejection confirm nahi hua aur entry low par chase
  hoti. Is ke ilawa 17:00 wala EURUSD BUY S23 (entry
  1.07017, level 1.07011) pehle se open hai; SELL us ke
  opposite hedge banta, is liye skip kiya. Baaki 10
  pairs 16:58-17:00 wakes par judge ho chuke thay,
  spot par koi naya fresh S01-S150 setup nahi bana jo
  open trades se alag ho. Gold 3654.29 par open gold
  BUY ke opposite koi saaf fresh SELL setup nahi tha;
  gold feed se akela kabhi trade nahi hota.
- Verify: 13 positions, sab ke SL/TP sahi (forex 10/20
  pips, gold $4/$8, breakeven wale entry par), koi
  pending order nahi. Balance **€1,135.95**, equity
  €1,132.88.

## 2026-12-16 Live watcher wake (17:08 PKT) — USDCHF BUY TEST liya

- Trigger: USDCHF BUY fvg_return S13/S57, level 0.87101,
  entries_allowed=true. cTrader verify: session active,
  login 5944336 demo, balance **€1,129.38**, 5 positions
  open. USDCHF spot 0.87148, H4/H1 uptrend, M15/M5 price
  FVG level ke qareeb 0.87089-0.87099 low se bounce kar
  raha tha. Sab 11 pairs ke spot check kiye, gold
  3638.66.
- Management: koi breakeven nahi — sab open trades
  +10 pips se neeche thay. Koi close nahi.
- **Trade liya:** USDCHF BUY S13/S57 TEST fvg_return,
  level 0.87101, entry 0.87151, SL 0.87051 (10 pips),
  TP 0.87351 (20 pips), 0.01 lot, label MUSE-DAILY,
  clientOrderId MUSE-DAILY-20261216-28. TEST is liye
  ke entry level se takreeban 5 pips oopar hai. Pehle
  open USDCHF BUY S29/S71 se alag family/fresh level.
- Baaki 10 pairs par koi naya fresh setup nahi bana;
  gold par cTrader par saaf setup confirm nahi hua,
  gold feed se akela kabhi trade nahi hota.
- Verify: 6 positions, sab ke SL/TP sahi (10/20 pips),
  koi pending order nahi. Balance **€1,129.38**,
  equity €1,129.06.

## 2026-12-16 18:23 PKT — Live watcher, 6 TEST trades

Balance €1,129.38, equity €1,127.84, 12 positions open
(ek USDCHF BUY New York scan ne ID -28 par liya tha).
Watcher trades (sab TEST, forex SL 10 / TP 20 pips, gold
SL $4 / TP $8): USDCAD SELL S05/S19 level 1.44547 entry
1.44452 SL 1.44552 TP 1.44252; GBPJPY BUY S29/S71 level
206.379 entry 206.787 SL 206.687 TP 206.987; EURJPY BUY
S23 level 173.381 entry 173.466 SL 173.366 TP 173.666;
EURGBP SELL S28 level 0.83981 entry 0.83889 SL 0.83989
TP 0.83689; XAUUSD SELL S29/S71 level 3634.89 entry
3639.51 SL 3643.51 TP 3631.51 (cTrader par downtrend
confirm, feed se akela nahi); GBPUSD BUY S08/S15 level
1.27593 entry 1.27597 SL 1.27497 TP 1.27797. Skip:
AUDUSD BUY aur USDCHF SELL open trades ke opposite
hedge, GBPJPY SELL / EURGBP BUY fvg opposite hedge,
baaki triggers usi move ke thay. Koi breakeven nahi
bana, koi close nahi.

## 2026-12-16 18:23 PKT — New York scan, 1 breakeven + 1 TEST trade

Balance €1,129.38, equity €1,127.38, 13 positions open.
Watcher scan ke doran 7 TEST trades le gaya (IDs -28 se
-34, tafseel oopar), scan ne un ka duplicate nahi liya.
Management: USDCHF pehla BUY 0.87132 breakeven par
(SL 0.87132, TP 0.87332) — pehle +13.6 pips gaya tha.
Scan trade: USDJPY BUY S02/S16 TEST swing_reclaim,
level 162.016, entry 162.068, SL 161.968, TP 162.268,
clientOrderId MUSE-DAILY-20261216-35 — price ne swing
level reclaim kiya, H1/H4 uptrend, retest confirm nahi
is liye TEST. USDCAD SELL aur gold SELL candidates
watcher pehle le gaya tha, duplicate skip. Sab SL/TP
verify (forex 10/20 pips, gold $4/$8), koi pending
order nahi.
  ne nahi liya tha).

## Live watcher wake (19:08 PKT) — 2 TEST trades liye, 1 breakeven

- Triggers (public feed, entries_allowed=true, 11): USDJPY BUY
  S35 level 162.00, AUDUSD SELL S23 level 0.64066, USDCAD BUY
  S06/S18 retest level 1.44507 + S31/S56 bb level 1.44400,
  GBPJPY SELL S35 level 207.00, EURJPY SELL S23 level 173.584,
  NZDUSD SELL S24 level 0.53407 + BUY S13/S57 level 0.53363,
  XAUUSD BUY S55/S70 + S31/S56 + S08/S15 (feed gold 3663.7).
- cTrader verify: session active, login 5944336 demo, balance
  **€1,124.59**, equity €1,126.05, 10 positions open shuru mein,
  koi pending order nahi. Sab 11 pairs spot + trigger pairs
  H1/M15/M5 check: EURUSD 1.07023, GBPUSD 1.27649, USDJPY
  162.068, AUDUSD 0.64012, USDCAD 1.44500, GBPJPY 206.876,
  EURJPY 173.449, USDCHF 0.87198, NZDUSD 0.53353, EURGBP
  0.83842, gold 3640.53 (feed se takreeban $23 neeche — gold
  feed levels istemal nahi kiye, cTrader M15 par 3625.40 low
  se 3641.91 tak ka bounce confirm kiya).
- **Management — 1 breakeven:** GBPJPY BUY 206.787 (S29/S71,
  level 206.379) M15 high 206.979 tak +19.2 pips gaya tha —
  SL entry 206.787 par, TP 206.987 waisa hi, amend verify hua.
  Note: EURJPY BUY 173.466 high 173.590 tak +12.4 pips gaya
  tha lekin check par price 173.449 entry se neeche tha, ab
  breakeven karna trade foran band kar deta, is liye original
  SL 173.366 / TP 173.666 rakha. Baaki trades +10 pips se
  neeche thay, koi idea dead nahi, koi close nahi.
- **2 trades liye** (dono TEST, label MUSE-DAILY, 1:2 R:R):
  36. USDCAD BUY S06/S18 TEST retest, level 1.44507, entry
      1.44486, SL 1.44386 (10 pips, BB level 1.44400 ke
      neeche sahi side), TP 1.44686 (20 pips), 0.01 lot.
      M15 low 1.44365 se bounce, price retest level ke
      qareeb. TEST is liye ke H1 abhi 1.44736 high se
      neeche ki move mein hai, saaf retest-hold confirm
      nahi. S31/S56 usi move ka dusra trigger tha, ek hi
      trade liya.
  37. XAUUSD BUY S08/S15 TEST engulfing, level 3625.40
      (cTrader day low), entry 3637.97, SL 3633.97 ($4),
      TP 3645.97 ($8), volume 100 (1 oz). M15 3625.40 low
      se engulfing bounce 3641.91 close tak cTrader par
      confirm. TEST is liye ke entry low se $12.57 oopar
      hai aur H1 downtrend ke khilaf bounce hai. Feed ke
      rsi/bb triggers usi bounce ke thay, ek hi trade liya.
  Correlation note: USDCAD BUY USD-strong, gold BUY us ke
  opposite side — log kiya, skip nahi kiya.
- **Skip kiye gaye triggers, wajah ke saath:** USDJPY BUY S35
  aur AUDUSD SELL S23 — open USDJPY BUY 162.068 (level
  162.016) aur AUDUSD SELL 0.64011 (level 0.64045) ka usi
  move par duplicate, entry price takreeban wahi. GBPJPY
  SELL S35 aur EURJPY SELL S23 — open GBPJPY/EURJPY BUY
  trades ke opposite hedge. NZDUSD SELL S24 — 2 NZDUSD SELL
  pehle se open, duplicate; NZDUSD BUY S13/S57 un ke
  opposite hedge. Baaki pairs (EURUSD/GBPUSD/USDCHF/EURGBP)
  par spot check mein koi naya fresh S01-S150 setup nahi
  bana jo open trades se alag ho.
- Verify: get_positions 12 positions, sab ke SL/TP sahi
  (forex 10/20 pips, gold $4/$8, GBPJPY breakeven), koi
  pending order nahi. Balance **€1,124.59**, equity
  €1,125.35, free margin €956.19. Aaj kul entries 37,
  next clientOrderId -38 hoga.

## 2026-12-16 Live watcher wake (19:09 PKT) — AUDUSD BUY fvg_return skip, koi trade nahi

- Trigger (public feed, entries_allowed=true): AUDUSD BUY
  fvg_return S13/S57, level 0.64027, feed price 0.64030.
- cTrader verify: session active, login 5944336 demo,
  balance **€1,124.59**, equity €1,126.33, free margin
  €957.17, 12 positions open, koi pending order nahi.
  Sab 11 pairs ke spot check kiye: EURUSD 1.07022,
  GBPUSD 1.27642, USDJPY 162.050, AUDUSD 0.64006,
  USDCAD 1.44467, GBPJPY 206.842, EURJPY 173.431,
  USDCHF 0.87184, NZDUSD 0.53354, EURGBP 0.83844,
  gold 3640.21. AUDUSD H4/H1 downtrend, M15 sideways
  0.63972-0.64047, M5 shift upar confirm nahi.
- Management: koi naya breakeven nahi, sab open trades
  +10 pips se neeche (GBPJPY BUY pehle se breakeven).
  Koi idea dead nahi, koi close nahi.
- **Skip:** AUDUSD BUY S13/S57 — cTrader price 0.64006
  FVG level 0.64027 se takreeban 2.1 pips neeche, shift
  confirm nahi; aur open AUDUSD SELL S13/S57 (entry
  0.64011, level 0.64045) ke opposite hedge banta.
  Baaki 10 pairs par koi naya fresh setup open trades
  se alag nahi bana; gold BUY pehle se open hai.
- Verify: 12 positions, SL/TP sahi, balance
  **€1,124.59**, equity €1,126.33. Next clientOrderId
  -38 hoga.

## 2026-12-16 Live watcher wake (19:12 PKT) — EURJPY SELL fvg_return skip

- Trigger EURJPY SELL S13/S57, level 173.419, feed 173.423,
  entries_allowed=true. cTrader: login 5944336 demo,
  balance **€1,124.59**, equity €1,123.28, 12 positions,
  EURJPY spot 173.412, gold 3636.47.
- Management: koi naya breakeven nahi (sab +10 pips se
  neeche, GBPJPY pehle se breakeven), koi close nahi.
- **Skip:** open EURJPY BUY S23 entry 173.466 level
  173.381 ke opposite hedge, 19:08 par isi wajah se
  skip ho chuka tha, material change nahi. Baaki pairs
  par koi naya fresh setup open trades se alag nahi.
  Aaj kul entries 37, next clientOrderId -38 hoga.

## 2026-12-16 Live watcher wake (19:15 PKT) — 1 TEST trade liya

- Triggers (12, entries_allowed=true): GBPUSD/USDJPY SELL pin_bar
  S23, USDCAD SELL sweep S01/S04 + BUY pin_bar S23, GBPJPY SELL
  S23/S24, EURJPY SELL S24/S35, USDCHF SELL S49, EURGBP SELL
  prev_day_sweep S05/S19 level 0.83850, gold BUY S23/S144 (feed
  3662.6).
- cTrader: login 5944336 demo, balance €1,124.59 shuru mein, 12
  positions, gold cTrader par 3636.62 (feed se $26 neeche). Koi
  breakeven nahi (sab +10 pips se neeche); EURJPY BUY 173.466
  check ke doran SL par band hua, balance €1,123.90.
- **Trade:** EURGBP SELL S05/S19 TEST prev_day_sweep, level
  0.83850, entry 0.83808, SL 0.83908, TP 0.83608, 0.01 lot,
  MUSE-DAILY-20261216-38. H1 neeche, M15 close 0.83837 level ke
  neeche, entry level se 4.2 pips neeche, SL level ke oopar
  sahi side. Open EURGBP SELL S28 se alag family/fresh level.
- Skip: GBPUSD/USDJPY/USDCAD/GBPJPY/EURJPY/USDCHF SELL triggers
  open BUY trades ke opposite hedge; USDCAD BUY aur gold BUY
  open trades ke duplicate (gold feed level cTrader se $23
  door). Baaki pairs par koi naya fresh setup nahi.
- Verify: 12 positions, SL/TP sahi, koi pending nahi. Balance
  **€1,123.90**, equity €1,124.82. Next clientOrderId -39.

## 2026-12-16 Live watcher wake (19:20 PKT) — gold breakeven, 1 TEST trade

- Trigger USDJPY SELL S13/S57 fvg_return, level 162.025,
  entries_allowed=true. cTrader: login 5944336 demo, balance
  €1,123.90 shuru mein, 12 positions, USDJPY spot 162.013,
  gold 3642.24. H4/H1 uptrend, M15/M5 FVG level ke neeche.
- **Breakeven:** gold BUY 3637.97 (S08/S15, level 3625.40)
  +$4.48 par SL entry 3637.97 par, TP 3645.97 waisa hi.
  Check ke doran GBPJPY BUY breakeven par aur USDJPY BUY
  162.068 SL par band hue, balance **€1,123.15**.
- **Trade:** USDJPY SELL S13/S57 TEST fvg_return, level
  162.025, entry 161.978, SL 162.078 (level ke oopar sahi
  side), TP 161.778, 0.01 lot, MUSE-DAILY-20261216-39.
  Open BUY SL par band honay ke baad hedge nahi raha
  (material change); TEST is liye ke H4/H1 uptrend ke
  khilaf counter-trend entry hai.
- Verify: 11 positions, SL/TP sahi, koi pending nahi.
  Balance **€1,123.15**, equity €1,129.89. Next
  clientOrderId -40 hoga.

## 2026-12-16 19:23 PKT watcher — gold SELL skip, GBPUSD breakeven

- Trigger: XAUUSD SELL pin_bar S23, feed level 3664.30.
  cTrader par gold 3644.53 (feed se takreeban $15
  neeche), M15 candle 3636.72 se 3644.00 close —
  rejection confirm nahi, aur SELL open gold BUY
  3637.97 (breakeven par) ke opposite hedge tha,
  is liye skip. Baaki 10 pairs par koi naya fresh
  setup nahi bana jo open trades se alag ho.
- **Breakeven:** GBPUSD BUY 1.27597 (S08/S15, level
  1.27593) +12.5 pips par SL entry 1.27597 par,
  TP 1.27797 waisa hi, amend verify hua.
- Verify: 11 positions, SL/TP sahi, koi pending
  nahi. Balance **€1,123.15**, equity €1,127.54.
  Next clientOrderId -40 hoga.

## 2026-12-16 Live watcher wake (20:17 PKT) — AUDUSD breakeven, 3 TEST trades liye

- Triggers (entries_allowed=true, 16): EURUSD/GBPUSD SELL engulfing
  S08/S15, USDJPY BUY S31/S56 + BUY S08/S15 + SELL S16, AUDUSD SELL
  S28/S29/S35, USDCAD BUY S28/S29/S35 level 1.44500, USDCHF BUY
  S30/S31/S08, NZDUSD SELL S30, XAUUSD SELL S144 feed level 3670.
- cTrader: login 5944336 demo, balance **€1,128.88**, 7 open shuru
  mein. Spot: EURUSD 1.06904, GBPUSD 1.27573, USDCAD 1.44683,
  gold 3629.87 (feed se takreeban $26 neeche).
- **Breakeven:** AUDUSD SELL 0.64011 +10.5 pips par SL entry
  0.64011, TP 0.63811. Baaki +10 se neeche, koi close nahi.
- **Trades (TEST, 0.01 lot, SL 10 / TP 20 pips):** 40. EURUSD SELL
  S08/S15 engulfing level 1.07080, entry 1.06934, SL 1.07034, TP
  1.06734. 41. GBPUSD SELL S08/S15 engulfing level 1.27750, entry
  1.27616, SL 1.27716, TP 1.27416. 42. USDCAD BUY S35/S29
  round_rejection level 1.44500, entry 1.44631, SL 1.44531, TP
  1.44831. Teeno USD-strong correlation log kiya.
- **Skip:** USDJPY/AUDUSD/USDCHF/NZDUSD triggers duplicate cap ki
  wajah se (un pairs par position pehle se open). Gold SELL skip —
  feed level 3670 cTrader par nahi, price day-low 3625.40 support
  ke qareeb, chase hoti.
- Verify: 10 positions, balance **€1,128.88**, equity €1,131.08.
  Aaj kul entries 42, next clientOrderId -43 hoga.

## 2026-12-16 Live watcher wake (20:23 PKT) — GBPUSD BUY skip (duplicate cap)

- Trigger (entries_allowed=true): GBPUSD BUY fvg_return S13/S57,
  feed level 1.27650, feed price 1.27650.
- cTrader: login 5944336 demo, balance **€1,128.88**, equity
  €1,130.64, 10 positions open, koi pending nahi. GBPUSD spot
  1.27647, M15/H1 range 1.2755-1.2778 mein.
- **Management:** koi trade +10 pips par nahi (EURGBP pehla SELL
  +9.2 sab se qareeb, AUDUSD pehle se breakeven), koi close nahi.
- **Skip:** GBPUSD BUY — duplicate cap: GBPUSD SELL 1.27616
  (S08/S15, level 1.27750) pehle se open hai, jab tak woh band na
  ho usi pair par naya entry nahi. Free pairs GBPJPY/EURJPY range
  bounce aur gold 3632.24 (day-low 3625.40 ke qareeb) par koi
  naya fresh setup nahi bana.
- Verify: 10 positions, SL/TP sahi, balance **€1,128.88**.
  Aaj kul entries 42, next clientOrderId -43 hoga.

## 2026-12-16 Live watcher wake (20:24 PKT) — XAUUSD SELL engulfing skip

- Trigger XAUUSD SELL engulfing S08/S15, feed level 3667.20,
  entries_allowed=true. cTrader par session active login
  5944336, balance **€1,128.88**, equity €1,131.90, 10
  positions open, koi pending nahi. Gold spot 3632.78 se
  3630.74 tak gaya; M15 bearish engulfing level 3646.36
  resistance se confirm thi lekin price day-low support
  3625.40 ke qareeb tha — wahan SELL support mein chase hoti
  aur $8 TP support ke paar chahiye tha. Yehi setup 20:17/
  20:23 par skip ho chuka tha, material change nahi, is liye
  skip. Koi trade +10 pips par nahi tha (EURGBP pehla SELL
  takreeban +9.9 pips), koi breakeven/close nahi. Free pairs
  GBPJPY/EURJPY par koi naya fresh setup nahi; baaki pairs
  duplicate cap ke tehet band. Aaj kul entries 42, next
  clientOrderId -43.

## 2026-12-16 Live watcher wake (20:30 PKT) — EURGBP breakeven, EURJPY TEST BUY

- Triggers: USDJPY BUY S69, USDCAD BUY S66/S54, EURJPY BUY
  S55/S70 + S31/S56 + S23, USDCHF BUY S29/S71, NZDUSD SELL
  S29/S71, EURGBP SELL S26 (entries_allowed=true).
- cTrader verify: login 5944336 demo, balance **€1,128.88**,
  10 positions open shuru mein. EURJPY 173.293, gold 3635.59,
  GBPJPY 206.872.
- **Breakeven:** EURGBP SELL 0.83889 (S28, level 0.83981)
  +12.2 pips par SL entry par move, TP 0.83689 waisa hi.
- **Trade 43:** EURJPY BUY S23/S55 TEST pin_bar/rsi_bounce,
  fresh level 173.163 (day low), entry 173.275, SL 173.175,
  TP 173.475, 0.01 lot, clientOrderId MUSE-DAILY-20261216-43.
  M15 pin bar day-low se bounce, lekin H4/H1 downtrend ke
  khilaf counter-trend hai is liye TEST.
- **Skip (duplicate cap):** USDJPY/USDCAD/USDCHF/NZDUSD/
  EURGBP triggers — in pairs par position pehle se open hai.
  GBPJPY aur gold par koi fresh setup nahi bana.
- Verify: 11 positions open, SL/TP sahi, balance **€1,128.88**,
  equity €1,132.41. Next clientOrderId -44 hoga.

## 2026-12-16 Live watcher wake (20:45 PKT) — sab triggers duplicate cap par skip

- Triggers (entries_allowed=true, 10): EURUSD SELL macd_flip
  S29/S71 + BUY bb_mean_reversion S31/S56 + BUY pin_bar S23,
  USDJPY SELL rsi50_cross S69, AUDUSD BUY bb_mean_reversion
  S31/S56 + BUY pin_bar S23, USDCHF SELL bb_mean_reversion
  S31/S56 + SELL engulfing S08/S15, NZDUSD BUY bb_mean_reversion
  S31/S56, EURGBP BUY bb_mean_reversion S31/S56.
- cTrader verify: login 5944336 demo, balance **€1,128.88**,
  11 positions open, koi pending order nahi. Spot: EURUSD
  1.06940, GBPUSD 1.27594, USDJPY 162.012, AUDUSD 0.63915,
  USDCAD 1.44690, GBPJPY 206.716, EURJPY 173.255, USDCHF
  0.87207, NZDUSD 0.53279, EURGBP 0.83812, gold 3628.56.
- Management: koi naya +10 pip breakeven nahi (AUDUSD SELL aur
  EURGBP pehla SELL pehle se breakeven par), koi close nahi.
- Skip (duplicate cap, ek pair par ek open position): EURUSD
  SELL 1.06934, USDJPY SELL 161.978, AUDUSD SELL 0.64011,
  USDCHF BUY 0.87151, 2 NZDUSD SELL aur 2 EURGBP SELL pehle se
  open thay, is liye un pairs ke sab triggers skip hue. Free
  pairs GBPJPY (range 206.65-206.94) aur gold (support
  3625.40 test, saaf shift nahi, pehle judge ho chuka) par
  koi naya fresh setup nahi bana.
- Verify: balance **€1,128.88**, equity €1,131.38, 11
  positions, sab SL/TP sahi. Aaj kul entries 43, next
  clientOrderId -44 hoga. Koi trade/management nahi, chat
  report nahi bheji.

## 2026-12-16 20:46 PKT — USDCAD BUY engulfing skip (duplicate cap)

- Trigger: USDCAD BUY engulfing S08/S15, feed level 1.44590,
  feed price 1.44680, entries_allowed=true.
- cTrader verify: login 5944336 demo, balance **€1,128.88**,
  equity €1,131.72, 11 positions open, koi pending order nahi.
  USDCAD spot 1.44692, H4/H1/M15 oopar — lekin USDCAD BUY
  1.44631 (S35/S29 TEST, level 1.44500, SL 1.44531 / TP
  1.44831) pehle se open hai, duplicate cap ki wajah se dusri
  entry skip ki.
- Management: koi naya trade +10 pips par nahi (AUDUSD SELL
  +9.0 aur EURGBP pehla SELL +7.5 pehle se breakeven par).
  Free pairs GBPJPY (206.696, range) aur gold (3629.22,
  support 3625.40 test, saaf shift nahi) par koi fresh setup
  nahi bana. Aaj kul entries 43, next clientOrderId -44 hoga.
  Koi trade/management nahi, chat report nahi bheji.

## 2026-12-16 Evening scan (20:55 PKT) — 3 breakeven, 3 TEST trades

GBPUSD SELL aur dono NZDUSD SELL +10 pips se oopar gaye, teeno
breakeven par kiye; GBPUSD thodi der baad TP 1.27416 hit kar
gaya. Free pairs par 3 TEST trades: USDJPY BUY 162.116
(S02/S16, level 162.066, SL 162.016 / TP 162.316), GBPJPY SELL
206.578 (S02, level 206.650, SL 206.678 / TP 206.378), gold
SELL 3623.05 (S03/S18, support 3625.40 break, SL 3627.05 /
TP 3615.05). Baaki pairs duplicate cap ki wajah se band thay.
12 positions open, balance €1,129.96, equity €1,134.68. Aaj
kul entries 46.

## Live watcher wake (21:37 PKT) — 3 breakeven, 3 TEST trades liye

- Triggers (public feed, entries_allowed=true, 9): USDJPY BUY
  m15_swing_break S02/S16 level 162.116 + BUY prev_day_break
  S05/S19 level 162.140, GBPJPY SELL macd_flip S29/S71, EURJPY
  BUY rsi_divergence S28 level 173.160 + SELL engulfing S08/S15
  level 173.251, NZDUSD SELL h1_bos S16 level 0.53319, EURGBP
  SELL rsi50_cross S69 + BUY macd_flip S29/S71 + SELL engulfing
  S08/S15 level 0.83887.
- cTrader verify: session active, login 5944336 demo, balance
  **€1,132.41**, equity €1,135.13 shuru mein, 5 positions open
  (USDCHF BUY, EURGBP SELL, USDCAD BUY, USDJPY BUY, GBPJPY
  SELL), koi pending order nahi. Sab 11 pairs spot + trigger/free
  pairs H4/H1/M15/M5 check: EURUSD 1.06730, GBPUSD 1.27313,
  USDJPY 162.166, AUDUSD 0.63801, USDCAD 1.44779, GBPJPY
  206.457, EURJPY 173.082, USDCHF 0.87309, NZDUSD 0.53163,
  EURGBP 0.83831, gold 3615.62.
- **Management — 3 breakeven:** USDCHF BUY 0.87151 spot 0.87309
  par +15.8 pips — SL entry par, TP 0.87351 waisa hi. USDCAD
  BUY 1.44631 spot 1.44779 par +14.8 pips — SL entry par, TP
  1.44831 waisa hi. GBPJPY SELL 206.578 spot 206.457 par
  +12.1 pips — SL entry par, TP 206.378 waisa hi. Teeno amend
  verify hue. USDJPY BUY +5.0 pips, EURGBP SELL -2.3 pips —
  koi idea dead nahi, koi close nahi kiya.
- **3 trades liye** (sab TEST, 0.01 lot, label MUSE-DAILY,
  SL 10 / TP 20 pips, units verify — JPY relative 10000/20000,
  5-digit 100/200):
  47. EURJPY SELL S08/S15 TEST engulfing_break, fresh level
      173.163 (day low jo toot gaya), entry 173.115, SL
      173.215 (level ke oopar sahi side), TP 172.915,
      clientOrderId MUSE-DAILY-20261216-47. H4/H1 downtrend,
      M15 engulfing 173.252 se 173.101 close, entry level se
      4.8 pips neeche. BUY rsi_divergence S28 counter-trend
      tha — trend wali engulfing ko rank diya, ek pair ek
      trade (duplicate cap). TEST: retest-hold confirm nahi.
  48. NZDUSD SELL S16/S02 TEST h1_bos_m15_break, fresh level
      0.53209, entry 0.53184, SL 0.53284 (level ke oopar),
      TP 0.52984, clientOrderId -48. Trigger ka H1 level
      0.53319 entry se 13.5 pips oopar tha — wahan SL
      wrong-side banta, is liye fresh M15 support break
      0.53209 par liya, entry 2.5 pips neeche (marginal
      nahi, 20-pip limit ke andar). TEST: retest nahi aaya.
  49. AUDUSD SELL S08/S15 TEST engulfing, fresh level
      0.63866, entry 0.63830, SL 0.63930 (level ke oopar),
      TP 0.63630, clientOrderId -49. Free pair par glance mein
      mila: H4/H1 downtrend, M15 engulfing 0.63866 se
      0.63770 close, pehla AUDUSD SELL breakeven par band ho
      chuka tha — ye fresh level hai, chase nahi. TEST:
      retest confirm ke baghair engulfing entry.
  Correlation note: teeno naye SELL USD/JPY-strong theme par
  hain, open USDCHF/USDCAD/USDJPY BUY ke saath — log kiya,
  duplicate cap ke andar har pair alag hai, skip nahi kiya.
- **Skip kiye gaye triggers (duplicate cap — ek pair par ek
  open position, 2026-12-16 19:36 PKT):** USDJPY ke dono BUY
  triggers — USDJPY BUY 162.116 pehle se open. GBPJPY SELL
  macd_flip — GBPJPY SELL 206.578 open (ab breakeven par).
  EURGBP ke teeno — EURGBP SELL 0.83808 open. EURJPY BUY
  rsi_divergence — counter-trend, aur EURJPY par SELL trade
  le liya gaya (ek pair ek position).
- Free pairs EURUSD (1.06730), GBPUSD (1.27313) aur gold
  (3615.62): teeno par pehla same-direction trade TP par band
  ho chuka tha aur price day-low par tha — wahan dobara
  SELL chase re-entry hoti, fresh level entry ke qareeb
  nahi tha (engulfing levels 14-18 pips oopar, SL wrong-side
  banta). Gold feed se akela kabhi trade nahi hota. Koi naya
  valid fresh setup nahi bana.
- Verify: get_positions 8 positions, sab ke SL/TP sahi (forex
  10/20 pips, USDCHF/USDCAD/GBPJPY breakeven), koi pending
  order nahi. Balance **€1,132.41**, equity €1,134.37, free
  margin €1,026.06. Aaj kul entries 49, next clientOrderId
  -50 hoga.

## Shadow mode scan — 2026-12-16 21:44 PKT

- Shadow mode 21:37 PKT se shuru: maximum-trades OFF, sirf
  S01-S12, 5 pairs, gold shadow only, freeze 2026-12-30 tak.
- Balance **€1,132.41**, equity €1,135.36, 8 grandfathered
  positions open. Koi nayi breakeven nahi, koi close nahi.
- 6 signals record, sab Grade B shadow (result open): EURUSD
  S08 SELL 1.06730, GBPUSD S08 SELL 1.27343, USDJPY S02 BUY
  162.174, AUDUSD S02 SELL 0.63820, USDCAD S02 BUY 1.44783,
  XAUUSD S08 SELL 3618.09. Koi executed trade nahi — koi Grade A
  nahi bana aur 2+ positions open hain. Detail:
  automation/shadow/2026-12-16.md.

## Evening report — shadow mode pehla din (21:52 PKT)

- Shadow mode 21:37 PKT se shuru hua, is liye aaj sirf 21:44
  scan ke 6 signals record hue: Grade A 0, Grade B 6 (EURUSD,
  GBPUSD, gold S08 SELL; USDJPY, AUDUSD, USDCAD S02). Sab
  shadow, koi executed trade nahi — Grade A koi nahi bana
  (retest hold missing, entries level se door / day extreme
  par) aur grandfathered positions 2+ open thin.
- Shadow scoring: gold S08 SELL ka SL 3622.09 touch ho gaya
  (M5 high 3625.52) = **-1R**. Baaki 5 signals open hain, na TP
  na SL touch hua, 4 ghantay poore nahi hue — kal carry hongay.
- Shadow table summary: S02 ke 3 signals open (0R), S08 ke 3
  signals (1 gold loss, 2 open), net **-1R**, expectancy -1.00R
  sirf 1 scored signal par — abhi kisi strategy ka faisla nahi
  ho sakta. Baaki S01, S03-S07, S09-S12 par aaj koi signal nahi.
- Executed trades: koi nahi, day total 0R, week total 0R,
  daily -2R aur weekly -5R stop nahi lage.
- Grandfathered purana system (shadow R se alag): aaj 49
  entries, 51 trades band (16 win / 24 loss / 11 breakeven),
  net **-€1.83**. Report par 7 positions abhi open hain, sab
  SL/TP ke saath. GBPJPY breakeven par band hua (-€0.10).
- Balance **€1,132.31**, equity €1,133.93 (login 5944336 demo
  verify). Detail: automation/shadow/2026-12-16.md.
- Aaj ka lesson: shadow ka pehla signal hi sabak de gaya —
  day-low ke paas, retest hold ke baghair engulfing SELL
  (gold) seedha SL par gaya. Grade B ko execute na karna sahi
  raha; yahi farq shadow mode saaf dikhayega. Freeze
  2026-12-30 tak hai, koi rule/strategy/pair change nahi hoga,
  sirf data jama hoga.

## Shadow mode scan — 2026-12-16 21:53 PKT

- Balance **€1,132.31**, equity €1,134.37, 7 grandfathered
  positions open. Koi nayi breakeven nahi, koi close nahi.
- Shadow scoring: 21:44 XAUUSD S08 SELL loss -1R (SL pehle);
  baaki 5 shadow signals open hain.
- 4 naye signals record: USDJPY S06 BUY Grade A 162.165 shadow,
  USDCAD S06 BUY Grade A 1.44766 shadow, GBPUSD S07 BUY Grade B
  1.27419 shadow, XAUUSD S01 BUY Grade B 3625.94 shadow.
  Koi executed trade nahi — 7 open positions par max-2 rule.
  Detail: automation/shadow/2026-12-16.md.

## Shadow mode scan — 2026-12-16 22:08 PKT

- Balance **€1,132.31**, equity €1,134.86, 7 grandfathered
  positions open. Koi nayi breakeven nahi, koi close nahi.
- Shadow scoring: 21:44 GBPUSD S08 SELL loss -1R (SL pehle
  touch); baaki 8 shadow signals open hain.
- 2 naye signals record: EURUSD S11 SELL Grade B 1.06749
  shadow, AUDUSD S11 SELL Grade B 0.63853 shadow. Koi executed
  trade nahi — koi Grade A nahi, 7 open positions par max-2
  rule. Detail: automation/shadow/2026-12-16.md.

## 2026-12-16 shadow scan 22:23 PKT — 4 naye Grade B signals, USDJPY breakeven

- Session active, login 5944336 demo, balance **€1,135.61**,
  equity €1,136.36, 5 grandfathered positions open, koi pending
  order nahi.
- USDJPY BUY 162.116 +10 pips se oopar gaya, SL breakeven
  **162.116** par move kiya, TP 162.316 resend aur verify kiya.
  Baaki positions +10 pips se neeche, koi close nahi.
- Shadow scoring: 10 open signals par na TP na SL touch hua —
  sab open, koi naya result nahi.
- Naye signals (sab Grade B SELL shadow): EURUSD S01 1.06729,
  GBPUSD S11 1.27428, AUDUSD S08 0.63816, XAUUSD S11 3624.85
  (gold shadow only). USDJPY/USDCAD duplicate rule mein thay.
- Koi executed trade nahi: Grade A koi nahi, 5 positions open
  honay par max-2-open rule. Detail: shadow/2026-12-16.md.

- Update (22:23 PKT scan tak): kul 16 shadow signals ho gaye
  (Grade A 2, Grade B 14), GBPUSD S08 SELL bhi SL -1R par band
  hua — shadow net **-2R** (2 scored, dono S08 engulfing, 14
  open carry). Executed phir bhi koi nahi (0R), balance
  **€1,135.61**, equity €1,136.36, 5 grandfathered open.

## Shadow mode scan — 2026-12-16 22:38 PKT

- Balance **€1,135.61**, equity €1,136.45, 5 grandfathered
  positions open (login 5944336 demo verify). Koi nayi breakeven
  nahi, koi close nahi.
- Shadow scoring: 14 open signals par na TP na SL touch — sab
  open (scored 2, dono -1R). 4 naye Grade B signals: EURUSD S02
  SELL 1.06721, AUDUSD S01 SELL 0.63825, USDCAD S08 BUY 1.44832,
  XAUUSD S02 SELL 3623.91 (gold shadow only). Kul 20 signals,
  18 open. Koi executed trade nahi (Grade A koi nahi, max-2-open
  rule). Detail: automation/shadow/2026-12-16.md.

## Shadow mode scan — 2026-12-16 22:53 PKT

- Balance **€1,135.61**, equity €1,137.07, 5 grandfathered
  positions open (login 5944336 demo verify). Koi nayi breakeven
  nahi, koi close nahi.
- Shadow scoring: gold S02 SELL aur gold S11 SELL dono SL -1R;
  scored ab 4, sab -1R, net **-4R**, baaki 16 open signals par na
  TP na SL touch. 6 naye Grade B signals: EURUSD S08 SELL
  1.06680, GBPUSD S08 SELL 1.27366, USDJPY S02 BUY 162.254,
  AUDUSD S02 SELL 0.63796, USDCAD S02 BUY 1.44889, XAUUSD S01
  SELL 3622.54 (gold shadow only). Kul 26 signals, 22 open.
  Koi executed trade nahi (Grade A koi nahi, max-2-open rule).
  Detail: automation/shadow/2026-12-16.md.

## Shadow management check — 2026-12-16 23:27 PKT

- Session window band: koi nayi entry/signal nahi, sirf management.
  Balance **€1,135.61**, equity €1,137.89, 5 grandfathered positions
  open (login 5944336 demo verify).
- EURJPY SELL (entry 173.115) +11.3 pips par SL breakeven 173.115
  par move, TP 172.915 waisa hi, verify ho gaya. Baaki positions
  +10 pips se neeche ya pehle se breakeven par, koi close nahi.
- Shadow scoring: gold S01 BUY (21:53) SL -1R; scored ab 5, sab
  -1R, net **-5R**, 21 signals open. Koi executed trade nahi.
  Detail: automation/shadow/2026-12-16.md.

## 2026-12-17 08:27 PKT — management check (shadow mode)

Session active, login 5944336 demo, balance €1,134.64, koi open position nahi (grandfathered positions raat ko band ho gayin). Session window se bahir, koi naya signal/entry nahi. Kal ke baaki 21 shadow signals score: 0 TP, 8 SL, 13 expired (+3.42R). Kal ka final shadow net -9.58R (26 signals, 0 win, 13 SL, 13 expired). Koi executed trade nahi.

## 2026-12-17 09:33 PKT — management check (shadow mode)

Session active, login 5944336 demo, balance €1,134.64, equity €1,134.64, koi open position ya pending order nahi. Session window (12:30-23:00 PKT) se bahir, koi naya signal/entry nahi, koi breakeven/close nahi. Kal ke tamam shadow signals score ho chuke, aaj koi open shadow signal nahi.

## 2026-12-17 09:34 PKT — morning management (shadow mode)

Session active, login 5944336 demo, balance **€1,134.64**, equity
€1,134.64, koi open position nahi, koi pending order nahi.
Session window se bahir — koi nayi entry/signal nahi, pehla shadow
scan 12:30 PKT. Raat ko 5 grandfathered positions band huin, net
**-€0.97**: NZDUSD SELL SL -€0.98, EURGBP SELL TP +€2.30, AUDUSD
SELL SL -€1.72, EURJPY SELL breakeven -€0.39, USDJPY BUY breakeven
-€0.18. Ab grandfathered positions khatm — max-2-open limit nayi
Grade A trade ko nahi rokegi. Kal ke 26 shadow signals sab scored
verify hue: 0 win, 13 SL, 13 expired, net **-9.58R**; koi executed
trade nahi (0R). Detail: automation/shadow/2026-12-16.md aur
automation/journal/2026-12-17.md.

## 2026-12-17 11:19 PKT — management check (shadow mode)

Session active, login 5944336 demo, balance €1,134.64, equity €1,134.64, koi open position ya pending order nahi. Session window se bahir — koi naya signal/entry, breakeven ya close nahi. Aaj koi open shadow signal nahi. Pehla shadow scan 12:30 PKT.

## 2026-12-17 13:27 PKT — London shadow scan

Session active, login 5944336 demo, balance €1,134.64, koi open
position nahi. Aaj ke pehle 4 shadow signals, sab Grade B, 0 Grade A,
0 executed: EURUSD S03 BUY 1.06865 (Asia high break, H4/H1 alignment
nahi), USDJPY S01 SELL 162.102 (equal highs sweep, uptrend ke khilaf),
USDCAD S04 BUY 1.44699 (Asia low fakeout, entry extended), XAUUSD S01
SELL 3672.14 (gold shadow only). GBPUSD/AUDUSD par saaf signal nahi.
Detail: automation/shadow/2026-12-17.md.

## 2026-12-17 14:27 PKT — London shadow scan

Session active, login 5944336 demo, balance €1,134.64, koi open
position nahi. Shadow scoring: 13:27 USDCAD S04 BUY SL -1R aur
XAUUSD S01 SELL SL -1R; EURUSD S03 BUY open (TP 1.07065 se 0.2 pip
peeche, high 1.07063), USDJPY S01 SELL open. Scored aaj 2, shadow
net -2R. 6 naye signals, sab Grade B, 0 Grade A, 0 executed (ek hi
USD-weak move, H4/H1 alignment ya retest-hold entry missing, entry
extended): EURUSD S02 BUY 1.07050, GBPUSD S06 BUY 1.27875, USDJPY
S02 SELL 161.994, AUDUSD S03 BUY 0.64182, USDCAD S06 SELL 1.44426,
XAUUSD S01 BUY 3685.62 (gold shadow only). Kul aaj 10 signals,
8 open, executed 0R. Detail: automation/shadow/2026-12-17.md.

## 2026-12-17 14:42 PKT — London shadow scan

Session active, login 5944336 demo, balance €1,134.64, koi open
position nahi. Shadow scoring: 13:27 EURUSD S03 BUY TP +2R aur
14:27 XAUUSD S01 BUY SL -1R; scored aaj 4, shadow net -1R.
2 naye Grade B signals, 0 executed: EURUSD S06 BUY 1.07064,
AUDUSD S02 BUY 0.64198 (H4/H1 alignment missing, entry extended).
Kul aaj 12 signals, 8 open, executed 0R.
Detail: automation/shadow/2026-12-17.md.

## 2026-12-17 16:58 PKT — London shadow scan

Session active, login 5944336 demo, balance €1,134.64, koi open
position nahi. Shadow scoring: 13:27 USDJPY S01 SELL TP +2R,
14:27 GBPUSD S06 BUY SL -1R, 14:27 USDCAD S06 SELL SL -1R;
scored aaj 7, shadow net -1R, 5 purane open. 5 naye Grade B
S01 signals, 0 Grade A, 0 executed: EURUSD BUY 1.07020,
USDJPY BUY 161.939, AUDUSD BUY 0.64175, USDCAD BUY 1.44482,
XAUUSD BUY 3678.65 (gold shadow only) — H4/H1 alignment ya
retest-hold entry missing, news blackout verify nahi ho saka.
Kul aaj 17 signals, 10 open, executed 0R.
Detail: automation/shadow/2026-12-17.md.

## 2026-12-17 17:03 PKT — afternoon shadow scan (scheduled)

Session active, login 5944336 demo verify. Balance €1,134.64,
koi open position nahi. 16:58 ki scoring aur 5 S01 signals
concurrent watcher scan ne record kar diye the — duplicate nahi
kiye. Extra: 17:00 news spike par 14:42 EURUSD S06 BUY SL -1R
(low 1.06958); scored aaj 8 (2 TP, 6 SL), shadow net -2R.
2 naye Grade B signals, 0 Grade A, 0 executed: GBPUSD S06 SELL
1.27228 (news spike break, entry ~52 pips extended), AUDUSD S12
SELL 0.64142 (double-top neckline break, H1 uptrend ke khilaf).
Kul aaj 19 signals, 11 open, executed 0R.
Detail: automation/shadow/2026-12-17.md.

## 2026-12-17 18:25 PKT — New York shadow check

Session active, login 5944336 demo verify. Balance €1,134.64, koi
open position nahi. Shadow scoring: 11 open signals sab score hue
— 6 TP (+12R), 5 SL (-5R), batch net +7R; scored aaj kul 19
(8 TP, 11 SL), shadow net +5R. 2 naye Grade B signals, 0 Grade A,
0 executed: EURUSD S06 BUY 1.07127 (retest hold saaf nahi) aur
GBPUSD S01 BUY 1.27793 (entry sweep se ~64 pips extended); news
blackout verify nahi, shak par shadow only. Kul aaj 21 signals,
2 open, executed 0R. Detail: automation/shadow/2026-12-17.md.

## 2026-12-17 18:47 PKT — New York shadow scan

Session active, login 5944336 demo, balance €1,134.64, koi open
position nahi. Shadow scoring: 18:25 GBPUSD S01 BUY SL -1R,
EURUSD S06 BUY abhi open; scored aaj 20 (8 TP, 12 SL), shadow
net +4R. 5 naye Grade B signals, 0 Grade A, 0 executed: EURUSD
S01 SELL 1.07113, USDJPY S01 SELL 161.282, AUDUSD S01 BUY
0.64301, USDCAD S02 BUY 1.44444, XAUUSD S01 SELL 3677.93 (gold
shadow only). Kul aaj 26 signals, 6 open, executed 0R.
Detail: automation/shadow/2026-12-17.md.


## 2026-12-17 19:01 PKT — New York shadow scan

Session active, login 5944336 demo, balance €1,134.64, koi open
position nahi. Shadow scoring: 18:25 EURUSD S06 BUY SL -1R;
18:47 ke 5 signals abhi open; scored aaj 21 (8 TP, 13 SL),
shadow net +3R. 2 naye Grade B signals, 0 Grade A, 0 executed:
EURUSD S02 SELL 1.06940, GBPUSD S02 SELL 1.27461. Kul aaj 28
signals, 7 open, executed 0R. Detail:
automation/shadow/2026-12-17.md.

## 19:17 PKT — New York shadow scan

Session active, login 5944336 demo verify. Balance €1,134.64,
koi open position nahi. Shadow scoring: 18:47 ke 4 signals score
hue — EURUSD S01 SELL TP +2R, XAUUSD S01 SELL TP +2R, USDJPY S01
SELL SL -1R, AUDUSD S01 BUY SL -1R (batch +2R). Scored aaj kul 25
(10 TP, 15 SL), shadow net +5R, 3 purane open. 4 naye Grade B
signals, 0 Grade A, 0 executed: EURUSD S01 BUY 1.06980, USDJPY
S02 BUY 161.335, AUDUSD S02 SELL 0.64205, XAUUSD S01 BUY 3671.46
(gold shadow only) — retest-hold entry/alignment missing, news
blackout verify nahi. Kul aaj 32 signals, 7 open, executed 0R,
koi stop nahi laga. Detail: automation/shadow/2026-12-17.md.

## 2026-12-17 20:27 PKT — New York shadow scan

Session active, login 5944336 demo, balance €1,134.64, koi open
position nahi. Shadow scoring: 6 purane signals score hue, 3 TP
(USDCAD S02 BUY, GBPUSD S02 SELL, USDJPY S02 BUY) aur 3 SL
(EURUSD S02 SELL, EURUSD S01 BUY, XAUUSD S01 BUY), batch net +3R.
Scored aaj kul 31 (13 TP, 18 SL), shadow net +8R, AUDUSD S02 SELL
abhi open. 6 naye Grade B signals, 0 Grade A, 0 executed: EURUSD
S02 BUY 1.07008, GBPUSD S01 SELL 1.27304, USDJPY S06 BUY 161.493,
AUDUSD S02 BUY 0.64235, USDCAD S02 SELL 1.44564, XAUUSD S01 SELL
3671.97 (gold shadow only) — retest-hold entry/alignment missing,
news blackout verify nahi. Kul aaj 38 signals, 7 open, executed
0R, koi stop nahi laga. Detail: automation/shadow/2026-12-17.md.

## 2026-12-17 20:42 PKT — New York shadow scan

Session active, login 5944336 demo, balance €1,134.64, koi open
position nahi. Shadow scoring: 7 open signals mein koi score nahi
hua (na TP na SL), scored aaj kul 31 (13 TP, 18 SL), shadow net
+8R. 3 naye Grade B signals, 0 Grade A, 0 executed: EURUSD S01
SELL 1.06988, AUDUSD S01 SELL 0.64246, XAUUSD S01 BUY 3670.60
(gold shadow only) — retest-hold entry/alignment missing, news
blackout verify nahi. Kul aaj 41 signals, 10 open, executed 0R,
koi stop nahi laga. Detail: automation/shadow/2026-12-17.md.

## 20:56 PKT — New York evening shadow scan

Session active, login 5944336 demo, balance €1,134.64, koi open
position nahi. Shadow scoring: 3 purane signals SL hue (AUDUSD
19:17 S02 SELL, GBPUSD 20:27 S01 SELL, XAUUSD 20:27 S01 SELL),
batch -3R. Scored aaj kul 34 (13 TP, 21 SL), shadow net +5R.
3 naye Grade B signals, 0 Grade A, 0 executed: GBPUSD S02 BUY
1.27475, USDJPY S02 BUY 161.588, XAUUSD S02 BUY 3676.40 (gold
shadow only) — alignment/retest-hold entry missing, news blackout
verify nahi. Kul aaj 44 signals, 10 open, executed 0R, koi stop
nahi laga. Detail: automation/shadow/2026-12-17.md.

## 2026-12-17 20:57 PKT — New York shadow scan

Session active, login 5944336 demo, balance €1,134.64, koi open
position nahi. Ye wake 20:56 evening scan ke foran baad aaya, is
liye usi ki scoring aur 3 signals dobara nahi gine. Dobara check
par 10 open shadow signals mein koi TP/SL touch nahi hua aur koi
naya distinct S01-S12 signal nahi bana (60-minute duplicates).
0 Grade A, 0 executed. Kul aaj 44 signals, scored 34 (13 TP,
21 SL), shadow net +5R, 10 open, executed 0R, koi stop nahi laga.
Detail: automation/shadow/2026-12-17.md.

## 2026-12-17 21:12 PKT — New York shadow scan

Session active, login 5944336 demo, balance €1,134.64, koi open
position nahi. Shadow scoring: XAUUSD 20:56 S02 BUY SL -1R
(21:00 low 3669.91). Scored aaj kul 35 (13 TP, 22 SL), shadow
net +4R, 9 purane open. 3 naye Grade B signals, 0 Grade A, 0
executed: GBPUSD S06 BUY 1.27617, USDJPY S01 SELL 161.516,
USDCAD S01 BUY 1.44523 — retest-hold entry/alignment missing,
news blackout verify nahi. Kul aaj 47 signals, 12 open, executed
0R, koi stop nahi laga. Detail: automation/shadow/2026-12-17.md.

## 2026-12-17 21:27 PKT — New York shadow scan

Session active, login 5944336 demo, balance €1,134.64, koi open
position nahi. Shadow scoring: 2 TP (XAUUSD 20:42 S01 BUY, GBPUSD
20:56 S02 BUY) aur 4 SL, batch net 0R. Scored aaj kul 41 (15 TP,
26 SL), shadow net +4R, 6 purane open. 3 naye Grade B signals, 0
Grade A, 0 executed: EURUSD S06 BUY 1.07113, AUDUSD S06 BUY
0.64326, XAUUSD S01 SELL 3673.82 (gold shadow only) —
retest-hold entry/alignment missing, news blackout verify nahi.
Kul aaj 50 signals, 9 open, executed 0R, koi stop nahi laga.
Detail: automation/shadow/2026-12-17.md.

## 21:42 PKT — New York shadow scan

Session active, login 5944336 demo, balance €1,134.64, koi open
position nahi. Shadow scoring: 2 purane signals SL hue (USDJPY
21:12 S01 SELL 21:30 high 161.647, XAUUSD 21:27 S01 SELL 21:30
high 3678.81), batch -2R. Scored aaj kul 43 (15 TP, 28 SL),
shadow net +2R, 7 purane open. 1 naya Grade B signal, 0 Grade A,
0 executed: USDJPY S06 BUY 161.647 (161.598 break, retest hold
nahi, alignment nahi, news blackout verify nahi). Kul aaj 51
signals, 8 open, executed 0R, koi stop nahi laga.
Detail: automation/shadow/2026-12-17.md.

## 2026-12-17 21:52 PKT — Evening report (shadow mode)

Session active, login 5944336 demo verify, balance **€1,134.64**,
equity €1,134.64, koi open position ya pending order nahi. Aaj
koi executed trade nahi hua — poora din ek bhi Grade A signal
nahi bana. Deals mein aaj sirf 5 grandfathered positions ki
subah wali bandish hai, net -€0.97 (NZDUSD SL -€0.98, EURGBP TP
+€2.30, AUDUSD SL -€1.72, EURJPY breakeven -€0.39, USDJPY
breakeven -€0.18); ye shadow/executed R mein shamil nahi. Ab
grandfathered positions khatm. SL/TP unit check saaf hai, koi
100/200-pip unit ghalti nahi mili.

Aaj kul **51 signals: 0 Grade A, 51 Grade B, 0 executed.**
Scored 43: 15 TP (+30R), 28 SL (-28R), 0 expired, shadow net
**+2.00R**. 8 signals abhi open hain (sab 4 ghantay se kam
purane, TP/SL touch nahi hua) — kal score honge, force result
nahi diya. Gold shadow-only 9 signals, net 0R.

Shadow table summary (poori table shadow file mein):
- S01: 23 signals, 7W/16L, 30.4% win, net -2.00R, expectancy -0.09R (gold 8).
- S02: 14 signals, 6W/5L, 3 open, 54.5% win, net +7.00R, expectancy +0.64R (gold 1). Din ka best net.
- S03: 2 signals, 2W/0L, net +4.00R, expectancy +2.00R — chhota sample.
- S04: 1 signal, 0W/1L, net -1.00R. S12: 1 signal, 0W/1L, net -1.00R.
- S06: 10 signals, 0W/5L, 5 open, net -5.00R, expectancy -1.00R. Din ka worst.
- S05, S07-S11: aaj koi signal nahi.
- Kul: 51 signals, 15W/28L, 34.9% win, net +2.00R, expectancy +0.05R.

Executed alag: aaj 0 trade, day total 0R, week total 0R, daily
-2R / weekly -5R stop nahi laga. Week shadow (16-17 Dec) net
-7.58R hai (kal -9.58R, aaj +2.00R).

Lesson of the day: aaj market ne setups diye lekin Grade A wala
saaf combination (H4/H1 alignment + sweep/shift + level par
retest-hold entry) ek baar bhi nahi bana, aur news blackout
verify na hone se bhi sab shadow raha — is liye executed column
khaali hai, ye system ki kharabi nahi, discipline hai. Data ki
baat: S06 retest entries aaj 0/5 scored rahi aur S01 sweep
30.4% win ke saath breakeven (33.3%) se neeche raha, jabke
S02/S03 break-shift signals ne net positive rakha. Freeze
2026-12-30 tak hai, is liye koi rule change nahi — sirf pattern
record kar diya hai, faisla freeze ke baad ke data par hoga.
Balance: **€1,134.64**. Detail: automation/shadow/2026-12-17.md.

21:57 PKT shadow scan 2026-12-17 (evening report ke baad):
session active, login 5944336, balance €1,134.64, koi open
position nahi. 8 open shadow signals mein koi TP/SL touch nahi.
1 naya Grade B signal USDCAD S02 BUY 1.44518 (SL 1.44418,
TP 1.44718), shadow only. 0 Grade A, 0 executed. Aaj kul
52 signals, scored 43, shadow net +2R, 9 open.

22:12 PKT shadow scan 2026-12-17: session active, login 5944336,
balance €1,134.64, koi open position nahi. GBPUSD 21:12 S06 BUY
TP +2R; scored kul 44 (16 TP, 28 SL), shadow net +4R. 5 naye
Grade B signals (EURUSD S02 BUY 1.07163, GBPUSD S01 SELL 1.27778,
USDJPY S02 SELL 161.569, AUDUSD S02 BUY 0.64379, XAUUSD S02 BUY
3688.67 gold shadow only), 0 Grade A, 0 executed. Aaj kul
57 signals, 13 open.

22:27 PKT shadow scan 2026-12-17: session active, login 5944336,
balance €1,134.64, koi open position nahi. USDJPY 21:42 S06 BUY
shadow SL -1R; scored kul 45 (16 TP, 29 SL), shadow net +3R.
1 naya Grade B signal GBPUSD S02 SELL 1.27677 (SL 1.27777,
TP 1.27477), shadow only. 0 Grade A, 0 executed. Aaj kul
58 signals, 13 open.

22:42 PKT shadow scan 2026-12-17: session active, login 5944336,
balance €1,134.64, koi open position nahi. XAUUSD 22:12 S02 BUY
shadow TP +2R; scored kul 46 (17 TP, 29 SL), shadow net +5R.
3 naye Grade B signals USDJPY S01 BUY 161.557, USDCAD S01 SELL
1.44506, XAUUSD S10 BUY 3701.68 (gold shadow only), 0 Grade A,
0 executed. Aaj kul 61 signals, 15 open.

22:57 PKT shadow scan 2026-12-17: session active, login 5944336,
balance €1,134.64, koi open position nahi. XAUUSD 22:42 S10 BUY
shadow TP +2R (22:50 high 3710.31); scored kul 47 (18 TP, 29 SL),
shadow net +7R, 14 open. 0 naye signals (range/marginal/duplicate),
0 Grade A, 0 executed. Aaj kul 61 signals.

23:01 PKT management-only check 2026-12-17 (window khatm, koi new
entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 14 open shadow signals mein
koi TP/SL touch nahi, koi expire nahi; scored kul 47 (18 TP,
29 SL), shadow net +7R, 14 open carry. 0 executed.

23:31 PKT management-only check 2026-12-17 (window khatm, koi new
entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. AUDUSD 20:27 S02 BUY shadow
TP +2R (23:25 M5 high 0.64444, TP 0.64435); baqi 13 open mein
koi TP/SL touch nahi, koi expire nahi. Scored kul 48 (19 TP,
29 SL), shadow net +9R, 13 open carry. 0 executed.

00:01 PKT management-only check 2026-12-18 (window khatm, koi new
entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 13 open shadow
signals mein koi TP/SL touch nahi, koi expire nahi; scored kul
48 (19 TP, 29 SL), shadow net +9R, 13 open carry. 0 executed.

00:31 PKT management-only check (window khatm, koi new
entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke shadow signals
score hue: 20:27 walay 3 expire (EURUSD S02 BUY +1.66R, USDJPY
S06 BUY -0.21R, USDCAD S02 SELL +1.04R) aur 2 SL (GBPUSD 22:27
S02 SELL -1R, USDJPY 22:42 S01 BUY -1R); batch net +0.49R.
Scored kul 53 (19 TP, 31 SL, 3 expired), shadow net +9.49R,
8 open carry. 0 executed.

01:01 PKT management-only check (window khatm, koi new
entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 2 shadow signals
SL hue (GBPUSD 22:12 S01 SELL -1R, USDCAD 21:57 S02 BUY -1R);
baqi 6 open, koi expire nahi. Scored kul 55 (19 TP, 33 SL,
3 expired), shadow net +7.49R, 6 open carry. 0 executed.

01:31 PKT management-only check 2026-12-18 (window khatm, koi
new entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 21:27 walay
2 shadow signals expire hue (EURUSD S06 BUY +1.59R, AUDUSD
S06 BUY +1.65R), batch +3.24R. Scored kul 57 (19 TP, 33 SL,
5 expired), shadow net +10.73R, 4 open carry. 0 executed.

02:01 PKT management-only check 2026-12-18 (window khatm, koi
new entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke baqi 4 open
shadow signals mein TP/SL touch nahi, expiry abhi baaki
(02:12 / 02:42 PKT). Scored kul 57 (19 TP, 33 SL, 5 expired),
shadow net +10.73R, 4 open carry. 0 executed.

02:31 PKT management-only check (window khatm, koi new
entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 22:12 walay
3 shadow signals 4 ghantay par expire hue (EURUSD S02 BUY
+1.06R, USDJPY S02 SELL +0.49R, AUDUSD S02 BUY +1.23R),
batch +2.78R. Baqi 1 open (USDCAD 22:42 S01 SELL, expiry
02:42 PKT), TP/SL touch nahi. Scored kul 60 (19 TP, 33 SL,
8 expired), shadow net +13.51R, 1 open carry. 0 executed.

03:01 PKT management-only check 2026-12-18 (window khatm, koi new
entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ka aakhri open
shadow signal USDCAD 22:42 S01 SELL 02:42 PKT par expire hua
+1.63R (aakhri M5 close expiry se pehle 1.44343, TP/SL dono touch
nahi). 17 Dec ke 61 signals ab sab scored: 19 TP, 33 SL,
9 expired, shadow net +15.14R, 0 open. 0 executed.

03:31 PKT management-only check 2026-12-18 (window khatm, koi
new entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 61 shadow
signals sab scored (19 TP, 33 SL, 9 expired), shadow net
+15.14R, 0 open — score/expire ke liye kuch baaki nahi.
0 executed.

04:01 PKT management-only check 2026-12-18 (window khatm, koi
new entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 61 shadow
signals sab scored (19 TP, 33 SL, 9 expired), shadow net
+15.14R, 0 open — score/expire ke liye kuch baaki nahi.
0 executed.

04:31 PKT 2026-12-18 management-only check (window khatm, koi
new entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 61 shadow
signals sab scored (19 TP, 33 SL, 9 expired), shadow net
+15.14R, 0 open — score/expire ke liye kuch baaki nahi.
0 executed.

05:01 PKT 2026-12-18 management-only check (window khatm, koi
new entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 61 shadow
signals sab scored (19 TP, 33 SL, 9 expired), shadow net
+15.14R, 0 open — score/expire ke liye kuch baaki nahi.
0 executed.

05:31 PKT 2026-12-18 management-only check (window khatm, koi
new entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 61 shadow
signals sab scored (19 TP, 33 SL, 9 expired), shadow net
+15.14R, 0 open — score/expire ke liye kuch baaki nahi.
0 executed.

06:01 PKT 2026-12-18 management-only check (window khatm, koi
new entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 61 shadow
signals sab scored (19 TP, 33 SL, 9 expired), shadow net
+15.14R, 0 open — score/expire ke liye kuch baaki nahi.
0 executed.

06:31 PKT 2026-12-18 management-only check (window khatm, koi
new entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 61 shadow
signals sab scored (19 TP, 33 SL, 9 expired), shadow net
+15.14R, 0 open — score/expire ke liye kuch baaki nahi.
0 executed.

07:01 PKT 2026-12-18 management-only check (window khatm, koi
new entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 61 shadow
signals sab scored (19 TP, 33 SL, 9 expired), shadow net
+15.14R, 0 open — score/expire ke liye kuch baaki nahi.
0 executed.

07:31 PKT 2026-12-18 management-only check (window khatm, koi
new entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 61 shadow
signals sab scored (19 TP, 33 SL, 9 expired), shadow net
+15.14R, 0 open — score/expire ke liye kuch baaki nahi.
0 executed.

08:01 PKT 2026-12-18 management-only check (window khatm, koi
new entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 61 shadow
signals sab scored (19 TP, 33 SL, 9 expired), shadow net
+15.14R, 0 open — score/expire ke liye kuch baaki nahi.
0 executed.

08:31 PKT 2026-12-18 management-only check (window khatm, koi
new entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 61 shadow
signals sab scored (19 TP, 33 SL, 9 expired), shadow net
+15.14R, 0 open — score/expire ke liye kuch baaki nahi.
0 executed.

09:01 PKT 2026-12-18 management-only check (window khatm, koi
new entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 61 shadow
signals sab scored (19 TP, 33 SL, 9 expired), shadow net
+15.14R, 0 open — score/expire ke liye kuch baaki nahi.
0 executed.

09:31 PKT 2026-12-18 management-only check (window khatm, koi
new entry/signal nahi): session active, login 5944336, balance
€1,134.64, koi open position nahi. 2026-12-17 ke 61 shadow
signals sab scored (19 TP, 33 SL, 9 expired), shadow net
+15.14R, 0 open — score/expire ke liye kuch baaki nahi.
0 executed.

09:34 PKT 2026-12-18 morning management run (window 12:30-23:00
PKT se bahir, koi new entry/signal nahi): session active, login
5944336 demo verify, balance/equity €1,134.64, koi open position
nahi, koi pending order nahi — breakeven/close ke liye kuch nahi.
Overnight (17 Dec 23:00 se) koi executed deal nahi, 0 executed.
2026-12-17 ke 61 shadow signals sab scored hain (19 TP, 33 SL,
9 expired, shadow net +15.14R, 0 open), score/expire ke liye
kuch baaki nahi. Aaj ki shadow file abhi nahi bani; pehla shadow
scan 12:30 PKT par hoga. Friday hai — close-out 18:23 PKT New
York check par, us ke baad koi new trade nahi.

10:01 PKT 2026-12-18 management-only check (window 12:30-23:00
PKT se bahir, koi new entry/signal nahi): session active, login
5944336 demo verify, balance/equity €1,134.64, koi open position
nahi, koi pending order nahi — breakeven/close ke liye kuch nahi.
2026-12-17 ke 61 shadow signals sab scored hain (19 TP, 33 SL,
9 expired, shadow net +15.14R, 0 open), score/expire ke liye
kuch baaki nahi. Aaj ki shadow file abhi nahi bani; pehla shadow
scan 12:30 PKT par hoga. 0 executed.

13:27 PKT Tokyo/London retest-entry scan: executed trades pehle —
0 executed, 0 open, balance €1,134.64 (login 5944336 demo verify).
Koi traded pair level par retest-hold entry par nahi tha; AUDUSD
qareeb tha lekin retest level 0.64685 se ~5.6 pips oopar extended,
is liye trade nahi li, pullback ka intezaar. Watcher signals alag:
11 signals record hue (5 traded pairs shadow file mein bhi, gold +
5 signal-only pairs sirf watcher file mein), 1 Grade A (NZDUSD
signal-only), 10 Grade B, sab open, scored 0. News blackout ab
nahi (12:00 PKT UK/EUR high-impact guzar chuka). Friday close-out
18:23 PKT.

13:27-13:31 PKT 2026-12-18 London scan (retest-entry system):
session active, login 5944336 demo, balance/equity €1,134.64,
koi open position nahi. EXECUTED: 0 taken, 0 won, 0 lost,
0 open — koi setup retest-hold + H4/H1 alignment dono ke
saath current price par nahi tha; AUDUSD trend-aligned tha
lekin entry level se extended aur Asia high ke qareeb,
EURUSD/USDCAD retest par thay lekin H4 trend ke against,
GBPUSD/USDJPY extended thay, news blackout bhi verify nahi
ho saka is liye execution skip. WATCHER (alag): London mein
11 signals record hue (5 traded pairs shadow file mein bhi,
gold + 5 signal-only pairs sirf watcher mein), sab Grade B,
sab open, scored net 0R. Duplicate check: aaj pehle koi
signal record nahi tha. Friday close-out 18:23 PKT par hoga.


Correction/reconciliation 13:31 PKT London scan: usi waqt
watcher scan ne 13:27 PKT par pehle hi 11 signals record kar
diye thay, is liye duplicate rule ke tehat London scan ke
alag se likhe gaye signals watcher/shadow files se hata kar
13:27 walay asal 11 signals (1 Grade A NZDUSD signal-only,
10 Grade B, sab open) hi barqarar rakhay gaye hain. Executed
natija tabdeel nahi: 0 taken, 0 open, balance €1,134.64.
News blackout watcher ke mutabiq ab nahi tha (12:00 PKT
UK/EUR high-impact guzar chuka); execution phir bhi nahi hui
kyunki koi traded pair retest level par nahi tha, entries
extended theen.

14:27 PKT London retest-entry scan: executed trades pehle —
0 executed, 0 won, 0 lost, 0 open, balance/equity €1,134.64
(login 5944336 demo verify, koi pending order nahi).
Koi traded pair level par retest-hold entry par nahi tha:
AUDUSD retest zone 0.64635-0.64685 mein 0.64659 par tha lekin
M15 hold/shift candle nahi bani (price gir rahi thi), USDCAD
1.44382 break ke baad 1.44413 par extended tha aur retest ka
intezaar hai, EURUSD/GBPUSD bounce extended aur H1 shift
neeche, USDJPY 161.43 par resistance 161.48 ke paas extended.
Limits: aaj 0/3 executed, daily/weekly stop nahi laga.
Watcher signals alag: 13:27 walay 11 signals mein se 8 SL hue
(-8R scored: EURUSD, GBPUSD, AUDUSD, USDCAD, gold, EURJPY,
GBPJPY, USDCHF), 3 open (USDJPY, NZDUSD, EURGBP); 14:27 par
5 naye Grade B signals record hue (USDCAD S06 BUY shadow file
mein bhi; gold/EURJPY/GBPJPY/USDCHF S06 sirf watcher mein),
kul 16 signals, 8 open. Friday close-out 18:23 PKT.

14:55 PKT London retest-entry scan: executed trades pehle —
0 executed, 0 won, 0 lost, 0 open, balance/equity €1,134.64
(login 5944336 demo verify, koi pending order nahi).
Koi traded pair level par retest-hold entry par nahi tha:
EURUSD/GBPUSD/USDJPY break ke baad extended thay aur retest
ka intezaar hai, AUDUSD double-low zone 0.64635 mein tha
lekin H1 shift neeche hai aur 0.64685 ke oopar shift candle
nahi bani, USDCAD supply reject lekin H1 alignment khilaf.
Limits: aaj 0/3 executed, daily/weekly stop nahi laga.
Watcher signals alag: USDJPY 13:27 S02 BUY TP +2R aur
GBPJPY 14:27 S06 BUY TP +2R score hue; 14:55 par 7 naye
Grade B signals record hue (5 traded pairs shadow file mein
bhi, NZDUSD/EURGBP sirf watcher mein), kul 23 signals,
2 win, 8 loss, 13 open, scored net -4R. Gold/EURJPY/GBPJPY/
USDCHF 14:27 walay setups duplicate rule se dobara record
nahi hue. Friday close-out 18:23 PKT.

15:11 PKT London retest-entry scan: executed trades pehle —
0 executed, 0 won, 0 lost, 0 open, balance/equity €1,134.64
(login 5944336 demo verify, koi pending order nahi).
Koi traded pair level par retest-hold entry par nahi tha:
USDJPY 161.48 level ke oopar hold kar raha tha lekin entry
~161.529 level se extended thi aur oopar resistance hai,
AUDUSD double-low zone 0.64631-0.64635 mein tha lekin
15:00 candle neeche close hui, H1 shift neeche hai,
USDCAD 1.44382 break ke baad extended, EURUSD/GBPUSD
high sweep ke baad neeche extended. Limits: aaj 0/3
executed, daily/weekly stop nahi laga.
Watcher signals alag: gold 14:27 S06 SELL TP +2R aur
USDCHF 14:27 S06 BUY SL -1R score hue; 15:11 par 2 naye
Grade B signals record hue (EURUSD/GBPUSD S01 SELL,
shadow file mein bhi), kul 25 signals, 3 win, 9 loss,
13 open, scored net -3R. Baqi setups 60-minute duplicate
rule se dobara record nahi hue. Friday close-out 18:23 PKT.

15:26 PKT London retest-entry scan: executed trades pehle —
0 executed, 0 won, 0 lost, 0 open, balance/equity €1,134.64
(login 5944336 demo verify, koi pending order nahi).
Koi traded pair level par retest-hold entry par nahi tha:
USDCAD 1.44382-1.44429 zone ke paas tha lekin H4 alignment
saaf nahi aur 14:27 S06 BUY duplicate window mein tha,
USDJPY 161.48 level se extended (~161.521), AUDUSD
double-low zone mein lekin 0.64685 ke oopar shift nahi,
EURUSD/GBPUSD sweep ke baad neeche extended. Limits:
aaj 0/3 executed, daily/weekly stop nahi laga.
Watcher signals alag: EURUSD/GBPUSD 14:55 S06 BUY SL score
hue (15:00 lows 1.07150 / 1.27778); naya signal record nahi
hua (duplicate/extended), kul 25 signals, 3 win, 11 loss,
11 open, scored net -5R. Friday close-out 18:23 PKT.

15:53 PKT London retest-entry scan: executed trades pehle —
0 executed, 0 won, 0 lost, 0 open, balance/equity €1,134.64
(login 5944336 demo verify, koi pending order nahi).
Koi traded pair level par retest-hold entry + saaf H4/H1
alignment par nahi tha: GBPUSD 1.27960 resistance 1.27964
par extended, USDCAD 1.44382-1.44429 zone mein hold lekin
H4 alignment saaf nahi, USDJPY 161.48 level ke neeche
161.45 par wapas, AUDUSD demand 0.64635 break lekin H4
uptrend ke khilaf, EURUSD 1.07175 range mein extended.
News blackout ab nahi (CAD retail sales 18:30 PKT).
Limits: aaj 0/3 executed, daily/weekly stop nahi laga.
Watcher signals alag: GBPUSD 15:11 S01 SELL SL score hua
(15:30 high 1.27922); 15:53 par 7 naye Grade B signals
record hue (GBPUSD S01 BUY / AUDUSD S06 SELL shadow file
mein bhi; gold/EURJPY/GBPJPY/USDCHF/EURGBP sirf watcher
mein), kul 32 signals, 3 win, 12 loss, 17 open, scored
net -6R. Friday close-out 18:23 PKT.

16:08 PKT London retest-entry scan: executed trades pehle —
0 executed, 0 won, 0 lost, 0 open, balance/equity €1,134.64
(login 5944336 demo verify, koi pending order nahi).
Koi traded pair level par retest-hold entry + saaf H4/H1
alignment par nahi tha: USDCAD retest zone 1.44382-1.44429
hold ke baad 1.44474 par extended, USDJPY 161.48 retest
reject lekin H1 trend oopar, GBPUSD double-top 1.27988
reject counter-trend aur extended, AUDUSD demand ke neeche
lekin H4 uptrend ke khilaf, EURUSD 1.07170 range mein.
News blackout ab nahi (CAD retail sales 18:30 PKT).
Limits: aaj 0/3 executed, daily/weekly stop nahi laga.
Watcher signals alag: USDJPY 14:55 S06 BUY aur USDCAD
14:55 S11 SELL SL score hue; 16:08 par 5 naye Grade B
signals record hue (GBPUSD S12 SELL / USDJPY S06 SELL /
USDCAD S06 BUY shadow file mein bhi; GBPJPY S12 SELL /
NZDUSD S06 BUY sirf watcher mein), kul 37 signals, 3 win,
14 loss, 20 open, scored net -8R. Friday close-out
18:23 PKT.

16:58 PKT London retest-entry scan: executed trades pehle —
0 executed, 0 won, 0 lost, 0 open, balance/equity €1,134.64
(login 5944336 demo verify, koi pending order nahi).
Koi traded pair level par retest-hold entry + saaf H4/H1
alignment par nahi tha: EURUSD 1.07134 support break ke
baad retest-hold reject ka intezaar, USDJPY resistance
161.530-161.535 par extended, AUDUSD demand se oopar
0.64671 par extended aur H1 alignment saaf nahi, GBPUSD
double-top reject lekin duplicate window mein, USDCAD
retest zone se oopar extended aur duplicate window mein.
News blackout ab nahi (CAD retail sales 18:30 PKT).
Limits: aaj 0/3 executed, daily/weekly stop nahi laga.
Watcher signals alag: EURJPY 14:27 S06 BUY aur GBPJPY
16:08 S12 SELL SL score hue; 16:58 par 6 naye Grade B
signals record hue (EURUSD S06 SELL / USDJPY S02 BUY /
AUDUSD S02 BUY shadow file mein bhi; gold S01 BUY /
GBPJPY S06 BUY / EURGBP S01 BUY sirf watcher mein), kul
43 signals, 3 win, 16 loss, 24 open, scored net -10R.
Friday close-out 18:23 PKT.

17:14 PKT London retest-entry scan: executed trades pehle —
0 executed, 0 won, 0 lost, 0 open, balance/equity €1,134.64
(login 5944336 demo verify, koi pending order nahi).
Koi traded pair level par retest-hold entry + saaf H4/H1
alignment par nahi tha: EURUSD 1.07134-1.07153 retest
reject lekin duplicate window mein aur H4 alignment saaf
nahi, GBPUSD sweep ke baad 1.27923 par neeche extended,
USDJPY resistance 161.530-161.535 par lekin H1 trend
oopar, AUDUSD double-top 0.64701/0.64703 reject lekin H4
uptrend ke khilaf, USDCAD supply zone retest reject lekin
H1 shift oopar. News blackout ab nahi (CAD retail sales
18:30 PKT). Limits: aaj 0/3 executed, daily/weekly stop
nahi laga.
Watcher signals alag: gold 15:53 S01 BUY TP +2R score hua
(17:00 high 3657.41); 17:14 par 8 naye Grade B signals
record hue (GBPUSD S01 SELL / USDJPY S12 SELL / AUDUSD
S12 SELL / USDCAD S11 SELL shadow file mein bhi; gold
S06 BUY / EURJPY S06 BUY / USDCHF S11 SELL / NZDUSD S06
BUY sirf watcher mein), kul 51 signals, 4 win, 16 loss,
31 open, scored net -8R. Friday close-out 18:23 PKT.

18:23 PKT Friday New York close-out (retest-entry system):
executed trades pehle — 0 taken, 0 won, 0 lost, 0 open,
balance/equity €1,134.64 (login 5944336 demo verify, koi
pending order nahi). Account flat tha, is liye Friday
close-out mein band karne ko koi position nahi thi; Friday
rule ke tehat koi nayi executed trade nahi li gayi aur
close-out ke baad nayi watcher signal recording bhi band
hai (Monday tak). Poora din koi traded pair level par
retest-hold entry + saaf H4/H1 alignment ke saath execute
nahi hua — entries extended theen ya alignment saaf nahi
tha. Limits: aaj 0/3 executed, daily/weekly stop nahi laga.
Watcher signals alag: is check mein 4 TP +2R (EURGBP 14:55
S11 SELL, EURUSD 15:11 S01 SELL, GBPJPY 15:53 S02 BUY,
gold 16:58 S01 BUY), 7 SL -1R (USDCAD 14:27 S06 BUY,
GBPUSD 16:08 S12 SELL, USDCAD 16:08 S06 BUY, EURGBP 16:58
S01 BUY, GBPUSD 17:14 S01 SELL, gold 17:14 S06 BUY, EURJPY
17:14 S06 BUY) aur 2 expired (NZDUSD 13:27 -0.45R, EURGBP
13:27 +1.33R) score hue; kul 51 signals, 8 win, 23 loss,
2 expired, 18 open, scored net -6.12R. Traded-pair shadow
file alag: 25 signals, 2 win, 13 loss, 10 open, net -9R.
Ye watcher/shadow numbers executed results se alag hain,
merge nahi hue.

20:55 PKT Friday evening scan (retest-entry system, close-out
ke baad): executed trades pehle — 0 taken, 0 won, 0 lost,
0 open, balance/equity €1,134.64 (login 5944336 demo verify,
koi pending order nahi). Friday 18:23 close-out guzar chuka
hai, is liye koi nayi executed trade nahi li gayi aur nayi
watcher signal recording bhi band hai (Monday tak); sirf
open signals score hue. Watcher alag: 5 TP +2R, 8 SL -1R,
3 expired (+0.81R kul) is check mein score hue; kul
51 signals, 13 win, 31 loss, 5 expired, 2 open,
scored net -3.31R. Traded-pair shadow alag: 25 signals,
4 win, 17 loss, 2 expired, 2 open, net -8.37R. Dono open
signals (AUDUSD/USDCAD 17:14 SELL) ki window 21:14 PKT
khatm hogi. Ye numbers executed se alag hain, merge nahi hue.

21:52 PKT Friday evening report + weekly review (retest-entry
system ka pehla din):

EXECUTED TRADES PEHLE: 0 taken, 0 won, 0 lost, 0 open.
Day total 0R, week (naye/shadow system, Wed-Fri) executed
total 0R, daily -2R stop nahi laga, weekly -5R stop nahi
laga, limits 0/3. Balance/equity €1,134.64 (login 5944336
demo verify, koi open position/pending order nahi, aaj ke
get_deals/get_order_history khaali). Wajah: poora din koi
traded pair level par retest-hold entry + saaf H4/H1
alignment ke saath nahi aaya — entries extended theen ya
alignment saaf nahi tha, is liye koi trade execute nahi hui.
SL/TP unit check: executed trade koi nahi, unit ghalti ka
koi case nahi.

WATCHER DATA ALAG (executed se merge nahi): kul 51 signals,
13 win, 31 loss, 7 expired, 0 open, win 25.5%, net -1.98R,
expectancy -0.039R. Session: Tokyo/London 11 net -5.12R,
London 40 net +3.14R (best). Pair best EURGBP +4.33R,
gold/GBPJPY +4R each (signal-only, kabhi execute nahi);
worst GBPUSD -6R (0/6), USDCHF -4R. Strategy best S02
6 signals +3R (exp +0.500R), worst S12 8 signals -5.84R
(0 win). Traded-pair shadow file alag: 25 signals, 4 win,
17 loss, 4 expired, net -7.04R — yani jo pairs execute ho
sakte thay, un ke recorded (extended/counter-trend) signals
aaj nuqsan mein thay; retest-hold rule ne woh trades rok
kar balance mehfooz rakha, lekin din executed ke baghair gaya.

WEEKLY REVIEW (Friday): Executed pehle — Mon-Tue purana
maximum-trades system chala, Wed shaam shadow, Thu shadow,
Fri retest-entry; Wed-Fri naye system mein 0 executed, 0R.
Balance hafta shuru (Fri 2026-12-11 report) €1,148.37 se
ab €1,134.64, yani -€13.73 hafta, zyada tar Mon-Wed purane
system/grandfathered trades se. Watcher/shadow data alag:
Wed 16 Dec 26 signals net -9.58R, Thu 17 Dec 61 signals
net +15.14R (expired signals ka +10.14R shamil, capturable
profit nahi), Fri 18 Dec watcher 51 signals net -1.98R.
Teen din kul 138 non-executed signals, 32 win, 77 loss,
29 expired, net +3.58R. S01-S12 expectancy (non-executed):
positive — S02 34 signals +13.51R (exp +0.397R, sab se
mazboot bara sample), S03 2/2 +4R, S10 1/1 +2R, S07 1
+1.60R (ye teen chhotay sample hain), S11 10 signals
+0.02R (taqreeban zero); negative — S12 9 signals -6.84R,
S08 8 signals -5.42R, S01 38 signals -3.43R, S06 34
signals -0.86R, S04 1 signal -1R. S05/S09 ka koi signal
nahi bana. Session: London +8.14R, New York +0.56R,
Tokyo/London -5.12R. Ye sirf observation hai, rule change
Muhammad ki approval ke baghair nahi hoga.

Lesson of the day: retest-hold gate sakht hai — aaj 25
traded-pair setups mein ek bhi execute nahi hua, aur un
signals ka net -7.04R tha, to gate ne nuqsan roka; lekin
agar har din 0 executed raha to execution ka data nahi
milega. Loss pattern: GBPUSD 0/6 aur S12 double-top/bottom
0 win — counter-trend/extended entries hi haar rahi hain.
Agla qadam Muhammad ka faisla hai: ya gate waisa hi rakhen
aur Monday London/NY mein asal retest-hold ka intezaar
karen, ya entry zone ki definition (level se kitne pips
andar entry jaiz hai) wazeh karen. Balance €1,134.64.

## 2026-12-21 — Monday

08:27 PKT Sydney/Tokyo watcher wake (entries_allowed=false):
Executed pehle — 0 trade, koi execution nahi hui. cTrader
session dead hai: get_session_status, get_balance aur
get_positions teeno par HTTP 401 aaya, login 5944336 verify
nahi ho saka. Is liye watcher scan/signal recording/scoring
aur open-trade management is wake par nahi ho saka. Muhammad
ko secure reconnect karna hoga, Spotware Demo 5944336 select
karke (IC Markets nahi); Client ID/Secret chat mein nahi
bhejna. Balance is wake par verify nahi ho saka (aakhri
verified balance €1,134.64, Fri 2026-12-18).

09:33 PKT Sydney/Tokyo watcher wake (entries_allowed=false):
Executed pehle — 0 trade. cTrader session abhi bhi dead hai,
teeno checks (session/balance/positions) par HTTP 401, login
5944336 verify nahi ho saka; scan/signal recording/scoring/
management nahi ho saka. Secure reconnect zaroori hai,
Spotware Demo 5944336 select karke (IC Markets nahi).

09:34 PKT Monday morning management run: Executed pehle —
0 trade taken, 0 won, 0 lost, open verify nahi ho saka.
cTrader session ab bhi dead hai (get_session_status,
get_balance, get_positions — teeno HTTP 401), login 5944336
verify nahi ho saka; 08:27 PKT wake par bhi yehi haal tha.
Open-trade management, balance check aur watcher signal
recording/scoring nahi ho saka. Friday ke signals sab final
score ho chukay thay (0 open), weekend koi signal nahi, to
score karne ko kuch baqi nahi tha. Aakhri verified balance
€1,134.64 (Fri 2026-12-18, flat). Muhammad ko secure
reconnect karna hoga, Spotware Demo 5944336 select karke
(IC Markets nahi); Client ID/Secret chat mein nahi bhejna.
Reconnect na hua to 12:30 PKT execution window mein bhi
koi trade nahi lag sakegi. Watcher data alag: aaj abhi tak
koi signal record nahi hua (session dead ki wajah se).

13:27 PKT Tokyo/London retest-entry scan (entries_allowed=true):
Executed pehle — 0 trade taken, 0 won, 0 lost, open verify
nahi ho saka. cTrader session abhi bhi dead hai:
get_session_status, get_balance aur get_positions teeno par
HTTP 401, login 5944336 verify nahi ho saka. London/NY
execution window mein bhi scan/signal recording/scoring/
management/execution nahi ho saka. Watcher data alag: aaj
abhi tak koi signal record nahi hua (session dead). Aakhri
verified balance €1,134.64 (Fri 2026-12-18, flat). Muhammad
ko secure reconnect karna hoga, Spotware Demo 5944336 select
karke (IC Markets nahi); Client ID/Secret chat mein nahi
bhejna.

## 2026-12-21 — London scan 13:27 PKT
Executed pehle: 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session ab bhi dead (get_session_status/get_balance/get_positions sab HTTP 401, login 5944336 verify nahi hua; subah 08:27/09:33/09:34 PKT par bhi yehi tha). Scan, watcher recording/scoring aur execution nahi ho saka; aaj ki shadow/watcher file abhi tak nahi bani. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Muhammad ko secure reconnect karna hoga, Spotware Demo 5944336 select karke (IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

13:43 PKT Tokyo/London retest-entry scan (entries_allowed=true):
Executed pehle — 0 trade taken, 0 won, 0 lost, open verify
nahi ho saka. cTrader session abhi bhi dead hai,
get_session_status/get_balance/get_positions teeno HTTP 401,
login 5944336 verify nahi hua. Scan/recording/scoring/
management/execution nahi ho saka. Watcher data alag: aaj
abhi tak koi signal record nahi hua (session dead). Aakhri
verified balance €1,134.64 (Fri 2026-12-18, flat). Muhammad
ko secure reconnect karna hoga, Spotware Demo 5944336 select
karke (IC Markets nahi); Client ID/Secret chat mein nahi
bhejna.

14:27 PKT London retest-entry scan (entries_allowed=true):
Executed pehle — 0 trade taken, 0 won, 0 lost, open verify
nahi ho saka. cTrader session abhi bhi dead hai,
get_session_status/get_balance/get_positions teeno HTTP 401,
login 5944336 verify nahi hua. Scan/recording/scoring/
management/execution nahi ho saka. Watcher data alag: aaj
abhi tak koi signal record nahi hua (session dead). Aakhri
verified balance €1,134.64 (Fri 2026-12-18, flat). Muhammad
ko secure reconnect karna hoga, Spotware Demo 5944336 select
karke (IC Markets nahi); Client ID/Secret chat mein nahi
bhejna.

16:58 PKT London afternoon scan (2026-12-21, execution window ke andar):
Executed pehle — 0 trade taken, 0 won, 0 lost, open verify
nahi ho saka. cTrader session ab bhi dead hai,
get_session_status/get_balance/get_positions teeno HTTP 401,
login 5944336 verify nahi hua. Scan/recording/scoring/
management/execution nahi ho saka. Watcher data alag: aaj
abhi tak koi signal record nahi hua (session dead), aaj ki
shadow/watcher file nahi bani. Aakhri verified balance
€1,134.64 (Fri 2026-12-18, flat). Muhammad ko secure
reconnect karna hoga, Spotware Demo 5944336 select karke
(IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

16:58 PKT London retest-entry scan (entries_allowed=true):
Executed pehle — 0 trade taken, 0 won, 0 lost, open verify
nahi ho saka. cTrader session abhi bhi dead hai,
get_session_status/get_balance/get_positions teeno HTTP 401,
login 5944336 verify nahi hua. Scan/recording/scoring/
management/execution nahi ho saka. Watcher data alag: aaj
abhi tak koi signal record nahi hua (session dead). Aakhri
verified balance €1,134.64 (Fri 2026-12-18, flat). Muhammad
ko secure reconnect karna hoga, Spotware Demo 5944336 select
karke (IC Markets nahi); Client ID/Secret chat mein nahi
bhejna.

18:23 PKT London/New York retest-entry scan (entries_allowed=true):
Executed pehle — 0 trade taken, 0 won, 0 lost, open verify
nahi ho saka. cTrader session abhi bhi dead hai,
get_session_status/get_balance/get_positions teeno HTTP 401,
login 5944336 verify nahi hua. Scan/recording/scoring/
management/execution nahi ho saka. Watcher data alag: aaj
abhi tak koi signal record nahi hua (session dead), aaj ki
shadow/watcher file nahi bani. Aakhri verified balance
€1,134.64 (Fri 2026-12-18, flat). Muhammad ko secure
reconnect karna hoga, Spotware Demo 5944336 select karke
(IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

18:23 PKT New York scheduled check (2026-12-21, execution window ke andar): Executed pehle — 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session dead hai, teeno reads HTTP 401, login 5944336 verify nahi hua. Scan/recording/scoring/management/execution nahi ho saka. Watcher data alag: aaj koi signal record nahi hua. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Secure reconnect zaroori hai, Spotware Demo 5944336 select karke.

19:17 PKT London/New York retest-entry scan (2026-12-21, entries_allowed=true): Executed pehle — 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session dead hai, get_session_status/get_balance/get_positions teeno HTTP 401, login 5944336 verify nahi hua. Scan/recording/scoring/management/execution nahi ho saka. Watcher data alag: aaj koi signal record nahi hua, shadow/watcher file nahi bani. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Secure reconnect zaroori hai, Spotware Demo 5944336 select karke (IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

20:27 PKT London/New York retest-entry scan (2026-12-21, entries_allowed=true): Executed pehle — 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session dead hai, get_session_status/get_balance/get_positions teeno HTTP 401, login 5944336 verify nahi hua. Scan/recording/scoring/management/execution nahi ho saka. Watcher data alag: aaj koi signal record nahi hua, shadow/watcher file nahi bani. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Secure reconnect zaroori hai, Spotware Demo 5944336 select karke (IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

20:55 PKT London/New York retest-entry scan (2026-12-21, entries_allowed=true): Executed pehle — 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session dead hai, get_session_status/get_balance/get_positions teeno HTTP 401, login 5944336 verify nahi hua. Scan/recording/scoring/management/execution nahi ho saka. Watcher data alag: aaj koi signal record nahi hua, shadow/watcher file nahi bani. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Secure reconnect zaroori hai, Spotware Demo 5944336 select karke (IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

20:55 PKT Evening scheduled scan (2026-12-21, execution window ke andar): Executed pehle — 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session dead hai, get_session_status/get_balance/get_positions teeno HTTP 401, login 5944336 verify nahi hua. Scan/recording/scoring/management/execution nahi ho saka. Watcher data alag: aaj koi signal record nahi hua, shadow/watcher file nahi bani. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Secure reconnect zaroori hai, Spotware Demo 5944336 select karke (IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

21:52 PKT London/New York retest-entry scan (2026-12-21, entries_allowed=true): Executed pehle — 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session dead hai, get_session_status/get_balance/get_positions teeno HTTP 401, login 5944336 verify nahi hua. Scan/recording/scoring/management/execution nahi ho saka. Watcher data alag: aaj koi signal record nahi hua, shadow/watcher file nahi bani. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Secure reconnect zaroori hai, Spotware Demo 5944336 select karke (IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

## 2026-12-21 — Evening report 21:52 PKT (Monday, FINAL)
Executed pehle: 0 taken, 0 won, 0 lost, open verify nahi ho
saka, day 0R, week 0R, daily/weekly stop nahi laga. Balance
aaj verify nahi ho saka; aakhri verified €1,134.64 (Fri
2026-12-18, flat). cTrader session poora din dead raha
(08:27-21:52 PKT har check HTTP 401, login 5944336 verify
nahi hua), is liye execution window mein bhi scan/execution
nahi ho saka. Watcher data alag: 0 signals sab sessions/
pairs/strategies mein, net 0R — data record hi nahi ho saka.
Lesson: rukawat market nahi, session expiry hai; Muhammad ko
secure reconnect karna hoga, Spotware Demo 5944336 select
karke (IC Markets nahi), Client ID/Secret chat mein nahi.

22:07 PKT New York retest-entry scan (2026-12-21, entries_allowed=true): Executed pehle — 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session dead hai, get_session_status/get_balance/get_positions teeno HTTP 401, login 5944336 verify nahi hua. Scan/recording/scoring/management/execution nahi ho saka. Watcher data alag: aaj koi signal record nahi hua. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Secure reconnect zaroori hai, Spotware Demo 5944336 select karke (IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

22:22 PKT New York retest-entry scan (2026-12-21, entries_allowed=true): Executed pehle — 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session dead hai, get_session_status/get_balance/get_positions teeno HTTP 401, login 5944336 verify nahi hua. Scan/recording/scoring/management/execution nahi ho saka. Watcher data alag: aaj koi signal record nahi hua. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Secure reconnect zaroori hai, Spotware Demo 5944336 select karke (IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

22:37 PKT New York retest-entry scan (2026-12-21, entries_allowed=true): Executed pehle — 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session dead hai, get_session_status/get_balance/get_positions teeno HTTP 401, login 5944336 verify nahi hua. Scan/recording/scoring/management/execution nahi ho saka. Watcher data alag: aaj koi signal record nahi hua. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Secure reconnect zaroori hai, Spotware Demo 5944336 select karke (IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

22:52 PKT New York retest-entry scan (2026-12-21, entries_allowed=true): Executed pehle — 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session dead hai, get_session_status/get_balance/get_positions teeno HTTP 401, login 5944336 verify nahi hua. Scan/recording/scoring/management/execution nahi ho saka. Watcher data alag: aaj koi signal record nahi hua. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Secure reconnect zaroori hai, Spotware Demo 5944336 select karke (IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

23:01 PKT New York watcher wake (2026-12-21, entries_allowed=false): Executed pehle — 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session abhi bhi dead hai, get_session_status/get_balance/get_positions teeno HTTP 401, login 5944336 verify nahi hua. Signal recording/scoring/management nahi ho saka; watcher data alag — aaj kul 0 signals. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Secure reconnect zaroori hai, Spotware Demo 5944336 select karke (IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

23:31 PKT New York watcher wake (2026-12-21, entries_allowed=false): Executed pehle — 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session abhi bhi dead hai, get_session_status/get_balance/get_positions teeno HTTP 401, login 5944336 verify nahi hua. Signal recording/scoring/management nahi ho saka; watcher data alag — aaj kul 0 signals. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Secure reconnect zaroori hai, Spotware Demo 5944336 select karke (IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

00:01 PKT New York watcher wake (2026-12-22, entries_allowed=false): Executed pehle — 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session abhi bhi dead hai, get_session_status/get_balance/get_positions teeno HTTP 401, login 5944336 verify nahi hua. Signal recording/scoring/management nahi ho saka; watcher data alag — aaj abhi tak 0 signals. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Secure reconnect zaroori hai, Spotware Demo 5944336 select karke (IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

00:31 PKT New York watcher wake (2026-12-22, entries_allowed=false): Executed pehle — 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session abhi bhi dead hai, get_session_status/get_balance/get_positions teeno HTTP 401, login 5944336 verify nahi hua. Signal recording/scoring/management nahi ho saka; watcher data alag — aaj abhi tak 0 signals. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Secure reconnect zaroori hai, Spotware Demo 5944336 select karke (IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

01:01 PKT Sydney/New York watcher wake (2026-12-22, entries_allowed=false): Executed pehle — 0 taken, 0 won, 0 lost, open verify nahi ho saka. cTrader session abhi bhi dead hai, get_session_status/get_balance/get_positions teeno HTTP 401, login 5944336 verify nahi hua. Signal recording/scoring/management nahi ho saka; watcher data alag — aaj abhi tak 0 signals. Aakhri verified balance €1,134.64 (Fri 2026-12-18, flat). Secure reconnect zaroori hai, Spotware Demo 5944336 select karke (IC Markets nahi); Client ID/Secret chat mein nahi bhejna.

01:31 PKT Sydney/New York watcher wake (2026-12-22, entries_allowed=false): Executed pehle — 0 taken, 0 won, 0 lost, 0 open, balance/equity €1,134.64. cTrader session ab active hai, login 5944336 demo verify, koi open position nahi. Watcher data alag: 11 pairs scan, 7 naye Grade B signals record aur open — EURUSD S08 SELL, GBPUSD S08 SELL, USDJPY S12 BUY, AUDUSD S02 BUY, USDCAD S06 SELL, XAUUSD S01 BUY (record-only), GBPJPY S11 SELL (signal-only). Execution window band hai, is liye koi trade execute nahi hui. Detail: automation/watcher/2026-12-22.md.

08:27 PKT Sydney/Tokyo watcher wake (2026-12-22, entries_allowed=false): Executed pehle — 0 taken, 0 won, 0 lost, 0 open, balance/equity €1,134.64, login 5944336 demo verify. Watcher data alag: 01:31 walay 7 signals score hue, 2 win, 1 loss, 4 expired, scored net +4.26R; 11 pairs scan karke 9 naye Grade B signals record hue (EURUSD/GBPUSD/AUDUSD S06 SELL, USDJPY S11 SELL, XAUUSD S01 BUY record-only, EURJPY/GBPJPY/NZDUSD S06 SELL aur USDCHF S02 BUY signal-only), sab open. Execution window band hai, koi trade execute nahi hui. Detail: automation/watcher/2026-12-22.md.

09:34 PKT Morning management (2026-12-22, execution window band): Executed pehle — 0 taken, 0 won, 0 lost, 0 open, balance/equity €1,134.64, login 5944336 demo verify, koi open position nahi. Watcher data alag: aaj kul 16 signals, scored net +3.26R (2W/2L/4 expired/8 open); 08:27 wala XAUUSD S01 BUY (record-only) SL hit Loss -1R, baaki 8 open, expiry 12:27 PKT. Execution window 12:30 PKT khulegi. Detail: automation/watcher/2026-12-22.md.

09:33 PKT Sydney/Tokyo watcher wake (2026-12-22, entries_allowed=false): Executed pehle — 0 taken, 0 won, 0 lost, 0 open, balance/equity €1,134.64, login 5944336 demo verify. Watcher data alag: 08:27 ka XAUUSD S01 BUY SL hit, -1R, baaki 8 open; 11 pairs scan karke 6 naye Grade B signals record hue (GBPUSD S08 BUY, USDJPY/USDCAD S06 SELL, XAUUSD S10 SELL record-only, USDCHF/EURGBP S06 SELL signal-only), sab open. Kul watcher 22, scored net +3.26R, 14 open. Execution window band hai, koi trade execute nahi hui. Detail: automation/watcher/2026-12-22.md.

13:27 PKT London scan (execution window khula): Executed
pehle — 0 taken, 0 won, 0 lost, 0 open, balance/equity
€1,134.64, login 5944336 demo verify, koi open position
nahi. Koi retest-hold entry nahi mili: 5 traded pairs par
S06 setup bana lekin sab level se extended thay (AUDUSD sab
se qareeb, 0.64893 level se ~4.4 pips oopar, retest abhi
nahi), is liye chase nahi kiya, executed 0 raha. Watcher
data alag: purane signals score hue — 08:27 walay 3 win,
1 loss, 4 expired; 09:33 walay 4 loss, 2 abhi open; 10 naye
London Grade B signals record hue (EURGBP range mein, setup
nahi). Kul watcher 32 signals, scored net +4.63R (5W/7L/
8 expired/12 open) — ye executed result nahi hai. Detail:
automation/watcher/2026-12-22.md aur
automation/shadow/2026-12-22.md.

14:27 PKT London scan (2026-12-22, execution window khula):
Executed pehle — 1 taken, 0 won, 0 lost, 1 open, balance
€1,134.64, equity €1,134.52, login 5944336 demo verify.
USDJPY S06 SELL Grade A retest-reject entry 161.515,
SL 161.615, TP 161.315, 0.01 lot, position 312520626,
clientOrderId MUSE-RETEST-20261222-01, label MUSE-RETEST,
fill/SL/TP units verify. USDCAD retest same short-USD
direction ki wajah se record-only; EURUSD/GBPUSD/AUDUSD
retest scans ke darmiyan guzar gaye, entry extended, chase
nahi. Watcher data alag: kul 43 signals, scored net +1.52R
(5W/11L/10 expired/16 recorded open) — executed result nahi
hai. Detail: automation/watcher/2026-12-22.md aur
automation/shadow/2026-12-22.md.

16:58 PKT London afternoon scan (2026-12-22, execution
window khula): Executed pehle — 1 taken, 0 won, 1 lost,
0 open, balance/equity €1,133.98, login 5944336 demo
verify. USDJPY S06 SELL 161.515 ka SL 161.615 hit 16:23
PKT, -1R, -€0.66. Nayi trade 0, koi saaf retest-hold entry
nahi mili, chase nahi kiya. Watcher data alag: kul 54
signals, scored net -2.48R (6W/17L/10 expired/20 recorded
open) — executed result nahi hai. Detail:
automation/watcher/2026-12-22.md aur
automation/shadow/2026-12-22.md.

2026-12-22 18:23 PKT London/New York scan (execution window khula,
lekin ADP 18:15 PKT news blackout 18:30 PKT tak):
Executed pehle — 1 taken, 0 won, 1 lost, 0 open, balance/
equity €1,133.98, login 5944336 demo verify, koi open
position nahi. Nayi executed trade 0: news blackout tha
aur ADP spike par koi saaf retest-hold entry nahi thi,
entries extended theen, chase nahi kiya. Limits 1/3,
day -1R, daily -2R stop nahi laga. Watcher data alag:
purane signals mein 3 win (GBPUSD S02, USDCAD S06, XAUUSD
S11, +2R har ek), 4 loss (EURUSD/GBPUSD/EURJPY/GBPJPY),
4 expired (AUDUSD +0.58R, USDCAD +0.60R, USDCHF +0.84R,
NZDUSD +1.12R) score hue, 9 recorded abhi open; 11 naye
Grade B London/New York signals record hue. Kul watcher
65 signals, scored net +2.66R (9W/21L/14 expired/20
recorded open) — ye executed result nahi hai. Detail:
automation/watcher/2026-12-22.md aur
automation/shadow/2026-12-22.md.

2026-12-22 19:27 PKT London/New York scan (execution window
khula): Executed pehle — 1 taken, 0 won, 1 lost, 0 open,
balance/equity €1,133.98, login 5944336 demo verify, koi
open position nahi. Nayi executed trade 0: koi confirmed
level retest-hold entry nahi mili (GBPUSD/USDJPY level par
lekin closed-candle hold/shift confirm nahi, EURUSD/
AUDUSD/USDCAD extended), chase nahi kiya; consumer
confidence 20:00 PKT par hai (blackout 19:45 PKT se).
Limits 1/3, day -1R, daily -2R stop nahi laga. Watcher
data alag: purane signals mein 2 win (USDCHF S06, USDCAD
S06, +2R har ek), 3 loss (GBPUSD S06, XAUUSD S01, GBPJPY
S06), 2 expired (AUDUSD -0.27R, NZDUSD +0.63R) score hue,
13 recorded abhi open; 11 naye Grade B London/New York
signals record hue. Kul watcher 76 signals, scored net
+4.02R (11W/24L/16 expired/24 recorded open) — ye executed
result nahi hai. Detail: automation/watcher/2026-12-22.md
aur automation/shadow/2026-12-22.md.

2026-12-22 19:43 PKT London/New York scan (execution window
khula, consumer confidence 20:00 PKT ka blackout 19:45 PKT
se): Executed pehle — 1 taken, 0 won, 1 lost, 0 open,
balance/equity €1,133.98, login 5944336 demo verify, koi
open position nahi. Nayi executed trade 0: koi confirmed
level retest-hold entry nahi mili (EURUSD/AUDUSD extended,
GBPUSD shift confirm nahi, USDJPY range, USDCAD bounce),
news blackout qareeb tha, chase nahi kiya. Limits 1/3,
day -1R, daily -2R stop nahi laga. Watcher data alag:
purane signals mein 2 loss score hue (18:23 EURGBP S06
SELL SL hit; 19:27 XAUUSD S06 BUY ki ek hi candle mein
TP/SL dono touch = loss), -1R har ek, 22 recorded abhi
open; naye signals record nahi hue (19:27 walay setups ki
continuation, 60-minute duplicate rule). Kul watcher 76
signals, scored net +2.02R (11W/26L/16 expired/22 recorded
open) — ye executed result nahi hai. Detail:
automation/watcher/2026-12-22.md aur
automation/shadow/2026-12-22.md.

2026-12-22 20:22 PKT London/New York scan (execution window
khula, consumer confidence 20:00 PKT ka blackout 20:15 PKT
par khatm): Executed pehle — 1 taken, 0 won, 1 lost, 0 open,
balance/equity €1,133.98, login 5944336 demo verify, koi
open position nahi. Nayi executed trade 0: koi confirmed
level retest-hold entry nahi mili (GBPUSD level par lekin
closed-candle hold/shift confirm nahi, USDJPY SELL entry
extended aur retest baaki, baaki traded pairs extended/
mixed), chase nahi kiya. Limits 1/3, day -1R, daily -2R
stop nahi laga. Watcher data alag: purane signals mein
2 loss score hue (19:27 USDJPY S02 BUY aur GBPJPY S02 BUY,
SL hit, -1R har ek), 20 recorded abhi open thay; 3 naye
Grade B signals record hue (GBPUSD S06 BUY, USDJPY S06
SELL, GBPJPY S06 SELL signal-only), baaki 8 pairs 19:27
walay setups ki continuation thay aur 60-minute duplicate
rule ke andar thay. Kul watcher 79 signals, scored net
+0.02R (11W/28L/16 expired/23 recorded open) — ye
executed result nahi hai. Detail:
automation/watcher/2026-12-22.md aur
automation/shadow/2026-12-22.md.

2026-12-22 20:38 PKT London/New York scan (execution window
khula): Executed pehle — 1 taken, 0 won, 1 lost, 0 open,
balance/equity €1,133.98, login 5944336 demo verify, koi
open position nahi. Nayi executed trade 0: koi confirmed
level retest-hold entry nahi mili (GBPUSD closed-candle
confirm nahi, USDJPY range/mixed, EURUSD alignment mixed,
AUDUSD/USDCAD extended/confirm baaki), chase nahi kiya.
Limits 1/3, day -1R, daily -2R stop nahi laga. Watcher data
alag: purane signals mein koi naya TP/SL hit nahi; 8 naye
Grade B signals record hue, GBPUSD/USDJPY/GBPJPY 60-minute
duplicate rule ke andar thay. Kul watcher 87 signals,
scored net +0.02R (11W/28L/16 expired/31 recorded open) —
ye executed result nahi hai. Detail:
automation/watcher/2026-12-22.md aur
automation/shadow/2026-12-22.md.

## 2026-12-22 20:43 PKT — Signal recording band
Muhammad ka hukum: "Sirf signal recording band karo, retest system
waisa hi rakho." Signal recording/scoring band, watcher/shadow
files band, report sirf asal executed trades ki. Retest system
bilkul unchanged. Purani files history hain.

## 2026-12-22 20:46 PKT — Maximum-trades mode ON (Muhammad ka faisla, warning ke baad tap-confirm)
Muhammad ne warning sunne ke baad tap-confirm karke faisla kiya:
maximum-trades mode, 150 strategies (S01-S150 sab active, naye
repeatable setups S151+), koi limit nahi (na max trades/day, na max
open, na per-pair cap, na per-currency-direction cap, na daily/
weekly loss stop, na equity floor), execution 24h Mon-Fri tamam
sessions (Sydney/Tokyo/London/New York) mein, 11 pairs gold XAUUSD
samet execute honge. Warning mein 15-16 Dec ke nuqsan yaad dilaye
gaye thay (15 Dec ka din -€34 ke qareeb gaya tha, 5W/43SL) — us ke
baad bhi Muhammad ne yahi mode chuna. TEST setups (M5-only/
indicator-cross) bhi liye jayen ge, TEST mark ke saath; retest-hold
gate nahi hai; news par skip nahi hoga. Signal recording band hai,
koi watcher/shadow file nahi bane gi. Har executed trade journal
mein strategy, pair, direction, entry/SL/TP, TEST/clean aur result
(win/loss/breakeven) ke saath likhi jaye gi — per-strategy
win/loss record yahin se bane ga. Label MUSE-MAX. Demo Spotware
5944336 sirf, Friday 18:23 PKT close-out barkarar. Retest/shadow
system superseded hai.

## 2026-12-22 20:53 PKT — Maximum-trades scan (London/New York)
Executed pehle — aaj kul 9 taken, 0 won, 1 lost, 8 open,
balance €1,133.98, equity €1,132.82, login 5944336 demo verify.
Is scan mein 8 nayi TEST trades execute huin, sab fills aur
SL/TP units verify hue:
- EURJPY S08 SELL TEST, entry 172.931, SL 173.031, TP 172.731,
  MUSE-MAX-20261222-02, open.
- USDCAD S71 BUY TEST, entry 1.43491, SL 1.43391, TP 1.43691,
  MUSE-MAX-20261222-03, open.
- USDCHF S15 BUY TEST, entry 0.86428, SL 0.86328, TP 0.86628,
  MUSE-MAX-20261222-04, open.
- NZDUSD S15 SELL TEST, entry 0.53842, SL 0.53942, TP 0.53642,
  MUSE-MAX-20261222-05, open.
- AUDUSD S23 SELL TEST, entry 0.65050, SL 0.65150, TP 0.64850,
  MUSE-MAX-20261222-06, open.
- GBPJPY S07 SELL TEST, entry 206.685, SL 206.785, TP 206.485,
  MUSE-MAX-20261222-07, open.
- USDJPY S23 SELL TEST, entry 161.565, SL 161.665, TP 161.365,
  MUSE-MAX-20261222-08, open.
- XAUUSD S08 BUY TEST volume 100, entry 3601.44, SL 3597.44,
  TP 3609.44, MUSE-MAX-20261222-09, open.
Per-strategy aaj: S06 0W/1L, S08 2 open, S15 2 open, S23 2 open,
S71 1 open, S07 1 open.

## 2026-12-22 20:55 PKT — Evening scan, maximum-trades mode
Executed pehle — aaj kul 15 taken, 0 won, 1 lost, 14 open,
balance €1,133.98, equity €1,133.63, login 5944336 demo verify.
Is scan se 6 nayi TEST trades, fills/SL/TP units verify:
- EURUSD S58 SELL TEST, entry 1.07017, SL 1.07117, TP 1.06817,
  MUSE-MAX-20261222-01, open. M5 range break down.
- NZDUSD S08 SELL TEST, entry 0.53841, SL 0.53941, TP 0.53641,
  MUSE-MAX-20261222-10, open. M15 bearish engulfing.
- NZDUSD S58 SELL TEST, entry 0.53847, SL 0.53947, TP 0.53647,
  MUSE-MAX-20261222-11, open. M5 range break down.
- EURGBP S23 BUY TEST, entry 0.83676, SL 0.83576, TP 0.83876,
  MUSE-MAX-20261222-12, open. M15 bull pin.
- XAUUSD S58 SELL TEST volume 100, entry 3603.87, SL 3607.87,
  TP 3595.87, MUSE-MAX-20261222-13, open. M5 range break down,
  cTrader spot confirm; watcher ki gold BUY bhi open hai.
- GBPUSD S51 BUY TEST, entry 1.27909, SL 1.27809, TP 1.28109,
  MUSE-MAX-20261222-14, open. M5 sweep low + pin.
Watcher ne isi waqt -02 se -09 tak 8 trades pehle laga di
theen; un numbers par duplicate nahi bana. Breakeven koi nahi
(koi trade +10 pips par nahi). Per-strategy aaj: S06 0W/1L,
open S08 3, S15 2, S23 3, S58 3, S07 1, S51 1, S71 1.

## 2026-12-22 21:52 PKT — Evening report, maximum-trades mode (din ka final hisaab)
Executed pehle — aaj kul 15 taken, 1 won, 2 lost, 12 open,
balance €1,137.33, equity €1,137.44, login 5944336 demo verify.
Closed result 0R, EUR mein +€2.69 (shuruaat €1,134.64), kyunke
gold ka R forex se bara hai. Band trades: USDJPY S06 SELL clean
161.515 SL hit -1R -€0.66 (retest-reject fail); XAUUSD S08 BUY
TEST 3601.44 SL hit -1R -€3.98 (move neeche thi, BUY ghalat
side); XAUUSD S58 SELL TEST 3603.87 TP hit +2R +€7.33 (M5 range
break down sahi). Gold kul 1W/1L net +€3.35. Open 12 TEST forex
trades (EURJPY S08 SELL, USDCAD S71 BUY, USDCHF S15 BUY,
NZDUSD S15/S08/S58 SELL teen, AUDUSD S23 SELL, GBPJPY S07 SELL,
USDJPY S23 SELL, EURUSD S58 SELL, EURGBP S23 BUY, GBPUSD S51
BUY), sab SL10/TP20 pips, floating ~+€0.11, koi +10 pips par
nahi is liye breakeven move nahi hua. SL/TP units sab verify,
koi ghalti nahi. Per-strategy aaj: S58 1W/0L/2 open, S06 0W/1L,
S08 0W/1L/2 open, S15 2 open, S23 3 open, S07 1 open, S51 1 open,
S71 1 open. Lesson: dono taraf gold lene se SL+TP hua lekin 2R
TP se net plus raha; asal risk open 12 correlated forex trades
hain (NZDUSD 3 SELL), ek reversal kai SL saath hit kar sakta
hai — max mode mein logged hai, result kal aaye ga.

## 2026-12-22 21:52 PKT — Maximum-trades scan (London/New York)
Executed pehle — aaj kul 24 taken, 1 won, 2 lost, 21 open,
balance €1,137.33, equity €1,135.31, login 5944336 demo verify.
Breakeven koi nahi (koi open trade +10 pips par nahi tha).
11 pairs scan, 9 nayi TEST trades, fills/SL/TP units verify:
- EURUSD S51 BUY TEST, entry 1.07005, SL 1.06905,
  TP 1.07205, MUSE-MAX-20261222-15, open. M15 sweep low +
  M5 bullish engulfing.
- GBPUSD S66 SELL TEST, entry 1.27891, SL 1.27991,
  TP 1.27691, MUSE-MAX-20261222-16, open. M15 EMA cross down.
- USDJPY S07 BUY TEST, entry 161.620, SL 161.520,
  TP 161.820, MUSE-MAX-20261222-17, open. M15 inside break up.
- USDCAD S08 BUY TEST, entry 1.43492, SL 1.43392,
  TP 1.43692, MUSE-MAX-20261222-18, open. H1 bull engulfing.
- EURJPY S15 BUY TEST, entry 172.956, SL 172.856,
  TP 173.156, MUSE-MAX-20261222-19, open. Sweep low + engulf.
- GBPJPY S55 BUY TEST, entry 206.698, SL 206.598,
  TP 206.898, MUSE-MAX-20261222-20, open. M5 RSI bounce.
- USDCHF S66 BUY TEST, entry 0.86474, SL 0.86374,
  TP 0.86674, MUSE-MAX-20261222-21, open. M15 EMA cross up.
- EURGBP S08 BUY TEST, entry 0.83675, SL 0.83575,
  TP 0.83875, MUSE-MAX-20261222-22, open. M15 bull engulfing.
- XAUUSD S23 SELL TEST volume 100, entry 3597.37,
  SL 3601.37, TP 3589.37, MUSE-MAX-20261222-23, open.
  H1 bear pin, gold cTrader spot confirm.
AUDUSD/NZDUSD par nayi distinct setup nahi, exact duplicate
nahi lagaya. Per-strategy aaj: S06 0W/1L, S58 1W/2 open,
S08 1L/4 open, S15 3 open, S23 4 open, S07 2 open,
S51 2 open, S66 2 open, S55 1 open, S71 1 open.
Dono taraf ki aur correlated trades max mode mein logged hain.

## 2026-12-22 22:12 PKT — Maximum-trades scan (New York)
Executed pehle — aaj kul 34 taken, 1 won, 3 lost, 30 open,
balance €1,136.67, equity €1,139.07, login 5944336 demo verify.
Breakeven koi nahi (koi open trade +10 pips par nahi tha; gold
S23 SELL ~+$2.14, gold breakeven +$4 par hai). Band trade:
USDJPY S23 SELL TEST 161.565 SL hit, exit 161.666, -1R, -€0.66.
11 pairs scan, 10 nayi TEST trades, fills/SL/TP units verify:
- EURUSD S69 SELL TEST, entry 1.06979, SL 1.07079,
  TP 1.06779, MUSE-MAX-20261222-24, open. M5 RSI50 cross down.
- GBPUSD S07 BUY TEST, entry 1.27825, SL 1.27725,
  TP 1.28025, MUSE-MAX-20261222-25, open. M15 inside break up.
- USDJPY S08 BUY TEST, entry 161.656, SL 161.556,
  TP 161.856, MUSE-MAX-20261222-26, open. H4 bull engulfing.
- AUDUSD S69 BUY TEST, entry 0.64974, SL 0.64874,
  TP 0.65174, MUSE-MAX-20261222-27, open. M15 RSI50 cross up.
- USDCAD S07 SELL TEST, entry 1.43515, SL 1.43615,
  TP 1.43315, MUSE-MAX-20261222-28, open. M15 inside break dn.
- EURJPY S69 SELL TEST, entry 172.938, SL 173.038,
  TP 172.738, MUSE-MAX-20261222-29, open. M5 RSI50 cross down.
- GBPJPY S07 BUY TEST, entry 206.636, SL 206.536,
  TP 206.836, MUSE-MAX-20261222-30, open. M15 inside break up.
- NZDUSD S23 BUY TEST, entry 0.53832, SL 0.53732,
  TP 0.54032, MUSE-MAX-20261222-31, open. H1 bull pin.
- EURGBP S23 SELL TEST, entry 0.83695, SL 0.83795,
  TP 0.83495, MUSE-MAX-20261222-32, open. M15 bear pin.
- XAUUSD S07 SELL TEST volume 100, entry 3594.82,
  SL 3598.82, TP 3586.82, MUSE-MAX-20261222-33, open.
  H1 inside break dn, gold cTrader spot confirm.
USDCHF par distinct setup nahi (S66 BUY pehle se open, exact
duplicate nahi). Per-strategy aaj: S06 0W/1L, S58 1W/2 open,
S08 1L/5 open, S23 1L/5 open, S15 3 open, S07 6 open,
S69 3 open, S51 2 open, S66 2 open, S55 1 open, S71 1 open.
Dono taraf ki aur correlated trades max mode mein logged hain.
  ask 3594.72 order se pehle). Result: open.
USDCHF par nayi distinct setup nahi mili (M15 EMA 9/21 cross
up S66 BUY pehle se open hai, exact duplicate nahi lagaya).
Per-strategy aaj (executed sirf): S06 0W/1L, S58 1W/0L/2 open,
S08 0W/1L/5 open, S23 0W/1L/5 open, S15 3 open, S07 6 open,
S69 3 open, S51 2 open, S66 2 open, S55 1 open, S71 1 open.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max mode
mein logged hai, skip nahi. Balance €1,136.67, top-up ki
zaroorat nahi.

## 2026-12-22 22:22 PKT — Maximum-trades scan (New York)
Executed pehle — aaj kul 43 taken, 3 won, 5 lost, 35 open,
balance €1,150.20, equity €1,152.02, login 5944336 demo verify.
Band trades is dauraan: GBPUSD S51 BUY 1.27909 SL hit -1R -€1.03;
GBPJPY S55 BUY 206.698 SL hit -1R -€0.68; XAUUSD S23 SELL
3597.37 TP hit +2R +€7.91 (exit 3588.74); XAUUSD S07 SELL
3594.82 TP hit +2R +€7.33 (exit 3586.81). Gold breakeven move
ki koshish par dono positions TP se pehle hi band milin.
11 pairs scan, 9 nayi TEST trades, fills/SL/TP units verify:
- EURUSD S66 SELL TEST, entry 1.06979, SL 1.07079,
  TP 1.06779, MUSE-MAX-20261222-34, open. M15 EMA cross dn.
- GBPUSD S52 BUY TEST, entry 1.27808, SL 1.27708,
  TP 1.28008, MUSE-MAX-20261222-35, open. M5 bull engulfing.
- AUDUSD S60 SELL TEST, entry 0.64956, SL 0.65056,
  TP 0.64756, MUSE-MAX-20261222-36, open. M5 bear pin.
- USDCAD S60 BUY TEST, entry 1.43548, SL 1.43448,
  TP 1.43748, MUSE-MAX-20261222-37, open. M5 bull pin.
- EURJPY S69 BUY TEST, entry 172.969, SL 172.869,
  TP 173.169, MUSE-MAX-20261222-38, open. H4 RSI50 up.
- GBPJPY S08 SELL TEST, entry 206.633, SL 206.733,
  TP 206.433, MUSE-MAX-20261222-39, open. M15 bear engulf.
- NZDUSD S60 SELL TEST, entry 0.53816, SL 0.53916,
  TP 0.53616, MUSE-MAX-20261222-40, open. M5 bear pin.
- EURGBP S66 BUY TEST, entry 0.83709, SL 0.83609,
  TP 0.83909, MUSE-MAX-20261222-41, open. M15 EMA cross up.
- XAUUSD S08 SELL TEST volume 100, entry 3587.16,
  SL 3591.16, TP 3579.16, MUSE-MAX-20261222-42, open.
  M15 bear engulfing, gold cTrader spot confirm.
USDJPY/USDCHF par fresh distinct setup nahi (sirf pehle se open
exact duplicate), is liye nayi trade nahi. Per-strategy aaj:
S58 1W/2 open, S23 1W/1L/4 open, S07 1W/5 open, S06 0W/1L,
S51 0W/1L/1 open, S55 0W/1L, S08 1L/7 open, S15 3 open,
S69 4 open, S66 4 open, S60 3 open, S52 1 open, S71 1 open.
Dono taraf ki aur correlated trades max mode mein logged hain.

## 2026-12-22 22:43 PKT — Maximum-trades scan (New York, wake 22:37 PKT)
Executed pehle — aaj kul 53 taken, 3 won, 5 lost, 45 open,
balance €1,150.20, equity €1,150.10, login 5944336 demo verify.
Scan se pehle 35 open thay, koi trade +10 pips par nahi tha
(sab se zyada USDCHF S15 BUY ~+8.5 pips), breakeven move nahi
hua. 11 pairs H4/H1/M15/M5 scan hue, 10 nayi TEST trades
execute huin, sab fills aur SL/TP units get_positions se verify
hue (forex SL10/TP20 pips, JPY 10000/20000, gold SL $4/TP $8):
- EURUSD S99 SELL TEST 0.01 lot, entry 1.06963, SL 1.07063,
  TP 1.06763, position 312704653, MUSE-MAX-20261222-43.
  Wajah: M15 doji, agli candle neeche confirm. Result: open.
- GBPUSD S53 BUY TEST 0.01 lot, entry 1.27824, SL 1.27724,
  TP 1.28024, position 312704655, MUSE-MAX-20261222-44.
  Wajah: M5 inside-bar breakout up 2.0 pips. Result: open.
- USDJPY S23 SELL TEST 0.01 lot, entry 161.681, SL 161.781,
  TP 161.481, position 312704656, MUSE-MAX-20261222-45.
  Wajah: M15 bear pin rejection. Result: open.
- AUDUSD S53 BUY TEST 0.01 lot, entry 0.64970, SL 0.64870,
  TP 0.65170, position 312704658, MUSE-MAX-20261222-46.
  Wajah: M5 inside-bar breakout up 1.6 pips. Result: open.
- USDCAD S08 SELL TEST 0.01 lot, entry 1.43508, SL 1.43608,
  TP 1.43308, position 312704661, MUSE-MAX-20261222-47.
  Wajah: M15 bearish engulfing, strong down candle. Open.
- GBPJPY S66 SELL TEST 0.01 lot, entry 206.662, SL 206.762,
  TP 206.462, position 312704665, MUSE-MAX-20261222-48.
  Wajah: M15 EMA 9/21 cross down. Result: open.
- USDCHF S08 BUY TEST 0.01 lot, entry 0.86506, SL 0.86406,
  TP 0.86706, position 312704667, MUSE-MAX-20261222-49.
  Wajah: H4 bullish engulfing, sweep low ke baad. Open.
- NZDUSD S51 BUY TEST 0.01 lot, entry 0.53828, SL 0.53728,
  TP 0.54028, position 312704668, MUSE-MAX-20261222-50.
  Wajah: M5 sweep low, shift up. Result: open.
- EURGBP S15 SELL TEST 0.01 lot, entry 0.83682, SL 0.83782,
  TP 0.83482, position 312704671, MUSE-MAX-20261222-51.
  Wajah: M15 sweep high + bearish engulfing. Result: open.
- XAUUSD S66 SELL TEST volume 100 (1 oz), entry 3587.37,
  SL 3591.37, TP 3579.37, position 312704675,
  MUSE-MAX-20261222-52. Wajah: M15 EMA 9/21 cross down,
  gold cTrader spot par confirm (bid 3587.57 / ask 3587.60
  scan ke waqt). Result: open.
EURJPY par fresh distinct setup nahi mili (H1 bearish engulfing
S08 SELL pehle se open hai, exact duplicate nahi lagaya).
Per-strategy aaj (executed sirf): S58 1W/2 open, S23 1W/1L/5
open, S07 1W/5 open, S06 0W/1L, S51 0W/1L/2 open, S55 0W/1L,
S08 0W/1L/9 open, S15 4 open, S69 4 open, S66 6 open, S60 3
open, S52 1 open, S71 1 open, S53 2 open, S99 1 open.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max mode
mein logged hai, skip nahi. Balance €1,150.20, top-up ki
zaroorat nahi.

## 2026-12-22 22:57 PKT — Maximum-trades scan (New York, wake 22:52 PKT)
Executed pehle — aaj kul 63 taken, 3 won, 8 lost, 52 open,
balance €1,148.16, equity €1,144.75, login 5944336 demo verify.
Band trades is dauraan (deals se verify): GBPJPY S08 SELL
206.633 SL hit -1R -€0.68; GBPJPY S66 SELL 206.662 SL hit
-1R -€0.68; GBPJPY S07 SELL 206.685 SL hit -1R -€0.68.
Breakeven: GBPJPY S07 BUY 206.636 +11.0 pips par tha,
amend_position se SL 206.636 (breakeven), TP 206.836 resend,
position 312697818 verify.
11 pairs H4/H1/M15/M5 scan hue, 10 nayi TEST trades execute
huin, sab fills aur SL/TP units get_positions se verify hue
(forex SL10/TP20 pips, JPY 10000/20000, gold SL $4/TP $8):
- EURUSD S60 BUY TEST 0.01 lot, entry 1.07025, SL 1.06925,
  TP 1.07225, position 312711080, MUSE-MAX-20261222-53.
  Wajah: M5 bull pin bar. Result: open.
- GBPUSD S69 SELL TEST 0.01 lot, entry 1.27905, SL 1.28005,
  TP 1.27705, position 312711106, MUSE-MAX-20261222-54.
  Wajah: M5 RSI 50 cross down. Result: open.
- AUDUSD S52 BUY TEST 0.01 lot, entry 0.64994, SL 0.64894,
  TP 0.65194, position 312711143, MUSE-MAX-20261222-55.
  Wajah: M5 bullish engulfing. Result: open.
- USDCAD S52 SELL TEST 0.01 lot, entry 1.43479, SL 1.43579,
  TP 1.43279, position 312711193, MUSE-MAX-20261222-56.
  Wajah: M5 bearish engulfing. Result: open.
- EURJPY S59 BUY TEST 0.01 lot, entry 173.017, SL 172.917,
  TP 173.217, position 312711244, MUSE-MAX-20261222-57.
  Wajah: M5 teen bullish candles, high break. Result: open.
- GBPJPY S66 BUY TEST 0.01 lot, entry 206.787, SL 206.687,
  TP 206.987, position 312711282, MUSE-MAX-20261222-58.
  Wajah: M15 EMA 9/21 cross up. Result: open.
- USDCHF S23 SELL TEST 0.01 lot, entry 0.86464, SL 0.86564,
  TP 0.86264, position 312711306, MUSE-MAX-20261222-59.
  Wajah: M15 bear pin rejection. Result: open.
- NZDUSD S69 BUY TEST 0.01 lot, entry 0.53865, SL 0.53765,
  TP 0.54065, position 312711332, MUSE-MAX-20261222-60.
  Wajah: M5 RSI 50 cross up. Result: open.
- EURGBP S08 SELL TEST 0.01 lot, entry 0.83670, SL 0.83770,
  TP 0.83470, position 312711353, MUSE-MAX-20261222-61.
  Wajah: M15 bearish engulfing. Result: open.
- XAUUSD S07 SELL TEST volume 100 (1 oz), entry 3586.99,
  SL 3590.99, TP 3578.99, position 312711384,
  MUSE-MAX-20261222-62. Wajah: H1 inside-bar break down,
  gold cTrader spot par confirm (bid 3587.72 / ask 3587.78
  order se pehle). Result: open.
USDJPY par fresh distinct setup nahi mili (H4 bullish
engulfing S08 BUY pehle se open hai, exact duplicate nahi
lagaya). Per-strategy aaj (executed sirf): S58 1W/2 open,
S23 1W/1L/6 open, S07 1W/1L/5 open, S06 0W/1L, S51 0W/1L/2
open, S55 0W/1L, S08 0W/2L/9 open, S15 4 open, S69 6 open,
S66 0W/1L/6 open, S60 4 open, S52 3 open, S71 1 open,
S53 2 open, S99 1 open, S59 1 open.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max mode
mein logged hai, skip nahi. Balance €1,148.16, top-up ki
zaroorat nahi.

## 2026-12-22 23:10 PKT — Maximum-trades scan (New York, wake 23:07 PKT)
Executed pehle — aaj kul 73 taken, 4 won, 9 lost, 60 open,
balance €1,148.49, equity €1,142.73, login 5944336 demo verify.
Band trades is dauraan (deals se verify): GBPJPY S07 BUY
206.636 TP hit +€1.06; USDCAD S60 BUY 1.43548 SL hit -€0.73.
Breakeven: GBPUSD ki 3 BUY trades +10 pips se upar thin —
S07 1.27825 (position 312697769), S52 1.27808 (312703520),
S53 1.27824 (312704655) — teeno ka SL entry par (breakeven)
amend_position se lagaya, TP resend, verify ho gaya.
11 pairs H4/H1/M15/M5 scan hue, 10 nayi TEST trades execute
huin, sab fills aur SL/TP units get_positions se verify hue
(forex SL10/TP20 pips, JPY 10000/20000, gold SL $4/TP $8):
- EURUSD S08 SELL TEST 0.01 lot, entry 1.07015, SL 1.07115,
  TP 1.06815, position 312719112, MUSE-MAX-20261222-63.
  Wajah: H1 bearish engulfing. Result: open.
- GBPUSD S59 BUY TEST 0.01 lot, entry 1.27941, SL 1.27841,
  TP 1.28141, position 312719128, MUSE-MAX-20261222-64.
  Wajah: M15 teen bullish momentum candles. Result: open.
- USDJPY S69 BUY TEST 0.01 lot, entry 161.668, SL 161.568,
  TP 161.868, position 312719146, MUSE-MAX-20261222-65.
  Wajah: M15 RSI 50 cross up. Result: open.
- USDCAD S69 BUY TEST 0.01 lot, entry 1.43469, SL 1.43369,
  TP 1.43669, position 312719158, MUSE-MAX-20261222-66.
  Wajah: M5 RSI 50 cross up. Result: open.
- EURJPY S23 BUY TEST 0.01 lot, entry 173.010, SL 172.910,
  TP 173.210, position 312719179, MUSE-MAX-20261222-67.
  Wajah: M15 bull pin rejection. Result: open.
- GBPJPY S58 BUY TEST 0.01 lot, entry 206.837, SL 206.737,
  TP 207.037, position 312719186, MUSE-MAX-20261222-68.
  Wajah: M5 range break up 3.7 pips. Result: open.
- USDCHF S69 BUY TEST 0.01 lot, entry 0.86465, SL 0.86365,
  TP 0.86665, position 312719201, MUSE-MAX-20261222-69.
  Wajah: M5 RSI 50 cross up. Result: open.
- NZDUSD S08 BUY TEST 0.01 lot, entry 0.53874, SL 0.53774,
  TP 0.54074, position 312719219, MUSE-MAX-20261222-70.
  Wajah: H1 bullish engulfing. Result: open.
- EURGBP S59 SELL TEST 0.01 lot, entry 0.83642, SL 0.83742,
  TP 0.83442, position 312719232, MUSE-MAX-20261222-71.
  Wajah: M5 teen bearish momentum candles. Result: open.
- XAUUSD S23 SELL TEST volume 100 (1 oz), entry 3587.81,
  SL 3591.81, TP 3579.81, position 312719254,
  MUSE-MAX-20261222-72. Wajah: M15 bear pin rejection,
  gold cTrader spot par confirm (bid 3587.66 / ask 3587.79
  order se pehle). Result: open.
AUDUSD par fresh distinct setup nahi mili (M15/H1 bear pin
S23 SELL pehle se open hai, exact duplicate nahi lagaya).
Per-strategy aaj (executed sirf): S58 1W/3 open, S23 1W/1L/8
open, S07 2W/1L/4 open, S06 0W/1L, S51 0W/1L/2 open, S55
0W/1L, S08 0W/2L/11 open, S15 4 open, S69 9 open, S66
0W/1L/6 open, S60 0W/1L/3 open, S52 3 open, S71 1 open,
S53 2 open, S99 1 open, S59 3 open.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max mode
mein logged hai, skip nahi. Balance €1,148.49, top-up ki
zaroorat nahi.

## 2026-12-22 23:27 PKT — Maximum-trades scan (New York, wake 23:22 PKT)
Executed pehle — aaj kul 84 taken, 4 won, 11 lost, 69 open,
balance €1,147.12, equity €1,134.10, login 5944336 demo verify.
Band trades is dauraan (deals se verify): EURJPY S08 SELL
172.931 SL hit -€0.69; EURJPY S69 SELL 172.938 SL hit -€0.68.
Breakeven: koi naya candidate nahi (GBPUSD ki 3 BUY trades
pehle se breakeven SL par hain; sab se qareeb EURJPY S15 BUY
~+8.7 pips tha).
11 pairs H4/H1/M15/M5 scan hue, 11 nayi TEST trades execute
huin, sab fills aur SL/TP units get_positions se verify hue
(forex SL10/TP20 pips, JPY 10000/20000, gold SL $4/TP $8):
- EURUSD S52 BUY TEST 0.01 lot, entry 1.07036, SL 1.06936,
  TP 1.07236, position 312729056, MUSE-MAX-20261222-73.
  Wajah: M5 bullish engulfing. Result: open.
- GBPUSD S52 SELL TEST 0.01 lot, entry 1.27947, SL 1.28047,
  TP 1.27747, position 312729063, MUSE-MAX-20261222-74.
  Wajah: M5 bearish engulfing. Result: open.
- USDJPY S67 BUY TEST 0.01 lot, entry 161.676, SL 161.576,
  TP 161.876, position 312729074, MUSE-MAX-20261222-75.
  Wajah: H1 EMA 9/21 cross up. Result: open.
- AUDUSD S70 SELL TEST 0.01 lot, entry 0.65022, SL 0.65122,
  TP 0.64822, position 312729091, MUSE-MAX-20261222-76.
  Wajah: H1 RSI overbought rejection. Result: open.
- USDCAD S111 BUY TEST 0.01 lot, entry 1.43476, SL 1.43376,
  TP 1.43676, position 312729113, MUSE-MAX-20261222-77.
  Wajah: H4 RSI extreme fade up. Result: open.
- EURJPY S58 BUY TEST 0.01 lot, entry 173.050, SL 172.950,
  TP 173.250, position 312729126, MUSE-MAX-20261222-78.
  Wajah: M15 range break up. Result: open.
- GBPJPY S52 SELL TEST 0.01 lot, entry 206.856, SL 206.956,
  TP 206.656, position 312729144, MUSE-MAX-20261222-79.
  Wajah: M5 bearish engulfing. Result: open.
- USDCHF S55 BUY TEST 0.01 lot, entry 0.86463, SL 0.86363,
  TP 0.86663, position 312729158, MUSE-MAX-20261222-80.
  Wajah: M5 RSI bounce up. Result: open.
- NZDUSD S52 SELL TEST 0.01 lot, entry 0.53877, SL 0.53977,
  TP 0.53677, position 312729171, MUSE-MAX-20261222-81.
  Wajah: M5 bearish engulfing. Result: open.
- EURGBP S66 SELL TEST 0.01 lot, entry 0.83657, SL 0.83757,
  TP 0.83457, position 312729188, MUSE-MAX-20261222-82.
  Wajah: M15 EMA 9/21 cross down. Result: open.
- XAUUSD S59 BUY TEST volume 100 (1 oz), entry 3590.21,
  SL 3586.21, TP 3598.21, position 312729221,
  MUSE-MAX-20261222-83. Wajah: M5 momentum 3 up, gold
  cTrader spot par confirm (bid 3590.08 / ask 3590.21
  order se pehle). Result: open.
Per-strategy aaj (executed sirf): S58 1W/4 open, S23 1W/1L/8
open, S07 2W/1L/4 open, S06 0W/1L, S51 0W/1L/2 open, S55
0W/1L/1 open, S08 0W/3L/10 open, S15 4 open, S69 0W/1L/8
open, S66 0W/1L/7 open, S60 0W/1L/3 open, S52 7 open, S71
1 open, S53 2 open, S99 1 open, S59 4 open, S67 1 open,
S70 1 open, S111 1 open.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max mode
mein logged hai, skip nahi. Balance €1,147.12, top-up ki
zaroorat nahi.

## 2026-12-22 23:45 PKT — Maximum-trades scan (New York, wake 23:37 PKT)
Executed pehle — aaj kul 95 taken, 4 won, 14 lost, 77 open,
balance €1,135.05, equity €1,130.04, free margin €369.09,
login 5944336 demo verify.
Band trades is dauraan (deals se verify): XAUUSD S08 SELL
3587.16 SL hit -€3.92; XAUUSD S66 SELL 3587.37 SL hit -€4.08;
XAUUSD S07 SELL 3586.99 SL hit -€4.07. Gold upar gaya, teeno
gold SELL ek saath SL par band huin — ek hi gold move ki
stacking, max mode mein logged hai.
Breakeven: koi naya candidate nahi (GBPUSD ki 3 BUY trades
pehle se breakeven SL par hain, +10 pips se upar; us ke baad
sab se qareeb EURJPY S15 BUY ~+6.9 pips tha).
11 pairs H4/H1/M15/M5 scan hue, 11 nayi TEST trades execute
huin, sab fills aur SL/TP units get_positions se verify hue
(forex SL10/TP20 pips, JPY 10000/20000, gold SL $4/TP $8):
- EURUSD S23 BUY TEST 0.01 lot, entry 1.07027, SL 1.06927,
  TP 1.07227, position 312738117, MUSE-MAX-20261222-84.
  Wajah: H1 bull pin rejection. Result: open.
- GBPUSD S23 BUY TEST 0.01 lot, entry 1.27949, SL 1.27849,
  TP 1.28149, position 312738130, MUSE-MAX-20261222-85.
  Wajah: H1 bull pin rejection. Result: open.
- USDJPY S02 BUY TEST 0.01 lot, entry 161.689, SL 161.589,
  TP 161.889, position 312738139, MUSE-MAX-20261222-86.
  Wajah: H1 pullback, strong bull close. Result: open.
- AUDUSD S02 BUY TEST 0.01 lot, entry 0.65036, SL 0.64936,
  TP 0.65236, position 312738152, MUSE-MAX-20261222-87.
  Wajah: M15 pullback, close prev high se upar. Result: open.
- USDCAD S31 BUY TEST 0.01 lot, entry 1.43495, SL 1.43395,
  TP 1.43695, position 312738164, MUSE-MAX-20261222-88.
  Wajah: H4 Bollinger lower band tag + sweep low, mean
  reversion. Result: open.
- EURJPY S02 BUY TEST 0.01 lot, entry 173.050, SL 172.950,
  TP 173.250, position 312738179, MUSE-MAX-20261222-89.
  Wajah: H1 pullback, close prev high se upar. Result: open.
- GBPJPY S23 BUY TEST 0.01 lot, entry 206.879, SL 206.779,
  TP 207.079, position 312738206, MUSE-MAX-20261222-90.
  Wajah: H1 bull pin rejection. Result: open.
- USDCHF S02 BUY TEST 0.01 lot, entry 0.86478, SL 0.86378,
  TP 0.86678, position 312738232, MUSE-MAX-20261222-91.
  Wajah: M15 pullback, close prev high se upar. Result: open.
- NZDUSD S31 SELL TEST 0.01 lot, entry 0.53870, SL 0.53970,
  TP 0.53670, position 312738268, MUSE-MAX-20261222-92.
  Wajah: H4 Bollinger upper band tag + sweep high, mean
  reversion. Result: open.
- EURGBP S126 SELL TEST 0.01 lot, entry 0.83648, SL 0.83748,
  TP 0.83448, position 312738297, MUSE-MAX-20261222-93.
  Wajah: previous hour low break, body close neeche.
  Result: open.
- XAUUSD S52 BUY TEST volume 100 (1 oz), entry 3591.44,
  SL 3587.44, TP 3599.44, position 312738320,
  MUSE-MAX-20261222-94. Wajah: M5 bullish engulfing, gold
  cTrader spot par confirm (bid 3591.18 / ask 3591.30 order
  se pehle). Result: open.
Per-strategy aaj (executed sirf): S58 1W/4 open, S23 1W/1L/11
open, S07 2W/2L/3 open, S06 0W/1L, S51 0W/1L/2 open, S55
0W/1L/1 open, S08 0W/4L/9 open, S15 4 open, S69 0W/1L/8 open,
S66 0W/2L/6 open, S60 0W/1L/3 open, S52 8 open, S71 1 open,
S53 2 open, S99 1 open, S59 4 open, S67 1 open, S70 1 open,
S111 1 open, S02 4 open, S31 2 open, S126 1 open.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY/gold move se jurri hain — max
mode mein logged hai, skip nahi. Balance €1,135.05, free
margin €369.09, top-up ki zaroorat nahi.


## 2026-12-22 23:58 PKT — Maximum-trades scan (New York, wake 23:52 PKT)
Executed pehle — aaj kul 106 taken, 4 won, 15 lost, 87 open,
balance €1,131.06, equity €1,124.68, free margin €229.78,
login 5944336 demo verify.
Band trade is dauraan (deals se verify): XAUUSD S23 SELL
3587.81 SL hit -€3.99 (close 3591.91).
Breakeven: koi naya candidate nahi (GBPUSD ki 3 BUY trades
pehle se breakeven SL par hain; us ke baad sab se qareeb
USDJPY S07 BUY ~+7.6 pips tha).
11 pairs H4/H1/M15/M5 scan hue, 11 nayi TEST trades execute
huin, sab fills aur SL/TP units get_positions se verify hue
(forex SL10/TP20 pips, JPY 10000/20000, gold SL $4/TP $8):
- EURUSD S71 BUY TEST 0.01 lot, entry 1.07027, SL 1.06927,
  TP 1.07227, position 312745796, MUSE-MAX-20261222-95.
  Wajah: M15 MACD cross up, H1 trend up. Result: open.
- GBPUSD S51 BUY TEST 0.01 lot, entry 1.27929, SL 1.27829,
  TP 1.28129, position 312745813, MUSE-MAX-20261222-96.
  Wajah: M5 sweep low, close back inside. Result: open.
- USDJPY S52 BUY TEST 0.01 lot, entry 161.698, SL 161.598,
  TP 161.898, position 312745844, MUSE-MAX-20261222-97.
  Wajah: M5 bullish engulfing. Result: open.
- AUDUSD S66 BUY TEST 0.01 lot, entry 0.65025, SL 0.64925,
  TP 0.65225, position 312745862, MUSE-MAX-20261222-98.
  Wajah: M15 EMA 9/21 cross up. Result: open.
- USDCAD S01 BUY TEST 0.01 lot, entry 1.43502, SL 1.43402,
  TP 1.43702, position 312745877, MUSE-MAX-20261222-99.
  Wajah: H4 sweep low + shift, Bollinger lower tag, RSI
  oversold. Result: open.
- EURJPY S53 SELL TEST 0.01 lot, entry 173.061, SL 173.161,
  TP 172.861, position 312745896, MUSE-MAX-20261222-100.
  Wajah: M5 inside-bar breakout down. Result: open.
- GBPJPY S71 BUY TEST 0.01 lot, entry 206.861, SL 206.761,
  TP 207.061, position 312745927, MUSE-MAX-20261222-101.
  Wajah: M15 MACD cross up, H1 trend up. Result: open.
- USDCHF S53 BUY TEST 0.01 lot, entry 0.86481, SL 0.86381,
  TP 0.86681, position 312745949, MUSE-MAX-20261222-102.
  Wajah: M5 inside-bar breakout up. Result: open.
- NZDUSD S23 SELL TEST 0.01 lot, entry 0.53849, SL 0.53949,
  TP 0.53649, position 312745979, MUSE-MAX-20261222-103.
  Wajah: H1 bear pin rejection, RSI high. Result: open.
- EURGBP S52 BUY TEST 0.01 lot, entry 0.83663, SL 0.83563,
  TP 0.83863, position 312746006, MUSE-MAX-20261222-104.
  Wajah: M5 bullish engulfing. Result: open.
- XAUUSD S08 BUY TEST volume 100 (1 oz), entry 3589.12,
  SL 3585.12, TP 3597.12, position 312746029,
  MUSE-MAX-20261222-105. Wajah: H4 bullish engulfing, gold
  cTrader spot par confirm (bid 3589.23 / ask 3589.32 order
  se pehle). Result: open.
Per-strategy aaj (executed sirf): S58 1W/4 open, S23 1W/2L/11
open, S07 2W/2L/3 open, S06 0W/1L, S51 0W/1L/3 open, S55
0W/1L/1 open, S08 0W/4L/10 open, S15 4 open, S69 0W/1L/8 open,
S66 0W/2L/7 open, S60 0W/1L/3 open, S52 10 open, S71 3 open,
S53 4 open, S99 1 open, S59 4 open, S67 1 open, S70 1 open,
S111 1 open, S02 4 open, S31 2 open, S126 1 open, S01 1 open.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY/gold move se jurri hain — max
mode mein logged hai, skip nahi. Balance €1,131.06, free
margin €229.78, top-up ki zaroorat nahi.

## 2026-12-23 00:12 PKT — Maximum-trades scan (New York, wake 00:07 PKT)
Executed pehle — aaj kul 11 taken, 0 won, 0 lost, 98 open
(kal ki trades mila kar), balance €1,131.06, equity €1,139.21,
free margin €152.43, login 5944336 demo verify. Scan se pehle
87 open theen, koi band trade nahi hui is dauraan.
Breakeven: XAUUSD S08 BUY 3589.12 (position 312746029, ~+$5.3)
aur XAUUSD S59 BUY 3590.21 (position 312729221, ~+$4.2) ka SL
entry par (breakeven) kar diya, TP waisa hi resend hua, verify
ho gaya. GBPUSD ki 3 BUY pehle se breakeven par hain; forex
mein sab se qareeb EURJPY BUY ~+7.5 pips tha, +10 nahi hua.
11 pairs H4/H1/M15/M5 scan hue, 11 nayi TEST trades execute
huin, sab fills aur SL/TP units get_positions se verify hue
(forex SL10/TP20 pips, JPY 10000/20000, gold SL $4/TP $8):
- EURUSD S59 BUY TEST 0.01 lot, entry 1.07026, SL 1.06926,
  TP 1.07226, position 312753805, MUSE-MAX-20261223-01.
  Wajah: M15 momentum 3 up, H1 trend up. Result: open.
- GBPUSD S71 BUY TEST 0.01 lot, entry 1.27962, SL 1.27862,
  TP 1.28162, position 312753849, MUSE-MAX-20261223-02.
  Wajah: M15 MACD cross up, bull pin, H1 trend up. Result: open.
- USDJPY S15 SELL TEST 0.01 lot, entry 161.670, SL 161.770,
  TP 161.470, position 312753896, MUSE-MAX-20261223-03.
  Wajah: M15 sweep high, bear pin, shift down. Result: open.
- AUDUSD S51 SELL TEST 0.01 lot, entry 0.65026, SL 0.65126,
  TP 0.64826, position 312753934, MUSE-MAX-20261223-04.
  Wajah: M5 sweep high close back inside, H4 sweep high.
  Result: open.
- USDCAD S07 BUY TEST 0.01 lot, entry 1.43539, SL 1.43439,
  TP 1.43739, position 312753969, MUSE-MAX-20261223-05.
  Wajah: M15 inside-bar break up, RSI 50 cross up. Result: open.
- EURJPY S71 SELL TEST 0.01 lot, entry 173.026, SL 173.126,
  TP 172.826, position 312754023, MUSE-MAX-20261223-06.
  Wajah: M5 MACD cross down, H1 ke against TEST. Result: open.
- GBPJPY S100 BUY TEST 0.01 lot, entry 206.887, SL 206.787,
  TP 207.087, position 312754066, MUSE-MAX-20261223-07.
  Wajah: M15 hammer/bull pin, H1 trend up. Result: open.
- USDCHF S59 SELL TEST 0.01 lot, entry 0.86473, SL 0.86573,
  TP 0.86273, position 312754114, MUSE-MAX-20261223-08.
  Wajah: M5 momentum 3 down, EMA cross down. Result: open.
- NZDUSD S59 SELL TEST 0.01 lot, entry 0.53844, SL 0.53944,
  TP 0.53644, position 312754157, MUSE-MAX-20261223-09.
  Wajah: M15 momentum 3 down, M5 EMA cross down. Result: open.
- EURGBP S71 SELL TEST 0.01 lot, entry 0.83638, SL 0.83738,
  TP 0.83438, position 312754198, MUSE-MAX-20261223-10.
  Wajah: M15 MACD cross down, H1 trend down. Result: open.
- XAUUSD S58 BUY TEST volume 100 (1 oz), entry 3594.55,
  SL 3590.55, TP 3602.55, position 312754276,
  MUSE-MAX-20261223-11. Wajah: M5 range break up, EMA cross up,
  gold cTrader spot par confirm (bid 3594.47 / ask 3594.54
  order se pehle). Result: open.
Per-strategy aaj (executed sirf): S59 3 open, S71 3 open,
S15 1 open, S51 1 open, S07 1 open, S100 1 open, S58 1 open;
0 won, 0 lost abhi tak.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY/gold move se jurri hain — max
mode mein logged hai, skip nahi. Balance €1,131.06, free
margin €152.43, top-up ki zaroorat nahi.

## 2026-12-23 00:27 PKT — Maximum-trades scan (New York, wake 00:22 PKT)
Executed pehle — aaj kul 21 taken, 0 won, 0 lost, 108 open
(kal ki trades mila kar), balance €1,131.06, equity €1,140.31,
free margin €23.11, login 5944336 demo verify. Scan se pehle
98 open theen, koi band trade nahi hui is dauraan.
Breakeven: koi naya nahi — GBPUSD ki 3 BUY pehle se breakeven
par hain (+11.5 se +13.2 pips); us ke baad sab se qareeb
USDCAD BUY ~+7.9 pips tha, +10 nahi hua.
11 pairs H4/H1/M15/M5 scan hue, 10 nayi TEST trades execute
huin, sab fills aur SL/TP units get_positions se verify hue
(forex SL10/TP20 pips, JPY 10000/20000):
- EURUSD S23 BUY TEST 0.01 lot, entry 1.07028, SL 1.06928,
  TP 1.07228, position 312765298, MUSE-MAX-20261223-12.
  Wajah: H1 pin bar, low rejection, H1 trend up. Result: open.
- GBPUSD S08 BUY TEST 0.01 lot, entry 1.27952, SL 1.27852,
  TP 1.28152, position 312765340, MUSE-MAX-20261223-13.
  Wajah: M15 bullish engulfing, H1 trend up. Result: open.
- USDJPY S67 BUY TEST 0.01 lot, entry 161.679, SL 161.579,
  TP 161.879, position 312765382, MUSE-MAX-20261223-14.
  Wajah: H1 EMA 9/21 cross up, momentum up. Result: open.
- AUDUSD S71 BUY TEST 0.01 lot, entry 0.65029, SL 0.64929,
  TP 0.65229, position 312765458, MUSE-MAX-20261223-15.
  Wajah: M15 MACD cross up, H1 trend up. Result: open.
- USDCAD S66 BUY TEST 0.01 lot, entry 1.43536, SL 1.43436,
  TP 1.43736, position 312765548, MUSE-MAX-20261223-16.
  Wajah: M15 EMA 9/21 cross up, engulfing, RSI 50 cross up.
  Result: open.
- EURJPY S52 BUY TEST 0.01 lot, entry 173.043, SL 172.943,
  TP 173.243, position 312765607, MUSE-MAX-20261223-17.
  Wajah: M5 bullish engulfing, H1 trend up. Result: open.
- GBPJPY S23 BUY TEST 0.01 lot, entry 206.875, SL 206.775,
  TP 207.075, position 312765646, MUSE-MAX-20261223-18.
  Wajah: M15 pin bar, low rejection, H1 trend up. Result: open.
- USDCHF S23 BUY TEST 0.01 lot, entry 0.86489, SL 0.86389,
  TP 0.86689, position 312765690, MUSE-MAX-20261223-19.
  Wajah: M15 pin bar, low rejection. Result: open.
- NZDUSD S96 SELL TEST 0.01 lot, entry 0.53839, SL 0.53939,
  TP 0.53639, position 312765741, MUSE-MAX-20261223-20.
  Wajah: M15 three black crows, down momentum. Result: open.
- EURGBP S10 SELL TEST 0.01 lot, entry 0.83647, SL 0.83747,
  TP 0.83447, position 312765779, MUSE-MAX-20261223-21.
  Wajah: H1 teen candles down, H1 trend down. Result: open.
- XAUUSD S69 BUY TEST volume 100 (1 oz) REJECT hua:
  NOT_ENOUGH_MONEY. Wajah thi M15 RSI 50 cross up, gold
  cTrader spot par confirm tha (bid 3594.58 / ask 3594.66
  order se pehle), lekin free margin kam par gaya.
  clientOrderId MUSE-MAX-20261223-22 istemal hua, trade nahi
  khuli.
Per-strategy aaj (executed sirf): S71 4 open, S59 3 open,
S23 3 open, S15 1 open, S51 1 open, S07 1 open, S100 1 open,
S58 1 open, S08 1 open, S67 1 open, S66 1 open, S52 1 open,
S96 1 open, S10 1 open; 0 won, 0 lost abhi tak.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max mode
mein logged hai, skip nahi. Balance €1,131.06 lekin free
margin sirf €23.11 reh gaya hai (108 open trades margin kha
rahi hain) — gold trade reject ho gayi, Muhammad ko demo
top-up karna hoga warna nayi trades ruk jayengi.

## 2026-12-23 00:43 PKT — Maximum-trades scan (New York, wake 00:37 PKT)
Executed pehle — aaj kul 26 taken, 0 won, 0 lost (aaj ki trades
mein), 112 open (kal ki trades mila kar), balance €1,138.39,
equity €1,145.48, free margin sirf €2.80, login 5944336 demo
verify. Scan se pehle 108 open theen; is dauraan kal ki XAUUSD
S08 BUY 3589.12 (position 312746029, breakeven par thi) TP
3597.12 par band hui, balance €1,131.06 se €1,138.39 ho gaya
(takreeban +€7.33) — ye kal ki trade ki jeet hai, aaj ki nahi.
Breakeven: EURJPY S15 BUY 172.956 (position 312689717, +10.6
pips) aur XAUUSD S52 BUY 3591.44 (position 312738320, ~+$5.2)
ka SL entry par (breakeven) kar diya, TP waisa hi resend hua,
verify ho gaya.
11 pairs H4/H1/M15/M5 scan hue, 5 nayi TEST trades execute
huin, sab fills aur SL/TP units get_positions se verify hue
(forex SL10/TP20 pips, JPY 10000/20000, gold SL $4/TP $8):
- XAUUSD S134 BUY TEST volume 100 (1 oz), entry 3596.56,
  SL 3592.56, TP 3604.56, position 312778084,
  MUSE-MAX-20261223-23. Wajah: M5 Donchian-20 high break up,
  gold cTrader spot par confirm (bid 3596.62 / ask 3596.65
  order se pehle). Result: open.
- USDJPY S10 BUY TEST 0.01 lot, entry 161.690, SL 161.590,
  TP 161.890, position 312778125, MUSE-MAX-20261223-24.
  Wajah: H1 teen strong candles up. Result: open.
- EURJPY S10 BUY TEST 0.01 lot, entry 173.066, SL 172.966,
  TP 173.266, position 312778166, MUSE-MAX-20261223-25.
  Wajah: H1 teen strong candles up. Result: open.
- AUDUSD S02 BUY TEST 0.01 lot, entry 0.65033, SL 0.64933,
  TP 0.65233, position 312778294, MUSE-MAX-20261223-28.
  Wajah: H1 trend up, M5 shift up. Result: open.
- EURGBP S71 BUY TEST 0.01 lot, entry 0.83672, SL 0.83572,
  TP 0.83872, position 312778346, MUSE-MAX-20261223-30.
  Wajah: M15 MACD cross up. Result: open.
Margin reject (NOT_ENOUGH_MONEY), trade nahi khuli: GBPJPY
S96 BUY (MUSE-MAX-20261223-26), USDCHF S101 BUY (-27),
NZDUSD S10 SELL (-29), EURUSD S02 BUY (-31), GBPUSD S60 BUY
(-32), USDCAD S52 BUY (-33). Free margin sirf €2.80 reh gaya
hai — account ab nayi trade nahi khol sakta, Muhammad ko demo
top-up karna hoga warna maximum-trades system ruk jayega.
Per-strategy aaj (executed sirf): S71 5 open, S59 3 open,
S23 3 open, S10 3 open, S15 1, S51 1, S07 1, S100 1, S58 1,
S08 1, S67 1, S66 1, S52 1, S96 1, S134 1, S02 1; aaj ki
trades mein 0 won, 0 lost abhi tak. Kal ki band jeet: XAUUSD
S08 1 won (~+€7.33).
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY/gold move se jurri hain — max
mode mein logged hai, skip nahi.

## 2026-12-23 00:55 PKT — Maximum-trades scan (New York, wake 00:52 PKT)
Executed pehle — aaj kul 26 taken, 0 won, 0 lost (aaj ki trades
mein), 112 open (kal ki trades mila kar), balance €1,138.39,
equity €1,142.14, free margin -€0.54 (scan shuru mein -€7.16),
login 5944336 demo verify. Koi nayi trade execute nahi hui aur
koi trade band nahi hui is wake mein.
Breakeven: EURJPY S69 BUY 172.969 (position 312703531, +10.3
pips) ka SL entry 172.969 par kar diya, TP 173.169 waisa hi
resend hua, get_positions se verify ho gaya. GBPUSD ki 3 BUY,
EURJPY S15 BUY aur gold ki 2 BUY pehle se breakeven par hain;
us ke baad sab se qareeb AUDUSD BUY ~+6.8 pips tha.
11 pairs H1/M15 scan hue (spot prices cTrader par confirm,
gold bid 3595.92 / ask 3596.05), lekin free margin negative hai
is liye account nayi trade nahi khol sakta — pichle wake mein
6 orders NOT_ENOUGH_MONEY se reject ho chuke hain, is wake mein
dobara reject orders nahi bheje. Muhammad ko demo top-up karna
hoga warna maximum-trades system nayi trades nahi le sakega;
open 112 trades SL/TP/breakeven par chalti rahengi.
Per-strategy aaj (executed sirf): S71 5 open, S59 3 open,
S23 3 open, S10 3 open, S15 1, S51 1, S07 1, S100 1, S58 1,
S08 1, S67 1, S66 1, S52 1, S96 1, S134 1, S02 1; aaj ki
trades mein 0 won, 0 lost abhi tak.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY/gold move se jurri hain — max
mode mein logged hai, skip nahi.

## 2026-12-23 01:15 PKT — Maximum-trades scan (Sydney/New York, wake 01:07 PKT)
Executed pehle — aaj kul 36 taken, 0 won, 2 lost, 118 open
(kal ki trades mila kar), balance €1,129.88, equity €1,123.68,
free margin €31.59, login 5944336 demo verify. Scan shuru mein
110 open theen, balance €1,134.26 tha.
Band trades: aaj ki XAUUSD S134 BUY 3596.56 SL par band,
net -€3.91; aaj ki XAUUSD S58 BUY 3594.55 SL ke qareeb
3590.21 par band, net -€4.22. Kal ki 2 gold BUY breakeven par
band huin (S59 net -€0.16, S52 net -€0.22 commission).
Breakeven: koi naya nahi — GBPUSD ki 3 BUY pehle se breakeven
par hain (+10.3 se +12.0 pips); us ke baad sab se qareeb
EURJPY BUY ~+9.1 pips tha, +10 nahi hua.
11 pairs H4/H1/M15/M5 scan hue, 10 nayi TEST trades execute
huin, sab fills aur SL/TP units get_positions se verify hue
(forex SL10/TP20 pips, JPY 10000/20000):
- USDCHF S10 BUY TEST 0.01 lot, entry 0.86515, SL 0.86415,
  TP 0.86715, position 312800602, MUSE-MAX-20261223-34.
  Wajah: H1 teen candles up, M15 RSI 50 cross up. Result: open.
- NZDUSD S10 SELL TEST 0.01 lot, entry 0.53844, SL 0.53944,
  TP 0.53644, position 312800630, MUSE-MAX-20261223-35.
  Wajah: H1 teen candles down, M15 bear engulfing. Result: open.
- EURJPY S60 BUY TEST 0.01 lot, entry 173.053, SL 172.953,
  TP 173.253, position 312800666, MUSE-MAX-20261223-36.
  Wajah: M5 bull pin, H1 trend up. Result: open.
- GBPJPY S60 BUY TEST 0.01 lot, entry 206.862, SL 206.762,
  TP 207.062, position 312800695, MUSE-MAX-20261223-37.
  Wajah: M5 bull pin, RSI 50 cross up, H1 trend up. Result: open.
- EURUSD S71 SELL TEST 0.01 lot, entry 1.07029, SL 1.07129,
  TP 1.06829, position 312800737, MUSE-MAX-20261223-38.
  Wajah: M5 MACD cross down, RSI 50 cross down. Result: open.
- GBPUSD S71 SELL TEST 0.01 lot, entry 1.27936, SL 1.28036,
  TP 1.27736, position 312800776, MUSE-MAX-20261223-39.
  Wajah: M15 MACD cross down. Result: open.
- USDJPY S71 SELL TEST 0.01 lot, entry 161.688, SL 161.788,
  TP 161.488, position 312800822, MUSE-MAX-20261223-40.
  Wajah: M15 MACD cross down. Result: open.
- AUDUSD S71 SELL TEST 0.01 lot, entry 0.65017, SL 0.65117,
  TP 0.64817, position 312800864, MUSE-MAX-20261223-41.
  Wajah: M15 MACD cross down. Result: open.
- EURGBP S69 SELL TEST 0.01 lot, entry 0.83657, SL 0.83757,
  TP 0.83457, position 312800909, MUSE-MAX-20261223-42.
  Wajah: M15 RSI 50 cross down, H1 trend down. Result: open.
- USDCAD S69 SELL TEST 0.01 lot, entry 1.43516, SL 1.43616,
  TP 1.43316, position 312800944, MUSE-MAX-20261223-43.
  Wajah: M5 RSI 50 cross down. Result: open.
- XAUUSD S71 SELL TEST volume 100 (1 oz) REJECT hua:
  NOT_ENOUGH_MONEY. Wajah thi M15 MACD/RSI 50 cross down,
  gold cTrader spot par confirm tha (bid 3592.34 / ask
  3592.44 order se pehle), lekin free margin kam hai.
  clientOrderId MUSE-MAX-20261223-44 istemal hua, trade
  nahi khuli.
Per-strategy aaj (executed sirf): S71 9 open, S10 5 open,
S59 3 open, S23 3 open, S69 3 open, S60 2 open, S15 1, S51 1,
S07 1, S100 1, S08 1, S67 1, S66 1, S52 1, S96 1, S02 1 open;
S58 1 lost, S134 1 lost; aaj 0 won, 2 lost.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max
mode mein logged hai, skip nahi. Free margin sirf €31.59 hai
(118 open trades) — gold trade reject ho gayi, Muhammad ko
demo top-up karna hoga warna nayi gold/bari trades rukengi.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max
mode mein logged hai, skip nahi. Free margin sirf €31.59 hai
(118 open trades) — gold trade reject ho gayi, Muhammad ko
demo top-up karna hoga warna nayi gold/bari trades rukengi.

## 2026-12-23 01:30 PKT — Maximum-trades scan (Sydney/New York, wake 01:22 PKT)
Executed pehle — aaj kul 40 taken, 0 won, 2 lost, 122 open
(kal ki trades mila kar), balance €1,129.88, equity €1,121.74,
free margin €5.75, login 5944336 demo verify. Scan shuru mein
118 open theen, balance €1,129.88, free margin €28.62 tha.
Breakeven: koi naya nahi — GBPUSD ki 3 BUY pehle se breakeven
par hain (+11 se +13 pips); us ke baad sab se qareeb USDCHF
BUY ~+8.4 pips tha, +10 nahi hua.
11 pairs H4/H1/M15/M5 scan hue, 4 nayi TEST trades execute
huin, sab fills aur SL/TP units get_positions se verify hue
(forex SL10/TP20 pips, JPY 10000/20000):
- EURUSD S52 SELL TEST 0.01 lot, entry 1.07024, SL 1.07124,
  TP 1.06824, position 312810232, MUSE-MAX-20261223-45.
  Wajah: M5 bearish engulfing. Result: open.
- GBPUSD S69 BUY TEST 0.01 lot, entry 1.27940, SL 1.27840,
  TP 1.28140, position 312810271, MUSE-MAX-20261223-46.
  Wajah: M5 RSI 50 cross up, H1 trend up. Result: open.
- EURJPY S69 SELL TEST 0.01 lot, entry 173.041, SL 173.141,
  TP 172.841, position 312810298, MUSE-MAX-20261223-47.
  Wajah: M5 RSI 50 cross down. Result: open.
- GBPJPY S69 BUY TEST 0.01 lot, entry 206.862, SL 206.762,
  TP 207.062, position 312810323, MUSE-MAX-20261223-48.
  Wajah: M5 RSI 50 cross up, H1 trend up. Result: open.
Margin reject (NOT_ENOUGH_MONEY), trade nahi khuli: USDCHF
S60 BUY (MUSE-MAX-20261223-49), XAUUSD S08 BUY volume 100
(-50, gold cTrader spot par confirm tha bid 3589.18 / ask
3589.22 order se pehle). Exact-duplicate open honay par skip:
USDJPY S23 SELL, AUDUSD S23 SELL, USDCAD S69 BUY, NZDUSD
S23 BUY, EURGBP S23 BUY.
Per-strategy aaj (executed sirf): S71 9 open, S69 6 open,
S10 5 open, S59 3 open, S23 3 open, S60 2 open, S52 2 open,
S15 1, S51 1, S07 1, S100 1, S08 1, S67 1, S66 1, S96 1,
S02 1 open; S58 1 lost, S134 1 lost; aaj 0 won, 2 lost.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max mode
mein logged hai, skip nahi. Free margin sirf €5.75 hai
(122 open trades) — account ab nayi trade nahi khol sakta,
Muhammad ko demo top-up karna hoga warna maximum-trades
system nayi trades nahi le sakega.
S10 5 open, S59 3 open, S23 3 open, S60 2 open, S52 2 open,
S15 1, S51 1, S07 1, S100 1, S08 1, S67 1, S66 1, S96 1,
S02 1 open; S58 1 lost, S134 1 lost; aaj 0 won, 2 lost.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max mode
mein logged hai, skip nahi. Free margin sirf €5.75 hai
(122 open trades) — account ab nayi trade nahi khol sakta,
Muhammad ko demo top-up karna hoga warna maximum-trades
system nayi trades nahi le sakega.

## 2026-12-23 01:42 PKT — Maximum-trades scan (Sydney/New York, wake 01:37 PKT)
Executed pehle — aaj kul 46 taken, 0 won, 2 lost, 128 open
(kal ki trades mila kar), balance €1,129.88, equity €1,118.88,
free margin sirf €2.89, login 5944336 demo verify. Scan shuru
mein 122 open theen, balance €1,129.88, free margin €3.16 tha,
koi trade band nahi hui is wake mein.
Breakeven: koi naya nahi — GBPUSD ki 3 BUY pehle se breakeven
par hain (+10.1 se +11.8 pips); us ke baad sab se qareeb
USDCHF BUY ~+8.2 pips tha, +10 nahi hua.
11 pairs H4/H1/M15/M5 scan hue, 6 nayi TEST trades execute
huin, sab fills aur SL/TP units get_positions se verify hue
(forex SL10/TP20 pips, JPY 10000/20000):
- GBPUSD S08 SELL TEST 0.01 lot, entry 1.27925, SL 1.28025,
  TP 1.27725, position 312813354, MUSE-MAX-20261223-52.
  Wajah: M15 bearish engulfing. Result: open.
- USDJPY S69 SELL TEST 0.01 lot, entry 161.682, SL 161.782,
  TP 161.482, position 312813357, MUSE-MAX-20261223-53.
  Wajah: M5 RSI 50 cross down. Result: open.
- USDCAD S60 SELL TEST 0.01 lot, entry 1.43487, SL 1.43587,
  TP 1.43287, position 312813365, MUSE-MAX-20261223-55.
  Wajah: M5 bear pin, H1 trend down. Result: open.
- GBPJPY S69 SELL TEST 0.01 lot, entry 206.828, SL 206.928,
  TP 206.628, position 312813369, MUSE-MAX-20261223-56.
  Wajah: H4 RSI 50 cross down. Result: open.
- USDCHF S69 SELL TEST 0.01 lot, entry 0.86513, SL 0.86613,
  TP 0.86313, position 312813371, MUSE-MAX-20261223-57.
  Wajah: M15 RSI 50 cross down. Result: open.
- EURGBP S69 BUY TEST 0.01 lot, entry 0.83660, SL 0.83560,
  TP 0.83860, position 312813378, MUSE-MAX-20261223-59.
  Wajah: H4 RSI 50 cross up. Result: open.
Margin reject (NOT_ENOUGH_MONEY), trade nahi khuli: EURUSD
S69 BUY (MUSE-MAX-20261223-51), AUDUSD S59 BUY (-54),
NZDUSD S51 SELL (-58), XAUUSD S66 BUY volume 100 (-60, gold
cTrader spot par confirm tha bid 3596.80 / ask 3596.83 scan
ke waqt). EURJPY par fresh setup exact-duplicate open tha
(S71 SELL / S69 SELL / S60 BUY pehle se open), is liye skip.
Per-strategy aaj (executed sirf): S69 10 open, S71 9 open,
S10 5 open, S59 3 open, S23 3 open, S60 3 open, S52 2 open,
S08 2 open, S15 1, S51 1, S07 1, S100 1, S67 1, S66 1,
S96 1, S02 1 open; S58 1 lost, S134 1 lost; aaj 0 won, 2 lost.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max mode
mein logged hai, skip nahi. Free margin sirf €2.89 hai
(128 open trades) — 4 orders margin se reject hue, Muhammad
ko demo top-up karna hoga warna nayi trades rukti rahengi.

## 2026-12-23 01:58 PKT — Maximum-trades scan (Sydney/New York, wake 01:52 PKT)
Executed pehle — aaj kul 51 taken, 0 won, 2 lost, 133 open
(kal ki trades mila kar), balance €1,129.88, equity €1,118.89,
free margin sirf €2.90, login 5944336 demo verify. Scan shuru
mein 128 open theen, balance €1,129.88, free margin €4.41 tha,
koi trade band nahi hui is wake mein.
Breakeven: koi naya nahi — GBPUSD ki 3 BUY pehle se breakeven
par hain (+11.2 se +12.9 pips); us ke baad sab se qareeb
USDCHF BUY ~+9.3 pips tha, +10 nahi hua.
11 pairs H4/H1/M15/M5 scan hue, 5 nayi TEST trades execute
huin, sab fills aur SL/TP units get_positions se verify hue
(forex SL10/TP20 pips, JPY 10000/20000):
- GBPUSD S07 SELL TEST 0.01 lot, entry 1.27953, SL 1.28053,
  TP 1.27753, position 312814451, MUSE-MAX-20261223-62.
  Wajah: M15 inside-bar break down. Result: open.
- AUDUSD S08 SELL TEST 0.01 lot, entry 0.65038, SL 0.65138,
  TP 0.64838, position 312814463, MUSE-MAX-20261223-64.
  Wajah: M15 bearish engulfing, H4 sweep high. Result: open.
- USDCAD S23 SELL TEST 0.01 lot, entry 1.43445, SL 1.43545,
  TP 1.43245, position 312814467, MUSE-MAX-20261223-65.
  Wajah: H1 bear pin, trend down. Result: open.
- EURJPY S60 SELL TEST 0.01 lot, entry 173.031, SL 173.131,
  TP 172.831, position 312814470, MUSE-MAX-20261223-66.
  Wajah: M5 bear pin. Result: open.
- USDCHF S51 SELL TEST 0.01 lot, entry 0.86521, SL 0.86621,
  TP 0.86321, position 312814475, MUSE-MAX-20261223-67.
  Wajah: M5 sweep high, close back inside. Result: open.
Margin reject (NOT_ENOUGH_MONEY), trade nahi khuli: EURUSD
S69 BUY (MUSE-MAX-20261223-61), USDJPY S23 BUY (-63),
NZDUSD S01 SELL (-68), XAUUSD S08 BUY volume 100 (-69, gold
cTrader spot par confirm tha bid 3599.28 / ask 3599.39 scan
ke waqt). GBPJPY aur EURGBP par fresh signals exact-duplicate
open the (GBPJPY S69 SELL / S60 BUY, EURGBP S69 BUY / S23 BUY),
is liye skip.
Per-strategy aaj (executed sirf): S69 10 open, S71 9 open,
S10 5 open, S23 4 open, S60 4 open, S59 3 open, S08 3 open,
S52 2 open, S07 2 open, S51 2 open, S15 1, S100 1, S67 1,
S66 1, S96 1, S02 1 open; S58 1 lost, S134 1 lost; aaj
0 won, 2 lost.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max
mode mein logged hai, skip nahi. Free margin sirf €2.90 hai
(133 open trades) — 4 orders margin se reject hue, Muhammad
ko demo top-up karna hoga warna nayi trades rukti rahengi;
sirf hedging direction wali trades margin mein fit ho rahi
hain.

## 2026-12-23 02:13 PKT — Maximum-trades scan (Sydney/New York, wake 02:07 PKT)
Executed pehle — aaj kul 56 taken, 0 won, 4 lost, 136 open
(kal ki trades mila kar; aaj ki 52 open), balance €1,128.41,
equity €1,118.86, free margin sirf €0.03, login 5944336 demo
verify. Scan shuru mein 131 open theen, balance €1,128.41,
free margin €21.54 tha.
Band trades (pichli report ke baad): USDCAD BUY 1.43539 SL
1.43439 par band, net -€0.73; USDCAD BUY 1.43536 SL 1.43436
par band, net -€0.74.
Breakeven: USDCHF S15 BUY (kal ki, entry 0.86428) +10.2 pips
par SL breakeven 0.86428 kar diya, TP 0.86628 resend, verify
ho gaya, position 312668773.
11 pairs H4/H1/M15/M5 scan hue, 5 nayi TEST trades execute
huin, sab fills aur SL/TP units get_positions se verify hue
(forex SL10/TP20 pips, JPY 10000/20000):
- USDJPY S01 SELL TEST 0.01 lot, entry 161.677, SL 161.777,
  TP 161.477, position 312816183, MUSE-MAX-20261223-70.
  Wajah: M15 sweep high, close back inside. Result: open.
- USDJPY S23 BUY TEST 0.01 lot, entry 161.678, SL 161.578,
  TP 161.878, position 312816186, MUSE-MAX-20261223-71.
  Wajah: H4 bull pin. Result: open.
- AUDUSD S08 BUY TEST 0.01 lot, entry 0.65030, SL 0.64930,
  TP 0.65230, position 312816190, MUSE-MAX-20261223-72.
  Wajah: M15/H1 bullish engulfing. Result: open.
- AUDUSD S23 BUY TEST 0.01 lot, entry 0.65030, SL 0.64930,
  TP 0.65230, position 312816191, MUSE-MAX-20261223-73.
  Wajah: H1 bull pin. Result: open.
- EURJPY S23 SELL TEST 0.01 lot, entry 173.027, SL 173.127,
  TP 172.827, position 312816200, MUSE-MAX-20261223-76.
  Wajah: M15 bear pin. Result: open.
Margin reject (NOT_ENOUGH_MONEY), trade nahi khuli: USDCAD
S71 SELL (-74), USDCAD S02 SELL (-75), USDCHF S07 BUY (-77),
USDCHF S01 BUY (-78), NZDUSD S01 SELL (-79), XAUUSD S02 BUY
volume 100 (-80) aur XAUUSD S69 BUY volume 100 (-81); gold
cTrader spot par confirm tha (bid 3598.72 / ask 3598.85 scan
ke waqt). EURUSD/GBPJPY par fresh setup nahi tha; GBPUSD aur
EURGBP par signals exact-duplicate open the, is liye skip.
Per-strategy aaj (executed sirf, open): S71 9, S69 9, S23 7,
S10 5, S60 4, S08 4, S59 3, S51 2, S52 2, S15 1, S100 1,
S67 1, S96 1, S02 1, S07 1, S01 1; aaj 0 won, 4 lost
(S58 1, S134 1, USDCAD 2).
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max mode
mein logged hai, skip nahi. Free margin sirf €0.03 hai
(136 open trades) — account ab nayi trade nahi khol sakta,
Muhammad ko demo top-up karna hoga warna maximum-trades
system nayi trades nahi le sakega.
open hain aur kai ek hi USD/JPY move se jurri hain — max mode
mein logged hai, skip nahi. Free margin sirf €0.03 hai
(136 open trades) — account ab nayi trade nahi khol sakta,
Muhammad ko demo top-up karna hoga warna maximum-trades
system nayi trades nahi le sakega.

## 2026-12-23 02:25 PKT — Maximum-trades scan (Sydney/New York, wake 02:22 PKT)
Executed pehle — aaj kul 56 taken, 0 won, 4 lost, 136 open
(kal ki trades mila kar; aaj ki 52 open), balance €1,128.41,
equity €1,118.26, free margin -€0.57 (scan shuru mein €0.34),
login 5944336 demo verify. Koi trade band nahi hui is wake mein
aur koi nayi trade execute nahi hui — sab orders margin se
reject hue.
Breakeven: koi naya nahi — GBPUSD ki 3 BUY aur USDCHF S15 BUY
pehle se breakeven par hain (+9.3 se +14.5 pips); us ke baad
sab se qareeb GBPJPY BUY ~+6.9 pips tha, +10 nahi hua.
11 pairs H1/M15/M5 scan hue. Fresh non-duplicate setups par
7 orders bheje, sab NOT_ENOUGH_MONEY se reject, trade nahi
khuli: USDJPY S51 SELL (MUSE-MAX-20261223-82), USDCAD S51 BUY
(-83), EURJPY S10 SELL (-84), EURJPY S08 SELL (-85), NZDUSD
S51 SELL (-86), XAUUSD S69 BUY volume 100 (-87) aur XAUUSD
S23 BUY volume 100 (-88); gold cTrader spot par confirm tha
(bid 3599.78 / ask 3599.81 scan ke waqt). Baaki pairs par
signals exact-duplicate open the ya fresh setup nahi tha
(GBPJPY/EURGBP par koi fresh setup nahi).
Per-strategy aaj (executed sirf, open): S71 9, S69 9, S23 7,
S10 5, S60 4, S08 4, S59 3, S51 2, S52 2, S15 1, S100 1,
S67 1, S96 1, S02 1, S07 1, S01 1; aaj 0 won, 4 lost.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max mode
mein logged hai, skip nahi. Free margin negative hai (136
open trades) — account ab nayi trade nahi khol sakta,
Muhammad ko demo top-up karna hoga warna maximum-trades
system nayi trades nahi le sakega; open trades SL/TP/
breakeven par chalti rahengi.

## 2026-12-23 02:42 PKT — Maximum-trades scan (Sydney/New York, wake 02:37 PKT)
Executed first — today total 56 taken, 0 won, 4 lost, 136 open
(including yesterday's trades; 52 of today's still open),
balance €1,128.41, equity €1,106.07, free margin -€12.76,
login 5944336 demo verify. No trade closed in this wake and
no new trade executed — forex market closed tha aur gold
margin se reject hua (detail neeche).
Breakeven: koi naya nahi — GBPUSD ki 3 BUY aur USDCHF S15 BUY
pehle se breakeven par hain (+10.5 se +13.0 pips); us ke baad
sab se qareeb USDCHF BUY ~+7.0 pips tha, +10 nahi hua.
11 pairs H4/H1/M15/M5 scan hue. Fresh non-duplicate setups
par 11 orders bheje, koi fill nahi hua:
- MARKET_CLOSED reject (forex spot 02:29 PKT se ruka hua tha,
  lagta hai daily break hai; next wake par dobara check hoga):
  EURUSD S07 SELL TEST (MUSE-MAX-20261223-89), GBPUSD S23 SELL
  TEST (-90), AUDUSD S52 SELL TEST (-91), USDCAD S23 BUY TEST
  (-92), EURJPY S07 SELL TEST (-93), EURJPY S58 SELL TEST
  (-94), GBPJPY S23 SELL TEST (-95), USDCHF S71 BUY TEST (-96),
  EURGBP S07 SELL TEST (-97). Sab 0.01 lot, SL10/TP20 pips
  (JPY pairs 10000/20000 units) ke saath bheje gaye the.
- XAUUSD S07 SELL TEST volume 100 (MUSE-MAX-20261223-98)
  NOT_ENOUGH_MONEY se reject, gold cTrader spot par confirm
  tha (bid 3596.74 / ask 3596.94 order se pehle), SL $4/TP $8.
- XAUUSD S71 SELL TEST volume 100 (MUSE-MAX-20261223-99)
  rate-limit (BLOCKED_PAYLOAD_TYPE) se reject; is wake mein
  dobara try nahi kiya.
USDJPY aur NZDUSD par fresh signals exact-duplicate open the
ya valid fresh setup nahi tha, is liye order nahi bheja.
Baaki pairs par bhi kai signals exact-duplicate open the ya
marginal break (<1 pip) the, wo skip hue.
Per-strategy today (executed only, open): S71 9, S69 9, S23 7,
S10 5, S60 4, S08 4, S59 3, S51 2, S52 2, S15 1, S100 1,
S67 1, S96 1, S02 1, S07 1, S01 1; today 0 won, 4 lost.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max mode
mein logged hai, skip nahi. Free margin -€12.76 hai (136 open
trades) — account ab nayi trade nahi khol sakta, Muhammad ko
demo top-up karna hoga warna maximum-trades system nayi
trades nahi le sakega; open trades SL/TP/breakeven par chalti
rahengi. Forex market closed hona alag temporary wajah hai,
margin wala masla us ke baad bhi rahega jab tak top-up ya
trades close na hon.

## 2026-12-23 02:58 PKT — Maximum-trades scan (Sydney/New York, wake 02:52 PKT)
Executed first — today total 56 taken, 0 won, 4 lost, 136 open
(including yesterday's trades; 52 of today's still open),
balance €1,128.41, equity €1,106.07, free margin -€12.76,
login 5944336 demo verify. Is wake mein koi trade band nahi
hui aur koi nayi trade execute nahi hui.
Breakeven: koi naya nahi — GBPUSD ki 3 BUY (+11.3 se +13.0
pips) aur USDCHF S15 BUY (+10.5 pips) pehle se breakeven par
hain; us ke baad sab se qareeb USDCHF BUY aur EURJPY SELL
~+7.0 pips the, +10 nahi hua.
11 pairs H4/H1/M15/M5 scan hue. Fresh non-duplicate setups
par 7 orders bheje, koi fill nahi hua:
- MARKET_CLOSED reject (forex spot 02:29 PKT se ruka hua hai,
  daily break lagta hai): EURUSD S07 SELL TEST
  (MUSE-MAX-20261223-100), GBPUSD S23 SELL TEST (-101),
  AUDUSD S52 SELL TEST (-102), USDCAD S23 BUY TEST (-103),
  GBPJPY S23 SELL TEST (-104), EURGBP S07 SELL TEST (-105).
  Sab 0.01 lot, SL10/TP20 pips (GBPJPY 10000/20000 units).
- XAUUSD S08 BUY TEST volume 100 (MUSE-MAX-20261223-106)
  NOT_ENOUGH_MONEY se reject, gold cTrader spot par confirm
  tha (bid 3599.32 / ask 3599.52 order se pehle), SL $4/TP $8.
USDJPY S23 BUY, GBPUSD S52 SELL, AUDUSD S23 SELL, USDCHF
S23 BUY, NZDUSD S52 SELL aur EURGBP S59 SELL exact-duplicate
open the, is liye skip; USDCHF break sirf 0.2 pip aur EURGBP
break 0.1 pip marginal tha, wo bhi skip. EURJPY par fresh
valid setup nahi tha.
Per-strategy today (executed only, open): S71 9, S69 9, S23 7,
S10 5, S60 4, S08 4, S59 3, S51 2, S52 2, S15 1, S100 1,
S67 1, S96 1, S02 1, S07 1, S01 1; today 0 won, 4 lost.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max mode
mein logged hai, skip nahi. Free margin -€12.76 hai (136 open
trades) — account ab nayi trade nahi khol sakta, Muhammad ko
demo top-up karna hoga warna maximum-trades system nayi
trades nahi le sakega; open trades SL/TP/breakeven par chalti
rahengi. Forex market closed hona alag temporary wajah hai,
margin wala masla us ke baad bhi rahega jab tak top-up ya
trades close na hon.

## 2026-12-23 03:14 PKT — Maximum-trades scan (Sydney, wake 03:07 PKT)
Executed pehle — aaj kul 61 taken, aaj ki 47 open, kul 115 open
(kal ki trades mila kar), balance €1,103.70, equity €1,064.57,
free margin €104.19, login 5944336 demo verify. Aaj band hui
trades kul 33 hain: 1 won, 32 lost, net -€27.36. In mein se
26 trades 03:00-03:01 PKT Sydney reopen par gap/spread widen
hone se SL par band huin (EURJPY, USDJPY, GBPJPY, NZDUSD,
USDCHF, EURGBP), balance €1,128.41 se €1,103.70 ho gaya.
Breakeven: koi naya nahi — GBPUSD ki 3 BUY pehle se breakeven
par hain (+7.9 se +9.6 pips); koi aur trade +10 pips par nahi thi.
11 pairs H4/H1/M15/M5 scan hue. USDJPY/EURJPY/GBPJPY/USDCHF/
NZDUSD par Sydney reopen spread 7-19 pips tha, 10-pip SL spread
ke andar par raha tha, is liye un pairs par nayi entry nahi li;
baaki fresh non-duplicate setups par 5 nayi TEST trades execute
huin, sab fills aur SL/TP units get_positions se verify hue
(forex SL10/TP20 pips, units 100/200):
- EURUSD S115 BUY TEST 0.01 lot, entry 1.07005, SL 1.06905,
  TP 1.07205, position 312820209, MUSE-MAX-20261223-107.
  Wajah: Sydney reopen gap down fade, low rejection. Result: open.
- GBPUSD S115 BUY TEST 0.01 lot, entry 1.27937, SL 1.27837,
  TP 1.28137, position 312820210, MUSE-MAX-20261223-108.
  Wajah: Sydney reopen gap down fade. Result: open.
- AUDUSD S115 BUY TEST 0.01 lot, entry 0.65039, SL 0.64939,
  TP 0.65239, position 312820211, MUSE-MAX-20261223-109.
  Wajah: gap down fade, H1 trend up. Result: open.
- USDCAD S59 BUY TEST 0.01 lot, entry 1.43499, SL 1.43399,
  TP 1.43699, position 312820212, MUSE-MAX-20261223-110.
  Wajah: M5 momentum 3 up, Sydney reopen. Result: open.
- EURGBP S102 BUY TEST 0.01 lot, entry 0.83656, SL 0.83556,
  TP 0.83856, position 312820214, MUSE-MAX-20261223-111.
  Wajah: gap fill up, Sydney reopen. Result: open.
- XAUUSD S59 BUY TEST volume 100 (MUSE-MAX-20261223-112)
  MARKET_CLOSED se reject hua; gold cTrader spot bid 3599.39 /
  ask 3599.59 tha lekin timestamp 02:59 PKT ka stale tha, gold
  market abhi band hai. Trade nahi khuli.
Per-strategy aaj (executed sirf, open): S71 9, S69 8, S23 5,
S59 4, S08 4, S10 3, S115 3, S51 2, S60 2, S15 1, S96 1,
S02 1, S52 1, S07 1, S01 1, S102 1.
Correlation note: kai pairs par dono taraf (BUY+SELL) trades
open hain aur kai ek hi USD/JPY move se jurri hain — max mode
mein logged hai, skip nahi. Free margin €104.19 hai, top-up ki
filhaal zaroorat nahi, lekin 115 open trades ki wajah se margin
dobara jaldi bhar sakta hai.

## 2026-12-23 03:59 PKT — Maximum-trades scan (Sydney, wake 03:53 PKT)
Executed pehle — aaj kul 70 taken, aaj band hui 64 trades
(kal ki open trades mila kar): 1 won, 63 lost, net -€72.04,
kul 93 open, balance €1,059.02, equity €1,022.34, free
margin €449.20, login 5944336 demo verify. 03:14 PKT ke baad
balance €1,103.70 se €1,059.02 ho gaya — Sydney session mein
wide spread (GBPJPY 34, USDCHF 24.3, GBPUSD 17.8, EURJPY 12.7,
EURGBP 12.6 pips) ke saath purani trades SL par band hoti
rahin; ye loss pattern hai: Sydney early hours mein spread
10-pip SL se bara hai, is liye un pairs par nayi entry nahi li.
Breakeven: koi naya nahi — koi open trade +10 pips par nahi thi
(spread profit kha raha tha).
11 pairs H4/H1/M15/M5 scan hue. Gold XAUUSD spot stale tha
(02:59 PKT timestamp, bid 3599.39 / ask 3599.59), market band
lagta hai, is liye gold order nahi bheja. Wide-spread pairs
(GBPUSD/EURJPY/GBPJPY/USDCHF/EURGBP) par entry skip ki kyun ke
spread SL ke barabar ya us se bara tha. Baaki fresh
non-duplicate setups par 9 nayi TEST trades execute huin, sab
fills aur SL/TP units get_positions se verify hue (forex
SL10/TP20 pips units 100/200, USDJPY 10000/20000):
- EURUSD S31 BUY TEST 0.01 lot, entry 1.07028, SL 1.06928,
  TP 1.07228, position 312821424, MUSE-MAX-20261223-113.
  Wajah: M15 Bollinger lower tag, RSI 25. Result: open.
- EURUSD S55 BUY TEST 0.01 lot, entry 1.07028, SL 1.06928,
  TP 1.07228, position 312821425, MUSE-MAX-20261223-114.
  Wajah: M5 RSI 20 bounce, low par. Result: open.
- AUDUSD S31 BUY TEST 0.01 lot, entry 0.65012, SL 0.64912,
  TP 0.65212, position 312821427, MUSE-MAX-20261223-115.
  Wajah: M15 Bollinger lower, H4 trend up. Result: open.
- AUDUSD S27 BUY TEST 0.01 lot, entry 0.65015, SL 0.64915,
  TP 0.65215, position 312821428, MUSE-MAX-20261223-116.
  Wajah: EMA pullback, H1 trend up. Result: open.
- USDCAD S56 BUY TEST 0.01 lot, entry 1.43493, SL 1.43393,
  TP 1.43693, position 312821430, MUSE-MAX-20261223-117.
  Wajah: M5 Bollinger lower, H4 RSI 18 fade. Result: open.
- NZDUSD S02 BUY TEST 0.01 lot, entry 0.53860, SL 0.53760,
  TP 0.54060, position 312821431, MUSE-MAX-20261223-118.
  Wajah: trend pullback, M15 up, H1 up. Result: open.
- NZDUSD S69 BUY TEST 0.01 lot, entry 0.53860, SL 0.53760,
  TP 0.54060, position 312821432, MUSE-MAX-20261223-119.
  Wajah: RSI 50 ki taraf, H1 trend up. Result: open.
- USDJPY S31 BUY TEST 0.01 lot, entry 161.675, SL 161.575,
  TP 161.875, position 312821433, MUSE-MAX-20261223-120.
  Wajah: M15 Bollinger lower, RSI 22. Result: open.
- USDJPY S55 BUY TEST 0.01 lot, entry 161.675, SL 161.575,
  TP 161.875, position 312821434, MUSE-MAX-20261223-121.
  Wajah: M5 RSI 28 bounce, low par. Result: open.
Per-strategy open (executed sirf, kul 93): S23 11, S69 10,
S71 9, S08 9, S52 8, S60 5, S31 5, S51 4, S15 3, S07 3, S02 3,
S59 3, S58 2, S66 2, S53 2, S01 2, S115 2, S55 2, S99 1,
S70 1, S111 1, S96 1, S10 1, S102 1, S27 1, S56 1.
Correlation note: aaj ki 9 nayi trades sab BUY hain (USD weak /
mean-reversion ek hi theme) aur kai pairs par dono taraf trades
open hain — max mode mein logged hai, skip nahi. Free margin
€449.20 hai, top-up ki filhaal zaroorat nahi.

## 2026-12-23 08:33 PKT — Maximum-trades scan (Sydney/Tokyo, wake 08:27 PKT)
Executed pehle — aaj kul 91 taken (70 pehle + 21 nayi is scan mein),
aaj band hui kul 91 trades (kal ki open mila kar): 7 won, 84 lost,
net -€88.97, kul 87 open, balance €1,042.09, equity €1,046.24,
free margin €406.16, login 5944336 demo verify. 03:59 PKT ke baad
27 trades band huin (6 won, 21 lost, net -€16.93), balance
€1,059.02 se €1,042.09 ho gaya — Sydney reopen spread wala loss
pattern ab bhi chal raha hai, lekin is scan mein spreads tight the
(0.0-1.7 pips).
Breakeven: 11 trades +10 pips se zyada profit par thin, sab ka SL
entry par move kar diya aur get_positions se verify kiya:
AUDUSD S23 SELL 312668800, EURUSD S58/S08/S71/S52 SELL
312669501/312719112/312800737/312810232, GBPUSD S52/S71/S08/S07
SELL 312729063/312800776/312813354/312814451, NZDUSD S52/S31 SELL
312729171/312738268.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua
(bid 3603.41, fresh) lekin fill tak price 3599.69/3599.79 aa gaya.
21 nayi TEST trades execute huin (max 2 per pair), sab fills aur
SL/TP units get_positions se verify hue (forex SL10/TP20 pips
units 100/200, JPY 10000/20000, gold SL $4/TP $8 400000/800000):
- EURUSD S55 BUY TEST 1.06908 SL 1.06808 TP 1.07108 pos 312890235 MUSE-MAX-20261223-122. M5 RSI29 bounce. Open.
- EURUSD S31 BUY TEST 1.06907 SL 1.06807 TP 1.07107 pos 312890241 MUSE-MAX-20261223-123. M15 Bollinger lower, RSI12. Open.
- GBPUSD S59 SELL TEST 1.27790 SL 1.27890 TP 1.27590 pos 312890243 MUSE-MAX-20261223-124. M5 momentum 3 down. Open.
- GBPUSD S31 BUY TEST 1.27790 SL 1.27690 TP 1.27990 pos 312890245 MUSE-MAX-20261223-125. M15 Bollinger lower, RSI19. Open.
- USDJPY S23 BUY TEST 161.636 SL 161.536 TP 161.836 pos 312890247 MUSE-MAX-20261223-126. M15 pin bar low par. Open.
- USDJPY S69 BUY TEST 161.635 SL 161.535 TP 161.835 pos 312890248 MUSE-MAX-20261223-127. M5 RSI50 cross up. Open.
- AUDUSD S55 BUY TEST 0.64959 SL 0.64859 TP 0.65159 pos 312890249 MUSE-MAX-20261223-128. M5 RSI24 bounce. Open.
- AUDUSD S31 BUY TEST 0.64959 SL 0.64859 TP 0.65159 pos 312890252 MUSE-MAX-20261223-129. M15 Bollinger lower, RSI28. Open.
- USDCAD S53 BUY TEST 1.43518 SL 1.43418 TP 1.43718 pos 312890254 MUSE-MAX-20261223-130. M5 inside-bar break up. Open.
- USDCAD S66 BUY TEST 1.43519 SL 1.43419 TP 1.43719 pos 312890256 MUSE-MAX-20261223-131. M15 EMA9>21. Open.
- EURJPY S58 SELL TEST 172.791 SL 172.891 TP 172.591 pos 312890259 MUSE-MAX-20261223-132. M5 range break down. Open.
- EURJPY S55 BUY TEST 172.797 SL 172.697 TP 172.997 pos 312890261 MUSE-MAX-20261223-133. M5 RSI22 bounce. Open.
- GBPJPY S08 SELL TEST 206.520 SL 206.620 TP 206.320 pos 312890270 MUSE-MAX-20261223-134. M15 bearish engulfing. Open.
- GBPJPY S59 SELL TEST 206.522 SL 206.622 TP 206.322 pos 312890273 MUSE-MAX-20261223-135. M5 momentum 3 down. Open.
- USDCHF S23 BUY TEST 0.86516 SL 0.86416 TP 0.86716 pos 312890274 MUSE-MAX-20261223-136. M15 pin bar low par. Open.
- USDCHF S66 BUY TEST 0.86516 SL 0.86416 TP 0.86716 pos 312890279 MUSE-MAX-20261223-137. M15 EMA9>21. Open.
- NZDUSD S55 BUY TEST 0.53762 SL 0.53662 TP 0.53962 pos 312890282 MUSE-MAX-20261223-138. M5 RSI19 bounce. Open.
- NZDUSD S31 BUY TEST 0.53762 SL 0.53662 TP 0.53962 pos 312890285 MUSE-MAX-20261223-139. M15 Bollinger lower, RSI23. Open.
- EURGBP S66 SELL TEST 0.83658 SL 0.83758 TP 0.83458 pos 312890289 MUSE-MAX-20261223-140. M15 EMA9/21 cross down. Open.
- XAUUSD S52 SELL TEST volume 100, 3599.69 SL 3603.69 TP 3591.69 pos 312890290 MUSE-MAX-20261223-141. M5 bearish engulfing. Open.
- XAUUSD S60 SELL TEST volume 100, 3599.79 SL 3603.79 TP 3591.79 pos 312890293 MUSE-MAX-20261223-142. M5 pin bar high par. Open.
Per-strategy open (executed sirf, kul 87): S23 9, S08 8, S71 7,
S69 7, S52 7, S31 7, S66 5, S55 4, S59 4, S15 3, S58 3, S51 3,
S60 3, S07 2, S53 2, S02 2, S01 2, S99 1, S70 1, S111 1, S10 1,
S115 1, S102 1, S27 1, S56 1.
Correlation note: kai pairs par dono taraf trades open hain
(mean-reversion BUY + momentum SELL ek hi waqt) aur kai ek hi
USD/JPY move se jurri hain — max mode mein logged hai, skip nahi.
Free margin €406.16 hai, top-up ki filhaal zaroorat nahi.

## 2026-12-23 08:43 PKT — Maximum-trades scan (Sydney/Tokyo)
Executed pehle — aaj kul 111 taken (91 pehle + 20 nayi is scan
mein), kul 104 open, balance €1,039.11, equity €1,047.05, free
margin €336.95, login 5944336 demo verify. 08:33 PKT ke baad
balance €1,042.09 se €1,039.11 ho gaya (3 trades band huin,
net -€2.98). Spreads tight the (0.0-0.7 pips).
Breakeven: 3 trades +10 pips par thin, SL entry par move kiya:
NZDUSD S58 SELL 312669878, NZDUSD S23 SELL 312745979,
AUDUSD S08 SELL 312814463.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm
hua (bid 3596.80 / ask 3596.90, fresh), fill tak price upar
3598.47/3598.44 aaya. 20 nayi TEST trades execute huin (max 2
per pair, anti-exact-duplicate), sab fills aur SL/TP units
verify hue (forex 100/200, JPY 10000/20000, gold 400000/800000):
- EURUSD S70 BUY TEST 1.06914 SL 1.06814 TP 1.07114 pos 312891289 MUSE-MAX-20261223-143. M15 RSI13 oversold bounce. Open.
- GBPUSD S70 BUY TEST 1.27775 SL 1.27675 TP 1.27975 pos 312891300 -144. M15 RSI16. Open.
- GBPUSD S55 BUY TEST 1.27775 SL 1.27675 TP 1.27975 pos 312891315 -145. M5 RSI32 bounce. Open.
- USDJPY S59 SELL TEST 161.630 SL 161.730 TP 161.430 pos 312891327 -146. M15 momentum down, RSI65. Open.
- AUDUSD S70 BUY TEST 0.64940 SL 0.64840 TP 0.65140 pos 312891344 -147. M15 RSI24, BB neeche. Open.
- AUDUSD S56 BUY TEST 0.64940 SL 0.64840 TP 0.65140 pos 312891368 -148. M5 Bollinger lower fade. Open.
- USDCAD S70 SELL TEST 1.43533 SL 1.43633 TP 1.43333 pos 312891383 -149. M15 RSI70, BB upper fade. Open.
- USDCAD S31 SELL TEST 1.43534 SL 1.43634 TP 1.43334 pos 312891401 -150. Bollinger upper mean rev. Open.
- EURJPY S31 BUY TEST 172.802 SL 172.702 TP 173.002 pos 312891414 -151. Bollinger lower. Open.
- EURJPY S66 SELL TEST 172.800 SL 172.900 TP 172.600 pos 312891426 -152. M15 EMA9/21 down. Open.
- GBPJPY S55 BUY TEST 206.507 SL 206.407 TP 206.707 pos 312891434 -153. M5 RSI24 bounce. Open.
- GBPJPY S31 BUY TEST 206.505 SL 206.405 TP 206.705 pos 312891449 -154. Bollinger lower. Open.
- USDCHF S31 BUY TEST 0.86479 SL 0.86379 TP 0.86679 pos 312891464 -155. M5 Bollinger lower. Open.
- USDCHF S59 SELL TEST 0.86477 SL 0.86577 TP 0.86277 pos 312891483 -156. M15 momentum down. Open.
- NZDUSD S70 BUY TEST 0.53737 SL 0.53637 TP 0.53937 pos 312891502 -157. M15 RSI19. Open.
- NZDUSD S56 BUY TEST 0.53737 SL 0.53637 TP 0.53937 pos 312891520 -158. Bollinger lower fade. Open.
- EURGBP S70 SELL TEST 0.83675 SL 0.83775 TP 0.83475 pos 312891526 -159. M5 RSI76 overbought fade. Open.
- EURGBP S31 SELL TEST 0.83676 SL 0.83776 TP 0.83476 pos 312891539 -160. Bollinger upper. Open.
- XAUUSD S55 BUY TEST volume 100, 3598.47 SL 3594.47 TP 3606.47 pos 312891550 -161. M5 RSI25 bounce. Open.
- XAUUSD S31 BUY TEST volume 100, 3598.44 SL 3594.44 TP 3606.44 pos 312891564 -162. Bollinger lower. Open.
Per-strategy open (executed sirf, kul 104): S31 13, S23 9,
S08 8, S71 7, S69 7, S52 7, S70 7, S55 7, S66 6, S59 6,
S15 3, S58 3, S60 3, S51 3, S56 3, S07 2, S53 2, S01 2,
S99 1, S111 1, S96 1, S10 1, S102 1, S27 1.
Correlation note: mean-reversion BUY (oversold pairs) aur
momentum/fade SELL ek hi waqt kai pairs par open hain — max
mode mein logged hai, skip nahi. Free margin €336.95 hai,
top-up ki filhaal zaroorat nahi, lekin 104 open trades ki
wajah se margin dobara bhar sakta hai.

## 2026-12-23 09:33 PKT — Maximum-trades scan (Sydney/Tokyo)
Aaj kul 130 taken (19 nayi is scan mein), kul 88 open, balance
€1,042.29, equity €1,057.87, free margin €440.21, login 5944336
demo verify. 21 trades +10 pips par breakeven (SL entry par)
move huin. 19 nayi TEST trades: EURUSD S70/S31 BUY 1.06818/
1.06817, GBPUSD S70/S31 BUY 1.27662/1.27657, USDJPY S02 BUY
161.635, AUDUSD S31 BUY 0.64914, USDCAD S70/S31 SELL 1.43596,
EURJPY S70/S31 BUY 172.652, GBPJPY S55/S31 BUY 206.320, USDCHF
S70/S31 SELL 0.86573/0.86571, NZDUSD S70/S31 BUY 0.53681, EURGBP
S69 SELL 0.83679, XAUUSD S55/S31 BUY 3588.71/3588.59 (volume 100,
SL $4/TP $8). Forex SL10/TP20 pips, JPY 10000/20000 units, sab
fills verify hue, IDs MUSE-MAX-20261223-163 se -181. Per-strategy
open: S31 17, S70 11, S69 8, S23 6, S66 5, S55 5, S71 4, S08 4,
S59 4, baaki chhoti tadaad mein. Detail aaj ki journal
2026-12-23.md mein hai. Result: sab nayi trades open.
top-up ki filhaal zaroorat nahi.

## 2026-12-23 09:40 PKT — Maximum-trades Morning scan (Asia/Tokyo, 09:34 PKT scheduled)
Executed pehle — aaj kul 133 taken (130 pehle + 3 nayi is scan
mein), kul 87 open, balance €1,041.02, equity €1,056.83, free
margin €420.61, login 5944336 demo verify. Note: watcher wake
ne isi waqt parallel scan kar ke MUSE-MAX-20261223-163 se -181
tak 19 trades laga di thin (09:33 PKT entry mein journal ho
chuki hain); is morning scan ke unhi clientOrderId walay orders
server par dedupe ho gaye, duplicate trade nahi khuli — ye
anti-duplicate kaam kar gaya. Breakeven: +10 pips wali trades
ka SL entry par move/verify ho chuka hai (09:33 entry).
11 pairs H4/H1/M15/M5 scan hue, spreads tight the. Gold
cTrader spot par confirm hua (bid 3588.02 / ask 3588.14 order
se pehle). 3 fresh TEST trades execute huin, fills aur SL/TP
units get_positions se verify hue (forex SL10/TP20 pips,
gold SL $4/TP $8):
- EURGBP S27 BUY TEST 0.01 lot, entry 0.83682, SL 0.83582,
  TP 0.83882, position 312897187, MUSE-MAX-20261223-182.
  Wajah: M15 EMA pullback, EMA9>21. Result: open.
- XAUUSD S70 BUY TEST volume 100 (1 oz), entry 3587.78,
  SL 3583.78, TP 3595.78, position 312897188,
  MUSE-MAX-20261223-183. Wajah: M5 RSI26 oversold bounce.
  Result: open.
- XAUUSD S59 SELL TEST volume 100 (1 oz), entry 3588.11,
  SL 3592.11, TP 3580.11, position 312897193,
  MUSE-MAX-20261223-184. Wajah: H1 momentum down. Result: open.
Per-strategy open (executed sirf, kul 87): S31 16, S70 12,
S69 8, S23 6, S66 5, S59 5, S71 4, S55 4, S15 3, S08 3,
S56 3, S58 2, S53 2, S01 2, S51 2, S07 1, S60 1, S99 1,
S111 1, S52 1, S96 1, S10 1, S102 1, S02 1, S27 1.
Correlation note: oversold pairs par mean-reversion BUY aur
momentum SELL dono taraf open hain, gold par bhi BUY+SELL —
max mode mein logged hai, skip nahi. Free margin €420.61 hai,
top-up ki filhaal zaroorat nahi.

## 2026-12-23 10:06 PKT — Maximum-trades scan (Tokyo)
Aaj kul 155 taken (22 nayi is scan mein), kul 87 open, balance
€1,031.32, equity €1,044.81, free margin €332.69, login 5944336
demo verify. 3 trades +10 pips par breakeven (SL entry par) move
huin: USDCAD S01/S59 BUY, USDCHF S31 BUY. 22 nayi TEST trades:
EURUSD S55/S111 BUY 1.06814, GBPUSD S55/S56 BUY 1.27635/1.27636,
USDJPY S66/S78 BUY 161.643, AUDUSD S52/S02 BUY 0.64892, USDCAD
S111/S55 SELL 1.43613, EURJPY S55/S52 BUY 172.661/172.660, GBPJPY
S70/S52 BUY 206.303, USDCHF S55/S56 SELL 0.86586, NZDUSD S55/S111
BUY 0.53647, EURGBP S66/S78 BUY 0.83693/0.83692, XAUUSD S145/S31
BUY 3585.25/3585.15 (volume 100, SL $4/TP $8, cTrader spot
confirm). Forex SL10/TP20 pips, JPY units 10000/20000, sab fills
verify hue, IDs MUSE-MAX-20261223-185 se -206. Per-strategy open:
S31 13, S70 10, S55 8, S66 7, S69 6, S23 5, baaki chhoti tadaad
mein. Detail aaj ki journal 2026-12-23.md mein hai. Result: sab
nayi trades open. Free margin €332.69, top-up ki filhaal zaroorat
nahi.
S15 2, S01 2, S02 2, S78 2, S60 1, S99 1, S51 1, S102 1, S53 1,
S58 1, S27 1, S145 1.
Correlation note: zyada tar nayi trades oversold pairs par
mean-reversion BUY hain (ek hi USD-strong move ka fade) aur
USDCAD/USDCHF par overbought SELL — dono taraf exposure open hai,
max mode mein logged hai, skip nahi. Free margin €332.69 hai,
top-up ki filhaal zaroorat nahi.

## 2026-12-23 10:23 PKT — Maximum-trades scan (Tokyo, wake 10:19 PKT)
Executed pehle — aaj kul 163 taken (155 pehle + 8 nayi is scan
mein), kul 95 open, balance €61,031.32, equity €61,050.20, free
margin €60,240.53, login 5944336 demo verify. Note: 10:06 PKT
par balance €1,031.32 tha, ab €61,031.32 hai — balance mein
€60,000 ka izafa nazar aaya hai (demo top-up lagta hai), is liye
free margin bhi bohat zyada hai, top-up ki zaroorat nahi.
Spreads tight the (forex 0.0-0.6 pips, gold takreeban $0.15).
Breakeven: 2 trades +10 pips se zyada profit par thin, SL entry
par move kar diya (TP resend) aur verify kiya: USDCAD S53 BUY
312890254 (SL 1.43518), USDCAD S66 BUY 312890256 (SL 1.43519).
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm
hua (bid 3585.89 / ask 3586.04), lekin gold par fresh
non-duplicate setup nahi bana, is scan mein gold trade nahi li.
EURUSD/GBPUSD/AUDUSD/NZDUSD par RSI/Bollinger setups wahi the jo
qareebi level par pehle se open hain, anti-exact-duplicate ki
wajah se dobara nahi liye. Note: pehli koshish mein clientOrderId
-186 se -193 (jo pehle scan mein use ho chuke the) server par
dedupe ho gaye, koi duplicate trade nahi khuli; phir sahi
numbering -207 se -214 par 8 nayi TEST trades execute huin, sab
fills aur SL/TP units get_positions se verify hue (forex
SL10/TP20 pips units 100/200, JPY 10000/20000):
- USDJPY S10 BUY TEST 161.663 SL 161.563 TP 161.863 pos 312899575 MUSE-MAX-20261223-207. M15 momentum 3 up. Open.
- USDJPY S27 BUY TEST 161.664 SL 161.564 TP 161.864 pos 312899576 MUSE-MAX-20261223-208. H1 EMA20 pullback shift up. Open.
- USDCAD S23 BUY TEST 1.43624 SL 1.43524 TP 1.43824 pos 312899578 MUSE-MAX-20261223-209. H1 pin bar low par. Open.
- EURJPY S01 BUY TEST 172.699 SL 172.599 TP 172.899 pos 312899585 MUSE-MAX-20261223-210. H1 sweep low, close back inside. Open.
- GBPJPY S01 BUY TEST 206.347 SL 206.247 TP 206.547 pos 312899587 MUSE-MAX-20261223-211. H1 sweep low, close back inside. Open.
- USDCHF S23 SELL TEST 0.86580 SL 0.86680 TP 0.86380 pos 312899590 MUSE-MAX-20261223-212. M15 pin bar high par. Open.
- EURGBP S56 SELL TEST 0.83697 SL 0.83797 TP 0.83497 pos 312899591 MUSE-MAX-20261223-213. M5 Bollinger upper tag, RSI67. Open.
- EURGBP S55 SELL TEST 0.83697 SL 0.83797 TP 0.83497 pos 312899592 MUSE-MAX-20261223-214. M5 RSI67 bounce down. Open.
Per-strategy open (executed sirf, kul 95): S31 13, S70 10, S55 9,
S23 7, S66 7, S69 6, S56 5, S71 4, S111 4, S01 4, S52 4, S59 4,
S08 2, S15 2, S02 2, S27 2, S78 2, S60 1, S99 1, S51 1, S102 1,
S53 1, S58 1, S145 1, S10 1.
Correlation note: nayi trades zyada tar JPY pairs par BUY hain
(ek hi JPY-weak move) aur EURGBP/USDCHF par SELL — dono taraf
exposure open hai, max mode mein logged hai, skip nahi.

## 2026-12-23 13:31 PKT — Maximum-trades scan (Tokyo/London, wake 13:27 PKT)
Executed pehle — aaj kul 174 taken (163 pehle + 11 nayi is scan
mein), kul 60 open, balance €61,045.62, equity €61,050.94,
free margin €60,601.32, login 5944336 demo verify. Aaj band
hui trades (kal ki open mila kar) 201 hain: 49 won, 150 lost,
2 breakeven/small, net -€85.44; balance mein €60,000 demo
top-up shamil hai jo 10:06-10:23 PKT ke darmiyan aaya tha.
Scan se pehle 49 open theen, spreads tight the (0.0-0.6 pips,
gold takreeban $0.05).
Breakeven: 7 trades +10 pips se zyada profit par thin, SL entry
par move kar diya (TP resend) aur get_positions se verify
kiya: USDJPY S23/S69/S02/S66/S78 BUY 312890247/312890248/
312897107/312898679/312898681, USDCHF S23/S66 BUY 312890274/
312890279. AUDUSD/NZDUSD ki SELL trades pehle se breakeven par
theen.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm
hua (bid 3604.34 / ask 3604.43 order se pehle). 11 nayi TEST
trades execute huin, sab fills aur SL/TP units get_positions
se verify hue (forex SL10/TP20 pips units 100/200, JPY
10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S70 BUY TEST 1.06743 SL 1.06643 TP 1.06943 pos 312917956 MUSE-MAX-20261223-215. H1 RSI22 oversold, BB lower. Open.
- EURUSD S31 BUY TEST 1.06741 SL 1.06641 TP 1.06941 pos 312917959 -216. BB lower mean reversion. Open.
- GBPUSD S70 BUY TEST 1.27588 SL 1.27488 TP 1.27788 pos 312917968 -217. H1 RSI29 oversold, BB lower. Open.
- GBPUSD S23 BUY TEST 1.27579 SL 1.27479 TP 1.27779 pos 312917973 -218. M15 pin bar low rejection. Open.
- USDJPY S59 BUY TEST 161.757 SL 161.657 TP 161.957 pos 312917982 -219. M5 momentum up, H1 trend up. Open.
- USDJPY S31 SELL TEST 161.755 SL 161.855 TP 161.555 pos 312917985 -220. M15 BB upper tag, RSI68 fade. Open.
- AUDUSD S08 BUY TEST 0.64907 SL 0.64807 TP 0.65107 pos 312917988 -221. M15 bullish engulfing. Open.
- AUDUSD S69 BUY TEST 0.64907 SL 0.64807 TP 0.65107 pos 312917994 -222. M15 RSI50 cross up. Open.
- USDCAD S70 SELL TEST 1.43715 SL 1.43815 TP 1.43515 pos 312918000 -223. H1 RSI76 overbought, BB upper. Open.
- USDCAD S59 SELL TEST 1.43715 SL 1.43815 TP 1.43515 pos 312918005 -224. M15 momentum down from high. Open.
- XAUUSD S08 SELL TEST volume 100, 3604.36 SL 3608.36 TP 3596.36 pos 312918027 -236. M15 bearish engulfing from high. Open.
Rate-limit reject (BLOCKED_PAYLOAD_TYPE, trade nahi khuli):
EURJPY S55 BUY (-225), EURJPY S23 BUY (-226), GBPJPY S23 BUY
(-227), GBPJPY S31 BUY (-228), USDCHF S59 BUY (-229), USDCHF
S56 SELL (-230), NZDUSD S23 BUY (-231), NZDUSD S52 BUY (-232),
EURGBP S71 SELL (-233), EURGBP S08 SELL (-234), XAUUSD S145
SELL volume 100 (-235). Rate limit ki wajah se is wake mein
mazeed cTrader requests nahi bhejeen; ye setups next wake par
fresh scan se dobara judge honge, purane order dobara nahi
bheje jayenge.
Per-strategy open (executed sirf, kul 60): S70 8, S23 7, S31 7,
S69 5, S66 4, S52 3, S71 3, S08 3, S55 3, S56 2, S02 2, S27 2,
S78 2, S59 2, S60 1, S15 1, S51 1, S01 1, S102 1, S111 1, S10 1.
Correlation note: nayi trades oversold EUR/GBP par mean-
reversion BUY, USDJPY/AUDUSD par momentum BUY aur USDCAD/gold
par overbought fade SELL hain — dono taraf exposure open hai,
max mode mein logged hai, skip nahi. Free margin €60,601.32
hai, top-up ki zaroorat nahi.

## 2026-12-23 13:32 PKT — Maximum-trades London scan
Aaj kul 174 taken (11 nayi is scan ke dauraan), kul 60 open,
balance €61,045.62, equity €61,050.44, free margin €60,600.82,
login 5944336 demo verify. Aaj band hui 201 trades (kal ki open
mila kar): 49 won, 150 lost, 2 breakeven/small, net -€85.44.
5 trades +10 pips par breakeven move huin: USDJPY S23/S69/S02
BUY, USDCHF S23/S66 BUY. Watcher wake ne parallel 11 TEST trades
laga di thin (EURUSD S70/S31 BUY 1.06743/1.06741, GBPUSD S70/S23
BUY 1.27588/1.27579, USDJPY S59 BUY 161.757 + S31 SELL 161.755,
AUDUSD S08/S69 BUY 0.64907, USDCAD S70/S59 SELL 1.43715, XAUUSD
S08 SELL 3604.36 volume 100 SL $4/TP $8, gold cTrader spot
confirm); is scan ke -215 se -220 orders server par dedupe ho
gaye, duplicate nahi khula, baaki -221 se -236 rate-limit
(BLOCKED_PAYLOAD_TYPE) se reject hue aur dobara try nahi kiya.
Forex SL10/TP20 pips, JPY units 10000/20000, sab fills verify
hue. Per-strategy open: S70 8, S23 7, S31 7, S69 5, S66 4,
baaki chhoti tadaad mein. Detail aaj ki journal 2026-12-23.md
mein hai. Result: sab nayi trades open. Free margin €60,600.82,
top-up ki zaroorat nahi.

## 2026-12-23 13:42 PKT — Maximum-trades scan (Tokyo/London)
Aaj kul 194 taken (20 nayi is scan mein), 77 open, balance
€61,043.23, equity €61,053.02, free margin €60,433.19, login
5944336 demo. Breakeven: EURJPY S70 BUY 312897119 aur EURJPY
S31 BUY 312897121 ka SL entry 172.652 par move hua. 20 nayi TEST
trades (sab fills/SL/TP units verify, forex SL10/TP20, JPY
10000/20000, gold SL $4/TP $8, gold cTrader spot confirm
3605.75/3605.80): EURUSD S23 BUY 1.06800 pos 312919893 -237,
EURUSD S08 BUY 1.06800 pos 312919901 -238, GBPUSD S23 BUY
1.27682 pos 312919909 -239, GBPUSD S69 BUY 1.27680 pos
312919914 -240, USDJPY S66 BUY 161.759 pos 312919919 -241,
USDJPY S60 BUY 161.759 pos 312919926 -242, AUDUSD S23 BUY
0.64932 pos 312919932 -243, USDCAD S23 SELL 1.43707 pos
312919960 -244, USDCAD S31 SELL 1.43706 pos 312919971 -245,
EURJPY S08 BUY 172.765 pos 312920006 -246, EURJPY S02 BUY
172.765 pos 312920030 -247, GBPJPY S02 BUY 206.527 pos
312920035 -248, GBPJPY S27 BUY 206.531 pos 312920044 -249,
USDCHF S23 SELL 0.86626 pos 312920054 -250, USDCHF S08 SELL
0.86627 pos 312920061 -251, NZDUSD S52 BUY 0.53671 pos
312920067 -252, NZDUSD S23 SELL 0.53668 pos 312920074 -253,
EURGBP S56 BUY 0.83650 pos 312920082 -254, XAUUSD S23 BUY
3606.61 pos 312920088 -255, XAUUSD S66 BUY 3606.84 pos
312920092 -256. Sab open. Per-strategy open (77): S23 13,
S70 8, S31 8, S08 6, S66 6, S69 5, S52 4, S02 4, S71 3, S55 3,
S56 3, S27 3, S60 2, S78 2, S59 2, S15 1, S51 1, S102 1,
S111 1, S10 1. Correlation logged, skip nahi; top-up ki
zaroorat nahi.

## 2026-12-23 14:32 PKT — Maximum-trades scan (London, wake 14:27 PKT)
Executed pehle — aaj kul 212 taken (194 pehle + 18 nayi is scan
mein), kul 80 open, balance €61,045.28 (demo top-up shamil),
equity €61,054.13, free margin €60,405.40, login 5944336 demo
verify. Scan se pehle 62 open theen, spreads tight the (forex
0.1-1.1 pips, gold $0.10-0.15).
Breakeven: 2 GBPUSD BUY +10 pips se zyada profit par thin, SL
entry par move kar diya (TP resend) aur verify kiya: GBPUSD S23
BUY 312919909 (SL 1.27682), GBPUSD S69 BUY 312919914 (SL 1.27680).
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm
hua (bid 3604.35 / ask 3604.50 order se pehle). EURGBP par sirf
near-duplicate setups the (S52 BUY / S66 SELL pehle se open, same
level), anti-exact-duplicate par skip hue. 18 nayi TEST trades
execute huin (max 2 per pair), sab fills aur SL/TP units
get_positions se verify hue (forex SL10/TP20 pips units 100/200,
JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S23 SELL TEST 1.06858 SL 1.06958 TP 1.06658 pos 312929363 MUSE-MAX-20261223-257. H1 pin bar high rejection. Open.
- EURUSD S31 SELL TEST 1.06859 SL 1.06959 TP 1.06659 pos 312929373 -258. M15 BB upper tag RSI61. Open.
- GBPUSD S23 SELL TEST 1.27738 SL 1.27838 TP 1.27538 pos 312929381 -259. H1 pin bar high rejection. Open.
- GBPUSD S31 SELL TEST 1.27736 SL 1.27836 TP 1.27536 pos 312929386 -260. M15 BB upper tag RSI63. Open.
- USDJPY S67 BUY TEST 161.711 SL 161.611 TP 161.911 pos 312929394 -261. H1 EMA9>21 RSI56. Open.
- AUDUSD S23 SELL TEST 0.64942 SL 0.65042 TP 0.64742 pos 312929401 -262. H1 pin bar high rejection. Open.
- AUDUSD S31 SELL TEST 0.64940 SL 0.65040 TP 0.64740 pos 312929411 -263. M15 BB upper tag RSI58. Open.
- USDCAD S66 BUY TEST 1.43658 SL 1.43558 TP 1.43858 pos 312929416 -264. M15 EMA9>21 RSI52. Open.
- USDCAD S55 BUY TEST 1.43658 SL 1.43558 TP 1.43858 pos 312929424 -265. M5 RSI18 bounce zone. Open.
- EURJPY S08 SELL TEST 172.811 SL 172.911 TP 172.611 pos 312929434 -266. M15 bearish engulfing. Open.
- EURJPY S31 SELL TEST 172.809 SL 172.909 TP 172.609 pos 312929440 -267. M15 BB upper tag RSI60. Open.
- GBPJPY S23 SELL TEST 206.531 SL 206.631 TP 206.331 pos 312929445 -268. H1 pin bar high rejection. Open.
- GBPJPY S31 SELL TEST 206.529 SL 206.629 TP 206.329 pos 312929449 -269. M15 BB upper tag RSI64. Open.
- USDCHF S08 BUY TEST 0.86671 SL 0.86571 TP 0.86871 pos 312929455 -270. H1 bullish engulfing. Open.
- USDCHF S66 BUY TEST 0.86674 SL 0.86574 TP 0.86874 pos 312929465 -271. M15 EMA9>21 RSI55. Open.
- NZDUSD S67 SELL TEST 0.53695 SL 0.53795 TP 0.53495 pos 312929480 -272. H1 EMA9<21 RSI35. Open.
- XAUUSD S66 BUY TEST volume 100, 3605.35 SL 3601.35 TP 3613.35 pos 312929490 -273. M15 EMA9>21 RSI62, gold cTrader spot confirm. Open.
- XAUUSD S67 BUY TEST volume 100, 3605.32 SL 3601.32 TP 3613.32 pos 312929494 -274. H1 EMA9>21 RSI58, gold cTrader spot confirm. Open.
Per-strategy open (executed sirf, kul 80): S23 15, S31 11, S66 8,
S08 6, S70 5, S69 5, S55 4, S52 3, S56 3, S67 3, S60 2, S71 2,
S02 2, S27 2, S78 2, S59 2, S15 1, S51 1, S102 1, S111 1, S10 1.
Correlation note: nayi trades EUR/GBP/AUD/JPY-cross par high
rejection SELL aur USDJPY/USDCAD/USDCHF/gold par momentum BUY
hain — kai pairs par dono taraf exposure open hai, max mode mein
logged hai, skip nahi. Free margin €60,405.40 hai, top-up ki
zaroorat nahi.

## 2026-12-23 14:47 PKT — Maximum-trades scan (London, wake 14:42 PKT)
Executed pehle — aaj kul 233 taken (212 pehle + 21 nayi is scan
mein), kul 97 open, balance €61,043.68 (demo top-up shamil),
equity €61,047.26, free margin €60,224.71, login 5944336 demo
verify. Scan se pehle 76 open theen, spreads tight the (forex
0.0-1.0 pips, gold $0.08-0.11). Breakeven: koi open trade
+10 pips profit par nahi thi, is liye koi SL move nahi hua.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm
hua (bid 3604.68 / ask 3604.79 order se pehle). USDJPY par sirf
ek fresh setup tha, baaki setups pehle se open identical
strategy+direction the, anti-exact-duplicate par skip hue. 21
nayi TEST trades execute huin (max 2 per pair), sab fills aur
SL/TP units get_positions se verify hue (forex SL10/TP20 pips
units 100/200, JPY 10000/20000, gold SL $4/TP $8 units
400000/800000):
- EURUSD S66 BUY TEST 1.06865 SL 1.06765 TP 1.07065 pos 312930480 MUSE-MAX-20261223-275. M15 EMA9>21 RSI57. Open.
- EURUSD S70 BUY TEST 1.06865 SL 1.06765 TP 1.07065 pos 312930489 -276. H1 RSI31 oversold pin low bounce. Open.
- GBPUSD S66 BUY TEST 1.27702 SL 1.27602 TP 1.27902 pos 312930495 -277. M15 EMA9>21 RSI56. Open.
- GBPUSD S69 BUY TEST 1.27706 SL 1.27606 TP 1.27906 pos 312930501 -278. RSI56 cross up, H1 momentum. Open.
- USDJPY S59 SELL TEST 161.759 SL 161.859 TP 161.559 pos 312930507 -279. M15 momentum down, H1 BB upper. Open.
- AUDUSD S66 BUY TEST 0.64937 SL 0.64837 TP 0.65137 pos 312930511 -280. M15 EMA9>21 RSI54. Open.
- AUDUSD S27 BUY TEST 0.64937 SL 0.64837 TP 0.65137 pos 312930514 -281. M15 EMA pullback shift up. Open.
- USDCAD S08 SELL TEST 1.43675 SL 1.43775 TP 1.43475 pos 312930517 -282. H1 bearish engulfing RSI73. Open.
- USDCAD S02 BUY TEST 1.43676 SL 1.43576 TP 1.43876 pos 312930518 -283. M15 pin low pullback, EMA up. Open.
- EURJPY S59 SELL TEST 172.873 SL 172.973 TP 172.673 pos 312930521 -284. M15 momentum down rejection. Open.
- EURJPY S27 BUY TEST 172.872 SL 172.772 TP 173.072 pos 312930524 -285. M15 EMA pullback, H1 momentum up. Open.
- GBPJPY S66 BUY TEST 206.559 SL 206.459 TP 206.759 pos 312930530 -286. M15 EMA9>21 RSI62. Open.
- GBPJPY S31 SELL TEST 206.551 SL 206.651 TP 206.351 pos 312930533 -287. M15 BB upper tag RSI62 mean rev. Open.
- USDCHF S67 BUY TEST 0.86630 SL 0.86530 TP 0.86830 pos 312930536 -288. H1 EMA9>21 RSI61. Open.
- USDCHF S59 SELL TEST 0.86630 SL 0.86730 TP 0.86430 pos 312930542 -289. M5 momentum down high se. Open.
- NZDUSD S23 BUY TEST 0.53679 SL 0.53579 TP 0.53879 pos 312930547 -290. H1 pin bar low RSI32. Open.
- NZDUSD S69 BUY TEST 0.53679 SL 0.53579 TP 0.53879 pos 312930597 -291. RSI57 cross up, M5 EMA up. Open.
- EURGBP S02 BUY TEST 0.83694 SL 0.83594 TP 0.83894 pos 312930603 -292. M15 trend pullback close up. Open.
- EURGBP S67 SELL TEST 0.83693 SL 0.83793 TP 0.83493 pos 312930612 -293. H1 EMA9<21 RSI53. Open.
- XAUUSD S23 BUY TEST volume 100, 3604.19 SL 3600.19 TP 3612.19 pos 312930615 -294. H1 pin bar low, gold cTrader spot confirm. Open.
- XAUUSD S69 BUY TEST volume 100, 3604.11 SL 3600.11 TP 3612.11 pos 312930619 -295. RSI cross up, gold cTrader spot confirm. Open.
Per-strategy open (executed sirf, kul 97): S23 15, S66 12,
S31 11, S69 7, S08 7, S70 6, S59 5, S67 5, S55 4, S02 4,
S27 4, S52 3, S56 3, S60 2, S71 2, S78 2, S15 1, S51 1,
S102 1, S111 1, S10 1.
Correlation note: nayi trades zyada tar EUR/GBP/AUD/NZD par
momentum/oversold BUY, JPY pairs/USDCAD/USDCHF/EURGBP par dono
taraf exposure, aur gold par BUY hain — max mode mein logged
hai, skip nahi. Free margin €60,224.71 hai, top-up ki zaroorat
nahi.
- EURGBP S02 BUY TEST 0.83694 SL 0.83594 TP 0.83894 pos 312930603 -292. M15 trend pullback close up. Open.
- EURGBP S67 SELL TEST 0.83693 SL 0.83793 TP 0.83493 pos 312930612 -293. H1 EMA9<21 RSI53. Open.
- XAUUSD S23 BUY TEST volume 100, 3604.19 SL 3600.19 TP 3612.19 pos 312930615 -294. H1 pin bar low, gold cTrader spot confirm. Open.
- XAUUSD S69 BUY TEST volume 100, 3604.11 SL 3600.11 TP 3612.11 pos 312930619 -295. RSI cross up, gold cTrader spot confirm. Open.
Per-strategy open (executed sirf, kul 97): S23 15, S66 12,
S31 11, S69 7, S08 7, S70 6, S59 5, S67 5, S55 4, S02 4,
S27 4, S52 3, S56 3, S60 2, S71 2, S78 2, S15 1, S51 1,
S102 1, S111 1, S10 1.
Correlation note: nayi trades zyada tar EUR/GBP/AUD/NZD par
momentum/oversold BUY, JPY pairs/USDCAD/USDCHF/EURGBP par dono
taraf exposure, aur gold par BUY hain — max mode mein logged
hai, skip nahi. Free margin €60,224.71 hai, top-up ki zaroorat
nahi.

## 2026-12-23 15:02 PKT — Maximum-trades scan (London, wake 14:57 PKT)
Executed pehle — aaj kul 255 taken (233 pehle + 22 nayi is scan
mein), kul 119 open, balance €61,043.68 (demo top-up shamil),
equity €61,047.29, free margin €59,972.80, login 5944336 demo
verify. Scan se pehle 97 open theen, spreads tight the (forex
0.0-1.1 pips, gold $0.12).
Breakeven: 2 USDJPY BUY +10 pips se zyada profit par thin, SL
entry par move kar diya (TP resend) aur verify kiya: USDJPY S10
BUY 312899575 (SL 161.663), USDJPY S27 BUY 312899576
(SL 161.664).
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm
hua (bid 3603.12 / ask 3603.24 order se pehle). 22 nayi TEST
trades execute huin (max 2 per pair, anti-exact-duplicate), sab
fills aur SL/TP units get_positions se verify hue (forex
SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8
units 400000/800000):
- EURUSD S08 SELL TEST 1.06851 SL 1.06951 TP 1.06651 pos 312931658 MUSE-MAX-20261223-296. H1 bearish engulfing RSI29. Open.
- EURUSD S67 SELL TEST 1.06850 SL 1.06950 TP 1.06650 pos 312931671 -297. H1 EMA9<21. Open.
- GBPUSD S08 SELL TEST 1.27680 SL 1.27780 TP 1.27480 pos 312931680 -298. H1 bearish engulfing RSI36. Open.
- GBPUSD S67 SELL TEST 1.27680 SL 1.27780 TP 1.27480 pos 312931690 -299. H1 EMA9<21. Open.
- USDJPY S26 BUY TEST 161.778 SL 161.678 TP 161.978 pos 312931705 -300. H1 EMA20>50 RSI61. Open.
- USDJPY S133 BUY TEST 161.777 SL 161.677 TP 161.977 pos 312931770 -301. BB upper walk, M15 RSI72. Open.
- AUDUSD S67 SELL TEST 0.64932 SL 0.65032 TP 0.64732 pos 312931777 -302. H1 EMA9<21 RSI38. Open.
- AUDUSD S59 SELL TEST 0.64931 SL 0.65031 TP 0.64731 pos 312931779 -303. Momentum down. Open.
- USDCAD S67 BUY TEST 1.43676 SL 1.43576 TP 1.43876 pos 312931785 -304. H1 EMA9>21 RSI69. Open.
- USDCAD S69 BUY TEST 1.43676 SL 1.43576 TP 1.43876 pos 312931786 -305. RSI 50 se upar. Open.
- EURJPY S66 BUY TEST 172.873 SL 172.773 TP 173.073 pos 312931790 -306. M15 EMA9>21 RSI63. Open.
- EURJPY S69 BUY TEST 172.871 SL 172.771 TP 173.071 pos 312931794 -307. RSI 50 se upar. Open.
- GBPJPY S69 BUY TEST 206.552 SL 206.452 TP 206.752 pos 312931797 -308. M15 RSI62. Open.
- GBPJPY S02 BUY TEST 206.547 SL 206.447 TP 206.747 pos 312931801 -309. M15 trend pullback close up. Open.
- USDCHF S69 BUY TEST 0.86608 SL 0.86508 TP 0.86808 pos 312931804 -310. H1 RSI61. Open.
- USDCHF S27 BUY TEST 0.86607 SL 0.86507 TP 0.86807 pos 312931809 -311. EMA pullback shift up. Open.
- NZDUSD S60 BUY TEST 0.53682 SL 0.53582 TP 0.53882 pos 312931826 -312. M5 pin low, H1 RSI33. Open.
- NZDUSD S66 SELL TEST 0.53681 SL 0.53781 TP 0.53481 pos 312931835 -313. M15 EMA9<21. Open.
- EURGBP S59 BUY TEST 0.83694 SL 0.83594 TP 0.83894 pos 312931841 -314. M5 momentum up. Open.
- EURGBP S71 SELL TEST 0.83694 SL 0.83794 TP 0.83494 pos 312931848 -315. M15 MACD cross down. Open.
- XAUUSD S145 BUY TEST volume 100, 3605.09 SL 3601.09 TP 3613.09 pos 312931855 -316. Gold H1 RSI55 shift up, cTrader spot confirm. Open.
- XAUUSD S146 BUY TEST volume 100, 3604.97 SL 3600.97 TP 3612.97 pos 312931861 -317. Gold H1 EMA up, cTrader spot confirm. Open.
Per-strategy open (executed sirf, kul 119): S23 15, S66 14,
S69 11, S31 11, S08 9, S67 9, S59 7, S70 6, S02 5, S27 5,
S55 4, S60 3, S52 3, S71 3, S56 3, S78 2, S15 1, S51 1,
S102 1, S111 1, S10 1, S26 1, S133 1, S145 1, S146 1.
Correlation note: EUR/GBP/AUD par H1 downtrend SELL, JPY pairs,
USDCAD, USDCHF aur gold par momentum BUY, NZDUSD/EURGBP par dono
taraf exposure open hai — max mode mein logged hai, skip nahi.
Free margin €59,972.80 hai, top-up ki zaroorat nahi.

## 2026-12-23 16:00 PKT — Maximum-trades scan (London, wake 15:57 PKT)
Executed pehle — aaj kul 277 taken (255 pehle + 22 nayi is scan
mein), kul 128 open, balance €61,034.75 (demo top-up shamil),
equity €61,049.72, free margin €59,893.56, login 5944336 demo
verify. Scan se pehle 106 open theen, spreads tight the (forex
0.0-1.5 pips, gold $0.13).
Breakeven: 3 trades +10 pips se zyada profit par thin, SL entry
par move kar diya (TP resend) aur verify kiya: GBPUSD S23 SELL
312929381 (SL 1.27738), GBPUSD S31 SELL 312929386
(SL 1.27736), EURJPY S59 SELL 312930521 (SL 172.873).
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm
hua (bid 3606.76 / ask 3606.88 order se pehle). 22 nayi TEST
trades execute huin (max 2 per pair, anti-exact-duplicate), sab
fills aur SL/TP units get_positions se verify hue (forex
SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8
units 400000/800000):
- EURUSD S78 SELL TEST 1.06826 SL 1.06926 TP 1.06626 pos 312936202 MUSE-MAX-20261223-318. BB middle cross down, H4 down. Open.
- EURUSD S56 BUY TEST 1.06827 SL 1.06727 TP 1.07027 pos 312936205 -319. M5 BB lower tag shift up. Open.
- GBPUSD S71 SELL TEST 1.27615 SL 1.27715 TP 1.27415 pos 312936208 -320. M15 MACD cross down. Open.
- GBPUSD S56 BUY TEST 1.27618 SL 1.27518 TP 1.27818 pos 312936209 -321. M5 BB lower tag shift up. Open.
- USDJPY S71 SELL TEST 161.724 SL 161.824 TP 161.524 pos 312936211 -322. M15 MACD cross down. Open.
- USDJPY S78 BUY TEST 161.73 SL 161.63 TP 161.93 pos 312936214 -323. BB middle cross up, H4 up. Open.
- AUDUSD S78 BUY TEST 0.64963 SL 0.64863 TP 0.65163 pos 312936217 -324. BB middle cross up, H4 up. Open.
- AUDUSD S71 BUY TEST 0.64963 SL 0.64863 TP 0.65163 pos 312936222 -325. M15 MACD cross up. Open.
- USDCAD S27 BUY TEST 1.43656 SL 1.43556 TP 1.43856 pos 312936223 -326. EMA pullback shift up, H1 up. Open.
- USDCAD S78 SELL TEST 1.43654 SL 1.43754 TP 1.43454 pos 312936226 -327. BB middle cross down. Open.
- EURJPY S67 SELL TEST 172.763 SL 172.863 TP 172.563 pos 312936227 -328. H1 EMA9<21. Open.
- EURJPY S78 SELL TEST 172.765 SL 172.865 TP 172.565 pos 312936231 -329. BB middle cross down, H4 down. Open.
- GBPJPY S71 SELL TEST 206.364 SL 206.464 TP 206.164 pos 312936242 -330. M15 MACD cross down. Open.
- GBPJPY S67 SELL TEST 206.364 SL 206.464 TP 206.164 pos 312936247 -331. H1 EMA9<21. Open.
- USDCHF S31 BUY TEST 0.86575 SL 0.86475 TP 0.86775 pos 312936253 -332. M15 BB lower tag mean reversion. Open.
- USDCHF S78 SELL TEST 0.86574 SL 0.86674 TP 0.86374 pos 312936255 -333. BB middle cross down. Open.
- NZDUSD S78 BUY TEST 0.5373 SL 0.5363 TP 0.5393 pos 312936259 -334. BB middle cross up, H4 up. Open.
- NZDUSD S71 BUY TEST 0.5373 SL 0.5363 TP 0.5393 pos 312936262 -335. M15 MACD cross up. Open.
- EURGBP S133 BUY TEST 0.83717 SL 0.83617 TP 0.83917 pos 312936268 -336. BB upper walk, M15 RSI61. Open.
- EURGBP S112 SELL TEST 0.83714 SL 0.83814 TP 0.83514 pos 312936271 -337. BB outer band fade. Open.
- XAUUSD S52 BUY TEST volume 100, 3606.25 SL 3602.25 TP 3614.25 pos 312936274 -338. M5 bullish engulfing, gold cTrader spot confirm. Open.
- XAUUSD S27 BUY TEST volume 100, 3606.25 SL 3602.25 TP 3614.25 pos 312936277 -339. EMA pullback shift up, gold cTrader spot confirm. Open.
Per-strategy open (executed sirf, kul 128): S23 15, S67 11, S31 10, S66 10, S78 9, S71 8, S69 8, S08 7, S59 7, S70 6, S27 6, S56 5, S52 4, S55 4, S02 4, S60 3, S133 2, S15 1, S51 1, S102 1, S111 1, S10 1, S26 1, S145 1, S146 1, S112 1.
Correlation note: EUR/GBP/JPY-cross par downtrend/MACD SELL,
AUD/NZD/gold par momentum BUY, aur kai pairs par dono taraf
exposure open hai — max mode mein logged hai, skip nahi.
Free margin €59,893.56 hai, top-up ki zaroorat nahi.
- USDCHF S78 SELL TEST 0.86574 SL 0.86674 TP 0.86374 pos 312936255 -333. BB middle cross down. Open.
- NZDUSD S78 BUY TEST 0.5373 SL 0.5363 TP 0.5393 pos 312936259 -334. BB middle cross up, H4 up. Open.
- NZDUSD S71 BUY TEST 0.5373 SL 0.5363 TP 0.5393 pos 312936262 -335. M15 MACD cross up. Open.
- EURGBP S133 BUY TEST 0.83717 SL 0.83617 TP 0.83917 pos 312936268 -336. BB upper walk, M15 RSI61. Open.
- EURGBP S112 SELL TEST 0.83714 SL 0.83814 TP 0.83514 pos 312936271 -337. BB outer band fade. Open.
- XAUUSD S52 BUY TEST volume 100, 3606.25 SL 3602.25 TP 3614.25 pos 312936274 -338. M5 bullish engulfing, gold cTrader spot confirm. Open.
- XAUUSD S27 BUY TEST volume 100, 3606.25 SL 3602.25 TP 3614.25 pos 312936277 -339. EMA pullback shift up, gold cTrader spot confirm. Open.
Per-strategy open (executed sirf, kul 128): S23 15, S67 11, S31 10, S66 10, S78 9, S71 8, S69 8, S08 7, S59 7, S70 6, S27 6, S56 5, S52 4, S55 4, S02 4, S60 3, S133 2, S15 1, S51 1, S102 1, S111 1, S10 1, S26 1, S145 1, S146 1, S112 1.
Correlation note: EUR/GBP/JPY-cross par downtrend/MACD SELL,
AUD/NZD/gold par momentum BUY, aur kai pairs par dono taraf
exposure open hai — max mode mein logged hai, skip nahi.
Free margin €59,893.56 hai, top-up ki zaroorat nahi.

## 2026-12-23 17:02 PKT — Maximum-trades scan (London, wake 16:58 PKT)
Executed pehle — aaj kul 299 taken (277 pehle + 22 nayi is scan
mein), kul 146 open, balance €61,036.52 (demo top-up shamil),
equity €61,023.34, free margin €59,680.65, login 5944336 demo
verify. Scan se pehle 124 open theen, spreads tight the (forex
0.1-1.0 pips, gold $0.09).
Breakeven: 2 GBPUSD SELL trades +10 pips se zyada profit par
thin, SL entry par move kar diya (TP resend) aur verify kiya:
GBPUSD S08 SELL 312931680 (SL 1.27680), GBPUSD S67 SELL
312931690 (SL 1.27680).
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm
hua (bid 3603.40 / ask 3603.49 order se pehle). 22 nayi TEST
trades execute huin (max 2 per pair, anti-exact-duplicate), sab
fills aur SL/TP units get_positions se verify hue (forex
SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8
units 400000/800000):
- EURUSD S70 BUY TEST 1.06808 SL 1.06708 TP 1.07008 pos 312940664 MUSE-MAX-20261223-340. H1 RSI30 oversold bounce. Open.
- EURUSD S23 BUY TEST 1.06808 SL 1.06708 TP 1.07008 pos 312940674 -341. H1 pin bar rejection low. Open.
- GBPUSD S70 BUY TEST 1.27563 SL 1.27463 TP 1.27763 pos 312940676 -342. H1 RSI32 oversold bounce. Open.
- GBPUSD S31 BUY TEST 1.27563 SL 1.27463 TP 1.27763 pos 312940684 -343. H1 Bollinger lower mean rev. Open.
- USDJPY S66 BUY TEST 161.762 SL 161.662 TP 161.962 pos 312940694 -344. M15 EMA9>21. Open.
- USDJPY S133 BUY TEST 161.762 SL 161.662 TP 161.962 pos 312940698 -345. BB upper walk, H1 RSI57. Open.
- AUDUSD S08 SELL TEST 0.64909 SL 0.65009 TP 0.64709 pos 312940700 -346. H1 bearish engulfing. Open.
- AUDUSD S55 BUY TEST 0.64910 SL 0.64810 TP 0.65110 pos 312940704 -347. M5 RSI26 bounce low. Open.
- USDCAD S70 SELL TEST 1.43729 SL 1.43829 TP 1.43529 pos 312940711 -348. H1 RSI80 overbought fade. Open.
- USDCAD S66 BUY TEST 1.43731 SL 1.43631 TP 1.43931 pos 312940717 -349. M15 EMA9>21. Open.
- EURJPY S66 BUY TEST 172.771 SL 172.671 TP 172.971 pos 312940721 -350. M15 EMA9>21. Open.
- EURJPY S71 SELL TEST 172.766 SL 172.866 TP 172.566 pos 312940723 -351. M15 MACD hist negative. Open.
- GBPJPY S31 BUY TEST 206.343 SL 206.243 TP 206.543 pos 312940727 -352. H1 Bollinger lower mean rev. Open.
- GBPJPY S59 SELL TEST 206.328 SL 206.428 TP 206.128 pos 312940729 -353. H1 momentum down. Open.
- USDCHF S66 BUY TEST 0.86633 SL 0.86533 TP 0.86833 pos 312940732 -354. M15 EMA9/21 cross up. Open.
- USDCHF S112 SELL TEST 0.86631 SL 0.86731 TP 0.86431 pos 312940734 -355. M5 BB outer band fade RSI71. Open.
- NZDUSD S02 BUY TEST 0.53707 SL 0.53607 TP 0.53907 pos 312940737 -356. M15 trend pullback close up. Open.
- NZDUSD S66 BUY TEST 0.53707 SL 0.53607 TP 0.53907 pos 312940740 -357. M15 EMA9>21 RSI62. Open.
- EURGBP S70 SELL TEST 0.83727 SL 0.83827 TP 0.83527 pos 312940744 -358. M15 RSI73 overbought fade. Open.
- EURGBP S66 BUY TEST 0.83728 SL 0.83628 TP 0.83928 pos 312940750 -359. M15 EMA9>21. Open.
- XAUUSD S52 BUY TEST volume 100, 3602.52 SL 3598.52 TP 3610.52 pos 312940754 -360. M5 bullish engulfing, gold cTrader spot confirm. Open.
- XAUUSD S66 BUY TEST volume 100, 3602.52 SL 3598.52 TP 3610.52 pos 312940757 -361. M15 EMA9>21, gold cTrader spot confirm. Open.
Per-strategy open (executed sirf, kul 146): S66 17, S23 15,
S31 11, S67 11, S70 10, S71 9, S69 8, S08 8, S78 8, S59 8,
S27 6, S52 5, S55 5, S02 5, S56 4, S60 3, S133 3, S112 2,
S15 1, S51 1, S102 1, S111 1, S10 1, S26 1, S145 1, S146 1.
Correlation note: EUR/GBP/NZD/JPY pairs aur gold par zyada tar
momentum/oversold BUY, AUDUSD/USDCAD/EURJPY/GBPJPY/USDCHF/
EURGBP par dono taraf exposure open hai — max mode mein logged
hai, skip nahi. Free margin €59,680.65 hai, top-up ki zaroorat
nahi.

## 2026-12-23 17:04 PKT — Maximum-trades Afternoon scan (scheduled 16:58 PKT)
Executed pehle — aaj kul 321 taken (299 pehle, jin mein 17:02
watcher scan ki 22 trades -340 se -361 shamil hain, + 22 nayi is
afternoon backstop scan mein -362 se -383), kul 168 open,
balance €61,036.52 (demo €60,000 top-up shamil), equity
€61,027.42, free margin €59,543.00, login 5944336 demo verify.
Aaj band hui trades (Tuesday carry-over jo aaj band huin woh
shamil): 240 closed, 63 win, 173 loss, 4 breakeven/small,
net -€94.54 (top-up is net mein shamil nahi).
Breakeven: 2 GBPUSD SELL +10 pips se zyada profit par thin, SL
entry par move kar diya (TP resend) aur verify kiya: GBPUSD S08
SELL 312931680 (SL 1.27680), GBPUSD S67 SELL 312931690
(SL 1.27680).
11 pairs H4/H1/M15/M5 scan hue, spreads tight the. Gold
cTrader spot par confirm hua (bid 3602.47 / ask 3602.54 order
se pehle). Watcher ki 17:02 wali trades se exact-duplicate
(pair+strategy+direction+level) koi nahi — is scan ki
strategies un se alag hain. 22 nayi TEST trades execute huin
(max 2 per pair), sab fills aur SL/TP units get_positions se
verify hue (forex SL10/TP20 pips units 100/200, JPY
10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S100 BUY TEST 1.06802 SL 1.06702 TP 1.07002 pos 312940811 MUSE-MAX-20261223-362. H1 hammer at support. Open.
- EURUSD S02 BUY TEST 1.068 SL 1.067 TP 1.07 pos 312940832 MUSE-MAX-20261223-363. M15 pullback close above prev high. Open.
- GBPUSD S76 BUY TEST 1.2757 SL 1.2747 TP 1.2777 pos 312940851 MUSE-MAX-20261223-364. H1 CCI extreme bounce M15 up. Open.
- GBPUSD S74 BUY TEST 1.27575 SL 1.27475 TP 1.27775 pos 312940858 MUSE-MAX-20261223-365. H1 stoch oversold bounce. Open.
- USDJPY S08 SELL TEST 161.759 SL 161.859 TP 161.559 pos 312940865 MUSE-MAX-20261223-366. M15 bearish engulfing. Open.
- USDJPY S76 SELL TEST 161.758 SL 161.858 TP 161.558 pos 312940873 MUSE-MAX-20261223-367. H1 CCI extreme shift back. Open.
- AUDUSD S73 BUY TEST 0.64914 SL 0.64814 TP 0.65114 pos 312940884 MUSE-MAX-20261223-368. M15 stoch cross up. Open.
- AUDUSD S74 BUY TEST 0.64911 SL 0.64811 TP 0.65111 pos 312940892 MUSE-MAX-20261223-369. H1 stoch oversold bounce M15 engulf. Open.
- USDCAD S76 SELL TEST 1.43726 SL 1.43826 TP 1.43526 pos 312940899 MUSE-MAX-20261223-370. H1 CCI extreme shift back M15 down. Open.
- USDCAD S112 SELL TEST 1.43727 SL 1.43827 TP 1.43527 pos 312940909 MUSE-MAX-20261223-371. H1 BB outer band fade. Open.
- EURJPY S02 BUY TEST 172.777 SL 172.677 TP 172.977 pos 312940915 MUSE-MAX-20261223-372. M15 pullback close above prev high. Open.
- EURJPY S73 BUY TEST 172.776 SL 172.676 TP 172.976 pos 312940921 MUSE-MAX-20261223-373. M15 stoch cross up. Open.
- GBPJPY S74 BUY TEST 206.355 SL 206.255 TP 206.555 pos 312940927 MUSE-MAX-20261223-374. H1 stoch oversold bounce M15 up. Open.
- GBPJPY S76 BUY TEST 206.356 SL 206.256 TP 206.556 pos 312940930 MUSE-MAX-20261223-375. H1 CCI extreme bounce. Open.
- USDCHF S100 SELL TEST 0.86632 SL 0.86732 TP 0.86432 pos 312940937 MUSE-MAX-20261223-376. M15 shooting star at resistance. Open.
- USDCHF S52 SELL TEST 0.8663 SL 0.8673 TP 0.8643 pos 312940942 MUSE-MAX-20261223-377. M5 bearish engulfing. Open.
- NZDUSD S27 BUY TEST 0.53707 SL 0.53607 TP 0.53907 pos 312940955 MUSE-MAX-20261223-378. EMA pullback shift up M15. Open.
- NZDUSD S73 BUY TEST 0.53707 SL 0.53607 TP 0.53907 pos 312940962 MUSE-MAX-20261223-379. M15 stoch cross up. Open.
- EURGBP S99 SELL TEST 0.83723 SL 0.83823 TP 0.83523 pos 312940967 MUSE-MAX-20261223-380. M15 doji at zone M5 confirms down. Open.
- EURGBP S76 SELL TEST 0.83723 SL 0.83823 TP 0.83523 pos 312940977 MUSE-MAX-20261223-381. H1 CCI extreme shift back. Open.
- XAUUSD S15 BUY TEST volume 100, 3602.95 SL 3598.95 TP 3610.95 pos 312940987 MUSE-MAX-20261223-382. M5 sweep low engulfing gold spot confirm. Open.
- XAUUSD S76 BUY TEST volume 100, 3603.13 SL 3599.13 TP 3611.13 pos 312940989 MUSE-MAX-20261223-383. M5 CCI extreme bounce gold spot confirm. Open.
Per-strategy open (executed sirf, kul 168): S66 17, S23 15,
S31 11, S67 11, S70 10, S71 9, S08 9, S69 8, S78 8, S59 8,
S02 7, S27 7, S52 6, S76 6, S55 5, S56 4, S60 3, S133 3,
S112 3, S74 3, S73 3, S15 2, S100 2, S51 1, S102 1, S111 1,
S10 1, S26 1, S145 1, S146 1, S99 1.
Per-strategy aaj closed (W/L/BE, net): S52 7/7/0 +€9.80,
S145 1/0/0 +€7.63, S60 2/5/0 +€2.99, S99 1/0/0 +€1.77,
S96 1/0/0 +€1.58, S15 1/2/1 +€0.30, S08 7/11/0 +€0.11,
S111 1/2/0 -€0.57, S27 1/2/0 -€0.63, S78 0/1/0 -€0.74,
S01 1/3/0 -€1.01, S53 2/3/0 -€1.08, S07 1/4/0 -€1.23,
S100 0/1/0 -€1.30, S67 0/2/0 -€1.38, S126 0/1/0 -€1.70,
S71 4/6/0 -€1.76, S58 3/3/0 -€1.78, S56 1/4/0 -€3.10,
S115 0/3/0 -€3.62, S10 1/4/0 -€3.91, S134 0/1/0 -€3.91,
S31 8/18/0 -€4.00, S02 2/7/0 -€4.83, S51 0/4/0 -€5.37,
S70 4/9/0 -€6.10, S59 4/8/1 -€7.74, S66 3/12/0 -€11.86,
S69 3/17/1 -€13.93, S23 4/17/1 -€16.27, S55 0/16/0 -€20.90.
Correlation note: EUR/GBP/AUD/JPY-cross/NZD/gold par zyada tar
oversold/indicator BUY, USDJPY/USDCAD/USDCHF/EURGBP par SELL
hain — kai pairs par dono taraf exposure open hai, max mode
mein logged hai, skip nahi. Free margin €59,543.00 hai,
top-up ki zaroorat nahi.

## 2026-12-23 17:49 PKT — Maximum-trades scan (London, wake 17:46 PKT)
Executed pehle — aaj kul 343 taken (321 pehle + 22 nayi is scan mein -384 se -405), kul 167 open, balance €60,979.81 (demo €60,000 top-up shamil), equity €60,996.36, free margin €59,738.16, login 5944336 demo verify. Scan se pehle 145 open theen, spreads tight the.
Breakeven: 9 trades +10 pips se zyada profit par thin, SL entry par move kar diya (TP resend) aur verify kiya: NZDUSD S55 BUY 312898716 (SL 0.53647), NZDUSD S111 BUY 312898720 (SL 0.53647), USDCAD S23 BUY 312899578 (SL 1.43624), USDCAD S66 BUY 312929416 (SL 1.43658), USDCAD S55 BUY 312929424 (SL 1.43658), USDCAD S27 BUY 312936223 (SL 1.43656), GBPJPY S31 BUY 312940727 (SL 206.343), GBPJPY S74 BUY 312940927 (SL 206.355), GBPJPY S76 BUY 312940930 (SL 206.356).
11 pairs H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (bid 3600.59 / ask 3600.66 order se pehle). 22 nayi TEST trades execute huin (max 2 per pair, anti-exact-duplicate), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S59 BUY TEST 1.06792 SL 1.06692 TP 1.06992 pos 312944729 MUSE-MAX-20261223-384. M5 momentum 3 up RSIh1 31 bounce. Open.
- EURUSD S76 BUY TEST 1.06792 SL 1.06692 TP 1.06992 pos 312944731 MUSE-MAX-20261223-385. H1 CCI -98 extreme bounce M5 up. Open.
- GBPUSD S59 BUY TEST 1.2763 SL 1.2753 TP 1.2783 pos 312944732 MUSE-MAX-20261223-386. M5/M15 momentum 3 up. Open.
- GBPUSD S73 BUY TEST 1.27629 SL 1.27529 TP 1.27829 pos 312944733 MUSE-MAX-20261223-387. M15 stoch cross up M5 up. Open.
- USDJPY S112 SELL TEST 161.784 SL 161.884 TP 161.584 pos 312944734 MUSE-MAX-20261223-388. H1 BB outer band fade CCI164. Open.
- USDJPY S77 SELL TEST 161.786 SL 161.886 TP 161.586 pos 312944737 MUSE-MAX-20261223-389. Williams extreme stoch84 fade. Open.
- AUDUSD S10 BUY TEST 0.64945 SL 0.64845 TP 0.65145 pos 312944738 MUSE-MAX-20261223-390. M15 three strong candles up. Open.
- AUDUSD S26 BUY TEST 0.64943 SL 0.64843 TP 0.65143 pos 312944739 MUSE-MAX-20261223-391. H1 EMA20 above 50 trend up. Open.
- USDCAD S52 SELL TEST 1.4376 SL 1.4386 TP 1.4356 pos 312944741 MUSE-MAX-20261223-392. M5 bearish engulfing RSIh1 80. Open.
- USDCAD S111 SELL TEST 1.4376 SL 1.4386 TP 1.4356 pos 312944742 MUSE-MAX-20261223-393. H1 RSI80 extreme fade. Open.
- EURJPY S59 BUY TEST 172.77 SL 172.67 TP 172.97 pos 312944744 MUSE-MAX-20261223-394. M5 momentum 3 up. Open.
- EURJPY S73 BUY TEST 172.77 SL 172.67 TP 172.97 pos 312944745 MUSE-MAX-20261223-395. M15 stoch cross up M5 up. Open.
- GBPJPY S59 BUY TEST 206.457 SL 206.357 TP 206.657 pos 312944746 MUSE-MAX-20261223-396. M5 momentum 3 up. Open.
- GBPJPY S73 BUY TEST 206.459 SL 206.359 TP 206.659 pos 312944750 MUSE-MAX-20261223-397. M15 stoch cross up RSIm5 75. Open.
- USDCHF S111 SELL TEST 0.86629 SL 0.86729 TP 0.86429 pos 312944752 MUSE-MAX-20261223-398. H1 RSI76 extreme fade BB upper. Open.
- USDCHF S76 SELL TEST 0.86629 SL 0.86729 TP 0.86429 pos 312944756 MUSE-MAX-20261223-399. H1 CCI107 extreme shift back. Open.
- NZDUSD S59 BUY TEST 0.53749 SL 0.53649 TP 0.53949 pos 312944758 MUSE-MAX-20261223-400. M5/M15 momentum 3 up stoch99. Open.
- NZDUSD S112 SELL TEST 0.53749 SL 0.53849 TP 0.53549 pos 312944759 MUSE-MAX-20261223-401. BB outer fade stoch99. Open.
- EURGBP S55 BUY TEST 0.83681 SL 0.83581 TP 0.83881 pos 312944760 MUSE-MAX-20261223-402. M5 RSI26 bounce low. Open.
- EURGBP S26 BUY TEST 0.8368 SL 0.8358 TP 0.8388 pos 312944764 MUSE-MAX-20261223-403. H1 EMA20 above 50. Open.
- XAUUSD S67 SELL TEST volume 100, 3601.62 SL 3605.62 TP 3593.62 pos 312944768 MUSE-MAX-20261223-404. H1 EMA9 below 21 gold spot confirm. Open.
- XAUUSD S66 SELL TEST volume 100, 3601.61 SL 3605.61 TP 3593.61 pos 312944770 MUSE-MAX-20261223-405. M15 EMA9 below 21 gold spot confirm. Open.
Per-strategy open (executed sirf, kul 167): S23 14, S66 14, S31 11, S59 11, S67 10, S70 9, S71 8, S08 8, S69 7, S78 7, S76 7, S55 6, S02 6, S27 6, S52 5, S112 5, S73 5, S56 4, S60 3, S111 3, S26 3, S133 3, S74 3, S10 2, S100 2, S15 1, S51 1, S102 1, S99 1, S77 1.
Correlation note: EUR/GBP/AUD/JPY-cross/NZD par zyada tar momentum BUY, USDJPY/USDCAD/USDCHF/gold par overbought/EMA SELL — kai pairs par dono taraf exposure open hai, max mode mein logged hai, skip nahi. Free margin €59,738.16 hai, top-up ki zaroorat nahi.

## 2026-12-23 18:05 PKT — Maximum-trades scan (London/New York, wake 18:02 PKT)
Executed pehle — aaj kul 365 taken (343 pehle + 22 nayi is scan mein -406 se -427), kul 181 open, balance €60,975.90 (demo €60,000 top-up shamil), equity €60,990.09, free margin €59,604.59, login 5944336 demo verify. Scan se pehle 159 open theen, spreads tight the.
Aaj band hui trades (Tuesday carry-over jo aaj band huin woh shamil): 259 closed, 63 win, 192 loss, 4 breakeven/small, net €-149.28 (top-up is net mein shamil nahi).
Breakeven: 3 USDCAD BUY +10 pips se zyada profit par thin, SL entry par move kar diya (TP resend) aur verify kiya: USDCAD S02 BUY 312930518 (SL 1.43676), USDCAD S67 BUY 312931785 (SL 1.43676), USDCAD S69 BUY 312931786 (SL 1.43676).
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (bid 3601.84 / ask 3601.9 order se pehle). 22 nayi TEST trades execute huin (max 2 per pair, anti-exact-duplicate — USDCHF S23 BUY aur NZDUSD S71 BUY pehle se open same level par theen, un ki jagah agla setup liya), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S66 SELL TEST 1.06801 SL 1.06901 TP 1.06601 pos 312946311 MUSE-MAX-20261223-406. M15 EMA9 below 21. Open.
- EURUSD S71 SELL TEST 1.06801 SL 1.06901 TP 1.06601 pos 312946314 MUSE-MAX-20261223-407. M15 MACD hist negative. Open.
- GBPUSD S27 SELL TEST 1.27632 SL 1.27732 TP 1.27432 pos 312946315 MUSE-MAX-20261223-408. EMA pullback shift down M15. Open.
- GBPUSD S66 SELL TEST 1.27632 SL 1.27732 TP 1.27432 pos 312946316 MUSE-MAX-20261223-409. M15 EMA9 below 21. Open.
- USDJPY S73 SELL TEST 161.747 SL 161.847 TP 161.547 pos 312946318 MUSE-MAX-20261223-410. M15 stoch cross down. Open.
- USDJPY S02 SELL TEST 161.747 SL 161.847 TP 161.547 pos 312946320 MUSE-MAX-20261223-411. M15 pullback close below prev low. Open.
- AUDUSD S56 SELL TEST 0.64963 SL 0.65063 TP 0.64763 pos 312946321 MUSE-MAX-20261223-412. M5 BB upper tag mean rev. Open.
- AUDUSD S44 BUY TEST 0.64965 SL 0.64865 TP 0.65165 pos 312946323 MUSE-MAX-20261223-413. London-NY overlap momentum M15 up. Open.
- USDCAD S08 BUY TEST 1.43822 SL 1.43722 TP 1.44022 pos 312946324 MUSE-MAX-20261223-414. M15 bullish engulfing. Open.
- USDCAD S31 SELL TEST 1.43819 SL 1.43919 TP 1.43619 pos 312946327 MUSE-MAX-20261223-415. H1 BB upper tag mean rev. Open.
- EURJPY S73 SELL TEST 172.76 SL 172.86 TP 172.56 pos 312946328 MUSE-MAX-20261223-416. M15 stoch cross down. Open.
- EURJPY S27 SELL TEST 172.762 SL 172.862 TP 172.562 pos 312946331 MUSE-MAX-20261223-417. EMA pullback shift down M15. Open.
- GBPJPY S08 SELL TEST 206.43 SL 206.53 TP 206.23 pos 312946334 MUSE-MAX-20261223-418. M15 bearish engulfing. Open.
- GBPJPY S73 SELL TEST 206.434 SL 206.534 TP 206.234 pos 312946337 MUSE-MAX-20261223-419. M15 stoch cross down. Open.
- USDCHF S78 BUY TEST 0.866 SL 0.865 TP 0.868 pos 312946342 MUSE-MAX-20261223-420. H1 above BB middle band. Open.
- USDCHF S26 SELL TEST 0.86598 SL 0.86698 TP 0.86398 pos 312946346 MUSE-MAX-20261223-421. H1 EMA20 below 50. Open.
- NZDUSD S26 BUY TEST 0.53743 SL 0.53643 TP 0.53943 pos 312946349 MUSE-MAX-20261223-422. H1 EMA20 above 50. Open.
- NZDUSD S44 BUY TEST 0.53743 SL 0.53643 TP 0.53943 pos 312946352 MUSE-MAX-20261223-423. London-NY overlap momentum. Open.
- EURGBP S73 BUY TEST 0.83684 SL 0.83584 TP 0.83884 pos 312946357 MUSE-MAX-20261223-424. M15 stoch cross up. Open.
- EURGBP S67 BUY TEST 0.83684 SL 0.83584 TP 0.83884 pos 312946359 MUSE-MAX-20261223-425. H1 EMA9 above 21. Open.
- XAUUSD S69 SELL TEST volume 100, 3602.88 SL 3606.88 TP 3594.88 pos 312946361 MUSE-MAX-20261223-426. H1 RSI cross 50 down gold spot confirm. Open.
- XAUUSD S23 BUY TEST volume 100, 3603.25 SL 3599.25 TP 3611.25 pos 312946363 MUSE-MAX-20261223-427. M15 pin bar rejection low gold spot confirm. Open.
Per-strategy open (executed sirf, kul 181): S66 16, S23 13, S31 11, S67 11, S08 10, S59 10, S71 9, S73 9, S69 8, S27 8, S78 8, S70 7, S02 7, S55 6, S76 6, S52 5, S56 5, S26 5, S112 4, S60 3, S111 3, S133 3, S74 3, S10 2, S100 2, S44 2, S15 1, S51 1, S102 1, S99 1, S77 1.
Correlation note: EUR/GBP/JPY-cross par zyada tar EMA/stoch SELL, NZD/EURGBP par BUY, AUDUSD/USDCAD/USDCHF/gold par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-23 18:20 PKT — Maximum-trades scan (London/New York, wake 18:17 PKT)
Executed pehle — aaj kul 384 taken (365 pehle + 19 nayi is scan mein -428 se -446), kul 199 open, balance €60,971.55 (demo €60,000 top-up shamil), equity €60,993.42, free margin €59,401.10, login 5944336 demo verify. Scan se pehle 180 open theen, spreads tight the.
Aaj band hui trades (Tuesday carry-over jo aaj band huin woh shamil): 260 closed, 63 win, 193 loss, 4 breakeven/small, net €-153.63 (top-up is net mein shamil nahi).
Breakeven: 1 gold trade +$4 se zyada profit par thi, SL entry par move kar diya (TP resend) aur verify kiya: XAUUSD S69 SELL 312946361 (SL 3602.88).
11 pairs H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (bid 3598.56 / ask 3598.61 order se pehle). 19 nayi TEST trades execute huin (max 2 per pair, anti-exact-duplicate — EURUSD S78, AUDUSD S44/S78, NZDUSD S78/S44 aur EURGBP S78/S26 pehle se open same level par theen, is liye AUDUSD/NZDUSD/EURGBP par 1-1 trade lagi), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S26 SELL TEST 1.0678 SL 1.0688 TP 1.0658 pos 312948828 MUSE-MAX-20261223-428. H1 EMA20 below 50. Open.
- EURUSD S44 SELL TEST 1.06779 SL 1.06879 TP 1.06579 pos 312948830 MUSE-MAX-20261223-429. London-NY overlap momentum down. Open.
- GBPUSD S23 SELL TEST 1.27573 SL 1.27673 TP 1.27373 pos 312948832 MUSE-MAX-20261223-430. M15 pin bar rejection high. Open.
- GBPUSD S99 SELL TEST 1.27573 SL 1.27673 TP 1.27373 pos 312948833 MUSE-MAX-20261223-431. M15 doji at zone M5 confirms down. Open.
- USDJPY S71 BUY TEST 161.798 SL 161.698 TP 161.998 pos 312948835 MUSE-MAX-20261223-432. M15 MACD hist flip up. Open.
- USDJPY S73 BUY TEST 161.798 SL 161.698 TP 161.998 pos 312948838 MUSE-MAX-20261223-433. M15 stoch cross up. Open.
- AUDUSD S52 SELL TEST 0.64949 SL 0.65049 TP 0.64749 pos 312948842 MUSE-MAX-20261223-434. M5 bearish engulfing. Open.
- USDCAD S73 SELL TEST 1.43762 SL 1.43862 TP 1.43562 pos 312948844 MUSE-MAX-20261223-435. M15 stoch cross down. Open.
- USDCAD S26 SELL TEST 1.43762 SL 1.43862 TP 1.43562 pos 312948845 MUSE-MAX-20261223-436. H1 EMA20 below 50. Open.
- EURJPY S52 BUY TEST 172.767 SL 172.667 TP 172.967 pos 312948846 MUSE-MAX-20261223-437. M5 bullish engulfing. Open.
- EURJPY S101 BUY TEST 172.768 SL 172.668 TP 172.968 pos 312948847 MUSE-MAX-20261223-438. M15 marubozu continuation. Open.
- GBPJPY S66 SELL TEST 206.396 SL 206.496 TP 206.196 pos 312948849 MUSE-MAX-20261223-439. M15 EMA9 below 21. Open.
- GBPJPY S67 SELL TEST 206.395 SL 206.495 TP 206.195 pos 312948857 MUSE-MAX-20261223-440. H1 EMA9 below 21. Open.
- USDCHF S71 SELL TEST 0.8659 SL 0.8669 TP 0.8639 pos 312948867 MUSE-MAX-20261223-441. M15 MACD hist flip down. Open.
- USDCHF S126 SELL TEST 0.8659 SL 0.8669 TP 0.8639 pos 312948875 MUSE-MAX-20261223-442. prev hour low break. Open.
- NZDUSD S07 BUY TEST 0.53741 SL 0.53641 TP 0.53941 pos 312948877 MUSE-MAX-20261223-443. M15 inside-bar breakout up. Open.
- EURGBP S44 BUY TEST 0.83702 SL 0.83602 TP 0.83902 pos 312948887 MUSE-MAX-20261223-444. London-NY overlap momentum M15 up. Open.
- XAUUSD S52 SELL TEST volume 100, 3598.81 SL 3602.81 TP 3590.81 pos 312948896 MUSE-MAX-20261223-445. M5 bearish engulfing gold spot confirm. Open.
- XAUUSD S73 SELL TEST volume 100, 3599.02 SL 3603.02 TP 3591.02 pos 312948903 MUSE-MAX-20261223-446. M15 stoch cross down gold spot confirm. Open.
Per-strategy open (executed sirf, kul 199): S66 17, S23 13, S67 12, S73 12, S71 11, S31 11, S08 10, S59 10, S52 8, S69 8, S27 8, S78 8, S70 7, S02 7, S26 7, S55 6, S76 6, S56 5, S112 4, S44 4, S60 3, S111 3, S133 3, S74 3, S10 2, S100 2, S99 2, S15 1, S51 1, S102 1, S77 1, S101 1, S126 1, S07 1.
Correlation note: EUR/GBP/GBPJPY/USDCAD/USDCHF/gold par zyada tar SELL, USDJPY/EURJPY/NZDUSD/EURGBP par BUY, AUDUSD par SELL — kai pairs par dono taraf purani exposure open hai, max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-23 18:30 PKT — Maximum-trades New York check (scheduled 18:23 PKT)
Executed pehle — aaj kul 406 taken (384 pehle + 22 nayi is New York check mein -447 se -468), kul 216 open, balance €60,969.84 (demo €60,000 top-up shamil), equity €60,975.60, free margin €59,258.43, login 5944336 demo verify. Scan se pehle 194 open theen, spreads tight the (forex 0.0-1.0 pips, gold $0.03).
Aaj band hui trades (Tuesday carry-over jo aaj band huin woh shamil): 277 closed, 65 win, 202 loss, 10 breakeven/small, net -€161.22 (top-up is net mein shamil nahi).
Breakeven: koi open trade +10 pips (gold +$4) se zyada profit par nahi thi jis ka SL pehle se entry par na ho, is liye koi amend nahi hua.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (bid 3601.49 / ask 3601.52 order se pehle). 22 nayi TEST trades execute huin (max 2 per pair, anti-exact-duplicate — jo setups pehle se open same pair+strategy+direction par theen un ki jagah agla setup liya), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S111 BUY TEST 1.06765 SL 1.06665 TP 1.06965 pos 312950203 MUSE-MAX-20261223-447. H1 RSI23 extreme fade. Open.
- EURUSD S74 BUY TEST 1.06765 SL 1.06665 TP 1.06965 pos 312950211 MUSE-MAX-20261223-448. H1 stoch19 oversold bounce. Open.
- GBPUSD S111 BUY TEST 1.27562 SL 1.27462 TP 1.27762 pos 312950218 MUSE-MAX-20261223-449. H1 RSI22 extreme fade. Open.
- USDCAD S112 SELL TEST 1.43769 SL 1.43869 TP 1.43569 pos 312950222 MUSE-MAX-20261223-450. H1 BB upper tag fade. Open.
- USDCAD S76 SELL TEST 1.43769 SL 1.43869 TP 1.43569 pos 312950226 MUSE-MAX-20261223-451. H1 CCI131 extreme shift back. Open.
- EURJPY S26 SELL TEST 172.728 SL 172.828 TP 172.528 pos 312950236 MUSE-MAX-20261223-452. H1 EMA20 below 50. Open.
- GBPJPY S59 SELL TEST 206.354 SL 206.454 TP 206.154 pos 312950248 MUSE-MAX-20261223-453. M5 momentum 3 down. Open.
- XAUUSD S67 BUY TEST volume 100, 3601.55 SL 3597.55 TP 3609.55 pos 312950252 MUSE-MAX-20261223-454. H1 EMA9 above 21 gold spot confirm. Open.
- XAUUSD S52 BUY TEST volume 100, 3602.45 SL 3598.45 TP 3610.45 pos 312950259 MUSE-MAX-20261223-455. M5 bullish engulfing gold spot confirm. Open.
- GBPUSD S121 BUY TEST 1.27568 SL 1.27468 TP 1.27768 pos 312950332 MUSE-MAX-20261223-456. EMA stretch fade H1 RSI22. Open.
- USDJPY S44 BUY TEST 161.787 SL 161.687 TP 161.987 pos 312950347 MUSE-MAX-20261223-457. London-NY overlap momentum H1 up. Open.
- USDJPY S09 BUY TEST 161.787 SL 161.687 TP 161.987 pos 312950374 MUSE-MAX-20261223-458. New York open momentum. Open.
- AUDUSD S09 BUY TEST 0.6495 SL 0.6485 TP 0.6515 pos 312950395 MUSE-MAX-20261223-459. New York open momentum M5 RSI67. Open.
- AUDUSD S133 BUY TEST 0.6495 SL 0.6485 TP 0.6515 pos 312950403 MUSE-MAX-20261223-460. BB upper walk M15. Open.
- EURJPY S69 SELL TEST 172.728 SL 172.828 TP 172.528 pos 312950413 MUSE-MAX-20261223-461. H1 RSI39 below 50. Open.
- GBPJPY S71 SELL TEST 206.367 SL 206.467 TP 206.167 pos 312950428 MUSE-MAX-20261223-462. M15 MACD hist negative. Open.
- USDCHF S44 BUY TEST 0.8664 SL 0.8654 TP 0.8684 pos 312950437 MUSE-MAX-20261223-463. London-NY overlap momentum H1 up. Open.
- USDCHF S75 BUY TEST 0.8664 SL 0.8654 TP 0.8684 pos 312950446 MUSE-MAX-20261223-464. ADX trend pullback EMA20 H1 up. Open.
- NZDUSD S133 BUY TEST 0.53737 SL 0.53637 TP 0.53937 pos 312950459 MUSE-MAX-20261223-465. BB upper walk M15. Open.
- NZDUSD S09 BUY TEST 0.53737 SL 0.53637 TP 0.53937 pos 312950465 MUSE-MAX-20261223-466. New York open momentum. Open.
- EURGBP S09 BUY TEST 0.83694 SL 0.83594 TP 0.83894 pos 312950471 MUSE-MAX-20261223-467. New York open momentum. Open.
- EURGBP S75 BUY TEST 0.83694 SL 0.83594 TP 0.83894 pos 312950496 MUSE-MAX-20261223-468. ADX trend pullback EMA20 H1 up. Open.
Per-strategy open (executed sirf, kul 216): S66 17, S23 13, S67 13, S71 12, S73 11, S08 10, S31 10, S59 10, S52 9, S69 9, S27 8, S78 8, S26 8, S70 7, S02 7, S55 6, S76 6, S44 6, S56 5, S111 5, S133 5, S112 5, S09 4, S60 3, S74 3, S10 2, S100 2, S99 2, S75 2, S15 1, S51 1, S102 1, S77 1, S101 1, S126 1, S07 1, S121 1.
Correlation note: EUR/GBP/AUD/NZD/EURGBP/gold par zyada tar oversold/momentum BUY, USDJPY/USDCAD/EURJPY/GBPJPY par SELL/BUY mix — kai pairs par dono taraf purani exposure open hai, max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-23 18:45 PKT — Maximum-trades scan (London/New York, wake 18:41 PKT)
Executed pehle — aaj kul 428 taken (406 pehle + 22 nayi is scan mein -469 se -490), kul 200 open, balance €60,930.56 (demo €60,000 top-up shamil), equity €60,935.72, free margin €59,348.16, login 5944336 demo verify. Scan se pehle 178 open theen, spreads tight the.
Aaj band hui trades (Tuesday carry-over jo aaj band huin woh shamil): 315 closed, 70 win, 234 loss, 11 breakeven/small, net -€200.50 (top-up is net mein shamil nahi).
Breakeven: 2 USDJPY BUY +10 pips se zyada profit par thin, SL entry par move kar diya (TP resend) aur verify kiya: USDJPY S67 BUY 312929394 (SL 161.711), USDJPY S78 BUY 312936214 (SL 161.73).
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (bid 3588.96 / ask 3589.03 order se pehle). 22 nayi TEST trades execute huin (max 2 per pair, anti-exact-duplicate — jo setups pehle se open same pair+strategy+direction par theen un ki jagah agla setup liya), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S69 SELL TEST 1.06754 SL 1.06854 TP 1.06554 pos 312956886 MUSE-MAX-20261223-469. H1 RSI37 below 50. Open.
- EURUSD S77 BUY TEST 1.06754 SL 1.06654 TP 1.06954 pos 312956940 MUSE-MAX-20261223-470. Williams -83 extreme bounce. Open.
- GBPUSD S02 SELL TEST 1.27547 SL 1.27647 TP 1.27347 pos 312956978 MUSE-MAX-20261223-471. M15 close below prev lows. Open.
- GBPUSD S56 BUY TEST 1.27552 SL 1.27452 TP 1.27752 pos 312957005 MUSE-MAX-20261223-472. M5 BB lower tag mean rev. Open.
- USDJPY S08 BUY TEST 161.851 SL 161.751 TP 162.051 pos 312957046 MUSE-MAX-20261223-473. M15 bullish engulfing. Open.
- USDJPY S101 BUY TEST 161.851 SL 161.751 TP 162.051 pos 312957105 MUSE-MAX-20261223-474. M15 marubozu continuation. Open.
- AUDUSD S78 SELL TEST 0.64909 SL 0.65009 TP 0.64709 pos 312957159 MUSE-MAX-20261223-475. M15 BB middle cross down. Open.
- AUDUSD S69 SELL TEST 0.6491 SL 0.6501 TP 0.6471 pos 312957191 MUSE-MAX-20261223-476. H1 RSI46 below 50. Open.
- USDCAD S73 BUY TEST 1.43766 SL 1.43666 TP 1.43966 pos 312957211 MUSE-MAX-20261223-477. M15 stoch cross up. Open.
- USDCAD S101 BUY TEST 1.43766 SL 1.43666 TP 1.43966 pos 312957259 MUSE-MAX-20261223-478. M15 marubozu continuation. Open.
- EURJPY S08 BUY TEST 172.79 SL 172.69 TP 172.99 pos 312957337 MUSE-MAX-20261223-479. M15 bullish engulfing. Open.
- EURJPY S73 BUY TEST 172.79 SL 172.69 TP 172.99 pos 312957381 MUSE-MAX-20261223-480. M15 stoch cross up. Open.
- GBPJPY S73 BUY TEST 206.446 SL 206.346 TP 206.646 pos 312957407 MUSE-MAX-20261223-481. M15 stoch cross up. Open.
- GBPJPY S59 BUY TEST 206.443 SL 206.343 TP 206.643 pos 312957437 MUSE-MAX-20261223-482. M5 momentum 3 up. Open.
- USDCHF S73 SELL TEST 0.86611 SL 0.86711 TP 0.86411 pos 312957461 MUSE-MAX-20261223-483. M15 stoch cross down. Open.
- USDCHF S60 BUY TEST 0.8661 SL 0.8651 TP 0.8681 pos 312957501 MUSE-MAX-20261223-484. M5 pin bar low. Open.
- NZDUSD S59 SELL TEST 0.53702 SL 0.53802 TP 0.53502 pos 312957546 MUSE-MAX-20261223-485. M5 momentum 3 down. Open.
- NZDUSD S60 SELL TEST 0.53703 SL 0.53803 TP 0.53503 pos 312957586 MUSE-MAX-20261223-486. M5 pin bar high. Open.
- EURGBP S08 BUY TEST 0.837 SL 0.836 TP 0.839 pos 312957628 MUSE-MAX-20261223-487. M15 bullish engulfing. Open.
- EURGBP S26 SELL TEST 0.83698 SL 0.83798 TP 0.83498 pos 312957665 MUSE-MAX-20261223-488. H1 EMA20 below 50. Open.
- XAUUSD S73 SELL TEST volume 100, 3589.33 SL 3593.33 TP 3581.33 pos 312957709 MUSE-MAX-20261223-489. M15 stoch cross down gold spot confirm. Open.
- XAUUSD S07 SELL TEST volume 100, 3589.5 SL 3593.5 TP 3581.5 pos 312957739 MUSE-MAX-20261223-490. M15 inside-bar breakout down gold spot confirm. Open.
Per-strategy open (executed sirf, kul 200): S66 12, S73 12, S23 11, S08 11, S71 10, S31 9, S26 9, S69 8, S27 8, S78 8, S59 8, S67 8, S70 7, S52 6, S55 6, S56 6, S44 6, S02 5, S111 5, S133 5, S112 5, S76 5, S60 4, S09 4, S74 3, S10 2, S100 2, S99 2, S77 2, S07 2, S75 2, S101 2, S15 1, S51 1, S102 1, S126 1, S121 1.
Correlation note: USDJPY/EURJPY/GBPJPY/USDCAD par zyada tar momentum/engulfing BUY, AUDUSD/NZDUSD/gold par SELL, EURUSD/GBPUSD/USDCHF/EURGBP par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-23 19:04 PKT — Maximum-trades scan (London/New York, wake 18:57 PKT)
Executed pehle — aaj kul 450 taken (428 pehle + 22 nayi is scan mein -491 se -512), kul 153 open, balance €60,927.52 (demo €60,000 top-up shamil), equity €60,948.28, free margin €59,569.58, login 5944336 demo verify. Scan se pehle 139 open theen, spreads tight the (forex 0.0-1.2 pips, gold $0.13).
Aaj band hui trades (Tuesday carry-over jo aaj band huin woh shamil, 19:02 PKT tak deals se): 384 closed, 91 win, 278 loss, 15 breakeven/small (|net| €0.50 ya kam), net -€203.54 (top-up is net mein shamil nahi).
Breakeven: 30 trades +10 pips (gold +$4) se zyada profit par thin, sab ka SL entry par move kar diya (TP resend) aur verify kiya: USDJPY S59 BUY 312917982 (SL 161.757), USDJPY S66 BUY 312919919 (SL 161.759), USDJPY S60 BUY 312919926 (SL 161.759), EURUSD S23 SELL 312929363 (SL 1.06858), EURUSD S31 SELL 312929373 (SL 1.06859), AUDUSD S23 SELL 312929401 (SL 0.64942), AUDUSD S31 SELL 312929411 (SL 0.6494), EURUSD S08 SELL 312931658 (SL 1.06851), EURUSD S67 SELL 312931671 (SL 1.0685), AUDUSD S67 SELL 312931777 (SL 0.64932), AUDUSD S59 SELL 312931779 (SL 0.64931), EURUSD S78 SELL 312936202 (SL 1.06826), EURJPY S67 SELL 312936227 (SL 172.763), EURJPY S78 SELL 312936231 (SL 172.765), USDJPY S66 BUY 312940694 (SL 161.762), USDCAD S66 BUY 312940717 (SL 1.43731), EURJPY S71 SELL 312940723 (SL 172.766), EURUSD S66 SELL 312946311 (SL 1.06801), EURUSD S71 SELL 312946314 (SL 1.06801), AUDUSD S56 SELL 312946321 (SL 0.64963), EURJPY S73 SELL 312946328 (SL 172.76), EURJPY S27 SELL 312946331 (SL 172.762), EURUSD S26 SELL 312948828 (SL 1.0678), EURUSD S44 SELL 312948830 (SL 1.06779), GBPUSD S23 SELL 312948832 (SL 1.27573), GBPUSD S99 SELL 312948833 (SL 1.27573), AUDUSD S52 SELL 312948842 (SL 0.64949), USDCAD S73 BUY 312957211 (SL 1.43766), USDCAD S101 BUY 312957259 (SL 1.43766), USDJPY S133 BUY 312940698 (SL 161.762). Ek USDJPY S133 amend pehle HTTP 401 par fail hua tha, dobara check karke retry par ho gaya.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (bid 3577.59 / ask 3577.64 pehli gold order se pehle, doosri se pehle bid 3578.44 / ask 3578.48). EURGBP par pehle chune gaye setups pehle se open same pair+strategy+direction par the, is liye wahan aglay setups (S60 SELL, S10 BUY) liye. 22 nayi TEST trades execute huin (max 2 per pair, anti-exact-duplicate), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S111 BUY TEST 1.06655 SL 1.06555 TP 1.06855 pos 312972617 MUSE-MAX-20261223-491. H1 RSI17 extreme fade. Open.
- EURUSD S59 SELL TEST 1.06655 SL 1.06755 TP 1.06455 pos 312972653 MUSE-MAX-20261223-492. M5 momentum 3 down. Open.
- GBPUSD S76 BUY TEST 1.27416 SL 1.27316 TP 1.27616 pos 312972675 MUSE-MAX-20261223-493. H1 CCI-135 extreme bounce. Open.
- GBPUSD S69 SELL TEST 1.27417 SL 1.27517 TP 1.27217 pos 312972712 MUSE-MAX-20261223-494. H1 RSI19 below 50 trend. Open.
- USDJPY S69 BUY TEST 161.877 SL 161.777 TP 162.077 pos 312972758 MUSE-MAX-20261223-495. H1 RSI70 above 50. Open.
- USDJPY S76 SELL TEST 161.879 SL 161.979 TP 161.679 pos 312972807 MUSE-MAX-20261223-496. H1 CCI178 extreme shift back. Open.
- AUDUSD S31 BUY TEST 0.64819 SL 0.64719 TP 0.65019 pos 312972848 MUSE-MAX-20261223-497. M15 BB lower tag mean rev. Open.
- AUDUSD S26 SELL TEST 0.64822 SL 0.64922 TP 0.64622 pos 312972889 MUSE-MAX-20261223-498. M15 EMA20 below 50. Open.
- USDCAD S111 SELL TEST 1.43888 SL 1.43988 TP 1.43688 pos 312972929 MUSE-MAX-20261223-499. H1 RSI85 extreme fade. Open.
- USDCAD S67 BUY TEST 1.4389 SL 1.4379 TP 1.4409 pos 312972968 MUSE-MAX-20261223-500. H1 EMA9 above 21. Open.
- EURJPY S76 BUY TEST 172.653 SL 172.553 TP 172.853 pos 312972996 MUSE-MAX-20261223-501. M15 CCI-112 extreme bounce. Open.
- EURJPY S66 SELL TEST 172.649 SL 172.749 TP 172.449 pos 312973033 MUSE-MAX-20261223-502. M15 EMA9 below 21. Open.
- GBPJPY S71 SELL TEST 206.233 SL 206.333 TP 206.033 pos 312973059 MUSE-MAX-20261223-503. M15 MACD hist flip down. Open.
- GBPJPY S77 BUY TEST 206.241 SL 206.141 TP 206.441 pos 312973086 MUSE-MAX-20261223-504. Williams -92 extreme bounce. Open.
- USDCHF S26 BUY TEST 0.8667 SL 0.8657 TP 0.8687 pos 312973116 MUSE-MAX-20261223-505. H1 EMA20 above 50. Open.
- USDCHF S70 SELL TEST 0.8667 SL 0.8677 TP 0.8647 pos 312973143 MUSE-MAX-20261223-506. H1 RSI69 overbought bounce. Open.
- NZDUSD S74 BUY TEST 0.53679 SL 0.53579 TP 0.53879 pos 312973181 MUSE-MAX-20261223-507. H1 stoch20 oversold bounce. Open.
- NZDUSD S71 SELL TEST 0.53676 SL 0.53776 TP 0.53476 pos 312973212 MUSE-MAX-20261223-508. M15 MACD hist negative. Open.
- XAUUSD S76 BUY TEST volume 100, 3577.95 SL 3573.95 TP 3585.95 pos 312973284 MUSE-MAX-20261223-509. H1 CCI-211 extreme bounce gold spot confirm. Open.
- XAUUSD S69 SELL TEST volume 100, 3578.11 SL 3582.11 TP 3570.11 pos 312973365 MUSE-MAX-20261223-510. H1 RSI37 below 50 gold spot confirm. Open.
- EURGBP S60 SELL TEST 0.8372 SL 0.8382 TP 0.8352 pos 312973737 MUSE-MAX-20261223-511. M5 pin bar high. Open.
- EURGBP S10 BUY TEST 0.83719 SL 0.83619 TP 0.83919 pos 312973910 MUSE-MAX-20261223-512. three strong up candles M15. Open.
Per-strategy open (executed sirf, kul 153): S69 11, S66 10, S71 8, S67 8, S26 8, S78 7, S59 7, S23 6, S31 6, S08 6, S73 6, S76 6, S52 5, S60 5, S44 5, S70 4, S27 4, S02 4, S55 4, S111 4, S133 4, S112 4, S56 3, S09 3, S74 2, S99 2, S77 2, S75 2, S101 2, S15 1, S102 1, S100 1, S07 1, S10 1.
Correlation note: EURUSD/GBPUSD/AUDUSD/EURJPY/GBPJPY/NZDUSD/gold par oversold-fade BUY aur trend/momentum SELL dono taraf, USDJPY/USDCAD/USDCHF par trend BUY aur extreme-fade SELL, EURGBP par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-23 19:15 PKT — Maximum-trades scan (London/New York, wake 19:12 PKT)
Executed pehle — aaj kul 471 taken (450 pehle + 21 nayi is scan mein -513 se -533), kul 171 open, balance €60,930.00 (demo €60,000 top-up shamil), equity €60,945.36, free margin €59,486.03, login 5944336 demo verify. Scan se pehle 150 open theen, spreads tight the (forex 0.0-0.7 pips, gold $0.13).
Aaj band hui trades (Tuesday carry-over jo aaj band huin woh shamil, 19:15 PKT tak deals se): 387 closed, 92 win, 280 loss, 15 breakeven/small (|net| €0.50 ya kam), net -€201.06 (top-up is net mein shamil nahi).
Breakeven: 2 trades +10 pips profit par thin, SL entry par move kar diya (TP resend) aur verify kiya: USDCHF S31 BUY 312936253 (SL 0.86575), GBPUSD S02 SELL 312956978 (SL 1.27547).
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (pehli gold order se pehle bid 3585.38 / ask 3585.43, doosri se pehle bid 3584.94 / ask 3584.99). EURGBP par doosra setup pehle se open same pair+strategy+direction par tha, is liye wahan 1 trade lagi; S02 break entries wrong-side-SL ki wajah se chhod kar aglay setups liye. 21 nayi TEST trades execute huin (max 2 per pair, anti-exact-duplicate), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S73 BUY TEST 1.06672 SL 1.06572 TP 1.06872 pos 312977685 MUSE-MAX-20261223-513. M15 stoch cross up. Open.
- EURUSD S76 BUY TEST 1.06672 SL 1.06572 TP 1.06872 pos 312977687 MUSE-MAX-20261223-514. H1 CCI-150 extreme bounce. Open.
- GBPUSD S08 SELL TEST 1.27446 SL 1.27546 TP 1.27246 pos 312977689 MUSE-MAX-20261223-515. M15 bearish engulfing. Open.
- GBPUSD S74 BUY TEST 1.27447 SL 1.27347 TP 1.27647 pos 312977692 MUSE-MAX-20261223-516. H1 stoch5 oversold bounce. Open.
- USDJPY S73 SELL TEST 161.837 SL 161.937 TP 161.637 pos 312977694 MUSE-MAX-20261223-517. M15 stoch cross down. Open.
- USDJPY S74 SELL TEST 161.837 SL 161.937 TP 161.637 pos 312977695 MUSE-MAX-20261223-518. H1 stoch82 overbought bounce. Open.
- AUDUSD S73 BUY TEST 0.64847 SL 0.64747 TP 0.65047 pos 312977697 MUSE-MAX-20261223-519. M15 stoch cross up. Open.
- AUDUSD S101 SELL TEST 0.64848 SL 0.64948 TP 0.64648 pos 312977698 MUSE-MAX-20261223-520. M15 marubozu continuation. Open.
- USDCAD S60 SELL TEST 1.43864 SL 1.43964 TP 1.43664 pos 312977701 MUSE-MAX-20261223-521. M5 pin bar high. Open.
- USDCAD S76 SELL TEST 1.43864 SL 1.43964 TP 1.43664 pos 312977704 MUSE-MAX-20261223-522. H1 CCI156 extreme shift back. Open.
- EURJPY S60 BUY TEST 172.631 SL 172.531 TP 172.831 pos 312977708 MUSE-MAX-20261223-523. M5 pin bar low. Open.
- EURJPY S74 BUY TEST 172.632 SL 172.532 TP 172.832 pos 312977710 MUSE-MAX-20261223-524. H1 stoch15 oversold bounce. Open.
- GBPJPY S76 BUY TEST 206.249 SL 206.149 TP 206.449 pos 312977713 MUSE-MAX-20261223-525. H1 CCI-110 extreme bounce. Open.
- GBPJPY S74 BUY TEST 206.249 SL 206.149 TP 206.449 pos 312977714 MUSE-MAX-20261223-526. H1 stoch6 oversold bounce. Open.
- USDCHF S74 SELL TEST 0.86689 SL 0.86789 TP 0.86489 pos 312977717 MUSE-MAX-20261223-527. H1 stoch86 overbought bounce. Open.
- USDCHF S77 SELL TEST 0.86689 SL 0.86789 TP 0.86489 pos 312977718 MUSE-MAX-20261223-528. H1 Williams-14 extreme shift back. Open.
- NZDUSD S66 SELL TEST 0.53669 SL 0.53769 TP 0.53469 pos 312977721 MUSE-MAX-20261223-529. M15 EMA9/21 cross down. Open.
- NZDUSD S77 BUY TEST 0.53667 SL 0.53567 TP 0.53867 pos 312977723 MUSE-MAX-20261223-530. H1 Williams-81 extreme bounce. Open.
- EURGBP S52 SELL TEST 0.83698 SL 0.83798 TP 0.83498 pos 312977725 MUSE-MAX-20261223-531. M5 bearish engulfing. Open.
- XAUUSD S73 BUY TEST volume 100, 3585.02 SL 3581.02 TP 3593.02 pos 312977729 MUSE-MAX-20261223-532. M15 stoch cross up gold spot confirm. Open.
- XAUUSD S76 BUY TEST volume 100, 3584.43 SL 3580.43 TP 3592.43 pos 312977738 MUSE-MAX-20261223-533. H1 CCI-147 extreme bounce gold spot confirm. Open.
Per-strategy open (executed sirf, kul 171): S66 11, S69 10, S73 9, S76 9, S71 8, S67 8, S26 8, S78 7, S59 7, S08 7, S60 7, S74 7, S23 6, S52 6, S31 6, S44 5, S70 4, S27 4, S02 4, S55 4, S111 4, S133 4, S112 4, S77 4, S56 3, S09 3, S101 3, S99 2, S75 2, S15 1, S102 1, S100 1, S07 1, S10 1.
Correlation note: EURUSD/EURJPY/GBPJPY/gold par oversold/stoch BUY, USDJPY/USDCAD/USDCHF par SELL, GBPUSD/AUDUSD/NZDUSD par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-23 19:31 PKT — Maximum-trades scan (London/New York, wake 19:27 PKT)
Executed pehle — aaj kul 493 taken (471 pehle + 22 nayi is scan mein -534 se -555), kul 177 open, balance €60,910.05 (demo €60,000 top-up shamil), equity €60,929.45, free margin €59,443.45, login 5944336 demo verify. Scan se pehle 159 open theen, spreads tight the (forex 0.0-1.4 pips, gold $0.13).
Aaj band hui trades (Tuesday carry-over jo aaj band huin woh shamil, 19:31 PKT tak deals se): 403 closed, 92 win, 294 loss, 17 breakeven/small (|net| €0.50 ya kam), net -€221.01 (top-up is net mein shamil nahi).
Breakeven: 1 trade +10 pips se zyada profit par thi, SL entry par move kar diya (TP resend) aur verify kiya: NZDUSD S112 SELL 312944759 (SL 0.53749, +12.7 pips par).
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (pehli gold order se pehle bid 3582.04 / ask 3582.17, doosri se pehle bid 3582.46 / ask 3582.59). Jo setups pehle se open same pair+strategy+direction par theen un ki jagah aglay setups liye (USDJPY/EURJPY/EURGBP par S121/S149/S44 jaisay fresh setups). 22 nayi TEST trades execute huin (max 2 per pair, anti-exact-duplicate), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S74 BUY TEST 1.06676 SL 1.06576 TP 1.06876 pos 312979440 MUSE-MAX-20261223-534. H1 stoch13 oversold bounce. Open.
- EURUSD S08 BUY TEST 1.06677 SL 1.06577 TP 1.06877 pos 312979450 MUSE-MAX-20261223-535. M15 bullish engulfing. Open.
- GBPUSD S23 BUY TEST 1.27416 SL 1.27316 TP 1.27616 pos 312979460 MUSE-MAX-20261223-536. M15 pin bar low rejection. Open.
- GBPUSD S67 SELL TEST 1.27421 SL 1.27521 TP 1.27221 pos 312979468 MUSE-MAX-20261223-537. H1 EMA9 below 21. Open.
- USDJPY S121 SELL TEST 161.866 SL 161.966 TP 161.666 pos 312979478 MUSE-MAX-20261223-538. EMA stretch fade stoch92 CCI182. Open.
- USDJPY S149 BUY TEST 161.871 SL 161.771 TP 162.071 pos 312979485 MUSE-MAX-20261223-539. Correlated USD pairs confirmation up. Open.
- AUDUSD S76 BUY TEST 0.64805 SL 0.64705 TP 0.65005 pos 312979491 MUSE-MAX-20261223-540. H1 CCI-148 extreme bounce. Open.
- AUDUSD S66 SELL TEST 0.64804 SL 0.64904 TP 0.64604 pos 312979497 MUSE-MAX-20261223-541. M15 EMA9 below 21. Open.
- USDCAD S74 SELL TEST 1.43879 SL 1.43979 TP 1.43679 pos 312979505 MUSE-MAX-20261223-542. H1 stoch86 overbought bounce. Open.
- USDCAD S69 BUY TEST 1.43881 SL 1.43781 TP 1.44081 pos 312979511 MUSE-MAX-20261223-543. H1 RSI65 above 50. Open.
- EURJPY S73 BUY TEST 172.685 SL 172.585 TP 172.885 pos 312979518 MUSE-MAX-20261223-544. M15 stoch cross up. Open.
- EURJPY S44 SELL TEST 172.684 SL 172.784 TP 172.484 pos 312979526 MUSE-MAX-20261223-545. London-NY overlap momentum H1 down. Open.
- GBPJPY S60 BUY TEST 206.249 SL 206.149 TP 206.449 pos 312979529 MUSE-MAX-20261223-546. M5 pin bar low. Open.
- GBPJPY S67 SELL TEST 206.243 SL 206.343 TP 206.043 pos 312979532 MUSE-MAX-20261223-547. H1 EMA9 below 21. Open.
- USDCHF S73 BUY TEST 0.86674 SL 0.86574 TP 0.86874 pos 312979536 MUSE-MAX-20261223-548. M15 stoch cross up. Open.
- USDCHF S121 SELL TEST 0.86667 SL 0.86767 TP 0.86467 pos 312979545 MUSE-MAX-20261223-549. EMA stretch fade stoch93 CCI120. Open.
- NZDUSD S52 SELL TEST 0.53629 SL 0.53729 TP 0.53429 pos 312979553 MUSE-MAX-20261223-550. M5 bearish engulfing. Open.
- NZDUSD S76 BUY TEST 0.53636 SL 0.53536 TP 0.53836 pos 312979558 MUSE-MAX-20261223-551. M15 CCI-228 extreme bounce. Open.
- EURGBP S74 SELL TEST 0.83727 SL 0.83827 TP 0.83527 pos 312979565 MUSE-MAX-20261223-552. H1 stoch77 overbought bounce. Open.
- EURGBP S121 SELL TEST 0.83726 SL 0.83826 TP 0.83526 pos 312979571 MUSE-MAX-20261223-553. EMA stretch fade H1 CCI126. Open.
- XAUUSD S76 BUY TEST volume 100, 3582.28 SL 3578.28 TP 3590.28 pos 312979576 MUSE-MAX-20261223-554. H1 CCI-173 extreme bounce gold spot confirm. Open.
- XAUUSD S52 SELL TEST volume 100, 3581.97 SL 3585.97 TP 3573.97 pos 312979582 MUSE-MAX-20261223-555. M5 bearish engulfing gold spot confirm. Open.
Per-strategy open (executed sirf, kul 177): S66 12, S76 11, S69 10, S67 10, S73 10, S74 9, S52 8, S60 8, S23 7, S71 7, S08 7, S26 7, S31 6, S78 6, S59 6, S44 5, S70 4, S27 4, S02 4, S112 4, S77 4, S56 3, S133 3, S111 3, S101 3, S121 3, S55 2, S99 2, S09 2, S75 2, S15 1, S102 1, S100 1, S10 1, S149 1.
Correlation note: EURUSD/GBPUSD/AUDUSD/NZDUSD/gold par oversold-fade BUY aur trend SELL dono taraf, USDJPY/USDCAD/USDCHF par trend BUY aur stretch-fade SELL, EURJPY/GBPJPY/EURGBP par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-23 20:33 PKT — Maximum-trades scan (London/New York, wake 20:26 PKT)
Executed pehle — aaj kul 515 taken (493 pehle + 22 nayi is scan mein -556 se -577), kul 151 open, balance €60,901.85 (demo €60,000 top-up shamil), equity €60,923.87, free margin €59,619.08, login 5944336 demo verify. Scan se pehle 129 open theen, spreads tight the (forex takreeban 0.0-1.1 pips, gold $0.05).
Aaj band hui trades (Tuesday carry-over jo aaj band huin woh shamil, 20:33 PKT tak deals se): 451 closed, 106 win, 328 loss, 17 breakeven/small (|net| €0.50 ya kam), net -€229.21 (top-up is net mein shamil nahi).
Breakeven: 7 trades +10 pips se zyada profit par thin, sab ka SL entry par move kar diya (TP resend) aur verify kiya: EURGBP S52 BUY 312746006 (SL 0.83663), EURGBP S69 BUY 312813378 (SL 0.8366), EURGBP S102 BUY 312820214 (SL 0.83656), EURGBP S56 BUY 312920082 (SL 0.8365), USDCAD S67 BUY 312972968 (SL 1.4389), GBPJPY S71 SELL 312973059 (SL 206.233), USDCAD S69 BUY 312979511 (SL 1.43881).
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (pehli gold order se pehle bid 3581.10 / ask 3581.15, doosri se pehle bid 3580.48 / ask 3580.53). Jo setups pehle se open same pair+strategy+direction par theen un ki jagah aglay setups liye (EURJPY par S100/S09 fresh setups). 22 nayi TEST trades execute huin (max 2 per pair, anti-exact-duplicate), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S70 BUY TEST 1.06684 SL 1.06584 TP 1.06884 pos 313001186 MUSE-MAX-20261223-556. H1 RSI25 oversold bounce. Open.
- EURUSD S77 BUY TEST 1.06686 SL 1.06586 TP 1.06886 pos 313001202 MUSE-MAX-20261223-557. H1 Williams-86 extreme bounce. Open.
- GBPUSD S73 BUY TEST 1.27381 SL 1.27281 TP 1.27581 pos 313001218 MUSE-MAX-20261223-558. M15 stoch cross up 18. Open.
- GBPUSD S70 BUY TEST 1.27381 SL 1.27281 TP 1.27581 pos 313001233 MUSE-MAX-20261223-559. H1 RSI20 oversold bounce. Open.
- USDJPY S60 SELL TEST 161.851 SL 161.951 TP 161.651 pos 313001242 MUSE-MAX-20261223-560. M5 pin bar high. Open.
- USDJPY S59 SELL TEST 161.849 SL 161.949 TP 161.649 pos 313001266 MUSE-MAX-20261223-561. M5 momentum 3 down. Open.
- AUDUSD S73 SELL TEST 0.64877 SL 0.64977 TP 0.64677 pos 313001282 MUSE-MAX-20261223-562. M15 stoch cross down 42. Open.
- AUDUSD S59 BUY TEST 0.64876 SL 0.64776 TP 0.65076 pos 313001295 MUSE-MAX-20261223-563. M5 momentum 3 up. Open.
- USDCAD S73 BUY TEST 1.44005 SL 1.43905 TP 1.44205 pos 313001309 MUSE-MAX-20261223-564. M15 stoch cross up 93. Open.
- USDCAD S70 SELL TEST 1.44005 SL 1.44105 TP 1.43805 pos 313001322 MUSE-MAX-20261223-565. H1 RSI86 overbought bounce. Open.
- EURJPY S100 BUY TEST 172.666 SL 172.566 TP 172.866 pos 313001334 MUSE-MAX-20261223-566. M15 hammer low rejection. Open.
- EURJPY S09 SELL TEST 172.667 SL 172.767 TP 172.467 pos 313001348 MUSE-MAX-20261223-567. NY open momentum H1 down. Open.
- GBPJPY S08 SELL TEST 206.148 SL 206.248 TP 205.948 pos 313001360 MUSE-MAX-20261223-568. M15 bearish engulfing. Open.
- GBPJPY S76 BUY TEST 206.155 SL 206.055 TP 206.355 pos 313001370 MUSE-MAX-20261223-569. H1 CCI-136 extreme bounce. Open.
- USDCHF S71 SELL TEST 0.86653 SL 0.86753 TP 0.86453 pos 313001372 MUSE-MAX-20261223-570. M15 MACD hist flip down. Open.
- USDCHF S60 SELL TEST 0.86652 SL 0.86752 TP 0.86452 pos 313001383 MUSE-MAX-20261223-571. M5 pin bar high. Open.
- NZDUSD S69 SELL TEST 0.53666 SL 0.53766 TP 0.53466 pos 313001398 MUSE-MAX-20261223-572. H1 RSI32 below 50. Open.
- NZDUSD S67 SELL TEST 0.53668 SL 0.53768 TP 0.53468 pos 313001419 MUSE-MAX-20261223-573. H1 EMA9 below 21. Open.
- EURGBP S73 SELL TEST 0.83754 SL 0.83854 TP 0.83554 pos 313001428 MUSE-MAX-20261223-574. M15 stoch cross down 85. Open.
- EURGBP S77 SELL TEST 0.83754 SL 0.83854 TP 0.83554 pos 313001443 MUSE-MAX-20261223-575. H1 Williams-15 extreme shift back. Open.
- XAUUSD S76 BUY TEST volume 100, 3581.29 SL 3577.29 TP 3589.29 pos 313001471 MUSE-MAX-20261223-576. H1 CCI-201 extreme bounce gold spot confirm. Open.
- XAUUSD S74 BUY TEST volume 100, 3580.66 SL 3576.66 TP 3588.66 pos 313001490 MUSE-MAX-20261223-577. H1 stoch20 oversold bounce gold spot confirm. Open.
Per-strategy open (executed sirf, kul 151): S73 11, S69 10, S71 8, S66 8, S60 8, S67 8, S76 8, S59 7, S26 7, S52 6, S70 6, S08 6, S74 6, S78 5, S44 5, S31 4, S77 4, S23 3, S27 3, S56 3, S133 3, S09 3, S121 3, S02 2, S55 2, S112 2, S75 2, S101 2, S102 1, S99 1, S111 1, S10 1, S149 1, S100 1.
Correlation note: EURUSD/GBPUSD/gold par oversold-fade BUY, USDJPY/USDCAD/EURGBP/USDCHF/NZDUSD par zyada tar SELL (USDCAD par momentum BUY bhi), AUDUSD/EURJPY/GBPJPY par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-23 21:01 PKT — Maximum-trades scan (London/New York, wake 20:55 PKT)
Executed pehle — aaj kul 534 taken (515 pehle + 19 nayi is scan mein -578 se -596), kul 151 open, balance €60,881.55 (demo €60,000 top-up shamil), equity €60,915.03, free margin €59,623.66, login 5944336 demo verify. Scan se pehle 133 open theen, spreads tight the (forex 0.1-0.6 pips, gold $0.08).
Aaj band hui trades ka last verified hisaab 20:33 PKT scan par tha: 451 closed, 106 win, 328 loss, 17 breakeven/small, net -€229.21 (top-up shamil nahi). Is scan ke aakhir mein cTrader rate-limit ki wajah se deals dobara check nahi hue, is liye band trades ka naya hisaab aglay scan mein aayega.
Breakeven: 9 trades +10 pips se zyada profit par thin, sab ka SL entry par move kar diya (TP resend) aur verify kiya: USDJPY S26 BUY 312931705 (SL 161.778), USDJPY S133 BUY 312931770 (SL 161.777), USDJPY S71 BUY 312948835 (SL 161.798), USDJPY S73 BUY 312948838 (SL 161.798), USDJPY S44 BUY 312950347 (SL 161.787), USDJPY S09 BUY 312950374 (SL 161.787), EURJPY S76 BUY 312972996 (SL 172.653), EURJPY S60 BUY 312977708 (SL 172.631), EURJPY S74 BUY 312977710 (SL 172.632).
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (bid 3578.99 / ask 3579.02 aur bid 3579.01 / ask 3579.04), lekin gold orders se pehle hi cTrader ne rate-limit laga diya (BLOCKED_PAYLOAD_TYPE / 'You are being rate limited'), is liye EURGBP S31 SELL (-597) aur gold S76 BUY (-598) / S69 SELL (-599) execute nahi hue aur is wake mein dobara try nahi kiye gaye; agla scan -600 se shuru hoga. 19 nayi TEST trades execute huin (max 2 per pair, anti-exact-duplicate; EURGBP par S133 pehle se open tha is liye S96 liya), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000):
- EURUSD S59 BUY TEST 1.06696 SL 1.06596 TP 1.06896 pos 313009057 MUSE-MAX-20261223-578. M5 momentum 3 up. Open.
- EURUSD S71 BUY TEST 1.06698 SL 1.06598 TP 1.06898 pos 313009063 MUSE-MAX-20261223-579. M15 MACD hist flip up. Open.
- GBPUSD S76 BUY TEST 1.27379 SL 1.27279 TP 1.27579 pos 313009072 MUSE-MAX-20261223-580. H1 CCI-159 extreme bounce. Open.
- GBPUSD S26 SELL TEST 1.27376 SL 1.27476 TP 1.27176 pos 313009080 MUSE-MAX-20261223-581. H1 EMA20 below 50. Open.
- USDJPY S67 BUY TEST 161.917 SL 161.817 TP 162.117 pos 313009086 MUSE-MAX-20261223-582. H1 EMA9 above 21. Open.
- USDJPY S74 SELL TEST 161.917 SL 162.017 TP 161.717 pos 313009087 MUSE-MAX-20261223-583. H1 stoch93 overbought bounce. Open.
- AUDUSD S74 BUY TEST 0.64874 SL 0.64774 TP 0.65074 pos 313009091 MUSE-MAX-20261223-584. H1 stoch28 oversold bounce. Open.
- AUDUSD S71 SELL TEST 0.64873 SL 0.64973 TP 0.64673 pos 313009092 MUSE-MAX-20261223-585. M15 MACD hist negative. Open.
- USDCAD S76 SELL TEST 1.43948 SL 1.44048 TP 1.43748 pos 313009104 MUSE-MAX-20261223-586. H1 CCI181 extreme shift back. Open.
- USDCAD S66 BUY TEST 1.43958 SL 1.43858 TP 1.44158 pos 313009113 MUSE-MAX-20261223-587. M15 EMA9 above 21. Open.
- EURJPY S71 BUY TEST 172.757 SL 172.657 TP 172.957 pos 313009124 MUSE-MAX-20261223-588. M15 MACD hist flip up. Open.
- EURJPY S59 BUY TEST 172.759 SL 172.659 TP 172.959 pos 313009134 MUSE-MAX-20261223-589. M5 momentum 3 up. Open.
- GBPJPY S59 BUY TEST 206.233 SL 206.133 TP 206.433 pos 313009144 MUSE-MAX-20261223-590. M5 momentum 3 up. Open.
- GBPJPY S74 BUY TEST 206.232 SL 206.132 TP 206.432 pos 313009154 MUSE-MAX-20261223-591. H1 stoch24 oversold bounce. Open.
- USDCHF S52 SELL TEST 0.86675 SL 0.86775 TP 0.86475 pos 313009163 MUSE-MAX-20261223-592. M5 bearish engulfing. Open.
- USDCHF S08 SELL TEST 0.86675 SL 0.86775 TP 0.86475 pos 313009176 MUSE-MAX-20261223-593. M15 bearish engulfing. Open.
- NZDUSD S08 SELL TEST 0.53644 SL 0.53744 TP 0.53444 pos 313009183 MUSE-MAX-20261223-594. M15 bearish engulfing. Open.
- NZDUSD S26 BUY TEST 0.53645 SL 0.53545 TP 0.53845 pos 313009195 MUSE-MAX-20261223-595. H1 EMA20 above 50. Open.
- EURGBP S96 BUY TEST 0.83763 SL 0.83663 TP 0.83963 pos 313009209 MUSE-MAX-20261223-596. three white soldiers M15 up. Open.
Per-strategy open (executed sirf, kul 151): S59 10, S69 10, S73 10, S76 9, S26 8, S60 8, S66 8, S71 8, S74 8, S08 7, S67 7, S52 6, S70 6, S31 4, S44 4, S77 4, S78 4, S121 3, S133 3, S02 2, S09 2, S101 2, S112 2, S23 2, S27 2, S56 2, S75 2, S10 1, S100 1, S102 1, S111 1, S149 1, S55 1, S96 1, S99 1.
Correlation note: EURUSD/GBPUSD/EURJPY/GBPJPY/EURGBP par zyada tar BUY, USDCHF par SELL, USDJPY/AUDUSD/USDCAD/NZDUSD par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi. Rate-limit ki wajah se is wake mein provider par aur requests nahi bheji gayin.
- GBPJPY S74 BUY TEST 206.232 SL 206.132 TP 206.432 pos 313009154 MUSE-MAX-20261223-591. H1 stoch24 oversold bounce. Open.
- USDCHF S52 SELL TEST 0.86675 SL 0.86775 TP 0.86475 pos 313009163 MUSE-MAX-20261223-592. M5 bearish engulfing. Open.
- USDCHF S08 SELL TEST 0.86675 SL 0.86775 TP 0.86475 pos 313009176 MUSE-MAX-20261223-593. M15 bearish engulfing. Open.
- NZDUSD S08 SELL TEST 0.53644 SL 0.53744 TP 0.53444 pos 313009183 MUSE-MAX-20261223-594. M15 bearish engulfing. Open.
- NZDUSD S26 BUY TEST 0.53645 SL 0.53545 TP 0.53845 pos 313009195 MUSE-MAX-20261223-595. H1 EMA20 above 50. Open.
- EURGBP S96 BUY TEST 0.83763 SL 0.83663 TP 0.83963 pos 313009209 MUSE-MAX-20261223-596. three white soldiers M15 up. Open.
Per-strategy open (executed sirf, kul 151): S59 10, S69 10, S73 10, S76 9, S26 8, S60 8, S66 8, S71 8, S74 8, S08 7, S67 7, S52 6, S70 6, S31 4, S44 4, S77 4, S78 4, S121 3, S133 3, S02 2, S09 2, S101 2, S112 2, S23 2, S27 2, S56 2, S75 2, S10 1, S100 1, S102 1, S111 1, S149 1, S55 1, S96 1, S99 1.
Correlation note: EURUSD/GBPUSD/EURJPY/GBPJPY/EURGBP par zyada tar BUY, USDCHF par SELL, USDJPY/AUDUSD/USDCAD/NZDUSD par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi. Rate-limit ki wajah se is wake mein provider par aur requests nahi bheji gayin.

## 2026-12-23 21:05 PKT — Maximum-trades Evening scan (scheduled 20:55 PKT)
Executed pehle — aaj kul 537 taken (515 pehle + watcher wake 20:55 PKT ki 19 nayi -578 se -596 + is evening scan ki 3 nayi -597 se -599), kul 154 open, balance €60,881.55 (demo €60,000 top-up shamil), equity €60,913.74, free margin €59,588.82, login 5944336 demo verify.
Aaj band hui trades (Tuesday carry-over jo aaj band huin woh shamil, deals se): 470 closed, 106 win, 341 loss, 23 breakeven/small (|net| €0.50 ya kam), net -€249.51 (top-up is net mein shamil nahi).
Note: watcher wake (20:55 PKT) aur ye evening scan parallel chale. Watcher ne -578 se -596 tak 19 trades laga kar 21:01 PKT entry mein journal kar di thin aur breakeven bhi kar diya tha (9 trades), is liye is scan ke unhi clientOrderId walay orders server par dedupe ho gaye — duplicate trade nahi khuli, anti-duplicate kaam kar gaya. Kuch orders cTrader rate-limit (BLOCKED_PAYLOAD_TYPE) se bhi reject hue. Watcher ke rate-limit par rukay hue -597/-598/-599 is evening scan ne execute kar diye, agla scan -600 se shuru hoga.
Breakeven: is scan mein koi naya amend nahi hua — +10 pips wali trades ka SL watcher pehle hi entry par move kar chuka tha, baaki koi trade +10 pips (gold +$4) par nahi thi jis ka SL entry par na ho.
11 pairs H4/H1/M15/M5 scan hue, spreads tight the (forex 0.0-1.1 pips, gold $0.05-$0.07). Gold cTrader spot par confirm hua (pehli gold order se pehle bid 3579.13 / ask 3579.18, doosri se pehle bid 3579.01 / ask 3579.05). 3 nayi TEST trades execute huin, sab fills aur SL/TP units get_positions se verify hue (EURGBP SL10/TP20 pips units 100/200, gold SL $4/TP $8 units 400000/800000):
- EURGBP S111 SELL TEST 0.01 lot, entry 0.83761, SL 0.83861, TP 0.83561, position 313009412, MUSE-MAX-20261223-597. Wajah: H1 RSI72 extreme fade. Result: open.
- XAUUSD S76 BUY TEST volume 100 (1 oz), entry 3579.07, SL 3575.07, TP 3587.07, position 313009424, MUSE-MAX-20261223-598. Wajah: H1 CCI-194 extreme bounce, gold spot confirm. Result: open.
- XAUUSD S73 SELL TEST volume 100 (1 oz), entry 3578.93, SL 3582.93, TP 3570.93, position 313009467, MUSE-MAX-20261223-599. Wajah: M15 stoch cross down 29, gold spot confirm. Result: open.
Per-strategy open (executed sirf, kul 154): S73 11, S69 10, S59 10, S76 10, S71 8, S66 8, S60 8, S26 8, S74 8, S67 7, S08 7, S52 6, S70 6, S31 4, S78 4, S44 4, S77 4, S133 3, S121 3, S27 2, S02 2, S56 2, S23 2, S112 2, S09 2, S75 2, S101 2, S111 2, S102 1, S99 1, S55 1, S10 1, S149 1, S100 1, S96 1.
Correlation note: EURGBP par SELL fade aur gold par BUY+SELL dono taraf exposure open hai, baaki pairs par bhi dono taraf purani exposure hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-23 21:47 PKT — Maximum-trades scan (London/New York, wake 21:39 PKT)
Executed pehle — aaj kul 559 taken (537 pehle + 22 nayi is scan mein -600 se -621), kul 146 open, balance €60,878.75 (demo €60,000 top-up shamil), equity €60,902.14, free margin €59,571.78, login 5944336 demo verify. Scan se pehle 124 open theen, spreads tight the (forex 0.0-0.6 pips, gold $0.03).
Aaj band hui trades (Tuesday carry-over jo aaj band huin woh shamil, deals se): 500 closed, 113 win, 356 loss, 31 breakeven/small (|net| €0.50 ya kam), net -€252.31 (top-up is net mein shamil nahi).
Breakeven: 9 trades +10 pips se zyada profit par theen, SL entry par move kar diya (TP resend) aur verify kiya: AUDUSD S31 312972848, AUDUSD S73 312977697, AUDUSD S76 312979491, EURJPY S73 312979518, GBPUSD S73 313001218, GBPUSD S70 313001233, EURJPY S100 313001334, GBPUSD S76 313009072, GBPJPY S59 313009144.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (pehli gold order se pehle bid 3587.05 / ask 3587.14, doosri se pehle bid 3587.09 / ask 3587.17). Jo setups pehle se open same pair+strategy+direction par theen woh skip huin (anti-exact-duplicate). 22 nayi TEST trades execute huin (max 2 per pair), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S60 SELL TEST 0.01 lot, entry 1.06726, SL 1.06826, TP 1.06526, position 313013753, MUSE-MAX-20261223-600. Wajah: M5 pin bar high. Result: open.
- EURUSD S07 BUY TEST 0.01 lot, entry 1.06726, SL 1.06626, TP 1.06926, position 313013810, MUSE-MAX-20261223-601. Wajah: M15 inside bar break up. Result: open.
- GBPUSD S71 BUY TEST 0.01 lot, entry 1.27481, SL 1.27381, TP 1.27681, position 313013826, MUSE-MAX-20261223-602. Wajah: M15 MACD cross up. Result: open.
- GBPUSD S74 BUY TEST 0.01 lot, entry 1.27479, SL 1.27379, TP 1.27679, position 313013839, MUSE-MAX-20261223-603. Wajah: H1 stoch12 oversold bounce. Result: open.
- USDJPY S73 SELL TEST 0.01 lot, entry 161.899, SL 161.999, TP 161.699, position 313013847, MUSE-MAX-20261223-604. Wajah: M15 stoch cross down 78. Result: open.
- USDJPY S08 SELL TEST 0.01 lot, entry 161.900, SL 162.000, TP 161.700, position 313013853, MUSE-MAX-20261223-605. Wajah: M15 bearish engulfing. Result: open.
- AUDUSD S71 BUY TEST 0.01 lot, entry 0.64964, SL 0.64864, TP 0.65164, position 313013866, MUSE-MAX-20261223-606. Wajah: M15 MACD cross up. Result: open.
- AUDUSD S77 SELL TEST 0.01 lot, entry 0.64963, SL 0.65063, TP 0.64763, position 313013872, MUSE-MAX-20261223-607. Wajah: M15 Williams-19 extreme shift back. Result: open.
- USDCAD S71 SELL TEST 0.01 lot, entry 1.43720, SL 1.43820, TP 1.43520, position 313013878, MUSE-MAX-20261223-608. Wajah: M15 MACD cross down. Result: open.
- USDCAD S76 SELL TEST 0.01 lot, entry 1.43734, SL 1.43834, TP 1.43534, position 313013903, MUSE-MAX-20261223-609. Wajah: H1 CCI178 extreme shift back. Result: open.
- EURJPY S66 BUY TEST 0.01 lot, entry 172.768, SL 172.668, TP 172.968, position 313013915, MUSE-MAX-20261223-610. Wajah: M15 EMA9/21 cross up. Result: open.
- EURJPY S01 SELL TEST 0.01 lot, entry 172.765, SL 172.865, TP 172.565, position 313013923, MUSE-MAX-20261223-611. Wajah: M15 sweep high close back inside. Result: open.
- GBPJPY S71 BUY TEST 0.01 lot, entry 206.377, SL 206.277, TP 206.577, position 313013927, MUSE-MAX-20261223-612. Wajah: M15 MACD cross up. Result: open.
- GBPJPY S76 BUY TEST 0.01 lot, entry 206.375, SL 206.275, TP 206.575, position 313013933, MUSE-MAX-20261223-613. Wajah: H1 CCI-127 extreme bounce. Result: open.
- USDCHF S73 SELL TEST 0.01 lot, entry 0.86644, SL 0.86744, TP 0.86444, position 313013939, MUSE-MAX-20261223-614. Wajah: H1 stoch cross down 77. Result: open.
- USDCHF S76 SELL TEST 0.01 lot, entry 0.86645, SL 0.86745, TP 0.86445, position 313013946, MUSE-MAX-20261223-615. Wajah: H1 CCI101 extreme shift back. Result: open.
- NZDUSD S73 BUY TEST 0.01 lot, entry 0.53679, SL 0.53579, TP 0.53879, position 313013956, MUSE-MAX-20261223-616. Wajah: H1 stoch cross up 14. Result: open.
- NZDUSD S29 SELL TEST 0.01 lot, entry 0.53677, SL 0.53777, TP 0.53477, position 313013963, MUSE-MAX-20261223-617. Wajah: H4 MACD hist flip down. Result: open.
- EURGBP S23 SELL TEST 0.01 lot, entry 0.83713, SL 0.83813, TP 0.83513, position 313013965, MUSE-MAX-20261223-618. Wajah: M15 pin bar high rejection. Result: open.
- EURGBP S100 BUY TEST 0.01 lot, entry 0.83714, SL 0.83614, TP 0.83914, position 313013968, MUSE-MAX-20261223-619. Wajah: M15 hammer low rejection. Result: open.
- XAUUSD S08 BUY TEST volume 100 (1 oz), entry 3587.07, SL 3583.07, TP 3595.07, position 313013975, MUSE-MAX-20261223-620. Wajah: M15 bullish engulfing gold spot confirm. Result: open.
- XAUUSD S76 BUY TEST volume 100 (1 oz), entry 3587.30, SL 3583.30, TP 3595.30, position 313013985, MUSE-MAX-20261223-621. Wajah: H1 CCI-197 extreme bounce gold spot confirm. Result: open.
Per-strategy open (executed sirf, kul 146): S71 11, S76 11, S73 11, S08 9, S60 8, S69 7, S66 7, S59 7, S74 7, S52 5, S70 5, S26 5, S77 5, S78 4, S67 4, S44 4, S31 3, S133 3, S121 3, S27 2, S02 2, S23 2, S112 2, S09 2, S75 2, S111 2, S100 2, S102 1, S56 1, S99 1, S55 1, S101 1, S10 1, S149 1, S96 1, S07 1, S01 1, S29 1.
Correlation note: GBPUSD/GBPJPY/gold par BUY, USDJPY/USDCAD/USDCHF par SELL, EURUSD/AUDUSD/EURJPY/NZDUSD/EURGBP par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-23 21:58 PKT — Evening report (maximum-trades, executed sirf)
Executed pehle — aaj kul 559 taken, aaj band hui 500 trades
(Tuesday carry-over jo aaj band huin woh shamil): 113 won,
356 lost, 31 breakeven/small (|net| €0.50 ya kam), net
-€252.31. Kul 146 open hain. Balance €60,878.75 (demo
€60,000 top-up shamil), equity €60,910.64, free margin
€59,580.28, login 5944336 demo verify, session active.
Top-up alag kar ke: Tuesday cutover balance €1,133.98 tha,
€60,000 top-up ke baad hisaab €61,133.98 banta hai, ab
balance €60,878.75 hai, yani trading net takreeban -€255.23
cutover se. Nominal R hisaab (TP +2R, SL -1R, breakeven 0)
takreeban -130R hai; EUR net is se zyada negative hai kyun
ke gold ka risk forex se takreeban 4 guna hai, kuch pairs
(EURGBP/USDCHF) ki pip value zyada hai, Sydney reopen par
spread ki wajah se kuch SL se aage fill hue, aur commission/
swap bhi hai.
Is report run mein koi nayi trade nahi khuli. Breakeven
check: koi open trade +10 pips (gold +$4) se zyada profit
par nahi thi jis ka SL pehle se entry par na ho, is liye
koi amend nahi hua. Open 146 trades ke SL/TP verify hue:
sab par SL/TP mojood hai, forex SL 10 pips ya breakeven
(entry par), TP 20 pips, JPY pairs SL 0.100/TP 0.200, gold
SL $4/TP $8 — koi unit ghalti nahi mili.
Aaj ki har executed trade upar walay scans mein strategy/
pair/direction/entry/SL/TP/TEST ke saath journal ho chuki
hai (MUSE-MAX-20261223-01 se -621 tak clientOrderId, jin
mein margin/market-closed/rate-limit rejects bhi logged
hain; filled taken 559 hain). Sab trades TEST mark hain.
Band trades ki wajahain: (1) Sydney reopen (03:00 PKT) par
spread 7-34 pips tak gaya, 10-pip SL spread ke andar par
gaya, 26 trades ek saath SL par band huin — ye spread loss
tha, strategy ka saaf test nahi. (2) Gold sab se bara loss:
50 closed, 10 won, 37 lost, 3 breakeven/small, net -€74.87,
kyun ke gold SL $4 ka risk forex se bara hai aur din bhar
dono taraf gold trades stack hoti rahin. (3) EURGBP 23
closed mein 0 won, 23 lost, net -€33.13 aur ab bhi 33
EURGBP trades open hain — pair range mein phansa raha, TP
20 pips door raha aur SL baar baar hit hua. USDCHF 37
closed, 3 won, 33 lost, net -€37.51. (4) Indicator/
mean-reversion families (S66 EMA cross, S23 pin bar, S69
RSI50 cross, S55 RSI bounce, S59 momentum, S73 stoch) din
bhar har scan mein dobara fire hoti rahin, ek hi move par
kai pairs mein stacking hui, reversal par sab ek saath SL
par gayin. Jeet ki wajah: jo trades level/extreme se
direction ke saath chalin woh TP (+2R) tak gayin, khaas tor
par USDCAD (61 closed, 19 won, net -€5.35), EURJPY (52
closed, 15 won, net -€8.47) aur GBPUSD/EURUSD ke kuch
oversold-fade BUY; breakeven rule ne 31 trades ko bara loss
banne se bachaya.
Per-pair band hisaab aaj: XAUUSD 50 closed 10W/37L/3BE net
-€74.87; USDCHF 37 closed 3W/33L/1BE net -€37.51; EURGBP
23 closed 0W/23L net -€33.13; AUDUSD 49 closed 5W/38L/6BE
net -€30.64; GBPJPY 52 closed 13W/35L/4BE net -€14.72;
NZDUSD 37 closed 9W/25L/3BE net -€12.79; GBPUSD 56 closed
17W/37L/2BE net -€12.37; EURUSD 45 closed 13W/32L net
-€11.75; USDJPY 38 closed 9W/29L net -€10.71; EURJPY 52
closed 15W/30L/7BE net -€8.47; USDCAD 61 closed 19W/37L/5BE
net -€5.35.
Per-strategy band hisaab aaj (executed sirf, net ke hisaab
se best se worst; 2 trades ki strategy journal se confirm
nahi ho sakin, UNKNOWN mein hain):
- S07: closed 7, W2 L5 BE0, net €5.45
- S76: closed 18, W5 L12 BE1, net €5.08
- S145: closed 2, W1 L1 BE0, net €3.66
- S99: closed 2, W2 L0 BE0, net €3.55
- S60: closed 10, W3 L7 BE0, net €3.32
- S96: closed 1, W1 L0 BE0, net €1.58
- S101: closed 3, W1 L2 BE0, net €-0.56
- S08: closed 30, W11 L19 BE0, net €-0.65
- S01: closed 4, W1 L3 BE0, net €-1.01
- S121: closed 1, W0 L1 BE0, net €-1.04
- S53: closed 5, W2 L3 BE0, net €-1.08
- S58: closed 6, W3 L3 BE0, net €-1.78
- S78: closed 7, W2 L4 BE1, net €-1.82
- S133: closed 2, W0 L2 BE0, net €-2.01
- S77: closed 3, W0 L3 BE0, net €-2.44
- S44: closed 3, W0 L3 BE0, net €-2.66
- S27: closed 10, W4 L5 BE1, net €-2.68
- S09: closed 3, W0 L3 BE0, net €-2.68
- UNKNOWN: closed 2, W0 L2 BE0, net €-2.82
- S126: closed 2, W0 L2 BE0, net €-2.86
- S112: closed 4, W0 L4 BE0, net €-3.29
- S100: closed 3, W0 L3 BE0, net €-3.52
- S115: closed 3, W0 L3 BE0, net €-3.62
- S51: closed 5, W1 L4 BE0, net €-3.76
- S10: closed 7, W2 L5 BE0, net €-3.83
- S134: closed 1, W0 L1 BE0, net €-3.91
- S146: closed 1, W0 L1 BE0, net €-4.04
- S111: closed 9, W1 L7 BE1, net €-5.35
- S15: closed 7, W1 L3 BE3, net €-5.46
- S02: closed 16, W4 L11 BE1, net €-5.51
- S71: closed 22, W6 L14 BE2, net €-6.14
- S56: closed 10, W1 L8 BE1, net €-7.62
- S26: closed 8, W0 L8 BE0, net €-7.93
- S74: closed 11, W2 L8 BE1, net €-8.18
- S31: closed 36, W9 L25 BE2, net €-8.89
- S70: closed 22, W6 L16 BE0, net €-10.22
- S52: closed 23, W7 L14 BE2, net €-13.17
- S67: closed 18, W4 L10 BE4, net €-13.61
- S73: closed 21, W3 L17 BE1, net €-13.63
- S59: closed 28, W5 L21 BE2, net €-17.75
- S55: closed 21, W1 L19 BE1, net €-23.01
- S69: closed 32, W5 L22 BE5, net €-24.04
- S23: closed 39, W10 L27 BE2, net €-24.52
- S66: closed 32, W7 L25 BE0, net €-27.86
Per-strategy open abhi (kul 146): S71 11, S76 11, S73 11,
S08 9, S60 8, S69 7, S66 7, S59 7, S74 7, S52 5, S70 5,
S26 5, S77 5, S78 4, S67 4, S44 4, S31 3, S133 3, S121 3,
S27 2, S02 2, S23 2, S112 2, S09 2, S75 2, S111 2, S100 2,
S102 1, S56 1, S99 1, S55 1, S101 1, S10 1, S149 1, S96 1,
S07 1, S01 1, S29 1.
Lesson of the day: maximum-trades mode mein volume to bohat
mila (559 taken ek din mein), lekin win rate 113/500
(22.6%) 1:2 R:R ke breakeven (33.3%) se bohat neeche hai,
is liye net negative hai. Sab se baray loss engines
strategy se zyada execution hain: Sydney/Asia wide spread
par 10-pip SL, gold ka bara risk size, EURGBP jaisay slow
pair par 20-pip TP, aur ek hi indicator signal ka har
15 minute dobara fire ho kar stacking. Spread guard ki
proposal (spread 3 pips se zyada ho to entry na lo) subah
di gayi thi, Muhammad ka jawab abhi nahi aaya, is liye
system waisa hi chal raha hai jaisa unhon ne set kiya tha
— koi rule change nahi kiya gaya. Kal bhi maximum-trades
mode waisa hi chalega jab tak Muhammad koi change approve
na karen; 25 Dec ko holiday thin market/spread par khaas
note rakha jayega, holiday mode nahi lagaya jayega.

## 2026-12-23 22:02 PKT — Maximum-trades scan (London/New York, wake 21:55 PKT)
Executed pehle — aaj kul 581 taken (559 pehle + 22 nayi is scan mein -622 se -643), kul 168 open, balance €60,878.75 (demo €60,000 top-up shamil), equity €60,910.93, free margin €59,421.92, login 5944336 demo verify. Scan se pehle 146 open theen, spreads tight the (forex takreeban 0.0-1.4 pips, gold $0.03-$0.09).
Aaj band hui trades (Tuesday carry-over jo aaj band huin woh shamil, 21:47 PKT verified hisaab, is scan se pehle open count wohi 146 raha): 500 closed, 113 win, 356 loss, 31 breakeven/small (|net| €0.50 ya kam), net -€252.31 (top-up is net mein shamil nahi).
Breakeven: koi trade +10 pips (gold +$4) profit par nahi thi jis ka SL entry par na ho, is liye koi amend nahi hua.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (pehli gold order se pehle bid 3594.26 / ask 3594.35, doosri se pehle bid 3593.89 / ask 3593.98). Jo setups pehle se open same pair+strategy+direction par theen woh skip huin (anti-exact-duplicate). 22 nayi TEST trades execute huin (max 2 per pair), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S100 BUY TEST 0.01 lot, entry 1.06723, SL 1.06623, TP 1.06923, position 313016786, MUSE-MAX-20261223-622. Wajah: M15 hammer low rejection. Result: open.
- EURUSD S67 SELL TEST 0.01 lot, entry 1.06721, SL 1.06821, TP 1.06521, position 313016807, MUSE-MAX-20261223-623. Wajah: H1 EMA9 below 21 RSI38. Result: open.
- GBPUSD S29 SELL TEST 0.01 lot, entry 1.27463, SL 1.27563, TP 1.27263, position 313016822, MUSE-MAX-20261223-624. Wajah: H4 MACD hist flip down. Result: open.
- GBPUSD S78 SELL TEST 0.01 lot, entry 1.27463, SL 1.27563, TP 1.27263, position 313016834, MUSE-MAX-20261223-625. Wajah: M15 BB middle cross down. Result: open.
- USDJPY S52 SELL TEST 0.01 lot, entry 161.892, SL 161.992, TP 161.692, position 313016851, MUSE-MAX-20261223-626. Wajah: M5 bearish engulfing. Result: open.
- USDJPY S77 SELL TEST 0.01 lot, entry 161.891, SL 161.991, TP 161.691, position 313016859, MUSE-MAX-20261223-627. Wajah: H1 Williams-15 extreme shift back. Result: open.
- AUDUSD S73 SELL TEST 0.01 lot, entry 0.64945, SL 0.65045, TP 0.64745, position 313016873, MUSE-MAX-20261223-628. Wajah: M15 stoch cross down 74. Result: open.
- AUDUSD S67 SELL TEST 0.01 lot, entry 0.64946, SL 0.65046, TP 0.64746, position 313016885, MUSE-MAX-20261223-629. Wajah: H1 EMA9 below 21 RSI51. Result: open.
- USDCAD S29 BUY TEST 0.01 lot, entry 1.43781, SL 1.43681, TP 1.43981, position 313016904, MUSE-MAX-20261223-630. Wajah: H4 MACD hist flip up. Result: open.
- USDCAD S69 SELL TEST 0.01 lot, entry 1.4378, SL 1.4388, TP 1.4358, position 313016919, MUSE-MAX-20261223-631. Wajah: H4 RSI50 cross down. Result: open.
- EURJPY S07 SELL TEST 0.01 lot, entry 172.753, SL 172.853, TP 172.553, position 313016935, MUSE-MAX-20261223-632. Wajah: M15 inside bar break down. Result: open.
- EURJPY S27 BUY TEST 0.01 lot, entry 172.757, SL 172.657, TP 172.957, position 313016950, MUSE-MAX-20261223-633. Wajah: EMA pullback shift up M15. Result: open.
- GBPJPY S73 SELL TEST 0.01 lot, entry 206.303, SL 206.403, TP 206.103, position 313016963, MUSE-MAX-20261223-634. Wajah: M15 stoch cross down 73. Result: open.
- GBPJPY S67 SELL TEST 0.01 lot, entry 206.302, SL 206.402, TP 206.102, position 313016979, MUSE-MAX-20261223-635. Wajah: H1 EMA9 below 21 RSI46. Result: open.
- USDCHF S29 BUY TEST 0.01 lot, entry 0.86652, SL 0.86552, TP 0.86852, position 313016993, MUSE-MAX-20261223-636. Wajah: H4 MACD hist flip up. Result: open.
- USDCHF S23 SELL TEST 0.01 lot, entry 0.86647, SL 0.86747, TP 0.86447, position 313017017, MUSE-MAX-20261223-637. Wajah: M15 pin bar high rejection. Result: open.
- NZDUSD S78 SELL TEST 0.01 lot, entry 0.5367, SL 0.5377, TP 0.5347, position 313017037, MUSE-MAX-20261223-638. Wajah: M15 BB middle cross down. Result: open.
- NZDUSD S73 SELL TEST 0.01 lot, entry 0.53671, SL 0.53771, TP 0.53471, position 313017058, MUSE-MAX-20261223-639. Wajah: M15 stoch cross down 42. Result: open.
- EURGBP S71 SELL TEST 0.01 lot, entry 0.83728, SL 0.83828, TP 0.83528, position 313017103, MUSE-MAX-20261223-640. Wajah: M15 MACD hist flip down. Result: open.
- EURGBP S77 BUY TEST 0.01 lot, entry 0.83731, SL 0.83631, TP 0.83931, position 313017184, MUSE-MAX-20261223-641. Wajah: M5 Williams-80 extreme bounce. Result: open.
- XAUUSD S78 BUY TEST volume 100 (1 oz), entry 3593.76, SL 3589.76, TP 3601.76, position 313017250, MUSE-MAX-20261223-642. Wajah: M15 BB middle cross up gold spot confirm. Result: open.
- XAUUSD S96 BUY TEST volume 100 (1 oz), entry 3593.69, SL 3589.69, TP 3601.69, position 313017307, MUSE-MAX-20261223-643. Wajah: three white soldiers M15 up gold spot confirm. Result: open.
Per-strategy open (executed sirf, kul 168): S73 14, S71 12, S76 11, S08 9, S69 8, S60 8, S66 7, S78 7, S59 7, S67 7, S74 7, S77 7, S52 6, S70 5, S26 5, S44 4, S29 4, S31 3, S27 3, S23 3, S133 3, S121 3, S100 3, S02 2, S112 2, S09 2, S75 2, S111 2, S96 2, S07 2, S102 1, S56 1, S99 1, S55 1, S101 1, S10 1, S149 1, S01 1.
Correlation note: GBPUSD/USDJPY/AUDUSD/GBPJPY/NZDUSD par SELL, gold par BUY, EURUSD/USDCAD/EURJPY/USDCHF/EURGBP par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-23 22:15 PKT — Maximum-trades scan (New York, wake 22:10 PKT)
Executed pehle — aaj kul 602 taken (581 pehle + 21 nayi is scan mein -644 se -664), kul 185 open, balance €60,892.17 (demo €60,000 top-up shamil), equity €60,927.66, free margin €59,372.05, login 5944336 demo verify. Scan se pehle 164 open theen (pichli scan ke 168 se 4 band huin, balance €60,878.75 se €60,892.17 ho gaya), spreads tight the (forex takreeban 0.0-1.5 pips, gold $0.10).
Aaj band hui trades ka last verified hisaab (21:47 PKT, Tuesday carry-over shamil): 500 closed, 113 win, 356 loss, 31 breakeven/small, net -€252.31 (top-up shamil nahi); us ke baad band honay wali trades aglay hisaab mein shamil hongi.
Breakeven: 4 trades +10 pips (gold +$4) par theen, SL entry par move hua — AUDUSD S59 position 313001295 entry 0.64876, AUDUSD S74 position 313009091 entry 0.64874, XAUUSD S78 position 313017250 entry 3593.76, XAUUSD S96 position 313017307 entry 3593.69.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (pehli gold order se pehle bid 3599.70 / ask 3599.80, doosri se pehle bid 3599.52 / ask 3599.61). Jo setups pehle se open same pair+strategy+direction par theen woh skip huin (anti-exact-duplicate); USDCHF par sirf 1 fresh setup mila, baaki pairs par 2, 2. 21 nayi TEST trades execute huin (max 2 per pair), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S23 BUY TEST 0.01 lot, entry 1.06719, SL 1.06619, TP 1.06919, position 313018791, MUSE-MAX-20261223-644. Wajah: H1 pin bar low RSI38. Result: open.
- EURUSD S73 SELL TEST 0.01 lot, entry 1.06718, SL 1.06818, TP 1.06518, position 313018795, MUSE-MAX-20261223-645. Wajah: H1 stoch cross down 24. Result: open.
- GBPUSD S73 SELL TEST 0.01 lot, entry 1.27433, SL 1.27533, TP 1.27233, position 313018798, MUSE-MAX-20261223-646. Wajah: H1 stoch cross down 21. Result: open.
- GBPUSD S59 SELL TEST 0.01 lot, entry 1.27435, SL 1.27535, TP 1.27235, position 313018801, MUSE-MAX-20261223-647. Wajah: M5 momentum 3 down. Result: open.
- USDJPY S23 SELL TEST 0.01 lot, entry 161.888, SL 161.988, TP 161.688, position 313018804, MUSE-MAX-20261223-648. Wajah: M15 pin bar high rejection. Result: open.
- USDJPY S96 SELL TEST 0.01 lot, entry 161.886, SL 161.986, TP 161.686, position 313018813, MUSE-MAX-20261223-649. Wajah: three black crows M15 down. Result: open.
- AUDUSD S29 BUY TEST 0.01 lot, entry 0.64977, SL 0.64877, TP 0.65177, position 313018816, MUSE-MAX-20261223-650. Wajah: H4 MACD hist flip up. Result: open.
- AUDUSD S08 BUY TEST 0.01 lot, entry 0.64977, SL 0.64877, TP 0.65177, position 313018817, MUSE-MAX-20261223-651. Wajah: M15 bullish engulfing. Result: open.
- USDCAD S66 SELL TEST 0.01 lot, entry 1.43715, SL 1.43815, TP 1.43515, position 313018820, MUSE-MAX-20261223-652. Wajah: M15 EMA9/21 cross down. Result: open.
- USDCAD S08 SELL TEST 0.01 lot, entry 1.43723, SL 1.43823, TP 1.43523, position 313018825, MUSE-MAX-20261223-653. Wajah: M15 bearish engulfing. Result: open.
- EURJPY S52 BUY TEST 0.01 lot, entry 172.766, SL 172.666, TP 172.966, position 313018827, MUSE-MAX-20261223-654. Wajah: M5 bullish engulfing. Result: open.
- EURJPY S73 SELL TEST 0.01 lot, entry 172.764, SL 172.864, TP 172.564, position 313018829, MUSE-MAX-20261223-655. Wajah: H1 stoch cross down 49. Result: open.
- GBPJPY S52 BUY TEST 0.01 lot, entry 206.298, SL 206.198, TP 206.498, position 313018834, MUSE-MAX-20261223-656. Wajah: M5 bullish engulfing. Result: open.
- GBPJPY S78 SELL TEST 0.01 lot, entry 206.281, SL 206.381, TP 206.081, position 313018838, MUSE-MAX-20261223-657. Wajah: M15 BB middle cross down. Result: open.
- USDCHF S59 SELL TEST 0.01 lot, entry 0.8663, SL 0.8673, TP 0.8643, position 313018862, MUSE-MAX-20261223-658. Wajah: M5 momentum 3 down. Result: open.
- NZDUSD S08 BUY TEST 0.01 lot, entry 0.53689, SL 0.53589, TP 0.53889, position 313018873, MUSE-MAX-20261223-659. Wajah: M15 bullish engulfing. Result: open.
- NZDUSD S78 BUY TEST 0.01 lot, entry 0.53689, SL 0.53589, TP 0.53889, position 313018882, MUSE-MAX-20261223-660. Wajah: M15 BB middle cross up. Result: open.
- EURGBP S29 BUY TEST 0.01 lot, entry 0.83749, SL 0.83649, TP 0.83949, position 313018885, MUSE-MAX-20261223-661. Wajah: H4 MACD hist flip up. Result: open.
- EURGBP S56 SELL TEST 0.01 lot, entry 0.83749, SL 0.83849, TP 0.83549, position 313018892, MUSE-MAX-20261223-662. Wajah: M5 BB upper tag RSI56. Result: open.
- XAUUSD S29 BUY TEST volume 100 (1 oz), entry 3599.72, SL 3595.72, TP 3607.72, position 313018910, MUSE-MAX-20261223-663. Wajah: H4 MACD hist flip up gold spot confirm. Result: open.
- XAUUSD S52 BUY TEST volume 100 (1 oz), entry 3599.69, SL 3595.69, TP 3607.69, position 313018918, MUSE-MAX-20261223-664. Wajah: M5 bullish engulfing gold spot confirm. Result: open.
Per-strategy open (executed sirf, kul 185): S73 17, S71 11, S08 11, S52 9, S78 9, S59 9, S76 9, S69 8, S66 8, S60 8, S67 7, S74 7, S77 7, S29 7, S70 5, S23 5, S26 5, S44 4, S31 3, S27 3, S133 3, S121 3, S100 3, S96 3, S02 2, S56 2, S112 2, S09 2, S75 2, S111 2, S07 2, S102 1, S99 1, S55 1, S101 1, S10 1, S149 1, S01 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-23 22:32 PKT — Maximum-trades scan (New York, wake 22:25 PKT)
Executed pehle — aaj kul 624 taken (602 pehle + 22 nayi is scan mein -665 se -686), kul 200 open, balance €60,905.32 (demo €60,000 top-up shamil), equity €60,929.22, free margin €59,234.15, login 5944336 demo verify. Scan se pehle 181 open theen (pichli scan ke 185 se 4 band huin), scan ke doran mazeed 3 band huin, spreads tight the (forex takreeban 0.0-1.6 pips, gold $0.05-$0.09).
Aaj band hui trades ka last verified hisaab (21:47 PKT, Tuesday carry-over shamil): 500 closed, 113 win, 356 loss, 31 breakeven/small, net -€252.31 (top-up shamil nahi); us ke baad band honay wali trades aglay hisaab mein shamil hongi.
Breakeven: 1 trade +10 pips par thi, SL entry par move hua — USDCAD S69 position 313016919 entry 1.4378 (TP 1.4358 waisa hi raha).
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (pehli gold order se pehle bid 3601.99 / ask 3602.04, doosri se pehle bid 3601.77 / ask 3601.82). Jo setups pehle se open same pair+strategy+direction par theen woh skip huin (anti-exact-duplicate). 22 nayi TEST trades execute huin (max 2 per pair), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S29 SELL TEST 0.01 lot, entry 1.06731, SL 1.06831, TP 1.06531, position 313020778, MUSE-MAX-20261223-665. Wajah: H4 MACD hist flip down. Result: open.
- EURUSD S27 BUY TEST 0.01 lot, entry 1.06731, SL 1.06631, TP 1.06931, position 313020789, MUSE-MAX-20261223-666. Wajah: M5 EMA pullback shift up. Result: open.
- GBPUSD S31 BUY TEST 0.01 lot, entry 1.2745, SL 1.2735, TP 1.2765, position 313020791, MUSE-MAX-20261223-667. Wajah: H4 BB lower mean rev RSI40. Result: open.
- GBPUSD S69 SELL TEST 0.01 lot, entry 1.27449, SL 1.27549, TP 1.27249, position 313020803, MUSE-MAX-20261223-668. Wajah: H4 RSI50 cross down. Result: open.
- USDJPY S29 SELL TEST 0.01 lot, entry 161.816, SL 161.916, TP 161.616, position 313020806, MUSE-MAX-20261223-669. Wajah: M15 MACD hist flip down. Result: open.
- USDJPY S55 BUY TEST 0.01 lot, entry 161.816, SL 161.716, TP 162.016, position 313020808, MUSE-MAX-20261223-670. Wajah: M5 RSI20 oversold bounce. Result: open.
- AUDUSD S29 SELL TEST 0.01 lot, entry 0.6497, SL 0.6507, TP 0.6477, position 313020811, MUSE-MAX-20261223-671. Wajah: H4 MACD hist flip down. Result: open.
- AUDUSD S126 BUY TEST 0.01 lot, entry 0.64969, SL 0.64869, TP 0.65169, position 313020815, MUSE-MAX-20261223-672. Wajah: prev hour high break. Result: open.
- USDCAD S73 SELL TEST 0.01 lot, entry 1.43675, SL 1.43775, TP 1.43475, position 313020818, MUSE-MAX-20261223-673. Wajah: M15 stoch cross down 9. Result: open.
- USDCAD S121 BUY TEST 0.01 lot, entry 1.43675, SL 1.43575, TP 1.43875, position 313020819, MUSE-MAX-20261223-674. Wajah: M5 EMA stretch fade. Result: open.
- EURJPY S23 BUY TEST 0.01 lot, entry 172.712, SL 172.612, TP 172.912, position 313020822, MUSE-MAX-20261223-675. Wajah: M15 pin bar low rejection. Result: open.
- EURJPY S69 SELL TEST 0.01 lot, entry 172.71, SL 172.81, TP 172.51, position 313020824, MUSE-MAX-20261223-676. Wajah: H4 RSI50 cross down. Result: open.
- GBPJPY S60 SELL TEST 0.01 lot, entry 206.217, SL 206.317, TP 206.017, position 313020826, MUSE-MAX-20261223-677. Wajah: M5 pin bar high rejection. Result: open.
- GBPJPY S77 BUY TEST 0.01 lot, entry 206.233, SL 206.133, TP 206.433, position 313020836, MUSE-MAX-20261223-678. Wajah: M5 Williams-85 extreme bounce. Result: open.
- USDCHF S27 SELL TEST 0.01 lot, entry 0.86608, SL 0.86708, TP 0.86408, position 313020845, MUSE-MAX-20261223-679. Wajah: M5 EMA pullback shift down. Result: open.
- USDCHF S138 SELL TEST 0.01 lot, entry 0.86608, SL 0.86708, TP 0.86408, position 313020849, MUSE-MAX-20261223-680. Wajah: NR7 break down. Result: open.
- NZDUSD S26 SELL TEST 0.01 lot, entry 0.53693, SL 0.53793, TP 0.53493, position 313020855, MUSE-MAX-20261223-681. Wajah: H1 EMA20/50 cross down. Result: open.
- NZDUSD S126 BUY TEST 0.01 lot, entry 0.53693, SL 0.53593, TP 0.53893, position 313020861, MUSE-MAX-20261223-682. Wajah: prev hour high break. Result: open.
- EURGBP S29 SELL TEST 0.01 lot, entry 0.83744, SL 0.83844, TP 0.83544, position 313020871, MUSE-MAX-20261223-683. Wajah: M15 MACD hist flip down. Result: open.
- EURGBP S101 SELL TEST 0.01 lot, entry 0.83745, SL 0.83845, TP 0.83545, position 313020875, MUSE-MAX-20261223-684. Wajah: M5 marubozu down. Result: open.
- XAUUSD S78 BUY TEST volume 100 (1 oz), entry 3601.91, SL 3597.91, TP 3609.91, position 313020878, MUSE-MAX-20261223-685. Wajah: M15 BB middle cross up gold spot confirm. Result: open.
- XAUUSD S101 BUY TEST volume 100 (1 oz), entry 3601.83, SL 3597.83, TP 3609.83, position 313020900, MUSE-MAX-20261223-686. Wajah: M15 marubozu up gold spot confirm. Result: open.
Per-strategy open (executed sirf, kul 200): S73 17, S08 11, S71 10, S69 10, S29 10, S52 9, S78 9, S60 9, S76 9, S66 8, S59 8, S77 8, S74 7, S67 6, S23 6, S26 6, S70 5, S27 5, S31 4, S44 4, S121 4, S133 3, S101 3, S100 3, S02 2, S56 2, S112 2, S55 2, S09 2, S75 2, S111 2, S96 2, S07 2, S126 2, S102 1, S99 1, S10 1, S149 1, S01 1, S138 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-23 22:48 PKT — Maximum-trades scan (New York, wake 22:41 PKT)
Executed pehle — aaj kul 644 taken (624 pehle + 20 nayi is scan mein -687 se -706), kul 160 open, balance €60,941.98 (demo €60,000 top-up shamil), equity €60,968.24, free margin €59,453.55, login 5944336 demo verify. Scan shuru par 156 open theen, execution se pehle band honay ke baad 141 reh gayin, spreads tight the (forex takreeban 0.0-1.7 pips, gold $0.07-$0.10).
Aaj band hui trades ka last verified hisaab (21:47 PKT, Tuesday carry-over shamil): 500 closed, 113 win, 356 loss, 31 breakeven/small, net -€252.31 (top-up shamil nahi); us ke baad band honay wali trades aglay hisaab mein shamil hongi.
Breakeven: 6 trades +10 pips (gold +$4) par theen, SL entry par move hua — AUDUSD S52 position 312898683 entry 0.64892, AUDUSD S02 position 312898685 entry 0.64892, XAUUSD S29 position 313018910 entry 3599.72, XAUUSD S52 position 313018918 entry 3599.69, XAUUSD S78 position 313020878 entry 3601.91, XAUUSD S101 position 313020900 entry 3601.83.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (pehli gold order se pehle bid 3610.72 / ask 3610.82, doosri se pehle bid 3610.63 / ask 3610.72). Jo setups pehle se open same pair+strategy+direction par theen woh skip huin (anti-exact-duplicate); EURUSD aur EURGBP par sirf 1, 1 fresh setup mila, baaki pairs par 2, 2. USDJPY aur XAUUSD par prev-hour break level se bohat door (20 pips / $20 se zyada) tha, is liye woh break entry nahi li gayi, us ki jagah agla fresh setup liya gaya. 20 nayi TEST trades execute huin (max 2 per pair), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S78 BUY TEST 0.01 lot, entry 1.06775, SL 1.06675, TP 1.06975, position 313022365, MUSE-MAX-20261223-687. Wajah: M15 price above BB middle. Result: open.
- GBPUSD S138 BUY TEST 0.01 lot, entry 1.27531, SL 1.27431, TP 1.27731, position 313022373, MUSE-MAX-20261223-688. Wajah: NR7 break up. Result: open.
- GBPUSD S66 SELL TEST 0.01 lot, entry 1.27521, SL 1.27621, TP 1.27321, position 313022383, MUSE-MAX-20261223-689. Wajah: M15 EMA9 below 21. Result: open.
- USDJPY S66 SELL TEST 0.01 lot, entry 161.65, SL 161.75, TP 161.45, position 313022390, MUSE-MAX-20261223-690. Wajah: M15 EMA9/21 cross down. Result: open.
- USDJPY S121 BUY TEST 0.01 lot, entry 161.651, SL 161.551, TP 161.851, position 313022394, MUSE-MAX-20261223-691. Wajah: M15 EMA stretch fade. Result: open.
- AUDUSD S101 BUY TEST 0.01 lot, entry 0.65028, SL 0.64928, TP 0.65228, position 313022396, MUSE-MAX-20261223-692. Wajah: M15 marubozu up. Result: open.
- AUDUSD S121 SELL TEST 0.01 lot, entry 0.65027, SL 0.65127, TP 0.64827, position 313022398, MUSE-MAX-20261223-693. Wajah: M15 EMA stretch fade. Result: open.
- USDCAD S126 SELL TEST 0.01 lot, entry 1.43605, SL 1.43705, TP 1.43405, position 313022400, MUSE-MAX-20261223-694. Wajah: prev hour low break. Result: open.
- USDCAD S96 SELL TEST 0.01 lot, entry 1.43604, SL 1.43704, TP 1.43404, position 313022402, MUSE-MAX-20261223-695. Wajah: three black crows M15 down. Result: open.
- EURJPY S66 SELL TEST 0.01 lot, entry 172.614, SL 172.714, TP 172.414, position 313022405, MUSE-MAX-20261223-696. Wajah: M15 EMA9/21 cross down. Result: open.
- EURJPY S71 SELL TEST 0.01 lot, entry 172.613, SL 172.713, TP 172.413, position 313022408, MUSE-MAX-20261223-697. Wajah: M15 MACD cross down. Result: open.
- GBPJPY S126 SELL TEST 0.01 lot, entry 206.114, SL 206.214, TP 205.914, position 313022409, MUSE-MAX-20261223-698. Wajah: prev hour low break. Result: open.
- GBPJPY S31 BUY TEST 0.01 lot, entry 206.12, SL 206.02, TP 206.32, position 313022412, MUSE-MAX-20261223-699. Wajah: H4 BB lower mean rev RSI42. Result: open.
- USDCHF S126 SELL TEST 0.01 lot, entry 0.86569, SL 0.86669, TP 0.86369, position 313022415, MUSE-MAX-20261223-700. Wajah: prev hour low break. Result: open.
- USDCHF S101 SELL TEST 0.01 lot, entry 0.86569, SL 0.86669, TP 0.86369, position 313022418, MUSE-MAX-20261223-701. Wajah: M15 marubozu down. Result: open.
- NZDUSD S66 BUY TEST 0.01 lot, entry 0.53741, SL 0.53641, TP 0.53941, position 313022434, MUSE-MAX-20261223-702. Wajah: M15 EMA9/21 cross up. Result: open.
- NZDUSD S59 BUY TEST 0.01 lot, entry 0.53741, SL 0.53641, TP 0.53941, position 313022436, MUSE-MAX-20261223-703. Wajah: M5 momentum 3 up. Result: open.
- EURGBP S23 BUY TEST 0.01 lot, entry 0.8374, SL 0.8364, TP 0.8394, position 313022439, MUSE-MAX-20261223-704. Wajah: M15 pin bar low rejection. Result: open.
- XAUUSD S96 BUY TEST volume 100 (1 oz), entry 3610.88, SL 3606.88, TP 3618.88, position 313022443, MUSE-MAX-20261223-705. Wajah: three white soldiers M15 up. Result: open.
- XAUUSD S121 SELL TEST volume 100 (1 oz), entry 3609.97, SL 3613.97, TP 3601.97, position 313022446, MUSE-MAX-20261223-706. Wajah: M15 EMA stretch fade. Result: open.
Per-strategy open (executed sirf, kul 160): S73 12, S71 10, S66 9, S29 8, S69 7, S78 7, S59 7, S08 7, S60 6, S76 6, S74 6, S77 6, S121 6, S70 5, S67 5, S23 5, S126 5, S52 4, S27 4, S31 3, S26 3, S96 3, S101 3, S02 2, S56 2, S112 2, S44 2, S75 2, S111 2, S100 2, S138 2, S102 1, S133 1, S99 1, S55 1, S09 1, S10 1, S07 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-23 23:28 PKT — Maximum-trades scan (New York, wake 23:21 PKT)
Executed pehle — aaj kul 665 taken (644 pehle + 21 nayi is scan mein -707 se -727), kul 175 open, balance €60,941.66 (demo €60,000 top-up shamil), equity €60,964.62, free margin €59,390.65, login 5944336 demo verify. Scan shuru par 154 open theen, spreads tight the (forex takreeban 0.0-1.1 pips, gold $0.03-$0.13).
Aaj band hui trades ka last verified hisaab (21:47 PKT, Tuesday carry-over shamil): 500 closed, 113 win, 356 loss, 31 breakeven/small, net -€252.31 (top-up shamil nahi); us ke baad band honay wali trades aglay hisaab mein shamil hongi.
Breakeven: 10 trades +10 pips par theen, SL entry par move hua — USDCHF S74 position 312977717 entry 0.86689, USDCHF S77 position 312977718 entry 0.86689, NZDUSD S76 position 312979558 entry 0.53636, USDCHF S52 position 313009163 entry 0.86675, USDCHF S08 position 313009176 entry 0.86675, USDCAD S71 position 313013878 entry 1.4372, USDCAD S76 position 313013903 entry 1.43734, USDCAD S66 position 313018820 entry 1.43715, USDCAD S08 position 313018825 entry 1.43723, GBPJPY S31 position 313022412 entry 206.12.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (pehli gold order se pehle bid 3604.48 / ask 3604.54, doosri se pehle bid 3604.65 / ask 3604.78). Jo setups pehle se open same pair+strategy+direction par theen woh skip huin (anti-exact-duplicate); EURGBP par sirf 1 fresh setup mila, baaki pairs par 2, 2. 21 nayi TEST trades execute huin (max 2 per pair), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S53 BUY TEST 0.01 lot, entry 1.06752, SL 1.06652, TP 1.06952, position 313026985, MUSE-MAX-20261223-707. Wajah: M5 inside bar break up. Result: open.
- EURUSD S66 BUY TEST 0.01 lot, entry 1.06752, SL 1.06652, TP 1.06952, position 313026989, MUSE-MAX-20261223-708. Wajah: M15 EMA9 above 21. Result: open.
- GBPUSD S08 BUY TEST 0.01 lot, entry 1.27518, SL 1.27418, TP 1.27718, position 313026994, MUSE-MAX-20261223-709. Wajah: M15 bullish engulfing. Result: open.
- GBPUSD S73 SELL TEST 0.01 lot, entry 1.27516, SL 1.27616, TP 1.27316, position 313026998, MUSE-MAX-20261223-710. Wajah: M15 stoch cross down 93. Result: open.
- USDJPY S52 BUY TEST 0.01 lot, entry 161.749, SL 161.649, TP 161.949, position 313026999, MUSE-MAX-20261223-711. Wajah: M5 bullish engulfing. Result: open.
- USDJPY S08 SELL TEST 0.01 lot, entry 161.75, SL 161.85, TP 161.55, position 313027002, MUSE-MAX-20261223-712. Wajah: H4 bearish engulfing. Result: open.
- AUDUSD S60 BUY TEST 0.01 lot, entry 0.65004, SL 0.64904, TP 0.65204, position 313027004, MUSE-MAX-20261223-713. Wajah: M5 pin bar low rejection. Result: open.
- AUDUSD S76 SELL TEST 0.01 lot, entry 0.65003, SL 0.65103, TP 0.64803, position 313027005, MUSE-MAX-20261223-714. Wajah: M15 CCI extreme 105 shift back. Result: open.
- USDCAD S29 BUY TEST 0.01 lot, entry 1.43608, SL 1.43508, TP 1.43808, position 313027007, MUSE-MAX-20261223-715. Wajah: H4 MACD hist flip up. Result: open.
- USDCAD S76 BUY TEST 0.01 lot, entry 1.43608, SL 1.43508, TP 1.43808, position 313027011, MUSE-MAX-20261223-716. Wajah: M15 CCI extreme -108 shift back. Result: open.
- EURJPY S52 BUY TEST 0.01 lot, entry 172.669, SL 172.569, TP 172.869, position 313027016, MUSE-MAX-20261223-717. Wajah: M5 bullish engulfing. Result: open.
- EURJPY S73 BUY TEST 0.01 lot, entry 172.669, SL 172.569, TP 172.869, position 313027023, MUSE-MAX-20261223-718. Wajah: M15 stoch cross up 50. Result: open.
- GBPJPY S52 BUY TEST 0.01 lot, entry 206.237, SL 206.137, TP 206.437, position 313027026, MUSE-MAX-20261223-719. Wajah: M5 bullish engulfing. Result: open.
- GBPJPY S08 SELL TEST 0.01 lot, entry 206.231, SL 206.331, TP 206.031, position 313027028, MUSE-MAX-20261223-720. Wajah: H1 bearish engulfing. Result: open.
- USDCHF S73 BUY TEST 0.01 lot, entry 0.86576, SL 0.86476, TP 0.86776, position 313027029, MUSE-MAX-20261223-721. Wajah: M15 stoch cross up 10. Result: open.
- USDCHF S77 BUY TEST 0.01 lot, entry 0.86576, SL 0.86476, TP 0.86776, position 313027037, MUSE-MAX-20261223-722. Wajah: M5 Williams-81 extreme bounce. Result: open.
- NZDUSD S53 SELL TEST 0.01 lot, entry 0.53734, SL 0.53834, TP 0.53534, position 313027038, MUSE-MAX-20261223-723. Wajah: M5 inside bar break down. Result: open.
- NZDUSD S77 SELL TEST 0.01 lot, entry 0.53734, SL 0.53834, TP 0.53534, position 313027039, MUSE-MAX-20261223-724. Wajah: H1 Williams-16 extreme shift back. Result: open.
- EURGBP S78 SELL TEST 0.01 lot, entry 0.83721, SL 0.83821, TP 0.83521, position 313027041, MUSE-MAX-20261223-725. Wajah: M15 price below BB middle. Result: open.
- XAUUSD S08 SELL TEST volume 100 (1 oz), entry 3604.37, SL 3608.37, TP 3596.37, position 313027057, MUSE-MAX-20261223-726. Wajah: M15 bearish engulfing. Result: open.
- XAUUSD S126 BUY TEST volume 100 (1 oz), entry 3604.82, SL 3600.82, TP 3612.82, position 313027070, MUSE-MAX-20261223-727. Wajah: prev hour high break. Result: open.
Per-strategy open (executed sirf, kul 175): S73 14, S08 11, S71 10, S66 9, S29 9, S78 8, S76 8, S77 8, S52 7, S69 7, S60 7, S59 6, S74 6, S70 5, S67 5, S23 5, S121 5, S126 5, S27 4, S31 3, S26 3, S101 3, S02 2, S56 2, S112 2, S44 2, S75 2, S111 2, S96 2, S100 2, S138 2, S53 2, S102 1, S133 1, S99 1, S55 1, S09 1, S10 1, S07 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-24 07:34 PKT — Maximum-trades scan (Sydney/Tokyo, wake 07:27 PKT)
Executed pehle — aaj kul 22 taken (22 nayi is scan mein -01 se -22), kul 72 open, balance €60,882.15 (demo €60,000 top-up shamil), equity €60,896.95, free margin €60,377.25, login 5944336 demo verify. Scan se pehle 50 open theen (Wednesday ke 175 open se raat bhar bohat si band huin), spreads tight the (forex takreeban 0.0-1.3 pips, gold $0.18 tak).
Aaj band hui trades ka last verified hisaab (Wednesday 21:47 PKT, Tuesday carry-over shamil): 500 closed, 113 win, 356 loss, 31 breakeven/small, net -€252.31 (top-up shamil nahi); us ke baad band honay wali trades aglay hisaab mein shamil hongi.
Breakeven: 18 trades +10 pips par theen, SL entry par move hua — NZDUSD S70 position 312897130 entry 0.53681, NZDUSD S31 position 312897132 entry 0.53681, NZDUSD S23 position 312930547 entry 0.53679, NZDUSD S69 position 312930597 entry 0.53679, NZDUSD S60 position 312931826 entry 0.53682, NZDUSD S74 position 312973181 entry 0.53679, AUDUSD S71 position 313013866 entry 0.64964, NZDUSD S73 position 313013956 entry 0.53679, AUDUSD S29 position 313018816 entry 0.64977, AUDUSD S08 position 313018817 entry 0.64977, NZDUSD S08 position 313018873 entry 0.53689, NZDUSD S78 position 313018882 entry 0.53689, AUDUSD S126 position 313020815 entry 0.64969, NZDUSD S126 position 313020861 entry 0.53693, EURUSD S78 position 313022365 entry 1.06775, EURUSD S53 position 313026985 entry 1.06752, EURUSD S66 position 313026989 entry 1.06752, AUDUSD S60 position 313027004 entry 0.65004.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (pehli gold order se pehle bid 3623.08 / ask 3623.20, doosri se pehle bid 3622.70 / ask 3622.82). Jo setups pehle se open same pair+strategy+direction par theen woh skip huin (anti-exact-duplicate). 22 nayi TEST trades execute huin (max 2 per pair), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S52 SELL TEST 0.01 lot, entry 1.06904, SL 1.07004, TP 1.06704, position 313073475, MUSE-MAX-20261224-01. Wajah: M5 bearish engulfing. Result: open.
- EURUSD S126 BUY TEST 0.01 lot, entry 1.06906, SL 1.06806, TP 1.07106, position 313073493, MUSE-MAX-20261224-02. Wajah: prev hour high break. Result: open.
- GBPUSD S52 SELL TEST 0.01 lot, entry 1.27733, SL 1.27833, TP 1.27533, position 313073506, MUSE-MAX-20261224-03. Wajah: M5 bearish engulfing. Result: open.
- GBPUSD S126 BUY TEST 0.01 lot, entry 1.27733, SL 1.27633, TP 1.27933, position 313073519, MUSE-MAX-20261224-04. Wajah: prev hour high break. Result: open.
- USDJPY S08 SELL TEST 0.01 lot, entry 161.774, SL 161.874, TP 161.574, position 313073537, MUSE-MAX-20261224-05. Wajah: H1 bearish engulfing. Result: open.
- USDJPY S23 SELL TEST 0.01 lot, entry 161.773, SL 161.873, TP 161.573, position 313073553, MUSE-MAX-20261224-06. Wajah: H4 pin bar high rejection. Result: open.
- AUDUSD S23 SELL TEST 0.01 lot, entry 0.6511, SL 0.6521, TP 0.6491, position 313073560, MUSE-MAX-20261224-07. Wajah: M15 pin bar high rejection. Result: open.
- AUDUSD S77 SELL TEST 0.01 lot, entry 0.65108, SL 0.65208, TP 0.64908, position 313073568, MUSE-MAX-20261224-08. Wajah: M5 Williams-12 extreme shift back. Result: open.
- USDCAD S23 BUY TEST 0.01 lot, entry 1.43552, SL 1.43452, TP 1.43752, position 313073576, MUSE-MAX-20261224-09. Wajah: M15 pin bar low rejection. Result: open.
- USDCAD S55 BUY TEST 0.01 lot, entry 1.43553, SL 1.43453, TP 1.43753, position 313073591, MUSE-MAX-20261224-10. Wajah: M5 RSI24 oversold bounce. Result: open.
- EURJPY S126 BUY TEST 0.01 lot, entry 172.923, SL 172.823, TP 173.123, position 313073606, MUSE-MAX-20261224-11. Wajah: prev hour high break. Result: open.
- EURJPY S127 BUY TEST 0.01 lot, entry 172.923, SL 172.823, TP 173.123, position 313073619, MUSE-MAX-20261224-12. Wajah: prev 4H high break. Result: open.
- GBPJPY S126 BUY TEST 0.01 lot, entry 206.596, SL 206.496, TP 206.796, position 313073636, MUSE-MAX-20261224-13. Wajah: prev hour high break. Result: open.
- GBPJPY S127 BUY TEST 0.01 lot, entry 206.597, SL 206.497, TP 206.797, position 313073649, MUSE-MAX-20261224-14. Wajah: prev 4H high break. Result: open.
- USDCHF S52 BUY TEST 0.01 lot, entry 0.86398, SL 0.86298, TP 0.86598, position 313073675, MUSE-MAX-20261224-15. Wajah: M5 bullish engulfing. Result: open.
- USDCHF S23 SELL TEST 0.01 lot, entry 0.86398, SL 0.86498, TP 0.86198, position 313073697, MUSE-MAX-20261224-16. Wajah: H4 pin bar high rejection. Result: open.
- NZDUSD S29 BUY TEST 0.01 lot, entry 0.53825, SL 0.53725, TP 0.54025, position 313073710, MUSE-MAX-20261224-17. Wajah: H4 MACD hist flip up. Result: open.
- NZDUSD S74 SELL TEST 0.01 lot, entry 0.53824, SL 0.53924, TP 0.53624, position 313073714, MUSE-MAX-20261224-18. Wajah: H1 stoch97 overbought bounce. Result: open.
- EURGBP S67 SELL TEST 0.01 lot, entry 0.83694, SL 0.83794, TP 0.83494, position 313073724, MUSE-MAX-20261224-19. Wajah: H1 EMA9/21 cross down. Result: open.
- EURGBP S23 BUY TEST 0.01 lot, entry 0.83695, SL 0.83595, TP 0.83895, position 313073731, MUSE-MAX-20261224-20. Wajah: M15 pin bar low rejection. Result: open.
- XAUUSD S08 BUY TEST volume 100 (1 oz), entry 3622.85, SL 3618.85, TP 3630.85, position 313073749, MUSE-MAX-20261224-21. Wajah: H1 bullish engulfing. Result: open.
- XAUUSD S23 BUY TEST volume 100 (1 oz), entry 3622.34, SL 3618.34, TP 3630.34, position 313073768, MUSE-MAX-20261224-22. Wajah: H4 pin bar low rejection. Result: open.
Per-strategy open (executed sirf, kul 72): S23 8, S126 6, S78 4, S08 4, S52 4, S71 3, S66 3, S60 3, S73 3, S74 3, S29 3, S70 2, S59 2, S55 2, S67 2, S77 2, S101 2, S127 2, S31 1, S27 1, S69 1, S02 1, S112 1, S99 1, S76 1, S26 1, S09 1, S75 1, S121 1, S111 1, S56 1, S53 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## Christmas close-out faisla — Thu 2026-12-24 08:31 PKT (Muhammad tap)
Muhammad ne tap kiya: aaj raat market band honay se pehle sab open positions band kar do, weekend flat rakho. Ye one-time exception hai, holiday mode nahi, maximum-trades rules mein koi permanent change nahi.
- Aaj Thu 24 Dec 22:00 PKT se pehle system maximum-trades mode mein waisa hi chalega.
- Thu 24 Dec 22:00 PKT: nayi entries band, one-time close-out job sab open positions band kar ke account flat verify karega. 23:15 PKT verify/retry job backstop hai (gold takreeban 23:45 PKT band hota hai).
- Fri 25 Dec market poora din band, weekend bhi koi entry nahi. Watcher window mein silent, fixed scans sirf reporting/management.
- Mon 28 Dec subah takreeban 04:00 PKT exception khud khatam, system maximum-trades mode mein bilkul waisa hi dobara chalega.
Exception watcher script+prompt, saaray 6 saved scans, DAILY-SYSTEM aur RULEBOOK mein laga kar read-back verify kiya gaya.

## 2026-12-24 08:32 PKT — Maximum-trades scan (Sydney/Tokyo, wake 08:26 PKT)
Executed pehle — aaj kul 44 taken (22 pehle + 22 nayi is scan mein -23 se -44), kul 91 open, balance €60,899.08 (demo €60,000 top-up shamil), equity €60,919.71, free margin €60,206.00, login 5944336 demo verify. Scan shuru par 70 open theen, execution se pehle 69 reh gayin, spreads tight the (forex takreeban 0.0-0.8 pips, gold $0.06-$0.16). Christmas Eve hai — thin market ho sakta hai, system waisa hi chala, koi holiday mode nahi.
Aaj band hui trades ka last verified hisaab (Wednesday 21:47 PKT, Tuesday carry-over shamil): 500 closed, 113 win, 356 loss, 31 breakeven/small, net -€252.31 (top-up shamil nahi); us ke baad band honay wali trades aglay hisaab mein shamil hongi.
Breakeven: 6 trades ka SL entry par move hua — AUDUSD S101 position 313022396 entry 0.65028, NZDUSD S66 position 313022434 entry 0.53741, NZDUSD S59 position 313022436 entry 0.53741 (ye teen +10 pips par theen), aur USDJPY S52 position 313026999 entry 161.749, USDCHF S52 position 313073675 entry 0.86398, NZDUSD S29 position 313073710 entry 0.53825. Galti note: pehli check mein spot prices ko request order samjha gaya jabke woh symbolId order mein aayi theen, is liye aakhri teen ka breakeven +10 pips se pehle ho gaya (SL entry par hai, nuqsan lock nahi hua, sirf jaldi protection lagi). Mapping fix karke dobara check hua, mazeed koi breakeven banta nahi tha.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (pehli gold order se pehle bid 3631.66 / ask 3631.72, doosri se pehle bid 3631.81 / ask 3631.87). Jo setups pehle se open same pair+strategy+direction par theen woh skip huin (anti-exact-duplicate). 22 nayi TEST trades execute huin (max 2 per pair), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S29 BUY TEST 0.01 lot, entry 1.06864, SL 1.06764, TP 1.07064, position 313098180, MUSE-MAX-20261224-23. Wajah: H4 MACD hist flip up. Result: open.
- EURUSD S71 BUY TEST 0.01 lot, entry 1.06864, SL 1.06764, TP 1.07064, position 313098206, MUSE-MAX-20261224-24. Wajah: H4 MACD cross up. Result: open.
- GBPUSD S29 BUY TEST 0.01 lot, entry 1.27721, SL 1.27621, TP 1.27921, position 313098238, MUSE-MAX-20261224-25. Wajah: H4 MACD hist flip up. Result: open.
- GBPUSD S53 BUY TEST 0.01 lot, entry 1.27721, SL 1.27621, TP 1.27921, position 313098256, MUSE-MAX-20261224-26. Wajah: M5 inside bar break up. Result: open.
- USDJPY S08 BUY TEST 0.01 lot, entry 161.787, SL 161.687, TP 161.987, position 313098271, MUSE-MAX-20261224-27. Wajah: M15 bullish engulfing. Result: open.
- USDJPY S69 SELL TEST 0.01 lot, entry 161.787, SL 161.887, TP 161.587, position 313098294, MUSE-MAX-20261224-28. Wajah: H1 RSI50 cross down 49. Result: open.
- AUDUSD S134 BUY TEST 0.01 lot, entry 0.65159, SL 0.65059, TP 0.65359, position 313098322, MUSE-MAX-20261224-29. Wajah: H1 Donchian20 break up. Result: open.
- AUDUSD S23 BUY TEST 0.01 lot, entry 0.65157, SL 0.65057, TP 0.65357, position 313098352, MUSE-MAX-20261224-30. Wajah: H1 pin bar low rejection. Result: open.
- USDCAD S73 BUY TEST 0.01 lot, entry 1.43553, SL 1.43453, TP 1.43753, position 313098380, MUSE-MAX-20261224-31. Wajah: H1 stoch cross up 11. Result: open.
- USDCAD S74 BUY TEST 0.01 lot, entry 1.43553, SL 1.43453, TP 1.43753, position 313098409, MUSE-MAX-20261224-32. Wajah: H1 stoch11 oversold bounce. Result: open.
- EURJPY S67 BUY TEST 0.01 lot, entry 172.877, SL 172.777, TP 173.077, position 313098438, MUSE-MAX-20261224-33. Wajah: H1 EMA9/21 cross up. Result: open.
- EURJPY S53 BUY TEST 0.01 lot, entry 172.879, SL 172.779, TP 173.079, position 313098463, MUSE-MAX-20261224-34. Wajah: M5 inside bar break up. Result: open.
- GBPJPY S67 BUY TEST 0.01 lot, entry 206.6, SL 206.5, TP 206.8, position 313098486, MUSE-MAX-20261224-35. Wajah: H1 EMA9/21 cross up. Result: open.
- GBPJPY S69 BUY TEST 0.01 lot, entry 206.601, SL 206.501, TP 206.801, position 313098506, MUSE-MAX-20261224-36. Wajah: H4 RSI50 cross up 51. Result: open.
- USDCHF S138 SELL TEST 0.01 lot, entry 0.8642, SL 0.8652, TP 0.8622, position 313098515, MUSE-MAX-20261224-37. Wajah: H4 NR7 break down. Result: open.
- USDCHF S73 BUY TEST 0.01 lot, entry 0.86421, SL 0.86321, TP 0.86621, position 313098525, MUSE-MAX-20261224-38. Wajah: M15 stoch cross up 34. Result: open.
- NZDUSD S69 SELL TEST 0.01 lot, entry 0.53859, SL 0.53959, TP 0.53659, position 313098556, MUSE-MAX-20261224-39. Wajah: M5 RSI50 cross down 47. Result: open.
- NZDUSD S71 BUY TEST 0.01 lot, entry 0.53861, SL 0.53761, TP 0.54061, position 313098606, MUSE-MAX-20261224-40. Wajah: H4 MACD cross up. Result: open.
- EURGBP S26 SELL TEST 0.01 lot, entry 0.83672, SL 0.83772, TP 0.83472, position 313098642, MUSE-MAX-20261224-41. Wajah: H1 EMA20/50 cross down. Result: open.
- EURGBP S07 SELL TEST 0.01 lot, entry 0.83672, SL 0.83772, TP 0.83472, position 313098663, MUSE-MAX-20261224-42. Wajah: H4 inside bar break down. Result: open.
- XAUUSD S134 BUY TEST volume 100 (1 oz), entry 3631.83, SL 3627.83, TP 3639.83, position 313098700, MUSE-MAX-20261224-43. Wajah: H1 Donchian20 break up. Result: open.
- XAUUSD S23 BUY TEST volume 100 (1 oz), entry 3631.86, SL 3627.86, TP 3639.86, position 313098741, MUSE-MAX-20261224-44. Wajah: H4 pin bar low rejection. Result: open.
Per-strategy open (executed sirf, kul 91): S23 9, S126 6, S29 5, S73 5, S08 4, S52 4, S67 4, S69 4, S71 4, S74 4, S78 4, S53 3, S60 3, S66 3, S101 2, S127 2, S134 2, S26 2, S55 2, S59 2, S70 2, S77 2, S02 1, S07 1, S09 1, S111 1, S112 1, S121 1, S138 1, S27 1, S31 1, S56 1, S75 1, S76 1, S99 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-24 08:49 PKT — Maximum-trades scan (Sydney/Tokyo, wake 08:41 PKT)
Executed pehle — aaj kul 66 taken (44 pehle + 22 nayi is scan mein -45 se -66), kul 112 open, balance €60,899.00 (demo €60,000 top-up shamil), equity €60,917.95, free margin €60,004.00, login 5944336 demo verify. Scan shuru par 91 open theen, spreads tight the (forex takreeban 0.0-1.2 pips, gold $0.06-$0.07). Christmas Eve hai — thin market ho sakta hai, system waisa hi chala, koi holiday mode nahi; aaj 22:00 PKT one-time close-out exception laagu hoga.
Aaj band hui trades ka last verified hisaab (Wednesday 21:47 PKT, Tuesday carry-over shamil): 500 closed, 113 win, 356 loss, 31 breakeven/small, net -€252.31 (top-up shamil nahi); us ke baad band honay wali trades aglay hisaab mein shamil hongi.
Breakeven: is scan mein koi trade +10 pips par nahi thi, koi SL move nahi hua.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (pehli gold order se pehle bid 3631.48 / ask 3631.55, doosri se pehle bid 3631.45 / ask 3631.52). Jo setups pehle se open same pair+strategy+direction par theen woh skip huin (anti-exact-duplicate). 22 nayi TEST trades execute huin (max 2 per pair), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000). Note: execution ke darmiyan service restart hua, pehli 4 trades (-45 se -48) lag chuki theen — positions check karke baaki 18 (-49 se -66) lagayin, koi duplicate nahi hua:
- EURUSD S23 SELL TEST 0.01 lot, entry 1.06866, SL 1.06966, TP 1.06666, position 313106288, MUSE-MAX-20261224-45. Wajah: H1 pin bar high rejection. Result: open.
- EURUSD S138 SELL TEST 0.01 lot, entry 1.06866, SL 1.06966, TP 1.06666, position 313106315, MUSE-MAX-20261224-46. Wajah: M5 NR7 break down. Result: open.
- GBPUSD S71 BUY TEST 0.01 lot, entry 1.27734, SL 1.27634, TP 1.27934, position 313106337, MUSE-MAX-20261224-47. Wajah: H4 MACD cross up. Result: open.
- GBPUSD S73 BUY TEST 0.01 lot, entry 1.27734, SL 1.27634, TP 1.27934, position 313106355, MUSE-MAX-20261224-48. Wajah: M5 stoch cross up 43. Result: open.
- USDJPY S71 BUY TEST 0.01 lot, entry 161.773, SL 161.673, TP 161.973, position 313106838, MUSE-MAX-20261224-49. Wajah: M15 MACD cross up. Result: open.
- USDJPY S23 BUY TEST 0.01 lot, entry 161.773, SL 161.673, TP 161.973, position 313106867, MUSE-MAX-20261224-50. Wajah: M15 pin bar low rejection. Result: open.
- AUDUSD S73 BUY TEST 0.01 lot, entry 0.65154, SL 0.65054, TP 0.65354, position 313106899, MUSE-MAX-20261224-51. Wajah: M15 stoch cross up 99. Result: open.
- AUDUSD S127 BUY TEST 0.01 lot, entry 0.65154, SL 0.65054, TP 0.65354, position 313106929, MUSE-MAX-20261224-52. Wajah: H4 prev 4H high break. Result: open.
- USDCAD S08 SELL TEST 0.01 lot, entry 1.43552, SL 1.43652, TP 1.43352, position 313106956, MUSE-MAX-20261224-53. Wajah: M15 bearish engulfing. Result: open.
- USDCAD S73 SELL TEST 0.01 lot, entry 1.43552, SL 1.43652, TP 1.43352, position 313106990, MUSE-MAX-20261224-54. Wajah: M15 stoch cross down 29. Result: open.
- EURJPY S08 BUY TEST 0.01 lot, entry 172.876, SL 172.776, TP 173.076, position 313107008, MUSE-MAX-20261224-55. Wajah: M15 bullish engulfing. Result: open.
- EURJPY S78 BUY TEST 0.01 lot, entry 172.877, SL 172.777, TP 173.077, position 313107028, MUSE-MAX-20261224-56. Wajah: H4 Bollinger middle cross up. Result: open.
- GBPJPY S08 BUY TEST 0.01 lot, entry 206.62, SL 206.52, TP 206.82, position 313107076, MUSE-MAX-20261224-57. Wajah: M15 bullish engulfing. Result: open.
- GBPJPY S78 BUY TEST 0.01 lot, entry 206.621, SL 206.521, TP 206.821, position 313107105, MUSE-MAX-20261224-58. Wajah: H4 Bollinger middle cross up. Result: open.
- USDCHF S73 SELL TEST 0.01 lot, entry 0.86403, SL 0.86503, TP 0.86203, position 313107137, MUSE-MAX-20261224-59. Wajah: H4 stoch cross down 32. Result: open.
- USDCHF S60 BUY TEST 0.01 lot, entry 0.86405, SL 0.86305, TP 0.86605, position 313107172, MUSE-MAX-20261224-60. Wajah: M5 pin bar low rejection. Result: open.
- NZDUSD S134 BUY TEST 0.01 lot, entry 0.53869, SL 0.53769, TP 0.54069, position 313107199, MUSE-MAX-20261224-61. Wajah: H1 Donchian20 break up. Result: open.
- NZDUSD S07 BUY TEST 0.01 lot, entry 0.53869, SL 0.53769, TP 0.54069, position 313107211, MUSE-MAX-20261224-62. Wajah: M15 inside bar break up. Result: open.
- EURGBP S52 SELL TEST 0.01 lot, entry 0.83664, SL 0.83764, TP 0.83464, position 313107236, MUSE-MAX-20261224-63. Wajah: M5 bearish engulfing. Result: open.
- EURGBP S08 SELL TEST 0.01 lot, entry 0.83663, SL 0.83763, TP 0.83463, position 313107253, MUSE-MAX-20261224-64. Wajah: M15 bearish engulfing. Result: open.
- XAUUSD S60 SELL TEST volume 100 (1 oz), entry 3631.53, SL 3635.53, TP 3623.53, position 313107280, MUSE-MAX-20261224-65. Wajah: M5 pin bar high rejection. Result: open.
- XAUUSD S126 BUY TEST volume 100 (1 oz), entry 3631.69, SL 3627.69, TP 3639.69, position 313107319, MUSE-MAX-20261224-66. Wajah: H1 prev hour high break. Result: open.
Per-strategy open (executed sirf, kul 112): S23 11, S73 9, S08 8, S126 7, S71 6, S78 6, S60 5, S29 5, S69 4, S67 4, S74 4, S52 4, S66 3, S53 3, S127 3, S134 3, S70 2, S59 2, S55 2, S26 2, S77 2, S101 2, S138 2, S07 2, S31 1, S27 1, S02 1, S112 1, S99 1, S76 1, S09 1, S75 1, S121 1, S111 1, S56 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-24 09:38 PKT — Maximum-trades scan (Sydney/Tokyo, wake 09:33 PKT)
Executed pehle — aaj kul 87 taken (66 pehle + 21 nayi is scan mein -67 se -87), kul 112 open, balance €60,942.82 (demo €60,000 top-up shamil), equity €60,940.17, free margin €60,029.59, login 5944336 demo verify. Scan shuru par 91 open theen, spreads tight the (forex takreeban 0.0-0.9 pips, gold $0.06-$0.18). Christmas Eve hai — thin market ho sakta hai, system waisa hi chala, koi holiday mode nahi; aaj 22:00 PKT one-time close-out exception laagu hoga.
Aaj band hui trades ka last verified hisaab (Wednesday 21:47 PKT, Tuesday carry-over shamil): 500 closed, 113 win, 356 loss, 31 breakeven/small, net -€252.31 (top-up shamil nahi); us ke baad band honay wali trades aglay hisaab mein shamil hongi.
Breakeven: is scan mein koi trade +10 pips (gold +$4) par nahi thi, koi SL move nahi hua.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (dono gold orders se pehle bid 3638.51 / ask 3638.57). Jo setups pehle se open same pair+strategy+direction par theen woh skip huin (anti-exact-duplicate); EURGBP par sirf 1 non-duplicate setup mila, baaki pairs par 2-2 — kul 21 nayi TEST trades execute huin, sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S67 BUY TEST 0.01 lot, entry 1.06864, SL 1.06764, TP 1.07064, position 313121995, MUSE-MAX-20261224-67. Wajah: H1 EMA9/21 cross up. Result: open.
- EURUSD S73 SELL TEST 0.01 lot, entry 1.06861, SL 1.06961, TP 1.06661, position 313121996, MUSE-MAX-20261224-68. Wajah: H1 stoch cross down 74. Result: open.
- GBPUSD S67 BUY TEST 0.01 lot, entry 1.27729, SL 1.27629, TP 1.27929, position 313121998, MUSE-MAX-20261224-69. Wajah: H1 EMA9/21 cross up. Result: open.
- GBPUSD S127 BUY TEST 0.01 lot, entry 1.2773, SL 1.2763, TP 1.2793, position 313122077, MUSE-MAX-20261224-70. Wajah: prev 4H high break. Result: open.
- USDJPY S29 SELL TEST 0.01 lot, entry 161.787, SL 161.887, TP 161.587, position 313122080, MUSE-MAX-20261224-71. Wajah: M5 MACD hist flip down. Result: open.
- USDJPY S71 SELL TEST 0.01 lot, entry 161.787, SL 161.887, TP 161.587, position 313122081, MUSE-MAX-20261224-72. Wajah: M5 MACD cross down. Result: open.
- AUDUSD S126 BUY TEST 0.01 lot, entry 0.65221, SL 0.65121, TP 0.65421, position 313122082, MUSE-MAX-20261224-73. Wajah: prev hour high break. Result: open.
- AUDUSD S73 SELL TEST 0.01 lot, entry 0.6522, SL 0.6532, TP 0.6502, position 313122083, MUSE-MAX-20261224-74. Wajah: H1 stoch cross down 98. Result: open.
- USDCAD S29 SELL TEST 0.01 lot, entry 1.43543, SL 1.43643, TP 1.43343, position 313122084, MUSE-MAX-20261224-75. Wajah: M15 MACD hist flip down. Result: open.
- USDCAD S71 SELL TEST 0.01 lot, entry 1.43543, SL 1.43643, TP 1.43343, position 313122086, MUSE-MAX-20261224-76. Wajah: M15 MACD cross down. Result: open.
- EURJPY S29 SELL TEST 0.01 lot, entry 172.874, SL 172.974, TP 172.674, position 313122087, MUSE-MAX-20261224-77. Wajah: M5 MACD hist flip down. Result: open.
- EURJPY S71 SELL TEST 0.01 lot, entry 172.874, SL 172.974, TP 172.674, position 313122088, MUSE-MAX-20261224-78. Wajah: M5 MACD cross down. Result: open.
- GBPJPY S29 SELL TEST 0.01 lot, entry 206.609, SL 206.709, TP 206.409, position 313122089, MUSE-MAX-20261224-79. Wajah: M5 MACD hist flip down. Result: open.
- GBPJPY S71 SELL TEST 0.01 lot, entry 206.61, SL 206.71, TP 206.41, position 313122091, MUSE-MAX-20261224-80. Wajah: M5 MACD cross down. Result: open.
- USDCHF S55 BUY TEST 0.01 lot, entry 0.86386, SL 0.86286, TP 0.86586, position 313122092, MUSE-MAX-20261224-81. Wajah: M5 RSI19 oversold bounce. Result: open.
- USDCHF S74 BUY TEST 0.01 lot, entry 0.86386, SL 0.86286, TP 0.86586, position 313122093, MUSE-MAX-20261224-82. Wajah: H1 stoch13 oversold bounce. Result: open.
- NZDUSD S127 BUY TEST 0.01 lot, entry 0.53881, SL 0.53781, TP 0.54081, position 313122095, MUSE-MAX-20261224-83. Wajah: prev 4H high break. Result: open.
- NZDUSD S73 SELL TEST 0.01 lot, entry 0.53878, SL 0.53978, TP 0.53678, position 313122096, MUSE-MAX-20261224-84. Wajah: M5 stoch cross down 63. Result: open.
- EURGBP S138 SELL TEST 0.01 lot, entry 0.83666, SL 0.83766, TP 0.83466, position 313122098, MUSE-MAX-20261224-85. Wajah: H4 NR7 break down. Result: open.
- XAUUSD S26 BUY TEST volume 100 (1 oz), entry 3638.57, SL 3634.57, TP 3646.57, position 313122100, MUSE-MAX-20261224-86. Wajah: H1 EMA20/50 cross up. Result: open.
- XAUUSD S127 BUY TEST volume 100 (1 oz), entry 3638.57, SL 3634.57, TP 3646.57, position 313122101, MUSE-MAX-20261224-87. Wajah: prev 4H high break. Result: open.
Per-strategy open (executed sirf, kul 112): S73 11, S71 10, S23 8, S29 8, S67 6, S08 6, S127 6, S78 5, S126 5, S74 4, S52 4, S66 3, S55 3, S26 3, S53 3, S69 3, S138 3, S59 2, S60 2, S134 2, S07 2, S27 1, S02 1, S112 1, S70 1, S99 1, S76 1, S09 1, S75 1, S121 1, S77 1, S111 1, S56 1, S101 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-24 09:34 PKT — Morning fixed scan (backstop) — watcher overlap, partial
Executed pehle — aaj kul 87 taken (watcher wake 09:33 PKT ne -67 se -87 tak 21 nayi TEST trades lagayin, upar journal), kul 112 open, balance €60,942.82 (demo €60,000 top-up shamil), equity €60,940.91, free margin €60,030.33, login 5944336 demo verify. Christmas Eve thin market note; aaj 22:00 PKT one-time close-out exception laagu hoga, us se pehle maximum-trades waisa hi.
Morning scan ne 11 pairs H4/H1/M15/M5 scan kiye, breakeven candidate koi nahi tha (+10 pips / gold +$4 par koi trade nahi thi scan shuru par 91 open mein). Lekin execution ke waqt watcher pehle hi same window mein trades laga raha tha: open 91 se 109 ho chuki theen. Morning scan ke 22 selected setups mein se 4 exact-duplicate skip hue (EURUSD S73 SELL, EURUSD S67 BUY, AUDUSD S73 SELL, USDCHF S74 BUY — pehle se open), 5 clientOrderId takraav se dedupe hue (meri -67 se -71 IDs watcher ki trades par pehle se istemal theen, woh setups meri taraf se fill nahi hue: GBPUSD S70 SELL, GBPUSD S73 SELL, USDJPY S73 BUY, USDJPY S66 SELL, AUDUSD S70 SELL), aur baaki 13 rate-limit ("You are being rate limited") par reject hue: USDCAD S71 BUY, USDCAD S23 SELL, EURJPY S73 SELL, EURJPY S08 SELL, GBPJPY S70 SELL, GBPJPY S73 SELL, USDCHF S70 BUY, NZDUSD S71 SELL, NZDUSD S70 SELL, EURGBP S70 BUY, EURGBP S74 BUY, XAUUSD S73 SELL, XAUUSD S69 BUY. Gold spot order se pehle cTrader par confirm hua tha (bid 3638.96-3638.97 / ask 3639.02-3639.03) lekin gold orders bhi rate-limit par reject hue.
Rate-limit par mazeed orders rok diye gaye, reject hue setups is run mein retry nahi hue — agla wake fresh prices par dobara scan karega, purane setups replay nahi honge. Koi duplicate trade nahi lagi. Sab 112 open positions ke SL/TP distances verify hue, koi unit galti nahi mili.
Band hui trades ka last verified hisaab waisa hi hai (Wednesday 21:47 PKT, Tuesday carry-over shamil): 500 closed, 113 win, 356 loss, 31 breakeven/small, net -€252.31 (top-up shamil nahi). Balance 08:49 PKT ke €60,899.00 se barh kar €60,942.82 hua (+€43.82 band trades/swap/commission mila kar); deals ka tafseeli win/loss hisaab rate-limit ki wajah se is run mein nahi nikla, aglay hisaab mein shamil hoga.
Per-strategy open (executed sirf, kul 112): S73 11, S71 10, S23 8, S29 8, S67 6, S08 6, S127 6, S78 5, S126 5, S74 4, S52 4, S66 3, S55 3, S26 3, S53 3, S69 3, S138 3, S59 2, S60 2, S134 2, S07 2, S27 1, S02 1, S112 1, S70 1, S99 1, S76 1, S09 1, S75 1, S121 1, S77 1, S111 1, S56 1, S101 1.
Lesson: fixed morning scan (09:34) aur watcher wake (09:33) takra gaye — dono ne same clientOrderId numbering (-67 se) istemal ki, server dedupe ne meri 5 trades rokin aur burst ne rate-limit laga diya. Agli dafa execution se pehle fresh journal/positions dekh kar, agar watcher ne abhi scan lagaya ho to backstop stand down kare.

## 2026-12-24 13:35 PKT — London fixed scan (maximum-trades, Christmas Eve)
Executed pehle — aaj kul 108 taken (87 pehle + 21 nayi is scan mein -88 se -108), kul 91 open, balance €60,941.16 (demo €60,000 top-up shamil), equity €60,945.43, free margin €60,075.04, login 5944336 demo verify. Christmas Eve hai — thin market ho sakta hai, spreads tight the (forex takreeban 0.1-2.1 pips, gold $0.16-$0.18), system waisa hi chala, koi holiday mode nahi; aaj 22:00 PKT one-time close-out exception laagu hoga, us se pehle maximum-trades bilkul waisa hi.
Aaj band hui trades (carry-over shamil, deals se verified): 188 closed, 73 win, 109 loss, 6 breakeven/small, net +€0.34 (top-up shamil nahi). Gold wins ne forex losses cover kiye. Per-strategy closed (journal-mapped 124/188, baaki 64 purani carry-over trades journal line se map nahi huin): best S23 GOLD 2W/0L +€14.93, S126 GOLD 2W/0L +€14.91, S26 GOLD +€7.48, S127 GOLD +€7.48, S134 GOLD +€7.43; worst S29 1W/13L -€12.82, S77 0W/5L -€8.68, S73 3W/8L -€6.50, S138 0W/2L -€3.91, S23 forex 2W/4L -€2.96.
Breakeven: 4 trades ka SL entry par move hua (+10 pips par) — EURUSD S52 SELL position 313073475 entry 1.06904, GBPUSD S52 SELL position 313073506 entry 1.27733, EURUSD S23 SELL position 313106288 entry 1.06866, EURUSD S138 SELL position 313106315 entry 1.06866. TP waisa hi resend hua.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (orders se pehle bid 3654.67 / ask 3654.83). Jo setups pehle se open same pair+strategy+direction par theen woh skip huin (anti-exact-duplicate); USDJPY par S73 dono taraf aaya, sirf ek liya, is liye USDJPY par 1 trade, baaki pairs par 2-2 — kul 21 nayi TEST trades execute huin, sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S08 BUY TEST 0.01 lot, entry 1.06757, SL 1.06657, TP 1.06957, position 313168479, MUSE-MAX-20261224-88. Wajah: H1 bullish engulfing. Result: open.
- EURUSD S66 SELL TEST 0.01 lot, entry 1.06756, SL 1.06856, TP 1.06556, position 313168482, MUSE-MAX-20261224-89. Wajah: M15 EMA9/21 cross down. Result: open.
- GBPUSD S66 SELL TEST 0.01 lot, entry 1.27584, SL 1.27684, TP 1.27384, position 313168485, MUSE-MAX-20261224-90. Wajah: M15 EMA9/21 cross down. Result: open.
- GBPUSD S73 BUY TEST 0.01 lot, entry 1.27585, SL 1.27485, TP 1.27785, position 313168490, MUSE-MAX-20261224-91. Wajah: H1 stoch cross up 77. Result: open.
- USDJPY S73 BUY TEST 0.01 lot, entry 161.936, SL 161.836, TP 162.136, position 313168495, MUSE-MAX-20261224-92. Wajah: M5 stoch cross up 60. Result: open.
- AUDUSD S52 SELL TEST 0.01 lot, entry 0.65122, SL 0.65222, TP 0.64922, position 313168497, MUSE-MAX-20261224-93. Wajah: M5 bearish engulfing. Result: open.
- AUDUSD S23 SELL TEST 0.01 lot, entry 0.65124, SL 0.65224, TP 0.64924, position 313168499, MUSE-MAX-20261224-94. Wajah: M15 pin bar high rejection. Result: open.
- USDCAD S29 BUY TEST 0.01 lot, entry 1.43636, SL 1.43536, TP 1.43836, position 313168500, MUSE-MAX-20261224-95. Wajah: M5 MACD hist flip up. Result: open.
- USDCAD S60 BUY TEST 0.01 lot, entry 1.43636, SL 1.43536, TP 1.43836, position 313168501, MUSE-MAX-20261224-96. Wajah: M5 pin bar low rejection. Result: open.
- EURJPY S08 BUY TEST 0.01 lot, entry 172.863, SL 172.763, TP 173.063, position 313168502, MUSE-MAX-20261224-97. Wajah: H1 bullish engulfing. Result: open.
- EURJPY S126 SELL TEST 0.01 lot, entry 172.859, SL 172.959, TP 172.659, position 313168503, MUSE-MAX-20261224-98. Wajah: prev hour low break. Result: open.
- GBPJPY S134 BUY TEST 0.01 lot, entry 206.575, SL 206.475, TP 206.775, position 313168505, MUSE-MAX-20261224-99. Wajah: H1 Donchian20 break up. Result: open.
- GBPJPY S26 BUY TEST 0.01 lot, entry 206.571, SL 206.471, TP 206.771, position 313168506, MUSE-MAX-20261224-100. Wajah: H1 EMA20/50 cross up. Result: open.
- USDCHF S08 BUY TEST 0.01 lot, entry 0.86483, SL 0.86383, TP 0.86683, position 313168509, MUSE-MAX-20261224-101. Wajah: M15 bullish engulfing. Result: open.
- USDCHF S69 BUY TEST 0.01 lot, entry 0.86481, SL 0.86381, TP 0.86681, position 313168510, MUSE-MAX-20261224-102. Wajah: M5 RSI50 cross up 54. Result: open.
- NZDUSD S23 SELL TEST 0.01 lot, entry 0.53821, SL 0.53921, TP 0.53621, position 313168513, MUSE-MAX-20261224-103. Wajah: M15 pin bar high rejection. Result: open.
- NZDUSD S69 BUY TEST 0.01 lot, entry 0.53822, SL 0.53722, TP 0.54022, position 313168520, MUSE-MAX-20261224-104. Wajah: M15 RSI50 cross up 52. Result: open.
- EURGBP S66 SELL TEST 0.01 lot, entry 0.83675, SL 0.83775, TP 0.83475, position 313168521, MUSE-MAX-20261224-105. Wajah: M15 EMA9/21 cross down. Result: open.
- EURGBP S69 SELL TEST 0.01 lot, entry 0.83676, SL 0.83776, TP 0.83476, position 313168522, MUSE-MAX-20261224-106. Wajah: H1 RSI50 cross down 49. Result: open.
- XAUUSD S143 BUY TEST volume 100 (1 oz), entry 3655.44, SL 3651.44, TP 3663.44, position 313168524, MUSE-MAX-20261224-107. Wajah: gold $10 level 3650 break up. Result: open.
- XAUUSD S69 BUY TEST volume 100 (1 oz), entry 3655.47, SL 3651.47, TP 3663.47, position 313168526, MUSE-MAX-20261224-108. Wajah: H4 RSI50 cross up 56. Result: open.
Per-strategy open (executed sirf, kul 91): S73 11, S23 8, S08 6, S66 5, S69 5, S71 4, S74 4, S52 4, S55 3, S26 3, S60 3, S127 3, S134 3, S138 3, S78 2, S59 2, S67 2, S29 2, S126 2, S07 2, S27 1, S02 1, S112 1, S70 1, S99 1, S76 1, S09 1, S75 1, S121 1, S77 1, S111 1, S56 1, S101 1, S143 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi. Watcher ne 09:37 PKT ke baad koi naya trade nahi lagaya tha, is liye is scan mein koi overlap/dedupe/rate-limit nahi hua.

## 2026-12-24 14:30 PKT — Maximum-trades scan (London, wake 14:26 PKT)
Executed pehle — aaj kul 142 taken (122 pehle, order-history se numbering verify, journal mein -109 se -122 ki lines pichlay wakes se missing hain; is scan mein 20 nayi -123 se -142), kul 119 open, balance €60,936.48 (demo €60,000 top-up shamil), equity €60,940.04, free margin €59,774.26, login 5944336 demo verify. Christmas Eve hai — thin market ho sakta hai, spreads tight the, system waisa hi chala; aaj 22:00 PKT one-time close-out exception laagu hoga, us se pehle maximum-trades bilkul waisa hi.
Breakeven: 8 trades ka SL entry par move hua (+10 pips par), TP waisa hi resend hua — EURGBP S73 SELL position 313001428 entry 0.83754, EURGBP S77 SELL position 313001443 entry 0.83754, EURGBP S111 SELL position 313009412 entry 0.83761, USDCHF S73 BUY position 313098525 entry 0.86421, USDCHF S60 BUY position 313107172 entry 0.86405, EURUSD S73 SELL position 313121996 entry 1.06861, USDCHF S55 BUY position 313122092 entry 0.86386, USDCHF S74 BUY position 313122093 entry 0.86386.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (orders se pehle bid 3654.35 / ask 3654.53). Jo setups pehle se open same pair+strategy+direction par theen woh skip huin (anti-exact-duplicate); NZDUSD aur EURGBP par sirf 1-1 non-duplicate setup mila, baaki pairs par 2-2 — kul 20 nayi TEST trades execute huin, sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S69 SELL TEST 0.01 lot, entry 1.06743, SL 1.06843, TP 1.06543, position 313172487, MUSE-MAX-20261224-123. Wajah: H1 RSI50 cross down 43. Result: open.
- EURUSD S78 SELL TEST 0.01 lot, entry 1.06744, SL 1.06844, TP 1.06544, position 313172491, MUSE-MAX-20261224-124. Wajah: H1 Bollinger middle cross down. Result: open.
- GBPUSD S23 SELL TEST 0.01 lot, entry 1.27615, SL 1.27715, TP 1.27415, position 313172495, MUSE-MAX-20261224-125. Wajah: H4 pin bar high rejection. Result: open.
- GBPUSD S29 BUY TEST 0.01 lot, entry 1.27617, SL 1.27517, TP 1.27817, position 313172501, MUSE-MAX-20261224-126. Wajah: M5 MACD hist flip up. Result: open.
- USDJPY S23 SELL TEST 0.01 lot, entry 161.917, SL 162.017, TP 161.717, position 313172503, MUSE-MAX-20261224-127. Wajah: M15 pin bar high rejection. Result: open.
- USDJPY S69 SELL TEST 0.01 lot, entry 161.917, SL 162.017, TP 161.717, position 313172506, MUSE-MAX-20261224-128. Wajah: M5 RSI50 cross down 48. Result: open.
- AUDUSD S69 BUY TEST 0.01 lot, entry 0.65141, SL 0.65041, TP 0.65341, position 313172511, MUSE-MAX-20261224-129. Wajah: M15 RSI50 cross up 52. Result: open.
- AUDUSD S74 SELL TEST 0.01 lot, entry 0.6514, SL 0.6524, TP 0.6494, position 313172514, MUSE-MAX-20261224-130. Wajah: H1 stoch60 overbought bounce. Result: open.
- USDCAD S69 BUY TEST 0.01 lot, entry 1.43625, SL 1.43525, TP 1.43825, position 313172518, MUSE-MAX-20261224-131. Wajah: H1 RSI50 cross up 51. Result: open.
- USDCAD S31 SELL TEST 0.01 lot, entry 1.43623, SL 1.43723, TP 1.43423, position 313172522, MUSE-MAX-20261224-132. Wajah: M15 Bollinger upper tag shift down. Result: open.
- EURJPY S23 SELL TEST 0.01 lot, entry 172.829, SL 172.929, TP 172.629, position 313172526, MUSE-MAX-20261224-133. Wajah: M15 pin bar high rejection. Result: open.
- EURJPY S66 SELL TEST 0.01 lot, entry 172.826, SL 172.926, TP 172.626, position 313172531, MUSE-MAX-20261224-134. Wajah: M15 EMA9/21 cross down. Result: open.
- GBPJPY S52 BUY TEST 0.01 lot, entry 206.604, SL 206.504, TP 206.804, position 313172537, MUSE-MAX-20261224-135. Wajah: M5 bullish engulfing. Result: open.
- GBPJPY S08 SELL TEST 0.01 lot, entry 206.597, SL 206.697, TP 206.397, position 313172540, MUSE-MAX-20261224-136. Wajah: H1 bearish engulfing. Result: open.
- USDCHF S134 BUY TEST 0.01 lot, entry 0.86535, SL 0.86435, TP 0.86735, position 313172542, MUSE-MAX-20261224-137. Wajah: M15 Donchian20 break up. Result: open.
- USDCHF S126 BUY TEST 0.01 lot, entry 0.86535, SL 0.86435, TP 0.86735, position 313172549, MUSE-MAX-20261224-138. Wajah: prev hour high break. Result: open.
- NZDUSD S138 SELL TEST 0.01 lot, entry 0.53813, SL 0.53913, TP 0.53613, position 313172555, MUSE-MAX-20261224-139. Wajah: H1 NR7 break down. Result: open.
- EURGBP S31 SELL TEST 0.01 lot, entry 0.83647, SL 0.83747, TP 0.83447, position 313172565, MUSE-MAX-20261224-140. Wajah: M15 Bollinger upper tag shift down. Result: open.
- XAUUSD S52 SELL TEST volume 100 (1 oz), entry 3652.45, SL 3656.45, TP 3644.45, position 313172570, MUSE-MAX-20261224-141. Wajah: M5 bearish engulfing. Result: open.
- XAUUSD S127 BUY TEST volume 100 (1 oz), entry 3652.63, SL 3648.63, TP 3660.63, position 313172576, MUSE-MAX-20261224-142. Wajah: prev 4H high break. Result: open.
Per-strategy open (executed sirf, kul 119): S73 12, S23 11, S69 11, S66 7, S127 7, S52 6, S08 6, S71 5, S74 5, S126 5, S134 4, S78 3, S55 3, S26 3, S60 3, S29 3, S138 3, S59 2, S67 2, S07 2, S31 2, S27 1, S02 1, S112 1, S70 1, S99 1, S76 1, S09 1, S75 1, S121 1, S77 1, S111 1, S56 1, S101 1, S143 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-24 17:02 PKT — Maximum-trades scan (London, wake 16:58 PKT)
Executed pehle — aaj kul 160 taken (142 pehle + 18 nayi is window mein -143 se -160), kul 106 open, balance €60,928.12 (demo €60,000 top-up shamil), equity €60,926.97, free margin €59,884.55, login 5944336 demo verify. Christmas Eve hai — thin market ho sakta hai, spreads tight the, system waisa hi chala; aaj 22:00 PKT one-time close-out exception laagu hoga, us se pehle maximum-trades bilkul waisa hi.
Overlap note: is wake ke execution ke waqt ek aur wake bhi same window mein trades laga raha tha — pehli 8 clientOrderId (-143 se -150) us ki trades par pehle se istemal theen, server dedupe ne meri woh 8 selected setups fill nahi keen (EURUSD S07/S69, GBPUSD S73, USDJPY S69, AUDUSD S29, USDCAD S60/S71, EURJPY S53) aur GBPUSD S23 BUY pehle se open honay par skip hua; meri baaki 10 trades -151 se -160 fill huin. Koi duplicate trade nahi lagi. Neeche -143 se -160 ki tamam 18 asal fills likhi hain taake journal account se match kare.
Breakeven: EURUSD S08 BUY position 313168479 entry 1.06757 scan mein +15 pips par thi, SL pehle hi entry par move ho chuka tha (overlap wake), is liye dobara amend nahi hua.
Band hui trades ka last verified hisaab (13:35 PKT, carry-over shamil): 188 closed, 73 win, 109 loss, 6 breakeven/small, net +€0.34 (top-up shamil nahi); us ke baad band honay wali trades aglay hisaab mein shamil hongi.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (orders se pehle bid 3643.83 / ask 3643.94). Sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000):
- EURUSD S52 BUY TEST 0.01 lot, entry 1.06918, SL 1.06818, TP 1.07118, position 313200373, MUSE-MAX-20261224-143. Wajah: M5 bullish engulfing. Result: open.
- EURUSD S73 BUY TEST 0.01 lot, entry 1.06918, SL 1.06818, TP 1.07118, position 313200384, MUSE-MAX-20261224-144. Wajah: M15 stoch cross up 93. Result: open.
- GBPUSD S23 BUY TEST 0.01 lot, entry 1.27818, SL 1.27718, TP 1.28018, position 313200394, MUSE-MAX-20261224-145. Wajah: H4 pin bar low rejection. Result: open.
- GBPUSD S127 BUY TEST 0.01 lot, entry 1.27819, SL 1.27719, TP 1.28019, position 313200399, MUSE-MAX-20261224-146. Wajah: prev 4H high break. Result: open.
- USDJPY S78 SELL TEST 0.01 lot, entry 161.957, SL 162.057, TP 161.757, position 313200409, MUSE-MAX-20261224-147. Wajah: M15 Bollinger middle cross down. Result: open.
- AUDUSD S29 SELL TEST 0.01 lot, entry 0.65157, SL 0.65257, TP 0.64957, position 313200424, MUSE-MAX-20261224-148. Wajah: M15 MACD hist flip down. Result: open.
- AUDUSD S31 SELL TEST 0.01 lot, entry 0.65159, SL 0.65259, TP 0.64959, position 313200440, MUSE-MAX-20261224-149. Wajah: H4 Bollinger upper tag shift down. Result: open.
- USDCAD S23 SELL TEST 0.01 lot, entry 1.43619, SL 1.43719, TP 1.43419, position 313200461, MUSE-MAX-20261224-150. Wajah: M15 pin bar high rejection. Result: open.
- EURJPY S134 BUY TEST 0.01 lot, entry 173.151, SL 173.051, TP 173.351, position 313200470, MUSE-MAX-20261224-151. Wajah: H1 Donchian20 break up. Result: open.
- GBPJPY S73 SELL TEST 0.01 lot, entry 206.979, SL 207.079, TP 206.779, position 313200484, MUSE-MAX-20261224-152. Wajah: M15 stoch cross down 89. Result: open.
- GBPJPY S134 BUY TEST 0.01 lot, entry 206.977, SL 206.877, TP 207.177, position 313200499, MUSE-MAX-20261224-153. Wajah: H1 Donchian20 break up. Result: open.
- USDCHF S23 SELL TEST 0.01 lot, entry 0.86486, SL 0.86586, TP 0.86286, position 313200511, MUSE-MAX-20261224-154. Wajah: M15 pin bar high rejection. Result: open.
- USDCHF S73 SELL TEST 0.01 lot, entry 0.86486, SL 0.86586, TP 0.86286, position 313200527, MUSE-MAX-20261224-155. Wajah: H1 stoch cross down 68. Result: open.
- NZDUSD S66 SELL TEST 0.01 lot, entry 0.53843, SL 0.53943, TP 0.53643, position 313200542, MUSE-MAX-20261224-156. Wajah: M15 EMA9/21 cross down. Result: open.
- EURGBP S29 BUY TEST 0.01 lot, entry 0.83654, SL 0.83554, TP 0.83854, position 313200549, MUSE-MAX-20261224-157. Wajah: M5 MACD hist flip up. Result: open.
- EURGBP S08 BUY TEST 0.01 lot, entry 0.83654, SL 0.83554, TP 0.83854, position 313200562, MUSE-MAX-20261224-158. Wajah: M15 bullish engulfing. Result: open.
- XAUUSD S138 SELL TEST volume 100 (1 oz), entry 3642.88, SL 3646.88, TP 3634.88, position 313200574, MUSE-MAX-20261224-159. Wajah: M15 NR7 break down. Result: open.
- XAUUSD S70 SELL TEST volume 100 (1 oz), entry 3642.84, SL 3646.84, TP 3634.84, position 313200584, MUSE-MAX-20261224-160. Wajah: H1 RSI overbought bounce 65. Result: open.
Per-strategy open (executed sirf, kul 106): S73 12, S23 10, S69 7, S134 6, S66 5, S74 5, S29 5, S127 5, S71 4, S08 4, S138 4, S78 3, S55 3, S60 3, S52 3, S31 3, S59 2, S70 2, S26 2, S67 2, S07 2, S126 2, S27 1, S02 1, S112 1, S99 1, S76 1, S09 1, S75 1, S121 1, S77 1, S111 1, S56 1, S101 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-24 17:04 PKT — Afternoon fixed scan (maximum-trades, Christmas Eve, watcher overlap)
Executed pehle — aaj kul 169 taken (142 pehle + 27 nayi is window mein -143 se -169), kul 112 open, balance €60,928.12 (demo €60,000 top-up shamil), equity €60,924.39, free margin €59,801.29, login 5944336 demo verify. Christmas Eve hai — thin market ho sakta hai, spreads tight the (forex takreeban 0.1-1.1 pips, gold $0.11), system waisa hi chala, koi holiday mode nahi; aaj 22:00 PKT one-time close-out exception laagu hoga, us se pehle maximum-trades bilkul waisa hi, 22:00 ke baad koi nayi entry nahi hogi.
Aaj band hui trades (carry-over shamil, deals se verified): 228 closed, 83 win, 134 loss, 11 breakeven/small, net -€12.70 (top-up shamil nahi). Gold wins ne forex losses ka bara hissa cover kiya lekin poora nahi. Per-strategy closed best: S23 GOLD 2W/0L +€14.93, S126 GOLD 2W/0L +€14.91, S26 GOLD +€7.48, S134 GOLD +€7.43, S52 GOLD +€7.33, S70 4W/0L +€5.43; worst: S29 2W/13L -€11.05, S69 2W/9L -€8.40, S66 0W/8L -€8.08, S77 2W/6L -€6.88, S126 forex 3W/10L -€6.13, S78 2W/6L -€5.60.
Breakeven: 1 trade ka SL entry par move hua (+10 pips se zyada par) — EURUSD S08 BUY position 313168479 entry 1.06757, TP 1.06957 waisa hi resend hua.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (orders se pehle bid 3643.53 / ask 3643.64). Jo setups pehle se open same pair+strategy+direction par theen woh skip huin (anti-exact-duplicate); USDJPY par sirf 1 non-duplicate setup mila. Execution ke darmiyan watcher wake bhi same window mein trades laga raha tha: meri -151 se -160 clientOrderIds watcher ki trades par pehle se istemal theen, server dedupe ne woh 10 setups meri taraf se fill nahi kiye (watcher ki trades neeche -151 se -160 par journal hain). Jo 6 setups reh gaye the aur duplicate nahi the woh fresh numbering -164 se -169 par execute hue. Kul 27 nayi TEST trades is window mein lagi (17 meri, 10 watcher ki), sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000), koi unit galti nahi mili. Overlap ki wajah se EURGBP S29 BUY aur XAUUSD S138 SELL do-do dafa open hain (watcher + meri, same level) — logged hai, band nahi kiya.
- EURUSD S52 BUY TEST 0.01 lot, entry 1.06918, SL 1.06818, TP 1.07118, position 313200373, MUSE-MAX-20261224-143. Wajah: M5 bullish engulfing. Result: open.
- EURUSD S73 BUY TEST 0.01 lot, entry 1.06918, SL 1.06818, TP 1.07118, position 313200384, MUSE-MAX-20261224-144. Wajah: M15 stoch cross up 93. Result: open.
- GBPUSD S23 BUY TEST 0.01 lot, entry 1.27818, SL 1.27718, TP 1.28018, position 313200394, MUSE-MAX-20261224-145. Wajah: H4 pin bar low rejection. Result: open.
- GBPUSD S127 BUY TEST 0.01 lot, entry 1.27819, SL 1.27719, TP 1.28019, position 313200399, MUSE-MAX-20261224-146. Wajah: prev 4H high break. Result: open.
- USDJPY S78 SELL TEST 0.01 lot, entry 161.957, SL 162.057, TP 161.757, position 313200409, MUSE-MAX-20261224-147. Wajah: M15 Bollinger middle cross down. Result: open.
- AUDUSD S29 SELL TEST 0.01 lot, entry 0.65157, SL 0.65257, TP 0.64957, position 313200424, MUSE-MAX-20261224-148. Wajah: M15 MACD hist flip down. Result: open.
- AUDUSD S31 SELL TEST 0.01 lot, entry 0.65159, SL 0.65259, TP 0.64959, position 313200440, MUSE-MAX-20261224-149. Wajah: H4 Bollinger upper tag shift down. Result: open.
- USDCAD S23 SELL TEST 0.01 lot, entry 1.43619, SL 1.43719, TP 1.43419, position 313200461, MUSE-MAX-20261224-150. Wajah: M15 pin bar high rejection. Result: open.
- EURJPY S134 BUY TEST 0.01 lot, entry 173.151, SL 173.051, TP 173.351, position 313200470, MUSE-MAX-20261224-151 (watcher). Wajah: H1 Donchian20 break up. Result: open.
- GBPJPY S73 SELL TEST 0.01 lot, entry 206.979, SL 207.079, TP 206.779, position 313200484, MUSE-MAX-20261224-152 (watcher). Wajah: M15 stoch cross down 89. Result: open.
- GBPJPY S134 BUY TEST 0.01 lot, entry 206.977, SL 206.877, TP 207.177, position 313200499, MUSE-MAX-20261224-153 (watcher). Wajah: H1 Donchian20 break up. Result: open.
- USDCHF S23 SELL TEST 0.01 lot, entry 0.86486, SL 0.86586, TP 0.86286, position 313200511, MUSE-MAX-20261224-154 (watcher). Wajah: M15 pin bar high rejection. Result: open.
- USDCHF S73 SELL TEST 0.01 lot, entry 0.86486, SL 0.86586, TP 0.86286, position 313200527, MUSE-MAX-20261224-155 (watcher). Wajah: H1 stoch cross down 68. Result: open.
- NZDUSD S66 SELL TEST 0.01 lot, entry 0.53843, SL 0.53943, TP 0.53643, position 313200542, MUSE-MAX-20261224-156 (watcher). Wajah: M15 EMA9/21 cross down. Result: open.
- EURGBP S29 BUY TEST 0.01 lot, entry 0.83654, SL 0.83554, TP 0.83854, position 313200549, MUSE-MAX-20261224-157 (watcher). Wajah: M5 MACD hist flip up. Result: open.
- EURGBP S08 BUY TEST 0.01 lot, entry 0.83654, SL 0.83554, TP 0.83854, position 313200562, MUSE-MAX-20261224-158 (watcher). Wajah: M15 bullish engulfing. Result: open.
- XAUUSD S138 SELL TEST volume 100 (1 oz), entry 3642.88, SL 3646.88, TP 3634.88, position 313200574, MUSE-MAX-20261224-159 (watcher). Wajah: M15 NR7 break down. Result: open.
- XAUUSD S70 SELL TEST volume 100 (1 oz), entry 3642.84, SL 3646.84, TP 3634.84, position 313200584, MUSE-MAX-20261224-160 (watcher). Wajah: H1 RSI overbought bounce 65. Result: open.
- EURGBP S29 BUY TEST 0.01 lot, entry 0.83654, SL 0.83554, TP 0.83854, position 313200625, MUSE-MAX-20261224-161. Wajah: M15 MACD hist flip up. Result: open.
- XAUUSD S138 SELL TEST volume 100 (1 oz), entry 3643.02, SL 3647.02, TP 3635.02, position 313200643, MUSE-MAX-20261224-162. Wajah: M15 NR7 break down. Result: open.
- XAUUSD S134 SELL TEST volume 100 (1 oz), entry 3643.05, SL 3647.05, TP 3635.05, position 313200661, MUSE-MAX-20261224-163. Wajah: M15 Donchian20 break down. Result: open.
- USDCAD S60 SELL TEST 0.01 lot, entry 1.4363, SL 1.4373, TP 1.4343, position 313200930, MUSE-MAX-20261224-164. Wajah: M5 pin bar high rejection. Result: open.
- EURJPY S23 BUY TEST 0.01 lot, entry 173.136, SL 173.036, TP 173.336, position 313200942, MUSE-MAX-20261224-165. Wajah: H4 pin bar low rejection. Result: open.
- GBPJPY S23 BUY TEST 0.01 lot, entry 206.94, SL 206.84, TP 207.14, position 313200954, MUSE-MAX-20261224-166. Wajah: H4 pin bar low rejection. Result: open.
- GBPJPY S138 BUY TEST 0.01 lot, entry 206.941, SL 206.841, TP 207.141, position 313200966, MUSE-MAX-20261224-167. Wajah: H4 NR7 break up. Result: open.
- USDCHF S07 BUY TEST 0.01 lot, entry 0.86495, SL 0.86395, TP 0.86695, position 313200980, MUSE-MAX-20261224-168. Wajah: H4 inside bar break up. Result: open.
- NZDUSD S67 SELL TEST 0.01 lot, entry 0.53841, SL 0.53941, TP 0.53641, position 313200989, MUSE-MAX-20261224-169. Wajah: H1 EMA9/21 cross down. Result: open.
Per-strategy open (executed sirf, kul 112): S73 12, S23 12, S69 7, S134 6, S66 5, S74 5, S29 5, S127 5, S138 5, S71 4, S60 4, S08 4, S78 3, S55 3, S67 3, S07 3, S52 3, S31 3, S59 2, S70 2, S26 2, S126 2, S27 1, S02 1, S112 1, S99 1, S76 1, S09 1, S75 1, S121 1, S77 1, S111 1, S56 1, S101 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi. Lesson dobara: fixed scan aur watcher wake takra gaye aur clientOrderId numbering takra gayi; dedupe ne duplicate roka lekin 6 setups der se lage. Agli dafa execution se pehle fresh order-history numbering check karna zaroori hai.

## 2026-12-24 18:28 PKT — Maximum-trades scan (London/New York, wake 18:22 PKT)
Executed pehle — aaj kul 191 taken (169 pehle + 22 nayi is scan mein -170 se -191), kul 125 open, balance €60,923.33 (demo €60,000 top-up shamil), equity €60,930.79, free margin €59,809.99, login 5944336 demo verify. Christmas Eve hai — thin market ho sakta hai, system waisa hi chala; aaj 22:00 PKT one-time close-out exception laagu hoga, us se pehle maximum-trades bilkul waisa hi, 22:00 ke baad koi nayi entry nahi hogi aur sab positions band hongi.
Breakeven: 1 trade ka SL entry par move hua (+10.2 pips par), TP waisa hi resend hua — EURGBP S56 SELL position 313018892 entry 0.83749, TP 0.83549.
Band hui trades ka last verified hisaab (17:04 PKT, carry-over shamil): 228 closed, 83 win, 134 loss, 11 breakeven/small, net -€12.70 (top-up shamil nahi); us ke baad band honay wali trades aglay hisaab mein shamil hongi.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (orders se pehle bid 3638.91 / ask 3638.95). Har pair par 2 setups, kul 22 nayi TEST trades fill huin, sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000), koi unit galti nahi mili. Execution ke darmiyan 3 purani trades band huin, is liye open 106 + 22 = 128 ke bajaye 125 hai.
- EURUSD S73 SELL TEST 0.01 lot, entry 1.06947, SL 1.07047, TP 1.06747, position 313220843, MUSE-MAX-20261224-170. Wajah: M15 stoch cross down 80. Result: open.
- EURUSD S08 BUY TEST 0.01 lot, entry 1.06949, SL 1.06849, TP 1.07149, position 313220854, MUSE-MAX-20261224-171. Wajah: H4 bullish engulfing. Result: open.
- GBPUSD S26 BUY TEST 0.01 lot, entry 1.27876, SL 1.27776, TP 1.28076, position 313220862, MUSE-MAX-20261224-172. Wajah: H1 EMA20/50 cross up. Result: open.
- GBPUSD S29 BUY TEST 0.01 lot, entry 1.27876, SL 1.27776, TP 1.28076, position 313220868, MUSE-MAX-20261224-173. Wajah: M5 MACD hist flip up. Result: open.
- USDJPY S08 BUY TEST 0.01 lot, entry 161.974, SL 161.874, TP 162.174, position 313220878, MUSE-MAX-20261224-174. Wajah: M15 bullish engulfing. Result: open.
- USDJPY S138 BUY TEST 0.01 lot, entry 161.974, SL 161.874, TP 162.174, position 313220884, MUSE-MAX-20261224-175. Wajah: H1 NR7 break up. Result: open.
- AUDUSD S66 BUY TEST 0.01 lot, entry 0.6518, SL 0.6508, TP 0.6538, position 313220891, MUSE-MAX-20261224-176. Wajah: M15 EMA9/21 cross up. Result: open.
- AUDUSD S08 BUY TEST 0.01 lot, entry 0.6518, SL 0.6508, TP 0.6538, position 313220898, MUSE-MAX-20261224-177. Wajah: H1 bullish engulfing. Result: open.
- USDCAD S71 SELL TEST 0.01 lot, entry 1.43557, SL 1.43657, TP 1.43357, position 313220904, MUSE-MAX-20261224-178. Wajah: M15 MACD hist flip down. Result: open.
- USDCAD S126 SELL TEST 0.01 lot, entry 1.43557, SL 1.43657, TP 1.43357, position 313220909, MUSE-MAX-20261224-179. Wajah: prev hour low break. Result: open.
- EURJPY S73 SELL TEST 0.01 lot, entry 173.213, SL 173.313, TP 173.013, position 313220919, MUSE-MAX-20261224-180. Wajah: M15 stoch cross down 85. Result: open.
- EURJPY S126 BUY TEST 0.01 lot, entry 173.212, SL 173.112, TP 173.412, position 313220927, MUSE-MAX-20261224-181. Wajah: prev hour high break. Result: open.
- GBPJPY S29 BUY TEST 0.01 lot, entry 207.078, SL 206.978, TP 207.278, position 313220934, MUSE-MAX-20261224-182. Wajah: M5 MACD hist flip up. Result: open.
- GBPJPY S73 BUY TEST 0.01 lot, entry 207.076, SL 206.976, TP 207.276, position 313220941, MUSE-MAX-20261224-183. Wajah: M15 stoch cross up 97. Result: open.
- USDCHF S69 SELL TEST 0.01 lot, entry 0.86441, SL 0.86541, TP 0.86241, position 313220947, MUSE-MAX-20261224-184. Wajah: H1 RSI50 cross down 38. Result: open.
- USDCHF S78 SELL TEST 0.01 lot, entry 0.86441, SL 0.86541, TP 0.86241, position 313220953, MUSE-MAX-20261224-185. Wajah: H1 Bollinger middle cross down. Result: open.
- NZDUSD S02 BUY TEST 0.01 lot, entry 0.53889, SL 0.53789, TP 0.54089, position 313220960, MUSE-MAX-20261224-186. Wajah: M15 trend pullback close up. Result: open.
- NZDUSD S60 BUY TEST 0.01 lot, entry 0.53889, SL 0.53789, TP 0.54089, position 313220966, MUSE-MAX-20261224-187. Wajah: M5 pin bar low rejection. Result: open.
- EURGBP S55 SELL TEST 0.01 lot, entry 0.83642, SL 0.83742, TP 0.83442, position 313220975, MUSE-MAX-20261224-188. Wajah: M5 RSI70 bounce. Result: open.
- EURGBP S76 BUY TEST 0.01 lot, entry 0.83642, SL 0.83542, TP 0.83842, position 313220982, MUSE-MAX-20261224-189. Wajah: H1 CCI extreme shift back. Result: open.
- XAUUSD S29 SELL TEST volume 100 (1 oz), entry 3639.93, SL 3643.93, TP 3631.93, position 313220987, MUSE-MAX-20261224-190. Wajah: H1 MACD hist flip down. Result: open.
- XAUUSD S73 SELL TEST volume 100 (1 oz), entry 3639.88, SL 3643.88, TP 3631.88, position 313220996, MUSE-MAX-20261224-191. Wajah: M15 stoch cross down 16. Result: open.
Per-strategy open (executed sirf, kul 125): S73 15, S23 11, S69 8, S29 7, S66 6, S08 6, S71 5, S74 5, S127 5, S138 5, S78 4, S55 4, S60 4, S134 4, S26 3, S67 3, S07 3, S52 3, S126 3, S31 3, S02 2, S59 2, S70 2, S76 2, S27 1, S112 1, S99 1, S09 1, S75 1, S121 1, S77 1, S111 1, S56 1, S101 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi.

## 2026-12-24 18:30 PKT — New York check (maximum-trades, Christmas Eve)
Executed pehle — aaj kul 209 taken (191 pehle, is scan mein 18 nayi -192 se -209), kul 133 open, balance €60,912.39 (demo €60,000 top-up shamil), equity €60,904.94, free margin €59,827.27, login 5944336 demo verify. Christmas Eve hai — thin market, spreads tight the, system waisa hi chala, koi holiday mode nahi; aaj 22:00 PKT one-time close-out exception laagu hoga (sab positions band, weekend flat), us se pehle maximum-trades bilkul waisa hi, 22:00 ke baad koi nayi entry nahi hogi.
Aaj band hui trades (carry-over shamil, deals se verified): 247 closed, 84 win, 147 loss, 16 breakeven/small, net -€28.43 (top-up shamil nahi). Per-strategy closed (journal-mapped 173/247) best: S23 GOLD 2W/0L +€14.93, S126 GOLD 2W/0L +€14.91, S26 GOLD +€7.48, S52 GOLD +€7.33, S134 GOLD +€7.23; worst: S29 2W/14L -€11.79, S77 0W/5L -€8.68, S73 4W/10L -€6.34, S138 0W/4L -€5.85, S66 0W/6L -€5.78. Gold wins forex losses ko cover nahi kar pa rahe aaj.
Breakeven: 4 gold SELL trades ka SL entry par move hua (+$4 se zyada par), TP waisa hi resend hua — XAUUSD S138 position 313200574 entry 3642.88, XAUUSD S70 position 313200584 entry 3642.84, XAUUSD S138 position 313200643 entry 3643.02, XAUUSD S134 position 313200661 entry 3643.05. Forex mein koi trade +10 pips par nahi thi.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (gold orders se pehle bid 3642.69 / ask 3642.85). Scan ke darmiyan watcher wake ne -170 se -191 trades laga dein, is liye jo setups pehle se open same pair+strategy+direction par theen woh skip huin (anti-exact-duplicate) aur numbering fresh check ke baad -192 se shuru hui — koi clientOrderId takraav nahi hua. AUDUSD, USDCHF, NZDUSD, EURGBP par sirf 1-1 non-duplicate setup mila, baaki pairs par 2-2 — kul 18 nayi TEST trades execute huin, sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000), koi unit galti nahi mili:
- EURUSD S23 SELL TEST 0.01 lot, entry 1.06967, SL 1.07067, TP 1.06767, position 313221332, MUSE-MAX-20261224-192. Wajah: H1 pin bar high rejection. Result: open.
- EURUSD S127 BUY TEST 0.01 lot, entry 1.06969, SL 1.06869, TP 1.07169, position 313221349, MUSE-MAX-20261224-193. Wajah: prev 4H high break. Result: open.
- GBPUSD S08 BUY TEST 0.01 lot, entry 1.27863, SL 1.27763, TP 1.28063, position 313221365, MUSE-MAX-20261224-194. Wajah: H4 bullish engulfing. Result: open.
- GBPUSD S78 BUY TEST 0.01 lot, entry 1.27862, SL 1.27762, TP 1.28062, position 313221377, MUSE-MAX-20261224-195. Wajah: H4 Bollinger middle cross up. Result: open.
- USDJPY S23 BUY TEST 0.01 lot, entry 161.966, SL 161.866, TP 162.166, position 313221391, MUSE-MAX-20261224-196. Wajah: H1 pin bar low rejection. Result: open.
- USDJPY S60 BUY TEST 0.01 lot, entry 161.966, SL 161.866, TP 162.166, position 313221409, MUSE-MAX-20261224-197. Wajah: M5 pin bar low rejection. Result: open.
- AUDUSD S69 SELL TEST 0.01 lot, entry 0.65183, SL 0.65283, TP 0.64983, position 313221420, MUSE-MAX-20261224-198. Wajah: M5 RSI50 cross down 49. Result: open.
- USDCAD S60 BUY TEST 0.01 lot, entry 1.43523, SL 1.43423, TP 1.43723, position 313221435, MUSE-MAX-20261224-199. Wajah: M5 pin bar low rejection. Result: open.
- USDCAD S69 SELL TEST 0.01 lot, entry 1.43524, SL 1.43624, TP 1.43324, position 313221450, MUSE-MAX-20261224-200. Wajah: H1 RSI50 cross down 39. Result: open.
- EURJPY S23 SELL TEST 0.01 lot, entry 173.242, SL 173.342, TP 173.042, position 313221485, MUSE-MAX-20261224-201. Wajah: M15 pin bar high rejection. Result: open.
- EURJPY S60 BUY TEST 0.01 lot, entry 173.244, SL 173.144, TP 173.444, position 313221517, MUSE-MAX-20261224-202. Wajah: M5 pin bar low rejection. Result: open.
- GBPJPY S134 BUY TEST 0.01 lot, entry 207.049, SL 206.949, TP 207.249, position 313221539, MUSE-MAX-20261224-203. Wajah: H4 Donchian20 break up. Result: open.
- GBPJPY S07 BUY TEST 0.01 lot, entry 207.052, SL 206.952, TP 207.252, position 313221567, MUSE-MAX-20261224-204. Wajah: H1 inside bar break up. Result: open.
- USDCHF S56 BUY TEST 0.01 lot, entry 0.86418, SL 0.86318, TP 0.86618, position 313221594, MUSE-MAX-20261224-205. Wajah: M5 Bollinger lower tag shift up. Result: open.
- NZDUSD S56 SELL TEST 0.01 lot, entry 0.53896, SL 0.53996, TP 0.53696, position 313221612, MUSE-MAX-20261224-206. Wajah: M5 Bollinger upper tag shift down. Result: open.
- EURGBP S59 SELL TEST 0.01 lot, entry 0.83667, SL 0.83767, TP 0.83467, position 313221627, MUSE-MAX-20261224-207. Wajah: M5 three bearish candles. Result: open.
- XAUUSD S08 SELL TEST volume 100 (1 oz), entry 3642.8, SL 3646.8, TP 3634.8, position 313221650, MUSE-MAX-20261224-208. Wajah: H4 bearish engulfing. Result: open.
- XAUUSD S127 SELL TEST volume 100 (1 oz), entry 3641.93, SL 3645.93, TP 3633.93, position 313221668, MUSE-MAX-20261224-209. Wajah: prev 4H low break. Result: open.
Per-strategy open (executed sirf, kul 133): S23 14, S73 13, S69 9, S08 8, S60 7, S66 6, S29 6, S127 6, S71 5, S78 5, S74 5, S55 4, S134 4, S07 4, S59 3, S26 3, S67 3, S56 3, S52 3, S138 3, S31 3, S02 2, S76 2, S126 2, S27 1, S112 1, S70 1, S99 1, S09 1, S75 1, S121 1, S77 1, S111 1, S101 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi. Raat 22:00 PKT one-time close-out sab open positions band kar dega, weekend flat rahega.

## 2026-12-24 19:31 PKT — Maximum-trades scan (London/New York, wake 19:26 PKT)
Executed pehle — aaj kul 231 taken (209 pehle + 22 nayi is scan mein -210 se -231), kul 110 open, balance €60,884.94 (demo €60,000 top-up shamil), equity €60,890.33, free margin €59,996.62, login 5944336 demo verify. Christmas Eve hai — thin market ho sakta hai, spreads tight the, system waisa hi chala; aaj 22:00 PKT one-time close-out exception laagu hoga (sab positions band, weekend flat), us se pehle maximum-trades bilkul waisa hi, 22:00 ke baad koi nayi entry nahi hogi.
Breakeven: 11 trades ka SL entry par move hua (+10 pips se zyada par), TP waisa hi resend hua — NZDUSD S69 BUY position 313168520 entry 0.53822; EURUSD S52 BUY position 313200373 entry 1.06918; EURUSD S73 BUY position 313200384 entry 1.06918; EURJPY S134 BUY position 313200470 entry 173.151; USDCHF S23 SELL position 313200511 entry 0.86486; USDCHF S73 SELL position 313200527 entry 0.86486; EURJPY S23 BUY position 313200942 entry 173.136; EURUSD S08 BUY position 313220854 entry 1.06949; USDCHF S69 SELL position 313220947 entry 0.86441; USDCHF S78 SELL position 313220953 entry 0.86441; USDCAD S69 SELL position 313221450 entry 1.43524.
Band hui trades ka last verified hisaab (18:30 PKT, carry-over shamil): 247 closed, 84 win, 147 loss, 16 breakeven/small, net -€28.43 (top-up shamil nahi); us ke baad band honay wali trades aglay hisaab mein shamil hongi.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (orders se pehle bid 3634.95 / ask 3635.11). Har pair par 2 setups, kul 22 nayi TEST trades fill huin, sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000), koi unit galti nahi mili:
- EURUSD S55 SELL TEST 0.01 lot, entry 1.07065, SL 1.07165, TP 1.06865, position 313235762, MUSE-MAX-20261224-210. Wajah: M5 RSI70 bounce 71. Result: open.
- EURUSD S56 SELL TEST 0.01 lot, entry 1.07065, SL 1.07165, TP 1.06865, position 313235769, MUSE-MAX-20261224-211. Wajah: M5 Bollinger upper tag shift down. Result: open.
- GBPUSD S73 SELL TEST 0.01 lot, entry 1.27863, SL 1.27963, TP 1.27663, position 313235781, MUSE-MAX-20261224-212. Wajah: M15 stoch cross down 78. Result: open.
- GBPUSD S134 BUY TEST 0.01 lot, entry 1.27863, SL 1.27763, TP 1.28063, position 313235793, MUSE-MAX-20261224-213. Wajah: H1 Donchian20 break up. Result: open.
- USDJPY S55 BUY TEST 0.01 lot, entry 161.869, SL 161.769, TP 162.069, position 313235801, MUSE-MAX-20261224-214. Wajah: M5 RSI30 bounce 28. Result: open.
- USDJPY S08 SELL TEST 0.01 lot, entry 161.868, SL 161.968, TP 161.668, position 313235807, MUSE-MAX-20261224-215. Wajah: H1 bearish engulfing. Result: open.
- AUDUSD S55 SELL TEST 0.01 lot, entry 0.65232, SL 0.65332, TP 0.65032, position 313235819, MUSE-MAX-20261224-216. Wajah: M5 RSI70 bounce 66. Result: open.
- AUDUSD S29 BUY TEST 0.01 lot, entry 0.65234, SL 0.65134, TP 0.65434, position 313235824, MUSE-MAX-20261224-217. Wajah: H1 MACD hist flip up. Result: open.
- USDCAD S52 BUY TEST 0.01 lot, entry 1.43366, SL 1.43266, TP 1.43566, position 313235836, MUSE-MAX-20261224-218. Wajah: M5 bullish engulfing. Result: open.
- USDCAD S55 BUY TEST 0.01 lot, entry 1.43369, SL 1.43269, TP 1.43569, position 313235842, MUSE-MAX-20261224-219. Wajah: M5 RSI30 bounce 31. Result: open.
- EURJPY S29 SELL TEST 0.01 lot, entry 173.296, SL 173.396, TP 173.096, position 313235848, MUSE-MAX-20261224-220. Wajah: M5 MACD hist flip down. Result: open.
- EURJPY S127 BUY TEST 0.01 lot, entry 173.309, SL 173.209, TP 173.509, position 313235853, MUSE-MAX-20261224-221. Wajah: H4 prev 4H high break. Result: open.
- GBPJPY S08 SELL TEST 0.01 lot, entry 206.931, SL 207.031, TP 206.731, position 313235862, MUSE-MAX-20261224-222. Wajah: M15 bearish engulfing. Result: open.
- GBPJPY S73 SELL TEST 0.01 lot, entry 206.929, SL 207.029, TP 206.729, position 313235867, MUSE-MAX-20261224-223. Wajah: M15 stoch cross down 57. Result: open.
- USDCHF S55 BUY TEST 0.01 lot, entry 0.86339, SL 0.86239, TP 0.86539, position 313235874, MUSE-MAX-20261224-224. Wajah: M5 RSI30 bounce 29. Result: open.
- USDCHF S134 SELL TEST 0.01 lot, entry 0.86338, SL 0.86438, TP 0.86138, position 313235883, MUSE-MAX-20261224-225. Wajah: M15 Donchian20 break down. Result: open.
- NZDUSD S55 SELL TEST 0.01 lot, entry 0.53946, SL 0.54046, TP 0.53746, position 313235887, MUSE-MAX-20261224-226. Wajah: M5 RSI70 bounce 74. Result: open.
- NZDUSD S73 BUY TEST 0.01 lot, entry 0.53947, SL 0.53847, TP 0.54147, position 313235893, MUSE-MAX-20261224-227. Wajah: M15 stoch cross up 99. Result: open.
- EURGBP S134 BUY TEST 0.01 lot, entry 0.83739, SL 0.83639, TP 0.83939, position 313235901, MUSE-MAX-20261224-228. Wajah: M5 Donchian20 break up. Result: open.
- EURGBP S138 BUY TEST 0.01 lot, entry 0.83738, SL 0.83638, TP 0.83938, position 313235906, MUSE-MAX-20261224-229. Wajah: M15 NR7 break up. Result: open.
- XAUUSD S60 SELL TEST volume 100 (1 oz), entry 3634.23, SL 3638.23, TP 3626.23, position 313235914, MUSE-MAX-20261224-230. Wajah: M5 pin bar high rejection. Result: open.
- XAUUSD S73 SELL TEST volume 100 (1 oz), entry 3633.78, SL 3637.78, TP 3625.78, position 313235922, MUSE-MAX-20261224-231. Wajah: M15 stoch cross down 10. Result: open.
Per-strategy open (executed sirf, kul 110): S73 13, S23 8, S69 8, S55 7, S29 7, S08 7, S134 6, S127 6, S78 5, S60 4, S71 3, S66 3, S26 3, S52 3, S02 2, S59 2, S76 2, S67 2, S07 2, S138 2, S56 2, S27 1, S112 1, S70 1, S99 1, S09 1, S75 1, S74 1, S121 1, S77 1, S111 1, S101 1, S31 1, S126 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi. Raat 22:00 PKT one-time close-out sab open positions band kar dega, weekend flat rahega.

## 2026-12-24 20:31 PKT — Maximum-trades scan (London/New York, wake 20:26 PKT)
Executed pehle — aaj kul 252 taken (231 pehle + 21 nayi is scan mein -232 se -252), kul 70 open, balance €60,881.99 (demo €60,000 top-up shamil), equity €60,909.48, free margin €60,318.50, login 5944336 demo verify. Christmas Eve hai — thin market, system waisa hi chala; aaj 22:00 PKT one-time close-out exception laagu hoga (sab positions band, weekend flat), us se pehle maximum-trades bilkul waisa hi, 22:00 ke baad koi nayi entry nahi hogi.
Breakeven: 19 trades ka SL entry par move hua (+10 pips se zyada par), TP waisa hi resend hua — EURGBP S112 position 312936271 entry 0.83714; EURGBP S70 position 312940744 entry 0.83727; EURGBP S99 position 312940967 entry 0.83723; EURGBP S76 position 312940977 entry 0.83723; EURGBP S60 position 312973737 entry 0.8372; EURGBP S74 position 312979565 entry 0.83727; EURGBP S121 position 312979571 entry 0.83726; EURGBP S23 position 313013965 entry 0.83713; EURGBP S71 position 313017103 entry 0.83728; EURGBP S29 position 313020871 entry 0.83744; EURGBP S101 position 313020875 entry 0.83745; EURGBP S78 position 313027041 entry 0.83721; NZDUSD S71 position 313098606 entry 0.53861; NZDUSD S134 position 313107199 entry 0.53869; NZDUSD S07 position 313107211 entry 0.53869; NZDUSD S127 position 313122095 entry 0.53881; AUDUSD S66 position 313220891 entry 0.6518; AUDUSD S08 position 313220898 entry 0.6518; EURJPY S127 position 313235853 entry 173.309.
Band hui trades ka last verified hisaab (18:30 PKT, carry-over shamil): 247 closed, 84 win, 147 loss, 16 breakeven/small, net -€28.43 (top-up shamil nahi); us ke baad band honay wali trades aglay hisaab mein shamil hongi (open 19:31 ke 110 se scan se pehle 49 reh gaya tha, yani kai trades TP/SL par band huin).
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (orders se pehle bid 3642.76 / ask 3642.86). USDJPY par sirf 1 non-duplicate setup mila, baaki har pair par 2 — kul 21 nayi TEST trades fill huin, sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000), koi unit galti nahi mili. Order-history numbering check error diya, is liye journal ke last number -231 se -232 shuru kiya; sab clientOrderIds fill confirm hue, koi takraav nahi hua:
- EURUSD S08 SELL TEST 0.01 lot, entry 1.07107, SL 1.07207, TP 1.06907, position 313271835, MUSE-MAX-20261224-232. Wajah: M15 bearish engulfing. Result: open.
- EURUSD S127 BUY TEST 0.01 lot, entry 1.07107, SL 1.07007, TP 1.07307, position 313271858, MUSE-MAX-20261224-233. Wajah: prev 4H high break. Result: open.
- GBPUSD S73 SELL TEST 0.01 lot, entry 1.2812, SL 1.2822, TP 1.2792, position 313271881, MUSE-MAX-20261224-234. Wajah: M15 stoch cross down 71. Result: open.
- GBPUSD S07 SELL TEST 0.01 lot, entry 1.2812, SL 1.2822, TP 1.2792, position 313271902, MUSE-MAX-20261224-235. Wajah: M5 inside bar break down. Result: open.
- USDJPY S78 BUY TEST 0.01 lot, entry 161.935, SL 161.835, TP 162.135, position 313271916, MUSE-MAX-20261224-236. Wajah: M15 Bollinger middle cross up. Result: open.
- AUDUSD S08 SELL TEST 0.01 lot, entry 0.65292, SL 0.65392, TP 0.65092, position 313271934, MUSE-MAX-20261224-237. Wajah: M15 bearish engulfing. Result: open.
- AUDUSD S127 BUY TEST 0.01 lot, entry 0.65292, SL 0.65192, TP 0.65492, position 313271963, MUSE-MAX-20261224-238. Wajah: prev 4H high break. Result: open.
- USDCAD S134 SELL TEST 0.01 lot, entry 1.43232, SL 1.43332, TP 1.43032, position 313271987, MUSE-MAX-20261224-239. Wajah: H4 Donchian20 break down. Result: open.
- USDCAD S23 BUY TEST 0.01 lot, entry 1.43234, SL 1.43134, TP 1.43434, position 313272010, MUSE-MAX-20261224-240. Wajah: H1 pin bar low rejection. Result: open.
- EURJPY S126 BUY TEST 0.01 lot, entry 173.429, SL 173.329, TP 173.629, position 313272032, MUSE-MAX-20261224-241. Wajah: prev hour high break. Result: open.
- EURJPY S134 BUY TEST 0.01 lot, entry 173.43, SL 173.33, TP 173.63, position 313272046, MUSE-MAX-20261224-242. Wajah: H1 Donchian20 break up. Result: open.
- GBPJPY S126 BUY TEST 0.01 lot, entry 207.429, SL 207.329, TP 207.629, position 313272067, MUSE-MAX-20261224-243. Wajah: prev hour high break. Result: open.
- GBPJPY S134 BUY TEST 0.01 lot, entry 207.429, SL 207.329, TP 207.629, position 313272085, MUSE-MAX-20261224-244. Wajah: H1 Donchian20 break up. Result: open.
- USDCHF S127 SELL TEST 0.01 lot, entry 0.86212, SL 0.86312, TP 0.86012, position 313272106, MUSE-MAX-20261224-245. Wajah: prev 4H low break. Result: open.
- USDCHF S134 SELL TEST 0.01 lot, entry 0.86213, SL 0.86313, TP 0.86013, position 313272124, MUSE-MAX-20261224-246. Wajah: H4 Donchian20 break down. Result: open.
- NZDUSD S29 SELL TEST 0.01 lot, entry 0.53978, SL 0.54078, TP 0.53778, position 313272141, MUSE-MAX-20261224-247. Wajah: M5 MACD hist flip down. Result: open.
- NZDUSD S31 SELL TEST 0.01 lot, entry 0.53978, SL 0.54078, TP 0.53778, position 313272157, MUSE-MAX-20261224-248. Wajah: H1 Bollinger upper tag shift down. Result: open.
- EURGBP S126 SELL TEST 0.01 lot, entry 0.83605, SL 0.83705, TP 0.83405, position 313272175, MUSE-MAX-20261224-249. Wajah: prev hour low break. Result: open.
- EURGBP S127 SELL TEST 0.01 lot, entry 0.83606, SL 0.83706, TP 0.83406, position 313272201, MUSE-MAX-20261224-250. Wajah: prev 4H low break. Result: open.
- XAUUSD S71 BUY TEST volume 100 (1 oz), entry 3640.88, SL 3636.88, TP 3648.88, position 313272224, MUSE-MAX-20261224-251. Wajah: M15 MACD hist flip up. Result: open.
- XAUUSD S73 SELL TEST volume 100 (1 oz), entry 3640.91, SL 3644.91, TP 3632.91, position 313272242, MUSE-MAX-20261224-252. Wajah: M15 stoch cross down 63. Result: open.
Per-strategy open (executed sirf, kul 70): S127 7, S73 6, S08 6, S29 5, S134 5, S71 4, S23 3, S78 3, S07 3, S126 3, S76 2, S60 2, S66 2, S69 2, S55 2, S112 1, S70 1, S99 1, S74 1, S121 1, S77 1, S111 1, S101 1, S67 1, S26 1, S52 1, S138 1, S02 1, S59 1, S31 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi. Raat 22:00 PKT one-time close-out sab open positions band kar dega, weekend flat rahega.

## 2026-12-24 20:55 PKT — Evening scan (maximum-trades, Christmas Eve)
Executed pehle — aaj kul 274 taken (252 pehle + 22 nayi is scan mein -253 se -274), kul 82 open, balance €60,874.93 (demo €60,000 top-up shamil), equity €60,889.02, free margin €60,143.97, login 5944336 demo verify. Christmas Eve hai — thin market, spreads tight the, system waisa hi chala, koi holiday mode nahi; aaj 22:00 PKT one-time close-out exception laagu hoga (sab positions band, weekend flat), us se pehle maximum-trades bilkul waisa hi, 22:00 ke baad koi nayi entry nahi hogi.
Aaj band hui trades (carry-over shamil, deals se verified, 21:00 PKT tak): 363 closed, 119 win, 222 loss, 22 breakeven/small, net -€65.89 (top-up shamil nahi). Per-strategy closed (journal-mapped 276/363) best: S23 GOLD 2W/0L +€14.93, S126 GOLD 2W/0L +€14.91, S26 GOLD +€7.48, S52 GOLD +€7.33, S134 GOLD +€7.23; worst: S29 3W/17L -€12.42, S138 0W/7L -€8.81, S77 0W/5L -€8.68, S60 GOLD -€8.58, S73 GOLD -€8.16, S73 7W/18L -€7.51. Loss pattern: S29/S138/S73 baar baar SL kha rahe hain — Muhammad ke no-change faislay ke mutabiq system waisa hi chal raha hai, koi rule change nahi kiya.
Breakeven: 2 trades ka SL entry par move hua (+10 pips se zyada par), TP waisa hi resend hua — USDJPY S55 BUY position 313235801 entry 161.869; AUDUSD S08 SELL position 313271934 entry 0.65292.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (orders se pehle bid 3634.99 / ask 3635.15). Har pair par 2 setups, kul 22 nayi TEST trades fill huin, sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000), koi unit galti nahi mili, anti-exact-duplicate check open trades ke against hua:
- EURUSD S23 SELL TEST 0.01 lot, entry 1.07027, SL 1.07127, TP 1.06827, position 313287001, MUSE-MAX-20261224-253. Wajah: H4 pin bar high rejection. Result: open.
- EURUSD S69 SELL TEST 0.01 lot, entry 1.07027, SL 1.07127, TP 1.06827, position 313287006, MUSE-MAX-20261224-254. Wajah: H4 RSI50 cross down 45. Result: open.
- GBPUSD S127 BUY TEST 0.01 lot, entry 1.27947, SL 1.27847, TP 1.28147, position 313287013, MUSE-MAX-20261224-255. Wajah: prev 4H high break. Result: open.
- GBPUSD S23 SELL TEST 0.01 lot, entry 1.27946, SL 1.28046, TP 1.27746, position 313287024, MUSE-MAX-20261224-256. Wajah: H4 pin bar high rejection. Result: open.
- USDJPY S126 BUY TEST 0.01 lot, entry 161.985, SL 161.885, TP 162.185, position 313287034, MUSE-MAX-20261224-257. Wajah: prev hour high break. Result: open.
- USDJPY S23 BUY TEST 0.01 lot, entry 161.985, SL 161.885, TP 162.185, position 313287040, MUSE-MAX-20261224-258. Wajah: H4 pin bar low rejection. Result: open.
- AUDUSD S126 SELL TEST 0.01 lot, entry 0.65182, SL 0.65282, TP 0.64982, position 313287046, MUSE-MAX-20261224-259. Wajah: prev hour low break. Result: open.
- AUDUSD S134 SELL TEST 0.01 lot, entry 0.65182, SL 0.65282, TP 0.64982, position 313287055, MUSE-MAX-20261224-260. Wajah: M5 Donchian20 break down. Result: open.
- USDCAD S08 BUY TEST 0.01 lot, entry 1.43449, SL 1.43349, TP 1.43649, position 313287062, MUSE-MAX-20261224-261. Wajah: H1 bullish engulfing. Result: open.
- USDCAD S126 BUY TEST 0.01 lot, entry 1.43449, SL 1.43349, TP 1.43649, position 313287068, MUSE-MAX-20261224-262. Wajah: prev hour high break. Result: open.
- EURJPY S08 SELL TEST 0.01 lot, entry 173.356, SL 173.456, TP 173.156, position 313287077, MUSE-MAX-20261224-263. Wajah: M15 bearish engulfing. Result: open.
- EURJPY S07 SELL TEST 0.01 lot, entry 173.356, SL 173.456, TP 173.156, position 313287089, MUSE-MAX-20261224-264. Wajah: M15 inside bar break down. Result: open.
- GBPJPY S127 BUY TEST 0.01 lot, entry 207.22, SL 207.12, TP 207.42, position 313287100, MUSE-MAX-20261224-265. Wajah: prev 4H high break. Result: open.
- GBPJPY S134 BUY TEST 0.01 lot, entry 207.217, SL 207.117, TP 207.417, position 313287109, MUSE-MAX-20261224-266. Wajah: H4 Donchian20 break up. Result: open.
- USDCHF S07 SELL TEST 0.01 lot, entry 0.86282, SL 0.86382, TP 0.86082, position 313287120, MUSE-MAX-20261224-267. Wajah: H4 inside bar break down. Result: open.
- USDCHF S70 BUY TEST 0.01 lot, entry 0.86283, SL 0.86183, TP 0.86483, position 313287128, MUSE-MAX-20261224-268. Wajah: H1 RSI30 bounce 40. Result: open.
- NZDUSD S08 SELL TEST 0.01 lot, entry 0.53889, SL 0.53989, TP 0.53689, position 313287133, MUSE-MAX-20261224-269. Wajah: H1 bearish engulfing. Result: open.
- NZDUSD S126 SELL TEST 0.01 lot, entry 0.53889, SL 0.53989, TP 0.53689, position 313287138, MUSE-MAX-20261224-270. Wajah: prev hour low break. Result: open.
- EURGBP S23 BUY TEST 0.01 lot, entry 0.83658, SL 0.83558, TP 0.83858, position 313287145, MUSE-MAX-20261224-271. Wajah: H1 pin bar low rejection. Result: open.
- EURGBP S31 BUY TEST 0.01 lot, entry 0.8366, SL 0.8356, TP 0.8386, position 313287151, MUSE-MAX-20261224-272. Wajah: H1 Bollinger lower tag shift up. Result: open.
- XAUUSD S127 SELL TEST volume 100 (1 oz), entry 3634.98, SL 3638.98, TP 3626.98, position 313287156, MUSE-MAX-20261224-273. Wajah: prev 4H low break. Result: open.
- XAUUSD S29 SELL TEST volume 100 (1 oz), entry 3634.9, SL 3638.9, TP 3626.9, position 313287163, MUSE-MAX-20261224-274. Wajah: M15 MACD hist flip down. Result: open.
Per-strategy open (executed sirf, kul 82): S127 8, S08 7, S73 6, S23 6, S29 6, S126 6, S07 5, S134 5, S71 3, S78 3, S69 3, S70 2, S76 2, S60 2, S55 2, S31 2, S112 1, S99 1, S74 1, S121 1, S77 1, S111 1, S101 1, S67 1, S26 1, S52 1, S138 1, S66 1, S02 1, S59 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi. Raat 22:00 PKT one-time close-out sab open positions band kar dega, weekend flat rahega.

## 2026-12-24 21:02 PKT — Maximum-trades scan (London/New York, wake 20:55 PKT)
Executed pehle — aaj kul 296 taken (274 pehle + 22 nayi is scan mein -275 se -296), kul 103 open, balance €60,882.49 (demo €60,000 top-up shamil), equity €60,893.27, free margin €59,962.64, login 5944336 demo verify. Christmas Eve hai — thin market, system waisa hi chala; aaj 22:00 PKT one-time close-out exception laagu hoga (sab positions band, weekend flat), us se pehle maximum-trades bilkul waisa hi, 22:00 ke baad koi nayi entry nahi hogi.
Breakeven: 3 trades ka SL entry par move hua, TP waisa hi resend hua — GBPUSD S73 SELL position 313271881 entry 1.2812 (+10 pips se zyada), GBPUSD S07 SELL position 313271902 entry 1.2812 (+10 pips se zyada), XAUUSD S73 SELL position 313272242 entry 3640.91 (+$4 se zyada).
Band hui trades ka last verified hisaab (18:30 PKT, carry-over shamil): 247 closed, 84 win, 147 loss, 16 breakeven/small, net -€28.43 (top-up shamil nahi); us ke baad band honay wali trades aglay hisaab mein shamil hongi.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (orders se pehle bid 3634.70 / ask 3634.74). Scan ke darmiyan doosri wake ne -253 se -274 trades laga dein, is liye jo setups pehle se open same pair+strategy+direction par theen woh badli gayin (AUDUSD S134 SELL, GBPJPY S134 BUY, XAUUSD S127 SELL) aur numbering order-history se confirm karke -275 se shuru hui — koi clientOrderId takraav nahi hua. Ek galti plain likhi hai: GBPJPY par replacement S126 BUY pehle se selected S126 BUY se exact-duplicate ban gaya, is liye -287 aur -288 dono GBPJPY S126 BUY same level par fill hue (anti-exact-duplicate rule toota, meri replacement checking ki galti). Har pair par 2, kul 22 nayi TEST trades fill huin, sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000), koi unit galti nahi mili:
- EURUSD S08 BUY TEST 0.01 lot, entry 1.07037, SL 1.06937, TP 1.07237, position 313287508, MUSE-MAX-20261224-275. Wajah: H4 bullish engulfing. Result: open.
- EURUSD S134 BUY TEST 0.01 lot, entry 1.07041, SL 1.06941, TP 1.07241, position 313287522, MUSE-MAX-20261224-276. Wajah: H1 Donchian20 break up. Result: open.
- GBPUSD S08 BUY TEST 0.01 lot, entry 1.2795, SL 1.2785, TP 1.2815, position 313287538, MUSE-MAX-20261224-277. Wajah: H4 bullish engulfing. Result: open.
- GBPUSD S134 BUY TEST 0.01 lot, entry 1.27953, SL 1.27853, TP 1.28153, position 313287553, MUSE-MAX-20261224-278. Wajah: H1 Donchian20 break up. Result: open.
- USDJPY S134 BUY TEST 0.01 lot, entry 161.994, SL 161.894, TP 162.194, position 313287580, MUSE-MAX-20261224-279. Wajah: M5 Donchian20 break up. Result: open.
- USDJPY S126 SELL TEST 0.01 lot, entry 161.994, SL 162.094, TP 161.794, position 313287602, MUSE-MAX-20261224-280. Wajah: prev hour low break. Result: open.
- AUDUSD S134 BUY TEST 0.01 lot, entry 0.65181, SL 0.65081, TP 0.65381, position 313287623, MUSE-MAX-20261224-281. Wajah: H1 Donchian20 break up. Result: open.
- AUDUSD S126 BUY TEST 0.01 lot, entry 0.65176, SL 0.65076, TP 0.65376, position 313287644, MUSE-MAX-20261224-282. Wajah: prev hour high break. Result: open.
- USDCAD S08 SELL TEST 0.01 lot, entry 1.43462, SL 1.43562, TP 1.43262, position 313287657, MUSE-MAX-20261224-283. Wajah: H4 bearish engulfing. Result: open.
- USDCAD S134 SELL TEST 0.01 lot, entry 1.43464, SL 1.43564, TP 1.43264, position 313287670, MUSE-MAX-20261224-284. Wajah: H1 Donchian20 break down. Result: open.
- EURJPY S23 SELL TEST 0.01 lot, entry 173.377, SL 173.477, TP 173.177, position 313287683, MUSE-MAX-20261224-285. Wajah: M15 pin bar high rejection. Result: open.
- EURJPY S67 BUY TEST 0.01 lot, entry 173.376, SL 173.276, TP 173.576, position 313287701, MUSE-MAX-20261224-286. Wajah: H4 EMA9/21 cross up. Result: open.
- GBPJPY S126 BUY TEST 0.01 lot, entry 207.217, SL 207.117, TP 207.417, position 313287719, MUSE-MAX-20261224-287. Wajah: prev hour high break. Result: open.
- GBPJPY S126 BUY TEST 0.01 lot, entry 207.217, SL 207.117, TP 207.417, position 313287730, MUSE-MAX-20261224-288. Wajah: prev hour high break. Result: open.
- USDCHF S08 SELL TEST 0.01 lot, entry 0.8629, SL 0.8639, TP 0.8609, position 313287745, MUSE-MAX-20261224-289. Wajah: H4 bearish engulfing. Result: open.
- USDCHF S126 SELL TEST 0.01 lot, entry 0.86289, SL 0.86389, TP 0.86089, position 313287756, MUSE-MAX-20261224-290. Wajah: prev hour low break. Result: open.
- NZDUSD S08 BUY TEST 0.01 lot, entry 0.5389, SL 0.5379, TP 0.5409, position 313287770, MUSE-MAX-20261224-291. Wajah: H4 bullish engulfing. Result: open.
- NZDUSD S134 SELL TEST 0.01 lot, entry 0.53887, SL 0.53987, TP 0.53687, position 313287778, MUSE-MAX-20261224-292. Wajah: M5 Donchian20 break down. Result: open.
- EURGBP S73 BUY TEST 0.01 lot, entry 0.83664, SL 0.83564, TP 0.83864, position 313287788, MUSE-MAX-20261224-293. Wajah: H4 stoch cross up 47. Result: open.
- EURGBP S31 SELL TEST 0.01 lot, entry 0.83662, SL 0.83762, TP 0.83462, position 313287796, MUSE-MAX-20261224-294. Wajah: H1 Bollinger upper tag shift down. Result: open.
- XAUUSD S08 SELL TEST volume 100 (1 oz), entry 3631.42, SL 3635.42, TP 3623.42, position 313287805, MUSE-MAX-20261224-295. Wajah: H4 bearish engulfing. Result: open.
- XAUUSD S138 SELL TEST volume 100 (1 oz), entry 3632.21, SL 3636.21, TP 3624.21, position 313287816, MUSE-MAX-20261224-296. Wajah: H4 NR7 break down. Result: open.
Per-strategy open (executed sirf, kul 103): S08 13, S134 11, S126 11, S127 8, S23 7, S73 6, S29 6, S07 5, S71 3, S78 3, S69 3, S31 3, S70 2, S76 2, S60 2, S67 2, S138 2, S55 2, S112 1, S99 1, S74 1, S121 1, S77 1, S111 1, S101 1, S26 1, S52 1, S66 1, S02 1, S59 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi. Raat 22:00 PKT one-time close-out sab open positions band kar dega, weekend flat rahega.

## 2026-12-24 21:20 PKT — Maximum-trades scan (London/New York, wake 21:14 PKT)
Executed pehle — aaj kul 318 taken (296 pehle + 22 nayi is scan mein -297 se -318), kul 118 open, balance €60,871.17 (demo €60,000 top-up shamil), equity €60,887.11, free margin €59,850.63, login 5944336 demo verify. Christmas Eve hai — thin market, spreads tight the, system waisa hi chala; aaj 22:00 PKT one-time close-out exception laagu hoga (sab positions band, weekend flat), us se pehle maximum-trades bilkul waisa hi, 22:00 ke baad koi nayi entry nahi hogi.
Breakeven: 4 GBPJPY trades ka SL entry par move hua (+10 pips se zyada par), TP waisa hi resend hua — S127 BUY position 313287100 entry 207.22; S134 BUY position 313287109 entry 207.217; S126 BUY position 313287719 entry 207.217; S126 BUY position 313287730 entry 207.217.
Band hui trades ka last verified hisaab (20:55 PKT scan, carry-over shamil): 363 closed, 119 win, 222 loss, 22 breakeven/small, net -€65.89 (top-up shamil nahi); us ke baad band honay wali trades aglay hisaab mein shamil hongi.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (orders se pehle bid 3634.49 / ask 3634.56). Har pair par 2, kul 22 nayi TEST trades fill huin, sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000), koi unit galti nahi mili, anti-exact-duplicate check open trades ke against hua (EURGBP S76 BUY pehle se open tha, is liye S27/S121 liye gaye):
- EURUSD S101 BUY TEST 0.01 lot, entry 1.0706, SL 1.0696, TP 1.0726, position 313299289, MUSE-MAX-20261224-297. Wajah: H4 marubozu. Result: open.
- EURUSD S31 SELL TEST 0.01 lot, entry 1.0706, SL 1.0716, TP 1.0686, position 313299308, MUSE-MAX-20261224-298. Wajah: H1 Bollinger upper tag shift down. Result: open.
- GBPUSD S31 SELL TEST 0.01 lot, entry 1.27997, SL 1.28097, TP 1.27797, position 313299331, MUSE-MAX-20261224-299. Wajah: H1 Bollinger upper tag shift down. Result: open.
- GBPUSD S138 BUY TEST 0.01 lot, entry 1.27997, SL 1.27897, TP 1.28197, position 313299352, MUSE-MAX-20261224-300. Wajah: M15 NR7 break up. Result: open.
- USDJPY S23 SELL TEST 0.01 lot, entry 162.023, SL 162.123, TP 161.823, position 313299373, MUSE-MAX-20261224-301. Wajah: H4 pin bar high rejection. Result: open.
- USDJPY S138 BUY TEST 0.01 lot, entry 162.026, SL 161.926, TP 162.226, position 313299389, MUSE-MAX-20261224-302. Wajah: H4 NR7 break up. Result: open.
- AUDUSD S08 BUY TEST 0.01 lot, entry 0.65203, SL 0.65103, TP 0.65403, position 313299416, MUSE-MAX-20261224-303. Wajah: H4 bullish engulfing. Result: open.
- AUDUSD S31 SELL TEST 0.01 lot, entry 0.65202, SL 0.65302, TP 0.65002, position 313299440, MUSE-MAX-20261224-304. Wajah: H1 Bollinger upper tag shift down. Result: open.
- USDCAD S31 BUY TEST 0.01 lot, entry 1.43438, SL 1.43338, TP 1.43638, position 313299459, MUSE-MAX-20261224-305. Wajah: H1 Bollinger lower tag shift up. Result: open.
- USDCAD S23 BUY TEST 0.01 lot, entry 1.43433, SL 1.43333, TP 1.43633, position 313299478, MUSE-MAX-20261224-306. Wajah: M15 pin bar low rejection. Result: open.
- EURJPY S101 BUY TEST 0.01 lot, entry 173.45, SL 173.35, TP 173.65, position 313299500, MUSE-MAX-20261224-307. Wajah: H4 marubozu. Result: open.
- EURJPY S31 SELL TEST 0.01 lot, entry 173.451, SL 173.551, TP 173.251, position 313299522, MUSE-MAX-20261224-308. Wajah: H1 Bollinger upper tag shift down. Result: open.
- GBPJPY S31 SELL TEST 0.01 lot, entry 207.347, SL 207.447, TP 207.147, position 313299542, MUSE-MAX-20261224-309. Wajah: H1 Bollinger upper tag shift down. Result: open.
- GBPJPY S101 BUY TEST 0.01 lot, entry 207.369, SL 207.269, TP 207.569, position 313299571, MUSE-MAX-20261224-310. Wajah: M15 marubozu. Result: open.
- USDCHF S31 BUY TEST 0.01 lot, entry 0.86249, SL 0.86149, TP 0.86449, position 313299595, MUSE-MAX-20261224-311. Wajah: H1 Bollinger lower tag shift up. Result: open.
- USDCHF S73 SELL TEST 0.01 lot, entry 0.86246, SL 0.86346, TP 0.86046, position 313299620, MUSE-MAX-20261224-312. Wajah: M15 stoch cross down 29. Result: open.
- NZDUSD S60 SELL TEST 0.01 lot, entry 0.53925, SL 0.54025, TP 0.53725, position 313299646, MUSE-MAX-20261224-313. Wajah: M5 pin bar high rejection. Result: open.
- NZDUSD S76 SELL TEST 0.01 lot, entry 0.53925, SL 0.54025, TP 0.53725, position 313299662, MUSE-MAX-20261224-314. Wajah: H4 CCI135 extreme shift back. Result: open.
- EURGBP S27 SELL TEST 0.01 lot, entry 0.83644, SL 0.83744, TP 0.83444, position 313299680, MUSE-MAX-20261224-315. Wajah: H1 EMA pullback trend down. Result: open.
- EURGBP S121 BUY TEST 0.01 lot, entry 0.83645, SL 0.83545, TP 0.83845, position 313299695, MUSE-MAX-20261224-316. Wajah: EMA stretch fade H1 CCI-99. Result: open.
- XAUUSD S08 SELL TEST volume 100 (1 oz), entry 3635.67, SL 3639.67, TP 3627.67, position 313299713, MUSE-MAX-20261224-317. Wajah: H4 bearish engulfing. Result: open.
- XAUUSD S73 BUY TEST volume 100 (1 oz), entry 3635.94, SL 3631.94, TP 3643.94, position 313299724, MUSE-MAX-20261224-318. Wajah: M15 stoch cross up 25. Result: open.
Per-strategy open (executed sirf, kul 118): S08 13, S134 11, S126 11, S31 10, S23 8, S127 8, S73 7, S29 6, S101 4, S07 4, S71 3, S76 3, S60 3, S78 3, S138 3, S70 2, S121 2, S67 2, S69 2, S55 2, S112 1, S99 1, S74 1, S77 1, S111 1, S26 1, S52 1, S66 1, S02 1, S59 1, S27 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi. Raat 22:00 PKT one-time close-out sab open positions band kar dega, weekend flat rahega.

## 2026-12-24 21:52 PKT — Evening report (maximum-trades, Christmas Eve, hisaab 21:55 PKT tak)
Executed sirf, koi signal data nahi. Session active, login 5944336 demo verify. Is report run ne koi nayi trade nahi kholi.
Aaj ki trades (2026-12-24 ko khuli): 318 taken, 235 band, 83 abhi open. Band: 61 win, 150 loss, 24 breakeven/small, net -€33.60, -30.15R (R = SL distance; forex SL 10/TP 20 pips, gold SL $4/TP $8). Win rate band trades par 61/235 = 26.0% (breakeven hata kar 61/211 = 28.9%) — 1:2 par break-even ke liye chahiye ~33%, aaj us se neeche raha.
Carry-over (kal ki khuli, aaj band): 155 band, 60 win, 79 loss, 16 breakeven/small, net -€47.41 (+23.34R — R aur EUR ka farq pair pip-value aur gold ke bare size ki wajah se hai, is liye dono alag likhe hain). Aaj kul band (carry-over shamil): 390, 121 win, 229 loss, 40 breakeven/small, net -€81.01, -6.81R.
Open kul 99 (83 aaj ki + 16 carry-over). Balance €60,859.81 (demo €60,000 top-up shamil hai, ye profit nahi), equity €60,879.69, free margin €59,979.72, floating +€19.88. Top-up ki zaroorat nahi.
Gold vs forex (aaj khuli, band): gold 27 band, 9 win, 14 loss, 4 breakeven/small, net +€9.87; forex 208 band, 52 win, 136 loss, 20 breakeven/small, net -€43.47. Aaj gold ne forex loss ka kuch hissa cover kiya, poora nahi.
Breakeven: 4 trades ka SL entry par move hua (+10 pips / gold +$4 se zyada par), TP waisa hi resend hua — XAUUSD S127 SELL position 313287156 entry 3634.98; USDJPY S23 SELL position 313299373 entry 162.023; EURJPY S31 SELL position 313299522 entry 173.451; XAUUSD S08 SELL position 313299713 entry 3635.67. Open trades ke SL/TP distances unit table se verify hue, koi unit galti nahi mili (forex SL10/TP20, JPY 10000/20000, gold 400000/800000; breakeven wali trades ka SL entry par hai).
Journal gap fix: overlap ki wajah se 14 executed trades (-109 se -122) din ke journal mein line se reh gayi theen, woh yahan mukammal likhi ja rahi hain (sab TEST, 0.01 lot):
- EURUSD S127 SELL TEST, entry 1.06752, SL 1.06852, TP 1.06552, position 313168714, MUSE-MAX-20261224-109. Wajah: prev 4H low break. Result: loss, exit 1.06853, net -€1.05 (-1.01R) — break follow-through nahi hua, price wapas upar gaya.
- EURUSD S126 SELL TEST, entry 1.06754, SL 1.06854, TP 1.06554, position 313168716, MUSE-MAX-20261224-110. Wajah: prev hour low break. Result: loss, exit 1.06854, net -€1.04 (-1.00R).
- GBPUSD S127 SELL TEST, entry 1.27582, SL 1.27682, TP 1.27382, position 313168719, MUSE-MAX-20261224-111. Wajah: prev 4H low break. Result: loss, exit 1.27682, net -€1.04 (-1.00R).
- GBPUSD S126 SELL TEST, entry 1.27582, SL 1.27682, TP 1.27382, position 313168722, MUSE-MAX-20261224-112. Wajah: prev hour low break. Result: loss, exit 1.27682, net -€1.04 (-1.00R).
- USDJPY S127 BUY TEST, entry 161.929, SL 161.829, TP 162.129, position 313168725, MUSE-MAX-20261224-113. Wajah: prev 4H high break. Result: open (21:55 PKT tak).
- USDJPY S73 SELL TEST, entry 161.929, SL 162.029, TP 161.729, position 313168726, MUSE-MAX-20261224-114. Wajah: H1 stoch cross down 87. Result: loss, exit 162.029, net -€0.66 (-1.00R).
- AUDUSD S66 SELL TEST, entry 0.65125, SL 0.65225, TP 0.64925, position 313168728, MUSE-MAX-20261224-115. Wajah: M15 EMA9/21 cross down. Result: loss, exit 0.65225, net -€0.99 (-1.00R).
- AUDUSD S71 SELL TEST, entry 0.65125, SL 0.65225, TP 0.64925, position 313168729, MUSE-MAX-20261224-116. Wajah: M5 MACD cross down. Result: loss, exit 0.65225, net -€0.99 (-1.00R).
- USDCAD S127 BUY TEST, entry 1.43616, SL 1.43516, TP 1.43816, position 313168733, MUSE-MAX-20261224-117. Wajah: prev 4H high break. Result: loss, exit 1.43516, net -€0.73 (-1.00R).
- USDCAD S126 BUY TEST, entry 1.43616, SL 1.43516, TP 1.43816, position 313168741, MUSE-MAX-20261224-118. Wajah: prev hour high break. Result: loss, exit 1.43516, net -€0.73 (-1.00R).
- EURJPY S69 SELL TEST, entry 172.833, SL 172.933, TP 172.633, position 313168742, MUSE-MAX-20261224-119. Wajah: H4 RSI50 cross down 48. Result: loss, exit 172.937, net -€0.70 (-1.04R).
- EURJPY S73 SELL TEST, entry 172.834, SL 172.934, TP 172.634, position 313168745, MUSE-MAX-20261224-120. Wajah: H4 stoch cross down 54. Result: loss, exit 172.937, net -€0.70 (-1.03R).
- GBPJPY S126 SELL TEST, entry 206.539, SL 206.639, TP 206.339, position 313168746, MUSE-MAX-20261224-121. Wajah: prev hour low break. Result: loss, exit 206.64, net -€0.68 (-1.01R).
- GBPJPY S69 SELL TEST, entry 206.541, SL 206.641, TP 206.341, position 313168749, MUSE-MAX-20261224-122. Wajah: M15 RSI50 cross down 48. Result: loss, exit 206.641, net -€0.68 (-1.00R).
Baaki sab aaj ki executed trades upar din bhar ke scan sections mein strategy/pair/direction/entry/SL/TP/TEST ke saath likhi hain; un ke band results upar ke hisaab aur neeche per-strategy table mein shamil hain. Win ki wajah aam tor par setup ka follow-through TP tak gaya; loss ki wajah setup ke khilaf reversal / Christmas Eve thin market mein 10-pip SL noise mein hit hona raha — khaas tor par S126/S73/S138/S55/S29 baar baar SL kha gaye. Muhammad ke no-change faislay (23 Dec) ke mutabiq koi rule change nahi kiya gaya, ye sirf pattern report hai.
Per-strategy aaj (aaj khuli trades; closed W/L/BE, open, net EUR, R) — best se worst:
- S23 GOLD: closed 2 (2W/0L/0BE), open 0, net €+14.93, +4.08R
- S126 GOLD: closed 1 (1W/0L/0BE), open 0, net €+7.56, +2.06R
- S26 GOLD: closed 1 (1W/0L/0BE), open 0, net €+7.48, +2.04R
- S52 GOLD: closed 1 (1W/0L/0BE), open 0, net €+7.33, +2.00R
- S134 GOLD: closed 2 (1W/0L/1BE), open 0, net €+7.23, +2.02R
- S26: closed 2 (2W/0L/0BE), open 1, net €+2.84, +4.02R
- S78: closed 6 (3W/3L/0BE), open 1, net €+2.53, +2.97R
- S08: closed 16 (6W/9L/1BE), open 12, net €+1.84, +2.94R
- S134: closed 14 (5W/8L/1BE), open 8, net €+1.03, +1.84R
- S52: closed 7 (2W/2L/3BE), open 1, net €+0.81, +1.99R
- S127: closed 13 (4W/6L/3BE), open 5, net €+0.56, +1.87R
- S69: closed 14 (5W/9L/0BE), open 2, net €+0.42, +0.97R
- S60: closed 6 (2W/3L/1BE), open 2, net €+0.08, +1.02R
- S31: closed 4 (2W/2L/0BE), open 9, net €+0.05, +2.09R
- S53: closed 2 (1W/1L/0BE), open 0, net €+0.02, +1.00R
- S02: closed 0 (0W/0L/0BE), open 1, net €+0.00, +0.00R
- S76: closed 0 (0W/0L/0BE), open 2, net €+0.00, +0.00R
- S59: closed 0 (0W/0L/0BE), open 1, net €+0.00, +0.00R
- S70: closed 0 (0W/0L/0BE), open 1, net €+0.00, +0.00R
- S27: closed 0 (0W/0L/0BE), open 1, net €+0.00, +0.00R
- S121: closed 0 (0W/0L/0BE), open 1, net €+0.00, +0.00R
- S70 GOLD: closed 1 (0W/0L/1BE), open 0, net €-0.01, +0.05R
- S08 GOLD: closed 3 (1W/2L/0BE), open 1, net €-0.42, +0.02R
- S127 GOLD: closed 3 (1W/2L/0BE), open 1, net €-0.67, -0.04R
- S77: closed 1 (0W/1L/0BE), open 0, net €-1.00, -1.00R
- S101: closed 2 (0W/2L/0BE), open 1, net €-1.36, -2.01R
- S67: closed 6 (2W/4L/0BE), open 1, net €-1.60, +0.04R
- S07: closed 3 (0W/3L/0BE), open 4, net €-2.55, -3.06R
- S74: closed 4 (0W/3L/1BE), open 0, net €-2.79, -3.02R
- S23: closed 23 (7W/15L/1BE), open 6, net €-2.94, -1.36R
- S56: closed 3 (0W/3L/0BE), open 0, net €-3.16, -3.00R
- S71: closed 9 (2W/7L/0BE), open 1, net €-3.59, -3.11R
- S69 GOLD: closed 1 (0W/1L/0BE), open 0, net €-3.93, -1.00R
- S29 GOLD: closed 1 (0W/1L/0BE), open 1, net €-3.94, -1.00R
- S143 GOLD: closed 1 (0W/1L/0BE), open 0, net €-3.96, -1.01R
- S71 GOLD: closed 1 (0W/1L/0BE), open 0, net €-4.22, -1.09R
- S138 GOLD: closed 3 (0W/1L/2BE), open 0, net €-4.32, -1.01R
- S29: closed 13 (2W/10L/1BE), open 4, net €-4.54, -6.19R
- S73 GOLD: closed 4 (1W/3L/0BE), open 0, net €-4.61, -1.06R
- S66: closed 6 (0W/5L/1BE), open 1, net €-4.85, -5.12R
- S73: closed 21 (4W/15L/2BE), open 4, net €-5.27, -7.19R
- S138: closed 7 (0W/6L/1BE), open 2, net €-5.56, -6.05R
- S55: closed 8 (0W/6L/2BE), open 1, net €-6.18, -6.14R
- S126: closed 18 (3W/13L/2BE), open 7, net €-8.26, -7.51R
- S60 GOLD: closed 2 (0W/2L/0BE), open 0, net €-8.58, -2.20R
Lesson of the day: Christmas Eve thin market mein bhi maximum-trades waisa hi chala jaisa Muhammad ne kaha tha; gold aaj phir forex se behtar raha (+€9.87 vs -€43.47 band hisaab mein), aur indicator/break families S126, S73, S138, S55, S29 sab se zyada loss de gaye. Ye data test record mein shamil hai, rule change Muhammad ke tap ke baghair nahi hoga.
Christmas close-out: aaj 22:00 PKT se one-time exception shuru hoga — one-time close-out job sab open positions band karke weekend flat rakhega, 23:15 PKT verify/retry backstop hai. Fri 25 Dec market band hai, koi nayi entry nahi hogi. Mon 2026-12-28 04:00 PKT exception khatm, maximum-trades waisa hi resume hoga. Is report ke baad band honay wali trades close-out hisaab mein aayengi, is liye upar ka hisaab 21:55 PKT snapshot hai.

## 2026-12-24 21:56 PKT — Maximum-trades scan (London/New York, wake 21:51 PKT)
Executed pehle — aaj kul 340 taken (318 pehle + 22 nayi is scan mein -319 se -340), kul 121 open, balance €60,859.81 (demo €60,000 top-up shamil), equity €60,874.00, free margin €59,763.83, login 5944336 demo verify. Christmas Eve hai — thin market, system waisa hi chala; aaj 22:00 PKT one-time close-out exception laagu hoga (sab positions band, weekend flat), is scan ki saari entries 22:00 se pehle fill huin, us ke baad koi nayi entry nahi hogi.
Breakeven: USDJPY S126 TEST prev hour low break SELL position 313287602 entry 161.994 ka SL entry par move hua (+10 pips se zyada par), TP 161.794 waisa hi resend hua.
Band hui trades ka last verified hisaab (20:55 PKT scan, carry-over shamil): 363 closed, 119 win, 222 loss, 22 breakeven/small, net -€65.89 (top-up shamil nahi); us ke baad band honay wali trades aglay hisaab mein shamil hongi.
11 pairs H4/H1/M15/M5 scan hue. Gold cTrader spot par confirm hua (orders se pehle bid 3631.57 / ask 3631.62). Har pair par 2, kul 22 nayi TEST trades fill huin, sab fills aur SL/TP units get_positions se verify hue (forex SL10/TP20 pips units 100/200, JPY 10000/20000, gold SL $4/TP $8 units 400000/800000), koi unit galti nahi mili, anti-exact-duplicate check open trades ke against hua:
- EURUSD S70 SELL TEST 0.01 lot, entry 1.07073, SL 1.07173, TP 1.06873, position 313324600, MUSE-MAX-20261224-319. Wajah: H1 RSI74 bounce 61. Result: open.
- EURUSD S77 SELL TEST 0.01 lot, entry 1.07074, SL 1.07174, TP 1.06874, position 313324617, MUSE-MAX-20261224-320. Wajah: H1 WilliamsR extreme shift back. Result: open.
- GBPUSD S70 SELL TEST 0.01 lot, entry 1.27958, SL 1.28058, TP 1.27758, position 313324638, MUSE-MAX-20261224-321. Wajah: H1 RSI75 bounce 60. Result: open.
- GBPUSD S77 SELL TEST 0.01 lot, entry 1.27958, SL 1.28058, TP 1.27758, position 313324654, MUSE-MAX-20261224-322. Wajah: H1 WilliamsR extreme shift back. Result: open.
- USDJPY S08 SELL TEST 0.01 lot, entry 161.854, SL 161.954, TP 161.654, position 313324670, MUSE-MAX-20261224-323. Wajah: H4 bearish engulfing. Result: open.
- USDJPY S127 SELL TEST 0.01 lot, entry 161.852, SL 161.952, TP 161.652, position 313324686, MUSE-MAX-20261224-324. Wajah: prev 4H low break. Result: open.
- AUDUSD S23 SELL TEST 0.01 lot, entry 0.65219, SL 0.65319, TP 0.65019, position 313324696, MUSE-MAX-20261224-325. Wajah: H4 pin bar high rejection. Result: open.
- AUDUSD S77 SELL TEST 0.01 lot, entry 0.65219, SL 0.65319, TP 0.65019, position 313324717, MUSE-MAX-20261224-326. Wajah: H4 WilliamsR extreme shift back. Result: open.
- USDCAD S77 BUY TEST 0.01 lot, entry 1.43416, SL 1.43316, TP 1.43616, position 313324737, MUSE-MAX-20261224-327. Wajah: H4 WilliamsR extreme shift back. Result: open.
- USDCAD S70 BUY TEST 0.01 lot, entry 1.43415, SL 1.43315, TP 1.43615, position 313324752, MUSE-MAX-20261224-328. Wajah: H1 RSI24 bounce 45. Result: open.
- EURJPY S23 BUY TEST 0.01 lot, entry 173.302, SL 173.202, TP 173.502, position 313324768, MUSE-MAX-20261224-329. Wajah: H4 pin bar low rejection. Result: open.
- EURJPY S126 SELL TEST 0.01 lot, entry 173.297, SL 173.397, TP 173.097, position 313324785, MUSE-MAX-20261224-330. Wajah: prev hour low break. Result: open.
- GBPJPY S134 BUY TEST 0.01 lot, entry 207.082, SL 206.982, TP 207.282, position 313324801, MUSE-MAX-20261224-331. Wajah: H4 Donchian20 break up. Result: open.
- GBPJPY S127 BUY TEST 0.01 lot, entry 207.083, SL 206.983, TP 207.283, position 313324824, MUSE-MAX-20261224-332. Wajah: prev 4H high break. Result: open.
- USDCHF S77 BUY TEST 0.01 lot, entry 0.86238, SL 0.86138, TP 0.86438, position 313324834, MUSE-MAX-20261224-333. Wajah: H1 WilliamsR extreme shift back. Result: open.
- USDCHF S121 BUY TEST 0.01 lot, entry 0.86239, SL 0.86139, TP 0.86439, position 313324849, MUSE-MAX-20261224-334. Wajah: H1 EMA stretch fade 1.7ATR. Result: open.
- NZDUSD S23 BUY TEST 0.01 lot, entry 0.53943, SL 0.53843, TP 0.54143, position 313324864, MUSE-MAX-20261224-335. Wajah: H4 pin bar low rejection. Result: open.
- NZDUSD S77 SELL TEST 0.01 lot, entry 0.53942, SL 0.54042, TP 0.53742, position 313324875, MUSE-MAX-20261224-336. Wajah: H4 WilliamsR extreme shift back. Result: open.
- EURGBP S77 BUY TEST 0.01 lot, entry 0.83684, SL 0.83584, TP 0.83884, position 313324883, MUSE-MAX-20261224-337. Wajah: H1 WilliamsR extreme shift back. Result: open.
- EURGBP S55 SELL TEST 0.01 lot, entry 0.83683, SL 0.83783, TP 0.83483, position 313324892, MUSE-MAX-20261224-338. Wajah: M5 RSI75 bounce 64. Result: open.
- XAUUSD S76 SELL TEST volume 100 (1 oz), entry 3631.56, SL 3635.56, TP 3623.56, position 313324908, MUSE-MAX-20261224-339. Wajah: H4 CCI144 extreme shift back. Result: open.
- XAUUSD S77 SELL TEST volume 100 (1 oz), entry 3631.67, SL 3635.67, TP 3623.67, position 313324920, MUSE-MAX-20261224-340. Wajah: H4 WilliamsR extreme shift back. Result: open.
Per-strategy open (executed sirf, kul 121): S08 14, S23 10, S77 9, S134 9, S31 9, S127 8, S126 8, S29 6, S70 5, S73 5, S76 4, S07 4, S71 3, S60 3, S121 3, S101 2, S78 2, S138 2, S69 2, S55 2, S112 1, S99 1, S74 1, S111 1, S67 1, S26 1, S52 1, S66 1, S02 1, S59 1, S27 1.
Correlation note: kai pairs par dono taraf exposure open hai — max mode mein logged hai, skip nahi. Free margin kaafi hai, top-up ki zaroorat nahi. Raat 22:00 PKT one-time close-out sab open positions band kar dega, weekend flat rahega.

## 2026-12-24 22:00–22:08 PKT — One-time Christmas close-out
Muhammad ki instruction (Thu 08:31 PKT) par one-time close-out: session active, login 5944336 demo verify, is run ne koi nayi trade nahi kholi, pending orders 0 the. 22:00 PKT par 120 positions open theen; paced batches mein is job ne 119 band keen aur 1 SL/TP par khud band hui — kul 120 closing deals, 0 opening. Close-out net +€12.61 (59 win, 52 loss, 9 breakeven/small; top-up shamil nahi). Final verify 22:08 PKT: open 0, pending 0 — account FLAT, weekend flat rahega. Balance/equity/free margin €60,871.75 (23 Dec ka €60,000 demo top-up shamil hai, profit nahi; top-up hata kar €871.75). Fri 25 Dec aur weekend koi entry nahi; Mon 2026-12-28 takreeban 04:00 PKT maximum-trades mode waisa hi resume hoga, koi permanent rule change nahi.

## 2026-12-24 22:21 PKT — Evening report final addendum (pura din, close-out ke baad)
Upar wala 21:55 PKT snapshot ke baad 21:56 scan ne 22 aur trades (-319 se -340) lagayen aur 22:00 close-out ne sab positions band kar deen, is liye final hisaab ye hai. Executed sirf.
Aaj ki trades final: 340 taken, 340 band, 0 open. Band classification (win = TP taraf >=+1.5R, loss = <=-0.5R, breakeven/small = darmiyan mein band, jin mein close-out par manual band hui trades shamil hain): 62 win, 166 loss, 112 breakeven/small, net -€28.82, -19.73R.
Carry-over (kal ki khuli, aaj band) final: 171 band, 60 win, 79 loss, 32 breakeven/small, net -€40.25, +31.97R. Aaj kul band (carry-over shamil): 511, 122 win, 245 loss, 144 breakeven/small, net -€69.07, +12.24R (R aur EUR ka farq pair pip-value/gold size ki wajah se hai).
Gold vs forex (aaj khuli): gold 32, 9 win, 14 loss, 9 breakeven/small, net +€16.61; forex 308, 53 win, 152 loss, 103 breakeven/small, net -€45.43.
Final balance/equity/free margin €60,871.75, open 0, pending 0 — weekend flat verify. Balance mein €60,000 demo top-up shamil hai (profit nahi); top-up hata kar €871.75.
Per-strategy final aaj (closed W/L/BE, net EUR, R) best se worst:
- S23 GOLD: closed 2 (2W/0L/0BE), net €+14.93, +4.08R
- S126 GOLD: closed 1 (1W/0L/0BE), net €+7.56, +2.06R
- S26 GOLD: closed 1 (1W/0L/0BE), net €+7.48, +2.04R
- S52 GOLD: closed 1 (1W/0L/0BE), net €+7.33, +2.00R
- S134 GOLD: closed 2 (1W/0L/1BE), net €+7.23, +2.02R
- S78: closed 7 (3W/3L/1BE), net €+3.17, +4.22R
- S08: closed 29 (6W/11L/12BE), net €+3.07, +5.24R
- S26: closed 3 (2W/0L/1BE), net €+2.70, +3.99R
- S134: closed 23 (5W/10L/8BE), net €+2.14, +4.22R
- S08 GOLD: closed 4 (1W/2L/1BE), net €+1.79, +0.65R
- S127 GOLD: closed 4 (1W/2L/1BE), net €+1.56, +0.60R
- S52: closed 8 (2W/2L/4BE), net €+0.61, +1.91R
- S02: closed 1 (0W/0L/1BE), net €+0.57, +0.65R
- S60: closed 8 (2W/3L/3BE), net €+0.29, +1.33R
- S77 GOLD: closed 1 (0W/0L/1BE), net €+0.23, +0.11R
- S53: closed 2 (1W/1L/0BE), net €+0.02, +1.00R
- S70 GOLD: closed 1 (0W/0L/1BE), net €-0.01, +0.05R
- S76 GOLD: closed 1 (0W/0L/1BE), net €-0.06, +0.03R
- S121: closed 2 (0W/0L/2BE), net €-0.09, +0.06R
- S59: closed 1 (0W/0L/1BE), net €-0.11, -0.01R
- S76: closed 2 (0W/0L/2BE), net €-0.18, -0.11R
- S07: closed 7 (0W/3L/4BE), net €-0.23, -0.33R
- S69: closed 16 (5W/10L/1BE), net €-0.26, +0.43R
- S27: closed 1 (0W/0L/1BE), net €-0.40, -0.25R
- S127: closed 20 (4W/8L/8BE), net €-0.93, +0.98R
- S101: closed 3 (0W/2L/1BE), net €-1.14, -1.67R
- S31: closed 13 (2W/2L/9BE), net €-1.27, +1.71R
- S67: closed 7 (2W/4L/1BE), net €-1.47, +0.23R
- S29 GOLD: closed 2 (0W/1L/1BE), net €-1.81, -0.39R
- S70: closed 4 (0W/2L/2BE), net €-1.96, -1.66R
- S71: closed 10 (2W/7L/1BE), net €-2.72, -2.14R
- S74: closed 4 (0W/3L/1BE), net €-2.79, -3.02R
- S77: closed 8 (0W/2L/6BE), net €-2.98, -2.51R
- S56: closed 3 (0W/3L/0BE), net €-3.16, -3.00R
- S23: closed 32 (8W/16L/8BE), net €-3.40, -0.15R
- S69 GOLD: closed 1 (0W/1L/0BE), net €-3.93, -1.00R
- S143 GOLD: closed 1 (0W/1L/0BE), net €-3.96, -1.01R
- S73: closed 25 (4W/15L/6BE), net €-4.01, -5.56R
- S71 GOLD: closed 1 (0W/1L/0BE), net €-4.22, -1.09R
- S138 GOLD: closed 3 (0W/1L/2BE), net €-4.32, -1.01R
- S29: closed 17 (2W/10L/5BE), net €-4.38, -5.76R
- S73 GOLD: closed 4 (1W/3L/0BE), net €-4.61, -1.06R
- S66: closed 7 (0W/5L/2BE), net €-4.84, -5.03R
- S138: closed 9 (0W/6L/3BE), net €-5.71, -5.98R
- S55: closed 10 (0W/6L/4BE), net €-6.30, -6.16R
- S60 GOLD: closed 2 (0W/2L/0BE), net €-8.58, -2.20R
- S126: closed 26 (3W/18L/5BE), net €-9.67, -8.24R
Lesson waisa hi hai jo 21:52 report mein likha: gold forex se behtar, S126/S55/S138/S66/S29 sab se zyada loss wali families. Koi rule change nahi — Muhammad ke no-change faislay par system waisa hi chalega, Mon 2026-12-28 takreeban 04:00 PKT maximum-trades resume hoga.

## 2026-12-24 23:14 PKT — One-time Christmas close-out verify/retry (23:15 PKT backstop)
Session active, login 5944336 demo verify. Is run ne koi nayi trade/order nahi khola.
Verify: open positions 0, pending orders 0 — account FLAT verify ho gaya, is retry mein band karne ko kuch nahi mila (22:00 PKT close-out ne sab 120 positions pehle hi band kar di theen). Balance €60,871.75, equity €60,871.75, free margin €60,871.75. Is balance mein 23 Dec ka €60,000 demo top-up shamil hai (ye profit nahi); top-up hata kar balance €871.75 hai.
Weekend flat rahega. Fri 25 Dec aur weekend koi nayi entry nahi hogi. One-time exception Mon 2026-12-28 takreeban 04:00 PKT khatm hoga aur maximum-trades mode waisa hi resume hoga — koi permanent rule change nahi.

## 2026-12-25 09:34 PKT — Morning scan, Christmas close-out window (reporting/management only)
Executed pehle — aaj 0 taken, 0 win, 0 loss, 0 breakeven, 0 open, pending orders 0. Balance €60,871.75, equity €60,871.75, free margin €60,871.75. Session active, login 5944336 demo verify. Is balance mein 23 Dec ka €60,000 demo top-up shamil hai (ye profit nahi); top-up hata kar balance €871.75 hai.
One-time Christmas close-out exception laagu hai (Thu 2026-12-24 22:00 PKT se Mon 2026-12-28 takreeban 04:00 PKT tak): koi nayi entry/order nahi khola gaya. Fri 25 Dec market band hai, normal Friday 18:23 close-out aaj nahi ho sakta — account pehle se flat hai. Overnight: Thu 22:00 PKT close-out ne sab 120 positions band kar di theen (net +€12.61), aaj 00:00 PKT ke baad koi deal nahi hui. Per-strategy aaj khaali hai — 0 executed trades. Weekend flat, Mon 2026-12-28 takreeban 04:00 PKT maximum-trades waisa hi resume hoga.

## 2026-12-25 13:27 PKT — London scan, Christmas close-out window (reporting/management only)
Executed pehle — aaj 0 taken, 0 win, 0 loss, 0 breakeven, 0 open, pending orders 0. Balance €60,871.75, equity €60,871.75, free margin €60,871.75. Session active, login 5944336 demo verify. Is balance mein 23 Dec ka €60,000 demo top-up shamil hai (ye profit nahi); top-up hata kar balance €871.75 hai.
One-time Christmas close-out exception laagu hai (Thu 2026-12-24 22:00 PKT se Mon 2026-12-28 takreeban 04:00 PKT tak): koi nayi entry/order nahi khola gaya. Fri 25 Dec market band hai, normal Friday 18:23 close-out aaj nahi ho sakta — account flat hai, band karne ko kuch nahi mila. Per-strategy aaj khaali hai — 0 executed trades. Weekend flat, Mon 2026-12-28 takreeban 04:00 PKT maximum-trades waisa hi resume hoga.

## 2026-12-25 16:58 PKT — Afternoon scan, Christmas close-out window (reporting/management only)
Executed pehle — aaj 0 taken, 0 win, 0 loss, 0 breakeven, 0 open, pending orders 0. Balance €60,871.75, equity €60,871.75, free margin €60,871.75. Session active, login 5944336 demo verify. Is balance mein 23 Dec ka €60,000 demo top-up shamil hai (ye profit nahi); top-up hata kar balance €871.75 hai.
One-time Christmas close-out exception laagu hai (Thu 2026-12-24 22:00 PKT se Mon 2026-12-28 takreeban 04:00 PKT tak): koi nayi entry/order nahi khola gaya. Fri 25 Dec market band hai, normal Friday 18:23 close-out aaj nahi ho sakta — account flat hai, band karne ko kuch nahi mila. Per-strategy aaj khaali hai — 0 executed trades. Weekend flat, Mon 2026-12-28 takreeban 04:00 PKT maximum-trades waisa hi resume hoga.

## 2026-12-25 18:23 PKT — New York check / Friday close-out time, Christmas close-out window (reporting/management only)
Executed pehle — aaj 0 taken, 0 win, 0 loss, 0 breakeven, 0 open, pending orders 0. Balance €60,871.75, equity €60,871.75, free margin €60,871.75. Session active, login 5944336 demo verify. Is balance mein 23 Dec ka €60,000 demo top-up shamil hai (ye profit nahi); top-up hata kar balance €871.75 hai.
One-time Christmas close-out exception laagu hai (Thu 2026-12-24 22:00 PKT se Mon 2026-12-28 takreeban 04:00 PKT tak): koi nayi entry/order nahi khola gaya. Ye normal Friday 18:23 PKT close-out ka time hai lekin Fri 25 Dec market band hai, is liye close-out nahi ho sakta — account flat hai, band karne ko kuch nahi mila. Per-strategy aaj khaali hai — 0 executed trades. Weekend flat, Mon 2026-12-28 takreeban 04:00 PKT maximum-trades waisa hi resume hoga.

## 2026-12-25 20:56 PKT — Evening scan, Christmas close-out window (reporting/management only)
Executed pehle — aaj 0 taken, 0 win, 0 loss, 0 breakeven, 0 open, pending orders 0. Balance €60,871.75, equity €60,871.75, free margin €60,871.75. Session active, login 5944336 demo verify. Is balance mein 23 Dec ka €60,000 demo top-up shamil hai (ye profit nahi); top-up hata kar balance €871.75 hai.
One-time Christmas close-out exception laagu hai (Thu 2026-12-24 22:00 PKT se Mon 2026-12-28 takreeban 04:00 PKT tak), aur Friday evening bhi hai: koi nayi entry/order nahi khola gaya. Fri 25 Dec market band hai — account flat hai, band karne ko kuch nahi mila. Per-strategy aaj khaali hai — 0 executed trades. Weekend flat, Mon 2026-12-28 takreeban 04:00 PKT maximum-trades waisa hi resume hoga.

## 2026-12-25 21:52 PKT — Evening report + Friday weekly review, Christmas close-out window (reporting/management only)
Executed pehle — aaj 0 taken, 0 win, 0 loss, 0 breakeven, 0 open, pending orders 0. Balance €60,871.75, equity €60,871.75, free margin €60,871.75. Session active, login 5944336 demo verify. Is balance mein 23 Dec ka €60,000 demo top-up shamil hai (ye profit nahi); top-up hata kar balance €871.75 hai. Aaj get_deals aur get_order_history dono khaali hain — koi deal/order nahi hua, is liye breakeven move ya SL/TP unit check ke liye koi open trade nahi tha.
One-time Christmas close-out exception laagu hai (Thu 2026-12-24 22:00 PKT se Mon 2026-12-28 takreeban 04:00 PKT tak): is report run ne koi nayi trade/order nahi khola. Fri 25 Dec market band raha, account pehle se flat tha, band karne ko koi position nahi mili. Weekend flat rahega; Mon 2026-12-28 takreeban 04:00 PKT exception khatm hoga aur maximum-trades mode waisa hi resume hoga — koi permanent rule change nahi.
Per-strategy aaj: koi strategy nahi chali — 0 executed trades, win/loss summary khaali hai. Day result €0.00, 0R.
### Friday weekly review — executed sirf (Mon 2026-12-21 se Fri 2026-12-25, cTrader deals/order-history se verify)
Hafta: Mon 21 Dec session dead raha (0 executed), Tue 22 Dec 106 taken (1 retest S06 loss −€0.66 + maximum-trades shuru), Wed 23 Dec 665 taken, Thu 24 Dec 340 taken, Fri 25 Dec 0. Kul 1,111 taken, 1,111 band, 0 open. Classification: win = +1.5R ya zyada, loss = −0.5R ya neeche, breakeven/small = darmiyan (close-out par manual band shamil). Kul 270 win / 645 loss / 196 breakeven-small, net −€262.89, −117.53R (top-up is net mein shamil nahi). Win rate breakeven hata kar 270/915 = 29.5% — 1:2 R:R par break-even ke liye chahiye takreeban 33%, hafta us se neeche raha. Balance hisaab milta hai: hafta shuru €1,134.64 + €60,000 top-up − €262.89 = €60,871.75.
Gold vs forex (hafta): gold 102 band, 32 win / 58 loss / 12 breakeven-small, net +€10.15, +7.15R. Forex 1,009 band, 238 win / 587 loss / 184 breakeven-small, net −€273.04, −124.68R. Gold is haftay bhi forex se behtar raha, lekin gold ka size bara hai is liye EUR aur R dono alag parhne chahiye — chhote sample wali gold strategies (1–3 trades) ko top kehna jaldi hoga.
Loss pattern (observation sirf, rule change Muhammad ke tap ke baghair nahi): sab se zyada nuqsan S55, S66, S69 families mein hai (teeno mila kar −€72.88), phir S73/S59/S23/S126. Ye wohi indicator/break families hain jo Wed/Thu reports mein bhi neeche theen; Wed Sydney-reopen wide spreads aur 18:30 news cluster bhi is haftay ke loss mein shamil hain (spread/news loss strategy ki saaf pehchan nahi). Muhammad ne 23 Dec ko spread guard aur narrowing dono reject kar diye the — system waisa hi chalega, ye sirf record hai. 51 strategy codes chale (gold alag ginne par 81 lines); baaki S01–S150 codes is haftay fire nahi hue.
Ek plain note Thu 24 Dec ki apni ghaltiyon par (journal mein likhi theen): spot-price mapping ki ghalti se 3 breakeven +10 pips se pehle lag gaye (nuqsan lock nahi hua), watcher/backstop overlap mein 13 orders rate-limit par reject hue lekin subah koi duplicate nahi laga, aur shaam ko ek exact-duplicate GBPJPY S126 BUY pair fill ho gaya. Teeno journal mein fix/lesson ke saath likhe hain.
Per-strategy weekly ranking (closed W/L/BE, net EUR, R) best se worst:
- S76 GOLD: closed 8 (4W/3L/1BE), net €+18.14, +5.18R
- S126 GOLD: closed 2 (2W/0L/0BE), net €+14.91, +4.07R
- S78 GOLD: closed 2 (2W/0L/0BE), net €+14.83, +4.04R
- S07 GOLD: closed 3 (2W/1L/0BE), net €+10.92, +3.04R
- S26 GOLD: closed 1 (1W/0L/0BE), net €+7.48, +2.04R
- S101 GOLD: closed 1 (1W/0L/0BE), net €+7.46, +2.03R
- S121 GOLD: closed 1 (1W/0L/0BE), net €+7.39, +2.01R
- S23 GOLD: closed 7 (3W/4L/0BE), net €+6.11, +1.94R
- S29 GOLD: closed 3 (1W/1L/1BE), net €+5.66, +1.65R
- S99: closed 3 (2W/0L/1BE), net €+3.97, +4.50R
- S145 GOLD: closed 2 (1W/1L/0BE), net €+3.66, +1.06R
- S134 GOLD: closed 3 (1W/1L/1BE), net €+3.32, +1.02R
- S96 GOLD: closed 2 (1W/1L/0BE), net €+3.13, +0.92R
- S58 GOLD: closed 2 (1W/1L/0BE), net €+3.11, +0.92R
- S52 GOLD: closed 9 (3W/5L/1BE), net €+2.45, +1.05R
- S58: closed 5 (3W/2L/0BE), net €+2.44, +3.18R
- S134: closed 23 (5W/10L/8BE), net €+2.14, +4.22R
- S127 GOLD: closed 4 (1W/2L/1BE), net €+1.56, +0.60R
- S08 GOLD: closed 10 (3W/6L/1BE), net €+0.62, +0.60R
- S121: closed 9 (3W/3L/3BE), net €+0.32, +3.61R
- S77 GOLD: closed 1 (0W/0L/1BE), net €+0.23, +0.11R
- S07: closed 17 (4W/8L/5BE), net €+0.09, +2.24R
- S52: closed 36 (13W/15L/8BE), net €+0.08, +8.96R
- S01: closed 5 (2W/3L/0BE), net €+0.08, +0.97R
- S74: closed 21 (7W/10L/4BE), net €-0.58, +4.26R
- S31 GOLD: closed 3 (1W/2L/0BE), net €-0.60, -0.03R
- S06: closed 1 (0W/1L/0BE), net €-0.66, -1.00R
- S149: closed 1 (0W/1L/0BE), net €-0.66, -1.01R
- S96: closed 4 (2W/2L/0BE), net €-0.77, +1.05R
- S102: closed 1 (0W/0L/1BE), net €-0.83, -0.12R
- S127: closed 20 (4W/8L/8BE), net €-0.93, +0.98R
- S76: closed 26 (8W/13L/5BE), net €-0.99, +3.68R
- S15: closed 5 (1W/2L/2BE), net €-1.01, -0.38R
- S60 GOLD: closed 3 (1W/2L/0BE), net €-1.24, -0.20R
- S101: closed 10 (2W/6L/2BE), net €-2.08, -1.32R
- S70: closed 30 (10W/17L/3BE), net €-2.25, +3.87R
- S112: closed 6 (0W/4L/2BE), net €-3.01, -3.63R
- S75: closed 2 (0W/2L/0BE), net €-3.05, -2.00R
- S111: closed 11 (2W/7L/2BE), net €-3.37, -2.12R
- S31: closed 51 (14W/25L/12BE), net €-3.61, +2.59R
- S115: closed 3 (0W/3L/0BE), net €-3.62, -3.58R
- S53: closed 9 (3W/4L/2BE), net €-3.66, +1.03R
- S74 GOLD: closed 1 (0W/1L/0BE), net €-3.94, -1.01R
- S143 GOLD: closed 1 (0W/1L/0BE), net €-3.96, -1.01R
- S15 GOLD: closed 1 (0W/1L/0BE), net €-3.99, -1.02R
- S70 GOLD: closed 2 (0W/1L/1BE), net €-4.03, -0.99R
- S146 GOLD: closed 1 (0W/1L/0BE), net €-4.04, -1.03R
- S27 GOLD: closed 1 (0W/1L/0BE), net €-4.05, -1.04R
- S59 GOLD: closed 2 (0W/1L/1BE), net €-4.13, -1.02R
- S71 GOLD: closed 1 (0W/1L/0BE), net €-4.22, -1.09R
- S60: closed 29 (9W/14L/6BE), net €-4.32, +1.56R
- S138 GOLD: closed 3 (0W/1L/2BE), net €-4.32, -1.01R
- S133: closed 5 (0W/3L/2BE), net €-4.34, -3.33R
- S100: closed 6 (1W/4L/1BE), net €-4.63, -3.24R
- S09: closed 5 (0W/4L/1BE), net €-4.65, -4.02R
- S51: closed 6 (1W/5L/0BE), net €-4.79, -3.51R
- S02: closed 19 (5W/12L/2BE), net €-4.98, -2.39R
- S78: closed 24 (7W/12L/5BE), net €-5.01, +1.47R
- S27: closed 15 (5W/8L/2BE), net €-5.61, -0.02R
- S44: closed 7 (0W/5L/2BE), net €-5.92, -5.03R
- S10: closed 8 (2W/6L/0BE), net €-5.96, -3.90R
- S08: closed 73 (20W/40L/13BE), net €-6.77, +2.66R
- S71: closed 45 (12W/26L/7BE), net €-7.80, -1.93R
- S55 GOLD: closed 2 (0W/2L/0BE), net €-7.92, -2.03R
- S67: closed 29 (7W/17L/5BE), net €-8.15, -3.17R
- S26: closed 17 (3W/11L/3BE), net €-8.84, -5.66R
- S73 GOLD: closed 8 (2W/6L/0BE), net €-8.90, -2.03R
- S138: closed 11 (0W/8L/3BE), net €-9.62, -8.30R
- S77: closed 21 (3W/10L/8BE), net €-10.10, -5.73R
- S29: closed 28 (4W/18L/6BE), net €-11.21, -9.73R
- S56: closed 15 (1W/11L/3BE), net €-11.69, -9.27R
- S67 GOLD: closed 3 (0W/3L/0BE), net €-12.56, -3.23R
- S69 GOLD: closed 4 (0W/3L/1BE), net €-12.63, -3.19R
- S126: closed 33 (5W/23L/5BE), net €-13.12, -10.56R
- S23: closed 76 (22W/43L/11BE), net €-13.36, -2.87R
- S59: closed 37 (9W/24L/4BE), net €-13.66, -8.31R
- S73: closed 63 (15W/38L/10BE), net €-13.67, -7.48R
- S66 GOLD: closed 5 (0W/5L/0BE), net €-20.30, -5.21R
- S69: closed 55 (12W/37L/6BE), net €-23.72, -17.91R
- S66: closed 51 (9W/36L/6BE), net €-24.54, -19.43R
- S55: closed 32 (1W/26L/5BE), net €-24.62, -24.56R
Lesson of the day/week: maximum-trades ne ek haftay mein 1,111 executed trades ka data diya — gold positive, forex negative, aur S55/S66/S69 sab se kamzor families saaf nazar aayi. Ye test record hai; koi rule change is report se nahi hua. Weekend flat, Mon 2026-12-28 takreeban 04:00 PKT maximum-trades waisa hi resume hoga.

GitHub push note (2026-12-25 21:52 PKT report): journal files local update ho gayin lekin GitHub snapshot-push is run mein mukammal nahi hua — teen koshishon par service restart hua aur har dafa head verify par purana commit 6a5189bd hi mila, yani push apply nahi hua. Sync record advance nahi kiya gaya. Agla run yehi do journal files push karke verify kare.

## 2026-12-27 — NAYA GOLD+SILVER PLAN (Muhammad, shaam)
- Monday 2026-12-28 se sirf GOLD (XAUUSD) + SILVER (XAGUSD). Forex trading band.
- Sirf kaam karne wali strategies ON: S31, S76, S08, S07, S126, S78, S26, S101, S121, S24. Baaki S01-S150 OFF.
- Gold+silver ke 200 naye setups (GS-001..GS-200) internet research se aa rahe hain, GitHub par save honge, verify hote hi trading mein shamil.
- Risk $25/trade (0.25% of $10,000 basis), RR 1:1.8-1:2.3. Volume = 2500 / SL distance $, round down to 100.
- HALAL RULE non-negotiable: rollover 03:00 PKT se pehle, har raat 02:30 PKT sab positions band, 02:45 tak flat verify, 02:30-03:15 koi entry nahi. Interest/swap nahi lagna chahiye.
- Unlimited trades data analysis ke liye jaari. Demo Spotware 5944336, balance EUR 60,871.75 flat (EUR 60,000 top-up shamil).
- Muhammad 2-3 din unavailable ho sakta hai; sab kaam GitHub par trail-by-trail save hoga.

## 2026-12-27 shaam — TREND FILTER RULE (Muhammad 18:49 PKT)
- TREND FILTER rule Muhammad ne 18:49 PKT approve kiya, Monday 2026-12-28 se live: trend ke against koi trade nahi. H1 par price EMA50 se upar = uptrend, sirf BUY; neeche = downtrend, sirf SELL. Har symbol ka trend usi ke H1 se (gold gold se, silver silver se), cTrader trendbars se check entry se pehle. Against-trend setup skip, journal scan note mein wajah likhni hai. Trend data na mile to entry nahi (fail safe). Wajah: 200 setups backtest 9-24 Dec mein counter-trend trades hatane se result -$2,523 se +$625 ho gaya (London -$1,246 se +$1,630). Baaki plan waisa hi: gold+silver only, $25 risk, RR 1:1.8-2.3, halal close 02:30 PKT.

## 2026-12-27 shaam — PREMIUM SETUPS cluster (Muhammad 19:13 PKT)

- PREMIUM SETUPS cluster Muhammad ne 19:13 PKT naam diya: GS-050, GS-053, GS-067, GS-128, GS-139, GS-146. Inka result alag monitor hoga, aglay weekend Muhammad ke saath discuss hoga. Backtest 9-24 Dec (trend filter, max 2 open, -$50 daily stop): 34 trades, 24W/10L, +$818, account $10,000 se $10,818 (+8.2%), sab se bura din -$26. Ye setups isi data se chune gaye, guarantee nahi. Sirf naam + alag monitoring hai, Monday live scope waisa hi hai (gold+silver, kept S + GS-001..200, trend filter, $25 risk, halal close 02:30 PKT) — premium only nahi karna. Premium trade journal mein PREMIUM tag lagega, report mein premium cluster alag dikhega (trades, W/L, net $/R, din + cumulative).

- PREMIUM GROUP November result save (2026-12-27, Muhammad 19:26 PKT): Premium Setups sirf overlap+NY, poora November 2026 — 23 trades, 11W/12L, +3.65R / +$91.19, $10,000 se $10,091.19 (+0.91%). Overlap +$94.32, New York -$3.13.
- PREMIUM GROUP October replay (2026-12-27): sirf overlap+NY, poora October 2026 — 22 trades, 8W/14L, -1.96R / -$49.08, $10,000 se $9,950.92 (-0.49%). Overlap +$78.94, New York -$128.02. Monthly table: automation/backtest/PREMIUM-MONTHLY-TABLE.md.
- PREMIUM GROUP December column (2026-12-27, Muhammad 19:30 PKT): sirf overlap+NY, 1-24 Dec 2026 — 25 trades, 18W/7L, +19.59R / +$489.64, $10,000 se $10,489.64 (+4.90%). Overlap +$481.40, New York +$8.24. WARNING December in-sample/biased hai (setups 9-24 Dec data se chune gaye), edge ka saboot nahi. Monthly table: automation/backtest/PREMIUM-MONTHLY-TABLE.md.
- PREMIUM GROUP August + September columns (2026-12-27, Muhammad 19:32 PKT): sirf overlap+NY, PKT windows summer mein bhi same. August: 35 trades, 11W/24L, -0.46R / -$11.60, $9,988.40 (-0.12%). September: 21 trades, 6W/15L, -7.87R / -$196.68, $9,803.32 (-1.97%). Monthly table Aug-Dec: automation/backtest/PREMIUM-MONTHLY-TABLE.md. Unseen Aug-Nov 101 trades net -$166.17, proven edge nahi.
- PREMIUM+5 expanded cluster (2026-12-27, Muhammad 19:35 PKT): top-30 se premium hata kar baaki 25 mein se random.sample seed 20261227 se GS-041, GS-066, GS-097, GS-092, GS-101 chune; Premium+5 = 11 setups alag monitor. Aug -$89.88, Sep -$250.36, Oct +$107.96, Nov +$86.54, Dec +$263.84. Unseen Aug-Nov -$145.74 vs Premium 6 -$166.17, trades dugnay, drawdown zyada — behtari nahi. Table: automation/backtest/PREMIUM-PLUS5-MONTHLY-TABLE.md.
- COMBO SEARCH (Muhammad 22:10 PKT): 200 setups ke combinations Aug-Dec 2026 par test hue, overlap+NY only, $10,000 August start compounding, $25 fixed risk, trend filter, max 2 open, -$50 daily stop, halal close. 33,637 combos proper simulation se test (greedy + random seed 20261227 + genetic), 25,015 har month positive (in-sample). Top combo avg +4.27%/month, $10,000 se $12,325. HOLDOUT WARNING: Aug-Oct par chune combos December mein -$161, leave-one-month-out held month aksar minus (Sep -$286, Nov -$103). Consistent ~3%/month proven NAHI, selection bias hai. Report: automation/backtest/COMBO-SEARCH-AUG-DEC-2026.md.

## 2026-12-27 — Combo Top-50 Jan-Jul unseen test
Aug-Dec top 50 combos Jan-Jul 2026 unseen data par test hue: sirf 4 of 50 positive, best +0.20%/month average, koi combo har mahinay positive nahi. Consistent 3%/month sabit nahi hua.

## 2026-12-27 — Random Combo + Daily Bias/H4, last 6 months
Random combo 12 setups (GS-016, GS-023, GS-024, GS-051, GS-052, GS-057, GS-060, GS-073, GS-081, GS-090, GS-116, GS-127) Daily Bias+H4 fixed filter ke saath Jul-Dec 2026 replay: Jul +$122.84 (+1.23%), Aug +$466.76 (+4.61%), Sep +$306.19 (+2.89%), Oct -$7.25 (-0.07%), Nov +$81.32 (+0.75%), Dec 1-24 -$196.37 (-1.79%). Kul 138 trades, $10,000 se $10,773.49 (+7.73%). Honesty: September is combo ke liye unseen nahi, bias definition Aug-Nov par test hui thi; July aur December unseen thay, ek plus ek minus. Report: automation/backtest/RANDOM-COMBO-DAILY-BIAS-LAST6-MONTHS.md.

- 2026-12-27 raat: Buy/Sell/Range Books classification (Trend 104, Range 46, News 50) + daily report prototype backtest Jul-Dec. Books allocation avg -0.14%/mo, daily bias +0.71%/mo — behtari nahi. Report: automation/backtest/BOOKS-DAILY-REPORT-BACKTEST.md.

- 2026-12-27 raat 22:59 PKT: Right-approach suggestion save, faisla agle weekend. Suggestion: daily bias + H4, sirf overlap session, max 2 open, -$50 daily stop, evergreen core, roz daily bias % report, $25 risk, realistic +0.5-1.5%/month. Muhammad: is week ka kaam jaisa decided hai waisa hi (Monday plan unchanged); agle weekend poore week ke live data/insights ke baad plan banayenge. Premium Setups alag monitor us discussion ke liye.

- 2026-12-27 raat flip-closer watcher backtest: >=1 ghanta open, 0.5R+ profit se reverse honay wali trades indicator confirmation par close karne ke 5 variants test hue. Quality pools (Premium, random combo daily bias) mein sab variants base se peeche — bachaya gaya loss, khoye gaye recover-profit se kam tha. December uncapped pool mein nuqsan kam hua lekin negative raha. Drawdown har jagah kam. Live mein abhi nahi lagana, agle weekend faisla. Report: automation/backtest/FLIP-CLOSER-WATCHER.md.

## 2026-12-27 raat 23:15 PKT — SHADOW MONITORING (shadow-only, live unchanged)
- Muhammad ne shadow monitoring approve kiya: live rules bilkul waisi hi (gold+silver only, H1 EMA50 trend filter live, $25 risk, RR 1:1.8-2.3, halal close 02:30 PKT, Premium monitoring alag). Shadow kabhi live trade block ya close nahi karega, sirf log hoga; faisla agle weekend live data ke baad.
- (1) Daily Bias+H4 shadow: roz 13:00 PKT per symbol bias fix (H4 close vs H4 EMA50 + prev day close vs Daily EMA20; dono up buy-only, dono down sell-only, conflict ya H1 ADX<20 ranging no-trade din; entry par H4 agree). Har setup decision log: live H1 filter allowed/blocked vs daily bias filter allowed/blocked.
- (2) Flip-closer shadow variant E: age>=1h, MFE>0.5R, har 15min check; current profit <=0.25R ya MFE 50% se neeche + M15 close EMA20 opposite + RSI/MACD opposite = would-be close, price/time/profit log, actual se muqabla.
- Weekend table columns: Live | Daily Bias hota to | Flip-closer hota to | Dono hote to; Premium separate. Daily shadow file automation/shadow-monitor/YYYY-MM-DD.md (2026-12-28.md bana diya). Note DAILY-SYSTEM.md, RULEBOOK.md, STRATEGIES.md mein Premium note ke baad same text lag gaya.

## 2026-12-28 Morning scan 09:34 PKT
- Session active, Spotware Demo 5944336, balance/equity/free margin EUR 60,871.75 (EUR 60,000 top-up shamil; trading P/L aaj abhi EUR 0), open positions 0, pending 0. Weekend/halal: flat raha, overnight koi position/close nahi, premium close bhi koi nahi. +1R breakeven ke liye koi open trade nahi.
- Spot cTrader: XAUUSD bid 3601.12 / ask 3601.34, XAGUSD bid 41.85 / ask 41.90.
- H1 TREND (last closed 08:00 PKT candle vs EMA50): XAUUSD close 3586.96, EMA50 3622.96 — neeche, DOWNTREND, sirf SELL allowed. XAGUSD close 41.66, EMA50 42.08 — neeche, DOWNTREND, sirf SELL allowed.
- Scan H4/H1/M15/M5, kept S + GS-001..GS-200: koi fresh with-trend SELL setup nahi bana (S26 H1 EMA20/50 cross nahi hua, S126 previous-hour low par body close nahi, inside-bar/premium triggers nahi, price EMA20 pullback tak bhi nahi gaya). Is liye executed trades 0.
- TREND-FILTER SKIPS (counter-trend BUY, journal lazmi): XAUUSD S76 CCI M15 -114.4 se -83.6 shift-back BUY skip (downtrend, EMA50 3622.96); XAUUSD S31 Bollinger mean-reversion BUY skip (H1 close lower band 3598.90 se neeche, M15 shift up, downtrend); XAUUSD S101 M5 bullish marubozu BUY skip (downtrend); XAGUSD S76 CCI M15 -102.8 se -85.0 shift-back BUY skip (downtrend, EMA50 42.08); XAGUSD S101 M5 bullish marubozu BUY skip (downtrend).
- PREMIUM alag: trades 0, W/L 0/0, net $0 / 0R (din + cumulative Mon 2026-12-28 se).
- Shadow monitor: upar wale 5 decisions shadow file mein bias pending ke saath log; flip-closer ke liye open trade koi nahi.

## 2026-12-28 London scan 13:27–13:35 PKT
- Session active, Spotware Demo 5944336, balance EUR 60,871.75 (EUR 60,000 top-up shamil), start par flat. H1 trend dono down: XAUUSD close 3595.51 < EMA50 3620.35, XAGUSD close 41.62 < EMA50 42.06 — sirf SELL allowed (London session tag).
- Daily Bias 13:00 PKT shadow fix: XAUUSD ranging no-trade (H4+Daily dono down lekin H1 ADX 17.6 <20), XAGUSD sell-only (H4 41.97<42.45, prev close 42.61<Daily EMA20 43.63, ADX 23.0). Morning bias-pending decisions finalize.
- EXECUTED 2: XAUUSD S126 SELL 3598.59 vol600 SL3602.59 TP3590.59 (positionId 313758827); XAGUSD S126 SELL 41.65 vol5000 SL42.05 TP40.85 (positionId 313758946, pehle vol6200 volume-step reject, phir 5000). Dono previous-hour low body-close break, with-trend, RR1:2, fill/SL/TP verified.
- Trend-filter skips: XAGUSD S76 CCI shift-back BUY, XAUUSD+XAGUSD S31 Bollinger mean-reversion BUY — sab counter-trend.
- PREMIUM alag: trades 0, W/L 0/0, net $0/0R (retest triggers nahi aaye, GS-146 Z +1.52).
- Equity EUR 60,869.40, open 2.

## 2026-12-28 Afternoon scan 16:58–17:02 PKT
- cTrader sab calls par HTTP 504 GATEWAY_TIMEOUT (uProxy did not respond), 7 koshishen 16:59–17:01 PKT. 401 nahi, gateway down hai; reconnect abhi indicated nahi, agli scan 18:23 PKT par recheck.
- Trend data unavailable = fail safe, executed 0. London ke 2 open S126 SELL (XAUUSD 3598.59, XAGUSD 41.65) status confirm nahi ho saka, SL/TP server par hain; +1R breakeven + flip-closer check pending agli scan tak.
- PREMIUM alag: trades 0, W/L 0/0, net $0/0R (din + cumulative).

## 2026-12-28 New York scan 18:23–18:29 PKT
- Session active, Spotware Demo 5944336 (gateway wapas, 401 nahi tha). Balance EUR 60,844.05 (EUR 60,000 top-up shamil), open 1 start par. London gold S126 SELL SL hit 13:43 PKT exit 3603.34 (SL se $0.75 slippage), net EUR -27.70, takreeban -1.19R. Aaj closed 0W/1L net EUR -27.70 (top-up alag). Silver S126 SELL open, +0.1R takreeban, breakeven nahi.
- H1 trend dono down: XAUUSD close 3596.87 < EMA50 3616.39, XAGUSD close 41.81 < EMA50 42.00 — sirf SELL.
- EXECUTED 4 SELL, fill/SL/TP verified: PREMIUM XAUUSD GS-053 3586.93 vol100 SL3604.83 TP3547.55 RR1:2.2 pos313819748; XAUUSD S08 engulfing 3587.75 vol600 SL3591.75 TP3579.75 pos313819764; XAGUSD S26 EMA cross 41.62 vol5000 SL42.02 TP40.82 pos313819767; XAGUSD S78 BB middle cross 41.61 vol5000 SL42.01 TP40.81 pos313819768.
- Counter-trend skip koi nahi (CCI shift-back / S31 shift-up trigger nahi aaya). PREMIUM alag: trades 1 open, W/L 0/0, closed net $0/0R (din + cumulative).
- Equity EUR 60,849.51, open 5 (gold 2, silver 3 stacking logged). Shadow: gold decisions Daily Bias ranging se shadow-blocked, silver shadow-allowed; flip-closer silver MFE 0.375R <0.5R, would-be close nahi.

## Evening scan 20:55–20:59 PKT (session tag: New York / overlap-end)
- Session active, Spotware Demo 5944336. Balance EUR 60,762.85 (EUR 60,000 top-up shamil), equity EUR 60,755.33, free margin EUR 60,721.74, open 1, pending 0. Spot cTrader: XAUUSD 3595.12/3595.24, XAGUSD 41.81/41.83.
- NY scan ke baad 4 trades SL par band huin (sab SELL, price rally): XAUUSD S08 SL 18:39 PKT exit 3591.97 net EUR -24.71 (-1.03R); XAGUSD S78 SL 19:10 exit 42.01 net EUR -18.83 (-0.94R); XAGUSD S26 SL 19:10 exit 42.02 net EUR -18.83 (-0.94R); XAGUSD S126 (London wali) SL 19:11 exit 42.05 net EUR -18.83 (-0.94R). Aaj kul: taken 6, closed 5 (0W/5L), net EUR -108.90, takreeban -5.04R (top-up alag); open 1.
- Apni ghalti plain likh raha hoon: XAUUSD S08 entry 3587.75 ke baad price 3581.64 tak gaya (+1.53R), +1R breakeven rule par SL entry par aana chahiye tha lekin 18:28 aur 20:55 scans ke darmiyan breakeven move nahi hua, is liye trade breakeven ke bajaye full SL EUR -24.71 par band hui. Ye execution gap hai, strategy ka result nahi. Silver par 3 SELL stacking (S126+S26+S78) ek hi rally mein teeno SL hue — stacking logged tha, lekin ek hi move par teen guna loss hua.
- Open: PREMIUM XAUUSD GS-053 SELL entry 3586.93 vol100 SL3604.83 TP3547.55, floating takreeban -0.46R — +1R breakeven nahi banta.
- H1 TREND (last closed 19:00 PKT candle vs EMA50): XAUUSD close 3588.55, EMA50 3614.31 — DOWNTREND, sirf SELL. XAGUSD close 41.72, EMA50 41.98 — DOWNTREND, sirf SELL.
- Scan kept S + GS/premium (last closed M15 20:30, M5 20:50): koi fresh with-trend SELL setup nahi bana — S126 previous-hour low break nahi, S08 engulfing nahi, S07 inside-bar break nahi, S26 fresh cross nahi, S78 fresh middle-band cross nahi, S101 marubozu nahi, S121 stretch gold 1.13x / silver 0.63x ATR (<1.5). PREMIUM: GS-050/GS-139 inside-bar nahi, GS-053 signal bar bullish (aur wahi trade pehle se open hai, duplicate nahi), GS-067 squeeze break nahi (close band ke andar), GS-128 silver S4 41.94 touch hua lekin ye pehla retest nahi (price din mein S4 ke dono taraf ja chuka), GS-146 ratio Z -0.48. Is liye is scan mein executed 0.
- TREND-FILTER SKIP: XAUUSD S76 CCI M15 -144 (19:30) se -28 (20:00) shift-back BUY skip — H1 downtrend (close 3588.55 < EMA50 3614.31), counter-trend trade nahi li.
- PREMIUM alag: trades 1 open (GS-053), W/L 0/0, closed net $0/0R, floating takreeban -0.46R (din + cumulative Mon 2026-12-28 se yahi).
- Shadow monitor: gold S76 skip decision log (live blocked, Daily Bias ranging se shadow bhi blocked); band trades ke actual results shadow rows mein update (S126 silver -0.94R, S08 -1.03R, S26 -0.94R, S78 -0.94R). Flip-closer: GS-053 age ~2h31 lekin MFE 0.30R (<0.5R) — would-be close nahi; band trades mein koi age>=1h + MFE>0.5R wali nahi thi (silver S126 MFE 0.375R, baaki age <1h). Live trade shadow se band nahi ki.
- Reminder: HALAL close-all aaj raat 02:30 PKT, flat 02:45 PKT tak verify, 02:30–03:15 PKT koi entry nahi.

## 2026-12-28 Evening report 21:52 PKT — Gold+Silver plan din 1
- Session active, Spotware Demo 5944336. Balance EUR 60,762.85 (EUR 60,000 top-up shamil; top-up alag EUR 762.85), equity EUR 60,758.95, free margin EUR 60,725.36, open 1, pending 0. Is run ne koi nayi trade nahi kholi.
- Aaj executed-only: taken 6, closed 5, 0W/5L, open 1, net closed EUR -108.90, takreeban -5.04R (top-up alag). Sab SELL with-trend, counter-trend executed 0, trend-filter skips 9. Gold taken 3 closed 2 net EUR -52.41 open 1; Silver taken 3 closed 3 net EUR -56.49. London 2 trades net EUR -46.53; New York 4 trades closed 3 net EUR -62.37 open 1; overlap/Tokyo/Sydney 0.
- Per-setup: S126 0W/2L EUR -46.53 (-2.13R); S08 0W/1L EUR -24.71 (-1.03R); S26 0W/1L EUR -18.83 (-0.94R); S78 0W/1L EUR -18.83 (-0.94R); PREMIUM GS-053 open.
- Band trades wajah/lesson: gold S126 SL slippage ke saath EUR -27.70; S08 +1.53R ja kar rally mein SL EUR -24.71 — meri ghalti, +1R breakeven scans ke darmiyan miss hua; silver S126/S26/S78 teeno ek hi rally mein SL, har ek EUR -18.83 — stacking ne loss teen guna kiya. Afternoon cTrader HTTP 504 gateway, fail-safe 0 entry, 401 nahi tha. SL/TP/volume sab formula ke mutabiq verify (gold vol600 risk ~$24, silver vol5000 step ki wajah se risk ~$20, premium vol100 risk ~$17.90 RR1:2.2), unit ghalti koi nahi.
- PREMIUM SETUPS alag: aaj trades 1 (GS-053 XAUUSD SELL 3586.93 vol100 SL3604.83 TP3547.55 open, floating EUR -3.90 takreeban -0.21R), W/L 0/0, closed net $0/0R. Cumulative Mon 2026-12-28 se bhi yahi.
- SHADOW alag (record only): decisions 15, H1 blocked 9, Daily Bias would-block live trades 3 (teeno gold, ranging din), flip-closer would-close 0. Daily Bias hota to closed EUR -56.49 vs live EUR -108.90, shadow bachat EUR +52.41/+2.22R band trades par; flip saved/lost $0. Shadow ne live block/close kuch nahi kiya.
- HALAL: aaj raat 02:30 PKT sab band, 02:45 tak flat verify, 02:30–03:15 koi entry nahi.

## 2026-12-29 Halal close-all 02:30 PKT
- Session active, Spotware Demo 5944336. Close se pehle balance EUR 60,762.85, equity EUR 60,755.81, open 1, pending 0 (cancel karne ko pending koi nahi tha). Koi nayi entry nahi kholi.
- Band ki 1 position: PREMIUM XAUUSD GS-053 SELL entry 3586.93 vol100 SL3604.83 TP3547.55 pos313819748, halal close 02:30 PKT exit 3594.10, gross EUR -6.72, commission EUR -0.16, swap EUR -0.02 (deal mein dikha, halanke close rollover 03:00 PKT se pehle hua — plain note kar raha hoon), net EUR -6.90, takreeban -0.40R.
- Flat verify: close ke baad get_positions=0, get_pending_orders=0. Balance/equity/free margin EUR 60,755.95 (EUR 60,000 top-up shamil; top-up alag trading balance EUR 755.95). Flat: HAAN, 02:45 PKT se pehle.
- Mon 2026-12-28 final executed-only: taken 6, closed 6, 0W/6L, open 0, net EUR -115.80, takreeban -5.44R (top-up alag).
- PREMIUM alag: band 1 (GS-053), aaj trades 1, W/L 0/1, net EUR -6.90 / -0.40R; cumulative Mon 2026-12-28 se bhi yahi.
- Shadow finalize (record only): GS-053 actual result shadow file mein update; Daily Bias ranging no-trade se ye trade shadow mein blocked thi, is liye Daily Bias hota to Mon closed net EUR -56.49 / -2.82R hota vs live EUR -115.80 / -5.44R — shadow bachat EUR +59.31 / +2.62R. Flip-closer would-be close 0 (GS-053 MFE 0.30R < 0.5R), saved/lost EUR 0 / 0R. Koi shadow entry pending nahi chhori.
- 02:30-03:15 PKT koi entry nahi; us ke baad sirf gold+silver plan + H1 trend filter.
- 2026-12-29 02:33 PKT duplicate halal wake re-verify: get_positions=0, balance EUR 60,755.95 (top-up shamil), koi nayi entry/close nahi, flat HAAN.
- 2026-12-29 02:34 PKT duplicate halal wake re-verify: session active Spotware Demo 5944336, get_positions=0, pending 0, balance EUR 60,755.95 (EUR 60,000 top-up shamil), koi nayi entry/close nahi, flat HAAN.
- 2026-12-29 02:35 PKT duplicate halal wake re-verify: session active Spotware Demo 5944336, get_positions=0, pending 0, balance EUR 60,755.95 (top-up shamil), koi nayi entry/close nahi, flat HAAN.
- 2026-12-29 02:36 PKT duplicate halal wake re-verify: session active Spotware Demo 5944336, get_positions=0, pending 0, balance EUR 60,755.95 (top-up shamil), koi nayi entry/close nahi, flat HAAN.
- 2026-12-29 02:37 PKT duplicate halal wake re-verify: session active Spotware Demo 5944336, get_positions=0, pending 0, balance EUR 60,755.95 (top-up shamil), koi nayi entry/close nahi, flat HAAN.
- 2026-12-29 02:39 PKT duplicate halal wake re-verify: session active Spotware Demo 5944336, get_positions=0, pending 0, balance EUR 60,755.95 (top-up shamil), koi nayi entry/close nahi, flat HAAN.
- 2026-12-29 02:40 PKT duplicate halal wake re-verify: session active Spotware Demo 5944336, get_positions=0, pending 0, balance EUR 60,755.95 (EUR 60,000 top-up shamil), koi nayi entry/close nahi, flat HAAN.
- 02:41 PKT duplicate halal wake re-verify: session active Spotware Demo 5944336, get_positions=0, pending 0, balance/equity/free margin EUR 60,755.95 (EUR 60,000 top-up shamil), koi nayi entry ya close nahi. Flat HAAN, 02:45 PKT se pehle.
- 2026-12-29 02:42 PKT duplicate halal wake re-verify: session active Spotware Demo 5944336, get_positions=0, pending 0, balance EUR 60,755.95 (EUR 60,000 top-up shamil), koi nayi entry/close nahi, flat HAAN.
- 2026-12-29 02:43 PKT duplicate halal wake re-verify: session active Spotware Demo 5944336, get_positions=0, pending 0, balance EUR 60,755.95 (EUR 60,000 top-up shamil), koi nayi entry/close nahi, flat HAAN.
- 2026-12-29 02:44 PKT duplicate halal wake re-verify: session active Spotware Demo 5944336, get_positions=0, pending 0, balance EUR 60,755.95 (EUR 60,000 top-up shamil), koi nayi entry/close nahi, flat HAAN.
- 2026-12-29 02:45 PKT duplicate halal wake re-verify: session active Spotware Demo 5944336, get_positions=0, pending 0, balance EUR 60,755.95 (EUR 60,000 top-up shamil), koi nayi entry/close nahi, flat HAAN.
- 2026-12-29 02:46 PKT duplicate halal wake re-verify: session active Spotware Demo 5944336, get_positions=0, pending 0, balance EUR 60,755.95 (EUR 60,000 top-up shamil), koi nayi entry/close nahi, flat HAAN.
- 2026-12-29 02:47 PKT duplicate halal wake re-verify: session active Spotware Demo 5944336, get_positions=0, pending 0, balance EUR 60,755.95 (EUR 60,000 top-up shamil), koi nayi entry/close nahi, flat HAAN.

## 2026-12-29 Morning scan 09:34–09:37 PKT — Gold+Silver plan
- Session active Spotware Demo 5944336, balance EUR 60,755.95 (EUR 60,000 top-up shamil), open 0 start par. Overnight halal close: PREMIUM GS-053 net EUR -6.90, flat verify (detail 2026-12-29 journal).
- H1 TREND: XAUUSD close 3609.90 > EMA50 3608.58 UPTREND sirf BUY; XAGUSD close 42.34 > EMA50 41.99 UPTREND sirf BUY.
- EXECUTED 1: XAGUSD S26 BUY 09:37 PKT entry 42.48 vol5000 SL42.08 TP43.28 risk ~$20 RR1:2 pos314034339 — H1 EMA20/50 cross up confirm, fill+SL/TP verified.
- TREND SKIPS 4 counter-trend SELL: XAUUSD S08 engulfing, XAUUSD S76 CCI shift-back, XAUUSD S31 upper-band tag, XAGUSD S31 upper-band tag.
- PREMIUM alag: scan trades 0; cumulative trades 1, 0W/1L, net EUR -6.90 / -0.40R. Shadow file 2026-12-29 bana, daily bias pending 13:00 PKT.

## 2026-12-29 ## London scan 13:27–13:32 PKT — Gold+Silver plan (London session tag)
- Session active, Spotware Demo 5944336, balance EUR 60,755.95 (EUR 60,000 top-up shamil; top-up alag EUR 755.95), equity fill ke baad EUR 60,763.04, scan start open 1 (silver S26), pending 0. Spot scan start: XAUUSD 3619.87/3619.92, XAGUSD 42.70/42.72. London gold ka worst session raha hai — session tag London, lekin rules same, koi extra block nahi.
- Open trade management: XAGUSD S26 BUY entry 42.48, bid 42.70 par +0.55R, max high 42.73 (+0.625R MFE) — +1R (42.88) nahi aaya, breakeven move nahi banta, SL 42.08 / TP 43.28 same verified.
- H1 TREND (last closed 12:00 PKT candle vs EMA50): XAUUSD close 3612.02, EMA50 3609.14 — UPTREND, sirf BUY allowed. XAGUSD close 42.46, EMA50 42.06 — UPTREND, sirf BUY allowed.
- EXECUTED 1 PREMIUM (with-trend BUY, RR 1:2.2): XAUUSD GS-053 PREMIUM BUY 13:31 PKT, entry 3619.34, vol 200, SL 3607.70 ($11.64, M15 EMA50 3607.07 ke just neeche), TP 3644.95 ($25.61), risk ~$23.28, positionId 314050713, label MUSE-GS. Wajah: M15 EMA20 3612.81 > EMA50 3607.07 > EMA200 3606.43 perfect order 2+ bars, prior bar low 3610.53 EMA20 se neeche dip + close 3612.02 EMA50 se oopar, signal bar bullish close 3618.67 EMA20 se oopar. Order se pehle fresh get_positions check (watcher duplicate nahi), fill + SL/TP verified.
- EXECUTED 2 (with-trend BUY, RR 1:2): XAUUSD S101 BUY 13:32 PKT, entry 3619.75, vol 600, SL 3615.75 ($4.00), TP 3627.75 ($8.00), risk ~$24, positionId 314050744, label MUSE-GS. Wajah: M15 13:00 marubozu body $6.62 / range $8.16, close 3618.67 high ke qareeb, next candle high 3622.06 continuation. Gold is scan 2/2 cap poora. Fill + SL/TP verified.
- Silver nayi entry nahi: S126 prev-hour high 42.68 par M15 body close nahi (close 42.61), S26 same cross par pehle se open hai (exact duplicate), GS-050 inside-bar mother high 42.57 break hua lekin M15 retest entry abhi nahi aayi, S78 middle-band fresh cross nahi (prev close 42.46 pehle se mid 42.443 se oopar), S07 H1 inside break par H1 close nahi.
- TREND-FILTER SKIPS (counter-trend SELL): XAUUSD S76 H1 CCI 151.1 se 123.7 shift-back SELL skip (uptrend, EMA50 3609.14); XAGUSD S76 H1 CCI 137.7 se 130.3 shift-back SELL skip (uptrend, EMA50 42.06). S31 upper-band tag dono par hua (gold H1 high 3621.35 > upper 3618.60; silver 42.68 > 42.625) lekin M15 shift down nahi, setup complete nahi.
- Baaki scan: S08 fresh engulfing nahi (M15), S24 star nahi, S121 stretch gold 0.51x / silver 1.06x ATR H1 (<1.5), S126 gold prev-hour high 3621.35 par body close nahi. PREMIUM baaki: GS-050 silver retest pending (oopar), GS-067 squeeze break nahi (close band ke andar, BW narrowest nahi), GS-128 R4 gold 3628.14 / silver 42.682 par M15 close break+retest nahi, GS-139 H1 inside mother break close nahi, GS-146 ratio Z -1.48 (+2 trigger nahi).
- PREMIUM alag: is scan trades 1 open (GS-053), W/L 0/0 closed; aaj premium trades 1, cumulative Mon 2026-12-28 se trades 2, W/L 0/1, net closed EUR -6.90 / -0.40R.
- Shadow monitor (record only): Daily Bias 13:00 PKT finalize — XAUUSD ranging no-trade (H4 down, daily down, H1 ADX 17.3 <20), XAGUSD ranging no-trade (H4 up vs daily down conflict, ADX 18.0 <20). Morning decisions bias se finalize kar diye (sab shadow blocked ranging). London decisions shadow file mein log. Flip-closer: silver S26 age ~3h55, MFE +0.625R, current +0.55R, M15 close 42.61 > EMA20 42.449 (BUY ke haq mein) — would-be close nahi. Shadow ne live kuch block/close nahi kiya.

### 2026-12-29
## Afternoon scan 16:58–17:03 PKT — Gold+Silver plan (afternoon session tag)
- Session active, Spotware Demo 5944336, balance EUR 60,709.76 (EUR 60,000 top-up shamil; top-up alag EUR 709.76), equity EUR 60,704.06, scan start open 1 (silver S26), pending 0. Spot: XAUUSD 3589.54/3589.64, XAGUSD 42.39/42.42.
- London gold trades band ho gayin: S101 BUY SL 13:57 PKT exit 3615.66 net EUR -24.01 (takreeban -1.0R); GS-053 PREMIUM BUY SL 14:50 PKT exit 3607.69 net EUR -22.18 (takreeban -0.95R). Aaj closed 2, 0W/2L, closed net EUR -46.19 (top-up alag).
- APNI Ghalti plain: +1R breakeven dono par miss hua scans ke darmiyan — S101 high 3624.12 (+1.09R) aur silver S26 high 42.94 (+1.15R) tak gaya lekin SL entry par move nahi hua; S101 phir full SL le gaya, silver ab entry se neeche hai is liye BE move ab mumkin nahi. Wajah: BE check sirf scans par ho raha, watcher +1R par move nahi kar raha. Suggested fix: watcher har 15 min open trades ka +1R check lazmi kare aur foran SL entry par amend kare (ye maujooda rule ki enforcement hai, naya rule nahi).
- H1 TREND (last closed 15:00 PKT candle vs EMA50): XAUUSD close 3594.32, EMA50 3608.85 — DOWNTREND, sirf SELL allowed (subah uptrend tha, flip ho gaya). XAGUSD close 42.32, EMA50 42.12 — UPTREND, sirf BUY allowed.
- EXECUTED 1 (with-trend SELL, RR 1:2): XAUUSD S08 SELL 17:02 PKT, entry 3589.38, vol 600, SL 3593.38 ($4.00), TP 3581.38 ($8.00), risk ~$24, positionId 314078767, label MUSE-GS. Wajah: M5 16:50 bearish engulfing (open 3592.20, close 3588.30, pehli M5 body 3595.01–3592.21 engulf) 3595 level se, H1 downtrend. Order se pehle fresh get_positions check (watcher duplicate nahi, sirf silver open tha), fill + SL/TP verified.
- Open silver S26 BUY entry 42.48, bid 42.39 par takreeban -0.23R, SL 42.08 / TP 43.28 same verified. +1R BE miss oopar logged hai.
- TREND-FILTER SKIP: XAGUSD S08 M15/M5 bearish engulfing SELL skip (uptrend, EMA50 42.12). Gold BUY fade setups (S76 CCI M15 -120 extreme, S121 stretch 1.12x ATR) counter-trend + setup complete nahi, nahi liye.
- Baaki scan: silver S126 prev-hour high 42.73 break nahi, S26 same cross pehle se open, GS-050 retest fail (price 42.30 tak gaya), GS-053 silver M15 EMA order hai lekin signal close EMA20 se neeche, gold GS-053 perfect order nahi. PREMIUM baaki: GS-067 squeeze break nahi, GS-128 R4/S4 break+retest nahi, GS-139 inside mother break nahi, GS-146 ratio 84.7, Z +2 trigger nahi.
- PREMIUM alag: aaj trades 1 closed, W/L 0/1, net EUR -22.18 / -0.95R; cumulative Mon 2026-12-28 se trades 2, W/L 0/2, net EUR -29.08 / -1.35R.
- Shadow monitor (record only): Daily Bias dono ranging no-trade — GS-053/S101 shadow mein blocked thay, actual band losses EUR -46.19 shadow bachat; nayi S08 SELL bhi shadow blocked (ranging), close par update hoga. Flip-closer: silver S26 age ~7h25, MFE +1.15R, current takreeban -0.23R, lekin M15 last closed close 42.59 > EMA20 42.51 (opposite nahi) aur MACD abhi positive — would-be close nahi bana. Shadow ne live kuch block/close nahi kiya.

## 2026-12-29 New York scan 18:23 PKT
- Balance EUR 60,690.91 (EUR 60,000 top-up shamil), equity EUR 60,672.79. H1 trend: gold downtrend (close 3589.74 < EMA50 3607.27) SELL only; silver uptrend (42.28 > 42.13) BUY only.
- Silver S26 SL band, net EUR -18.85. Aaj closed 3, 0W/3L, net EUR -65.04. Gold S08 +1R breakeven miss plain logged (MFE +1.32R).
- EXECUTED: XAGUSD S31 BUY entry 42.32 vol5000 SL41.92 TP43.12 pos314088708; XAGUSD S08 BUY entry 42.34 vol5000 SL41.94 TP43.14 pos314088716. Dono with-trend, RR 1:2, risk ~$20 each, fills verified.
- Counter-trend skips: gold sweep-reclaim BUY, silver GS-128 PREMIUM R3 fade SELL.
- PREMIUM alag: is scan 0; aaj 1 closed 0W/1L net EUR -22.18; cumulative 2 trades 0W/2L net EUR -29.08 / -1.35R.
- Open 3 (gold S08 SELL, silver S31+S08 BUY). Shadow record only, live block/close nahi.

## Breakeven enforcement fix — Tue 2026-12-29 20:28 PKT
- Watcher hook `ctrader-live-watcher` prompt mein +1R breakeven check pehle kamzor tha (sirf ek line: "Manage: +1R trades SL to breakeven"). Ab explicit kar diya: har wake par trend check/scan/nayi entry se PEHLE har open position check hogi; entry aur original SL distance se >=+1R profit (cTrader price only) ho aur SL entry par na ho to foran SL entry par amend, TP unchanged resend, amended SL verify, journal. SL pehle se entry par ho to duplicate amend nahi. Amend/verify fail ho to usi wake journal+report, aglay wake re-check.
- hooks.view read-back verify: naya BREAKEVEN CHECK step 3 maujood, hook enabled hai. Baaki live rules unchanged.
## Breakeven enforcement fix — Tue 2026-12-29 20:28 PKT
- Watcher hook `ctrader-live-watcher` prompt mein +1R breakeven check pehle kamzor tha (sirf ek line: "Manage: +1R trades SL to breakeven"). Ab explicit kar diya: har wake par trend check/scan/nayi entry se PEHLE har open position check hogi; entry aur original SL distance se >=+1R profit (cTrader price only) ho aur SL entry par na ho to foran SL entry par amend, TP unchanged resend, amended SL verify, journal. SL pehle se entry par ho to duplicate amend nahi. Amend/verify fail ho to usi wake journal+report, aglay wake re-check.
- hooks.view read-back verify: naya BREAKEVEN CHECK step 3 maujood, hook enabled hai. Baaki live rules unchanged.

## Consistency audit + fix (Tue 2026-12-29 20:32 PKT, Muhammad: sab masle fix karo, watcher 15 minute)
- Watcher, 7 crons, DAILY-SYSTEM/RULEBOOK/STRATEGIES/GOLD-SILVER-SETUPS-200, Trading Space audit hue.
- Fixes: breakeven enforcement first-check har scan/report/watcher mein explicit; report cron silver volume step 5000; docs mein GS verify-as-you-go stale line hati, NO signal recording shadow exception wazeh; GS file lot formula cTrader volume formula se badla; watcher script Friday 18:23 close-out wake + halal wake gating/Saturday window, shadow procedure mein integrated; Trading Space wording current (GS sab ON, silver symbolId 42, volume/breakeven/watcher/fail-safe/Friday close-out).
- Session scope: all sessions jaari, Muhammad ka session faisla abhi baaki (change nahi kiya).

## Evening scan Tue 2026-12-29 20:55–21:01 PKT — Gold+Silver plan
- Session active Spotware Demo 5944336, balance EUR 60,626.60 (EUR 60,000 top-up shamil), open 0. Band: gold S08 SELL net EUR -26.66 (SL slippage, +1R BE miss pehle logged), silver S08 BUY net EUR -18.82, silver S31 BUY net EUR -18.83. Aaj taken 6, closed 6, 0W/6L, net EUR -129.35.
- H1 trend: gold close 3574.88 < EMA50 3605.43 downtrend SELL only; silver close 41.97 < EMA50 42.13 downtrend SELL only.
- Is scan executed 0: S126 breaks chase ho chuke thay, S101 full-body nahi, baaki kept/PREMIUM setups fresh nahi. Counter-trend BUY fades skip: gold S31/S76/S121, silver S76.
- PREMIUM alag: aaj 0/1 net EUR -22.18; cumulative 0/2 net EUR -29.08. Shadow: Daily Bias ranging se saari 6 trades blocked theen, bachat EUR +129.35; flip-closer 0. Halal close 02:30 PKT reminder, open 0.

## 2026-12-29 Evening report 21:52 PKT — Day final
- Session active Spotware Demo 5944336, balance/equity/free margin EUR 60,626.60 (EUR 60,000 top-up shamil; top-up alag EUR 626.60), open 0. Deals verify: aaj taken 6, closed 6, 0W/6L, net EUR -129.35 / takreeban -5.88R. Gold 3 trades net EUR -72.85, silver 3 trades net EUR -56.50. Per-setup: S08 0/2 -45.48, S101 0/1 -24.01, GS-053 PREMIUM 0/1 -22.18, S26 0/1 -18.85, S31 0/1 -18.83.
- Trend-filter skips 13, counter-trend violation 0, SL/TP/volume sab formula ke mutabiq. PREMIUM alag: aaj 1 trade 0W/1L net EUR -22.18 / -0.95R; cumulative Mon 2026-12-28 se 2 trades 0W/2L net EUR -29.08 / -1.35R. Cumulative plan Mon+Tue: 12 trades 0W/12L net EUR -245.15.
- Wajah/lesson: ranging din (ADX <20), trend flips, 3 trades par +1R breakeven miss (fix aaj 20:28 PKT watcher/scans mein explicit + verified), silver stacking. Shadow: H1 blocked 13, Daily Bias would-block 6 executed (bachat EUR +129.35), flip-closer would-close 0. Halal close aaj raat 02:30 PKT, flat 02:45 tak, abhi open 0.

## 2026-12-30 Halal close-all 02:30 PKT
- Session active, Spotware Demo 5944336. Balance/equity/free margin EUR 60,626.60 (EUR 60,000 top-up shamil; top-up alag EUR 626.60), open 0, pending 0. Koi nayi entry nahi kholi.
- Band ki positions: 0 — Tue 2026-12-29 ki saari 6 trades shaam ko hi band ho chuki theen (0W/6L, net EUR -129.35), raat ko koi nayi trade nahi khuli (deals verify, balance unchanged). Swap/interest ka koi chance nahi.
- Flat verify: get_positions=0, get_pending_orders=0, balance EUR 60,626.60. Flat: HAAN, 02:45 PKT se pehle.
- PREMIUM alag: is halal close mein premium band 0; Tue premium 0W/1L net EUR -22.18, cumulative 0W/2L net EUR -29.08 / -1.35R.
- Shadow finalize (record only): Tue shadow saari 6 trades actual outcomes se finalize, Daily Bias ranging se 6 blocked, bachat EUR +129.35, flip-closer 0, saved/lost EUR 0. Koi pending entry nahi.
- 02:30-03:15 PKT koi entry nahi; us ke baad sirf gold+silver plan + H1 trend filter.

## 2026-12-30 Morning scan 09:34–09:38 PKT — Gold+Silver plan
- Session active Spotware Demo 5944336, balance EUR 60,626.60 (EUR 60,000 top-up shamil; top-up alag EUR 626.60), open 0 scan start, breakeven check clear. Overnight halal close: band 0, flat verify.
- H1 trend: gold close 3550.07 < EMA50 3583.37 downtrend SELL only; silver close 41.05 < EMA50 41.77 downtrend SELL only.
- EXECUTED 1: XAUUSD S08 SELL 09:38 PKT entry 3548.11 vol600 SL3552.11 TP3540.11 risk ~$24 pos314323675 — M15/M5 bearish engulfing 3550 level se, with-trend, fill+SL/TP verified. Equity EUR 60,625.88.
- Silver entry nahi: S126 prev-hour low break close nahi, fresh S08/S26/S78/S101/S07 nahi. Counter-trend BUY skips 5: silver S121 stretch, gold S76 CCI shift-back, dono GS-007 PDL sweep-reclaim, silver S08 bullish engulfing.
- PREMIUM alag: is scan 0 (premium session windows 12:00–13:00 PKT se, GS-146 Z +1.60 trigger nahi); cumulative 0W/2L net EUR -29.08 / -1.35R. Shadow: decisions log, daily bias pending 13:00, flip-closer 0.

### 2026-12-30
## London scan 13:27–13:33 PKT — Gold+Silver plan (London session tag)
- Session active, Spotware Demo 5944336, balance EUR 60,602.00 (EUR 60,000 top-up shamil; top-up alag EUR 602.00), equity fills ke baad EUR 60,596.13, scan start open 0, pending 0. Spot scan start: XAUUSD 3558.23/3558.35, XAGUSD 41.24/41.26. London gold ka worst session raha hai — session tag London, rules same.
- Subah ki trade band: XAUUSD S08 SELL entry 3548.11, SL hit 09:48 PKT exit 3552.29 (SL 3552.11 se slippage), net EUR -24.60, takreeban -1.03R. Aaj closed 1, 0W/1L, net EUR -24.60 (top-up alag). Breakeven enforcement pehle check: scan start open 0, amend nahi banta.
- H1 TREND (last closed 12:00 PKT candle vs EMA50): XAUUSD close 3562.88, EMA50 3580.34 — DOWNTREND, sirf SELL allowed. XAGUSD close 41.41, EMA50 41.72 — DOWNTREND, sirf SELL allowed.
- EXECUTED 1 (with-trend SELL, RR 1:2): XAUUSD S78 SELL 13:32 PKT, entry 3557.85, vol 600, SL 3561.85 ($4.00), TP 3549.85 ($8.00), risk ~$24, positionId 314373667, label MUSE-GS, clientOrderId MUSE-GS-20261230-XAUUSD-S78-1332-SELL. Wajah: M15 13:00 close 3559.50 Bollinger middle band 3559.63 se neeche cross (prev close 3562.88 middle 3559.22 se oopar), H4 downtrend direction, H1 downtrend. Fresh get_positions=0 check, fill + SL/TP verified.
- EXECUTED 2 (with-trend SELL, RR 1:2): XAUUSD S08 SELL 13:32 PKT, entry 3557.82, vol 600, SL 3561.82 ($4.00), TP 3549.82 ($8.00), risk ~$24, positionId 314373684, label MUSE-GS, clientOrderId MUSE-GS-20261230-XAUUSD-S08-1332-SELL. Wajah: M5 13:25 bearish engulfing (open 3559.65, close 3557.97, pehli M5 body 3558.46–3559.64 engulf) 3560 round level / M15 EMA20 ke qareeb se, H1 downtrend. Gold is scan 2/2 cap poora, stacking logged (dono SELL same level). Fill + SL/TP verified.
- EXECUTED 3 (with-trend SELL, RR 1:2): XAGUSD S126 SELL 13:32 PKT, entry 41.26, vol 5000, SL 41.66 ($0.40), TP 40.46 ($0.80), risk ~$20, positionId 314373701, label MUSE-GS, clientOrderId MUSE-GS-20261230-XAGUSD-S126-1332-SELL. Wajah: prev hour (12:00) low 41.30, M15 13:00 body close 41.27 us se neeche break, H1 downtrend. Fill + SL/TP verified.
- EXECUTED 4 (with-trend SELL, RR 1:2): XAGUSD S08 SELL 13:32 PKT, entry 41.26, vol 5000, SL 41.66 ($0.40), TP 40.46 ($0.80), risk ~$20, positionId 314373755, label MUSE-GS, clientOrderId MUSE-GS-20261230-XAGUSD-S08-1332-SELL. Wajah: M15 13:00 bearish engulfing (open 41.41, close 41.27, pehli M15 body 41.32–41.41 engulf), H1 downtrend. Silver is scan 2/2 cap poora, stacking logged (dono SELL same level). Fill + SL/TP verified. S78 silver middle-band cross down (close 41.27 < mid 41.33) bhi tha lekin silver cap 2/2 poora, is liye teesri silver entry nahi.
- TREND-FILTER SKIPS (counter-trend BUY, journal lazmi): XAGUSD S76 M5 CCI -164.9 se -138.4 shift-back BUY skip (downtrend, EMA50 41.72); XAUUSD S08 M5 13:20 bullish engulfing BUY skip (downtrend, EMA50 3580.34).
- Baaki scan H4/H1/M15/M5 kept S + GS/premium: gold S126 prev-hour low 3557.33 body close break nahi, S26 fresh H1 EMA cross nahi (EMA20 3563.51 pehle se EMA50 3580.34 se neeche), S31 outer-band tag+shift nahi, S101 marubozu continuation nahi, S121 stretch chhota (<1.5x ATR), S24 star nahi, S07 fresh inside break nahi. Silver S26 fresh cross nahi, S31/S101/S121/S24/S07 complete nahi. PREMIUM: GS-050/GS-139 H1 inside-bar mother break nahi, GS-053 M15 EMA perfect order short nahi (gold EMA20 EMA50 se oopar, silver signal shartein poori nahi), GS-067 squeeze break nahi (close band ke andar), GS-128 gold R3 3566.55 rejection purana/stale (close pehle hi neeche, price aagay) aur silver R3 41.73 tag nahi hua, GS-146 ratio Z +0.71 (+2 trigger nahi). PREMIUM alag: is scan trades 0; aaj premium trades 0; cumulative Mon 2026-12-28 se trades 2, W/L 0/2, net EUR -29.08 / -1.35R.
- Shadow monitor (record only): Daily Bias 13:00 PKT finalize — XAUUSD sell-only (H4 close 3566.61 < EMA50 3620.33 down, prev day close 3542.75 < Daily EMA20 3646.87 down, H1 ADX 32.2), XAGUSD sell-only (H4 close 41.61 < EMA50 42.20 down, prev day close 41.18 < Daily EMA20 42.80 down, H1 ADX 27.4). Morning S08 SELL shadow allowed tha, actual SL EUR -24.60 shadow mein bhi wahi; morning BUY skips shadow blocked. London 4 SELL shadow allowed (sell-only + H4 agree), close par update hoga. Flip-closer: subah ki trade age ~10min par band, nayi trades age <1h — would-be close nahi. Shadow ne live kuch block/close nahi kiya.

## 2026-12-30 Afternoon scan 16:58–17:10 PKT — Gold+Silver plan
- Session active Spotware Demo 5944336, balance EUR 60,690.79 (top-up EUR 60,000 shamil), equity EUR 60,735.85, open 2 silver SELL, pending 0. Spot XAUUSD 3533.81/3533.90, XAGUSD 40.75/40.77.
- London gold dono TP hit 14:25 PKT: S78 +EUR 44.48, S08 +EUR 44.31 (dono ~+1.85R). Aaj closed 3, 2W/1L, net EUR +64.19 top-up alag.
- BREAKEVEN: silver dono SELL entry 41.26 +1.22R par thay — SL entry 41.26 amend, TP 40.46 resend, verify SL==entry dono (S126 pos314373701, S08 pos314373755).
- H1 trend: gold close 3533.93 < EMA50 3574.98 down SELL only; silver close 40.76 < EMA50 41.58 down SELL only.
- EXECUTED 0: fresh complete with-trend setup nahi (engulfing marginal, S126/S78 puranay, price lows par extended). Counter-trend BUY skips 2: dono S121 stretch fade.
- PREMIUM alag: is scan 0 (GS-146 Z +1.89 trigger nahi, baaki shartein poori nahi); cumulative 0W/2L net EUR -29.08 / -1.35R. Shadow: gold TP shadow allowed wahi result, silver open, flip-closer would-be close 0.

## 2026-12-30 New York scan 18:23–18:26 PKT — Gold+Silver plan
- Session active Spotware Demo 5944336, balance EUR 60,690.79 (EUR 60,000 top-up shamil), equity fills ke baad EUR 60,748.15, scan start open 2 silver, pending 0. Spot XAUUSD 3525.00/3525.06, XAGUSD 40.67/40.70.
- BREAKEVEN pehle check: silver dono SELL entry 41.26 +1.40R, SL pehle se entry 41.26 par — duplicate amend nahi, verify SL==entry dono.
- H1 trend: gold close 3527.61 < EMA50 3573.08 down SELL only; silver close 40.78 < EMA50 41.58 down SELL only.
- EXECUTED 1: XAUUSD S08 SELL 18:25 PKT entry 3523.65 vol600 SL3527.65 TP3515.65 risk ~$24 pos314427251 — M15 18:00 bearish engulfing, with-trend, fill+SL/TP verified.
- EXECUTED 2: XAUUSD S126 SELL 18:25 PKT entry 3523.78 vol600 SL3527.78 TP3515.78 risk ~$24 pos314427259 — prev-hour low 3526.68 M15 body close break, gold 2/2 cap, stacking logged, fill+SL/TP verified.
- Silver nayi entry nahi (S126 break close nahi, S08 duplicate open). Counter-trend BUY skips 5: dono S121 stretch, gold S08 M5 bullish engulfing, silver S76 CCI shift-back, silver GS-128 S3 fade.
- PREMIUM alag: is scan 0 (GS-146 Z +1.57 trigger nahi, baaki shartein poori nahi); cumulative 0W/2L net EUR -29.08 / -1.35R. Aaj closed 3, 2W/1L, net EUR +64.19 top-up alag; open 4. Shadow: dono nayi SELL allowed, flip-closer would-be close 0.

## 2026-12-30 Evening scan 20:55–21:00 PKT — Gold+Silver plan
- Session active Spotware Demo 5944336, balance EUR 60,639.59 (EUR 60,000 top-up shamil), equity fills ke baad EUR 60,637.04, scan start open 0, pending 0. Spot XAUUSD 3536.12/3536.25, XAGUSD 40.81/40.84. Breakeven pehle check: open koi nahi.
- NY ke baad band: gold S08 SL EUR -23.97, gold S126 SL EUR -27.03 (slippage), silver S126+S08 breakeven exit EUR -0.10 each (commission only — breakeven amend ne full SL bachaya). Aaj closed 7, 2W/3L/2BE, net EUR +12.99 top-up alag. Per-setup: S78 1W +44.48; S08 1W/2L/1BE -4.36; S126 0W/1L/1BE -27.13.
- H1 trend: gold close 3557.03 < EMA50 3572.59 down SELL only; silver close 41.33 < EMA50 41.59 down SELL only.
- EXECUTED 1: XAGUSD S78 SELL 20:59 PKT entry 40.82 vol5000 SL41.22 TP40.02 risk ~$20 pos314486342 — M15 middle-band cross down, with-trend, fill+SL/TP verified.
- EXECUTED 2: XAGUSD S126 SELL 20:59 PKT entry 40.83 vol5000 SL41.23 TP40.03 risk ~$20 pos314486353 — prev-hour low 41.06 M15 body close break, silver 2/2 cap, stacking logged, fill+SL/TP verified.
- Gold entry nahi (S126 M15 body close break nahi, S31 target aa gaya/extended, baaki complete nahi). Counter-trend BUY skips 3: dono S76 CCI shift-back, silver S08 M5 bullish engulfing.
- PREMIUM alag: is scan 0 (GS-146 Z +0.54 trigger nahi, baaki shartein poori nahi); aaj premium 0; cumulative 0W/2L net EUR -29.08 / -1.35R. Shadow: dono nayi SELL allowed, band trades shadow outcome wahi, flip-closer would-be close 0. Reminder: halal close-all raat 02:30 PKT.

## Faisla / Rule change — Wed 2026-12-30 21:08 PKT (Muhammad: 'ok kar do change'), effective Thu 2026-12-31
- Muhammad ne approve kar diya: Daily Bias ab SHADOW nahi, LIVE gate hai, Thu 2026-12-31 se. Purana H1-only EMA50 trend gate Mon-Wed 28-30 Dec 2026 raha; 31 Dec se Daily Bias gate chalega.
- Naya rule: roz 13:00 PKT per symbol (gold alag, silver alag) Daily Bias fix hoga — H4 last closed close vs H4 EMA50, aur prev day close vs Daily EMA20. Dono up = sirf BUY, dono down = sirf SELL, conflict ya H1 ADX<20 = ranging, us metal par us din koi trade nahi. Entry ke waqt H4 direction bhi setup se agree hona lazmi hai. 13:00 PKT se pehle nayi entry nahi hogi. Bias data na mile to entry nahi (fail safe).
- Max 2 open total (gold+silver mila kar) — unlimited trades/open wala purana rule khatam. Daily stop: din ka realized net -$50 (~-EUR 43) ya us se neeche ho jaye to us din nayi entry nahi.
- Wajah: Mon 28 Dec ranging gold din mein live 6 trades 0W/6L net EUR -115.80, jabke Daily Bias shadow hota to net EUR -56.49 hota (bachat EUR +59.31). Tue 29 Dec dono metals ranging thay, live 6 trades 0W/6L net EUR -129.35, Daily Bias shadow saari 6 trades block kar deta aur net EUR 0 rehta (bachat EUR +129.35). H1-only gate ranging din mein bhi entries de raha tha, isi liye nuqsan hua.
- Baaki sab same: sirf gold+silver, kept strategies + GS-001..200 ON, Premium Setups alag monitor, risk $25/trade, volume steps (gold 100, silver 5000), +1R breakeven, halal close 02:30 PKT flat 02:45 tak. Flip-closer shadow record-only jaari rahega, live trade close nahi karega.
- Ye note sirf faisla record hai; aaj 30 Dec ki trades puranay H1 gate par hi hui theen, un ki history nahi badli gayi.

## Wed 2026-12-30 — Evening report 21:52 PKT (Gold+Silver)
- Aaj taken 9, closed 7 (2W/3L/2BE), net EUR +12.99 (top-up alag), open 2 silver SELL (S78 40.82, S126 40.83) floating takreeban EUR +33.29. Balance EUR 60,639.59, equity EUR 60,672.88, free margin EUR 60,634.44 (EUR 60,000 top-up shamil).
- Gold closed 5 (2W/3L) EUR +13.19; silver closed 2 BE EUR -0.20. Per-setup: S78 1W EUR +44.48, S08 1W/2L/1BE EUR -4.36, S126 0W/1L/1BE EUR -27.13. London EUR +88.59, NY EUR -51.00, morning EUR -24.60.
- Lesson: London with-trend gold TP kaam kiya; NY lows par chase dono SL; silver breakeven amend ne nuqsan sirf commission rakha.
- Bias aaj shadow dono sellers day (sell-only), saari SELL allowed, counter-trend skips 17, flip-closer would-be close 0. Max-2/daily-stop kal Thu 2026-12-31 se live (aaj London 4 open puranay rule par, violation nahi; daily stop hit nahi).
- PREMIUM alag: aaj 0; cumulative 2026-12-28 se 2 trades 0W/2L net EUR -29.08 / -1.35R.
- Halal close aaj raat 02:30 PKT, flat 02:45 se pehle. Kal se Daily Bias LIVE + max 2 + -$50 stop + 13:00 se pehle entry nahi.

## 2026-12-31 Halal close-all 02:30 PKT
- Session active, Spotware Demo 5944336, balance start EUR 60,639.59, equity EUR 60,674.78 (EUR 60,000 top-up shamil), open 2, pending 0. Koi nayi entry nahi kholi (close-only run).
- Band ki positions 2 (dono Wed evening silver SELL, premium koi nahi): XAGUSD S78 SELL entry 40.82, halal close 40.46, net EUR +16.88 (takreeban +0.90R), swap EUR 0, pos314486342; XAGUSD S126 SELL entry 40.83, halal close 40.46, net EUR +17.35 (takreeban +0.92R), swap EUR 0, pos314486353. Halal close net kul EUR +34.23.
- Wed 2026-12-30 final: taken 9, closed 9, 4W/3L/2BE, net EUR +47.22 (top-up alag). Per-setup: S78 2W +61.36, S08 1W/2L/1BE -4.36, S126 1W/1L/1BE -9.78.
- Flat verify: get_positions=0, get_pending_orders=0, balance/equity/free margin EUR 60,673.82 (EUR 60,000 top-up shamil; top-up alag EUR 673.82). Flat: HAAN, 02:45 PKT se pehle. Swap EUR 0 dono par.
- PREMIUM alag: halal close mein premium band 0; cumulative 2 trades 0W/2L net EUR -29.08 / -1.35R unchanged.
- Shadow finalize: Wed shadow tamam trades actual outcomes se finalize, pending koi nahi; Daily Bias shadow net = live net EUR +47.22, bachat EUR 0; flip-closer would-be 0, saved/lost EUR 0.
- 02:30-03:15 PKT entry nahi. Aaj se Daily Bias LIVE, 13:00 se pehle entry nahi, max 2 open, daily stop -$50/-EUR 43.

## Faisla — One-time New Year close-out (Thu 2026-12-31 08:51 PKT, Muhammad tap)
- Muhammad ne tap karke kaha: "Aaj raat market band honay se pehle sab open positions band kar do, weekend flat rakho".
- ONE-TIME NEW YEAR CLOSE-OUT (Muhammad tap Thu 2026-12-31 08:51 PKT, NOT holiday mode/permanent): Thu 2026-12-31 trading normal Daily Bias rules par (13:00 bias, max 2 open, -$50 daily stop). Thu 23:30 PKT sab open positions band, flat verify, us ke baad nayi entry NAHI. Halal 02:30 close backup rahega. Fri 2027-01-01 koi entry NAHI (band market/stale price), weekend flat. Mon 2027-01-04 ~04:00 PKT plan waisa hi resume, exception expire.
- Ye sirf one-time exception hai, holiday mode ya permanent rule change NAHI hai.

## 2026-12-31 Morning scan 09:34 PKT — Daily Bias LIVE, bias-pending
- Session active Spotware Demo 5944336, balance EUR 60,673.82 (EUR 60,000 top-up shamil), open 0, pending 0. Spot XAUUSD 3576.46/3576.53, XAGUSD 42.08/42.11. Breakeven pehle check: open koi nahi. Flip-closer would-be close 0.
- Nayi entry 0: 13:00 PKT Daily Bias se pehle entry nahi, London scan 13:27 bias compute/log karega. Bias-pending record: XAGUSD S126 BUY (M15 09:00 close 42.05 > prev-hour high 41.92, 09:15 close 42.02 hold) — execute nahi kiya. Gold fresh complete setup nahi.
- Overnight halal band Wed silver S78+S126 net EUR +34.23 swap EUR 0, flat. PREMIUM alag: is run 0; cumulative 2 trades 0W/2L net EUR -29.08 / -1.35R. Aaj raat 23:30 PKT one-time New Year close-out.

## 2026-12-31 London scan 13:27 PKT — Daily Bias LIVE day 1
- Session active Spotware Demo 5944336, balance EUR 60,673.82 (EUR 60,000 top-up shamil), open 0, pending 0. Spot XAUUSD 3566.68/3566.85, XAGUSD 42.31/42.34. Breakeven pehle check: open koi nahi. Flip-closer would-be close 0.
- Daily Bias 13:00 PKT: XAUUSD SELL-ONLY (H4 close 3568.53 < EMA50 3602.76 down, prev close 3526.00 < Daily EMA20 3664.33 down, H1 ADX 26.2). XAGUSD RANGING/no-trade (H4 42.02 > EMA50 41.93 up, prev close 40.47 < Daily EMA20 43.17 down, conflict, ADX 25.4).
- Morning XAGUSD S126 BUY bias-pending finalize: BLOCKED (silver ranging). Gold fresh clean SELL setup nahi: S08 M15 engulfing price reclaim (3566.68) se invalid, S126 prev-hour low break nahi, S76 CCI shift-back nahi, GS-002/005 incomplete. Limits pass thay (open 0/2, daily stop hit nahi) lekin setup nahi, is liye entry 0.
- Executed aaj 0, open 0. PREMIUM alag: is run 0; cumulative 2 trades 0W/2L net EUR -29.08 / -1.35R. Aaj raat 23:30 PKT one-time New Year close-out, Fri entry nahi.

## 2026-12-31 Afternoon scan 16:58 PKT — Daily Bias LIVE
- Session active Spotware Demo 5944336, balance EUR 60,673.82 (EUR 60,000 top-up shamil), open 0, pending 0. Spot XAUUSD 3557.60/3557.72, XAGUSD 42.08/42.10. Breakeven pehle check: open koi nahi. Flip-closer would-be close 0.
- Daily Bias: XAUUSD SELL-ONLY, XAGUSD RANGING/no-trade. H4 gold down agree, H1 ADX takreeban 22. Limits pass (open 0/2, daily stop hit nahi) lekin fresh clean gold SELL setup nahi: S126 prev-hour low 3548.24 break nahi, S08 closed-bar bearish engulfing nahi, S76/S31 shift-back BUY bias-blocked, premium trigger koi nahi. Entry 0, aaj executed 0, flat recheck.
- PREMIUM alag: is run 0; cumulative 2 trades 0W/2L net EUR -29.08 / -1.35R. Aaj raat 23:30 PKT one-time New Year close-out, Fri entry nahi.

## 2026-12-31 New York scan 18:23 PKT — Daily Bias LIVE
- Session active Spotware Demo 5944336, balance EUR 60,673.82 (EUR 60,000 top-up shamil), open 0, pending 0. Spot XAUUSD 3553.32/3553.38, XAGUSD 41.93/41.96. Breakeven pehle check: open koi nahi. Flip-closer would-be close 0.
- Daily Bias: XAUUSD SELL-ONLY, XAGUSD RANGING/no-trade. H4 gold down agree (11:00 close 3566.34 < EMA50 takreeban 3601.8). Limits pass (open 0/2, daily stop hit nahi, aaj nayi trades realized EUR 0) lekin fresh clean gold SELL setup nahi: S126 prev-hour low 3551.46 body-close break nahi, S08 engulfing nahi, S76 CCI -65.1 extreme nahi, S78 fresh middle cross nahi, premium GS-050/139 inside break nahi, GS-053/067/128 trigger nahi, GS-146 silver BUY bias-blocked. Entry 0, aaj executed 0, flat.
- PREMIUM alag: is run 0; cumulative 2 trades 0W/2L net EUR -29.08 / -1.35R. Aaj raat 23:30 PKT one-time New Year close-out, Fri entry nahi.

## 2026-12-31 Evening scan 20:55 PKT — Daily Bias LIVE
- Session active Spotware Demo 5944336, balance EUR 60,673.82 (EUR 60,000 top-up shamil), open 0, pending 0. Spot XAUUSD 3573.11/3573.19, XAGUSD 42.40/42.43. Breakeven pehle check: open koi nahi. Flip-closer would-be close 0.
- Daily Bias: XAUUSD SELL-ONLY, XAGUSD RANGING/no-trade. H4 gold down agree (3568.62 < EMA50 3599.88). Limits pass (open 0/2, daily stop hit nahi) lekin fresh clean gold SELL setup nahi: S126 prev-hour low 3567.40 break nahi, S08 clean level engulfing nahi, GS-001 FVG midpoint entry guzar chuki chase nahi, premium trigger koi nahi, GS-146 silver leg bias-blocked. Entry 0, aaj executed 0, flat.
- PREMIUM alag: is run 0; cumulative 2 trades 0W/2L net EUR -29.08 / -1.35R. Aaj raat 23:30 PKT one-time New Year close-out, halal 02:30 backup, Fri entry nahi.

## 2026-12-31 Evening report 21:52 PKT — Daily Bias LIVE day 1
- Session active Spotware Demo 5944336, balance/equity/free margin EUR 60,673.82 (EUR 60,000 top-up shamil), open 0, pending 0. Breakeven pehle check: open koi nahi. Flip-closer would-be close 0, saved/lost EUR 0.
- Aaj nayi executed 0, won 0, lost 0, open 0, net EUR 0. Gold 0, silver 0, har session 0, per-setup koi trade nahi. Aaj deals sirf halal band Wed silver S78 +EUR 16.88 / S126 +EUR 17.35 (swap EUR 0).
- Daily Bias: XAUUSD SELL-ONLY, XAGUSD RANGING/no-trade. Compliance saaf: counter-bias 0, ranging trade 0, 13:00 se pehle entry 0, violation koi nahi. Bias-blocked 5 instances (silver S126 BUY, gold S76/S31 BUY, GS-146 silver leg x2).
- Max-2: nayi open max 0, limit cross nahi. Daily stop -$50 hit nahi (realized EUR 0).
- PREMIUM alag: aaj 0 trades net EUR 0; cumulative Mon 2026-12-28 se 2 trades 0W/2L net EUR -29.08 / -1.35R.
- Lesson: clean trigger na mile to no-trade hi sahi trade hai. Aaj raat 23:30 PKT one-time New Year close-out baqi (open 0), halal 02:30 backup, Fri 2027-01-01 entry nahi.

## 2026-12-31 One-time New Year close-out 23:30 PKT (Muhammad tap 08:51 PKT)
- Session active, Spotware Demo 5944336, balance/equity/free margin EUR 60,673.82 (EUR 60,000 top-up shamil; top-up alag EUR 673.82). Close-only run, nayi entry nahi kholi.
- Band ki positions: 0 — account pehle se flat tha, aaj nayi executed trades 0 theen (Daily Bias LIVE day 1, gold sell-only, silver ranging). Pending orders cancel: 0.
- Close-out net: EUR 0. Koi close nahi hua.
- PREMIUM alag: is close-out mein premium band 0, net EUR 0; cumulative 2 trades 0W/2L net EUR -29.08 / -1.35R unchanged.
- Flat verify: HAAN — final get_positions=0, get_pending_orders=0, balance/equity EUR 60,673.82.
- Note: us ke baad nayi entry NAHI, Fri 2027-01-01 koi entry NAHI, weekend flat, Mon 2027-01-04 ~04:00 PKT plan waisa hi resume, exception expire. Halal 02:30 PKT backup rahega. One-time exception, holiday mode/permanent NAHI.

## 2027-01-01 Halal close-all 02:30 PKT (New Year close-out backup)
- Session active, Spotware Demo 5944336, balance/equity/free margin EUR 60,673.82 (EUR 60,000 top-up shamil; top-up alag EUR 673.82). Close-only run, nayi entry nahi kholi.
- Band ki positions: 0 — Thu 23:30 PKT one-time New Year close-out ke baad account pehle se flat tha. Pending cancel: 0. Halal close net EUR 0.
- PREMIUM alag: premium band 0, net EUR 0; cumulative 2 trades 0W/2L net EUR -29.08 / -1.35R unchanged.
- Flat verify: HAAN — get_positions=0, get_pending_orders=0, balance/equity EUR 60,673.82, 02:45 PKT se pehle.
- Shadow finalize: Thu tamam decisions actual se finalize, pending 0; flip-closer would-be 0, saved/lost EUR 0.
- Fri 2027-01-01 koi entry NAHI, weekend flat, Mon 2027-01-04 ~04:00 PKT resume.

## 2027-01-01 Morning scan 09:34 PKT — New Year exception, flat verify
- Session active, Spotware Demo 5944336, balance/equity/free margin EUR 60,673.82 (EUR 60,000 top-up shamil; top-up alag EUR 673.82), open 0, pending 0, flat verify HAAN.
- Breakeven: open koi nahi, amend nahi. Flip-closer shadow would-be 0, live close nahi.
- Nayi entry 0: Fri one-time New Year exception, bias-pending setup record-as-trade nahi. Aaj executed 0, net EUR 0.
- PREMIUM alag: is run 0; cumulative 2 trades 0W/2L net EUR -29.08 / -1.35R unchanged.
- Weekend flat, Mon 2027-01-04 ~04:00 PKT resume, exception expire.

## 2027-01-01 London scan 13:27 PKT — New Year exception, flat verify
- Session active, Spotware Demo 5944336, balance/equity/free margin EUR 60,673.82 (EUR 60,000 top-up shamil; top-up alag EUR 673.82), open 0, pending 0, flat verify HAAN.
- Breakeven: open koi nahi, amend nahi. Flip-closer shadow would-be 0, live close nahi.
- Nayi entry 0: Fri one-time New Year exception, bias se entry allow NAHI. Aaj executed 0, net EUR 0. Open 0/2, daily stop hit nahi.
- PREMIUM alag: is run 0; cumulative 2 trades 0W/2L net EUR -29.08 / -1.35R unchanged.
- Weekend flat, Mon 2027-01-04 ~04:00 PKT resume, exception expire.

## 2027-01-01 Afternoon scan 16:58 PKT — New Year exception, flat verify
- Session active, Spotware Demo 5944336, balance/equity/free margin EUR 60,673.82 (EUR 60,000 top-up shamil; top-up alag EUR 673.82), open 0, pending 0, flat verify HAAN.
- Breakeven: open koi nahi, amend nahi. Flip-closer shadow would-be 0, live close nahi.
- Nayi entry 0: Fri one-time New Year exception, bias se entry allow NAHI. Aaj executed 0, net EUR 0. Open 0/2, daily stop hit nahi.
- PREMIUM alag: is run 0; cumulative 2 trades 0W/2L net EUR -29.08 / -1.35R unchanged.
- Weekend flat, Mon 2027-01-04 ~04:00 PKT resume, exception expire.

## 2027-01-01 New York / Friday close-out 18:23 PKT — New Year exception, flat verify
- Session active, Spotware Demo 5944336, balance/equity/free margin EUR 60,673.82 (EUR 60,000 top-up shamil; top-up alag EUR 673.82), open 0, pending 0, flat verify HAAN.
- Breakeven: open koi nahi, amend nahi. Flip-closer shadow would-be 0, live close nahi.
- Friday close-out band 0, pending cancel 0, net EUR 0. Nayi entry 0: Fri one-time New Year exception, bias se entry allow NAHI. Aaj executed 0, net EUR 0. Open 0/2, daily stop hit nahi.
- PREMIUM alag: is run 0, net EUR 0; cumulative 2 trades 0W/2L net EUR -29.08 / -1.35R unchanged.
- Weekend flat, Mon 2027-01-04 ~04:00 PKT resume, exception expire.

## 2027-01-01 Evening scan 20:55 PKT — New Year exception, flat verify
- Session active, Spotware Demo 5944336, balance/equity/free margin EUR 60,673.82 (EUR 60,000 top-up shamil; top-up alag EUR 673.82), open 0, pending 0, flat verify HAAN.
- Breakeven: open koi nahi, amend nahi. Flip-closer shadow would-be 0, live close nahi.
- Nayi entry 0: Fri one-time New Year exception, bias se entry allow NAHI. Aaj executed 0, net EUR 0. Open 0/2, daily stop hit nahi.
- PREMIUM alag: is run 0, net EUR 0; cumulative 2 trades 0W/2L net EUR -29.08 / -1.35R unchanged.
- Weekend flat, Mon 2027-01-04 ~04:00 PKT resume, exception expire. Halal close-all tonight 02:30 PKT reminder (open 0).

## 2027-01-01 Evening report 21:52 PKT + Friday weekly summary
- Session active Spotware Demo 5944336, balance/equity/free margin EUR 60,673.82 (top-up alag EUR 673.82), open 0, pending 0, flat verify HAAN. Aaj deals/orders 0 — Fri exception compliance saaf, violation koi nahi. Executed 0, net EUR 0, max-2 ok, daily stop hit nahi, flip would-close 0.
- PREMIUM alag: aaj 0; cumulative/week 2 trades 0W/2L net EUR -29.08 / -1.35R.
- Week Mon 28 Dec–Fri 1 Jan: Live 21 trades 4W/15L/2BE net EUR -197.93 (Mon -115.80, Tue -129.35, Wed +47.22, Thu 0, Fri 0) | Flip-closer hota to wahi, farq EUR 0. Thu Daily Bias LIVE day1 violation 0. Lesson: ranging din entries sab se bara nuqsan, clean trend din profit.
- Halal close tonight 02:30 PKT open 0 expected. Weekend flat, Mon 2027-01-04 ~04:00 PKT resume, exception expire.
