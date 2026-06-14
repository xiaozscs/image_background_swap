# Google DeepMind — Component 2: Training-Data Filtering

## Purpose

Remove low-quality or off-identity synthetic samples before they corrupt the fine-tune.

## Inputs

- Augmented training corpus (from component 1).

## Outputs

- A filtered, high-quality training subset.

## How it works (per the paper)

- Samples are scored with **CLIP image/text similarity** and a **segmented CLIP**
  variant (scoring just the product region), plus a **mask IoU cutoff** to ensure the
  product is correctly localized.
- Samples below thresholds are discarded.

## Design considerations

- **Filter at training time, not just output time.** Quality is enforced twice — once on
  the data, once on the generations (component 5). This double gate is the backbone of
  the whole approach.
- **Segment-aware scoring.** Whole-image CLIP can be fooled by a nice background;
  scoring the **product region** specifically guards identity.
- **IoU as a localization check.** Ensures the product is where the mask says it is —
  cheap and effective.

## Failure modes

- Thresholds too loose → artifacts leak into training.
- Thresholds too tight → not enough data, fine-tune underfits.

## Takeaway for our platform

Adopt **segment-aware metric filtering + IoU** (our decision D-6) at both training and
output stages. Crucially, these metrics **filter**, they don't certify quality — the
paper's own ~0.4 metric-to-human correlation is the reason humans still decide.
