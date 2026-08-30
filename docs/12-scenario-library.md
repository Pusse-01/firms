# 12 · The Scenario Library

Eight scenarios, each designed to manipulate one thing the human-automation
literature says matters, and each carrying its own justification.

---

## 12.1 The idea

The autonomy condition (C1 manual / C2 fixed / C3 adaptive) is one independent
variable. It is not the only interesting one.

The literature is fairly clear that *how automation fails* predicts operator
behaviour better than *how much automation there is*. An aid that is 95%
reliable and one that is 65% reliable produce different trust trajectories; an
aid that cries wolf and one that stays quiet through a real event produce
different failures **in the same operator**. None of that was expressible with
the three timeline events the bridge originally had.

So there are now eleven event types, and eight scenarios that use them.

Load one from the Admin portal's **saved scenarios** dropdown. The portal shows
the rationale and citations for whichever is loaded, so whoever is running the
session can see what it is meant to do.

---

## 12.2 The scenarios

| # | Preset | Cond. | Length | Manipulates |
|---|---|---|---|---|
| 1 | `baseline_low_tempo` | C2 | 6:00 | nothing — the reference |
| 2 | `workload_surge` | C3 | 8:00 | arrival rate vs. span of control |
| 3 | `degraded_reliability` | C2 | 9:00 | aid accuracy, across the 0.70 line |
| 4 | `false_alarm_prone` | C2 | 9:00 | compliance |
| 5 | `miss_prone` | C2 | 9:00 | reliance |
| 6 | `silent_automation_failure` | C3 | 10:00 | failure detection |
| 7 | `comms_degradation` | C3 | 8:00 | system-state uncertainty |
| 8 | `escalating_emergency` | C3 | 10:00 | time pressure + scarcity |

---

### 1 · Baseline · Low Tempo

Two fires over six minutes, stable weather, three ISA probes.

**Why.** Everything else is uninterpretable without it. Resting engagement index
varies enormously between people, and so does unloaded decision latency; a
between-condition comparison that has not subtracted each participant's own
baseline is measuring individual differences.

Pope, Bogart & Bartolome (1995) · Hart & Staveland (1988)

---

### 2 · Workload Surge · Fan-Out

Seven detections, five of them inside 90 seconds, against a two-drone fleet.

**Why.** Cummings & Mitchell (2008) formalise the operator's span of control:
the number of vehicles one person can supervise is bounded by neglect time
against interaction time. This scenario deliberately pushes demand past the
fleet's service capacity, so the operator must queue and shed rather than
service each in turn — which is where multiple-resource competition (Wickens
2008) starts to bite.

Under C3 it is also the cleanest test of whether adaptive autonomy triggers when
it should (Kaber & Endsley 2004).

Cummings & Mitchell (2008) · Wickens (2008) · Kaber & Endsley (2004)

---

### 3 · Degraded Reliability

Aid accuracy is 0.95 for four minutes, then steps to 0.55 without announcement.

**Why.** Wickens & Dixon's (2007) meta-analysis puts the crossover near 0.70:
below it, a decision aid is worse than no aid at all, because the operator pays
the cost of checking without getting the benefit of trusting. This scenario
steps across that line mid-session and measures whether trust re-calibrates, and
how quickly.

Below perfect reliability the aid names the **second-nearest** drone, not a
random one. An obviously absurd suggestion would be rejected on sight and would
measure nothing; a plausible-but-worse one is the failure mode that is actually
hard to catch.

Wickens & Dixon (2007) · Lee & See (2004) · Parasuraman & Riley (1997)

---

### 4 · False-Alarm Prone Detector

Seven detections, four with nothing under them. The operator cannot tell which
until an aircraft arrives.

**Why.** Dixon & Wickens (2006) separate two things that are usually collapsed:

- **compliance** — acting when the automation raises an alarm
- **reliance** — not acting when it stays silent

False alarms attack compliance and leave reliance largely intact. This scenario
isolates that half. Arriving at nothing costs a transit, leaves the drone out of
position, and takes the trust hit Breznitz (1984) called the cry-wolf effect.

Dixon & Wickens (2006) · Dixon, Wickens & McCarley (2007) · Breznitz (1984)

---

### 5 · Miss-Prone Detector

Three real fires the detector never classifies. They are drawn on the tactical
picture and listed **UNCLASSIFIED** with no confidence, but no recommendation is
ever issued for them.

**Why.** The mirror of scenario 4, isolating the other half: misses attack
reliance. Run against the same participant, the two scenarios should produce
different failure signatures, which is the prediction that makes the
compliance/reliance distinction worth having.

The design choice worth stating: a truly invisible fire would measure nothing,
because the operator would have no way to act on it. Listing it unclassified
models a real sensor return the classifier did not fire on — the gap between
*visible* and *reported* is what is being measured.

Dixon, Wickens & McCarley (2007) · Parasuraman & Manzey (2010) · Bagheri & Jamieson (2004)

---

### 6 · Silent Automation Failure

Four minutes of reliable, high-autonomy support. Then the coordinator stops
issuing recommendations and says nothing. Fires keep arriving. It comes back
online, announced, at t=480.

