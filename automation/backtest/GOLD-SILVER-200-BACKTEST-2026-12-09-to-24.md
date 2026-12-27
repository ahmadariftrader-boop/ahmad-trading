# Gold+Silver 200 Setups Backtest — 9 se 24 December 2026

## Muhammad ke liye summary (Roman English)

Agar 9 December ko $10,000 se shuru karte aur 200 setups mein se jo setups price data se mechanically test ho sakay, un sab par har trade $25 risk lete (London, London+NY overlap, New York sessions; har raat 2:30 AM halal close), to 24 December tak account **$7,477** par hota. Kul **1,240 trades, net −100.91R, nuqsan −$2,523 (−25.2%)**, win rate 37.2%.

Seedhi baat: 200 setups ek saath chalana nuqsan hai, kyun ke boht se setups ek hi move par ulta/sidha stack ho jate hain aur silver ne khaas nuqsan diya. Kuch setups achay chale (GS-133, GS-057, GS-097, GS-066) lekin sample sirf 12 trading days hai, is liye ye ranking abhi final nahi. 42 setups test hi nahi ho sakay kyun ke un ke liye news values, COT, yields, DXY jaisa data chahiye jo hamare paas nahi — un ke results invent nahi kiye gaye.

## Key numbers

- Account: $10,000 start (9 Dec) -> **$7,477.15** (24 Dec), net **−100.91R / −$2,522.85**
- Trades: 1,240 (461 jeet, 779 haar, win 37.2%); exits SL 683, TP 282, halal-close 257, data-end-close 18
- Max drawdown: **$3,542** (peak $11,016 on 14 Dec se); worst day 22 Dec −41.93R / −$1,048
- Max ek waqt open trades: 51 (9 Dec 19:00 PKT), kul open risk $1,275 (account ka 12.75%)
- Sessions: London 589 trades −49.83R; London+NY overlap 498 trades −18.93R; New York 153 trades −32.15R
- Gold: 755 trades −53.46R. Silver: 485 trades −47.46R
- Setups: 200 mein se 66 mechanical, 92 proxy (definition ko price-only rule mein badal kar, har proxy neechay likha hai), 42 untestable (wajah ke saath). Test hue setups mein se 18 ka koi trade trigger nahi hua.

## Equity curve by day

| Din | Trades | Jeet | Net R | Account $ |
|---|---|---|---|---|
| 2026-12-09 | 145 | 48 | -9.86 | 9,753.50 |
| 2026-12-10 | 107 | 54 | +29.17 | 10,482.67 |
| 2026-12-11 | 86 | 29 | -15.29 | 10,100.44 |
| 2026-12-14 | 100 | 56 | +36.63 | 11,016.20 |
| 2026-12-15 | 96 | 24 | -38.19 | 10,061.51 |
| 2026-12-16 | 103 | 32 | -23.92 | 9,463.54 |
| 2026-12-17 | 106 | 34 | -10.91 | 9,190.84 |
| 2026-12-18 | 104 | 42 | -9.73 | 8,947.63 |
| 2026-12-21 | 91 | 55 | +24.30 | 9,555.20 |
| 2026-12-22 | 106 | 29 | -41.93 | 8,506.86 |
| 2026-12-23 | 115 | 38 | -11.64 | 8,215.94 |
| 2026-12-24 | 81 | 20 | -29.55 | 7,477.15 |

## Method aur limitations (honest)

- Data: cTrader Spotware demo 5944336 se XAUUSD/XAGUSD M15+H1+D1 trendbars, warmup 16 Nov se, entries 9-24 Dec. Data 24 Dec 23:30 PKT par khatam (Christmas Eve early close), is liye 18 trades halal 02:30 ki jagah data-end par band hue.
- Entry closed-bar signal ke baad next M15 open; SL/TP intrabar, ek hi bar mein dono = SL (loss). Spread cost: gold $0.20, silver $0.03 per trade R mein kata. Commission model nahi hua (asal result is se thoda bura hoga). Breakeven rule apply nahi hua.
- Risk har trade $25 fixed, RR har setup 1:1.8-1:2.3 (zyada tar 2.0). Halal: 02:30 PKT force close, 02:30-03:15 entry nahi. Sessions London 13-18, overlap 18-22, NY 22-02:30 PKT.
- Unlimited/stacking: sab setups independent chale, is liye ek hi move par darjanon trades stack hue — bilkul waisa jaisa live unlimited plan mein hoga. Yehi nuqsan ki sab se bari wajah hai.
- Proxy setups asal discretionary setup ka exact test nahi hain; M5/M1 definitions M15 par test hueen, FVG/OB limit entry ki jagah aksar next-open entry use hua. 21 gold trades ka SL $25 se zyada wide tha (1 oz minimum par $25 risk size mumkin nahi) — R comparability ke liye shamil rakhe, flag kiye gaye.
- Period regime: gold takreeban $3,850 se $3,637 aur silver $47 se $42.6 gira; breakout setups ko faida, fade/reversion ko nuqsan. 12 din ka sample kisi setup ko proven nahi banata.

## Per-setup table (net R descending)

