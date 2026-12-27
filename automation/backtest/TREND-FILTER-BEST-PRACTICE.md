# Trend Filter Best Practice — H4/H1/M15, Structure, Daily Bias, ADX

Muhammad ki request 2026-12-27: trend spot karne ka best tareeqa nikalo — aaj buy favour, sellers dominant, ya market ranging, ye pehle se pata chale. H4+H1+M15 combo check karo.

## Tareeqa

Variants existing raw trade data par test hue (overlap 18:00–22:00 PKT + New York 22:00–02:30 PKT, $25 risk, max 2 open, −$50 daily stop, halal close 02:30 PKT, proper replay cap/stop interactions ke saath):

- **A** H1 EMA50 only (current baseline)
- **B** H4 EMA50 only (H4 bars M15 se resample)
- **C** H4+H1 EMA50 agree
- **D** H4+H1+M15 EMA50 agree
- **E** H4 structure (HH/HL vs LH/LL swing) + H1 EMA50
- **F** Daily bias: 13:00 PKT par fixed — H4 trend + previous day close vs Daily EMA20 agree, aur H1 ADX ≥20; warna range/no-bias day, koi trade nahi
- **G** ADX(14) H1 >25, direction DI se
- **H** ADX>20 + H1
- **I** H4+H1+ADX>20
- **K** DailyBias+H1
- **M** H4+DailyBias agree
- **J** No filter (muqabla)

Teen test sets: (1) September random combo 12 setups, (2) Premium 6 Aug–Nov, (3) saaray testable setups Aug–Nov.

## 1. September random combo (baseline −$107.67)

| Variant | Trades | W/L | Win% | Net $ | Blocked W/L vs A |
|---|---:|---|---:|---:|---|
| A H1 | 45 | 16/29 | 35.6 | −107.67 | — |
| B H4 | 38 | 18/20 | 47.4 | **+207.40** | 3/10 |
| C H4+H1 | 34 | 13/21 | 38.2 | +26.94 | 3/10 |
| D H4+H1+M15 | 26 | 9/17 | 34.6 | −5.96 | 9/15 |
| E Struct+H1 | 30 | 11/19 | 36.7 | +30.92 | 6/11 |
| F DailyBias | 25 | 13/12 | 52.0 | **+306.19** | 10/17 |
| G ADX>25 | 25 | 11/14 | 44.0 | −14.86 | 5/15 |
| H ADX>20+H1 | 34 | 13/21 | 38.2 | −46.54 | 3/8 |
| I H4+H1+ADX | 28 | 11/17 | 39.3 | +35.97 | 5/13 |
| M H4+Bias | 25 | 13/12 | 52.0 | **+306.19** | 10/17 |
| J NoFilter | 46 | 20/26 | 43.5 | −42.35 | — |

## 2. Premium 6, Aug–Nov (baseline −$166.17)

| Variant | Trades | W/L | Win% | Net $ | Aug | Sep | Oct | Nov |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| A H1 | 101 | 36/65 | 35.6 | −166.17 | −11.60 | −196.68 | −49.08 | +91.19 |
| B H4 | 93 | 33/60 | 35.5 | −160.57 | −85.98 | −8.83 | −143.45 | +77.69 |
| C H4+H1 | 68 | 22/46 | 32.4 | −192.55 | −126.36 | −127.34 | −46.54 | +107.69 |
| D H4+H1+M15 | 61 | 19/42 | 31.1 | −196.54 | −153.55 | −127.34 | −28.58 | +112.93 |
| E Struct+H1 | 58 | 20/38 | 34.5 | −9.96 | +53.28 | −25.80 | −150.77 | +113.33 |
| F DailyBias | 46 | 22/24 | 47.8 | **+295.05** | +42.20 | +116.40 | +73.03 | +63.42 |
| G ADX>25 | 53 | 17/36 | 32.1 | −200.81 | −105.75 | −138.69 | +149.50 | −105.87 |
| I H4+H1+ADX | 47 | 17/30 | 36.2 | −25.90 | −27.79 | −153.69 | +110.44 | +45.14 |
| K Bias+H1 | 35 | 16/19 | 45.7 | +175.97 | — | — | — | — |
| M H4+Bias | 44 | 22/22 | 50.0 | **+349.18** | — | — | — | — |
| J NoFilter | 154 | 49/105 | 31.8 | −563.40 | −266.26 | −154.11 | −163.85 | +20.82 |

