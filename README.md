# Trading Systems

Two and a half years of building automated trading tools in Python and MQL5.

**Status:** systems running on demo and live accounts. All strategy code is private.

## What I build

- **Multi-strategy execution bot (Python):** turns signals from several strategies into MetaTrader 5 orders with stops, targets and time exits set automatically, sized to a fixed dollar risk per trade.
- **Expert Advisors (MQL5):** automated trend, mean reversion and breakout systems, a hedging tool, and a daily loss kill switch that shuts the terminal once the limit is hit.
- **Market alert bots (Python):** Telegram bots that watch several markets on several timeframes, with retry logic and backup data feeds.
- **Research tools:** trade log analysis to find weak hours and conditions, and a [Monte Carlo risk simulator](https://github.com/rohitsinghh384-dot/monte-carlo-risk).

One of my algorithms was demo-tested by 15 traders and bought by 2.

## What is not in this repo

No strategy rules, signals, markets traded, parameters, basket design, backtests, trade logs or performance data.
