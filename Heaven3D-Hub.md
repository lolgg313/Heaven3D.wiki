# Heaven3D Hub

The Hub (`Heaven3D_Hub.py`, version 1.4.0) is the launcher for everything, much like Unity Hub. It is a Tk application, so it needs `tkinter`.

```bash
python Heaven3D_Hub.py          # or double-click Heaven3D_Hub.pyw on Windows
```

## Pages

| Page | What you do there |
| --- | --- |
| **Projects** | All your projects with thumbnails. **Open** in the editor, **▶ Play** the game, **Export** it, add an existing project, rename or remove it from the list. The **⋯** menu has *Export game…*, *Packages…* and any actions added by packages. |
| **New project** | Pick a template, a name and a folder. See [[Templates]]. |
| **Learn** | Offline step-by-step tutorials. Each one can create its own practice project and remembers when you mark it done. See [[Tutorials]]. |
| **Templates** | Browse the starting points for new projects (built-in ones plus those added by installed packages). |
| **Packages** | Install the included packages, switch them On/Off, **Add to project**, **Create package**, **Install from file** (`.h3dpkg`), export a package. See [[Packages]]. |
| **Settings** | Engine file, Python interpreter, default project folder, window size, dependency check. |

## Where the Hub keeps things

| Path | Contents |
| --- | --- |
| `~/.heaven3d/hub.json` | Hub settings and the project list |
| `~/.heaven3d/packages/` | your package **library** |
| `~/.heaven3d/packages.json` | which packages are switched on |
| `~/.heaven3d/package_settings/` | per-user settings of Hub packages |
| `<project>/.heaven3d_thumb.png` | the project's thumbnail |
| `<project>/.heaven3d_logs/` | logs of editor / play sessions started from the Hub |

## Package updates

When your Heaven3D ships a newer version of a package, the older copies in your library **and in your projects** are replaced automatically when the Hub or editor opens. Your package settings are kept.

## Command line

The Hub can be scripted without opening its window:

```bash
python Heaven3D_Hub.py --list-templates
python Heaven3D_Hub.py --create MyGame --template fps_arena --location "~/Heaven3D Projects"
python Heaven3D_Hub.py --list
python Heaven3D_Hub.py --open "path/to/MyGame"
python Heaven3D_Hub.py --list-packages
python Heaven3D_Hub.py --install-package my_package.h3dpkg
python Heaven3D_Hub.py --safe-mode
```

Full list on [[Command Line Reference]].

## Extending the Hub

Packages with a `hub` target can add sidebar pages, project actions, themes and event handlers. See [Writing Packages](Writing-Packages#hub-api-hubpy).
