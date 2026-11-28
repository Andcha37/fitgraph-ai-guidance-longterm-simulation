# Strength (e1RM) model — pre-specified criteria (FG-P2-003 Task B)

Written **2026-11-29, before any strength distribution was fitted or compared.** These criteria don't change after the results are seen.
The existing population criteria (docs/validation_criteria.md) are not changed.

Scope: initial latent e1RM for the barbell bench press, back squat and deadlift.
- **Marginal source:** GymStreak `b5_strength_standards.csv` (Epley, best 1–10-rep set in the last 12 months; app users; CC BY 4.0).
- **Dependence source:** OpenPowerlifting (measured competition 1RM; athletes).

## F. Fit to published quantiles (per lift × sex × published band)
| ID | Check | Pass if |
|---|---|---|
| F1 | Lognormal fitted to p25/p50/p75/p90: the largest relative error at those four points | ≤ 5% in at least 90% of cells |
| F2 | Compare lognormal with the quantile-interpolation inverse CDF | Report only. Four quantiles can't identify the tails beyond p90 or below p25, so the tail is labelled an assumption |

## X. Cross-split consistency (an internal check, not independent)
GymStreak publishes sex × age and sex × bodyweight splits separately, with no joint split. The model combines them under an **assumption**: on the log scale, age and bodyweight effects add independently.
| ID | Check | Pass if |
|---|---|---|
| X1 | Integrate the generated e1RM over the generated (KNHANES) bodyweights within sex, restricted to the age range GymStreak covers; compare its median with GymStreak's sex-level median | Report the ratio. It is NOT expected to equal 1, because KNHANES and GymStreak have different bodyweight and age mixes. Flag if outside 0.8–1.25 |
| X2 | Monotonicity: median e1RM by bodyweight band, at a fixed age | Non-decreasing with bodyweight in at least 90% of adjacent band pairs (from the published data, not the model) |

## D. Between-lift dependence (OpenPowerlifting)
| ID | Check | Pass if |
|---|---|---|
| D1 | Within-sex correlations of log lifts, after residualizing on log bodyweight and age; 3 × 3 matrix | Positive definite. Report the values. They are an **athlete** dependence and are not assumed to hold for app users or KNHANES |
| D2 | Sensitivity | The generator supports scaling the residual correlation by a factor λ ∈ {1.0, 0.75, 0.5}. λ = 1 is the primary setting, labelled "athlete-derived" |

## G. Generator constraints
| ID | Check | Pass if |
|---|---|---|
| G1 | e1RM > 0 and finite for every generated person | 100% |
| G2 | Ratio to bodyweight within plausible bounds (bench 0.1–2.5, squat 0.15–3.5, deadlift 0.15–4.0 × bodyweight) | ≥ 99.5% of draws (draws outside are rejected, and the rejection rate is reported) |
| G3 | Age coverage: people outside the age range GymStreak covers (men 55–64; women 45–64) | Marked `age_extrapolated=True` and counted. Not silently treated as covered |

## Representativeness
Passing these checks supports only one claim: the generator reproduces the GymStreak app-user e1RM marginals, conditional on sex and bodyweight, with an assumed age adjustment, and an athlete-derived dependence between lifts. It **does not** establish Korean resistance-training participants' strength. That transfer stays unverified, and the KNHANES grip comparison is the only Korean anchor.
