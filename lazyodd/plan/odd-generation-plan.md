# ODD Generation Plan for Modern Wage Dynamics Model

## Instructions for the Drafting Agent

You are an ODD technical writer. Execute this plan to produce a complete ODD+2 protocol document. Read these reference files before starting:
- `/home/asuworks/work/repos/github.com/asuworks/lazyodd/skills/plan/odd-protocol-ref.md` — ODD+2 protocol structure
- `/home/asuworks/work/repos/github.com/asuworks/lazyodd/skills/plan/odd-guidance-ref.md` — element guidance and checklists

Then read all source materials listed below and follow the section-by-section instructions. The ODD must begin with: **"The model description follows the ODD (Overview, Design concepts, Details) protocol for describing individual- and agent-based models (Grimm et al. 2006), as updated by Grimm et al. (2020)."**

## Context

- Model name: Modern Wage Dynamics Model
- Authors: J M Applegate (Arizona State University)
- Version: 1.0.0
- Date: June 2022 (Summer School: "Mathematics of Complex Social Systems", Zuse Institute, Berlin)
- Model complexity: Moderate (3 entity types, ~10 submodels)
- ODD format: Strict ODD+2
- Input quality: Code + comprehensive documentation
- DOI: 10.25937/0psn-7a52

## Source Materials

Read these files before drafting:

| File | Contains |
|------|----------|
| `code/main.py` | Main simulation loop — initialization, 12-step time loop, data collection. **Authoritative for process scheduling.** |
| `code/firm_functions.py` | Firm submodels: production, optimal hours, wage/price update, eta update, profit, inventory |
| `code/household_functions.py` | Household submodels: effort, tribute hours, hours determination, consumption planning, utility, EITC, ledger |
| `code/market_functions.py` | Market clearing: labour aggregation (aggregate_effort), sugar allocation (sell_sugar) |
| `code/initialisation_functions.py` | Entity creation: firm (create_firm), households (create_households), neural net (initialise_eta) |
| `code/series_params.py` | **Authoritative parameter values.** All defaults and experiment configuration. |
| `code/errata.txt` | Known errata: H_W copy issue; sigma missing from ODD policy equations |
| `docs/ModernWageDynamicsODDv1.0.0.md` | Existing ODD v1.0.0 — equations, tables, figures, narrative. Use for prose style and equation numbering reference, but prefer code for parameter values. |

### Source Priority

When code and documentation disagree, **the code is authoritative**. Known discrepancies:
1. Parameter values in ODD tables are garbled by PDF extraction (e.g., ODD shows pct ~ 0.1, code has pct = 0.01; ODD shows S_N ~ 26,000, code has S_N = 1200). Use code values.
2. Reservation wage: ODD eq. 23 gives static omega_r = 2*upsilon/H_max, but code (`main.py:110`) computes dynamic omega_r = upsilon/H - tau/H. Use the code version and note the discrepancy.
3. Erratum: ODD equations for S_i with policy options should include sigma in both cases (errata.txt).

## Terminology

| Term | Use This | NOT This | Definition |
|------|----------|----------|------------|
| sugar | sugar | goods, products, output | The single aggregate consumption good in the model |
| firm | firm | company, producer, employer | The single aggregate entity representing all economic production |
| household | household | agent, worker, consumer, individual | An individual agent that provides labour and consumes sugar |
| omega (ω) | omega, ω | wage rate, w, W | The hourly wage set by the firm |
| p | p | price level, P | The price of one unit of sugar set by the firm |
| effort (e) | effort, e | productivity, efficiency | The proportion of a work hour dedicated to effortful production, value in [0, 1] |
| effective effort (N) | effective effort, N | total labour, aggregate effort | Aggregate sum of e_i * H_W_i across all households |
| tribute hours (H_N) | tribute hours, H_N | required hours, subsistence hours | Hours a household must work to afford necessary consumption S_N |
| reservation wage (omega_r) | reservation wage, omega_r | minimum acceptable wage | Wage below which a household will not supply discretionary hours |
| eta (η) | eta, η | neural network, NN, the model | The firm's neural network for predicting aggregate effort from wage |
| e_hat (ê) | e_hat, ê | predicted effort, expected effort | The firm's expected aggregate household effort, output of eta |
| disutility of effort (d) | disutility of effort, d | cost of effort, effort aversion | Household-specific parameter governing the effort-wage relationship |
| S_N | S_N | subsistence, minimum consumption | The necessary base level of sugar consumption for household survival |
| H_max | H_max | maximum hours, total hours | Maximum available household hours per time step (month) |
| mu (μ) | mu, μ | memory, window size | The firm's memory length for updating eta's training set |
| pct | pct | adjustment rate, step size | The percentage by which the firm adjusts wage or price each step |
| EITC (τ) | EITC, tau, τ | tax credit, subsidy | Earned Income Tax Credit — a tripartite income-dependent transfer |
| upsilon (υ) | upsilon, υ | unemployment insurance, UI | Monthly unemployment benefit payment |
| sigma (σ) | sigma, σ | UBI, basic income | Universal income supplement |
| omega_min | omega_min | minimum wage, wage floor | The firm's minimum allowable wage |
| monetary holdings (m) | monetary holdings, m | savings, wealth, cash | Household's accumulated net monetary position (can be negative = debt) |

