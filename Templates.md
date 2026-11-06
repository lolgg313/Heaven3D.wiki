# Templates

A template is a ready-made project the Hub copies when you press **+ New project**. Built-in templates live in `templates/`; packages can add their own in `<package>/templates/`.

## Built-in templates

| Id | Title | What's inside |
| --- | --- | --- |
| `empty` | **Empty 3D** | A fresh scene with sun, sky, clouds and ocean. Start from nothing. |
| `fps_arena` | **First-Person Arena** | Walled arena with crates, a player spawn, flying enemies, health and ammo pickups and a finish trigger. Press Play and shoot. |
| `coin_collector` | **Coin Collector (scripted)** | Collect every coin before the timer runs out. Shows custom Python blueprints in `scripts/coins.py` and save games for the best time. |
| `outdoor_terrain` | **Outdoor Terrain** | Grassy 3 × 3 km landscape with sculpted hills, ready for the Terrain editor. |
| `hqfps_arena` | **HQ FPS Arena** | Pick twenty first-person weapons and their ammo up off the floor, then fight MakeHuman zombies. Uses the [[HQ FPS Weapons]] and [[MakeHuman Characters]] packages (added automatically). |

## Templates from packages

| Template | Package | |
| --- | --- | --- |
| **Race Track** | Car Race Kit | A circuit with a spline road, checkpoint gates, an arcade car and a race manager (3 laps, countdown, best lap saved). See [[Car Race Kit and Spline Roads]]. |
| **Character Town** | MakeHuman Characters | A town square with NPCs walking paths, zombies in the alley, a rifle soldier on patrol, and stairs and a ramp that show off foot IK. See [[MakeHuman Characters]]. |
| **Tropical Island** | Tropical Islands | A procedural island with beaches, jungle, flowers, rocks and dirt roads in a turquoise sea; change its shape, size and seed in the Inspector. See [[Tropical Islands]]. |

They appear in the Hub once the package is installed.

## Anatomy of a template

```
templates/my_template/
├── main.heaven3d          the scene
├── .heaven3d_thumb.png    thumbnail shown in the Hub
├── template.json          title, description, order, required packages (optional)
└── scripts/               blueprints the scene uses (optional)
```

`template.json`:

```json
{
  "title": "HQ FPS Arena",
  "desc": "One or two sentences shown on the card.",
  "order": 5,
  "packages": ["hqfps_weapons", "mh_characters"]
}
```

Packages listed in `"packages"` are copied into every project created from the template, so the game works (and exports) without extra steps.

## Making your own template

1. Build a project the way you want new projects to start.
2. Copy its folder (minus `assets/imported` you don't need) into `templates/<id>/` — or into `templates/` inside a package you ship.
3. Add a `template.json` and a `.heaven3d_thumb.png`.

From the command line:

```bash
python Heaven3D_Hub.py --list-templates
python Heaven3D_Hub.py --create Arena2 --template fps_arena
```
