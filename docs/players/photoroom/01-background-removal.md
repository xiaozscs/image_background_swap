# Photoroom — Component 1: Background Removal

## Purpose

Produce a clean product cutout — the foundation every later stage depends on.

## Inputs

- Raw product image (any background).

## Outputs

- Foreground cutout + alpha matte.

## How it works

- A segmentation/matting model removes the background and returns a transparent-background
  product with a high-quality edge matte (handling soft edges where possible).

## Design considerations

- **First stage = highest leverage.** Every downstream stage inherits cutout quality;
  errors here are unrecoverable later.
- **Matting > hard masks.** Soft alpha mattes (not just binary masks) preserve realistic
  edges and enable clean recompositing.
- **Robust to messy inputs.** Unlike Amazon (clean studio inputs), Photoroom must handle
  arbitrary user photos, so the matting model is more capable/general.

## Failure modes

- Edge halos, cut details, included shadows.
- Transparency/reflective products → matte errors.

## Takeaway for our platform

This is the backbone first stage of our composite pipeline. Invest in **high-quality
matting** (soft alpha, not binary). eBay listing images vary in quality more than
Amazon's studio shots, so plan for a **robust, general matting model** rather than one
tuned only to white backgrounds.