## Knowledge Base

### Element 1: Purpose and Patterns

**Findings:**
The model's purpose is to explore the general behaviour of an economy with coupled production and allocation systems, directly addressing the opposing dynamics of higher wages suppressing labour hours but increasing demand for goods produced by that labour. It also explores effects of four policy interventions: minimum wage (omega_min), earned income tax credits (EITC/tau), unemployment benefits (upsilon), and universal income supplement (sigma). The higher-level purpose type is theoretical exploration/explanation. The model employs a variant of efficiency wage theory where worker effort is a function of the wage received, and production is based on effective effort rather than worker hours. The households have independent and dynamic effort-wage response functions, and the firm has incomplete information regarding the aggregate effort response and demand, attempting to learn these relationships over time. `{DOC_STATED}` [source: docs/ModernWageDynamicsODDv1.0.0.md, Section 0.1]

Patterns are not specified by the author. The ODD does not identify observable regularities (empirical or theoretical) that the model should reproduce, nor does it report patterns the model failed to reproduce. `{DOC_STATED}` [source: confirmed absent from all documentation]

**Instructions:**
- Write a clear, specific purpose statement covering the coupled production-allocation exploration and the policy experiments.
- State the higher-level purpose as "theoretical exploration and explanation."
- For patterns: write a brief statement that patterns for evaluating model suitability were not specified as part of this version of the model.
- Do not invent patterns. Accurately reflect the author's omission.

---

### Element 2: Entities, State Variables, and Scales

**Findings:**

**Entity types** `{CODE_VERIFIED}` + `{DOC_STATED}`:
1. **Firm** (single aggregate entity) — represents all economic production. Not an individual firm but an aggregate abstraction.
2. **Households** (n individual agents, default n=100) — provide labour to the firm, consume sugar. Each has heterogeneous parameters (d, alpha, beta).
3. **Market** (clearing mechanism, not an agent) — mediates labour and goods exchange via proportional rationing.

**Firm state variables** `{CODE_VERIFIED}` [source: initialisation_functions.py:17-28]:
- omega (ω): wage, monetary units per hour
- p: price of sugar, monetary units per sugar unit
- I: sugar inventory, sugar units (tracked but unused in production)
- pi (π): profit from current step, monetary units
- total_pi: cumulative profit, monetary units
- e_hat (ê): expected aggregate effort, dimensionless [0,1]
- H_D: hours demanded, hours
- S_P: planned sugar production, sugar units
- S_S: sugar supplied (produced), sugar units
- perceived_effort: firm's observation of actual effort, dimensionless
- eta (η): MLPRegressor neural network (not a simple variable)
- omega_memory: array of length mu, past wage observations
- effort_memory: array of length mu, past effort observations

**Household state variables (per agent, stored as arrays indexed by household number)** `{CODE_VERIFIED}` [source: initialisation_functions.py:30-48]:
- d_i: disutility of effort, dimensionless, d > 1
- alpha_i (α): leisure utility exponent, dimensionless [0,1]
- beta_i (β): consumption utility exponent, = 1 - alpha_i
- e_i: effort, dimensionless [e_min, 1]
- H_N_i: tribute hours, hours [0, H_max]
- H_i: hours supplied, hours
- omega_r_i: reservation wage, monetary units per hour
- H_W_i: hours actually worked, hours
- m_i: monetary holdings, monetary units (can be negative)
- S_i: sugar demanded, sugar units
- S_C_i: sugar consumed, sugar units
- income_i: wage income for this step, monetary units
- tau_i (τ): EITC payment, monetary units
- U_i: utility, dimensionless
- expenditure_i: sugar expenditure, monetary units

**Market/aggregate variables** `{CODE_VERIFIED}` [source: main.py:76, 126-128, 145-146]:
- N: aggregate effective effort = sum(e_i * H_W_i)
- H_S: aggregate hours supplied = sum(H_i)
- H_M: hours exchanged = min(H_D, H_S)
- S_D: aggregate sugar demand = sum(S_i)
- S_M: sugar exchanged = min(S_S, S_D)

**Parameters (fixed per simulation run)** `{CODE_VERIFIED}` [source: series_params.py:12-80]:

