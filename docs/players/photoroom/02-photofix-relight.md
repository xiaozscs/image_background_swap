# Photoroom — Component 2: PhotoFix Relight

## Purpose

Adjust the product's lighting, brightness, and color so it matches the new generated
scene — the step that prevents the "pasted-on" look.

## Inputs

- Product cutout.
- Target scene lighting context (from background generation, or a preset).

## Outputs

- A relit product whose lighting is consistent with the target background.

## How it works

- A relighting/PhotoFix operation harmonizes the product's tone, brightness, and color
  cast toward the intended scene lighting.

## Design considerations

- **Harmonization is what sells the composite.** Lighting mismatch is the #1 tell of a
  fake composite; relighting closes the gap without redrawing the product (preserving
  Family A's safety).
- **Order matters.** Relight is typically applied to the cutout in coordination with the
  chosen background, so the two agree on light direction/temperature.
- **Bounded edits.** Relighting must not alter product identity (color of a branded item
  must stay true) — a guardrail, especially for color-sensitive categories.

## Failure modes

- Over-correction shifts a product's true color (brand/color accuracy risk).
- Light direction disagrees with background → inconsistent shadows.

## Takeaway for our platform

Relight/harmonize is a **mandatory stage** in our composite pipeline (decision D-3) and
the main reason our output beats Amazon's flat compositing. Bound the edit so it never
changes true product color — color fidelity is part of the human rubric (logo/identity).
