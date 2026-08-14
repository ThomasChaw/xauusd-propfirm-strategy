# XAUUSD Prop Firm Day Trader

A Pine Script v5 strategy for gold (XAUUSD) built around the constraints prop firm evaluations actually impose — daily loss caps, trade limits, and no overnight exposure — rather than around maximizing backtest return.

---

## Design premise

Most retail strategies fail prop firm evaluations not because the entries are bad but because a single bad day breaches the daily drawdown limit and ends the account. This strategy treats the firm's rules as hard constraints in the code itself.

The entry logic is deliberately conventional. The risk layer is where the actual work is.

---

## Strategy

| Layer | Implementation |
|---|---|
| Macro bias | 200 EMA |
| Session bias | 50 EMA |
| Entry trigger | 9/21 EMA crossover |
| Confirmation | RSI positioned with trend, excluding overbought/oversold extremes |
| Stops & targets | ATR-normalized — 1.5×ATR stop, 2.5×ATR target |
| Sizing | Fixed-fractional: position sized so the stop costs exactly *X%* of equity |
| Session | London/NY overlap only |

**Risk:reward is 1:1.67**, which is EV-positive at win rates above 38%:

```
0.38 × 1.67 − 0.62 × 1 = +0.015
```

That margin is thin on purpose. The strategy is built to survive a mediocre win rate rather than to depend on a good one.

---

## Prop firm guards

These are the parts that matter:

- **Daily loss cap** — trading halts for the day once equity is down the configured percentage from that day's open, tracked against realized equity rather than an assumed stake
- **Max trades per day** — caps overtrading after losses, the most common way evaluations are failed
- **End-of-day flat** — closes all positions before the configured time, so no overnight gap risk
- **Day-boundary resets** — uses an integer epoch day-stamp rather than a date comparison, which avoids the timezone and session-boundary bugs that make naive daily resets fire at the wrong time

ATR-normalized stops mean position size adapts to gold's volatility regime automatically — the dollar risk per trade stays constant whether ATR is 3 points or 12.

---

## Usage

1. Open TradingView → Pine Editor
2. Paste `XAUUSD_PropFirm_Strategy.pine`
3. Add to an XAUUSD chart, 5m or 15m
4. Configure risk inputs to match your prop firm's specific limits

**Set `pointValue` to match your instrument.** It defaults to 1.0 (USD per point per contract), which is correct for most spot and CFD gold feeds but wrong for futures.

---

## Parameters worth tuning

| Input | Default | Notes |
|---|---|---|
| Risk Per Trade % | 1.0 | Lower to 0.5 for tighter evaluations |
| Max Daily Loss % | 2.0 | Set below your firm's actual limit, not equal to it |
| Max Trades Per Day | 3 | The single most effective guard against tilt |
| Stop ATR × | 1.5 | Wider survives noise, costs R |
| Session | 0700–1900 | Exchange timezone — verify against your broker |

---

## Disclaimer

Personal research project, published for educational purposes. Not financial advice. Backtested performance does not predict live results, and gold in particular is prone to regime shifts that break EMA-crossover logic. Trade at your own risk.
