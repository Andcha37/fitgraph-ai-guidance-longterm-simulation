# Population Validation — pre-specified criteria (FG-P2-002 Task D)

Written **2026-11-29, before any generated population was compared with real aggregates.**
These criteria don't change after the results are seen. If a criterion turns out to be
ill-posed, that is reported as such, and the criterion itself stays as written.

Targets come only from aggregate files: `results/knhanes_audit.json` and
`results/knhanes_model_params.json`. Generated data is drawn only from the fitted parameters.
"MC SE" means the Monte Carlo standard error of the generated statistic, at n = 20,000 by default.

## R. Reproduction (fitting statistics reproduced; NOT independent evidence)
| ID | Statistic | Pass if |
|---|---|---|
| R1 | Male share | \|gen − target\| ≤ 2·SE_target + 3·MC SE |
| R2 | Sex × 5-year-band shares (18 cells) | every cell passes the R1 rule |
| R3 | Mean height and weight per sex × 10-year band (16 cell-variables) | \|z\| < 3 using SE = sqrt(SE_target² + MC SE²), with SE_target from the audit's pooled by_stratum |
| R4 | BE5_1 shares per sex × 10-year band (40 cell-levels) | \|diff\| ≤ 3·sqrt(p(1−p)/n_gen_cell) + 0.01 |
| R5 | Within-sex height–weight correlation | \|diff\| ≤ 0.05 |
| R6 | Mean body-fat % per sex vs 2022 audit | \|z\| < 3 |

Why these thresholds: reproduction checks that the code implements the fitted model. Allowing 3 SE keeps the false alarm rate low across about 80 comparisons.

## H. Held-out (independent check of the modelling assumptions)
| ID | Setup | Statistic | Pass if |
|---|---|---|---|
| H1 | (H, logW) fitted on 2022–2023 only | Mean height and weight per sex × 10-year band vs the 2024 audit (16 cell-variables) | at least 75% of cells have \|z\| < 2, and none has \|z\| > 4 |
| H2 | same | Weight p5 / p50 / p95 per sex vs the 2024 audit | p50 within 2 kg; p5 and p95 within 4 kg |
| H3 | Body-fat % model fitted on 2022 (wt_bia) | Mean body-fat % per sex × 10-year band vs the 2023 audit (2023 weight is provisional) | at least 75% of cells have \|z\| < 2 |
| H4 | same | Mean body-fat % for 40–64 per sex vs the 2024 audit (provisional weight) | \|z\| < 2 |

Why these thresholds: a well-specified model should give |z| < 2 for about 95% of cells under pure sampling noise. 75% allows for real year-to-year change, which the guide notes for some items. A |z| > 4 signals misspecification.

## C. Constraints (must hold exactly or nearly)
| ID | Check | Pass if |
|---|---|---|
| C1 | FM + FFM = W | max abs error < 0.05 kg (rounding only) |
| C2 | ALM ≤ FFM | 100% (the generator caps it; report how many were capped) |
| C3 | Rejection rate for height/weight and body-fat % limits | < 1% each |
| C4 | Body-fat % within the 3–60 range, height within 130–210 cm, weight within 30–200 kg | 100% |

## Representativeness claim
Passing these checks supports only this claim: the generator reproduces the weighted KNHANES 2022–2024 distribution of the listed variables for Korean adults aged 18–64 who did resistance training on ≥1 day in the past week. It doesn't validate unobserved variables, longitudinal behaviour, or individual-level realism.

## Addendum — 2026-11-29 (FG-P2-003 Task D), written before running
These additions only change how results are reported. The criteria above are unchanged.
- Every check now reports the number of cells it evaluated. A cell whose target is missing or suppressed is reported as **NOT EVALUATED** and never counts as a pass.
- Holdout scope is labelled. H1 and H2 are **full** holdouts. H3 and H4 are **partial**, because the (H, W) inputs come from a pooled fit that includes the target year.
- **H4_full** (new, full holdout): (H, W) fitted on 2022–2023 and PBF fitted on 2022, compared with 2024 ages 40–64 per sex. Pass if |z| < 2.
- Report-only diagnostics (no pass/fail):
  - how many ALM draws were capped at FFM, and how many were non-positive
  - how many weekly sleep draws fell below 4 h or above 11 h, and the sleep range
  - which BE5_1 levels were filled from suppressed cells, and the fill rule
