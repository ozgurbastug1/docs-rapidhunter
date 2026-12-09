# Favorite Assets from the Pool

Keep the list of assets a strategy may buy in your pool, not in the profile. The strategy scans a fixed set of candidates and buys a dip only in the ones the pool currently lists, each at a depth the pool stores for it. Change the list on the pool's page, or from your own script through the Platform API, and every strategy reading it follows within a refresh, without a redeploy.

This recipe builds on [Buy the Dip](010-buy-the-dip.md). Read the [Pool directives](../040-metrics/025-platform-metrics.md#pool-directives) part of Platform Metrics first if directives are new to you.

## Motivation

A pool often has an opinion that changes faster than a profile should: which assets are worth trading this week. Writing that list into `fixed.assetsSpecific` means redeploying every strategy each time it changes. A **Map** directive holds it in one place instead. The strategy reads the whole table in one call, again each time its refresh interval has passed, and each asset it scans looks itself up.

## Set up the directive

On the pool's page, open the directives and start from the **Favorite Assets** template. It creates a table of asset names in capitals, each with a number from 0 to 100, under the key `favorite_assets` (the editor shows the key; if that name is already taken in the pool, it adds a short tail, and the profile has to use that key instead). Keep **Readable through the Platform API** switched on, because that is how a strategy reads it.

Add one entry per asset, with the depth of the dip, in percent, that should trigger a buy:

| Asset | Number |
| --- | --- |
| `BTC` | `2` |
| `ETH` | `3` |
| `SOL` | `5` |

## The profile

Complete profile: [`docs/examples/recipe-favorite-assets.jsonc`](../examples/recipe-favorite-assets.jsonc). Highlights below.

```jsonc
"fixed": {
  "enabled": true,
  "assetsSpecific": ["BTC", "ETH", "SOL", "XRP", "ADA", "AVAX", "LINK", "DOT"]   // Every asset the pool may name
},

"metricsPlatform": {
  "isFavorite": {                                      // 1 when the pool lists the scanned asset, 0 when it does not
    "use": "pools.directiveValue.entries",
    "override": { "directiveKey": "favorite_assets" },
    "project": { "has": "{asset}" }
  },
  "favoriteDip": {                                     // The number the pool stored for the scanned asset
    "use": "pools.directiveValue.entries",
    "override": { "directiveKey": "favorite_assets" },
    "project": { "path": "{asset}" }
  }
},

"states": {
  "checkFavorite": {                                   // Buying starts here: only assets the pool lists go on
    "check":     "isFavorite == 1",
    "onTrue":    "checkDip",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"                           // The directive is not known yet, so nothing is bought
  },
  "checkDip": {                                        // A drop at least as deep as the asset's own number
    "check":     "priceWindow.change + favoriteDip <= 0",
    "onTrue":    "scoopBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkSell": {                                       // Selling ignores the list, so an asset taken off it can still exit
    "check":     "100 * (marketSummary.bestBid / balance.avgBuyPrice) - 100 >= takeProfitPct",
    "onTrue":    "scoopAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "checkFavorite",
"stateBeginSell": "checkSell"
```

## Walkthrough

**`{asset}` is the scanned asset.** A declaration is read once, when the profile loads, but the state machine runs once per asset. Writing `{asset}` where the asset's name goes makes each asset read its own entry: `BTC` reads the entry `BTC`, `SOL` the entry `SOL`. The directive is still one call, whatever the number of assets.

**`has` answers yes or no.** `isFavorite` reads `1` for an asset the table lists and `0` for one it does not, so an asset taken off the list is a plain *no* and goes to `misc.skip` through `onFalse`.

**`path` reads the asset's number.** `favoriteDip` reads the number stored for the asset. `priceWindow.change` is negative in a drop, so `priceWindow.change + favoriteDip <= 0` holds once the asset has fallen at least that many percent over the window. An asset missing from the table has no number, but it never gets here, because `checkFavorite` stopped it first.

**Unknown means the directive itself is not known.** Before the first answer, when the directive was never created, when its Platform API switch is off, or when the platform stopped answering for longer than a value is trusted, both readings have no value for every asset. `onUnknown` sends the asset to `misc.skip`, so nothing is bought on a list the strategy cannot see.

**The list narrows; it never adds.** Only the assets in `fixed.assetsSpecific` are scanned, so they are the only ones ever looked up. An asset the pool lists but the profile does not scan is simply never reached. Keep the candidate list as wide as the pool may ever want.

**Selling ignores the list.** The sell side starts at `checkSell`, which never reads the directive. An asset taken off the list stops being bought, but whatever is already held still exits at its target.

## Knobs

- **The table itself** - the main knob, and it lives in the pool. Adding or removing an entry changes what the strategy buys within a refresh, with no redeploy.
- **The number per asset** - a smaller depth buys more often. The template allows 0 to 100; `0` buys on any drop at all, so keep it above `1` for this recipe.
- **`fixed.assetsSpecific`** - the candidates. Or switch to [Dynamic Assets](../030-assets-and-budget.md#dynamic-assets) and let the pool's list pick among whatever the filters let through.
- **`takeProfitPct`** and the temporal window - as in [Buy the Dip](010-buy-the-dip.md#knobs).

## Failure modes

- **Nothing is ever bought, every asset takes `onUnknown`** - the directive cannot be read. Check that the key in `override` is the one the pool's page shows, and that **Readable through the Platform API** is on. The console's platform readings table shows the reading as asked but with no value held.
- **An asset on the list is never bought** - it is not among the scanned assets. Add it to `fixed.assetsSpecific`.
- **An asset left the list but still sells** - that is intended, see above. To stop it selling too, start the sell side at a state that checks `isFavorite == 1` first.
- **The number is ignored** - the entry holds text instead of a number. The Favorite Assets template only accepts numbers; a hand-made Map with text entries gives no value to `path` and every check on it takes `onUnknown`.

## Where to go next

- Read the same table from a second strategy: every strategy of the pool naming `favorite_assets` follows the one list.
- Let an outside script maintain the list through the Platform API, as described in [Pool directives](../040-metrics/025-platform-metrics.md#pool-directives).
