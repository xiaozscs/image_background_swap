# Amazon Ads — Component 6: Human Selection & Placement Export

## Purpose

Let the advertiser pick the best variant and ship it into a live ad placement, while
leaving the marketplace MAIN image untouched.

## Inputs

- Variant set (variants × aspect ratios).
- Target ad campaign / placement.

## Outputs

- Selected creative attached to Sponsored Brands / Display.
- Marketplace MAIN white-background image: unchanged.

## How it works (as observed)

- The advertiser reviews generated options and selects one (or more) to use in a
  campaign. The generated imagery is used for **ads**, not as the product-page MAIN
  image.

## Design considerations

- **Human-in-the-loop is mandatory.** A person approves before spend — for quality and
  brand safety. Metrics may sort, but a human decides.
- **Separation of concerns.** Ads imagery and the canonical product-page image are kept
  distinct, preserving marketplace compliance.
- **Closing the loop.** Amazon can (in principle) tie selection to downstream ad
  performance; this is where measurement belongs (Adobe GenStudio does this explicitly).

## Failure modes

- No human gate → off-brand or non-compliant creative goes live.
- Conflating ad creative with the MAIN image → marketplace policy issues.

## Takeaway for our platform

Confirms two of our decisions: **humans decide** (D-6) and **never alter the MAIN image**
(scope rule). The selection event is also our richest training signal — capturing
which candidate a human approved feeds the "graduate to batch" phase of product-shape
option C. We should log approvals as labeled data and, like Adobe's GenStudio, close
the loop to downstream performance (open question U-4 on channels).
