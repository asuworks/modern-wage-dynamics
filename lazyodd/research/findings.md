# ODD Research Findings

## Model Overview
- Name: Modern Wage Dynamics Model
- Authors: J M Applegate (Arizona State University)
- Purpose: Explore the general behaviour of an economy with coupled production and allocation systems, and the effects of policies (minimum wage, tax credits, unemployment benefits, universal income) on wage and production dynamics.
- Input Sources: code/main.py, code/firm_functions.py, code/household_functions.py, code/market_functions.py, code/initialisation_functions.py, code/series_params.py, docs/ModernWageDynamicsODDv1.0.0.md, code/errata.txt, codemeta.json, CITATION.cff
- Input Quality Assessment: Code + comprehensive docs
- Model Complexity: Moderate (3 entity types, ~10 submodels)
- ODD Format Decision: Strict ODD+2

## Element 1: Purpose and Patterns

### Findings
The model's purpose is to explore the general behaviour of an economy with coupled production and allocation systems, directly addressing the opposing dynamics of higher wages suppressing labour hours but increasing demand for goods produced by that labour. It also explores effects of policy interventions (minimum wage, EITC, unemployment benefits, universal income supplement). The higher-level purpose type is theoretical exploration/explanation. The model employs efficiency wage theory where worker effort is a function of wage, and production depends on effective effort rather than raw hours.

Patterns are **not specified by the author**. The ODD does not identify observable regularities (empirical or theoretical) that the model should reproduce to be considered successful, nor does it report patterns the model failed to reproduce.

### Sources
- docs/ModernWageDynamicsODDv1.0.0.md: Section 0.1 (Purpose)
- codemeta.json: description field
- CITATION.cff: abstract field

### Confidence
- Purpose: `DOC_STATED` — explicitly stated in ODD Section 0.1
- Patterns: `DOC_STATED` — confirmed absent from all documentation

### Open Questions
- What empirical or theoretical patterns should the model reproduce? (e.g., backward-bending labour supply, wage convergence, cyclical dynamics)
- What patterns has the model failed to reproduce?

---

## Element 2: Entities, State Variables, and Scales

### Findings

**Entity types:**
1. **Firm** (single aggregate entity) — represents all economic production
2. **Households** (n individual agents, default n=100) — provide labour, consume goods
3. **Market** (clearing mechanism) — mediates labour and goods exchange

**Firm state variables:** omega (wage), p (price), I (inventory), pi (profit), total_pi (cumulative profit), e_hat (expected effort), H_D (hours demanded), S_P (planned sugar production), S_S (sugar supplied), perceived_effort, eta (neural network), omega_memory (array, length mu), effort_memory (array, length mu)

**Household state variables (per agent):** d (disutility of effort), alpha (leisure utility exponent), beta (consumption utility exponent, = 1-alpha), e (effort), H_N (tribute hours), H (hours supplied), omega_r (reservation wage), H_W (hours worked), m (monetary holdings), S (sugar demanded), S_C (sugar consumed), income, tau (EITC), U (utility), expenditure

**Market/aggregate variables:** N (aggregate effective effort), H_S (aggregate hours supplied), H_M (market hours exchanged), S_D (aggregate sugar demand), S_M (sugar exchanged)

**Parameters (fixed per run):** A (production coefficient, default 3), gamma (production exponent, default 1.2), H_max (max hours/month, default 400), S_N (necessary consumption, default 1200), mu (firm memory length, default 20), pct (wage/price adjustment pct, default 0.01), e_min (minimum effort, default 0.2), d_max (max disutility, default 5), omega_max (max wage for eta init, default 200), omega_0 (initial wage, default 10), p_0 (initial price, default 1), omega_min (minimum wage, default 0), upsilon (unemployment benefit, default 0), sigma (universal income supplement, default 0), EITC (flag, default 0), c1-c4 (EITC function parameters)

**Temporal scale:** Monthly time steps. Default 1200 steps (100 years). Multiple repetitions per parameter set (default 12).

