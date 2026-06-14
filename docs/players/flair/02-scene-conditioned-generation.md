# Flair.ai — Component 2: Scene-Conditioned Generation

## Purpose

Generate the final image conditioned on the human-authored scene layout, so the output
respects the intended composition and lighting.

## Inputs

- Product cutout + scene layout (positions, surfaces, lighting) from the canvas.

## Outputs

- A generated product photo matching the staged composition.

## How it works (per positioning)

- The generator is conditioned on the spatial layout (not just a text prompt), placing
  the product into the staged scene with consistent lighting and surfaces.

## Design considerations

- **Conditioning > prompting.** Spatial/structural conditioning yields far more
  predictable composition than text alone — the core reason Flair output looks directed.
- **Consistency with staging.** Generated lighting/shadows must honor the lights the user
  placed; mismatches break the value of staging.
- **Pairs with relight/shadow.** Conceptually the same realism stages as Photoroom
  (relight, contact shadow), but driven by the user's staged intent.

## Failure modes

- Generator ignores parts of the layout → user's control feels fake.
- Lighting drift away from staged lights.

## Takeaway for our platform

Where we offer interactive staging, the generator must be **layout-conditioned**, not
prompt-only. This is the highest-control point on the spectrum: Amazon (theme) <
prompt-bank < structured spec (Bria) < spatial staging (Flair). For hero SKUs, spatial
conditioning is how we hit brand-grade quality.
