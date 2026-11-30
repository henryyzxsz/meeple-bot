# Can Rule-Based Behavioral Guardrails Reduce Loss-Chasing and the Disposition Effect in a Retail Options Trader? A Single-Subject Phased Trial

**Henry Zhang** · Independent project extending PSYC 1B (Mt. SAC) Neuroplasticity Project · Draft, Oct 29, 2026
*This is a behavior study of my own decisions. It is not financial advice. Options can lose 100% of the premium paid.*

**Note:** The stop percentage in this write-up is the written rule I used on my own manual trades during the study. It is not a setting of the live paper bot.


---

## 1. Research question

Can simple, pre-committed behavioral rules (a written stop-loss, a cooldown after a loss, no trading in the most impulsive time windows, a trade cap) reduce **loss-chasing ("tilt")** and **disposition-effect** behavior in one retail options trader? Can the same rules, written into a paper-trading program, screen out the trades that most often went wrong?

**Hypotheses**
- H1: After the rules are adopted (Phase B), quick re-entry after a loss and sizing up after a loss decrease compared with baseline (Phase A).
- H2: Losses that run past the -30% stop (holding losers, i.e., the disposition effect) decrease in Phase B.
- H3: The trades the guardrails would block (Phase C screen) account for a disproportionate share of losses.

## 2. Background

- **Prospect theory and loss aversion.** People weigh losses more heavily than equal gains, and after a loss they become risk-seeking in an attempt to "get back to even" (Kahneman & Tversky, 1979).
- **Disposition effect.** Investors tend to sell winners too early and hold losers too long (Shefrin & Statman, 1985). Odean (1998) found this pattern in about 10,000 discount-brokerage accounts. Frydman et al. (2014) linked it to ventromedial prefrontal and ventral striatal activity when a gain is realized.
- **Overconfidence and overtrading.** Households that trade the most earn the lowest net returns (Barber & Odean, 2000). Barber & Odean (2001) connect excess trading to overconfidence.
- **Tilt / revenge trading.** Experienced poker players play less cautiously after a big loss, consistent with a break-even motive (Smith, Levere & Kurtzman, 2009). "Revenge trading" is the market version: re-entering quickly, often larger, right after a loss.
- **Neural basis of impulsive risk-taking.** Nucleus accumbens activation came before risk-seeking mistakes, and anterior insula activation came before risk-averse mistakes (Kuhnen & Knutson, 2005).
- **Self-regulation interventions.**
  - Implementation intentions ("if X, then I will Y") improve goal follow-through (Gollwitzer, 1999).
  - Putting feelings into words (affect labeling) lowers amygdala response and recruits right ventrolateral prefrontal cortex (Lieberman et al., 2007).
  - Habits take weeks to months to become automatic (median about 66 days; Lally et al., 2010). A 2-3 week phase can show early change at most.
- **Design.** A single-case (N-of-1) A-B(-C) phase design compares the same person's behavior across conditions (Kazdin, 2011).

## 3. Method

**Participant.** Me: one college student trading my own small accounts (joint account about $1.8k as of Oct 27, 2026).

**Data source.** Every filled options order in my two Robinhood accounts, pulled with read-only access:
- 252 orders, 244 fills, **102 closed trades**, Aug 24 to Oct 29, 2026.
- A trade is one contract from the first buy until the position is back to zero.
- Totals reconcile to Robinhood's own realized P&L.
- The primary analysis uses the **joint account**, the account named in the PSYC 1B protocol. Results for both accounts are reported as a check.

**Phases**
| Phase | Dates | Condition |
|---|---|---|
| A (baseline) | Sep 3 to Oct 12, 2026 | Normal trading, no written rules |
| B (intervention) | Oct 13 to Oct 29, 2026 | PSYC 1B protocol: written plan, -30% stop, 10-minute wait after a loss, no entries before 10:00 ET, at most 3 trades per session, affect check. All rules were **self-enforced** (no automatic stops) |
| C (planned) | From Nov 2026 | The same rules enforced by software: the `disciplined` profile of `options-mimic-bot` produces suggestions only, which I must review and place by hand. So far Phase C exists only as (a) a **retrospective screen** of my real Phase B trades and (b) a synthetic paper backtest |

**Measures (pre-registered in the PSYC 1B proposal and its update)**
1. Stop violations: losses worse than -30% of premium, as a share of losing trades.
2. Re-entry within 10 minutes after a losing trade.
3. Size ratio: the next trade's cost divided by the losing trade's cost (median).
4. Disposition proxy: median holding time of same-day losers versus winners.
5. Win rate, average return per trade, net P&L, profit factor.
6. Impulsive-window entries: entries 09:30-10:00 ET and after 15:00 ET; premiums under $0.50.

All analysis code is in `analysis/` and `study/phase_metrics.py`. Raw outputs are in `study/phase_metrics.json`.

## 4. Results (real data only)

