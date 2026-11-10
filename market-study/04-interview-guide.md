# Market Study — 04. Online Research & Interview Guide

> **Status:** done (interviews postponed) · **Date:** 2026-11-10 · **Based on:** [01-desk-research.md](01-desk-research.md), [02-use-cases.md](02-use-cases.md)
>
> My mentor Xephal told me to find a **real pain point** before building, because Betty Bot isn't differentiated yet. Before I talk to people, I read what 5 traders wrote about their own problems online. I use their stories to choose what to ask in the interviews.

## Goal

1. Check whether the pain points in 01 and the personas in 02 (Léa, Karim) show up in real traders' own words.
2. Turn what I find into **hypotheses** I can test in interviews.
3. Write the interview guide.

---

## Part 1 — What 5 traders said online

**Method:** I wanted to use Reddit and X, but neither one could be read directly and search engines barely index them. So I took first-person posts from trading forums and blogs (MQL5, Blind, DEV, TradingView, a Hugging Face document). I kept only posts where a trader talks about **their own** experience, not advice articles or product pages.

**Limit:** these are 5 posts, not a survey. They show the problems exist, not how common they are. The interviews are there to check that.

### T1 — salemtrading5: "the backtest looked great, the demo didn't"
- **Where:** MQL5 forum, April 2026.
- **Story:** built several EAs on MT5 and backtested them on real tick data (IC Markets, Pepperstone). On a demo account, they performed much worse, *"for weeks now"*.
- **Quote:** *"When I run the same EAs on a live demo, the performance is nowhere near what the backtest shows."*
- **What the replies said:** variable spreads, commissions missing from the tester, slippage, latency, overfitting. One reply suggests dividing profit by number of trades and comparing it with the real cost of one trade.
- **Pain point:** they can't tell **why** the live result is worse. The tools give the result but not the cause.
- **Link to Betty Bot:** this is exactly the **demo execution check** in UC-04 (real costs vs modelled costs, per trade). It's the strongest sign that this feature has value.

### T2 — Abdelrahman Al allaqi: built a gold bot, the first strategy lost money
- **Where:** DEV Community, April 2026.
- **Story:** built a gold (XAU/USD) bot for a $100 account. His first strategy, with many indicators, lost **−61%** in backtest. An AI model making the decisions also lost money. What finally worked was a **simple opening range breakout** with a trend filter and ATR stops.
- **Quote:** *"Any strategy can be curve-fitted to look good on historical data."*
- **Pain point:** testing many ideas takes a long time, and overfitting is easy. He had to build the whole pipeline himself (data, rules, backtest, alerts).
- **Link to Betty Bot:** supports the **validation gate** (out-of-sample trades) and the choice of a few **simple** built-in strategies. His winning strategy is very close to my S2 (Opening Range Breakout).

### T3 — anonymous XAUUSD trader: lost money, moved to demo, then automated
- **Where:** first-person document on Hugging Face (repo `algorembrant/QRAT2025`), 2025.
- **Story:** self-taught, trades only gold, about 18 months. Big losses in the first 7 months. Stopped live trading, kept going on **demo accounts and backtests**, then became *"a fully systematic and automated trader"* in November 2025, with the path *backtesting → demo forward testing → live*.
- **Quotes:** manual trading was *"too psychologically draining"*; *"everything found on the internet almost went straight to be called 'trash'"*.
- **Pain point:** too much useless strategy content, and the stress of manual trading.
- **Link to Betty Bot:** this person found the **test → demo → live** flow alone, after losing money. It's the Léa persona almost word for word, and the flow Betty Bot is built around.

### T4 — anonymous day trader: up $10k, then lost $2.7k revenge trading
- **Where:** Blind forum.
- **Story:** was up $10k over a week, then lost $2.7k in one day. Asked what happened: *"Revenge trading :( It's always that."*
- **What the replies said:** reduce position size, follow your stop-loss and take-profit rules, step away from the screen.
- **Pain point:** they know the rules but don't follow them after a loss. *"It's always that"* shows it happens again and again.
- **Link to Betty Bot:** this is Karim. Betty Bot trades the strategy for him and the risk guard stops after 3 losses or −3% for the day. **To check:** would someone like this actually let a bot trade, or would they turn it off?

