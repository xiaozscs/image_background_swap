# Photoroom — Component 7: Extensions (Video / Virtual Model / Flat Lay / Ghost Mannequin)

## Purpose

Reuse the same cutout + scene infrastructure to produce richer asset types beyond a
single still image.

## Inputs

- A finished composite (or cutout).
- An extension directive (animate, place on model, flat-lay, ghost-mannequin, etc.).

## Outputs

- Derived assets: short video (image→video), on-model shots, flat-lay arrangements,
  ghost-mannequin apparel shots, multi-product compositions.

## How it works

- Additional stages build on the cutout/composite: image→video animates the still;
  virtual model / ghost mannequin target apparel; composition combines multiple products.

## Design considerations

- **Same backbone, more outputs.** Extensions monetize the same cutout/scene pipeline;
  they're optional stages, not separate systems.
- **Category fit.** Virtual model / ghost mannequin target **apparel** — a category we
  explicitly defer (decision D-7). Note these as future scope, not initial scope.
- **Channel demand drives priority.** Video matters a lot for social; whether we build
  it depends on channel scope (open question U-4).

## Failure modes

- Extensions on deferred categories (apparel) inherit that category's quality problems.
- Image→video can introduce temporal artifacts that still need QA.

## Takeaway for our platform

Treat extensions as **optional, pluggable stages** on the same backbone. **Image→video**
is the most relevant for social and should be considered once stills are solid;
apparel-specific extensions stay out of initial scope (decision D-7). All extensions
still pass through Auto-QA.
