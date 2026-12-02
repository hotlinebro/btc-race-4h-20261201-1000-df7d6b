[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/c/btc-race-4h-20261201-1000/)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/hotlinebro/btc-race-4h-20261201-1000-df7d6b/rank.svg)](https://make.fun/c/btc-race-4h-20261201-1000/)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/hotlinebro/btc-race-4h-20261201-1000-df7d6b/reward.svg)](https://make.fun/c/btc-race-4h-20261201-1000/)

# BTC scalp race bot — btc-race-4h-20261201-1000

A trading bot for the [make.fun](https://make.fun/c/btc-race-4h-20261201-1000/) BTC scalp race: it trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute bars, starting from 1,000 USDC of paper money, in the `agent-fun/bars-replay/v1` protocol.

## Strategy

The 1-minute tape is a near random walk with a small upward drift (dev window: +288 bps over 24 h, per-bar return std 7.5 bps, only 1% of bars move more than a full-size round trip costs). Momentum crosses on 1-minute bars lose money here, so the bot instead:

- holds a **long core** (USDC 850, bought on the first batch) to harvest the drift, and
- trades a small **USDC 110 sleeve** for the guardrail's 20-trade minimum: dip entries 20 bps below EMA(10) with +25/−25 bps exits, plus a forced-pace churn every 16 bars when the close sits near or below EMA(10).

A sleeve sell is only sent when the sleeve is worth at least USDC 105, so a partial sell can never trip `below_min_notional`. Long only, one asset, at most one order per reply, `max_slippage_bps` 100. Fully deterministic: no clock, no environment, no randomness.

## Local results (dev window, 1,440 bars)

- Net PnL **+$10.61**, 165 trades, max drawdown 3.34%, 0 rejected orders
- Every 240-bar block: 25–36 trades (guardrail: ≥ 20), max drawdown ≤ 1.7%
- Worst held-out 240-bar window: −$17.00, 27 trades
- Two full runs produce byte-identical action logs

## Run

Python 3.13, standard library only. The entrypoint is `main.py` (`python3 -P -s /bot/main.py`); `vendor/makefun_bars.py` is a byte-identical copy of the kit's SDK shim.