### T5 — Santosh_A_Chavan: stopped journaling because of losses
- **Where:** TradingView, August 2022.
- **Story:** planned to keep a trading journal but gave up.
- **Quote:** *"I failed to maintain it or continue it (mainly due to the losses that I incurred in between which am really not motivated to write down)."* Without a journal, *"I tend to repeat the same mistakes again and again."*
- **Pain point:** the journal stops **because writing down losses hurts**, not only because it takes time. In 01 I had assumed "too slow / too expensive".
- **Link to Betty Bot:** the **automatic journal** (UC-10) removes the moment where you have to write the loss yourself. That's a better argument than "it saves time".

### What the 5 stories tell me

| # | Pattern | Seen in | Betty Bot feature | Change to my assumptions |
|---|---|---|---|---|
| 1 | Backtest results don't hold on demo/live, and people **don't know why** | T1, T2, T3 | Validation gate (UC-03), demo execution check (UC-04) | Stronger than I thought. The "why" (costs per trade) might be the real differentiator. |
| 2 | People find the **test → demo → live** path alone, after losing money | T3 (T1, T2 partly) | The whole lifecycle | Confirms the positioning. |
| 3 | Knowing the rules but breaking them after a loss | T4 | Bot trades + risk guard (UC-07) | Confirmed, but I don't know if these traders would hand control to a bot. |
| 4 | Manual trading is draining | T3 | Automation | New argument for automation: less stress, not only "don't miss setups". |
| 5 | Journaling stops because losses hurt to write | T5 | Auto-journal (UC-10) | New reason. The emotion matters more than the time. |
| 6 | Online strategy content is mostly useless | T3 (and #6 in 01) | 3 tested built-in strategies | Confirmed. |

**Conclusion:** the pain that came up most clearly is pattern 1, *"my backtest said yes, reality said no, and I don't understand why"*. It's also the one that existing tools handle worst for beginners. I'll make it the main thing to check in the interviews.

---

## Part 2 — Hypotheses to test

> **Decision (2026-11-10):** I'm using the 5 stories above as my needs study and not running the interviews for now. The hypotheses and the guide below stay here in case I need to check them later, for example if my teacher or Xephal asks for direct proof from users.

| ID | Hypothesis | I'm right if… | I'm wrong if… |
|---|---|---|---|
| H1 | Learners lose money on strategies they never tested properly. | Most say they went live without a real backtest, and can give an example. | Most backtested seriously before going live. |
| H2 | When live results are worse than the backtest, they can't find out why. | They describe a gap and can't explain it, or blame "the market". | They know how to check spread/slippage/costs, or never compared. |
| H3 | Traders who break their rules would let a bot trade for them. | They've already tried an EA, a lockout, or a prop firm because of the limits. | They want to keep clicking themselves, or say they'd turn the bot off. |
| H4 | Journaling stops because of losses, not only because of time. | They stopped after a bad period, or skip losing trades. | They stopped only because it was slow or boring. |
| H5 | They'd use a few tested built-in strategies instead of finding their own. | They're tired of looking for strategies and trust tested numbers. | They only want to trade their own strategy. |

---

## Part 3 — Interview guide

### Who I interview
- **5 to 8 people** who trade (or traded) forex, gold or indices for **3 months to 3 years**, with real or demo money.
- At least 2 who look like Léa (still learning, jumping between strategies) and at least 2 who look like Karim (have a strategy, struggle with discipline).
- **Where I'll find them:** people I know who trade, trading Discords and WhatsApp/Telegram groups I'm in, my school network.
- **Not:** professional traders, or people who've never placed a trade.

### Rules for me during the interview
- Ask about **what they did in the past**, not what they would do. "Tell me about the last time…" instead of "Would you use…?"
- **Don't talk about Betty Bot** until the very end. If I pitch first, people are polite and the answers are worthless.
- When an answer is vague, ask for an example: *"When was the last time? What happened next?"*
- Listen more than I talk. Note their exact words when they describe a problem.
- 30 minutes maximum. Ask before recording.

### Intro (2 min)
> "Thanks for your time. I'm doing a school project about how people learn to trade. I'm not selling anything. I want to understand how you trade and what's hard for you. There are no right answers. Can I record so I don't miss anything?"

### A. Background (5 min)
1. How did you start trading? How long ago?
2. What do you trade, on which platform, and with real or demo money?
3. How did you learn? (YouTube, courses, Discord, mentor…)
4. How much time do you spend on trading in a normal week?

### B. Finding and testing strategies — H1, H5 (7 min)
5. How did you choose the strategy you use now? How many did you try before?
6. Tell me about the last time you dropped a strategy. Why?
7. Before using a strategy with real money, what did you do to check it? Walk me through it.
8. *(If they backtest)* How do you do it? How long does it take? What's annoying about it?
9. Where do you find strategies? Which sources do you trust and which not?

### C. Backtest vs reality — H2 (6 min)
10. Has a strategy ever worked in your tests or on demo and then not worked with real money? Tell me what happened.
11. What do you think caused the difference? How did you try to find out?
12. Do you know how much one trade costs you (spread, commission, slippage)? How do you know?

### D. Rules and discipline — H3 (6 min)
13. Do you have written trading rules? Which ones?
14. Tell me about the last time you broke one of your rules. What happened before and after?
15. Have you ever tried something to force yourself to follow them? (daily loss limit, broker settings, EA, prop firm, a friend…) Did it work?
16. Have you ever used a bot or an EA? Why, or why not? What happened?

### E. Journal and review — H4 (3 min)
17. Do you keep a trading journal? *(If yes)* Show me how. *(If no or stopped)* When did you stop, and why?
18. After a losing week, what do you do?

### Closing (2 min)
19. Of everything we talked about, what's the hardest part of trading for you right now?
20. If you could fix one thing with a magic wand, what would it be?
21. Do you know someone else I could talk to?

*(Only now, if there's time:)* a 1-minute description of Betty Bot. Then: "What would worry you about it? What would you need to see before trusting it?"

### After each interview
Fill in this table within the same day:

| Field | Notes |
|---|---|
| Person (code, e.g. I-01), profile (Léa / Karim / other) | |
| Strongest pain point, in their words | |
| H1 / H2 / H3 / H4 / H5 | ✅ supports · ❌ contradicts · — not discussed |
| What they already tried to solve it (tool, money spent) | |
| Surprises / things I didn't expect | |

After all interviews, I count the ✅ and ❌ per hypothesis. A pain point is **real** for me if at least half of the people bring it up **on their own**, before I mention it, and have already tried something to fix it.

---

## Sources

- salemtrading5 and replies, [MT5 EA Backtests vs Live Results. What Am I Missing?](https://www.mql5.com/en/forum/508077), MQL5 forum, April 2026
- Abdelrahman Al allaqi, [I Built a Gold Trading Bot from Scratch — Here's What Actually Works (And What Destroyed My Account First)](https://dev.to/alallaqi/i-built-a-gold-trading-bot-from-scratch-heres-what-actually-works-and-what-destroyed-my-account-3pij), DEV Community, 2026
- Anonymous XAUUSD trader, [QRAT2025 / Documents / ewe.doc](https://huggingface.co/algorembrant/QRAT2025/blob/main/Documents/ewe.doc), Hugging Face, 2025
- Anonymous, [Lost $2.7k today daytrading, after being up $10k over the past week](https://www.teamblind.com/post/blew-my-trading-account-today-w3retvad), Blind
- Santosh_A_Chavan, [Maintaining Trading Journal](https://www.tradingview.com/chart/NIFTY/j4pYFdJj-Maintaining-Trading-Journal/), TradingView, August 2022
- Interview method: Rob Fitzpatrick, *The Mom Test* (2013): ask about past behaviour, not opinions about your idea
