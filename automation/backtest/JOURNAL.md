# Backtest journal — toward 500 setups

Target: 500 setups, then report the top 10 most frequent setups
and the top 5 toughest setups that only elite traders take.

Method agreed with Ahmad in Claude, to restart in Muse:
slow and token-light. Each run checks a small slice of history
(one pair, one old day, M15), records how many setups formed,
and whether TP or SL hit first.

## Totals so far

- Setups checked: 3 in Muse (all EURUSD, 2026-12-03, 30-min bars)
- Wins / losses: 2 wins, 1 loss (net +30 pips at 10-pip SL / 20-pip TP)
- Per strategy: S01/S04 1W/0L, S02 1W/0L, S21 0W/1L
- Carried over from Claude: the slow backtest had started on
  2026-12-03, but its counts were in Claude's session, not in
  this repo yet. Do not copy those counts here without the
  underlying journal entries.

## Log

- 2026-12-04: journal created. Backtest not started yet in Muse.

- 2026-12-05 (batch 1, day checked 2026-12-03, EURUSD):
  Data note: cTrader get_trendbars was blocked in this session
  (HTTP 403 on every MCP call, including get_version, with the
  runtime's background-preparation egress restriction), so bars
  came from Finnhub / OANDA 30-minute candles via public search
  data, not from cTrader. Day range 1.08440-1.08063 (37.7 pips);
  H1/H4 trend down all day (below falling EMA20/EMA50). M15-only
  strategies (S07/S08 on M5/M15, S13/S14 FVG) could not be
  checked — they need M15 bars. Next batch should re-check this
  day from cTrader M15 in the main chat.
  Asia range (PKT): high 1.08440, low 1.08121. London high
  1.08411, NY low 1.08063.
  1. S01/S04 LONG, London, WIN +20 pips. Asia low 1.08121
     swept at 13:00 PKT (low 1.08114, within the 1-pip
     loosening), close back inside; 14:00 bar retested the
     sweep low (1.08112); shift up on 13:30/14:30 closes.
     Entry 1.0820, SL 1.0810, TP 1.0840 — TP hit 15:00 PKT
     bar (high 1.08411). S12 double bottom (1.0811 tagged
     twice) and a 30-min engulfing bar at 14:30 were
     confluence on the same trade, not separate setups.
  2. S02 SHORT, trend pullback, London bounce rejection into
     NY open, WIN +20 pips. Bounce capped at 1.08411, rolled
     over (16:30 close 1.08318). Entry 1.0830 at 17:00 PKT,
     SL 1.0840, TP 1.0810 — TP hit 19:30 PKT bar (low
     1.08063). Note: SL sat 1 pip under the London high
     1.08411, thin but never touched (post-entry high 1.08362).
     S09 NY-open momentum was confluence on the same trade.
  3. S21 LONG, NY open + Asia sweep, LOSS -10 pips. Asia low
     swept at 19:30 PKT (low 1.08063), close back inside
     1.08139; shift up to 1.08318 by 21:00. Entry 1.0818 at
     20:30 PKT (30 min after ISM Services, outside the news
     blackout), SL 1.0808, TP 1.0838 — TP never reached
     (max 1.08318), SL hit 05:30 PKT on 2026-12-04 (low
     1.08040). Reason: counter-trend sweep long into a strong
     H1 downtrend, taken after the ISM bounce had already faded.
  Clearest win: #1, S01/S04 London sweep long — clean sweep,
  retest, shift, TP hit within an hour.
  Clearest loss: #3, S21 NY sweep long — same pattern as #1,
  but taken late in the day into a downtrend that kept making
  lower lows overnight; the bounce never held.
  Repeated type: the Asia-low sweep + shift long appeared
  twice (#1 London, #3 NY) with opposite outcomes — the
  pattern is not the edge on its own; the London session and
  a trend-aligned retest made the difference.
  Considered, not counted: S05/S06 Asia breakdown short —
  outcome flips on 1-2 pips of entry (Asia low 1.08121 vs
  20-pip TP), not clean; S03 — no 30-min close outside the
  Asia range in London; S10 — no three consecutive 30-min
  candles with body >=50%; S11 — 1.0851 broken floor never
  retested, 1.0800 never reached; S17 long — H1 trend was
  down, so a long fails the "H1 trend in same direction"
  condition; S19 — prev-week low 1.08638, price already
  below it all day; S20 — first 30-min London bar closed up,
  against the downtrend, so no short; S23/S24 — no pin bar
  or morning/evening star on 30-min bars.

- 2026-12-12 (batch 2, weekend mechanical backtest, Asia-range
  breakout S03/S18 family): Yahoo Finance M15, 21 Sep–11 Dec 2026,
  10 forex pairs, first London/NY M15 close outside 00:00–07:00 UTC
  Asia range, SL 10 / TP 20 pips, same-bar SL+TP counted as loss,
  no spread/commission, no breakeven rule. cTrader was 403-blocked
  in the background session, so this is provisional public data,
  not cTrader bars. Result: 551 setups, 205W/346L (37.2%), +640
  pips gross; +89 pips after 1 pip/trade cost, -186 after 1.5.
  Tight Asia range (<20 pips): 169 setups, 42.6%, +470 pips — the
  strongest signal. Pairs: GBPUSD 50.0%, EURUSD 47.4%, NZDUSD
  44.9% strong; USDCAD 27.1%, USDCHF 27.6% weak. The two rules
  added 2026-12-12 (skip <1-pip marginal break, skip wrong-side
  SL) showed no benefit in this M15-close proxy (marginal 36.6%,
  1-10 pips 36.7%, 10-20 pips 41.5%, 20+ pips 45.5%); rules stay
  for week 2 live judging since live scan entries differ from
  M15-close entries. Full Roman English report:
  workspace/proactivity/weekend-backtest-2026-12-12/.
  These 551 mechanical setups do not replace the 500 curated
  setups target; curated count remains 3.
