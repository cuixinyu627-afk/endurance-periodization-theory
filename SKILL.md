---
name: endurance-periodization-theory
description: Explain, design, or audit periodized running and endurance training by integrating Bompa's periodization, Daniels' running formula, and Norwegian endurance practice. Use when the request explicitly invokes these systems, the three-clock periodization model, or a cross-book training-theory synthesis; defer ordinary weekly coaching to running-coach and detailed double-threshold prescription to norwegian-training-system.
---

# Endurance Periodization Theory

This is a theory and plan-audit overlay. It explains how three influential
systems constrain training decisions without pretending they are one universal
formula.

Use the shared running decision engine for any real athlete plan. Load the
athlete profile and current plan, then use
`../running-coach/scripts/daniels_dual_vdot.py` and
`../running-coach/scripts/workout_compiler.py` as the source of truth for
current paces and session compilation. For an actual double-threshold
prescription, also load `norwegian-training-system`.

## Core Decision Chain

```text
race task and calendar
-> performance demands
-> current capacity, constraints, and recent response
-> phase priority
-> session purpose, external dose, and internal cost
-> recovery and safety gate
-> observed response updates the next decision
```

The three books divide the work as follows:

| System | Primary responsibility | Do not ask it to decide |
| --- | --- | --- |
| Bompa periodization | When and in what order to develop qualities; how to peak and transition | Today's true physiological cost of one session |
| Daniels Running Formula | Current performance anchor, session type, pace, and dose ceilings | Whether heat, pain, sleep loss, or terrain make that pace appropriate today |
| Norwegian endurance practice | Internal cost, threshold density, recovery, and continuation rules | A universal protocol for every athlete or event |

The athlete's measured response and medical safety outrank all three models.

## Non-Negotiable Interpretations

- Treat periodization names as structural choices, not competing scientific
  truths.
- Specificity is a continuum. High specificity does not mean high intensity.
  Bompa's "90% specific training" is not "90% hard training."
- A single supercompensation curve cannot represent glycogen, neuromuscular,
  connective-tissue, psychological, and technical recovery at once.
- VDOT is a performance-derived training anchor, not laboratory VO2max and not
  the entire training plan.
- Never derive working paces from the goal result. Use a recent representative
  performance and correct the aerobic anchor for demonstrated endurance.
- Quality-volume percentages are ceilings, not weekly quotas.
- "Norwegian" does not mean a fixed 80/20 split, endless threshold work, or no
  high-intensity exposure.
- Double-threshold is load redistribution for highly trained, high-volume
  athletes. It is not an advanced label for a low-volume plan.
- Tapering preserves selected specificity while reducing repetition volume,
  total load, and high-cost content. It is not simply lowering every pace.

## Use The Three Clocks

- **Fixed clock:** race date, season structure, phase sequence, peak, taper,
  transition, and post-race recovery.
- **Slow clock:** aerobic capacity, LT1/LT2, VO2max, running economy, strength,
  tissue tolerance, and training history.
- **Fast clock:** sleep, pain, resting HR/HRV, RPE, lactate when available,
  weather, terrain, and next-morning response.

Read [references/decision-framework.md](references/decision-framework.md) before
auditing or constructing a plan. It defines the authority order, conflict
resolution, and review format.

## Evidence Discipline

Keep these categories separate in the answer:

1. Direct athlete evidence.
2. A rule stated by the named source.
3. A coaching synthesis or inference.
4. A single elite case.
5. Marketing language, translator summaries, or cross-study percentages.

Do not promote a lower category into a higher one. Read
[references/evidence-boundaries.md](references/evidence-boundaries.md) before
making numerical claims, invoking elite examples, or using strong words such as
"proves," "guarantees," or "never."

## Source Notes

Load only the notes needed for the task:

- Bompa, phase structure, load sequencing, individualization, taper, or
  transition: [references/periodization.md](references/periodization.md).
- VDOT, E/M/T/CV/I/R, Q sessions, quality caps, or Daniels phases:
  [references/daniels.md](references/daniels.md).
- LT1/LT2, double-threshold, Norwegian distribution, or elite-case claims:
  [references/norwegian.md](references/norwegian.md).

## Audit Workflow

1. Fix the race task and available calendar.
2. Identify the event's dominant physical demands and the main limiter.
3. Establish a current performance anchor and recent sustainable volume.
4. Name the phase, the primary quality to develop, and the qualities to
   maintain.
5. Check that every Q session has one purpose and that the work dose stays under
   the relevant source ceiling.
6. Calibrate the same session by internal load and recovery data.
7. Check spacing, easy-day authenticity, long-run cost, strength placement, and
   high-cost content.
8. Check taper and post-race recovery against the event and accumulated load.
9. Return a verdict, supporting evidence, required changes, assumptions, and
   data that could change the decision.

If essential athlete data are missing, provide a conservative draft clearly
marked as provisional. Include the measurement or check needed before the plan
is confirmed.

## Plan Audit Output

Lead with one of: `sound`, `sound with changes`, or `not supported by the data`.

Then include:

- The phase and clock being evaluated.
- A compact table with `keep`, `change`, `reason`, and `evidence boundary`.
- The main limiter and the session that actually addresses it.
- Any conflict among phase intent, pace table, internal cost, and safety.
- A readiness-adjusted fallback for the most important quality session.
- Missing information and the next decision gate.

For theory questions, explain the disagreement or integration directly. Do not
turn every answer into a training plan.

## Boundaries

- Do not diagnose a cause of pain or treat an injury.
- Do not prescribe double-threshold below the gates in
  `norwegian-training-system`.
- Do not call a template "evidence-based" merely because it carries a coach's or
  nation's name.
- Do not copy elite training volumes, recovery timelines, or taper reductions
  onto a recreational athlete without showing the scale and verification gates.
