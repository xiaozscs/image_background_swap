# Flair.ai — Interactive Creative Canvas

**Family:** B — Generative recontextualization, human-directed
**Primary source:** Flair product pages (see [../../02-research/sources.md](../../02-research/sources.md))

## What it is

A real-time, collaborative AI product-photoshoot tool built around a **drag-and-drop
scene canvas**: the user spatially stages props, surfaces, and lighting *before*
generation, so the model is conditioned on a human-authored layout rather than guessing
from a text prompt. Positioned for brand teams (customers cited include Shein, Bonobos,
Samsonite, Amazon).

## Architecture

```
 Product cutout
   ▼
 [Drag-&-drop 3D scene canvas]  user stages props/surfaces/lighting
   ▼  (scene layout = control signal)
 [Scene-conditioned generation] + brand rules / templates
   ▼
 [Editing tools]  regenerate product, magic erase, upscale, variations, extend
   ▼
 [Real-time collaboration] → ads / catalog / video
```

## Components (designed in this folder)

| # | Component | File |
|---|-----------|------|
| 1 | Drag-and-drop scene canvas | [01-scene-canvas.md](01-scene-canvas.md) |
| 2 | Scene-conditioned generation | [02-scene-conditioned-generation.md](02-scene-conditioned-generation.md) |
| 3 | Brand rules & templates | [03-brand-rules-templates.md](03-brand-rules-templates.md) |
| 4 | Editing tools | [04-editing-tools.md](04-editing-tools.md) |
| 5 | Real-time collaboration | [05-collaboration.md](05-collaboration.md) |

## Strengths / weaknesses / lesson

- **Pro:** human-directed spatial composition = far less "slop," brand-consistent,
  collaborative.
- **Con:** manual effort per asset; less "one-click at scale" than a batch pipeline.
- **Lesson for us:** give humans **spatial control of the scene** (props/surfaces/light)
  rather than hoping a text prompt lands; reusable templates carry brand identity. This
  is the model for the **interactive** product shape (option A / phase 1 of C).
