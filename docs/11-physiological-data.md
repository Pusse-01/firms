# 11 · Physiological and Behavioural Data

How a session records what the operator's body and eyes were doing, alongside
what they clicked.

---

## 11.1 Why this exists

The research question is whether adaptive automation reduces operator workload.
Answering it needs three views of the same person at the same moment:

| View | Measure | Where it comes from |
|---|---|---|
| What they did | decision latency, overrides, dwell per panel | the dashboards |
| What they said | ISA 1–5 self-report | the workload probe |
| What their body did | EEG band powers, heart rate, gaze, expression | capture clients |

The interesting result is usually in the *disagreement*. An operator who reports
workload 2, hesitates for nine seconds, and shows a spiking theta/alpha ratio is
telling you something none of the three measures says on its own.

---

## 11.2 The two stores, and why there are two

**JSONL is still the system of record.** `datasets/sessions/session_*.jsonl` is
written exactly as before: append-only, one JSON object per line, readable in a
text editor, impossible to corrupt with a bad migration.

**SQLite is the queryable mirror.** `datasets/firms.db` receives every one of
those records *and* the physiological streams, which have nowhere to live in a
line-oriented log.

If the database write fails the session continues and the JSONL is unharmed —
see §11.7.

```
datasets/
├── sessions/session_20260828T014318Z_C1.jsonl   ← raw record, never rewritten
└── firms.db                                     ← queryable, includes physiology
```

---

## 11.3 The schema

Full definition in [`server/db.py`](../server/db.py). The shape:

```
participant ──< session ──< event            every mission record
                        ├──< decision        latency, verdict, autonomy level
                        ├──< drone_state     trajectory, sampled at 2 Hz
                        ├──< fire            detections and outcomes
                        ├──< physio_stream ──< physio_chunk    raw signal
                        │                  └──< physio_metric  band powers etc.
                        ├──< gaze_sample     where they looked
                        ├──< face_emotion    expression, valence, arousal
                        └──< interaction     pointer dwell and clicks
```

### The rate problem

A 32-channel cap at 256 Hz produces 8,192 values a second. One row per value
would be about four million rows in an eight-minute session, and would dominate
both write time and file size.

So raw signal is **chunked**: one row per window per stream, samples packed into
a float32 BLOB in channel-major order. Roughly 4 bytes per value instead of ~40,
and one statement instead of thousands.

Analysis rarely wants raw microvolts. It wants band powers and heart rate at
1–4 Hz, and those go in `physio_metric` as ordinary indexed rows.

| Table | Use it for |
|---|---|
| `physio_chunk` | archival, replay, re-analysis with a filter nobody has written yet |
| `physio_metric` | anything you are going to put on an axis |

Unpack a chunk with `db.chunk_samples(blob, n_channels)`.

---

## 11.4 Recording EEG (or ECG, EDA, PPG…)

`clients/physio_lsl.py` reads **Lab Streaming Layer** and posts to the bridge.
LSL rather than a per-vendor SDK because nearly every research amplifier already
speaks it: Muse via `muselsl`, OpenBCI via its GUI, Emotiv via CortexLSL, g.tec,
BrainProducts, BIOPAC, Shimmer, Tobii.

```bash
pip install pylsl numpy          # numpy is optional; see below

python clients/physio_lsl.py --list          # what is on the network?
python clients/physio_lsl.py --kind EEG      # forward the first EEG stream
```

Against a bridge on another machine, with an access key:

```bash
python clients/physio_lsl.py --name Muse-A1B2 \
    --bridge http://10.0.0.5:8000 --key "$FIRMS_TOKEN"
```

**Start the session first.** Ingest with no session running is refused with a
409, deliberately — samples that have nowhere to live must not be silently
dropped, because that produces a whole run recorded against nothing.

### What gets computed

Per 1-second window, per channel:

| Metric | Meaning |
|---|---|
| `theta_power` `alpha_power` `beta_power` `gamma_power` | Welch-style band power |
| `engagement_index` | beta / (alpha + theta) |
| `theta_alpha_ratio` | frontal theta over parietal alpha, a workload proxy |

`engagement_index` is from Pope, Bogart & Bartolome (1995) and is the index the
NASA closed-loop adaptive-automation studies used (Freeman et al. 1999; Prinzel
et al. 2000) — it is here because it is the one this literature is built on, not
because it is the best-behaved. `theta_alpha_ratio` follows Gevins & Smith
(2003) and Klimesch (1999).

Channel `*` is the montage-wide pooled value; named channels are per-electrode,
so you can take frontal theta and parietal alpha yourself rather than trusting a
montage the script cannot see.

**These are proxies.** They are recorded as measurements. Nothing in the bridge
reads them or acts on them.

Without `numpy` the raw archive still works and the band-power metrics are
skipped rather than approximated.

### Signal quality

Each metric row carries a `quality` value in 0–1. Flat channels (a loose
electrode reads constant) and railed channels (a saturated one clips) are the
two failure modes that actually happen with a dry cap, and both produce
confident, meaningless band powers. Filter on `quality > 0.9` before averaging.

---

## 11.5 Recording gaze and expression

