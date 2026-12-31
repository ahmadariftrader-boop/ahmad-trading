# Rulebook — GOLD+SILVER PLAN (from Mon 2026-12-28)

CANONICAL RULES — GOLD+SILVER PLAN (Muhammad, Sun 2026-12-27 evening PKT, effective Mon 2026-12-28; supersedes maximum-trades mode, the Christmas exception, and every earlier system):
UPDATE Wed 2026-12-30 21:08 PKT (Muhammad 'ok kar do change', effective Thu 2026-12-31): Daily Bias LIVE gate + max 2 open total + daily stop realized -$50 (~-EUR 43) + 13:00 PKT se pehle nayi entry nahi. Purana H1-only EMA50 trend gate 28-30 Dec 2026 raha; 31 Dec se Daily Bias gate hai. Baaki gold+silver plan same: kept S + GS-001..200, Premium separate, $25 risk, volume steps, breakeven, halal close. Flip-closer shadow record-only jaari.
- ONE-TIME NEW YEAR CLOSE-OUT (Muhammad tap Thu 2026-12-31 08:51 PKT, NOT holiday mode/permanent): Thu 2026-12-31 trading normal Daily Bias rules par (13:00 bias, max 2 open, -$50 daily stop). Thu 23:30 PKT sab open positions band, flat verify, us ke baad nayi entry NAHI. Halal 02:30 close backup rahega. Fri 2027-01-01 koi entry NAHI (band market/stale price), weekend flat. Mon 2027-01-04 ~04:00 PKT plan waisa hi resume, exception expire.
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

# Rulebook — demo only

## ONE-TIME CHRISTMAS CLOSE-OUT EXCEPTION (2026-12-24 08:31 PKT, Muhammad tap)

Overrides the mandate below ONLY inside this window. Not holiday
mode, no permanent rule change.

- Thu 2026-12-24 before 22:00 PKT: maximum-trades mode exactly
  as below.
- Thu 2026-12-24 22:00 PKT to Mon 2026-12-28 04:00 PKT: NO new
  entries on any pair including gold, no stale-price trades.
  One-time close-out job Thu 22:00 PKT closes every open
  position and verifies flat; 23:15 PKT verify/retry job is
  backstop (gold closes about 23:45 PKT). Watcher silent in
  the window; fixed scans reporting/management only, and close
  anything found open if the market is open. Fri 2026-12-25
  market closed all day, so the normal Friday 18:23 close-out
  cannot happen that day. Weekend flat.
- Mon 2026-12-28 04:00 PKT: exception expires automatically,
  maximum-trades mode resumes exactly as below.

## CURRENT MANDATE — MAXIMUM-TRADES MODE (2026-12-22 20:46 PKT, Muhammad, tap-confirmed after warning)

This section is the operative mandate and supersedes every earlier
section in this file where they conflict (session rule, duplicate
cap, shadow mode, retest-entry system, watcher signal recording,
and the 2026-12-22 20:43 signal-off-retest partial change).
Earlier sections are history only.

- Demo only: Spotware 5944336 EUR. Never live, never IC Markets
  10128681. Never share password/API key/login. Never ask
  Muhammad for approval in runs.
- Strategies S01-S150 all active; new repeatable live setups may
  be added as S151+.
- EXECUTION 24h Mon-Fri in ALL sessions (Sydney/Tokyo/London/
  New York) whenever a setup forms; emphasis/volume London+
  New York but Asia/Tokyo setups are NOT skipped (test mode).
  Friday 18:23 PKT close-out, no Friday evening trades, silent
  after close-out and weekends.
- Pairs (11): EURUSD GBPUSD USDJPY AUDUSD USDCAD EURJPY GBPJPY
  USDCHF NZDUSD EURGBP + gold XAUUSD executed too — do not skip
  gold.
- NO LIMITS: no max trades/day, no max open, no per-pair cap, no
  per-currency-direction cap, no daily/weekly loss stop, no
  equity floor; correlation stacking allowed, logged not skipped.
  Up to 2 trades per pair per scan/wake; same pair may trade
  again later. Anti-exact-duplicate only: do not re-enter the
  identical pair+strategy+direction at the same level while the
  previous identical trade is still open; a fresh setup/level is
  a new trade.
