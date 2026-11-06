# Editor Guide

Start the editor from the Hub (**Open** on a project) or directly:

```bash
python Heaven3D.py                                   # editor, default scene
python Heaven3D.py --project "My Game/main.heaven3d" # editor with a project
```

A new scene always contains a **Sun**, **Clouds** and an **Ocean**. They are ordinary objects in the Hierarchy: select them to change their settings, or switch them off.

## Screen layout

| Area | Contents |
| --- | --- |
| **Toolbar** (top) | Play, Save, Load, Export, add **Cube / Plane / Sphere**, **Import** a model, **Library**, **Particle** (Particle Studio), **Terrain**, **Building Editor** |
| **Hierarchy** (left) | Every object in the scene. Click a name to select it. The header has the **Packages** menu with tools from installed packages. |
| **Viewport** (middle) | The 3D world. The **View** button in its top-left corner switches shading and the grid. |
| **Inspector** (right) | Settings of the selected object: transform, material, physics, blueprints and their properties, spawn values. **Click any value to type a new one**, then press Enter. |

## Camera controls

Hold the **right mouse button** while you fly:

| Input | Action |
| --- | --- |
| RMB + move mouse | look around |
| RMB + W / A / S / D | fly forward / left / back / right |
| RMB + Q / E | down / up |
| Shift | fly 4× faster |
| RMB + mouse wheel | change fly speed |
| Mouse wheel | zoom |
| Alt + left drag | orbit |
| Middle drag | pan |
| F | frame the selected object (use it when you get lost) |

On a Mac trackpad, the right mouse button is a two-finger click (or Ctrl + click).

## Editing shortcuts

| Key | Action |
| --- | --- |
| Left click | select an object (clicking any part of an imported model selects the whole model) |
| W | move gizmo |
| E | rotate gizmo |
| R | scale gizmo |
| F | focus the selection |
| Delete | delete the selection |
| Esc | leave collider *Edit Shape* mode, then deselect |
| Ctrl + P | start / stop Play |

The **Duplicate** button copies the selection. While playing, the editor is locked: every shortcut except **Ctrl + P** is frozen, and everything returns to its starting place when you stop.

> ⚠️ There is no auto-save. Press **Save** often. The previous save is kept as `main.heaven3d.bak`.

## Units and conventions

- **1 unit = 1 metre.** The default player is 1.8 m tall with eyes at 1.62 m.
- **Y is up.** Objects face **−Z**.
- Rotations are Euler angles in **degrees**, applied in Unity's order: **Y, then X, then Z**.
- Colours are three numbers from 0 to 1: `1 0 0` red, `0.2 0.6 1` sky blue, `1 0.8 0.1` gold.

## The View menu

Top-left of the viewport:

- **Lit** — the normal view
- **Lit + Wireframe** — the lit scene with every triangle edge drawn on top (check model density)
- **Wireframe** — edges only, seen through everything (x-ray), for finding hidden objects
- **Show grid** — toggles the ground grid

The selected object's edges are drawn in orange. The View menu only affects the editor; games are always *Lit*.

## Materials

Every mesh has a PBR material in the Inspector:

| Field | Meaning |
| --- | --- |
| **Color** | base colour (RGB 0–1), or a base-colour texture on imported models |
| **Metal** | 0 = dielectric, 1 = metal |
| **Rough** | 0 = mirror-like, 1 = fully matte |
| **Emission** | glow colour and intensity (drives bloom) |
| **Alpha** | opaque, cut-out (with an adjustable alpha cutoff) or blended |

Imported glTF / `.blend` materials also bring normal, metal-rough, emissive and occlusion maps. See [[Rendering]].

## The Library

**Library** opens a menu of engine objects:

| Section | Object | What it is |
| --- | --- | --- |
| Light | **Point Light**, **Spot Light** | bulbs and torches with colour, intensity, range (and cone angles) |
| Spawn point | **Player Spawn (only 1)** | where the player starts; holds health, bullets, walk/run speed and mouse sensitivity |
| | **Enemy Spawn** | a flying drone that hunts and shoots the player |
| Pickup points | **Bullet Pickup**, **Health Pickup** | touch to get ammo or health |
| | **Trigger Point** | the finish line: shows a message such as *LEVEL COMPLETE* and stops the game |
| | **Sound Point** | plays a sound or music file |

Only one Player Spawn can exist per scene; the editor enforces this everywhere (Library, Duplicate, project load). Spawns and pickups can use any 3D model: select one and click **Change Mesh…**. See [[Built-in Blueprints]] for every tunable value.

## Physics in the Inspector

The **Physics** section adds a **Collider** (+ Box, + Sphere, + Capsule, + Plane, + Mesh) and an optional **RigidBody**. **Edit Shape** lets you drag the collider's green outline in the viewport; **Size…** lets you type exact values. See [[Physics]].

## Blueprints in the Inspector

Attached blueprints (behaviours) appear with their **properties**, which you can edit like any other value. Blueprints from your project's `scripts/` folder and from packages show up here too. See [[Scripting Guide]].

## World tools

**Terrain**, **Building Editor** and **Particle** open dedicated panels. See [[World Tools]].

## Importing

**Import** loads `.glb`, `.gltf`, `.blend` or `.obj`. Each model arrives as **one object**. See [[Importing Models]].

## Exporting

The toolbar's **Export** button saves the project and builds every platform into the `Heaven3D Builds` folder. See [[Exporting Games]].
