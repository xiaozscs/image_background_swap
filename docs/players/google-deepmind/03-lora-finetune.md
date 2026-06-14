# Google DeepMind — Component 3: LoRA Fine-Tune

## Purpose

Teach the generator the identity of one specific product so it can render that exact
product in new scenes.

## Inputs

- Filtered training subset (from component 2).

## Outputs

- A per-product LoRA adapter (lightweight fine-tune weights).

## How it works (per the paper)

- A DreamBooth-style fine-tune is applied as a **LoRA adapter** per product.
- **LoRA rank and training steps act as a fidelity↔diversity dial:** more capacity/steps
  → higher identity fidelity but less scene diversity (and risk of overfitting);
  less → more diverse scenes but weaker identity.

## Design considerations

- **Per-SKU cost.** Each product needs its own adapter — training time and storage scale
  with catalog size. This is the main economic constraint of Family B.
- **The dial is the product decision.** Where you set fidelity vs. diversity depends on
  category and use case; it should be tunable, not hard-coded.
- **Adapters are composable/swappable.** LoRA keeps the base model fixed, which pairs
  well with a model-router (swap base models, retrain adapters).

## Failure modes

- Over-trained → product appears but scenes are repetitive/copied from training.
- Under-trained → scene diversity but identity drift (wrong logo, shape).

## Takeaway for our platform

This is the engine of **recontextualization mode** (decision D-2). The fidelity↔diversity
dial should be an **explicit, category-aware parameter**. Per-SKU training cost is why
this mode is opt-in for high-value SKUs, not the default — and why **build-vs-buy**
(open question U-2) matters: training per SKU at catalog scale is expensive.
