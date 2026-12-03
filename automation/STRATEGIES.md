# Strategies S01 to S12

Rebuilt from Claude's strategy library, 2026-12-02. All trades
0.01 lot on demo, SL and TP mandatory, minimum 1:2 R:R.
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

## Loosening agreed 2026-12-03

- S10 body rule 60% to 50%.
- S04: a touch within 1 pip of the Asia low counts as a sweep.
- S07 / S08 also run on M5, not only M15.

These changes are an experiment. Keep their results separate in the
journal so we can tell if they help or hurt.

## Guardrails from the high-frequency test

- One dollar-direction bet at a time. EURUSD and GBPUSD sells together
  are the same dollar bet and can lose together.
- No S06 after 4 PM UTC.
- Move an Asia-session trade to breakeven before London opens, and a
  London trade to breakeven or close before New York opens.
- Daily auto-trade loss limit $25, or equity under $100, stops trading
  for the day so the test account survives.
