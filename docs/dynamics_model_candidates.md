# Physiology dynamics candidates (FG-P2-003-3 D2)

**Status:** research preparation only. No f or θ is fixed here, and no 52-week simulation is run.

**Outcomes Y (design §22.5):** e1RM for bench press, squat and deadlift; W; SMM; FM. All are in kg.

**Constraints that every candidate must keep (L1):**
- W = FM + FFM.
- 0 < SMM ≤ FFM.
- Muscle gain is never counted twice: once in FFM energy balance and again in SMM hypertrophy.
- Latent e1RM is kept apart from the S03 Epley estimate.

**Inputs a model may use** (FitGraph events and the initial population):
- Meal: kcal, C, P, F, time.
- Workout sets: exercise, kg, reps, RIR/RPE, rest, time.
- Sleep: start, end, minutes.
- Caffeine: mg, time.
- Body measurements.
- The initial W, FM, FFM, ALM, SMM_provisional and latent e1RM.

**Access levels:**
- **FULL_TEXT:** the text was read.
- **ABSTRACT_ONLY:** the PubMed abstract was read through the built-in browser.
- **ACCESS_BLOCKED:** the publisher gate was not passed, and nothing from the source is used.

**Adoption filter (design §22.5).** A candidate must meet all eight criteria:
1. Relevance to the research question.
2. Equation or data verified in the original source.
3. Definitions, units and training conditions match.
4. Inputs computable from FitGraph fields or the initial population.
5. Unobserved terms are identified or kept to a minimum.
6. Numerical reproduction.
7. No double counting.
8. 52-week extrapolation is acceptable.

A criterion that was not checked counts as **not met**.

