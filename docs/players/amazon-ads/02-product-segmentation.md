# Amazon Ads — Component 2: Product Segmentation (Pixel Lock)

## Purpose

Isolate the product from its background and **lock those pixels** so the product is
never altered or hallucinated during generation.

## Inputs

- Normalized source image from catalog ingest.

## Outputs

- Product cutout (foreground) + alpha mask defining locked pixels.

## How it works (as observed)

- The product is segmented from the (usually white) background, producing a foreground
  mask. Generation is then constrained to the masked-out background region only.
- Because Amazon's source images are mostly clean studio shots on white, segmentation
  is comparatively easy and reliable.

## Design considerations

- **Pixel lock = compliance baseline.** Locking the product guarantees the advertised
  item matches the sellable item — legally and for buyer trust.
- **Mask quality dominates output quality.** Halos, cut fingers/edges, or included
  shadow remnants propagate into the final composite.
- **Easy vs. hard categories.** Clean cutouts are reliable for solid commodity objects;
  transparency (glass), fine detail (hair/fur), and reflective surfaces are where masks
  break — consistent with the industry's weakness on those categories.

## Failure modes

- Transparent/reflective products → mask leakage or wrong edges.
- Existing soft shadows in the source → included in cutout, conflicting with new shadows.

## Takeaway for our platform

Adopt **lock-by-default** (our decision D-1). Segmentation quality is the single biggest
lever on output quality in composite mode, so invest in a strong cutout stage and gate
hard categories (glass, apparel) out of the initial scope (our decision D-7).