| Parameter | Symbol | Default | Units | Description |
|-----------|--------|---------|-------|-------------|
| n | n | 100 | count | Number of households |
| omega_0 | ω₀ | 10 | monetary/hour | Initial wage |
| omega_max | ωₘₐₓ | 200 | monetary/hour | Maximum wage for eta initialization |
| H_max | Hₘₐₓ | 400 | hours/month | Maximum available household hours per step |
| A | A | 3 | (sugar units)/(effort units)^γ | Production function coefficient |
| gamma | γ | 1.2 | dimensionless | Production function exponent (increasing returns) |
| mu | μ | 20 | count | Firm memory length for eta updates |
| pct | pct | 0.01 | dimensionless | Percentage change for wage/price adjustments |
| e_min | eₘᵢₙ | 0.2 | dimensionless | Minimum household effort |
| d_max | dₘₐₓ | 5 | dimensionless | Maximum disutility of effort |
| S_N | Sₙ | 1200 | sugar units/month | Necessary base household consumption |
| p_0 | p₀ | 1 | monetary/sugar unit | Initial price |
| omega_min | ωₘᵢₙ | 0 | monetary/hour | Minimum wage (policy parameter) |
| upsilon | υ | 0 | monetary/month | Unemployment benefit (policy parameter) |
| sigma | σ | 0 | monetary/month | Universal income supplement (policy parameter) |
| EITC | EITC | 0 | flag (0 or 1) | Whether EITC policy is active |
| c1 | c₁ | 500 | monetary/month | EITC max benefit |
| c2 | c₂ | 1250 | monetary/month | EITC phase-in end |
| c3 | c₃ | 2500 | monetary/month | EITC plateau end |
| c4 | c₄ | 4583 | monetary/month | EITC phase-out end |
| t_max | tₘₐₓ | 1200 | steps | Number of simulation time steps |
| reps | — | 12 | count | Repetitions per parameter set |
| seed | — | None | — | RNG seed (None = random) |

**Temporal scale:** Each time step represents one month. Default run: 1200 steps (100 years). `{DOC_STATED}` [source: docs/ModernWageDynamicsODDv1.0.0.md, Section 0.5]

**Spatial scale:** None. The model is non-spatial. `{CODE_VERIFIED}`

**Instructions:**
- Present three entity types with descriptions.
- State that all household values are stored as vectors indexed by household number.
- Present parameters in a table with symbol, default value, units, and description.
- Present state variables in a separate table with symbol, units, and description.
- State temporal and spatial scales explicitly.
- Note that the market is a clearing mechanism, not an agent.

---

### Element 3: Process Overview and Scheduling

**Findings:**

Each time step represents one month. Within each step, the following 12 processes execute in strict sequential order `{CODE_VERIFIED}` [source: main.py:96-183]:

1. **Firm determines hours demanded** — `optimal_hours(S_D, A, gamma, e_hat, S_N, n)`: Plans production target S_P = max(S_D, S_N*n), then H_D = (S_P/A)^(1/γ) / ê.
2. **Households determine effort and hours supplied** — Sequential loop over households in consecutive index order (i = 0, 1, ..., n-1). Each calculates: tribute hours H_N, reservation wage omega_r, effort e, and hours supplied H.
3. **Market conducts labour exchange** — Aggregates H_S = sum(H). Sets H_M = min(H_D, H_S). Determines H_W per household (proportional rationing if H_S > H_D). Computes N = sum(e_i * H_W_i).
4. **Firm produces sugar** — S_S = A * N^γ.
5. **Households plan sugar consumption** — Sequential loop. Each calculates: income, EITC tau (if active), and sugar demanded S.
6. **Market conducts sugar exchange** — S_D = sum(S). S_M = min(S_S, S_D). Determines S_C per household (proportional rationing if S_S < S_D).
7. **Firm calculates profit** — π = p * S_M - ω * H_M.
8. **Households calculate utility** — U = (H_max - H_W)^α * max(0, S_C - S_N)^β.
9. **Households update ledgers** — Sequential loop. Updates monetary holdings m.
10. **Firm adjusts inventory** — I += max(0, S_S - S_M).
11. **Firm updates eta** — Observes effort, adds to training set, refits neural net.
12. **Firm adjusts wage or price** — Heuristic rules based on supply/demand and profit.

**Scheduling notes** `{CODE_VERIFIED}` + `{DOC_STATED}`:
- Household operations within each process are independent — one household's outcome does not affect another within the same step. Aggregate market outcomes affect all households across steps.
- Household iteration order is fixed (consecutive index), not randomized.
- All 12 processes execute every time step. There are no conditional or periodic processes.
- The outer loop structure runs multiple parameter sets, each with multiple repetitions.

**Instructions:**
- Present the 12-step process as a numbered list.
- Include the pseudocode from the ODD showing the nested loop structure (parameter sets → repetitions → time steps → processes).
- State scheduling notes about independence, iteration order, and unconditional execution.

---

### Element 4: Design Concepts

#### 4.1 Basic principles

**Findings** `{DOC_STATED}` [source: docs/ModernWageDynamicsODDv1.0.0.md, Sections 0.1, 0.2.1, 0.2.2]:
The model draws on three theoretical foundations:
1. **Efficiency wage theory** — Worker effort depends on the wage received, creating a direct link between compensation and productivity. This is a core model mechanism: the firm cannot simply buy hours of labour; it must also incentivize effort through the wage.
2. **Cobb-Douglas utility** — Households have a utility function trading off leisure (H_max - H_N - H_O) and discretionary sugar consumption (S_O), with exponents alpha and beta that sum to 1.
3. **Solow-style production function** — Output Y = A(eH)^γ is solely a function of effective labour, with A combining total factor productivity and capital contribution.

