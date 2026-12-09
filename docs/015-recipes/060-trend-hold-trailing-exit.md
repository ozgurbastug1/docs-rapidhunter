# Trend Hold with a Trailing Exit

A trend-following strategy that holds: buy while the four hour trend is up, keep the position across as many rounds as the trend lasts, and sell on the first of three exits - a loss stop, a trailing exit under the day's high, or the trend turning down.

It answers a question many profiles run into: how does a strategy remember that it is "in a trade" when a profile has no variables it can write? This recipe needs none. The position itself is the memory.

## Motivation

A trend strategy has two modes: waiting for a trend, and riding one. Riding needs memory across rounds - where you bought, how high the price has gone since - and Rapid Hunter does not have user-writable state across rounds. Three things it does keep serve instead:

- **The holding.** Once the buy has filled, the asset is held until a sell fills. That is the mode.
- **The average buy price.** `balance.avgBuyPrice` remembers where you bought, from your actual trades.
- **A temporal window.** A [temporal metric](../140-glossary.md#temporal-metric) remembers the highest price of the last day, round after round.

## The profile

Complete profile: [`docs/examples/recipe-trend-hold-trailing-exit.jsonc`](../examples/recipe-trend-hold-trailing-exit.jsonc). Highlights below.

```jsonc
"metricsConstant": {
  "entryGap":     1.0,     // Buy only while the ask is at most this far above the fast average, in percent
  "stopLossPct": -6.0,     // Sell when the bid is this far under the average buy price, in percent
  "trailPct":    -4.0      // Once in profit, sell when the bid is this far under the day's high, in percent
},

"metricsPlatform": {
  "emaFast": { "use": "markets.marketIndicators.ema9_val",  "override": { "interval": "4h" } },
  "emaSlow": { "use": "markets.marketIndicators.ema21_val", "override": { "interval": "4h" } }
},

"metricsFunctional": {
  "entryRoom": "100.0 * (marketSummary.bestAsk / emaFast) - 100.0",
  "fromBasis": "100.0 * (marketSummary.bestBid / balance.avgBuyPrice) - 100.0"
},

"metricsTemporal": {
  "dayPrice": {
    "use":         "marketSummary.lastPrice",
    "binSecs":     900,       // Fifteen minute bins
    "counts":      96,        // 96 bins of fifteen minutes, so the last day
    "minimumBins": 4,
    "calculate": {
      "fromPeak": "100.0 * (marketSummary.bestBid / high) - 100.0"
    }
  }
},

"states": {
  "checkEntry": {
    "check":     "emaFast > emaSlow && entryRoom >= 0.0 && entryRoom <= entryGap",
    "onTrue":    "enterTrend",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkStop": {
    "check":     "fromBasis <= stopLossPct",
    "onTrue":    "exitTrend",
    "onFalse":   "checkTrail",
    "onUnknown": "checkTrail"
  },
  "checkTrail": {
    "check":     "fromBasis > 0.0 && dayPrice.fromPeak <= trailPct",
    "onTrue":    "exitTrend",
    "onFalse":   "checkTrend",
    "onUnknown": "checkTrend"
  },
  "checkTrend": {
    "check":     "emaFast < emaSlow",
    "onTrue":    "exitTrend",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "checkEntry",
"stateBeginSell": "checkStop"
```

## Walkthrough

**A regime that holds by itself.** The trend is read from two [platform indicators](../040-metrics/025-platform-metrics.md#technical-indicators): the 9 and the 21 candle exponential averages of the four hour chart. While the fast one is above the slow one the trend is up, and that stays true for days without the profile storing anything. Both values are built from completed candles, so they change only when a four hour candle closes.

**A strict way in, a loose way out.** The buy side asks for three things at once: the trend is up, the price is above the fast average, and it is not more than `entryGap` above it, so the strategy does not chase a candle that has already run. The sell side needs only one of its three exits. Because getting in is harder than staying in, small moves do not shake a held position: once it holds the asset, it keeps holding until an exit says otherwise. After an exit, though, the next round buys again whenever the entry still holds, see [Failure modes](#failure-modes).

**The position is the mode.** The buy action aims at the asset's `compete` budget less what the asset already holds, so once the position is full the buy side has nothing left to place, however often `checkEntry` comes out true. The sell side, meanwhile, runs every round on what is held.

**Three exits, in order.** The sell side starts at `checkStop` and falls through:

1. **Loss stop.** `fromBasis` compares the bid with `balance.avgBuyPrice`, the average price of your actual buys. At `stopLossPct` under it, sell.
2. **Trailing exit.** `dayPrice.fromPeak` measures how far the bid sits under the highest price of the last day. Once the position is in profit, a drop of `trailPct` from that high sells, so a rise that turns back gives up only part of what it gained.
3. **Trend exit.** When the fast average crosses under the slow one, the trend that justified the trade is over, so sell.

**Why a window high, not the high since the buy.** The profile cannot store the highest price since its entry, but a temporal window can keep the highest price of a fixed period. Over a day, that comes close to a trailing stop: the reference rises with the price and never falls while new highs keep coming. The Chandelier Exit, a well-known trailing stop, works the same way, from the highest high of a fixed number of candles.

## Knobs

- **`stopLossPct`** - how much loss a trade may take before it is cut. Tighter stops cut more trades that would have recovered.
- **`trailPct`** and the window (`binSecs` × `counts`) - a smaller drop or a shorter window locks gains in sooner but sells on ordinary pullbacks; a longer window lets a trend breathe.
- **`entryGap`** - how far above the fast average a buy is still allowed. Zero means buying only right at the average; larger values buy more often, at worse prices.
- **The candle length** in `override` - `"1h"` reacts sooner and gives more trades; `"1d"` gives fewer, longer ones.
- **`compete`** - the size of the position per asset.

## Failure modes

- **Sells right after buying.** The trailing exit needs the position in profit, but the trend exit does not: if the averages are about to cross, a fresh buy can meet a trend exit a few candles later. Ask for some distance between the averages at entry, for example `emaFast > 1.005 * emaSlow` in `checkEntry`, or read the trend from a longer candle length.
- **Buys again right after an exit.** The loss stop and the trailing exit sell while the trend may still be up, and the pullback that sold can leave the price right at the fast average, so the next round's `checkEntry` buys again. To pause after a sell, declare `"tradesSideCross": { "ownToday": true }` in `metricsSimple` and add `tradesSideCross.ownToday == 0` to `checkEntry`. On the buy side it is 1 once the strategy has sold that day (UTC), so no new buy comes before the next day.
- **Never buys.** `entryRoom` is outside `0` to `entryGap` most of the time, so the price is either under the fast average or has run ahead of it. Watch `entryRoom` in the console with `level: "detailed"`.
- **The trailing exit never fires in the first hour.** `dayPrice` has no value until `minimumBins` bins have filled, so `checkTrail` takes its unknown branch and falls through to `checkTrend`. This is expected.
- **Exits on a quick wick.** `fromPeak` reads the live bid against a high that may come from a single spike. A larger `trailPct` or bigger bins smooth it.

## Where to go next

- Steer it from outside: read a [pool directive](../040-metrics/025-platform-metrics.md#pool-directives) as a switch in `checkEntry`, so you can stop new entries without touching the exits.
- Add more assets with [Dynamic Assets](../030-assets-and-budget.md#dynamic-assets) and a cap on found assets, see [How many assets can one strategy run?](../145-faq.md#how-many-assets-can-one-strategy-run)
