# GOLDI Franz Shakeout

Standalone MQL5 research repository for `GOLDI_FRANZ_SHAKEOUT` v0.1.0.

The EA combines two strategy modes:

- `SNIPER_TREND`: D1/H4/H1 structure alignment, dual M15 trendline zones,
  M5 break evidence, M1 shakeout confirmation, and two 0.01-lot legs.
- `HANDGUN_RANGE`: H1 range regime, causal swing supply/demand zones,
  M1 failed-break confirmation, and one 0.01-lot position.

RSI and Fibonacci are mandatory. Stochastic is only a reinforcement for a
failed breakout and cannot create an entry by itself. Every confirmation uses
closed bars.

## Safety status

This repository is **Strategy Tester only**. The EA rejects initialization
outside the MT5 Strategy Tester. It has no Telegram integration and no DEMO or
REAL activation path.

The implementation compiles with 0 errors and 0 warnings and its native harness
passes. However, the required historical acceptance windows did not produce a
release-qualifying trade sample, and the oldest windows lack broker real-tick
coverage. It is therefore **not a release candidate**. See
[the validation report](docs/goldi-franz-validation-2026-08-25.md).

## Repository layout

- `mt5/Experts/bot-ea/GoldIFranzShakeout.mq5`: tester-only EA entrypoint.
- `mt5/Experts/bot-ea/GoldIFranzShakeoutHarness.mq5`: native MQL5 harness.
- `mt5/Include/bot-ea/`: strategy, runtime, persistence, audit, and types.
- `config/goldi_franz_shakeout.json`: immutable research contract.
- `scripts/run-goldi-franz-backtests.ps1`: deterministic test-window runner.
- `tests/`: structural and runner regression tests.
- `docs/`: strategy contract and validation evidence summary.

## Local verification

```powershell
python -m pytest -q
python -m ruff check tests
```

Compile `GoldIFranzShakeout.mq5` and `GoldIFranzShakeoutHarness.mq5` with the
same MetaEditor installation used by the target MT5 terminal. Generated `.ex5`
files, tester reports, logs, and raw evidence are intentionally excluded from
Git.

## Provenance

The code was extracted without history from `badaruddinl/bot-ea` commit
`5e242b84a89b60c93c7147f37f1dfb7a84a9a371`. This repository starts with a
fresh `main` branch and contains no Revised, Bear, or GoldMSniperParity engine.