| Candidate | Access | What was verified | Inputs → outputs | Filter (1–8) | Decision | Evidence class |
|---|---|---|---|---|---|---|
| **Hall et al. 2011, Lancet 378:826** "Quantification of the effect of energy imbalance on bodyweight" (doi 10.1016/S0140-6736(11)60812-X; PMC3880593) + **web appendix** (NIDDK PDF) | FULL_TEXT (main text). Web appendix pages 1–2 read as rendered images | **Appendix equations (1)–(5), as printed:**<br>• (1) ρ_G dG/dt = CI − k_G G², with ρ_G = 17.6 MJ/kg and ~2.7 g water per g glycogen.<br>• (2) dECF/dt = (1/[Na])(ΔNa_diet − ξ_Na(ECF − ECF_init) − ξ_CI(1 − CI/CI_b)), with [Na] = 3.22 mg/ml, ξ_Na = 3000 mg/L/d, ξ_CI = 4000 mg/d.<br>• (3) ρ_F dF/dt = (1 − p)(EI − EE − ρ_G dG/dt) and ρ_L dL/dt = p(EI − EE − ρ_G dG/dt), with **ρ_F = 39.5 MJ/kg, ρ_L = 7.6 MJ/kg** and p = C/(C + F), **C = 10.4 kg × ρ_L/ρ_F**.<br>• (4) Jackson initial F (used only if F is unknown).<br>• (5) EE = K + γ_F F + γ_L L + δ BW + TEF + AT + η_L dL/dt + η_F dF/dt, with **γ_F = 13, γ_L = 92 kJ/kg/day; η_F = 750, η_L = 960 kJ/kg**.<br>**From the appendix text (equation images on later pages not inspected):** TEF = 0.1 (6); AT with β_AT = 0.14, τ_AT = 14 days (7); δ ≈ 30 kJ/kg/day for a sedentary person, derived from PAL 1.5 and Mifflin–St Jeor (8); closed-form EE (9); linearised long-term model (10)–(14). The web simulator is Java. Main-text limit: the effect of exercise on body composition is **not modelled** | EI (kcal → kJ), CI, Na, physical activity δ → F, L, G, ECF, BW | 1 ✓ 2 ✓ (eq. 1–5; 6–9 text only) 3 ✓ 4 ✓ (Meal kcal and carbs; initial F, L from the population) 5 partial (δ per person unidentified; K from the initial balance) 6 ✗ (reproduction pending) 7 needs the SMM link (L contains SMM, water, organs) 8 ✓ (years) | **ADOPT_CANDIDATE** for the W/FM/FFM backbone. Phase 3 must reproduce the published examples. Exercise effects on composition are not in the model and need a separate RT term | direct (energy balance), transfer (Korean adults) |
| **Hall 2010, Am J Physiol Endocrinol Metab 298:E449** (doi 10.1152/ajpendo.00559.2009; PMC2838532) | FULL_TEXT (first ~40%); the appendix tail only via summary | 8 ODEs with dietary C, F and P as inputs. Energy densities ρC 4.18, ρF 9.44, ρP 4.7 kcal/g. Validated on feeding studies. Code linked from NIDDK (no licence found). Limits: intake is an input; individual prediction is unclear | C, F, P (g/day), PA → BW, FM, FFM, glycogen, ECF | 1 ✓ 2 partial 3 ✓ 4 ✓ (meal macros) 5 ✗ (many unobserved states) 6 ✗ 7 risk (glycogen/water vs SMM) 8 ✓ | **HOLD** (alternative to the 2011 model; more states than the outcomes need) | direct |
| **Torres et al. 2018, Eur J Appl Physiol 118:449** "A mathematical model of the effects of resistance exercise-induced muscle hypertrophy on body composition" (doi 10.1007/s00421-017-3787-6) **+ Correction 118:2035** (doi 10.1007/s00421-018-3895-y) | ABSTRACT_ONLY | Extends an energy-balance model with RE-induced hypertrophy of **lean mass (LM)**; fitted to a hypothetical person and to elderly mean data. The correction states **a typo in the LM equation and that the model is not strictly energy balanced** | RE program, diet → LM, FM | 1 ✓ 2 ✗ 3 ✗ (LM, not SMM) 4 unknown 5 unknown 6 ✗ 7 **risk (correction: not energy balanced)** 8 unknown | **HOLD** (full text plus correction needed; must be re-balanced before any use) | transfer |
| **Currier et al. 2023, BJSM 57:1211** Bayesian network meta-analysis (doi 10.1136/bjsports-2023-106807) | ABSTRACT_ONLY | 178 studies (n = 5,097) for strength. Higher load (>80% 1RM), multiset, 3×/week ranked highest for strength: SMD 1.60 (95% CrI 1.38–1.82) vs control. Hypertrophy similar across prescriptions | load, sets, frequency → SMD of strength or size | 1 ✓ 2 ✗ 3 partial (SMD, not kg) 4 ✓ 5 — 6 ✗ 7 — 8 ✗ (trial lengths) | **HOLD.** Prescription ranking only; an SMD is never put into an individual ODE | transfer, scenario |
| **Pelland et al. 2026, Sports Med 56:481** dose–response meta-regressions (doi 10.1007/s40279-025-02344-w; OSF 6z3xu) | ABSTRACT_ONLY; OSF page not readable (JavaScript) | 67 studies, 2,058 participants. **'Fractional' set counting** (indirect set = 0.5) fitted best. Strength rises with volume and frequency with **pronounced diminishing returns**. Adjusted for duration and training status | weekly direct/fractional sets, frequency → strength and hypertrophy change | 1 ✓ 2 ✗ (curve parameters not read) 3 ✓ (sets from WorkoutSet + muscle roles, as in S01) 4 ✓ 5 — 6 ✗ 7 — 8 ✗ | **ADOPT_CANDIDATE (structure)** for the stimulus term: fractional weekly sets per lift with a saturating dose; parameters need the full text or data | transfer |
| **Steele et al. 2023, Res Q Exerc Sport 94:913** "Long-Term Time-Course of Strength Adaptation …" (doi 10.1080/02701367.2022.2070592; OSF jn6ay) | ABSTRACT_ONLY; OSF not readable | 14,690 people (60% female, 48 ± 11 y), **minimal dose: 1×/week, single sets to failure, 6 exercises**, up to 352 weeks. **Linear-log growth** with random intercepts and slopes; plateau by about 1–2 years. Gains about 30–50% in year 1 and about 50–60% at 6 years. Sex, BW and age interactions minimal | time on a fixed protocol → strength (machine exercises) | 1 ✓ 2 partial (form only) 3 ✗ (machines, not the three barbell lifts; one fixed dose) 4 partial 5 ✓ 6 ✗ 7 — 8 ✓ (years) | **ADOPT_CANDIDATE (time-course shape)** for the long-term saturation of latent e1RM; the dose link comes from another source; transfer to barbell lifts is an assumption | transfer |
| **Morton et al. 2018, BJSM 52:376** protein supplementation (doi 10.1136/bjsports-2017-097608) | ABSTRACT_ONLY | 49 RCTs, n = 1,863. Supplementation added **1RM +2.49 kg (0.64–4.33)** and **FFM +0.30 kg (0.09–0.52)**. Breakpoint **1.62 g/kg/day** beyond which there was no further FFM gain. Effect smaller with age, larger in trained people | protein g/kg/day (from Meal) → modifier of adaptation | 1 ✓ 2 ✗ 3 partial (FFM, not SMM) 4 ✓ 5 — 6 ✗ 7 risk (FFM vs SMM) 8 ✗ | **HOLD** (a modifier candidate with a threshold at about 1.6 g/kg/day; mean effects are not individual coefficients) | transfer |
| **Craven et al. 2022, Sports Med 52:2669** acute sleep loss (doi 10.1007/s40279-022-01706-y) | ABSTRACT_ONLY | 69 publications, 227 outcomes. Sleep loss (≤6 h) changed performance by **−7.56% (−11.9 to −3.13)**, about **−0.4% per hour awake** (deprivation and late restriction). AM tasks largely unaffected | sleep minutes and timing → **acute** performance | 1 ✓ (short-term) 2 ✗ 3 partial 4 ✓ (SleepRecord) 5 — 6 ✗ 7 — 8 ✗ (acute only) | **HOLD**, short-term observation layer only. No direct term on long-term growth | direct (acute), scenario (long-term) |
| **Gardiner et al. 2023, Sleep Med Rev 69:101764** caffeine and sleep (doi 10.1016/j.smrv.2023.101764) | ABSTRACT_ONLY | 24 studies. Caffeine reduced total sleep time by **45 min** and sleep efficiency by **7%**. Coffee (107 mg) should be taken **≥ 8.8 h** before bed; a pre-workout serve (217.5 mg) **≥ 13.2 h** before bed | caffeine mg and time → next sleep | 1 partial 2 ✗ 3 ✓ (mg, time) 4 ✓ 5 — 6 ✗ 7 — 8 n/a | **HOLD** (caffeine → sleep link for the behaviour/sleep layer, not a growth term) | direct (acute) |
| **Wang et al. 2025, PLoS One 20:e0337824** fitness–fatigue, mass sport (doi 10.1371/journal.pone.0337824; PMC12674547) | FULL_TEXT (first ~40%) | Modified fitness–fatigue model with parameters a, τa, Ka, f, τf, Kf, C1, C2. 13 students, 12 weeks of **cycling**. Outputs are HR-based loads, not 1RM | external load → HRV/HRR ratios | 1 ✗ 3 ✗ (endurance) | **REJECT** for direct transfer (an endurance model; §22.5 forbids transfer) | — |
| Nature Sci Rep 2022 s41598-022-05392-8 (training-load response modelling); Sports Eng 2020 s12283-020-00337-8 (isometric loading schemes) | ACCESS_BLOCKED | — | — | — | **HOLD** (not read) | — |

