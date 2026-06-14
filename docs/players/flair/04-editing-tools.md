# Flair.ai — Component 4: Editing Tools

## Purpose

Give users fine-grained post-generation control to fix or refine an image without
restarting — regenerate the product, erase objects, upscale, make variations, extend.

## Inputs

- A generated image + an edit instruction (mask, region, parameter).

## Outputs

- A refined image reflecting the targeted edit.

## How it works (per positioning)

- Tools include regenerate-product, magic erase, upscale, variations, extend/outpaint,
  and (for apparel) virtual try-on — applied selectively to regions of the image.

## Design considerations

- **Local edits beat full regen.** Fixing one defect (a stray object, a soft edge) is
  cheaper and more controllable than regenerating the whole image.
- **Human-in-the-loop refinement.** Editing tools are how a human pushes a near-miss over
  the approval bar — complementing overgenerate→rank.
- **Some target deferred categories.** Virtual try-on is apparel (deferred, decision D-7).

## Failure modes

- Local edits introduce inconsistencies (lighting/edge seams).
- Endless tweaking instead of regenerating a better base.

## Takeaway for our platform

In interactive mode, **local editing tools** (erase, regenerate-region, upscale, extend)
let marketers rescue near-miss candidates rather than discard them — improving effective
yield. These complement, not replace, overgenerate→rank→approve (decision D-4). Apparel-
specific tools stay out of initial scope (decision D-7).
