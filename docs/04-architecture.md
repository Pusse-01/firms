# 4 · Architecture — How Everything Works

This explains the whole system: what each part does, how they talk, and exactly
what data crosses each boundary.

---

## 4.1 The one-paragraph version

Unreal Engine simulates the **world** — terrain, fire, drones, cameras. Python
holds the **brain** — perception, planning, and (in future) the learned policy.
They talk over a **TCP socket** on the local machine, exchanging plain text
numbers many times a second. A **web UI** will sit on top of Python so a human
can supervise. Unreal never decides anything; it reports state and obeys
commands.

---

## 4.2 The five layers

```
┌──────────────────────────────────────────────────────────────────┐
│ 5. HUMAN INTERACTION          Operator Portal · Admin Portal     │
│    (web browser)              ⚠ mockup only — not yet connected  │
└────────────────────────────┬─────────────────────────────────────┘
                             │  planned: WebSocket / REST
┌────────────────────────────▼─────────────────────────────────────┐
│ 4. DECISION                   Task allocation, path planning     │
│    (Python)                   PPO / ASTRA policy  ❌ not yet      │
│                               OR-Tools, A*        ✅ present      │
├──────────────────────────────────────────────────────────────────┤
│ 3. PERCEPTION                 YOLO fire detection                │
│    (Python)                   ⚠ stock COCO weights — no fire class│
├──────────────────────────────────────────────────────────────────┤
│ 2. TRANSPORT                  TCP socket, 127.0.0.1:1234+        │
│    (bridge.py ↔               23 newline-terminated floats each   │
│     AFirmsDroneLink)          way        ✅ working                │
├──────────────────────────────────────────────────────────────────┤
│ 1. WORLD                      Unreal Engine 5.6                  │
│    (Unreal)                   Cesium terrain, fire VFX, drones,  │
│                               cameras, lighting  ✅ working       │
└──────────────────────────────────────────────────────────────────┘
```

Layers 1 and 2 work today. Layer 3 exists but is mis-configured. Layers 4 and 5
are the work ahead.

---

## 4.3 The transport layer — the critical contract

This is the single interface between the two halves of the system. Everything
else can be replaced independently as long as this contract holds.

### Who connects to whom

**Python is the SERVER. Unreal is the CLIENT.** Start Python first (though the
client retries every 2 s, so the order is forgiving in practice).

```
Python  bridge.py            listens on 127.0.0.1:1234, 1235
Unreal  AFirmsDroneLink      connects to it on BeginPlay, one actor per drone
```

`AFirmsDroneLink` (`Source/TP_Python/FirmsDroneLink.cpp`) is the drone. It owns
its transform, reports it, and flies itself toward the commanded target.

> **This replaced `bp_tcpRelay`.** That Blueprint is the TCP plugin's *demo
> stub*: it emits three random floats per frame and `relay1` emits the constant
> `-1.0 0.0 1.0`. Neither ever carried a pose. The socket looked perfectly
> healthy while the dashboards were, in fact, always drawing the bridge's own
> scenario model. C++ was chosen over fixing the Blueprint so the same code runs
> in the editor and in the headless packaged Linux build used on HPC.

### The message format

**23 space-separated decimal numbers terminated by a newline.**

```
200000.0000 150000.0000 12000.0000 0.0000 0.0000 45.0000 7777.0000 1.0000 ... \n
```

| Index | Unreal → bridge | bridge → Unreal | Units |
|---|---|---|---|
| 0 | Position X | Target X | cm (Unreal units) |
| 1 | Position Y | Target Y | cm |
| 2 | Position Z | Target Z | cm |
| 3 | Roll | — | degrees |
| 4 | Pitch | — | degrees |
| 5 | Yaw | — | degrees |
| 6 | `7777.0` magic | `7777.0` magic | — |
| 7 | `1.0` link alive | `1.0` = target commanded | — |
| 8 | Cruise speed | — | m/s |
| 9–22 | **unused — free for you to define** | | — |

14 spare fields, for battery, task state, detection confidence and AI action
outputs.

### Two rules that are load-bearing

**1. Frames end in `\n`.** TCP is a byte stream with no message boundaries.
Without a delimiter, two coalesced frames fuse the tail of one onto the head of
the next — producing tokens like `0.0000-166980.0000` that parse as garbage.
Both ends now buffer until they see a newline and consume only whole lines. The
old workaround (a trailing space plus a 33 ms sleep) reduced the odds but did
not remove the failure.

**2. Field 6 must equal `7777.0`.** The bridge rejects any frame that is not
FIELD_COUNT long *and* carrying the magic value, and it expires telemetry older
than 2 seconds. Both checks exist because of a real incident: short frames were
being zero-padded, so the 3-float stub was accepted and drawn as a drone parked
exactly at the georeference origin, labelled `UNREAL`. A dashboard confidently
displaying fiction is worse than one that admits it is running on the model, so
an invalid frame now leaves the drone on the scenario model and the chip reads
`MODEL`.

