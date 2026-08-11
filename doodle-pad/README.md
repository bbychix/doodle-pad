# Doodle Pad ✨ Kaleidoscope Drawing

A single-file, no-dependencies kaleidoscope drawing toy. Draw with your mouse or touch and watch strokes mirror into a symmetric pattern in real time.

## Try it

Just open [`index.html`](index.html) in a browser — no build step, no install.

## Controls

| Control | Description |
| --- | --- |
| Symmetry | Number of mirrored segments around the center (1–24) |
| Brush size | Stroke thickness |
| Trail fade | How quickly older strokes fade out (0 = no fade) |
| Color speed | How fast the stroke color cycles through hues |
| Mirror | Toggle left/right mirroring of each segment |
| Extra glow | Adds a stronger glow effect to strokes |
| Clear | Wipes the canvas |
| Save PNG | Downloads the current drawing as a PNG |
| Hide panel | Collapses the controls panel |

## Keyboard shortcuts

- `C` — Clear canvas
- `S` — Save PNG
- `H` — Show/hide controls panel

## Tech

Plain HTML, CSS, and JavaScript using the Canvas 2D API. No frameworks, no build tools.