An agent-based approach was chosen because: (a) household heterogeneity (individual d, alpha, beta values creating diverse effort responses and labour supply curves) cannot be captured in a representative-agent model; (b) the firm has bounded rationality — incomplete information about aggregate effort response and demand, which it must learn through a neural network.

**Instructions:** Write this section describing the three theoretical foundations and the rationale for ABM.

#### 4.2 Emergence

**Findings** `{INFERRED}` [source: docs/ModernWageDynamicsODDv1.0.0.md, Section 0.1]:
Aggregate wage dynamics, price levels, production quantities, and employment levels emerge from individual household decisions and firm learning heuristics. The key emergent dynamic is the opposing tension: higher wages suppress labour hours (via utility maximization for leisure) but increase consumption demand and effort. The explicit distinction between emergent and imposed results is not specified by the author.

**Instructions:** Describe what emerges and what is imposed (wage and price are imposed by the firm; aggregate outcomes emerge from household responses and market clearing). Note that the author did not explicitly specify this distinction.

#### 4.3 Adaptation

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: firm_functions.py:34-61; household_functions.py:14-54]:
Both entity types adapt each step:
- **Households** adjust effort (eq. 3), hours supplied (eqs. 8/10/13), and sugar consumption (eq. 16) based on current wage, price, monetary holdings, and policy transfers. These are reactive decisions using current-step information only.
- **Firm** adapts wage and price via heuristic rules (conditioned on profit sign and supply/demand balance) and updates its effort expectations by retraining the neural network eta with new observations. The wage/price adjustment is a fixed percentage (pct) in one direction per step.

**Instructions:** Describe both household and firm adaptation, distinguishing reactive (household) from learning-based (firm).

#### 4.4 Objectives

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: household_functions.py:56-57; docs/ModernWageDynamicsODDv1.0.0.md, Section 0.2.7]:
- **Households** maximize a Cobb-Douglas utility function: U = (H_max - H_W)^α * max(0, S_C - S_N)^β. This is an explicit optimization solved analytically (eqs. 7, 12).
- **Firm** does not maximize profit. Its implicit objective is to match sugar supply to demand. Profit serves only as a heuristic signal to determine whether to adjust wage or price, and in which direction.

**Instructions:** Describe both objectives, clarifying that the firm's is implicit and heuristic, not an optimization.

#### 4.5 Learning

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: initialisation_functions.py:53-82; firm_functions.py:55-61; docs/ModernWageDynamicsODDv1.0.0.md, Sections 0.2.7, 0.8]:
- **Firm** learns the aggregate effort-wage relationship via a neural network eta (MLPRegressor, 1 input node, 2 hidden nodes with logistic activation, 1 output node with logistic activation, lbfgs solver, warm_start=True). After each step, the firm observes perceived effort e_obs = min(1, (S_S/A)^(1/γ) / H_M) and adds (ω, e_obs) to a sliding memory window of size mu. The neural net is refitted with the updated training set. Wages are scaled to [0,1] using MinMaxScaler before input to eta.
- **Households** do not learn. Their effort response functions (governed by fixed d_i) and utility parameters (alpha, beta) are constant throughout a simulation run.

**Instructions:** Describe the neural network architecture, training procedure, memory management, and what is learned. Explicitly state households do not learn.

#### 4.6 Prediction

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: firm_functions.py:52; main.py:145]:
- **Firm** makes two predictions: (1) Expected aggregate effort ê = min(eta(ω), 1), used to determine hours demanded; (2) Expected sugar demand = last observed S_D (naive prediction, no model).
- **Households** do not make predictions about future conditions.

**Instructions:** Describe both firm predictions, noting the contrast between the learned (neural net) effort prediction and the naive demand prediction.

#### 4.7 Sensing

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: main.py:108-112, 145-146]:
- **Households** sense the current wage ω and price p (set globally by the firm), and know their own state variables (m, tau, sigma, d, alpha, beta, omega_r). Information is perfect — no sensing errors, costs, or delays.
- **Firm** senses aggregate market outcomes: S_M (sugar exchanged), H_M (hours exchanged), S_S (sugar produced), S_D (aggregate sugar demand). The firm cannot observe individual household effort, hours, or demand. All sensing is perfect.

**Instructions:** Describe what each entity senses, emphasizing the asymmetry (firm sees aggregates, households see globals). Note perfect sensing assumption.

#### 4.8 Interaction

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: market_functions.py:14-26]:
All interactions are indirect, mediated through two market mechanisms:
1. **Labour market** — Households supply hours H_i; firm demands hours H_D; market clears at H_M = min(H_D, H_S) with proportional rationing of worked hours when supply exceeds demand.
2. **Goods market** — Firm supplies sugar S_S; households demand sugar S_i; market clears at S_M = min(S_S, S_D) with proportional rationing when demand exceeds supply.

Households never interact with each other. All interactions are global.

**Instructions:** Describe both market mechanisms and the rationing rules. State that there is no direct household-household interaction.

#### 4.9 Stochasticity

