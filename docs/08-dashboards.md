# 8 · The Dashboards — Running Them Locally

Both portals are **built and connected to a live backend**. This document is the
user guide.

---

## 8.1 Start it

```bash
cd ~/drone-project
./scripts/start_dashboards.sh
```

That is the whole setup. It opens both dashboards in your browser.

If you prefer to run it manually:

```bash
python3 server/bridge.py
```

then open <http://localhost:8000/admin> and <http://localhost:8000/operator>.

> **No installation required.** The server uses only the Python standard
> library — no `pip install`, no virtualenv, no FastAPI. It runs on the Python
> already on your Mac.

**Unreal is optional.** With Unreal closed, a built-in scenario model drives the
drones so you can develop, demo and run pilot sessions standalone. When Unreal
connects, its telemetry takes over automatically and the header switches from
`MODEL` to `UNREAL`.

---

## 8.2 What you get

| | Admin Portal | Operator Portal |
|---|---|---|
| URL | `/admin` | `/operator` |
| Who uses it | You, the researcher | The study participant |
| Purpose | Design the experiment | Supervise the mission |

---

## 8.3 Admin Portal — designing an experiment

Five tabs down the left:

**Scenario** — name, duration, random seed, wind, temperature, humidity, FFDI,
and the AI confidence threshold. The live `scenario_spec.json` on the right
updates as you type, so you can always see exactly what will be saved.

**Assets & Area** — the drones and their TCP ports (`Drone_1` → 1234,
`Drone_2` → 1235), plus the geographic origin.

**Timeline** — the scheduled events that make the mission identical for every
participant. You can delete events and add new ones:

| Event | What it does |
|---|---|
| `inject_intel` | A fire appears at a lat/lon with a confidence value |
| `environment_change` | Wind, humidity and FFDI shift mid-mission |
| `equipment_fault` | A drone's battery degrades |

**Autonomy** — the independent variable. Click to select:

- **C1 Manual** — no recommendations are ever shown
- **C2 Fixed** — recommendations always appear, autonomy never changes
- **C3 Adaptive** — autonomy level rises when estimated workload exceeds 70

**Sessions & data** — live metrics and the list of recorded session files.

### Buttons

- **Save scenario** — persists your edits to the server
- **Launch session** — saves, starts a session, and opens the Operator Portal

---

## 8.4 Operator Portal — running a mission

**Left column** — fleet status (mode, task, position, battery, per-drone Recall
/ Hold / Resume), fleet-wide controls, and live environment including the FFDI
banner.

**Centre** — the tactical picture. Drones and fires plotted by latitude and
longitude, fire radius growing over time. The chip top-left reads `MODEL` or
`UNREAL` depending on the data source.

**Right column**

- **AI recommendation** — the card with `✔ Accept`, `✎ Modify`, `✕ Override`.
  A running decision-latency timer is displayed, and **the latency is measured
  in the browser from the moment the card appears to the moment you click.**
- **Fire queue** — sorted by confidence, showing QUEUED / TASKED / SERVICED
- **Operator state** — the Theory-of-Mind workload and trust estimates
- **Activity** — timestamped event log

**Top bar** — `▶ Start session` and `■ End`.

---

## 8.4a Assigning tasks to a drone

There are **two** ways, and the distinction matters for your data.

### 1. Accept an AI recommendation

When a recommendation card appears, click **✔ Accept** (or **✎ Modify**). The
named drone is tasked to the named fire immediately.

Logged as `task_assignment` with `source: "ai_accepted"`, preceded by an
`operator_decision` record carrying the decision latency.

### 2. Assign it yourself

**Click any fire in the Fire Queue.** A picker opens:

```
Assign which drone to Victoria Range?
[ Drone 1 · 100% ]  [ Drone 2 · 91% ]  [ Cancel ]
```

Click a drone and it is tasked. Battery is shown on each button so you can
weigh the choice. Click the fire again, or **Cancel**, to dismiss.

Logged as `manual_assignment` **and** `task_assignment` with
`source: "operator"`, and counted in `interventions`.

> **This is the only way to task a drone in condition C1**, where the AI issues
> no recommendations at all. Without it C1 cannot be run.

### Other drone controls

Each drone card has **Recall** (return to base), **Hold** (stop where it is)
and **Resume**. The Fleet Controls panel applies the same to all drones. All are
logged as `manual_command` and count as interventions.

### From code

```bash
curl -X POST http://localhost:8000/api/assign \
  -H 'Content-Type: application/json' \
  -d '{"drone":"Drone_1","fire":"F2"}'
```

Returns `{"ok": true}`, or `{"ok": false, "error": "unknown drone Drone_9"}`.
Fire IDs are `F1`, `F2`, … in detection order — visible in `/api/state`.

