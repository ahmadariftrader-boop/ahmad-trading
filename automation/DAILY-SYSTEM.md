# Daily System — GOLD+SILVER PLAN (from Mon 2026-12-28)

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

# Daily System — autonomous, v6 (maximum trades)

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


Updated 2026-12-10 evening, on Muhammad's instruction: 6 din mein
sirf 9 trades band hui hain, 1 jeet — ye kaafi nahi hai. Reason:
50 strategies mein se sirf 7 ne 2 din mein setup diya (baaki sab
wahi sweep/break/retest ke mukhtalif naam hain), din mein sirf
3 baar market dekhi ja rahi thi, aur caps/filter trades rok rahe
the (1 trade per pair per scan, same direction dobara nahi,
ek USD move = ek bet). Is liye v6: strategies S01-S150 (100
nayi: scalping, indicator crosses, sessions, patterns, mean
reversion, breakouts, gold), scans din mein 5, caps aur
correlation filter khatm, M5/indicator signals bhi TEST ke
tor par lo. Library S151+ se live setups se 500 ki taraf
badhegi.
No laptop, no daily commands from him. Muse decides the time,
pair and strategy, takes the trades itself on schedule, and
reports the results. Demo only. Claude's system on 10128681
is ended — ignore it, only Muse's system on 5944336 runs now.

## Account

- Spotware demo 5944336, EUR, balance €1,157.91 on 2026-12-04
  after closing the old EURUSD BUY 0.05 lot (see below).
  The old IC Markets demo 10128681 ($142.93) is Claude's account
  now — Muse does not trade it any more.
- cTrader Remote MCP in Muse, trading mode, login 5944336
- GitHub repo: ahmadariftrader-boop/ahmad-trading, branch main
- Goal: pass a funded account challenge after 1-2 weeks of good
  demo results with low drawdown. No live money before that.

Old position closed 2026-12-04 21:31 PKT on Muhammad's instruction:
EURUSD BUY 0.05 lot, entry 1.11939 (23 Oct 2026), close 1.08347,
gross -€165.76, swap -€46.45, commission -€0.46, net -€212.67.
Lesson: never hold a trade with no SL, and never let swap eat
an account for six weeks.

## Schedule (PKT, Mon to Fri) — historical scan times; execution is now 24h Mon-Fri all sessions (2026-12-22, see CURRENT MANDATE)

- 09:00 — Morning scan and trades. Asia close setups. New cron
  `daily-trade-morning`.
- 13:27 — London scan and trades. Check balance, open positions,
  H4 / H1 / M15 / M5 for all 11 pairs (see below).
  Take every setup that forms — clean or test trade (see rule).
- 16:58 — Afternoon scan and trades. Same scan again, for setups
  that formed after London. New cron `daily-trade-afternoon`.
- 18:23 — New York check. Manage all open trades (breakeven if
  in profit, close if the idea is dead). Scan again and take
  every new setup that formed since the afternoon scan.
- 20:30 — Evening scan and trades. Last setups of the day, for
  setups that formed after New York. New cron `daily-trade-evening`.
- Friday close-out: on Fridays, close any still-open position
  at the New York check. Do not hold over the weekend.
  Weekend gaps are not worth it on a demo account.
- 21:52 — Daily report to Muhammad in Roman English, plus journal
  update pushed to GitHub.

Crons: `daily-trade-morning`, `daily-trade-london`,
`daily-trade-afternoon`, `daily-trade-new-york`,
`daily-trade-evening`, `daily-trade-report`. Owner: goal
get-a-funded-trading-account.

## Pairs (11)

EURUSD, GBPUSD, USDJPY, AUDUSD, USDCAD, GBPJPY, EURJPY,
USDCHF, NZDUSD, EURGBP, XAUUSD (gold). All verified tradable
on Spotware 5944336 on 2026-12-08. Gold price checked 8 Dec
night: about $3,772.75 per oz.

## Gold lot rule (from Muhammad, 2026-12-08 night) — current values: volume 100 (1 oz), SL $4 / TP $8, gold executed, confirm on cTrader spot (2026-12-22 CURRENT MANDATE governs)

