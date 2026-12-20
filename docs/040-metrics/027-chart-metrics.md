# Chart Metrics

A chart metric is a reading a trader would draw on a price chart: a moving average, an oscillator, a band, a volume indicator, a candlestick pattern or a chart pattern. The node works it out itself from the platform's candles, so you read a finished number and run no script and no package of your own.

There are 439 of them, each called an **indicator**. The [Chart Indicators Reference](028-chart-indicators-reference.md) lists every indicator with its settings, its default and range for each, and the number of candles it needs.

Chart metrics have a value within the first [rounds](../140-glossary.md#round) after a start, because the node reads the history the platform already holds. That sets them apart from a [temporal metric](050-temporal-metrics.md), which fills only from what the strategy sees while it runs.

## The declaration

Chart metrics are an **open catalog**, like platform metrics: you choose the name, and the indicator is written once in the declaration.

```jsonc
"metricsChart": {
  "universalOsc": {                             // Name the chart metric as you like
    "indicator": "ehlersUniversalOscillator",   // Required: an indicator key from the reference
    "interval": "4h",                           // Required: the candle length, 1m, 5m, 15m, 1h, 4h, 1d or 1w
    "params": { "band": 20 },                   // Optional: settings of the indicator, each inside its range
    "output": "value",                          // Optional: value when left out; only mesaAdaptiveMovingAverage has another, fama
    "market": "BTC/USDT",                       // Optional: pins one market. Leave it out to read each scanned asset's own market
    "venue": "current",                         // Optional: one venue's own candles, "current" for your vault's. Leave it out for every venue combined
    "exactOnly": false                          // Optional: true never uses approximate older candles
  }
}
```

| Field | Required | What it does |
| --- | --- | --- |
| `indicator` | yes | The indicator key, copied from the [reference](028-chart-indicators-reference.md). |
| `interval` | yes | The candle length: `1m`, `5m`, `15m`, `1h`, `4h`, `1d` or `1w`. |
| `params` | no | Settings of the indicator. A setting you leave out takes its default. |
| `output` | no | Which output to read, `value` when left out. Only `mesaAdaptiveMovingAverage` has a second one, `fama`, the slower line that follows it. |
| `market` | no | Pins one market, written like `BTC/USDT`. |
| `exactOnly` | no | `true` refuses approximate older candles. See [History](#history-and-approximate-older-candles). |
| `source` | no | The candle series an indicator that reads the close alone reads instead: `open`, `high`, `low`, `hl2`, `hlc3`, `ohlc4`, `trueRange` or `volume`. Left out, the close. See [the Gaussian Channel recipe](../015-recipes/100-gaussian-channel.md#the-exact-version). |

The profile is refused when it loads if a declaration has:

- an unknown indicator, interval, output or source
- a setting the indicator does not have
- a setting outside its range, or a fraction where the indicator wants a whole number
- a market that is not written like `BTC/USDT`
- a `source` on an indicator that reads other parts of each candle itself, such as `supertrend`
- any other field

The message names the metric, so a typo is easy to find.

## Where chart metrics sit

The family sits right after `metricsPlatform` and before `metricsDerived`:

```
constant → simple → platform → chart → derived → functional → temporal → alternative → final
```

Functional, temporal, alternative and final metrics, [states](../080-states-and-start.md), [limits](../050-limits.md) and [actions](../070-actions.md) can all use a chart metric by its name. A chart metric itself reads only candles, never another metric.

## One value per asset, or one for the round

- **Without `market`**, each scanned asset gets its own value, worked out from its own market against the strategy's quote asset. For BTC in a USDT strategy that is `BTC/USDT`.
- **With `market`**, the metric reads that one market, and every asset sees the same value in the round. This suits a filter such as "only trade while Bitcoin is in an uptrend".

The pair is named with the asset as your vault's venue writes it.

## Every venue, or one venue

`venue` decides whose candles the indicator reads, and it has three forms, as for a [platform reading](025-platform-metrics.md#pinning-the-venue).

| You write | The candles |
| --- | --- |
| nothing at all | The platform's **combined market** over every venue it tracks. An asset the platform has no combined market for has no value. |
| `"venue": "current"` | The candles of **your vault's own venue**. Follows the strategy wherever it runs. |
| `"venue": "kucoin"` | The candles of **that one venue**, whichever venue the strategy runs on. |

A venue's candles are read one market per call, inside the same allowance, while the combined candles of up to 100 markets come in one call. The platform finds a venue's market by the pair as the venue writes it, so an asset that only that venue lists still has candles.

## When values are worked out

The node reads the candles from the platform between rounds, about 5 seconds after each candle closes. Every strategy on the node shares those reads, so a market is read once however many strategies use it. The node works an indicator out again only when a new candle has closed, so a 4h indicator changes every four hours and costs nothing in between.

A round never waits for any of this. It uses the value that is ready. The node keeps the candles in memory only and writes nothing to disk.

## History and approximate older candles

An indicator needs a number of candles before it gives a value. The platform keeps exact candles for each length as follows:

| Candle | Exact history | Candles kept |
| --- | --- | ---: |
| `1m` | 8 hours | 480 |
| `5m` | 60 hours | 720 |
| `15m` | 60 hours | 240 |
| `1h` | 60 hours | 60 |
| `4h` | 12 weeks | 504 |
| `1d` | 240 days | 240 |
| `1w` | 240 days | 34 |

An indicator that needs more than that still starts at once. The node puts approximate older candles behind the exact ones, built from another candle length the platform stores, and uses up to twice the number of candles the indicator needs:

| Candle | Older candles built from |
| --- | --- |
| `1m` | `5m` |
| `5m`, `15m`, `1h` | `4h` |
| `4h` | `12h` |
| `1d`, `1w` | 73-hour candles |

The newest candles are always exact. The older ones only warm the indicator up. Where the platform's older history has a gap, the node bridges it with a straight line from the candle before the gap to the candle after it, and those bridged candles carry no volume. Set `"exactOnly": true` to refuse them. The value then stays unknown while the exact history is shorter than the indicator needs. The platform keeps a fixed window, so for a long indicator on a short candle that means always.

## How much history an indicator gets

An indicator is given every exact candle the platform keeps for its length, up to the counts in the table above: on `1d` that is up to 240 candles. It is not cut to the number of candles the reference lists as needed, and a longer window never makes the node ask for more.

An indicator that carries its previous value forward, a recursive filter such as `ehlersGaussianFilter`, starts at the oldest candle it is given and runs forward to the newest. Its value is only as settled as the history behind it. With a period of 144 and 4 passes on `1d` candles, the 240 candles it can be given are enough: all the candles before them would weigh less than a ten-millionth in its newest value, so a chart with years of history draws the same line.

A recently listed asset has fewer candles than that, so its filter has settled less. Expect its first values to differ from the line the same filter draws once the asset has a full history, and treat an early signal on it with care. Setting `"exactOnly": true` does not change this, as it only refuses the approximate older candles described above.

## When a value is unknown

A chart metric has no value, and a state check using it takes its `onUnknown` branch, when:

- the first candles have not arrived yet, which is the case for the first seconds after a start
- the platform holds no candles for the market
- the history is too short and `exactOnly` is on
- the indicator gives no value on that history, for example on a flat market
- the newest candle closed more than three candle lengths ago, which means the reading stopped arriving

A value that is unknown is never replaced by an invented one. Pair the metric with an [alternative metric](060-alternative-metrics.md) if you want a fallback.

## Volume

The volume of a candle is the pair's trading volume over the last 24 hours as it stood at that candle. It is not the volume traded within the candle. An indicator that reads volume is therefore an approximation, and the reference marks those indicators in its volume column. A candle the platform holds no volume for carries no volume, it is never read as zero, and each indicator that reads volume either passes such a candle over or gives no value.

## The platform allowance

Chart reads stay inside your pool key's [Platform API](../140-glossary.md#platform-api) allowance. A read of markets whose whole history the node still needs takes at most 20 markets in one call, and a read of only the newest candles takes up to 100 markets in one call. Each strategy makes at most 6 candle reads a round. The 24 reads a minute are one allowance shared by every strategy of the same pool on that node.

## What the values look like

Every value is a plain number. A pattern gives `1` where it appears and `0` where it does not, and a few give `-1` for the bearish form. Other indicators give the number their usual definition gives, such as a price level for an average or a position on a scale for an oscillator. Look at the first values in the console before you choose a threshold.

## Examples

### A check on each scanned asset

Each scanned asset is read on its own market. The check buys when the oscillator, which runs from 0 to 100, is low.

```jsonc
"metricsConstant": { "oversold": 20 },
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
  }
}
```

There is no `market`, so BTC reads `BTC/USDT` and ETH reads `ETH/USDT` in a USDT strategy. Stochastic RSI needs 100 candles, and `1h` keeps 60 exact ones, so the node warms the indicator up from approximate older candles. It gives a value from the first round.

### A pinned trend filter used by a functional metric

Two averages of Bitcoin on 4h candles, pinned with `market`, and a functional metric that turns them into one number every asset can use.

```jsonc
"metricsConstant": { "minTrend": 0 },
"metricsChart": {
  "btcFast": {
    "indicator": "doubleExponentialMovingAverage",
    "interval": "4h",
    "params": { "period": 21 },
    "market": "BTC/USDT"
  },
  "btcSlow": {
    "indicator": "doubleExponentialMovingAverage",
    "interval": "4h",
    "params": { "period": 55 },
    "market": "BTC/USDT"
  }
},
"metricsFunctional": {
  "btcTrend": "100 * (btcFast / btcSlow - 1)"      // % the fast average sits above the slow one
},
"states": {
  "checkTrend": {
    "check":     "btcTrend > minTrend",
    "onTrue":    "checkBuy",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
}
```

Both metrics carry a market, so the whole round sees one `btcTrend` whatever asset is scanned. A ratio of two averages does not depend on the price level.

### A candlestick pattern with `exactOnly`

A pattern needs only a few candles, and the exact `1h` history covers it. `exactOnly` makes sure no approximate candle ever takes part in the call.

```jsonc
"metricsChart": {
  "hammerHour": {
    "indicator": "hammer",
    "interval": "1h",
    "exactOnly": true
  }
},
"states": {
  "checkBuy": {
    "check":     "hammerHour == 1",
    "onTrue":    "scoopBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
}
```

The metric reads `1` from the round after a hammer closes until the next candle closes, and `0` otherwise. It stays unknown for the first moments after a start, until the exact candles have arrived.

## Chart metrics and platform indicators

[Platform metrics](025-platform-metrics.md#technical-indicators) still publish a set of ready indicator readings, such as RSI 14 and EMA 21, and those suit the platform API and external agents as well. A chart metric is the way to read any of the 439 indicators, with any of their settings, worked out on the node.

## Where to go next

- [Chart Indicators Reference](028-chart-indicators-reference.md) for every indicator and its settings.
- [Chart Indicator Signal](../015-recipes/090-chart-indicator-signal.md), a complete strategy built on one indicator.
- [Functional Metrics](040-functional-metrics.md) and [Temporal Metrics](050-temporal-metrics.md), which can use a chart metric as input.
