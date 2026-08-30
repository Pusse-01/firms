# 10 · Fire Detection

How the detector was trained, how it turns a bounding box into a grid
reference, and how to run it.

---

## 10.1 What this replaces

The project inherited `python_unreal_relay-5.5.3/yolov8n.pt` sitting next to
four near-identical scripts that called it "the fire detection model". It was
the stock YOLOv8-nano checkpoint: 80 COCO classes of person, car and dog, with
no fire class at all. It could never have detected fire, and nothing in the code
said so.

It has been deleted. Keeping a file that cannot do the job next to code that
claims it does is worse than having nothing.

---

## 10.2 The two data sources

| Source | What it is | What it contributes |
|---|---|---|
| **D-Fire** | 21,527 photographs annotated in YOLO format | variety, and negatives |
| **Synthetic** | Frames rendered from our own Unreal scene | the deployment domain |

### D-Fire

From Pedro Vinícius de Almeida Borges de Venâncio et al., mirrored on the
Hugging Face Hub as `badsaarow/d-fire`. Public, ungated, no token.

Two classes: `0 = smoke`, `1 = fire`.

The important part is not the 21,527 images. It is that thousands of them are
**negatives** — images with no fire in them at all. Those are what stop the
detector calling every sunset, every orange roof and every plume of dust a
wildfire. A dataset of nothing but fire produces a model that finds fire
everywhere.

### Synthetic frames

The detector runs on frames from *this* simulator: Cesium terrain, Cascade
particles, Unreal's tonemapper, a downward camera at 60–300 m. D-Fire is
photographs, nearly all from the ground.

`scripts/ue_fire_dataset.py` renders randomised bushfires — varying fire-front
size, forest density, sun angle, altitude, pitch and bearing — and derives every
bounding box from the engine's own actor transforms. Nobody draws a box.

For each camera pose:

1. Build an axis-aligned box around each flame or smoke emitter, sized from its
   scale.
2. Project its eight corners through the pinhole model implied by the capture
   camera's horizontal FOV.
3. Drop emitters behind the camera, off-frame, or smaller than 10 px.
4. Drop emitters the terrain hides, by line-tracing from the camera to a point
   a third of the way up the plume.
5. Merge overlapping same-class boxes.

Steps 3–5 are the ones that matter. Without the occlusion trace the labels claim
fire behind a ridge. Without merging, a continuous flame front is annotated as
twenty-six separate small fires and the model learns exactly that.

About a fifth of poses are aimed deliberately **away** from the fire and produce
empty label files. Those teach the detector what bare terrain and unburnt forest
look like.

```bash
"/Users/Shared/Epic Games/UE_5.6/Engine/Binaries/Mac/UnrealEditor.app/Contents/MacOS/UnrealEditor" \
    UE5-Easy-Runtime-Python-Plugin-master/TP_Python.uproject \
    -ExecCmds="py scripts/ue_fire_dataset.py"
```

Then **look at the labels before training on them**:

```bash
python3 tests/test_projection.py     # the camera maths, without Unreal
```

Generated labels are never eyeballed, so a sign error would not announce
itself — it would quietly train the detector on boxes in the wrong half of every
image. Unreal is left-handed and Z-up while nearly every reference for this
maths is right-handed and Y-up, which is exactly the mismatch that produces a
plausible, mirrored result.

### Why both

A model trained only on photographs meets a domain it was never shown. A model
trained only on synthetic frames learns Unreal's particle system rather than
fire. They are mixed for training, and the synthetic frames are **also** kept as
a separate `sim` split so the domain gap can be measured instead of assumed.

---

## 10.3 Building the dataset

```bash
# Real photographs only (~3.1 GB download, resumes if interrupted)
python ml/fire_dataset.py --out datasets/fire

# Mixed with your own Unreal renders
python ml/fire_dataset.py --out datasets/fire --synthetic datasets/ue_fire

# Synthetic only, no download
python ml/fire_dataset.py --out datasets/fire --synthetic datasets/ue_fire --skip-real
```

