# JUSTIFICATION — which route, and why


## 1. What was held identical

**What I wrote and what was supplied.** [FILL IN: list the functions you implemented yourself (for example the Bellman backup, the Q-learning update, the sweep), and which pieces (shop simulator, scoring, plotting) were supplied.]

**Checks.** `check_bellman_backup` passed all three of its tests and `check_q_learning` passed all of its tests. [FILL IN: one sentence on what each test covers, e.g. a single backup on a small hand-computed case, a single update.] These checks test the one-step arithmetic of the code. They do not show that value iteration converges to the right policy over many sweeps, or that Q-learning reaches a good policy within a given number of days. The run results do that, and they are reported below.

**Held identical across the three routes.**

- **Shop.** `ShopParams(capacity=10, price=500, unit_cost=300, holding_cost=40, shortage_cost=100, demand_probs=(0.1, 0.2, 0.25, 0.2, 0.12, 0.08, 0.05), start_stock=5, horizon=100)`. Mean demand is 2.48 units per day. The only thing changed between experiments is the delivery fee `order_fixed_cost` (K).
- **Scoring rule.** Every policy is scored as a mean score in tenge in the endless shop, with start stock 5. The same rule is used for every route. For reference, order-up-to-4 scores 8,415.9 over the lecture's 100 days and 8,460.2 in the endless shop (difference 44.3). So the choice of scoring rule matters by about 44 tenge, and I used the endless shop throughout.
- **γ.** [FILL IN: the value of γ and the cell in the notebook where it is set.]
- **Seeds.** The two learning routes (order-up-to sweep and Q-learning) were each run with 10 seeds; seed 0 is the one shown in the single Q-learning run. Value iteration is deterministic and was run once. [FILL IN: confirm the seeds are the same list for the sweep and for Q-learning.]

**What was not the same.** The routes used different amounts of experience, and this is the point of the comparison. In the main table, the sweep used 33,000 environment steps, Q-learning used 100,000, and value iteration used 0 days of experience (it used 25,476 backups at K = 0 and 25,146 at K = 100). In the budget table every route is given the same number of days, and the sweep's "days used" is slightly lower than the budget (for example 2,200 days for a 1,000-day budget, because it spends whole 100-day episodes evenly across the 11 order-up-to levels).

## 2. Why each route behaves as it does

**Value iteration (the transition table is known).**
The principle is the Bellman optimality equation. The backup is a contraction in the discount γ, so repeated sweeps converge to the unique optimal values, and the greedy policy with respect to them is optimal. I expected an exact answer with no randomness and no experience, and that is what happened. At K = 0, value iteration converged in 386 sweeps to the policy "order up to 4 when stock <= 3" with score 8,460.2 tenge, the best of all routes, with sd 0.0. At K = 100 it found 7,123.3 tenge with the policy "order up to 5 when stock <= 2".
*Where it stops applying:* it needs the demand distribution (the transition table). If the table is unknown or wrong, the policy is optimal for the wrong shop. Its cost also grows with the number of states and actions (here 11 stock levels, which is trivial), so for a large state space the sweep cost would no longer be 0.07 seconds.

**Q-learning (only the days that have passed are known).**
The principle is stochastic approximation of the same Bellman equation: each day gives one sampled backup, and the table of Q-values converges if every state-action pair is visited often enough and the step size is small enough. I expected it to approach the optimum with more days, and with a spread between seeds that does not vanish for a constant step size and constant ε. The run agrees: mean regret falls from 844.1 (1,000 days) to 330.4 (3,000), 136.0 (10,000) and 81.1 (30,000) at K = 100. From 30,000 to 100,000 days it does not improve (81.1 vs 81.8), and the sd stays large (64.5 at 30,000 days, 86.7 at 100,000). This is consistent with a constant step size and constant exploration leaving a floor of noise. [FILL IN: step size α and ε used, to support this.] At K = 0 the same picture holds: seed 0 found the optimum exactly (regret 0.0), but over 10 seeds the mean regret is 39.2 (sd 41.5 on the score, worst run 8,341.5).
*Where it stops applying:* a table of Q-values needs every state-action pair to be visited, which fails for large or continuous state spaces (function approximation would then be needed, and the convergence argument no longer holds). It is also poor with very few days: at a 1,000-day budget its mean regret (844.1) is more than double the sweep's (370.9).

