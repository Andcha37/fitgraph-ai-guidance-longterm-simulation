# FG-P2-003-2 — pre-specified plan (written 2026-11-29, before any SMM, body-strength or caffeine-v2b result)

- **Baseline:** main `ef7d3888ed21bcc4cc25df5c7891777af97e7919`.
- **Preserved:** the 003-1 code, criteria and results (`results/v003_1/`).
- **New outputs:** `results/v003_2/`.
- **Seeds:** development seed 20261129; final seeds 20261130–20261204; n = 20,000 each.
- **Status words:** as in validation_003_1.md (PASS / FAIL / NOT_EVALUATED / BLOCKED / REPORT), plus:
  - **PROVISIONAL:** an estimate produced under an explicit, unvalidated transfer assumption.
  - **VERIFIED:** a value validated on co-observed data. Not available in this task.

## Evidence used, and how far it could be checked by Claude (2026-11-29)

| Source | Use | Check status |
|---|---|---|
| Kim et al. 2002, AJCN 76:378, Table 2: M1 SM = 1.19·ALST − 1.01 (SEE 1.63); M2 SM = 1.17·ALST − 0.02·age + 0.35 (SEE 1.58); M3 SM = 1.13·ALST − 0.02·age + 0.61·sex + 0.97 (SEE 1.58); sex male = 1, female = 0; BMI < 35 | M3 is the main equation; M1 and M2 are comparisons | Coefficients come from the researcher (ChatGPT's reading of Table 2). Claude could not open the article (HTTP 403, subscription), so the transcription is **not independently verified**. The abstract (Europe PMC) agrees on n = 321/93, BMI < 35, R² 0.96, SEE 1.63/1.58/1.58 |
| McCarthy et al. 2023, Sci Rep 13:2590 (PMC9929067), Table 3: SM = 1.12·ALM − 0.63 (final, n = 475); development model 1.12·ALM − 0.67 with validation RMSE 1.74 kg, R² 0.93. Caucasian adults, Hologic QDR 4500A, whole-body MRI SM | Comparison of the mean prediction only. Its RMSE is not used as an SEE | Verified from the open text |
| Kim et al. 2004 as tabulated by McCarthy 2023 (Table 4): SM = 1.18·ALM − 0.03·age − 0.14 (IMAT-free SM, n = 270, Lunar DPX) | Comparison of the mean only (different SM definition) | Verified as printed in McCarthy 2023, a secondary table |
| Yoo et al. 2026, JKMS 41:e256 (KNHANES 2024, InBody 970 vs Lunar Prodigy, ≥ 50 y): mean ASM, BIA vs DXA, by age group; text values 50–54: 23.77 vs 23.10; 55–59: 23.41 vs 22.64 | P1 link offset d (BIA − DXA) | Verified from the open text. **No sex-specific means, no SD and no limits of agreement** are reported. 60–64 is not given numerically; the 70–74 sentence is internally inconsistent and is not used |
| Ha et al. 2024, J Bone Metab 31:219 (PMC11416876) | Not used numerically | Its conversion equations are on z-scores, not kg; differences appear only in figures |
| PMC9323664 (Korean BIA–DXA 2022) | Not used | Not accessible (bot challenge) |
| Zhao 2013 (PMC3538629) | Not used | Not reviewed numerically; Chinese adults are not treated as Korean |

## C. SMM scenarios

Main formula: SMM_est = M3(ALST, age, sex) + e_eq, where e_eq ~ N(0, 1.58²). Borrowing the article's SEE as the individual prediction residual is an assumption. The ALM generator already carries its own residual, so no extra measurement error is added.

| Scenario | ALST input | Status |
|---|---|---|
| P0 | ALST = BIA ALM (identity assumption, δ = 0; not a claim that the two methods agree) | PROVISIONAL, validation = UNVALIDATED_TRANSFER |
| P1 | ALST = BIA ALM − d(age). d is the KNHANES 2024 InBody 970 − Lunar Prodigy mean ASM difference: 0.67 kg at 50–54, 0.77 kg at 55–59. Slope 1, common to both sexes (the paper gives no sex split) | PROVISIONAL. Applied only at ages 50–59 |
| P1_EXT | Same, with d = 0.72 kg (mean of the two bands) at every age 18–64. Ages outside 50–59 are flagged `link_extrapolated` | PROVISIONAL, sensitivity |
| P2 | Co-observed KNHANES 2024 DXA link (fit_bia_dxa_link) | **BLOCKED** (file not obtained) |

- σ_link is UNDETERMINED (no SD or limits of agreement were reported), so P1 changes only the mean, and the error-correlation sensitivity is NOT_EVALUATED.
- The verified columns `SMM_kg` and `SMM_pct` stay null. Provisional values go to `SMM_est_provisional_kg` and `SMM_pct_provisional` with source, link, validation and coverage flags.

| ID | Check | Pass if |
|---|---|---|
| S-fix | Hand-calculated value: M3(ALST = 25, age = 30, male) | = 29.23 kg (±0.005) |
| S-unit | Sex coding (male = 1, female = 0), invalid sex code raises; negative or non-finite ALST raises | tests pass |
| S3 | 0 < SMM_est ≤ FFM for every generated person; at most 1,000 redraws, otherwise error; redraw share reported | 100% |
| S3b | SMM_pct = 100·SMM/W; identity W = FM + FFM unchanged | within rounding (0.02) |
| S-cov | BMI ≥ 35 flagged (`smm_bmi_out_of_range`); P1 ages outside 50–59 flagged | flags = expected counts |
| S-cmp | Mean difference P0 − P1, M3 − M1/M2/McCarthy/Kim2004, overall and by sex × age band | REPORT (equation and assumption spread, not validation) |
| S-stab | Mean and p5/p50/p95 of SMM_est across the 5 final seeds | REPORT with MC SE |

## A+. Strength and body composition (sensitivity only)

### KNHANES 2022 grip analysis (researcher runs it)
Per sex, survey-weighted (wt_bia) regressions of log(grip):

| Model | Predictors |
|---|---|
| M0 | age, log W, H |
| M1 | M0 + ALM |
| M2 | M0 + FFM |
| M3 | M1 + RT-frequency indicators |

Reported for each:
- PSU-grouped 5-fold CV RMSE.
- Partial R² of the added terms.
- VIF and condition number.
- Association of the residual (given age, W, H and ALM) with RT frequency.

Grip relations are not presented as bench, squat or deadlift coefficients.

### Body-score copula
- A_i is the normal score of the conditional lean-mass residual: A = −(PBF − PBF_hat)/σ_PBF, i.e., the FFM residual given sex, age, height and weight. Checked against N(0, 1) by mean, SD, skewness, and share beyond ±2.
- Z_new = ρ·A·**1** + L_ρ·ε, where L_ρ·L_ρᵀ = R_λ − ρ²·**1 1ᵀ** (λ = 0.75) and ρ ∈ {0, 0.2, 0.4}.
- A ρ whose R_λ − ρ²·**1 1ᵀ** is not positive definite is NOT_EVALUATED.
- ρ = 0 stays the default. Neither ρ = 0.2 nor ρ = 0.4 is promoted, because no validated co-observed strength data exist.

| ID | Check | Pass if |
|---|---|---|
| B1 | PSD of R_λ − ρ²·**1 1ᵀ** for each sex and ρ | positive definite, otherwise NOT_EVALUATED |
| B2 | Marginals preserved: p10/p25/p50/p75/p90 of each lift × sex at ρ vs ρ = 0 | relative difference ≤ 3% |
| B3 | Generated corr(A, log e1RM residual) and between-lift correlations, before and after truncation | REPORT |
| B4 | G1/G2/G3/P1 of 003-1 at each ρ | same thresholds |
| B5 | Medians by RT-frequency category and by FFM-residual tertile, for each ρ | REPORT (assumption effect, not evidence) |

## B+. Caffeine with domestic evidence

Domestic values are used only where the source, basis and unit are confirmed:
- K-FIND item D220-748080000-0075, "커피_아메리카노 핫(HOT)": 42.50 mg per 100 g, collected 2025-01-02, reference date 2026-09-29.
- Rows from the K-FIND DB download, once the researcher has downloaded it.

KCA values (americano 125 mg/cup, cold brew 212 mg/cup, coffee mix 41.9–53.8 mg/stick, latte mix 25.0–47.3 mg/stick) could not be opened by Claude. They are used only as **comparison ranges**, never converted to mg/100 g.

| ID | Check | Pass if |
|---|---|---|
| K1 | A per-cup or per-stick value without a confirmed g per serving is not converted (test); mL is not converted without a density (003-1 test) | tests pass |
| K2 | Content table v2b validates (003-1 rules) | pass |
| K3 | Before/after mapping comparison: consumer share, mean, quantiles, time bins, and weighted share and caffeine contribution by match_type | REPORT |
| K4 | 003-1 B-hold criteria re-run for the domestic mapping | same thresholds. Reported as a re-use of 2024, not a new independent test |

## Integration
The CLI options are explicit:
- `--smm-scenario {none,P0,P1,P1_EXT}`
- `--caffeine-scenario <label>`
- `--strength-dependence {athlete,body_rho_0.2,body_rho_0.4}`

The per-module RNG streams stay separate. A test checks that the base, strength and caffeine columns are unchanged when the SMM scenario changes. The 003-1 population, strength and caffeine checks are re-run unchanged.
