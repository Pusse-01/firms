# Capturing drone-camera imagery from the FIRMS Unreal sim

Notes from getting `scripts/ue_capture_fire.py` working on macOS. Three
non-obvious failure modes cost most of the time; they are documented here so
the next capture run does not rediscover them.

## What the imagery is for

Michael McDonnell trains the fire-detection model and needs frames that show
**what the drone's camera actually sees**, with the real-world geometry stated
so he can reproduce the conditions in Unity.

From the 6 Aug meeting, the previous hand-off was rejected because it was an
editor view, not a sensor view:

> "it's clearly not it operating in the actual environment ... I'm assuming
> that's not taken from the actual drone, that's just from the editor"

He also asked specifically for the variables that change the feed: camera
looking straight down versus ahead, fire size, and altitude — plus fire sizes
"in real world units".

## Failure mode 1 — camera buried in terrain

Fire actors in `firespread` sit at Z ≈ 10 uu, but Cesium World Terrain streams
to real Grampians elevation. Placing the camera at "fire Z + 30 m" put it
underground; frames showed unlit tile backfaces.

`BP_BurningBush` Z values range −625 to +1619 uu, so no single actor is a
reliable ground reference.

## Failure mode 2 — sky renders as transparent

`SceneCaptureComponent2D` with `SCS_FINAL_COLOR_LDR` writes **alpha = 0** for
sky. Exported straight to PNG that displays as a transparency checkerboard —
which is exactly the artefact Michael called out. RGB is correct; only alpha
is wrong.

Fix: flatten alpha after export.

```bash
ffmpeg -i frame.png -vf "format=rgb24" frame_flat.png
```

`scripts/package_fire_views.py` does this for every frame before zipping.

## Failure mode 3 — Cesium streams around the *viewport*, not your camera

This is the important one.

**Cesium selects which terrain tiles to load based on the active editor
viewport camera. A `SceneCapture2D` does not drive tile selection.**

So a capture camera moved somewhere the viewport has never looked renders an
empty world — pure black frames, regardless of altitude or pitch.

Fix: move the editor viewport camera to the same pose as the capture camera
before each shot, then allow ticks for tiles to stream in.

```python
sub = unreal.get_editor_subsystem(unreal.UnrealEditorSubsystem)
sub.set_level_viewport_camera_info(location, rotation)
```

`SETTLE_TICKS` must be generous (90+) or frames are captured mid-stream and
show partially loaded terrain.

## Terrain collision

`Cesium3DTileset.create_physics_meshes` defaults to **off**, so line traces
find nothing and terrain height cannot be measured. Enabling it at runtime does
not retro-fit collision to already-streamed tiles — they must re-stream.

If the trace fails, the script falls back to the altitude of `DynamicPawn`
(Z = 8240 uu), which the map author placed above terrain. The manifest records
which method was used in `ground_reference`, so frames derived from the
fallback are identifiable.

## Fire sizes

Do **not** quote `get_actor_bounds()` on `BP_BurningBush` as fire size. Those
actors are scaled 20× and carry a large fire-spread trigger sphere; whole-actor
bounds measure ~221 m, which is meaningless as a flame dimension.

Instead the script spawns `Blueprint_Effect_Fire` at **known heights**
(2 m / 6 m / 15 m) so the manifest can state exact real-world sizes. The
background bushes stay in frame as scene dressing and are labelled as such.

## Other macOS specifics

- UE 5.6 writes logs to `~/Library/Logs/Unreal Engine/<Target>/`, **not**
  `<Project>/Saved/Logs/` as on Windows.
- Capture needs a real RHI. `-nullrhi` disables rendering, so frames are empty.
- Python object references to UObjects go stale once the editor finishes
  loading a world — re-acquire actors by label each tick.
- Run setup from inside the tick callback, not at `-ExecCmds` time, or the
  editor's startup-map load wipes spawned actors.
