# Adobe Firefly / GenStudio — Multi-Model Creative Suite

**Family:** C — Multi-model creative suite (aggregator + workflow)
**Primary source:** Adobe Firefly / GenStudio pages (see [../../02-research/sources.md](../../02-research/sources.md))

## What it is

A creative platform that does **not** bet on a single generator. It routes across many
models (Adobe's own + Google, OpenAI, FLUX, Runway, Luma, etc.), wraps them in creative
surfaces (Boards, Photoshop Generative Fill, Express, Custom Models), adds a marketer
workflow layer (**GenStudio**: plan → create → manage → activate → **measure**), exposes
automation APIs (Firefly Services), and stamps every output with **provenance**
(Content Credentials / C2PA).

## Architecture

```
 [Model router] one login → many models (Adobe/Google/OpenAI/FLUX/Runway/Luma)
   ▼
 [Creative surfaces] Boards (infinite canvas), Generative Fill, Express, Custom Models
   ▼
 [GenStudio marketer loop] plan → create → manage → activate → MEASURE  (+ Firefly Services APIs)
   ▼
 [Provenance] Content Credentials / C2PA on every output
```

## Components (designed in this folder)

| # | Component | File |
|---|-----------|------|
| 1 | Model router | [01-model-router.md](01-model-router.md) |
| 2 | Creative surfaces | [02-creative-surfaces.md](02-creative-surfaces.md) |
| 3 | GenStudio marketer loop (incl. measurement) | [03-genstudio-marketer-loop.md](03-genstudio-marketer-loop.md) |
| 4 | Provenance (Content Credentials / C2PA) | [04-provenance.md](04-provenance.md) |

## Strengths / weaknesses / lesson

- **Pro:** model-agnostic (never locked to one generator), full marketer loop including
  **measurement**, provenance/brand-safety built in.
- **Con:** broad/horizontal — not purpose-built for product-listing fidelity.
- **Lesson for us:** **abstract the generator behind a router** (swap models as they
  improve); **close the loop to measurement**; attach **provenance** labels to every
  output.