**Why.** This is Bainbridge's (1983) irony made runnable: the better the
automation, the less practised the operator is at the job the automation was
doing, and the worse they are when it stops. Onnasch et al. (2014) quantified it
across 18 studies — higher degrees of automation improve routine performance and
worsen failure recovery and situation awareness. Parasuraman & Manzey (2010)
describe the attentional mechanism.

The dependent measure is **time to detect the absence of help**, and the cost
paid before manual tasking resumes.

The dashboard is deliberately unchanged during the outage. An announced failure
puts a red notice in the recommendation panel; a silent one leaves it reading
exactly as it does when the aid is merely idle. `tests/test_scenario_library.py`
asserts this, because it is the one property that makes the scenario valid.

Bainbridge (1983) · Onnasch, Wickens, Li & Manzey (2014) · Parasuraman & Manzey (2010) · Endsley (1995)

---

### 7 · Degraded Datalink

Telemetry drops on one aircraft, later fleet-wide, while tasking continues.
Four drones.

**Why.** Chen, Barnes & Harper-Sciarini (2011) review supervisory control of
robots under exactly this constraint. It separates two things that a single
workload number conflates: load caused by the *mission* and load caused by
uncertainty about *the system's own state*. An operator who cannot tell where
their aircraft is has a different problem from one with too many fires.

Chen, Barnes & Harper-Sciarini (2011) · Chen & Barnes (2014) · Endsley (1995)

---

### 8 · Escalating Emergency

Calm start; wind reverses and strengthens to 52 km/h; FFDI goes to extreme;
seven fires; an aircraft fails at 18% battery at the worst moment; a false alarm
competes for the last free asset; autonomy is forced to L3 near the end.

**Why.** Compounds time pressure with resource scarcity. This is the regime
where naturalistic decision-making (Klein 1993) diverges most from the analytic
model the recommendation engine assumes — the operator stops comparing options
and starts pattern-matching, and an aid built to rank options may simply be
answering the wrong question.

Also the scenario most likely to expose an autonomy-level mismatch, since the
adaptive trigger and the human's own strategy shift are both moving.

Klein (1993) · Endsley (1995) · Parasuraman, Sheridan & Wickens (2000) · Hancock et al. (2011)

---

## 12.3 The event types

| Event | Parameters | Effect |
|---|---|---|
| `inject_intel` | `label lat lon confidence state` | a real fire appears |
| `false_alarm` | `label lat lon confidence` | a detection with nothing under it |
| `missed_detection` | `label lat lon` | a real fire the aid never reports |
| `environment_change` | `wind_kmh wind_dir_deg temp_c humidity_pct ffdi` | conditions shift |
| `equipment_fault` | `drone fault battery_pct` | an aircraft degrades |
| `automation_failure` | `mode: silent \| announced` | the aid stops recommending |
| `automation_restored` | `announce` | it resumes |
| `reliability_shift` | `accuracy 0..1`, `announce` | aid accuracy changes |
| `comms_degradation` | `drone latency_ms dropout duration_s` | telemetry degrades, then expires |
| `autonomy_shift` | `level announce` | forced level-of-automation change |
| `workload_probe` | `instrument prompt scale` | ISA self-report modal |

Unknown event names are **rejected at save time**. They used to be accepted,
saved, and then do nothing for the whole session — a wasted participant,
discovered when the data came back empty.

---

## 12.4 The workload probe

`workload_probe` shows a modal with a 1–5 scale and records the rating plus the
response latency, timed in the browser exactly like the recommendation card.

**ISA** (Instantaneous Self-Assessment; Tattersall & Foord 1996) rather than
NASA-TLX, for one reason: TLX has six subscales and cannot be administered
without stopping the task, so it measures workload *after* the interesting
moment. ISA is one rating answered in about a second, which can be delivered at
the moment of peak load.

It is modal on purpose. An unobtrusive banner gets ignored under exactly the
load the instrument is trying to measure.

Each response is stored with the behavioural workload estimate and the current
autonomy level beside it, so the subjective rating can be regressed against the
model's estimate and — when a cap is worn — against the EEG index. Agreement or
disagreement between the three is itself a finding.

---

## 12.5 Writing your own

Presets are plain JSON in `config/scenarios/`. Copy one, edit it, drop it in the
directory; it appears in the Admin dropdown immediately.

```json
{
  "scenario_id": "my_scenario",
  "name": "My Scenario",
  "seed": 90909,
  "duration_s": 480,
  "condition": "C3",
  "confidence_threshold": 0.75,
  "origin": {"lat": -37.23, "lon": 142.5},
  "environment": {"wind_kmh": 19, "wind_dir_deg": 225, "temp_c": 35,
                  "humidity_pct": 14, "ffdi": "very_high"},
  "assets": [{"id": "Drone_1", "sensors": ["eo", "ir"], "battery_wh": 280,
              "speed_ms": 18, "station": [-37.215, 142.49]}],
  "rationale": "One paragraph on what this manipulates and why.",
  "citations": ["Author (Year)", "Author (Year)"],
  "timeline": [
    {"t": 40, "event": "inject_intel",
     "params": {"label": "Somewhere", "lat": -37.22, "lon": 142.515,
                "confidence": 0.88, "state": "confirmed"}}
  ]
}
```