- Gold is NOT skipped. It trades on the same S01-S50 setups
  as every other pair.
- Gold lot is reduced: volume 10 (0.1 oz = 0.001 lot), NOT
  the 0.01 lot (volume 100000) used for forex. At volume 10,
  a $1 gold move is $0.10, so SL $10 / TP $20 keeps the
  risk at about $1 per trade, same as forex.
- **VERIFIED 2026-12-09 afternoon: volume 10 is REJECTED on this
  account — minimum gold volume is 1.00 oz (volume 100).
  The working rule is the fallback below: volume 100 (0.01 lot
  = 1 oz), SL $4 / TP $8, risk about $4 per gold trade. Do not
  waste a call on volume 10 again.**
- **FRIDAY REVIEW 2026-12-11: the $2 SL is RETIRED — 0 wins / 3
  losses this week (−€6.45), including a 7-second stop-out.
  M5 gold ranges are $6+, so a $2 stop dies on normal noise.
  From Monday 2026-12-14, gold uses SL $4 / TP $8
  (relativeStopLoss 400000, relativeTakeProfit 800000).
  If $4 also fails three times in a row, the next review stops
  gold momentum trades and only takes gold retest entries.**
- Gold SL/TP are in dollars, not pips: SL $10, TP $20
  (1:2). In create_order, relativeStopLoss = 10 x 100000 =
  1000000, relativeTakeProfit = 20 x 100000 = 2000000.
  (These are the intended values for volume 10; the working
  rule uses relativeStopLoss 400000, relativeTakeProfit
  800000 — $4 SL / $8 TP from Monday 2026-12-14, per the
  Friday review. The old $2/$4 values (200000/400000) are
  retired.)
- If cTrader rejects volume 10 as below the minimum, fall
  back to volume 100 (0.01 lot = 1 oz) with a tight SL $2 /
  TP $4 (relativeStopLoss 200000, relativeTakeProfit 400000)
  and note the fallback in the journal. Do NOT skip the
  gold trade just because the small lot was rejected.
  **2026-12-09: this fallback IS now the working rule —
  volume 10 is rejected on this account, so go straight to
  volume 100. 2026-12-11 Friday review: the SL is now $4 /
  TP $8 (see above) — the $2 SL is retired.**
- If the account runs low, Muhammad will top up the demo
  account himself — that is his call, not the system's.

## Trade rule — maximum trades, no skipping (v6)

- No limit on the number of trades per day. Take every setup
  that forms across S01-S150 at every scan, 0.01 lot each for
  forex (volume 100000), market, SL and TP mandatory, minimum
  1:2 R:R. Example: SL 10 pips, TP 20 pips, risk about €1 per
  trade. Gold is the exception: volume 100 (1 oz), SL $4,
  TP $8 — see the Gold lot rule above.
