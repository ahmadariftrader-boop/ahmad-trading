# Strategies — kept list + GS setups (from Mon 2026-12-28)

CANONICAL RULES — GOLD+SILVER PLAN (Muhammad, Sun 2026-12-27 evening PKT, effective Mon 2026-12-28; supersedes maximum-trades mode, the Christmas exception, and every earlier system):
UPDATE Wed 2026-12-30 21:08 PKT (Muhammad 'ok kar do change', effective Thu 2026-12-31): Daily Bias LIVE gate + max 2 open total + daily stop realized -$50 (~-EUR 43) + 13:00 PKT se pehle nayi entry nahi. Purana H1-only EMA50 trend gate 28-30 Dec 2026 raha; 31 Dec se Daily Bias gate hai. Baaki gold+silver plan same: kept S + GS-001..200, Premium separate, $25 risk, volume steps, breakeven, halal close. Flip-closer shadow record-only jaari.
- Demo only: Spotware 5944336 (EUR). Never live, never IC Markets 10128681. Never share password/API key/login. Never ask Muhammad for approval in runs.
- INSTRUMENTS: GOLD AND SILVER ONLY — XAUUSD (symbolId 41) and XAGUSD (symbolId 42, digits 2, pipPosition 2). FOREX TRADING IS STOPPED: never execute EURUSD/GBPUSD/USDJPY/AUDUSD/USDCAD/EURJPY/GBPJPY/USDCHF/NZDUSD/EURGBP or any other forex pair. Confirm gold AND silver on cTrader spot before entry, never public feed alone.
- KEPT STRATEGIES (only these old strategies stay ON, from gold data 9-24 Dec): S31 (5 gold trades, 60%, +3.97R), S76 (8, 57%, +5.18R), S08 (+4.60R), S07 (+3.04R), S126 (+4.07R), S78 (+4.04R), S26 (+2.04R), S101 (+2.03R), S121 (+2.01R), S24 (1 gold win). ALL other S01-S150 strategies are OFF — do not execute them.
- GS SETUPS ON from Mon 2026-12-28: GS-001..GS-200 research complete (200 setups, sources cited), file automation/GOLD-SILVER-SETUPS-200.md. Trade them on gold/silver under universal rules above; journal by GS number; review results after one week with Muhammad.
- PREMIUM SETUPS cluster (Muhammad, Sun 2026-12-27 19:13 PKT): GS-050, GS-053, GS-067, GS-128, GS-139, GS-146 are named PREMIUM SETUPS and monitored SEPARATELY. Backtest basis 9-24 Dec (trend filter H1 EMA50, max 2 open, -$50 daily stop — historical backtest wording, not the live gate): 34 trades, 24W/10L, +$818, $10,000 -> $10,818 (+8.2%), worst day -$26; selected on same data, no guarantee. Naming/monitoring only: live scope from Thu 2026-12-31 is gold+silver, kept S + GS-001..200 all ON, Daily Bias LIVE gate (below), max 2 open total, daily stop realized -$50 (~-EUR 43), $25 risk, RR 1:1.8-2.3, halal close 02:30 PKT; do NOT narrow to premium only. Every premium trade journal entry tagged PREMIUM; reports show premium cluster separately (trades, W/L, net $/R, day + cumulative from Mon 2026-12-28) distinct from overall result.
- SHADOW MONITORING — UPDATED Wed 2026-12-30 21:08 PKT, effective Thu 2026-12-31: Daily Bias is now LIVE (see DAILY BIAS LIVE GATE below), it is NO LONGER shadow-only. Flip-closer shadow variant E jaari hai, record-only: jo trade age>=1h ho aur MFE>0.5R tak gaya ho, har 15min check karo; agar current profit <=0.25R ya MFE ke 50% se neeche aa jaye, AUR M15 close EMA20 ke opposite side par ho, AUR RSI/MACD opposite hon, to would-be close log karo (price, time PKT, profit R/$) aur baad mein actual result se muqabla likho. Flip-closer shadow KABHI live trade close NAHI karega — sirf log/monitor hai. Daily Bias live decisions (bias per symbol, allowed/blocked + wajah) aur flip-closer would-be closes automation/shadow-monitor/YYYY-MM-DD.md mein log karo. Reports: Live (Daily Bias gate ke saath) | Flip-closer hota to; Premium cluster hamesha separate. (28-30 Dec ka purana shadow comparison — Live | Daily Bias hota to | Flip-closer hota to | Dono hote to — history hai, un dinon ke files mein waisa hi rahega.)
- EXECUTION (updated Wed 2026-12-30 21:08 PKT, effective Thu 2026-12-31): Mon-Fri, lekin 13:00 PKT se pehle KOI nayi entry nahi (Daily Bias pehle fix hoga). 13:00 PKT ke baad jab kept/new setup gold ya silver par bane aur Daily Bias gate + H4-agree pass kare, tab hi entry. MAX 2 OPEN TOTAL (gold+silver mila kar) — 2 open hon to nayi entry nahi, chahe setup kitna hi saaf ho; stacking max-2 ke andar hi, us se oopar nahi. DAILY STOP: din ka realized net -$50 (~-EUR 43) ya us se neeche ho jaye to us din KOI nayi entry nahi (open trades breakeven/halal rules se manage honge). Per scan/wake entries bhi max-2-total aur daily-stop ke andar hi hongi. Anti-exact-duplicate: no identical instrument+strategy+direction at same level while identical trade open. ClientOrderId must be setup-derived, never a shared counter: MUSE-GS-YYYYMMDD-<instrument>-<strategy>-<HHMM>-<direction>. Label MUSE-GS.
- DAILY BIAS LIVE GATE, NO COUNTER-BIAS TRADES (Muhammad, Wed 2026-12-30 21:08 PKT 'ok kar do change', effective Thu 2026-12-31; purana H1-only EMA50 trend gate Mon-Wed 28-30 Dec 2026 raha, 31 Dec se Daily Bias gate hai — H1-only gate ab live rule NAHI): roz 13:00 PKT per symbol (XAUUSD alag, XAGUSD alag, cTrader get_trendbars se) Daily Bias fix karo — (a) H4 last closed close vs H4 EMA50, aur (b) prev day close vs Daily EMA20. Dono up = BUY-only din us metal par; dono down = SELL-only din; conflict (ek up, ek down) YA H1 ADX<20 = RANGING, us metal par us din NO TRADE. 13:00 PKT se pehle nayi entry nahi. Entry ke waqt H4 direction bhi setup direction se agree hona lazmi hai (H4 last closed close vs H4 EMA50 entry waqt dobara check) — agree na ho to entry skip. Bias/H4/ADX data unavailable ya EMA/ADX ke liye bars insufficient hon to DO NOT ENTER (fail safe) aur journal mein log karo. Har blocked/allowed decision journal scan note + shadow-monitor file mein log karo (setup, instrument, direction, bias, H4/EMA values, wajah). Wajah: Mon 28 Dec live 6 trades 0W/6L net EUR -115.80, Daily Bias shadow hota to EUR -56.49 (bachat EUR +59.31); Tue 29 Dec dono metals ranging, live 6 trades 0W/6L net EUR -129.35, Daily Bias shadow saari 6 block karta, net EUR 0 (bachat EUR +129.35).
- RISK: account sizing basis $10,000 (not demo balance). Risk $25 per trade (0.25%). Volume from SL distance: ounces = 25 / SL distance in $; cTrader volume = ounces x 100 = 2500 / SL distance. GOLD: rounded DOWN to nearest 100 (1 oz step), minimum volume 100; if computed volume < 100, skip (SL too wide for $25 risk). SILVER XAGUSD volume step is 5000 (learned Mon 2026-12-28, non-multiple volume rejected TRADING_BAD_VOLUME): round DOWN to nearest 5000, minimum volume 5000, skip if computed volume < 5000; never send silver volume that is not a multiple of 5000. Examples: gold SL $4 -> volume 600 (6 oz, risk $24); gold SL $5 -> 500; silver SL $0.40 -> volume 5000 (risk ~$20); silver SL $0.25 -> 10000 (risk $25). RR target 1:1.8 to 1:2.3 by strategy; TP distance = SL distance x RR. Default if strategy silent: gold SL $4, silver SL $0.40, RR 1:2.
- SL/TP mandatory. relativeStopLoss/relativeTakeProfit = price distance x 100000 (gold SL $4 = 400000; silver SL $0.40 = 40000). Verify every fill immediately with get_positions; amend at once + journal if wrong. BREAKEVEN ENFORCEMENT: every watcher wake and every scan FIRST checks open positions (halal window excepted); any trade at >=+1R profit (R = original SL distance, cTrader price only) gets SL amended to entry at once (resend TP), amended SL verified == entry, journaled; skip if SL already at entry (no duplicate amend); amend/verify failure journaled+reported same wake.
- HALAL RULE, NON-NEGOTIABLE: no interest/swap. Rollover 5:00 PM New York = 03:00 PKT winter. EVERY trading night close ALL open positions starting 02:30 PKT, flat verified by 02:45 PKT, profit or loss. NO new entries 02:30-03:15 PKT. Check PKT time at run start AND immediately before any order; inside 02:30-03:15 open nothing, close anything open. Friday 18:23 PKT close-out still applies (earlier). Weekend flat.
- NO signal recording/scoring except flip-closer shadow-monitor above (record only; Daily Bias ab live gate hai, us ke decisions log honge). Journal EVERY executed trade (setup/strategy, instrument, direction, entry/SL/TP, volume, risk $, result) in today's journal + combined ~/workspace/ahmad-trading/automation/journal/JOURNAL-roman-english.md, Roman English. Reports executed-only + per-strategy/setup win/loss. Balance includes EUR 60,000 top-up; separate it in P/L.
- Session dead: journal one line, report reconnect needed (Muhammad reconnects himself, Spotware Demo 5944336).