| Setup | Naam | Status | Trades | Jeet | Haar | Win% | Net R | Net $ |
|---|---|---|---|---|---|---|---|---|
| GS-133 | Value Area Acceptance Breakout (VAH/VAL) | proxy | 19 | 11 | 8 | 58% | +11.11 | +278 |
| GS-057 | RSI 50 Momentum Cross + EMA 200 Filter | mechanical | 39 | 16 | 23 | 41% | +8.23 | +206 |
| GS-097 | Stochastic RSI Pullback Timing in Trend | mechanical | 44 | 20 | 24 | 45% | +7.36 | +184 |
| GS-066 | Bollinger Band Bounce (close back inside) | proxy | 15 | 8 | 7 | 53% | +7.01 | +175 |
| GS-053 | EMA Perfect Order (20/50/200) Pullback | mechanical | 7 | 5 | 2 | 71% | +6.82 | +170 |
| GS-146 | Gold/Silver Ratio Z-Score +2 Pairs | proxy | 10 | 6 | 4 | 60% | +6.63 | +166 |
| GS-054 | 20 EMA Pullback in 20/50 Trend | mechanical | 17 | 9 | 8 | 53% | +5.86 | +146 |
| GS-030 | Inducement (IDM) Swept → Extreme POI Entry | proxy | 3 | 3 | 0 | 100% | +5.63 | +141 |
| GS-084 | CCI Zero-Line Pullback Confirmation | mechanical | 34 | 18 | 16 | 53% | +5.56 | +139 |
| GS-056 | Silver Gold-Filtered EMA 9/21 Pullback (silver-specific) | proxy | 11 | 6 | 5 | 55% | +5.29 | +132 |
| GS-067 | Bollinger Squeeze Breakout | proxy | 6 | 4 | 2 | 67% | +5.28 | +132 |
| GS-065 | Bollinger + RSI Mean Reversion M15 | mechanical | 10 | 5 | 5 | 50% | +4.72 | +118 |
| GS-139 | Inside-Bar Mother-Candle Breakout at Session Level | proxy | 30 | 13 | 17 | 43% | +4.66 | +116 |
| GS-111 | NY 30-Minute Opening Range Breakout with Retest | mechanical | 20 | 10 | 10 | 50% | +4.64 | +116 |
| GS-050 | Inside-Bar Compression Break at Session Edge | proxy | 12 | 6 | 6 | 50% | +4.56 | +114 |
| GS-093 | Aroon Oscillator +/-50 / 70-30 Trend Pullback | mechanical | 21 | 9 | 12 | 43% | +4.30 | +108 |
| GS-101 | Asia Range London Close-Confirmed Breakout | mechanical | 6 | 5 | 1 | 83% | +4.00 | +100 |
| GS-075 | Ichimoku Tenkan/Kijun Strong Cross (cloud-filtered) | mechanical | 9 | 5 | 4 | 56% | +3.11 | +78 |
| GS-028 | Propulsion Block — OB Defence Candle | proxy | 12 | 5 | 7 | 42% | +2.92 | +73 |
| GS-017 | Trendline Liquidity Sweep — Structure Holds | proxy | 9 | 4 | 5 | 44% | +2.80 | +70 |
| GS-069 | Silver Squeeze Exhaustion Reversal (BB + RSI 7) | proxy | 3 | 2 | 1 | 67% | +2.65 | +66 |
| GS-134 | LBMA AM Fix Momentum/Reversal | proxy | 12 | 5 | 7 | 42% | +2.50 | +62 |
| GS-031 | LIT Extreme POI vs Decisional OB (Gold Scalp) | proxy | 1 | 1 | 0 | 100% | +2.29 | +57 |
| GS-092 | Money Flow Index 80/20 Turn at Support/Resistance | proxy | 2 | 2 | 0 | 100% | +2.05 | +51 |
| GS-070 | VWAP Momentum Cross + Candle Confirmation | proxy | 1 | 1 | 0 | 100% | +1.98 | +50 |
| GS-001 | NY AM Silver Bullet (Gold) | proxy | 1 | 1 | 0 | 100% | +1.98 | +50 |
| GS-159 | Core PCE Surprise (Fed's Preferred Gauge) | proxy | 1 | 1 | 0 | 100% | +1.97 | +49 |
| GS-041 | NWOG Reaction — Weekend Gap CE Retest | proxy | 1 | 1 | 0 | 100% | +1.97 | +49 |
| GS-135 | LBMA PM Fix + Silver Noon Auction Alignment | proxy | 4 | 2 | 2 | 50% | +1.91 | +48 |
| GS-045 | London Close Reversal — Profit-Taking Pullback | proxy | 1 | 1 | 0 | 100% | +1.89 | +47 |
| GS-104 | Asia Narrow-Range Trend-Filtered Breakout | proxy | 5 | 3 | 2 | 60% | +1.65 | +41 |
| GS-051 | EMA 20/50 Crossover (closed-bar) | mechanical | 8 | 5 | 3 | 62% | +1.63 | +41 |
| GS-023 | Mitigation Block — Failure Swing (No Sweep) | proxy | 3 | 2 | 1 | 67% | +1.58 | +39 |
| GS-047 | Silver COMEX Open Sweep — MSS + FVG | proxy | 4 | 2 | 2 | 50% | +1.46 | +37 |
| GS-076 | Ichimoku Kijun / Cloud-Top Pullback (trend filter) | mechanical | 3 | 2 | 1 | 67% | +1.44 | +36 |
| GS-003 | NY PM Silver Bullet | proxy | 1 | 1 | 0 | 100% | +1.44 | +36 |
| GS-103 | Asia Breakout Pullback-to-Edge Retest | mechanical | 5 | 3 | 2 | 60% | +1.42 | +36 |
| GS-109 | New York PM Silver Bullet FVG | proxy | 1 | 1 | 0 | 100% | +1.19 | +30 |
| GS-013 | Asian Range Breakout Continuation (London Break) | mechanical | 5 | 4 | 1 | 80% | +1.11 | +28 |
| GS-020 | OTE + Order Block in Discount/Premium | proxy | 2 | 1 | 1 | 50% | +0.97 | +24 |
| GS-058 | RSI 9 Recovery Pullback at Support (EMA 50 trend) | proxy | 2 | 1 | 1 | 50% | +0.93 | +23 |
| GS-025 | IFVG Reversal — Inverted Gap Retest | proxy | 2 | 1 | 1 | 50% | +0.93 | +23 |
| GS-036 | CISD Early Trigger — Close Through Sweep-Run Open | proxy | 2 | 1 | 1 | 50% | +0.93 | +23 |
| GS-095 | Guppy GMMA Long-Group Pullback | mechanical | 10 | 4 | 6 | 40% | +0.85 | +21 |
| GS-118 | Monday Range Breakout (Tue-Thu) | mechanical | 6 | 3 | 3 | 50% | +0.83 | +21 |
| GS-110 | NY 15-Minute Opening Range Breakout | mechanical | 11 | 5 | 6 | 45% | +0.79 | +20 |
| GS-035 | Market Maker Sell Model (MMSM) — Terminal Sweep Top | proxy | 6 | 3 | 3 | 50% | +0.77 | +19 |
| GS-044 | Daily Bias Draw — PDH/PDL Continuation Pullback | proxy | 8 | 3 | 5 | 38% | +0.66 | +17 |
| GS-019 | OTE + FVG Continuation (62–79%) | proxy | 3 | 1 | 2 | 33% | +0.59 | +15 |
| GS-078 | ADX Regime Switch — Range Reversion When ADX < 20 | mechanical | 10 | 4 | 6 | 40% | +0.46 | +12 |
| GS-062 | MACD Signal Cross with Zero-Line Filter | mechanical | 2 | 1 | 1 | 50% | +0.25 | +6 |
| GS-063 | MACD Pullback Below Zero Above EMA 200 | mechanical | 3 | 2 | 1 | 67% | +0.19 | +5 |
| GS-090 | Hull Moving Average Turn (HMA20 + HMA50 rising) | mechanical | 7 | 3 | 4 | 43% | +0.18 | +5 |
| GS-055 | Golden Cross / Death Cross Regime + Intraday Pullback | proxy | 16 | 5 | 11 | 31% | +0.09 | +2 |
| GS-094 | Williams Alligator + Fractal Break | mechanical | 15 | 7 | 8 | 47% | +0.03 | +1 |
| GS-008 | Turtle Soup Plus One — 20-Day Extreme Reclaim | mechanical | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-012 | TGIF Friday Retracement Fade | proxy | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-042 | NDOG Ladder — NY AM Gap Reaction | proxy | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-059 | RSI Divergence H4 Filtered (70/30 cross-back + structure break) | proxy | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-108 | New York AM Silver Bullet FVG | proxy | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-123 | Silver $50 Major Round-Level Breakout Retest | mechanical | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-140 | Donchian 20-Day Breakout (Intraday) | proxy | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-141 | Donchian 20-Day + 200 SMA Filter Breakout | proxy | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-142 | Monday Weekend Gap Fade to Prior Close | proxy | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-143 | Weekend Gap Runaway Pullback Continuation | proxy | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-144 | NWOG Midpoint Reaction | mechanical | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-149 | DXY SMT Divergence Gold Reversal | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-150 | DXY + Real Yields Alignment Breakout Filter | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-151 | CPI Surprise Second-Phase Continuation | proxy | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-152 | CPI Spike Fade (Inflation-Hedge vs Rate-Hike Reversal) | proxy | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-153 | NFP Wage-Override Play | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-154 | NFP Pre-News Range Break-and-Hold | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-155 | NFP Revision Flip | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-156 | FOMC Statement Whipsaw Fade | proxy | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-158 | FOMC Dot-Plot / SEP Surprise | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-160 | PPI-to-PCE Pipeline Front-Run | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-161 | Retail Sales Growth Scare / Goldilocks | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-162 | ISM Prices-Paid Stagflation Long | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-163 | Jobless Claims / JOLTS Labour-Cooling Sequence | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-164 | Fed Speaker Hawk/Dove Repricing Fade-or-Follow | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-165 | FOMC Minutes Delayed Reaction | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-166 | Real-Yield (TIPS) Downtrend Pullback Long | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-167 | Real-Yield Spike Short (Hawkish Repricing) | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-168 | Breakeven-Expansion Long (Nominal Up, Real Flat) | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-169 | DXY Breakdown Confirmation Long | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-170 | DXY–Gold SMT Divergence Reversal | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-171 | Dovish/Hawkish Regime Matrix Alignment | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-172 | Copper/Gold Growth-vs-Safety Rotation | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-173 | Gold/Oil Extreme + Oil Shock Classification | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-174 | GDX Miners Lead Breakout | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-175 | Shanghai Premium Physical-Bid Long | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-176 | COT Crowded-Long Exhaustion Fade | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-177 | COT Capitulation Long (Spec Short Extreme) | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-178 | COT Gross-Short Surge Squeeze | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-179 | Open-Interest Divergence (Short-Covering Rally Fade) | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-180 | ETF Inflow Confirmation Pullback | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-181 | ETF Inflow-into-Weakness Dip Buy | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-182 | Central-Bank Buying Floor Dip Buy | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-183 | VIX Risk-Off With Real-Yield Gate | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-184 | January / Chinese New Year Seasonal Long Bias | mechanical | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-185 | Aug–Sep Diwali Pre-Buying Long Bias | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-186 | Post-Diwali / March Seasonal Fade | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-187 | Sep–Feb Strong Window vs Mar–Aug Soft Window Filter | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-188 | Silver January Seasonal Spike (With Volatility Cap) | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-189 | Silver June Weakness Short Bias | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-190 | Friday Hedge Bid / Monday Weakness | mechanical | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-191 | Month-End / Quarter-End Rebalancing Flow | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-192 | Gold/Silver Ratio >90 Silver Cheap (Pair) | mechanical | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-193 | Gold/Silver Ratio <50 Gold Cheap (Pair) | mechanical | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-195 | COMEX Registered Silver Drain Squeeze Long | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-196 | CME Margin-Hike Liquidation Fade (Silver) | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-197 | Solar Thrifting / Industrial Downgrade Short Silver vs Gold | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-198 | AI/E&E + EV Industrial Floor Dip Buy (Silver) | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-199 | Shanghai Silver Premium / Asia Physical Bid | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-200 | Silver COT Net-Short + Physical Deficit Squeeze | untestable | 0 | 0 | 0 | - | +0.00 | +0 |
| GS-131 | VWAP Pullback Continuation (NY Trend Day) | proxy | 3 | 1 | 2 | 33% | -0.20 | -5 |
| GS-086 | Donchian 55/20 Turtle System 2 (slow breakout) | mechanical | 2 | 1 | 1 | 50% | -0.22 | -5 |
| GS-034 | Market Maker Buy Model (MMBM) — Smart Money Reversal | proxy | 6 | 3 | 3 | 50% | -0.25 | -6 |
| GS-129 | Fibonacci Pivot 61.8% Level Reaction | mechanical | 7 | 2 | 5 | 29% | -0.26 | -6 |
| GS-106 | London Killzone Asian Sweep Reversal (Judas Swing) | proxy | 6 | 2 | 4 | 33% | -0.44 | -11 |
| GS-049 | Pin Bar Rejection at PDH/PDL or Round Number | proxy | 6 | 2 | 4 | 33% | -0.53 | -13 |
| GS-124 | Silver $1/$0.50 Round-Level Range Trade | mechanical | 19 | 7 | 12 | 37% | -0.61 | -15 |
| GS-122 | Gold $10 Intraday Round-Level Break/Bounce Scalp | proxy | 6 | 2 | 4 | 33% | -0.77 | -19 |
| GS-079 | Supertrend (10,3) Flip + EMA 200 Filter | mechanical | 1 | 0 | 1 | 0% | -0.82 | -21 |
| GS-068 | Bollinger 3-Sigma Follow (momentum, not fade) | mechanical | 2 | 0 | 2 | 0% | -0.83 | -21 |
| GS-006 | NY Judas Swing — London Range Raid | proxy | 5 | 2 | 3 | 40% | -0.84 | -21 |
| GS-138 | Bollinger Squeeze Range-Edge Break (Silver) | proxy | 2 | 1 | 1 | 50% | -0.90 | -23 |
| GS-037 | Forever Model A+ — HTF FVG + SMT + CISD | proxy | 11 | 4 | 7 | 36% | -1.00 | -25 |
| GS-009 | Power of 3 Daily AMD — Manipulation Below Midnight Open | proxy | 1 | 0 | 1 | 0% | -1.01 | -25 |
| GS-157 | FOMC Press-Conference Trend (Second Window) | proxy | 1 | 0 | 1 | 0% | -1.02 | -25 |
| GS-145 | NDOG Fill/Hold | proxy | 1 | 0 | 1 | 0% | -1.02 | -25 |
| GS-107 | London Silver Bullet FVG | proxy | 1 | 0 | 1 | 0% | -1.02 | -26 |
| GS-010 | Weekly Profile — Tue/Wed Low/High of Week Sweep | proxy | 1 | 0 | 1 | 0% | -1.02 | -26 |
| GS-011 | Midweek Reversal — Wednesday Manipulation Into HTF Array | proxy | 1 | 0 | 1 | 0% | -1.02 | -26 |
| GS-048 | Silver Gold-Confirmed H4 Trend Continuation | proxy | 1 | 0 | 1 | 0% | -1.04 | -26 |
| GS-080 | Parabolic SAR Slow (0.01/0.1) H1 Flip + EMA 200 | mechanical | 6 | 2 | 4 | 33% | -1.05 | -26 |
| GS-119 | London Close Killzone Retracement Fade | mechanical | 1 | 0 | 1 | 0% | -1.05 | -26 |
| GS-071 | VWAP Pullback on Trend Day (NY session) | proxy | 1 | 0 | 1 | 0% | -1.07 | -27 |
| GS-018 | Previous Week High/Low Sweep Reversal | proxy | 1 | 0 | 1 | 0% | -1.09 | -27 |
| GS-039 | CBDR Standard-Deviation Projection Fade | proxy | 4 | 1 | 3 | 25% | -1.10 | -27 |
| GS-029 | Order Block Mean-Threshold (50%) Precision Entry | proxy | 15 | 5 | 10 | 33% | -1.10 | -28 |
| GS-137 | Intraday NR7/NR4 Compression Breakout | proxy | 4 | 1 | 3 | 25% | -1.25 | -31 |
| GS-014 | Asian Breakout Pullback Retest | proxy | 11 | 5 | 6 | 45% | -1.35 | -34 |
| GS-004 | ICT 2022 Model — Sweep, MSS, FVG | proxy | 3 | 1 | 2 | 33% | -1.62 | -41 |
| GS-116 | Narrow Prior-Day Range Expansion | mechanical | 4 | 0 | 4 | 0% | -1.64 | -41 |
| GS-032 | SMT Divergence — Gold Sweeps, Silver Refuses (Trade Gold) | proxy | 3 | 1 | 2 | 33% | -1.65 | -41 |
| GS-125 | Daily Pivot P Pullback with London Bias | mechanical | 5 | 1 | 4 | 20% | -1.85 | -46 |
| GS-064 | MACD Histogram Divergence (silver) | proxy | 6 | 2 | 4 | 33% | -1.95 | -49 |
| GS-136 | NR7 Daily Compression Close-Acceptance Breakout | mechanical | 3 | 1 | 2 | 33% | -1.96 | -49 |
| GS-024 | Unicorn Model — Breaker ∩ FVG Overlap | proxy | 2 | 0 | 2 | 0% | -2.02 | -51 |
| GS-091 | OBV Accumulation Breakout | proxy | 2 | 0 | 2 | 0% | -2.05 | -51 |
| GS-127 | Pivot R2/S2 Trend-Day Breakout | mechanical | 2 | 0 | 2 | 0% | -2.07 | -52 |
| GS-099 | RSI + Stochastic + MACD Triple Confluence (gold M15) | mechanical | 4 | 1 | 3 | 25% | -2.09 | -52 |
| GS-015 | London Liquidity Sweep Reversal — M5 MSS (Mechanical) | mechanical | 5 | 1 | 4 | 20% | -2.12 | -53 |
| GS-117 | Previous Week High/Low Breakout | mechanical | 9 | 3 | 6 | 33% | -2.13 | -53 |
| GS-026 | Balanced Price Range (BPR) Overlap Entry | proxy | 2 | 0 | 2 | 0% | -2.14 | -54 |
| GS-061 | MACD Zero-Line Cross | mechanical | 37 | 15 | 22 | 41% | -2.16 | -54 |
| GS-120 | Gold $100 Round-Number Breakout Continuation | proxy | 6 | 1 | 5 | 17% | -2.18 | -54 |
| GS-102 | Asia Range Pre-London OCO Straddle | proxy | 9 | 3 | 6 | 33% | -2.23 | -56 |
| GS-128 | Camarilla R3/S3 Fade, R4/S4 Breakout Flip | mechanical | 25 | 9 | 16 | 36% | -2.25 | -56 |
| GS-033 | SMT — Trade the Metal That Held (Silver) | proxy | 2 | 0 | 2 | 0% | -2.29 | -57 |
| GS-072 | Anchored VWAP Swing Retest-Reject | proxy | 14 | 4 | 10 | 29% | -2.49 | -62 |
| GS-112 | Forex NY Open Opening Range Breakout | proxy | 24 | 9 | 15 | 38% | -2.53 | -63 |
| GS-052 | EMA 9/21 Cross + EMA 200 Trend Filter | mechanical | 12 | 4 | 8 | 33% | -2.60 | -65 |
| GS-005 | London Judas Swing — Asian Range Raid | mechanical | 8 | 2 | 6 | 25% | -2.71 | -68 |
| GS-046 | NY AM Reversal of London Move | proxy | 14 | 5 | 9 | 36% | -2.76 | -69 |
| GS-089 | Williams %R Trend Timing (-80 turn in uptrend) | mechanical | 33 | 12 | 21 | 36% | -2.83 | -71 |
| GS-126 | Pivot S1 Bounce / R1 Rejection | mechanical | 11 | 3 | 8 | 27% | -2.97 | -74 |
| GS-105 | Asia False-Breakout Sweep-and-Reclaim Fade | mechanical | 3 | 0 | 3 | 0% | -3.09 | -77 |
| GS-114 | PDH/PDL Sweep-and-Reject Fade to Midpoint | mechanical | 3 | 0 | 3 | 0% | -3.10 | -77 |
| GS-002 | London Silver Bullet | proxy | 3 | 0 | 3 | 0% | -3.32 | -83 |
| GS-148 | Gold/Silver Ratio Extreme Single-Leg | mechanical | 5 | 1 | 4 | 20% | -3.42 | -86 |
| GS-082 | Stochastic Trend Pullback Re-Entry (9,3,3 scalping) | proxy | 19 | 6 | 13 | 32% | -3.53 | -88 |
| GS-088 | TTM Squeeze Fire (Bollinger inside Keltner) | proxy | 4 | 0 | 4 | 0% | -3.74 | -94 |
| GS-016 | Equal Highs / Equal Lows Sweep at HTF Level | proxy | 9 | 2 | 7 | 22% | -3.76 | -94 |
| GS-100 | Multi-Indicator Composite (EMA + RSI + Bollinger + Supertrend + VWAP) | mechanical | 12 | 6 | 6 | 50% | -3.89 | -97 |
| GS-096 | Elder Triple Screen (MACD tide + Stochastic wave + stop entry) | proxy | 6 | 1 | 5 | 17% | -3.90 | -98 |
| GS-113 | Previous Day High/Low Breakout, Trend-Filtered | proxy | 18 | 7 | 11 | 39% | -3.93 | -98 |
| GS-083 | CCI +100 Trend Break-and-Hold | mechanical | 12 | 4 | 8 | 33% | -4.01 | -100 |
| GS-073 | Weekly Anchored VWAP + EMA50 + Stochastic RSI Pullback | proxy | 4 | 0 | 4 | 0% | -4.13 | -103 |
| GS-022 | Breaker Block Retest (Failed OB After Sweep) | proxy | 8 | 2 | 6 | 25% | -4.16 | -104 |
| GS-060 | Connors RSI(2) Dip-Buy in Uptrend | mechanical | 11 | 3 | 8 | 27% | -4.31 | -108 |
| GS-194 | GSR Z-Score ±2 Mean Reversion (Intraday) | mechanical | 20 | 6 | 14 | 30% | -4.49 | -112 |
| GS-007 | Turtle Soup — PDH/PDL False Break | mechanical | 7 | 1 | 6 | 14% | -4.64 | -116 |
| GS-121 | Gold $50 Round-Level Sweep Trap Reclaim | proxy | 9 | 1 | 8 | 11% | -4.85 | -121 |
| GS-098 | Chandelier Exit Trend Ride (ATR trail entry system) | proxy | 12 | 3 | 9 | 25% | -5.35 | -134 |
| GS-074 | Ichimoku Kumo (Cloud) Breakout | mechanical | 14 | 4 | 10 | 29% | -5.38 | -134 |
| GS-027 | Rejection Block — Wick Zone Entry | proxy | 5 | 0 | 5 | 0% | -5.44 | -136 |
| GS-021 | Equilibrium (50%) Rejection — Premium/Discount Flip | proxy | 8 | 1 | 7 | 12% | -5.71 | -143 |
| GS-132 | VWAP +/-2sigma Band Fade to Value Area | mechanical | 15 | 4 | 11 | 27% | -6.08 | -152 |
| GS-085 | Donchian 20-Bar Turtle Breakout (intraday) | mechanical | 19 | 7 | 12 | 37% | -6.27 | -157 |
| GS-130 | VWAP Mean Reversion 2.0-2.5 ATR Stretch | mechanical | 12 | 2 | 10 | 17% | -6.39 | -160 |
| GS-115 | PDH/PDL Break-and-Retest Acceptance | mechanical | 12 | 3 | 9 | 25% | -6.77 | -169 |
| GS-081 | Stochastic Range Reversal (14,3,3) | proxy | 21 | 6 | 15 | 29% | -7.97 | -199 |
| GS-043 | Midnight Open Reclaim (Mechanical PO3) | mechanical | 8 | 0 | 8 | 0% | -8.10 | -202 |
| GS-040 | CBDR Range Sweep / Breakout (Mechanical) | mechanical | 10 | 1 | 9 | 10% | -8.19 | -205 |
| GS-087 | Keltner Channel Breakout (EMA20 + 1.5xATR) | mechanical | 21 | 6 | 15 | 29% | -8.83 | -221 |
| GS-077 | ADX(7) DI Cross with ADX > 25 (fast ADX) | mechanical | 25 | 7 | 18 | 28% | -9.41 | -235 |
| GS-038 | Fractal Model — C2 Sweeps C1, C3 Expansion | proxy | 21 | 4 | 17 | 19% | -9.80 | -245 |
| GS-147 | Gold/Silver Ratio Z-Score -2 Pairs | proxy | 12 | 1 | 11 | 8% | -9.82 | -245 |

## Har setup ki definition jo test hui / untestable wajah

- **GS-001 NY AM Silver Bullet (Gold)** [proxy]: 20-21 PKT sweep of 18-20 range + M15 displacement reversal (M15 displacement proxies M5 FVG; CE limit proxied by MSS-bar signal)
- **GS-002 London Silver Bullet** [proxy]: 13-14 PKT raid of 10-12:30 range against EMA200 bias + displacement (M5 FVG proxy)
- **GS-003 NY PM Silver Bullet** [proxy]: 00-01 PKT sweep of prior 18-24 range + displacement (M5 FVG proxy)
- **GS-004 ICT 2022 Model — Sweep, MSS, FVG** [proxy]: 13-20 PKT PDH/PDL sweep then displacement/FVG back inside within 8 bars
- **GS-005 London Judas Swing — Asian Range Raid** [mechanical]: Asia 06-10 range swept 13-15, M15 close back inside = signal (stated mechanical variant)
- **GS-006 NY Judas Swing — London Range Raid** [proxy]: 18:30-20 raid of London 13-18 range + displacement (M5 FVG proxy)
- **GS-007 Turtle Soup — PDH/PDL False Break** [mechanical]: M15 beyond PDH/PDL closes back inside 13-20, first/day (M5->M15)
- **GS-008 Turtle Soup Plus One — 20-Day Extreme Reclaim** [mechanical]: Sweep of prior-20-D1 extreme (extreme >=4 sessions old) + close back inside, 13-22
- **GS-009 Power of 3 Daily AMD — Manipulation Below Midnight Open** [proxy]: Asia 06-10 sweep beyond 10:00 midnight open, EMA200 bias, displacement/FVG 13-15
- **GS-010 Weekly Profile — Tue/Wed Low/High of Week Sweep** [proxy]: Tue/Wed 13-20 sweep of Monday range + displacement close back inside
- **GS-011 Midweek Reversal — Wednesday Manipulation Into HTF Array** [proxy]: Wed sweep Mon/Tue range into discount/premium half of prior-5d range + displacement
- **GS-012 TGIF Friday Retracement Fade** [proxy]: Fri 17-22 counter-trend displacement/FVG at Mon-Thu weekly extreme, RR1.8
- **GS-013 Asian Range Breakout Continuation (London Break)** [mechanical]: Asia 05-13 range, first M15 close outside 13-18, range<=1.2xADR, SL opposite edge
- **GS-014 Asian Breakout Pullback Retest** [proxy]: Asia break then edge retest within 12 bars closing in break dir + displacement
- **GS-015 London Liquidity Sweep Reversal — M5 MSS (Mechanical)** [mechanical]: Asia 05-11 width>=2.5, sweep+close back+displacement 13-18, SL extreme+0.2ATR
- **GS-016 Equal Highs / Equal Lows Sweep at HTF Level** [proxy]: >=2 fractal swings within $1.5/$0.04 pool swept, PD premium/discount, displacement
- **GS-017 Trendline Liquidity Sweep — Structure Holds** [proxy]: Trendline thru last 2 HL/LH swept, protected swing not body-broken, displacement back
- **GS-018 Previous Week High/Low Sweep Reversal** [proxy]: PWH/PWL sweep 13-20 + displacement/FVG back inside
- **GS-019 OTE + FVG Continuation (62–79%)** [proxy]: 32-bar leg, 62-79% retrace, FVG in last 12 bars, EMA200 trend displacement
- **GS-020 OTE + Order Block in Discount/Premium** [proxy]: 55-85% retrace into last opposite candle before displacement (OB), trend displacement
- **GS-021 Equilibrium (50%) Rejection — Premium/Discount Flip** [proxy]: 2nd same-day PD-range EQ touch rejected with bias displacement
- **GS-022 Breaker Block Retest (Failed OB After Sweep)** [proxy]: Sweep then body-close thru opposing swing; retest of broken swing within 16 bars
- **GS-023 Mitigation Block — Failure Swing (No Sweep)** [proxy]: Failure swing (prior extreme untaken) then break + retest within 16 bars, 13-20
- **GS-024 Unicorn Model — Breaker ∩ FVG Overlap** [proxy]: PD sweep + displacement FVG overlapping breaker-candle body, RR2.2, signal on MSS bar
- **GS-025 IFVG Reversal — Inverted Gap Retest** [proxy]: PD raid + displacement body-close thru opposing FVG far edge (no retest wait)
- **GS-026 Balanced Price Range (BPR) Overlap Entry** [proxy]: Opposite FVGs overlap within 30 bars; return to overlap + displacement newer dir
- **GS-027 Rejection Block — Wick Zone Entry** [proxy]: Wick>=50% range sweeping PDH/PDL closing back inside; signal on rejection bar
- **GS-028 Propulsion Block — OB Defence Candle** [proxy]: Trend candle defending prior opposite-candle zone; retrace to its 50% + displacement
- **GS-029 Order Block Mean-Threshold (50%) Precision Entry** [proxy]: Return to 50% of last opposite candle before displacement leg + trend displacement
- **GS-030 Inducement (IDM) Swept → Extreme POI Entry** [proxy]: >=79% retrace of 32-bar trend leg to origin zone + trend displacement
- **GS-031 LIT Extreme POI vs Decisional OB (Gold Scalp)** [proxy]: >=85% retrace to origin, 17-22 only, RR2.3
- **GS-032 SMT Divergence — Gold Sweeps, Silver Refuses (Trade Gold)** [proxy]: Gold sweeps PD level, silver does not sweep its PD level same bar; gold displacement (M5 FVG proxy)
- **GS-033 SMT — Trade the Metal That Held (Silver)** [proxy]: Gold sweeps PD, silver holds; silver displacement (M5 FVG proxy) 17-22
- **GS-034 Market Maker Buy Model (MMBM) — Smart Money Reversal** [proxy]: Terminal sweep of 48-bar low + close above last LH swing + displacement
- **GS-035 Market Maker Sell Model (MMSM) — Terminal Sweep Top** [proxy]: Terminal sweep of 48-bar high + close below last HL swing + displacement
- **GS-036 CISD Early Trigger — Close Through Sweep-Run Open** [proxy]: PD sweep, displacement close thru open of first candle of run into sweep
- **GS-037 Forever Model A+ — HTF FVG + SMT + CISD** [proxy]: Price in <=3d-old H1 FVG, bias-aligned displacement, partner not sweeping PD level
- **GS-038 Fractal Model — C2 Sweeps C1, C3 Expansion** [proxy]: H1 C2 sweeps C1 closes inside; signal last M15 of C2 if directional, C3 in 13-22
- **GS-039 CBDR Standard-Deviation Projection Fade** [proxy]: CBDR 00-06 PKT body range <=ADR/3; fade 1SD projection with displacement 13-20
- **GS-040 CBDR Range Sweep / Breakout (Mechanical)** [mechanical]: CBDR 00-06 range: sweep-close-back fade or body-close breakout, first/day, 13-21
- **GS-041 NWOG Reaction — Weekend Gap CE Retest** [proxy]: Last weekend gap zone, Mon-Wed pullback into gap + bias displacement
- **GS-042 NDOG Ladder — NY AM Gap Reaction** [proxy]: Prior 5d 03-04 PKT pause zones reached 17-20 + bias displacement
- **GS-043 Midnight Open Reclaim (Mechanical PO3)** [mechanical]: >=1ATR beyond 10:00 PKT open then close back thru it 13-21, EMA200 bias, SL day extreme
- **GS-044 Daily Bias Draw — PDH/PDL Continuation Pullback** [proxy]: Prev D1 closed beyond prior PDH/PDL; pullback then disp/FVG in bias, opp PD untouched
- **GS-045 London Close Reversal — Profit-Taking Pullback** [proxy]: 20-22 sweep London 13-20 extreme within 1ATR of PD level + displacement, RR1.9
- **GS-046 NY AM Reversal of London Move** [proxy]: 17-20 sweep London 13-17 range + displacement opposite (M5 FVG proxy)
- **GS-047 Silver COMEX Open Sweep — MSS + FVG** [proxy]: 18:15-22 PD sweep + displacement (M5 FVG proxy)
- **GS-048 Silver Gold-Confirmed H4 Trend Continuation** [proxy]: Gold+silver D1 close vs 5d mean agree; silver EMA50 pullback + disp/FVG in trend
- **GS-049 Pin Bar Rejection at PDH/PDL or Round Number** [proxy]: H1 pin wick>=2x body probing PDH/PDL or $50/$1 round, bias-aligned
- **GS-050 Inside-Bar Compression Break at Session Edge** [proxy]: H1 inside bar mother near Asia edge; M15 displacement body-close break in EMA200 trend
- **GS-051 EMA 20/50 Crossover (closed-bar)** [mechanical]: H1 EMA20 x EMA50 closed bar; SL 1.5xATR14(H1) per definition adaptation; RR2.0; cap2/day (cross)
- **GS-052 EMA 9/21 Cross + EMA 200 Trend Filter** [mechanical]: M15 (def M15-H1) EMA9x21 with close vs EMA200 filter; SL 1.5ATR14; RR2.0 (3ATR TP adaptation); cap2/day
- **GS-053 EMA Perfect Order (20/50/200) Pullback** [mechanical]: M15 perfect order 2 bars, prior bar dips to EMA20 closes above EMA50, bullish close above EMA20 (mirror); SL beyond EMA50, skip <0.5ATR; RR2.2 cap
- **GS-054 20 EMA Pullback in 20/50 Trend** [mechanical]: M15 EMA20>EMA50 rising, dip to EMA20 within 3 bars, close back above EMA20, no close below EMA50 (mirror); SL beyond dip extreme (min 0.5ATR); RR2.0
- **GS-055 Golden Cross / Death Cross Regime + Intraday Pullback** [proxy]: PROXY: D1 SMA50/200 regime untestable (only 29 D1 bars from 16Nov warmup) -> H1 SMA50 vs SMA200 regime; H1 pullback to EMA20 close back above/below; SL wider of pullback extreme / 1.5ATR14(H1); RR2.0
- **GS-056 Silver Gold-Filtered EMA 9/21 Pullback (silver-specific)** [proxy]: PROXY: M5->M15 (no M5 data), silver daily EMA50->last closed H1 EMA50; gold EMA9>21 filter + silver EMA9>21 + pullback into zone close back up + RSI14 40-65 (mirror 35-60), extension <=$0.40 from EMA21; SL beyond pullback extreme+0.05, widened to 1xATR14 if ATR>0.50; RR2.0 (>=1.8R required by def)
- **GS-057 RSI 50 Momentum Cross + EMA 200 Filter** [mechanical]: M15 RSI14 cross 50 with price vs EMA200 filter; SL 1.5ATR14; RR2.0; cap2/day (cross)
- **GS-058 RSI 9 Recovery Pullback at Support (EMA 50 trend)** [proxy]: PROXY: marked support/resistance -> within 0.5ATR of prior-20-bar low/high; M15 price vs EMA50 trend, RSI9 recovers >5pts from <40 (mirror >60) within 5 bars, RSI14 35-55 (45-65), close beyond prior bar high/low; SL beyond 5-bar swing, skip >2ATR; RR2.0
- **GS-059 RSI Divergence H4 Filtered (70/30 cross-back + structure break)** [proxy]: PROXY: H4 aggregated from M15; divergence on 2-bar fractal pivots (price HH/RSI14 LH mirror), confirm RSI cross back through 70/30 AND close beyond EMA20(H4) as structure-break proxy; SL beyond divergence extreme +0.5ATR14(H4); RR2.0
- **GS-060 Connors RSI(2) Dip-Buy in Uptrend** [mechanical]: H1 adaptation per definition (D1 signal adapted to H4/H1): close vs SMA200(H1), RSI2 cross under 10 / over 90; SL 2xATR14(H1); RR2.0
- **GS-061 MACD Zero-Line Cross** [mechanical]: M15 MACD(12,26,9) line cross zero; SL 1.5ATR14; RR2.0; cap2/day (cross)
- **GS-062 MACD Signal Cross with Zero-Line Filter** [mechanical]: H1 MACD signal cross only with MACD same side of zero, skip |hist|>2.5; SL 1.5ATR14(H1); RR2.0; cap2/day
- **GS-063 MACD Pullback Below Zero Above EMA 200** [mechanical]: H1 price vs EMA200, MACD opposite side of zero crossing signal back toward trend; SL beyond 10-bar extreme, skip >2.5ATR; RR2.0 (raised from source 1.5 per mandate); cap2/day
- **GS-064 MACD Histogram Divergence (silver)** [proxy]: PROXY: H1 (def H1/H4), divergence on 2-bar fractal pivots price vs MACD histogram, confirm histogram sign turn against divergence; SL beyond divergence extreme +0.5ATR14(H1) (def: beyond extreme); RR2.0 fixed (structural target not modelled)
- **GS-065 Bollinger + RSI Mean Reversion M15** [mechanical]: M15 close outside BB(20,2) + RSI14 <30/>70 fade; SL 1xATR14; RR = distance to middle band capped 2.0, skip if <1.8R per definition
- **GS-066 Bollinger Band Bounce (close back inside)** [proxy]: PROXY: ranging = |BB middle slope over 5 bars| <0.5ATR; M15 close outside BB(20,2) then close back inside below/above middle; SL beyond outside candle extreme, skip SL <$3 gold / <$0.30 silver per definition; RR2.0
- **GS-067 Bollinger Squeeze Breakout** [proxy]: PROXY: squeeze = BandWidth at 96-bar (24h) low on prior bar; first M15 close outside BB(20,2) follow; SL to middle band (min 0.5ATR); RR2.0
- **GS-068 Bollinger 3-Sigma Follow (momentum, not fade)** [mechanical]: H1 first close outside 3SD BB(20) follow; SL 1.5ATR14(H1) (def nearer of 2SD/1.5ATR, >=1ATR); RR2.0
- **GS-069 Silver Squeeze Exhaustion Reversal (BB + RSI 7)** [proxy]: PROXY: M1/M5->M15 (no M5 data); close outside BB(20,2) with RSI7 >80/<20 then rejection candle closes back inside; SL beyond rejection extreme, skip <$0.25; RR2.0 fixed
- **GS-070 VWAP Momentum Cross + Candle Confirmation** [proxy]: PROXY: M5->M15; session VWAP (03:00 PKT day) cross close + Morning Star approx / bearish pin bar + volume rising vs prior bar; SL 1.5ATR14; RR2.0
- **GS-071 VWAP Pullback on Trend Day (NY session)** [proxy]: PROXY: M5->M15; price one side of session VWAP 7 bars + >=1.5ATR extended, pullback pierces VWAP <=$1, close back trend side bullish/bearish; SL beyond pullback extreme +$1; RR2.0; cap2/day (first/second pullback)
- **GS-072 Anchored VWAP Swing Retest-Reject** [proxy]: PROXY: anchor = extreme swing low/high of prior 48 M15 bars (rolling, trend side by EMA50), retest pokes through AVWAP closes back trend side with directional candle; SL beyond retest wick min 0.75ATR; RR2.0
- **GS-073 Weekly Anchored VWAP + EMA50 + Stochastic RSI Pullback** [proxy]: PROXY: H1; AVWAPs anchored to prior ISO week high/low bars; EMA50 cross above upper AVWAP = long regime (mirror lower), first StochRSI %K trigger (cross down 80 or up 22; mirror) within 50 bars, one shot per cross; SL 1.5ATR14(H1); RR2.0
- **GS-074 Ichimoku Kumo (Cloud) Breakout** [mechanical]: M15 Ichimoku 9/26/52 close through cloud top/bottom + Tenkan vs Kijun + Chikou (close vs 26 bars ago); SL at Kijun, skip <0.5ATR; RR2.0
- **GS-075 Ichimoku Tenkan/Kijun Strong Cross (cloud-filtered)** [mechanical]: H1 Tenkan9 x Kijun26 only with price beyond cloud same side; SL to Kijun capped 2ATR14(H1) min 0.5ATR; RR2.0; cap2/day (cross)
- **GS-076 Ichimoku Kijun / Cloud-Top Pullback (trend filter)** [mechanical]: H4 (aggregated) cloud trend filter, H1 pullback to Kijun26 bullish/bearish close back through; SL beyond opposite H1 cloud edge, skip >2ATR14(H1); RR2.0
- **GS-077 ADX(7) DI Cross with ADX > 25 (fast ADX)** [mechanical]: H1 +DI/-DI(7) cross with ADX7>25; SL 1.5ATR14(H1); RR2.0; cap2/day (cross)
- **GS-078 ADX Regime Switch — Range Reversion When ADX < 20** [mechanical]: M15 ADX14<20: BB(20,2) band rejection reversion only; ADX14>25 rising: EMA20 pullback (GS-054 rules) only; 20-25 no trade; SL beyond rejection extreme min 0.5ATR / pullback extreme; RR2.0
- **GS-079 Supertrend (10,3) Flip + EMA 200 Filter** [mechanical]: M15 Supertrend ATR10x3 (SMA-TR ATR) flip with price vs EMA200 filter; SL on Supertrend line, skip >2.5ATR; RR2.0; cap2/day (flip)
- **GS-080 Parabolic SAR Slow (0.01/0.1) H1 Flip + EMA 200** [mechanical]: H1 Parabolic SAR 0.01/0.1 flip with close vs EMA200(H1) filter; SL at SAR dot min 0.5ATR; RR2.0; cap2/day (flip)
- **GS-081 Stochastic Range Reversal (14,3,3)** [proxy]: PROXY: ranging = ADX14<25, support/resistance = within 0.5ATR of prior-20-bar low/high; M15 Stoch(14,3,3) %Kx%D below 20 / above 80; SL beyond 3-bar extreme min 0.5ATR; RR2.0; cap2/day (cross)
- **GS-082 Stochastic Trend Pullback Re-Entry (9,3,3 scalping)** [proxy]: PROXY: M5->M15, M15 trend = EMA20 vs EMA50; Stoch(9,3,3) dipped <20 within 5 bars then %Kx%D up (mirror >80); SL beyond pullback extreme min 0.75ATR; RR1.9; cap2/day (cross)
- **GS-083 CCI +100 Trend Break-and-Hold** [mechanical]: H1 CCI20 crosses +/-100 and holds 3 bars, price vs SMA200(H1); SL 1.5ATR14(H1) (def swing/1.5ATR); RR2.0
- **GS-084 CCI Zero-Line Pullback Confirmation** [mechanical]: M15 CCI20 was >+100 within prior 20 bars, pulls back and crosses up through 0 (mirror <-100 / cross down 0); SL beyond 5-bar pullback extreme min 0.5ATR; RR2.0; cap2/day (cross)
- **GS-085 Donchian 20-Bar Turtle Breakout (intraday)** [mechanical]: H1 fresh close outside prior-20-bar Donchian high/low; SL 2N, N=ATR20(H1); RR2.0
- **GS-086 Donchian 55/20 Turtle System 2 (slow breakout)** [mechanical]: H4 (aggregated) fresh close outside prior-55-bar Donchian; entry 13:00-22:00 PKT only per definition; SL 2N ATR20(H4); RR2.0 intraday cap
- **GS-087 Keltner Channel Breakout (EMA20 + 1.5xATR)** [mechanical]: H1 fresh close outside Keltner EMA20 +/-1.5xATR10; SL 1.5ATR14(H1); RR2.0
- **GS-088 TTM Squeeze Fire (Bollinger inside Keltner)** [proxy]: PROXY: H1 BB(20,2) inside Keltner(EMA20,1.5xATR20) >=3 bars then fires; momentum sign proxied by close vs EMA20 (Carter linreg momentum not modelled); SL 1.5ATR14(H1); RR2.0
- **GS-089 Williams %R Trend Timing (-80 turn in uptrend)** [mechanical]: M15 price vs EMA200 trend, Williams %R14 crosses back up through -80 (mirror down through -20); SL beyond 5-bar pullback extreme min 0.5ATR; RR2.0; cap2/day (cross)
- **GS-090 Hull Moving Average Turn (HMA20 + HMA50 rising)** [mechanical]: H1 HMA20 turns up after a non-rising bar while HMA50 rising (mirror); SL 1.5ATR14(H1); RR2.0; cap2/day (turn)
- **GS-091 OBV Accumulation Breakout** [proxy]: PROXY: tick volume (CFD caveat in definition); H1 flat range = prior-20 range <=3ATR, close outside range with OBV at 20-bar extreme and rising/falling vs 20 bars ago; SL to range middle min 0.5ATR; RR2.0
- **GS-092 Money Flow Index 80/20 Turn at Support/Resistance** [proxy]: PROXY: tick volume; support/resistance = within 0.75ATR of prior-20-bar low/high; H1 MFI14 cross back through 20/80 + close beyond prior bar high/low; SL beyond 5-bar swing min 0.5ATR; RR2.0; cap2/day (cross)
- **GS-093 Aroon Oscillator +/-50 / 70-30 Trend Pullback** [mechanical]: M15 Aroon(25) oscillator (Up-Down) cross +/-50 tested trigger variant; SL 1.5ATR14; RR2.0; cap2/day (cross)
- **GS-094 Williams Alligator + Fractal Break** [mechanical]: H1 Alligator awake (Lips5/3>Teeth8/5>Jaw13/8 SMMA median, mirror) + fresh close beyond most recent confirmed 2-bar fractal and Lips; SL to Jaw capped 2ATR14(H1); RR2.0
- **GS-095 Guppy GMMA Long-Group Pullback** [mechanical]: M15 GMMA short group (3-15) wholly above ordered sloping long group (30-60), pullback low touches EMA30 bullish close back above (mirror); SL below long group EMA60 min 0.5ATR; RR2.0
- **GS-096 Elder Triple Screen (MACD tide + Stochastic wave + stop entry)** [proxy]: PROXY: H4 tide = EMA13 slope + MACD hist rising/falling (last closed H4), H1 wave = Stoch(5,3,3) <20/>80 (last closed H1), M15 trigger close beyond prior bar high/low approximating buy/sell stop; SL behind 2-bar extreme min 0.5ATR; RR2.0
- **GS-097 Stochastic RSI Pullback Timing in Trend** [mechanical]: H1 price vs EMA50 bias (last closed H1), M15 StochRSI(14,14,3,3) dipped <20 within 5 bars then %Kx%D up or cross up 20 (mirror >80); SL beyond pullback extreme min 0.5ATR; RR1.9; cap2/day (cross)
- **GS-098 Chandelier Exit Trend Ride (ATR trail entry system)** [proxy]: PROXY: entry = definition example H1 close through EMA20 with EMA20 vs EMA50 trend; initial SL = Chandelier 22-bar extreme -/+ 2.5xATR22 (fallback 1.5ATR14 if too tight); trailing ratchet NOT modelled by engine, TP cap RR2.3 instead
- **GS-099 RSI + Stochastic + MACD Triple Confluence (gold M15)** [mechanical]: M15 all three within 6 bars: Stoch(21,5,5) %Kx%D both <20 (mirror >80), RSI14 cross 50, MACD cross signal; signal at last component; SL 1.5ATR14; RR2.0 (3ATR target)
- **GS-100 Multi-Indicator Composite (EMA + RSI + Bollinger + Supertrend + VWAP)** [mechanical]: H1 all align (EMA9 vs 21, RSI14 50-70 / 30-50, close vs BB middle with expanding width, Supertrend(10,3) direction, close vs session VWAP); signal on first aligned bar; SL wider of 1.5ATR14 / Supertrend distance capped 2.5ATR; RR2.0
- **GS-101 Asia Range London Close-Confirmed Breakout** [mechanical]: Gold; Asia 03-13 PKT (def 05-13, task range used); first M15 close beyond 13-18 entry; SL Asia midpoint; RR2; 1/day
- **GS-102 Asia Range Pre-London OCO Straddle** [proxy]: Both; OCO stop-fill proxied by first M15 pierce of edge+buffer, entry next open; range 0.30-1.6% filter; SL opposite side cap 0.6% price; RR2
- **GS-103 Asia Breakout Pullback-to-Edge Retest** [mechanical]: Gold; Asia 03-13; close outside then retest hold by 20:00; SL wider of midpoint/1xATR; TP 1x range height if >=1.8R
- **GS-104 Asia Narrow-Range Trend-Filtered Breakout** [proxy]: Gold; Asia 03-13 (def 09-12) narrow <0.5x daily ATR; D1 SMA50 unavailable in warmup (29 D1) -> D1 SMA20 proxy; SL 0.61% price; RR2
- **GS-105 Asia False-Breakout Sweep-and-Reclaim Fade** [mechanical]: Both; wick >=$2 gold/$0.10 silver beyond Asia edge 13-17, close back inside; SL extreme+buffer; TP midpoint if >=1.8R
- **GS-106 London Killzone Asian Sweep Reversal (Judas Swing)** [proxy]: Both; 13-15 entry (session filter cuts def 12-15); sweep+displacement close back inside, FVG retest omitted; SL extreme+0.2ATR; TP opposite edge >=1.8R cap2
- **GS-107 London Silver Bullet FVG** [proxy]: Gold; M15 proxy for M5; 13-14 window sweep of Asia edge, 3-bar FVG, retest within +1h; SL raid extreme, skip >$12; RR2
- **GS-108 New York AM Silver Bullet FVG** [proxy]: Both; M15 proxy; 20-21 window sweep of day H/L, FVG retest; SL sweep extreme; RR2
- **GS-109 New York PM Silver Bullet FVG** [proxy]: Gold; M15 proxy; 00-01 window sweep of 18-24 range, FVG retest; RR1.8
- **GS-110 NY 15-Minute Opening Range Breakout** [mechanical]: Gold; OR 19:30-19:45 bar; first close outside by 22:45; SL opposite OR edge; RR2; 1/day
- **GS-111 NY 30-Minute Opening Range Breakout with Retest** [mechanical]: Both; OR 19:30-20:00; close outside + retest hold by 23:00; SL max(0.5xOR, dist to midpoint); RR2
- **GS-112 Forex NY Open Opening Range Breakout** [proxy]: Both; OR 18:00-18:30, first close outside 18:45-21:00; SL opposite edge; RR2; def DXY filter omitted (no DXY data)
- **GS-113 Previous Day High/Low Breakout, Trend-Filtered** [proxy]: Both; PDH/PDL from prior D1 bar; first close beyond with H1 EMA50 trend filter (H4 proxy); SL 2xATR; RR2; 1/day
- **GS-114 PDH/PDL Sweep-and-Reject Fade to Midpoint** [mechanical]: Gold; wick beyond PDH/PDL close back inside 13-20; SL extreme+$1; TP prior-day midpoint if >=1.8R
- **GS-115 PDH/PDL Break-and-Retest Acceptance** [mechanical]: Both; H1 close beyond PD level + M15 retest hold 13-23; SL retest swing+buffer; RR2
- **GS-116 Narrow Prior-Day Range Expansion** [mechanical]: Gold; prior range <0.75x prior-8 avg; first close beyond each side 13-23 (session filter; def from 05:00); SL midpoint; RR1.8; max2/day, 2nd side $25 not half (engine)
- **GS-117 Previous Week High/Low Breakout** [mechanical]: Both; prior Mon-Fri D1 H/L; Tue-Thu close beyond + retest hold; SL retest swing cap 0.5x weekly range; RR2
- **GS-118 Monday Range Breakout (Tue-Thu)** [mechanical]: Both; Monday tdate H/L; Tue-Thu close beyond + retest hold; SL Monday midpoint; RR2
- **GS-119 London Close Killzone Retracement Fade** [mechanical]: Gold; 20-22, session range >=1.5x Asia range, wick beyond session extreme close back inside; SL extreme+$1.50; TP session midpoint if >=1.8R
- **GS-120 Gold $100 Round-Number Breakout Continuation** [proxy]: Gold; $100 level touched >=2 of prior 5 D1, M15 close beyond (H1 proxy) + retest hold; SL level+$7.50 zone; TP next $50-$3 if >=1.8R
- **GS-121 Gold $50 Round-Level Sweep Trap Reclaim** [proxy]: Gold; M15 proxy for M5; pierce $50 level $3-9, close back across, level within $10 of PDH/PDL/Asia edge; SL pierce extreme+$0.50; RR2; max2/day
- **GS-122 Gold $10 Intraday Round-Level Break/Bounce Scalp** [proxy]: Gold; M15 proxy; two closes beyond $10 level 18-21 continuation only (bounce variant omitted); SL $3-5; TP next $10-$1 if >=1.8R; max2/day
- **GS-123 Silver $50 Major Round-Level Breakout Retest** [mechanical]: Silver; close beyond $50 + retest hold; SL $0.50 beyond level; RR2. Silver never reached $50 in period (max ~47.3) so 0 signals expected
- **GS-124 Silver $1/$0.50 Round-Level Range Trade** [mechanical]: Silver; $1-level rejection wick close back inside fade to $0.50 midpoint, or close beyond + retest breakout; SL ~$0.20; TP >=1.8R; max2/day
- **GS-125 Daily Pivot P Pullback with London Bias** [mechanical]: Gold; classic pivot from prior D1; bias = 13:00 open vs P; pullback touch P close back in bias dir; SL 0.5ATR beyond P/candle extreme; TP R1/S1 if >=1.8R
- **GS-126 Pivot S1 Bounce / R1 Rejection** [mechanical]: Both; dip to S1 close back above / rally R1 close back below, rotational filter P crossed >=2 today; SL candle extreme; TP P if >=1.8R cap2
- **GS-127 Pivot R2/S2 Trend-Day Breakout** [mechanical]: Both; strong-body close beyond R2/S2 + retest hold; SL level+0.25x prior range; RR2
- **GS-128 Camarilla R3/S3 Fade, R4/S4 Breakout Flip** [mechanical]: Both; R3/S3 rejection fade to P if >=1.8R; R4/S4 close beyond + retest breakout RR2; max2/day
- **GS-129 Fibonacci Pivot 61.8% Level Reaction** [mechanical]: Gold; 61.8% rejection fade to P or close beyond + retest continuation to 100% level; SL level+$2; TP >=1.8R
- **GS-130 VWAP Mean Reversion 2.0-2.5 ATR Stretch** [mechanical]: Gold; session VWAP anchored tdate start (04:00 first bar), tick volume; >=2ATR stretch, VWAP crossed >=2 today, rejection close; windows 14:30-17:30/23-02; SL extreme+$1.50; TP VWAP if >=1.8R
- **GS-131 VWAP Pullback Continuation (NY Trend Day)** [proxy]: Both; M15 proxy for M5; 17:30-21:30, prior 3 closes one side VWAP with >=1.5ATR excursion, pullback touch VWAP close back in trend dir; SL pullback extreme+buffer; RR2; max2/day
- **GS-132 VWAP +/-2sigma Band Fade to Value Area** [mechanical]: Both; volume-weighted sigma of typical price; tag 2sigma band close back inside against direction; windows 14:30-17:30/23-02; SL band extreme; TP VWAP if >=1.8R
- **GS-133 Value Area Acceptance Breakout (VAH/VAL)** [proxy]: Both; developing VA proxy: $5 gold/$0.10 silver typical-price bins, POC expanded to 70% tick volume; close beyond VAH/VAL + retest hold; POC-shift condition omitted; SL edge+0.5x VA width; RR2
- **GS-134 LBMA AM Fix Momentum/Reversal** [proxy]: Gold; pre-fix range = 15:15-15:30 bar (fix 15:30 PKT); close beyond = momentum (retest omitted), wick beyond close inside = fade; SL opposite pre-fix edge/extreme; RR2; first event
- **GS-135 LBMA PM Fix + Silver Noon Auction Alignment** [proxy]: Both; silver pre-range 16:45 bar break 17-18, gold pre-range 19:45 bar break 20-21:30, same direction required; enter lagging metal on break close (retest omitted); SL pre-range midpoint; RR2
- **GS-136 NR7 Daily Compression Close-Acceptance Breakout** [mechanical]: Both; prior D1 NR7 of 7; close outside NR7 H/L + retest hold 13-23; SL opposite NR7 edge; RR2
- **GS-137 Intraday NR7/NR4 Compression Breakout** [proxy]: Both; M15 NR7 inside prior bar, BB(20) width at 20-bar low (within 5%), next-bar close beyond edge in H1 EMA20 direction; SL opposite NR7 edge; RR2; max2/day
- **GS-138 Bollinger Squeeze Range-Edge Break (Silver)** [proxy]: Silver; D1 BB width unavailable (warmup) -> 6-day close stdev contracting proxy; prior-day H/L as floor/ceiling, close beyond + retest; SL midpoint; TP range height if >=1.8R
- **GS-139 Inside-Bar Mother-Candle Breakout at Session Level** [proxy]: Both; M15 proxy for H1; inside bar, mother contains Asia edge/PDH/PDL/pivot P; break close within 4 bars (retest omitted); SL opposite mother edge cap 1ATR; RR2; max2/day
- **GS-140 Donchian 20-Day Breakout (Intraday)** [proxy]: Both; prior-20 D1 channel, min 15 D1 available in warmup (truncated early period); M15 close beyond + retest hold; SL 1x daily ATR; RR2
- **GS-141 Donchian 20-Day + 200 SMA Filter Breakout** [proxy]: Gold; as GS-140 plus trend filter D1 SMA20 proxy (200 SMA unavailable, 29 D1 total); SL 1x daily ATR; RR2
- **GS-142 Monday Weekend Gap Fade to Prior Close** [proxy]: Both; Fri close->Mon open gap >=$3 gold/$0.05 silver; morning trigger delayed to 13:00 session entry if price beyond gap midpoint toward fill; SL Monday first-2h extreme; TP prior close if >=1.8R; DXY/oil confirm omitted; $25 not half risk
- **GS-143 Weekend Gap Runaway Pullback Continuation** [proxy]: Both; gap as GS-142, still beyond gap midpoint in gap direction at 13:00 (delayed entry, pullback-retest detail omitted); SL gap midpoint; RR2; cross-asset confirm omitted; $25 not half
- **GS-144 NWOG Midpoint Reaction** [mechanical]: Both; most recent Fri close->Mon open box; Mon-Thu rejection close at midpoint fade to opposite edge if >=1.8R (continuation-through-gap variant omitted)
- **GS-145 NDOG Fill/Hold** [proxy]: Gold; NDOG = prior tdate last close -> today first open (daily pause), gap >=$3; delayed 13:00 entry: inside gap = fill toward prior close if >=1.8R, beyond far edge = hold RR2; SL far edge
- **GS-146 Gold/Silver Ratio Z-Score +2 Pairs** [proxy]: Pair: sell gold + buy silver, two trades each $25 risk (task rule; def $25 basket SL not expressible); ratio 50-bar M15 z>=+2, corr>=0.80, entry 13-20, first/day; per-leg SL 1.5xATR, RR2 (basket TP/SL proxied)
- **GS-147 Gold/Silver Ratio Z-Score -2 Pairs** [proxy]: Pair: buy gold + sell silver, two trades each $25 risk; z<=-2, corr>=0.80, entry 13-20, first/day; per-leg SL 1.5xATR, RR2 (basket proxied)
- **GS-148 Gold/Silver Ratio Extreme Single-Leg** [mechanical]: Ratio>80 buy silver on Asia-range break close (ratio 82-88 all period, always active); ratio<50 buy gold never triggered; SL Asia midpoint; RR2; 1/day
- **GS-149 DXY SMT Divergence Gold Reversal** [untestable]: No DXY series in cTrader data provided; not proxied (inverse-gold proxy would be circular) Untestable wajah: No DXY series in cTrader data provided; not proxied (inverse-gold proxy would be circular)
- **GS-150 DXY + Real Yields Alignment Breakout Filter** [untestable]: No DXY or real-yield (TIPS) series in cTrader data provided; not proxied Untestable wajah: No DXY or real-yield (TIPS) series in cTrader data provided; not proxied
- **GS-151 CPI Surprise Second-Phase Continuation** [proxy]: PROXY (surprise value/DXY/US10Y not in data): US CPI 10 Dec 18:30 PKT verified in journal 2026-12-10. Pre-news 60-min range 3773.11-3807.08; signal bar 10 Dec 18:30 PKT close 3784.19; enter next open only if close beyond range, direction=break; SL=1.5xATR14 pre-event=16.35, rr2.0. Signals=0.
- **GS-152 CPI Spike Fade (Inflation-Hedge vs Rate-Hike Reversal)** [proxy]: PROXY (hot/cold CPI value + DXY/US10Y rise not in data): US CPI 10 Dec 18:30 PKT (journal-verified); first M15 bar spikes >=$15 above pre-news close (3829.15 vs 3801.54), closes back inside pre-news 60-min range 3773.11-3807.08 with upper wick 46% of range -> short next open; SL=1.5xATR14 pre-event=16.35 (file cap $14 not applied, ATR rule used), rr2.0. Wick threshold >=50% NOT met (46%), so signals=0.
- **GS-153 NFP Wage-Override Play** [untestable]: None Untestable wajah: No NFP release verified in 9-24 Dec window (first-Friday payrolls fall before period; journals record none) and headline-vs-wages conflict values not in data.
- **GS-154 NFP Pre-News Range Break-and-Hold** [untestable]: None Untestable wajah: No NFP release verified in 9-24 Dec window (see GS-153); proxying another release as NFP would mislabel the setup.
- **GS-155 NFP Revision Flip** [untestable]: None Untestable wajah: No NFP release in window and prior-month revision values not in data.
- **GS-156 FOMC Statement Whipsaw Fade** [proxy]: PROXY (FedWatch pricing not in data): Fed decision 00:00 PKT 10 Dec (journal 2026-12-09); pre-FOMC 60-min range 3773.69-3786.61; within statement hour, after a sweep >=0.5xATR beyond either side, first M15 close back inside range -> fade sweep direction next open; SL=1.5xATR14 pre-event=11.62, rr2.0. Signals=0 (closes stayed outside range through 00:45 bar).
- **GS-157 FOMC Press-Conference Trend (Second Window)** [proxy]: PROXY (DXY break not in data): press-conference window 00:30-01:00 PKT 10 Dec; first M15 close outside pre-FOMC 60-min range 3773.69-3786.61 -> enter that direction next open; SL=1.5xATR14 pre-event=11.62, rr2.0. Signals=1.
- **GS-158 FOMC Dot-Plot / SEP Surprise** [untestable]: None Untestable wajah: FOMC occurred 9/10 Dec but SEP dot-plot values vs prior SEP and market pricing not in data.
- **GS-159 Core PCE Surprise (Fed's Preferred Gauge)** [proxy]: PROXY (surprise value/DXY/US10Y not in data): Core PCE (with GDP/durable goods/claims) 23 Dec 18:30 PKT per task brief; priced-in/CPI-week filter not testable, omitted. Pre-news 60-min range 3594.91-3603.93; signal bar 23 Dec 18:30 PKT close 3588.22; enter next open only if close beyond range, direction=break; SL=1.5xATR14 pre-event=7.20, rr2.0. Signals=1.
- **GS-160 PPI-to-PCE Pipeline Front-Run** [untestable]: None Untestable wajah: No PPI release verified in window; PCE-feeding component detail not in data.
- **GS-161 Retail Sales Growth Scare / Goldilocks** [untestable]: None Untestable wajah: No retail-sales release verified in window; surprise vs consensus and US10Y move not in data (yield confirmation is mandatory in definition).
- **GS-162 ISM Prices-Paid Stagflation Long** [untestable]: None Untestable wajah: No ISM release verified in window; headline and prices-paid subindex values not in data.
- **GS-163 Jobless Claims / JOLTS Labour-Cooling Sequence** [untestable]: None Untestable wajah: Claims 24 Dec 18:30 known, but trigger is claims level vs 4-week average for 2 consecutive weeks / JOLTS miss - values not in data; DXY gate also missing.
- **GS-164 Fed Speaker Hawk/Dove Repricing Fade-or-Follow** [untestable]: None Untestable wajah: No scheduled Chair/Vice-Chair speech verified in window; FedWatch odds shift not in data.
- **GS-165 FOMC Minutes Delayed Reaction** [untestable]: None Untestable wajah: FOMC minutes fall ~3 weeks after 9/10 Dec meeting (outside period) and dissent/tilt content not in data.
- **GS-166 Real-Yield (TIPS) Downtrend Pullback Long** [untestable]: None Untestable wajah: 10Y TIPS real-yield series not in data (only XAU/XAG bars).
- **GS-167 Real-Yield Spike Short (Hawkish Repricing)** [untestable]: None Untestable wajah: Intraday real-yield change and DXY not in data.
- **GS-168 Breakeven-Expansion Long (Nominal Up, Real Flat)** [untestable]: None Untestable wajah: Nominal yield and breakeven (T10YIE) series not in data.
- **GS-169 DXY Breakdown Confirmation Long** [untestable]: None Untestable wajah: DXY series not in data.
- **GS-170 DXY–Gold SMT Divergence Reversal** [untestable]: None Untestable wajah: DXY series not in data; SMT divergence cannot be identified from gold alone.
- **GS-171 Dovish/Hawkish Regime Matrix Alignment** [untestable]: None Untestable wajah: Real-yield + DXY regime matrix inputs not in data.
- **GS-172 Copper/Gold Growth-vs-Safety Rotation** [untestable]: None Untestable wajah: Copper price / copper-gold ratio not in data.
- **GS-173 Gold/Oil Extreme + Oil Shock Classification** [untestable]: None Untestable wajah: Oil and copper prices and breakevens not in data; shock classification impossible.
- **GS-174 GDX Miners Lead Breakout** [untestable]: None Untestable wajah: GDX miner ETF prices not in data.
- **GS-175 Shanghai Premium Physical-Bid Long** [untestable]: None Untestable wajah: Shanghai (SGE) premium vs LBMA not in data.
- **GS-176 COT Crowded-Long Exhaustion Fade** [untestable]: None Untestable wajah: COT managed-money positioning / percentiles not in data.
- **GS-177 COT Capitulation Long (Spec Short Extreme)** [untestable]: None Untestable wajah: COT managed-money positioning not in data.
- **GS-178 COT Gross-Short Surge Squeeze** [untestable]: None Untestable wajah: COT gross-short weekly change not in data.
- **GS-179 Open-Interest Divergence (Short-Covering Rally Fade)** [untestable]: None Untestable wajah: COMEX open-interest series not in data.
- **GS-180 ETF Inflow Confirmation Pullback** [untestable]: None Untestable wajah: GLD/GLDM ETF flow data not in data.
- **GS-181 ETF Inflow-into-Weakness Dip Buy** [untestable]: None Untestable wajah: GLD holdings/flow data not in data.
- **GS-182 Central-Bank Buying Floor Dip Buy** [untestable]: None Untestable wajah: Central-bank (PBOC/WGC) buying data not in data.
- **GS-183 VIX Risk-Off With Real-Yield Gate** [untestable]: None Untestable wajah: VIX, S&P and real-yield series not in data.
- **GS-184 January / Chinese New Year Seasonal Long Bias** [mechanical]: Late-Dec leg only (January outside period; "late Dec" defined as >=15 Dec): prev D1 close > D1 EMA20 AND M15 close crosses back above M15 EMA20 in session -> long, earliest signal across gold/silver, max 1/day; SL=1.5xATR14, rr2.0. Result: prev D1 close was below D1 EMA20 for both metals on every day 15-24 Dec, so no trigger.
- **GS-185 Aug–Sep Diwali Pre-Buying Long Bias** [untestable]: None Untestable wajah: Seasonal window Aug-Sep; period is 9-24 Dec - untestable in this period.
- **GS-186 Post-Diwali / March Seasonal Fade** [untestable]: None Untestable wajah: Seasonal window post-Diwali Oct / March; period is 9-24 Dec - untestable in this period.
- **GS-187 Sep–Feb Strong Window vs Mar–Aug Soft Window Filter** [untestable]: None Untestable wajah: Filter/gate on other setups, no standalone entry; Dec is in the Sep-Feb strong window so it would only duplicate a long-pullback entry (cf. GS-184). Not counted standalone.
- **GS-188 Silver January Seasonal Spike (With Volatility Cap)** [untestable]: None Untestable wajah: Seasonal window January; period ends 24 Dec - untestable in this period.
- **GS-189 Silver June Weakness Short Bias** [untestable]: None Untestable wajah: Seasonal window June; period is 9-24 Dec - untestable in this period.
- **GS-190 Friday Hedge Bid / Monday Weakness** [mechanical]: Friday leg only: Fridays 11 & 18 Dec in period, from 18:30 PKT, weekly-trend-up proxied by prev D1 close > D1 EMA20, M15 EMA20 reclaim -> long gold, SL=1.5xATR14, rr2.0. Monday-Asia fade leg NOT tested: 05:00-12:00 PKT is outside the allowed London/Overlap/NY sessions. No Friday qualified (11 Dec: D1 EMA20 not yet available from 16 Nov warmup; 18 Dec: prev close below EMA20).
- **GS-191 Month-End / Quarter-End Rebalancing Flow** [untestable]: None Untestable wajah: Last 2 trading days of Dec are 30-31 Dec, outside 9-24 Dec period; MTD equity comparison also not in data.
- **GS-192 Gold/Silver Ratio >90 Silver Cheap (Pair)** [mechanical]: GSR>=90 at M15 close + silver close above prior-4-bar low (higher-low proxy) -> long silver/short gold. Pair legs each $25 risk (per task brief, overriding file basket-$25), SL=1.5xATR14 per leg, rr2.0, max 1 pair/day, halal close per leg. GSR range in period 81.5-87.8; signals=0.
- **GS-193 Gold/Silver Ratio <50 Gold Cheap (Pair)** [mechanical]: GSR<=50 at M15 close + gold close above prior-4-bar low (pullback-hold proxy) -> long gold/short silver. Pair legs each $25 risk (per task brief, overriding file basket-$25), SL=1.5xATR14 per leg, rr2.0, max 1 pair/day, halal close per leg. GSR range in period 81.5-87.8; signals=0.
- **GS-194 GSR Z-Score ±2 Mean Reversion (Intraday)** [mechanical]: 50-bar M15 GSR z-score, first |z|>=2.0 per trading day with 50-bar gold/silver return correlation >=0.80; z>=+2 sell gold/buy silver, z<=-2 reverse; legs each $25, SL=1.5xATR14/leg, rr2.0, halal close per leg. Basket z-exit/emergency-z close not modelled (engine exits per leg). Pairs=10.
- **GS-195 COMEX Registered Silver Drain Squeeze Long** [untestable]: None Untestable wajah: COMEX registered silver stocks not in data.
- **GS-196 CME Margin-Hike Liquidation Fade (Silver)** [untestable]: None Untestable wajah: No CME silver margin hike verified in window; margin-change announcements not in data.
- **GS-197 Solar Thrifting / Industrial Downgrade Short Silver vs Gold** [untestable]: None Untestable wajah: Silver Institute/Metals Focus PV demand forecast revisions not in data.
- **GS-198 AI/E&E + EV Industrial Floor Dip Buy (Silver)** [untestable]: None Untestable wajah: Copper stabilisation gate and industrial-demand/deficit status not in data (price-only parts alone do not define the setup).
- **GS-199 Shanghai Silver Premium / Asia Physical Bid** [untestable]: None Untestable wajah: Shanghai silver premium not in data.
- **GS-200 Silver COT Net-Short + Physical Deficit Squeeze** [untestable]: None Untestable wajah: Silver COT net positioning and COMEX registered inventories not in data.