- Two kinds of trade, both logged:
  - CLEAN: retest holds, entry on the retest, SL behind the
    retest level. This is the preferred entry.
  - TEST: no clean retest yet, but the setup is there (break,
    sweep, shift, or indicator signal). Take it anyway as a
    test trade, mark it TEST in the journal, with why it is
    not clean. This is how we learn whether the retest rule
    actually helps — by comparing clean vs test results.
  - M5-only signals and indicator crosses (S51-S85) count as
    TEST even without H4 alignment and without a zone. Take
    them, mark TEST, log the signal. Counter-trend fades
    (S111-S125) are TEST by default.
  - **Friday review 2026-12-11: S54 is dropped as a standalone
    entry.** An M5 EMA 9/21 cross only counts as confirmation
    when H1 agrees with the direction and the entry sits at a
    level. It no longer opens a trade on its own (5 trades,
    0 TPs this week).
  - **Break-entry distance limit (Friday review 2026-12-11):
    an S03/S10/S18/S20/S127 break entry more than 20 pips
    past the broken level is skipped** — wait for the retest
    or skip the setup. Thursday evening entries 40–95 pips
    past the level died in 2–18 minutes; Friday London
    entries 5–16 pips past the level went 4 TP / 3 SL.
  - **MARGINAL BREAK rule (2026-12-12, Muhammad's decision):
    a break less than 1 pip past the level is NOT a trade —
    skip it.** Fri 11 Dec morning USDJPY broke 161.701 by
    only 0.3 pips and lost −€0.67.
  - **WRONG-SIDE SL rule (2026-12-12, Muhammad's decision):
    if the 10-pip SL would sit on the wrong side of the
    broken level, so a normal retest of the level would hit
    the SL, do NOT take the break entry — skip it or wait
    for the retest and enter clean.** This was the shape
    behind most of the week's TEST losses.
- The old hard rule ("no entry without a retest, no exceptions")
  is cancelled as a blocker from 2026-12-08. It stays as a
  preference: clean trades first, test trades second, but a
  scan never ends with zero trades if a setup exists on any
  of the 11 pairs. If truly no setup exists on any pair at
  any scan, log all 11 pairs with reasons — that is the only
  case where a scan takes no trade.
- [SUPERSEDED 2026-12-22: the 2026-12-16 duplicate cap (one open
  position per pair) is cancelled. Max mode: no per-pair cap, up
  to 2 trades per pair per scan/wake, same pair may trade again
  later, anti-exact-duplicate only. See CURRENT MANDATE.]
  The old "no second same-direction trade per pair per day"
  rule is cancelled. The old "one USD move = one bet" filter
  is cancelled: each pair is judged on its own setup — if
  EURUSD, GBPUSD and AUDUSD all break the same way, take all
  three and log the correlation. With 11 pairs and 5 scans a
  day, that is at most about 110 trades a day in theory,
  realistically 5-20.
- Breakeven rule (from 2026-12-09): any open trade that reaches
  +10 pips profit gets its SL moved to breakeven at the next scan.
- Rotation: a strategy that forms no setup in 2 trading days
  is flagged in the journal; the Friday review drops flagged
  strategies and adds new ones in their place. Do not stay
  stuck on setups that do not form. New patterns found live
  get the next number (S151+) with their definition written
  into STRATEGIES.md — the library grows toward 500 from
  live data.
- News does not cause skipping (2026-12-22 max mode); log news proximity if known. [Old stay-out rule superseded.]
- No Martingale, no averaging.
- Money brake: NONE, per Muhammad's instruction 2026-12-08
  evening. No daily loss limit, no equity floor. This is a
  demo account and maximum trades / maximum data are the
  goal, so trading continues even on a losing day, until
  the account itself cannot open a trade any more. The only
  stop is the account running out of margin.
- Goal of this phase: maximum data. Test all 150 strategies
  live, plus the 500-setup backtest, and find the top 10
  winning setups, then the top 5. Every trade — win or lose,
  clean or test — gets its reason logged.

## Learning from mistakes

Every trade, win or lose, gets a journal entry the same day,
in Roman English:
- Strategy, pair, direction, entry, SL, TP, exit, P&L, balance
- The combined Roman English journal
  automation/journal/JOURNAL-roman-english.md is updated with
  every trade, so Muhammad can read the whole story in one place.
- Why it was taken, what the chart actually did
- Mistake, if any: wrong pair, early entry, missed sweep,
  news, SL too tight, TP too far, or discipline break
- Lesson and what changes tomorrow — one line, specific

Weekly, on Friday evening, review the week's trades and update
the strategy ranking: which strategies won, which lost, and
which to stop using. That ranking drives the next week's picks.
This is how the 500-setup backtest gets fed: every daily scan
counts the setups seen, win or lose.

## Report (21:00 PKT, Roman English)

- Today's trade: pair, strategy, entry, SL, TP, result, balance
- What was learned, and what changes tomorrow
- Week total so far, and strategy win/loss table
- Journal file: automation/journal/YYYY-MM-DD.md

## Safety

- Demo only. Never switch to live without a separate, explicit
  decision from Muhammad after the demo test passes.
- If cTrader session expires, or a trade call fails, check the
  current state with a read before retrying. Never double-place.
- No daily loss limit and no equity floor, per Muhammad's
  instruction 2026-12-08 evening — demo account, maximum data.

## Live watcher (from 2026-12-14 evening) — SUPERSEDED 2026-12-22 in cadence/rules (history only; current: 15-minute scan+manage wakes 24h Mon-Fri, entries_allowed=true, mode=max, silent after Fri 18:23 close-out/weekends; see CURRENT MANDATE)

Fixed scans alone miss setups that form and die between scans, so
entries are now driven by a live watcher, not only by the 5 scans:

- Hook `ctrader-live-watcher` polls public prices for all 11
  symbols every 60 seconds, Mon-Thu 09:00-23:00 PKT and Fri
  09:00-18:23 PKT. Script: ~/hooks/scripts/ctrader-live-watcher.sh
  (+ .py), state: ~/hooks/state/ctrader-live-watcher.json.
- Triggers (expanded 2026-12-14 19:16 PKT on Muhammad's
  instruction: wake for every setup that can be detected
  mechanically, not only Asia break/retest/sweep). The watcher
  fetches 5 days of M15 public candles per symbol and detects:
  Asia-range break >= 1 pip (armed from 07:00 UTC, S03/S18),
  retest approach after a break (S06/S18), M15 sweep of Asia
  high/low with close back inside (S01/S04, gold S141);
  EMA 9/21 and 20/50 crosses on M15 (S66/S54, S26);
  RSI(14) 50 cross (S69), 30/70 bounce (S55/S70), divergence
  vs last swing (S28); MACD histogram sign flip (S29/S71);
  Bollinger(20,2) squeeze breakout (S30) and mean-reversion
  touch + close back inside (S31/S56); candle patterns on the
  last closed M15 — engulfing (S08/S15), pin bar (S23),
  morning/evening star (S24); structure — H1 swing break/BOS
  (S16), M15 swing break (S02), double top/bottom neckline
  break (S22), previous-day high/low break and sweep
  (S05/S19), round-number rejection (S35, gold S144), FVG
  return (S13/S57), equal highs/lows sweep (S49). Every
  trigger carries its strategy family in the wake payload.
  Wake discipline: indicator/pattern triggers max once per
  symbol+type+direction per 2 hours; structure/break triggers
  once per day per direction; max 6 wakes per rolling hour;
  all triggers from one poll batched into one wake.
- Honest limit: not all 150 setups can be detected
  mechanically from public M15 candles. Still
  agent-judgement-only (covered by the scheduled-scan
  backstop and by the worker's glance at all 11 pairs on
  every wake): order-block / supply-demand quality (S11,
  S14, S48), premium/discount and mitigation (S25, S50),
  trendline/channel/wedge/flag shapes (S17, S40-S42),
  head-and-shoulders and triple top/bottom (S38, S39),
  Fibonacci levels (S36, S37), harmonics and Wolfe wave
  (S103-S110), session/time plays (S09, S20, S21, S33, S44,
  S86-S95), news plays (S45, S46, S65, S116), M5-only
  scalping signals (S51-S65 — watcher sees M15, not M5),
  volume-based signals (S84, S122, S124 — public feed volume
  is unreliable), multi-pair confirmation (S148-S150), and
  the remaining indicator variants (S67, S68, S70-S83,
  S85) beyond the EMA/RSI/MACD/Bollinger families above.
  32 of the 150 strategy codes now have a mechanical
  trigger; the rest rely on scan judgement. The watcher is
  a detector, not the decision: the worker still verifies on
  cTrader and applies every rule before trading.
- On wake, the worker verifies on cTrader (public prices differ
  slightly), manages open trades (breakeven at +10 pips), applies
  every rule above, takes every valid setup, journals in Roman
  English, and reports to chat only when a trade is taken/managed
  or the session is dead.
- The 5 scheduled scans are management plus backstop only:
  manage open trades (breakeven at +10 pips, Friday close-out
  where the job has it), and take only valid S01-S150 setups the
  watcher's triggers do not cover. ANTI-DUPLICATE: a scan (or the
  watcher) never opens a second trade on the same pair, direction
  and setup/level that is already open, already taken today, or
  already judged today, unless there is a documented material
  change (new level, new strategy family, or price returned and
  formed a fresh trigger); continue the clientOrderId sequence
  from today's journal/deals and never reuse an ID; if the setup
  is already open, manage it only. Entries no longer wait for
  scan times.

### Watcher hours (from 2026-12-15 night, Muhammad's instruction) — SUPERSEDED 2026-12-22 (history only, see CURRENT MANDATE at top)

The watcher now runs 24 hours, Monday to Friday, silent only
Friday after the 18:23 PKT close-out and all weekend. Overnight
wakes manage breakeven moves and take setups that form in the
Asia session; Asia-range break triggers still arm from 07:00 UTC.

### Session rule — entries only 12:30-23:00 PKT (from 2026-12-15 23:43 PKT, Muhammad approved) — SUPERSEDED 2026-12-22 (history only, see CURRENT MANDATE at top)

NEW ENTRIES only 12:30-23:00 PKT Monday-Friday (London/NY
sessions). Outside that window the system does MANAGEMENT ONLY:
breakeven moves at +10 pips, closing unsafe trades, journal —
no new entries, however good a setup looks. This supersedes the
"overnight wakes take Asia-session setups" line above: overnight
and Asia-morning wakes are management checks only (watcher wakes
throttled to at most one per 30 minutes outside the entry window,
payload carries entries_allowed). The 09:34 morning scan is
management-only. London (13:27), afternoon (16:58), New York
(18:23) and evening (20:55) scans are inside the window. Friday
rule unchanged: close-out at the 18:23 PKT New York check, no new
Friday evening trade, watcher silent Fri after 18:23 and all
weekend. Reason (Muhammad, 2026-12-15 night): dead-session trades
without big moves kept hitting the 10-pip SL in noise — Tuesday
2026-12-15 closed 5W/43SL, wins came in London/NY moves.

### Duplicate cap — one open position per pair (from 2026-12-16 19:36 PKT, Muhammad approved) — SUPERSEDED 2026-12-22 (history only, see CURRENT MANDATE at top)

Maximum ONE open position per pair at any time, including gold.
If a position on a pair is already open in either direction, no
new entry on that pair until it closes; after it closes a fresh
setup may be taken (no-chase-re-entry rule still applies: fresh
level required after TP/SL). Existing open duplicates are not
closed just because of the cap — they run to SL/TP/breakeven as
normal. This replaces the v6 "up to 2 trades per pair per scan"
allowance above. Correlation across different pairs is still
logged, not skipped. Reason (Wed 2026-12-16, first session-rule
day): 12 of the first 18 session trades were one USD-strong
move, several duplicates at nearly identical prices (USDCAD
1.44544/1.44546, NZDUSD 0.53356/0.53355, EURJPY
173.853/173.864, GBPJPY 207.055/207.051); one USD reversal in
New York hit many SLs at once. Maximum trades stay, but each
bet must be a different pair.

## Shadow mode (from 2026-12-16 21:37 PKT, Muhammad's instruction) — SUPERSEDED 2026-12-22 (history only, see CURRENT MANDATE at top)

Maximum-trades mode is OFF. Shadow mode replaces it entirely.
2-week freeze until 2026-12-30: NO new rule, strategy or pair
may be added.

- Only strategies S01-S12, only pairs EURUSD, GBPUSD, USDJPY,
  AUDUSD, USDCAD. Gold (XAUUSD) shadow only, never executed.
  M5-only and indicator TEST trades are OFF.
- Sessions London and New York only: scanning/executing only
  12:30-23:00 PKT Mon-Fri, scan every 15 minutes (watcher wake).
  Outside the window: management only, no new entry, no new
  signal recording. Friday close-out unchanged (18:23 PKT New
  York check, no new Friday evening trade).
- Executed trades: max 3 per day, max 2 open at once, only 1
  per currency direction (USDJPY BUY and USDCAD BUY are both
  long USD; EURUSD SELL is also long USD), only Grade A clean
  setups. Daily stop -2R, weekly stop -5R on executed trades;
  when hit, no more executed trades that day/week, shadow
  recording continues. SL mandatory. No execution during news
  blackout (+/-15 min around high-impact news for the pair's
  currencies; if unsure, shadow only).
- Grade A: H4/H1 trend alignment, liquidity sweep or body-close
  market shift, valid zone/level, entry at the level on retest
  hold, SL behind invalidation, TP at 2R — all elements
  present. Grade B: S01-S12 setup forms but any Grade A element
  missing — shadow only, record why. R = SL distance; forex
  default SL 10 pips / TP 20 pips unless structure demands
  otherwise; TP always 2R.
- Record EVERY signal in automation/shadow/YYYY-MM-DD.md: date,
  time PKT, session, pair, timeframe, strategy number,
  direction, grade A/B, entry, SL, TP, 1-line entry reason,
  spread, executed or shadow, and if shadow, why. Duplicate
  signal (same pair + strategy + direction within 60 minutes)
  is not counted again.
- Shadow scoring: TP first = +2R, SL first = -1R, neither
  within 4 hours = expired with the R at that time. Both
  touched in one candle = loss (-1R). No breakeven/trailing
  in shadow. Executed trades keep +10 pips breakeven
  management.
- Grandfathered positions from the old system: manage to
  SL/TP/breakeven as before, never close them for the new
  limits. No NEW executed trade while 2+ positions are open.
  The 3/day, currency-direction and daily/weekly stop limits
  apply to new executed trades from 2026-12-16 21:37 PKT.
- Daily report: per-strategy table (signals, win, loss,
  expired, win %, net R, expectancy) in the shadow file;
  executed trades' results reported separately. Daily files
  in automation/shadow/, included in the evening GitHub push.
- Demo Spotware 5944336 only, never live, never IC Markets
  10128681. Never share password, API key or account login.

### SL/TP unit table (added 2026-12-17, Muhammad approved)

Error prevention only — not a trading rule change; the shadow-mode
freeze to 2026-12-30 was later ended (shadow/retest superseded
2026-12-22 by max mode; unit table itself unchanged and current).
Added to the watcher prompt and
all six scan/report instructions, each saved copy read back and
verified the same day. Root cause: the saved instructions never
stated the forex/JPY relative units, so each run guessed; the
1000/2000 mistake (100/200 pips instead of 10/20) happened twice
on 2026-12-15 and was amended immediately each time.

- create_order MARKET: relativeStopLoss / relativeTakeProfit,
  relative value = price distance × 100000.
- 5-digit forex AND EURGBP/USDCHF/NZDUSD (5-digit): SL 10 pips
  = 100, TP 20 pips = 200. NEVER 1000/2000.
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
- Watcher watches 24 hours Mon-Fri (15-min wakes in the execution
  window, 30-min monitoring wakes outside: manage open trades,
  breakeven at +10 pips, close if idea dead, score/record setups).
  EXECUTION only 12:30-23:00 PKT London/New York. Silent after
  Friday 18:23 close-out and weekends. Friday close-out 18:23
  PKT, no new Friday evening executed trade.
- Entry ONLY on level retest-hold: setup forms (H4/H1 trend +
  sweep or body-close market shift + valid zone/level), price
  returns to the level and holds, entry at the level, SL behind
  invalidation, TP at 2R. Extended entries are NOT taken; record
  waiting/skipped with reason. This replaces the Grade A/B
  execution gate. R = SL distance; forex default SL 10 / TP 20
  pips; TP always 2R.
- Limits: max 3 executed/day, max 2 open, max 1 per currency
  direction, daily stop -2R, weekly stop -5R, SL mandatory, no
  execution in news blackout (+/-15 min; unsure = skip, record).
- Record every setup in automation/shadow/YYYY-MM-DD.md (same
  folder/format) with all fields plus executed or not and why;
  duplicate same pair+strategy+direction within 60 min.
  Non-executed scoring TP +2R / SL -1R / 4h expired; executed by
  real result. Daily report: executed trades FIRST
  (taken/won/lost/open/balance), then per-strategy table
  separate. Never merge executed and non-executed numbers.
- SL/TP unit table (2026-12-17) unchanged.
- Demo Spotware 5944336 only, never live, never IC Markets
  10128681. Credentials never shared.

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