---
## SUPERSEDED HISTORY BELOW — do not execute from anything below this line. Forex/maximum-trades wording below is history only.

# Strategies S01 to S150

## Scope — CURRENT (2026-12-22 20:46 PKT, maximum-trades mode)

Strategies S01-S150 are ALL ACTIVE for execution on demo Spotware
5944336, 24h Mon-Fri in all sessions, on all 11 pairs (EURUSD
GBPUSD USDJPY AUDUSD USDCAD EURJPY GBPJPY USDCHF NZDUSD EURGBP +
gold XAUUSD executed too). No trade-count/open/per-pair/
per-currency-direction limits and no daily/weekly loss stop.
Take every setup that forms, including TEST setups (M5-only/
indicator-cross without H4 alignment) marked TEST; S54 is
confirmation-only; break entries within 20 pips of the level,
skip marginal breaks <1 pip and wrong-side-SL breaks;
retest-hold is not a gate; news does not cause skipping. New
repeatable live setups may be added as S151+. Full canonical
rules: DAILY-SYSTEM.md / RULEBOOK.md CURRENT MANDATE section
(2026-12-22). Label MUSE-MAX. No signal recording — journal
every executed trade with its strategy code and win/loss result.


Rebuilt from Claude's strategy library, 2026-12-02 (S01-S12).
S13-S25 added 2026-12-04 evening on Muhammad's instruction: expand
the winning setups from SMC / price-action knowledge so 25 setups
a day can be tested, and the top 10, then top 5, winning setups
can be found out of the 500-setup backtest. S26-S50 added
2026-12-08 evening on Muhammad's instruction: do not stay stuck
on 25 — add more setups, take maximum trades, and if a setup
does not form in 1-2 days, skip it and add the next one.
S51-S150 added 2026-12-10 evening on Muhammad's instruction:
50 are still too few — only 7 of 50 fired in 2 v5 days, 9 trades
in 6 days is not enough data. Add 100 more from scalping,
indicator crosses, sessions, patterns, mean reversion, breakouts
and gold — and take every signal, even M5-only, even without
H4 alignment (marked TEST). The library grows toward 500 from
live setups: any new repeatable pattern the scan finds gets the
next number (S151+) and is logged with its definition.
All trades 0.01 lot on demo, SL and TP mandatory, minimum 1:2 R:R.
Log the strategy code and the reason in every trade comment.

