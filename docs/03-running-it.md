# 3 · Running the Simulation

Exact commands, in order. Everything here has been run on this Mac and works.

---

## 3.1 What you need

| Requirement | Status on this machine |
|---|---|
| Unreal Engine 5.6 | ✅ `/Users/Shared/Epic Games/UE_5.6` |
| Xcode + Metal toolchain | ✅ installed |
| Python 3 | ✅ (3.14 default; 3.11 needed for YOLO — §3.6) |
| ~25 GB free disk | check with `df -h` |

If Unreal is missing, install it through the **Epic Games Launcher**
(free account), Unreal Engine tab → Library → `+` → choose **5.6**.

---

## 3.2 Fastest path — just open the editor

```bash
open -a "/Users/Shared/Epic Games/UE_5.6/Engine/Binaries/Mac/UnrealEditor.app" \
  --args "~/drone-project/UE5-Easy-Runtime-Python-Plugin-master/TP_Python.uproject"
```

First launch takes **5–15 minutes** (shader compilation). Later launches are
~1–2 minutes. A progress bar appears; it is not frozen.

![Unreal Editor with the project open](images/ue-editor-overview.png)

*The editor. Left: Cesium panel. Centre: viewport. Right: Outliner and Details.
Top: the toolbar with ▶ Play and ⏸ Simulate. Bottom: Content Drawer, Output Log
and the console command box.*

### Open the bushfire level

Bottom-left **Content Drawer** → `Content` → `ThirdPerson` → `Maps` →
double-click **`firespread`**.

Or type in the console box at the bottom:

```
open /Game/ThirdPerson/Maps/firespread
```

> **You will probably see no fire.** That is expected — particle effects are
> frozen until the world runs. Press **⏸ Simulate** in the toolbar.

Once simulating, the same level looks like this:

![The firespread level running in Simulate mode](images/ue-fire-simulate.png)

*Note the toolbar has changed — the red ■ Stop button means the world is
running. The Outliner now reports **345 actors** because the capture script has
stripped the placeholder floors and seeded forest, burning trees, flames and
smoke onto the terrain. This is the same level that showed nothing before
Simulate was pressed.*

---

## 3.3 Rebuilding after code changes

Only needed if C++ or plugins change. Not needed for level or Blueprint edits.

```bash
cd ~/drone-project
./scripts/build_mac.sh
```

Takes ~4 minutes normally; ~50 minutes for a full rebuild from clean. See
[mac-port.md](mac-port.md) for the six issues that had to be fixed to make this
work on macOS at all.

---

## 3.4 Running the full loop: Unreal ↔ Python

**Order matters. Python is the server; start it first.**

Terminal 1:

```bash
cd ~/drone-project
python3 scripts/run_relay.py
```

You should see:

```
relay listening on 127.0.0.1:1234
```

Terminal 2:

```bash
cd ~/drone-project/UE5-Easy-Runtime-Python-Plugin-master
"/Users/Shared/Epic Games/UE_5.6/Engine/Binaries/Mac/UnrealEditor" \
  "$PWD/TP_Python.uproject" /Game/ThirdPerson/Maps/pythonserver \
  -game -windowed -resx=1280 -resy=720
```

Terminal 1 should then print:

```
>>> UNREAL CONNECTED <<<
from UE: b'0.897048 0.681693 0.215943'
```

That is the verified working loop — Unreal sending telemetry, Python replying.

### If it does not connect

| Symptom | Cause | Fix |
|---|---|---|
| `Errno 48 Address already in use` | Old socket in `TIME_WAIT` | `lsof -ti tcp:1234 \| xargs kill -9`, wait 10 s |
| Both sides hang, no error | Deadlock — both waiting to receive | Unreal must send first ([§4.3](04-architecture.md)) |
| `Connected` then silence | Unreal stopped ticking | Check the game window still has focus |

---

## 3.5 Capturing drone-camera imagery

This builds a bushfire scene and photographs it from drone altitudes:

```bash
cd ~/drone-project/UE5-Easy-Runtime-Python-Plugin-master
open -a "/Users/Shared/Epic Games/UE_5.6/Engine/Binaries/Mac/UnrealEditor.app" --args \
  "$PWD/TP_Python.uproject" \
  -ExecCmds="py ~/drone-project/scripts/ue_bushfire_scene.py"
```

Takes ~8 minutes. Output lands in `datasets/bushfire/` with a metadata JSON
recording altitude, camera angle, slant range and ground sample distance per
frame.

To change the capture, edit the constants at the top of the script:

```python
ALTITUDES_M = [40.0, 80.0, 150.0]      # drone heights
PITCHES_DEG = [-90.0, -45.0, -25.0]    # camera angles (-90 = straight down)
N_BURNING_TREES = 22                   # size of the fire
BURN_RADIUS_M = 70.0                   # fire front extent
```

Watch progress:

```bash
tail -f ~/Library/Logs/"Unreal Engine"/TP_PythonEditor/TP_Python.log | grep "BUSHFIRE|"
```

> **Logs live in `~/Library/Logs/Unreal Engine/`** on macOS — *not* in the
> project's `Saved/Logs/` as on Windows.

---

## 3.6 Running fire detection

Torch has no Python 3.14 wheels, so use 3.11:

```bash
cd ~/drone-project
python3.11 -m venv .venv-cv
.venv-cv/bin/pip install ultralytics
.venv-cv/bin/python scripts/detect_frames.py --input datasets/bushfire
```

This runs on the Apple GPU via the MPS backend. It will also print the model's
class list — which is how you confirm the stock weights have no `fire` class
([§4.6](04-architecture.md)).

---

## 3.7 Common tasks

### Move the simulation to Victoria

1. World Outliner → select **`CesiumGeoreference`**
2. Details panel → **Origin Latitude** `-37.23`, **Origin Longitude** `142.50`
3. `Cmd+S`

The terrain re-streams to the Grampians. Currently it points at a default US
location.

### Change time of day

Select `DirectionalLight` → Details → **Rotation**. The Y (pitch) value is the
sun's elevation; around −25° gives late-afternoon light.

### Add trees

Content Drawer → `PN_interactiveSpruceForest/Meshes/small/spruce_small_06` →
drag into the viewport. Set Z to sit on terrain (§2.4 — the ground is at
Z ≈ −36500, not 0).

### Make the fire bigger

Select a `Flame_*` actor → Details → **Scale**. Or edit `FIRE_SCALE` and
`N_FIRE_FX` in `scripts/ue_bushfire_scene.py`.

---

## 3.8 Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| No fire visible | World not running | Press **Simulate** |
| Terrain missing / black holes | Cesium tiles still streaming | Wait; keep the viewport pointed at the area |
| Editor won't launch, `-600` error | Previous instance still shutting down | `pkill -9 -f UnrealEditor`, wait 10 s |
| Objects floating in the sky | Placed at Z=0, but ground is Z ≈ −36500 | Trace the ground; copy Z from an actor already on it |
| Everything washed out white | Auto-exposure | Use manual exposure, EV100 ≈ 12 |
| Editor slow / fans loud | Shader compilation | Normal on first launch; let it finish |

---

Next: [Architecture](04-architecture.md)
