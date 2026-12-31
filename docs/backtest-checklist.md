# Backtest checklist

A good-looking backtest is easy to produce by accident. Work through this list before trusting one.

## Before you run it

- [ ] I wrote down why this idea should work.
- [ ] Commission and slippage match my real broker.
- [ ] Funding, swap or borrowing fees are considered. These scripts do **not** include them.

## Split the history

1. Set **Test until** to a date about two thirds of the way through your data.
2. Make all your changes using only that first part.
3. Set **Test from** to that date, move **Test until** to today, and run it **once**.

If the second part is much worse, the settings were probably fitted to the past. Changing them and trying again uses up the test.

## Reading the result

- [ ] There are at least 100 trades. With 20 or 30, luck can explain almost anything.
- [ ] It still works when each setting is moved up and down by about 20%.
- [ ] It still works with doubled costs.
- [ ] It does not depend on one or two huge trades.
- [ ] I compared it with simply buying and holding.
- [ ] I could live through the worst drawdown, and one half as large again.
- [ ] I tried other markets, including ones that did badly. Testing only today's winners flatters every strategy.

## Record it honestly

| Item | Your result |
|---|---|
| Market and timeframe | |
| Dates, first part / second part | |
| Commission and slippage | |
| Number of trades | |
| Net profit after costs | |
| Buy and hold over the same dates | |
| Maximum drawdown | |
| Profit factor, first part / second part | |
| How many versions I tried | |

The last row matters most. The more versions you try, the more likely the best one is luck.
