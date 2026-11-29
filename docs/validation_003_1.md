# FG-P2-003-1 — pre-specified validation plan

Written **2026-11-29, before any new model (Q, L1, rank copula, caffeine v2, SMM, population v2) was fitted or any new result was seen.**
Baseline: main `678bf46e11b64ed7befc5ea5c18ceb4eb84d103a`.

The existing criteria are not deleted or relaxed:
- docs/validation_criteria.md
- docs/strength_validation_criteria.md

Everything below is added on top of them. The thresholds are engineering quality targets for this research generator. They are not medical criteria and not population estimates.

Status words used in every results file:
- **PASS / FAIL**: the check was run and met or missed its threshold.
- **NOT_EVALUATED**: the input that the check needs was not available. It is never counted as a pass.
- **BLOCKED**: a source or data access is missing, and the researcher has to act.
- **REPORT**: a descriptive output with no threshold.

## 0. Reproduction of FG-P2-003 (done before this plan)

| ID | Check | Result |
|---|---|---|
| R0-tests | 33 synthetic tests | Re-run on 678bf46: 33 OK |
| R0-strength | `strength_report.py --n 20000 --seed 20261129` reproduces the stored 003 result | Identical JSON checks. F1 = 0.841 (FAIL), G2 = 0.0062 (FAIL) |

The 003 results are kept unchanged in `results/v003_snapshot/`. New outputs go to `results/v003_1/`.

## Seeds

- **Model exploration and development:** seed 20261129 (the 003 seed), n = 20,000.
- **Final evaluation:** five independent seeds, 20261130–20261204, n = 20,000 each.
  - Each seed's results are reported.
  - The Monte Carlo SE is the SD across seeds divided by √5.
  - Monte Carlo SE is kept separate from model or data uncertainty (sources, assumptions, scenarios).
- A candidate is never chosen by looking at the final-evaluation seeds.

---

## A. Strength (bench press, back squat, deadlift)

### Models compared
- **L0:** the 003 model, unchanged: one common σ for the lognormal, log BW regression, additive age effect.
- **L1:** per bodyweight cell, a lognormal fit log q_p = μ_b + σ_b Φ⁻¹(p) with σ_b > 0. μ_b and log σ_b are linearly interpolated between adjacent cells in log(cell mid-point).
- **Q (main candidate):** per sex × lift × bodyweight cell, the published log q_p at p = .25/.50/.75/.90.
  - Monotone linear interpolation in z = Φ⁻¹(p).
  - Same-p log q is linearly interpolated across cells in log(BW mid-point).
  - Bodyweights outside the covered cells use the nearest boundary cell. `bw_extrapolated` is stored per person and lift.
- **Tails of Q** (outside p25–p90; an assumption, not data). Two variants:
  - **T1:** extend the edge slope in z.
  - **T2:** use the L1 σ_b beyond the edges.
  - T1 is the main variant. T2 is a sensitivity variant.
  - A zero slope (tie) is preserved inside the knots. In the tails a zero edge slope falls back to T2's σ, which is pre-specified here.

### Bodyweight cell mid-points and BW draw for cell checks
- Mid-point = (lo + hi + 1)/2, as in 003.
- For checks inside a published bodyweight cell, BW is drawn uniformly on [lo, hi + 1). This is an assumption.
- Bodyweight-cell quantiles are marginal over the app users' ages. So cell checks use the age effect g = 0.

