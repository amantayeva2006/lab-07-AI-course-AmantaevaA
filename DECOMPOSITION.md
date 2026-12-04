# DECOMPOSITION — the task in named parts, before any code
# Decomposition

## 1. The subproblems

| # | Subproblem | What it does |
|---|---|---|
| S1 | **Shop** | The Lecture 11.1 shop plus the `order_fixed_cost` delivery fee: daily ordering, prices in tenge, random demand, transitions. Provides the table `P` and rewards `R` (for planning) and a one-day simulator (for sampling and sweeping). |
| S2 | **Scoring rule** | `score_policy`: the exact expected discounted return of a policy in an endless shop (γ = 0.95, starting stock 5), i.e. `exact_value` with `horizon=None`. No simulation noise. Regret (optimum minus a route's score, in tenge) is derived from it. |
| S3 | **Order-up-to sweep** | For each level S, simulates the shop, picks the best level it tried and returns the rule "top up to S". Spends simulated days (at least 2,200). |
| S4 | **Value iteration** | I write the backup: from a value vector `V` it builds the one-step lookahead `Q(s, a)`. The supplied driver repeats it until `V` settles. The greedy policy is read from `Q`. Uses no days, but needs `P` and `R`. Tested by `check_bellman_backup`. |
| S5 | **Q-learning** | I write `epsilon_greedy` (action choice) and `q_update` (one-day update). The supplied driver runs the days, with step size `alpha / (1 + n/50)` starting at 0.5 and ε = 0.2. Never sees the model. Tested by `check_q_learning`. |
| S6 | **Side-by-side on the lecture shop** | All three routes under S2, on the same ten seeds for the routes that use randomness. Table: score, regret, sd/min/max across seeds, env steps, backups, sec/run. |
| S7 | **Change one condition** | The condition is the delivery fee. 4a: across a range of fees, how far the best order-up-to rule is from the optimum. 4b: I choose a fee K > 0 and run all three routes. 4c: Q-learning and the sweep get the same budget of days (1,000 to 100,000); how does the answer depend on it? |
| S8 | **Recording results** | The last cell writes the numbers to `results.json` and lists anything missing. |
| S9 | **Written choice** | `JUSTIFICATION.md`: recommend one route, using the numbers from S6-S7, computing principles, what each route needs in practice (a model? days?), and the limits of the conclusion. |

**Overlaps and gaps.** Each role lives in exactly one place. The shop's rules are only in S1. A policy is *produced* only in S3, S4 and S5. A policy is *scored* only in S2. S6 and S7 only run and compare, S8 only records, S9 only interprets. A reader can check completeness by tracing the parts of the task:

| Part of the task | Subproblem |
|---|---|
| "three ways to find a policy" | S3, S4, S5 (input from S1) |
| "under one scoring rule" | S2 |
| "change one condition of the shop" | S7 |
| "defend a choice in writing" | S9 |
| "every number from my own notebook" | S6, S7, S8 |

Nothing appears twice as long as no route computes its own score and no route changes the shop itself.

**A smaller set?** S6 and S7 could merge (both "run and compare"), and so could S1 and S2. I kept them apart. S2 is separate from S1 because the score must not depend on how a route obtained its policy, and it is the same for any fee. S6 is separate from S7 because S6 fixes the baseline that S7 compares against; without it a shift caused by the fee cannot be told apart from seed noise.

## 2. Inputs, outputs and data flow

`nS` = number of stock states, `nA` = number of order sizes. Types and shapes: check against the notebook.

| Sub. | Input | Output |
|---|---|---|
| S1 | shop parameters including `order_fixed_cost` (float, tenge), γ | `P` float `(nS, nA, nS)`, `R` float `(nS, nA)`; one-day function `(s, a, rng) → (s', r)` |
| S2 | policy `π` int `(nS,)`; shop from S1 | scalar score (float, tenge) |
| S3 | simulator from S1; grid of levels S; day budget; seed | best S, policy `(nS,)`, days used |
| S4 | `V` float `(nS,)`; `P`, `R`, γ | `Q` float `(nS, nA)` from the backup; after the driver: `V*`, policy `(nS,)`, number of backups |
| S5 | `Q`, state, ε, `rng` → action (int); `Q`, `(s, a, r, s')`, α, γ → updated `Q` | after the driver: `Q (nS, nA)`, policy `(nS,)`, days and backups used |
| S6 | policies from S3-S5; ten seeds; S2 | table: score, regret, sd/min/max, env steps, backups, sec/run |
| S7 | fee K, range of day budgets; S3-S6 | tables 4a, 4b, 4c: regret by fee and by budget |
| S8 | all numbers from S6, S7 | `results.json` and a list of what is missing |
| S9 | `results.json`, tables | text of `JUSTIFICATION.md` §1-5 |

**Data flow.**

1. S1 builds the shop. `P` and `R` go to S4 and S2; the simulator goes to S3 and S5.
2. S3, S4, S5 each produce a policy.
3. The policies go to S2 to get scores; regret is computed against the optimum from S4.
4. S6 assembles the table on the lecture shop (the baseline).
5. S7 changes the fee in S1, repeats steps 2-4 (4a, 4b) and varies the day budget (4c).
6. S8 writes everything to `results.json`; S9 writes the conclusion using only those numbers.

**Implementable from the description alone?** S4 can be written from `V`, `P`, `R`, γ and is tested on three small cases (`check_bellman_backup`). S5 can be written from the two equations in the notebook and is tested by `check_q_learning`. By contract Q-learning never sees `P` or `R`.

**Bad input or unusable results.**

- **Backup (S4):** a result of the wrong shape, or a `Q` containing NaN, fails the check. A driver that has not settled is not presented as the optimum.
- **Q-learning (S5):** with a small budget some `(s, a)` pairs are never visited. This is reported, not hidden: the policy at unvisited pairs is arbitrary.
- **Sweep (S3):** with fewer than 2,200 days it does not run (the README's minimum) rather than silently truncating.
- **Disallowed policy:** any action outside the allowed order sizes in any state is rejected before S2. One rule for all three routes.
- **Scoring (S2):** a policy of the wrong shape is not scored.
- **Fee (S7):** K ≤ 0 is rejected for 4b (the task requires K > 0).

## 3. Constraints, assumptions and the reason for the split

**Constraints.**

- **All routes:** the same shop, γ = 0.95, the same scoring rule S2, the same ten seeds, starting stock 5.
- **S3:** order-up-to rules only, a narrow policy class. A gap to the optimum when there is a fee is expected and is the subject of 4a.
- **S4:** may use `P` and `R`; uses no days.
- **S5:** sampled days only; never `P` or `R`. `alpha`, `alpha_half_life` and `epsilon` may be changed, but any change must be stated in the write-up.
- **S6, S7:** compare by regret only (a percentage of a negative number is meaningless). A difference smaller than the spread across seeds is not yet a finding.
- **S9:** every number must be one my own notebook printed, with the fee, number of seeds and number of days stated.

**Assumptions and where each matters.**

| Assumption | Where it matters |
|---|---|
| The shop is synthetic and the simulator reproduces it faithfully | S3, S5, S9 (a real day costs a day; 100,000 days is about 274 years) |
| The endless-shop criterion with γ = 0.95 is the right objective | S2, S4 (S4's optimum is exact only under this criterion) |
| The table `P`, `R` is available and correct | S4, S2, S9 (a real manager may not have such a table) |
| Ten seeds are enough to estimate the spread | S6, S7 |
| Default Q-learning settings (α = 0.5, ε = 0.2) are acceptable | S5, S7 (the README shows a constant α does worse and regret can grow with days) |
| One chosen fee K stands for "the condition" | S7, S9 |

**Why this split.** I split by role (shop, scoring, producing a policy, comparing, changing the condition, recording, concluding). Each part has one function and one point of checking, and the three routes differ exactly in what they need as input. This matches the structure of the notebook.

**Rejected alternative:** splitting along the notebook's parts (Part 1, 2a, 2b, 3, 4, 5), for example merging the scoring rule into the first route because it is first printed in Part 1. I rejected it because the scoring rule would then look like a property of the sweep when it is shared by all three routes. The line between "produce" and "score" would blur, and it would be harder to check that the routes were scored identically.

**The assumption that would hurt most if wrong:** that the simulator (and the table `P`, `R`) describes the real shop correctly. If it does not, S4's optimum is optimal for a shop that does not exist, and the comparison with Q-learning, which learns from experience, loses its meaning. It would decide whether recommending a route that needs a model is possible at all.
