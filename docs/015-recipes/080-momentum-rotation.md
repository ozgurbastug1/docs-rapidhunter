# Momentum Rotation

Hold the found assets with the strongest momentum, and rotate out of an asset once it falls behind. Discovery finds the liquid assets, [custom scoring](../090-custom-scoring.md) ranks them by a momentum reading, and the five best hold the places [`dynamic.maxAssets`](../030-assets-and-budget.md#capping-found-assets) allows. An asset that drops out of the lead is sold, which frees its place for a stronger one.

This recipe builds on [Momentum Scalper](020-momentum-scalper.md) for discovery, and reads its momentum from [Platform Metrics](../040-metrics/025-platform-metrics.md#technical-indicators).

> **Custom scoring is experimental.** It is not yet well tested, so run this recipe in [fake mode](../140-glossary.md#fake-mode) first and watch the console closely before trading real funds. If anything looks wrong, please report it.

## Motivation

The idea behind momentum is that strength tends to last for a while: an asset that has risen strongly over the last few days often keeps leading for some time. A rotation strategy holds a small, fixed number of the current leaders and swaps out the ones that lose their lead.

Two things make that possible here:

- **With custom scoring on, free places follow the score.** A found asset with neither a balance nor open buys gives its place up as soon as a better-scoring asset is waiting, so the places always go to the current leaders. An asset that holds a balance keeps its place until it is sold.
- **Two readings tell the state machine where an asset stands.** `scoring.rank` is its rank among the found assets by the score, `1` being the best, and `scoring.isSelected` is `1` while it holds a place. The sell side uses them to leave an asset that fell behind.

## The profile

Complete profile: [`docs/examples/recipe-momentum-rotation.jsonc`](../examples/recipe-momentum-rotation.jsonc). Highlights below.

```jsonc
"dynamic": {
  "enabled": true,
  "duplex": false,
  "priceMin": 1e-8,
  "priceMax": "+",
  "volumeMin": 1000000,    // USDT traded in a day, so only liquid pairs are found
  "volumeMax": "+",
  "spreadMin": 1e-8,
  "spreadMax": 0.5,        // % - skip pairs with a wide book
  "maxAssets": 5           // Five places, held by the strongest momentum
},

"metricsConstant": {
  "topPlaces": 5,          // Buy only within the top five, as many as there are places
  "exitRank": 7,           // Sell once an asset falls behind rank 7
  "minMomentum": 0         // Buy above it, sell below it
},

"metricsSimple": {
  "marketSummary": { "bestBid": true, "bestAsk": true },
  "scoring": {             // Where the asset stands by the custom score, only with custom scoring on
    "rank": true,          // 1 is the strongest momentum among the found assets
    "isSelected": true     // 1 while the asset holds a place, otherwise 0
  }
},

"metricsPlatform": {
  "momentum": {                                         // Percentage change over 25 four-hour candles, so about four days
    "use": "markets.marketIndicators.changePct25_val",
    "override": { "interval": "4h" }
  }
},

"scoringCustom": {
  "enabled": true,
  "partition": { "enabled": false },
  "sortBy": "momentum",    // Places and ranks follow the momentum
  "sortIn": "desc",        // The strongest first
  "sortUnknownLast": true  // An asset without a momentum yet takes a place last, and reads no rank
},

"states": {
  "checkTop": {                                        // Buying starts here: only an asset within the top places goes on
    "check":     "scoring.rank <= topPlaces",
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
  "checkPlace": {                                      // Selling starts here: an asset that lost its place leaves
    "check":     "scoring.isSelected < 1",
    "onTrue":    "rotateAsk",
    "onFalse":   "checkMomentumExit",
    "onUnknown": "misc.skip"
  },
  "checkMomentumExit": {                               // An asset whose momentum turned below the floor leaves
    "check":     "momentum < minMomentum",
    "onTrue":    "rotateAsk",
    "onFalse":   "checkRank",
    "onUnknown": "misc.skip"
  },
  "checkRank": {                                       // An asset that fell behind the exit rank leaves, freeing its place
    "check":     "scoring.rank > exitRank",
    "onTrue":    "rotateAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "checkTop",
"stateBeginSell": "checkPlace"
```

## Walkthrough

**Places follow the momentum.** `scoringCustom.sortBy` names `momentum`, strongest first. From the second round on, the five places go to the five strongest found assets, except that an asset holding a balance or open buys keeps its place. Every found asset that passes the filters is scored each round, also while it waits for a place, so a newcomer is ranked as soon as its reading arrives.

**The first round only measures.** With custom scoring on, the first round after a start reads the scores and takes no action, so its places still go by volume. From the second round on they follow the score.

**The rank decides the buys.** `checkTop` lets an asset buy only while `scoring.rank` is within `topPlaces`, and `checkMomentum` only while its momentum is above `minMomentum`. Only an asset holding a place gets a buy budget, so one waiting for a place never buys.

**The sell side rotates.** `checkPlace` sells an asset that no longer holds a place, for instance one whose volume fell below `volumeMin`. `checkMomentumExit` sells an asset whose momentum turned below the floor. `checkRank` sells an asset whose rank fell behind `exitRank`. Once an asset is sold it holds no balance, so its place goes to the strongest asset waiting.

**`exitRank` is the buffer.** An asset bought at rank 5 is not sold the moment it slips to rank 6; it has to fall behind rank 7 first. Without that gap, an asset at the edge would be bought and sold again on every small move.

**Unknown momentum trades nothing.** An asset whose momentum has no value yet, such as one with too little history, takes a place only after every asset with a value (`sortUnknownLast: true`) and reads no rank, so `checkTop` and both momentum checks send it to `misc.skip`. That includes the sell side: when the reading is not known, the rank is not trusted either, so nothing is sold on it.

## Knobs

- **`maxAssets` and `topPlaces`** - how many leaders are held. Keep the two equal, and keep `compete` near one share of the portfolio each: `"20%"` for five places.
- **`exitRank`** - the buffer before a leader is replaced. A wider gap means fewer trades and a later exit.
- **The momentum reading** - `changePct25_val` on `4h` candles looks back about four days. On `1h` candles it looks back about a day and rotates faster; on `1d` candles about a month, slower. See [Choosing the candle length](../040-metrics/025-platform-metrics.md#choosing-the-candle-length). Any reading can be the score.
- **`minMomentum`** - the floor. `0` holds only rising assets; a positive number demands a stronger rise before a buy.
- **`volumeMin` and `spreadMax`** - the universe. A wider universe gives each place more candidates.

## Failure modes

- **Nothing is bought for a while after a start** - expected: the first round only measures, and the reading needs its candles. An asset with too little history has no momentum and is skipped.
- **The same asset is bought and sold over and over** - `exitRank` is too close to `topPlaces`. Widen the gap.
- **The profile is refused, saying `scoring.rank` needs custom scoring** - `scoringCustom.enabled` is `false`, or the block is missing. The two readings only exist with custom scoring on.
- **A held asset keeps its place although it ranks low** - expected until it is sold: an asset with a balance or open buys keeps its place. The sell side is what frees it.
- **Checking the places in the console** - the **type** column shows `dynamic` for a found asset holding a place and `unselected` for one waiting, and the **score** column shows the momentum each found asset's place follows. Places are settled at the start of a round, from the scores read in the round before.

## Where to go next

- Add a profit target or a loss stop to the sell side, as in [Trend Hold with a Trailing Exit](060-trend-hold-trailing-exit.md).
- Rank by a combination of readings, such as the momentum against its average true range, with a [functional metric](../040-metrics/040-functional-metrics.md) as `sortBy`.
