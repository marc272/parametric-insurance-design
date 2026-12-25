# ADR 0007: Parametric covers on crc-sdk's `LossRun`

- Status: **Accepted** (2026-12-25). The owner, Marc Prinzing, approved this second draft as written, and with it the recommended answers A1 to A5 of §11 (recorded on MAR-437).
- Amended: 2026-12-25 (MAR-472), by Marc. The work goes upstream as two PRs, not four (§8), and the solver question to RiskThinking is which solver and where, not whether one is allowed (§6, §11).
- Amended: 2026-12-25 (MAR-473), as built in marc272/crc-sdk#89 and #90. MSE needs no solver package (§2, §6, §11). Joint designs without a unique optimum are checked on objective and premium only (§7). The keys of a joint design (§3), the actual sizes (§8) and the solve times ("Not verified") are added. No decision changes.
- Date: 2026-11-25; rewritten on 2026-12-25 for crc-sdk 1.3.0. The first draft (`beda208`) was written against 1.0.1, before `LossRun` was released.
- Decision issue: MAR-437 (R-27a), which starts MAR-345. It records Marc's answers on MAR-435 (2026-11-25) and his choice of scope, "core plus portfolio" (2026-12-25).
- Read at these commits:
  - crc-sdk 1.3.0, `51632d2` (tag `v1.3.0`). Every crc-sdk citation is `path:line` there;
  - crc-framework 1.3.0, `ef3c64b` (tag `v1.3.0`), cited with the prefix `fw:`;
  - the 0.11 module: the fork's `parametric` at `c830db5`.
- Throwaway prototypes were run against the released 1.3.0 packages on made-up data (§5). None of their code is kept.
- Supersedes nothing. ADR 0005 stays the frozen record of the 0.11 module (§10).

## Decisions at a glance

| # | Decision | Section |
|---|---|---|
| 1 | The module reads the result of crc-sdk's `LossRun`. It draws no hazard, simulates no loss and has no basis-risk model of its own | §2 |
| 2 | Two methods on `LossResult`, `evaluate_covers` and `design_covers`, and 9 new public names, against 15 in the first draft | §3 |
| 3 | A cover pays on the hazard value at its site in each simulated year, read at `LossRun`'s primary rank | §4 |
| 4 | The three goals (MSE, expected uncovered loss, weighted CVaR), for each site alone or jointly for all sites of one owner | §6 |
| 5 | Held-out numbers come from a second `LossRun` with another seed | §6 |
| 6 | Two PRs upstream, built as four in the fork, about 3,750 source lines, against about 6,350 for the first draft's core and portfolio stage | §8 |
| 7 | Everything else stays parked on the fork's `parametric` branch | §9 |

## 1. Context

**Marc's decisions.**

- **The home** (MAR-435, Q1): inside crc-sdk, contributed by PRs as RiskThinking/crc-sdk#41 was. HiGHS (`highspy`) is an optional extra (Q5). `ParametricPlan`, `setup_text` and the metadata document are not ported (Q4).
- **The size** (Q2, Q7): a small core of about 3,500 source lines and at most 15 public names, in PRs of at most about 1,500 lines, and a rule against growing again (§10).
- **The scope** (2026-12-25): evaluate and compare stated covers, design them, and design them jointly for a portfolio, with one showcase notebook. The per-year route, intervals, design extras and a portfolio under several hazards are parked.

**What RiskThinking wrote on #41.** On 2026-12-16 they suggested rebuilding the parametric layer on `LossRun`: the index from the shared primary ranks, and `SecondaryUncertainty` for basis risk. They called exposing `include_ranks` on `LossRun` "a natural first step".

**What 1.3.0 changes.** The first draft drew its own hazard values and losses, because `LossRun` was an unmerged branch. It is now released, and does most of that work:

