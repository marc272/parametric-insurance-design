# Spec: Tail-risk–optimised portfolio parametric insurance (v2)

Status: draft v0.2 (2026-10-25), updated for the CRC-first plan of 2026-11-05 (MAR-243) and for ADR 0007 (2026-12-25, MAR-476). Lives at `docs/SPEC.md` in this repository since the bootstrap issue (MAR-6).

> **Scope of this file:** the *how* (method, architecture, data contract, standards). Goals, priorities, plan, decisions and status live in **Linear**, starting at the Program hub. Where this file and Linear disagree on any of those, Linear wins and this file gets fixed.
Name (D1, decided 2026-10-25): repository and distribution **`parametric-insurance-design`**. The import package is `parametric_insurance_design`, and the docs convention is `import parametric_insurance_design as pid`. The core CLI is `parametric-insurance-design`. The name is free on PyPI and GitHub as of 2026-10-25.

---

## 1. Purpose

The master's thesis framework (`parametric-insurance-framework`, tagged `thesis-v1`) introduced two ideas:

1. **Tail-risk–optimised payout design**: a weighted CVaR/expected-shortfall objective for the uncovered loss, solved as a linear program (LP).
2. **Portfolio-level calibration**: payout functions calibrated jointly over a portfolio (individual, cluster and integrated scopes), so assets can cover each other.

**Main goal (Marc, 2026-11-05; form and scope revised 2026-12-25).** After a meeting with the RiskThinking team, the program's main goal is a **generic parametric insurance capability in Climate Risk Commons (CRC)**: parametric covers on crc-sdk's `LossRun`, with an exemplary notebook in `crc-docs`, contributed by PRs to RiskThinking's repositories. With it, users:

- create a parametric cover for a hazard and an asset;
- analyse its effectiveness on several metrics (overall coverage, tail coverage, basis risk, …) and under different scenarios;
- compare covers.

It is agnostic about the asset(s), the impact function(s), the scenario(s), the optimisation goal, the payout function type (linear, step, piecewise linear, binary) and its parametrisation, so users can build their own solutions. The scope is "core plus portfolio" (Marc, 2026-12-25), in three steps:

1. **Measure:** state covers and compare them on `LossRun`'s simulated years, also across scenarios.
2. **Design:** optimise covers for a goal and a budget, for one site or jointly for one owner's sites, and test them on other simulated years.
3. **Show:** one showcase notebook, first the general idea of parametric insurance, then the thesis's two ideas.

The thesis's two ideas carry over as features:

- **Tail-risk–optimised payout design:** the weighted CVaR of the uncovered loss is one of the design goals, next to MSE and expected uncovered loss.
- **Portfolio-level (joint) calibration:** covers are designed jointly for one owner's sites, on the owner's total loss. A tail goal on that total is the combination.

The code is built in forks of crc-sdk and crc-docs (D9, §11). Its design is ADR 0007 (MAR-437), and its plan is in §8. It never imports this repository's core: the core is its reference implementation and test oracle, and parity is checked through golden fixtures the core exports (MAR-245). An earlier, larger module, `crc_sdk.parametric` (ADR 0005), is frozen on the crc-sdk fork's branch `parametric`. VELO/CDT assets may later describe a real owner's book (MAR-41); the owner holds a full licence for CRC and VELO/CDT data. No CRC Open data is committed (CC BY-NC).

**Outputs and priorities** (Marc, 2026-11-05):

| Output | Linear project | Status |
|---|---|---|
| Parametric covers in crc-sdk and a showcase notebook in crc-docs, contributed upstream | CRC Contribution | **Main priority** |
| A CLIMADA parametric insurance module and its tutorial, motivated by the thesis, carrying both ideas (the objective and the calibration scope), with no CRC code or data | CLIMADA Contribution | Second priority, "to a lesser degree". Built in the fork `marc272/climada_petals` as `climada_petals.engine.parametric` (ADR 0006, D12; plan in §8). Its issues take a slot when CRC has no ready agent work |
| The core library `parametric-insurance-design` (0.1.0 on main, not on PyPI) | Foundation | Paused. The CRC module's reference implementation and test oracle |
| Website v1 and blog/LinkedIn posts | Website & Blog | Paused |
| Peer-reviewed paper plus preprint | Paper | Paused |

Paused projects get no new dispatches until Marc resumes them. Their open PRs stay as they are, and fixing a red `main` is still allowed.

**The research questions stay with the paper, which is paused: two co-equal stories, and their combination** (owner, 2026-10-31 and 2026-11-01). Each idea is a core story and must stand on its own, not only in combination:

- **RQ1, tail:** when does a tail-optimised (weighted-CVaR) design pay against MSE and E[U] designs?
- **RQ2, portfolio:** when does joint calibration (portfolio or cluster scope) pay against calibrating each asset on its own, under each objective (MSE, E[U], weighted CVaR)? The use case is one risk owner with many sites, who cares about the total shortfall, so sites can cover each other.
- **Combination (RQ1 × RQ2):** the combined design is a weighted-CVaR objective calibrated jointly across one owner's sites. The two ideas can be studied in isolation and in combination, depending on the use case. Each owner situation calls for one view:
  - one site: the tail view;
  - many sites with an average-fit mandate: the portfolio view;
  - many sites with a tail mandate: the combination.

C1 (§6), the paper (§8) and the posts report both stories and their combination, each with its own evidence.

The core is the thesis code reworked into a tested, installable library (Foundation, §7), completed by the **core v1 features** (F-09 to F-12). The paper is the scientific basis. When it resumes, its results feed the website's v2 (robustness explorer, post 3).

### Guiding principles

- **Focus.** The paper is the hardened thesis method plus *one* extension: robust design under uncertainty. Everything else is parked (§9).
- **Publish early, claim carefully.** The publication rule, decided at C1 (owner, 2026-11-01; MAR-29). Every external output (the CRC module's docs and notebook, the CLIMADA module's text, the website, posts, READMEs and docs pages):
  - presents the method and the tool;
  - states the setup of every number shown: portfolio or asset, basis, basis-risk model, pricing and split;
  - uses numbers from out-of-sample runs on the annual basis (F-09, F-10);
  - RQ1 (tail): makes only conditional, mechanism-based statements tied to a stated setup (e.g. "on this asset, under pure pricing, …"). No general claim that tail optimisation outperforms;
  - RQ2 (joint calibration): method only, meaning what joint calibration is and what it optimises. No comparative claim, in either direction;
  - the combination: any statement involving joint calibration follows the RQ2 rule;
  - links no private Linear pages.

  The owner revisits the RQ2 rule after the Florida rerun (MAR-152 item 4).
