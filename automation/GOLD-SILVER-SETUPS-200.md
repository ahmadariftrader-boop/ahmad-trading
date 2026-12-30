# Gold+Silver Setups GS-001 to GS-200

Muhammad research task Sun 2026-12-27: at least 200 gold+silver specific setups from internet research. Effective Mon 2026-12-28 with kept strategies S31 S76 S08 S07 S126 S78 S26 S101 S121 S24. Gold XAUUSD + silver XAGUSD only, forex stopped.

UNIVERSAL RULES (override any conflicting line in a setup; updated Wed 2026-12-30 21:08 PKT, effective Thu 2026-12-31): risk $25/trade (0.25% of $10,000 basis); volume = 2500 / SL distance in $; GOLD rounded DOWN to nearest 100, minimum 100, skip if <100 (gold SL $4 -> volume 600); SILVER XAGUSD volume step is 5000 (learned Mon 2026-12-28, non-multiple volume rejected TRADING_BAD_VOLUME): round DOWN to nearest 5000, minimum 5000, skip if computed volume <5000, never send silver volume that is not a multiple of 5000 (silver SL $0.40 -> volume 5000, risk ~$20; silver SL $0.25 -> volume 10000, risk $25; XAGUSD symbolId 42 digits 2). RR 1:1.8-1:2.3. HALAL: close ALL from 02:30 PKT, flat by 02:45, no entries 02:30-03:15 PKT, every night. DAILY BIAS LIVE GATE (Muhammad Wed 2026-12-30 21:08 PKT, from Thu 2026-12-31; purana H1-only EMA50 trend gate 28-30 Dec 2026 raha, ab live rule nahi): roz 13:00 PKT per symbol Daily Bias fix karo — H4 last closed close vs H4 EMA50 aur prev day close vs Daily EMA20; dono up BUY only, dono down SELL only, conflict ya H1 ADX<20 = ranging, us metal par no trade. 13:00 PKT se pehle nayi entry nahi. Entry par H4 direction setup se agree lazmi. Bias data unavailable/insufficient = do not enter, log karo. Blocked/allowed decisions journal + shadow-monitor mein log karo. MAX 2 OPEN TOTAL (gold+silver mila kar); 2 open hon to nayi entry nahi. DAILY STOP: realized net -$50 (~-EUR 43) ya neeche = us din nayi entry nahi. BREAKEVEN ENFORCEMENT: watcher/scans first-check open trades, >=+1R SL to entry, verify, journal, no duplicate amend. Daily Bias ab LIVE hai (shadow nahi); flip-closer shadow record-only jaari, kabhi live close nahi karega. Journal every trade by GS number. Sources cited per setup; Reddit/Quora/Substack mechanical systems largely did not surface — sources are articles/blogs/Medium/backtests/forums, stated honestly per part. These are test hypotheses, not proven edges; results reviewed with Muhammad.

- PREMIUM SETUPS cluster (Muhammad, Sun 2026-12-27 19:13 PKT): GS-050, GS-053, GS-067, GS-128, GS-139, GS-146 are named PREMIUM SETUPS and monitored SEPARATELY. Backtest basis 9-24 Dec (trend filter H1 EMA50, max 2 open, -$50 daily stop — historical backtest wording, not the live gate): 34 trades, 24W/10L, +$818, $10,000 -> $10,818 (+8.2%), worst day -$26; selected on same data, no guarantee. Naming/monitoring only: live scope from Thu 2026-12-31 is gold+silver, kept S + GS-001..200 all ON, Daily Bias LIVE gate (below), max 2 open total, daily stop realized -$50 (~-EUR 43), $25 risk, RR 1:1.8-2.3, halal close 02:30 PKT; do NOT narrow to premium only. Every premium trade journal entry tagged PREMIUM; reports show premium cluster separately (trades, W/L, net $/R, day + cumulative from Mon 2026-12-28) distinct from overall result.


---
<!-- setups-part1-priceaction.md: 50 setups -->
# Gold + Silver Setups Part 1 — Price Action / SMC / ICT (GS-001 to GS-050)

Research date: 2026-12-27. Category: PRICE ACTION / SMC / ICT adapted to XAUUSD/XAGUSD.

## Universal rules (apply to every setup below)
- **Risk:** $25/trade fixed. Size from SL distance: cTrader volume = 2500 / SL distance in $; GOLD round DOWN to nearest 100, min 100; SILVER step 5000, round DOWN to nearest 5000, min 5000, never non-multiple of 5000 (SL $0.40 -> vol5000).
- **RR:** TP set for 1:1.8–1:2.3 (use 1:2 default; opposing liquidity only if it sits inside that band, otherwise fixed 2R). Skip if nearest opposing liquidity <1.8R blocks path.
- **Halal rule:** Close ALL positions starting 02:30 PKT, flat verified by 02:45 PKT every night. No entries 02:30–03:15 PKT. Profit or loss, no exception.
- **Times:** PKT winter (Nov–Mar) given; summer (Mar–Nov) subtract 1 hour. Killzones: London 12:00–15:00, NY AM 17:00–20:00, London close 20:00–22:00, NY PM 23:30–02:00 PKT (winter).
- **Gold vs silver:** Silver is thinner, wider spread, overshoots gold. Same structure rules, but wider SL buffer (+spread) and prefer London/NY overlap only; never transplant a tight gold SL to silver unchanged.
- **Confirmation language:** Sweep = wick through level + close back inside. MSS/CHoCH = candle BODY close beyond last opposing swing. Wick alone is never structure.

