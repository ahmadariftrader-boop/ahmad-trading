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
  that forms across S01-S150, up to 2 trades per pair per scan
  (different strategy families), 11 pairs (10 forex + gold),
  5 scans a day. Maximum trades, maximum data.
- The same pair may trade again in a later scan, same direction,
  if a new setup forms. The old "no second same-direction trade
  per pair per day" rule is cancelled from v6.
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