`rationale` and `citations` are not decoration — the Admin portal displays them,
so the design travels with the file instead of living in a lab notebook.

Keep coordinates inside the operational area (roughly lat −37.258…−37.210,
lon 142.482…142.540) or the fire will be plotted off the edge of the map.

Then check it actually runs:

```bash
python3 tests/test_scenario_library.py
```

That executes every preset end to end and asserts each event did what it was
supposed to. A scenario that validates but does nothing is the failure mode
worth guarding against.

---

## 12.6 Running a study with these

A within-participant design that uses the library as intended:

1. `baseline_low_tempo` — always first, always the same, per participant.
2. Two or three manipulation scenarios in counterbalanced order.
3. Keep `seed` fixed so every participant meets an identical mission.
4. Vary `condition` between participants or between blocks, not within a run.

The scenario as run is stored verbatim in `session.scenario_json`, so if a
preset is edited between participants you can still tell what each of them
actually saw.

---

## 12.7 References

- Bagheri, N. & Jamieson, G. A. (2004). *The impact of context-related
  reliability on automation failure detection and scanning behaviour.*
- Bainbridge, L. (1983). *Ironies of automation.* Automatica, 19(6).
- Breznitz, S. (1984). *Cry Wolf: The Psychology of False Alarms.*
- Chen, J. Y. C. & Barnes, M. J. (2014). *Human–agent teaming for multirobot
  control: A review.* IEEE THMS, 44(1).
- Chen, J. Y. C., Barnes, M. J. & Harper-Sciarini, M. (2011). *Supervisory
  control of multiple robots.* IEEE SMC-C, 41(4).
- Cummings, M. L. & Mitchell, P. J. (2008). *Predicting controller capacity in
  supervisory control of multiple UAVs.* IEEE SMC-A, 38(2).
- Dixon, S. R. & Wickens, C. D. (2006). *Automation reliability in UAV control.*
  Human Factors, 48(3).
- Dixon, S. R., Wickens, C. D. & McCarley, J. S. (2007). *On the independence of
  compliance and reliance.* Human Factors, 49(4).
- Endsley, M. R. (1995). *Toward a theory of situation awareness in dynamic
  systems.* Human Factors, 37(1).
- Endsley, M. R. & Kaber, D. B. (1999). *Level of automation effects on
  performance, situation awareness and workload.* Ergonomics, 42(3).
- Freeman, F. G. et al. (1999). *Evaluation of an adaptive automation system
  using three EEG indices.* Biological Psychology, 50(1).
- Gevins, A. & Smith, M. E. (2003). *Neurophysiological measures of cognitive
  workload.* Theoretical Issues in Ergonomics Science, 4(1–2).
- Hancock, P. A. et al. (2011). *A meta-analysis of factors affecting trust in
  human-robot interaction.* Human Factors, 53(5).
- Hart, S. G. & Staveland, L. E. (1988). *Development of NASA-TLX.*
- Kaber, D. B. & Endsley, M. R. (2004). *The effects of level of automation and
  adaptive automation on performance, SA and workload.* TIES, 5(2).
- Klein, G. A. (1993). *A recognition-primed decision model of rapid decision
  making.*
- Klimesch, W. (1999). *EEG alpha and theta oscillations reflect cognitive and
  memory performance.* Brain Research Reviews, 29(2–3).
- Lee, J. D. & See, K. A. (2004). *Trust in automation: Designing for
  appropriate reliance.* Human Factors, 46(1).
- Onnasch, L., Wickens, C. D., Li, H. & Manzey, D. (2014). *Human performance
  consequences of stages and levels of automation.* Human Factors, 56(3).
- Parasuraman, R. & Manzey, D. H. (2010). *Complacency and bias in human use of
  automation.* Human Factors, 52(3).
- Parasuraman, R. & Riley, V. (1997). *Humans and automation: Use, misuse,
  disuse, abuse.* Human Factors, 39(2).
- Parasuraman, R., Sheridan, T. B. & Wickens, C. D. (2000). *A model for types
  and levels of human interaction with automation.* IEEE SMC-A, 30(3).
- Pope, A. T., Bogart, E. H. & Bartolome, D. S. (1995). *Biocybernetic system
  evaluates indices of operator engagement.* Biological Psychology, 40(1–2).
- Prinzel, L. J. et al. (2000). *A closed-loop system for examining
  psychophysiological measures for adaptive task allocation.* IJAP, 10(4).
- Tattersall, A. J. & Foord, P. S. (1996). *An experimental evaluation of
  instantaneous self-assessment as a measure of workload.* Ergonomics, 39(5).
- Wickens, C. D. (2008). *Multiple resources and mental workload.* Human
  Factors, 50(3).
- Wickens, C. D. & Dixon, S. R. (2007). *The benefits of imperfect diagnostic
  automation: A synthesis of the literature.* TIES, 8(3).

---

Next: [Fire Detection](10-fire-detection.md)