| Need | In 1.3.0 |
|---|---|
| Yearly losses for a book of sites, with deductible, limit and share | `LossRun`, `PolicyColumns` (`crc_sdk/_loss.py:78`; `crc_sdk/_loss_inputs.py:52`) |
| Dependence between sites | `AnnualLossSpec`: a peak correlation that decays with distance (fw: `python/crc_framework/_insurance.py:205`) |
| Noise between hazard and loss (basis risk) | `SecondaryUncertainty.beta` and `.lognormal` (fw: `_insurance.py:101`). The lognormal form is 0.11's `ImpactNoise` |
| The same years across scenarios and periods | the primary ranks depend on the seed, not on the hazard curves or the noise |
| The rank behind each year's hazard | `include_ranks` (fw: `_insurance.py:648`; fw: `docs/python.md:386`). `LossRun` doesn't pass it on yet |

## 2. The home and the form

**In crc-sdk, as private modules with flat names.** `"root_imports_only": true` still rules out a public submodule on `main` (`crc_sdk/contracts/api/public-api.json:5393`). An unmerged branch of theirs, `feat/pievc`, declares one, so RiskThinking may prefer that (question 1).

**The covers read a `LossResult`, not an evaluation.** `LossResult` already has `summary()` and `compare()`, which work on its yearly losses in memory (`crc_sdk/_loss_artifact.py:533, 548`). Evaluating and designing covers are two more methods of that kind. This removes a second recipe, its execution, `explain`, `validate`, the runtime and the failure rows: `LossRun` has done them all by then. The first draft gave them, with an artifact, about 1,600 lines.

**Where it is built.** In `marc272/crc-sdk`, on a new branch `parametric-v1` cut from `v1.3.0`. Issue branches are cut from it. `parametric` (0.11) stays as it is. Marc opens the two upstream PRs of §8 (MAR-249).

| File | Holds |
|---|---|
| `_loss.py`, `_loss_inputs.py`, `_loss_artifact.py` | theirs; PR 1 adds the ranks and the hazard values |
| `_parametric_cover.py` | the declarations of §3 |
| `_parametric_payouts.py` | the four payout families: payouts, the basis matrix, the constraints on the amounts |
| `_parametric_metrics.py` | the premium and the metrics |
| `_parametric_result.py` | `evaluate_covers`, `ParametricResult` |
| `_parametric_design.py`, `_parametric_solver.py` | `design_covers`, the grid, the LP through HiGHS behind the extra, and the QP in numpy |

## 3. The public surface: 9 names

Types from crc-framework are written `cf.`.

**PR 1, on `LossRun`.** Two arguments and two properties, no new name:

- `LossRun(..., include_ranks: bool = False, hazard_completion: cf.TailCompletion | None = None)`
- `LossResult.primary_ranks` and `LossResult.hazard_values`: `Mapping[str, NDArray[float64]] | None`, by asset ID, one value per simulated year.

**The names.**

| # | Name | Signature | PR |
|---|---|---|---|
| 1 | `PayoutKind` | enum: `LINEAR`, `STEP`, `PIECEWISE_LINEAR`, `BINARY` | 2 |
| 2 | `ParametricCover` | `(kind, *, thresholds, amounts, monotone=True)`; `id`, `payout(hazard)`, `to_json()`, `from_json(text)` | 2 |
| 3 | `Pricing` | `Pricing.pure()`, `Pricing.cost_of_capital(*, rate, level)` | 2 |
| 4 | `ParametricResult` | `table: pa.Table`, `covers`, `pricing`, `losses: LossRunMetadata` | 2 |
| 5 | `FreeTerm` | `(*, lower=0.0, upper=None, grid=None)` | 3 |
| 6 | `Objective` | `Objective.mse()`, `.expected_uncovered()`, `.weighted_cvar(*, alpha, beta)` | 3 |
| 7 | `Budget` | `Budget.ratio(value)`, `Budget.amount(value)` | 3 |
| 8 | `ParametricDesign` | `covers`, `premium`, `objective`, `objective_value`, `unidentified`, `unique`, `solver`, `losses: LossRunMetadata` | 3 |
| 9 | `DesignScope` | enum: `INDIVIDUAL`, `JOINT` | 4 |

