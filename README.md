# flashalpha-quantconnect

**FlashAlpha options-flow and dealer-positioning data as native QuantConnect LEAN custom-data bars — C# (NuGet) and Python (PyPI).**

Subscribe to GEX (gamma exposure), DEX, VEX, CHEX, the full exposure summary, a smoothed implied-vol surface, 0DTE pin-risk + dealer hedging flows, max-pain, VRP (variance risk premium), advanced volatility (SVI, variance swaps), narrative summaries, stock + option quote books, a coverage universe — seventeen endpoint families — and read them from `OnData` exactly like any other LEAN bar. Backtest dealer-flow strategies on QuantConnect Cloud or self-hosted LEAN with one `AddData<…>` line per data type.

[![NuGet](https://img.shields.io/nuget/v/FlashAlpha.QuantConnect.svg)](https://www.nuget.org/packages/FlashAlpha.QuantConnect)
[![PyPI](https://img.shields.io/pypi/v/flashalpha-quantconnect.svg)](https://pypi.org/project/flashalpha-quantconnect/)
[![CI](https://github.com/FlashAlpha-lab/flashalpha-quantconnect/actions/workflows/ci.yml/badge.svg)](https://github.com/FlashAlpha-lab/flashalpha-quantconnect/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## What it does

`flashalpha-quantconnect` is the official QuantConnect LEAN bridge for the [FlashAlpha historical API](https://flashalpha.com/docs/historical-api?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=intro). It plumbs FlashAlpha's options-flow and dealer-positioning analytics into LEAN as first-class custom-data bars so a backtest calls `AddData<FlashAlphaGexBar>("SPY")` (or `algorithm.AddData(GexBar, "SPY")` in Python) and the bars stream into `OnData` with full per-strike detail — gamma flips, pin probabilities, IV grids, 0DTE Greeks, VRP scores — all timestamped, all replayable, all version-pinned to the underlying SDK so schema drift dies at compile time.

| Family             | Endpoint slug         | C# bar class                          | Python bar class           |
| ------------------ | --------------------- | ------------------------------------- | -------------------------- |
| GEX                | `exposure/gex`        | `FlashAlphaGexBar`                    | `GexBar`                   |
| DEX                | `exposure/dex`        | `FlashAlphaDexBar`                    | `DexBar`                   |
| VEX                | `exposure/vex`        | `FlashAlphaVexBar`                    | `VexBar`                   |
| CHEX               | `exposure/chex`       | `FlashAlphaChexBar`                   | `ChexBar`                  |
| Exposure summary   | `exposure/summary`    | `FlashAlphaExposureSummaryBar`        | `ExposureSummaryBar`       |
| Exposure levels    | `exposure/levels`     | `FlashAlphaExposureLevelsBar`         | `ExposureLevelsBar`        |
| Vol surface        | `surface`             | `FlashAlphaSurfaceBar`                | `SurfaceBar`               |
| Zero-DTE           | `exposure/zero-dte`   | `FlashAlphaZeroDteBar`                | `ZeroDteBar`               |
| Max pain           | `max-pain`            | `FlashAlphaMaxPainBar`                | `MaxPainBar`               |
| Volatility         | `volatility`          | `FlashAlphaVolatilityBar`             | `VolatilityBar`            |
| Advanced vol       | `adv-volatility`      | `FlashAlphaAdvVolatilityBar`          | `AdvVolatilityBar`         |
| VRP                | `vrp`                 | `FlashAlphaVrpBar`                    | `VrpBar`                   |
| Narrative          | `narrative`           | `FlashAlphaNarrativeBar`              | `NarrativeBar`             |
| Stock summary      | `stock/summary`       | `FlashAlphaStockSummaryBar`           | `StockSummaryBar`          |
| Stock quote        | `stock/quote`         | `FlashAlphaStockQuoteBar`             | `StockQuoteBar`            |
| Option quote       | `option/quote`        | `FlashAlphaOptionQuoteBar`            | `OptionQuoteBar`           |
| Tickers (coverage) | `tickers`             | `FlashAlphaTickersBar` + universe     | `TickersBar` + universe    |

Full reference: [docs/data-types.md](docs/data-types.md).

---

## Install

### QuantConnect Cloud (C# or Python)

Both packages are pre-installed in QC Cloud — no `pip install` or NuGet ceremony. Add your API key to **Project → Parameters** with the key `flashalpha-api-key` and paste the value (get one at [flashalpha.com](https://flashalpha.com/?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=install)). The bridge resolves it via `GetParameter` on the first request.

### Self-hosted LEAN — C# (NuGet)

```bash
dotnet add package FlashAlpha.QuantConnect
```

Or in `.csproj`:

```xml
<PackageReference Include="FlashAlpha.QuantConnect" Version="0.1.0" />
```

Set the key as an env var so LEAN picks it up:

```bash
export FLASHALPHA_API_KEY="fa_live_..."
```

### Self-hosted LEAN — Python (PyPI)

```bash
pip install flashalpha-quantconnect
```

Same env var:

```bash
export FLASHALPHA_API_KEY="fa_live_..."
```

Full auth setup — including CI secrets and key resolution order — lives in [docs/auth.md](docs/auth.md).

---

## QuantConnect GEX — first algorithm

Long when the dealer gamma regime is positive, flat otherwise. Sixty seconds, both languages.

**C#**

```csharp
using FlashAlpha.QuantConnect;
using FlashAlpha.QuantConnect.Data;
using QuantConnect;
using QuantConnect.Algorithm;
using QuantConnect.Data;

public class GexRegimeAlgorithm : QCAlgorithm
{
    private Symbol _spy;
    private Symbol _gex;

    public override void Initialize()
    {
        SetStartDate(2024, 1, 1);
        SetEndDate(2024, 12, 31);
        SetCash(100_000);

        _spy = AddEquity("SPY", Resolution.Daily).Symbol;
        _gex = this.AddFlashAlphaGex("SPY").Symbol;
    }

    public override void OnData(Slice slice)
    {
        if (!slice.ContainsKey(_gex)) return;
        var bar = slice.Get<FlashAlphaGexBar>(_gex);
        if (bar == null) return;

        var longRegime = bar.NetGexLabel == "positive";
        SetHoldings(_spy, longRegime ? 1.0m : 0m);
    }
}
```

**Python**

```python
from AlgorithmImports import *
from flashalpha_quantconnect import GexBar, add_flashalpha_gex


class GexRegimeAlgorithm(QCAlgorithm):
    def Initialize(self):
        self.SetStartDate(2024, 1, 1)
        self.SetEndDate(2024, 12, 31)
        self.SetCash(100_000)

        self.spy = self.AddEquity("SPY", Resolution.Daily).Symbol
        self.gex = add_flashalpha_gex(self, "SPY").Symbol

    def OnData(self, slice):
        if self.gex not in slice:
            return
        bar = slice[self.gex]
        long_regime = bar.NetGexLabel == "positive"
        self.SetHoldings(self.spy, 1.0 if long_regime else 0.0)
```

Five more end-to-end recipes — pair-by-ticker with equity bars, 0DTE pin-risk gating, vol-surface snapshots, universe selection by GEX regime — are in [docs/recipes/](docs/recipes/).

---

## Data provenance: `data_as_of`

Every FlashAlpha API response carries `data_as_of`, reporting when each upstream feed last
delivered to the node that answered, plus `endpoint_version` identifying the deployment
that produced it.

```json
"endpoint_version": "2026.08.25",
"data_as_of": {
  "node": "fa2",
  "equity_feed": "2026-08-25T18:48:58.204Z",
  "equity_options_feed": "2026-08-25T18:48:57.900Z",
  "index_feed": null,
  "index_options_feed": null,
  "futures_feed": null,
  "futures_options_feed": null,
  "flow_feed": "2026-08-25T18:48:55.100Z",
  "oi_feed": "2026-08-24T20:00:00.000Z",
  "macro_feed": "2026-08-25T18:45:00.000Z"
}
```

Spot and options are reported separately because they arrive over different pipes and fail
independently - an index chain can be current while the index level behind it is not, and
one timestamp cannot express that.

Read each feed against its **own cadence**, not against `as_of`. `oi_feed` at the previous
session's close is correct: settled open interest is published once per session, so on a
Monday the newest figure that exists is Friday's. An options feed an hour behind during
the regular session is not correct. A `null` means that node has not seen that feed, not
that it is broken.

The field evidences that a feed delivered recently. It does not assert that every contract
in a chain is equally current: an illiquid strike may not have quoted for hours while its
feed is healthy.

Full reference: [response envelope docs](https://flashalpha.com/docs/lab-api-overview?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-provenance#response-envelope)


> **Note on provenance in LEAN.** The underlying REST payloads carry the `data_as_of` /
> `archive_as_of` envelope described above, but this adapter does not surface it: the LEAN
> bars map only the analytics fields, so the envelope is dropped at the bridge. If a study
> needs to gate on archive vintage, read it from `flashalpha-historical` directly rather
> than from the bar.


## Data catalog

Each endpoint below links to its page in the FlashAlpha Historical API docs. Full field tables and side-by-side `OnData` samples are in [docs/data-types.md](docs/data-types.md).

> **Tier note:** these bars come from the Historical API, which needs the
> **Growth tier** or higher. Growth covers the last 12 months. The **Alpha tier**
> covers the full archive since 2017 and adds the VRP and advanced volatility bars. [What Alpha unlocks](https://flashalpha.com/for-quant-teams?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect)

| Family             | Endpoint                                                                        | C# class                          | Python class           |
| ------------------ | ------------------------------------------------------------------------------- | --------------------------------- | ---------------------- |
| GEX                | [`exposure/gex`](https://flashalpha.com/docs/historical-gex?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)           | `FlashAlphaGexBar`                | `GexBar`               |
| DEX                | [`exposure/dex`](https://flashalpha.com/docs/historical-dex?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)           | `FlashAlphaDexBar`                | `DexBar`               |
| VEX                | [`exposure/vex`](https://flashalpha.com/docs/historical-vex?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)           | `FlashAlphaVexBar`                | `VexBar`               |
| CHEX               | [`exposure/chex`](https://flashalpha.com/docs/historical-chex?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)         | `FlashAlphaChexBar`               | `ChexBar`              |
| Exposure summary   | [`exposure/summary`](https://flashalpha.com/docs/historical-exposure-summary?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)   | `FlashAlphaExposureSummaryBar`    | `ExposureSummaryBar`   |
| Exposure levels    | [`exposure/levels`](https://flashalpha.com/docs/historical-gamma-levels?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)     | `FlashAlphaExposureLevelsBar`     | `ExposureLevelsBar`    |
| Vol surface        | [`surface`](https://flashalpha.com/docs/historical-iv-surface?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)                     | `FlashAlphaSurfaceBar`            | `SurfaceBar`           |
| Zero-DTE           | [`exposure/zero-dte`](https://flashalpha.com/docs/historical-zero-dte?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog) | `FlashAlphaZeroDteBar`            | `ZeroDteBar`           |
| Max pain           | [`max-pain`](https://flashalpha.com/docs/historical-max-pain?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)                   | `FlashAlphaMaxPainBar`            | `MaxPainBar`           |
| Volatility         | [`volatility`](https://flashalpha.com/docs/historical-volatility?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)               | `FlashAlphaVolatilityBar`         | `VolatilityBar`        |
| Advanced vol       | [`adv-volatility`](https://flashalpha.com/docs/historical-iv-surface?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)       | `FlashAlphaAdvVolatilityBar`      | `AdvVolatilityBar`     |
| VRP                | [`vrp`](https://flashalpha.com/docs/historical-vrp?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)                             | `FlashAlphaVrpBar`                | `VrpBar`               |
| Narrative          | [`narrative`](https://flashalpha.com/docs/historical-narrative?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)                 | `FlashAlphaNarrativeBar`          | `NarrativeBar`         |
| Stock summary      | [`stock/summary`](https://flashalpha.com/docs/historical-stock-summary?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)         | `FlashAlphaStockSummaryBar`       | `StockSummaryBar`      |
| Stock quote        | [`stock/quote`](https://flashalpha.com/docs/historical-stock-quote?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)             | `FlashAlphaStockQuoteBar`         | `StockQuoteBar`        |
| Option quote       | [`option/quote`](https://flashalpha.com/docs/historical-options-chain?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)           | `FlashAlphaOptionQuoteBar`        | `OptionQuoteBar`       |
| Tickers (coverage) | [`tickers`](https://flashalpha.com/docs/historical-tickers-endpoint?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=data-catalog)                     | `FlashAlphaTickersBar`            | `TickersBar`           |

Sugar extensions: every bar has a one-liner — `algo.AddFlashAlphaGex("SPY")` in C#, `add_flashalpha_gex(self, "SPY")` in Python — that's equivalent to `AddData<FlashAlphaGexBar>("SPY", Resolution.Daily)` / `self.AddData(GexBar, "SPY", Resolution.Daily)` with the daily default already baked in.

---

## Futures (CME)

FlashAlpha serves the full options-analytics stack for **CME futures** across six complexes - equity index (`ES=F`, `NQ=F`, `RTY=F`, `YM=F`, `MES=F`, `MNQ=F`), metals (`GC=F` gold, `SI=F` silver), energy (`CL=F` crude oil, `NG=F` natural gas), the Treasury curve (`ZT=F`, `ZF=F`, `ZN=F`, `TN=F`, `ZB=F`, `UB=F`), grains (`ZC=F` corn, `ZS=F` soybeans, `ZW=F` wheat) and crypto (`BTC=F` bitcoin). Options-on-futures are priced with **Black-76** (forward-priced) and each root carries its own CME contract multiplier, so notionals and dollar gamma are in real dollars. Note the quote conventions: Treasuries are quoted in points of par and grains in cents, so their multipliers are the contract size divided by 100. Everything that works for an equity works for futures: gamma exposure (GEX), DEX, VEX, CHEX, key levels, max pain, the IV surface, exposure summary, narrative, and live flow.

This LEAN bridge plumbs the *historical* endpoint family, and historical replay for futures is coming. Futures analytics are available now on the **live** API (and the SDKs / MCP server). You can hit them directly from a `OnData` handler today:

```bash
# Gamma exposure for the E-mini S&P 500 future (note the %3D-encoded '=')
curl -H "X-Api-Key: $FLASHALPHA_API_KEY" \
  "https://lab.flashalpha.com/v1/exposure/gex/ES%3DF"
```

Use the `=F` suffix - bare `ES`/`NQ` are equities, not futures. In raw REST paths URL-encode the `=` as `%3D` (e.g. `GET /v1/exposure/gex/GC%3DF`); SDK methods take the plain string `"GC=F"`. Futures symbols require the Growth plan or higher. Historical replay for futures is coming; live analytics are available now.

---

## Auth

Get an API key at [flashalpha.com](https://flashalpha.com/?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=auth). The bridge resolves the key in this order:

1. **Explicit override** — `FlashAlphaConfig.ApiKey = "fa_live_…"` in C#, `config.api_key = "fa_live_…"` in Python.
2. **QC Cloud parameter** — set `flashalpha-api-key` under **Project → Parameters**.
3. **Environment variable** — `FLASHALPHA_API_KEY` for self-hosted LEAN.

If all three miss the bridge throws `FlashAlphaAuthMissingException` (error code `FA-AUTH-001`). Full setup — including CI, dotenv, and secrets hygiene — in [docs/auth.md](docs/auth.md).

---

## Resolution → API cost

LEAN resolution drives how often the bridge calls the FlashAlpha API. Pick the lowest resolution that satisfies your strategy.

| LEAN resolution   | FlashAlpha calls per ticker per trading day | Notes                                                 |
| ----------------- | ------------------------------------------- | ----------------------------------------------------- |
| `Resolution.Daily`  | 1                                         | Default. One end-of-day snapshot. Cheapest.           |
| `Resolution.Hour`   | ~7                                        | RTH hourly bars (09:30, 10:30, … 15:30).              |
| `Resolution.Minute` | ~390                                      | Heavy. Use for research minute-of-the-day studies.    |
| `Resolution.Tick`   | not supported                             | The historical API isn't tick-granular.               |

A 252-day daily backtest of GEX on `SPY` is 252 API calls. The same backtest at minute resolution is ~98k calls — same data, just more snapshots per session.

---

## QuantConnect 0DTE — recipes

Five end-to-end recipes, each a copy-paste template:

- [Subscribe to GEX in QuantConnect](docs/recipes/subscribe-to-gex-in-quantconnect.md) — basics.
- [Filter universe by GEX regime](docs/recipes/filter-universe-by-gex-regime.md) — `FlashAlphaTickersUniverse` + per-name GEX gating.
- [Combine FlashAlpha with equity data](docs/recipes/combine-flashalpha-with-equity-data.md) — pair `AddEquity` and `AddData<…>` by ticker string in `OnData`.
- [0DTE pin-risk check in QuantConnect](docs/recipes/0dte-pin-risk-check-in-quantconnect.md) — gate 0DTE entries on dealer-pin score.
- [Vol-surface snapshot in QuantConnect](docs/recipes/vol-surface-snapshot-in-quantconnect.md) — read the IV grid, interpolate at a custom strike/tenor.

---

## FAQ

### Why does FlashAlpha use a separate custom-data Symbol from AddEquity?

QC's custom-data subscription system mints a fresh `Symbol` for each `AddData<T>(ticker, …)` call — distinct from the equity `Symbol` returned by `AddEquity(ticker, …)`. The two are *not interchangeable* in `Slice` lookups. Typical algos hold both symbols as fields and pair them by ticker string in `OnData`. There's a worked example in [docs/recipes/combine-flashalpha-with-equity-data.md](docs/recipes/combine-flashalpha-with-equity-data.md) and a deeper dive at [docs/troubleshooting.md#why-two-symbols](docs/troubleshooting.md#why-two-symbols).

### What's the API cost per backtest day?

One FlashAlpha API call per ticker per bar. At `Resolution.Daily` (the default) that's one call per ticker per trading day — a 252-day SPY-only GEX backtest is 252 calls. At `Resolution.Minute` it's ~390 calls per ticker per day. The bridge has an in-process cache so duplicate subscriptions on the same `(endpoint, ticker, date)` reuse the response.

### Does this work in QC Cloud?

Yes. Both the NuGet and PyPI packages are available in the QC Cloud project environment. Add your API key under **Project → Parameters** with the key `flashalpha-api-key` and the bridge picks it up via `GetParameter`. No env-var setup needed.

### How is this different from polygon/CBOE feeds?

Polygon and CBOE ship the raw chain — quotes, OI, Greeks. FlashAlpha ships the *positioning analytics* derived from that chain: net dealer GEX/DEX/VEX/CHEX, the gamma flip strike, call/put walls, 0DTE pin probability, dealer hedging-flow estimates, the smoothed IV surface and SVI parameters, VRP and harvest scores, plain-English narrative summaries. You can feed FlashAlpha and raw option data into the same algorithm — see [docs/recipes/combine-flashalpha-with-equity-data.md](docs/recipes/combine-flashalpha-with-equity-data.md).

### Can I use this for live trading?

The current bar set targets the *historical* endpoint family — meant for backtests and research, not live signals. The same bars will work live in LEAN when the FlashAlpha realtime endpoints land; the subscription surface won't change. Track [github.com/FlashAlpha-lab/flashalpha-quantconnect/issues](https://github.com/FlashAlpha-lab/flashalpha-quantconnect/issues) for live-mode milestones.

### What's the relationship to the flashalpha-historical SDK?

`flashalpha-historical` is the raw cross-language SDK for the FlashAlpha historical API — available for [Python](https://pypi.org/project/flashalpha-historical/), [.NET](https://www.nuget.org/packages/FlashAlpha.Historical/), [Node](https://www.npmjs.com/package/flashalpha-historical), [Go](https://pkg.go.dev/github.com/FlashAlpha-lab/flashalpha-historical-go), and [Java](https://central.sonatype.com/artifact/com.flashalpha/flashalpha-historical). `flashalpha-quantconnect` is the *LEAN adapter* on top of it. The bridge's C# bars depend on `FlashAlpha.Historical`'s typed response models so any schema drift in the SDK breaks the build, never silently corrupts a bar. You generally don't import the SDK directly — `AddData<…>` is the user-facing surface.

---

## Related

- [FlashAlpha Historical API docs](https://flashalpha.com/docs/historical-api?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=related) — the underlying API.
- [flashalpha-historical-python](https://pypi.org/project/flashalpha-historical/) / [-dotnet](https://www.nuget.org/packages/FlashAlpha.Historical/) / [-js](https://www.npmjs.com/package/flashalpha-historical) / [-go](https://pkg.go.dev/github.com/FlashAlpha-lab/flashalpha-historical-go) / [-java](https://central.sonatype.com/artifact/com.flashalpha/flashalpha-historical) — raw SDKs.
- `flashalpha-historical-examples` (upcoming) — twenty-plus end-to-end backtest essays using this bridge.
- [sell-window](https://flashalpha.com/docs/historical-sell-window?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=sell-window): replay "should you sell options today?" for SPY, QQQ and IWM on any session since 2018, strikes included, to filter short-premium algorithms on the same calls. It is a REST route and a method in the historical SDKs, not a LEAN data type in this package. See the [backtest](https://flashalpha.com/articles/sell-window-backtest-every-trade-2018-2026?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect&utm_content=sell-window).
- [LEAN custom data](https://www.quantconnect.com/docs/v2/writing-algorithms/datasets/custom-data) — QC's reference for how custom-data subscriptions work.

---

## License

MIT. See [LICENSE](LICENSE).

## What the paid tiers unlock

The free tier covers single-expiry GEX on equities, key levels, the BSM Greeks/IV
calculator and stock quotes. Paid tiers add:

- **DEX, VEX (vanna) and CHEX (charm) exposure, plus max pain** — from the **Basic tier**
  ($79/mo), with ETF and index symbols.
- **Full-chain GEX, 0DTE, flow analytics and the last 12 months of historical replay** — from the **Growth tier** ($299/mo).
- **The full point-in-time archive since 2017, SVI vol surfaces, VRP analytics, higher-order Greeks**,
  unlimited — the **Alpha tier** ($1,499/mo). FlashAlpha is one of the only
  public APIs publishing aggregate vanna and charm exposure across the full universe, with
  no look-ahead and no training-serving skew.

Built for quants, prop desks, and vol funds. See the full picture and get a key:
**[flashalpha.com/for-quant-teams](https://flashalpha.com/for-quant-teams?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-quantconnect)**
