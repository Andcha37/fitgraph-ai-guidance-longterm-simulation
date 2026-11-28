# Evidence Registry — FG-P2-003 (strength, caffeine, whole-body SMM)

Checked 2026-11-29. Lists only publicly documented facts about each source. It contains no KNHANES-derived numbers.
**Status:** CONFIRMED = license and contents checked on the official page · PENDING = needs download or confirmation · HOLD = do not use until clarified.

## 1. Strength (barbell bench press, back squat, deadlift)
| Source | What it is | License (checked where) | Population / n | Strength definition | Conditioning available | Same-person joint? | Role | Status |
|---|---|---|---|---|---|---|---|---|
| GymStreak `b5_strength_standards.csv` | Estimated 1RM percentiles p25/p50/p75/p90, in kg and as a bodyweight multiple | CC BY 4.0 (stated on the gymstreak.com/research/strength-standards and /how-lifters-train pages) | App users Dec 2019–Sep 2026, n=149,299 lifters; every row has ≥100 lifters | **Epley from the best logged set of 1–10 reps in the last 12 months**. This matches FitGraph S03 (Epley, 1–10 reps). Bodyweight comes from the profile | Splits by sex, by sex × age band (18–24, 25–34, 35–44, 45–54, 55+) and by sex × 10 kg bodyweight band. **No age × bodyweight joint** | No: marginal percentiles only | Primary candidate for initial e1RM marginals | DOWNLOADED 2026-11-29. Coverage gap: no 55+ band, and women only up to 35–44, so older ages are uncovered |
| GymStreak training-behaviour CSVs (`q2_rep_*`, `q4_sets_per_exercise`, `q5_weekly_frequency*`, `b4_*`, `q4_session_length`) | Aggregate reps per set, sets per exercise, workouts per week, session length | CC BY 4.0 (same page) | Same app users | — | Partly by sex and age | — | Training-pattern priors (reps, sets, frequency) for the behaviour model; fills part of the "training log" gap | DOWNLOADED (18 files) |
| Hardy Strength Progression Report CSV (`hardy.app/strength-report-data.csv`) | Aggregate lift percentiles, milestone times, e1RM gain by month | **No license stated**; the page asks for citation only | App users who logged the lift in ≥3 workouts (bench about 6,500) | Mixed: "has lifted X for ≥1 rep" plus e1RM | **No bodyweight, age or sex** | No | Cross-check only | HOLD until the terms are clarified |
| OpenPowerlifting `openpowerlifting-latest.zip` | Meet results (Best3Squat/Bench/Deadlift), sex, age, bodyweight, equipment, federation | Public domain (opl-csv data service page, "Data Licensing") | Competitors worldwide; 4.08M rows, 164 MB; revision 8f6b8c6a, 2026-11-27 | Actual competition 1RM, **not e1RM**. Equipment and rules vary | Sex, age, bodyweight, equipment | **Yes**: same lifter, three lifts | Between-lift dependence (with strong selection bias) and upper-tail checks. Not the population upper bound | DOWNLOADED (rev 8f6b8c6a) |
| Zenodo 10.5281/zenodo.3253731 (Aalborg) | 3–7RM weight and reps for 15 exercises, plus descriptives | CC BY 4.0 (record page) | 28 healthy adults; sex, age, weight, height, %fat, training experience 0–5 years, sessions/week | 3–7RM tests (not 1RM) | Individual level | Yes (if the three lifts are among the 15) | Rep–load relation; within-person lift ratios (small n) | DOWNLOADED: **bench press only** among the three lifts; %fat is BMI-derived. Role limited to bench rep–load and bench/bodyweight |
| Jukic et al. 2023 (figshare 10.6084/m9.figshare.c.6821987) | 1RM plus repetitions to failure | Article CC BY 4.0; **dataset license not confirmed** | 46 trained adults (15 women) | Measured 1RM | — | — | Rep–load relation | HOLD |
| Korean studies (Asian J Kinesiol #670 men's college students n=35; Sogang thesis, untrained women aged 30–40 n=104; KSEP 2007 men) | Bench, squat, deadlift 1RM or estimation equations | Article terms vary; only published aggregates may be used | Small, specific samples | Measured 1RM / RM-based | Limited | Possibly | Plausibility check for Korean adults, not calibration | PENDING (full texts) |
| KNHANES grip (GS_mea_r/l_1/2) | Handgrip, two trials per hand | Academic use under the KNHANES pledge | Representative; 2022 age 10+, 2024 age 40+ (2023 65+ only) | Grip kg (max of trials) | Sex, age, height, weight, FFM, ALM | — | Korean strength **anchor**. Not converted to 1RM (no data measures both) | Code added (fit v0.2.0); researcher re-run pending |
| 국민체력100 API | Fitness-centre measurements including grip | 이용허락범위 제한 없음 (data.go.kr) | Participants of certification centres (not a probability sample) | Grip, relative grip | Age, sex | — | Supplementary check only | Not used yet |
| Steele et al., OSF osf.io/jn6ay (fit20) | Long-term strength records | To check | Facility clients | Machine-based | — | — | Later phase (state transition), not initial strength | Deferred |

Rules carried into modelling:
- A measured 1RM is never recomputed with Epley and is never pooled with e1RM.
- A missing or unperformed lift is never treated as 0 kg.
- Correlations between lifts in athletes are not transferred to the general population as-is.

## 2. Caffeine
| Item | Finding | Status |
|---|---|---|
| KNHANES 24RC file | `HN22_24RC`, `HN23_24RC`, `HN24_24RC` (one row per food item). Fields: ID, N_FCODE (5-digit food code), NF_INTK (g), N_MEAL_T (HHMM; 8881/8882 am/pm, 8883 unknown), N_MEAL, N_KINDG1 (21 = beverages), N_FCODE3, NF_INTK3. Base variables and weights are included (guide §4-2-1, p.226–228) | Researcher download needed |
| Food-code book | 2022–2024 영양조사 코드자료집: 식품코드, 식품코드명 and 농진청식품코드 (국가표준식품성분표 10th revision). **No caffeine column** | Have it locally; a 205-code candidate template was built (local only) |
| Caffeine content sources | USDA FoodData Central (CC0) has caffeine (mg/100 g). MFDS caffeine analyses of major source foods (2014; used in published KNHANES studies). 국가표준식품성분표: caffeine field and licence not confirmed | FDC SR Legacy CSV downloaded (CC0); MFDS tables PENDING |
| Prior Korean estimates (for plausibility only) | Adults: 41.97 mg/day (KNHANES 2013–2016 study); 67.8 mg/day (MFDS 2015, KNHANES 2010–2012) | Literature |
| Usual intake | One day per person in KNHANES. Within-person variance needs repeat-recall studies (e.g., the 2001–2002 national survey 2-day subsample; KNHANES-based ensemble method, Eur J Clin Nutr 2022) | Not identifiable from current data |

## 3. Whole-body skeletal muscle mass (SMM)
| Candidate | Notes | Status |
|---|---|---|
| Kim et al. 2002, Am J Clin Nutr 76:378 (DXA ALST → MRI SMM) | n=321, multiethnic; six equations. Coefficients are quoted differently in secondary sources (1.13 vs 1.18), so the primary text is needed | PENDING (primary text) |
| Kim et al. 2004, J Appl Physiol 97:655 (IMAT-free SMM from DXA) | Used by Heymsfield 2020 (Frontiers) for NHANES-based SMM | PENDING |
| Janssen et al. 2000, J Appl Physiol 89:465 (BIA → MRI SMM) | Needs whole-body resistance, which KNHANES doesn't provide. Underestimates SMM in Asians | Not applicable |
| Korean KNHANES 2008–2011 DXA-based equations (Nutr Res Pract 2021) | Predict ASM and LBM from anthropometry. Not whole-body SMM | Supporting only |
| KNHANES 2024 DXA (40+) | Separate DB; DXA ALST (DW_*_LN − BMC) could link InBody ALM to DXA ALST in 40–64 | Researcher decision |

Rule: ALM and FFM are not substituted for whole-body SMM. SMM stays **undetermined** until an equation is verified from its primary text and its applicability (InBody ALM vs DXA ALST, Korean adults) is assessed.
