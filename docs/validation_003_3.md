# FG-P2-003-3 — pre-specified plan

Written 2026-11-29, before any SMM-conditional strength, nutrition joint or v0.4 integration result was seen.

| Item | Value |
|---|---|
| Baseline | main `4253fb39906f574dfe937b3bb92df882b783ad0c` |
| Preserved | 003-2 code, criteria and results (`results/v003_2/`) |
| New outputs | `results/v003_3/` |
| Development seed | 20261129 |
| Final seeds | 20261130–20261204 |
| Persons per seed | n = 20,000 |

The rigour levels L1–L4 follow design document §21.2, and §22 takes precedence where they conflict. Status words are the same as in 003-2: PASS, FAIL, NOT_EVALUATED, BLOCKED, REPORT, PROVISIONAL.

## A. SMM as a direct conditional input to e1RM

**Generation order.** The order becomes base → SMM (provisional P0) → strength → caffeine → nutrition. The per-module SeedSequence children keep their identity:

| Child | Module |
|---|---|
| 0 | base |
| 1 | strength |
| 2 | caffeine |
| 3 | SMM |
| 4 | nutrition (new) |

### Models
- **B0 (reference):** Q_T1, AGE_NEAREST, λ = 0.75, ρ = 0, exactly as in 003-1/2.
- **B2 (SMM-conditional latent score):**
  1. The conditional distribution of log M given (sex, age, W) is estimated from an independent reference draw of the same generator (n = 200,000, seed 99000001). Per sex, a WLS mean is fitted on [1, age, age², log W]; the residual CDF is empirical.
  2. The score is A_M = Φ⁻¹(F̂(log M − μ̂_M)).
  3. The latent score becomes z = r·A_M + L·e, where L·Lᵀ = R_λ − r·rᵀ.
  4. Each lift keeps S_j = Q_j(Φ(z_j) | sex, age, W).
  5. The scenarios are r ∈ {(0,0,0), (0.2,0.2,0.2), (0.4,0.4,0.4)}. These are engineering exploration values (reused from 003-2), **not Korean estimates**.
- **B1 (log-linear β_M):** implemented as an interface only. No co-observed data or body-mass-controlled coefficient was found (A1), so β_M is NOT_EVALUATED and no number is fixed.

### Checks
| ID | Check | Pass if |
|---|---|---|
| A-score | A_M on an independent sample: mean, SD, skewness, share with \|A_M\| > 2, weighted KS against N(0, 1) | \|mean\| ≤ 0.05, \|SD − 1\| ≤ 0.05, KS ≤ 0.02 |
| A-PSD | R_λ − r·rᵀ is positive definite for each sex and each r | PD; otherwise that r is NOT_EVALUATED |
| A-eff | Conditional SMM effect: sex, age, W and the exogenous e fixed (n = 20,000 e draws); A_M set to −1.5 / 0 / +1.5 | r = 0: medians identical. r ≠ 0: medians strictly increase with A_M |
| A-marg | p10–p90 of each lift × sex under r vs r = 0 on the same population | ≤ 3% relative difference |
| A-gen | F1-gen (003-1 definition, cells marginal over SMM) | B0 thresholds hold: ≥ 90% of cells within 5% |
| A-G | G1/G2/G3/P1 under every r | 003-1 thresholds |
| A-prop | corr(A_M, log e1RM residual) under each r; SMM uncertainty passes to strength (the SMM equation residual is part of A_M) | REPORT |
| A-flags | age/BW extrapolation, SMM provenance (scenario, validation) copied to the strength output | 100% present |

## B. Nutrient joint distribution (the researcher runs it; KNHANES N_EN, N_CHO, N_PROT, N_FAT; wt_tot; fit 2022–23, evaluate 2024)

### Data handling
- **Counts:** complete-case counts, non-response, zeros and extremes.
- **Energy check:** E_macro = 4C + 4P + 9F and Δ = E − E_macro are reported. E = E_macro is never enforced, and Δ is not assumed positive.
- **Zeros:** zeros in C, P or F are counted.
  - Share < 0.5%: those person-days are excluded from the composition fit, and the share is reported (policy Z0).
  - Share ≥ 0.5%: a zero-occurrence hurdle is required. If it is missing, the result is NOT_EVALUATED.
  - Small constants are never added.

