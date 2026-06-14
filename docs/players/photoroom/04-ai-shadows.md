# Photoroom — Component 4: AI Shadows

## Purpose

Add believable contact shadows and reflections so the product sits *in* the scene
rather than floating above it.

## Inputs

- Composite (relit product + generated background).
- Implied light direction from the scene.

## Outputs

- Composite with synthesized contact shadow / reflection.

## How it works

- A shadow-synthesis step generates a physically-plausible contact shadow (and/or
  reflection for glossy surfaces) consistent with the scene's light direction.

## Design considerations

- **Contact shadow = grounding.** The single cheapest cue that makes a composite read as
  real; its absence is an immediate "fake" tell.
- **Consistency with relight.** Shadow direction/softness must agree with the lighting
  applied in PhotoFix and implied by the background.
- **Surface awareness.** Reflections on glossy floors vs. soft shadows on fabric differ;
  the stage should adapt to the implied surface.

## Failure modes

- Shadow direction conflicts with scene light → uncanny.
- Missing shadow → floating product.

## Takeaway for our platform

Shadow/contact synthesis is a **mandatory stage** (decision D-3), tightly coupled to
relight (component 2). Auto-QA (component 6) should explicitly check for **missing or
inconsistent shadows**, since they are a top realism failure.
