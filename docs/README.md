# FIRMS Simulation — Complete Documentation

Written for someone who has **never opened Unreal Engine**. Start at the top and
work down; each document assumes only the ones before it.

| # | Document | What it answers |
|---|---|---|
| 1 | [Orientation](01-orientation.md) | What is this project? What is in each folder? |
| 2 | [Unreal Engine for Beginners](02-unreal-basics.md) | What is a map, an actor, a blueprint? How do I use the editor? |
| 3 | [Running the Simulation](03-running-it.md) | Exact commands to build and run it on this Mac |
| 4 | [Architecture](04-architecture.md) | How every piece fits together, and how data flows |
| 5 | [Connecting the UI](05-ui-integration.md) | How the Operator/Admin portals talk to the simulation |
| 6 | [Connecting AI (PPO / ASTRA)](06-ai-integration.md) | How a learned policy drives the drones |
| 7 | _HPC Hosting_ — not published | Multi-user deployment on university HPC (private) |
| 8 | [The Dashboards](08-dashboards.md) | **Running the two portals locally — start here to see it work** |
| 9 | [Demo Runbook](09-demo-runbook.md) | How Unreal connects, and exactly what to type to demo it |
| 10 | [Fire Detection](10-fire-detection.md) | Training the detector, and turning a box into a grid reference |
| 11 | [Physiological Data](11-physiological-data.md) | EEG, gaze, expression — the session database and the capture clients |
| 12 | [Scenario Library](12-scenario-library.md) | The eight scenarios, and the literature each one manipulates |

Reference material:

- [Mac port notes](mac-port.md) — how the Windows-only project was made to build on macOS
- [Fire capture notes](fire-capture-notes.md) — hard-won gotchas when rendering fire imagery
- `tests/` — seven suites, none needing Unreal, a GPU or an EEG cap:
  `test_bridge_protocol.py` first when the link misbehaves; `test_geolocation.py`
  and `test_projection.py` for the camera maths; `test_physio_ingest.py` for the
  capture path; `test_scenario_library.py` runs all eight scenarios end to end

---

## The 60-second version

You have a **bushfire simulation** built in Unreal Engine 5. Drones fly over
terrain, see fire through their cameras, and a **Python program** decides where
they should go. A **web interface** lets a human operator supervise and override
those decisions. The research question is whether adaptive automation reduces
the operator's cognitive load.

Three programs run at the same time:

```
┌────────────────────┐   TCP :1234    ┌────────────────────┐
│  Unreal Engine 5   │ ◄────────────► │   Python service   │
│  (the world:       │  23 numbers    │  (the brain:       │
│   terrain, fire,   │  each way      │   detection,       │
│   drones, cameras) │                │   planning, AI)    │
└────────────────────┘                └─────────┬──────────┘
                                                │  (to be built)
                                      ┌─────────▼──────────┐
                                      │  Web UI (portals)  │
                                      │  operator + admin  │
                                      └────────────────────┘
```

Unreal is only the **world**. It does not make decisions. Python makes every
decision and tells Unreal where to move the drones.

---

## Honest status — read this before planning work

| Piece | State |
|---|---|
| Unreal sim builds and runs on macOS (Apple Silicon) | ✅ working |
| Unreal ↔ Python TCP link | ✅ working, verified end to end |
| Drone camera imagery of fire | ✅ working ([samples](../datasets/bushfire)) |
| Fire detection (YOLO) | ✅ trained, mAP@50 0.778 — [doc 10](10-fire-detection.md) |
| Synthetic training data from Unreal | ✅ auto-labelled from engine transforms |
| Session database (mission + physiology) | ✅ [doc 11](11-physiological-data.md) |
| EEG / gaze / expression capture | ✅ clients built — [doc 11](11-physiological-data.md) |
| Scenario library | ✅ eight presets — [doc 12](12-scenario-library.md) |
| Web UI (both dashboards) | ✅ built and connected — [doc 8](08-dashboards.md) |
| Fire spread model | ⚠️ static fires, no propagation |
| MARL / ASTRA planner | ❌ not integrated |
| Theory of Mind module | ⚠️ behavioural proxy only, not validated |
| HPC / multi-user hosting | ❌ not started |

One risk worth acting on now:

- **`UE5-Easy-Runtime-Python-Plugin-master` is the only surviving copy** of the
  simulation content and it is not backed up anywhere. Push it to GitHub.

(The `sargent-main/showcase` project's content was unrecoverable — Git LFS
pointers with an empty remote and no source machine. It has been deleted and
purged from history; see [doc 1 §1.6](01-orientation.md).)
