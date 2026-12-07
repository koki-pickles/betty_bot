# Market Study — 05. Evolution: the pivot

> **Status:** draft · **Date:** 2026-12-07 · **Replaces the scope of:** [02-use-cases.md](02-use-cases.md), [03-strategies-and-risk-rules.md](03-strategies-and-risk-rules.md)
>
> This file tracks how Betty Bot changed direction and why. Docs 01–04 stay as they are: they show where I started.

## Where I started

Betty Bot was a full trading bot for learners:

```
test a strategy → prove it on demo → go live with the guard on → journal everything automatically
```

That meant 3 built-in strategies, a validation gate, a demo gate, a risk guard, news pauses, an auto-journal and a dashboard. It was too big, and it was still not different from tools that already exist.

## What made me change

1. **The strongest pain from my research:** *"my backtest said yes, reality said no, and I don't understand why"* ([04](04-interview-guide.md), pattern 1). The gap between the backtest and live trading is the real problem, not the lack of another bot.
2. **The broker can be part of that gap.** Some brokers trade against their own clients, or move prices to their advantage. A trader alone can't prove it, because nobody records what *should* have happened next to what *did* happen.
3. **Scope.** A smaller product that does one thing well is easier to build, explain and defend.

## Where I'm going

Betty Bot is now a **backtest + trade + audit** tool for traders, in 3 parts:

| # | Part | What it does |
|---|---|---|
| 1 | **Strategy with targets** | A strategy with clear entry, stop and take-profit targets, so every trade has an expected outcome. |
| 2 | **Logger + auditor** | Logs every trade and checks it against what was expected (price, fill, costs). |
| 3 | **Report** | Puts 3 results side by side: **backtest result**, **live result**, **slippage result**. |

The slippage result is the audit: it shows how much of the gap between backtest and live comes from execution, and whether it looks like normal market noise or something the broker did.

## The 3 strategies

I keep the 3 strategies from [03](03-strategies-and-risk-rules.md), because their rules are already exact. What changes: **each one uses a different order type**. Brokers fill each order type differently, so together they let the auditor check every way a fill can go wrong.

| Strategy | Market / timeframe | Targets | Order type | What it audits |
|---|---|---|---|---|
| **S1 Trend Pullback** | XAUUSD, NAS100 · H1 | SL 1.5 × ATR, TP 2R | **Market order** at the next candle's open | Normal slippage: did I get the open price, or worse? |
| **S2 Opening Range Breakout** | NAS100, XAUUSD · M15 | SL other side of the range, TP 2R | **Stop order** at the range high / low | Fast-market slippage at session opens. Is slippage against me bigger than slippage for me? Stop hunts just past the range? |
| **S3 Mean Reversion** | EURUSD · H1 | SL 1 × ATR past the band, TP middle band | **Limit order** at the Bollinger band | Limit fills: price touched my level but no fill? Price improvement kept by the broker? |

Build order: **S1 first**, then S2, then S3.

## What I dropped (for now)

- Personas and the learner lifecycle (Draft → Backtested → Validated → Demo → Live)
- Validation and demo gates
- Risk guard, news pause, emergency stop
- Auto-journal and full dashboard

## Open questions

- What does the auditor compare a fill against (my backtest price, the broker's quote, another price source)?
- What slippage counts as "normal", and what counts as suspicious?
