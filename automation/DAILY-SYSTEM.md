# Daily System — autonomous, v2

Updated 2026-12-04, on Muhammad's instruction: no laptop, no daily
commands from him. Muse decides the time, pair and strategy from
the course and the PDF, takes the trades itself on schedule, and
reports the results. Demo only.

## Account

- IC Markets demo 10128681, USD, balance $144.60 on 2026-12-04
- cTrader Remote MCP in Muse, trading mode
- GitHub repo: ahmadariftrader-boop/ahmad-trading, branch main
- Goal: pass a funded account challenge after 1-2 weeks of good
  demo results with low drawdown. No live money before that.

## Schedule (PKT, Mon to Fri)

- 13:00 — London scan and trade. Check balance, open positions,
  H4 / H1 / M15 / M5 for EURUSD, GBPUSD, USDJPY, AUDUSD, USDCAD.
  Rank every S01-S12 setup found. Take the best 1 trade.
- 18:00 — New York check. If the London trade is still open,
  check SL / TP, move to breakeven if it is in profit, or close
  if the idea is dead. If no trade was taken at 13:00, scan again
  and take the best 1 trade then.
- 21:00 — Daily report to Muhammad in Roman English, plus journal
  update pushed to GitHub.

Crons: `daily-trade-london`, `daily-trade-new-york`,
`daily-trade-report`. Owner: goal get-a-funded-trading-account.

## Trade rule — one trade a day, must take it

- 1 trade per trading day, 0.01 lot, market, SL and TP mandatory,
  minimum 1:2 R:R. Example: SL 10 pips, TP 20 pips, risk about $1.
- Pick the best setup across all 5 pairs and all 12 strategies.
  Strongest first: trend aligned on H4/H1, liquidity sweep,
  body-close market shift, pullback to a valid zone.
- If no setup is clean, still take the best available one and
  mark it in the journal as a learning trade, with why it was weak.
  Do not skip the day. Do not take a second trade to recover a loss.
- Daily loss limit $3 (about 2%). Equity under $100 stops all
  trading until Muhammad reviews it.
- Stay out 15 minutes before and after high-impact news.
- One dollar-direction bet at a time. No Martingale, no averaging.

## Learning from mistakes

Every trade, win or lose, gets a journal entry the same day:
- Strategy, pair, direction, entry, SL, TP, exit, P&L, balance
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
- If the account hits the daily loss limit or equity under $100,
  stop, report, and wait for Muhammad.
