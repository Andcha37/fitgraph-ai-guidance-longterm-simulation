# Behaviour input contract (FG-P2-003-3 D1)

## Scope and sources

**Service code.** Andcha37/fitgraph, commit `602179bbf073be0213c83fa940fd2df254314e9f`, Ontology 1.6.0. It was read without checkout (`git show`), and nothing in the service was changed. Files read:
- `backend/app/models/__init__.py`
- `models/guidance.py`
- `semantic/ontology/modules/{lifestyle,exercise,measurement,temporal,provenance}.ttl`
- `semantic/ontology/shapes.ttl`
- `seed/taxonomy.py`
- `guidance/assessment.py`
- `scenarios/registry.py`

**Rules that apply to every event:**
- Every synthetic event carries ProvenanceMixin `source_type="synthetic"` and `is_synthetic=True` (RDF `fg:isSynthetic`, `fg:sourceType`).
- "No record" is not "nothing happened". Absence means something only when a DayStatus row exists (`complete_log` or `confirmed_none`).
- Initial-population variables (sex, age, height, latent e1RM, provisional SMM) are simulator-internal. They are **not** User ORM fields.

**Status of this document.** It is a contract and model-selection table. The time-series generator is built only after Phase 4 is approved.

## Event contract

### SleepRecord → fg:SleepEpisode

| Field | DB constraint | RDF predicate | Unit | Required | Resolution | Generation source | Unidentified |
|---|---|---|---|---|---|---|---|
| sleep_start | TS, not null | fg:startedAt (SHACL min 1, max 1, xsd:dateTime) | local datetime | yes | minute | KNHANES 2024 bed time (BP16_11–14 clock times, 2024 only); 2022–23 have only average hours | night-to-night variation, weekday/weekend pattern for 2022–23 |
| sleep_end | TS; CHECK sleep_end > sleep_start | fg:endedAt (min 1, max 1) | datetime | yes | minute | KNHANES 2024 wake time | same |
| total_sleep_min | float, nullable | fg:sleepDurationMin (min 1, 0–1440) | min | derived if null | minute | KNHANES BP16_1/2 report sleep *duration*; 2024 clock times give **time in bed**. The two are kept apart | sleep efficiency (no KNHANES source) |
| quality | int 1–5, nullable | fg:sleepQuality | 1–5 | no | — | none | — |
| method | 'self_report' \| 'wearable' \| 'app' | fg:sleepRecordMethod | — | yes | — | scenario constant | — |

**Initial conditioning:** sex × 10-year band mean sleep (SLP_WEEK, generator). Values below 3 h or above 14 h are flagged (`sleep_out_of_range`; its share is reported in the local report).

**Date boundary:** an episode belongs to the wake date.

### Meal → fg:Meal (an fg:IntakeEvent)

| Field | DB constraint | RDF predicate | Unit | Required | Generation source | Unidentified |
|---|---|---|---|---|---|---|
| eaten_at | TS, not null | fg:occurredAt (IntakeEvent; check the exact converter predicate before Phase 4) | datetime | yes | 24RC N_MEAL_T eating occasions (`meal_events` in `nutrition_joint.json`: occasions per day, time bins, energy share per bin) | day-to-day variation of timing |
| energy_kcal, carbs_g, protein_g, fat_g | float ≥ 0 or null | fg:energyKcal, fg:carbsG, fg:proteinG, fg:fatG | kcal, g | null = not recorded | FG-P2-003-3 joint day model (N1/N2) split over occasions. **Occasion sums must equal the day totals.** Splitting needs the 24RC per-occasion energy shares; macro shares per occasion are a further check | usual intake and within-person variance (single-day recall). The Korean usual vs one-day spread (Byeon 2025) shows that variance exists, but its ratio is not reported |
| nutrient_source | label \| database \| estimate \| user | — | — | no | scenario | — |

### CaffeineIntake → fg:CaffeineIntake

| Field | DB constraint | RDF predicate | Unit | Required | Generation source |
|---|---|---|---|---|---|
| consumed_at | TS | fg:occurredAt (SHACL min/max 1) | datetime | yes | 003-2 day events (count, hour bins, ordered shares) |
| kind | coffee \| espresso \| tea \| energy_drink \| pre_workout \| other | fg:intakeKind | — | yes | mapped from the food-code group (planned) |
| caffeine_mg | 0–2000 or null (null = amount unknown, 0 = decaf) | fg:caffeineMg (0–2000) | mg | no | event amounts summing to the day total (tested) |

**Temporal links.** The service derives `fg:caffeineBeforeSession` and `fg:sleepBeforeSession` itself, by rule (temporal module). The simulator does not write these.

**Caffeine → sleep link.** Gardiner 2023 (abstract) supports this link. A caffeine → long-term adaptation link has no evidence, so no such term is added.

### WorkoutSession / WorkoutSet → fg:ExerciseSession / fg:ExerciseSet

