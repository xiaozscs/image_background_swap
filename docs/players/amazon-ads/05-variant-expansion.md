# Amazon Ads — Component 5: Multi-Variant & Aspect-Ratio Expansion

## Purpose

Produce multiple background options and render them in the aspect ratios each ad
placement requires, from a single generation pass.

## Inputs

- Composite image(s) from background generation.
- Target placement specs (aspect ratios, e.g. 1:1, 16:9, vertical).

## Outputs

- A set of variants × aspect ratios, each conforming to a placement spec.

## How it works (as observed)

- The tool generates several background variations per product and expands each to the
  aspect ratios required by Sponsored Brands / Display placements (often via
  outpainting/extension to fill the new canvas).

## Design considerations

- **Overgenerate to give choice.** Multiple variants increase the odds of a winner and
  give the human a real selection (precursor to our overgenerate→rank→approve flow).
- **Placement-driven framing.** Each channel/placement has fixed ratio requirements;
  expansion must preserve product framing and safe margins (text-safe zones).
- **Extension vs. recompose.** Filling a wider canvas via outpainting can introduce
  artifacts at the new edges — QA must check the extended regions.

## Failure modes

- Outpainted regions hallucinate clutter or repeat patterns.
- Product framed too tight/loose after ratio change.

## Takeaway for our platform

Validates two requirements: **multiple variants** and **per-channel aspect ratios**.
We formalize the variant step into **overgenerate → rank → human-approve** (decision
D-4), and we make aspect-ratio targets a property of the **channel scope** (open
question U-4). Auto-QA (decision D-3) must specifically inspect outpainted/extended
regions, since that's where ratio expansion introduces defects.
