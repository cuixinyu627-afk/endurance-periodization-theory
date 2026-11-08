# Daniels Running Formula Notes

Primary source:

- Jack Daniels, *Daniels' Running Formula*.
- The project primarily uses the Chinese edition; cross-check edition-specific
  terminology and tables before quoting a chapter or page.

These notes focus on the decision logic rather than reproducing pace tables.

## 1. Performance Anchor

The sequence is:

```text
recent representative performance
-> current VDOT
-> training paces and session ceilings
```

VDOT:

- Is derived from race performance.
- Reflects effective aerobic capability plus economy and race execution.
- Is not laboratory VO2max.
- Is not a promise of the goal result.

Use a current, credible, near-maximal performance. Conditions and execution must
be explainable. An old PB, a target time, or one unusually good workout is not a
sufficient anchor.

Update the anchor after meaningful evidence. Do not increase VDOT because a
workout felt easy. The book's conservative update gates are coaching safeguards,
not an invitation to chase pace.

## 2. The Project's Dual-Anchor Rule

The local running configuration deliberately separates speed and aerobic
anchors:

- Speed anchor: I/R.
- Aerobic anchor, reduced when sustainable volume or long-run history is
  insufficient: T/M.
- Intermediate anchor: CV/10K.
- Individual pace and HR guardrails: E/L.

This is a project adaptation, not a claim that Daniels personally prescribed two
VDOTs. It prevents a strong short race from setting an unsafe threshold pace for
an athlete whose long-run and weekly-volume base is still developing.

The canonical implementation is
`../../running-coach/scripts/daniels_dual_vdot.py`.

## 3. Training Types

| Type | Main purpose | Typical execution | Key boundary |
| --- | --- | --- | --- |
| E | Aerobic development, recovery, tissue tolerance | Conversational running; the majority of volume | Easy pace is a range, not a target to beat |
| L | Extended aerobic and durability stimulus | Long run, usually mostly easy | Duration itself is a cost; do not automatically add race pace |
| M | Marathon-specific rhythm, fueling, and pacing | Controlled marathon pace | M is event-specific, not universal threshold work |
| T | Sustainable quality and threshold development | Continuous tempo or cruise intervals | Roughly 20-40 minutes is a common framework; quality distance has a weekly ceiling |
| CV | Critical-velocity / 10K-oriented work | Controlled repetitions between T and I | Optional tool, not mandatory every phase |
| I | Maximum-aerobic development | About 3-5 minute repetitions with adequate recovery | Not sprinting; goal is repeated quality near VO2max |
| R | Speed, coordination, economy, neuromuscular readiness | Usually 200-400 m or short controlled fast work | Full enough recovery to preserve form; do not turn R into I |
| ST | Low-cost speed and movement maintenance | About 10-20 seconds fast with full recovery | The cost of short strides is not negligible when repeated into pain or fatigue |
| H | Hill form used to serve different intensities | Short bounds/drills or longer hill repetitions | Hill work is a modality, not one physiological zone |

For the current Chinese edition, the core E/M/T/I/R language matters more than
whether a newer edition adds a separate CV or hill category. Use the version's
definitions and the project engine consistently.

## 4. Dose Ceilings

Common Daniels ceilings relative to weekly running volume are approximately:

- T: 10%.
- I: 8%.
- R: 5%.

These are upper bounds, not targets. A lower-volume or recovering athlete may
need substantially less.

Also cap the single session:

- I repetitions are usually too long if they become time trials.
- R recovery must preserve coordination; the intra-session recovery is not the
  full systemic recovery time.
- T repetitions beyond about 20 minutes often compile better as cruise
  intervals under the project rules.

The dose must be calculated from current sustainable weekly volume, not goal
mileage.

## 5. Q Sessions

A Daniels Q day is a quality or priority session, not necessarily a maximal
interval session. A common template is:

- Q1: long run or M.
- Q2: T.
- Q3: R or I.

This is not a rigid weekly formula. A Q session may be a race, a long run with a
specific segment, or a threshold session.

When a race occupies the week:

- Count the race as a Q session.
- Remove or reduce another Q.
- Do not stack a missed Q after the race.
- Apply event-specific and individual recovery.

For the current project, Q sessions cannot be placed on adjacent days below
70 km/week. At higher volume, adjacency still requires an explicit purpose and
recovery capacity.

## 6. Quality Sequencing

The four Daniels phases are:

1. **Foundation:** E/L frequency, volume, tissue tolerance, and short form work.
2. **Early quality:** R, hills, strides, and economy before a large VO2max load.
3. **Transition quality:** more I/T work while maintaining earlier speed and
   endurance.
4. **Final quality:** event rhythm, T/race-specific work, taper, and peak.

Use the phases as a logic of accumulating and maintaining qualities, not a
mandatory 24-week calendar.

A useful internal rule is:

```text
primary quality develops
secondary quality maintains
```

This is why one phase does not contain only one intensity.

## 7. Monitoring

Daniels emphasizes daily readiness and the willingness to cancel a Q session when
life stress, sleep, pain, or recovery makes the session inappropriate.

Use a quick check for:

- Sleep.
- Unusual pain or illness.
- Previous-day recovery.
- Flexibility/movement quality.
- Nutrition and hydration.
- Physical stress.
- Psychological stress.

The exact eight-item scoring template belongs to the source. The operational
principle is:

- Poor readiness -> reduce or withhold cost.
- Technique deteriorates -> stop quality work.
- One variable at a time -> preserve interpretability.
- A race consumes training budget -> recover before the next Q.

## 8. Common Misreadings

- VDOT is not VO2max.
- VDOT is not the whole method.
- E is not junk mileage.
- M is not a slower phase of threshold.
- T is not an all-out one-hour effort.
- I is not anaerobic sprint training.
- R is not primarily a VO2max protocol.
- The quality percentages are not quotas.
- 80/20 is not Daniels' central law.
- A missed workout is not automatically owed to the plan.
- A high cadence number is not a universal requirement for every runner.

## 9. Conflict With Readiness

The pace table assumes an appropriate performance anchor and a reasonably normal
day. When heat, altitude, pain, or fatigue changes the cost:

- Keep the session purpose.
- Slow the external target.
- Shorten repetitions or total work.
- Extend recovery.
- Or convert the day to E/rest.

Do not preserve a number at the expense of the intended adaptation.
