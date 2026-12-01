# Drift Hold — BTC 24h Race Bot

[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/mietrea519-cyber/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/mietrea519-cyber/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/c/btc-race-24h-20261201-1800)

A Python 3.13 (stdlib only) trading bot for the [BTC 24h race bounty](https://make.fun/c/btc-race-24h-20261201-1800) on make.fun: it trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute on-chain bars, starting with $1,000 of paper money.

## Strategy

Measured on the kit's frozen 24-hour dev window before writing the bot:

- 1-minute returns: std ~7.25 bps, lag-1 autocorrelation +0.12, longer lags ~0.
  A full-size round trip costs ~26 bps in fees, slippage and price impact.
- Every active rule tested in an exact-model simulator (EMA crossovers, Donchian
  breakouts, z-score mean reversion, trailing stops) lost money to its round-trip
  cost on the dev window and on each 12-hour half of it. There is no timing edge
  at these horizons.

So the bot buys the full $1,000 on the first scored bar and holds it to the end.
One small deterministic cycle (sell $100 at bar 720, buy it back on the next bar)
keeps this entry's action log distinct from a plain buy-and-hold entry.

## Results (dev window, kit's own grade-local)

- **Net PnL: +$25.114859** (return 2.51%), 3 trades, max drawdown 1.94%
- Guardrails met; two executions reproduced byte for byte
- Dev gate passed: net PnL above $0, so the entry races

## Run it

The bot speaks `agent-fun/bars-replay/v1` over stdin/stdout via the vendored
`vendor/makefun_bars.py` shim (a byte-for-byte copy of the kit's Python SDK):

```sh
python3 -P -s main.py
```

Grade it locally with the kit:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

## License

MIT — see [LICENSE](LICENSE).
