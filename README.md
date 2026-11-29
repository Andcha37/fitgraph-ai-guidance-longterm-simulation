# FitGraph AI Guidance Long-Term Simulation

Research code for the graduation project **"FitGraph | AI Guidance 장기 시뮬레이션 연구"**.

**Research question:** Can people understand their own data and environment, and use that understanding to change their future in an optimized direction?

The study clones each virtual person into two worlds and follows them for 52 weeks. In one world the person gets **Analytics only**; in the other, **Analytics + AI Guidance**. Both worlds share the same physiology and behaviour models, and the study compares outcomes (e1RM, skeletal muscle, fat mass, body-fat %) as a paired counterfactual Monte Carlo experiment. The study doesn't assume Guidance helps. It observes how different people's futures diverge.

This repository is separate from the FitGraph service repository on purpose: this code never changes the service, ontology or DB.

## Current phase
| Task | Scope | Status |
|---|---|---|
| FG-P2-001 | Korean resistance-training population: KNHANES 2022–2024 aggregate audit | Done; conditionally reviewed |
| FG-P2-002 | Joint distribution model, unobserved-variable research, baseline virtual-population generator and validation | Conditionally reviewed |
| FG-P2-003 | Bench/squat/deadlift e1RM model, KNHANES grip, caffeine pipeline, validation reporting | Partly done; conditionally reviewed |
| FG-P2-003-1 | Strength model v2 (quantile interpolation, rank copula), caffeine v2, SMM gate, integrated generator | Reviewed by ChatGPT |
| FG-P2-003-2 | Provisional whole-body SMM (Kim 2002 M3; P0/P1/P1_EXT; P2 blocked), body-score strength sensitivity, domestic caffeine mapping, grip–body analysis | Conditionally reviewed |
| FG-P2-003-3 | SMM-conditional strength (B2 exploratory, B0 default), KNHANES joint macronutrient model, generator v0.4, Phase 3/4 research preparation (D1–D4 documents) | Submitted for review |

Population: Korean adults aged 18–64, both sexes, who did resistance training on ≥1 day in the past week (KNHANES `BE5_1` ∈ {2..6}).

## Layout
| Path | What |
|---|---|
| `src/fitgraph_knhanes_audit.py` | Aggregate-only audit of KNHANES 제9기 (weights, pooling, strata, design-based SE) |
| `src/fitgraph_knhanes_model_fit.py` | Aggregate-only fit of the conditional population model's parameters |
| `src/population_generator.py` | Seeded virtual-population generator. It reads fitted parameters only, never raw data |
| `src/validate_population.py` | Validation against the pre-specified criteria |
| `src/strength_model.py`, `src/strength_report.py` | FG-P2-003 strength model (L0), kept unchanged for reproduction |
| `src/strength_model_v2.py`, `src/strength_report_v2.py` | Strength v2: Q / L1 / L0 marginals, age scenarios, rank normal-score Gaussian copula, capped rejection, participation fields (null) |
| `src/caffeine_v2.py` | Caffeine content table v2 (build), KNHANES 24RC day-level aggregates and distribution selection/holdout (run, researcher), day-level draws |
| `src/smm_model.py` | Whole-body SMM path; BLOCKED until the primary-text equation and the BIA→DXA link are verified |
| `src/fitgraph_knhanes_popfit_v2.py` | Researcher-run: training-frequency multinomial logistic and bodyweight-tail comparison |
| `src/generate_population_v2.py` | Integrated generator (base → strength → caffeine → SMM) with per-module RNG streams and provenance |
| `src/dashboard_003_1.py` | Local HTML dashboard (003-1) |
| `src/report_003_2.py`, `src/integration_003_2.py` | 003-2 SMM and body-strength checks; integrated runs, before/after and dashboard |
| `src/strength_conditional_smm.py` | SMM as a direct conditional input to latent e1RM (B0 / B2 / B1 interface) |
| `src/nutrition_joint.py`, `src/fitgraph_knhanes_nutrition_joint.py` | Joint daily macronutrient model (N1 compositional / N2 copula) and the researcher-run KNHANES fit with 2024 check |
| `src/integration_003_3.py` | 003-3 checks, generator v0.4 runs and dashboard |
| `docs/behavior_input_candidates.md`, `docs/dynamics_model_candidates.md`, `docs/behavior_intervention_evidence.md`, `docs/research_review_package_003_3.md` | FitGraph event contract, physiology candidates, behaviour evidence, Phase 3/4 review package |
| `src/fitgraph_knhanes_grip_bodycomp.py` | Researcher-run: KNHANES 2022 grip vs ALM/FFM/training frequency |
| `config/knhanes_variables.json` | Variables, weights and pooling rules, with citations to the official 이용지침서 |
| `docs/validation_criteria.md` | Validation criteria, written before any results were seen |
| `docs/strength_validation_criteria.md`, `docs/validation_003_1.md` | Pre-specified criteria for FG-P2-003 and FG-P2-003-1 |
| `tests/` | Unit tests on **synthetic random data only** |

