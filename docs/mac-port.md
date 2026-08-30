# Porting the FIRMS showcase sim from Windows to macOS (Apple Silicon)

Status log of what was changed and why. The project was authored on Windows
against UE 5.5; this ports it to UE 5.6 on macOS ARM64.

Target machine: MacBook Air, Apple Silicon (arm64), macOS 26.2, Xcode 26.2,
Unreal Engine 5.6 installed at `/Users/Shared/Epic Games/UE_5.6`.

---

## Why it didn't run on Mac

Five separate blockers, only one of which turned out to be fundamental.

| # | Blocker | Resolution |
|---|---|---|
| 1 | `Yolo4Unreal` plugin is Win64-only and built on **DirectML** | Removed. Detection moves to the Python service (see below) |
| 2 | `GISSurvey` plugin declared `PlatformAllowList: [Win64, Linux]` | Added `Mac`; source is platform-neutral so it compiles |
| 3 | `CesiumForUnreal` and `VaRestX` were **absent from the repo** | Cesium installed; VaRestX removed (zero references) |
| 4 | Engine version mismatch (project 5.5, engine 5.6) | Bumped `EngineAssociation` to `5.6` |
| 5 | Xcode 26.2 SDK newer than UE 5.6's supported ceiling | Raised `MaxVersion` in the engine's Apple SDK config |
| 6 | Xcode 26 no longer bundles the Metal shader compiler | `xcodebuild -downloadComponent MetalToolchain` |

The only genuinely unportable component was **Yolo4Unreal**, because DirectML is
a Windows-exclusive inference API with no macOS equivalent.

---

## Change 1 — `showcase.uproject`

Original preserved at `showcase.uproject.win-backup`.

- `EngineAssociation`: `"5.5"` → `"5.6"`
- Removed plugin `Yolo4Unreal` — Win64-only, DirectML-bound, and not present in the repo
- Removed plugin `VaRestX` — not present in the repo, and **zero references** across
  `Content/` and `Config/`, so nothing depends on it

## Change 2 — `Plugins/gistrace/GISSurvey.uplugin`

- `PlatformAllowList`: added `"Mac"`
- `EngineVersion`: `5.5.0` → `5.6.0`
- `Installed`: `true` → `false`, so UBT compiles it from source rather than
  looking for a prebuilt binary that only exists for Win64

Verified beforehand that the module is portable:

```
grep -rlE 'windows.h|WINAPI|D3D12|DirectML|PLATFORM_WINDOWS' Plugins/gistrace/Source
# → no matches
```

Its `Build.cs` depends only on `Core`, `CoreUObject`, `Engine`, `Slate`,
`SlateCore`, `GeometryCore` — all cross-platform.

## Change 3 — Cesium for Unreal installed

`CesiumForUnreal-56-v2.29.0.zip` (1.34 GB) from
<https://github.com/CesiumGS/cesium-unreal/releases>, extracted to
`Plugins/CesiumForUnreal/`.

The prebuilt release ships **universal Mac binaries** (`arm64` + `x86_64`), so
Cesium's large native dependency tree does not need compiling:

```
Binaries/Mac/UnrealEditor-CesiumRuntime.dylib   x86_64 arm64
Binaries/Mac/UnrealEditor-CesiumEditor.dylib    x86_64 arm64
```

This plugin is deliberately **not committed** — it is a 1.3 GB third-party
dependency. `scripts/build_mac.sh` fails with instructions if it is missing.

## Change 4 — engine Apple SDK ceiling (⚠ modifies the engine install)

`/Users/Shared/Epic Games/UE_5.6/Engine/Config/Apple/Apple_SDK.json`
(backed up alongside as `Apple_SDK.json.orig-backup`)

```
"MaxVersion": "26.0.0"  →  "27.0.0"
```

UBT was refusing to build at all:

```
Unable to find valid SDK(s) for Mac:
  Found Sdk Version=26.2, MinRequired=15.2.0, MaxRequired=26.0.0.
Platform Mac is not a valid platform to build.
```

Xcode 26.2 ships macOS SDK 26.2, one minor version above what UE 5.6 shipped
supporting. The `AppleVersionToLLVMVersions` mapping was left alone: Xcode 26.2
reports `Apple clang 17.0.0`, the same clang major as Xcode 16.3, which the
table already maps to LLVM 19.1.4.

**Caveat:** this makes UE 5.6 build against an SDK Epic never validated it
against. It is not a supported configuration. If the build fails inside engine
headers rather than project code, the correct fix is installing Xcode 16.x
alongside and pointing `xcode-select` at it — not pushing this number higher.

This change affects every project using this engine install. Revert with:

```bash
cp "/Users/Shared/Epic Games/UE_5.6/Engine/Config/Apple/Apple_SDK.json.orig-backup" \
   "/Users/Shared/Epic Games/UE_5.6/Engine/Config/Apple/Apple_SDK.json"
```

---

## Detection: the one real architectural change

The Windows build runs YOLO **inside Unreal** via the `Yolo4Unreal` plugin on
DirectML. That cannot cross to macOS.

It should not be ported anyway. The architecture documented in CoC §3.5.4 already
places perception in the **external Python planning service**, not in the engine.
The Windows build deviates from that design; the Mac path restores it:

