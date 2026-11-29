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

---

## 4. FG-P2-003-1 updates (2026-11-29)

### Strength: candidate sources checked in FG-P2-003-1 (A1)
| Source | What was checked | Status / use |
|---|---|---|
| GymStreak b5 (CC BY 4.0) | Re-audited: 16 columns, 78 rows, no duplicate split × lift × sex × band, all quantile rows positive and strictly increasing (no ties), n_users per cell. The bodyweight-band cells (10 kg) are what Q interpolates | Main marginal source (Q model). Users appear in several lifts and splits, so cells are not independent samples. Values are app best-set e1RM observations, not the current 1RM |
| GymStreak b3w (top exercises by group) | Share of users who logged bench press, by country and sex (e.g., overall 19.6%; squat and deadlift appear only in some top-25 lists) | **Not used** for participation. App-user share; Korea not a listed country; the denominator is app users with logged sets |
| OpenPowerlifting 2026-11-28 | Raw SBD, all three lifts > 0, age 18–64, BW > 0. 858,515 entries; 42,565 entries carry the " #n" same-name disambiguation suffix; 10 names with conflicting sex excluded; first meet per lifter → 301,522 lifters (men 202,917, women 98,605). Rank normal-score residual correlation added | Dependence only (athletes). Not a population upper bound |
| Strength Level (strengthlevel.com/data-licensing) | License page: deriving standards, ratios or rankings from its values is not permitted without a license; no public bulk data | **Not used** |
| "Hardy Strength Report" | No downloadable dataset or license found | **Not used** (not obtainable) |
| Korean measured studies | Candidates found: a Sogang University graduate thesis (untrained women in their 30s–40s, n=104, 1RM of bench/deadlift/squat among 7 lifts) and an Asian J Kinesiol article (male university students, n=35, three-lift 1RM prediction). Neither file nor data license has been obtained | **Pending.** The primary texts are needed to confirm the lifts, protocol and summary statistics. They can only serve as Korean comparison points (small, selected samples), not for fitting |
| KNHANES grip | Unchanged | A Korean anchor only; never converted to e1RM |

### Caffeine (B1)
| Source | Checked | Status |
|---|---|---|
| MFDS K-FIND 식품영양성분 DB (various.foodsafetykorea.go.kr/nutrient) | Site reachable. 통합 DB (data.go.kr 15100070) column list has **no caffeine**. 15047698 (548 음식, XLSX) says "이용허락범위 제한 없음", but its column list wasn't visible. The K-FIND "식품영양성분 DB" Excel download (원재료, 가공식품, 음식) may include more nutrients, but it has to be downloaded to check | **Needs researcher approval to download.** No domestic value is used yet |
| Korea Consumer Agency coffee test (news citation: americano 34 mg/100 mL, range 25–51) | Secondary news only; per-mL basis | Not used (mL basis without density, secondary source) |
| USDA FDC SR Legacy (CC0) | v2 adds explicit rules for chocolate snacks, chocolate milk, iced-tea mixes, Mountain Dew, and herbal/grain infusions (zero by composition) | `foreign_category`, confidence low; researcher review pending |

### SMM (C)
| Source | Checked | Status |
|---|---|---|
| Kim et al. 2002 AJCN 76:378 | Only the abstract was accessible (Europe PMC: not open access). Abstract: MRI reference; BMI < 35; development n=321, validation n=93; model 1 (ALST) R²=0.96, SEE=1.63 kg; models 2–3 SEE=1.58 kg | **BLOCKED**: the coefficients need the primary full text (researcher library access) |
| Kim 2004 (IMAT-free SMM), 2023 MRI–DXA cross-validation (Sci Rep 2023, s41598-023-29827-y; open access) | Not yet read in full | Pending |
| KNHANES 2024 DXA (separate DB, age 40+) | Not obtained | **BLOCKED**: researcher download and terms check |

---

## 5. FG-P2-003-2 updates (2026-11-29)

