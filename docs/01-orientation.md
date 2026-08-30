# 1 · Orientation — What Is This Project?

Assumes no prior knowledge of Unreal Engine, simulation, or this codebase.

---

## 1.1 The research, in plain language

You are studying whether **adaptive automation reduces the mental workload of a
human operator** supervising multiple drones during a bushfire emergency.

To study that you need three things:

1. **A realistic emergency to supervise** — hence a bushfire simulation
2. **An AI that makes decisions** — hence the planner and, later, ASTRA
3. **A way to measure the human** — hence the operator interface, which records
   every decision, hesitation and override

The simulation is not the research. It is the **instrument** the research runs
on — like a wind tunnel. It has to be good enough to be believable, and
reproducible enough that every participant gets an identical experience.

---

This is what the finished thing produces — a frame from a drone's camera,
250 m above a bushfire burning through vegetation on real terrain:

![Drone camera view of a bushfire](images/drone-view-bushfire.png)

---

## 1.2 Why Unreal Engine at all

A drone's fire-detection model sees camera images. To test that model, and to
give an operator something realistic to supervise, you need images that look
like real aerial footage: correct lighting, shadows, terrain, smoke, perspective.

Unreal produces those for free. Writing an equivalent renderer would be a PhD in
itself.

The project also uses **Cesium**, which streams real-world terrain and satellite
imagery into Unreal. So the drones fly over genuine topography rather than
invented hills.

---

## 1.3 The three programs

Nothing here is one application. Three programs run together:

| # | Program | Language | Role |
|---|---|---|---|
| 1 | **The simulation** | Unreal Engine 5.6 | The world: terrain, fire, drones, cameras |
| 2 | **The brain** | Python | Decides where drones go; runs detection and AI |
| 3 | **The interface** | HTML/JS in a browser | Lets a human supervise (⚠ not connected yet) |

They talk over a **network socket** on your own machine — the same mechanism a
browser uses to talk to a website, just staying local.

The important idea:

> **Unreal makes no decisions.** It reports where things are and draws what the
> cameras see. Python decides everything and tells Unreal what to do.

That separation is what lets you swap in PPO or ASTRA later without touching
Unreal at all.

---

## 1.4 What is in each folder

```
drone-project/
├── UE5-Easy-Runtime-Python-Plugin-master/   ← THE SIMULATION. Start here.
├── python_unreal_relay-5.5.3/               ← THE PYTHON BRAIN
├── server/                                  ← THE BRIDGE + both dashboards
│   ├── bridge.py                            ← read this first
│   ├── db.py                                ← the session database
│   └── detector.py                          ← fire detection + geolocation
├── ml/                                      ← dataset prep and model training
├── clients/                                 ← EEG (LSL) and webcam capture
├── models/                                  ← trained weights (fetched, not committed)
├── scripts/                                 ← tooling: build, capture, HPC, training
├── config/scenarios/                        ← the experiment scenario library
├── site/                                    ← the public project page
├── datasets/                                ← captured drone imagery, session data
├── tests/                                   ← run these when something misbehaves
└── docs/                                    ← this documentation
```

### The simulation folder

`UE5-Easy-Runtime-Python-Plugin-master/` — despite the unhelpful name, **this is
your simulation**. Open `TP_Python.uproject` in Unreal.

| Inside | What it is |
|---|---|
| `Content/ThirdPerson/Maps/firespread` | The bushfire level |
| `Source/TP_Python/FirmsDroneLink.cpp` | **The C++ actor that talks to Python.** One per drone |
| `Content/Custom/bp_tcpRelay` | The plugin's demo stub — superseded, not used |
| `Content/Custom/bp_pythonPawn` | The drone that Python controls |
| `Content/M5VFXVOL2/` | Fire and smoke effects (216 of them) |
| `Content/PN_interactiveSpruceForest/` | Tree model and textures |
| `Content/QuadRotor1/` | Drone models |
| `Plugins/` | TCP networking, Cesium terrain, Python runtime |
| `Source/TP_Python/` | The small amount of C++ |

### The Python folder

`python_unreal_relay-5.5.3/`

| File | What it does |
|---|---|
| `server/bridge.py` | **Read this first.** The socket server Unreal connects to, plus the dashboards |
| `tcp_relay.py` | The original stock relay, kept for reference |
| `grid_multidrone.py` | Flies multiple drones in a survey pattern |
| `ORtools.py` | Route optimisation |

---

## 1.5 Three things that are not what they appear

Knowing these now will save you real confusion.

**The fire detection model cannot detect fire.** `yolov8n.pt` is the stock
YOLOv8-nano checkpoint trained on COCO — 80 classes of person, car, dog. There
is no `fire` class. Either the real weights were inside the Windows-only
`Yolo4Unreal` plugin (now gone), or detection was never trained. This is exactly
why Michael needs simulator imagery.

**The dashboards used to be a mockup.** `demo/firms-demo.html` played a
hard-coded script and made zero network calls. It has been deleted. The live
portals are served by the bridge at `/operator` and `/admin` — see
[doc 8](08-dashboards.md).

**The fires in the map are 20× too large.** `BP_BurningBush` actors are scaled
20, making each about 221 m tall, standing on two grey placeholder planes called
`Floor` and `Floor2`. From the air it reads as giant objects on a platform. Our
capture scripts remove both and rebuild the scene at natural scale.

---

## 1.6 The folder that was deleted, and why

`sargent-main/` was the original FIRMS project with a richer environment. **Its
content was unrecoverable**, so the 5.4 GB folder has been removed from the
working tree *and* purged from Git history.

Its `.uasset` files are Git LFS *pointers* — 130-byte text stubs, not real data:

```
version https://git-lfs.github.com/spec/v1
oid sha256:976f2f2def17c68edb1ef79a5c2f4190f53d7c7ae50102284b5e1471f98e038d
size 66924
```

2,240 of its assets are stubs. The real data lived elsewhere and:

- the GitHub remote is **empty** (`size 0`, never pushed)
- there is **no local LFS cache**
- the Windows machine that held it is **gone**

Roughly 6.6 GB of simulation content no longer exists anywhere. Keeping 5.4 GB
of pointer stubs in every clone bought nothing, so they are gone. If you need to
read the old project's C++ or level layout, it is in the history before the
cleanup commit — but the assets it references were never there.

**The lesson applies right now:** the surviving project is also unbacked, on one
laptop. The HPC deployment guide (private) has the
commands to fix that. It is the highest-value thing you can do today.

---

## 1.7 What works today

| Capability | Status |
|---|---|
| Sim builds and runs on macOS (Apple Silicon) | ✅ |
| Real terrain streams from Cesium | ✅ |
| Unreal ↔ Python link | ✅ verified end to end |
| Drone-camera imagery of fire on terrain | ✅ [samples](../datasets/bushfire) |
| Automated scene building and capture | ✅ `scripts/ue_bushfire_scene.py` |
| Fire detection | ⚠ wrong weights |
| Fire spread | ⚠ static, no propagation |
| Web UI connected | ❌ |
| PPO / ASTRA | ❌ |
| HPC hosting | ❌ |

---

Next: [Unreal Engine for Beginners](02-unreal-basics.md)