- **Parity before change.** The new core must reproduce the thesis results before any method changes.
- **Streams never share code with each other.** The CLIMADA stream and the paper build on the core. The CRC module imports nothing from it and is checked against its golden fixtures. The CLIMADA stream has no CRC code or data, and the core holds no paper experiment code.
- **No silent failures.** Solver failures, dropped entities and missing data raise or are reported. They are never skipped quietly.

---

## 2. Streams and projects

| Linear project | Role | Depends on |
|---|---|---|
| **Program hub** | Entry point and ground truth: mission, priorities, scheduling and publication rules, decision index, program status updates | — |
| **CRC Contribution: parametric insurance module** (main priority; renamed from "CRC Showcase" on 2026-11-05) | Parametric covers on `LossRun` in the fork `marc272/crc-sdk` and the showcase notebook in the fork `marc272/crc-docs`, contributed by upstream PRs. Milestone R3 is the current work. Plan in §8, design in ADR 0007 | RiskThinking's review of the upstream PRs (MAR-249, Human) |
| **CLIMADA Contribution** (second priority; started 2026-11-08) | A generic parametric insurance module for CLIMADA, `climada_petals.engine.parametric`, and a detailed tutorial, built in the fork `marc272/climada_petals` and contributed by one upstream PR to `develop`. The module is hazard-agnostic and carries both ideas (the objective and the calibration scope). Milestones K1 to K4. Plan in §8, design in ADR 0006. The prototype in this repository (MAR-168) is frozen after the port (K-14) | The fork (K-10, Human), ADR 0006 (K-02, D12), the parity fixtures from the core (K-13). The maintainers gate only the upstream PR (K-01, ADR 0006 D1) |
| **Foundation** (paused) | New repository, core library, data contract, CLIMADA hazard pipeline, thesis parity, core v1 features (F5), public-ready repository (F6, §7). The core is the CRC module's reference implementation and test oracle | — |
| **Website & Blog** (paused) | v1: explorers and posts 1–2. v2: robustness explorer, post 3, relaunch with the preprint | v1: F-09, F-10, the F6 repository clean-up. v2: Paper |
| **Paper** (paused) | Scientific basis, long track: checkpoint C1, portfolio and scenarios, robust design, manuscript | Core v1 features |

Linear (team MAR), with the issues each project started with (later issues are in Linear):
- *Program hub*: no issues; description plus status updates.
- *CRC Contribution: parametric insurance module*: MAR-41 to MAR-46, MAR-167, MAR-242 to MAR-250. MAR-41 to MAR-46 were the old R-01 to R-05 and were reused on 2026-11-05.
- *CLIMADA Contribution*: MAR-47 to MAR-51.
- *Foundation: core rework*: MAR-5 to MAR-27, MAR-61, MAR-63 to MAR-73.
- *Website & Blog*: MAR-52 to MAR-60, MAR-74.
- *Paper: tail-risk portfolio design*: MAR-28 to MAR-40, MAR-62.

