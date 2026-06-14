# Flair.ai — Component 1: Drag-and-Drop Scene Canvas

## Purpose

Let a human author the scene **spatially** — placing the product, props, surfaces, and
lights on a canvas — so composition is directed, not guessed.

## Inputs

- Product cutout.
- User interactions: placing/scaling props, choosing surfaces, positioning lights.

## Outputs

- A scene layout (spatial arrangement + lighting intent) used as a generation control
  signal.

## How it works (per positioning)

- A canvas/3D-staging surface where users drag props and the product into position and
  set lighting before generating. The arrangement becomes structured conditioning for
  the generator.

## Design considerations

- **Spatial control kills slop.** Most "AI slop" comes from the model guessing
  composition; letting a human place elements removes that guesswork.
- **Layout as a control signal.** The canvas output is structured conditioning (positions,
  surfaces, light) — conceptually similar to Bria's structured spec, but authored
  visually.
- **Effort tradeoff.** High control = more time per asset; great for hero SKUs, costly at
  catalog scale.

## Failure modes

- Too much manual effort to scale across a large catalog.
- Poor staging by the user → poor output (control cuts both ways).

## Takeaway for our platform

This is the template for our **interactive product shape** (option A / phase 1 of C).
Offering a **scene-staging surface** for high-value SKUs gives marketers spatial control
and dramatically reduces slop. At scale, the staged layouts become reusable templates
(component 3) that can seed batch generation — exactly the interactive→batch graduation
path of option C.