### What reaches Unreal

Assignment sets the drone's `target`. On the next TCP tick the bridge sends the
target's position in fields 0–2 of the 23-float frame, with a "has task" flag on
field 7. Unreal flies the drone there. Nothing else in Unreal needs to change.

---

## 8.5 A first run, step by step

1. `./scripts/start_dashboards.sh`
2. In **Admin**, set the seed and pick a condition (start with **C3**)
3. Click **Launch session** — the Operator Portal opens
4. Watch: at T+20s a 55% detection appears (below threshold, so no
   recommendation), at T+55s a confirmed 88% fire triggers one
5. Click **Accept** — the drone is tasked and flies to the fire
6. At T+110s conditions deteriorate; at T+165s a battery fault creates a
   conflict between response speed and asset preservation
7. Click **■ End**
8. Back in **Admin → Sessions & data**, see the metrics and the recorded file

---

## 8.6 Your data

Every session writes `datasets/sessions/session_<timestamp>_<condition>.jsonl`,
one JSON record per line. Verified output from a real session:

```
t=  0.0  session            session_start          {'scenario': 'multi_fire_spread', 'condition': 'C3'}
t= 20.0  environment        fire_detection         {'fire_id': 'F1', 'confidence': 0.55}
t= 55.0  environment        fire_detection         {'fire_id': 'F2', 'confidence': 0.88}
t= 55.0  ai                 recommendation_issued  {'rec_id': 1, 'drone': 'Drone_2'}
t= 76.9  ai                 autonomy_adaptation    {'new_level': 3, 'workload': 70}
t=110.0  environment        environment_change     {'wind_kmh': 39, 'ffdi': 'severe'}
t=155.4  uav_state          task_assignment        {'drone': 'Drone_2', 'fire_id': 'F2'}
t=155.4  human_interaction  operator_decision      {'verdict': 'accept', 'latency_ms': 3400}
t=165.0  uav_state          equipment_fault        {'drone': 'Drone_2', 'battery_pct': 27}
```

These are the four categories from your Confirmation of Candidature
(environment, UAV state, human interaction, outcome), plus session and AI
records. Load them with:

```python
import json
rows = [json.loads(l) for l in open("datasets/sessions/session_....jsonl")]
decisions = [r for r in rows if r["type"] == "operator_decision"]
```

Metrics computed live and shown in Admin → Sessions: fires detected/serviced,
mean response time, decisions, **mean decision latency**, AI reliance %,
overrides, interventions, autonomy adaptations, peak workload.

---

## 8.7 Connecting Unreal

1. Start the bridge **first** — it is the TCP server and must be listening
2. Launch Unreal and play `firespread_live` (it contains the `FirmsDroneLink` actors)

The bridge prints `[relay] Drone_1: valid pose stream established` and the
Operator Portal's chip switches to `UNREAL 30Hz`. Drone positions then come
from the simulation instead of the model.

The rate next to the chip matters. A link can be connected but starved, and the
chip alone hid that; `link_hz` should sit near 30. If telemetry stops for more
than 2 seconds the chip falls back to `MODEL` rather than freezing the drone
where it was — a stale position drawn as live is the failure this guards
against.

The bridge sends the commanded target back on fields 0–2, the magic value on
field 6 and a "has task" flag on field 7, within the 23-float contract from
[doc 4](04-architecture.md).

### Checking it end to end

```bash
python3 tests/test_bridge_protocol.py
```

Drives the bridge with a synthetic client: valid poses, the old stub's
three-float garbage, target delivery, task completion while Unreal is
authoritative, and staleness fallback. No Unreal required.

---

## 8.8 How it is built

```
Browser ──SSE /api/stream──►  bridge.py  ◄──TCP :1234──  Unreal
        ──POST /api/…─────►  (world state, scenario,
                              logging, recommendations)
```

