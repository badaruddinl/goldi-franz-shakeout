# GOLDI Franz Shakeout Repository Instructions

## Scope

This repository contains only the standalone `GOLDI_FRANZ_SHAKEOUT` MQL5
research EA for `GOLD.i#`. Work directly on `main` unless the user explicitly
requests another branch.

## Non-negotiable safety

- Keep order authority restricted to the MT5 Strategy Tester.
- Do not add DEMO, REAL, Telegram, bridge, deployment, or autostart authority
  without a new explicit user instruction and a separate reviewed change.
- Never infer REAL activation from a successful compile or backtest.
- Ignore manual positions and orders owned by other magic numbers.
- Preserve the exact `GOLD.i#` profile contract: contract size 100, tick 0.01,
  volume min/step 0.01, hedging account, magic `26081914`.
- Never commit credentials, account secrets, bot tokens, `.env` files, raw
  terminal logs, tester databases, or generated `.ex5` binaries.

## Strategy invariants

- Keep `SNIPER_TREND` and `HANDGUN_RANGE` causally separate.
- Use only closed bars for `ENTRY_READY`; forming bars are diagnostics only.
- Maintain confirmed swing pivots, dual bull/bear trendline zones, M5 initial
  break evidence, M1 shakeout/failed-break confirmation, and causal supply/
  demand zones.
- RSI and Fibonacci remain mandatory. Stochastic may reinforce a failed break
  but must never be the sole entry reason.
- Fibonacci anchors may not redraw after lock.
- Handgun owns one 0.01-lot ticket. Sniper owns exactly two 0.01-lot tickets,
  with rollback if the second submit fails.
- No grid, martingale, layering, future-bar access, quote chasing, or mutation
  of manual/foreign orders.

## Code quality

- Use `#property strict`, explicit domain types, bounded loops, stable IDs, and
  checked trade return codes.
- Keep `OnTick()` bounded; do not add network, database, Telegram, unbounded
  history scans, or blocking operations to the tick path.
- Make persistence versioned, atomic, restart-safe, and idempotent.
- Keep changes small and do not mix strategy tuning with infrastructure work.
- Update the strategy contract and tests whenever semantics change.

## Required verification

Before committing an applicable change:

1. run focused Python structural tests;
2. run the complete `pytest` suite;
3. compile both MQL5 files with 0 errors and 0 warnings;
4. run the native harness for strategy/runtime changes;
5. run the prescribed partial windows before a full historical suite;
6. record missing broker history as `BLOCKED`, never as `PASS`.

Do not label a build a release candidate until every acceptance gate in
`docs/goldi-franz-shakeout.md` passes with reproducible evidence.