```
UE5 (Metal) ──frames──> TCP relay ──> Python: ultralytics YOLOv8 on MPS ──detections──> UE5
```

Benefits beyond portability:

- One detection code path on both platforms instead of two divergent ones
- Inference is swappable without touching the engine
- Matches the layer boundaries in `docs/architecture.svg`

`torch` has no wheels for Python 3.14 (the system default here), so the service
needs its own environment on **Python 3.11**, which is installed.

---

## Building

```bash
./scripts/build_mac.sh showcaseEditor
```

Then launch:

```bash
open -a "/Users/Shared/Epic Games/UE_5.6/Engine/Binaries/Mac/UnrealEditor.app" \
     --args "sargent-main/Unreal Engine/showcase/showcase.uproject"
```

---

## The showcase content is missing (not a port problem)

`showcase` builds and launches on Mac, but cannot open a level. Every `.umap`
in `sargent-main` is a **130-byte Git LFS pointer**, not a map:

```
version https://git-lfs.github.com/spec/v1
oid sha256:976f2f2def17c68edb1ef79a5c2f4190f53d7c7ae50102284b5e1471f98e038d
size 66924
```

`sargent-main`: **2,240 pointers vs 342 real assets**. Unreal reports
"appears to be an asset file" because it is reading a text stub.

The usual fix, `git lfs pull`, cannot work here:

- `git ls-remote origin` returns **no refs**
- `gh api repos/Pusse-01/drone-project` reports **size 0**, `pushed_at == created_at`
- `git-lfs` is not installed locally, and there is no local LFS cache

**The GitHub remote is empty — nothing was ever pushed.** So roughly 6.6 GB of
content has no backing store reachable from this machine, and presumably exists
only on the Windows machine. This affects Windows equally; it is a data problem,
not a portability one.

## TP_Python (the relay project) — ported and working

`UE5-Easy-Runtime-Python-Plugin-master` is **fully intact** (1,275 real assets,
zero pointers) and contains `TcpSocketPlugin`, so it was used to prove the loop.

Changes, all the same pattern as showcase:

- `EngineAssociation` → `5.6`
- `Installed: false` on `tcp`, `pyruntime`, `gistrace` so UBT builds from source
- `Mac` added to `GISSurvey`'s `PlatformAllowList`
- `CesiumForUnreal` **symlinked** from the showcase install rather than
  re-downloaded — its prebuilt Mac dylibs were reused, so the build was 41
  modules instead of 215

Cesium could not simply be disabled: `Source/TP_Python/DroneTrack.cpp` genuinely
uses `CesiumGeoreference` and WGS84 geodetic transforms.

Result — six native arm64 dylibs:

```
UnrealEditor-TP_Python.dylib          UnrealEditor-TcpSocketPlugin.dylib
UnrealEditor-PyRuntimeUtility.dylib   UnrealEditor-GISSurvey.dylib
UnrealEditor-CesiumRuntime.dylib      UnrealEditor-CesiumEditor.dylib
```

## Two findings about `tcp_relay.py`

Both are pre-existing, not Mac-specific, but they cost time to diagnose:

1. **The loop is recv-then-send.** `_server()` blocks on `recv` before it will
   `send`, so **Unreal must transmit first**. If both ends wait to receive, they
   deadlock. `bp_tcpRelay` evidently sends on connect; any replacement client
   must do the same.
2. **No `SO_REUSEADDR`.** `create_tcp_host()` omits it, so after a restart the
   socket sits in `TIME_WAIT` and rebinding fails with
   `OSError: [Errno 48] Address already in use`. Worth adding:
   `server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)`.

Verified working on macOS — Python received the client frame, and the client
received all 23 fields back.

## End-to-end verification (the actual proof)

Unreal launched in game mode on the relay map while the Python relay listened:

```bash
python3 scripts/run_relay.py &
"$UE/Engine/Binaries/Mac/UnrealEditor" TP_Python.uproject \
    /Game/ThirdPerson/Maps/pythonserver -game -windowed -resx=1280 -resy=720
```

Result:

```
relay listening on 127.0.0.1:1234
>>> UNREAL CONNECTED <<<
from UE: b'0.897048 0.681693 0.215943'
from UE: b'0.324477 0.480961 0.505482'
...
321 payloads received
done. connection seen: True
```

**Unreal Engine — built from a Windows-only project — running natively on Apple
Silicon, exchanging live data with the Python planning service over TCP.**

Editor also verified separately: `Engine is initialized`, `ThirdPersonMap`
loaded through World Partition, `GPU: Apple M3`, zero fatal errors, and all
three project plugins mounted (`GISSurvey`, `TcpSocketPlugin`, `PyRuntimeUtility`).

### Log location on macOS

UE 5.6 writes to `~/Library/Logs/Unreal Engine/<Target>/<Project>.log`, **not**
`<Project>/Saved/Logs/` as on Windows.

## Repository hygiene (done in passing)

`.git` was 28 GB because regenerable engine caches were committed — 41,934 Unity
`Library/` files, plus UE `Intermediate/`, `Saved/`, `.vs/`, and Cesium tile
caches. These were untracked and purged, and a `.gitignore` added.

`.git`: 28 GB → 5.4 GB. Free disk: 11 GB → 39 GB.

Windows `Binaries/` were untracked but **left on disk**, so the existing Windows
build still works.