**The two methods on `LossResult`:**

- `evaluate_covers(covers, *, pricing=None, levels=(0.9, 0.95, 0.99), return_periods=(2, 5, 10, 25, 50, 100, 250)) -> ParametricResult`. `covers` maps a label of the user's choice to one of:
  - a `ParametricCover`, which every site gets;
  - a mapping from asset ID to `ParametricCover`;
  - a `ParametricDesign`.
- `design_covers(template, objective, *, pricing=None, budget=None, limit=None, scope=DesignScope.INDIVIDUAL, max_grid_points=10_000) -> ParametricDesign`. The template is a cover, or one cover per site, with `FreeTerm`s. `scope` arrives with PR 4. In a joint design, `objective_value` and `unique` have the single key `None`, for the owner's total, and `premium` has it next to the asset IDs. `limit` caps the payout of each site's cover, not the total.

A user's three steps:

```python
run = LossRun(
    evaluation,
    damage_response="damage",
    peril="flood",
    policy=policy,
    spec=AnnualLossSpec(seed=1),
    include_components=True,
    include_ranks=True,
)
losses = run.read()
design = losses.design_covers(
    template,
    Objective.weighted_cvar(alpha=0.5, beta=0.95),
    budget=Budget.ratio(0.5),
    scope=DesignScope.JOINT,
)
result = held_out.evaluate_covers({"current": stated, "designed": design})
```

Here `held_out` is the same run read with another seed (§6).

