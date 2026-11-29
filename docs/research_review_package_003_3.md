# FG-P2-003-3 D4 — researcher review package: input–output map and Phase 3/4 decisions

The chain this package covers runs:

> initial population → FitGraph events → physiology inputs → Y = (e1RM ×3, W, SMM, FM) → observed records → Analytics / Guidance → behaviour choice and execution

**Sources:**
- docs/behavior_input_candidates.md (D1)
- docs/dynamics_model_candidates.md (D2)
- docs/behavior_intervention_evidence.md (D3)

**Rigour levels:**
- **L1:** constraint.
- **L2:** evidence-based.
- **L3:** uncertainty scenario.
- **L4:** excluded.

## Map

| From | To | Relation / formula (candidate) | Unit | Evidence grade | Data needed | Validation plan | Decision |
|---|---|---|---|---|---|---|---|
| Initial W, FM, FFM, ALM (KNHANES model) | physiology state y(0) | copied | kg | L2 (KNHANES BIA 2022–24) | — | 003 R/H/C checks (PASS) | adopted |
| Initial SMM | y(0).SMM | Kim 2002 M3 with the P0 identity link (provisional) | kg | L2 transfer (coefficients researcher-provided; P2 blocked) | 2024 DXA (P2); primary-text check | S-fix, S3 (PASS) | adopted as PROVISIONAL |
| Initial latent e1RM | y(0).e1RM | Q_T1 (B0); B2 SMM score (exploratory) | kg | L2 transfer (GymStreak/OPL); B2 = L3 | co-observed SMM–strength data | F1-gen, G2, A-checks (PASS) | B0 default |
| Daily kcal, C, P, F | Meal events | N1/N2 joint day model, split over 24RC eating occasions | kcal, g | L2 (KNHANES 2022–23; 2024 temporal check) | usual-intake variance (not identified) | N-cell / N-corr | see nutrition result |
| Caffeine day | CaffeineIntake events | 003-2 events | mg | L2 | — | event sums (PASS) | adopted |
| Sleep | SleepRecord | mean SLP_WEEK; 2024 clock times for timing | min | L2 (mean) / L3 (daily variation) | longitudinal sleep (GLOBEM credentialed) | range flags | mean adopted; variation L3 |
| Weekly RT frequency | WorkoutSession schedule | BE5_1 category → sessions/week; day-of-week from GymStreak q5 | sessions | L2 (aggregates) / L3 (person schedules) | individual logs (none) | distribution match | Phase 4 |
| Sets / reps / load | WorkoutSet | GymStreak reps and sets; load = f(observed e1RM history, reps, RIR); non-three-lift loads empirical or scenario | kg, count | L2 (aggregates) / L3 | — | SHACL, DB CHECK | Phase 4 |
| Meal kcal + PA | W, FM, FFM | Hall 2011 appendix eq. (3), (5): Forbes p = C/(C+F), C = 10.4 kg·ρL/ρF; ρF 39.5, ρL 7.6 MJ/kg; γF 13, γL 92 kJ/kg/d; ηF 750, ηL 960 kJ/kg | kg | L2 (equations verified; δ per person L3) | — | reproduce Hall's published trajectories; mass and energy balance | Phase 3 ADOPT_CANDIDATE |
| RT stimulus | SMM | hypertrophy flow inside the FFM budget (Torres HOLD) or a fixed SMM/FFM share | kg | L3 | Torres full text + correction | mass balance (no double counting) | Phase 3 decision |
| RT stimulus (fractional sets, relative load, frequency) | latent e1RM | saturating growth (Steele shape) × dose term (Pelland structure) | kg | L2 structure / L3 parameters | Pelland/Steele full text or OSF data | reproduce published curves; 52-week extrapolation check | Phase 3 ADOPT_CANDIDATE (structure) |
| Protein g/kg/day | adaptation modifier | threshold near 1.6 g/kg/day (Morton) | g/kg | L3 | — | sensitivity | HOLD |
| Sleep loss / time awake | acute performance (observation only) | −7.56% average; about −0.4%/h awake | % | L2 (acute) | — | — | HOLD (observation layer) |
| Caffeine mg and time | next sleep | −45 min total sleep; ≥ 8.8 h rule for 107 mg | min | L2 (acute) | — | — | HOLD (behaviour/sleep layer) |
| latent Y | BodyMeasurement, sets | measurement error; S03 Epley e1RM from recorded sets | kg | L3 (error model) | device error literature | latent vs observed separation tests | Phase 4/5 |
| Records | Analytics (S01–S08) / Guidance (B only) | the real FitGraph pipeline | — | L1 | — | identical analytics for identical histories | Phase 5 |
| Insight (A, B) | u_self | πA with ψ_A | — | L3 (Track A evidence is direction-only) | FitGraph pilot | the A path is never forced to be passive | Phase 4 |
| Guidance item (B) | D, execution | D ~ Cat(accept/modify/reject \| quality, reason, fit); execution ~ ψ_exec; habituation ψ_hab | — | L3 (structure from vignettes, HeartSteps, intention gap) | FitGraph RecommendationEvent + ExecutionAssessment pilot | B → A reduction test; no double counting | Phase 4 |
| Experience, skill, prior logs, genotype, hormones, fibre type, personality | — | excluded | — | L4 | — | — | excluded |

## Proposed order and minimal models

### Phase 3 (physiology)
1. **W / FM / FFM.** Implement the Hall 2011 appendix model (equations verified) and reproduce its published examples (energy and mass balance tests).
2. **Latent e1RM.** Implement a saturating growth state with a fractional-set dose term (structure from Pelland and Steele); reproduce the published curve shapes.
   - Alternative: resistance-specific fitness–fatigue, held until parameters are verified.
3. **SMM.** Choose between a hypertrophy flow inside the FFM budget and a fixed SMM/FFM share.
   - The fixed share is the minimal model. Torres is the alternative once its full text and correction are re-balanced.
4. **Coupling tests.** No double counting; 52-week extrapolation report.

### Phase 4 (behaviour)
1. **π0 for each event type.** Built from KNHANES and GymStreak aggregates, using only conditionals that co-observed data support; within-person variation is L3.
2. **Analytics-only change πA.** L3 ranges.
3. **Guidance decision D and execution, with habituation.** L3 ranges with the structures above.
4. **Equivalence tests.**

## Researcher decisions needed
1. Physiology core: Hall 2011 (minimal) or Hall 2010 (macronutrient ODE).
2. SMM change: fixed SMM/FFM share (minimal) or hypertrophy flow (Torres-type, after the full text).
3. e1RM growth: saturating plus fractional-set dose (minimal) or resistance fitness–fatigue.
4. Assessment protocol: latent e1RM primary, S03 e1RM secondary (as proposed earlier). Confirm, along with the measurement schedule.
5. Protein, sleep and caffeine: observation-layer only (minimal) or long-term modifiers (scenario).
6. ψ ranges: whether to run a small FitGraph pilot (real users or researchers) to observe accept/modify/reject and execution, or to keep pure L3 scenarios.
7. Data access, which needs the researcher:
   - Torres, Pelland and Steele full texts (library)
   - Pelland/Steele OSF data (licence check)
   - GLOBEM credentialing
   - 2024 KNHANES DXA (P2)