Produces:

```
datasets/fire/
├── images/train  labels/train     D-Fire train + synthetic
├── images/val    labels/val       held out of D-Fire train, deterministic
├── images/test   labels/test      D-Fire's own test split, never trained on
├── images/sim    labels/sim       synthetic only, for the domain-gap report
└── fire.yaml
```

The train/val split is by hash of the filename, not by shuffle. That way it
reproduces on a different machine and survives the parquet row order changing.

---

## 10.4 Training

On the Deakin HPC:

```bash
./scripts/hpc_setup_ml.sh          # once — builds a self-contained venv
sbatch scripts/hpc_train_fire.slurm
```

Locally, if you have a GPU:

```bash
python ml/train_fire.py --data datasets/fire/fire.yaml --epochs 80
```

### The choices, and why

| Setting | Value | Reason |
|---|---|---|
| model | `yolo11s` | runs per camera frame beside a game engine; `n` is weaker on the small, low-contrast plumes that matter at 250 m, `m`+ blows the frame budget |
| imgsz | 640 | frames are 1280×720; smoke is a large diffuse blob and survives the downscale |
| `flipud` | 0.5 | a downward camera has no canonical up |
| `degrees` | 15 | same reason |
| HSV aug | modest | fire is defined by colour as much as shape — keep "orange" informative |
| `cos_lr` | on | the run is long enough that cosine beats the linear default |
| patience | 25 | D-Fire has enough near-duplicates that val mAP plateaus early |

`flipud` and full rotations are *wrong* for D-Fire's ground-level photographs
and *right* for the deployment domain. That trade is deliberate.

### The environment

`scripts/hpc_setup_ml.sh` builds a **self-contained** venv with its own matched
torch and torchvision, rather than inheriting the cluster's pytorch module. Two
failures drove that, both of which only appeared on a compute node after the job
had queued:

- the module's torch reports a bare `2.7.1` with no build suffix, so pip had no
  way to resolve a matching torchvision and installed 0.28 — whose compiled
  extension does not register `torchvision::nms`;
- `module load python/3.13` puts anaconda's site-packages on `PYTHONPATH`, so
  pip counted `typing_extensions` and `tqdm` as already satisfied and installed
  neither into the venv. Everything imported on the login node, where
  `PYTHONPATH` is still set, and nothing imported in a batch job.

The setup script therefore unsets `PYTHONPATH` before installing and verifies
under `env -i`, which is exactly what a Slurm job sees.

---

## 10.5 Results

Trained on 15,818 images, validated on 1,403, with D-Fire's 4,306-image test
split held back entirely.

Run `fire_20260828T013958Z` — YOLO11-s, 80 epochs at 640 px, on one HPC GPU
node:

| | mAP@50 | mAP@50-95 |
|---|---|---|
| **all** | **0.778** | **0.450** |
| smoke | 0.838 | 0.513 |
| fire | 0.719 | 0.389 |

Precision 0.773, recall 0.725. Inference is 0.9 ms per image on the training
GPU, and roughly 45 ms on the M3 — either way far inside the 0.5 s scan
interval, so detection is not what limits the loop.

Smoke scores higher than fire, and that is the useful asymmetry: from 250 m a
plume is large, slow and high-contrast against terrain, while flame is small,
often occluded by canopy, and easily confused with sunlit orange ground. It
also matches the operational case — a spotter drone sees the smoke column
before it sees anything burning.

Read `mAP@50-95` for what it is. Fire has no crisp boundary, so the tight-IoU
half of that average is measuring agreement about where a fire front "ends",
which the annotators themselves do not agree on. `mAP@50` is the number that
tracks whether the thing was found.