**Spatial scale:** None (non-spatial model).

**Units:** Hours per month, sugar units, monetary units (unspecified currency).

**Note:** Parameter values in ODD tables (Tables 1, 3) are unreliable due to PDF-to-markdown extraction artifacts (e.g., garbled numbers). The code in series_params.py is the authoritative source.

### Sources
- docs/ModernWageDynamicsODDv1.0.0.md: Section 0.4, Tables 1-4
- code/series_params.py:12-80 (all parameter defaults)
- code/initialisation_functions.py:17-28 (firm creation), 30-48 (household creation)
- code/main.py:70-84 (initialization sequence)
- code/errata.txt (H_W copy issue)

### Confidence
- Entity types and state variables: `CODE_VERIFIED` + `DOC_STATED`
- Parameter defaults: `CODE_VERIFIED` (series_params.py)
- ODD table values: `INFERRED` — likely garbled by PDF extraction; code is authoritative

### Open Questions
- None — comprehensive coverage from both code and documentation.

---

## Element 3: Process Overview and Scheduling

### Findings

Each time step represents one month. The process order per step is:

1. **Firm determines hours demanded** — optimal_hours(S_D, A, gamma, e_hat, S_N, n). Plans production to meet max(S_D, S_N*n). Calculates H_D = (S_P/A)^(1/gamma) / e_hat.
2. **Households determine effort and hours supplied** — Sequential loop (consecutive index order, not random). Each household calculates tribute hours, reservation wage, effort, and total hours.
3. **Market conducts labour exchange** — Aggregates H_S = sum(H). Sets H_M = min(H_D, H_S). Proportionally allocates hours worked H_W per household. Computes aggregate effective effort N = sum(e_i * H_W_i).
4. **Firm produces sugar** — S_S = A * N^gamma (inventory I not used in production).
5. **Households determine sugar demand** — Sequential loop. Each household plans consumption based on income, holdings, and policy transfers.
6. **Market conducts sugar exchange** — S_M = min(S_S, S_D). Proportionally allocates sugar consumed S_C per household.
7. **Firm calculates profit** — pi = p * S_M - omega * H_M.
8. **Households calculate utility** — U = (H_max - H_W)^alpha * max(0, S_C - S_N)^beta.
9. **Households update ledgers** — Sequential loop. Updates monetary holdings m based on income, transfers, and expenditure.
10. **Firm adjusts inventory** — Unsold sugar added to I (but I is unused in future production).
11. **Firm updates eta** — Observes perceived effort, adds to training set, refits neural net. Memory managed as sliding window of size mu.
12. **Firm adjusts wage or price** — Heuristic rules based on supply/demand balance and profit sign.