Regression coverage for all of this lives in `tests/test_bridge_protocol.py`,
which drives the bridge with both the valid format and the old stub's garbage.

### Simulated time is not wall-clock time

Measured on a headless run (`-game -nullrhi`) on the Mac: the engine ticked
**~61 times per real second while reporting `DeltaTime` ≈ 0.051 s**, so its
simulated clock advanced **3.1× faster than real time**. A drone configured for
18 m/s actually cruised at 56 m/s, and telemetry meant for 30 Hz arrived at
61 Hz.

That ratio is a property of the host and the headless configuration, so it
would differ again between a laptop, a packaged build, and an HPC compute node.

This is a human-in-the-loop study — operator decision latency is recorded in
real seconds — so `18 m/s` has to mean 18 metres per *real* second or
time-on-target is not comparable across sessions or machines. `AFirmsDroneLink`
therefore integrates motion against `FPlatformTime::Seconds()` rather than
`DeltaTime`, clamped to 0.25 s so a hitch cannot teleport the drone.

After the change, measured end to end through the dashboard API:

| | before | after |
|---|---|---|
| cruise speed | 55.8 m/s (3.10×) | **17.96 m/s (0.998×)** |
| telemetry rate | 61.2 Hz | **30.0 Hz** |

The operator dashboard shows the live rate next to the source chip
(`UNREAL 30Hz`), because a link that is up but starved is not the same as a
healthy one.

### The timing rule that will bite you

`bridge.py`'s loop is **receive, then send**:

```python
data = conn.recv(4096)
...
while "\n" in buf:
    line, buf = buf.split("\n", 1)
    if self._ingest(line):
        conn.sendall(self._reply().encode())
```

> **Unreal must transmit first.** If both ends wait to receive, they deadlock
> silently — no error, just a hang. `AFirmsDroneLink` sends unconditionally on
> tick, so it satisfies this by construction.

### A known bug worth fixing

`create_tcp_host()` does not set `SO_REUSEADDR`. After a restart the socket sits
in `TIME_WAIT` and rebinding fails with `OSError: [Errno 48] Address already in
use`. One line fixes it:

```python
server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
```

### Multiple drones

**One TCP port per drone.**

```python
drone1 = manager.add_drone("Drone_1", port=1234)
drone2 = manager.add_drone("Drone_2", port=1235)
```

This is simple but does not scale well — 20 drones means 20 ports and 20
threads. See §4.7.

---

## 4.4 What actually happens, step by step

Starting the system today:

1. **You run `python3 scripts/run_relay.py`.** It binds port 1234 and waits.
2. **You launch Unreal.** The level loads; `bp_tcpRelay` runs its BeginPlay and
   connects to 127.0.0.1:1234. Python prints `Connected`.
3. **Every tick (~4 ms)** Unreal sends the drone's current pose; Python replies
   with a 23-field target pose.
4. **`bp_pythonPawn` applies** the received position and rotation to the drone
   actor. The drone moves.
5. **The drone's camera** renders what it sees.

Steps that do **not** happen yet: camera frames reaching Python, detections
coming back, a UI showing any of it.

---

## 4.5 The gap: camera imagery

The relay carries **23 numbers**. It cannot carry an image. So today Python is
flying the drones blind — it has no eyes.

To close this, pick one:

| Option | How | Trade-off |
|---|---|---|
| **Second socket** | UE sends JPEG bytes on port 1300; Python reads and runs YOLO | Simple, explicit, ~10 ms/frame |
| **Shared memory / file drop** | UE writes frames to `/tmp`, Python watches | Easiest to debug; disk-bound |
| **UE Pixel Streaming** | UE streams WebRTC video; Python decodes | Heaviest; also solves remote viewing (see doc 7) |

Recommendation: **second socket** for research use, **Pixel Streaming** if you
also need the HPC/browser deployment, because it solves both problems at once.

For now, `scripts/ue_capture_fire.py` renders frames straight to PNG from inside
Unreal, which is enough to build a training set.

---

## 4.6 The perception layer, honestly

`yolov8n.pt` in this repo is **6,549,796 bytes** — the stock YOLOv8-nano
checkpoint trained on COCO. COCO's 80 classes are person, car, dog, and so on.

> **There is no `fire` or `smoke` class. These weights cannot detect fire.**

Either the real weights lived inside the Win64-only `Yolo4Unreal` plugin (now
removed and unrecoverable), or fire detection was never trained. This is why
Michael needs simulator imagery — he is training the model that fills this gap.

`scripts/detect_frames.py` will print the model's actual class list once you
install Ultralytics on Python 3.11.

---