Labels: Human, Gate, Decision, Spike, Research, Chore (plus Linear's Feature). Cross-project dependencies are Linear "blocked by" relations.

**Stream rules** (Program hub, 2026-11-05):

- Ready CRC Contribution issues get worker slots first: review changes on the two upstream PRs, then the notebook. Parked pieces (§8) are not dispatched.
- CLIMADA Contribution issues get a slot only when CRC has no ready agent work.
- Issues in paused projects (Foundation, Website & Blog, Paper) are not dispatched, even in Todo, until Marc resumes a project.
- The CRC module never imports `parametric_insurance_design`. Parity with the core is checked through golden fixtures (MAR-245).
- Nothing new goes into crc-sdk's base install. The solver is an optional extra (ADR 0007).
- The CLIMADA stream stays CRC-free. The CLIMADA module never imports `parametric_insurance_design` or the CLIMADA adapter; parity with the core goes through K-13's fixtures (`parity/climada/`).
- Work in the CRC forks follows `AGENTS.md`, "Working in the CRC forks", together with each fork's own `AGENTS.md`. Work in the CLIMADA fork follows `AGENTS.md`, "Working in the CLIMADA fork", which carries CLIMADA's rules and the merge gate.

---

## 3. Known problems in thesis-v1 that v2 must fix

### 3.1 Code (handled in Foundation)

| # | Problem | v2 response |
|---|---|---|
| C1 | Optimisers live in the notebook as 9 near-duplicate solver methods (3 scopes × 3 objectives, ~1,200 lines) | Combinable building blocks: scope × payout structure × objective × pricing × constraints → one problem builder |
| C2 | Function defaults read notebook globals (`asset_config=experiment_config[...]`) | No global state. Typed config objects are passed explicitly |
| C3 | `_solve` swallows exceptions. Failed runs are skipped with `continue`. The KPI step drops groups with mismatched entity counts | Explicit `SolveResult` with status. Typed errors. Reports of dropped entities |
| C4 | Hard-coded and inconsistent paths (`risk-lab/...`, `_plausi.csv` output ≠ notebook input). Noise bounds 20/70 hard-coded | All paths and parameters come from config. One canonical artefact layout |
| C5 | Wide CSV with column-name conventions. Arrays stored as strings in result CSVs | Versioned Parquet data contract (§5) and a result store |
| C6 | `plotting.py` is 3,500 lines and mixes computation (sweeps re-optimise inside plot functions) | Computation → result store → plotting, as strictly separate layers |
| C7 | No tests, packaging or CI. Two clashing environments (CLIMADA: py3.11/numpy 1.26; analysis: numpy 2.4; CRC needs py≥3.12/pandas≥3) | uv workspace for core, viz and CRC. Separate pixi env for CLIMADA. CI on Python 3.11–3.13 |
| C8 | Config typos (`ATTACHEMENT`, `reshuffel`). `risk_loading` is in the config but unused | Validated config schema (pydantic). Unknown keys are errors |

### 3.2 Method (features in Foundation F5, analysis in the Paper)

| # | Problem | v2 response |
|---|---|---|
| M1 | In-sample evaluation: calibration and KPIs use the same events, and noise copies of a storm would leak across a row-level split | Train/test split by year blocks, with all copies of an event in the same fold. Block-bootstrap CIs (§6.1) |
| M2 | Basis risk is synthetic only: the index is the wind at the asset, the loss is a fixed curve of that same wind, and lognormal noise is the only mismatch | Separate the index from the loss: vulnerability uncertainty plus cat-in-a-circle index. The noise layer stays as a baseline (§6.3) |
| M3 | Probabilities are rescaled after the threshold filter, so the event distribution is conditional. β has no return-period meaning, and the budget is per event | Annual framing: event rates 1/Y, zero-loss years kept implicitly, CVaR over years. The old mode is kept for parity only (§6.2) |
| M4 | Budget = κ·E[L] with no risk/capital load | Pricing component with a cost-of-capital load, still an LP (§6.4) |
| M5 | Cross-coverage assumes a single risk owner, but this is not stated | State the use case as a single owner (corporate/municipal/sovereign) in the paper |

---

## 4. Repository and architecture

New repository (D1). The old repository is tagged `thesis-v1` and archived read-only, and the README links to it.

```
parametric-insurance-design/
├── packages/
│   ├── core/            # parametric-insurance-design: numpy, scipy, pandas, pyarrow, cvxpy, pydantic. NO hazard libraries
│   ├── viz/             # parametric-insurance-design-viz: matplotlib figures, reading the result store and the runs' content-hashed input EventSets; never solving or re-optimising (C6)
│   ├── crc/             # parametric-insurance-design-crc: dormant AGPL adapter skeleton (py>=3.12); the CRC work is in the crc-sdk fork
│   └── climada/         # parametric-insurance-design-climada: tracks → CLIMADA → EventSet (own pixi env, NOT a uv member)
│       └── src/petals_parametric/  # prototype of a climada_petals parametric module (MAR-168); imports none of this repository's packages; frozen after the port to the fork (K-14)
├── examples/            # runnable scripts on the public API (core and viz only), smoke-tested in CI; BSD (ADR 0004 Q6)
├── research/            # paper: configs, run scripts, figure scripts, manuscript
│   └── configs/         # research run configs; climada/ holds the research-only CLIMADA build configs (ADR 0004 Q5)
├── showcase/crc/        # the record of the CRC collaboration scan and meeting brief; the notebook is built in the crc-docs fork
├── site/                # static website, reading exported bundles
├── parity/              # thesis golden data and parity tests
└── docs/                # SPEC.md, ADRs, methodology notes
    ├── concepts/        # the two core ideas and their combination: the tail-risk objective, portfolio calibration and both together (ADR 0004 Q4)
    └── reviews/         # design reviews (ADR 0004 Q4)
```

### 4.1 Environments

- **uv workspace** (core, viz, crc, research tooling). One lockfile. Core supports Python 3.11–3.13, numpy ≥1.26 and pandas ≥2.1 so that the CLIMADA env can import it.
- **pixi env** for `packages/climada`: CLIMADA from conda-forge, with core installed as an editable path dependency. Not in the uv lock, because CLIMADA's numpy pin would clash with CRC's pandas ≥3 requirement.
- Streams talk to each other only through **EventSet Parquet files** (§5). Example: the CLIMADA pipeline writes an EventSet, and the uv-side research code reads it.
- The CRC module lives in the crc-sdk fork, in crc-sdk's own environment. It reaches the core only through golden fixtures (MAR-245), never through an import.

### 4.2 Core modules (`packages/core/src/parametric_insurance_design/`)

The adapter and viz distributions import as `parametric_insurance_design_viz`, `parametric_insurance_design_crc` and `parametric_insurance_design_climada`.

| Module | Responsibility |
|---|---|
| `eventset.py` | `EventSet`: dense index and loss matrices, events, locations, metadata. Parquet I/O. Validation |
| `index.py` | Index definitions: point intensity, value-weighted cluster index. Precomputed custom indices (e.g. cat-in-a-circle from the CLIMADA adapter) |
| `payout.py` | `PayoutStructure` → basis matrix. `StepPayout` (breakpoints, monotone, capped) is implemented. Piecewise-linear is designed for but not built |
| `scopes.py` | `Individual`, `Portfolio`, `Cluster(strategy)`. Map assets to payout entities and set the aggregation level of the objective. `Cluster` calibrates its clusters jointly by default (`joint=True`, the thesis); `Cluster(joint=False)` solves one design problem per cluster (`problem_id` `cluster:C<k>`), which separates the cluster index from joint calibration (MAR-180) |
| `clustering.py` | Port of the thesis feature-plus-Ward clustering, as a pluggable strategy |
| `objectives.py` | `MSE`, `ExpectedUncovered`, `WeightedCVaR(alpha, beta)` (Rockafellar–Uryasev) |
| `pricing.py` | `PurePremium`, `CostOfCapitalLoad(rate, q)`. Std-dev load is optional (SOCP) |
| `problem.py` | Assembles a cvxpy problem from scope × payout × objective × pricing × constraints |
| `solve.py` | Solver policy (Clarabel → HiGHS/SCS fallback), `SolveResult`, typed `SolveError` |
| `workflow.py` | `design()`: builds every problem of a scope and solves each, in one call (`problem.build_problems`, then `solve.solve`; ADR 0004 Q2, ADR 0002 §1 amendment MAR-184) |
| `evaluate.py` | KPIs: VaR/CVaR(U), E[U], RMSE, E[π]/E[L], correlation, exceedance curves on an event or annual basis |
| `riskmeasures.py` | `var_cvar` and the lower quantile of a discrete distribution, shared by `pricing.py` and `evaluate.py` (MAR-143) |
| `bootstrap.py` | Block-bootstrap CIs over years, filling the `kpis.ci_*` columns (MAR-23) |
| `splits.py` | Year-block train/test and k-fold. Copies of an event (noise/vulnerability draws) never cross folds |
| `robust.py` | Scenario-robust (R1) and distributionally robust (R2) wrappers (§6.5) |
| `experiment/` | Subpackage (ADR 0002 §8): `config.py` config schema, `runner.py` run executor and content-hashed caching, `store.py` result store, `sweeps.py` one-factor-at-a-time sweeps, `kfold.py` pooled k-fold out-of-sample KPIs at the portfolio level, computed on demand from the store (MAR-151) |
| `cli.py` | The `parametric-insurance-design` command: `run`, `sweep`, `figures` (MAR-110, MAR-112) and `export-site` (MAR-200). `figures` and `export-site` import viz lazily; the core never depends on it |
| `noise.py` | Thesis noise layer (homo/heteroscedastic lognormal), bit-identical port for parity. The thesis baseline of §6.3, supported. Off the top level: imported by its full name, `parametric_insurance_design.noise` (ADR 0004 Q2, ADR 0002 §10) |
| `interfaces.py` | Shared contract types and ABCs: `Sample`, `Entity`, `ProblemSpec`, `DesignProblem`, `ProblemContext`, `PayoutStructure`, `Scope`, `Objective`, `Pricing`, `Constraint`, `SolveResult` (ADR 0002) |
| `basis.py` | `Basis` (`event_conditional`, `event`, `annual`) and `OutcomeMeasure`, the probability measure over outcomes shared by objectives, pricing and evaluation |
| `errors.py` | Error hierarchy under `ParametricInsuranceDesignError` |
| `records.py` | Typed result-store tables: `runs`, `entities`, `payouts`, `kpis`, `exceedance` |
| `constraints.py` | Extra constraints, e.g. the premium budget |

The contracts between these modules, and which Linear issue owns which file, are fixed in ADR 0002 (`docs/adr/0002-core-interfaces.md`).

### 4.3 Engineering standards

- Type hints throughout. Numpy-style docstrings (CLIMADA convention). ruff (lint + format) and pyright (basic).
- pytest with ≥85 % line coverage in `core`. Tutorial notebooks run in CI (nbmake). Notebooks never hold library logic.
- Determinism: one seeded `np.random.Generator` passed explicitly. Every result records the config hash, package versions and input-data checksum.
- Licences (D3, decided 2026-10-25; see ADR 0001). The licence boundary is the package boundary:

  | Package | Licence | Why |
  |---|---|---|
  | `core`, `viz`, `research/`, `site/` | **BSD-3-Clause** | The scientific Python norm (numpy, scipy, pandas). Permissive for industry reuse, and compatible with GPL/AGPL, so the adapters and the CLIMADA contribution can build on it |
  | `packages/climada` | **GPL-3.0-or-later** | Imports CLIMADA, which is GPLv3 (confirmed on the CLIMADA website) |
  | `packages/crc` | **AGPL-3.0-or-later** | Written to import `crc-sdk` / `crc-framework`, which are AGPL-3.0-or-later on PyPI. Dormant since 2026-11-05: the CRC work is in the crc-sdk fork. Revisit if the owner's CRC agreement grants other terms for the SDK |

  The CRC code isn't in this repository. It is built in the crc-sdk fork and takes crc-sdk's AGPL-3.0-or-later (D3, D9). The notebook's terms are Marc's (2026-11-05).

  Core and viz must never import an adapter, because that would pull copyleft terms into the permissive packages. The CLIMADA contribution itself goes upstream under CLIMADA's GPLv3.
- Data is never committed except small fixtures. Downloads go through scripts with checksums. IRIS/STORM licences are recorded in `docs/data-sources.md`.

---

## 5. Data contract: `EventSet` (schema v1)

Stored as one directory with Parquet tables and `metadata.json`.

| Table | Columns |
|---|---|
| `events` | `event_id` (str), `year` (int, simulation year, 0-based: `year ∈ [0, n_years)`), `rate` (float, annual frequency; default 1/Y), `draw_id` (int, noise/vulnerability draw; 0 if none), `scenario_id` (str) |
| `locations` | `location_id`, `lat`, `lon`, `value`, `name`, free metadata columns |
| `values` | long format: `event_id`, `draw_id`, `location_id`, `index` (float), `loss` (float) |
| `metadata.json` | schema version, hazard source and release, index definition and unit, loss unit/currency, `n_years`, scenario description, provenance (source checksums, producer package and version, created_at), licence |

In memory, an EventSet is a dense `(n_rows, n_locations)` index matrix and loss matrix, plus aligned event metadata. A threshold filter may drop rows only for speed. That is true only for a step payout with `below_attachment="zero"` and a filter at or below the attachment, where a row below the attachment pays nothing whether it is kept or dropped: under the default `"first_bin"`, a kept row below the attachment pays θ_{j,0} and a dropped one pays nothing, so the design and its premium depend on the filter (module docstring of [`payout.py`](../packages/core/src/parametric_insurance_design/payout.py); MAR-170). Rates are **never** rescaled, so dropped rows count as zero-loss mass.

**Draw rows.** When an event is expanded into `n` noise or vulnerability draws (`draw_id` 0 … n−1), each draw row carries `rate / n`, so the draws of one event together keep the event's rate. This is the thesis convention (1/(Y·n) per row when the event rate is 1/Y; confirmed bit-identical in MAR-10), and it makes `rates @ loss` the expected annual loss with no extra normalisation. On the annual basis, outcomes are per (year, `draw_id`): each draw is one simulated version of that year.

Migration: `parity/` holds the thesis `climada_transformed_loss_data.csv`, converted to an EventSet with a recorded checksum.

---

## 6. Method spec

§6.1–6.4 are implemented as **core v1 features** in Foundation (F-09 to F-12) and used by every output. Checkpoint C1 and §6.5 onwards are Paper work.

Notation: events e with rate w_e; years y = 1..Y (notation only: stored years are 0-based, `year ∈ [0, n_years)`, as in IRIS and the thesis; owner-confirmed 2026-10-25, MAR-89); locations i with index x_{e,i} and loss L_{e,i}; payout entities j with index ξ_{e,j}.
Step payout: π_{e,j} = Σ_k θ_{j,k}·1[ξ_{e,j} ∈ B_k], with θ ≥ 0, θ_{j,k} ≤ θ_{j,k+1} and θ_{j,k} ≤ cap_j. Breakpoints are uniform on [attachment, limit] (thesis default).
Scopes:
- individual: one problem per asset;
- portfolio: L_e = Σ_i L_{e,i} and π_e = Σ_j π_{e,j}, solved jointly;
- cluster: entities are clusters with ξ_{e,c} = value-weighted mean index.

### 6.1 Evaluation protocol (M1)
- Default split: the first 70 % of years train (stored years 0 … 0.7Y − 1), the rest test. Option: 5-fold by year blocks. Every draw of an event goes to the same fold.
- Report in-sample and out-of-sample KPIs, and their gap as a function of `n_bins` (overfitting diagnostic).
- CIs: block bootstrap over years (B = 1000 by default) for every reported KPI.
- **Acceptance:** each headline comparison reports out-of-sample KPI values with 90 % CIs.

### 6.2 Annual framing (M3)
- `basis = "annual"` (paper default): U_y = Σ_{e∈y} (L_e − π_e)^+. CVaR_β is taken over years, so β = 0.99 means the mean of the worst 1 % of years. Premium = annual E[π].
- `basis = "event_conditional"`: reproduces the thesis exactly (per-event U, rescaled probabilities). Used for parity only.
- Optional `basis = "event"`: per-event U with unrescaled rates.

### 6.3 Realistic basis risk (M2)
Each scenario combines one index definition with one source of loss truth:
- **Loss truth:** CLIMADA impact with **vulnerability uncertainty**. Sample impact-function parameters (Emanuel `v_half`, and `v_thresh` if needed) from a documented prior, stored as `draw_id`.
- **Index options:**
  - (a) wind at the asset (thesis);
  - (b) **cat-in-a-circle**: maximum Saffir–Simpson category of the track within radius r of the asset, computed from tracks in the CLIMADA adapter;
  - (c) optional: wind at the nearest grid node or a reference point at distance d.
- Baseline: index (a) plus the thesis noise layer (kept for comparison with the thesis).
- **Acceptance:** at least index (b) plus vulnerability uncertainty runs end to end, and the paper shows thesis-noise results next to it.

### 6.4 Loaded pricing (M4)
- Budget: Premium(π) ≤ κ·E[L].
- `PurePremium`: Premium = E[π].
- `CostOfCapitalLoad(r, q)`: Premium = (1−r)·E[π] + r·CVaR_q(π). Convex for r ∈ [0, 1], so it stays an LP. Paper defaults r = 0.06–0.10 and q = 0.99, with both swept.
- **Acceptance:** the headline results are reported under both pure and loaded pricing.

### Checkpoint C1 (go/narrative decision)
Using the core v1 features (§6.1–6.4), answer one question per story (§1):
- **RQ1 (tail):** *does the weighted-CVaR design still lower tail basis risk out of sample, under realistic basis risk and loaded pricing, compared with MSE and E[U] designs, for each scope?*
- **RQ2 (portfolio):** *at the same budget, does joint calibration (portfolio or cluster scope) lower the owner's shortfall out of sample, against individual calibration, under each objective (MSE, E[U], weighted CVaR)?* This is a scope comparison at the same budget, per objective.

The answer:
- fixes the paper's narrative (D4 venue, D6 R2 inclusion);
- decides which general claims the external outputs may make (publication rule, §1).

It does **not** gate the other outputs. The CRC module and notebook, the CLIMADA module, website v1 and posts 1–2 present the method and the tool.

**Outcome** (decided 2026-11-01, MAR-29; `research/checkpoints/C1.md`): the narratives are "when does it pay?" for both stories, "when does tail optimisation pay?" (RQ1) and "when does joint calibration pay?" (RQ2, whose paper claim waits for the Florida rerun, MAR-152 item 4); the combination analysis is MAR-182 (`research/notes/c1-combination.md`).

### 6.5 Robust design under uncertainty (the extension)
Uncertainty is represented as scenario EventSets S_0 (reference) … S_K. Each is one of:
- (i) a second hazard catalogue: none (D7 revisited 2026-10-31, MAR-62: STORM is unavailable). R1 covers vulnerability and climate scenarios only, and hazard-model uncertainty is a stated limitation;
- (ii) a vulnerability parameter draw (§6.3);
- (iii) a climate scenario: CLIMADA's Knutson/Jewson TC climate scaling, 2050, SSP2-4.5 and SSP5-8.5;
- (iv) optional: a bootstrap resample of years.

- **R1 scenario-robust (primary):** min_θ max_k F_k(θ), with the premium priced on S_0. LP via epigraph: t ≥ F_k(θ) for all k, each F_k with its own Rockafellar–Uryasev auxiliaries.
- **R2 distributionally robust (secondary; D6, decided at C1: yes, conditionally: MAR-35 starts with a relevance check):** worst case of the objective over year weights q in an ambiguity ball around the empirical weights (total-variation → LP, χ² → SOCP). Radius ρ is swept.
- **Evaluation:**
  - leave-one-scenario-out: design on S_0, or robustly on the other scenarios, then test on the held-out S_k;
  - **price of robustness**: premium or E[U] cost versus tail basis risk saved under misspecification.
- **Acceptance:**
  - R1 is implemented and tested (with K = 1 it matches the nominal solution);
  - results cover uncertainty sources (ii) and (iii) (no (i): D7 revisited);
  - a price-of-robustness figure exists for each scope.

### 6.6 Portfolio (D2, decided 2026-10-27 after spike P-05)
- **Requirements:**
  - single risk owner;
  - 25–200 assets inside the IRIS North Atlantic domain (US Gulf/East coast, Caribbean, Central America);
  - defensible values, or a documented value proxy.
- **Candidates:**
  - (a) a real company's assets from the **VELO/CDT database**: real coordinates and asset types; values need a proxy; may be anonymised in the paper;
  - (b) CLIMADA LitPop municipal/sovereign portfolio (fully open, which the CLIMADA tutorial needs anyway);
  - (c) Overture candidate locations.
- **Decision (D2, MAR-30, 2026-10-27; note in `research/notes/d2-paper-portfolio.md`):**
  - **Source:** (b) LitPop now; revisit (a) VELO/CDT after MAR-41.
  - **Region and owner:** Florida's 67 counties, with the State of Florida as the single risk owner. Each county's value is the sum of the cells of the pinned CLIMADA data-API file `LitPop_150arcsec_USA` v3 (uuid and MD5 in the note).
  - **Single risk owner:** a government whose loss is the modelled LitPop asset loss in its territory, stated as a documented proxy.
  - **Index for an aggregated unit:** wind at the value-weighted centroid, plus cat-in-a-circle around it. Both are already in §6.3.
  - **Publication constraints:** CC BY 4.0 attribution on every output, no anonymisation, and the derived EventSet recorded as `CC-BY-4.0`.
  - **K-04 tutorial:** reuses the paper portfolio (the same data). Superseded for the CLIMADA tutorial by ADR 0006, D15 (accepted 2026-11-10): Jamaica for tropical cyclones and Luxembourg for windstorm, from CLIMADA's Data API. Florida stays with the paper.
  - **Fallback:** Puerto Rico's 78 municipalities.
- The thesis 9-asset Miami portfolio stays as the illustrative and parity case.

### 6.7 Testing the method
- **Analytical tests:**
  - with fine bins, no noise and a slack budget, the individual MSE solution equals the bin-wise conditional mean loss;
  - budget, monotonicity and cap always hold;
  - with α = 0, weighted-CVaR equals E[U];
  - R1 with K = 1 equals the nominal solution.
- **Parity tests (§7, F-06).**
- Regression tests on paper configs, using small fixtures.

---

## 7. Foundation milestones and acceptance

| ID | Milestone | Acceptance |
|---|---|---|
| F-01 | Repo bootstrap | uv workspace, CI (ruff, pyright, pytest; py3.11–3.13), pre-commit, licence, README, SPEC moved to `docs/` |
| F-02 | EventSet contract | Schema v1, Parquet I/O, validation, thesis CSV migrated with checksum |
| F-03 | Core engine | 3 scopes × 3 objectives from combinable blocks. Pure pricing. `SolveResult`/`SolveError`. Analytical tests pass. Solve-time baseline recorded |
| F-04 | Evaluation | KPIs on event_conditional and annual bases. Exceedance curves. Matches thesis `benchmarking.py` on fixtures |
| F-05 | Experiment runner | Pydantic config, OAT sweeps, content-hashed cache, Parquet result store, CLI `parametric-insurance-design run <config>` |
| F-06 | **Parity gate** | On the thesis event set, noise draws are bit-identical. All objective values and portfolio and asset KPIs match `benchmarking_kpis.csv` within 1e-4 relative (payout vectors compared loosely, because LP optima can be non-unique). Every gap is explained in `parity/REPORT.md` |
| F-07 | CLIMADA adapter | IRIS merge and track → wind → impact pipeline ported. Configurable paths. Writes an EventSet. Pixi env locked. Reproduces the thesis event-loss table |
| F-08 | Viz port | Thesis figure set regenerated from the result store (visual check plus figure-data CSVs) |
| F-09 | Out-of-sample evaluation (§6.1) | Year-block splits without leakage; block-bootstrap 90 % CIs on every KPI |
| F-10 | Annual basis (§6.2) | CVaR over years with return-period meaning; annual premium; parity mode kept |
| F-11 | Loaded pricing (§6.4) | Cost-of-capital load as an LP; r = 0 reduces to pure premium |
| F-12 | Realistic basis-risk inputs (§6.3) | Vulnerability draws (`draw_id`) and the cat-in-a-circle index in the CLIMADA adapter |

**F6, public-ready repository** (Foundation milestone, added 2026-10-31): the design review (MAR-161), the structure decision (D8, MAR-162; ADR 0004), concept docs (MAR-163), READMEs (MAR-164) and examples (MAR-165). The website, the posts and the CLIMADA module link to the repository, so F6 comes before they go out.

---

## 8. Other projects: milestones

**CRC Contribution: parametric insurance module** (the main priority, Marc, 2026-11-05)

The design is ADR 0007 (MAR-437), and this list is the plan. The code is built in the forks (D9, §11), under `AGENTS.md`, "Working in the CRC forks". Status is in Linear.

- **R3, the current work** (container: R-27, MAR-345), built in the crc-sdk fork's `parametric-v1` and contributed as two PRs:
  - **PR A, measure and compare covers** (RiskThinking/crc-sdk#119): the primary ranks and hazard values on `LossRun` (MAR-467), then `evaluate_covers` with the four payout families, pricing and the metrics (MAR-468)
  - **PR B, design covers** (RiskThinking/crc-sdk#120): for MSE, expected uncovered loss or the weighted CVaR (MAR-469), then jointly for one owner's sites (MAR-470). It needs a solver; which one, and where, is a question to RiskThinking (ADR 0007 §11)
  - **The showcase notebook** in crc-docs (MAR-474), after the two SDK PRs. It goes upstream once a crc-sdk release holds the covers
  - The upstream PRs and their review are Marc's (R-20, Human, MAR-249)
- **Parked** (ADR 0007 §9): covers over several hazards (MAR-250), the per-year route, intervals by year, design extras, clusters of sites, and covers on a hazard with a severe lower side. A piece returns only through its own issue, with a user story and a line budget (§10). VELO/CDT assets for a real owner's book stay in the backlog (MAR-41).
- **Done before:** R0, the collaboration scan (MAR-167); R1, the forks, the fork rules, ADR 0005 and the golden fixtures (MAR-242 to MAR-245); R2 and R4, the first module `crc_sdk.parametric` on crc-sdk 0.11 and its extensions. That module is frozen on the fork's branch `parametric`: after crc-sdk's 1.0 rewrite it was too large (MAR-433), and Marc chose a small, new core (MAR-435).

**Paper** (paused; the former P-01 to P-04 are now the Foundation core v1 features F-09 to F-12)

The paper reports both research questions and their combination (§1), each with its own evidence. RQ1 and RQ2 must each be answerable on its own: the portfolio story is not only a setting for the tail story. The combined design (a weighted-CVaR objective calibrated jointly across one owner's sites) is reported against each single-idea design, together with the interaction: does the tail gain depend on the scope, and does the joint gain depend on the objective? Venue (D4) and R2 (D6): §11.

- Positioning: literature review, from day one
- **C1 checkpoint:** the analysis on F-09 to F-12
- P-05 Portfolio spike and build (§6.6)
- P-06 Scenario EventSets (climate scenarios; no second hazard catalogue, D7 revisited, §6.5)
- P-07 Robust design R1, plus R2 (D6, decided at C1: yes, conditionally: MAR-35 starts with a relevance check) (§6.5)
- P-08 Experiments and figures
- P-09 Manuscript, arXiv preprint, Zenodo code release with DOI

Positioning: Steinmann et al. 2023 (CLIMADA parametric framework), Maier & Scherer 2025/2026 (expectile payouts, single risk), arXiv 2409.16599 (diversification).

**CLIMADA Contribution** (second priority, started by Marc on 2026-11-08: a generic parametric insurance module for CLIMADA, `climada_petals.engine.parametric`, and a detailed tutorial, carrying both ideas: the objective and the calibration scope)

The module's design is ADR 0006 (K-02, D12, accepted 2026-11-10), and its §14, the issue map, is the plan; the CLIMADA Contribution project in Linear holds the issues. The module is built in the fork `marc272/climada_petals` (K-10), under `AGENTS.md`, "Working in the CLIMADA fork", which also holds the merge gate (K-11). Its issues take a slot when CRC has no ready agent work.

- **K1, setup and module design:** K-10 the fork and its authorisations (Human, MAR-309) · K-11 the program rules and the merge gate (MAR-310) · K-12 the design facts (MAR-311, `docs/climada/k12-design-facts.md`) · K-02 ADR 0006 (D12, MAR-48) · K-13 the parity fixtures, `parity/climada/` (MAR-312) · K-01 the maintainer discussion (Human, MAR-47), on hold until Marc lifts it. It gates only the upstream PR (ADR 0006, D1)
- **K2, Phase 1: the module.** K-03 (MAR-49) is the container. K-14 the port of the prototype (MAR-313) → K-15 covers and payout families (MAR-314) → K-16 the index and insured units (MAR-315) → K-17 outcomes (MAR-316) → K-18 evaluation and comparison (MAR-317) → K-19 design (MAR-318) → K-20 basis risk (MAR-319), K-21 scenarios (MAR-320) and K-22 `cat_bonds` (MAR-321) → K-23 review readiness (MAR-322). ADR 0006 §14 gives each issue's files and what it starts after
- **K3, Phase 1: the tutorial and the upstream PR.** K-04 the tutorial (MAR-50) → K-05 the PR to `develop` and its review (Human, MAR-51)
- **K4, Phase 2** (continuous; each refined with Marc before it starts): K-30 multi-hazard covers (MAR-323), K-31 cluster scope (MAR-324), K-32 robust design and trajectories (MAR-325), K-33 `unsequa` (MAR-326), K-34 the cover as an adaptation option (MAR-327), K-35 a bridge to cat bonds (MAR-328). ADR 0006 §13 gives their extension points
- The prototype in this repository, `packages/climada/src/petals_parametric` (K-03a to K-03e: MAR-168, MAR-257 to MAR-260), is frozen after K-14. Its isolation rules stay
- Excludes: CRC and VELO code or data, robust-design research code (unless the maintainers ask for it), paper experiments

This plan replaces the list K-01 to K-05 that stood here until 2026-11-08, which planned a thesis-shaped module with step payouts and the maintainer discussion first.

**Website & Blog** (paused)

v1, which needs F-09 and F-10:
- W-01 Export bundle format: `parametric-insurance-design export-site` writes JSON and Arrow IPC slices, JSON for the manifest and small indexes and uncompressed Arrow IPC for the tables (Quarto OJS reads both; Parquet is not a documented OJS format). The manifest gives each file's size and SHA-256, the setup of every number and the bundle rules (infinities, NaN, size budget). Site skeleton in Quarto, deployed to GitHub Pages (D5, ADR 0003). Where the deployed bundle comes from: ADR 0003, "Where bundles come from in CI" (MAR-208: the Site workflow solves and exports `site/configs/explorer.yaml` itself)
- W-02 Explorers from precomputed grids:
  - α/β → payout shape and exceedance curves;
  - portfolio cross-coverage map.
- W-03 Posts:
  - (1) why tail-optimised payouts: conceptual, can go out any time;
  - (2) the asset the optimiser drops (portfolio cover), with the cross-coverage explorer.
- W-04 Launch website v1

v2, after the paper:
- Robustness explorer (nominal vs. robust under scenarios)
- Post 3: designing for a climate you can't pin down
- W-05 Website v2 relaunch with the preprint and paper results

---

## 9. Out of scope (parked backlog)

- Piecewise-linear and data-driven breakpoints (the architecture supports them; no implementation).
- Per-asset fairness constraints ("price of fairness").
- New clustering methods (tail dependence, MILP joint assignment). The thesis clustering is only ported.
- Multi-hazard parametric covers in the core and the paper. In the CRC work they are parked too (MAR-250, §8).
- Live in-browser solver on the website.
- Wasserstein DRO over the index/loss support (non-convex with step payouts).

---

## 10. Risks

| Risk | Mitigation |
|---|---|
| Tail advantage disappears out of sample or under loaded pricing | C1 checkpoint. A negative or nuanced result is still publishable ("when does tail-optimisation pay?") |
| Joint-calibration advantage disappears out of sample (RQ2) | The in-sample joint gain may not carry over out of sample (C1 §6b), so the Florida rerun (MAR-152 item 4, MAR-202) is the real test. Neither the joint designs (MAR-100) nor the individual designs (MAR-198) are unique, so Florida's contrasts are read with their ranges across optimal designs (MAR-203). A conditions-based result ("when does joint calibration pay?", C1 §8) is still publishable. External outputs follow the RQ2 rule (§1), which the owner revisits after the Florida rerun |
| Parity can't be reached exactly (degenerate LPs, solver versions) | Compare objective values and KPIs rather than payout vectors. Document the gaps |
| CLIMADA maintainers decline the module or ask for big changes | Talk to them early (K-01, on hold until Marc lifts it; the build doesn't wait, ADR 0006 D1, so an answer can change a built section). The paper and core don't depend on acceptance |
| VELO/CDT assets lack values, or publishing them is sensitive | Value proxy plus anonymisation. LitPop fallback |
| Environment clash (CLIMADA vs. CRC) | Separate envs. Parquet contract as the only interface |
| Scope creep | §9 is binding. New ideas go to the backlog unless C1 calls for them |
| Early outputs claim more than the evidence supports | Publication rule (§1, decided at C1): method and tool, setup stated; RQ1 only conditional, mechanism-based statements; RQ2 and anything involving joint calibration method only. The human approves every publication |
| Linear and the files drift apart | Linear is the source of truth for the what, when and status. The session start and end protocols (Program hub, `docs/ORCHESTRATION.md`) keep it current |

---

## 11. Decisions

Each decision's status and outcome is recorded on its **Linear issue**, which is canonical. Final technical outcomes also get an ADR.

| ID | Decision | Linear issue |
|---|---|---|
| D1 | Repository and package name: `parametric-insurance-design` (decided; ADR 0001) | MAR-5 |
| D2 | Paper portfolio source: CLIMADA LitPop (revisit VELO/CDT after MAR-41), Florida's 67 counties with the State of Florida as the single risk owner (a documented proxy); county values from the pinned `LitPop_150arcsec_USA` v3; CC BY 4.0 attribution, no anonymisation; fallback Puerto Rico's 78 municipalities (decided 2026-10-27; §6.6; note in `research/notes/d2-paper-portfolio.md`) | MAR-30 |
| D3 | Licences: BSD-3-Clause core/viz, GPL-3.0-or-later CLIMADA adapter, AGPL-3.0-or-later CRC adapter (decided; ADR 0001, §4.3). The CRC module takes crc-sdk's AGPL-3.0-or-later | MAR-5 |
| D4 | Target venue: *Natural Hazards and Earth System Sciences* (NHESS) (decided 2026-11-01 at checkpoint C1) | MAR-29 (C1) |
| D5 | Website stack: Quarto + OJS on GitHub Pages (decided 2026-10-25; ADR 0003) | MAR-52 |
| D6 | Include R2 (distributionally robust) in the paper: yes, conditionally (decided 2026-11-01 at checkpoint C1). MAR-35 starts with a short relevance check. If R2 doesn't add value or isn't tractable, the fallback is a short appendix or leaving it out, and the owner is told before that choice is made | MAR-29 (C1); MAR-35 |
| D7 | Second hazard catalogue: none (revisited 2026-10-31, because STORM is unavailable; R1 covers vulnerability and climate scenarios only, and hazard-model uncertainty is a stated limitation; §6.5). First decided 2026-10-25 as STORM, present climate v4, North Atlantic, CC0 (note in `research/notes/d7-second-hazard-catalogue.md`) | MAR-62 |
| D8 | Repository structure for external presentation: as recommended for all seven questions (decided 2026-11-01; ADR 0004). The agent files stay at the root, signposted in the README (1A); the stories' components and `pid.design` at the top level, `robust` and `noise` off it (2B + 2D); flat modules (3A); a docs index, `docs/concepts/` and `docs/reviews/`, with quartodoc in the Quarto site (4A + R1); the radius configs move to `research/configs/climada/`, the STORM configs are removed and the loader kept (5b); `examples/` at the root, smoke-tested in CI (6A); 0.1.0 for core and viz, a root CHANGELOG at release time, PyPI at website v1, published by the owner (7a, P1) | MAR-162 |
| D9 | CRC contribution home and build location (decided 2026-11-05 by Marc): the module goes in crc-sdk, as `crc_sdk.parametric`, with the notebook in crc-docs. Both are built in marc272 forks (`marc272/crc-sdk` and `marc272/crc-docs`, integration branch `parametric`), with agent pushes and orchestrator merges into `parametric` allowed. Each phase ends in an upstream PR, which is Marc's (MAR-249). Everything else is paused. This repository holds the reference implementation and test oracle (the core, and golden fixtures for the module, MAR-245), the design record (ADR 0005), the CLIMADA prototype and the paused tracks. *Since 2026-12-25 (ADR 0007):* covers on crc-sdk's `LossRun` instead of the module `crc_sdk.parametric`, integration branch `parametric-v1` in crc-sdk, and two upstream PRs instead of one per phase | MAR-242 |
| D10 | CRC module design (decided 2026-11-06 by Marc): ADR 0005 for `crc_sdk.parametric`, prepared by agents, accepted with all eleven recommendations of its "Decisions for the owner". *Replaced on 2026-12-25 by ADR 0007 (MAR-437) for all work that goes upstream;* ADR 0005 stays as the record of the frozen module | MAR-244 |
| D11 | CRC calibration data route (decided 2026-11-06 by Marc; recorded on MAR-249 and MAR-271): curves first. The first release leads with CRC's fitted hazard curves, Monte Carlo of simulated years from each asset's curve, through `ParametricPlan.for_evaluation(request)`, and `PortfolioEvaluation.asset_curves()` is built in the fork and proposed upstream. Per-year series (ERA5, CMIP6 and NEX-GDDP-CMIP6, stations) are the second step. ADR 0005, Amendment 1; Amendment 2 (D-25.1) carries them in the Phase 1 upstream PR as the secondary route. *Replaced on 2026-12-25 by ADR 0007:* the covers read `LossRun`'s simulated years, and per-year series are parked | MAR-275 |
| D12 | CLIMADA module design (decided 2026-11-10 by Marc): ADR 0006 for `climada_petals.engine.parametric`, accepted with all 18 recommendations and the items beyond them. Among them: the build doesn't wait for the maintainers (K-01 gates only the upstream PR); no new package (scipy's HiGHS for the LPs, `SLSQP` for MSE); `develop` of both repositories, declaring `climada>=6.1`; several exposures, joint calibration and scenarios in Phase 1. Built in the fork `marc272/climada_petals` (K-10), under `AGENTS.md`, "Working in the CLIMADA fork" | MAR-48 |

---

## 12. Delivery workflow (orchestrated agents)

The build is delegated to worker agents coordinated by an orchestrator agent, with the owner making all decisions.

- **Linear is the ground truth** for goals, priorities, plan, decisions and status. Every agent starts at the Program hub: its description and its latest status update. Before ending a session, the agent leaves Linear true.
- **Entry point:** the repo's [`CLAUDE.md`](../CLAUDE.md), which loads `AGENTS.md` and points the orchestrator to the runbook. The workspace `CLAUDE.md` outside the repo was the entry point until the repo existed; it now points here.
- **Scheduling across streams** (Program hub, 2026-11-05; details in the runbook):
  - CRC Contribution first, in milestone order R1 → R4;
  - CLIMADA Contribution only when CRC has no ready agent work;
  - no dispatches from the paused projects (Foundation, Website & Blog, Paper).
- **Four repositories:** this one, the forks `marc272/crc-sdk` and `marc272/crc-docs` (D9), and the fork `marc272/climada_petals` (K-10). Workers in the forks branch from `parametric` and open PRs into it; the orchestrator merges them. Agents never act on RiskThinking's or CLIMADA-project's repositories.

- **Worker agreement:** [`AGENTS.md`](../AGENTS.md). Covers sources of truth, one issue = one PR, file ownership, the rules for working in the CRC forks and in the CLIMADA fork (with its merge gate), definition of done, escalation, and what agents never do.
- **Orchestrator runbook:** [`docs/ORCHESTRATION.md`](ORCHESTRATION.md). Covers status semantics (Todo = all blockers Done), the dispatch/review/merge loop across the four repositories, WIP limits, gates, the human queue and the plan.
- Both were drafted in the workspace's `repo-seed/` folder and live in this repository since the bootstrap (MAR-6), together with `CLAUDE.md` (`@AGENTS.md`).
- Linear labels:
  - **Human:** never completed by agents; only its "Agent may prepare" part may be delegated;
  - **Gate:** human sign-off unblocks downstream work;
  - **Decision:** a D1–D10 item, always also Human.
- **Contract-first:** MAR-61 fixes the core interfaces and a module ownership map (ADR 0002) before parallel implementation starts.
- Issues with sub-issues (MAR-17, MAR-18, MAR-19) are containers and are never dispatched themselves.
