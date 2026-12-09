# Portfolio Asset and Buy/Sell Activation

> Learning by example? [Getting Started](012-getting-started.md) walks through a complete profile that uses these fields.

These top-level fields tell Rapid Hunter the basics of *what* to trade and *whether* it should act on each side. They live at the root of the profile, alongside the asset and budget sections that follow.

```jsonc
"portfolioAsset": "USDT",   // Describes which asset to be used to calculate the overall portfolio (i.e., "USDT"), and by default, competition will take place in the available markets quoted in it (i.e., "X/USDT", "Y/USDT")
"useBuySide": true,         // If enabled (`true`) competition in buy side will take place in related assets, otherwise (`false`) no competition will take place in any of assets and existing buy orders are cancelled.
"useSellSide": true,        // If enabled (`true`) competition in sell side will take place in related assets, otherwise (`false`) no competition will take place in any of assets and existing sell orders are cancelled.
"fakeMode": true,           // If enabled (`true`) it does not submit any  create nor cancel any order request to the actual exchange, nor any other action that would change the account (positions, loans, transfers, chain calls, swaps), instead it performs all necessary computations and gathers data in a sort of emulated mode, keeping its limit orders in the strategy's own paper book rather than on the exchange or in the vault's orders. A paper order fills at its own price once the market reaches it, in the strategy's own view only. If fake mode is enabled, the strategy stops automatically (and intentionally) 24 hours after each start, or after fakeModeHours, and says so with a warning.
"fakeModeHours": 24,        // [Optional] How long a paper run lasts before it stops by itself, a whole number of hours from 1 to 720 (24 when left out). Used only when fake mode is on.
"fakeModeBalances": { "USDT": 2000 },  // [Optional] The amounts a paper run starts from instead of the account's balances: up to 20 assets, each with a positive amount (i.e., { "USDT": 2000, "BTC": 0.05 }). Used only when fake mode is on. Left out, a paper run starts from the account's own balances. See "Paper Runs from Virtual Balances" below.
"insistBuySideIfHold": false`,  // If enabled (`true`) and an amount of an asset is held then the buy logic defined buy user is always enforced for that asset, otherwise  (`false`) the strategy checks buy logic of assets that are only feasible (passing the filters defined by users). The standard behaviour is to keep this flag disabled and let the strategy to dynamically decide which market to enter and perform buy logic, however in some edge cases, users might be willing to force  (and execute buy logic) in some scenarios. 
"radarHours": 0,  // Rapid Hunter keeps track of temporal metrics (defined by the user, see next sections) in a moving window fashion, measuring remote data in a time-series manner, which are then used to construct complex indicators dictated by the users. While these measurements take place automatically, and for all assets, in order to gain speed and reduce the complexity, some of these assets after certain time stop being measured automatically (i.e., if no buy opportunity, etc) . Radar hours parameter allows users to tell strategy how many hours to still keep track of metrics of these outdated assets. Such a parameter can be useful especially when an asset that is not interesting might have a change to become relavent again in a given time period, thus having these measurements already in place. 
```

> **About `radarHours`:** the parameter only matters if you have defined [temporal metrics](040-metrics/050-temporal-metrics.md), and only while found assets are on (`dynamic.enabled: true`), as only a found asset can come back into the selection; with a fixed list it is ignored. For a recap of how those moving windows work, see [Core Concepts › Temporal windows and bins](008-core-concepts.md#temporal-windows-and-bins). For the difference between `radarHours` and `rateLimitations`, see the [FAQ](145-faq.md#how-is-radarhours-different-from-ratelimitations).

## Paper Runs from Virtual Balances

With [fake mode](140-glossary.md#fake-mode) on, `fakeModeBalances` lets a paper run start from amounts you choose, so you can try a strategy before the account holds anything. Without it, a paper run starts from the account's real balances, as it always has. The profile editor sets it under Execution, Virtual Balances, and a strategy's settings page under its paper trading switch, "Start from virtual balances"; both offer the assets the vault's exchange lists.

- **Where a run starts.** Every balance read starts from these amounts instead of the account's: the listed assets are free, every other asset is at zero, and each is valued in the portfolio asset at the exchange's current rates, as real balances are. The account is still read, but its balances are not used. Each vault with a spot side starts from the same amounts; a vault without one, such as one trading futures only, has no spot balances to start from.
- **How the balances move.** Fills add what they moved and open orders hold their part, so at any moment a virtual balance is the starting amount, plus what the run's fills moved, less what its open orders hold. A buy holds its quote and a sale its base, and the fee comes off what a fill brings in.
- **Never spending what is not there.** A paper order that needs more than is free, counting the fills and the open orders since the last balance read, is refused the way the exchange refuses an order for lack of balance. So two market buys in one round cannot spend the same money. The same check applies to paper runs on the account's real balances.
- **Shown as it moves.** The strategy's page shows the virtual balances above the paper orders: each asset free and held, and their worth beside the worth at the start, as at the run's last order or fill, for example "Virtual balances: started with 2,000 USDT, now worth 2,018.96 USDT (+0.95%)".
- **Start and end.** The first round says what the run starts from, for example "Paper run from virtual balances: 2,000 USDT". When the run reaches its `fakeModeHours`, the warning that stops it gives the result: the worth at the start and at the end, the change in percent, and the number of paper fills. Both lines show in the live console and stay under the strategy's Issues. Where no vault has a spot side, neither line speaks of virtual balances, as no vault starts from them.

### An example

A run starts from 2,000 USDT on an exchange with a 0.1% maker fee. A buy limit order of 0.01 BTC at 50,000 holds 500 USDT. Once the best ask reaches 50,000, the order fills whole: 500 USDT leave and 0.00999 BTC arrive (0.01 less the fee), so the run holds 1,500 USDT and 0.00999 BTC, bought at an average of 50,050.05. Selling the 0.00999 BTC at 52,000 later brings 519.48 USDT less the fee, 518.96, so the run ends at 2,018.96 USDT, up 0.95%.

### The life of a run

- A stop, or the end of its hours, empties the paper book and forgets the fills, so the next start begins again from `fakeModeBalances`.
- A profile change keeps the run's balances and fills, and starts the run over only when `fakeModeBalances` itself changed.
- A paper run lives in the memory of the machine that runs the strategy, so a node restart or a move to another machine starts it over, and the start line shows again in the console and under Issues.
- Turning paper trading off still stops the strategy, so a paper run never runs on into live trading.

Fills stay whole, at the order's own price, with no queue and no depth, so a paper run's result remains an upper bound, as the [FAQ](145-faq.md#what-changes-between-fake-mode-and-live) says. Only spot orders fill.