**Findings** `{CODE_VERIFIED}` [source: initialisation_functions.py:31, 33, 77-78]:
Stochastic elements:
1. d_i ~ Uniform(1, d_max) — household disutility of effort
2. alpha_i ~ Uniform(0, 1) — household leisure utility exponent (beta_i = 1 - alpha_i)
3. Random household selection for eta initialization (idx = rng.integers(0, n))
4. Random subset of size mu drawn from initial training data for eta memory

All stochasticity occurs at initialization. No stochastic processes operate during the simulation steps. An optional RNG seed allows reproducible runs.

Rationale for stochasticity: not specified by the author. `{INFERRED}`: Stochastic initialization creates household heterogeneity, which is essential to the ABM approach — without it, all households would be identical and the model would reduce to a representative-agent model.

**Instructions:** List all stochastic elements with their distributions. State that stochasticity is initialization-only. Note the inferred rationale.

#### 4.10 Collectives

**Findings** `{CODE_VERIFIED}`:
Not applicable. Agents do not form groups or collectives with their own behaviours or state variables. All households are independent; the firm is a single entity.

**Instructions:** Write a single sentence stating this concept does not apply.

#### 4.11 Observation

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: main.py:45-46, 188-197; docs/ModernWageDynamicsODDv1.0.0.md, Section 0.7]:
The model records per-household, per-step values for 50 variables to a pandas DataFrame, saved as CSV. Recorded variables include: set, run, step, all parameters (n, omega_max, H_max, A, gamma, mu, pct, e_min, EITC, upsilon, omega_min, sigma, S_N, d_max, omega_0, p_0), all firm state variables (I, pi, total_pi, omega, p, e_hat, H_D, S_S, S_P, perceived_effort), all household state variables (household index, d, omega_r, alpha, beta, e, H_N, H, H_W, m, S, S_C, income, tau, U, expenditure), and aggregate variables (N, H_S, H_M, S_D, S_M).

Neural net state (omega values and predicted effort) is saved separately per step.

Analysis metrics and criteria for evaluating model performance against patterns are not specified by the author.

**Instructions:** Describe the output data structure, listing the variable categories. Note that analysis protocols are not specified.

---

### Element 5: Initialization

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: initialisation_functions.py:17-82; main.py:66-85; docs/ModernWageDynamicsODDv1.0.0.md, Section 0.3]:

At t=0:

**Firm** (create_firm):
- I = 0 (no inventory)
- pi = 0, total_pi = 0 (no profit)
- omega = max(omega_min, omega_0) (initial wage, respecting minimum wage floor)
- p = p_0 (initial price)
- e_hat initially set to 1, then updated to min(eta.predict(omega_scaled), 1) after eta initialization
- H_D = 0, S_P = 0, S_S = 0

**Households** (create_households):
- d_i ~ Uniform(1, d_max)
- alpha_i ~ Uniform(0, 1), beta_i = 1 - alpha_i
- e_i = 0 (no initial effort)
- H_N_i = 0 (no initial tribute hours)
- H_i = H_max / 2 (initial hours set to half of maximum)
- omega_r_i = upsilon / H_i (reservation wage based on unemployment benefits divided by initial hours)
- m_i = 0 (no initial monetary holdings)
- tau_i = 0 (no initial EITC)
- U_i = 0 (no initial utility)

**Neural net eta** (initialise_eta):
1. One household selected at random: idx = rng.integers(0, n)
2. Training wage range: omegas from d[idx] + omega_r[idx] to omega_max, in steps of 1
3. Wages scaled to [0,1] using MinMaxScaler fitted on the training range
4. Effort values computed using the selected household's effort function: e = 1 - (d[idx] / (omega - omega_r[idx]))^0.5
5. MLPRegressor created: hidden_layer_sizes=(2), activation='logistic', solver='lbfgs', warm_start=True, max_iter=200
6. Initial fit, then output activation manually set to 'logistic', then refit
7. Memory arrays: mu random indices drawn from training data to create omega_memory and effort_memory

**Initial demand** (S_D):
- Computed from the same randomly selected household:
  - H_N_init = tribute_hours(p, S_N, omega, m[idx], sigma, tau[idx], H_max)
  - H_init = determine_hours(omega_r[idx], beta[idx], alpha[idx], H_max, H_N_init, omega, tau[idx], m[idx], sigma, p, S_N)
  - S_D = n/p * (omega * H_init + m[idx] + tau[idx] + sigma)

**Variability:** Initialization differs between runs due to random draws for d, alpha, household selection for eta, and memory subset. Fixing the RNG seed produces identical initialization.

**Instructions:** Describe the complete initialization sequence in the order it occurs. Include all initial values. Explain the neural net initialization process in detail.

---

### Element 6: Input Data

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: main.py:36-37; series_params.py]:

The model does not use external time-varying input data during simulation. All parameters are specified at initialization via the series_params.py configuration file. No external data files, environmental drivers, or time-series inputs are read during the simulation loop. The model is entirely self-contained.

The series_params.py file supports multiple parameter values (specified as lists) to create parameter set combinations for systematic exploration, plus multiple repetitions of each set.

**Instructions:** State that there is no external input data. Briefly describe the parameter configuration mechanism.

