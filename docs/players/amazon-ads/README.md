# Amazon Ads — Image Generator / Creative Studio

**Family:** A — Composite pipeline (product pixels locked)
**Primary source:** Amazon Ads product pages (see [../../02-research/sources.md](../../02-research/sources.md))

## What it is

A free-to-advertiser tool inside the Amazon Ads console that takes a seller's existing
product (an ASIN with its white-background catalog image) and generates lifestyle /
themed background imagery for Sponsored Brands and Sponsored Display placements. The
product is **never redrawn** — only the background is generated around locked product
pixels.

## Architecture

```
 Seller catalog (ASIN)
        │
        ▼
 [Catalog ingest] ──────────────┐
        │                       ▼
        ▼               [Theme / short prompt]
 [Segment product]              │
   (LOCK pixels)                │
        └───────────┬───────────┘
                    ▼
        [Background generation] ← product never redrawn
                    ▼
        [Multi-variant + aspect-ratio expansion]
                    ▼
        [Human selection] → Sponsored Brands / Display
```

## Components (designed in this folder)

| # | Component | File |
|---|-----------|------|
| 1 | Catalog ingest | [01-catalog-ingest.md](01-catalog-ingest.md) |
| 2 | Product segmentation (pixel lock) | [02-product-segmentation.md](02-product-segmentation.md) |
| 3 | Theme / prompt input | [03-theme-prompt-input.md](03-theme-prompt-input.md) |
| 4 | Background generation (masked) | [04-background-generation.md](04-background-generation.md) |
| 5 | Multi-variant & aspect-ratio expansion | [05-variant-expansion.md](05-variant-expansion.md) |
| 6 | Human selection & placement export | [06-selection-export.md](06-selection-export.md) |

## Strengths / weaknesses / lesson

- **Pro:** compliance-safe, scalable, free; self-reported +10.3% ROAS / +40% mobile CTR.
- **Con:** gains mostly CTR not CVR; weak on apparel/glass/human-scale; flat compositing.
- **Lesson for us:** locking the product is the legal baseline; multi-variant + per-placement
  aspect ratios are table stakes, not features.

> ⚠️ All uplift numbers are **self-reported, on-platform marketplace search**, not social.
> Do not treat them as forecasts for eBay's channels.
