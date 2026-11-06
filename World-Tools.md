# World Tools

The editor toolbar has three world-building tools: **Terrain**, **Building Editor** and **Particle** (Particle Studio). For whole procedural islands, see the [[Tropical Islands]] package; for roads, see [[Car Race Kit and Spline Roads]].

## Terrain

Click the blue **Terrain** button. If the scene has no terrain yet, click **CREATE 3x3 KM TERRAIN**. Then pick a tool and paint with the left mouse button.

| Tool | What it does |
| --- | --- |
| **Raise** | build hills |
| **Dig** | dig holes and valleys |
| **Smooth** | soften bumps |
| **Stamp** | make flat plateaus |
| **Ramp** | drag a straight slope from point A to point B |
| **Paint** + a layer | paint **Grass**, **Dirt**, **Rock**, **Asphalt** or **Sand** |

- Steep slopes turn to rock automatically.
- Real 3D grass grows on the grass layer and bends as you walk through it.
- `[` and `]` change the brush size; **Esc** closes the panel.
- Terrain gets a **heightfield collider**, so the player walks on it and raycasts hit it.

The *Outdoor Terrain* template starts with a sculpted 3 × 3 km landscape.

### From code

```python
terrain = engine.create_terrain(size=200.0, resolution=128, height_scale=10.0, seed=42)
```

The terrain is saved as its configuration (size, resolution, height scale, seed) plus your sculpting, and rebuilt on load.

## Building Editor

Click **BUILDING EDITOR** to build modular interiors on a **2 m grid** with a snapped ghost preview.

| Mode | How it works |
| --- | --- |
| **GEN SECTOR** | generates an instant building sector with rooms, doors and windows |
| **PAINT** | draw walls and floors: left-click paints, right-click erases, **R** rotates |
| Manual placement | place individual pieces with the snapped ghost |

**Biome** picks the style and its procedural PBR textures:

`military` · `office` · `sci-fi` · `lab` · `bunker` · `street`
## Particle Studio

Click **Particle** to open the Particle Studio. Click a preset to drop it into the world, then move it with the gizmo:

**Smoke Plume** · **Fire** · **Electricity** · **Embers** · **Explosion** · **Rain** · **Magic Orb** · **Sparks**

Design your own emitter on the right-hand side of the panel and press **SAVE PRESET** to reuse it.

## Sky, clouds and ocean

These are scene objects rather than tools: select **Sun**, **Clouds** or **Ocean** in the Hierarchy and edit them in the Inspector. Rotating the Sun changes the time of day. All settings are listed on [[Rendering]].
