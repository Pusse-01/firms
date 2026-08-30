# 9 · Runbook — Running and Demonstrating the System

How Unreal connects to the dashboards, and exactly what to type to demo it.

---

## 9.1 How Unreal connects — the mechanism

```
┌─────────────────────┐                      ┌──────────────────────┐
│  Unreal Engine      │   TCP 127.0.0.1:1234 │  bridge.py           │
│  (the CLIENT)       │ ───────────────────► │  (the SERVER)        │
│                     │   23 floats out      │                      │
│  FirmsDroneLink     │ ◄─────────────────── │  owns world state    │
│  actor (one/drone)  │   23 floats back     │  serves dashboards   │
└─────────────────────┘                      └──────────┬───────────┘
                                                        │ SSE 10 Hz
                                              ┌─────────▼──────────┐
                                              │  Browser dashboards│
                                              └────────────────────┘
```

Three facts that determine everything:

1. **Python is the server, Unreal is the client.** Start the bridge *first* or
   Unreal has nothing to connect to.
2. **The connection is made by actors in the level** — one `FirmsDroneLink`
   per drone. If they are not in the map you are playing, nothing connects, no
   matter what else is running.
3. **One TCP port per drone** — `Drone_1` → 1234, `Drone_2` → 1235.

### Which map has the relay

This tripped up the whole integration:

| Map | Fire? | Link actors? |
|---|---|---|
| `firespread` | ✅ 30 burning bushes | ❌ **none** |
| `pythonserver` | ❌ | demo stubs only |
| **`firespread_live`** | ✅ 30 burning bushes | ✅ `FirmsLink_Drone_1`, `FirmsLink_Drone_2` |

`firespread_live` is built by `scripts/ue_make_synced_map.py`, which strips the
demo stubs out of the fire map, spawns one `FirmsDroneLink` per drone at its
station, and saves under a new name. The originals are untouched. Rerun it any
time you change the drone roster:

```bash
"/Users/Shared/Epic Games/UE_5.6/Engine/Binaries/Mac/UnrealEditor-Cmd" \
  UE5-Easy-Runtime-Python-Plugin-master/TP_Python.uproject \
  -run=pythonscript -script="$PWD/scripts/ue_make_synced_map.py" \
  -unattended -nosplash -nullrhi
```

> If the dashboard chip stays on `MODEL`, check that the level you are playing
> contains the `FirmsDroneLink` actors — and remember the chip only turns
> `UNREAL` once telemetry is **fresh**, so a simulator that connected and then
> froze correctly falls back to `MODEL` after 2 seconds.

### Why the chip can lie if you let it

The chip reports `UNREAL` only for frames that are the full 23 fields *and*
carry the magic value in field 6. That strictness is deliberate: `bp_tcpRelay`
sends three random floats per frame, and when the bridge padded short frames
those were accepted as a pose and drawn as a drone parked exactly at the
georeference origin, labelled `UNREAL`. The socket was healthy; the data was
fiction. Now such frames are dropped and the drone stays on the model.

---

## 9.2 Demo A — dashboards only (2 minutes, always works)

The fastest way to show the system. **No Unreal required.**

```bash
cd ~/drone-project
./scripts/start_dashboards.sh
```

Both portals open. Then:

1. **Admin** → set the autonomy condition (C1 / C2 / C3) → **Launch session**
2. **Operator** opens. Narrate as it runs:
   - **T+20s** a 55% detection appears — *below the 0.75 threshold, so the AI
     stays silent. That restraint is deliberate.*
   - **T+55s** an 88% fire triggers a recommendation
   - Click **Accept** — *the latency you just took was recorded in milliseconds*
   - **T+110s** wind rises, FFDI → SEVERE
   - **T+165s** Drone 2's battery degrades — *now the fastest response conflicts
     with keeping the aircraft*
3. Click a fire in the queue → assign a drone manually
4. **End**, then **Admin → Sessions & data** for the metrics and the JSONL file

This is the demo to use for a supervisor meeting or a CoC talk. It is
self-contained and nothing can fail to load.

---

## 9.3 Demo B — with the Unreal simulation

Adds the real 3D world driving the drone positions.

**Terminal 1 — start the bridge first:**

```bash
cd ~/drone-project
python3 server/bridge.py
```

Wait for:

```
[relay] listening for Drone_1 on 127.0.0.1:1234
[relay] listening for Drone_2 on 127.0.0.1:1235
```

**Terminal 2 — launch Unreal on the live map:**

