# ODD Verification Report: Modern Wage Dynamics Model

> Verified by lazyodd:check | Date: 2026-03-10
> ODD Document: draft/odd.md
> Overall Grade: **A** (4.75 / 5.0)

## Summary

This is a high-quality ODD that comprehensively covers all seven protocol elements with precise equations, thorough parameter tables, and near-complete source traceability. Every factual claim carries a confidence annotation and inline citation. One major reimplementability gap (unclamped hours output) and a handful of minor precision issues prevent a perfect score, but the document is publication-ready with minor revisions.

## Scores by Element

| Element | Completeness | Precision | Traceability | Consistency | Overall |
|---------|-------------|-----------|--------------|-------------|---------|
| 1. Purpose and Patterns | 4 | 4 | 5 | 5 | 4.5 |
| 2. Entities, State Variables, and Scales | 5 | 5 | 5 | 5 | 5.0 |
| 3. Process Overview and Scheduling | 5 | 5 | 5 | 5 | 5.0 |
| 4. Design Concepts | 5 | 4 | 5 | 5 | 4.75 |
| 5. Initialization | 5 | 5 | 5 | 4 | 4.75 |
| 6. Input Data | 4 | 4 | 5 | 5 | 4.5 |
| 7. Submodels | 5 | 4 | 5 | 5 | 4.75 |
| **Average** | **4.71** | **4.43** | **5.00** | **4.86** | **4.75** |

### Grading Scale
- **A** (4.5-5.0): Publication-ready, minor polish only
- **B** (3.5-4.4): Good quality, some improvements needed
- **C** (2.5-3.4): Adequate but significant gaps
- **D** (1.5-2.4): Major revisions needed
- **F** (1.0-1.4): Fundamental issues, consider re-drafting

## Issues Found

### Critical (must fix)

None.

### Major (should fix)

1. **[Element 7.6]: determine_hours output is unclamped**
   - **Problem:** The `determine_hours` function does not clamp its return value to `[0, H_max]`. In Case 2 ($\omega \geq \omega_r$, $H_N = 0$), if a household accumulates large monetary holdings $m$, the formula $H = \beta H_{\max} - \frac{\alpha}{\omega}(\max(0,m) + \tau + \sigma - p \cdot S_N)$ can produce negative hours or hours exceeding $H_{\max}$. The ODD does not note this absence of bounds.
   - **Evidence:** `household_functions.py:35-44` — function returns `hours` with no `min`/`max` clamping. Compare with `tribute_hours` (line 27) which explicitly clamps to `[0, H_max]`.
   - **Fix:** Add a note to Section 7.6 stating: "Unlike tribute hours, the output of `determine_hours` is not clamped. In Case 2 with large monetary holdings, $H_i$ may fall below 0 or exceed $H_{\max}$." This alerts reimplementers to match the code's behaviour rather than assuming bounds.

### Minor (nice to fix)

1. **[Element 7.8]: EITC first range excludes income = 0**
   - **Problem:** The ODD equation uses "$0 < \iota_i < c_2$" for the phase-in range. The code uses `if income < c2`, which also handles $\iota = 0$ (returning 0). The ODD's strict lower bound leaves $\iota = 0$ undefined.
   - **Fix:** Change the first range condition to "$0 \leq \iota_i < c_2$" or simply "$\iota_i < c_2$" to match the code.

2. **[Element 7.5]: Non-standard equation tag**
   - **Problem:** Equation tag "23*" uses an asterisk to signal divergence from the original ODD numbering. This is informal and may confuse readers.
   - **Fix:** Either use a clean number (e.g., tag as Eq. 6 in a new sequence) or add a footnote explaining the asterisk convention.

3. **[Element 5]: H_W initialization unclear**
   - **Problem:** The household initialization table describes $H_{W,i}$ as "uninitialised (empty array)." This is technically accurate (`np.empty(n)`) but could confuse reimplementers who might think the value matters.
   - **Fix:** Add a note: "$H_{W,i}$ is overwritten by market clearing (Step 3) before it is first read; the initial value is never used."

4. **[Element 7.15]: MinMaxScaler extrapolation consequence unstated**
   - **Problem:** The ODD correctly notes the scaler is fitted once and never refitted, but does not state the consequence: $\omega$ values outside the initial training range $[d_{\text{idx}} + \omega_{r,\text{idx}},\; \omega_{\max}]$ will be scaled outside $[0, 1]$, producing extrapolated neural network inputs.
   - **Fix:** Add one sentence: "Wage values outside the initial training range are extrapolated by the scaler, producing inputs outside $[0, 1]$; the logistic activation handles these gracefully but the network's predictions in extrapolated regions are not calibrated."

5. **[Element 7]: Submodel numbering does not match process step numbers**
   - **Problem:** Submodels are numbered 7.1–7.16 in the order they are presented, not in the order they execute (e.g., Production is 7.1 but executes as Step 4; Profit is 7.12 but executes as Step 7). No cross-reference table is provided.
   - **Fix:** Add a brief mapping table or cross-references between E3 step numbers and E7 submodel numbers.

## Verification Details

### A. Structural Completeness: PASS