- S01: SMC liquidity sweep + market shift
- S02: Trend pullback — 15m pullback, close above the previous high
- S03: Asian range breakout, London session only
- S04: Asian range fakeout — sweep of the Asia high / low, close back inside
- S05: Previous day high / low sweep
- S06: Break and retest
- S07: Inside-bar breakout (M15 and M5 after the 2026-12-03 loosening)
- S08: Engulfing candle at a level (M15 and M5 after the loosening)
- S09: New York open momentum
- S10: Three strong candles in a row — body at least 50% of the candle
  (loosened from 60% on 2026-12-03)
- S11: Order block / supply-demand retest
- S12: Double bottom / double top
- S13: Fair Value Gap (FVG / imbalance) fill, then market shift in
  the gap's direction
- S14: Order block + FVG confluence — retest where an order block
  and a fair value gap overlap
- S15: Liquidity sweep + engulfing — sweep, then a full engulfing
  candle back inside
- S16: Break of structure on H1 + retest of the broken level
- S17: Trendline break + retest, with H1 trend in the same direction
- S18: Range high / low breakout + retest, London or New York session
  **Break-entry rules (Friday review 2026-12-11 + 2026-12-12):
  entry more than 20 pips past the level — skip; break less
  than 1 pip past the level — skip; SL would sit on the wrong
  side of the broken level — skip or wait for the retest.**
