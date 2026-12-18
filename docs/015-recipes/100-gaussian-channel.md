# Gaussian Channel

Buy an asset when its price closes out above a channel drawn around a Gaussian filter, and leave when the price falls back below the filter. The filter is a [chart indicator](../040-metrics/027-chart-metrics.md) the node works out itself, and the width of the channel comes from the platform's average true range.

This recipe builds on [Buy the Dip](010-buy-the-dip.md) for its layout and on [Momentum Rotation](080-momentum-rotation.md) for its actions. It shows the metrics and the states that differ, and leaves the declarations of limits, order distributions and actions to those two recipes.

## Motivation

A Gaussian filter is a moving average that smooths the close several times over, so it follows the price with little lag and few false turns. A channel is the filter with a band above and a band below it. A price above the upper band says the move is strong, and a price back under the filter says the move is over.

The classic channel, as many traders draw it, has three parts:

- **The center line** is a Gaussian filter, here with a period of 144 and 4 passes, on daily candles.
- **The bands** sit 1.414 times a range value above and below the center line.
- **The signal** is the price against the bands and the center line.

The manual offers two versions. The first can be written today, and it differs from the classic channel in two ways, stated below. The second is the exact one, and it needs a setting that arrives with the next node release.

## Today's version

The center line is a chart metric. The bands use the platform's 21-candle average true range on daily candles, which is the range value the platform already serves.

```jsonc
"metricsConstant": {
  "bandFactor": 1.414      // How many ranges the bands sit from the center line
},

"metricsSimple": {
  "marketSummary": { "bestBid": true }
},

"metricsChart": {
  "gcMid": {
    "indicator": "ehlersGaussianFilter",
    "interval": "1d",
    "params": { "period": 144, "passes": 4 },
    "venue": "current"      // The daily candles of your vault's own venue
  }
},

"metricsPlatform": {
  "gcRange": {              // Average true range over 21 daily candles, in the asset's own price
    "use": "exchanges.exchangeMarketIndicators.atr21_val",
    "override": { "venue": "current", "interval": "1d" }
  }
},

"metricsFunctional": {
  "gcUpper": "gcMid + bandFactor * gcRange",
  "gcLower": "gcMid - bandFactor * gcRange"
},

"states": {
  "checkBreakout": {                                   // Buying starts here: the price is above the upper band
    "check":     "marketSummary.bestBid > gcUpper",
    "onTrue":    "leaderBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkExit": {                                       // Selling starts here: the price fell back under the center line
    "check":     "marketSummary.bestBid < gcMid",
    "onTrue":    "rotateAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "checkBreakout",
"stateBeginSell": "checkExit"
```

`gcLower` is not used by the two states above. Read it when you want a stop below the channel, or a buy that waits for a dip to the lower band.

What differs from the classic channel:

- **The filter reads the close.** The classic channel feeds the filter the average of high, low and close (HLC3), and the chart indicator reads the close only.
- **The range is an average true range.** The classic channel runs the same filter over the true range of each candle. The platform's reading is a 21-candle average of it, which is a close cousin and not the same line.

Both pieces are pinned to the same venue and the same candle length on purpose. `"venue": "current"` makes the filter and the range read your vault's own market, and `1d` on both keeps the two on the same candles. Leave `interval` out of the platform reading and it is taken on 5-minute candles, so the bands would be far too narrow for a center line drawn on daily candles.

The center line needs the history of an indicator with a long memory. See [How much history an indicator gets](../040-metrics/027-chart-metrics.md#how-much-history-an-indicator-gets).

## The exact version

> **This version arrives with the next node release.** It uses the `source` field of a chart metric, which older nodes do not have. A profile that names it is refused by an older node, so use today's version until your node is updated.

The `source` field says which series of the candle an indicator reads. An indicator that reads the close alone can read `open`, `high`, `low`, `hl2`, `hlc3`, `ohlc4`, `trueRange` or `volume` instead. With `source` the same filter can read `hlc3`, or the `trueRange` of each candle. The classic channel then becomes exact: the center line is the filter over HLC3, the range is the same filter over the true range, and the bands sit 1.414 ranges from the center line.

```jsonc
"metricsConstant": {
  "bandFactor": 1.414
},

"metricsChart": {
  "gcMid": {
    "indicator": "ehlersGaussianFilter",
    "interval": "1d",
    "source": "hlc3",
    "params": { "period": 144, "passes": 4 },
    "venue": "current"
  },
  "gcRange": {
    "indicator": "ehlersGaussianFilter",
    "interval": "1d",
    "source": "trueRange",
    "params": { "period": 144, "passes": 4 },
    "venue": "current"
  }
},

"metricsFunctional": {
  "gcUpper": "gcMid + bandFactor * gcRange",
  "gcLower": "gcMid - bandFactor * gcRange"
}
```

The states are the same as in today's version. A `source` you leave out is the close, so profiles written before the setting keep their values.

## Walkthrough

**One declaration serves every asset.** Neither chart metric names a `market`, so each scanned asset reads its own daily candles.

**The bands follow the volatility.** A wide range means a wide channel, so a calm asset breaks out on a small move and a wild asset needs a large one.

**A new value arrives once a day.** The node works a `1d` indicator out again only when a new daily candle has closed, so the channel is the same all day, and every round reads the same numbers. Only the price moves against it. See [When values are worked out](../040-metrics/027-chart-metrics.md#when-values-are-worked-out).

**Unknown means nothing happens.** An asset with no daily candles yet has no center line, so both states take `onUnknown` and skip it.

## Knobs

- **`period` and `passes`** - a longer period gives a slower, smoother line. More passes smooth it further. Each range is in the [reference](../040-metrics/028-chart-indicators-reference.md).
- **`bandFactor`** - a wider factor demands a stronger breakout before a buy, and trades less.
- **The exit** - leaving at the center line is the quick choice. Leaving at `gcLower` holds through more noise.

## Failure modes

- **Nothing is ever bought** - the channel is too wide for the asset. Lower `bandFactor`, or check that `gcRange` reads on `1d` candles.
- **The bands look far too narrow** - the platform reading has no `interval`, so it is taken on 5-minute candles. Pin it to `1d`.
- **The profile is refused, naming `source`** - your node does not have the field yet. Use today's version.
- **The profile is refused, saying the indicator takes no source** - that indicator reads other parts of each candle itself. Only an indicator reading the close alone takes a `source`.

## Where to go next

- Add a loss stop and a trailing exit, as in [Trend Hold with a Trailing Exit](060-trend-hold-trailing-exit.md).
- Hold only the strongest assets with [custom scoring](../090-custom-scoring.md), as in [Momentum Rotation](080-momentum-rotation.md).