- [x] All 7 ODD elements present (Sections 1–7)
- [x] All 11 design concepts addressed (4.1–4.11), including explicit "not applicable" for Collectives (4.10)
- [x] No empty or placeholder sections
- [x] Rationale subsections present where design rationale was available (7.1, 7.14, and where author did not provide rationale, this is explicitly stated)
- [x] Element ordering follows ODD+2 standard
- [x] ODD citation statement present ("The model description follows the ODD...")
- [x] Element 2 checklist: entities described with rationale, state variable tables with units/types/ranges, scales in separate paragraph
- [x] Element 3 checklist: complete schedule, pseudocode, execution order specified, scheduling rationale discussed
- [x] Element 7 checklist: all submodels have equations, parameters, and logic descriptions

### B. Source Traceability: PASS

- [x] Every factual claim has an inline citation
- [x] Citations reference real files/locations that exist
- [x] Traceability matrix has 133 rows covering all ODD claims
- [x] Matrix is consistent with inline citations
- [x] No orphaned claims found
- [x] Confidence categories present on all claims

**Citation verification sample (10 claims):**

| # | Claim | Cited Source | Verified? |
|---|-------|-------------|-----------|
| 1 | pct = 0.01 | series_params.py:34 | PASS — code: `pct = .01` |
| 2 | S_S = A * N^gamma | firm_functions.py:26 | PASS — code: `s = A * N ** gamma` |
| 3 | omega_r = upsilon/H - tau/H | main.py:110 | PASS — code: `omega_r[i] = upsilon / H[i] - tau[i] / H[i]` |
| 4 | H_N clamped to [0, H_max] | household_functions.py:27 | PASS — code: `return min(max(0, hours), H_max)` |
| 5 | MLPRegressor(hidden_layer_sizes=(2), logistic, lbfgs, warm_start) | initialisation_functions.py:67-68 | PASS — exact match |
| 6 | omega = max(omega_min, omega_0) | initialisation_functions.py:21 | PASS — code: `omega = max(omega_min, omega_0)` |
| 7 | d ~ Uniform(1, d_max) | initialisation_functions.py:31 | PASS — code: `d = rng.uniform(1, d_max, n)` |
| 8 | N = dot(e, H_W) | market_functions.py:19 | PASS — code: `N = np.dot(e, H_W)` |
| 9 | pi = p*S_M - omega*H_M | firm_functions.py:15 | PASS — code: `return p * S_M - omega * H_M` |
| 10 | H = H_max/2 at init | initialisation_functions.py:36 | PASS — code: `H = np.repeat(H_max / 2, n)` |

**Result: 10/10 citations verified.** All cited source locations exist and match the stated claims.

### C. Semantic Consistency: PASS

- [x] No contradictions between sections
- [x] Terminology used consistently: "sugar", "effort", "omega", "tribute hours" throughout
- [x] Parameter names match between E2 tables and E7 submodel parameter tables
- [x] Process order in E3 (12 steps) is consistent with E7 submodel descriptions
- [x] Entity types in E2 match those discussed in E4 design concepts
- [x] Initialization values in E5 consistent with state variables in E2
- [x] 50 output columns in E4.11 matches main.py:45 label count (verified: 50)

### D. Code Alignment: PASS

- [x] E3 process descriptions match main.py:96-183 execution order
- [x] E7 submodel equations match code logic (all 16 submodels verified)
- [x] E2 entity state variables match code data structures
- [x] E5 initialization values match code defaults
- [x] E2 parameter values match series_params.py values
- [x] Decision rules match implemented logic

**One code alignment note:** `sell_sugar` uses `S_S <= S_D` (rationing branch includes equality) while the ODD equation uses `S_D > S_S`. The ODD correctly documents this discrepancy in the note below Eq. 18 and shows the boundary case is equivalent.

### E. Reimplementability: PASS (with one gap)

- [x] All parameters specified with values or ranges
- [x] All decision rules precisely defined with exact conditions and outcomes
- [x] Equations complete with all variables defined
- [x] Pseudocode/algorithms unambiguous and complete
- [~] Boundary conditions: mostly addressed, except determine_hours (see Major issue #1)
- [x] Non-spatial — explicitly stated
- [x] Temporal structure fully specified (monthly, 1200 steps, no continuous processes)
- [x] Stochastic elements specify exact distributions and parameters

**Gap:** A reimplementer following E7.6 might assume hours output is bounded (as tribute hours is). The absence of clamping should be noted.

### F. Confidence Audit: PASS

- [x] CODE_VERIFIED claims reference code and match it (10/10 sample verified)
- [x] INFERRED claims have documented inference chains (emergence, stochasticity rationale, debt accumulation, logistic boundary, hours regime behaviour)
- [x] No UNVERIFIABLE claims (appropriate given code + docs input quality)
- [x] No CODE_VERIFIED claims contradict actual code
- [x] Distribution reasonable: ~107 CODE_VERIFIED, ~28 DOC_STATED, ~5 INFERRED, 0 UNVERIFIABLE

## Recommendations

Ordered by impact on ODD quality:

1. **Add clamping note to E7.6** (Major) — Most impactful for reimplementability. A single sentence clarifying that `determine_hours` output is unclamped prevents incorrect reimplementation.

2. **Fix EITC range boundary in E7.8** (Minor) — Change "$0 < \iota$" to "$\iota < c_2$" for precision. Quick fix, improves equation accuracy.

3. **Add scaler extrapolation note to E7.15** (Minor) — One sentence explaining behaviour when $\omega$ leaves the training range helps reimplementers understand neural net edge cases.

4. **Clarify H_W initialization in E5** (Minor) — Note that the value is overwritten before use. Prevents reimplementer confusion.

5. **Add E3-to-E7 cross-reference table** (Minor) — Maps process step numbers to submodel section numbers. Improves navigation.
