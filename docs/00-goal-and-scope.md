# 00 — Goal and Scope

## Problem statement

eBay listing images are predominantly plain **white-background studio shots**. These
are correct for a marketplace product page, but they are weak creative for
**social and other marketing channels**, where contextual / lifestyle imagery
(the product shown in a believable real-world setting) tends to attract more
attention.

The goal is a platform that takes an existing listing image and **swaps its
background** for a lifestyle / contextual scene, producing marketing-ready creative
at the scale and quality the performance marketing team needs.

## Who it's for

The **eBay performance marketing team**, who run paid and/or organic campaigns on
social and other external channels and need a steady supply of on-brand,
channel-appropriate product creative derived from the existing catalog.

## What "good" looks like (success criteria — draft)

These are directional and will be sharpened as requirements firm up:

- **Product fidelity:** the product in the output is unmistakably the same product —
  correct shape, color, logo, proportions, no hallucinated parts.
- **Believability:** the composite/scene reads as real, not obviously AI-generated
  (lighting, shadows, scale, and contact points are coherent).
- **Channel fit:** outputs are produced in the aspect ratios and formats the target
  channels require, in multiple variants per product.
- **Throughput with control:** the team can get usable assets at the volume they need
  without sacrificing a human approval step for quality and brand safety.
- **Measurable lift:** ultimately judged by downstream marketing performance, not by
  image-similarity metrics alone (see the metrics caveat in the research notes).

## Non-goals / explicitly out of scope (for now)

- **UI / visual design** of any tool — deliberately deferred. This phase focuses on
  the core problem, components, and architecture.
- **Hard categories:** apparel, glassware/transparency, and human-scale products are
  **deferred**. Industry results here are weak; we start with commodity / functional
  categories where the technique is reliable.
- **Replacing the marketplace MAIN image.** The white-background listing image stays
  as-is for the product page; we generate *additional* marketing creative.
- **Channel buying / campaign management.** We produce creative; we do not run the ads.

## Open scoping questions

The following materially affect scope and are tracked in the
[decision log](../03-decisions/decision-log.md):

- **Product shape** (interactive tool vs. batch pipeline vs. phased) — **UNRESOLVED**,
  gates the architecture.
- **Build vs. buy** the generation core.
- **Catalog scope** (commodity vs. apparel vs. long-tail).
- **Channel scope** (paid social vs. organic vs. on-site).
- **Volume / scale** targets.