### Checks
| ID | Check | Pass if | Applies to |
|---|---|---|---|
| F1 (003, unchanged) | Model quantile vs published p25/p50/p75/p90 at each published cell (sex, sex×age, sex×BW); max relative error | ≤ 5% in ≥ 90% of cells | L0, L1. For Q, the knots match by construction. That is reported as "construction reproduction, not independent" and not as a pass |
| F1-gen (new, main) | Per sex×BW cell: generate n = 20,000 with BW ~ U[lo, hi + 1), g = 0, bounds and rejection applied; max relative error of generated p25–p90 vs published | ≤ 5% in ≥ 90% of the sex×BW cells | L0, L1, Q (T1 and T2) |
| F1-LOO (new) | Leave out each interior BW cell, rebuild from the rest, predict its four quantiles | Report the share ≤ 5% and ≤ 10%, plus mean relative error (unweighted and n_users-weighted), by quantile, sex and lift. Edge cells are not left out (that would be extrapolation); report them separately as extrapolation errors | L1, Q |
| X3 (new, internal) | Mixture of BW-cell distributions weighted by n_users vs the published sex-level quantiles | REPORT relative errors. This is not independent: the sex-level figures include users without bodyweight | L0, L1, Q |
| F2 (003, now actually run) | Generated p5/p10/p95/p99 under T1 vs T2 (and L0 lognormal) | REPORT. Every value beyond p25–p90 is labelled an assumption | all |
| X1, X2 (003) | unchanged | unchanged | main model |
| D1 (003) | Correlation matrix positive definite. Now **rank-normal-score** correlation of the OpenPowerlifting residuals, R_ns, alongside the 003 Pearson matrix and the Spearman matrix | R_ns positive definite. If not: report the cause and the minimal adjustment, never a silent fix | — |
| C1 (new) | Copula keeps the marginals: generated p10/p25/p50/p75/p90 per lift × sex at λ = 0.75 vs λ = 0 (same people) | Relative difference ≤ 3% in every lift × sex × quantile | main model |
| C2 (new) | Generated log-scale correlation at λ ∈ {0, 0.5, 0.75, 1}, before and after truncation | REPORT | main model |
| G1 (003) | All values > 0 and finite | 100% | all |
| G2 (003 definition kept) | rejections / n | ≤ 0.5%. Also report rejections / (accepted + rejections) and the rejection causes by lift, sex, age band and BW band. Bounds are **not** widened. Draws are capped at 1,000 per person; reaching the cap is an explicit error, not clipping | all |
| G3 (003) | `age_extrapolated` count equals the expected count; `bw_extrapolated` counted per lift | equality | all |

The scenario defaults are λ = 0.75 (conditional default) and AGE_NEAREST.

### Choosing the main model
Considered in this order:
1. F1 / F1-gen pass.
2. F1-LOO and any external error.
3. Tail sensitivity and physical bounds (G2).
4. How easily the model can be explained.

Q is preferred unless its F1-LOO mean error is "clearly worse": greater than 1.25 × L1's (pre-specified). In that case L1 is chosen. If both miss F1-gen, the failure is kept and reported with its cause.

### Age (A3)
- **AGE_NEAREST (main):** g = sex×age-band log-median minus the sex log-median, as in 003. Beyond the covered bands (men 55–64, women 45–64) the nearest band's g is used.
- **AGE_ZERO:** g = 0.
- **AGE_TREND (sensitivity):** a linear extrapolation beyond the coverage, using the slope between the last two covered bands of the same source. It is labelled "own-source trend extrapolation, assumption". No literature value is invented.

The joint age × bodyweight composition of app users is not published, so the marginal-calibrated g can't be identified. It is reported as NOT_EVALUATED. KNHANES bodyweights are never assumed to be the app users' bodyweights.

Each person × lift carries `age_extrapolated`, `bw_extrapolated`, `source` and `model_assumption_id`.

### Participation (A5)
- `latent_e1rm_kg` is generated for everyone and is labelled latent.
- `exercise_participation` and `measurement_available` are **null** (unknown) unless a source with a defined denominator exists.
- `observed_e1rm_kg` is **null**, never 0.
- Check P1: no 0 kg values, and no person silently dropped. Pass = 100%.

---

## B. Caffeine (KNHANES 24RC; the researcher runs it locally)

### Content table v2
- Schema: year, code, name, preparation, quantity_unit, source_id, source_url, source_date, caffeine_mg_per_100g, low, high, match_type, density, serving_size, conversion_basis, confidence, reviewer_note.
- match_type ∈ {exact_domestic, domestic_category, foreign_category, zero_verified, unknown}.
- The table is validated before it is used:
  - No duplicate year × code.
  - No negative values.
  - low ≤ value ≤ high.
  - mg/100 mL is never used without a density.

### Record checks
- **HHMM:** hour 0–23 and minute 0–59. The special codes 8881/8882/8883 are "time unknown".
- **Missing intake amount:** unknown, not 0.
- **Joins:** keyed by year × ID.

Each of these has a test.

### Person status
- confirmed_zero
- positive_estimated
- indeterminate_zero
- incomplete_positive