### 4.1 Joint account, Phase A vs. Phase B
| Measure | A: Baseline (43 trades, 13 days) | B: Project (34 trades, 11 days) | Direction |
|---|---|---|---|
| Re-entry ≤10 min after a loss | 7/19 (37%) | 3/17 (18%) | ✅ fewer |
| Next-trade size after a loss (median) | 1.29x (1.59x if the next trade must fall inside Phase A) | 1.24x | ≈ slightly lower |
| Losses past -30% stop | 8/19 (42%) | 10/18 (56%) | ❌ worse |
| Losses worse than -50% | 3 | 6 | ❌ worse |
| Median hold, losers vs. winners (same day) | 13.4 vs. 7.9 min | 5.0 vs. 4.4 min | ✅ gap closed (less "holding losers") |
| Win rate | 55.8% | 44.1% | ❌ |
| Average return per trade | +1.4% | -9.3% | ❌ |
| Net P&L / premium | +$367 / $6,166 | -$91 / $5,234 | ❌ |
| Profit factor | 1.74 | 0.90 | ❌ |
| Trades per day | 3.31 | 3.09 | ≈ |
| Entries 09:30-10:00 ET | 7 (16%) | 6 (18%) | ≈ |
| Entries after 15:00 ET | 3 (7%) | 8 (24%) | ❌ more |
| Premium < $0.50 | 11 | 10 | ≈ |

**My course write-up's mid-point and what happened after it.** Through Oct 27 (29 trades, counting the HOOD position opened that day), re-entry after a loss was **1/15 (7%)**. On **Oct 28-29**, both quick re-entries in the 5 trades came right after losses:
- SPXW loss at 15:51 ET, then a BIDU call at 15:57, held overnight, -81%.
- BIDU exit at 09:30, then an MSFT put at 09:33.

All 3 losses in those two days went past -30%. So the improvement on H1 was real for about two weeks and then partly reversed. That fits Lally et al. (2010): a habit this new is fragile.

### 4.2 Both accounts (check)
- Re-entry after a loss: 7/27 (26%) in Phase A, 3/20 (15%) in Phase B.
- Stop violations: 11/27 (41%) in Phase A, 12/21 (57%) in Phase B.
- Net P&L: +$91 in Phase A, -$217 in Phase B.
- The pattern matches the joint account: less tilt, worse stop discipline.
- One event drove much of the Phase B loss: HOOD calls held through the Oct 27 earnings report in **both** accounts, -$501 combined.

### 4.3 Phase C screen: guardrails applied to my real trades (retrospective)
Applying the bot's rules in order to my **real** Phase B trades (both accounts):
- The rules would have blocked **22 of 39 trades**. Those trades actually lost **-$375**.
- The 17 trades they allow made **+$158**. Actual total: -$217.
- With a stop that fills exactly at -30%, the allowed trades would have made +$232. That assumes no slippage, so it is optimistic.
- Most common reasons for a block: premium < $0.50 (11), entry after 15:00 (9), entry before 10:00 (6), earnings hold (2).
- In Phase A the same screen blocks 27 of 63 trades (-$483) and allows 36 (+$574).

This supports H3, with caveats:
- I partly *derived the rules from this same data*, so this is an in-sample fit, not an independent test.
- A blocked trade might have been replaced by a different trade.

A synthetic paper backtest of the bot over SPY/QQQ is in `README.md`:
- It uses Black-Scholes pricing at a fixed volatility, which is unreliable for same-day options.
- The `disciplined` profile lost much less than the `mimic` profile (-$160 to -$195 vs. -$808 to -$1,123 across 3 seeds).
- Both lost. **The guardrails reduce damage. They have not been shown to produce profit.**

## 5. Discussion
- **Loss-response (tilt) is the clearest change.** Re-entry right after a loss fell by about half, and holding losers longer than winners went away. Writing the rules as if-then plans seems to have helped the "pause after a loss" step most.
- **The stop-loss failed.** It was a mental stop only, so it competed directly with loss aversion at the moment of decision. 56% of Phase B losses ran past -30%. That fits prospect theory's risk-seeking in losses and the break-even effect, and it is why Phase C makes the stop automatic instead of willpower-based.
- **My performance got worse in Phase B.** I don't think this should be read as an effect of the rules:
  - Market conditions changed.
  - Phase B had more late-day entries.
  - One earnings hold drove much of the loss.
  - With roughly 35 trades per phase, a 12-point drop in win rate is within normal variation.

## 6. Limitations
- **N = 1**, I'm both the experimenter and the participant, and I knew the hypotheses going in (expectancy and self-awareness bias).
- **Small samples:** 43 vs. 34 trades, 11-13 trading days per phase, and no statistical test is meaningful at this size. The baseline was not stable before the intervention started.
- **Confounds:** market regime, account size changes, the two accounts sharing strategies, exam and application stress, and only one A→B switch with no reversal (no A-B-A).
- **Missing measures:** I haven't filled in the written-plan and emotion-rating columns of my trade journal yet, so whether I followed the plan can't be scored from order data.
- **Phase C is a design plus a retrospective screen,** not a completed live phase. Rules tuned on the same data overstate their own benefit.
- Mood data is not yet linked to trades (see 7).

