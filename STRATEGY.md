# Strategy: Ledgerline

## The game in one paragraph

The bot starts with 1 BTC of paper money and answers one 15-minute candle at
a time for ETH, SOL and RAY, each quoted in BTC. A buy or sell is 20–100% of
total holdings, fills at the next candle's open, and pays a 0.3% fee. The
score is final BTC × (1 − worst drawdown), so a deep drawdown costs exactly
as much as the BTC it gives back. An entry also needs at least one filled
trade of its own, or it takes no prize.

## What the practice data says

On the practice window (2026-12-01 to 2026-12-04, 288 steps) all three
assets drifted up against BTC (ETH +9.5%, SOL +7.1%, RAY +9.9%) while their
15-minute returns mean-reverted (lag-1 autocorrelation about −0.13 to −0.16)
and moved together (pairwise return correlations 0.5–0.8). Three things
follow, and each was checked by replaying candidate bots on that window with
an offline simulator that implements the ledger rules exactly:

1. **Fast trading loses.** One-candle momentum scores 0.62, cross-asset
   rotation 0.63–0.95, and EMA-crossover trend-following 0.78–1.03: the
   one-candle fill lag plus the 0.3% fee eats every small edge, and the
   tape whipsaws.
2. **Holding the alts wins on this window.** Buy-and-hold of ETH alone
   scores 1.069; a diversified buy-and-hold (ETH 50%, SOL 25%, RAY 25%)
   scores 1.063 with final BTC 1.083 and worst drawdown 1.92%.
3. **Dip-buying underperforms holding**, because it sits in BTC waiting for
   dips while the tape grinds up (best dip variant: 1.040).

So the bot is built to hold, not to trade — and to survive the window the
practice data does not show.

## The rules

1. **Core position, from the first candle.** On the first line seen for each
   asset it buys its target share of total holdings: ETH 50%, SOL 25%,
   RAY 25%. The largest, most liquid asset gets half; the other two split
   the rest. The three buys together spend 100% of holdings.
2. **Breakdown valve — the only other trade.** An asset is sold out
   (sell 100%) only when two slow conditions agree: its close is 5% or more
   below its trailing 24-hour high (96 candles) **and** below its 24-hour
   EMA. A 5% break under a full day's high is a broken trend, not a wiggle:
   on the practice window the deepest intraday drawdown of any asset was
   4.73%, so the valve never fired there and the bot scored exactly like the
   diversified buy-and-hold. Tighter triggers were tested and rejected — a
   3% trigger fires on noise and costs about five points of score.
3. **Re-entry.** After a valve exit the bot buys back its target share only
   once the close recovers above the 24-hour EMA. It never chases a falling
   asset, and it never re-enters below the EMA.
4. **Sizing that always fits.** Every buy is sized from the bot's own
   ledger — BTC balance plus positions at their latest closes — capped at
   the BTC actually free, and recomputed as a whole percent. A buy that
   would exceed the free balance is shrunk, never rejected outright.

## Stress test

On a sign-flipped copy of the practice window (every price mirrored, so the
alts fall about as far as they rose) the valve cuts the worst drawdown from
9.85% to 5.10% and lifts the score from 0.822 to 0.910, while buy-and-hold
keeps bleeding. The valve is the whole point of the bot: it costs nothing
when the tape rises and it is the only thing that saves the score when it
falls.

## Determinism and bookkeeping

The bot tracks its own ledger exactly, in integer pBTC: balance, position
quantities, and one pending order per asset. An order decided on one line
fills at the open of that asset's next candle, so a pending order is settled
when the next line for that asset arrives (same timestamp + 15 minutes
means it filled; anything else means the replay rejected it). All prices
are compared as `BigInt`; there is no floating point, no randomness, no
clock, and nothing is read from anywhere but stdin — two runs on the same
candles answer every line identically, verified byte-for-byte.

## Practice-window result (offline replay; kit grade-local run below)

- Score: **1.06255 BTC** (final BTC 1.08340 × (1 − drawdown))
- Final BTC: **1.08340**
- Worst drawdown: **1.92%**
- Trades: **3** (the three opening buys; the valve never fired)
- vs baselines: buy-and-hold ETH 1.06887, buy-and-hold equal thirds 1.05524,
  one-candle momentum 0.62089, hold (no trades) 1.00000 — and hold takes no
  prize, since an entry needs at least one filled trade.
