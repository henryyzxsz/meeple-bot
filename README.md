# Meeple

**A paper-trading bot and psychology study of my own options-trading decisions.**

`Paper trading only` · `Public showcase` · [Live learning site](https://themeeple.vercel.app)

I am Henry Zhang, a psychology student at Mt. San Antonio College. I trade short-dated index options, and I wanted to understand two things: why I actually take the trades I take, and whether I would do better if the rules I wrote for myself were followed every time — not only when I had the willpower to follow them.

Meeple started as an extension of my PSYC 1B Neuroplasticity project. It is built from my real Robinhood history (102 closed trades) and from those written rules. A private implementation can suggest trades, backtest them, and run them on an Alpaca paper account. **It never places a live order and never touches real money.**

This repository is a public showcase: the write-up, the charts, and a plain-English description of the project. The trading code, configuration, and strategy parameters stay in a private repository.

The public site, [themeeple.vercel.app](https://themeeple.vercel.app) ([source](https://github.com/henryyzxsz/meeple-site)), lets people replay recorded market minutes with practice money and compare their decisions with the bot.

![Meeple paper bot — cumulative P&L (paper money)](docs/paper_pnl.png)

This chart is built from the paper bot's actual closed trades and is updated after each paper session. Every figure on it is paper money, not real P&L.

![Win rate by entry trigger](docs/trigger_win_rates.png)

## Key results

### The psychology study (my real trades)

These numbers are from my own brokerage history, not from the bot. The full write-up is in [`study/study.md`](study/study.md); there is also a [one-page summary](study/summary.md).

- **102 closed options trades**, August 24 to October 29, 2026. Overall win rate **51%**, net **−$126** (profit factor 0.94).
- I compared a baseline period (Phase A) with a later period (Phase B) in which I tried to follow written rules: a planned exit, a pause after a loss, no trading in my most impulsive windows, and a daily cap.
- **Re-entering within 10 minutes of a loss fell from 37% to 18%** of losses (7 of 19 → 3 of 17). Writing the rules as explicit if-then plans helped with the "pause after a loss" step.
- The gap between how long I held losers versus winners closed (13.4 vs. 7.9 minutes → 5.0 vs. 4.4 minutes).
- **A written stop did not hold.** I still overrode it at the moment of exit, and exit discipline did not improve. That is why the paper bot now enforces exits automatically instead of relying on willpower.
- Returns did not improve, and I do not attribute profit or loss to the rules. Win rate went from 56% to 44%; net went from +$367 to −$91. Those figures are confounded by market conditions and one earnings hold.
- A retrospective screen of the same rules on Phase B would have blocked 22 of 39 trades that together lost $375; the 17 allowed trades made +$158. That is in-sample and retrospective, not a live test.

Win rate by the reason I most likely entered (from a trade-by-trade review of my history):

| Trigger | Trades | Win rate | P&L |
|---|---|---|---|
| fade after drop | 9 | 78% | +$62 |
| news reaction | 12 | 75% | +$362 |
| VWAP / level bounce | 16 | 62% | +$236 |
| momentum chase | 16 | 44% | −$67 |
| late-day lottery (15:30 or later) | 9 | 22% | −$362 |
| breakout chase | 6 | 17% | −$61 |
| opening-gap go | 7 | 14% | −$166 |

The setups that actually made me money were fades, news reactions, and level bounces. Late-day "lottery" tickets and opening-gap chases were expensive. The bot is built to prefer the first group and to skip the ones that hurt.

**Limits a reader should see:** this is an N-of-1 study (I am both participant and experimenter), each phase has about 35 trades, there is no reversal phase, and some rules were informed by the same data. I am not claiming the rules made me more profitable.

Study charts: [baseline vs. project](study/charts/behavior_baseline_vs_project.png), [tilt and stop discipline over time](study/charts/tilt_and_stop_over_time.png), [retrospective guardrail screen](study/charts/counterfactual_guardrails.png), [cumulative P&L](study/charts/cumulative_pnl.png).

### The paper bot (practice money only)

From the bot's own logs and daily recap, as of November 30, 2026 (Pacific Time):

- **11 closed paper trades**, **6 wins and 5 losses** (**55%** win rate)
- Cumulative closed-trade P&L: **+$23,575 in paper money**
- Paper account equity: **$123,497.39**
- The path is uneven. The paper account was down after the first sessions; a large up day on November 25, 2026 moved the cumulative total to +$23,575. November 30 was an early-close session with no new paper trades.

These are practice-money results on Alpaca's paper environment. They are not real P&L, not a track record anyone can spend, and not a prediction of live results.

In simulated backtests on my stored price history, every variant I tried lost money. The guardrails reduced the size of losses; they did not create a profitable edge. A setup filter cuts down how many signals fire each day, but it has not yet been able to predict which of my own held-out trades I would take.

## How it works

```mermaid
flowchart LR
    A[My 102 real trades<br/>plus study rules] --> B[Style profile]
    C[Index prices and<br/>option quotes] --> D[Setup detection]
    B --> E[Guardrails]
    D --> E
    E -->|blocked| L[Logs and recap]
    E -->|allowed| F[Alpaca paper account<br/>practice money only]
    F --> G[Automatic exits]
    G --> L
    L --> H[Paper P&L chart]
```

In plain language:

1. **I studied my own history** and wrote down how I actually trade — the setups I take, and the rules I wanted to follow.
2. **The bot watches a short list of major index products** (SPY, QQQ, IWM, and XSP, a smaller contract on the S&P 500) and looks for the kinds of setups that have worked for me.
3. **Guardrails run before and after every trade.** They include automatic exits, a pause after a loss, no increasing size after a loss, session limits, and flattening positions before the close. The point is to take willpower out of the moment when I am most tempted to chase.
4. **Orders only go to Alpaca's paper environment.** There is also a suggest-only mode that prints a ticket and sends nothing, so I can still place a trade myself if I want.
5. **Everything is logged.** A daily recap and the chart at the top of this README are built from those logs.

Two style profiles encode the contrast at the heart of the study: one copies my habits, including the costly ones; the other applies the project's guardrails. Paper sessions use a practice-money profile with the same hard limit: nothing is ever sent to a live account.

The implementation of those steps is private. This showcase describes the idea and the evidence, not the trading parameters or the source code.

## Safety: paper only

- The only orders the bot can send go to Alpaca's paper trading environment. If it is pointed at any other trading URL, including a live account, it refuses to start.
- Suggestions are printed for me to review. Nothing is sent in suggest-only mode.
- Options can lose 100% of the premium paid. My own live results above are a net loss. Paper profits are not real money.

## What I learned

Writing my rules as explicit if-then plans helped me pause after a loss. It did not beat loss aversion at the moment of exit. Automating the exit is the honest next step, not a claim that a bot will make money. The work is as much about self-regulation and decision quality as it is about trading.

## Roadmap

- **Learn setups from video.** Record my screen while I trade so I can see the trigger I am actually watching, not only the prices in the export.
- **Mood check-in before trades.** Log a brief mood rating and an urge rating before each trade, linking to my AI Mood Journal project, to test whether negative affect predicts loss-chasing.
- **Fewer, better suggestions.** Raw signals still fire far more often than I actually trade. A first-pass filter has not yet held up on trades I kept out of the training set. I also still need to fill in the thesis and emotion columns in my trade journal so the model can learn the trigger instead of guessing it.

## What's in this repository

| Path | What |
|---|---|
| `README.md` | This overview |
| `docs/paper_pnl.png` | Cumulative paper-bot P&L (practice money; updated after each paper session) |
| `docs/trigger_win_rates.png` | Win rate by entry trigger on my 102 real trades |
| `study/` | The psychology write-up, one-page summary, and study charts |

The trading engine, configuration, logs, and raw brokerage export are not in this repository.

## Disclaimer

This is a personal learning project, not financial advice. Meeple only paper trades. There is no live-money path. Options can lose 100% of the premium paid, and my own live results above are a net loss.
