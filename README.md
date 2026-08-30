# FIRMS — Adaptive Automation for Multi-Drone Bushfire Response

**[Read the project page →](https://pusse-01.github.io/firms/)**

A research instrument for studying whether adaptive automation reduces the
cognitive load of a human operator supervising multiple drones during a
bushfire emergency.

A bushfire is simulated in Unreal Engine 5 over real Grampians terrain. Drones
fly over it, a trained YOLO detector finds fire and smoke in their camera
feeds, and a planner decides where they should go. A human operator supervises
through a web dashboard — and every decision they make is recorded alongside
what their eyes, face and brain were doing at that moment.

The simulation is not the research. It is the instrument the research runs on:
good enough to be believable, and reproducible enough that every participant
meets an identical emergency.

## What is in this repository

| | |
|---|---|
| [`docs/`](docs/) | The full documentation, written for someone who has never opened Unreal Engine |
| [`site/`](site/) | The project page published at [pusse-01.github.io/firms](https://pusse-01.github.io/firms/) |

Start with [`docs/README.md`](docs/README.md), which orders the thirteen
documents and carries an honest status table of what works and what does not.

## Where the code is

The implementation repository is **private**, because it carries licensed
Unreal Engine marketplace content that may not be redistributed. The
documentation here describes it in full; paths such as `server/bridge.py` and
`tests/test_bridge_protocol.py` refer to that repository.

If you need access for review or collaboration, please get in touch.

## Selected results

The fire detector is trained on D-Fire (21,527 annotated photographs) mixed
with synthetic frames rendered from the simulator itself, whose bounding boxes
are derived from the engine's own actor transforms rather than drawn by hand.

| YOLO11-s · 80 epochs @ 640 px | mAP@50 | mAP@50-95 |
|---|---|---|
| All classes | 0.778 | 0.450 |
| Smoke | 0.838 | 0.513 |
| Fire | 0.719 | 0.389 |

See [`docs/10-fire-detection.md`](docs/10-fire-detection.md) for the training
pipeline, and [`docs/12-scenario-library.md`](docs/12-scenario-library.md) for
the eight experimental scenarios and the automation literature each one
manipulates.