| Field | DB constraint | RDF predicate | Unit | Required | Generation source | Unidentified |
|---|---|---|---|---|---|---|
| started_at, ended_at | ended_at ≥ started_at | fg:startedAt (min 1), fg:endedAt | datetime | started_at yes | weekly frequency from KNHANES BE5_1 (1–5+ days); day-of-week and session length from GymStreak aggregates (q4, q5) | person-specific schedules and autocorrelation (aggregates only) |
| session_type | 'resistance' | fg:sessionType | — | yes | constant | — |
| exercise_id | FK to the catalog (24 system exercises) | fg:performedExercise (min/max 1) | — | yes | GymStreak top exercises by sex (b3w), restricted to the 24-exercise catalog. **The three lifts are never forced** | exercise choice per person |
| set_index | ≥ 1 | fg:setIndex | — | yes | sets per exercise: GymStreak q4 (median 3; 52% exactly 3, 37% exactly 4) | — |
| weight_kg | 0–1000 or **NULL = unloaded (never 0 kg)**; dumbbell kg per implement (implements = 2); machine_stack is not free weight | fg:weightKg | kg | no | three lifts: latent e1RM × relative load (Epley inverse for the chosen reps and RIR), **using only the observed history, not the latent truth** (no leakage). Other exercises: **no conversion ratio exists**, so their loads are a separate empirical/scenario distribution | load progression for non-three-lift exercises |
| reps | 0–1000 | fg:reps (min 1) | count | yes | GymStreak b2/q2 rep distributions by sex and lift (median 10; share 1–5 reps 11–18%) | — |
| set_type | working \| warmup \| drop \| failure | fg:setType (SHACL in list) | — | yes | warm-up share: scenario | — |
| rir / rpe / rpe_scale | rir 0–20; rpe 1–10; scale 'fg-set-effort-10-v1' | fg:rir, fg:rpe, fg:rpeScale | — | no | not identified: scenario, and allowed to be missing (S04 records missingness) | entirely |
| rest_seconds | ≥ 0 | fg:restSeconds | s | no | not identified: scenario | entirely |
| performed_at | TS | — | datetime | no | within the session | — |

### BodyMeasurement → fg:BodyCompositionMeasurement

| Field | DB constraint | RDF predicate | Notes |
|---|---|---|---|
| measured_at | TS | fg:occurredAt | measurement schedule not decided (§22.6) |
| weight_kg | 0–500 | fg:bodyWeightKg | the latent W plus measurement error (model needed) |
| skeletal_muscle_kg | ≥ 0 | fg:skeletalMuscleKg | **an observation of SMM** (BIA device output), separate from the latent provisional SMM |
| body_fat_kg, body_fat_pct | pct 0–100 | fg:bodyFatKg, fg:bodyFatPct | pct may be derived |
| measurement_method, device_*, posture, fasting_status, recent_exercise | enumerations | fg:measurementMethod … | measurement conditions (S08). Synthetic default: 'bia', standing, fasted or unknown |

### DayStatus → fg:DayStatement (fg:CompleteLogDay / fg:ConfirmedNoneDay)

| Field | Values |
|---|---|
| local_date | — |
| domain | caffeine \| sleep \| nutrition \| workout \| body |
| status | complete_log \| confirmed_none |

**Constraint:** UNIQUE(user, date, domain).

**Generation:** a recording-completeness process separate from behaviour (scenario). It decides whether an absence is meaningful.

### Recommendation and execution (B only)

| Table | Fields | What it represents |
|---|---|---|
| Recommendation | items (next_session_plan with exercise options: weight_kg, reps, reps_max, sets, rest_seconds), valid_from / valid_until, status ok \| partial \| abstained, evidence_bundle | the real LLM Guidance output |
| RecommendationEvent | event ∈ {viewed, accepted, modified, rejected, noted} | the decision D |
| RecommendationLink | session_id | the session the user links to an item |
| RecommendationExecutionAssessment | status ∈ {goal_met, modified_plan_met, partial, attempted_below_target, confirmed_not_done, unverified, not_applicable}; reason ∈ {condition, pain, schedule, equipment, other} | actual execution, computed from the recorded sets. **Accepting is never treated as doing** |

## Example synthetic day (illustrative values; validation contract)

```json
{"sleep": {"sleep_start": "2026-03-02T23:40+09:00", "sleep_end": "2026-03-03T06:55+09:00", "total_sleep_min": 405, "method": "self_report", "is_synthetic": true},
 "meals": [{"eaten_at": "2026-03-03T07:30+09:00", "energy_kcal": 520, "carbs_g": 80, "protein_g": 22, "fat_g": 12},
           {"eaten_at": "2026-03-03T12:20+09:00", "energy_kcal": 830, "carbs_g": 115, "protein_g": 35, "fat_g": 25}],
 "caffeine": [{"consumed_at": "2026-03-03T09:10+09:00", "kind": "coffee", "caffeine_mg": 153}],
 "workout": {"started_at": "2026-03-03T19:00+09:00", "ended_at": "2026-03-03T20:05+09:00",
             "sets": [{"exercise": "back_squat", "set_index": 1, "weight_kg": 60, "reps": 10, "set_type": "working", "rir": null}]},
 "day_status": [{"domain": "caffeine", "status": "complete_log"}]}
```

**Validation contract (planned tests):**
- DB CHECK and SHACL pass (sleep order; set weight 0–1000 or NULL; RIR/RPE ranges).
- Meal and caffeine events sum to the generated day totals.
- No set precedes its session.
- Latent and observed values are separate.
- Missing ≠ zero.
- No historical (pre-start) workout records are generated. If records are too few, S01–S08 hold rules apply, or a common run-in period is used.
