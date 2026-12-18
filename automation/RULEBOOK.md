# Rulebook — demo only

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
  that forms across S01-S150, maximum ONE open position per
  pair at any time including gold (duplicate cap, Muhammad
  approved 2026-12-16 19:36 PKT), 11 pairs (10 forex + gold),
  5 scans a day. Maximum trades, maximum data.
- The same pair may trade again only after its open position
  closes and a fresh setup forms (fresh level required after
  TP/SL). While a position on a pair is open, no new entry on
  that pair in either direction (duplicate cap, 2026-12-16).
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

## Sessions and news

- Trade morning, London, afternoon, New York and evening scans.
  In Pakistan time the crons run about morning 9:00 AM, London
  1:27 PM, afternoon 4:58 PM, New York 6:23 PM and evening
  8:30 PM.
- Stay out 15 minutes before and after high-impact news.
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

## Session rule (from 2026-12-15 23:43 PKT, Muhammad approved)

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

## Duplicate cap (from 2026-12-16 19:36 PKT, Muhammad approved)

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

## Shadow mode (from 2026-12-16 21:37 PKT, Muhammad's instruction)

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
freeze to 2026-12-30 stays intact. In the watcher prompt and all
six scan/report instructions, verified by read-back the same day.

- create_order MARKET: relativeStopLoss / relativeTakeProfit,
  relative value = price distance × 100000.
- 5-digit forex (EURUSD, GBPUSD, AUDUSD, USDCAD): SL 10 pips = 100,
  TP 20 pips = 200. NEVER 1000/2000 (100/200 pips — the mistake
  made twice on 2026-12-15).
- JPY pairs (USDJPY, 3-digit): SL 10 pips = 10000, TP 20 pips = 20000.
- Gold XAUUSD (shadow only, never executed): $4 = 400000, $8 = 800000.
- Any other distance: relative = distance × 100000, sanity-check
  against this table before sending.
- After every fill, verify SL/TP on get_positions immediately; if
  units are wrong, amend_position at once and journal the mistake.

## Retest-entry executed system (from 2026-12-18 10:20 PKT, Muhammad approved)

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

### Watcher clarification (2026-12-18 10:21 PKT, Muhammad)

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
