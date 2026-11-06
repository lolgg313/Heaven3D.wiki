# Car Race Kit and Spline Roads

Two packages that work together: **Spline Roads** draws roads with control points, and **Car Race Kit** adds a drivable arcade car, checkpoint gates, a race manager and the *Race Track* template. Installing the race kit installs Spline Roads too (`"requires": ["spline_roads"]`).

## Make a racing game in two minutes

1. Hub → **Packages** → **Install** *Car Race Kit*.
2. **Projects → + New project** → **Race Track**.
3. Press **Play**: wait for 3, 2, 1, GO! and drive. Your best lap is saved and shown the next time you race.

| Key | Action |
| --- | --- |
| W / ↑ | throttle |
| S / ↓ | brake / reverse |
| A D / ← → | steer |
| Space | handbrake |
| R | back to the last checkpoint |
| Enter | restart the race |

---

## Spline Roads

> Package `spline_roads` · version 1.0.0 · Editor and Game · category *Terrain*

A road is a smooth **Catmull-Rom** curve through orange control points. It sits on the ground, has centre-line markings and side skirts, and gets a **mesh collider** so cars can drive on it. It re-shapes itself live while you move the points, and is saved with the project and rebuilt on load (in games too).

### Tools (Packages menu)

| Tool | |
| --- | --- |
| **Spline road: new road** | a road with 4 control points in front of the camera |
| **Spline road: add point** | extend the selected road |
| **Spline road: open / close loop** | toggle a closed circuit |

Move the orange points with the move gizmo (**W**).

### `SplineRoad` properties

| Property | Default | |
| --- | --- | --- |
| `width` | 7.0 | road width in metres |
| `smoothness` | 10 | curve subdivisions between points |
| `closed` | true | loop back to the first point |
| `markings` | true | centre-line markings |
| `follow_ground` | true | drape the road on the terrain |

Each control point carries a `SplinePoint` blueprint with `road` (its road's name) and `order`.

---

## Car Race Kit

> Package `car_race_kit` · version 1.1.0 · Editor and Game · category *Gameplay*

### Tools (Packages menu)

| Tool | |
| --- | --- |
| **Race kit: add car** | a drivable car in front of the camera |
| **Race kit: add checkpoint** | a gate; checkpoints are passed in `order` (order 0 = start / finish line) |
| **Race kit: add race manager** | laps, countdown, timer and HUD |
| **Race kit: car body model…** | use your own `.glb` / `.gltf` / `.blend` / `.obj` body |
| **Race kit: car wheel model…** | use your own wheel on all four corners |
| **Race kit: turn car body 180°** | for models that face backwards |
| **Race kit: built-in car look** | back to the dummy car |

### `ArcadeCar` properties

| Property | Default | |
| --- | --- | --- |
| `max_speed_kmh` | 160 | |
| `acceleration` | 14 | |
| `brake` | 30 | |
| `steering` | 75 | |
| `ride_height` | 0.55 | |
| `camera_distance` / `camera_height` | 8 / 3 | chase camera |
| `body_model` | `""` | path to your body model (`""` = built-in) |
| `body_scale` | 1.0 | 1.0 = auto-fit to the car's length |
| `body_offset_y` | 0.0 | raise / lower the body |
| `body_turn` | 0.0 | degrees; `180` if the model drives backwards |
| `wheel_model` | `""` | path to your wheel model |
| `wheel_scale` | 1.0 | 1.0 = auto-fit |
| `wheel_turn` | 0.0 | degrees around the up axis |
| `mirror_left_wheels` | true | |
| `wheel_track` | 0.95 | half the distance between left and right wheels |
| `wheel_base` | 1.35 | half the distance between front and rear wheels |
| `show_wheels` | true | off if your body model has its own wheels |

The car has a chase camera and a speedometer (km/h with a bar).

### Using your own car model

1. Select the car, then **Packages → Race kit: car body model…** and pick a model. It is scaled to the car's length, centred and set on the wheels.
2. **Packages → Race kit: car wheel model…** puts your wheel on all four corners. Use a single wheel with its axle running sideways; the left wheels are mirrored, the wheels spin while driving and the front ones steer.
3. Fine-tune `body_turn`, `body_scale`, `body_offset_y`, `wheel_scale`, `wheel_turn`, `wheel_track`, `wheel_base` and `show_wheels` in the Inspector.

Models are copied into the project when you save, so exported games find them.

### `RaceCheckpoint` and `RaceManager`

| Blueprint | Property | Default |
| --- | --- | --- |
| `RaceCheckpoint` | `order` | 0 (start / finish) |
| | `radius` | 9 m |
| `RaceManager` | `laps` | 3 |
| | `countdown` | 3 s |

The race manager runs the countdown, checks checkpoints in order, counts laps, shows lap times and saves the best lap and best total with `save_game("race_best", ...)`.

## See also

[[Packages]] · [[Writing Packages]] · [[Templates]]