- S19: Previous week high / low sweep
- S20: London open momentum — first 30-minute candle after London
  open, in the direction of the H1 trend
- S21: New York open + Asia range sweep — sweep Asia high/low at
  NY open, close back inside, then shift
- S22: Double top / bottom + neckline break, with a body close
  through the neckline
- S23: Pin bar / rejection wick at a supply-demand zone, wick at
  least twice the body
- S24: Morning star / evening star — 3-candle reversal at a level
- S25: Mitigation — price returns to the origin of the move that
  swept liquidity, in premium / discount extreme, then shifts
- S26: EMA 20/50 crossover — trend continuation in the crossover
  direction, on H1
- S27: EMA pullback — price pulls back to the 20 EMA in a trend,
  then shifts back in the trend direction
- S28: RSI divergence at a zone — price makes a new high/low,
  RSI does not, then shift
- S29: MACD histogram flip at a zone — histogram crosses zero
  in the direction of the H4 trend
- S30: Bollinger squeeze breakout — bands squeeze, then a body
  close outside the band in the H4 trend direction
- S31: Bollinger mean reversion — price tags the outer band at
  a supply/demand zone, then shifts back to the middle band
- S32: ATR expansion breakout — a candle larger than 1.5x ATR
  breaks a level, then the next candle holds above it
- S33: Opening range breakout — first hour high/low breaks,
  with a body close outside the range
- S34: Previous day close retest — price returns to the prior
  day's close, holds or rejects, then shifts
- S35: Round number rejection — 00 / 50 level rejected with a
  wick, then shift
- S36: Fibonacci 61.8% retracement — pullback to the 61.8%
  level of the last swing, then shift in the swing direction
- S37: Fibonacci extension — 127.2% / 161.8% extension reached
  at a zone, then reversal shift
- S38: Head and shoulders / inverse head and shoulders —
  neckline break with a body close
- S39: Triple top / bottom — third test of a level rejected,
  then shift
- S40: Falling / rising wedge breakout — wedge breaks in the
  direction of the H4 trend