- **Terms.** Thresholds are in the hazard's unit and amounts in the run's currency, read per family as in ADR 0005 §3.
- **The table is long:** `cover`, `asset_id` (null for the owner's total), `sample`, `metric`, `level`, `value`. `sample` is `"design"` when the run has the seed the cover was designed on, and `"test"` otherwise; it is null for a stated cover.
- **Scenarios and periods.** A `LossRun` covers one series. A comparison across scenarios evaluates the same covers on one run per scenario, with one `spec`, so the simulated years are paired. Each result carries its run's metadata.
- **Errors.** `TypeError` and `ValueError` for misuse, among them a result without ranks or components, and one read back from disk. `ValidationError`, with a diagnostic code, for an infeasible or unbounded design. A missing extra raises an `ImportError` that names it.

## 4. The index: the hazard at `LossRun`'s ranks

`LossRun` gives each site a damage curve over non-exceedance ranks and draws one rank per site and year. The evaluation's rows hold the hazard value next to the damage at every knot, and `LossRun` already reads it (`crc_sdk/_loss_inputs.py:227, 315`) but doesn't return it. PR 1 builds the hazard curve from those values and reads it at the same ranks. So a site's index and its loss come from the same event.

- **Between the knots** both curves are interpolated linearly in rank. Where the damage function bends, the two interpolations differ slightly, so a small gap between index and loss remains even without noise (§5).
- **Beyond the last knot** the hazard needs a stated endpoint, as the damage does. `hazard_completion` gives it in the hazard's unit. It is required when the knots don't run from 0 to 1, and has no default, as `tail_completion` has none (`crc_sdk/_loss_inputs.py:187`).
- **The loss is what `LossRun` returns**, after deductible, limit and share. A cover for the owner's full loss needs a policy without them. The docs page says so.
- **One peril.** With several perils, `LossResult.components` holds losses per peril and not per site, so `include_ranks` is refused there.
- **In memory only.** The saved format `annual-loss` 1.0 has no field for ranks. PR 1 doesn't change it (question 4).

## 5. What the prototypes showed

Run on 2026-12-25 with crc-sdk 1.3.0 and crc-framework 1.3.0, on invented flood depths and book values. The numbers check the mechanics. They are not results.

| Question | Observation |
|---|---|
| Do rank, hazard and loss line up? | Yes. With a linear damage function and no noise, the loss rebuilt from the index equals `LossRun`'s loss at both sites, to 1e-10 on values of 400,000 and 800,000 |
| Are the ranks stable? | Yes. They are identical under another noise model and another noise stream, and differ with the seed |
| Is our noise model theirs? | Yes. `lognormal(0.3)` has factor mean 1.000 and log standard deviation 0.299 on 200,000 draws, the parameters of 0.11's `ImpactNoise` |
| How much gap does the grid leave? | With a bent damage function and no noise, at most 0.7 % of the insured value within the grid |
| How far must the probability grid reach? | Well beyond the tail level of interest. Without noise, CVaR at 0.99 was 0.77 or 0.56, depending on the stated endpoint, against 0.66 when the knots stopped at 0.99. It was 0.67 or 0.66 with knots to 0.999 |
| How much does CVaR move with the seed? | At 20,000 years, by 1.2 % at 0.95 and 1.7 % at 0.99 (standard deviation over 30 seeds) |
| Can the spec express the dependence we need? | Yes. Peak correlation 0 gives independent sites; 1 with a very long decay length gives identical ranks, to 9e-6. No dependence class of our own is needed |
| Is joint design fast enough? | Yes. The LP for 20 sites, 80 free amounts and 20,000 years took 6 s for expected uncovered loss and 14 s for weighted CVaR |
| Can a hazard whose severe side is low be run (drought)? | **No.** `LossRun` rejects it with `loss_damage_curve`, because damage must not fall as the rank rises |
| Can an index point with no insured value join the book? | Yes, so a cover on a gauge away from the site would need little new code later |

## 6. The numerics

Plain functions on numpy arrays. Every simulated year has the same weight.

| Part | What the module does | Carried over from ADR 0005 |
|---|---|---|
| Payouts | four families on one index; nothing paid below the first threshold; amounts ≥ 0; `monotone` | §3, for a severe upper side |
| Premium | the expected payout, or that plus a cost-of-capital load | §5.2's first two bullets; §6 |
| Metrics | expected loss, payout and uncovered loss; premium; coverage ratio; payout-to-loss ratio; tail coverage; false-negative and false-positive rates; RMSE; correlation; VaR, CVaR and return levels of loss, uncovered loss, net loss and payout | §6 |
| Design | a grid over free thresholds; at each point an LP for the amounts (expected uncovered loss, weighted CVaR) or a small QP (MSE); every constraint checked again in numpy | §5.1 to §5.4, without the refinement and the ranges |
| Joint design | one objective, premium and budget on the owner's total over all sites; each site keeps its own cover; thresholds are fixed and amounts free | Amendment 3's `Joint()` |

- **VaR and CVaR** come from `cf.Distribution.empirical`. `cf.summarize_annual_losses` doesn't fit the net loss, because it refuses negative values.
- **Held-out numbers** need no split. The user reads a second `LossRun` with another seed and evaluates the design on it. A design keeps the premium it was designed with. Numbers shown outside come from such a run (publication rule).
- **Budgets.** Under `INDIVIDUAL`, `Budget.ratio` applies to each site and `Budget.amount` needs a single site. Under `JOINT` both apply to the total.
- **A joint design may not be unique.** Several splits of the same total payout can be equally good. `unidentified` and `unique` report what is known, and the docs page says so.
- **The premium of one site** under a joint cost-of-capital price is null: that load belongs to the total.
- **MSE under a cost-of-capital budget is refused.** It needs a separate cutting-plane solver for one combination of options.

**Where the numerics live.** crc-sdk's rule puts numerical algorithms in crc-framework (`docs/development.md:61`). Simulation, noise, dependence, VaR and CVaR are there already. Payouts, metrics and design would be about 2,100 lines in crc-sdk. crc-framework has no solver, and moving the design there would mean a Rust HiGHS binding.

**The solver: which one, and where** (Marc, 2026-12-25). Designing a cover for the expected uncovered loss or the weighted CVaR needs one, for an LP. The proposal is HiGHS through `highspy`, as an optional extra of crc-sdk: it is MIT-licensed and adds nothing to the base install. Marc asks RiskThinking whether they prefer another solver, or crc-framework as its home (question 2). He decided to build PR 3 with it before their answer, and to move the solver if they prefer another place.

**MSE needs no solver package** (as built, MAR-469). Its QP is small, with one variable per amount. HiGHS's QP solver can cycle or report a false "unbounded" on such problems (ADR 0005 §5.5), so a finite active-set method in numpy solves it, in about 100 lines.

## 7. Tests and parity

- **Offline and synthetic**, under crc-sdk's `pytest`, `mypy` (strict) and `ruff`. Test lines at most the source's, per PR. Tests check values, types and codes, never message texts.
- **Golden fixtures** (MAR-245, `parity/crc/`). 62 of the 100 cases apply, and all their draws have equal weight:

  | PR | Cases | Left out |
  |---|---|---|
  | 2 | 14 of 20 evaluations | 4 with a severe lower side, 2 with metric thresholds |
  | 3 | 34 of 40 one-asset designs, 12 of them MSE | 5 MSE under cost of capital, 1 with a severe lower side |
  | 4 | 14 of 16 joint designs | 2 MSE under cost of capital |

  The 24 cluster cases wait for clusters (§9). The 10 joint cases without a unique optimum are checked on objective and premium. Their amounts and metrics depend on which of the equally good splits a solver returns (MAR-470; this record first asked for their metrics too).
- **Their size:** 644,755 bytes minified for the 62 cases, 366,376 for the 43 CC0-1.0 cases alone. The others carry CC-BY-4.0 with attribution.
- **PR 1** tests that index and loss line up, that ranks don't change with the noise, and that results without `include_ranks` stay as they are.

## 8. The budget and the PRs

**Two PRs go upstream** (Marc, 2026-12-25):

| Upstream PR | Content | Built in the fork as | Needs a solver |
|---|---|---|---|
| A | measure and compare covers | PRs 1 and 2 | no |
| B | design covers, for one site or jointly | PRs 3 and 4 | yes (question 2) |

A doesn't wait for B or for question 2. Elsewhere in this record, "PR 1" to "PR 4" are the four PRs into the fork's `parametric-v1`. They keep their scopes and budgets, and each is reviewed on its own:

| PR | Content | Names | Source lines | What a user can then do |
|---|---|--:|--:|---|
| 1 | Ranks and hazard values on `LossRun` | 0 | 300 | read the hazard behind every simulated loss |
| 2 | Stated covers: `evaluate_covers`, pricing, metrics | 4 | 1,450 | analyse covers and compare them, also across scenarios |
| 3 | `design_covers` for the three goals; the extra `crc-sdk[parametric]` | 4 | 1,600 | design a cover for each site and test it on held-out years |
| 4 | Joint design for a portfolio | 1 | 400 | design covers for the owner's total loss |
| | **Total** | **9** | **3,750** | |

- **Actuals,** in added source lines: PR 1 116, PR 2 527, PR 3 960 and PR 4 188 (marc272/crc-sdk#87 to #90). So A has 643 and B 1,148, and MSE stayed in PR 3.
- **Against Q7:** B was budgeted at 2,000 lines, over the 1,500 agreed per PR, and came in under them. If RiskThinking finds it too large, it splits into PRs 3 and 4 again (question 3).
- **How the lines were estimated,** docstrings included:

  | File | Lines | 0.11's core lines for the same job |
  |---|--:|--:|
  | changes to `_loss*.py` | 300 | none |
  | `_parametric_cover.py` | 550 (150 of them in PR 3) | 1,321, basis risk included |
  | `_parametric_payouts.py` | 350 | 888 |
  | `_parametric_metrics.py` | 300 | 693 |
  | `_parametric_result.py` | 400 | 1,353 |
  | `_parametric_design.py` | 850 | 1,934 |
  | `_parametric_solver.py` | 600 | 1,079, cutting planes included |
  | joint design, in the two files above | 400 | about 690, clusters left out |

- **PR 3 is the risk.** It is 100 lines over the cap, and the design and solver estimates are tight. If it overruns by more than 10 %, MSE moves to a PR of its own.
- **Against Q2:** the core alone is 3,350 lines, within the 3,500 agreed. The portfolio adds 400.
- **Each PR** also carries its contract entries, its rows in `docs/api-reference.md` and its part of one docs page, `docs/parametric.md`, of at most 300 lines.
- **Then the notebook:** one in crc-docs, on the released version, replacing the four open drafts (marc272/crc-docs#3 to #6). It shows a cover stated, designed and tested for one site, then a joint design as a method.

## 9. What stays parked

Everything below stays on the fork's `parametric` branch. Nothing is deleted, and a piece returns only through its own issue with a user story and a line budget. The first draft's budgets for the later stages no longer hold.

| Parked | Why now |
|---|---|
| Per-year route, intervals by year, design extras, portfolio under several hazards | Marc's scope, 2026-12-25 |
| Clusters of sites sharing one cover | a third scope with its own index and 24 fixtures. Individual and joint design cover the portfolio story |
| Covers on a hazard with a severe lower side (drought) | `LossRun` can't run them (§5; question 5) |
| A cover on a gauge or cell away from the site | the simulator allows it. The first candidate to return |
| A saved format for parametric results | the table is Arrow, covers have `to_json()`, and a `LossRun` is reproducible from its recipe and seed |
| MSE under a cost-of-capital budget; ranges of the optimum; the refinement | rare options that cost much solver code |

**Dropped with this record:** `ParametricPlan`, `setup_text`, the payout registry, user-defined payout and objective classes, 0.11's own sampling, basis-risk and dependence models, and its exception classes.

## 10. The rule against growing again, and ADR 0005

- Every module issue states its user story and its line budget for source and tests. The PR body reports both against the actuals.
- A rare-path finding is a documented limit, unless it gives a wrong number, a run that doesn't return, or refuses a setup a story needs.
- A PR more than 10 % over its budget, or a tenth public name, goes to Marc with the number and the reason.
- ADR 0005 stays frozen as the record of the 0.11 module. This record cites its sections and never amends it.

## 11. Open questions

**For RiskThinking** (Marc asks them, on #41 or at their office hours). Only question 2 can hold a PR up, and only upstream PR B.

| # | Question | If the answer differs from this record |
|---|---|---|
| 1 | Methods on `LossResult` with flat names, or an optional submodule such as `crc_sdk.parametric`? | the names move; the code stays |
| 2 | Which solver, and where? Proposed: HiGHS through `highspy`, as an optional extra of crc-sdk, with the design numerics there | another solver: `_parametric_solver.py` changes. In crc-framework: PRs 3 and 4 move there or wait. PRs 1 and 2 need no solver |
| 3 | Which PR size can they review, and how much fixture data do they want? | B splits into PRs 3 and 4; fewer fixtures |
| 4 | Should a saved loss run store its ranks? | a change to `annual-loss`, as a PR of its own |
| 5 | Is a severe lower side planned for `LossRun`? | drought covers become possible |
| 6 | Close #41 once upstream PR A is open and linked from it? | #41 stays open |

**For Marc.** He approved the recommended answers with this record, on 2026-12-25. Two upstream PRs instead of four came later that day (§8):

| # | Question | Approved |
|---|---|---|
| A1 | Read `LossResult` through two methods, with 9 names and four PRs of about 3,750 lines? | Yes |
| A2 | Leave clusters out of the portfolio step? | Yes. They can follow as one more scope |
| A3 | Leave out a saved format for parametric results? | Yes |
| A4 | Refuse MSE under a cost-of-capital budget? | Yes |
| A5 | Allow PR 3 about 1,600 lines, with MSE split off if it overruns? | Yes |

## Not verified

- The solve times are from made-up data on one Mac. At 20,000 years, a design at stated thresholds takes up to about 3 s for one site, and 2 to 38 s for 20 sites jointly. MSE takes under 0.1 s. A grid over free thresholds solves one LP per point, so a fine grid can take minutes.
- Real CRC Open curves were not used, so the grid observations hold for the invented curve only.
