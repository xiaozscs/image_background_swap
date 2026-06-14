# Players — Component-Level Designs

Per-player design breakdowns. Each player has its own folder containing an **overview
README** plus one design file **per component** (Purpose / Inputs / Outputs / How it works
/ Design considerations / Failure modes / Takeaway for our platform).

These are *analyses of how each industry player is built*, written to extract concrete
design lessons for our own platform. They feed the decisions in
[../03-decisions/decision-log.md](../03-decisions/decision-log.md) and the future
[../04-architecture.md](../04-architecture.md).

## Index

| Player | Family | Components | Folder |
|--------|--------|-----------|--------|
| **Amazon Ads** | A — Composite pipeline | 6 | [amazon-ads/](amazon-ads/README.md) |
| **Google DeepMind** | B — Generative recontextualization | 6 | [google-deepmind/](google-deepmind/README.md) |
| **Photoroom** | A — Composite pipeline (productized) | 7 | [photoroom/](photoroom/README.md) |
| **Bria** | B — Controllable + commercially safe | 5 | [bria/](bria/README.md) |
| **Flair.ai** | B — Interactive, human-directed | 5 | [flair/](flair/README.md) |
| **Adobe Firefly / GenStudio** | C — Multi-model creative suite | 4 | [adobe-firefly/](adobe-firefly/README.md) |

## Three architectural families

- **Family A — Composite pipeline** (product pixels locked): Amazon, Photoroom.
- **Family B — Generative recontextualization** (product regenerated via fine-tune/
  control): Google DeepMind, Bria, Flair.
- **Family C — Multi-model creative suite** (aggregator + workflow): Adobe Firefly.

## What each player contributes to our design

| Player | The one lesson we take |
|--------|------------------------|
| Amazon Ads | Lock the product by default; multi-variant + per-channel aspect ratios are table stakes. |
| Google DeepMind | Overgenerate → rank → filter; cached prompt bank; synthetic negatives; **metrics filter, humans decide**. |
| Photoroom | **Composable stages + a dedicated Auto-QA gate** (the single most important structural lesson). |
| Bria | **Structured prompt specs beat prose**; legal/provenance is first-class; capabilities as composable skills. |
| Flair.ai | Give humans **spatial scene control**; templates carry brand identity and bridge interactive → batch. |
| Adobe Firefly | **Abstract the generator behind a router**; close the loop to **measurement**; stamp **provenance**. |

See each player's folder for the full per-component breakdown. The cross-player synthesis
into a single proposed architecture lives in
[../02-research/market-landscape.md](../02-research/market-landscape.md#cross-player-synthesis--what-this-means-for-us).