`clients/webcam_client.py` runs on the operator's own machine, beside the
browser.

```bash
pip install mediapipe opencv-python numpy

python clients/webcam_client.py --calibrate --participant P07   # once
python clients/webcam_client.py --participant P07               # each session
```

Calibration shows nine points; the participant looks at each and presses space.
The fit is saved to `config/calibration/P07.json` and reused. Re-run it if the
chair or monitor moves.

### Areas of interest

The Operator Portal publishes its own panel rectangles to `/api/aoi` as it lays
itself out, and again on resize. The webcam client reads them back and labels
each gaze point:

```
control_bar · fleet · map · recommendation · fire_queue · operator_state · activity
```

The geometry has to come from the browser. Rectangles hard-coded in the Python
client would stop matching the first time anyone resized a window or moved a
panel, and would do it silently.

### Honest accuracy

A commodity webcam at ~50 cm gives roughly 2–5° of visual angle after
calibration — a few centimetres on screen. That is enough to say **which panel**
the operator was looking at, which is what this study needs. It is **not** enough
for fixation-level analysis, saccade metrics, or reading behaviour.

If you need those, use a real eye tracker and post to the same `/api/gaze`
endpoint — the schema does not care what produced the numbers.

The expression mapping combines MediaPipe blendshapes into the six basic
emotions using FACS-inspired weights. It is an **action-unit heuristic, not a
validated affect classifier.** Prefer `valence` and `arousal` for anything
continuous, and treat `emotion` as a coarse label.

### If the participant declines the webcam

Pointer dwell and clicks per panel are recorded by the dashboard itself, with no
camera and no extra software. It is a weaker attention measure than gaze, and it
is a useful cross-check even when gaze is available.

---

## 11.6 Privacy

- **No webcam video is ever stored or transmitted.** Frames are decoded,
  measured and discarded inside the client process. Only numbers are posted.
- **Participants are pseudonymous.** `participant.code` is whatever the
  researcher types — `P07`, not a name. No name, email or date of birth is
  stored anywhere in the schema.
- **Physiological ingest requires the control key** when the bridge is exposed
  on a network. A read-only viewer cannot inject data.
- The database is a local file. Nothing leaves the machine unless you copy it.

Set the participant code before launching a session:

```bash
curl -X POST http://localhost:8000/api/participant \
  -H 'Content-Type: application/json' -d '{"code":"P07"}'
```

---

## 11.7 What happens when something breaks

| Failure | Behaviour |
|---|---|
| Database file unwritable | Store goes inert, session continues, JSONL unaffected, fault shown on `/api/db/status` |
| Bridge unreachable from a client | Client keeps trying, warns after five failures |
| Ingest with no session running | HTTP 409 with a reason — not accepted and dropped |
| Client sends wall-clock instead of sim time | `t_offset_s` is converted, clamped at zero |
| EEG channel goes flat | `quality` drops; the sample is still recorded |

A storage fault must never end a session with a participant sitting in front of
it. Losing the database is bad; aborting the run is worse, and the JSONL still
has the mission.

Check health mid-session:

```bash
curl -s http://localhost:8000/api/db/status | python3 -m json.tool
```

---

## 11.8 Getting the data out

Whole session as one JSON object, physiological chunks unpacked:

```bash
curl -s http://localhost:8000/api/db/export/20260828T014318Z > P07_session.json
```

Or query directly — it is an ordinary SQLite file:

```sql
-- Decision latency against self-reported workload, per condition
SELECT s.condition,
       AVG(d.latency_ms)                       AS mean_latency_ms,
       AVG(m.value)                            AS mean_engagement
FROM   session s
JOIN   decision d      ON d.session_id = s.id
LEFT   JOIN physio_metric m ON m.session_id = s.id
                           AND m.metric = 'engagement_index'
                           AND m.channel = '*'
                           AND ABS(m.t - d.t) < 5.0
GROUP  BY s.condition;
```

```sql
-- Where attention went, per panel, for one participant
SELECT g.aoi, COUNT(*) AS samples
FROM   gaze_sample g
JOIN   session s ON s.id = g.session_id
JOIN   participant p ON p.id = s.participant_id
WHERE  p.code = 'P07'
GROUP  BY g.aoi ORDER BY samples DESC;
```

```sql
-- Did they notice the silent failure? Time from outage to first manual action.
SELECT s.session_id,
       MIN(i.t) - (SELECT e.t FROM event e
                   WHERE e.session_id = s.id AND e.type = 'automation_failure')
       AS seconds_to_first_click
FROM   session s
JOIN   interaction i ON i.session_id = s.id AND i.kind = 'click'
WHERE  i.t > (SELECT e.t FROM event e
              WHERE e.session_id = s.id AND e.type = 'automation_failure')
GROUP  BY s.session_id;
```

---

## 11.9 Testing it without hardware

`tests/test_physio_ingest.py` drives the whole path over HTTP the way the
clients do, then reads the SQLite file back. It covers the float32 round trip,
refusal without a session, survival of a broken database, and that a read-only
viewer cannot inject data.

```bash
python3 tests/test_physio_ingest.py
```

---

Next: [The Scenario Library](12-scenario-library.md)