**Server-Sent Events, not WebSockets.** SSE needs no handshake or frame
encoding, so the whole server fits in the standard library. State flows to the
browser at 10 Hz; operator actions go back as ordinary POSTs, which are
low-rate.

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/stream` | GET | Live world state, 10 Hz |
| `/api/state` | GET | One-shot snapshot |
| `/api/scenario` | GET/POST | Read or update the scenario |
| `/api/session/start` \| `/stop` | POST | Session lifecycle |
| `/api/decision` | POST | `{rec_id, verdict, latency_ms}` |
| `/api/command` | POST | `{drone, action}` |
| `/api/sessions` | GET | List recorded files |

---

## 8.9 Making changes

| Goal | Where |
|---|---|
| Move the operational area | `ORIGIN_LAT` / `ORIGIN_LON` in `server/bridge.py` (must match Unreal's CesiumGeoreference) |
| Change recommendation logic | `World._maybe_recommend()` |
| Change the workload model | `World._tom()` |
| Add a drone | Admin → scenario `assets`; it gets the next TCP port |
| Restyle a dashboard | `server/static/operator.html` / `admin.html` — single files, no build step |

To plug in **PPO or ASTRA**, replace `_maybe_recommend()` with a call to your
policy. Everything downstream — the UI, the logging, the latency measurement —
keeps working unchanged. See [doc 6](06-ai-integration.md).

---

## 8.10 Troubleshooting

| Symptom | Fix |
|---|---|
| "Not connected to the bridge server" | The server isn't running — `python3 server/bridge.py` |
| `Address already in use` | `lsof -ti tcp:8000 tcp:1234 \| xargs kill -9` |
| Nothing moves | Press **▶ Start session** |
| No recommendations | Condition is C1, or fire confidence is below the threshold |
| Unreal connects then drops | Unreal must send first — see [doc 4 §4.3](04-architecture.md) |

---

## 8.11 Known limitations

Stated plainly so you don't discover them mid-study:

- **The scenario model is not the Unreal simulation.** Without Unreal, drones
  move in straight lines at constant speed with no terrain or collision. Fine
  for UI work and piloting the protocol; not a substitute for the real sim.
- **Fire spread is a growing radius**, not a physical model.
- **No manual re-tasking of a busy drone** — assigning overrides its current task silently
- **Recommendations are rule-based** — nearest available drone above the
  confidence threshold. This is a placeholder for ASTRA, not a planner.
- **Workload and trust are behavioural heuristics**, not the validated Study 3
  Theory-of-Mind module.
- **No authentication.** Bound to `0.0.0.0:8000`, so anyone on your network can
  reach it. Fine locally; must change before hosting.
- **State is in memory.** Restarting the server loses the running session,
  though completed JSONL logs survive on disk.

---

## Editing the scenario

Everything below is edited in the Admin portal and saved to
`config/scenario.json`, which the bridge loads at startup. Before this existed
the scenario lived only in memory, so every edit reverted to the built-in
default when the HPC job ended.

### Adding a fire

Fires are **timeline events**, not a separate list. On the **Timeline** tab add
an `inject_intel` event with a time, label, confidence, lat/lon and state
(`suspected` or `confirmed`). It appears in the operator's fire queue at `T+t`.

> The fires on the dashboard are the bridge's model. The burning bushes in the
> Unreal level are decorative actors placed when the map was built — adding an
> `inject_intel` event does **not** ignite anything in the 3D scene. Keeping
> them in step is not implemented.

### Adding a drone

**Assets & Area → + Add drone.** Set the ID, sensors, station and speed, then
**Save scenario**. The TCP port is assigned by position — first asset 1234,
second 1235 — and the bridge opens the new listener immediately, so the drone
appears on the operator portal at once, driven by the scenario model.

To have Unreal fly it as well, the level needs a matching `AFirmsDroneLink`
actor:

1. add it to `DRONES` in `scripts/ue_make_synced_map.py`
2. re-run that script in the editor to rebuild `firespread_live`
3. repackage the Linux build (`scripts/hpc_package_project.sh`, ~10 min)

Until then the new drone shows `MODEL` rather than `UNREAL` on the operator
portal — which is the honest signal that nothing in the simulator corresponds
to it.

### Moving the operational area

`Origin latitude / longitude` is where Unreal's `(0,0)` sits on the globe.
**Three things must agree**, and only one of them is this field:

| What | Where |
|---|---|
| Bridge origin | Admin portal (saved in `config/scenario.json`) |
| Unreal origin | `CesiumGeoreference` actor in the level |
| Map bounds + imagery | `LAT0/LAT1/LON0/LON1` in `operator.html`, and `scripts/fetch_basemap.py` |

Move the origin without updating the other two and the drones will be plotted
over the wrong ground.

### Presets

**Save as** stores the current scenario under a name in `config/scenarios/`;
the dropdown loads one back. Useful for keeping a practice scenario separate
from the real one, or a per-condition variant.

### Validation

Scenarios are checked before they are accepted — duplicate asset ids, a missing
`station`, an empty asset list, an out-of-range origin and a malformed timeline
are all rejected with a message, leaving the previous scenario untouched.
Previously the handler merged whatever arrived, so a bad edit surfaced later as
a crash at session start, far from its cause.

Asset changes rebuild the fleet immediately — but **never mid-session**, since
that would reset a run in progress. Save asset changes before pressing Launch.