**Order-up-to sweep (search inside a one-parameter family of policies).**
The principle is restriction of the policy class: try each of the 11 order-up-to levels in the real shop, and keep the best. The expectation was that the sweep is exactly right when the optimal policy is an order-up-to rule, and biased when it is not. The run confirms this. At K = 0 the sweep picked level 4 in all 10 runs and scored 8,460.2, equal to the optimum (sd 0.0). The score by level is single-peaked (8,460.2 at level 4, 8,293.0 at level 5, 7,830.3 at level 3), so a sweep finds it easily. With a fee, the optimal policy stops being of this form: at K = 100 it is "order up to 5 when stock <= 2", which does not order at stock 3 or 4, while an order-up-to-5 rule would order at stock 3 and 4 and pay the fee each time. So the best order-up-to rule (level 4, 6,771.2) stays 352.1 tenge below the optimum (7,123.3), however many days it gets. The gap grows with the fee: regret 54.3 at K = 50, 352.1 at K = 100, 983.3 at K = 200, 1,896.2 at K = 300 and 2,864.5 at K = 400.
*Where it stops applying:* whenever the best policy is not of the form "order up to S". A delivery fee is one such case (shown above). It also needs real experience at every level, which is costly when days are expensive.

## 3. What was measured

**Conditions.** Shop as in section 1, with fee K = 0 (the lecture shop) and K = 100 tenge per delivery. Score = mean score in tenge in the endless shop with start stock 5. 10 seeds for the sweep and for Q-learning; 1 run for value iteration. Budgets for the main table: 33,000 environment steps for the sweep, 100,000 days for Q-learning, 0 days for value iteration. In the budget table: 1,000, 3,000, 10,000, 30,000 and 100,000 days. Q-learning step size and ε: [FILL IN: α, ε]. The code and `results.json` in the repository contain all of this, so the runs can be reproduced.

**Main results (10 seeds, mean and sd of the score; regret is the optimum minus the score).**

| Fee K | Route | Score mean | sd | min / max | Regret mean | Days (env steps) |
|---|---|---|---|---|---|---|
| 0 | order-up-to sweep | 8,460.2 | 0.0 | 8,460.2 / 8,460.2 | 0.0 | 33,000 |
| 0 | value iteration | 8,460.2 | 0.0 | 8,460.2 / 8,460.2 | 0.0 | 0 |
| 0 | Q-learning | 8,421.0 | 41.5 | 8,341.5 / 8,460.2 | 39.2 | 100,000 |
| 100 | order-up-to sweep | 6,771.2 | 0.0 | 6,771.2 / 6,771.2 | 352.1 | 33,000 |
| 100 | value iteration | 7,123.3 | 0.0 | 7,123.3 / 7,123.3 | 0.0 | 0 |
| 100 | Q-learning | 7,041.5 | 86.7 | 6,827.3 / 7,123.3 | 81.8 | 100,000 |

**Budget table at K = 100 (Q-learning regret over 10 seeds vs the sweep given the same days).**

| Days | Q-learning mean | sd | max | Sweep mean | Sweep max |
|---|---|---|---|---|---|
| 1,000 | 844.1 | 339.8 | 1,330.3 | 370.9 | 540.3 |
| 3,000 | 330.4 | 286.2 | 905.5 | 370.9 | 540.3 |
| 10,000 | 136.0 | 152.5 | 490.8 | 370.9 | 540.3 |
| 30,000 | 81.1 | 64.5 | 233.2 | 352.1 | 352.1 |
| 100,000 | 81.8 | 86.7 | 296.0 | 352.1 | 352.1 |

Q-learning's mean regret is below the sweep's from 3,000 days on.

**Why K = 100.** The fee table shows that the sweep's regret is 54.3 at K = 50, only a little above the noise of Q-learning at K = 0 (39.2), so the two kinds of policy are barely separable there. At K = 100 the sweep's regret (352.1) is about four times Q-learning's sd (86.7), so the structural gap is clearly visible, while the shop is still close to the lecture shop. At K = 200 to 400 the regret is 983.3 to 2,864.5, so the order-up-to family would look hopeless, and this would say little about the routes in a mildly modified shop. [FILL IN: confirm this is your reasoning.]

**Why regret and not the score.** The optimum score depends on the fee (8,460.2 at K = 0, 7,123.3 at K = 100), so raw scores cannot be compared across shops. Regret measures the loss against the best possible policy in the same shop, and puts both shops on one scale. It also shows directly that the sweep at K = 0 and value iteration are both exactly optimal (regret 0.0).