- Take EVERY setup that forms per the strategies, including TEST
  setups (M5-only/indicator-cross without H4 alignment) marked
  TEST. Skip only if truly no setup. Break-entry rules: within
  20 pips of the level; skip marginal breaks <1 pip and
  wrong-side-SL breaks; S54 confirmation-only. Retest-hold is
  NOT a gate. News does not cause skipping; log news proximity
  if known.
- Risk: forex 0.01 lot, volume 100000, SL 10 / TP 20 pips
  default (min 1:2); gold volume 100 (1 oz), SL $4 / TP $8.
  SL/TP mandatory. Unit table: relative = distance x 100000;
  5-digit forex AND EURGBP/USDCHF/NZDUSD (5-digit) SL10=100,
  TP20=200, never 1000/2000; JPY pairs (USDJPY/EURJPY/GBPJPY)
  SL10=10000, TP20=20000; gold 400000/800000. Verify SL/TP on
  fill via get_positions; amend + journal if wrong. +10 pips ->
  SL to breakeven. Gold: confirm on cTrader spot before entry,
  never trade gold from the public feed alone.
- NO signal recording/scoring, no watcher/shadow files. Record
  EVERY EXECUTED trade in the journal (today's journal + combined
  JOURNAL-roman-english.md, Roman English) with strategy, pair,
  direction, entry/SL/TP, TEST/clean, result
  win/loss/breakeven — a per-strategy win/loss record. Reports:
  executed trades only + per-strategy summary.
- Label MUSE-MAX, clientOrderId MUSE-MAX-YYYYMMDD-NN.
- Balance low: Muhammad tops up the demo himself; keep trading
  until the account cannot open a trade, then report.


Version 3.0 — Muse, 2026-12-10 (v6, maximum trades). Rebuilt from
Claude's rulebook in Ahmad-Trading-Chat.pdf. Demo account Spotware
5944336 (EUR) only. No live account until the roadmap test passes.

## Hard rules

- Demo account only. Never trade a live account from this rulebook
  without a separate, explicit decision after at least 1 month of
  demo results.
- Every trade must have a stop loss and a take profit. No trade
  without both.
- Minimum risk to reward 1:2. Less than that, skip the trade.
- Risk about €1 per trade (forex 0.01 lot, 10-pip SL). Gold is the
  exception: volume 100 (1 oz — 0.1 oz is rejected on this
  account, minimum is 1 oz), SL $4 / TP $8, risk about $4.
  The old $2 SL is retired per Friday review 2026-12-11
  (0 wins / 3 losses, −€6.45, including a 7-second stop-out).
