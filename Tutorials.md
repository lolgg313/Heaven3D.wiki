# Tutorials

Heaven3D ships offline tutorials in `tutorials/`. The Hub shows them on its **Learn** page; each one can create its own practice project from a template, and the Hub remembers which ones you've marked as done.

| # | Tutorial | Level | Time | Practice template |
| --- | --- | --- | --- | --- |
| 1 | Welcome to Heaven3D | Beginner | 5 min | — |
| 2 | Editor basics | Beginner | 15 min | Empty |
| 3 | Build your first level | Beginner | 20 min | Empty |
| 4 | Make it a game (no code) | Beginner | 20 min | First-Person Arena |
| 5 | Import models (.glb .gltf .blend) | Beginner | 15 min | Empty |
| 6 | Physics | Intermediate | 15 min | Empty |
| 7 | Terrain, buildings and effects | Intermediate | 20 min | Outdoor Terrain |
| 8 | Your own game rules (Python) | Intermediate | 25 min | Coin Collector |
| 9 | Share your game | Beginner | 10 min | Coin Collector |
| 10 | Packages: add new features | Intermediate | 20 min | — |
| 11 | Characters: people, NPCs and enemies | Intermediate | 20 min | — |

The same material, expanded into reference form, is spread across this wiki:

- 2 → [[Editor Guide]]
- 3, 4 → [[Getting Started]], [[Built-in Blueprints]]
- 5 → [[Importing Models]]
- 6 → [[Physics]]
- 7 → [[World Tools]]
- 8 → [[Scripting Guide]]
- 9 → [[Exporting Games]], [[Portable Projects and Save Games]]
- 10 → [[Packages]], [[Writing Packages]], [[Car Race Kit and Spline Roads]]
- 11 → [[MakeHuman Characters]]

## Writing a tutorial

Tutorials are Markdown with a small front-matter block:

```markdown
---
title: Editor basics
level: Beginner
minutes: 15
template: empty
summary: Camera controls, selecting, moving and editing objects.
---
# Editor basics
...
```

- `template` (optional) makes the **Create practice project** button use that template.
- Wrap a key name in double square brackets (as the shipped tutorials do) to show it as a key cap in the Hub.
- Lines starting with `> TIP:`, `> NOTE:`, `> WARNING:` or `> WATCH OUT:` render as coloured call-outs.

Drop the file in `tutorials/` with a numbered name (`12_my_topic.md`); the Learn page lists files in name order.