## Minimal model proposal for Phase 3 (needs researcher approval, not implemented)

**W / FM / FFM.** The Hall 2011 appendix model, equations (3) and (5) verified as printed.
- Energy densities: 39.5 MJ/kg fat, 7.6 MJ/kg lean.
- Forbes partition: p = C/(C+F), C = 10.4 kg × ρ_L/ρ_F.
- EE terms: γ_F, γ_L, η_F, η_L, TEF, AT and δ·BW.
- The glycogen/ECF early phase (1)–(2) is optional, since W is evaluated weekly.
- The initial F and L come from the generated FM and FFM, not from Jackson's equation (4).
- Alternative: Hall 2010 (macronutrient ODEs). It adds unobserved states and is held.

**SMM.** SMM is part of FFM: SMM = FFM_mass × s, where s changes only through a hypertrophy flow fed by the resistance stimulus.
- That flow is taken out of the lean-mass budget, never added on top of it (mass balance).
- Torres is held until the full text and the correction can be re-balanced.
- Alternative: a fixed SMM/FFM ratio per person, carried from the initial provisional SMM. This makes SMM change track FFM change, with no separate stimulus effect.

**Latent e1RM per lift.** A saturating growth state (Steele linear-log or plateau shape), driven by a stimulus computed from WorkoutSet records.
- Stimulus: weekly fractional sets (Pelland), relative load from kg / latent e1RM, and RIR.
- Protein enters only as a threshold modifier candidate (Morton).
- Sleep and caffeine affect only the acute performance used in observation (Craven, Gardiner), not growth.
- Alternative: a resistance-specific fitness–fatigue model, held until resistance-training parameters are verified.

**Unidentified θ (examples).** For each one, a literature range and an explicit scenario will be needed:
- per-person growth ceiling and time constant
- dose–response curvature
- the SMM share of the lean change
- the PA parameter
- carry-over from non-three-lift exercises to the three lifts (no evidence: scenario only)
EOF