- No daily trade-count limit in the current v6 testing phase
  (2026-12-10 evening, Muhammad's instruction): take every setup
  that forms across S01-S150, 11 pairs (10 forex + gold executed
  too), execution 24h Mon-Fri all sessions. Maximum trades,
  maximum data. [2026-12-22 max mode: the 2026-12-16 duplicate
  cap is superseded — no per-pair cap; up to 2 trades per pair
  per scan/wake, same pair may trade again later, anti-exact-
  duplicate only. See CURRENT MANDATE at top.]
- The old "one dollar-direction bet" filter is cancelled from v6:
  each pair is judged on its own setup. Correlated trades are
  logged, not skipped.
- M5-only signals and indicator crosses count as TEST even
  without H4 alignment and without a zone — take them, mark TEST.
- Money brake: NONE, per Muhammad's instruction 2026-12-08
  evening. No daily loss limit, no equity floor. Trading
  continues even on a losing day, until the account itself
  cannot open a trade any more. If the account runs low,
  Muhammad tops up the demo himself.
- Never chase price. Wait for price to come to the zone.
  (Chasing is entering far from a level with no setup — a
  TEST trade on a real signal is not chasing.)
- Retest rule (updated 2026-12-08): a clean entry is preferred —
  enter on the retest, once it holds, SL behind the retest level.
  But the old hard rule ("no entry without a retest, no
  exceptions", from 2026-12-07) is CANCELLED as a blocker from
  2026-12-08. A setup without a clean retest is now taken as a
  TEST trade, marked TEST in the journal with why it is not
  clean, so clean vs test results can be compared. A scan takes
  no trade only if truly no setup exists on any of the 11 pairs.
- Breakeven rule (from 2026-12-09): any open trade that reaches
  +10 pips profit gets its SL moved to breakeven at the next scan.
- Friday review rules (2026-12-11): S54 (M5 EMA 9/21 cross) is
  NOT a standalone entry — it only counts as confirmation when
  H1 agrees and the entry sits at a level. Break entries
  (S03/S10/S18/S20/S127) more than 20 pips past the broken level
  are skipped — wait for the retest or skip.
- MARGINAL BREAK rule (2026-12-12, Muhammad's decision): a break
  less than 1 pip past the level is NOT a trade — skip it.
- WRONG-SIDE SL rule (2026-12-12, Muhammad's decision): if the
  10-pip SL would sit on the wrong side of the broken level, so a
  normal retest of the level would hit the SL, do NOT take the
  break entry — skip it or wait for the retest and enter clean.

## Entry — top-down

1. 4H / 1H: trend and market structure. Break of structure only on a
   candle body close past the level. A wick alone is not a break,
   it is often a liquidity sweep.
2. 15m: supply / demand zone. Only a zone whose move made a break
   of structure is valid. Extreme zones are stronger than near zones.
   Premium (above the 50% of the range) is for sells, discount
   (below 50%) is for buys.
3. 5m: wait in the zone for a liquidity sweep, then a body-close
   market shift, then a pullback to the new zone for entry.
4. Stop loss where the trade idea is wrong. Take profit at the next
   opposite zone, or at 2R.

## Sessions and news — superseded in part 2026-12-22 (execution is 24h Mon-Fri all sessions; see CURRENT MANDATE)

- Trade morning, London, afternoon, New York and evening scans.
  In Pakistan time the crons run about morning 9:00 AM, London
  1:27 PM, afternoon 4:58 PM, New York 6:23 PM and evening
  8:30 PM.
- News does not cause skipping (2026-12-22 max mode); log news proximity if known. [Old stay-out rule superseded.]
- Journal every run: trade taken or not, and why.

## What happened before Muse

- A manual EURUSD BUY 0.10 lot with no stop loss lost -$82.13.
  That is why the no-SL rule is absolute.
- Claude's strict-mode days took 0 trades. In the v5 phase that
  is no longer the goal: maximum trades, maximum data — every
  setup that forms is taken, clean or test. Forcing a trade with
  no setup at all is still wrong; log all 11 pairs with reasons.
  v6 (2026-12-10): 9 closed trades in 6 days, 1 win / 8 losses,
  was not enough data. The fix is more looks a day (5 scans),
  more strategies (S01-S150), no per-pair daily cap, no
  correlation filter, and M5/indicator signals counting as TEST.

## Session rule (from 2026-12-15 23:43 PKT, Muhammad approved) — SUPERSEDED 2026-12-22 (history only, see CURRENT MANDATE at top)

- NEW ENTRIES only 12:30-23:00 PKT Monday-Friday (London/NY
  sessions). Outside that window: MANAGEMENT ONLY — breakeven
  moves at +10 pips, closing unsafe trades, journal. No new
  entry however good the setup looks.
- The 09:34 morning scan is management-only. Watcher wakes
  outside the entry window are throttled to one per 30 minutes
  and carry entries_allowed=false.
- Friday rule unchanged: close-out at the 18:23 PKT New York
  check, no new Friday evening trade, watcher silent Fri after
  18:23 and all weekend.
- Everything else unchanged: 11 pairs incl. gold, S01-S150,
  0.01 lot forex / gold volume 100, SL/TP mandatory, min 1:2
  R:R, no trade-count limit, no daily loss limit, no equity
  floor, all existing entry rules stay.

## Duplicate cap (from 2026-12-16 19:36 PKT, Muhammad approved) — SUPERSEDED 2026-12-22 (history only, see CURRENT MANDATE at top)

- Maximum ONE open position per pair at any time, including
  gold. If a position on a pair is already open in either
  direction, no new entry on that pair until it closes; after
  it closes a fresh setup may be taken (no-chase-re-entry rule
  still applies: fresh level required after TP/SL).
- Existing open duplicates are not closed just because of the
  cap — they run to SL/TP/breakeven as normal.
- This replaces the v6 "up to 2 trades per pair per scan"
  allowance. Correlation across different pairs is still
  logged, not skipped; everything else unchanged.
- Reason: Wed 2026-12-16, 12 of the first 18 session trades
  were one USD move with duplicates at nearly identical
  prices; one reversal hit many SLs at once.

## Shadow mode (from 2026-12-16 21:37 PKT, Muhammad's instruction) — SUPERSEDED 2026-12-22 (history only, see CURRENT MANDATE at top)

Maximum-trades mode is OFF. Shadow mode replaces it entirely.
2-week freeze until 2026-12-30: NO new rule, strategy or pair
may be added.

- Only strategies S01-S12, only pairs EURUSD, GBPUSD, USDJPY,
  AUDUSD, USDCAD. Gold (XAUUSD) shadow only, never executed.
  M5-only and indicator TEST trades are OFF.
- Sessions London and New York only: scanning/executing only
  12:30-23:00 PKT Mon-Fri, scan every 15 minutes. Outside the
  window management only. Friday close-out unchanged.
- Executed trades: max 3 per day, max 2 open at once, only 1
  per currency direction, only Grade A clean setups. Daily
  stop -2R, weekly stop -5R on executed trades (shadow
  recording continues). SL mandatory. No execution during
  news blackout (+/-15 min high-impact news; unsure = shadow).
- Grade A: H4/H1 trend alignment, liquidity sweep or
  body-close market shift, valid zone/level, entry at the
  level on retest hold, SL behind invalidation, TP at 2R.
  Grade B: any Grade A element missing — shadow only, record
  why. R = SL distance; forex default SL 10 / TP 20 pips;
  TP always 2R.
- Record EVERY signal in automation/shadow/YYYY-MM-DD.md with
  date, time PKT, session, pair, timeframe, strategy,
  direction, grade A/B, entry, SL, TP, 1-line reason, spread,
  executed or shadow and why. Duplicate signal (same pair +
  strategy + direction within 60 minutes) not counted again.
- Shadow scoring: TP first +2R, SL first -1R, neither within
  4 hours expired with the R at that time, both in one candle
  = loss, no breakeven/trailing in shadow.
- Grandfathered old-system positions run to SL/TP/breakeven;
  no NEW executed trade while 2+ positions are open.
- Daily per-strategy shadow table (signals, win, loss,
  expired, win %, net R, expectancy); executed results
  separate. Shadow files included in the evening GitHub push.

### SL/TP unit table (added 2026-12-17, Muhammad approved)

Error prevention only — not a trading rule change; the shadow-mode
freeze to 2026-12-30 was later ended (shadow/retest superseded
2026-12-22 by max mode; unit table itself unchanged and current).
In the watcher prompt and all
six scan/report instructions, verified by read-back the same day.

- create_order MARKET: relativeStopLoss / relativeTakeProfit,
  relative value = price distance × 100000.
- 5-digit forex AND EURGBP/USDCHF/NZDUSD (5-digit): SL 10 pips
  = 100, TP 20 pips = 200. NEVER 1000/2000 (100/200 pips — the
  mistake made twice on 2026-12-15).
- JPY pairs (USDJPY/EURJPY/GBPJPY, 3-digit): SL 10 pips = 10000,
  TP 20 pips = 20000.
- Gold XAUUSD (executed too, do not skip gold): $4 = 400000, $8 = 800000.
- Any other distance: relative = distance × 100000, sanity-check
  against this table before sending.
- After every fill, verify SL/TP on get_positions immediately; if
  units are wrong, amend_position at once and journal the mistake.

## Retest-entry executed system (from 2026-12-18 10:20 PKT, Muhammad approved) — SUPERSEDED 2026-12-22 (history only, see CURRENT MANDATE at top)

Shadow mode ENDED and the freeze ended by Muhammad's instruction;
he approved Muse's limited-system proposal over no-limit trading
and added that the watcher watches 24 hours. Maximum-trades mode
stays OFF. This section supersedes the shadow-mode section above.

- Only strategies S01-S12, only pairs EURUSD, GBPUSD, USDJPY,
  AUDUSD, USDCAD. Gold (XAUUSD) record/shadow only, never
  executed. M5-only and indicator TEST trades stay OFF.
- Watcher watches 24 hours Mon-Fri; EXECUTION only 12:30-23:00
  PKT London/New York. Outside the window: manage open trades
  (breakeven at +10 pips, close if idea dead), score/record
  setups, no execution. Silent after Friday 18:23 close-out and
  weekends. No new Friday evening executed trade.
- Entry ONLY on level retest-hold: H4/H1 trend + sweep or
  body-close market shift + valid level, price returns to the
  level and holds, entry at the level, SL behind invalidation,
  TP at 2R. Extended entries NOT taken; record waiting/skipped
  with reason. Replaces the Grade A/B execution gate.
- Limits: max 3 executed/day, max 2 open, 1 per currency
  direction, daily stop -2R, weekly stop -5R, SL mandatory, no
  execution in news blackout (+/-15 min; unsure = skip, record).
- Record every setup in automation/shadow/YYYY-MM-DD.md with all
  fields plus executed or not and why; 60-min duplicate rule.
  Non-executed scoring TP +2R / SL -1R / 4h expired. Daily
  report executed first, per-strategy table separate, never
  merged.
- SL/TP unit table (2026-12-17) unchanged. Demo Spotware
  5944336 only; credentials never shared.

### Watcher clarification (2026-12-18 10:21 PKT, Muhammad) — SUPERSEDED 2026-12-22 (history only, see CURRENT MANDATE at top)

Watcher keeps taking/recording SIGNALS 24 hours Mon-Fri in ALL
sessions (Sydney/Tokyo/London/New York, overlaps labelled), on
the 5 traded pairs + gold + EURJPY/GBPJPY/USDCHF/NZDUSD/EURGBP
(signal data only, never executed). Separate daily watcher
report automation/watcher/YYYY-MM-DD.md summarises signals by
session/pair/strategy with scoring (TP +2R / SL -1R / 4h
expired), kept separate from executed results — reports show
executed first, watcher data second, never merged. Execution
rules unchanged: retest-hold entry, 5 pairs, max 3/day, max 2
open, 1 per currency direction, daily -2R, weekly -5R,
execution only 12:30-23:00 PKT, Friday 18:23 close-out.

## Signal recording STOPPED (2026-12-22 20:43 PKT, Muhammad's instruction) — SUPERSEDED 2026-12-22 (history only, see CURRENT MANDATE at top)

Muhammad: "Sirf signal recording band karo, retest system waisa hi
rakho." This supersedes the watcher-clarification section above and
every signal-recording instruction in this file.

- NO signal recording, NO signal scoring, NO
  automation/watcher/YYYY-MM-DD.md daily signal report, NO
  automation/shadow/ signal recording, NO watcher-data section in
  reports. Reports show executed trades only
  (taken/won/lost/open/balance). Past watcher/shadow files stay as
  history; do not write to them.
- Retest executed system UNCHANGED: demo Spotware 5944336 only,
  S01-S12, EURUSD/GBPUSD/USDJPY/AUDUSD/USDCAD, gold never executed,
  TEST off, entry only level retest-hold, execution 12:30-23:00
  PKT Mon-Fri, Friday 18:23 close-out, max 3/day, max 2 open,
  max 1 per currency direction, daily -2R, weekly -5R, SL
  mandatory, TP 2R, +10 pips breakeven, news blackout, SL/TP unit
  table unchanged, label MUSE-RETEST.
- Watcher hook still wakes every 15 minutes in the execution
  window to scan for retest-hold entries and manage open trades;
  outside the window, management of open executed trades only.
  Silent after Friday 18:23 close-out and weekends.
- Journal executed trades only going forward.
