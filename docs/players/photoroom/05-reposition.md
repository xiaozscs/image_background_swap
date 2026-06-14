# Photoroom — Component 5: Reposition to Spec

## Purpose

Place, scale, and pad the product within the canvas to meet a specific marketplace /
channel layout spec (framing, margins, aspect ratio).

## Inputs

- Composite image.
- Target spec (aspect ratio, product size %, safe margins, centering rules).

## Outputs

- A spec-compliant image with the product correctly framed.

## How it works

- The product is repositioned/scaled and the canvas padded or extended so the result
  conforms to the required layout (e.g., marketplace image guidelines, ad placement
  framing).

## Design considerations

- **Spec compliance as code.** Channels/marketplaces have exact rules (product fills X%,
  centered, white/!white margins); encoding them as machine-checkable specs enables
  automation.
- **Per-channel variation.** Different placements need different framing; this stage is
  where one composite fans out to many channel layouts.
- **Coupled to QA.** Reposition introduces extended/padded regions that QA must inspect.

## Failure modes

- Product framed too tight/loose, off-center, or violating safe zones.
- Extended canvas regions contain artifacts.

## Takeaway for our platform

Encode each channel's layout as a **machine-checkable spec** and make reposition a
dedicated stage. This operationalizes our **per-channel aspect ratio** requirement and
feeds directly into Auto-QA, which must validate framing against the spec (decisions D-3,
and channel scope U-4).
