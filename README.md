# FitGraph AI Guidance Long-Term Simulation

Research code for the graduation project **"FitGraph | AI Guidance 장기 시뮬레이션 연구"**.

**Research question:** Can people understand their own data and environment, and use that understanding to change their future in an optimized direction?

The study clones each virtual person into two worlds and follows them for 52 weeks. In one world the person gets **Analytics only**; in the other, **Analytics + AI Guidance**. Both worlds share the same physiology and behaviour models, and the study compares outcomes (e1RM, skeletal muscle, fat mass, body-fat %) as a paired counterfactual Monte Carlo experiment. The study doesn't assume Guidance helps. It observes how different people's futures diverge.

This repository is separate from the FitGraph service repository on purpose: this code never changes the service, ontology or DB.

## Current phase
| Task | Scope | Status |
|---|---|---|
| FG-P2-001 | Korean resistance-training population: KNHANES 2022–2024 aggregate audit | Done; conditionally reviewed |
| FG-P2-002 | Joint distribution model, unobserved-variable research, baseline virtual-population generator and validation | In progress |

Population: Korean adults aged 18–64, both sexes, who did resistance training on ≥1 day in the past week (KNHANES `BE5_1` ∈ {2..6}).

## Layout
| Path | What |
|---|---|
| `src/fitgraph_knhanes_audit.py` | Aggregate-only audit of KNHANES 제9기 (weights, pooling, strata, design-based SE) |
| `src/fitgraph_knhanes_model_fit.py` | Aggregate-only fit of the conditional population model's parameters |
| `src/population_generator.py` | Seeded virtual-population generator. It reads fitted parameters only, never raw data |
| `src/validate_population.py` | Validation against the pre-specified criteria |
| `config/knhanes_variables.json` | Variables, weights and pooling rules, with citations to the official 이용지침서 |
| `docs/validation_criteria.md` | Validation criteria, written before any results were seen |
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

## Tests
```
python -m unittest discover -s tests -v
```