### GS-001 NY AM Silver Bullet (Gold)
- Instrument: Gold
- Timeframe: H4 bias, M5/M1 entry
- Entry trigger: 20:00–21:00 PKT window only. Mark nearest M15 high/low before window. Inside window price sweeps that level, displaces opposite leaving M5 FVG formed inside the hour; limit buy/sell at FVG midpoint (CE) on return. No FVG in hour = no trade.
- SL logic: Beyond sweep extreme + $0.50 buffer; size for $25 risk.
- TP / RR: Nearest opposing liquidity or fixed 2R (band 1:1.8–1:2.3).
- Session (PKT): 20:00–21:00 winter (19:00–20:00 summer). Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [The ICT Silver Bullet Strategy for Gold](https://medium.com/@goldxclub1/the-ict-silver-bullet-strategy-for-gold-b24a2a2d04ca)

### GS-002 London Silver Bullet
- Instrument: Both
- Timeframe: H1 bias, M1/M5 entry
- Entry trigger: 13:00–14:00 PKT. Bias set before hour; raid against bias (below low for buy) from 30 min before to end of hour, M1 MSS with displacement, first FVG within 10 candles of shift; limit at FVG CE, entry must be discount half (buy) / premium half (sell) of setup range.
- SL logic: 1 tick beyond raid wick + spread; $25 sizing. Cancel if body closes beyond FVG before fill.
- TP / RR: TP1 nearest internal liquidity ≥1R (half, SL to BE), final 2R.
- Session (PKT): 13:00–14:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [ICT Silver Bullet: rules, a real win and a loss](https://chart.iccterminal.trade/blog/ict-silver-bullet-strategy.html)

### GS-003 NY PM Silver Bullet
- Instrument: Gold
- Timeframe: M5
- Entry trigger: 00:00–01:00 PKT. First M5 FVG inside hour after sweep of session high/low; limit at near edge of FVG, must fill before hour ends else cancel.
- SL logic: Beyond first candle of FVG / sweep extreme, whichever further; $25 sizing. Time-stop: close by 02:30 PKT regardless (halal).
- TP / RR: 1:2 fixed or next liquidity in band.
- Session (PKT): 00:00–01:00 winter (23:00–00:00 summer). Halal: flat by 02:45, no entries 02:30–03:15 — this window is last entry window of night.
- Source: [ICT Silver Bullet Strategy: Times, Rules and a Gold Backtest (131 Trades, Updated 23 Dec 2026) | SesTrading](https://www.ses-trading.com/ict-silver-bullet)

### GS-004 ICT 2022 Model — Sweep, MSS, FVG
- Instrument: Both
- Timeframe: H4/H1 bias, M5 entry
- Entry trigger: Draw on liquidity named first (PDH/PDL/EQH/EQL). In killzone price runs opposite-side stops, displaces with MSS body close, leaves FVG in premium (sell) / discount (buy); limit at FVG top edge or CE on return.
- SL logic: Beyond swept extreme + buffer; skip if RR <1:1.8; $25 sizing.
- TP / RR: Draw on liquidity if 1.8–2.3R, else fixed 2R.
- Session (PKT): London 12:00–15:00 or NY AM 17:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Sweep, MSS and FVG Entry Model (ICT 2022 Model)](https://qaziforextips.com/smc-entry-sweep-mss-fvg-en.html)

### GS-005 London Judas Swing — Asian Range Raid
- Instrument: Both
- Timeframe: H1 Asian range, M5/M15 entry
- Entry trigger: Mark Asian high/low (06:00–10:00 PKT winter). London 12:00–15:00 price trades beyond one Asian edge, M5/M15 body closes back inside + MSS opposite; enter FVG/OB retrace of reversal leg. Mechanical variant: H1 close back inside range = market entry next bar.
- SL logic: Beyond Judas extreme; $25 sizing (gold Judas wicks are deep — size down, never tighten SL inside wick).
- TP / RR: Opposite Asian edge if ≥1.8R else 2R.
- Session (PKT): 12:00–15:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [ICT Judas Swing Gold: Mechanical Test and Rules](https://www.xauusdglobal.com/blog/ict-judas-swing-gold/)

### GS-006 NY Judas Swing — London Range Raid
- Instrument: Gold
- Timeframe: M15 London range, M5/M1 entry
- Entry trigger: 18:30–20:00 PKT. Price raids London session high/low (or PDH/PDL) against daily bias, MSS back, first FVG within 10 candles; limit at FVG CE.
- SL logic: Beyond raid extreme + buffer; $25 sizing. Order expires at window end.
- TP / RR: Next liquidity ≥1R partial, final ≥2R or skip.
- Session (PKT): 18:30–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Judas swing and turtle soup: rules, win and loss](https://chart.iccterminal.trade/blog/judas-swing-turtle-soup.html)

### GS-007 Turtle Soup — PDH/PDL False Break
- Instrument: Both
- Timeframe: D1 levels, M5 entry
- Entry trigger: Price trades beyond previous day high/low, M5 candle closes back inside prior day range; enter against sweep at close or on FVG/OB retest after MSS. One trade/day, first signal only.
- SL logic: Beyond sweep extreme; $25 sizing.
- TP / RR: 2R fixed (band 1:1.8–1:2.3), opposite PD level if in band.
- Session (PKT): London/NY AM killzones 12:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Turtle Soup Trading Strategy (Raschke and ICT), Tested on Futures (2026) — EdgeLab](https://edgelabtrading.com/blog/turtle-soup-strategy/)

### GS-008 Turtle Soup Plus One — 20-Day Extreme Reclaim
- Instrument: Gold
- Timeframe: D1 setup, H1 entry (intraday execution only, no overnight hold)
- Entry trigger: New 20-day high/low made, prior 20-day extreme was ≥4 sessions ago; buy-stop/sell-stop just back inside old extreme, filled only on reclaim. Execute only if reclaim happens in London/NY session same day.
- SL logic: Beyond session extreme at entry; $25 sizing — SL often wide, size small.
- TP / RR: 2R toward range interior; must complete by 02:30 PKT close-out.
- Session (PKT): 12:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15 — no multi-day hold allowed.
- Source: [Turtle Soup ICT: The Original Rules and the ICT Version | Mentova](https://mentovahq.com/learn/turtle-soup)

### GS-009 Power of 3 Daily AMD — Manipulation Below Midnight Open
- Instrument: Both
- Timeframe: D1/H4 bias, M15/M5 entry
- Entry trigger: Bullish bias: Asia accumulates, London manipulation drops below NY midnight open (10:00 PKT winter) sweeping Asian low/SSL, M5 CHoCH + displacement; enter FVG/OB below midnight open (discount). Bearish mirror above open.
- SL logic: Below manipulation low (expected day low); $25 sizing.
- TP / RR: Asian high / PDH distribution target, capped 2.3R; partial at 1.5R.
- Session (PKT): Manipulation 10:00–15:00, distribution 15:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Power of 3 (AMD)](https://qaziforextips.com/smc-power-of-3-amd-en.html)

### GS-010 Weekly Profile — Tue/Wed Low/High of Week Sweep
- Instrument: Gold
- Timeframe: Weekly/H4 bias, H1/M15 entry
- Entry trigger: Bullish week: Monday range forms, Tue/Wed London/NY sweeps below Monday low into HTF discount, CISD/MSS displacement up; enter FVG/OB retrace. Bearish mirror (HOTW).
- SL logic: Beyond Tue/Wed sweep extreme; $25 sizing.
- TP / RR: Manipulation-leg SD projection −2.0, capped to 2.3R intraday; close same night.
- Session (PKT): Tue/Wed 12:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [ICT Weekly Profile, -4.0 SD Terminus & TGI (2026-12-07)](https://azulalgo.com/en/blog/ict-weekly-profile-tgif-and-4sd-terminus-xauusd-prop-anti-dca-qualifying-days-eod-2026-12-07)

### GS-011 Midweek Reversal — Wednesday Manipulation Into HTF Array
- Instrument: Both
- Timeframe: H4 array, M15 entry
- Entry trigger: Mon/Tue range without touching HTF discount (bullish); Wednesday sharp sweep through Mon/Tue lows into H4 discount OB/FVG, strong reversal MSS; enter retrace. No Wednesday manipulation into array = no profile, no trade.
- SL logic: Beyond Wednesday sweep extreme; $25 sizing.
- TP / RR: Opposite Mon/Tue liquidity, 1:2 target band.
- Session (PKT): Wednesday 12:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [ICT Weekly Profile: how to trade it](https://www.tradinghubsmc.com/ict/weekly-profile)

### GS-012 TGIF Friday Retracement Fade
- Instrument: Gold
- Timeframe: Weekly range, H1/M15
- Entry trigger: After Wed/Thu expansion to weekly extreme / SD terminus, Friday price retraces 20–30% of weekly range; enter counter-trend only after M15 MSS + FVG in retrace direction at premium/discount extreme. Quick scalp only.
- SL logic: Beyond Friday extreme wick; $25 sizing.
- TP / RR: 20% weekly retrace level or 1:1.8, whichever first; flat before NY PM illiquidity.
- Session (PKT): Friday 17:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15; no weekend hold ever.
- Source: [ICT Weekly Profile, -4.0 SD Terminus & TGI (2026-12-07)](https://azulalgo.com/en/blog/ict-weekly-profile-tgif-and-4sd-terminus-xauusd-prop-anti-dca-qualifying-days-eod-2026-12-07)

### GS-013 Asian Range Breakout Continuation (London Break)
- Instrument: Gold
- Timeframe: M15
- Entry trigger: Asian range (midnight–08:00 London) marked; first M15 candle 13:00–18:00 PKT winter closes outside range; enter next candle open in break direction, one trade/day. Filter: range not unusually wide vs ADR.
- SL logic: Opposite side of Asian range (wide — size for $25; skip if size < minimum lot).
- TP / RR: 1R–2R; use 2R cap in band, time-exit NY close / 02:30 PKT.
- Session (PKT): 13:00–18:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Asian Range Breakout Strategy for Gold (XAUUSD), Tested](https://auspexdesk.com/blog/asian-range-breakout-strategy-gold)

### GS-014 Asian Breakout Pullback Retest
- Instrument: Both
- Timeframe: M15
- Entry trigger: London M15 body close outside Asian range, then limit at broken range edge for retest fill (gold frequently retests); no retest = no trade, do not chase.
- SL logic: Beyond Asian range midpoint or 1× M15 ATR beyond entry, whichever wider; $25 sizing.
- TP / RR: 1× Asian range height projection (~1.6R) partial, PDH/PDL or 2.3R cap final.
- Session (PKT): 12:00–20:00 winter, time-stop end NY morning. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Gold Trading Strategy (XAU/USD) — Breakout & Pullback](https://www.tradingformula.com/strategies/gold-trading-strategy)

### GS-015 London Liquidity Sweep Reversal — M5 MSS (Mechanical)
- Instrument: Gold
- Timeframe: Asian range H1, M5 entry
- Entry trigger: Asian range ≥$2.50 wide (00:00–06:00 UTC). London sweeps Asian high/low, immediate M5/M15 close back inside + MSS; enter reversal. Void if price consolidates outside range without rejection.
- SL logic: Beyond sweep extreme + 0.2× ATR(14) buffer; $25 sizing; BE at +1R.
- TP / RR: TP1 1:2 or opposing Asian boundary (50%), TP2 next liquidity.
- Session (PKT): London from 12:00 winter; avoid CPI/FOMC/NFP ±30 min. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [XAUUSD London Liquidity Sweep Reversal Strategy](https://www.fxsnipers.com/strategy-lab/xauusd-london-liquidity-sweep-reversal-strategy)

### GS-016 Equal Highs / Equal Lows Sweep at HTF Level
- Instrument: Both
- Timeframe: H1 EQH/EQL, M5 entry
- Entry trigger: Two+ highs/lows within ~$1–2 gold H1 ($0.02–0.05 silver) = liquidity pool. Only trade sweep when EQH sits in H4 premium (short) or EQL in H4 discount (long) aligned with bias; wick sweep + close back + M5 CHoCH, enter FVG retrace.
- SL logic: Beyond sweep wick + spread buffer; $25 sizing. Third touch without sweep = target, not entry.
- TP / RR: Opposite EQ pool / session extreme, 1:2 band.
- Session (PKT): London/NY killzones 12:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Equal Highs, Equal Lows and Trendline Liquidity in SMC](https://qaziforextips.com/smc-equal-highs-lows-trendline-liquidity-en.html)

### GS-017 Trendline Liquidity Sweep — Structure Holds
- Instrument: Gold
- Timeframe: H1 trendline, M5 entry
- Entry trigger: Clean trendline with 3–4 touches breaks, but protected swing (last HL/LH) does NOT body-close break; sweep of trendline stops + M5 CHoCH back in trend direction; enter OB/FVG retrace.
- SL logic: Beyond trendline sweep extreme; $25 sizing. If protected swing body-closes, setup dead (real CHoCH).
- TP / RR: Prior swing high/low liquidity, 2R band.
- Session (PKT): 12:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Equal Highs, Equal Lows and Trendline Liquidity in SMC](https://qaziforextips.com/smc-equal-highs-lows-trendline-liquidity-en.html)

### GS-018 Previous Week High/Low Sweep Reversal
- Instrument: Both
- Timeframe: Weekly levels, H1/M15 entry
- Entry trigger: Price raids PWH/PWL in London/NY killzone against HTF bias, H1 MSS displacement back inside weekly range, enter H1 FVG CE retrace.
- SL logic: Beyond weekly raid extreme (wide); $25 sizing, skip if min lot over-risks.
- TP / RR: Mid-week range / opposite session liquidity, min 1.8R required.
- Session (PKT): 12:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Gold Liquidity Hunts: How Smart Money Concepts Explain XAU/USD Volatility](https://elitetradingfx.com/blog/gold-liquidity-hunts-smc-xauusd-volatility)

### GS-019 OTE + FVG Continuation (62–79%)
- Instrument: Both
- Timeframe: H1 leg, M15/M5 entry
- Entry trigger: Strong displacement leg breaks structure; pullback into 62–79% retracement where an FVG sits inside OTE zone; limit at 70.5% or FVG CE. No PD array inside OTE = no entry.
- SL logic: Beyond leg origin swing; $25 sizing.
- TP / RR: Leg extreme (often 2–3R) capped 2.3R; partial at EQ 50% on way back.
- Session (PKT): London/NY 12:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Optimal Trade Entry (OTE): the 62-79% Zone, With and Without a Fair Value Gap, Tested on Gold | SesTrading](https://www.ses-trading.com/optimal-trade-entry)

### GS-020 OTE + Order Block in Discount/Premium
- Instrument: Gold
- Timeframe: H4 dealing range, M15 entry
- Entry trigger: H4 bullish BOS; dealing range swing low→high; price retraces below EQ into 62–79% OTE where bullish OB sits; M15 sweep + CHoCH inside zone, enter OB retrace.
- SL logic: Below dealing-range swing low; $25 sizing.
- TP / RR: Range high buy-side liquidity; enter only if ≥1.8R.
- Session (PKT): 12:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Premium and Discount Explained (ICT / Smart Money) | How to Stop Buying the Top on Gold | NiccoFX](https://niccofx.com/learn/premium-discount-explained)

### GS-021 Equilibrium (50%) Rejection — Premium/Discount Flip
- Instrument: Both
- Timeframe: H1 range, M5 entry
- Entry trigger: Clear H1 dealing range; price rallies into premium, rejects EQ from above twice (M5 lower high + MSS down) in bearish bias = short FVG retrace; mirror long at discount EQ hold. Never buy premium / sell discount.
- SL logic: Beyond rejection swing extreme; $25 sizing.
- TP / RR: Opposite range edge liquidity, 2R band.
- Session (PKT): London/NY 12:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Premium and discount with OTE: chart examples](https://chart.iccterminal.trade/blog/premium-discount-dealing-range.html)

### GS-022 Breaker Block Retest (Failed OB After Sweep)
- Instrument: Both
- Timeframe: H1/M15
- Entry trigger: Swing high/low swept (liquidity taken), then body close through opposing OB breaking structure; failed OB becomes breaker. Limit at breaker near edge or 50% mean threshold on first return, direction = new structure.
- SL logic: Beyond breaker far edge or swept extreme (tighter only if RR needs it, journal which); $25 sizing.
- TP / RR: Next opposing liquidity, 2R band; strict version requires D1 structure alignment.
- Session (PKT): 12:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Breaker Block vs Mitigation Block on Gold: Rules, Real Setups](https://www.xauusdglobal.com/strategies/breaker-mitigation-blocks-gold/)

### GS-023 Mitigation Block — Failure Swing (No Sweep)
- Instrument: Gold
- Timeframe: H4/H1
- Entry trigger: Price fails to reach prior high/low (lower high/higher low = failure swing), then body-closes through swing OB; retest of mitigation block from other side = entry in break direction. Weaker than breaker (no stops run) — half size is NOT allowed under fixed $25; instead require HTF bias + killzone confluence or skip.
- SL logic: Beyond failed swing extreme; $25 sizing.
- TP / RR: 1:1.8 minimum to next liquidity, else skip.
- Session (PKT): London/NY killzones only 12:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Breaker Block vs Mitigation Block: The ICT Sweep Test | Mentova](https://mentovahq.com/learn/breaker-vs-mitigation-block)

### GS-024 Unicorn Model — Breaker ∩ FVG Overlap
- Instrument: Both
- Timeframe: H1/H4 bias, M5/M15 entry
- Entry trigger: Sweep → displacement MSS through breaker candle → same leg leaves FVG overlapping breaker body. Limit inside overlap zone only (intersection, not union) on first retracement in killzone.
- SL logic: Beyond sweep extreme (conservative) ; $25 sizing. No overlap = not unicorn, do not force.
- TP / RR: Next liquidity pool, 2–2.3R (tight overlap improves RR).
- Session (PKT): Killzones 12:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [ICT Unicorn Model Explained: Breaker + FVG Setup on XAUUSD](https://www.xauusdglobal.com/blog/ict-unicorn-model-gold/)

### GS-025 IFVG Reversal — Inverted Gap Retest
- Instrument: Both
- Timeframe: M5/M1 after raid
- Entry trigger: Liquidity raid against bias in killzone; displacement closes BODY through opposing FVG far edge (inversion, wick does not count); limit at IFVG midpoint CE on retest.
- SL logic: Beyond raid extreme + buffer; $25 sizing. Close back through IFVG = dead.
- TP / RR: Next liquidity, last target ≥2R or skip.
- Session (PKT): London 12:00–15:00 / NY AM 17:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [IFVG Reversal (M11): rules, a real win and loss](https://chart.iccterminal.trade/blog/ifvg-reversal-model-explained.html)

### GS-026 Balanced Price Range (BPR) Overlap Entry
- Instrument: Gold
- Timeframe: M15/M5
- Entry trigger: Displacement one way leaves FVG, displacement back through same prices leaves opposite FVG; overlap band only is BPR, direction = newer gap. Limit at BPR near edge/CE on first return, in discount (bullish BPR) / premium (bearish).
- SL logic: Beyond BPR far edge + buffer or sweep extreme; $25 sizing.
- TP / RR: Opposing liquidity 2R band.
- Session (PKT): 12:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Balanced Price Range (BPR): Bullish and Bearish FVG Overlap](https://ictradingconcepts.com/ict/balanced-price-range/)

### GS-027 Rejection Block — Wick Zone Entry
- Instrument: Both
- Timeframe: H1/M15
- Entry trigger: Candle sweeps old high/low with long wick (≥50% of range) + MSS; rejection block = wick zone from body edge to wick extreme. Limit inside wick zone on return, direction away from sweep.
- SL logic: Beyond wick extreme; $25 sizing (tight zone = better RR, do not widen).
- TP / RR: Internal liquidity then opposing pool, 2R band.
- Session (PKT): Killzones 12:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Breaker Block vs Mitigation, Rejection & Propulsion Block](https://fibalgo.com/education/breaker-block)

### GS-028 Propulsion Block — OB Defence Candle
- Instrument: Gold
- Timeframe: H1 OB, M15 entry
- Entry trigger: Validated H1 OB; later candle dips into OB, closes back out in trend direction (propulsion candle takes over OB job); limit at propulsion body mean threshold (50%) on retrace, trend direction only.
- SL logic: Beyond propulsion candle extreme / OB far edge; body close through mean threshold weakens, through OB invalidates; $25 sizing.
- TP / RR: Prior swing liquidity, 1:2 band.
- Session (PKT): 12:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [ICT Order Blocks, Breaker, Mitigation, Rejection and Propulsion Blocks Backtested](https://www.websitesandsystems.com/trading/strategies/ict-order-breaker-mitigation-blocks)

### GS-029 Order Block Mean-Threshold (50%) Precision Entry
- Instrument: Both
- Timeframe: H4/H1 OB, M5 confirmation
- Entry trigger: Last opposite candle before displacement BOS, unmitigated, in discount/premium; price returns, M5 CHoCH inside OB; limit at OB 50% mean threshold (not near edge) for RR.
- SL logic: Beyond OB far edge; if body closes beyond mean threshold against trade before entry, cancel; $25 sizing.
- TP / RR: External liquidity ≥2R.
- Session (PKT): London/NY 12:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [XAUUSD | Advanced Institutional Trading Concepts.](https://www.tradingview.com/chart/GOLD/kBDe8gyK-XAUUSD-Advanced-Institutional-Trading-Concepts/)

### GS-030 Inducement (IDM) Swept → Extreme POI Entry
- Instrument: Both
- Timeframe: H1 structure, M5 entry
- Entry trigger: After BOS, first internal pullback = IDM (trap). Do NOT enter there. Wait IDM swept, price reaches origin OB/FVG POI beyond IDM, M5 CHoCH; enter POI retrace.
- SL logic: Beyond POI / leg extreme that made BOS; $25 sizing.
- TP / RR: External liquidity (BOS extreme + beyond), 2R band.
- Session (PKT): 12:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Inducement (IDM) in SMC: How Gold Traps Early Traders Before the Order Block](https://xausetups.com/learn/inducement-smc-gold-xauusd)

### GS-031 LIT Extreme POI vs Decisional OB (Gold Scalp)
- Instrument: Gold
- Timeframe: M15 structure, M1/M5 entry
- Entry trigger: Skip first decisional OB after minor BOS (retail bait, stops clustered); wait sweep through it to extreme unmitigated POI at structural origin, displacement MSS; enter extreme POI FVG retrace.
- SL logic: Tight structural invalidation beyond extreme POI wick; $25 sizing.
- TP / RR: 2.3R cap (source claims larger, plan caps RR); opposing liquidity.
- Session (PKT): London/NY overlap 17:00–22:00 winter only (M1 noise outside). Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [The Liquidity Inducement Theorem (LIT) Guide for Gold Scalpers: How Institutional Algorithms Hunt Retail SMC on M1 & M5](https://atyfx.com/2026/10/04/lit-strategy-on-gold-xauusd-why-95-of-traders-fall-victim-to-inducement/)

### GS-032 SMT Divergence — Gold Sweeps, Silver Refuses (Trade Gold)
- Instrument: Gold (silver as partner filter)
- Timeframe: H4/H1 level, M15/M5 SMT, M5 entry
- Entry trigger: Same timeframe/spot charts both metals. Gold raids session/PD high, silver makes lower high (bearish SMT) or gold raids low, silver higher low (bullish); gold MSS + FVG; limit FVG CE. SMT alone never entry.
- SL logic: Beyond gold raid extreme; $25 sizing.
- TP / RR: Opposite gold liquidity, 2R band.
- Session (PKT): London 12:00–15:00 / NY AM 17:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [SMT Reversal (M16): rules, a real win and loss](https://chart.iccterminal.trade/blog/smt-reversal-model-explained.html)

### GS-033 SMT — Trade the Metal That Held (Silver)
- Instrument: Silver (gold as partner filter)
- Timeframe: H1 level, M15 entry
- Entry trigger: Gold sweeps HTF low/high, silver holds higher low/lower high at same swing; silver MSS in reversal direction + FVG; enter silver FVG retrace (cleaner structure, stop under untaken extreme).
- SL logic: Beyond silver held swing + wider spread buffer; $25 sizing with silver contract formula.
- TP / RR: Silver opposing session liquidity, 1:2 band.
- Session (PKT): London–NY overlap 17:00–22:00 winter only (silver liquidity). Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Gold Silver SMT: How to Read It on GC/SI and MGC/SIL | Mentova](https://mentovahq.com/learn/gold-silver-smt)

### GS-034 Market Maker Buy Model (MMBM) — Smart Money Reversal
- Instrument: Both
- Timeframe: H1 curve, M15 entry
- Entry trigger: Consolidation → 1–3 sell-side legs down pausing at shelves → terminal sweep of HTF low/discount array → SMR: body close above last lower high; enter FVG/OB retrace of SMR leg, targets = shelves back up.
- SL logic: Below terminal sweep low; $25 sizing.
- TP / RR: Shelf consolidations in turn, final origin; cap 2.3R intraday, close by 02:30 PKT.
- Session (PKT): Entry 12:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15 — multi-day curve must be traded as intraday legs only.
- Source: [ICT Market Maker Models: MMBM & MMSM Explained Simply](https://forexmt4systems.com/education/smart-money-concepts/ict-market-maker-models/)

### GS-035 Market Maker Sell Model (MMSM) — Terminal Sweep Top
- Instrument: Gold
- Timeframe: H1 curve, M15 entry
- Entry trigger: Base → buy-side legs up with shelf pauses → terminal sweep above range/PDH → SMR body close below last higher low; sell FVG retrace, targets shelves back through base.
- SL logic: Above terminal sweep high; $25 sizing.
- TP / RR: Base low / opposite liquidity, 2R band.
- Session (PKT): 12:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Market Maker model (M9): rules, a real win and loss](https://chart.iccterminal.trade/blog/market-maker-buy-sell-model-mmxm-explained.html)

### GS-036 CISD Early Trigger — Close Through Sweep-Run Open
- Instrument: Both
- Timeframe: M15/M5
- Entry trigger: After liquidity sweep, mark open of first candle in consecutive run that delivered into sweep (CISD line); opposing body close through that open = trigger (earlier than swing MSS). Enter on CISD close retest or FVG left by CISD leg.
- SL logic: Beyond sweep extreme; $25 sizing. CISD alone measured ~random — require HTF level + bias confluence.
- TP / RR: 2R fixed / opposing liquidity.
- Session (PKT): Killzones 12:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [CISD (Change in State of Delivery)](https://tradersmove.com/en/glossary/cisd)

### GS-037 Forever Model A+ — HTF FVG + SMT + CISD
- Instrument: Both (gold+silver as one market)
- Timeframe: D1/H4 FVG, aligned LTF (H4→M15, H1→M5)
- Entry trigger: Fresh unmitigated D1/H4 FVG aligned bias+premium/discount; price reaches FVG, SMT between XAU/XAG at zone, CISD body close on aligned timeframe (reference candle = SMT swing candle); enter CISD retest or LTF FVG/IFVG.
- SL logic: Beyond LTF structural swing, never moved; $25 sizing. No SMT = grade B (skip under fixed-risk plan unless journaled test).
- TP / RR: Fixed 2R full exit.
- Session (PKT): London/NY 12:00–22:00 winter; skip if gold already moved ~2% by London open. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [ICT Forever Model A+: The Complete A+ Setup Definition…](https://forevertradingmodel.online/en/blog/ict-forever-model-a-plus)

### GS-038 Fractal Model — C2 Sweeps C1, C3 Expansion
- Instrument: Both
- Timeframe: HTF candle (H1→M5, H4→M15, D1→H1)
- Entry trigger: Candle 2 sweeps C1 high/low and closes back inside C1 range; LTF CISD confirms turn; enter early C3 on FVG retrace toward C1 opposite side. C2 closing outside C1 = model discarded.
- SL logic: Beyond C2 sweep extreme (INVALID level); $25 sizing.
- TP / RR: T1 C1 midpoint EQ partial, T2 C1 far side; require T2 ≥1.8R.
- Session (PKT): C3 must run inside 12:00–22:00 winter window to finish before close-out. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [ICT Fractal Model for TradingView](https://forexobroker.com/algofxstore/ict-fractal-model-for-tradingview/)

### GS-039 CBDR Standard-Deviation Projection Fade
- Instrument: Gold
- Timeframe: CBDR 14:00–20:00 NY, H1/M15 entry next session
- Entry trigger: Measure CBDR body range (gold usable ≈ ≤1/3 ADR, roughly $3–5); project 1–2 SD beyond CBDR high (sell day) / below low (buy day); at projection + PD array overlap, MSS reversal entry FVG retrace.
- SL logic: Beyond projection extreme wick; $25 sizing. CBDR too wide = skip projections that day.
- TP / RR: Back toward CBDR / opposite SD, 2R band.
- Session (PKT): London/NY following CBDR, 12:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15. Note CBDR forms 00:00–06:00 PKT winter — marking only, entries after 03:15 PKT.
- Source: [CBDR ICT: Central Bank Dealers Range, Levels Worked Out | Mentova](https://mentovahq.com/learn/cbdr-ict)

### GS-040 CBDR Range Sweep / Breakout (Mechanical)
- Instrument: Both
- Timeframe: M15
- Entry trigger: CBDR high/low (14:00–20:00 NY) marked; next day 10:00–21:00 PKT winter first event per side: candle trades beyond CBDR and closes back inside = fade opposite; body close beyond = breakout continuation. First event only.
- SL logic: Sweep: beyond extreme since midnight; breakout: beyond signal candle opposite end; min 0.5×ATR; $25 sizing.
- TP / RR: 2R fixed.
- Session (PKT): 10:00–21:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Central Bank Dealers Range (CBDR)](https://tradersmove.com/en/glossary/cbdr)

### GS-041 NWOG Reaction — Weekend Gap CE Retest
- Instrument: Both
- Timeframe: H1 gap, M15 entry
- Entry trigger: Mark NWOG Friday close→Sunday open box + CE midpoint, keep 4–5 weeks. Bullish bias + price above gap: pullback into NWOG, M15 MSS up inside gap; enter FVG retrace. Gap alone is level/target, never blind entry.
- SL logic: Beyond NWOG far edge only if gap narrow; wide gap use quarter/CE stop beyond MSS swing; $25 sizing.
- TP / RR: Prior high liquidity / 2R band.
- Session (PKT): London/NY 12:00–22:00 winter, Mon–Wed preferred. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [NWOG and NDOG: ICT Opening Gaps, Times and Fill Data | Mentova](https://mentovahq.com/learn/nwog-and-ndog)

### GS-042 NDOG Ladder — NY AM Gap Reaction
- Instrument: Gold
- Timeframe: M15 gaps, M5 entry
- Entry trigger: Keep ≥4 NDOGs (17:00–18:00 NY daily pause) annotated; bullish bias with NDOGs below price: NY AM price reaches NDOG 17:00–20:00 PKT, M5 MSS + FVG; enter retrace. Mirror bearish.
- SL logic: Beyond NDOG far side (narrow) or MSS swing (wide); $25 sizing.
- TP / RR: Next NDOG / session liquidity, 2R band.
- Session (PKT): NY AM 17:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [ICT NDOG & NWOG Levels — 2024 Mentorship Lecture 3](https://www.ictkillzone.com/ict-2024-mentorship-lecture-3)

### GS-043 Midnight Open Reclaim (Mechanical PO3)
- Instrument: Gold
- Timeframe: M15/H1
- Entry trigger: Mark NY midnight open (10:00 PKT winter). Price goes ≥1 ATR below it, then 12:00–21:00 PKT candle closes back above; buy next open, one/day. Mirror short. Bias filter: only with H4 bias direction.
- SL logic: Day low/high extreme, min 0.5 ATR, skip if >5 ATR away; $25 sizing.
- TP / RR: 2R fixed.
- Session (PKT): Trigger 12:00–21:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Power of three (AMD)](https://www.tradetrackz.com/blog/strategies/ict-power-of-3-strategy)

### GS-044 Daily Bias Draw — PDH/PDL Continuation Pullback
- Instrument: Both
- Timeframe: D1 bias, H1/M15 entry
- Entry trigger: Last daily candle closed beyond prior day high (bullish bias, draw = PDH/EQH above); intraday pullback into H1 discount FVG/OB without taking PDL, M15 MSS up; enter retrace toward draw. Daily close inside prior range = no bias, stand aside.
- SL logic: Below pullback sweep low; $25 sizing.
- TP / RR: Draw liquidity if 1.8–2.3R else 2R.
- Session (PKT): London/NY 12:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [How to Trade Gold (XAU/USD) With ICT | LiquidityScan](https://www.liquidityscan.io/blog/how-to-trade-gold-xauusd-with-ict-concepts)

### GS-045 London Close Reversal — Profit-Taking Pullback
- Instrument: Gold
- Timeframe: M15
- Entry trigger: London delivered directional move to session/PD liquidity by 20:00 PKT; London close 20:00–22:00 sweep of London extreme + MSS opposite (European profit-taking); enter FVG retrace counter to London leg, only if HTF array at extreme.
- SL logic: Beyond London extreme sweep wick; $25 sizing.
- TP / RR: London range EQ / NY AM FVG, 1:1.8–2R.
- Session (PKT): 20:00–22:00 winter (19:00–21:00 summer). Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [ICT Killzones, Premium/Discount and OTE Explained](https://iqtrend.com/blog/ict-killzones/)

### GS-046 NY AM Reversal of London Move
- Instrument: Both
- Timeframe: M15 London range, M5 entry
- Entry trigger: London trends one way; NY AM 17:00–20:00 PKT sweeps London high/low (news 18:30 PKT often catalyst — wait first spike), MSS opposite + displacement FVG; enter retrace. Continuation alternative is GS-004, this is reversal-only after London extreme taken.
- SL logic: Beyond NY sweep extreme; $25 sizing; avoid entry 15 min before red-folder release.
- TP / RR: London EQ then opposite London edge, cap 2.3R.
- Session (PKT): 17:00–20:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [ICT Killzones and Forex Sessions (with Pakistan Time)](https://qaziforextips.com/smc-sessions-killzones-en.html)

### GS-047 Silver COMEX Open Sweep — MSS + FVG
- Instrument: Silver
- Timeframe: H4/H1 bias, M5 entry
- Entry trigger: COMEX open 18:20 PKT winter (08:20 ET) burst: sweep PD/session/EQH-EQL pool, displacement MSS, FVG; enter FVG return. Treat open burst as setup window, never chase first spike.
- SL logic: Beyond structure sweep extreme + silver spread buffer; $25 sizing (5000 oz formula).
- TP / RR: Next key level (Asian opposite / PD level), 2R band.
- Session (PKT): Overlap 18:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [How to Day Trade Silver Like a Pro: Smart Money Tactics for XAG/USD](https://acy.com/tr/market-news/education/how-to-day-trade-silver-j-o-20251023-145330/)

### GS-048 Silver Gold-Confirmed H4 Trend Continuation
- Instrument: Silver
- Timeframe: D1/H4 both metals, H1 entry
- Entry trigger: Gold D1 trend direction first; silver D1/H4 structure agrees; silver H4 pullback to swing zone (zone not line) in discount/premium, H1 MSS + FVG in trend direction; enter retrace. Gold disagrees = no silver trade.
- SL logic: Wide volatility-scaled stop beyond H4 swing zone; smaller size to keep $25; skip if min lot over-risks.
- TP / RR: Prior H4 swing liquidity, 1:2 band; intraday close-out applies.
- Session (PKT): London + overlap 12:00–22:00 winter only. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [The Best Trading Strategy for Silver (XAG/USD)](https://www.traderindicators.net/learn/best-strategy/best-strategy-for-silver)

### GS-049 Pin Bar Rejection at PDH/PDL or Round Number
- Instrument: Both
- Timeframe: H1 pin, M15 confirmation
- Entry trigger: H1 pin bar wick ≥2× body, body in outer third, wick probes PDH/PDL/round number ($50 gold increments, $1 silver) and closes back inside; enter stop-order beyond pin body extreme in rejection direction, only with H4 bias alignment. Mid-range pin = ignore.
- SL logic: Beyond pin wick extreme; $25 sizing.
- TP / RR: Nearest swing liquidity / 2R band.
- Session (PKT): London/NY 12:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Key Candlestick Patterns · AK Order Flow](https://akorderflow.com/courses/price-action/candlestick-patterns/)

### GS-050 Inside-Bar Compression Break at Session Edge
- Instrument: Both
- Timeframe: H1 mother bar, M15 entry
- Entry trigger: Inside bar (high/low within mother bar) forms at Asian range edge / H4 OB in trend direction after displacement leg; break of mother bar high (uptrend) / low (downtrend) with body close = continuation entry on M15 retest of mother edge.
- SL logic: Opposite side of mother bar; $25 sizing.
- TP / RR: Measured mother-bar height projection / session liquidity, 1:2 band.
- Session (PKT): London/NY 12:00–22:00 winter. Halal: flat by 02:45, no entries 02:30–03:15.
- Source: [Price Action Trading for Gold: Pin Bars, Engulfing Candles & the 4H Pullback Plan on XAUUSD](https://gold-trade-master-site-muhammad-hanif.vercel.app/price-action-trading-gold-guide.html)

## Gaps / honesty notes
- Reddit/Quora/Substack-specific gold SMC threads did not surface usable mechanical rules in search results; sources above are articles/blogs/Medium/TradingView/glossaries found via Google-style search. No source was fabricated; every URL copied verbatim from search results.
- Several sources publish backtests showing ICT/SMC rules near-random after costs (Silver Bullet, Judas, turtle soup, CISD, CBDR, NWOG). These setups are hypotheses to test under $25 risk / 1:2 RR, not proven edges.
- Silver-specific SMC literature is thin vs gold; silver setups GS-033/047/048 are silver-native, others marked Both use gold rules with wider silver buffers — validate spread/contract size on cTrader before trading silver.


---
<!-- setups-part2-indicators.md: 50 setups -->
# Gold + Silver Setups Part 2 of 4 — GS-051 to GS-100
## Category: INDICATOR / TECHNICAL systems

Research date: 2026-12-27. Every setup cites a real source found via web search (title + verbatim URL). Parameters are the source's where given; adaptations for Muhammad's constraints are flagged as such.

**Universal constraints applied to every setup below:**
- **Risk:** $25 fixed risk per trade. cTrader volume = 2500 / SL distance in $; GOLD round DOWN nearest 100 min 100; SILVER step 5000 round DOWN nearest 5000 min 5000, never non-multiple of 5000.
- **RR:** TP set at 1.8R–2.3R (default 2.0R) unless the source's structural target is nearer — then only take it if that target is still ≥1.8R, otherwise skip.
- **Halal / session rule:** all positions closed by **02:45 PKT**, no new entries **02:30–03:15 PKT**. No overnight holding — daily/H4 source systems are traded intraday only (signal from HTF, entry/exit same day, flat by 02:45 PKT). Session times are PKT approximations (London ≈13:00–21:30, New York ≈18:30–02:00 in winter; shift ~1h earlier in summer DST).
- **Costs:** gold/silver spreads widen at rollover and news; skip entries if spread >10% of SL distance (silver especially — see GS-056).
- Backtest claims in sources are the authors', not verified here; several sources honestly report negative results after costs — noted where relevant. These are candidates to test, not proven edges.

---

### GS-051 EMA 20/50 Crossover (closed-bar)
- Instrument: Both
- Timeframe: H1 (source also suggests M15/H4 backtest)
- Entry trigger: EMA(20) crosses above EMA(50) on a closed bar → long next bar; cross below → short. One position at a time; opposite cross exits if TP/SL not hit.
- SL logic: Source default 300 points (= $3.00 on 2-decimal gold) is too tight for current gold volatility — use 1.5×ATR(14) instead (adaptation); size so SL = $25.
- TP / RR: Source 600 points = 2× SL → keep 2.0R.
- Session: London+NY 13:00–01:00 PKT; close all by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Moving Average Crossover EA Gold](https://www.mql5.com/en/code/79234)

### GS-052 EMA 9/21 Cross + EMA 200 Trend Filter
- Instrument: Gold
- Timeframe: M15–H1
- Entry trigger: EMA(9) crosses above EMA(21) AND close > EMA(200) → long; EMA(9) crosses below EMA(21) AND close < EMA(200) → short (source is long-only by default; enable shorts only below EMA200).
- SL logic: 1.5×ATR(14) from entry (source default SL multiplier); size to $25 risk.
- TP / RR: Source TP multiplier 2.5×ATR → RR ≈1:1.67, below target band; use 3.0×ATR for 2.0R (adaptation).
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Gold GC/XAUUSD Strategy [trugurpala]](https://forexr.com/pine-scripts/gold-gc-xauusd-strategy-trugurpala-trugurpala)

### GS-053 EMA Perfect Order (20/50/200) Pullback
- Instrument: Gold
- Timeframe: M15
- Entry trigger: EMA20 > EMA50 > EMA200 for 2 consecutive closed bars; prior bar's low dips to/below EMA20 while closing above EMA50; signal bar closes bullish above EMA20 → long next open. Mirror for shorts.
- SL logic: Just beyond EMA50 (source: 1 tick past EMA50); if that distance is <0.5×ATR(14) skip (too tight); size to $25.
- TP / RR: Source leaves TP uncapped until EMA20/50 reverse-cross (14–25% win rate, trend payoff); cap at 2.2R for intraday/halal adaptation, or exit on reverse cross, whichever first.
- Session: London 13:00–21:30 PKT preferred (source's most balanced config was London + H1 filter); flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [EMA Perfect Order (20/50/200) Pullback Strategy on Gold (XAU/USD): 3-Year Real-Tick Backtest](https://fxtoolstudio.com/en/tests/ema-po-26/)

### GS-054 20 EMA Pullback in 20/50 Trend
- Instrument: Both
- Timeframe: M5–M15
- Entry trigger: EMA20 above EMA50 and rising; a candle dips to EMA20; one of next 3 candles closes back above EMA20 → long next open. Cancel if a candle closes below EMA50 first. Mirror for shorts.
- SL logic: Lowest low of the dip (source); size to $25. Note source test: ~33% win rate, negative after costs on M5 — prefer M15 and London/NY only.
- TP / RR: 2.0R (source target).
- Session: London+NY overlap 18:30–23:00 PKT best; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [20 EMA pullback on gold, 2021 to 2026: 18,744 trades tested](https://wicko.ai/strategies/ema-20-pullback/)

### GS-055 Golden Cross / Death Cross Regime + Intraday Pullback
- Instrument: Both
- Timeframe: D1 regime, H1 entry
- Entry trigger: SMA50 crosses above SMA200 on D1 = golden-cross regime → longs only; intraday entry on H1 pullback to EMA20 closing back above it. SMA50 below SMA200 = death-cross regime → shorts only, mirror entry. Do NOT enter on the cross itself (lagging, per source).
- SL logic: Below H1 pullback low / 1.5×ATR(14) H1, whichever wider; size to $25.
- TP / RR: 2.0R.
- Session: Entry London/NY 13:00–01:00 PKT; regime read once daily; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Golden Cross: Live 50/200 Moving Average Status and Alerts](https://marketpricealerts.com/golden-cross/)

### GS-056 Silver Gold-Filtered EMA 9/21 Pullback (silver-specific)
- Instrument: Silver
- Timeframe: M5 entry, D1 bias, M15 ATR
- Entry trigger: Gold M5 EMA9 > EMA21 (correlation filter) AND silver above daily EMA50 AND silver M5 EMA9 > EMA21; silver pulls back into 9–21 EMA zone (not >$0.40 extended from EMA21); M5 candle closes back up from inside zone with RSI(14) 40–65 → long. Mirror for shorts (RSI 35–60).
- SL logic: $0.40 beyond pullback extreme; if M15 ATR(14) > $0.50 widen to 1×ATR or skip (source). Size to $25 — silver spread ≈$0.20+costs per source, so skip if spread >10% of SL.
- TP / RR: Source targets $0.60–$1.00; require ≥1.8R (e.g. $0.40 SL → ≥$0.72 TP), prefer $1.00.
- Session: London–NY overlap only, 18:30–23:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Silver Scalping Strategy: XAGUSD M5 Rules](https://bridge.nexusverse.space/blog/silver-scalping-strategy)

### GS-057 RSI 50 Momentum Cross + EMA 200 Filter
- Instrument: Both
- Timeframe: M15 (source best) / H1
- Entry trigger: RSI(14) crosses above 50 with price above EMA200 → long; RSI crosses below 50 with price below EMA200 → short. (Source: classic 70/30 reversion lost in 22/24 gold tests; RSI-as-momentum did better.)
- SL logic: 1.5×ATR(14); size to $25.
- TP / RR: 2.0R, or exit on opposite RSI-50 cross if sooner after +1R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Best RSI Settings for Gold (XAUUSD): 84 Backtests](https://auspexdesk.com/blog/best-rsi-settings-for-gold)

### GS-058 RSI 9 Recovery Pullback at Support (EMA 50 trend)
- Instrument: Gold
- Timeframe: H1/H4 trend, M15 entry
- Entry trigger: Uptrend (HH/HL, price above EMA50); pullback to marked support; RSI(9) recovers from low reading (e.g. 32 rising toward 45) while RSI(14) holds 40–50; bullish confirmation candle breaks its high → long. Mirror at resistance.
- SL logic: Below swing low (source); size to $25. Skip if SL >2×ATR(14) (too far).
- TP / RR: 2.0R or prior swing high if ≥1.8R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Best RSI Settings for Gold Trading: 7, 9 or 14?](https://pipstonecapital.com/blogs/rsi-strategy-for-gold-trading)

### GS-059 RSI Divergence H4 Filtered (70/30 cross-back + structure break)
- Instrument: Both
- Timeframe: H4 signal, H1/M15 execution (intraday adaptation)
- Entry trigger: Regular divergence on H4+ only (price HH, RSI14 LH = bearish; price LL, RSI14 HL = bullish) AND RSI crosses back through 70 (shorts) / 30 (longs) AND price breaks last swing trendline or closes beyond short-term MA → enter on confirmation close. Never fade a vertical/news leg.
- SL logic: Beyond divergence extreme + 0.5×H1 ATR(14) (source); size to $25 (source risks less on divergence — keep $25 cap, do not exceed).
- TP / RR: 2.0–2.3R (source avg win 2.4R in author's log).
- Session: Signal can form anytime; execute London/NY 13:00–01:00 PKT only; flat by 02:45 PKT, no entries 02:30–03:15 PKT — if H4 setup completes late, skip rather than hold overnight.
- Source: [Gold RSI Divergence Setup Guide](https://darkwolfmt5.com/blog/gold-rsi-divergence-setup-guide.html)

### GS-060 Connors RSI(2) Dip-Buy in Uptrend
- Instrument: Both
- Timeframe: D1 signal adapted to H4/H1 intraday, or D1 signal with same-day entry
- Entry trigger: Close above SMA200 and RSI(2) drops under 10 → long next open; close below SMA200 and RSI(2) rises over 90 → short. (Classic Connors: no stop, exit past SMA5 — adapted below.)
- SL logic: 2×ATR(14) (test adaptation in source); size to $25. Note: source M5 test negative after costs; daily version marginal — use H1+ only.
- TP / RR: 2.0R, or exit on close back past SMA5 / RSI(2) >70 for longs if that reaches ≥1.8R first.
- Session: Enter London open 13:00–16:00 PKT after signal; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Connors RSI-2 on gold, 2021 to 2026: 16,158 trades](https://wicko.ai/strategies/rsi-2-connors/)

### GS-061 MACD Zero-Line Cross
- Instrument: Both
- Timeframe: M15/H1
- Entry trigger: MACD(12,26,9) line crosses above zero → long; crosses below zero → short. (= EMA12/26 cross; source: zero-line beat signal-line cross on gold, made money 6/7 settings both years.)
- SL logic: 1.5×ATR(14); size to $25.
- TP / RR: 2.0R or opposite zero cross after +1R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Best MACD Settings for Gold (XAUUSD): 7 Settings Tested](https://auspexdesk.com/blog/best-macd-settings-for-gold)

### GS-062 MACD Signal Cross with Zero-Line Filter
- Instrument: Gold
- Timeframe: H1
- Entry trigger: MACD(12,26,9) signal-line cross up ONLY while MACD > 0 → long; cross down ONLY while MACD < 0 → short. Skip histogram extremes beyond ±2.5 on H1 (exhaustion, per source log).
- SL logic: 1.5×ATR(14) (H1 gold ATR often $8–14 per source — size down accordingly to $25; skip if min lot >$25 risk).
- TP / RR: 2.0R (source rebuilt system ~1.5:1 originally; raised to meet 1.8–2.3 band).
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Gold MACD Momentum Trading Strategy](https://darkwolfmt5.com/blog/gold-macd-momentum-trading-strategy.html)

### GS-063 MACD Pullback Below Zero Above EMA 200
- Instrument: Both
- Timeframe: H4/D1 context, H1 entry (source: daily)
- Entry trigger: Price above EMA200; MACD(12,26,9) dips below zero in pullback; MACD crosses back above signal line while still below zero → long. Mirror: below EMA200, MACD above zero, cross down → short.
- SL logic: Below lowest low of last 10 bars (source); size to $25; skip if SL >2.5×ATR(14).
- TP / RR: Source 1.5R — raise to 1.8–2.0R per mandate; if structure target <1.8R skip.
- Session: Execute London/NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [MACD EA MT4: Free 200 EMA Pullback Robot for Gold (.mq4)](https://charthabit.com/macd-ea-mt4/)

### GS-064 MACD Histogram Divergence (silver)
- Instrument: Silver (also Gold)
- Timeframe: H1/H4 signal, M15 execution
- Entry trigger: Price higher high + MACD histogram lower high, confirmed by histogram bar turning negative → short; price lower low + histogram higher low, histogram turns positive → long. Divergence at a marked level preferred.
- SL logic: Beyond divergence high/low (source); size to $25.
- TP / RR: Prior swing low/high (source) if ≥1.8R, else fixed 2.0R; trail after histogram crosses zero in favour.
- Session: London fix / NY overlap emphasis 18:30–23:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [SI MACD Histogram Divergence Backtest | Silver Futures](https://pinescriptforge.com/si/macd-histogram-divergence/backtest/conservative)

### GS-065 Bollinger + RSI Mean Reversion M15
- Instrument: Gold
- Timeframe: M15
- Entry trigger: Bar closes below lower Bollinger Band (20,2) AND RSI(14) < 30 → long at close; bar closes above upper band AND RSI > 70 → short. One trade at a time.
- SL logic: 1×ATR(14) from entry (source; 1–1.5 ATR both held up in its test); size to $25.
- TP / RR: Source exits at middle band (20 SMA) — take only if middle band is ≥1.8R away, else skip; hard cap 2.0R / 12h, and flat by 02:45 PKT regardless.
- Session: London+NY 13:00–01:00 PKT; no entries 02:30–03:15 PKT.
- Source: [Bollinger Bands and RSI System for MT4: 49 of 54 Settings Made Money on Gold M15](https://alanrossforex.com/bollinger-rsi-system-mt4/)

### GS-066 Bollinger Band Bounce (close back inside)
- Instrument: Both
- Timeframe: M5–M15
- Entry trigger: Candle closes below lower band (20,2), next candle closes back inside band still below middle → long next open; mirror at upper band. Only in ranging conditions (flat middle band); do not fade a band walk.
- SL logic: Outside candle's low/high (source); size to $25. Source M5 test negative after costs (typical stop $1.25, costs 0.51R) — use M15 and require SL ≥ $3 gold / ≥$0.30 silver so costs stay <10% of risk.
- TP / RR: 2.0R (source), near middle band.
- Session: Asia range / London 08:00–18:00 PKT ranging hours; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Bollinger bounce on gold, 2021 to 2026: 22,306 trades tested](https://wicko.ai/strategies/bollinger-band-bounce/)

### GS-067 Bollinger Squeeze Breakout
- Instrument: Both
- Timeframe: M15/H1
- Entry trigger: Bands (20,2) narrowest in several sessions (BandWidth at multi-session low); first close outside a band → enter in that direction next open. Direction unknown until break — never pre-position.
- SL logic: Other side of middle band, or just inside opposite band if squeeze very tight (source: often $5–10 on M15 gold); size to $25.
- TP / RR: 2.0R, or hold while closes stay along broken band; exit on close back through middle.
- Session: London open / NY open breakouts 13:00–15:00 and 18:30–21:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Bollinger Bands: Settings 20, 2 and How to Trade](https://www.wickspeak.com/indicators/bollinger-bands/)

### GS-068 Bollinger 3-Sigma Follow (momentum, not fade)
- Instrument: Gold
- Timeframe: H1
- Entry trigger: First H1 close outside 3-standard-deviation band (20-period) after a close inside → follow it (buy above upper, sell below lower) next open. Source: fading lost all 6 years; 3SD follow was the strong version.
- SL logic: Back inside the 2SD band / 1.5×ATR(14), whichever nearer but ≥1×ATR; size to $25.
- TP / RR: 2.0R intraday cap (source held 24h — adapted to flat-by-02:45 rule).
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Bollinger Bands on gold: does a close outside the band follow through or snap back? 2,591 signals tested](https://www.mql5.com/en/blogs/post/786676)

### GS-069 Silver Squeeze Exhaustion Reversal (BB + RSI 7)
- Instrument: Silver
- Timeframe: M1 entry / M5 context (use M5 entry adaptation for costs)
- Entry trigger: Sharp move closes outside upper Bollinger (20,2) with RSI(7) > 80, then rejection candle (pin/engulfing) closes back inside band → short on that close; mirror long: close below lower band, RSI(7) < 20, bullish rejection back inside. Do not buy/sell the breakout itself.
- SL logic: Just beyond rejection candle high/low (source); size to $25; skip if SL < $0.25 (spread eats it).
- TP / RR: Middle band (20 SMA) first target; take only if ≥1.8R, else 2.0R fixed toward opposite band.
- Session: London–NY overlap 18:30–23:00 PKT (source: silver best in overlap); flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [The "Silver Squeeze" Strategy: Master XAG/USD Scalping](https://forex-scalping.com/viewtopic.php?t=46&sid=b04651eca785ffb3892db77865f2435c&view=print)

### GS-070 VWAP Momentum Cross + Candle Confirmation
- Instrument: Gold
- Timeframe: M5
- Entry trigger: Price crosses and closes above session VWAP + Morning Star completes + volume rising into cross → long at confirmation close; cross/close below VWAP + bearish Pin Bar + rising volume → short.
- SL logic: 1.5×ATR(14); size to $25.
- TP / RR: Minimum 2.0R, or exit on cross back through VWAP after +1R.
- Session: NY session 18:30–01:00 PKT (news/trend days); flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [XAUUSD VWAP Intraday Momentum Strategy](https://arconomy.app/blog/2026-06-14-promo-quot100x2es24quot-perderse-esta-ruptura-les-cost-miles)

### GS-071 VWAP Pullback on Trend Day (NY session)
- Instrument: Gold
- Timeframe: M5, daily-reset VWAP
- Entry trigger: Trend day only: price one side of VWAP ≥45 min from 17:30 PKT (12:30 UTC) and ≥1.5×M5 ATR away; pullback touches/pierces VWAP ≤$1; M5 candle closes back above VWAP; enter on break of that candle's high. Mirror for shorts. First/second pullback only, never third.
- SL logic: Under pullback low + $1 buffer (source; normal $4–8); size to $25.
- TP / RR: Session high/low first; require ≥1.8R, else 2.0R fixed; runner exit on M15 close through VWAP.
- Session: NY 17:30–21:30 PKT (12:30–16:30 UTC per source); flat by 02:45 PKT, no entries 02:30–03:15 PKT; no entries 20 min before major US data.
- Source: [VWAP Pullback on XAU/USD: trading gold off the value zone in the New York session](https://fxscalpers.net/vwap-pullback-xauusd/)

### GS-072 Anchored VWAP Swing Retest-Reject
- Instrument: Both
- Timeframe: H1 anchor, M5/M15 execution
- Entry trigger: Anchor VWAP to decisive impulse swing high (for shorts) / swing low (longs), or weekly/monthly open, or London/NY cash open; price retests AVWAP, pokes through, closes back on trend side with pin/engulfing → enter on that close. Double-anchor confluence (weekly open + swing AVWAP intersecting) is the high-grade version.
- SL logic: Beyond retest wick / 2–3 points past anchor zone (source), widened to ≥0.75×ATR(14) for gold; size to $25.
- TP / RR: Opposing ±1σ/±2σ AVWAP band if ≥1.8R, else 2.0R fixed.
- Session: London/NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Institutional Anchored VWAP Playbook: Pinpoint Confluence & Volatility Extremes on MT4 & MT5](https://www.mql5.com/en/blogs/post/777920)

### GS-073 Weekly Anchored VWAP + EMA50 + Stochastic RSI Pullback
- Instrument: Both (source trades gold and silver)
- Timeframe: H1
- Entry trigger: Two AVWAPs anchored to prior week's high and low bars; EMA50 crosses above upper AVWAP = long regime; enter on first Stochastic RSI pullback trigger only (B1: %K crosses back below 80; or B2 dip-buy: %K crosses up through 20–25), within 25–50 bars of EMA cross, one shot per move. Cancel if any bar closes back through VWAP. Mirror below lower AVWAP.
- SL logic: 1.5×ATR(14) default (source range 1.5–3×); size to $25.
- TP / RR: 2.0R default (source 1.5–3.5R per asset).
- Session: London+NY 13:00–01:00 PKT; skip NY open first 30 min per source time filter option; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [GitHub - ibrahaimbadri/htf-avwap: Weekly anchored-VWAP trend-pullback strategy](https://github.com/ibrahaimbadri/htf-avwap)

### GS-074 Ichimoku Kumo (Cloud) Breakout
- Instrument: Both
- Timeframe: M15/H1 (source tested M5)
- Entry trigger: Ichimoku 9/26/52; candle closes above cloud top after closing at/below it, Tenkan > Kijun, Chikou confirming (close > close 26 bars ago) → long next open; mirror below cloud.
- SL logic: At Kijun-sen (source); size to $25; skip if Kijun distance <0.5×ATR(14).
- TP / RR: 2.0R (source).
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Ichimoku cloud on gold, 2021 to 2026: 9,766 trades tested](https://wicko.ai/strategies/ichimoku-cloud/)

### GS-075 Ichimoku Tenkan/Kijun Strong Cross (cloud-filtered)
- Instrument: Both
- Timeframe: H1
- Entry trigger: Tenkan(9) crosses above Kijun(26) while price is above the cloud → long next open; Tenkan crosses below Kijun while price below cloud → short. Crosses inside/against cloud are skipped (source: cloud filter raised profit factor 1.08→1.20).
- SL logic: Below Kijun / opposite cloud edge, capped at 2×ATR(14); size to $25.
- TP / RR: 2.0R intraday (source held 24h — adapted).
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Ichimoku on gold: do cloud-filtered Tenkan/Kijun crosses beat random entries? 1,764 signals tested](https://www.mql5.com/en/blogs/post/786476)

### GS-076 Ichimoku Kijun / Cloud-Top Pullback (trend filter)
- Instrument: Both
- Timeframe: H4 trend, H1 entry
- Entry trigger: Price above H4 cloud (buys only) / below (sells only); pullback to Kijun-sen(26) or cloud top on H1; bullish candle closes back above Kijun → long. Inside cloud = stand aside.
- SL logic: Beyond cloud opposite edge / structure (source: stop past cloud); size to $25; skip if SL >2×ATR(14) H1.
- TP / RR: 2.0R (source example $16 risk / $32 reward).
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Ichimoku cloud on gold: a simple guide for beginners](https://tristan.trading/guides/ichimoku-cloud-gold/)

### GS-077 ADX(7) DI Cross with ADX > 25 (fast ADX)
- Instrument: Both
- Timeframe: H1
- Entry trigger: +DI crosses above −DI while ADX(7) > 25 → long; −DI crosses above +DI while ADX(7) > 25 → short; exit on opposite DI cross. (Source: ADX14>25 filter hurt gold; fast ADX7>25 was best hourly setting, positive both years.)
- SL logic: 1.5×ATR(14); size to $25.
- TP / RR: 2.0R or opposite DI cross after +1R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [ADX Indicator for Gold: Settings and the 25 Filter Tested](https://www.xauusdglobal.com/blog/adx-indicator-gold/)

### GS-078 ADX Regime Switch — Range Reversion When ADX < 20
- Instrument: Both
- Timeframe: M15/H1
- Entry trigger: ADX(14) < 20 = range regime → only mean-reversion: buy Bollinger lower-band rejection / VWAP reversion at range low; ADX > 25 rising = trend regime → no fades, trend pullbacks only (GS-054); ADX 20–25 = no trades.
- SL logic: Beyond range low/high; size to $25.
- TP / RR: Range middle/opposite edge if ≥1.8R, else 2.0R fixed / skip.
- Session: Asia–London range hours 08:00–18:00 PKT for reversion leg; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [ADX Indicator Explained: Trend Strength Made Simple](https://www.moneyplanit.co.uk/strategies/adx-trend-filter)

### GS-079 Supertrend (10,3) Flip + EMA 200 Filter
- Instrument: Both
- Timeframe: M15 (source best) / H1
- Entry trigger: Supertrend ATR(10) factor 3 flips bullish on closed candle AND price above EMA200 → long next open; flip bearish AND below EMA200 → short. Flip against filter = exit/flat, no counter trade.
- SL logic: On Supertrend line of last closed candle (source: capped worst loss); size to $25; skip if line >2.5×ATR away.
- TP / RR: 2.0R, or opposite flip after +1R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [SuperTrend Indicator on Gold (XAUUSD): Best Settings Tested](https://auspexdesk.com/blog/supertrend-indicator-gold)

### GS-080 Parabolic SAR Slow (0.01/0.1) H1 Flip + EMA 200
- Instrument: Gold
- Timeframe: H1 (source: M5 SAR lost after costs; H1 settings positive both years, slow 0.01/0.1 most)
- Entry trigger: SAR dots flip below price AND close above EMA200 → long next open; dots flip above price AND close below EMA200 → short. Not always-in — flat when filter disagrees.
- SL logic: At SAR dot / prior extreme; size to $25.
- TP / RR: 2.0R or SAR flip back after +1R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Parabolic SAR for Gold: 4 Settings Backtested on XAUUSD](https://www.xauusdglobal.com/blog/parabolic-sar-gold/)

### GS-081 Stochastic Range Reversal (14,3,3)
- Instrument: Both
- Timeframe: M15/H1, ranging market only
- Entry trigger: At marked range resistance, Stochastic(14,3,3) %K crosses below %D above 80 → short; at range support, %K crosses above %D below 20 → long. Crosses near 50 ignored; in trend, extremes are strength — do not fade.
- SL logic: Beyond range edge / structure; size to $25.
- TP / RR: Range middle/opposite edge if ≥1.8R, else 2.0R.
- Session: Asia–London 08:00–18:00 PKT range hours; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Stochastic oscillator on gold: settings and signals](https://tristan.trading/guides/stochastic-oscillator-gold/)

### GS-082 Stochastic Trend Pullback Re-Entry (9,3,3 scalping)
- Instrument: Gold
- Timeframe: M5 entry, M15 trend context
- Entry trigger: M15 uptrend; Stochastic(9,3,3) dips below 20 on pullback then %K crosses back above %D / turns up as price resumes trend → long; downtrend mirror: rise above 80 then turn down → short. Midline >50 bullish bias, <50 bearish.
- SL logic: Below pullback low, ≥0.75×ATR(14) M5; size to $25.
- TP / RR: 1.8–2.0R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Stochastic Oscillator: How to Use It for Gold Scalping (XAU/USD)](https://fxsms.io/stochastic-oscillator-how-to-use-it-for-gold-scalping/)

### GS-083 CCI +100 Trend Break-and-Hold
- Instrument: Both
- Timeframe: H1
- Entry trigger: CCI(20) crosses above +100 and holds above +100 for 3+ bars AND price closes above MA200 → long; CCI crosses below −100, holds 3 bars, price below MA200 → short. (Above +100 = strength, not automatic sell.)
- SL logic: Below last swing low / 1.5×ATR(14); size to $25.
- TP / RR: 2.0R, or exit when CCI falls back below +100 (long) after +1R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [CCI Trading Strategy 2026: Complete Commodity Channel Index Guide for CFD Traders](https://marketcfd.com/posts/cci-indicator-trading-strategy-2026/)

### GS-084 CCI Zero-Line Pullback Confirmation
- Instrument: Both
- Timeframe: M15/H1
- Entry trigger: Established uptrend (CCI previously >+100); CCI(20) pulls back toward 0, finds support near zero and turns back up (crosses up through 0 / rising bar) → long second entry; downtrend mirror at zero resistance → short. Extreme ±200 divergence is warning only, not this entry.
- SL logic: Below pullback swing low; size to $25.
- TP / RR: 2.0R or retest of trend high if ≥1.8R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Break the Overbought & Oversold Myth! Practical CCI Guide](https://www.bitget.com/academy/cci-commodity-channel-index-guide)

### GS-085 Donchian 20-Bar Turtle Breakout (intraday)
- Instrument: Both
- Timeframe: H1 (source tested M5; H1 adaptation for costs)
- Entry trigger: Fresh close above highest high of previous 20 bars → long next open; fresh close below lowest low of previous 20 → short. Only first break counts; if prior bar already closed outside, no new trade.
- SL logic: 2N where N = ATR(20) (Turtle stop, source); size to $25 — if 2N is huge, size shrinks; skip if min lot risks >$25.
- TP / RR: 2.0R (source test target) or 10-bar opposite break after +1R.
- Session: London/NY breakout hours 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Donchian breakout on gold: 28,944 trades, 2021 to 2026](https://wicko.ai/strategies/donchian-breakout/)

### GS-086 Donchian 55/20 Turtle System 2 (slow breakout)
- Instrument: Both
- Timeframe: H4 signal, intraday execution only
- Entry trigger: Break above 55-bar high → long; break below 55-bar low → short; classic exit 20-bar opposite break. Take only if break occurs London/NY with enough session left to reach 1.8R before 02:45 PKT — otherwise record signal, no trade (halal adaptation; original is multi-day).
- SL logic: 2N, N = ATR(20) on signal TF; size to $25.
- TP / RR: 2.0–2.3R intraday cap.
- Session: Entry 13:00–22:00 PKT only; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Turtle Trading Strategy: Donchian Breakout Rules](https://www.moneyplanit.co.uk/strategies/donchian-turtle)

### GS-087 Keltner Channel Breakout (EMA20 + 1.5×ATR)
- Instrument: Both
- Timeframe: H1
- Entry trigger: Close above upper Keltner band (EMA20 + 1.5×ATR(10)) → long; close below lower band → short; exit on close back through middle EMA20. (Source test: 1.5× setting positive both years on H1; default 2× weaker; M5 lost.)
- SL logic: Middle EMA20 or 1.5×ATR(14), whichever nearer but ≥1×ATR; size to $25.
- TP / RR: 2.0R or middle-band close after +1R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Keltner Channels for Gold Trading: Settings Tested, the Squeeze & the Breakout Rule on XAUUSD](https://gold-trade-master-site-muhammad-hanif.vercel.app/keltner-channels-gold-trading-guide.html)

### GS-088 TTM Squeeze Fire (Bollinger inside Keltner)
- Instrument: Both
- Timeframe: H1 (source daily/H1 tests)
- Entry trigger: Squeeze ON = Bollinger(20,2) inside Keltner(20, 1.5×ATR20) for several bars; squeeze fires (bands exit channel) with momentum histogram above zero → long next open; below zero → short. Longer squeeze = higher grade; one-bar flicker skipped.
- SL logic: Opposite side of squeeze box / 1.5×ATR(14) (original Carter rules have no SL — added); size to $25.
- TP / RR: 2.0R, or exit after 2 bars fading momentum if ≥1.8R reached; flat by 02:45 PKT regardless.
- Session: London/NY 13:00–01:00 PKT; no entries 02:30–03:15 PKT.
- Source: [TTM Squeeze Strategy: Rules, Settings and a 21-Year Test](https://tradebotscore.com/strategies/squeeze-strategy/)

### GS-089 Williams %R Trend Timing (−80 turn in uptrend)
- Instrument: Both
- Timeframe: M15/H1
- Entry trigger: Uptrend (price above EMA200, HH/HL): ignore overbought; wait %R(14) below −80 on pullback, buy when %R crosses back up through −80 at support; downtrend mirror: %R above −20, sell cross back down through −20.
- SL logic: Below pullback low; size to $25.
- TP / RR: 2.0R or %R reaching −20 (long) if ≥1.8R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Williams %R Indicator for Gold (XAUUSD): Settings and Use](https://www.xauusdglobal.com/blog/williams-r-indicator-gold/)

### GS-090 Hull Moving Average Turn (HMA20 + HMA50 rising)
- Instrument: Gold
- Timeframe: H1/H4 intraday adaptation (source daily)
- Entry trigger: HMA(20) turns up (rises after a bar it didn't) while HMA(50) is rising → long; HMA(20) turns down while HMA(50) falling → short. Trade turning points, not price crossovers (Hull's instruction).
- SL logic: 1.5×ATR(14) beyond signal candle; size to $25.
- TP / RR: 2.0R or HMA20 opposite turn after +1R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Trading gold with the Hull moving average](https://tradermarkus.com/setup-lab/hull-moving-average-gold/)

### GS-091 OBV Accumulation Breakout
- Instrument: Both (tick volume caveat on CFD)
- Timeframe: H1
- Entry trigger: Price flat in range while OBV climbs (accumulation); price closes above range high with OBV at/near new high → long on close; mirror: OBV falling in range, close below range low with OBV new low → short. Divergence alone without price break = no trade.
- SL logic: Below range middle / breakout candle low (source: often $10–20 H1 gold — size down to $25, skip if min lot too big).
- TP / RR: Range height projection if ≥1.8R, else 2.0R; exit early if OBV turns sharply against.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [On-Balance Volume (OBV) Indicator Explained](https://www.wickspeak.com/indicators/on-balance-volume/)

### GS-092 Money Flow Index 80/20 Turn at Support/Resistance
- Instrument: Both (tick-volume trap: prefer COMEX GC/SI volume context)
- Timeframe: H1
- Entry trigger: At known support, MFI(14) drops below 20 then crosses back above 20 AND candle closes above previous candle high → long; at resistance, MFI above 80 crosses back below 80 with close below prior low → short.
- SL logic: Below swing low (source: often $10–20 H1 gold); size to $25.
- TP / RR: Range middle or 2.0R; exit early if MFI turns back before 50 after +1R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Money Flow Index (MFI): Settings and Levels](https://www.wickspeak.com/indicators/money-flow-index/)

### GS-093 Aroon Oscillator ±50 / 70-30 Trend Pullback
- Instrument: Gold
- Timeframe: M5/M15 (source test) — use M15
- Entry trigger: Aroon(25) Up ≥70 and Down ≤30 = strong uptrend → buy first pullback candle closing back up; Down ≥70 / Up ≤30 = strong downtrend → sell rally. Oscillator (Up−Down) crossing +50/−50 is the tested trigger variant. Both lines <50 = consolidation, no trend trades.
- SL logic: 1.5×ATR (source exit framework: stop 1.5 ATR, target 3 ATR); size to $25.
- TP / RR: 2.0R (within source 3 ATR target if SL=1.5 ATR → cap 2.0–2.3R).
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Aroon Indicator Tested](https://alanrossforex.com/aroon-indicator-tested/)

### GS-094 Williams Alligator + Fractal Break
- Instrument: Both
- Timeframe: H1
- Entry trigger: Alligator awake up (Lips 5/3 > Teeth 8/5 > Jaw 13/8, SMMA of median price) AND candle closes above most recent confirmed up-fractal and above Lips → long; mirror down. Tangled lines (sleeping) = no trade.
- SL logic: Below Jaw / Teeth trail (source exit: close below Teeth); initial SL capped 2×ATR(14); size to $25.
- TP / RR: 2.0R or Teeth-close exit after +1R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Williams Alligator Strategy for Gold (XAUUSD), Tested](https://www.xauusdglobal.com/blog/alligator-fractals-gold/)

### GS-095 Guppy GMMA Long-Group Pullback
- Instrument: Gold
- Timeframe: M15
- Entry trigger: GMMA short group EMA 3,5,8,10,12,15 above long group EMA 30,35,40,45,50,60; long group ordered (30 top, 60 bottom), evenly spread, sloping up; price pulls back to long group, bullish reversal candle → long. Mirror for shorts. Interwoven groups = sideways, skip. Not a crossover system.
- SL logic: Below reversal candle / below long group (EMA60); size to $25.
- TP / RR: 2.0R or prior swing high if ≥1.8R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [GMMA and candlesticks: Daryl Guppy's 12 EMA ribbon](https://hoangtrading.com/en/gmma-and-candlesticks/)

### GS-096 Elder Triple Screen (MACD tide + Stochastic wave + stop entry)
- Instrument: Both
- Timeframe: H4 tide / H1 wave / M15 trigger (intraday adaptation of W1/D1/H1)
- Entry trigger: Screen1 H4: EMA13 + MACD(12,26,9) histogram rising → longs only (falling → shorts only). Screen2 H1: Stochastic(5,3,3) oversold in uptrend (overbought in downtrend). Screen3: buy stop 1 tick above signal bar high (sell stop below low), trailing with price.
- SL logic: Behind two-bar low/high (source); size to $25.
- TP / RR: 2.0R.
- Session: Trigger London/NY 13:00–01:00 PKT; cancel unfilled stops by 02:30 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Triple Screen Trading System by Elder: Rules and Setup](https://roboforex.com/blog/education/triple-screen-trading-system-how-to/)

### GS-097 Stochastic RSI Pullback Timing in Trend
- Instrument: Both
- Timeframe: H1 trend, M15 timing
- Entry trigger: H1 price above EMA50 (long bias); M15 StochRSI(14,14,3,3) drops below 20 on pullback; buy when %K crosses above %D while still under 20 or both climb back through 20. Mirror shorts below EMA50, StochRSI above 80 cross down.
- SL logic: Below pullback low (source: often $5–8 M15 gold); size to $25.
- TP / RR: 1.8–2.0R or %K reaching 80 if ≥1.8R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [Stochastic RSI: Settings, Levels and Strategy](https://www.wickspeak.com/indicators/stochastic-rsi/)

### GS-098 Chandelier Exit Trend Ride (ATR trail entry system)
- Instrument: Both
- Timeframe: H4 trend, H1 entry
- Entry trigger: Enter gold/silver uptrend on usual signal (e.g. H1 close above EMA20 with EMA20>EMA50) — Chandelier is management, not finder (source). Long stop = highest high 22 bars − 3×ATR(22); short = lowest low + 3×ATR(22); intraday use 2–2.5 multiplier (source: default 3 too loose intraday).
- SL logic: Chandelier level, ratchet only in favour, never widen; initial distance sizes position to $25 — skip if initial Chandelier distance makes min lot >$25.
- TP / RR: No fixed target in source; cap 2.3R or Chandelier close-through, whichever first, flat by 02:45 PKT.
- Session: Entry London 13:00–21:30 PKT to allow ride; no entries 02:30–03:15 PKT.
- Source: [Chandelier Exit: ATR Trailing Stop Settings](https://www.wickspeak.com/indicators/chandelier-exit/)

### GS-099 RSI + Stochastic + MACD Triple Confluence (gold M15)
- Instrument: Gold
- Timeframe: M15
- Entry trigger: All three within 6 bars: Stochastic %K crosses above %D with both below 20, RSI(14) crosses above 50, MACD(12,26,9) crosses above signal → long at close of last signal. Mirror sell: Stoch cross down above 80, RSI below 50, MACD cross down. Opposite signal before set completes = cancel. (Source best gold M15 config: RSI14, Stoch 21,5,5, MACD 12,26,9, window 6.)
- SL logic: 1.5×ATR (source exit framework); size to $25.
- TP / RR: Source target 3 ATR = 2.0R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [RSI, Stochastic and MACD Settings for MT5](https://alanrossforex.com/rsi-stochastic-macd-settings-mt5/)

### GS-100 Multi-Indicator Composite (EMA + RSI + Bollinger + Supertrend + VWAP)
- Instrument: Gold (adaptable Silver with wider SL)
- Timeframe: H1/H4
- Entry trigger: ALL align long: EMA9 > EMA21, RSI(14) > 50 and < ~70, price closes above upper Bollinger(20,2) or above middle band with expanding width, Supertrend bullish (price above ATR line), price above VWAP → long next open. Mirror short: EMA9<EMA21, RSI<50, below lower/middle band expanding, Supertrend bearish, below VWAP.
- SL logic: 1.5×ATR(14) / below Supertrend line, wider of the two capped 2.5×ATR; size to $25.
- TP / RR: 2.0–2.3R.
- Session: London+NY 13:00–01:00 PKT; flat by 02:45 PKT, no entries 02:30–03:15 PKT.
- Source: [C3 AI Multi-Indicator Trend-Following Strategy for Gold (XAU/USD)](https://medium.com/@C3AGENT/c3-ai-multi-indicator-trend-following-strategy-for-gold-xau-usd-ff2c6a22be41)

---

## Coverage / gaps note
- Count: 50 setups, GS-051–GS-100, 50 distinct sources.
- Families: EMA/MA crosses & pullbacks (051–056, 090, 095), RSI (057–060), MACD (061–064), Bollinger (065–069), VWAP/AVWAP (070–073), Ichimoku (074–076), ADX (077–078), Supertrend/SAR (079–080), Stochastic/StochRSI (081–082, 097), CCI (083–084), Donchian (085–086), Keltner/TTM (087–088), Williams %R (089), OBV/MFI (091–092), Aroon (093), Alligator (094), Elder (096), Chandelier/ATR trail (098), composites (099–100).
- Silver-specific: GS-056, GS-064, GS-069; most others marked Both — silver needs wider SL / spread check (see universal constraints). Pure silver indicator literature is thin vs gold; no Reddit/Quora/Substack source with mechanical gold/silver indicator rules surfaced in search (Medium source used at GS-100); sources are mainly blogs, TradingView/MQL5, and backtest sites.
- Several sources report negative expectancy after costs for textbook versions (GS-054, 060, 066, 080 M5) — included with timeframe/cost adaptations flagged, as test candidates, not recommendations.


---
<!-- setups-part3-sessions.md: 50 setups -->
# Gold + Silver Setups Part 3 of 4 — GS-101 to GS-150
## Category: SESSION / BREAKOUT / RANGE / LEVELS

Research date: 2026-12-27. Every setup cites a real source found via web search (title + URL copied verbatim). Multiple setups share a source only where that source genuinely covers the variant. Rules below are mechanical adaptations for Muhammad's constraints, not guarantees; several sources themselves report weak/mixed backtests (noted where relevant).

**Universal constraints (apply to every setup below, repeated in Session line):**
- Halal rule: ALL positions closed by 02:45 PKT; NO new entries 02:30–03:15 PKT. Multi-day systems in sources (Donchian, ratio) are adapted to intraday-only: signal may be computed from daily data, but entry/exit same day, flat by 02:45 PKT.
- Risk sizing: $25 risk per trade (per basket for pairs). Ounces = 25 / SL distance in $/oz. Gold: 0.01 lot = 1 oz, so $1 move = $1 at 0.01 lot. Silver: 1 lot = 5,000 oz, 0.01 lot = 50 oz, so $0.10 move = $5 at 0.01 lot — silver lots must be far smaller than gold lots for equal $ risk. Skip trade if minimum lot already risks >$25.
- RR target 1:1.8–1:2.3 unless source target (e.g. VWAP anchor, gap fill, midpoint) is nearer — then only take it if that target still gives ≥1:1.8, otherwise skip. This filter overrides source RR.
- PKT times below are WINTER (Nov–mid-Mar). In US summer subtract 1 hour from London/NY PKT times. Asia range marking is observation only, not entry.
- Confirm gold/silver price on cTrader before entry; never trade from public feed alone. Skip if spread > 15% of SL distance.

---

### GS-101 Asia Range London Close-Confirmed Breakout
- Instrument: Gold
- Timeframe: M15
- Entry trigger: Mark Asia high/low 05:00–13:00 PKT (00:00–08:00 London winter). First M15 candle 13:00–18:00 PKT closing beyond Asia high (buy) or low (sell); enter next candle open. One trade/day. Source: London broke range 71.5% of days; classic version PF 2.08 in 2026, 0.81 in 2025 — regime-dependent.
- SL logic: Asia range midpoint (source: halved risk, better than opposite side); size ounces = 25 / SL $ distance.
- TP / RR: 2R (source middle-stop 2R variant); RR 1:2.
- Session (PKT): Entry 13:00–18:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Asian Range Breakout Strategy for Gold (XAUUSD), Tested](https://auspexdesk.com/blog/asian-range-breakout-strategy-gold)

### GS-102 Asia Range Pre-London OCO Straddle
- Instrument: Both
- Timeframe: M5 (range), pending orders
- Entry trigger: Mark Asia high/low to 12:30 PKT; place buy-stop $0.50 (gold) / $0.03 (silver) above high and sell-stop same buffer below low before London; first fill cancels other (OCO). Skip if range >1.6% or <0.30% of price (source filter).
- SL logic: Opposite side of range, capped at 0.6% of price; $25 sizing.
- TP / RR: 2R (source used 2.5R; capped to band 1:2, move SL to breakeven at 1R); RR 1:2.
- Session (PKT): Orders placed ~12:30, valid to 18:00; flat by 02:45, no entries 02:30–03:15.
- Source: [London Breakout on Gold: 3.7 Years of Backtests, What Works and What Does Not](https://www.mql5.com/en/blogs/post/777540)

### GS-103 Asia Breakout Pullback-to-Edge Retest
- Instrument: Gold
- Timeframe: M15
- Entry trigger: M15 close outside Asia range after London open, then limit order at broken edge; enter only on retest fill within 2 hours, not on initial break.
- SL logic: Wider of range midpoint or 1× M15 ATR beyond entry; $25 sizing.
- TP / RR: 1× Asia range height projected from edge, only if ≥1.8R else skip; RR 1:1.8–1:2.3.
- Session (PKT): 13:00–20:00 entry window; time-stop end of NY morning ~23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Gold Trading Strategy (XAU/USD) — Breakout & Pullback](https://www.tradingformula.com/strategies/gold-trading-strategy)

### GS-104 Asia Narrow-Range Trend-Filtered Breakout
- Instrument: Gold
- Timeframe: M5 entry, D1 SMA50 filter
- Entry trigger: Asia range (09:00–12:00 PKT approx. source 04:00–07:00 server) narrower than 0.5× daily ATR(14); first M5 close outside range; buys only if price above daily SMA50, sells only below.
- SL logic: 1.5× H1 ATR(50) (source; typically ~0.61% of price — if that forces <$25 min-lot breach, skip); $25 sizing.
- TP / RR: 2R fixed (source used distant ATR target/trailing; adapted); RR 1:2.
- Session (PKT): 12:00–17:00; flat by 02:45, no entries 02:30–03:15 (source held overnight — NOT allowed here).
- Source: [Asian range breakout strategy on gold, backtested](https://trikofx.com/blog/gold-asian-range-breakout/)

### GS-105 Asia False-Breakout Sweep-and-Reclaim Fade
- Instrument: Both
- Timeframe: M15
- Entry trigger: Price wicks ≥$2 (gold)/$0.10 (silver) beyond Asia high/low in London morning, then M15 candle closes back inside range; enter opposite direction on next open. Note: source tested fades and all 8 versions lost over 2 years — treat as low-priority/test only.
- SL logic: Beyond sweep extreme + $1.50 gold / $0.08 silver buffer; $25 sizing.
- TP / RR: Asia range midpoint, only if ≥1.8R; RR 1:1.8+.
- Session (PKT): 13:00–17:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Asian Range Breakout Strategy for Gold (XAUUSD), Tested](https://auspexdesk.com/blog/asian-range-breakout-strategy-gold)

### GS-106 London Killzone Asian Sweep Reversal (Judas Swing)
- Instrument: Both
- Timeframe: M5/M15
- Entry trigger: London killzone 12:00–15:00 PKT winter: price sweeps one Asia edge, then M15 displacement candle closes back through range edge leaving FVG; enter on FVG retest in reversal direction toward opposite Asia edge.
- SL logic: Beyond sweep extreme + buffer; $25 sizing.
- TP / RR: Opposite Asia edge / 2R whichever nearer, min 1.8R; RR 1:1.8–1:2.
- Session (PKT): 12:00–15:00 winter (11:00–14:00 summer); flat by 02:45, no entries 02:30–03:15.
- Source: [ICT Kill Zones for Gold Trading: London & New York Times in PKT, Measured on Real XAUUSD Data](https://gold-trade-master-site-muhammad-hanif.vercel.app/ict-kill-zones-gold-trading-guide.html)

### GS-107 London Silver Bullet (03:00–04:00 NY) FVG
- Instrument: Gold
- Timeframe: M5
- Entry trigger: In 13:00–14:00 PKT winter window only: liquidity sweep of Asia/session high-low, displacement, FVG formed inside window; limit entry at FVG, direction away from sweep.
- SL logic: Beyond raid extreme; $25 sizing; skip if SL > $12/oz (window too wide).
- TP / RR: 2R or opposite session liquidity; RR 1:2.
- Session (PKT): 13:00–14:00 winter (12:00–13:00 summer); flat by 02:45, no entries 02:30–03:15.
- Source: [ICT Kill Zones and Silver Bullet on Gold (Video Lesson)](https://www.xauusdglobal.com/videos/kill-zones-silver-bullet-gold/)

### GS-108 New York AM Silver Bullet (10:00–11:00 NY) FVG
- Instrument: Both
- Timeframe: M5
- Entry trigger: 20:00–21:00 PKT winter: sweep of NY-morning high/low, displacement candle, FVG inside the hour; enter at FVG retest.
- SL logic: Beyond sweep extreme; $25 sizing.
- TP / RR: 2R; RR 1:2.
- Session (PKT): 20:00–21:00 winter (19:00–20:00 summer); flat by 02:45, no entries 02:30–03:15.
- Source: [ICT Killzone Times in Your Time Zone](https://fxmtracker.com/ict-killzones)

### GS-109 New York PM Silver Bullet (14:00–15:00 NY) FVG
- Instrument: Gold
- Timeframe: M5
- Entry trigger: 00:00–01:00 PKT winter: sweep of afternoon range edge, displacement + FVG in window; enter FVG retest. Hard exit 02:45 truncates hold — only take if 2R target is within prior session range.
- SL logic: Beyond sweep extreme; $25 sizing.
- TP / RR: 1.8R minimum, target must be reachable before 02:45; RR 1:1.8.
- Session (PKT): 00:00–01:00 winter (23:00–00:00 summer); flat by 02:45, no entries 02:30–03:15.
- Source: [Gold Killzones Clock: Live ICT Killzone Times | XAU Pro Academy](https://xauproacademy.com/gold-killzones-clock)

### GS-110 NY 15-Minute Opening Range Breakout
- Instrument: Gold
- Timeframe: M5
- Entry trigger: Mark 19:30–19:45 PKT winter (09:30–09:45 NY) high/low; first M5 close outside in next 3 hours, enter next open, one trade/day. Source backtest ~breakeven (+0.01R gross, −0.03R after costs, 1,398 trades) — test only, do not size up.
- SL logic: Opposite side of opening range; $25 sizing.
- TP / RR: 2R (source rule); RR 1:2; time exit 4 hours.
- Session (PKT): 19:45–22:45 winter; flat by 02:45, no entries 02:30–03:15.
- Source: [NY opening range breakout, gold 2021 to 2026: 1,398 trades](https://wicko.ai/strategies/new-york-opening-range-breakout/)

### GS-111 NY 30-Minute Opening Range Breakout with Retest
- Instrument: Both
- Timeframe: M5/M15
- Entry trigger: Mark first 30 min after NY stock open (19:30–20:00 PKT winter); M15 close outside, then retest of range edge holding (wick into edge, close back outside); enter on retest candle close.
- SL logic: Inside range midpoint or beyond retest swing, whichever nearer but ≥0.5× range; $25 sizing.
- TP / RR: 2R; RR 1:2.
- Session (PKT): 20:00–23:00 winter; flat by 02:45, no entries 02:30–03:15.
- Source: [NY opening range breakout, gold 2021 to 2026: 1,398 trades](https://wicko.ai/strategies/new-york-opening-range-breakout/)

### GS-112 Forex NY Open (08:00 ET) Opening Range Breakout
- Instrument: Both
- Timeframe: M5
- Entry trigger: Mark 18:00–18:30 PKT winter (08:00–08:30 NY) range around US data window; wait 15 min after any 18:30 PKT data, then first M5 close outside range = direction. Source variant (08:00 NY OR) tested worse than 09:30 version — require DXY alignment (GS-149/150) as extra filter.
- SL logic: Opposite range edge; $25 sizing.
- TP / RR: 2R; RR 1:2.
- Session (PKT): 18:45–21:00 winter; flat by 02:45, no entries 02:30–03:15.
- Source: [NY opening range breakout, gold 2021 to 2026: 1,398 trades](https://wicko.ai/strategies/new-york-opening-range-breakout/)

### GS-113 Previous Day High/Low Breakout, Trend-Filtered
- Instrument: Both
- Timeframe: M15, H4 EMA50 filter
- Entry trigger: Mark PDH/PDL. H4 price above EMA50 = buys only on first M15 close above PDH; below EMA50 = sells only on first M15 close below PDL. One/day. Source gold test flat (155 trades, PF 1.00) — filter essential.
- SL logic: 1× M15 ATR(14)×2 capped so min lot ≤$25 (source 2 ATR); $25 sizing.
- TP / RR: 2R (source); RR 1:2.
- Session (PKT): 13:00–00:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Previous Day High and Low Breakout](https://pipkhata.com/strategies/previous-day-breakout)

### GS-114 PDH/PDL Sweep-and-Reject Fade to Midpoint
- Instrument: Gold
- Timeframe: M5/M15
- Entry trigger: Wick beyond PDH/PDL, then M5/M15 close back inside prior range; enter against break on confirmation close (worked example in source: sell after close back below PDH).
- SL logic: Beyond sweep high/low + $1 buffer; $25 sizing.
- TP / RR: Prior-day midpoint, only if ≥1.8R (source example 2.75R to midpoint); RR 1:1.8–1:2.3 (take partial at 2R).
- Session (PKT): Best London 12:00–15:00 / NY 17:00–20:00 winter; flat by 02:45, no entries 02:30–03:15.
- Source: [Previous Day High and Low Strategy for Gold (XAUUSD)](https://tradedgepulse.com/blog/previous-day-high-low-strategy-gold)

### GS-115 PDH/PDL Break-and-Retest Acceptance
- Instrument: Both
- Timeframe: H1 close + M15 retest
- Entry trigger: H1 candle closes beyond PDH/PDL, price returns to level and holds (M15 higher low above PDH / lower high below PDL); enter on hold confirmation.
- SL logic: Beyond retest swing; $25 sizing.
- TP / RR: 2R or next round $50 level; RR 1:2.
- Session (PKT): 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Previous Day High Low Strategy for Gold: Break vs Fade](https://www.xauusdglobal.com/blog/gold-previous-day-high-low-strategy/)

### GS-116 Narrow Prior-Day Range Expansion (Both-Sides Watch)
- Instrument: Gold
- Timeframe: M15, D1 range filter
- Entry trigger: Prior day range <0.75× prior 8-day average range (source: 95.2% break at least one side, 19.9% both sides). Trade first M15 close beyond PDH/PDL; if stopped by reversal through midpoint, second-side break may be taken once at half risk ($12.50).
- SL logic: Prior-day midpoint; $25 sizing (first), $12.50 (second side).
- TP / RR: 1.8R; RR 1:1.8.
- Session (PKT): 05:00–23:00 (first break often Asia per source — but entries only after 03:15 PKT halal window); flat by 02:45, no entries 02:30–03:15.
- Source: [Gold Breaking the Prior Day's High or Low: 84.5% of Days Break at Least One Side](https://yuhang-cui.github.io/en/posts/gold-prior-day-high-low/)

### GS-117 Previous Week High/Low Breakout
- Instrument: Both
- Timeframe: H1/M15
- Entry trigger: Mark prior week high/low; H1 close beyond either level Tue–Thu, then M15 retest hold; enter retest. Skip Monday (gap noise) and Friday after 20:00 PKT.
- SL logic: Beyond retest swing or 0.5× weekly range cap; $25 sizing.
- TP / RR: 2R; RR 1:2.
- Session (PKT): Tue–Thu 13:00–23:00; flat by 02:45, no entries 02:30–03:15 (no overnight hold despite weekly level).
- Source: [XAUUSD Weekly Recap: $3,606-$3,663 Squeeze Into Dec 28 Reopen](https://www.tradingview.com/chart/XAUUSD/pT9VpwKl-XAUUSD-Weekly-Recap-3-606-3-663-Squeeze-Into-Dec-28-Reopen/)

### GS-118 Monday Range Breakout (Tue–Thu)
- Instrument: Both
- Timeframe: M15/H1
- Entry trigger: Mark full Monday high/low; Tue–Thu first H1 close beyond Monday edge + M15 retest hold = entry in break direction. Source: Monday/Friday set weekly extremes ~55% of weeks, largely arithmetic — use as level, not prediction.
- SL logic: Monday range midpoint; $25 sizing.
- TP / RR: 2R; RR 1:2.
- Session (PKT): Tue–Thu 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Best Day To Trade Gold: 10 Years Of Weekdays Tested](https://www.breakoutsniper.com/best-day-to-trade-gold/)

### GS-119 London Close Killzone Retracement Fade
- Instrument: Gold
- Timeframe: M15
- Entry trigger: 20:00–22:00 PKT winter (10:00–12:00 NY): if London+NY morning made one-directional move ≥1.5× Asia range, fade first M15 rejection at session high/low (close back inside prior M15 range) toward VWAP/midpoint.
- SL logic: Beyond session extreme + $1.50; $25 sizing.
- TP / RR: Session midpoint/VWAP if ≥1.8R else skip; RR 1:1.8+.
- Session (PKT): 20:00–22:00 winter; flat by 02:45, no entries 02:30–03:15.
- Source: [ICT Killzones, Premium/Discount and OTE Explained](https://iqtrend.com/blog/ict-killzones/)

### GS-120 Gold $100 Round-Number Breakout Continuation
- Instrument: Gold
- Timeframe: M15/H1
- Entry trigger: H1 close beyond $100 level (e.g. 3,600/3,700) after ≥2 prior touches, then M15 retest holding above/below level; enter retest. Sources: $100 levels broke first 49.3% vs rejected 43.3% — trade break, do not blindly fade.
- SL logic: Back inside level by $5–$10 zone (source: treat as zone, stops beyond zone not on number); $25 sizing.
- TP / RR: Next $50 level minus $3 (target before next round number), min 1.8R; RR 1:1.8–1:2.3.
- Session (PKT): 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Does gold respect round numbers? We tested 8,279 first touches of $100, $50 and $25 levels](https://www.mql5.com/en/blogs/post/784422)

### GS-121 Gold $50 Round-Level Sweep Trap Reclaim
- Instrument: Gold
- Timeframe: M5
- Entry trigger: Price pierces $50 level by $3–$6, M5 candle closes back across level (reclaim), enter opposite pierce direction on reclaim close; requires confluence: level also PDH/PDL or Asia edge.
- SL logic: Beyond pierce extreme + $0.50 spread buffer; $25 sizing.
- TP / RR: 2R or prior $25 midpoint level; RR 1:2.
- Session (PKT): 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Psychological Levels for XAUUSD: Do Round Numbers Hold?](https://www.xauusdglobal.com/glossary/psychological-levels/)

### GS-122 Gold $10 Intraday Round-Level Break/Bounce Scalp
- Instrument: Gold
- Timeframe: M5
- Entry trigger: $10 levels only as intraday detail: two M5 closes beyond $10 level with expanding body = continuation entry on second close pullback; OR double wick rejection at $10 level aligning with pivot/VWAP = fade. Never $10 level alone.
- SL logic: $3–$5 beyond level/swing; $25 sizing (larger ounces, spread must be <$0.35).
- TP / RR: Next $10 level minus $1, only if ≥1.8R; RR 1:1.8.
- Session (PKT): London/NY overlap 18:00–21:00 winter only; flat by 02:45, no entries 02:30–03:15.
- Source: [Psychological Levels and Round Numbers in Trading](https://chartorigins.com/round-numbers-psychological-levels)

### GS-123 Silver $50 Major Round-Level Breakout Retest
- Instrument: Silver
- Timeframe: H1/D1 level, M15 entry
- Entry trigger: Daily/H1 close above $50 (historic 2011 ceiling per source) or below it after holding above, then retest of $50–$50.50 zone holding; enter M15 confirmation. Intraday adaptation: exit same day.
- SL logic: Below retest low / $49.50 zone; $25 sizing (silver ounces = 25/SL $).
- TP / RR: 2R toward next $2.50 level; RR 1:2.
- Session (PKT): 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Silver (XAGUSD) Breaks a 14-Year Ceiling — Rounding Bottom Targe](https://www.tradingview.com/chart/XAGUSD/d589aRxI-Silver-XAGUSD-Breaks-a-14-Year-Ceiling-Rounding-Bottom-Targe/)

### GS-124 Silver $1 / $0.50 Round-Level Range Trade
- Instrument: Silver
- Timeframe: M15
- Entry trigger: Silver ranging between whole-dollar levels (e.g. $42–$43): M15 rejection wick at $1 level + close back inside = fade to range midpoint; M15 close beyond $1 level + retest = breakout. Direction chosen by close, not touch.
- SL logic: $0.15–$0.25 beyond level/swing; $25 sizing.
- TP / RR: Opposite $0.50/$1 level minus $0.05, min 1.8R; RR 1:1.8–1:2.
- Session (PKT): 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Silver (XAGUSD) – Technical Analysis | 1H Timeframe](https://www.tradingview.com/chart/XAGUSD/F8x8lg5q-Silver-XAGUSD-Technical-Analysis-1H-Timeframe/)

### GS-125 Daily Pivot P Pullback with London Bias
- Instrument: Gold
- Timeframe: M15
- Entry trigger: Classic pivot P=(H+L+C)/3 from prior day. Bias at London open: above P longs only, below P shorts only. First M15 candle pulling back to P (within 0.1 ATR) and closing back in bias direction; enter close. Stand aside if candle closes >0.5 ATR through P against bias.
- SL logic: 0.5 ATR beyond P or candle extreme, whichever farther; $25 sizing.
- TP / RR: R1 (long) / S1 (short), skip if <1.8R (source skipped <1R; stricter here); RR 1:1.8+.
- Session (PKT): 13:00–21:00 winter; flat by 02:45, no entries 02:30–03:15.
- Source: [XAUUSD Intraday Strategy: Pivot Point Rules & Pine Script](https://pipledgerfx.com/xauusd-intraday-strategy)

### GS-126 Pivot S1 Bounce / R1 Rejection
- Instrument: Both
- Timeframe: M5
- Entry trigger: M5 candle dips to S1 and closes back above it = buy next open; rallies to R1 and closes back below = sell. Source test weak after costs — require rotational day (price crossed P ≥2 times) as filter.
- SL logic: Beyond signal candle extreme; $25 sizing.
- TP / RR: Pivot P if ≥1.8R else 2R fixed only if P beyond 2R; RR 1:1.8–1:2.
- Session (PKT): 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Daily pivot point bounce on gold: 3,805 trades, 2021 to 2026](https://wicko.ai/strategies/pivot-point-bounce/)

### GS-127 Pivot R2/S2 Trend-Day Breakout
- Instrument: Both
- Timeframe: M15
- Entry trigger: M15 close beyond R2 (buy) / S2 (sell) with body ≥60% of candle range, then retest of R2/S2 holding; enter retest. R2=P+prior range, S2=P−prior range.
- SL logic: Back inside R2/S2 by 0.25× prior range; $25 sizing.
- TP / RR: 2R; RR 1:2.
- Session (PKT): 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Pivot Points Explained for MT5: Formulas and Gold Example](https://www.amaforexea.com/guides/pivot-points-explained-mt5.html)

### GS-128 Camarilla R3/S3 Fade, R4/S4 Breakout Flip
- Instrument: Both
- Timeframe: M15
- Entry trigger: Camarilla R3=C+range×1.1/4, S3=C−range×1.1/4. Rotational day: rejection close at R3/S3 = fade to P. If M15 closes beyond R4/S4 (C±range×1.1/2), flip to breakout direction on retest — do not fade R4/S4.
- SL logic: Fade: beyond R3/S3 by 0.1× prior range; Breakout: back inside R4/S4; $25 sizing.
- TP / RR: Fade to P / breakout 2R, min 1.8R; RR 1:1.8–1:2.
- Session (PKT): 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Pivot Points Explained for MT5: Formulas and Gold Example](https://www.amaforexea.com/guides/pivot-points-explained-mt5.html)

### GS-129 Fibonacci Pivot 61.8% Level Reaction
- Instrument: Gold
- Timeframe: M15
- Entry trigger: Fib pivots P±0.382/0.618/1.0× prior range. Price reaches 61.8% level, M15 rejection close back toward P = fade; M15 close beyond 61.8% + retest hold = continuation to 100% level.
- SL logic: Beyond 61.8% level swing by $2; $25 sizing.
- TP / RR: P (fade) or 100% level (break), min 1.8R; RR 1:1.8+.
- Session (PKT): 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Pivot Point Trading Strategy for Forex & Gold (2026 Guide)](https://hnlgrowth.com/blog/pivot-point-trading-strategy-forex)

### GS-130 VWAP Mean Reversion 2.0–2.5 ATR Stretch (Rotational Only)
- Instrument: Gold
- Timeframe: M15
- Entry trigger: Rotational regime (no 2 consecutive HH/HL or LL/LH, VWAP crossed ≥2× today), price ≥2.0 ATR(14) from session VWAP, rejection M15 candle closing back toward VWAP, excursion volume not expanding; enter rejection close. Never on trend day.
- SL logic: Beyond stretch extreme + $1.50; $25 sizing. Time stop: <30% progress to VWAP in 4 M15 candles = exit.
- TP / RR: VWAP anchor, only if ≥1.8R (source typical 1.0–1.8R — many signals will be skipped by RR filter, that is intended); RR 1:1.8+.
- Session (PKT): London drift 14:30–17:30 / NY afternoon 23:00–02:00 winter; flat by 02:45, no entries 02:30–03:15.
- Source: [Gold Mean Reversion Strategy — XAUUSD VWAP Reversion Explained | Gold Hunts](http://goldhunts.com/gold-strategies/gold-mean-reversion)

### GS-131 VWAP Pullback Continuation (NY Trend Day)
- Instrument: Both
- Timeframe: M5
- Entry trigger: NY session trend: price one side of daily VWAP ≥45 min and ≥1.5× M5 ATR away; pullback touches/pierces VWAP ≤$1 (gold)/$0.05 (silver), M5 closes back in trend direction; enter break of confirmation candle high/low. First/second pullback only, never third.
- SL logic: Beyond pullback extreme + $1 gold/$0.05 silver; $25 sizing.
- TP / RR: Session high/low, min 1.8R, else 2R; RR 1:1.8–1:2.
- Session (PKT): 17:30–21:30 winter; flat by 02:45, no entries 02:30–03:15.
- Source: [VWAP Pullback on XAU/USD: trading gold off the value zone in the New York session](https://fxscalpers.net/vwap-pullback-xauusd/)

### GS-132 VWAP ±2σ Band Fade to Value Area
- Instrument: Both
- Timeframe: M5/M15
- Entry trigger: Price tags VWAP +2σ/−2σ, fails to make new high/low, closes back inside Value Area High/Low; enter fade toward VWAP/POC. If price rides +1σ with POC migrating, do NOT fade (trend day).
- SL logic: Beyond band extreme swing; $25 sizing.
- TP / RR: VWAP/POC if ≥1.8R; RR 1:1.8+.
- Session (PKT): 14:30–17:30 and 23:00–02:00 winter; flat by 02:45, no entries 02:30–03:15.
- Source: [XAUUSD VWAP Scalping Strategy: Daily VWAP, Value Area Retests & POC Shifts](http://scalpiq.nanocorp.app/blog/xauusd-vwap-value-area-scalping)

### GS-133 Value Area Acceptance Breakout (VAH/VAL)
- Instrument: Both
- Timeframe: M15
- Entry trigger: Developing value area (70% volume): M15 closes above VAH, retest of VAH holds as support (or below VAL holds as resistance), POC shifts in break direction; enter retest.
- SL logic: Back inside value area midpoint side of VAH/VAL by 0.5× VA width cap; $25 sizing.
- TP / RR: 2R or prior day VAH/VAL; RR 1:2.
- Session (PKT): 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [XAUUSD VWAP Scalping Strategy: Daily VWAP, Value Area Retests & POC Shifts](http://scalpiq.nanocorp.app/blog/xauusd-vwap-value-area-scalping)

### GS-134 LBMA AM Fix (10:30 London) Momentum / Reversal
- Instrument: Gold
- Timeframe: M5/M15
- Entry trigger: Mark pre-fix 15-min range 15:15–15:30 PKT winter (10:30 London). M15 close beyond that range in fix direction + retest hold = momentum entry; wick beyond + close back inside = reversal fade. Auction is benchmark reference, not signal alone — require range break.
- SL logic: Opposite side of pre-fix range; $25 sizing.
- TP / RR: 2R; RR 1:2.
- Session (PKT): 15:30–17:30 winter (14:30–16:30 summer); flat by 02:45, no entries 02:30–03:15.
- Source: [LBMA Gold Price (London Fix) Explained | Daily Trading Tips](https://dailytrading.tips/news/lbma-gold-price-london-fix)

### GS-135 LBMA PM Fix (15:00 London) + Silver Noon Auction Alignment
- Instrument: Both
- Timeframe: M15
- Entry trigger: Silver auction 12:00 London (17:00 PKT winter), gold PM fix 15:00 London (20:00 PKT winter). If both metals break their pre-auction M15 ranges same direction within auction hour, enter lagging metal on retest; if metals diverge, no trade.
- SL logic: Pre-auction range midpoint; $25 sizing.
- TP / RR: 2R; RR 1:2.
- Session (PKT): 17:00–18:00 silver / 20:00–21:30 gold winter; flat by 02:45, no entries 02:30–03:15.
- Source: [London Gold Fixing: How the LBMA Gold Price Is Set](https://goldsilver.com/industry-news/article/london-gold-fixing-key-factors-that-influence-global-gold-prices/)

### GS-136 NR7 Daily Compression, Close-Acceptance Breakout
- Instrument: Both
- Timeframe: D1 signal, M15 entry next day
- Entry trigger: Prior day NR7 (narrowest range of 7 days). Ignore first intraday poke; enter only after M15/H1 close outside NR7 high/low next session + retest hold. Source: break-day close outside → 60.4% reached 1 ATR objective vs 20.6% if closed back inside; squeeze alone no edge.
- SL logic: Opposite NR7 edge (wide — size down, skip if min lot >$25); $25 sizing.
- TP / RR: 1× daily ATR(14) beyond edge if ≥1.8R else 2R cap; RR 1:1.8–1:2.
- Session (PKT): 13:00–23:00 day after NR7; flat by 02:45, no entries 02:30–03:15.
- Source: [Gold NR7 Days: 726 Squeezes, No Edge Until the Close](https://www.tradingview.com/chart/XAUUSD/bgLYvrYm-Gold-NR7-Days-726-Squeezes-No-Edge-Until-the-Close/)

### GS-137 Intraday NR7 / NR4 Compression Breakout
- Instrument: Both
- Timeframe: M15/H1
- Entry trigger: NR7 candle (range < prior 6) also inside prior candle, Bollinger width at 20-period low; buy-stop above NR7 high / sell-stop below low, direction filtered by H1 EMA20 side (only trade break in EMA direction).
- SL logic: Opposite side of NR7 candle; $25 sizing.
- TP / RR: 2× NR7 range; RR 1:2.
- Session (PKT): 13:00–23:00 (source edge widened around London PM fix/NY open); flat by 02:45, no entries 02:30–03:15.
- Source: [Keltner Channel Breakout vs Range Compression Breakout on…](https://pinescriptforge.com/compare/keltner-channel-breakout-vs-range-compression-breakout/GC)

### GS-138 Bollinger Squeeze Range-Edge Break (Silver Floor/Ceiling)
- Instrument: Silver
- Timeframe: H1/D1 levels, M15 entry
- Entry trigger: Bollinger (20,2) width contracting ≥5 sessions, price between tested floor and lower-high ceiling; M15/H1 close beyond ceiling (long) or floor (short) — wait for close, thin liquidity breaks levels easily per source; enter retest.
- SL logic: Back inside range midpoint; $25 sizing.
- TP / RR: Range height projection, min 1.8R; RR 1:1.8–1:2.3.
- Session (PKT): 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Silver Down 65%: Fourth Test of 40.70 as the Bands Squeeze](https://www.tradingview.com/chart/XAGUSD/EwYpWZNZ-Silver-Down-65-Fourth-Test-of-40-70-as-the-Bands-Squeeze/)

### GS-139 Inside-Bar Mother-Candle Breakout at Session Level
- Instrument: Both
- Timeframe: H1
- Entry trigger: H1 inside bar whose mother candle range contains Asia edge/PDH/PDL/pivot; break of mother high/low in direction away from level with H1 close; enter retest of mother edge.
- SL logic: Opposite mother edge, capped 1× ATR; $25 sizing.
- TP / RR: 2× inside-bar range or 2R; RR 1:2.
- Session (PKT): 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Inside Bar Breakout vs Narrow Range 7 (NR7) on GC — Narro…](https://pinescriptforge.com/compare/inside-bar-breakout-vs-narrow-range-7/GC)

### GS-140 Donchian 20-Day Breakout (Intraday Adaptation)
- Instrument: Both
- Timeframe: D1 channel, M15 entry
- Entry trigger: Price makes new 20-day high/low intraday during London/NY, M15 close beyond channel + retest hold; enter same day only. Original Turtle holds days — NOT allowed; this is day-trade version, expect different results.
- SL logic: 1× daily ATR(20) (adapted from 2N; 2N usually too wide for $25 min lot — skip if so); $25 sizing.
- TP / RR: 2R intraday; RR 1:2.
- Session (PKT): 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Turtle Trading Strategy: Donchian Breakout Rules](https://www.moneyplanit.co.uk/strategies/donchian-turtle)

### GS-141 Donchian 20-Day + 200 SMA Filter Breakout
- Instrument: Gold
- Timeframe: D1 channel/filter, M15 entry
- Entry trigger: Close beyond 20-day high only if above 200-day SMA (long), below 20-day low only if below 200 SMA (short); intraday retest entry next London/NY session. Source 10y gold: 82 trades, PF 1.67, 46.3% win (multi-day hold version).
- SL logic: 1× ATR(14) daily cap / retest swing; $25 sizing.
- TP / RR: 2R (source target); RR 1:2.
- Session (PKT): 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Donchian Channel Breakout on Gold and Oil: 10-Year Test](https://wickcheck.com/blog/donchian-gold-oil/)

### GS-142 Monday Weekend Gap Fade to Prior Close
- Instrument: Both
- Timeframe: H1/M15, Monday only
- Entry trigger: Wait first 2 hours after Monday reopen (no chasing wide spreads). Gap into major resistance/support with long wicks, DXY/oil not confirming; break of Monday opening-hour low (gap-up fade) / high (gap-down fade) = entry toward prior Friday close.
- SL logic: Beyond Monday 2-hour extreme; $25 sizing but source caps gap-day risk 0.5% — use $12.50 half risk here.
- TP / RR: Prior close (gap fill), only if ≥1.8R; RR 1:1.8+.
- Session (PKT): Monday 05:15–13:00 (after 2h wait; reopen ~03:15 PKT, halal no-entry till 03:15 respected); flat by 02:45, no entries 02:30–03:15.
- Source: [XAU/USD Monday Opening Gap Trading Strategy: Fade vs Runaway | BelajarGold](https://belajargold.com/en/strategi-trading-gap-pembukaan-senin-pasca-libur-panjang-xauusd-fade-vs-runaway)

### GS-143 Weekend Gap Runaway Pullback Continuation
- Instrument: Both
- Timeframe: H1/M15, Monday only
- Entry trigger: Gap clears major level and H1 bodies hold beyond it, cross-asset confirms (oil extends / US10Y falls for gap-up); healthy pullback retesting gap top/broken level holding = entry in gap direction. Half risk $12.50.
- SL logic: Below/above retest swing, inside gap midpoint cap; $12.50 sizing.
- TP / RR: 2R / next $50 gold level; RR 1:2.
- Session (PKT): Monday 05:15–18:00; flat by 02:45, no entries 02:30–03:15.
- Source: [XAU/USD Monday Opening Gap Trading Strategy: Fade vs Runaway | BelajarGold](https://belajargold.com/en/strategi-trading-gap-pembukaan-senin-pasca-libur-panjang-xauusd-fade-vs-runaway)

### GS-144 NWOG (New Week Opening Gap) Midpoint Reaction
- Instrument: Both
- Timeframe: M15/H1
- Entry trigger: Draw NWOG box Friday close→Sunday/Monday open + midpoint (consequent encroachment). Later in week price returns to NWOG edge/midpoint: M15 rejection close at midpoint = fade toward opposite edge; M15 close through full gap = continuation. Source: 83% gaps filled in 24h, no better than coin flip — level only, confirmation required.
- SL logic: Beyond NWOG opposite edge or rejection swing; $25 sizing.
- TP / RR: Opposite NWOG edge / 2R, min 1.8R; RR 1:1.8–1:2.
- Session (PKT): Mon–Thu 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [NWOG and NDOG: ICT Opening Gaps on a Live Chart](https://www.easytradeweb.com/en/nwog-ndog/)

### GS-145 NDOG (New Day Opening Gap) Fill / Hold
- Instrument: Gold
- Timeframe: M15
- Entry trigger: Daily pause gap 03:00–04:00 PKT approx. (17:00–18:00 NY). After 03:15 PKT halal window: if M15 closes back into NDOG toward prior close = gap-fill entry; if price holds beyond NDOG and retests edge = continuation. Small gaps (<$3) skip — costs dominate.
- SL logic: Beyond NDOG far edge; $25 sizing.
- TP / RR: Prior close (fill) or 2R (hold), min 1.8R; RR 1:1.8+.
- Session (PKT): 04:00–12:00 Asia/London; flat by 02:45, no entries 02:30–03:15.
- Source: [NWOG and NDOG: ICT Opening Gaps on a Live Chart](https://www.easytradeweb.com/en/nwog-ndog/)

### GS-146 Gold/Silver Ratio Z-Score +2 Pairs (Sell Gold / Buy Silver)
- Instrument: Both
- Timeframe: M15/H1, 50-bar ratio
- Entry trigger: Ratio=XAU/XAG, Z=(ratio−50-bar MA)/SD ≥+2.0 AND 50-bar gold-silver correlation ≥+0.80; sell gold + buy silver simultaneously, ATR-dollar-matched lots. One basket only, no averaging. Intraday adaptation: close both by 02:45 regardless (source held up to 96h — not allowed).
- SL logic: Basket SL −$25 combined; emergency exit Z≥+3.5; $25 basket sizing.
- TP / RR: Z back inside +0.5 or basket +$45–$50; RR 1:1.8–1:2.
- Session (PKT): Enter 13:00–20:00 only (enough hours to revert before flat); flat by 02:45, no entries 02:30–03:15.
- Source: [The XAU/XAG Ratio Hedge Strategy — Complete Guide](https://www.forexfactory.com/thread/post/15848091)

### GS-147 Gold/Silver Ratio Z-Score −2 Pairs (Buy Gold / Sell Silver)
- Instrument: Both
- Timeframe: M15/H1, 50-bar ratio
- Entry trigger: Z≤−2.0 (gold cheap vs silver) AND correlation ≥+0.80; buy gold + sell silver, ATR-matched. If second leg fails after 3 retries, close first leg immediately (source one-legged basket rule).
- SL logic: Basket −$25; emergency Z≤−3.5; $25 basket sizing.
- TP / RR: Z inside −0.5 or +$45–$50 basket; RR 1:1.8–1:2.
- Session (PKT): Enter 13:00–20:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Gold-Silver Ratio Trading: The Z-Score Hedge, Sizing Maths & the Mean-Reversion Trap](https://gold-trade-master-site-muhammad-hanif.vercel.app/gold-silver-ratio-trading-guide.html)

### GS-148 Gold/Silver Ratio Extreme Level Single-Leg (Ratio >80 Buy Silver / <50 Buy Gold)
- Instrument: Both
- Timeframe: D1 ratio, M15 entry
- Entry trigger: Ratio >80 = silver historically cheap: buy silver only on M15 bullish break of Asia/London range; ratio <50 = gold cheap: buy gold only on same breakout confirmation. Ratio 50–80 = no trade (source middle zone choppy). Single-leg directional, not hedged.
- SL logic: Below breakout retest swing / range midpoint; $25 sizing.
- TP / RR: 2R; RR 1:2.
- Session (PKT): 13:00–23:00; flat by 02:45, no entries 02:30–03:15.
- Source: [Gold Silver Ratio Trading: Mean Reversion | Traders Agency](https://ta.publishernetwork.com/blog/gold-silver-ratio-trading-mean-reversion)

### GS-149 DXY SMT Divergence Gold Reversal
- Instrument: Gold
- Timeframe: M15 (gold + DXY)
- Entry trigger: DXY sweeps session high but gold fails to make matching lower low (or DXY sweeps low, gold fails higher high); then gold displacement body close away from low/high leaving FVG + M15 BOS; enter FVG/POI retest. No divergence+displacement+BOS = no trade.
- SL logic: Beyond protected gold swing; $25 sizing.
- TP / RR: Opposite session liquidity / 2R; RR 1:2.
- Session (PKT): NY AM 17:00–20:00 winter best; flat by 02:45, no entries 02:30–03:15.
- Source: [Gold and DXY Correlation: Real Yields and SMT | XAU Pro Academy](https://xauproacademy.com/gold-dxy-correlation)

### GS-150 DXY + Real Yields Alignment Breakout Filter
- Instrument: Both
- Timeframe: D1 bias, M15 entry
- Entry trigger: Bias stack: DXY below 50/200-day MA sloping down + 20-day gold-DXY correlation −0.7 to −0.9 + 10Y TIPS real yield falling = long-only day; inverse = short-only. Entry only on M15 Asia/PDH range breakout-retest in bias direction. Mixed/conflicting DXY+yields = skip or half risk.
- SL logic: Range midpoint / retest swing; $25 sizing ($12.50 if mixed).
- TP / RR: 2R; RR 1:2.
- Session (PKT): 13:00–23:00, avoid first 15 min after 18:30 PKT US data (yields reprice first); flat by 02:45, no entries 02:30–03:15.
- Source: [Gold and Dollar Relationship: Trade Signals | Traders Agency](https://www.tradersagency.com/blog/gold-dollar-relationship-trading)

---

## Coverage / gaps note
- Covered: Asia range (5 variants), London/NY killzones + Silver Bullet (4), NY opening range (3), PDH/PDL (4), weekly/Monday (2), London close (1), round numbers gold $100/$50/$10 + silver $50/$1 (5), pivots classic/Camarilla/Fibonacci (5), VWAP/value area (4), LBMA fix (2), compression NR7/inside/Bollinger (4), Donchian (2), gaps weekend/NWOG/NDOG (4), gold-silver ratio (3), DXY/real yields (2). Total GS-101–GS-150 = 50.
- Honest gaps: (1) Reddit/Quora/Medium/Substack-specific posts did not surface with verifiable mechanical rules in search — sources are articles/blogs/backtests/TradingView/ForexFactory instead; do not claim Reddit/Quora sourcing. (2) Silver-specific session research is thin vs gold; several silver entries adapt gold session logic (marked Both) — silver spread/volatility must be validated on cTrader demo first. (3) Several sources report weak/negative backtests (NY ORB, PDH breakout, pivot bounce, Asia fade, NWOG fill) — flagged in-entry as test-only. (4) Multi-day edges (Donchian, ratio 96h, weekly) lose their original holding period under halal flat-by-02:45 rule; intraday adaptations are unproven until forward-tested.


---
<!-- setups-part4-news.md: 50 setups -->
# Gold + Silver Setups Part 4 of 4 — GS-151 to GS-200
## NEWS / FUNDAMENTAL / SENTIMENT / SEASONAL / INTERMARKET + SILVER-SPECIFIC

**Universal rules for every setup below:** Risk fixed $25 per trade (cTrader volume = 2500 / SL distance in $; GOLD round DOWN nearest 100 min 100, SILVER step 5000 round DOWN nearest 5000 min 5000). Target RR 1:1.8–1:2.3 unless stated. **Halal cutoff: ALL positions closed by 02:45 PKT, no new entries 02:30–03:15 PKT** — this overrides any multi-day logic in sources; swing/seasonal/COT ideas are therefore executed as same-day intraday entries in the direction of the bias, flat by 02:45 PKT, re-entered next day only on a fresh trigger. US 08:30 ET releases = 17:30 PKT (EDT) / 18:30 PKT (EST); FOMC 14:00 ET = 23:00 / 00:00 PKT. Never trade the first 60 seconds of a release (spread/slippage); confirm direction on DXY + US10Y where stated. Sources are real pages found via search 27 Dec 2026; multiple setups share a source only where that source genuinely covers the theme.

---

### GS-151 CPI Surprise Second-Phase Continuation
- Instrument: Gold
- Timeframe: M5 trigger, H1 bias
- Entry trigger: Core CPI m/m deviates ≥0.1pp from consensus. Wait 15 min after 17:30/18:30 PKT print; if gold holds beyond pre-news 60-min range in surprise direction (soft CPI = long, hot CPI = short if DXY/US10Y rising) and M5 closes beyond range, enter on first M5 pullback retest of range edge.
- SL logic: Beyond retest swing / range edge + $2 buffer, typically $10–14; size to $25 risk.
- TP / RR: 2.0× SL distance (RR 1:2.0), or pre-news opposite extreme if farther.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): CPI day 17:45–23:00 / 18:45–00:00 PKT only.
- Source: [Gold News Trading Strategy: A Calm, Repeatable Playbook](https://smartgoldtrade.com/blog/master-gold-news-trading-nfp-cpi-fomc-strategies/)

### GS-152 CPI Spike Fade (Inflation-Hedge vs Rate-Hike Reversal)
- Instrument: Gold
- Timeframe: M15
- Entry trigger: Hot CPI spikes gold up ≥$15 in 5 min (hedge bid) but DXY and US10Y also rise, then M15 candle closes back inside pre-news range with long upper wick. Short on that close.
- SL logic: Above spike extreme + $2, cap $14; skip if wider. $25 risk sizing.
- TP / RR: Pre-news price / spike midpoint, min RR 1:1.8 else skip.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): CPI day, 30–90 min post-print.
- Source: [Gold News Trading Strategy: A Calm, Repeatable Playbook](https://smartgoldtrade.com/blog/master-gold-news-trading-nfp-cpi-fomc-strategies/)

### GS-153 NFP Wage-Override Play
- Instrument: Gold
- Timeframe: M15 / H1
- Entry trigger: Headline payrolls and average hourly earnings conflict; trade earnings direction (hot wages = hawkish = short gold) only after first H1 candle closes outside pre-news range in that direction with DXY confirming. Enter retest.
- SL logic: Beyond H1 extreme, $12–16 on NFP day; reduce oz to keep $25 risk.
- TP / RR: RR 1:2.0; partial at 1:1.2.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): First Friday, 18:30–02:00 / 19:30–02:00 PKT.
- Source: [How I Trade Gold Around CPI, NFP and FOMC (Real Examples)](https://www.tradingview.com/chart/XAUUSD/i8NJc6un-How-I-Trade-Gold-Around-CPI-NFP-and-FOMC-Real-Examples/)

### GS-154 NFP Pre-News Range Break-and-Hold
- Instrument: Both
- Timeframe: M5
- Entry trigger: Mark 90-min pre-NFP range. No entry first 15 min. If price breaks range, retests edge from outside, and M5 body closes holding, enter in break direction (silver only if gold confirms same direction).
- SL logic: Inside range, beyond retest low/high + buffer; gold $8–12, silver $0.35–0.60. $25 risk.
- TP / RR: Range height projection, capped at RR 1:2.3, floor 1:1.8.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): NFP day 17:45–23:30 / 18:45–00:30 PKT.
- Source: [Gold News Trading Strategy: A Calm, Repeatable Playbook](https://smartgoldtrade.com/blog/master-gold-news-trading-nfp-cpi-fomc-strategies/)

### GS-155 NFP Revision Flip
- Instrument: Gold
- Timeframe: M15
- Entry trigger: Headline beats/misses but prior-2-month revision ≥75k opposite flips net surprise; if initial 5-min move reverses fully through pre-news price within 30 min, enter in revision direction on M15 close through pre-news level.
- SL logic: Beyond initial spike extreme, max $15. $25 risk sizing.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): NFP day first 2 hours post-print.
- Source: [Gold News Trading Strategy: A Calm, Repeatable Playbook](https://smartgoldtrade.com/blog/master-gold-news-trading-nfp-cpi-fomc-strategies/)

### GS-156 FOMC Statement Whipsaw Fade
- Instrument: Gold
- Timeframe: M15
- Entry trigger: Fully-priced decision (FedWatch ≥85% one outcome pre-meeting); statement candle sweeps both sides of pre-FOMC range and closes back inside. Fade the second sweep extreme on M15 rejection close toward range midpoint.
- SL logic: Beyond sweep extreme + $3, cap $16. $25 risk.
- TP / RR: Range midpoint then opposite edge; require RR ≥1:1.8 to midpoint+extension.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): FOMC 23:15–02:30 / 00:15–02:30 PKT — hard flat 02:45, no holding into press-conference tail past cutoff.
- Source: [How I Trade Gold Around CPI, NFP and FOMC (Real Examples)](https://www.tradingview.com/chart/XAUUSD/i8NJc6un-How-I-Trade-Gold-Around-CPI-NFP-and-FOMC-Real-Examples/)

### GS-157 FOMC Press-Conference Trend (Second Window)
- Instrument: Gold
- Timeframe: M5 / M15
- Entry trigger: Ignore statement move; during Chair Q&A (30 min after statement), if DXY breaks its statement-window range and gold M15 closes outside its range opposite DXY, enter pullback in that direction.
- SL logic: Beyond Q&A swing, $10–15. $25 risk.
- TP / RR: RR 1:1.8 minimum given late hour; exit by time if TP not hit by 02:30 PKT.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): FOMC night 23:30–02:30 / 00:30–02:30 PKT only — shortest window, halve expectations.
- Source: [Gold News Trading Strategy: A Calm, Repeatable Playbook](https://smartgoldtrade.com/blog/master-gold-news-trading-nfp-cpi-fomc-strategies/)

### GS-158 FOMC Dot-Plot / SEP Surprise
- Instrument: Both
- Timeframe: H1 (next-day follow-through)
- Entry trigger: SEP median dot shifts ≥25bp vs prior SEP opposite to market pricing; next London session, enter gold (silver if ratio <85) on H1 pullback hold in dot direction (hawkish dots = short).
- SL logic: Beyond London swing, gold $12–15. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): Day after SEP FOMC, 12:30–22:00 PKT.
- Source: [Global Markets Steady as Fed Decision Looms, Options Brace for Volatility Crush and Guidance Shock](https://www.vtmarkets.io/en-ca/live-updates/global-markets-steady-as-fed-decision-looms-options-brace-for-volatility-crush-and-guidance-shock/)

### GS-159 Core PCE Surprise (Fed's Preferred Gauge)
- Instrument: Gold
- Timeframe: M15
- Entry trigger: Core PCE m/m ≥0.1pp from consensus; wait 15 min, enter second-phase continuation if gold + DXY confirm (soft PCE long gold). Skip if CPI already moved gold >$30 same week in same direction (priced in).
- SL logic: Beyond post-print swing, $9–13. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): PCE day 17:45–23:00 / 18:45–00:00 PKT.
- Source: [Gold News Today: XAUUSD Before & After NFP, CPI and Fed](https://akorderflow.com/news/)

### GS-160 PPI-to-PCE Pipeline Front-Run
- Instrument: Gold
- Timeframe: M15
- Entry trigger: PPI components feeding PCE (healthcare, airfares, financial services) imply soft/hot PCE before PCE day; if core PPI surprises ≥0.2pp and gold breaks pre-news range with DXY confirming after 15 min, enter retest.
- SL logic: Beyond range edge, $8–12. $25 risk.
- TP / RR: RR 1:1.8–2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): PPI day 17:45–22:00 / 18:45–23:00 PKT.
- Source: [US PPI and Retail Sales Preview: Christmas Test, Jan 2027](https://admiralmarkets.com/analytics/traders-blog/us-ppi-retail-sales-preview-january-2027)

### GS-161 Retail Sales Growth Scare / Goldilocks
- Instrument: Gold
- Timeframe: M15
- Entry trigger: Retail sales ex-autos miss ≥0.4pp (growth scare) + US10Y falls ≥5bp in 30 min = long gold on M15 range break; beat ≥0.4pp + yields up = short. No yield confirmation = no trade.
- SL logic: Beyond swing, $8–12. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): Release day 17:45–23:00 / 18:45–00:00 PKT.
- Source: [Gold News Today: XAUUSD Before & After NFP, CPI and Fed](https://akorderflow.com/news/)

### GS-162 ISM Prices-Paid Stagflation Long
- Instrument: Both
- Timeframe: H1
- Entry trigger: ISM Manufacturing/Services headline <50 (contraction) AND prices-paid >55 (sticky inflation) same print = stagflation cell; long gold on H1 close above pre-print high, silver only on gold confirmation.
- SL logic: Below pre-print low, gold $10–14. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): ISM day 19:15–02:00 / 20:15–02:00 PKT (10:00 ET release).
- Source: [Hard-Asset Monitor](https://www.activeedgehealth.com/static/fed_monitor.html)

### GS-163 Jobless Claims / JOLTS Labour-Cooling Sequence
- Instrument: Gold
- Timeframe: M15
- Entry trigger: Initial claims >4-week average by ≥25k for 2 consecutive weeks OR JOLTS openings miss ≥500k; long gold on London/NY pullback hold that day if DXY below prior day low.
- SL logic: Beyond pullback swing, $9–13. $25 risk.
- TP / RR: RR 1:1.8.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): Thu claims day 17:45–23:00 / 18:45–00:00 PKT.
- Source: [Fed Watch: Fed Rate Hike & Cut Probabilities by FOMC Meeting | MacroFinance](https://macrofinance.ai/fed-watch/)

### GS-164 Fed Speaker Hawk/Dove Repricing Fade-or-Follow
- Instrument: Gold
- Timeframe: M5 / M15
- Entry trigger: Scheduled Chair/Vice-Chair speech shifts next-meeting FedWatch odds ≥10pp within 1 hour; enter gold in repricing direction (dovish shift long) on M15 pullback, only if move so far < $20 (not exhausted).
- SL logic: Beyond speech-window swing, $8–12. $25 risk.
- TP / RR: RR 1:1.8.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): Speech window +2h, never after 02:30 PKT entry.
- Source: [Fed Watch: Fed Rate Hike & Cut Probabilities by FOMC Meeting | MacroFinance](https://macrofinance.ai/fed-watch/)

### GS-165 FOMC Minutes Delayed Reaction
- Instrument: Gold
- Timeframe: M15 next session
- Entry trigger: Minutes (14:00 ET, 3 weeks post-FOMC) reveal dissent/tilt not in statement; if gold closes H1 outside prior-day range in tilt direction next London session, enter retest. Minutes-night itself usually too late vs cutoff — do not chase.
- SL logic: Beyond range edge, $10–14. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): Next day 12:30–22:00 PKT.
- Source: [Options Before FOMC and CPI: How Options Price Macro Events](https://www.optionspro.com/learn/specialty-modules/options-around-fomc-cpi-jobs-report)

### GS-166 Real-Yield (TIPS) Downtrend Pullback Long
- Instrument: Gold
- Timeframe: H4 bias, M15 entry
- Entry trigger: 10Y TIPS yield 20-day rate-of-change falling and yield makes lower high on day; long gold pullback to prior session support with M15 bullish close. Bias only — no long if TIPS rising that day.
- SL logic: Below support, $10–15 (noise band). $25 risk.
- TP / RR: Prior session high, RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): London–NY 12:30–02:00 PKT.
- Source: [How to Trade Gold (XAUUSD) 2026: Macro Trader's Institutional Guide](https://kenmacro.com/how-to-trade-gold-xauusd-2026/)

### GS-167 Real-Yield Spike Short (Hawkish Repricing)
- Instrument: Gold
- Timeframe: M15
- Entry trigger: 10Y real yield rises ≥8bp intraday + DXY up on day; short gold rally into prior support-turned-resistance on M15 rejection close. Skip if gold refuses to make lower low despite yield spike (divergence = absorption).
- SL logic: Above resistance + $2, $9–13. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT.
- Source: [Gold Macro Drivers: TIPS Yields, DXY & Reserve Flow Playbook](https://meridiandesk.ink/guides/gold-xauusd-macro-playbook-tips-real-yields-dxy-reserve-flows)

### GS-168 Breakeven-Expansion Long (Nominal Up, Real Flat)
- Instrument: Gold
- Timeframe: H1
- Entry trigger: 10Y nominal yield rises but breakeven (T10YIE) rises equally/faster so real yield flat/down; long gold H1 range break — inflation-expectations bid, not rate headwind.
- SL logic: Below breakout base, $10–14. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT.
- Source: [Gold Macro Drivers: TIPS Yields, DXY & Reserve Flow Playbook](https://meridiandesk.ink/guides/gold-xauusd-macro-playbook-tips-real-yields-dxy-reserve-flows)

### GS-169 DXY Breakdown Confirmation Long
- Instrument: Both
- Timeframe: H1 / M15
- Entry trigger: DXY H1 closes below prior week low / key support; long gold on M15 pullback hold same session (silver second, smaller). Invalid if DXY reclaims level within 2 H1 closes.
- SL logic: Below pullback swing, gold $10–14. $25 risk.
- TP / RR: RR 1:2.0–2.3.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT.
- Source: [Gold and DXY Correlation: Real Yields and SMT | XAU Pro Academy](https://xauproacademy.com/gold-dxy-correlation)

### GS-170 DXY–Gold SMT Divergence Reversal
- Instrument: Gold
- Timeframe: M15
- Entry trigger: DXY sweeps session high but gold holds above its session low (failed confirmation), then gold M15 displacement close up leaving FVG / BOS. Long retest of displacement origin.
- SL logic: Below protected gold low, $8–12. $25 risk.
- TP / RR: Session high, RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): London/NY 12:30–23:00 PKT; mirror for shorts.
- Source: [Gold and DXY Correlation: Real Yields and SMT | XAU Pro Academy](https://xauproacademy.com/gold-dxy-correlation)

### GS-171 Dovish/Hawkish Regime Matrix Alignment
- Instrument: Gold
- Timeframe: H4 bias, M15 entry
- Entry trigger: Real yields + DXY both falling (dovish repricing) = long-only day, buy M15 pullbacks; both rising = short-only day, sell rallies. Conflicted matrix = half frequency, real-yield direction wins.
- SL logic: Structural, $10–15. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): Bias set 12:30 PKT, entries to 02:00 PKT.
- Source: [How to Trade Gold (XAUUSD) 2026: Macro Trader's Institutional Guide](https://kenmacro.com/how-to-trade-gold-xauusd-2026/)

### GS-172 Copper/Gold Growth-vs-Safety Rotation
- Instrument: Silver
- Timeframe: H1 / Daily bias
- Entry trigger: Copper/gold ratio rises off <20th percentile (growth returning) + copper H1 higher high; long silver (industrial beta) on pullback, prefer silver over gold. Ratio falling to new low = avoid silver longs, gold only.
- SL logic: Below pullback swing, silver $0.40–0.70. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT.
- Source: [Commodity Ratios, Spreads and Correlations | Moby](https://moby.co/commodities/relationships)

### GS-173 Gold/Oil Extreme + Oil Shock Classification
- Instrument: Gold
- Timeframe: H1
- Entry trigger: Oil spikes ≥3% with copper falling (supply shock, not demand) + breakevens up; long gold H1 break (stagflation hedge). Oil up WITH copper (demand shock) = no gold long, risk-on.
- SL logic: Below H1 base, $11–15. $25 risk.
- TP / RR: RR 1:1.8.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT.
- Source: [The intermarket “rules” your charts assume, re-tested · foxalgo.io](https://www.foxalgo.io/research/intermarket-relationships-that-broke)

### GS-174 GDX Miners Lead Breakout
- Instrument: Gold
- Timeframe: Daily bias, M15 entry
- Entry trigger: GDX closes above 3-session high / GDX:gold ratio above 9-day EMA while gold still below its equivalent high; long gold next session on M15 pullback hold. Miners lagging gold rally = no chase.
- SL logic: Below pullback swing, $10–14. $25 risk.
- TP / RR: Gold prior high, RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 18:30–02:00 PKT (US equity hours overlap).
- Source: [Gold vs Gold Miners: When GDX Signals a Breakout or a Trap](https://discoveryalert.com/analysis/gold-vs-gold-miners-gdx/)

### GS-175 Shanghai Premium Physical-Bid Long
- Instrument: Gold
- Timeframe: H1, Asia session
- Entry trigger: SGE premium ≥+0.8% over LBMA for 2+ days (strong China physical demand/quota tightness) + Asia session gold holds above prior day low; long London-open pullback. Premium negative (<-0.3%) = skip Asia longs.
- SL logic: Below Asia low, $9–13. $25 risk.
- TP / RR: RR 1:1.8–2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 08:00–16:00 PKT (Asia into London).
- Source: [Shanghai Gold Premium Today: +0.5% Over London | The Vault Report](https://thevaultreport.com/tools/shanghai-premium)


### GS-176 COT Crowded-Long Exhaustion Fade
- Instrument: Gold
- Timeframe: Daily bias, H1 entry
- Entry trigger: Managed-money net long >80th–95th percentile of 3y (or >200k contracts) AND gold stalls/fails new high on bullish news; short H1 lower-high rejection next session. COT alone never triggers — needs price failure + catalyst.
- SL logic: Above stall high, $11–15. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): Mon–Tue after Fri COT release, 12:30–02:00 PKT.
- Source: [The COT report, positioning as a signal · Gold: A Trader's Book — GoldIntel Live](https://www.goldintel.live/book/cot-report)

### GS-177 COT Capitulation Long (Spec Short Extreme)
- Instrument: Both
- Timeframe: Daily bias, M15 entry
- Entry trigger: Managed-money net <20th percentile / net short extreme AND gold stops falling on bearish news (higher low); long M15 BOS retest — short-covering fuel.
- SL logic: Below higher low, gold $10–14. $25 risk.
- TP / RR: RR 1:2.0–2.3.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT.
- Source: [Positioning data: reading the COT report](https://macro-terminal.app/academy/positioning/positioning-data-reading-the-cot-report)

### GS-178 COT Gross-Short Surge Squeeze
- Instrument: Gold
- Timeframe: H1
- Entry trigger: Gross shorts surge week-on-week into a gold rally (fresh shorts fighting trend) while price holds above prior week high; long H1 pullback — squeeze fuel if trend continues.
- SL logic: Below pullback swing, $10–14. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT.
- Source: [Positioning data: reading the COT report](https://macro-terminal.app/academy/positioning/positioning-data-reading-the-cot-report)

### GS-179 Open-Interest Divergence (Short-Covering Rally Fade)
- Instrument: Gold
- Timeframe: H1
- Entry trigger: Gold rises 3+ days while COMEX open interest falls (rally = short covering, not new buying) and price reaches prior resistance; short H1 rejection, or at minimum no longs. Rising OI + rising price = opposite, trend longs allowed.
- SL logic: Above resistance, $10–13. $25 risk.
- TP / RR: RR 1:1.8.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT.
- Source: [Positioning data: reading the COT report](https://macro-terminal.app/academy/positioning/positioning-data-reading-the-cot-report)

### GS-180 ETF Inflow Confirmation Pullback
- Instrument: Gold
- Timeframe: Daily bias, M15 entry
- Entry trigger: GLD+GLDM net inflows 3+ consecutive days / positive month-to-date while gold in uptrend; buy M15 pullbacks only (flows confirm, never predict). Outflow regime = pullback longs banned.
- SL logic: Below pullback swing, $10–14. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT.
- Source: [Gold ETF Flows Tracker: Monthly Inflows, Outflows, Holdings](https://www.xauusdglobal.com/tools/gold-etf-flows-tracker/)

### GS-181 ETF Inflow-into-Weakness Dip Buy
- Instrument: Gold
- Timeframe: H1
- Entry trigger: Gold down ≥3% over ~1 week but GLD holdings rise (buying the dip, no capitulation outflow); long first H1 higher-low + BOS. If outflows accelerate instead, stand aside.
- SL logic: Below dip low, $11–15. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT.
- Source: [Gold ETF GLD: inflows as price falls | LoMarket Journal](https://lomarket.de/en/journal/gold-etf-gld-inflows-gold-price-analysis/)

### GS-182 Central-Bank Buying Floor Dip Buy
- Instrument: Gold
- Timeframe: Daily bias, H1 entry
- Entry trigger: PBOC/WGC data show continued net central-bank buying (e.g. streak of monthly additions, quarterly >200t) AND gold dips ≥5% from recent high into prior support; long H1 reversal close — structural bid floor. Pause in PBOC buying at record prices = reduce long bias.
- SL logic: Below support, $12–16. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 08:00–02:00 PKT, intraday only despite structural theme.
- Source: [PBOC Gold Buying Hits 25 Months as November Purchase Slows | Capital Times](https://capitaltimes.asia/economy/central-banks/pboc-gold-25th-month-november-purchase-slows/)

### GS-183 VIX Risk-Off With Real-Yield Gate
- Instrument: Gold
- Timeframe: M15 / H1
- Entry trigger: VIX jumps ≥15% intraday / S&P -1.5% AND real yields falling (haven bid real); long gold M15 break. If VIX up but real yields/DXY up too, gold often falls with stocks — no long (broken safe-haven regime).
- SL logic: Below breakout base, $10–14. $25 risk.
- TP / RR: RR 1:1.8.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): US hours 18:30–02:00 PKT.
- Source: [Why Gold Fell 13% While Fear Jumped](https://www.trefis.com/stock/spx/articles/626079/why-gold-fell-nearly-17-while-fear-jumped/2026-11-18)

### GS-184 January / Chinese New Year Seasonal Long Bias
- Instrument: Both
- Timeframe: Daily bias, M15 entry
- Entry trigger: Late Dec–Jan (CNY stocking + portfolio reset, historically strongest gold month ~+1.5–2.5%); long-only pullbacks while price above 20-day EMA. Seasonal is tailwind filter, never standalone entry.
- SL logic: Below pullback swing, gold $10–14. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 08:00–02:00 PKT in window.
- Source: [Seasonality and the gold calendar · Gold: A Trader's Book — GoldIntel Live](https://www.goldintel.live/book/seasonality)

### GS-185 Aug–Sep Diwali Pre-Buying Long Bias
- Instrument: Gold
- Timeframe: Daily bias, H1 entry
- Entry trigger: Aug–Sep jeweller stockpiling ahead of Diwali/wedding season; buy H1 pullbacks above 20-day EMA, extra weight if Indian premium positive. Exit bias after Diwali (Oct post-festival fade risk).
- SL logic: Below swing, $10–14. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 08:00–02:00 PKT in window.
- Source: [Gold Seasonality — Diwali, Chinese New Year, and the Q1 Pattern](https://thegoldprice.net/guides/gold-seasonal-cycles)

### GS-186 Post-Diwali / March Seasonal Fade
- Instrument: Gold
- Timeframe: H1
- Entry trigger: Post-Diwali Oct or March (historically weak, post-CNY lull) + gold below 20-day EMA; short H1 rallies into resistance only. No shorts against strong macro dovish regime.
- SL logic: Above resistance, $10–13. $25 risk.
- TP / RR: RR 1:1.8.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT in window.
- Source: [Gold Seasonality — Diwali, Chinese New Year, and the Q1 Pattern](https://thegoldprice.net/guides/gold-seasonal-cycles)

### GS-187 Sep–Feb Strong Window vs Mar–Aug Soft Window Filter
- Instrument: Both
- Timeframe: Daily bias
- Entry trigger: Sep–Feb: allow full long frequency on pullbacks. Mar–Aug (ex-Aug): require extra confirmation (DXY down + real yields down) for longs, prefer shorts/rallies fade. Applied as gate on other setups, logged as GS-187 when it is the deciding filter.
- SL logic: Per underlying entry, gold $10–14. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): All sessions in window.
- Source: [Seasonality and the gold calendar · Gold: A Trader's Book — GoldIntel Live](https://www.goldintel.live/book/seasonality)

### GS-188 Silver January Seasonal Spike (With Volatility Cap)
- Instrument: Silver
- Timeframe: Daily bias, M15 entry
- Entry trigger: January (silver's strongest avg month, ~+4–5.5% but huge variance); long silver pullbacks only if gold also above 20-day EMA and ratio <90. Skip if silver already +10% MTD (exhaustion).
- SL logic: Silver $0.50–0.80 (wider, fewer oz). $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT in January.
- Source: [Silver seasonality: monthly returns, best and worst months, the average year | Exchanges.com](https://exchanges.com/seasonality/silver)

### GS-189 Silver June Weakness Short Bias
- Instrument: Silver
- Timeframe: H1
- Entry trigger: June (silver weakest avg month ~-2 to -3%) + ratio rising (silver underperforming gold); short silver H1 rallies, or long-gold/short-silver pair. No silver dip-buys in June without COT capitulation.
- SL logic: Above rally swing, silver $0.45–0.70. $25 risk.
- TP / RR: RR 1:1.8.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT in June.
- Source: [Silver seasonality (XAG/USD): best and worst months](https://www.tradesiderterminal.com/en/seasonality/silver/)

### GS-190 Friday Hedge Bid / Monday Weakness
- Instrument: Gold
- Timeframe: H1
- Entry trigger: Friday NY session: long pullback hold into weekend-hedge bid if weekly trend up (close by 02:45 PKT regardless — no weekend hold). Monday Asia: fade Friday high sweep if Monday M15/H1 rejection (Monday weakness pattern).
- SL logic: Beyond swing, $9–13. $25 risk.
- TP / RR: RR 1:1.8.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): Fri 18:30–02:30 PKT; Mon 05:00–12:00 PKT.
- Source: [Gold Price Seasonality: Why January Surges and September Drops](https://copi-tools.com/blog/xauusd-anomaly/)

### GS-191 Month-End / Quarter-End Rebalancing Flow
- Instrument: Gold
- Timeframe: H1
- Entry trigger: Last 2 trading days of month/quarter: if gold down MTD while equities up (rebalancing buy-gold flow expected) long H1 higher-low; if gold up strongly MTD, fade H1 exhaustion at resistance (profit-taking/rebalance sell).
- SL logic: Beyond swing, $10–14. $25 risk.
- TP / RR: RR 1:1.8.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): Month-end days 12:30–02:00 PKT.
- Source: [Seasonality and the gold calendar · Gold: A Trader's Book — GoldIntel Live](https://www.goldintel.live/book/seasonality)

### GS-192 Gold/Silver Ratio >90 Silver Cheap (Pair)
- Instrument: Both
- Timeframe: Daily bias, H1 entry
- Entry trigger: GSR ≥90 (fear extreme, silver historically cheap); long silver + short gold dollar/ATR-matched, entered intraday on silver H1 higher-low. Exit basket at GSR <80 intraday move, basket SL, or 02:30 PKT flat — re-enter next day only if still ≥88.
- SL logic: Basket SL $25 total (both legs combined). Emergency exit if GSR extends ≥97.
- TP / RR: Basket TP $45–55 (RR 1:1.8–2.2 on basket risk).
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT.
- Source: [Gold/Silver Ratio Strategy: Backtest & Results | Fractiz](https://www.fractiz.com/strategies/gold-silver-ratio/)

### GS-193 Gold/Silver Ratio <50 Gold Cheap (Pair)
- Instrument: Both
- Timeframe: Daily bias, H1 entry
- Entry trigger: GSR ≤50 (silver euphoric, gold cheap); long gold + short silver ATR-matched on gold H1 pullback hold. Avoid middle zone 50–80 entirely for ratio trades.
- SL logic: Basket SL $25 total; emergency GSR ≤44.
- TP / RR: Basket TP $45–55, RR 1:1.8–2.2.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT.
- Source: [Gold Silver Ratio Trading: Mean Reversion | Traders Agency](https://ta.publishernetwork.com/blog/gold-silver-ratio-trading-mean-reversion)

### GS-194 GSR Z-Score ±2 Mean Reversion (Intraday)
- Instrument: Both
- Timeframe: M15 (50-bar ratio)
- Entry trigger: 50-bar GSR z-score ≥+2.0 with gold-silver 50-bar correlation ≥0.80: sell gold + buy silver ATR-matched. Z ≤-2.0: reverse. No trade if correlation <0.80.
- SL logic: Basket SL $25; emergency z ≥±3.5 immediate close. $25 risk sizing per basket.
- TP / RR: Z back inside ±0.5 or basket +$45–55, RR 1:1.8–2.2; time-stop same day 02:30 PKT.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 08:00–02:00 PKT, pause ±30 min around CPI/NFP/FOMC.
- Source: [The XAU/XAG Ratio Hedge Strategy — Complete Guide](https://www.forexfactory.com/thread/post/15848091)

### GS-195 COMEX Registered Silver Drain Squeeze Long
- Instrument: Silver
- Timeframe: Daily bias, H1 entry
- Entry trigger: COMEX registered (deliverable) silver falls ≥15% in 30 days / registered <30% of total vault AND silver holds above prior week low; long H1 pullback — physical tightness squeeze risk. Bias only, price must confirm.
- SL logic: Below swing, silver $0.50–0.80. $25 risk.
- TP / RR: RR 1:2.0–2.3 (squeeze asymmetry).
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT.
- Source: [Tearing apart the COMEX silver vault drain](https://thedailybreakdown.com/p/tearing-apart-the-comex-silver-vault-drain)

### GS-196 CME Margin-Hike Liquidation Fade (Silver)
- Instrument: Silver
- Timeframe: H1
- Entry trigger: CME raises silver margins after parabolic run; silver drops ≥8% in 2 sessions on forced liquidation then H1 capitulation wick + higher low; long reversal close, half frequency (falling knife risk).
- SL logic: Below capitulation low, silver $0.60–0.90, fewer oz. $25 risk.
- TP / RR: RR 1:2.0 to 38–50% retrace of drop.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 18:30–02:00 PKT.
- Source: [Silver’s solar demand story was oversold](https://goldsquawk.com/reports/148335-silver-s-solar-story-was-oversold-the-crash-from-100-just-proved-it)

### GS-197 Solar Thrifting / Industrial Downgrade Short Silver vs Gold
- Instrument: Both
- Timeframe: Daily bias, H1 entry
- Entry trigger: Silver Institute/Metals Focus cuts PV silver demand forecast (thrifting/substitution, installation slowdown) AND GSR rising; short silver rallies or short-silver/long-gold pair intraday. Reverse if forecast raised.
- SL logic: Basket/single SL $25 total; silver leg $0.45–0.70.
- TP / RR: RR 1:1.8–2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT in weeks after forecast release.
- Source: [Silver’s solar demand story was oversold](https://goldsquawk.com/reports/148335-silver-s-solar-story-was-oversold-the-crash-from-100-just-proved-it)

### GS-198 AI/E&E + EV Industrial Floor Dip Buy (Silver)
- Instrument: Silver
- Timeframe: H1
- Entry trigger: Silver down ≥15% from high (industrial floor intact: E&E/data-centre/EV demand, multi-year deficit) + copper stabilises (higher low) + GSR >80; long silver H1 BOS retest.
- SL logic: Below BOS base, silver $0.50–0.75. $25 risk.
- TP / RR: RR 1:2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT.
- Source: [Silver price: A market crash and strong demand in Asia—what’s next?](https://news.metal.com/newscontent/2V4MUNAJ324DKIBAST4H2MAOULOEQKOIQGFYJ7Y-silver-price-a-market-crash-and-strong-demand-in-asiawhats-next)

### GS-199 Shanghai Silver Premium / Asia Physical Bid
- Instrument: Silver
- Timeframe: H1, Asia session
- Entry trigger: Shanghai silver premium ≥$1.50–2.00/oz over spot (urgent China industrial buying) + Asia session silver higher low; long London-open pullback. Premium collapsing to <$0.50 = exit bias.
- SL logic: Below Asia low, silver $0.40–0.65. $25 risk.
- TP / RR: RR 1:1.8–2.0.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 06:00–16:00 PKT.
- Source: [Silver price: A market crash and strong demand in Asia—what’s next?](https://news.metal.com/newscontent/2V4MUNAJ324DKIBAST4H2MAOULOEQKOIQGFYJ7Y-silver-price-a-market-crash-and-strong-demand-in-asiawhats-next)

### GS-200 Silver COT Net-Short + Physical Deficit Squeeze
- Instrument: Silver
- Timeframe: Daily bias, M15 entry
- Entry trigger: COMEX managed money net short (deepest in 1y+) WHILE registered inventories draining / deficit narrative intact AND silver M15 BOS up through prior day high; long retest — paper short vs physical tightness squeeze.
- SL logic: Below retest low, silver $0.45–0.70. $25 risk.
- TP / RR: RR 1:2.0–2.3.
- Session (PKT times; note halal rule: all positions closed by 02:45 PKT, no entries 02:30-03:15 PKT): 12:30–02:00 PKT.
- Source: [Tearing apart the COMEX silver vault drain](https://thedailybreakdown.com/p/tearing-apart-the-comex-silver-vault-drain)

---

## Coverage / gaps
- Count: 50 setups, GS-151–GS-200 (News 151–165, Fundamental/Intermarket 166–175, Sentiment 176–183, Seasonal 184–191, Silver-specific/Ratio 192–200).
- Every setup cites a real source found via browser.search (3 opened in full: SmartGoldTrade news playbook, KenMacro institutional guide, ForexFactory ratio hedge). No Reddit/Quora/Medium/Substack result surfaced with a usable mechanical setup in these searches — sources are articles/blogs/forums/trackers instead; do not claim Reddit/Quora coverage for this part.
- Seasonal/COT/ETF/central-bank/COMEX themes are inherently multi-day in sources; translated here to intraday bias+trigger with mandatory 02:45 PKT flat, per halal rule. Expect lower frequency (COT weekly, seasonal windows, ratio extremes rare) — these are filters/occasional setups, not daily volume.
- FOMC press-conference setups (GS-156/157) have the tightest halal window; in EST months entry window is ~2h before cutoff.
