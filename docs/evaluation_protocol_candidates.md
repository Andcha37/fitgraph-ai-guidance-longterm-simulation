# Strength evaluation protocol: candidates (FG-P2-003-1, A5)

**Status:** for the researcher to decide. Nothing is implemented beyond the data fields.

Both arms of the 52-week A/B comparison must be evaluated on the same lifts in the same way. The initial generator keeps four quantities apart:

| Field | Meaning | Current value |
|---|---|---|
| `latent_e1rm_<lift>_kg` | Latent capability under the GymStreak-based model | generated for everyone |
| `exercise_participation_<lift>` | Whether the person currently performs the lift | null (unknown). No source with a defined denominator for Korean adults |
| `measurement_available_<lift>` | Whether a valid record exists to compute e1RM | null (unknown) |
| `observed_e1rm_<lift>_kg` | e1RM computed from the person's records (FitGraph S03 rule) | null. Never 0 |

## Candidates

**(a) Standardized latent assessment inside the simulator**
- At fixed weeks (e.g., 0, 12, 26, 52), both arms are evaluated on the latent e1RM of all three lifts.
- Pros:
  - Same lifts and same timing for everyone.
  - Non-performers are not silently dropped.
- Cons:
  - It measures a model quantity, not something a FitGraph user would record.
  - Its validity rests on the physiology model (Phase 3/4).

**(b) Record-based e1RM**
- e1RM comes from simulated training records under the FitGraph S03 rule: Epley, non-warm-up sets of 1–10 reps, positive load.
- Only lifts the person performs and records are evaluated. Missing measurements are reported as missing, never as 0.
- Pros: it matches what the service computes.
- Cons:
  - Selection: Guidance may change which lifts are performed and how often.
  - Missing data in the A/B contrast needs its own protocol.
- Recommended weights are never recorded as performance.

A combination is possible: (a) as the primary outcome and (b) as the service-facing secondary outcome. The researcher decides; the decision belongs to the Phase 3/4 design.