`ml/train_fire.py` writes `summary.json` beside the run and copies the best
weights plus their provenance to `models/fire_yolo.pt` and
`models/fire_yolo.json`. Weights on their own say nothing about what they were
trained on, and these get copied between machines — which is how the previous
"fire model" ended up being an unidentifiable COCO checkpoint.

Bring them back:

```bash
./scripts/hpc_fetch_model.sh --list     # what runs exist
./scripts/hpc_fetch_model.sh            # fetch the deployed weights
```

---

## 10.6 Geolocation

A detection is a box in an image. The operator tasks aircraft to coordinates.

Given the camera's altitude above ground, its downward pitch and its field of
view, a pixel maps to a bearing and a depression angle; ground range is
`altitude / tan(depression)`, and the fire's position follows from the drone's.

Three details that are easy to get wrong, and were:

**The ground point is the bottom of the box, not the centre.** Fire is annotated
as a region standing on the ground with the plume rising from it. Using the
centre puts the fix partway up the flame — about 47 m of extra range at 250 m
and 45°.

**Vertical FOV is derived, not configured.** It follows from the horizontal FOV
and the frame's aspect ratio. The scripts this replaces carried both as separate
constants that disagreed with the actual render target, skewing every fix
vertically.

**Above the horizon there is no answer.** A look angle at or above level has no
ground intersection, and the function returns `None`. The old code produced a
coordinate anyway, which is how a fire ends up plotted on the far side of the
map.

### The error is large and asymmetric

Range error grows as `altitude / sin²(depression)`. One degree of pointing error
moves the fix:

| Altitude | Depression | Error per degree |
|---|---|---|
| 250 m | 60° | 5.8 m |
| 250 m | 50° | 7.4 m |
| 250 m | 15° | 65.1 m |

So a shallow look angle is far worse than a steep one. Every detection carries
its own `range_error_m` rather than being treated as equally precise.

Flat terrain is assumed. Over the Grampians that is wrong by tens of metres on a
slope. Fixing it properly means ray-casting in Unreal and sending the hit point
over the existing link — not improving this maths.

`tests/test_geolocation.py` checks all of it against answers derivable without
the implementation, and needs no weights, torch or ultralytics.

---

## 10.7 Running detection live

```bash
FIRMS_DETECT_DIR=/path/to/unreal/frames python3 server/bridge.py
```

The bridge watches that directory. For each new image it runs the model and, if
a camera pose is available, geolocates every `fire` detection and injects it as
a contact the operator can be tasked to.

Camera pose comes from a JSON sidecar written next to the frame:

```json
{
  "lat": -37.2205, "lon": 142.5140,
  "altitude_agl_m": 250.0,
  "heading_deg": 143.0,
  "camera_pitch_deg": 50.0,
  "hfov_deg": 70.0,
  "width": 1280, "height": 720
}
```

Without pose the detection is still logged, flagged as unlocated. It is *not*
given the drone's own position, which would put every fire directly under the
aircraft.

Repeated detections within 120 m merge into one contact. Without that, a drone
orbiting a single fire produces a queue of forty, and the operator's workload
measurement is dominated by the frame rate rather than by the mission.

Smoke is logged but never geolocated: a plume drifts downwind, so its fix would
be kilometres from the fire that made it.

Check what the detector thinks of itself:

```bash
curl -s http://localhost:8000/api/detector | python3 -m json.tool
```

### It is off by default, on purpose

With `FIRMS_DETECT_DIR` unset, fires come only from the scenario timeline. That
is what a controlled experiment wants: a scripted timeline is identical for
every participant and a live detector is not. Turn the detector on to
demonstrate the full loop, and off to run a study.

---

## 10.8 Offline batch detection

For scoring a folder of captures:

```bash
python3 scripts/detect_frames.py --input datasets/bushfire --weights models/fire_yolo.pt
```

Writes a CSV and a JSONL of every detection. Runs on Apple Silicon via MPS.

---

Next: [Physiological and Behavioural Data](11-physiological-data.md)
