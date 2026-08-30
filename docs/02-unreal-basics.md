# 2 · Unreal Engine for Absolute Beginners

You do not need to become an Unreal developer. You need to understand about
eight ideas well enough to open the project, find things, change them, and run
them. This document covers exactly those.

---

## 2.1 What Unreal Engine actually is

Unreal Engine is a **3D world simulator**. It was built for video games, and it
is now widely used for simulation research because it gives you, for free:

- realistic rendering (so a camera image looks like a real camera image)
- physics, collision, lighting, weather
- a scripting system for behaviour
- the ability to run without a screen, on a server

In this project Unreal's job is narrow and worth stating plainly:

> **Unreal renders the world and reports what the drones see.
> It makes no decisions.**

Every decision — where to fly, what is a fire, which drone goes where — happens
in **Python**. If you remember nothing else, remember that split.

---

## 2.2 The vocabulary (this is most of the battle)

| Term | Plain meaning | Analogy |
|---|---|---|
| **Project** | The whole application. Ours is `TP_Python.uproject`. | A Word document |
| **Editor** | The program you use to look at and change the project | Microsoft Word itself |
| **Level** / **Map** | One scene — one world you can load. Ours is `firespread`. | One page |
| **Actor** | Anything placed in a level: a tree, a drone, a light, a camera | An object on the page |
| **Component** | A part bolted onto an actor: a mesh, a camera, a particle emitter | A property of that object |
| **Blueprint** | Visual scripting — an actor with behaviour, built without writing C++ | A macro |
| **Static Mesh** | A 3D model with no behaviour (a tree trunk, a rock) | A picture |
| **Material** | How a surface looks: colour, shininess, texture | Formatting |
| **Particle System** | Fire, smoke, dust — thousands of small sprites | An animation |
| **Plugin** | An add-on that extends the engine (e.g. our TCP networking) | An add-in |
| **Content Browser** | The file explorer for everything inside the project | Finder |
| **World Outliner** | A list of every actor in the currently open level | Layers panel |
| **Details panel** | Properties of whatever you have selected | Inspector |

Two more that matter for us specifically:

- **`.uasset`** — Unreal's file format. Every tree, material and blueprint is a
  `.uasset` inside `Content/`. They are **binary** — you cannot open them in a
  text editor, only inside the Unreal Editor.
- **Unreal Unit (uu)** — the engine's distance unit. **1 uu = 1 centimetre.**
  So a 10 m tall tree is 1000 uu. Every coordinate you see is in centimetres.

---

## 2.3 The editor window, panel by panel

When the editor opens you see roughly this layout:

```
┌──────────────────────────────────────────────────────────────────────┐
│  MENU BAR      File  Edit  Window  Tools  Build  Help                │
├──────────────────────────────────────────────────────────────────────┤
│  TOOLBAR       [Save] [Content] ▶ Play  ⏸ Simulate  [Platforms]      │  ← ③
├───────────────┬──────────────────────────────────┬───────────────────┤
│               │                                  │                   │
│               │                                  │   WORLD OUTLINER  │  ← ②
│               │          VIEWPORT                │   list of every   │
│               │      (the 3D world)              │   actor in the    │
│               │                                  │   level           │
│               │          ← ①                     ├───────────────────┤
│               │                                  │   DETAILS         │  ← ④
│               │                                  │   properties of   │
│               │                                  │   the selection   │
├───────────────┴──────────────────────────────────┴───────────────────┤
│  CONTENT BROWSER — every asset in the project                        │  ← ⑤
│  Content/  firespread/  M5VFXVOL2/  PN_interactiveSpruceForest/ ...  │
└──────────────────────────────────────────────────────────────────────┘
```

**① Viewport** — the 3D world. Navigate with:

| Action | Control |
|---|---|
| Look around | Hold **right mouse button** and move |
| Fly forward/back/left/right | Hold **right mouse button** + `W` `A` `S` `D` |
| Move up / down | Hold **right mouse button** + `E` / `Q` |
| Faster / slower flying | Right mouse held + **scroll wheel** |
| Focus on selected actor | Select it, press **`F`** |

> `F` is the single most useful key. Select something in the World Outliner,
> press `F`, and the camera flies to it. This is how you find anything.

**② World Outliner** (top right) — every actor in the level. Our `firespread`
level contains roughly:

| Actor | What it is |
|---|---|
| `Cesium World Terrain` | The real-world terrain, streamed from the internet |
| `CesiumGeoreference` | Sets *where on Earth* the terrain comes from |
| `BP_BurningBush` ×30 | Trees that are on fire (scaled 20× — see §2.7) |
| `Floor`, `Floor2` | Big grey placeholder planes |
| `DirectionalLight` | The sun |
| `SkyAtmosphere`, `SkyLight`, `VolumetricCloud` | Sky and ambient light |
| `PlayerStart` | Where the player/drone spawns |
| `DynamicPawn` | A controllable pawn |

