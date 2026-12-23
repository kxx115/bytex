# Triple EMA Trend Filter

Author: kxx115

Long-only BTCUSDT strategy document (version 2) for the Bytex community strategy track.

## Logic

- Indicators: EMA(8), EMA(21) and EMA(55) on close, all parameterised (`fastPeriod`, `slowPeriod`, `trendPeriod`).
- Entry (`enter_long`): EMA(8) crosses above EMA(21) **and** EMA(21) is above EMA(55). The slower EMA(55) acts as a trend filter, so short-term momentum crosses are only taken when the medium-term average is already above the long-term average. This is intended to skip counter-trend crosses that a plain two-EMA crossover would take in sideways markets.
- Exit (`exit_long`): EMA(8) crosses below EMA(21).
- Risk: 1% risk per trade, at most 1 open position, 40% maximum exposure, 3% stop loss, 6% take profit, 5% maximum daily loss. Market orders, GTC.

## Backtest

`backtest.json` uses the engine's deterministic synthetic sample catalog (venue `SIM`, instrument `BTCUSDT`, 1-minute bars), the same data source as `examples/configs/backtest-document.json`. This is disclosed synthetic data, not real market history, so `result.json` demonstrates that the document validates and runs end to end in the engine; it is not a claim about live performance.

Starting balances: 1,000,000 USDT and 10 BTC. Execution assumptions: 10 ms latency, 2 bps slippage, 5 bps spread, 5 bps fees, seed 42.

Reproduce from the repository root:

```bash
dotnet run --project src/Bytex.Cli -- documents validate --document examples/community/kxx115-triple-ema-trend-filter/strategy.json
cd examples/community/kxx115-triple-ema-trend-filter
dotnet run --project ../../../examples/Bytex.Examples -- write-sample-catalog ./catalog 5000
dotnet run --project ../../../src/Bytex.Cli -- backtest --config ./backtest.json
```

The engine writes its report under `./reports/`; `result.json` in this folder is that engine JSON output copied unchanged from the run described above (run in GitHub Actions on the author's fork).

## Files

- `strategy.json` — strategy document v2
- `backtest.json` — backtest configuration
- `result.json` — engine JSON result of the backtest above