- S41: Flag / pennant continuation — flag breaks in the
  direction of the prior move
- S42: Trend channel breakout — price breaks out of a channel
  in the trend direction, with a body close outside
- S43: Support/resistance flip — old resistance retested as
  support (or old support as resistance), holds, then shifts
- S44: London–New York overlap momentum — 13:00–16:00 UTC
  move in the H1 trend direction, after London range
- S45: News spike fade — after a high-impact news spike, price
  returns into the pre-news range and shifts back
- S46: News momentum continuation — news breaks a level and
  the next H1 candle holds beyond it
- S47: Asian high/low breakout at London — second break of the
  Asia range, after the first break failed (fakeout)
- S48: 4H order block + 15m sweep — sweep on M15 inside a 4H
  order block, then shift
- S49: Equal highs / lows liquidity grab — sweep of equal
  highs/lows, close back inside, then shift
- S50: Premium/discount extreme reversal — buy in discount,
  sell in premium, at the extreme of the last swing, with shift

## S51-S100 — scalping (M5) and indicator crosses

M5-only signals count as TEST even without H4 alignment.
Indicator crosses count as TEST even without a zone.

- S51: M5 liquidity sweep + shift — sweep on M5, close back inside
- S52: M5 engulfing at a level — full engulfing candle on M5
- S53: M5 inside-bar breakout — inside bar breaks on M5
- S54: M5 EMA 9/21 crossover — fast EMA crosses slow on M5
  **DROPPED as a standalone entry from 2026-12-14 (Friday
  review 2026-12-11): 5 trades, 0 TPs this week — confirmation
  only when H1 agrees and the entry sits at a level.**
- S55: M5 RSI bounce — RSI tags 30/70 on M5, then shifts back
- S56: M5 Bollinger tag + shift — price tags outer band on M5
- S57: M5 FVG fill — M5 gap fills, then shift in gap direction
- S58: M5 range breakout — M5 range high/low breaks with body close
- S59: M5 momentum — three M5 candles same direction, bodies 50%+
- S60: M5 pin bar — wick twice the body on M5 at a level
- S61: M5 double top/bottom — two tests of an M5 level, then shift
- S62: M5 trendline break — M5 trendline breaks with body close
- S63: M5 round number — 00/50 level on M5 rejected or broken
- S64: M5 opening range — first 15 minutes high/low breaks on M5
- S65: M5 news spike — first M5 candle after news closes beyond
  the pre-news range
- S66: EMA 9/21 crossover on M15 — trend continuation
- S67: EMA 9/21 crossover on H1 — trend continuation
- S68: EMA 50/200 crossover (golden/death cross) on H1
- S69: RSI 50 cross — RSI crosses 50 in the H1 trend direction
- S70: RSI overbought/oversold bounce on H1 — RSI tags 30/70
  at a zone, then shifts
- S71: MACD line cross on M15 — MACD crosses signal in H1 trend
- S72: MACD zero-line cross on H1 — MACD crosses zero
- S73: Stochastic cross on M15 — %K crosses %D at a zone
- S74: Stochastic overbought/oversold bounce on H1
- S75: ADX trend — ADX above 25 and rising, entry on pullback
  to EMA 20
- S76: CCI extreme — CCI beyond +100/-100, then shifts back
- S77: Williams %R extreme — %R beyond -80/-20, then shifts back
- S78: Bollinger middle-band cross — price crosses the middle
  band in the H4 trend direction
- S79: Keltner channel break — body close outside Keltner
  in the H4 trend direction
- S80: Parabolic SAR flip — SAR dots flip sides, next candle
  confirms in the flip direction
- S81: Ichimoku Tenkan/Kijun cross on H1 — cross above/below
  the cloud in the cross direction
- S82: VWAP bounce — price returns to VWAP (London/NY session)
  and shifts away from it
- S83: ATR stop-hunt fade — a candle beyond 2x ATR wicks back
  inside, then shift
