# One-page summary: Behavioral Guardrails and Loss-Chasing in a Retail Options Trader (N-of-1)

**Who / what:** I'm Henry Zhang, a psychology major. This is an independent extension of my PSYC 1B (Mt. SAC) Neuroplasticity Project. It is a behavior study of my own decisions, not financial advice.

**Question:** Can pre-committed rules reduce loss-chasing ("tilt") and the disposition effect (holding losers too long)? The rules are a written -30% stop, a 10-minute cooldown after a loss, no entries in impulsive time windows, and a trade cap.

**Grounding:** prospect theory and loss aversion (Kahneman & Tversky, 1979); the disposition effect (Shefrin & Statman, 1985; Odean, 1998); overtrading and overconfidence (Barber & Odean, 2000, 2001); tilt after big losses (Smith et al., 2009); implementation intentions and affect labeling as self-regulation tools (Gollwitzer, 1999; Lieberman et al., 2007).

**Design:** single-subject phased design. A = baseline (Sep 3 to Oct 12, 2026). B = self-enforced rules (Oct 13 to 29). C = the same rules enforced by a paper/suggest-only Python tool (planned for November; so far a retrospective screen of my real trades). Data: 102 closed options trades from read-only Robinhood order history, reconciled to the broker's own P&L.

**Results (joint account, A → B):**
- Re-entry within 10 min of a loss: **37% → 18%** (7/19 → 3/17). It was 7% through Oct 27, then rose again on Oct 28-29.
- Holding losers longer than winners: 13.4 vs. 7.9 min → 5.0 vs. 4.4 min (gap closed).
- Losses past the -30% stop: **42% → 56%** (the mental stop failed).
- Win rate 56% → 44%; net +$367 → -$91. Confounded by market conditions and one earnings hold. Not attributed to the rules.
- Phase C screen (both accounts): the rules would have blocked 22 of 39 Phase B trades, which together lost $375; the 17 allowed trades made +$158. This is in-sample and retrospective, not a live test.

**Takeaway:** Writing my rules as explicit if-then plans helped with the "pause after a loss" step, but it didn't beat loss aversion at the moment of exit. That's why the next phase automates the stop instead of relying on willpower.

**Limitations:** n = 1, I'm both participant and experimenter, about 35 trades per phase, no reversal phase, missing plan and emotion logs, and rules partly derived from the same data.

**Next:** Nov 2-20 Phase C, with a PANAS-style mood rating before each trade, linking to my AI Mood Journal study (VADER vs. PANAS) to test whether negative affect predicts loss-chasing.

Charts: `charts/behavior_baseline_vs_project.png`, `charts/tilt_and_stop_over_time.png`, `charts/counterfactual_guardrails.png`, `charts/cumulative_pnl.png`. Full write-up: `study.md`.

---

## UC activity-list bullets (each ≤350 characters)

1. Designed a single-subject behavioral study of my own options trading: pulled 102 real trades, measured loss-chasing and stop-loss discipline before vs. after self-set rules grounded in prospect theory and self-regulation research. Re-entry right after a loss fell from 37% to 18% of losses; stop discipline did not improve.

2. Built a Python paper-trading tool that encodes my study's guardrails (cooldown after a loss, a fixed automatic stop, no impulsive time windows). Applied to my real trades, it flagged 22 of 39 trades that together lost $375; suggestion-only, never places orders.

3. Conducting a 40-day N-of-1 study comparing VADER AI sentiment of daily journal entries with PANAS self-rated mood; next phase logs mood before each trade to test whether negative affect predicts loss-chasing.

*Notes to myself before I submit:*
- Bullet 3 describes data collection that's still in progress (7 entries so far), so it stays "conducting," not "completed."
- If I haven't run Phase C by Nov 30, I won't claim results from it.
- The study doesn't show the rules improved my returns, so I shouldn't imply that.