**③ Toolbar** — the two buttons that matter:

- **▶ Play** — runs the game properly. A player is spawned, input works.
- **⏸ Simulate** — runs the world *without* spawning a player. You keep the
  free-flying editor camera.

> **This distinction caused days of confusion in this project.** Particle
> effects — fire and smoke — **only animate while Play or Simulate is running.**
> In the stopped editor they are frozen and often invisible. If you open the map
> and see no fire, that is why. Press Simulate.

**④ Details panel** — properties of the selected actor: position, rotation,
scale, and everything specific to it.

**⑤ Content Browser** — all assets. Ours, by size:

| Folder | Contents |
|---|---|
| `PN_interactiveSpruceForest/` | Spruce tree model + textures (693 MB) |
| `StarterContent/` | Epic's sample assets, incl. the basic fire effect (612 MB) |
| `M5VFXVOL2/` | Professional fire/smoke effects — 107 Niagara + 109 Cascade (574 MB) |
| `Characters/` | Character models (401 MB) |
| `firespread/` | The burning-tree blueprints and tree meshes |
| `ThirdPerson/Maps/` | The levels, including `firespread` |
| `QuadRotor1/`, `dronemodel2/` | Drone models |
| `Custom/` | `bp_tcpRelay`, `bp_pythonPawn` — the plugin's demo stubs (superseded) |

---

## 2.4 Coordinates, and the trap in them

Unreal uses **X = forward, Y = right, Z = up**, in centimetres.

The trap: **Z=0 is not the ground.** It is an arbitrary origin. In our level the
actual terrain surface sits at **Z ≈ −36,500 uu (−365 m)**, far below zero.
Anything placed at Z=0 floats 365 m in the air.

To find the real ground you must **line trace** — fire a ray straight down and
see what it hits. Our scripts do this. If you place something by hand, select an
actor already on the ground, copy its Z, and use that.

---

## 2.5 Blueprints, in one page

A Blueprint is an actor with behaviour, wired together visually instead of in
code. Double-click one in the Content Browser to open it. You get:

- **Viewport** — what it looks like
- **Construction Script** — runs when it is placed
- **Event Graph** — runs while the game is running

The Event Graph reads left to right. Boxes are actions, wires carry data or
execution order. Common starting points:

- `Event BeginPlay` — fires once when the game starts
- `Event Tick` — fires every frame

The Python link is **C++, not Blueprint**: `AFirmsDroneLink` in
`Source/TP_Python/FirmsDroneLink.cpp`. `bp_tcpRelay` in `Content/Custom/` is the
TCP plugin's demo stub and is no longer used — it only ever emitted three random
floats per frame, never a drone pose.
On BeginPlay it opens a TCP connection to Python; every tick it sends the
drone's state and applies whatever Python sends back. That is the entire bridge
between the two halves of the system.

---

## 2.6 Plugins in this project

`Edit → Plugins` lists add-ons. Ours:

| Plugin | Why it is here |
|---|---|
| **TcpSocketPlugin** | TCP networking in Blueprints — the Python link |
| **CesiumForUnreal** | Streams real-world terrain and satellite imagery |
| **PyRuntimeUtility** | Lets the packaged game run Python |
| **GISSurvey** | Survey-grid geometry helpers |
| **PythonScriptPlugin** | Lets us automate the *editor* with Python (our capture scripts) |
| **PCG** | Procedural placement of vegetation |

---

## 2.7 Three quirks specific to this project

Knowing these will save you a lot of time.

**The fire actors are 20× too big.** `BP_BurningBush` is placed at scale 20,
making each roughly **221 m tall**. From the air they read as giant objects on a
platform rather than burning vegetation. Our capture scripts delete them and
re-seed at natural scale.

**`Floor` and `Floor2` are placeholder planes.** Two large grey rectangles the
trees were standing on. They are not terrain. Delete them and the real Cesium
terrain is underneath.

**The terrain is in the United States.** The `CesiumGeoreference` origin was
never moved to Victoria — wide shots show roads named "Coleman Dr" and "Swift
Fork". To fix: select `CesiumGeoreference` in the World Outliner and set
`Origin Latitude` / `Origin Longitude` in the Details panel. For the Grampians,
roughly **−37.23, 142.50**.

---

## 2.8 What you can safely change

| Goal | Where |
|---|---|
| Move the sim to Victoria | `CesiumGeoreference` → Origin Latitude/Longitude |
| Change time of day / sun angle | `DirectionalLight` → Rotation |
| Make fires bigger or smaller | Select a fire actor → Details → Scale |
| Add trees | Drag `spruce_small_06` from the Content Browser into the viewport |
| Change what Python controls | `Source/TP_Python/FirmsDroneLink.cpp` (then rebuild) |

Always work on a **copy of the level** (`File → Save Current Level As…`) until
you are comfortable. There is no undo once you save over the original — and this
project has no backup.

---

Next: [Running the Simulation](03-running-it.md)