- S84: Volume climax — largest volume candle in 20 bars, then
  shift against the climax direction (exhaustion)
- S85: RSI hidden divergence — price higher high, RSI lower
  high in an uptrend (continuation), then shift

## S86-S110 — sessions, time and chart patterns

- S86: Asia open momentum — first 30 minutes after Asia open,
  in the H1 trend direction
- S87: Frankfurt open — first 30 minutes after Frankfurt open
- S88: London open range — first hour high/low breaks
- S89: New York open range — first hour high/low breaks
- S90: London close fade — last hour of London, price returns
  toward the London open
- S91: New York close fade — last hour of New York, price returns
  toward the NY open
- S92: London–New York overlap range break — overlap range
  high/low breaks
- S93: Weekly open break — Monday open level breaks with body
  close in the H4 trend direction
- S94: Monthly open break — month open level breaks
- S95: Friday close — Friday London session, price returns
  toward the weekly open (mean reversion)
- S96: Three white soldiers / three black crows — three strong
  candles, bodies 50%+, at a level
- S97: Harami — small candle inside a large candle at a level,
  then shift
- S98: Tweezer top/bottom — two candles with equal highs/lows
  at a level, then shift
- S99: Doji at a zone — doji at supply/demand, next candle
  confirms the shift
- S100: Hammer / shooting star — hammer at support or shooting
  star at resistance, wick twice the body
- S101: Marubozu — full-body candle closing at a level, next
  candle continues
- S102: Gap fill — weekend/overnight gap fills, then shift in
  the fill direction
- S103: ABCD pattern — AB=CD measured move completes at a zone
- S104: Butterfly harmonic — butterfly completes at 127.2% /
  161.8% extension
- S105: Gartley harmonic — Gartley completes at 78.6%
  retracement
- S106: Crab harmonic — crab completes at 161.8% extension
- S107: Bat harmonic — bat completes at 88.6% retracement
- S108: Shark harmonic — shark completes at 113% extension
- S109: Cypher harmonic — cypher completes at 78.6% retracement
- S110: Wolfe wave — Wolfe wave completes at the 1-4 line

## S111-S135 — mean reversion and counter-trend

Counter-trend trades are TEST by default, even with a clean
retest — log them separately so the Friday review can see if
fading works or only trend works.

- S111: RSI extreme fade — RSI beyond 80/20 on H1, fade back
- S112: Bollinger outer-band fade — price tags outer band twice
  without closing outside, fade to middle band
- S113: ATR extreme fade — move beyond 2x daily ATR, fade
- S114: Overextension fade — 3+ candles same direction, each
  bigger than ATR, fade on first opposite close
- S115: Gap fade — price gaps away from the prior close, fade
  back toward the gap
- S116: News spike fade 2 — second leg after a news spike fails
  to make a new high/low, fade
- S117: Round number fade — 00 level tested 3 times in a day,
  fade on the third rejection
- S118: Previous day high fade — prior day high tested and
  rejected with a wick, fade
- S119: Weekly high/low fade — weekly high/low tested and
  rejected, fade
- S120: Channel top/bottom fade — price tags channel edge at
  the third touch, fade to the middle
- S121: EMA stretch fade — price more than 1.5x ATR away from
  EMA 20, fade back to the EMA
- S122: Volume climax fade — climax candle, fade on the next
  candle closing back inside its range
- S123: Wick rejection — wick longer than 3x body at a level,
  fade in the wick's opposite direction
- S124: Exhaustion candle — candle 2x ATR with volume spike,
  next candle fails to continue, fade
- S125: Double rejection — same level rejected twice in one
  session, fade on the second rejection
- S126: Previous hour high/low break — prior hour high/low
  breaks with body close
- S127: Previous 4H high/low break — prior 4H high/low breaks
- S128: Weekly open break 2 — price breaks the weekly open
  after two failed tests
- S129: Daily open break — daily open breaks after Asia range
- S130: 2-day high/low break — 2-day high/low breaks with
  body close
