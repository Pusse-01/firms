# 5 · Connecting the UI to the Simulation

> **Historical.** This document records *why* the UI was rebuilt and what the
> gap was. The portals are now live — for the user guide, read
> [doc 8](08-dashboards.md).

---

## 5.1 What used to exist

`demo/firms-demo.html` was a **visual mockup**. It contained a scripted timeline
that played out a fictional mission — drones move, fires appear, recommendations
arrive — all from hard-coded JavaScript.

Verified at the time: it made **zero** network calls. No WebSocket, no `fetch`,
nothing. It demonstrated the interaction design and nothing more, so once
`server/static/operator.html` was reading real state the mockup was deleted.

---

## 5.2 The gap, precisely

```
Unreal ──TCP:1234──► Python                     Web UI
  ✅ working, numbers flowing         ❌ nothing crosses this line
```

Python already holds everything the UI needs: drone positions, task state, fire
locations. It just has no way to publish them to a browser, and no way to
receive operator commands back.

A browser **cannot** open a raw TCP socket. It speaks HTTP and WebSocket. So a
bridge is required — this is not optional plumbing, it is the missing component.

---

## 5.3 Recommended design

Add one Python process that owns all state and speaks both protocols.

```
┌──────────┐  TCP :1234    ┌─────────────────────┐  WebSocket :8000  ┌─────────┐
│  Unreal  │ ◄───────────► │   Bridge Server     │ ◄───────────────► │ Browser │
│          │  23 floats    │   (FastAPI +        │   JSON            │  UI     │
│          │               │    tcp_relay)       │                   │         │
└──────────┘               │                     │                   └─────────┘
                           │  owns world state   │
                           │  runs YOLO          │
                           │  runs the planner   │
                           └─────────────────────┘
```

Why a single process: the mission state must have exactly one owner. If both the
relay and the web server keep their own copy they will drift, and you will spend
weeks chasing inconsistencies.

**Stack:** FastAPI (HTTP + WebSocket in one), `uvicorn` to serve it. Both are
small, well documented, and standard in research code.

---

## 5.4 Message contract

Design this before writing code — it is the thing you will regret rushing.

### Server → browser, ~10 Hz

```json
{
  "t": 123.4,
  "drones": [
    {"id": "Drone_1", "lat": -37.2281, "lon": 142.5244,
     "alt_m": 100, "yaw": 271.5, "battery": 0.82,
     "mode": "EN_ROUTE", "task": "F2"}
  ],
  "fires": [
    {"id": "F2", "lat": -37.2280, "lon": 142.5244,
     "confidence": 0.88, "state": "confirmed", "assigned_to": "Drone_1"}
  ],
  "environment": {"wind_kmh": 24, "wind_dir": 210, "ffdi": "severe"},
  "recommendation": {
    "id": 7, "action": "assign", "drone": "Drone_1", "target": "F2",
    "confidence": 0.88, "reason": "Nearest asset with IR payload"
  }
}
```

### Browser → server, on operator action

```json
{"type": "decision", "rec_id": 7, "verdict": "accept", "latency_ms": 2400}
{"type": "manual_command", "drone": "Drone_1", "action": "recall"}
```

> **`latency_ms` is not incidental — it is your primary dependent variable.**
> Decision latency, accept/override rate and intervention counts are what
> Study 5 measures. Log them at the moment the operator clicks, with the
> timestamp taken in the browser, and carry them through to the bridge.

---

## 5.5 A working skeleton

```python
# scripts/bridge_server.py
import asyncio, json, sys
from fastapi import FastAPI, WebSocket
sys.path.insert(0, "python_unreal_relay-5.5.3")
from tcp_relay import TCP_Relay, create_fields_string

app = FastAPI()
relay = TCP_Relay()                 # Unreal connects to this
world = {"drones": [], "fires": [], "recommendation": None}
clients: set[WebSocket] = set()


@app.websocket("/ws")
async def ws(sock: WebSocket):
    await sock.accept()
    clients.add(sock)
    try:
        while True:
            msg = json.loads(await sock.receive_text())
            if msg["type"] == "decision":
                # THIS is the research data - persist it immediately
                log_interaction(msg)
                apply_decision(msg)
    except Exception:
        pass
    finally:
        clients.discard(sock)


async def broadcast_loop():
    """Push world state to every connected browser at 10 Hz."""
    while True:
        if relay.message_in:
            parse_unreal_telemetry(relay.message_in, world)
        payload = json.dumps(world)
        for c in list(clients):
            try:
                await c.send_text(payload)
            except Exception:
                clients.discard(c)
        await asyncio.sleep(0.1)


@app.on_event("startup")
async def start():
    asyncio.create_task(broadcast_loop())
```

Run it:

```bash
uvicorn scripts.bridge_server:app --host 0.0.0.0 --port 8000
```

Then in the browser, replace the mockup's scripted timeline with:

```javascript
const ws = new WebSocket("ws://localhost:8000/ws");
ws.onmessage = (e) => renderWorld(JSON.parse(e.data));

function onOperatorDecision(recId, verdict, shownAt) {
  ws.send(JSON.stringify({
    type: "decision", rec_id: recId, verdict: verdict,
    latency_ms: Date.now() - shownAt
  }));
}
```

The mockup already has `renderWorld`-shaped functions — its render code is
reusable. Only the data source changes.

---

## 5.6 Sensible build order

| Step | Deliverable | Roughly |
|---|---|---|
| 1 | Bridge serves fake state; UI renders it over WebSocket | 1 day |
| 2 | Real Unreal telemetry replaces the fake state | 1 day |
| 3 | Operator decisions flow back and are logged to JSONL | 1 day |
| 4 | Camera frames reach the bridge (§4.5) | 2–3 days |
| 5 | Detections and recommendations drive the UI | 2–3 days |

Do step 1 with fake data first. It decouples UI work from simulator work, and
you can develop the interface without Unreal running at all.

---

## 5.7 Two things to decide early

**Coordinates.** Unreal works in centimetres from an arbitrary origin; the UI
needs latitude/longitude. Convert **once**, in the bridge, using
`CesiumGeoreference`'s transform functions. Never let raw Unreal units reach the
browser — that mistake spreads quickly.

**Recording.** Every message crossing the bridge should be appended to a JSONL
file with a timestamp on the simulation clock. That file *is* your experimental
data. Build it in from day one rather than adding it later, because a session
you failed to record cannot be recovered.

---

Next: [Connecting AI](06-ai-integration.md)