**Why the same seeds for every route.** The same seeds make the comparison paired: differences between routes are not caused by one route having easier random demand. [FILL IN: confirm that the simulator uses the seed for the demand draws.]

## 4. The choice, and what would reverse it

**Recommendation for a manager who knows the demand table.** Use value iteration. It needs 0 days of experience, runs in 0.07 seconds (0.01 seconds at K = 100), and is optimal at both fees (regret 0.0). Nothing else beats it: Q-learning costs 100,000 days for regret 39.2 (K = 0) and 81.8 (K = 100), and the sweep is 352.1 tenge below the optimum at K = 100 even with 99,000 days.

**Recommendation for a manager who knows only the days that have passed.** This depends on the fee and the number of days.

- With no fee (K = 0), use the order-up-to sweep. It found the optimal level 4 in all 10 runs with 33,000 steps, which beats Q-learning (regret 39.2 after 100,000 days).
- With a fee of about 100 and a budget of at least 30,000 days, use Q-learning. At 30,000 days its mean regret is 81.1 and even the worst of 10 seeds (233.2) is below the sweep's 352.1.
- With a short budget (about 1,000 days), the sweep is better: 370.9 vs 844.1 regret.

**What a day costs.** Each day of experience is a real day of running the shop with a policy that is not yet good. The sweep and Q-learning pay this in lost profit, value iteration does not. This is why the 100,000 days of Q-learning is not free, even though its sd after 30,000 days is no better than after 100,000. If days are costly, 30,000 days is a better stopping point than 100,000 (regret 81.1 vs 81.8).

**What would reverse the recommendation.**

- If the budget falls to about 1,000 to 3,000 days, prefer the sweep: at 3,000 days Q-learning's mean advantage (330.4 vs 370.9) is smaller than its sd (286.2).
- If the fee is near 0, the sweep is already optimal and cheaper than Q-learning.
- If the fee is large (K = 300 or 400, sweep regret 1,896.2 or 2,864.5), the sweep is no longer a reasonable choice, and the learner or value iteration is needed.
- If the table is known but the shop changes (demand shifts), value iteration needs a new table, while Q-learning keeps adapting only if its step size and ε are kept active.
- If the state space were much larger, the cost of value iteration and the tabular Q-learning would both change; neither number would carry over.

## 5. What this comparison cannot settle

- **One shop, two fees.** All results are for one demand distribution and two of the fees (0 and 100). The fee table (K = 0 to 400) only shows the optimum, the best order-up-to rule and the regret; it has no seeds for Q-learning. I cannot say how the ranking behaves in other shops.
- **Only 10 seeds.** The sd of Q-learning (86.7 at K = 100) is estimated from 10 runs, so it is itself uncertain.
- **One learner setting.** I did not vary the step size or ε [FILL IN: α, ε], so I cannot say how much of Q-learning's remaining regret is the algorithm and how much is my settings. The flat regret between 30,000 and 100,000 days (81.1 vs 81.8) suggests a floor set by the settings, but I did not test this.
- **Differences smaller than the spread.** At 3,000 days the Q-learning advantage over the sweep (330.4 vs 370.9, a difference of 40.5) is much smaller than the sd (286.2), so the ranking at that budget is not established. The same holds for Q-learning at 30,000 vs 100,000 days (81.1 vs 81.8). Differences that are larger than the spread: the sweep vs Q-learning at 30,000 and 100,000 days (352.1 vs 81.1 and 81.8), and Q-learning vs the sweep at 1,000 days (844.1 vs 370.9, with an sd of 339.8).
- **Sweep sd of 0.0.** The sweep's sd of 0.0 only means it picked the same level in every run in the main table; at low budgets it did not (mean 370.9, max 540.3), and the way its evaluations were made means it should not be read as "no uncertainty".

**What I would run next.** More seeds (for example 50 to 100) so the sd and the 3,000-day comparison are trustworthy; a grid over α and ε; several shops (different demand distributions) and the fees between 50 and 200 for the learner; and a count of the days at which each route first reaches a given regret, rather than the regret at fixed days.

**Effect on section 4.** The recommendation of value iteration for a manager who knows the table does not depend on any of these limits, because it is exact. The recommendation for a manager without the table is weaker: "Q-learning from about 30,000 days at K = 100" rests on one shop, one learner setting and 10 seeds, and I would treat it as a result to check, not a rule.
