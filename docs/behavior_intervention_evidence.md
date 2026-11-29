# Analytics-only vs Analytics + AI Guidance: behavioural evidence (FG-P2-003-3 D3)

## Purpose
This document separates two processes:
- **Track A:** a person changes behaviour **on their own** after seeing self-monitoring or analytics results.
- **Track B:** a person **accepts, modifies or rejects** a recommendation and **actually executes** it.

Evidence was prioritised in this order (design §22.4):
1. (a) Feedback only, with behaviour measured.
2. (b) The same feedback plus coaching or recommendations.
3. (c) Choice measured separately from execution, with denominators.

## Rules applied to every source
- A standardised effect size d is never converted into a probability.
- Steps are never converted into sets, kg or kcal.
- Acceptance (a click) is not execution.
- Overall adherence is kept apart from adherence conditional on acceptance.

## Access levels
- **FULL_TEXT:** read.
- **ABSTRACT_ONLY:** the PubMed or publisher abstract was read in the built-in browser on 2026-11-29.
- **ACCESS_BLOCKED:** not read.

## Evidence table

| Source | Access | Design / sample / duration | Information arms | Behaviour measured | Key numbers (as printed) | Denominators | Track | Usable as | Limits for FitGraph |
|---|---|---|---|---|---|---|---|---|---|
| **Feedback meta-analysis**, IJBNPA 2024;21:3 (doi 10.1186/s12966-023-01555-6) | ABSTRACT_ONLY | SR/MA of 19 RCTs (24 articles), 3,261 participants | self-monitoring + feedback vs self-monitoring without feedback (10 studies); human vs algorithm feedback (5); presentation formats (4) | diet, PA, self-monitoring, weight | PA with feedback > without: **d = 0.73 (95% CI 0.09–1.37)**. Human vs algorithm and the format comparisons: mixed, no meta-analysis | per-study (not in the abstract) | A (feedback content) | the existence and direction of a feedback effect; structure only | d is not a probability; brief interventions; high risk of bias; not resistance training |
| **Different degrees of feedback**, IJERPH 2015;12:6561 (doi 10.3390/ijerph120606561) | ABSTRACT_ONLY | RCT, n = 227, 4 weeks | none / pedometer steps / display (steps, MVPA, EE) / display + need-supportive **human coaching** | objective PA | Pedometer > no feedback **early only**. Display = pedometer. **Coaching > display throughout** | n/a | A (self-monitoring alone, a short effect) and B-like (human coaching added) | structure: the analytics-only effect may fade, while added coaching sustains it | human coach, not an LLM; steps |
| **Self-monitoring alone vs added components**, BJSM 2022;56:1366 (doi 10.1136/bjsports-2021-105198) | ABSTRACT_ONLY | SR/MA, 85 RCTs (12,057); 75 in the meta-analysis | self-monitoring (active control) vs **the same self-monitoring + an extra component** | daily steps | **+926 steps/day (651–1201)** post-intervention; **+413 (210–615)** at follow-up. Goal prescription and human counselling (phone/video) > print, web, apps, incentives | 75 studies post / 24 follow-up | **B-vs-A contrast (best design match)** | the B increment exists and shrinks at follow-up; apps < counselling | steps only; counselling ≠ AI recommendation; no accept/execute split |
| **Hatzinger et al.**, Digit Health 2026;12 (doi 10.1177/20552076261435865; PMC13014004) | FULL_TEXT (partial) | 14-day formative trial, N = 37 inactive adults with overweight; 4 arms (intensity goals; affect goals ± recommendation ± savoring) | type/context recommendations on 25% of scheduled-PA days | self-reported recommendation following; Fitbit wear | Recommendation followed (self-report) **43.0% (0–92%)**: context recs 61.6%, type recs 22.2%. Scheduled PA performed 64.2% | **shown counts not reported; accept/modify/reject not recorded** | B (execution) | weak: execution is lower for prescriptive "type" recommendations than for context recommendations | tiny, self-reported, no acceptance step |
| **Intention–behaviour gap**, BJSM 2023;57:1265 (doi 10.1136/bjsports-2022-106640) | ABSTRACT_ONLY | MA of 25 samples, N = 29,600 | (intention profiles) | PA vs intention | non-intenders 26.0%; non-intenders who acted 4.2%; **unsuccessful intenders 33.0%**; successful 38.7%. **Gap = 47.6% of intenders** | intenders | the B decision→execution step (also A's self-plan → execution) | structural: intention/acceptance is not execution; a gap near 50% is plausible | general PA, not a FitGraph recommendation; not to be used as the FitGraph acceptance rate |
| **Simulated generative-AI exercise advice**, Behav Sci 2026;16(11):2136 (MDPI) | ABSTRACT_ONLY | within-participant vignette task, 812 students, 6,496 decisions | correct vs incorrect advice × reason present/absent; choices: follow / modify / reject / verify | **stated** choices (no execution) | correct advice adopted **85.0%**, incorrect **18.8%**. A reason raised correct adoption 79.2 → 90.7% and lowered incorrect adoption 21.7 → 15.9% (interaction OR 3.936, CI 3.018–5.132) | decisions | B decision D (accept/modify/reject) | **D depends on advice quality and the explanation**, which supports modelling D as quality-sensitive | hypothetical vignettes, students, no execution |
| **HeartSteps**, Ann Behav Med 2019;53:573 (doi 10.1093/abm/kay067; PMC6401341) | FULL_TEXT (partial) | micro-randomised trial, 37 analysed, 42 days, 5 decision points/day | tailored suggestion vs none | objective 30-min steps | any suggestion: **+14% (e^b 1.14, CI 0.99–1.31)**. Day 1: **+66%**. Decline **≈2% per day**, indistinguishable from 0 by **day 28** | 6,061 available decision points | B (repeated recommendations, habituation) | structure: the per-prompt effect decays with repeated exposure | steps within 30 min; not resistance training |
| **El Mistiri et al.**, IEEE OJCS 2025;4:83 (PMC12230519) | FULL_TEXT (partial) | system identification and hybrid MPC, one participant (Just Walk) | SCT fluid-analogy ODE; regularised ARX | steps/day | NRMSE fit 28.07% overall | one person | structure for h/π | a candidate dynamic-model form only | n = 1; steps |
| **Byeon et al.**, Nutr Res Pract 2025;19:799 (PMC12518745) | FULL_TEXT (partial) | KNHANES 2019–21, NCI usual-intake method | — | intake | One-day vs usual P5–P95 spans: energy 838–3,659 vs 1,142–3,056 kcal; protein 26–153 vs 42–120 g | — | baseline π0 (diet) | evidence that **within-person day-to-day variance is large** in Korean data | variance ratios not printed (taken from KNHANES 2009); population usual intake, not individual autocorrelation |
| GLOBEM (PhysioNet, doi 10.13026/r9s1-s711) | credentialed (not accessed) | 4 cohorts of US undergraduates, 10 weeks/year | — | sleep and steps features | — | — | π0 variation (sleep) | needs CITI training and a data-use agreement (researcher decision) | US students |

## What the evidence identifies (and what it does not)

**Track A.**
- Self-monitoring or feedback alone changes behaviour (d = 0.73 for PA).
- The effect can fade within weeks (the 2015 RCT).
- None of the sources gives resistance-training, diet, sleep or caffeine change probabilities, so ψ_A stays **L3 scenario**.
- Analytics-only people must still be able to change behaviour, including in harmful directions.

**Track B.**
- Adding components to the same self-monitoring adds a moderate increment, which shrinks at follow-up (BJSM 2022).
- Human counselling beat apps in that comparison.
- Decisions depend on advice quality and on whether a reason is given (vignettes).
- Execution falls well short of intention (gap ≈ 48%).
- Repeated prompts habituate (HeartSteps ≈ 2%/day).
- No source measures accept/modify/reject **and** execution of real AI resistance-training recommendations together. P(D) and P(execute | D) for FitGraph are **unidentified** and stay as **L3 scenario ranges**, informed only structurally.

**FitGraph itself already records:**
- D: RecommendationEvent viewed / accepted / modified / rejected.
- Execution: RecommendationExecutionAssessment, which compares the recorded sets with the chosen option.

These are the observables a future pilot would calibrate against.

## Common policy candidate (design §22.4)
- u_base ~ π0(· | observed records, time, environment, person traits)
- u_self ~ πA(· | u_base, the Analytics insight actually received, records; ψ_A). This step is used in both arms.
- In B only: D ~ Categorical(accept, modify, reject | Guidance item content, quality signals such as reason and fit to the observed history, context; ψ_G).
- u_actual ~ π(· | u_self, D, target, execution level ~ Beta/Bernoulli with ψ_exec, fatigue or habituation with ψ_hab).

**Tests to design** (no implementation in this task):
1. Same inputs and common random numbers with an empty or ignored recommendation: B reduces exactly to A.
2. Analytics outputs are identical for identical histories.
3. The decision model sees only observed records, never the latent truth or the future.
4. Acceptance never adds a physiology bonus. Outcomes may get worse after acceptance.
5. The A and B behaviour effects are not double-counted: B's change is applied on top of u_self, not added to a separate analytics effect.
