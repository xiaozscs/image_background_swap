# Google DeepMind — Component 1: Synthetic Data Augmentation

## Purpose

From only a few real images of a product, manufacture a rich, diverse training set so a
per-product fine-tune can generalize to new viewpoints and contexts without overfitting.

## Inputs

- A small set (few-shot) of real product images.

## Outputs

- An augmented training corpus: novel views, new backgrounds, negatives/counterfactuals,
  and fine-grained captions.

## How it works (per the paper)

- **Novel views:** image→video diffusion is used to synthesize the product from new
  angles, then frames are sampled.
- **New contexts:** segment the product (SAM-style mask) and outpaint different
  backgrounds around it.
- **Negatives / counterfactuals:** deliberately wrong examples to teach the model what
  the product is *not* (sharpening identity).
- **Fine-grained captioning:** a VLM writes detailed captions to align text conditioning
  with visual attributes.

## Design considerations

- **Augmentation buys generalization.** Few-shot fine-tunes overfit; synthetic diversity
  is what lets the model place the product in unseen scenes.
- **Negatives matter.** Counterfactuals materially improve identity preservation — a
  non-obvious but high-leverage idea.
- **Garbage-in risk.** Synthetic data can introduce artifacts; it must be filtered
  before training (see component 2).

## Failure modes

- Low-quality novel views inject artifacts the fine-tune then memorizes.
- Over-augmentation drifts the product identity.

## Takeaway for our platform

If/when we offer **recontextualization mode** (decision D-2), synthetic augmentation —
especially **negatives/counterfactuals** and novel-view synthesis — is how we make
few-shot per-SKU fine-tuning viable. This is advanced/opt-in; our default composite mode
needs none of it. Always pair augmentation with the filtering stage (component 2).
