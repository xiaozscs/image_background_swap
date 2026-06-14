# Photoroom — Component 3: Background Generator

## Purpose

Generate the new lifestyle/contextual scene behind the product.

## Inputs

- Relit product cutout.
- Scene directive (prompt/template/preset).

## Outputs

- Composite with generated background behind the product.

## How it works

- A diffusion-based generator creates a scene appropriate to the product, composited
  behind the locked product pixels (inpaint/outpaint around the foreground).

## Design considerations

- **Template sameness risk.** Productized generators can converge on recognizable
  "looks"; variety requires a broad, well-curated prompt/template set.
- **Scene-product agreement.** The generated scene should imply a light source and a
  surface consistent with the relight (component 2) and shadows (component 4).
- **Behind a router.** Treating the generator as a swappable stage lets you upgrade the
  model without touching the rest of the chain (Adobe's lesson).

## Failure modes

- Generic/samey backgrounds.
- Scene implies lighting/surface inconsistent with product → breaks realism.

## Takeaway for our platform

Our background generator sits **behind a model-router** (decision D-8) and is driven by
the **category-keyed prompt bank** (decision D-5). To avoid template sameness, the bank
must be broad and versioned, and outputs go through overgenerate→rank (decision D-4) so
samey results sink in ranking.