## Data handling rules
- **No KNHANES raw data, results or derived parameters are in this repository.** Raw files stay in a local folder outside the repo. The scripts refuse a `--data-dir` inside the repo, and `.gitignore` blocks data file types and `results/`.
- KNHANES raw data comes from the 질병관리청 국민건강영양조사 portal, after the user agrees to the 이행서약서 and 보안서약서. It may be used for statistical analysis only. Anyone reproducing this work has to obtain the data themselves.
  Citation: 국민건강영양조사, 2022–2024, 질병관리청.
- The researcher runs the raw-data scripts locally. Their outputs are aggregate-only: cells with fewer than 30 unweighted respondents are suppressed, and min/max values and IDs are never written.

## Reproduce
```
python src/fitgraph_knhanes_audit.py --data-dir <KNHANES_DIR> --years 2022 2023 2024 --out results/knhanes_audit.json
python src/fitgraph_knhanes_model_fit.py --data-dir <KNHANES_DIR> --out results/knhanes_model_params.json
python src/validate_population.py --params results/knhanes_model_params.json --audit results/knhanes_audit.json --out results/population_validation.json
python src/population_generator.py --params results/knhanes_model_params.json --n 10000 --seed 20261129 --out results/virtual_population.csv
```

FG-P2-003-1 (public data steps run directly; KNHANES steps run by the researcher):
```
python src/strength_model_v2.py --gymstreak <EXT>/gymstreak/b5_strength_standards.csv --opl-zip <EXT>/openpowerlifting/openpowerlifting-latest.zip
python src/strength_report_v2.py
python src/caffeine_v2.py build --codebook-dir <KNHANES_GUIDE_DIR> --fdc-zip <EXT>/usda_fdc/FoodData_Central_sr_legacy_food_csv_2018-04.zip
python src/caffeine_v2.py run --data-dir <KNHANES_DIR>
python src/fitgraph_knhanes_popfit_v2.py --data-dir <KNHANES_DIR>
python src/smm_model.py
python src/generate_population_v2.py --params results/knhanes_model_params.json --strength results/v003_1/strength_params_v2.json --caffeine results/v003_1/caffeine_validation_v2.json --n 20000 --seed 20261130 --out results/v003_1/virtual_population_v2.csv
python src/generate_population_v2.py --demo --n 200 --out results/v003_1/demo_population_v2.csv
python src/dashboard_003_1.py
```

FG-P2-003-2:
```
python src/caffeine_v2.py build-v2b
python src/caffeine_v2.py run --data-dir <KNHANES_DIR> --content-set USDA=local/caffeine_content_v2.csv DOMESTIC=local/caffeine_content_v2b_mid.csv DOMESTIC_LOW=local/caffeine_content_v2b_low.csv DOMESTIC_HIGH=local/caffeine_content_v2b_high.csv --out results/v003_2/caffeine_validation_v2b.json
python src/fitgraph_knhanes_grip_bodycomp.py --data-dir <KNHANES_DIR>
python src/report_003_2.py
python src/integration_003_2.py
python src/generate_population_v2.py --params results/knhanes_model_params.json --strength results/v003_1/strength_params_v2.json --caffeine results/v003_2/caffeine_validation_v2b.json --caffeine-scenario DOMESTIC_BREWED --smm-scenario P0 --strength-dependence athlete --n 20000 --seed 20261130 --out results/v003_2/virtual_population.csv
```

FG-P2-003-3:
```
python src/fitgraph_knhanes_nutrition_joint.py --data-dir <KNHANES_DIR>
python src/integration_003_3.py
python src/generate_population_v2.py --params results/knhanes_model_params.json --strength results/v003_1/strength_params_v2.json --caffeine results/v003_2/caffeine_validation_v2b.json --caffeine-scenario DOMESTIC_BREWED --nutrition results/v003_3/nutrition_joint.json --nutrition-model N1 --smm-conditional results/v003_3/smm_conditional_model.json --strength-dependence athlete --n 20000 --seed 20261130 --out results/v003_3/virtual_population.csv
```

## Tests
```
python -m unittest discover -s tests -v
```