```bash
cd ~/drone-project/UE5-Easy-Runtime-Python-Plugin-master
"/Users/Shared/Epic Games/UE_5.6/Engine/Binaries/Mac/UnrealEditor" \
  "$PWD/TP_Python.uproject" /Game/ThirdPerson/Maps/firespread_live \
  -game -windowed -resx=1280 -resy=720
```

**First launch compiles shaders — allow 5–15 minutes.** Later runs are ~1–2 min.

**Browser:** open <http://localhost:8000/operator> and click **Start session**.

### Confirming the link

```bash
lsof -nP -iTCP:1234 | grep ESTABLISHED
```

An established pair means the socket is up:

```
Python     127.0.0.1:1234->127.0.0.1:61808 (ESTABLISHED)
UnrealEdi  127.0.0.1:61808->127.0.0.1:1234 (ESTABLISHED)
```

The dashboard chip switches `MODEL` → `UNREAL` once Unreal sends its first
parseable frame, and each drone card's source flips to `unreal`.

---

## 9.4 Demo C — drone-camera fire imagery

For showing what the drone's sensor sees (the Michael/CV workstream):

```bash
cd ~/drone-project/UE5-Easy-Runtime-Python-Plugin-master
open -a "/Users/Shared/Epic Games/UE_5.6/Engine/Binaries/Mac/UnrealEditor.app" --args \
  "$PWD/TP_Python.uproject" \
  -ExecCmds="py ~/drone-project/scripts/ue_bushfire_scene.py"
```

~8 minutes. Writes to `datasets/bushfire/` with per-frame altitude, camera
pitch, slant range and ground sample distance.

---

## 9.5 Order of operations — the rule that matters

```
1. bridge.py        (must be first — it is the TCP server)
2. Unreal           (connects as a client)
3. Browser          (connects to the bridge over HTTP/SSE)
```

Start Unreal first and it finds nothing listening. There is no retry loop in
`bp_tcpRelay`, so you must restart Unreal, not just the bridge.

---

## 9.6 Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Chip stays on `MODEL` | Level has no `bp_tcpRelay` | Play `firespread_live`, not `firespread` |
| Chip stays on `MODEL`, socket IS established | Unreal still compiling shaders | Wait; watch the game window |
| `Errno 48 Address already in use` | Old bridge still holding the port | `pkill -9 -f server/bridge.py` |
| Dashboard says "Not connected" | Bridge not running | `python3 server/bridge.py` |
| Unreal launches then quits | Path contains a space and was unquoted | Quote the `.uproject` path |
| Both sides silent, no error | recv/recv deadlock | Unreal must send first ([doc 4 §4.3](04-architecture.md)) |

---

## 9.7 Verification status — be precise when demoing

| Claim | Status |
|---|---|
| Dashboards run and record data | ✅ verified repeatedly |
| Manual + AI task assignment | ✅ verified with real mouse clicks |
| Bridge ↔ Unreal TCP socket connects | ✅ verified — ESTABLISHED both directions |
| Telemetry flowing from `pythonserver` | ✅ verified earlier (23 fields, 321 frames) |
| Telemetry flowing from `firespread_live` | ⚠️ **not yet confirmed** — map was rebuilt with `relay1` added; needs one full run past shader compile |

If you are demoing to someone who matters, **use Demo A**. It is fully verified
and cannot fail. Bring in Unreal (Demo B) once you have watched
`firespread_live` flip the chip to `UNREAL` yourself at least once.


---

## 9.x Running it on HPC

The same demo, hosted on the university cluster instead of your laptop.

```bash
ssh deakin-hpc '/slurm/bin/sbatch ~/firms/scripts/hpc_run_prototype.sh'
./scripts/hpc_connect.sh
```

The first command starts one SLURM job on a GPU node running the packaged
Linux build, the bridge, and both dashboards. The second forwards a local port
through the login node and opens the Operator Portal — compute nodes are not
reachable from outside the university network.

Give it 1–3 minutes (queue plus Unreal start). `hpc_connect.sh` tells you if
nothing is running yet.

To stop: `ssh deakin-hpc '/slurm/bin/scancel <jobid>'`. Closing the tunnel with
Ctrl-C leaves the job running.

> Check the chip reads `UNREAL 30Hz`, not `MODEL`. `~/firms/.running` records
> `UNREAL=yes` only after the bridge has validated real pose frames, so it is a
> trustworthy indicator — it cannot be satisfied by a stub that merely opens a
> socket.