## 7. Link to the AI Mood Journal study and next steps
My other project (github.com/henryyzxsz/ai-mood-journal) compares VADER sentiment of daily journal entries with PANAS self-ratings (Watson, Clark & Tellegen, 1988; Hutto & Gilbert, 2014).
- It has 7 entries (Oct 11-20). Only **4 of them fall on trading days** (Oct 12, 13, 14, 20), which is far too few to relate mood to trading outcomes.
- Notably, Oct 15 was not journaled ("skipped because of stress"). That day the joint account lost $130 on $383 of premium, including a -59% loss that ran past the stop. This is one anecdote, not evidence. It does show why missing mood data is likely not random.

**Next steps (Phase C, Nov 2 to Nov 20, 2026):**
1. Log PANAS-style affect and a 1-5 "urge" rating **before every trade** using the journal app. Use it as a covariate for stop violations and re-entries, i.e., is high negative affect followed by more tilt?
2. Enter the -30% stop as a real order right after each fill, so the stop no longer depends on willpower (Gollwitzer, 1999).
3. Take only trades the `disciplined` bot profile allows (suggest-only; I place every order myself), and log every override as its own variable.
4. Add a return to baseline (A-B-C-A) or a changing-criterion design if time allows (Kazdin, 2011).
5. Report descriptive results with the same measures; no inferential claims at n = 1.

## References (verified)
- Barber, B. M., & Odean, T. (2000). Trading is hazardous to your wealth: The common stock investment performance of individual investors. *Journal of Finance, 55*(2), 773-806. https://doi.org/10.1111/0022-1082.00226
- Barber, B. M., & Odean, T. (2001). Boys will be boys: Gender, overconfidence, and common stock investment. *Quarterly Journal of Economics, 116*(1), 261-292. https://doi.org/10.1162/003355301556400
- Frydman, C., Barberis, N., Camerer, C., Bossaerts, P., & Rangel, A. (2014). Using neural data to test a theory of investor behavior: An application to realization utility. *Journal of Finance, 69*(2), 907-946. https://doi.org/10.1111/jofi.12126
- Gollwitzer, P. M. (1999). Implementation intentions: Strong effects of simple plans. *American Psychologist, 54*(7), 493-503. https://doi.org/10.1037/0003-066X.54.7.493
- Hutto, C. J., & Gilbert, E. (2014). VADER: A parsimonious rule-based model for sentiment analysis of social media text. *Proceedings of the International AAAI Conference on Web and Social Media, 8*(1), 216-225.
- Kahneman, D., & Tversky, A. (1979). Prospect theory: An analysis of decision under risk. *Econometrica, 47*(2), 263-291. https://doi.org/10.2307/1914185
- Kazdin, A. E. (2011). *Single-case research designs: Methods for clinical and applied settings* (2nd ed.). Oxford University Press.
- Kuhnen, C. M., & Knutson, B. (2005). The neural basis of financial risk taking. *Neuron, 47*(5), 763-770. https://doi.org/10.1016/j.neuron.2005.08.008
- Lally, P., van Jaarsveld, C. H. M., Potts, H. W. W., & Wardle, J. (2010). How are habits formed: Modelling habit formation in the real world. *European Journal of Social Psychology, 40*(6), 998-1009. https://doi.org/10.1002/ejsp.674
- Lieberman, M. D., Eisenberger, N. I., Crockett, M. J., Tom, S. M., Pfeifer, J. H., & Way, B. M. (2007). Putting feelings into words: Affect labeling disrupts amygdala activity in response to affective stimuli. *Psychological Science, 18*(5), 421-428. https://doi.org/10.1111/j.1467-9280.2007.01916.x
- Odean, T. (1998). Are investors reluctant to realize their losses? *Journal of Finance, 53*(5), 1775-1798. https://doi.org/10.1111/0022-1082.00072
- Shefrin, H., & Statman, M. (1985). The disposition to sell winners too early and ride losers too long: Theory and evidence. *Journal of Finance, 40*(3), 777-790. https://doi.org/10.1111/j.1540-6261.1985.tb05002.x
- Smith, G., Levere, M., & Kurtzman, R. (2009). Poker player behavior after big wins and big losses. *Management Science, 55*(9), 1547-1555. https://doi.org/10.1287/mnsc.1090.1044
- Watson, D., Clark, L. A., & Tellegen, A. (1988). Development and validation of brief measures of positive and negative affect: The PANAS scales. *Journal of Personality and Social Psychology, 54*(6), 1063-1070. https://doi.org/10.1037/0022-3514.54.6.1063

## Figures
- `charts/behavior_baseline_vs_project.png`: Phase A vs. B behavioral measures (joint account)
- `charts/tilt_and_stop_over_time.png`: re-entry and stop violations across baseline, Oct 13-27, and Oct 28-29
- `charts/counterfactual_guardrails.png`: Phase C retrospective screen
- `charts/cumulative_pnl.png`: cumulative realized P&L by account with the phase marker