## 4.7 Where this design will strain

Worth knowing before you build on it.

| Issue | Why it matters | Fix |
|---|---|---|
| One port per drone | 20 drones = 20 ports/threads | Single socket, drone ID in field 6 |
| Space-separated floats | No types, no versioning, silent corruption | JSON or MessagePack over the same socket |
| Fixed 23 fields | Adding a field breaks both ends at once | Length-prefixed, self-describing message |
| Magic number for validity | Crude; a real handshake would carry a version | Version negotiation on connect |
| No heartbeat/ack | A stalled peer looks identical to a quiet one | Sequence number + timeout |
| Blind Python | No imagery reaches the planner | Frame channel (§4.5) |

None of these block research today. All of them will block a multi-user product.

---

## 4.8 File map — what lives where

```
drone-project/
├── UE5-Easy-Runtime-Python-Plugin-master/   ← THE SIMULATION (only surviving copy)
│   ├── TP_Python.uproject                   ← open this in Unreal
│   ├── Content/
│   │   ├── ThirdPerson/Maps/firespread      ← the fire level
│   │   ├── Custom/bp_tcpRelay               ← demo stub, NOT used
│   │   ├── Custom/bp_pythonPawn             ← the drone that Python drives
│   │   ├── M5VFXVOL2/                       ← fire + smoke effects
│   │   ├── PN_interactiveSpruceForest/      ← tree model
│   │   └── firespread/Blueprint/            ← burning-tree blueprints
│   ├── Plugins/
│   │   ├── tcp/                             ← TcpSocketPlugin (source, portable)
│   │   ├── pyruntime/                       ← PyRuntimeUtility
│   │   ├── gistrace/                        ← GISSurvey
│   │   └── CesiumForUnreal/                 ← terrain streaming
│   └── Source/TP_Python/                    ← C++ (DroneTrack.cpp uses Cesium)
│
├── python_unreal_relay-5.5.3/               ← THE PYTHON SIDE
│   ├── tcp_relay.py                         ← the socket server (read this first)
│   ├── grid_multidrone.py                   ← multi-drone survey control
│   ├── ORtools.py                           ← route optimisation
│   └── ORtools.py                           ← route optimisation
│
├── scripts/                                 ← tooling built during the Mac port
│   ├── build_mac.sh                         ← one-command build
│   ├── run_relay.py                         ← start the Python side
│   ├── ue_bushfire_scene.py                 ← build + capture the fire scene
│   ├── ue_capture_fire.py                   ← drone-camera capture sweep
│   └── detect_frames.py                     ← run YOLO over captured frames
│
├── config/scenarios/                        ← the experiment scenario library
├── datasets/                                ← captured imagery, session data
└── docs/                                    ← you are here
```

**`sargent-main/`** used to sit alongside these. Its content was unrecoverable
Git LFS pointers, so it has been deleted — see [doc 1 §1.6](01-orientation.md).

---

Next: [Connecting the UI](05-ui-integration.md)

---

## 4.x Verifying the link is real

Three checks, cheapest first. Do them in order — each rules out a different
failure that has actually happened on this project.

**1. Protocol, no Unreal needed**

```bash
python3 tests/test_bridge_protocol.py
```

Drives the bridge with a synthetic client: valid poses, the old stub's
three-float garbage, target delivery, task completion while Unreal is
authoritative, and staleness fallback.

**2. Source and rate, with Unreal running**

```bash
curl -s http://localhost:8000/api/state | python3 -c "
import sys,json; d=json.load(sys.stdin)
print('connected', d['unreal_connected'])
for x in d['drones']:
    print(' ', x['id'], x['source'], x.get('link_hz'), 'Hz')"
```

`source` must be `unreal` and `link_hz` near 30. A useful tell: the drones sit
at **120 m** altitude, which is the map's cruise altitude, whereas the bridge's
own model starts them at 100 m. If you see 100 m you are looking at the model.

**3. Closed loop — the one that matters**

Task a drone and confirm it flies and completes:

```bash
curl -s -X POST -H 'Content-Type: application/json' \
     -d '{"drone":"Drone_1","fire":"F1"}' http://localhost:8000/api/assign
```

Then watch the session log for the outcome record:

```bash
python3 -c "
import json,glob
p=sorted(glob.glob('datasets/sessions/*.jsonl'))[-1]
for l in open(p):
    r=json.loads(l)
    if r.get('type')=='task_complete': print(r)"
```

A verified run on the Mac: station → Wonderland Range is 2285 m, flown in
**130 s wall clock** (18 m/s ⇒ 127 s predicted), logged as
`task_complete … response_time_s: 126.6`.

> Watch for the failure this ordering is designed to catch: the socket being
> healthy while the payload is meaningless. Check 2 without check 3 once passed
> happily while nothing could ever complete a task.