DailyBias Premium 6 mein chaaron mahinay positive raha — wahid variant jis ne ye kiya. Blocked vs baseline: 21 wins aur 47 losses roke, blocked net −$351.

## 3. Saaray testable setups, Aug–Nov (baseline +$12.37)

| Variant | Trades | W/L | Win% | Net $ | Aug | Sep | Oct | Nov |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| A H1 | 277 | 119/157 | 43.1 | +12.37 | +82.79 | −504.58 | −12.74 | +446.90 |
| B H4 | 279 | 133/145 | 47.8 | **+662.46** | +12.54 | +127.75 | +205.37 | +316.80 |
| C H4+H1 | 244 | 115/128 | 47.3 | +547.51 | +283.34 | −142.38 | −24.63 | +431.18 |
| D H4+H1+M15 | 217 | 99/116 | 46.0 | +434.95 | +371.13 | −230.55 | +71.58 | +222.79 |
| E Struct+H1 | 221 | 84/136 | 38.2 | −351.37 | +22.05 | −333.16 | −301.82 | +261.56 |
| F DailyBias | 180 | 87/92 | 48.6 | +625.36 | +369.05 | +258.05 | +157.06 | −158.80 |
| G ADX>25 | 176 | 65/110 | 37.1 | −561.19 | +354.36 | −609.31 | −2.62 | −303.62 |
| M H4+Bias | 173 | 86/86 | 50.0 | **+709.31** | — | — | — | — |
| J NoFilter | 295 | 129/166 | 43.7 | −52.63 | −65.07 | −320.04 | −127.60 | +460.08 |

Note: all-setups sim mein max-2 cap ki wajah se kaunsi trades pehle lagti hain ye order par depend karta hai; numbers direction ke liye hain, exact guarantee nahi.

## Daily bias accuracy (gold, 13:00 PKT bias vs din ka move)

| Month | Bias sahi | Bias ghalat | Range/no-bias din |
|---|---:|---:|---:|
| Aug | 11 | 2 | 8 |
| Sep | 6 | 7 | 9 |
| Oct | 3 | 6 | 13 |
| Nov | 8 | 7 | 6 |

Bias direction takreeban 56% din sahi raha jab bias tha. Asal faida direction prediction se zyada ye hai ke range/conflict walay din trades hi nahi lageen.

## Recommendation — best practice

1. **Roz 13:00 PKT daily bias fix karo:** H4 EMA50 trend + previous day close vs Daily EMA20. Dono up = buy-only din, dono down = sell-only din, conflict ya ADX<20 = ranging din, koi trade nahi.
2. **Entry par H4 EMA50 bhi direction se agree kare** (variant M — teeno test sets mein sab se acha ya barabar).
3. **M15 confirmation mat lagao** — har test mein H4+H1+M15, H4+H1 se bura raha. M15 trend boht jaldi palat-ta hai.
4. **H1 akela kaafi nahi** — September random combo aur Premium dono mein H1 baseline negative raha jabke daily bias positive.
5. **ADX akela direction ke liye mat use karo** — ADX>25 DI sab se buray variants mein tha. ADX sirf ranging pehchanne ke liye (ADX<20 = no trade).

## Hadd (honest)

- Sample chhota hai: 4 mahinay, Premium par sirf 44–46 trades daily-bias variants mein. Daily bias ki definition isi data par test hui hai, is liye kuch selection bias mumkin hai.
- December aur Jan–Jul par ye variants abhi test nahi hue. Live lagane se pehle unseen mahinon par check behtar hoga.
- Commission model nahi, sirf spread kata hai.