---

### Element 7: Submodels

For each submodel: present the mathematical formulation in LaTeX, describe the logic, list all parameters with values/units/sources, and note boundary conditions.

#### Submodel: Production (produce_supply)

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: firm_functions.py:25-27; docs/ModernWageDynamicsODDv1.0.0.md, Section 0.2.1, eq. 1]:

$$S_S = A \cdot N^{\gamma} \tag{1}$$

where N is aggregate effective effort (N = sum of e_i * H_W_i). A combines total factor productivity and capital contribution, making output solely a function of effective labour. The code has `+ I` (inventory use in production) commented out — inventory is tracked but not used.

**Parameters:**
- A: production coefficient, default 3. Derived so one household can self-produce S_N at max hours, full effort, and constant returns: A = S_N / H_max = 1200/400 = 3.
- gamma (γ): production exponent, default 1.2. Must be > 1 (increasing returns to scale), reflecting that division of labour provides higher productivity than self-production. Must satisfy γ ≥ ln(n*S_N/A) / ln(H_N) for all households to achieve subsistence.

**Boundary conditions:** N = 0 produces S_S = 0.

#### Submodel: Optimal Hours (optimal_hours)

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: firm_functions.py:17-23; docs/ModernWageDynamicsODDv1.0.0.md, Section 0.2.1, eq. 2]:

The firm plans production to meet the larger of observed demand or total subsistence needs:

$$S_P = \max(S_D, S_N \cdot n) \tag{floor}$$

Then determines hours demanded:

$$H_D = \frac{1}{\hat{e}} \left(\frac{S_P}{A}\right)^{\frac{1}{\gamma}} \tag{2}$$

The function returns (ê * H_D, H_D, S_P) — i.e., planned effective effort, hours demanded, and planned sugar.

**Boundary conditions:** If ê approaches 0, H_D becomes very large. In practice, ê is bounded by the neural net's logistic output activation.

#### Submodel: Effort Determination (determine_effort)

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: household_functions.py:14-19; docs/ModernWageDynamicsODDv1.0.0.md, Section 0.2.2, eq. 3; Section 0.6, eq. 22]:

$$e_i = \begin{cases} 1 - \left(\frac{d_i}{\omega - \omega_{r,i}}\right)^{\frac{1}{2}} & \text{for } \omega > \omega_{r,i} + d_i \\ e_{\min} & \text{otherwise} \end{cases} \tag{3}$$

The household minimizes effort (equivalently, maximizes leisure within work hours) subject to the wage. As ω increases, e approaches 1. As ω decreases toward omega_r + d, effort drops to e_min.

**Parameters:** d_i (per household, drawn from Uniform(1, d_max)), omega_r (dynamic), e_min (default 0.2).

**Boundary conditions:** e is bounded in [e_min, 1). The condition omega > omega_r + d ensures the square root argument d/(omega - omega_r) is less than 1, keeping e positive.

#### Submodel: Tribute Hours (tribute_hours)

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: household_functions.py:22-27; docs/ModernWageDynamicsODDv1.0.0.md, Section 0.2.2, eq. 5; Section 0.6, eq. 25]:

$$H_{N,i} = \max\left(0, \min\left(H_{\max}, \frac{p \cdot S_N - (\max(0, m_i) + \tau_i + \sigma)}{\omega}\right)\right) \tag{5/25}$$

If S_N = 0, tribute hours are 0. These are hours the household must work to afford necessary consumption, after accounting for non-wage income (positive monetary holdings, EITC, universal supplement).

**Boundary conditions:** Clamped to [0, H_max].

#### Submodel: Hours Determination (determine_hours)

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: household_functions.py:35-44; docs/ModernWageDynamicsODDv1.0.0.md, Section 0.2.2, eqs. 8, 10, 13; Section 0.6, eq. 26]:

Three cases:

**Case 1:** ω ≥ ω_r and H_N > 0:
$$H_i = \beta_i (H_{\max} - H_{N,i}) + H_{N,i} \tag{8}$$

**Case 2:** ω ≥ ω_r and H_N = 0:
$$H_i = \beta_i H_{\max} - \frac{\alpha_i}{\omega}(\max(0, m_i) + \tau_i + \sigma - p \cdot S_N) \tag{13}$$

**Case 3:** ω < ω_r:
$$H_i = H_{N,i} \tag{only tribute}$$

In Case 1 (H_N > 0), hours decrease as ω increases (households can afford S_N with fewer hours). In Case 2 (H_N = 0), hours increase with ω (m - pS_N is positive, so the subtracted term shrinks). This creates two distinct labour supply regimes.

**Parameters:** alpha_i, beta_i (per household), H_max, omega_r (dynamic), p, S_N, m, tau, sigma (from state/policy).

#### Submodel: Consumption Planning (plan_consumption)

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: household_functions.py:46-54; docs/ModernWageDynamicsODDv1.0.0.md, Section 0.2.5, eq. 16; Section 0.6, eq. 27]:

**If H_W > 0** (household works):
- income = H_W * ω
- If EITC flag is active: recalculate tau from income using calculate_tau
- S_i = max(S_N, (income + max(m, 0) + tau + sigma) / p)

