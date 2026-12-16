# ahmad-trading

Muse trading automation for Ahmad / Muhammad.

Demo only. No live money until the demo test in the roadmap passes.

- Broker: Spotware, cTrader demo account 5944336 (EUR) — Muse's
  account since 2026-12-04. The old IC Markets demo 10128681 (USD)
  stays with Claude.
- Balance on 2026-12-04 after closing the old EURUSD trade: €1,157.91
- System: Brad Goh "Market Mechanics" / Smart Money Concepts
- Pairs: EURUSD, GBPUSD, USDJPY, AUDUSD, USDCAD
- Sessions: London and New York, Pakistan time
- Connection in Muse: cTrader Remote MCP, trading mode, `https://mcp.ctrader.com/trading/mcp`

## What is in here

- `automation/RULEBOOK.md` — the rules every trade must follow
- `automation/STRATEGIES.md` — strategies S01 to S12
- `automation/ROADMAP.md` — the 9-step target and where it stands
- `automation/journal/` — one file per day, every run and every trade
- `automation/backtest/JOURNAL.md` — the slow backtest toward 500 setups
- `trading-notes/` — notes from the courses Ahmad sent to Claude

## First Muse test

2026-12-04, demo only: EURUSD SELL 0.01 lot, entry 1.08194, SL 1.08294, TP 1.07994.
Closed the same day at 1.08194. Net -$0.06 commission. This was a
connectivity ping, not a strategy setup. See `automation/journal/2026-12-04.md`.