- S131: 5-day high/low break — 5-day high/low breaks
- S132: Monthly high/low break — monthly high/low breaks
- S133: Bollinger band walk — price walks the outer band for
  3+ candles, enter on the walk (trend)
- S134: Donchian channel break — 20-period Donchian high/low
  breaks with body close
- S135: Keltner squeeze break — Keltner squeeze, then break
  with body close

## S136-S150 — breakouts, gold and multi-pair

- S136: Volatility squeeze 2 — Bollinger inside Keltner, then
  break with body close
- S137: Inside day break — inside day breaks the prior day
  high/low
- S138: NR7 break — narrowest-range candle in 7 bars breaks
- S139: Opening gap break — gap opens beyond Asia range, then
  breaks further in the gap direction
- S140: Consolidation break — 10+ bars sideways, then a body
  close outside the consolidation
- S141: Gold Asia sweep — gold sweeps Asia high/low, closes
  back inside, then shifts
- S142: Gold London break — gold breaks the London open range
- S143: Gold $10 level — gold breaks a $10 round level
  ($3,770 / $3,780), body close beyond it
- S144: Gold $50 round level — gold tags a $50 level
  ($3,750 / $3,800), rejects or breaks
- S145: Gold RSI — gold RSI tags 30/70 on H1, then shifts
- S146: Gold EMA — gold crosses EMA 20/50 on H1
- S147: Gold FVG — gold fills a fair value gap, then shifts
- S148: USD index inverse — DXY (via EURUSD/USDCHF) breaks a
  level, trade the inverse on EURUSD or USDCHF
- S149: Correlated pair confirmation — two correlated pairs
  (EURUSD + GBPUSD) break the same level together, trade both
- S150: Cross-pair divergence — one JPY pair breaks its Asia
  high while another fails, trade the breaking one

S151+ growth rule: any new repeatable pattern the scan finds
that is not S01-S150 gets the next free number, with its
definition written into this file and the trade logged under
that number. The library grows toward 500 from live market
data, not from guessing names in advance.

New strategies S26-S50 are an experiment, like S13-S25.
Keep their results separate in the journal so we can tell
if they help or hurt, and rank S01-S50 by wins after the
500-setup count. Rotation rule (2026-12-08): a strategy
that forms no setup in 2 trading days is flagged in the
journal; the Friday review drops flagged strategies and
adds new ones in their place.

## Loosening agreed 2026-12-03

- S10 body rule 60% to 50%.
- S04: a touch within 1 pip of the Asia low counts as a sweep.
- S07 / S08 also run on M5, not only M15.

These changes are an experiment. Keep their results separate in the
journal so we can tell if they help or hurt.

## Guardrails from the high-frequency test (v6, 2026-12-10)

- Maximum trades is the goal. From v6: up to 2 trades per pair
  per scan (different strategy families), and the same pair may
  trade again in a later scan, same direction, if a new setup
  forms. The old "no second same-direction trade per pair per
  day" rule is cancelled.
- The old "one dollar-direction bet" filter is cancelled from
  v6: each pair is judged on its own setup. If EURUSD, GBPUSD
  and AUDUSD all break the same way, take all three and log
  the correlation in the journal — do not skip two of them.
  Correlated exposure is data, not a reason to skip.
- M5-only signals and indicator crosses count as TEST even
  without H4 alignment and without a zone — take them, mark
  TEST, log why.
- No S06 after 4 PM UTC.
- Move an Asia-session trade to breakeven before London opens, and a
  London trade to breakeven or close before New York opens.
- Breakeven rule (from 2026-12-09): any open trade that reaches
  +10 pips profit gets its SL moved to breakeven at the next scan.
- No daily loss limit and no equity floor, per Muhammad's
  instruction 2026-12-08 evening — demo account, maximum
  trades, maximum data. (Superseded 2026-12-08 v5's €50 /
  €500 brake, which itself superseded the old $25 / $100
  limits from the high-frequency test on 10128681.)
