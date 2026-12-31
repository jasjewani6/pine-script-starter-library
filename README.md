# Pine Script Starter Library

Five classic trading strategies and a blank template for TradingView, written to be read. Every script uses the same layout and the same risk controls, so once you understand one you can follow them all.

Created by **Jas Jewani**. Free to use and change under the [MIT License](LICENSE).

> **These are teaching examples, not money-making systems.** No performance figures are published here. Results depend on the market, timeframe, costs and dates you choose, so test them yourself.

## The strategies

| File | Idea | Weak spot |
|---|---|---|
| [Moving average crossover](strategies/01-moving-average-crossover.txt) | Own the market while the 50 average is above the 200 | Sideways markets |
| [Donchian breakout](strategies/02-donchian-breakout.txt) | Buy a 55-bar high, leave on a 20-bar low | Many small losses between big wins |
| [Trend pullback](strategies/03-trend-pullback.txt) | Buy the recovery after a dip in a strong trend | The dip that keeps falling |
| [RSI mean reversion](strategies/04-rsi-mean-reversion.txt) | Buy a sharp drop in a long-term uptrend | Crashes |
| [Bollinger squeeze breakout](strategies/05-bollinger-squeeze-breakout.txt) | Buy the break after a quiet spell | False breakouts |
| [Blank template](strategies/00-blank-template.txt) | Add your own two rules, keep the risk controls | Up to you |

All of them are long only.

## How to use one

1. Open a file above and click the **Copy raw file** button.
2. In TradingView, open a chart and then the **Pine Editor**.
3. Delete what is there, paste the script, and click **Add to chart**.
4. Open the **Strategy Tester** to see the trades.
5. Set the commission and slippage to match your broker, in the strategy's **Properties**.
6. Work through the [backtest checklist](docs/backtest-checklist.md) before believing the result.

## Risk controls in every script

- **Position size comes from the stop.** By default a stopped trade loses about 1% of equity. A price gap can make it lose more.
- **No leverage by default.** A position is capped at 95% of the account.
- **The stop is fixed at entry.** It never moves.
- **Trading stops after a 25% drawdown.** This closes any open trade and is permanent for that test. A backtest that ends early has probably hit this limit.
- **Costs are included.** Commission is 0.1% per order, plus 2 ticks of slippage.
- **No peeking ahead.** Signals use closed bars and fill on the next open.

## Contributing

Fixes and new strategies are welcome. Start from the blank template, state where the idea struggles, and do not include profit claims.

## Disclaimer

For education only. This is not financial advice. Trading can lose you money, and past results do not predict future ones. TradingView is a trademark of its owner, and this project is not affiliated with it.
