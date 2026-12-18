# Recipes

This section is a cookbook of realistic Rapid Hunter strategies. Each recipe is a complete, runnable profile with motivation, walkthrough, knobs you can turn, and the failure modes you should watch for.

Use them as starting templates. Copy a profile, adjust the parameters, run it in [fake mode](../140-glossary.md#fake-mode) until the console reads like you expect, then go live.

## Pick a starting point

| Recipe | Style | Asset count | Risk | Best for |
| --- | --- | --- | --- | --- |
| [Buy the Dip](010-buy-the-dip.md) | Mean reversion | 2–5 fixed | Low | Catching short-term drops in liquid assets |
| [Momentum Scalper](020-momentum-scalper.md) | Trend-following | Many dynamic | Medium-High | Fast competition on volatile markets |
| [DCA with Budget Scaling](030-dca-with-budget-scaling.md) | Accumulation | A few tagged | Low–Medium | Long-term building of a position |
| [Risk-Managed Grid](040-risk-managed-grid.md) | Grid trading | A few fixed | Medium | Repeatable profit on range-bound assets, with circuit breakers |
| [Cross-Exchange Dislocation](050-cross-exchange-dislocation.md) | Relative value | A few fixed majors | Medium | Buying your venue when it is cheap against every other venue |
| [Trend Hold with a Trailing Exit](060-trend-hold-trailing-exit.md) | Trend-following | 2–5 fixed | Medium | Holding a position through a trend, with a loss stop and a trailing exit |
| [Favorite Assets from the Pool](070-favorite-assets.md) | Mean reversion | A list kept in the pool | Low | Trading only the assets your pool lists, changed without a redeploy |
| [Momentum Rotation](080-momentum-rotation.md) | Trend-following | Many dynamic, five held | Medium-High | Holding the strongest found assets and rotating out of the ones that fall behind |
| [Chart Indicator Signal](090-chart-indicator-signal.md) | Oscillator signal | A few fixed | Medium | Buying and selling each asset on a chart indicator worked out by the node |
| [Gaussian Channel](100-gaussian-channel.md) | Channel breakout | A few fixed | Medium | Buying a close above a Gaussian filter channel and leaving at its center line |
| [Two-Stage Ranking](110-two-stage-ranking.md) | Trend-following | Many dynamic, three to five held | Medium-High | Holding the best few of a liquid shortlist, built from a small map or fully inside the profile |

If you are new, **start with [Buy the Dip](010-buy-the-dip.md)** — it builds directly on the [Getting Started](../012-getting-started.md) tutorial.

[Cross-Exchange Dislocation](050-cross-exchange-dislocation.md) is the odd one out: it reads data the exchange does not publish, so read [Platform Metrics](../040-metrics/025-platform-metrics.md) before that one. [Favorite Assets from the Pool](070-favorite-assets.md) reads a pool directive, which the same page explains. [Momentum Rotation](080-momentum-rotation.md) reads a platform indicator too, and ranks its assets with [custom scoring](../090-custom-scoring.md), which is experimental. [Chart Indicator Signal](090-chart-indicator-signal.md) reads its signal from [Chart Metrics](../040-metrics/027-chart-metrics.md). [Gaussian Channel](100-gaussian-channel.md) reads the same chart metrics, and its second half needs a node release that is not out yet. [Two-Stage Ranking](110-two-stage-ranking.md) builds on [custom scoring](../090-custom-scoring.md), which is experimental.

## What every recipe contains

- **Motivation** — the trading idea in plain English.
- **The profile** — the JSON config. Each profile is also available as a runnable file under [`docs/examples/`](../examples/).
- **Walkthrough** — why the profile is shaped the way it is, layer by layer.
- **Knobs** — the few parameters most worth tweaking, and what changes when you turn each one.
- **Failure modes** — the most common mistakes and how to spot them in the console.

## Conventions

- All profiles use `"fakeMode": true` so you can run them safely. Flip to `false` only after the console output looks right.
- All profiles assume `portfolioAsset: "USDT"`. If you trade on a different quote, change the constant once at the top.
- Numbers are illustrative — the gap percentages, budget sizes, and time windows are *examples*, not recommendations. Tune them to your assets and risk tolerance.