C_known is a "partial estimate under the current mapping", not a lower bound. C_low and C_high are computed only when every contributing record has an evidenced range.

### Coverage target (a quality target; reported)
- At least 95% of caffeine-possible records have evidence-based content or a verified 0.
- Also reported: record, gram and person coverage over all foods.

### Distribution checks
| ID | Check | Pass if |
|---|---|---|
| B-sel | Candidates: weighted lognormal MLE, weighted gamma MLE, weighted empirical inverse CDF. Selection: fit on 2022, evaluate on 2023 by weighted CDF distance (KS) and quantile error | The candidate with the smallest 2023 KS is chosen. Ties within 0.005 go to the simpler parametric model |
| B-hold | Refit the chosen model on 2022–23 and evaluate on the 2024 holdout (definite-status persons): consumer share | absolute error ≤ 5 percentage points |
| | overall mean mg/day | relative error ≤ 15% |
| | consumer p25 / p50 / p75 / p90 | relative error ≤ 15% for each |
| B-rep | p10, p95, p99, mg/kg, sex × age differences, weighted KS, year-to-year variation | REPORT |

- Indeterminate zeros are excluded from the definite-status denominator. A range scenario (all zero / all positive) is reported.
- If 2024 information was used to build the mapping, that limit is stated.

### Daily events prototype
| ID | Check | Pass if |
|---|---|---|
| E1 | Sum of event amounts = the day's total | within 1e-6 mg |
| E2 | Event amounts | all ≥ 0 |
| E3 | Event hours | valid, 0–23 |

The event count, time bins and the split of amounts come from the observed aggregates only.

---

## C. Whole-body SMM

Main path:
1. Validated BIA → DXA ALST link.
2. Primary-text MRI-based SMM equation.
3. Residual and coefficient uncertainty.
4. Constraint 0 < SMM ≤ FFM.
5. SMM_pct = 100 × SMM / W.

| ID | Check | Pass if |
|---|---|---|
| S0 | The primary text's equation, coefficients, units, sex coding and application range are recorded from the original article | Recorded. Otherwise **BLOCKED** (secondary citations such as 1.13 vs 1.18 are never used) |
| S1 | Equation reproduction on the article's own example or summary values | exact |
| S2 | Input range, unit and sex-code tests | pass |
| S3 | 0 < SMM ≤ FFM; W = FM + FFM | 100% |
| S4 | BIA ALM → DXA ALST link from co-observed KNHANES 2024 (age 40–64): weighted regression, PSU-split cross-validation RMSE, bias, Bland–Altman | REPORT. **BLOCKED** until the researcher obtains the DXA file. Never applied to ages 18–39 without validation |

Without S0 and S4, SMM and SMM_pct are **null with missing_reason = "blocked"**. FFM or ALM is never used in their place.

---

## D. Population model additions (the researcher runs these locally)

| ID | Check | Adopt / pass if |
|---|---|---|
| D-RT | P(BE5 category \| sex, age, log W, PBF): weighted multinomial logistic, fit on 2022 (wt_bia), compared with the current sex × 10-year categorical on 2023 (provisional weight). Metric: weighted log-loss | Adopted only if the 2023 log-loss is lower **and** the generated BE5 shares per sex × 10-year band differ from the current targets by ≤ 2 percentage points. Otherwise the current model stays. Cross-sectional association, not a causal effect |
| D-W | Weight tails: current (H, logW) bivariate normal vs a sex × 10-year empirical-quantile inverse CDF (p5…p95; normal tails) with a Gaussian copula for (H, W). Fit on 2022–23, compare on 2024 p5/p95 | Adopted only if the mean absolute relative error of p5/p95 falls by ≥ 20% **and** the H–W correlation stays within 0.03. Otherwise the current model stays |
| D-int | `generate_population_v2`: the per-module SeedSequence keeps the base population identical when modules are added; provenance is recorded | Base columns identical with and without the extra modules. 100% |
| All 003 population checks (R/H/C) | re-run on the v2 generator | unchanged thresholds |

## Final verdict per workstream

Each workstream is judged separately: strength, caffeine, SMM, and integration. Items the data can't identify are reported as **UNDETERMINED**, which is separate from FAIL:
- Korean representativeness of the three lifts
- latent strength of people who don't perform a lift
- habitual caffeine, training and nutrition