**Scheduling notes:**
- Household operations within each process are independent (one household's outcome does not affect another within the same step).
- Household iteration order is fixed (consecutive index), as stated in ODD and confirmed in code.
- All processes occur every time step (no conditional or periodic processes).

### Sources
- docs/ModernWageDynamicsODDv1.0.0.md: Section 0.5, process pseudocode
- code/main.py:96-183 (simulation loop)
- code/firm_functions.py (steps 1, 4, 7, 10, 11, 12)
- code/household_functions.py (steps 2, 5, 8, 9)
- code/market_functions.py (steps 3, 6)

### Confidence
- All findings: `CODE_VERIFIED` + `DOC_STATED`

### Open Questions
- None.

---

## Element 4: Design Concepts

### 4.1 Basic principles

**Findings:** The model draws on three theoretical foundations: (1) Efficiency wage theory — worker effort depends on wage received, creating a link between compensation and productivity; (2) Cobb-Douglas utility — households have a standard utility function trading off leisure and consumption; (3) Solow-style production — output is a function of effective labour with total factor productivity. An ABM approach was chosen because household heterogeneity (individual d, alpha, beta values) and the firm's bounded rationality (learning via neural net with incomplete information) cannot be captured in representative-agent analytical models.

**Sources:** docs/ModernWageDynamicsODDv1.0.0.md: Sections 0.1, 0.2.1, 0.2.2
**Confidence:** `DOC_STATED`
**Open Questions:** None.

### 4.2 Emergence

**Findings:** Aggregate wage dynamics, price levels, production quantities, and employment levels emerge from individual household decisions and firm learning heuristics. The key emergent dynamic is the tension between higher wages (which suppress labour hours via utility maximization but increase consumption demand and effort). The ODD does not explicitly distinguish which results are emergent vs. imposed. Not specified by the author.

**Sources:** docs/ModernWageDynamicsODDv1.0.0.md: Section 0.1 (implied)
**Confidence:** `INFERRED` — the emergent dynamics are implied but not explicitly labeled
**Open Questions:** Which specific system-level results are considered emergent vs imposed?

### 4.3 Adaptation

**Findings:** Both entity types adapt. Households adjust effort (eq. 3), hours supplied (eqs. 8/10/13), and consumption (eq. 16) each step based on current wage, price, monetary holdings, and policy transfers. The firm adapts wage and price via heuristic rules conditioned on profit sign and supply/demand balance, and updates its effort expectations by retraining a neural network. Adaptation decisions use current-step information only (no multi-step planning).

**Sources:** docs/ModernWageDynamicsODDv1.0.0.md: Sections 0.2.2, 0.2.7; code/firm_functions.py:34-61; code/household_functions.py:14-54
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`
**Open Questions:** None.

### 4.4 Objectives

**Findings:** Households maximize a Cobb-Douglas utility function U = (H_max - H_W)^alpha * (S_O)^beta for leisure and discretionary consumption. The firm does not explicitly maximize profit; instead, its objective is to match sugar supply to demand. Profit is used as a heuristic signal to determine whether to adjust wage or price, and in which direction.

**Sources:** docs/ModernWageDynamicsODDv1.0.0.md: Sections 0.2.2 (eq. 4), 0.2.7; code/household_functions.py:56-57
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`
**Open Questions:** None.

### 4.5 Learning

**Findings:** The firm learns the aggregate effort-wage relationship by maintaining a neural network (eta) trained on observed (omega, e_obs) tuples from market interactions. The neural net uses warm_start=True for incremental learning. A sliding memory window of size mu controls the training set. Households do not learn — their effort response functions (eq. 3) are fixed parameters.

**Sources:** docs/ModernWageDynamicsODDv1.0.0.md: Section 0.2.7, 0.8; code/initialisation_functions.py:53-82; code/firm_functions.py:55-61
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`
**Open Questions:** None.

### 4.6 Prediction

**Findings:** The firm predicts aggregate household effort via e_hat = eta(omega), capped at 1. The firm's demand prediction is simply the last observed aggregate sugar demand S_D. Households do not make predictions.

**Sources:** docs/ModernWageDynamicsODDv1.0.0.md: Section 0.2.1 (eq. 2); code/firm_functions.py:52; code/main.py:145
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`
**Open Questions:** None.

### 4.7 Sensing

**Findings:** Households sense the current wage omega and price p, both set globally by the firm. Households also know their own state (m, tau, sigma, H_N). The firm senses aggregate market outcomes (S_M, H_M, S_S, S_D) but cannot observe individual household states. All sensing is perfect — no errors, costs, or information delays.

**Sources:** code/main.py:108-112 (household sensing), 145-146 (firm sensing); docs/ModernWageDynamicsODDv1.0.0.md: Sections 0.2.2, 0.2.7
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`
**Open Questions:** None.

### 4.8 Interaction

**Findings:** All interactions are indirect, mediated through two market mechanisms: (1) Labour market — households supply hours, firm demands hours, market clears at min(H_S, H_D); (2) Goods market — firm supplies sugar, households demand sugar, market clears at min(S_S, S_D). Households do not interact with each other. All interactions are global (no local/spatial component).

**Sources:** code/market_functions.py:14-26; docs/ModernWageDynamicsODDv1.0.0.md: Sections 0.2.3, 0.2.6
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`
**Open Questions:** None.

### 4.9 Stochasticity

**Findings:** Stochastic elements include: (1) Household disutility d_i drawn from Uniform(1, d_max); (2) Household utility exponent alpha_i drawn from Uniform(0, 1), with beta_i = 1 - alpha_i; (3) Neural net eta initialized from a randomly selected household; (4) Initial memory for eta drawn as random subset of size mu from training data. An optional RNG seed allows reproducible runs. All stochasticity occurs at initialization — no stochastic processes during simulation steps.

Rationale for stochasticity is not explicitly stated by the author; it is inferred to create household heterogeneity.

**Sources:** code/initialisation_functions.py:31 (d), 33 (alpha), 77 (eta init); code/series_params.py:18 (seed)
**Confidence:** `CODE_VERIFIED` (distributions and locations); `INFERRED` (rationale)
**Open Questions:** Why was stochasticity included for each specific element? (Rationale not specified by author.)

### 4.10 Collectives

**Findings:** Not applicable. Agents do not form groups with emergent properties. All households are independent; the firm is a single entity.

**Sources:** code/main.py (no grouping logic); docs/ModernWageDynamicsODDv1.0.0.md (no mention of collectives)
**Confidence:** `CODE_VERIFIED`
**Open Questions:** None.

### 4.11 Observation

**Findings:** The model records per-household, per-step values of all state variables (50 columns) to a pandas DataFrame, saved as CSV. Neural net state (omega, predicted effort) saved separately per step. Output variables include: set, run, step, all parameters, all firm state variables, all household state variables, all aggregate variables. The model does not specify analysis metrics or criteria for evaluating performance against patterns.

Analysis metrics and evaluation criteria are not specified by the author.

**Sources:** code/main.py:45-46 (labels), 182-183 (step recording), 188-197 (output)
**Confidence:** `CODE_VERIFIED` (data collection); `DOC_STATED` (variable list confirmed in ODD Section 0.7)
**Open Questions:** How are outputs analyzed? What metrics evaluate model success?

---

## Element 5: Initialization

### Findings

At t=0:

**Firm initialization (create_firm):**
- I = 0 (no inventory)
- pi = 0, total_pi = 0
- omega = max(omega_min, omega_0) (wage starts at initial or minimum)
- p = p_0 (initial price)
- e_hat = 1 (initial effort expectation is full effort)
- H_D = 0, S_P = 0, S_S = 0

**Household initialization (create_households):**
- d_i ~ Uniform(1, d_max) (disutility of effort)
- alpha_i ~ Uniform(0, 1) (leisure utility exponent)
- beta_i = 1 - alpha_i (consumption utility exponent)
- e_i = 0 (initial effort)
- H_N_i = 0 (initial tribute hours)
- H_i = H_max / 2 (initial hours set to half max)
- omega_r_i = upsilon / H_i (reservation wage from unemployment benefits)
- m_i = 0 (initial monetary holdings)
- tau_i = 0 (initial EITC)
- U_i = 0 (initial utility)

**Neural net initialization (initialise_eta):**
- One household selected at random (idx = rng.integers(0, n))
- Training range: omegas from d[idx] + omega_r[idx] to omega_max, step 1
- Wages scaled using MinMaxScaler
- Efforts computed from the selected household's effort function
- MLPRegressor with hidden_layer_sizes=(2), activation='logistic', solver='lbfgs', warm_start=True, max_iter=200
- Output activation manually set to 'logistic' after initial fit
- Memory arrays: mu random samples from the training set

**Initial demand (S_D):**
- Computed from the same random household: S_D = n/p * (omega * H_init + m[idx] + tau[idx] + sigma)

**Variability:** Initialization varies between runs due to random draws (unless seed is fixed).

### Sources
- code/initialisation_functions.py:17-82
- code/main.py:66-85
- docs/ModernWageDynamicsODDv1.0.0.md: Section 0.3

### Confidence
- All findings: `CODE_VERIFIED` + `DOC_STATED`

### Open Questions
- None.

---

## Element 6: Input Data

### Findings

The model does not use external time-varying input data during simulation. All parameters are specified at initialization via series_params.py. The model is entirely self-contained — no external data files, environmental drivers, or time-series inputs are read during the simulation loop.

### Sources
- code/main.py:36-37 (only input is series_params)
- code/series_params.py (all parameters defined inline)
- docs/ModernWageDynamicsODDv1.0.0.md: Section 0.7

### Confidence
- `CODE_VERIFIED` + `DOC_STATED`

### Open Questions
- None.

---

## Element 7: Submodels

### Submodel: Production (produce_supply)

**Logic:** S_S = A * N^gamma, where N is aggregate effective effort.
**Parameters:** A (production coefficient, default 3), gamma (production exponent, default 1.2).
**Source:** Solow production function variant. A is derived so a single household can self-produce S_N at full effort with constant returns (A = S_N / H_max). Gamma must satisfy gamma >= ln(n*S_N/A) / ln(H_N) for viability.
**Code:** firm_functions.py:25-27 (eq. 1)
**ODD:** Section 0.2.1, eq. 1
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`
**Note:** Code has `+ I` commented out — inventory is not used in production.

### Submodel: Optimal Hours (optimal_hours)

**Logic:** S_P = max(S_D, S_N * n). H_D = (S_P / A)^(1/gamma) / e_hat. Returns (e_hat * H, H, S_P).
**Code:** firm_functions.py:17-23 (eq. 2)
**ODD:** Section 0.2.1, eq. 2
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`

### Submodel: Effort Determination (determine_effort)

**Logic:** If omega > omega_r + d: e = 1 - (d / (omega - omega_r))^0.5. Else: e = e_min.
**Parameters:** d_i (disutility, per household), omega_r (reservation wage, dynamic), e_min (default 0.2).
**Code:** household_functions.py:14-19 (eq. 3/22)
**ODD:** Section 0.2.2, eq. 3; Section 0.6, eq. 22 (with policy extensions)
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`

### Submodel: Tribute Hours (tribute_hours)

**Logic:** If S_N > 0: hours = (p*S_N - (max(0,m) + tau + sigma)) / omega. Clamped to [0, H_max].
**Code:** household_functions.py:22-27 (eq. 5/25)
**ODD:** Section 0.2.2, eq. 5; Section 0.6, eq. 25 (with policy extensions)
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`

### Submodel: Hours Determination (determine_hours)

**Logic:** Two cases based on reservation wage:
- If omega >= omega_r and H_N > 0: H = beta * (H_max - H_N) + H_N
- If omega >= omega_r and H_N = 0: H = beta * H_max - alpha/omega * (max(0,m) + tau + sigma - p*S_N)
- If omega < omega_r: H = H_N (only tribute hours)
**Code:** household_functions.py:35-44 (eqs. 8, 10, 13, 26)
**ODD:** Section 0.2.2, eqs. 8, 10, 13; Section 0.6, eq. 26
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`

### Submodel: Consumption Planning (plan_consumption)

**Logic:** If hours > 0: income = hours * omega; S = max(S_N, (income + max(m,0) + tau + sigma) / p). If hours = 0: income = 0; S = max(S_N, (max(m,0) + sigma + upsilon) / p). EITC tau recalculated from income if EITC flag is set.
**Code:** household_functions.py:46-54 (eq. 16/27)
**ODD:** Section 0.2.5, eq. 16; Section 0.6, eq. 27
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`
**Note:** Erratum — ODD eq. for S_i with policy options should include sigma in both equations (errata.txt).

### Submodel: EITC Calculation (calculate_tau)

**Logic:** Tripartite function: increasing from 0 to c1 over income range [0, c2]; constant c1 over [c2, c3]; decreasing from c1 to 0 over [c3, c4]; zero above c4. Default: c1=500, c2=1250, c3=2500, c4=4583 (monthly values).
**Code:** household_functions.py:29-33 (eq. 24)
**ODD:** Section 0.6, eq. 24, Figure 2
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`

### Submodel: Utility Calculation (calculate_utility)

**Logic:** U = (H_max - H_W)^alpha * max(0, S_C - S_N)^beta
**Code:** household_functions.py:56-57 (eq. 4)
**ODD:** Section 0.2.2, eq. 4
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`

### Submodel: Labour Market Clearing (aggregate_effort)

**Logic:** If H_S > H_D: H_W = (H_D/H_S) * H (proportional rationing). Else: H_W = H. N = dot(e, H_W) (aggregate effective effort).
**Code:** market_functions.py:14-20 (eqs. 14-15)
**ODD:** Section 0.2.3, eqs. 14-15
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`

### Submodel: Sugar Market Clearing (sell_sugar)

**Logic:** If S_S <= S_D: S_C = (S_S/S_D) * S (proportional rationing). Else: S_C = S.
**Code:** market_functions.py:22-26 (eq. 18)
**ODD:** Section 0.2.6, eq. 18
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`

### Submodel: Profit Calculation (profit)

**Logic:** pi = p * S_M - omega * H_M
**Code:** firm_functions.py:14-15 (eq. 20)
**ODD:** Section 0.2.7, eq. 20
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`

### Submodel: Inventory Adjustment (adjust_inventory)

**Logic:** If S_M < S_S: I += S_S - S_M (unsold sugar stored). Inventory is tracked but unused in production (commented out in produce_supply).
**Code:** firm_functions.py:29-32
**ODD:** Section 0.2.6 (brief mention)
**Confidence:** `CODE_VERIFIED`

### Submodel: Wage/Price Update (update_wage_price)

**Logic:** Heuristic rules based on supply/demand balance and profit:
- If S_S < S_D and pi > 0: increase omega by pct
- If S_S < S_D and pi <= 0: increase p by pct
- If S_S > S_D and pi > 0: decrease p by pct
- If S_S > S_D and pi <= 0: decrease omega by pct
- omega floored at omega_min
- e_hat updated from eta after wage change
**Parameters:** pct (default 0.01), omega_min (default 0)
**Code:** firm_functions.py:34-53
**ODD:** Section 0.2.7
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`

### Submodel: Firm Expectation Update (update_eta)

**Logic:** Observed effort: e_obs = min(1, (S_S/A)^(1/gamma) / H_M). Add (omega, e_obs) to memory. Rescale omegas with MinMaxScaler. Refit MLPRegressor. Drop oldest entry if memory exceeds mu (implemented via [1:] slicing).
**Parameters:** mu (memory length, default 20)
**Code:** firm_functions.py:55-61 (eq. 19 + refit)
**ODD:** Section 0.2.7, eq. 19; Section 0.8 (neural net details)
**Confidence:** `CODE_VERIFIED` + `DOC_STATED`

### Submodel: Ledger Update (update_ledger)

**Logic:** expenditure = p * S_C. If income >= 0: m += income + tau + sigma - expenditure. Else: m += sigma + upsilon - expenditure. Households can go into debt (negative m).
**Code:** household_functions.py:59-65
**ODD:** Section 0.2.6 (brief description of monetary flows)
**Confidence:** `CODE_VERIFIED`

### Submodel: Reservation Wage Update

**Logic:** omega_r = upsilon / H - tau / H (updated each step in main.py:110, not in a separate function)
**Code:** main.py:110
**ODD:** Section 0.6, eq. 23 (omega_r = 2*upsilon / H_max for base case)
**Confidence:** `CODE_VERIFIED`
**Note:** The code implementation (omega_r = upsilon/H - tau/H using current H) differs slightly from ODD eq. 23 (omega_r = 2*upsilon/H_max using fixed H_max). The code produces a dynamic reservation wage that changes with hours supplied.
