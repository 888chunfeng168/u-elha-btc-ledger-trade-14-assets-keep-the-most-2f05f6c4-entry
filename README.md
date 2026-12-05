[![make.fun](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/888chunfeng168/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4-entry/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/888chunfeng168/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4-entry/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

# Ledgerline

A trading bot for the [BTC Ledger bounty](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4): it starts with 1 BTC of paper money and trades ETH, SOL and RAY against BTC on 15-minute candles, judged on the BTC it keeps times one minus its worst drawdown.

## Strategy

Diversified buy-and-hold with a wide breakdown valve: buy ETH 50%, SOL 25%, RAY 25% of holdings on the first candle, then trade almost never. The only other move is selling an asset out entirely when its close falls 5% or more below its trailing 24-hour high while also sitting below its 24-hour EMA, and buying back only once it recovers above that EMA. Fast trend-following and rotation lose to the 0.3% fee and the one-candle fill lag on the practice data, so the bot holds — and the valve is what saves the score if the final window falls instead of rising. See [STRATEGY.md](STRATEGY.md) for the full reasoning, the practice-window numbers and the stress test.

## Run

```sh
node main.ts
```

The bot reads one JSON candle per line on stdin and answers exactly one JSON decision per line on stdout (`{"action":"hold"}`, `{"action":"buy","pct":N}` or `{"action":"sell","pct":N}`), then exits at end of input. It needs Node 22 or later, no dependencies, no network. All state is tracked in integer pBTC with `BigInt`, so two runs on the same candles answer every line identically.

## Grade locally

With the competition kit unpacked next to this repository:

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

That replays the practice window (2026-12-01T00:15Z to 2026-12-04T00:00Z, 288 steps) twice and requires the two runs to agree on every line.

## Practice-window result

- Score: **1.06255 BTC** (final BTC 1.08340, worst drawdown 1.92%, 3 trades)

## License

MIT — see [LICENSE](LICENSE).