| Source | Use | Status |
|---|---|---|
| Kim 2002 AJCN Table 2. M1 1.19·ALST−1.01 (SEE 1.63); M2 1.17·ALST−0.02·age+0.35 (SEE 1.58); M3 1.13·ALST−0.02·age+0.61·sex+0.97 (SEE 1.58); male=1 | M3 is the main provisional SMM equation | Coefficients provided by the researcher. Claude got HTTP 403 again on ajcn.nutrition.org and ScienceDirect, so the transcription is **not independently verified**. The abstract agrees on n, BMI<35 and SEE |
| McCarthy 2023 Sci Rep 13:2590 (PMC9929067) | Comparison: SM = 1.12·ALM−0.63 (final, n=475; dev RMSE 1.74, R² 0.93); Caucasian, Hologic | Verified from the open text |
| Kim 2004 as printed in McCarthy 2023 Table 4 | Comparison: SM = 1.18·ALM−0.03·age−0.14 (IMAT-free SM) | Secondary table |
| Yoo 2026 JKMS 41:e256 (KNHANES 2024, ≥50 y, InBody 970 vs Lunar Prodigy) | P1 offsets from mean ASM, BIA−DXA: 50–54: 23.77−23.10 = 0.67 kg; 55–59: 23.41−22.64 = 0.77 kg | Verified. No sex split, SD or limits of agreement. 60–64 is not given; the 70–74 sentence is inconsistent and not used |
| Ha 2024 J Bone Metab (PMC11416876) | Not used | Its equations are on z-scores |
| PMC9323664 | Not used | Not accessible |
| K-FIND D220-748080000-0075 (americano HOT, Caffe Tiamo) | 42.50 mg/100 g mapped to code 15087 (domestic_category) | Verified on the K-FIND page |
| KCA coffee-mix test (regular 41.9–53.8 mg/stick) | Coffee-mix codes: 349–448 mg/100 g (12 g/stick conversion basis; how it was derived is recorded in the local report); mid 399 = range-centre assumption; low/high scenarios | KCA page not opened by Claude (script-rendered); the values are researcher-provided |
| KCA americano 125 mg/cup, cold brew 212 mg/cup, latte mix 25.0–47.3 mg/stick | Comparison only | No confirmed serving weight, so not converted |
| MFDS 통합식품영양성분정보 CSV (data.go.kr; downloaded by the researcher) | Checked: no caffeine column | Not used |

---

## 6. FG-P2-003-3 — SMM and strength (A1)

Abstracts were read on PubMed through the built-in browser on 2026-11-29. Direct fetches were blocked by a cookie or reCAPTCHA wall.

| Source | Sample | Body-composition measure | Strength measure | Statistic | Usable as a body-mass-controlled SMM coefficient? |
|---|---|---|---|---|---|
| Brechue & Abe-type study, J Sports Med Phys Fitness 2013;53(4):409-14 (PMID 23828289) — ABSTRACT_ONLY | 20 elite male powerlifters (4 world champions) | Whole-body SMM from ultrasound-derived prediction equations | Competition SQ, BP, DL | Simple r: SMM vs SQ 0.93, BP 0.88, DL 0.84. SQ/SMM and BP/SMM ratios constant across 56–145 kg classes. DL/SMM vs DL r = −0.47 | **No.** These are correlations, not adjusted for body mass. Elite athletes only. At most a structural hint that strength scales roughly with SMM (ratio constancy) |
| Ferland et al., J Sports Med Phys Fitness 2020;60(3):407-16 (PMID 31663317) — ABSTRACT_ONLY | 15 drug-free classic powerlifters (9 M, 6 F) | DXA lean tissue, arm/leg mass, BMC, BMD | Competition SQ, BP, DL | Pearson r: lean tissue 0.61–0.95 | **No.** It is lean mass (not SMM), simple correlations, n = 15 |
| JFMK 2021;6(1):17 (PMC7930971, doi 10.3390/jfmk6010017) — ABSTRACT_ONLY | 16 M / 14 F athletes | LBM; muscle thickness by ultrasound | 1RM BP, DL, SQ | Sex comparisons adjusted for LBM | **No.** LBM, not SMM; no coefficient |
| JFMK 2023;8(1):19 (PMC9944492) — ABSTRACT_ONLY | 19 M / 17 F trained | Lean mass, height | 1RM SQ, BP; AMRAP at 60% | Lean mass and height r ≥ 0.66 with 1RM | **No.** Correlations |
| JFMK 2024;9(2):89 (PMC11130886) — ABSTRACT_ONLY | 8 M / 3 F powerlifters, 12 weeks | LBM; quadriceps CSA | 1RM SQ, BP, DL | 1RM–LBM r > 0.75; Δ1RM correlated with ΔLBM | **No.** LBM; n = 11 |

**Conclusion.** No co-observed whole-body SMM and three-lift data, and no coefficient adjusted for body mass, sex or age, were found.
- β_M (B1) is NOT_EVALUATED, and B2 empirical calibration is NOT_EVALUATED.
- B2 r ∈ {0.2, 0.4} remain engineering exploration values. B0 (r = 0) stays the default.
- ALM, FFM, LBM and SMM are not interchangeable, and athlete results are not transferred to Korean adults.
