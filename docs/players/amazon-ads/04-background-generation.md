# Amazon Ads — Component 4: Background Generation (Masked)

## Purpose

Generate a new background scene around the locked product, producing a believable
composite without redrawing the product.

## Inputs

- Product cutout + alpha mask.
- Generation directive (theme/prompt).

## Outputs

- Composite image: original product pixels + newly generated background.

## How it works (as observed)

- A diffusion model generates content in the masked (background) region only; the
  product foreground is composited back unchanged (or is preserved via masking).
- This is **inpainting/outpainting around a fixed foreground**, not full-scene
  text-to-image generation.

## Design considerations

- **Flat compositing tradeoff.** Because the product is fixed, lighting and perspective
  of the product can't adapt to the new scene — outputs can look "pasted on." This is
  the core limitation of Family A and why Family B (recontextualization) exists.
- **Boundary harmonization.** The seam between product and background needs color/light
  matching and contact shadows to read as real (Amazon's output is comparatively flat
  here; Photoroom adds explicit relight + shadow stages).
- **Safety by construction.** Since the product is never generated, there's no risk of
  logo/shape hallucination — a major compliance advantage.

## Failure modes

- Lighting mismatch between fixed product and generated scene → "pasted" look.
- Missing contact shadow → product appears to float.

## Takeaway for our platform

This is our **default composite mode** (decision D-2). To beat Amazon's flatness without
giving up safety, our pipeline adds explicit **relight/harmonize** and **shadow/contact**
stages (Photoroom's lesson, decision D-3) between background generation and QA. Offer
**recontextualization mode** (Family B) as the opt-in upgrade when flatness is the
limiting factor.