**If H_W = 0** (household does not work):
- income = 0, tau = 0
- S_i = max(S_N, (max(m, 0) + sigma + upsilon) / p)

Households always demand at least S_N. Additional demand comes from wage income plus positive monetary holdings plus policy transfers.

**Erratum:** The ODD equations for S_i with policy options should include sigma in both working and non-working cases. The code correctly includes sigma in both. [source: errata.txt]

#### Submodel: EITC Calculation (calculate_tau)

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: household_functions.py:29-33; docs/ModernWageDynamicsODDv1.0.0.md, Section 0.6, eq. 24]:

$$\tau_i = \begin{cases} \frac{c_1}{c_2} \cdot \iota_i & \text{for } 0 < \iota_i < c_2 \\ c_1 & \text{for } c_2 \leq \iota_i \leq c_3 \\ -\frac{c_1}{c_4 - c_3} \cdot \iota_i + \frac{c_1 \cdot c_4}{c_4 - c_3} & \text{for } c_3 < \iota_i < c_4 \\ 0 & \text{for } \iota_i \geq c_4 \end{cases} \tag{24}$$

A tripartite function: phase-in (increasing), plateau (constant), phase-out (decreasing).

**Parameters:** c1=500 (max monthly benefit), c2=1250 (phase-in end), c3=2500 (plateau end), c4=4583 (phase-out end). Based on estimated 2020 US EITC for married household with two children, converted to monthly values.

#### Submodel: Utility Calculation (calculate_utility)

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: household_functions.py:56-57; docs/ModernWageDynamicsODDv1.0.0.md, Section 0.2.2, eq. 4]:

$$U_i = (H_{\max} - H_{W,i})^{\alpha_i} \cdot \max(0, S_{C,i} - S_N)^{\beta_i} \tag{4}$$

Utility is a Cobb-Douglas function of leisure (H_max - H_W) and discretionary consumption (S_C - S_N). The max(0, ...) ensures utility is non-negative even when consumption is below subsistence.

**Parameters:** alpha_i, beta_i (per household, alpha + beta = 1), H_max, S_N.

#### Submodel: Labour Market Clearing (aggregate_effort)

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: market_functions.py:14-20; docs/ModernWageDynamicsODDv1.0.0.md, Section 0.2.3, eqs. 14-15]:

$$H_{W,i} = \begin{cases} H_i & \text{for } H_S \leq H_D \\ \frac{H_D}{H_S} \cdot H_i & \text{for } H_S > H_D \end{cases} \tag{14}$$

$$N = \sum_{i=1}^{n} e_i \cdot H_{W,i} \tag{15}$$

When labour supply exceeds demand, each household provides a proportional share. Aggregate effective effort is the dot product of individual efforts and hours worked.

#### Submodel: Sugar Market Clearing (sell_sugar)

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: market_functions.py:22-26; docs/ModernWageDynamicsODDv1.0.0.md, Section 0.2.6, eq. 18]:

$$S_{C,i} = \begin{cases} S_i & \text{for } S_D \leq S_S \\ \frac{S_S}{S_D} \cdot S_i & \text{for } S_D > S_S \end{cases} \tag{18}$$

When demand exceeds supply, each household receives a proportional share of available sugar. Unsold sugar (if any) is added to inventory I.

#### Submodel: Profit Calculation (profit)

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: firm_functions.py:14-15; docs/ModernWageDynamicsODDv1.0.0.md, Section 0.2.7, eq. 20]:

$$\pi = p \cdot S_M - \omega \cdot H_M \tag{20}$$

Revenue from sugar sold minus wage costs for hours exchanged. Profit is used as a signal for wage/price adjustment, not as an objective to maximize.

#### Submodel: Inventory Adjustment (adjust_inventory)

**Findings** `{CODE_VERIFIED}` [source: firm_functions.py:29-32]:

$$I = \begin{cases} I + (S_S - S_M) & \text{for } S_M < S_S \\ I & \text{otherwise} \end{cases}$$

Unsold sugar is added to inventory. Note: inventory is tracked but not used in future production (the `+ I` in produce_supply is commented out in the code).

#### Submodel: Wage/Price Update (update_wage_price)

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: firm_functions.py:34-53; docs/ModernWageDynamicsODDv1.0.0.md, Section 0.2.7]:

The firm uses heuristic rules based on supply/demand balance and profit sign:

| Condition | π > 0 | π ≤ 0 |
|-----------|-------|-------|
| S_S < S_D (undersupply) | ω ← ω(1 + pct) | p ← p(1 + pct) |
| S_S > S_D (oversupply) | p ← p(1 - pct) | ω ← ω(1 - pct) |
| S_S = S_D (balanced) | no change | no change |

After adjustment: ω = max(ω, ω_min). Then: ê = min(η(ω_scaled), 1).

**Rationale:** When undersupplying and profitable, the firm raises wages to attract more effort/hours. When undersupplying but unprofitable, it raises price instead. When oversupplying and profitable, it lowers price. When oversupplying and unprofitable, it lowers wages.

