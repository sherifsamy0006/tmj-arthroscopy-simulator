# TMJ Arthroscopy Simulator

A static web simulator for teaching arthroscopy of the temporomandibular joint (TMJ).

**Open it:** https://sherifsamy0006.github.io/tmj-arthroscopy-simulator/

It runs in the browser on a computer or a phone. There is nothing to install.

## What it does

- **Split view:**
  - The left pane shows the arthroscopic lens image.
  - The right pane shows a live 3D map of the joint: where the scope is and where it points.
- **Guided procedure:** step-by-step tasks through the joint spaces.
- **Mouse and touch navigation** on both the lens and the map, with a position readout.
- **Joint-wall limit:** the scope slides along tissue instead of passing through it, also after the jaw position changes.
- **Appearance panel (r60):**
  - Scope speed: Normal ×1, Fast ×2.2 (default), Very fast ×3.5.
  - Clinical camera lens looks.
- Illustrative zones, bleeding, fluid, optics and overlays.

**Teaching aid only.** The joint-wall limit, sliding, zones, bleeding, timings, optics and overlays are illustrative. Nothing here is clinically validated.

## What is in this repo

This repo holds only what the current release loads, not the whole development project.

| Path | What |
|---|---|
| `index.html` | The simulator (same as `simulator.html` and `joint.html`) |
| `overview.html` | The overview page the brand link opens |
| `studio-r60.html`, `studio-r60.mjs` | The current release (r60) |
| `*-rNN.mjs`, `*-rNN.css` | Modules by the round they were added in: navigation, collision, lens effects, procedure, map, materials, fluid and others |
| `*.json` | Joint anatomy, cut-away contours, joint spaces and camera sections |
| `assets/` | Models and textures |
| `vendor/` | Third-party libraries |
| `licenses/` | Their licences |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Release history

| Release | Date | What changed |
|---|---|---|
| r59 | 17 Nov 2026 | First public version: mouse navigation, position readout, guided procedure, joint-wall limit |
| r60 | 17 Nov 2026 | Faster scope (speed setting), clinical camera lens looks, brand link to the overview. This is the live version |

Later rounds are being built in the private development project and are not published yet.

## How to publish a new round

1. Build the round in the development project.
2. Take the list of files it loads from a full test run: every tab, the whole guided procedure and the jaw slider.
3. Copy only those files here.
4. Copy the new `studio-rNN.html` to `index.html`, `simulator.html` and `joint.html`. Point links to `./index.html` inside the page at `./overview.html`.
5. Commit and push to `main`. GitHub Pages rebuilds in about a minute.
6. Test the live address at desktop and phone width.

## Licences

Third-party code keeps its own licences. See `licenses/`.