### Models
- **N1:** per sex, WLS on X = [1, age, age², log W] of y = (log E_macro, log(q_C/q_F), log(q_P/q_F), Δ/E_macro).
  - Residuals are joint. Two residual options are compared:
    - N1-mvn: multivariate normal residuals.
    - N1-emp: a Gaussian copula of normal-scored residuals with empirical residual quantiles p01–p99 and linear tails beyond.
  - Back-transform: q > 0 with Σq = 1, C = q_C·E_macro/4 (and likewise P, F), E = E_macro·(1 + Δ/E_macro). E > 0 is required (redraw).
- **N2:** per sex, WLS on X of log E, log C, log P and log F, with a Gaussian copula of normal-scored residuals and empirical marginal residual quantiles.
- The four variables are never drawn independently, and no real row is copied.

### 2024 holdout checks (engineering targets)
2024 was already used in earlier tasks, so this is a temporal check, not a new independent test.

| ID | Check | Pass if |
|---|---|---|
| N-cell | Per sex (and sex × 10-year band where n ≥ 30): mean, p25, p50, p75, p90 of E, C, P, F, protein g/kg, and energy shares 4C/E_macro, 4P/E_macro, 9F/E_macro | relative error ≤ 15% for each |
| N-corr | Pearson and Spearman correlations among E, C, P, F, per sex | absolute error ≤ 0.10 |
| N-unit | C, P, F, E > 0; Σq = 1 within 1e-9; E_macro = 4C + 4P + 9F within 1e-6 | unit tests |
| N-sel | Choice between N1 and N2 by the number of N-cell/N-corr checks passed on 2024; ties go to N1 (keeps mass and energy consistency explicit) | REPORT |

- Results that miss a threshold are recorded as FAIL. The thresholds are not relaxed.
- Meal events: eating occasions per day, their timing, and each occasion's energy share are taken from 24RC where its nutrient columns exist. Otherwise they are NOT_EVALUATED. Day sums are checked against N_EN.

## C. Integrated generator v0.4

- **Runs:** 6 seeds × 20,000 persons.
- **Base population:** identical to 003-2, compared on its columns.
- **Checks:**
  - B0 vs B2 strength
  - nutrition generated and its checks
  - 0 < SMM ≤ FFM
  - G2
  - caffeine event sums
  - redraw caps
  - flags
- **Sleep:** the SLP_WEEK range is checked. The 003-2 normal draw is unchanged to keep the base identical. Values below 3 h or above 14 h are flagged as `sleep_out_of_range` and their share is reported. No claim is made that those values are valid.
- Nothing here claims a validated Korean digital twin.

## D. Research preparation (documents only)
The output is three documents:
- docs/behavior_input_candidates.md
- docs/dynamics_model_candidates.md
- docs/behavior_intervention_evidence.md

Each also carries the D4 input-output map. Every source carries an access level: FULL_TEXT, ABSTRACT_ONLY or ACCESS_BLOCKED. Each candidate is labelled ADOPT_CANDIDATE, HOLD or REJECT, and direct, transfer or scenario. No f, θ, π or ψ value is fixed.

## Addendum (2026-11-29, after results): nutrition default model
- N-sel picked N2_emp (6/11 cells, against 5/11 for N1_emp).
- The generated Δ/E_macro distribution showed that only N1_emp keeps the observed energy–macronutrient relation. N2_emp and N1_mvn spread Δ several times wider than observed. The KNHANES-based quantiles are kept in the local report only (reports/FG-P2-003-3_report.md).
- Energy consistency is an L1 constraint (design §21.2), so the generator default is **N1_emp**.
- **The researcher confirmed N1_emp on 2026-11-29.**
- N2 stays available as an option.
- The N-cell and N-corr thresholds are unchanged.
