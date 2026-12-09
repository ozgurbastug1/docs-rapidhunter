# Chart Indicator Signal

Buy each scanned asset when a chart indicator signals, and sell when it signals the other way. The indicator is worked out by the node from the platform's candles, so the strategy needs no script and no outside package. This recipe uses Stochastic RSI on 1h candles.

This recipe builds on [Buy the Dip](010-buy-the-dip.md) for its layout, and reads its signal from [Chart Metrics](../040-metrics/027-chart-metrics.md).

## Motivation

Stochastic RSI measures where the RSI stands inside its own recent range. It swings between low and high more often than the RSI itself. A low reading says the asset has been sold hard for a while, and a high reading says the opposite. Many traders read the low end as a place to buy and the high end as a place to sell.

A chart metric makes that one declaration:

- **Each asset reads its own market.** With no `market` in the declaration, BTC reads `BTC/USDT`, ETH reads `ETH/USDT`, and so on, so one declaration serves every scanned asset.
- **It is ready from the first round.** The node starts the indicator from the platform's candles, so the strategy does not wait to collect a window the way a temporal metric does.
- **Any indicator could stand here.** Swap `stochasticRsi` for `supertrend` or any other indicator in the [reference](../040-metrics/028-chart-indicators-reference.md), and change the two thresholds to match what that indicator draws.

## The profile

Complete profile: [`docs/examples/recipe-chart-indicator-signal.jsonc`](../examples/recipe-chart-indicator-signal.jsonc). Highlights below.

```jsonc
"metricsConstant": {
  "oversold":     20,      // Buy below this reading (the indicator runs 0 to 100)
  "overbought":   80,      // Sell above this reading, once in profit
  "minProfitPct": 0.5      // % above the average buy price the sell needs
},

"metricsChart": {
  "stochHour": {
    "indicator": "stochasticRsi",
    "interval": "1h",
    "params": { "period": 14 }
  }
},

"states": {
  "checkBuy": {
    "check":     "stochHour < oversold",
    "onTrue":    "scoopBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkHigh": {
    "check":     "stochHour > overbought",
    "onTrue":    "checkProfit",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkProfit": {
    "check":     "100 * (marketSummary.bestBid / balance.avgBuyPrice) - 100 >= minProfitPct",
    "onTrue":    "scoopAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "checkBuy",
"stateBeginSell": "checkHigh"
```

## Walkthrough

**One declaration, three assets.** The profile lists BTC, ETH and SOL. `stochHour` has no `market`, so each asset gets its own value in every round.

**The indicator needs more candles than 1h keeps.** Stochastic RSI needs 100 candles, and the platform keeps 60 exact `1h` candles. The node puts approximate older candles behind the exact ones, so the indicator gives a value from the first round. The newest candles are always exact. See [History and approximate older candles](../040-metrics/027-chart-metrics.md#history-and-approximate-older-candles).

**The value changes once an hour.** The node works the indicator out again only when a new `1h` candle has closed, about 5 seconds after it closes. In between, every round reads the same number. A buy that fires in one round therefore tends to fire again in the next rounds until the hour turns, which is what the budget and the order distribution are there to absorb.

**Buying and selling use the same indicator.** `checkBuy` buys below `oversold`. The sell side starts at `checkHigh`, and sells only above `overbought` and only when the position is in profit, so a strategy never sells at a loss just because the oscillator is high.

**Unknown means nothing happens.** Right after a start, or when the platform holds no candles for an asset, the metric has no value. Every check routes `onUnknown` to `misc.skip`.

## Knobs

- **`oversold` and `overbought`** - how extreme the indicator must be before the strategy acts. Stochastic RSI runs from 0 to 100, so 20 and 80 are the usual marks. Another indicator draws on its own scale: look at its first values in the console and set the two numbers to match.
- **`interval`** - `15m` reacts sooner and trades more, `4h` is steadier and trades less.
- **`period`** - the indicator's own length. A shorter period swings faster. Each indicator's range is in the [reference](../040-metrics/028-chart-indicators-reference.md).
- **`exactOnly`** - add `"exactOnly": true` to refuse approximate older candles. The value then stays unknown until enough exact candles exist, which for this indicator on `1h` candles is never, so only use it with an indicator the exact history covers.
- **`minProfitPct`** - the profit the sell side demands.

## Failure modes

- **The profile is refused when it loads** - the message names the chart metric. The usual causes are a misspelled indicator key, a setting the indicator does not have, or a setting outside its range. Copy the key and the settings from the [reference](../040-metrics/028-chart-indicators-reference.md).
- **Nothing is ever bought** - the threshold does not fit the scale of the indicator. Read the value in the console, then move `oversold` into the range the indicator really draws.
- **Nothing is bought for a few seconds after a start** - expected: the first candles have not arrived yet, so the metric has no value and every check takes `onUnknown`.
- **The metric stays unknown for good** - the platform holds no candles for that market, or `exactOnly` is on and the exact history is too short.

## Where to go next

- Filter the buy side with a trend of Bitcoin, as in the pinned example in [Chart Metrics](../040-metrics/027-chart-metrics.md#a-pinned-trend-filter-used-by-a-functional-metric).
- Add a loss stop and a trailing exit, as in [Trend Hold with a Trailing Exit](060-trend-hold-trailing-exit.md).
