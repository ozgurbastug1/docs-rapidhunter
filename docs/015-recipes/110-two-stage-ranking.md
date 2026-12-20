# Two-Stage Ranking

Pick a shortlist of the most liquid assets first, then hold the best few of that shortlist by momentum. This recipe shows two ways to build it with what the manual has today: an exact one that keeps the shortlist in a small Map directive, and a fully native one that needs nothing outside the profile. Each gives up something, and the page says what.

This recipe builds on [Momentum Rotation](080-momentum-rotation.md), which holds the best found assets by one score. Read [Custom Scoring](../090-custom-scoring.md) first, because both designs rest on how places follow the score.

> **Custom scoring is experimental.** Run either design in [fake mode](../140-glossary.md#fake-mode) first and watch the console closely before trading real funds.

## Motivation

A rotation often has two questions in a row. Which assets are liquid enough to trade at all? Of those, which few look strongest? Custom scoring has one score, and the places of the found assets follow that score alone, so there is no built-in second stage. Two designs build the second stage out of what exists:

- **The exact design** makes the shortlist an outside list, read as a number, and folds it into the score so that every listed asset outranks every other.
- **The native design** ranks by liquidity itself, takes the few most liquid places, and lets the states choose which of those places to buy.

A built-in shortlist step, which would keep the top assets by one metric and then rank only those by the score, is planned. This page will be updated when it exists.

## The exact design, with a small map

The shortlist is a [Map directive](../040-metrics/025-platform-metrics.md#pool-directives) of your pool, holding the assets you count as liquid, for instance the five with the largest trading volume. Setting it up is the same as in [Favorite Assets from the Pool](070-favorite-assets.md). You keep the list yourself, or your own routine does, through the pool's page or the Platform API. It moves slowly, but it lives outside the strategy.

```jsonc
"dynamic": {
  "enabled": true,
  "duplex": false,
  "maxAssets": 3           // Three places, held by the best score
},

"metricsConstant": {
  "topPlaces": 3,
  "minMomentum": 0
},

"metricsSimple": {
  "scoring": { "rank": true }                          // 1 is the best score among the found assets
},

"metricsPlatform": {
  "isLiquid": {                                        // 1 when the pool lists the scanned asset, 0 when it does not
    "use": "pools.directiveValue.entries",
    "override": { "directiveKey": "liquid_assets" },
    "project": { "has": "{asset}" }
  },
  "momentum": {                                        // Percentage change over 25 four-hour candles
    "use": "markets.marketIndicators.changePct25_val",
    "override": { "interval": "4h" }
  }
},

"metricsFunctional": {
  "shortlistScore": "momentum + 1000000 * isLiquid"    // A listed asset always outranks an unlisted one
},

"scoringCustom": {
  "enabled": true,
  "partition": { "enabled": false },
  "sortBy": "shortlistScore",
  "sortIn": "desc",
  "sortUnknownLast": true
},

"states": {
  "checkTop": {                                        // Buying starts here: within the top places
    "check":     "scoring.rank <= topPlaces",
    "onTrue":    "checkLiquid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkLiquid": {                                     // ...and only an asset of the shortlist
    "check":     "isLiquid == 1",
    "onTrue":    "checkMomentum",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkMomentum": {                                   // ...and only while its momentum is above the floor
    "check":     "momentum > minMomentum",
    "onTrue":    "leaderBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkExit": {                                       // Selling starts here: an asset that fell out of the top places leaves
    "check":     "scoring.rank > topPlaces",
    "onTrue":    "rotateAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "checkTop",
"stateBeginSell": "checkExit"
```

The limits, order distributions and actions (`leaderBid`, `rotateAsk`) are declared as in [Momentum Rotation](080-momentum-rotation.md).

**How it works.** The shortlist adds one million to the score of every listed asset, so no unlisted asset can score above a listed one, and the listed ones stay in momentum order among themselves. The three places go to the three best of them. `checkLiquid` is the second guard: if fewer than three assets of the shortlist have a score, the rest of the places would fall to unlisted assets, and the check stops those from buying.

**What it gives up.** The shortlist is kept by hand or by a routine of yours, so the strategy is only as current as the list. The number one million must be larger than any momentum you can read. A momentum in percent never comes near it.

## The fully native design

Here the liquidity is a [chart metric](../040-metrics/027-chart-metrics.md), and the places themselves are the shortlist: the five most liquid assets hold the five places, and the states decide which of them to buy.

```jsonc
"dynamic": {
  "enabled": true,
  "duplex": false,
  "maxAssets": 5           // Five places, held by the five most liquid assets
},

"budget": {
  "portfolio": "100%",
  "dust": 1,
  "default": {
    "compete": "33%",      // A third of the portfolio for each purchase
    "max": "+",
    "tolerance": 0,
    "keep": 0
  }
},

"metricsConstant": {
  "minMomentum": 0
},

"metricsSimple": {
  "vaultPortfolio": { "available": true },
  "budget": { "buyTarget": true },
  "scoring": { "isSelected": true }
},

"metricsChart": {
  "liquidity": {                                       // The mean daily volume over 180 daily candles
    "indicator": "volumeMovingAverage",
    "interval": "1d",
    "params": { "period": 180 },
    "venue": "current"
  }
},

"metricsPlatform": {
  "momentum": {
    "use": "markets.marketIndicators.changePct25_val",
    "override": { "interval": "4h" }
  }
},

"scoringCustom": {
  "enabled": true,
  "partition": { "enabled": false },
  "sortBy": "liquidity",
  "sortIn": "desc",
  "sortUnknownLast": true
},

"states": {
  "checkMomentum": {                                   // Buying starts here: the asset holds a place and its momentum is up
    "check":     "momentum > minMomentum",
    "onTrue":    "checkCash",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkCash": {                                       // ...and the cash for a whole purchase is free
    "check":     "vaultPortfolio.available >= budget.buyTarget",
    "onTrue":    "leaderBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkExit": {                                       // Selling starts here: an asset whose momentum turned leaves
    "check":     "momentum < minMomentum",
    "onTrue":    "rotateAsk",
    "onFalse":   "checkPlace",
    "onUnknown": "misc.skip"
  },
  "checkPlace": {                                      // ...and so does an asset that lost its place
    "check":     "scoring.isSelected < 1",
    "onTrue":    "rotateAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "checkMomentum",
"stateBeginSell": "checkExit"
```

**How it works.** The score is the liquidity itself, so the five places go to the five most liquid assets. Only an asset holding a place gets a buy budget. Each purchase takes a third of the portfolio, and `checkCash` buys only when that whole third is free, so the cash runs out after three purchases and the strategy holds three of the five at a time. Which three depends on which assets show momentum first.

**What it gives up.**

- **The second stage is "the first that qualify", not a strict rank.** The three held assets are the first to pass the momentum check, not the three strongest of the five.
- **The liquidity is a mean, not a median.** `volumeMovingAverage` averages the daily volume, so one very large day lifts it. For a median, read `movingMedian` with `"source": "volume"` instead, its length set by `windowSize`.
- **The volume is the pair's 24-hour volume as it stood at each daily candle**, as described in [Volume](../040-metrics/027-chart-metrics.md#volume).

## Which one to use

Use the exact design when the second stage must be a real rank and you already keep a list of liquid assets. Use the native design when you want nothing outside the profile and a first-come choice among the liquid assets is acceptable.

## Failure modes

- **Nothing is bought in the exact design** - the directive is empty or unknown, so `isLiquid` has no value. Check the list on the pool's page.
- **An asset outside the shortlist holds a place** - fewer assets of the shortlist have a score than there are places. `checkLiquid` stops it from buying, and the place frees when the asset is sold.
- **Fewer than three assets are held in the native design** - expected when the cash for a whole third is not free, or when fewer than three of the five show momentum.

## Where to go next

- Read how the places follow the score in [Custom Scoring](../090-custom-scoring.md#places-for-found-assets).
- Learn where a rotation's cash comes from in [Where does a rotation get its cash?](../145-faq.md#where-does-a-rotation-get-its-cash).
