# Roadmap — 9 steps

Target given by Muhammad / Ahmad, 2026-12-03 / 2026-12-04.

## Steps

1. Learn Muse — in progress. Muse is the agent now, not Claude.
2. Set up cTrader with MCP in Muse — done 2026-12-04.
   Remote MCP `https://mcp.ctrader.com/trading/mcp`, trading mode,
   IC Markets demo 10128681.
3. Learn how a forex broker works, how to take trades, sign up
   on a broker (IC Markets preferred), ping a test trade by prompt
   — done 2026-12-04 on demo. EURUSD SELL 0.01 lot, entry 1.08194,
   closed at 1.08194, net -$0.06.
4. Teach step by step how to take a trade, set rules and discipline,
   focus on one pair, same timezone every day — rulebook written,
   see `automation/RULEBOOK.md`. Conflict open: Step 4 says one pair,
   the current test runs 5 pairs. Decide before the funded challenge.
5. Automated backtesting — feed 500 setups, find the top 10 most
   frequent — started slow in Claude, to be restarted in Muse.
   See `automation/backtest/JOURNAL.md`.
6. Find the top 5 toughest setups that normal people skip and only
   elite traders take — after Step 5.
7. Plan from the full picture how this can be entirely automated.
8. Run the automation 1 to 2 weeks to properly test the strategy.
9. Sign up for a funded-account challenge, pass it, get a funded
   account — only after Steps 5 to 8 show a positive, low-drawdown
   demo result. Funded rules are typically about 5% daily and
   10% total drawdown.

## Status on 2026-12-04

- cTrader connected and verified in Muse. Balance $144.60, flat.
- GitHub repo `ahmadariftrader-boop/ahmad-trading` created by the
  user, empty at first check. This push is its first content.
- GitHub App installation still needs All repositories selected
  so Muse keeps access to the new repo.
- Oracle server: not needed for the Muse scheduled-task route.
  Keep it for later if a Python / Open API bot is needed.