**Parameters:** pct (default 0.01), omega_min (default 0).

#### Submodel: Firm Expectation Update (update_eta)

**Findings** `{CODE_VERIFIED}` + `{DOC_STATED}` [source: firm_functions.py:55-61; docs/ModernWageDynamicsODDv1.0.0.md, Sections 0.2.7, 0.8]:

1. Compute perceived effort:
$$e_{obs} = \min\left(1, \frac{(S_S / A)^{1/\gamma}}{H_M}\right) \tag{19}$$

2. Append (ω, e_obs) to memory arrays omega_memory and effort_memory.
3. Scale omega_memory using the existing MinMaxScaler.
4. Refit the MLPRegressor eta with (omega_memory_scaled, effort_memory).
5. Drop the oldest entry from both memory arrays (omega_memory[1:], effort_memory[1:]) to maintain sliding window of size mu.

The neural net has warm_start=True, so each refit starts from the previous weights. This enables gradual, incremental learning. The logistic output activation constrains predictions to [0, 1].

**Parameters:** mu (default 20).

#### Submodel: Ledger Update (update_ledger)

**Findings** `{CODE_VERIFIED}` [source: household_functions.py:59-65]:

$$\text{expenditure}_i = p \cdot S_{C,i}$$

$$m_i = \begin{cases} m_i + \text{income}_i + \tau_i + \sigma - \text{expenditure}_i & \text{for income} \geq 0 \\ m_i + \sigma + \upsilon - \text{expenditure}_i & \text{for income} < 0 \end{cases}$$

Households can accumulate debt (negative m). Debt does not prevent future consumption of S_N but reduces discretionary consumption and hours in future steps.

#### Submodel: Reservation Wage Update

**Findings** `{CODE_VERIFIED}` [source: main.py:110]:

$$\omega_{r,i} = \frac{\upsilon}{H_i} - \frac{\tau_i}{H_i}$$

Updated each step inline (not a separate function). Note: this is a **dynamic** reservation wage that changes with current hours supplied H_i and EITC tau_i. This differs from ODD eq. 23 which gives a static formula ω_r = 2υ/H_max. The code implementation is authoritative.

When upsilon = 0 and tau = 0 (default policy parameters), omega_r = 0 for all households.

---

## Quality Standards

### Reimplementability
A competent modeler who has never seen the code must be able to reimplement the model from the ODD alone. This means:
- All parameters specified with default values, units, and valid ranges
- All decision rules precisely defined with exact conditions and outcomes
- All equations written in LaTeX notation with equation numbers
- All algorithms described in step-by-step logic
- All boundary conditions and edge cases addressed (clamping, min/max, special cases)
- The neural network architecture fully specified (layers, nodes, activations, solver, warm start behavior)
- The 12-step process schedule specified in exact order with dependencies

### Confidence Annotations
Tag every factual claim with one of:
- `{CODE_VERIFIED}` — verified by reading actual code [file:line]
- `{DOC_STATED}` — explicitly stated in documentation [doc:section]
- `{MODELER_CONFIRMED}` — confirmed by modeler during interview [interview Q#]
- `{INFERRED}` — reasonably inferred [inference chain]
- `{UNVERIFIABLE}` — cannot be verified [reason]

### Citation Format
Inline citations: `[source: file.py:42]` or `[source: docs/ModernWageDynamicsODDv1.0.0.md, Section 0.2.1]` or `[source: interview Q1]`

### Writing Rules
- Use exact terminology from the Terminology table. Never substitute terms.
- Describe what the program does, not what you think the model does.
- Include rationale subsections where design rationale was provided.
- Use equation numbering consistent with the original ODD where possible.
- When the author did not specify something (patterns, emergence distinction, stochasticity rationale, analysis metrics), state this explicitly rather than inventing content.
- Correct known errata (sigma in policy equations) without noting them as errata — just write the correct version.
- Use the code's implementation when it differs from the ODD documentation, but note significant discrepancies (e.g., dynamic vs static reservation wage).

## Sub-agent Instructions

**Delegation strategy: Main agent only.** No sub-agents needed.

All 13 submodels are fully documented with equations, parameters, and logic in this plan. The moderate complexity (3 entity types, ~10 submodels) is manageable by a single agent. The draft agent should:

1. Read the two reference files (protocol + guidance)
2. Read all source code files to verify equations and parameters
3. Draft the ODD following this plan section by section
4. Build the traceability matrix as it goes

## Traceability Matrix

The draft must also produce `draft/traceability-matrix.md` mapping every ODD claim to its source.
Format:

| ODD Section | Claim | Source | Confidence | Notes |
|-------------|-------|--------|------------|-------|

## Output Specifications

- Primary document: `draft/odd.md`
- Traceability matrix: `draft/traceability-matrix.md`
- Format: Markdown with LaTeX equations, inline citations, and confidence annotations
- Structure: Seven numbered elements following ODD+2, with design concepts as subsections of Element 4
- Begin with the ODD protocol attribution sentence
- Include parameter tables, state variable tables, process schedule, and all equations
