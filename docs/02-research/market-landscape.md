# 02 — Market Landscape

How the industry solves product-image background generation, captured as architecture
diagrams per player plus a cross-player synthesis. Citations and trust notes live in
[sources.md](sources.md).

## Three architectural families

Every player collapses into one of three families:

- **Family A — Composite pipeline** (product pixels locked): Amazon, Photoroom
- **Family B — Generative recontextualization** (product regenerated via fine-tune/control): Google DeepMind, Bria, Flair
- **Family C — Multi-model creative suite** (aggregator + workflow): Adobe Firefly/GenStudio, Canva

---

## 1. Amazon Ads — Image Generator / Creative Studio  *(Family A)*

```
 Seller catalog (ASIN)
        │
        ▼
 ┌──────────────────┐   product image + metadata
 │ Catalog ingest   │──────────────┐
 └──────────────────┘              │
        │                          ▼
        ▼                 ┌───────────────────┐
 ┌──────────────────┐     │ Theme / short     │
 │ Segment product  │     │ text prompt (user)│
 │  (LOCK pixels)   │     └───────────────────┘
 └──────────────────┘              │
        └───────────┬──────────────┘
                    ▼
        ┌────────────────────────────┐
        │ Background generation       │  ← product never redrawn
        │ (diffusion, masked)         │
        └────────────────────────────┘
                    ▼
        ┌────────────────────────────┐
        │ Multi-variant + aspect-     │
        │ ratio expansion (1:1→16:9)  │
        └────────────────────────────┘
                    ▼
        Human picks → Sponsored Brands / Display
        (white-bg MAIN image stays untouched)
```

- **Pro:** compliance-safe, scalable, free to advertisers; self-reported +10.3% ROAS / +40% mobile CTR.
- **Con:** gains mostly CTR not CVR; weak on apparel/glass/human-scale; flat compositing.
- **Lesson:** lock product = legal baseline; multi-variant + per-placement aspect ratios are table stakes.

---

## 2. Google DeepMind — Product Recontextualization  *(Family B, research SOTA)*

```
 Few input images of one product
        │
        ▼
 ┌─────────────────────────────────────────────┐
 │ SYNTHETIC DATA AUGMENTATION (per product)   │
 │  • novel views  (image→video diffusion)     │
 │  • new contexts (SAM mask + outpaint)       │
 │  • negatives / counterfactuals              │
 │  • VLM fine-grained captioning              │
 └─────────────────────────────────────────────┘
        │
        ▼
 ┌─────────────────────────────────────────────┐
 │ Training-data FILTERING                       │
 │  CLIP-I/T + Seg-CLIP score • mask IoU cutoff  │
 └─────────────────────────────────────────────┘
        │
        ▼
 ┌─────────────────────────────────────────────┐
 │ LoRA fine-tune (DreamBooth-style)             │
 │  rank ↔ steps = fidelity ↔ diversity dial     │
 └─────────────────────────────────────────────┘
        │
        ▼
 ┌─────────────────────────────────────────────┐
 │ Generate w/ cached category PROMPT BANK       │
 └─────────────────────────────────────────────┘
        │
        ▼
 ┌─────────────────────────────────────────────┐
 │ POST-RANK (CLIP-I/T, DINO, Seg) → top-N       │
 │  metrics↔human corr ≈ 0.4                      │
 └─────────────────────────────────────────────┘
        ▼
 Human eval: 8 yes/no Qs (fidelity, logo, scale,
 hallucination, safety, "would I use this?")
 → ~17% per-image / ~45% per-product pass
```

- **Pro:** true relighting, occlusion, novel viewpoints — beats flat compositing.
- **Con:** low yield, per-SKU training cost, fidelity↔diversity tradeoff.
- **Lesson:** overgenerate→rank→filter; cached prompt bank; synthetic negatives; metrics filter but humans decide.

---

## 3. Photoroom API — Modular Chained Pipeline  *(Family A, productized)*

Powers Amazon, Depop, Decathlon, Back Market. ~3M images/day.

```
 Raw upload ──► ┌──────────────────────────────────────────────┐
                │  COMPOSABLE STAGES (one API, chain any order) │
                │                                              │
                │  [Background Removal] → clean cutout          │
                │        ▼                                      │
                │  [PhotoFix] relight / brightness / recolor    │
                │        ▼                                      │
                │  [Background Generator] new scene             │
                │        ▼                                      │
                │  [AI Shadows] contact shadow / reflection     │
                │        ▼                                      │
                │  [Reposition] center/pad to marketplace spec  │
                │        ▼                                      │
                │  ┌────────────────────────────────────────┐  │
                │  │ ANALYZE-QA (first-class component)      │  │
                │  │ detect crop/ratio/text/bg defects →     │  │
                │  │ AUTO-FIX via API                        │  │
                │  └────────────────────────────────────────┘  │
                │        ▼                                      │
                │  [Image→Video] / [Composition] / [Virtual     │
                │   Model] / [Flat Lay] / [Ghost Mannequin]     │
                └──────────────────────────────────────────────┘
                          ▼
              channel-ready assets
```

- **Pro:** stages independently composable; **Auto-QA is a product, not an afterthought**; marketplace-spec compliance; Smartly case +72% CTR, +18% ROAS.
- **Con:** template sameness risk; black-box vendor.
- **Lesson (most important for us):** model the platform as **composable stages + a dedicated Auto-QA gate**.

---

## 4. Bria — Enterprise Visual PaaS  *(Family B, "controllable + commercially safe")*

```
            ┌────────────────────────────────────────────┐
            │ LICENSED TRAINING (Getty/Alamy/Envato)      │
            │ → full IP indemnification, C2PA, EU-AI-Act  │
            └────────────────────────────────────────────┘
                          │ models
                          ▼
 Input  ─►  ┌─────────────────────────────────────────────┐
 product    │ VGL — Visual Generative Language             │
 + JSON     │ structured spec: lighting, camera, comp,     │
 spec       │ background, objects (NO prose prompt)        │
            │ → diff specs, regenerate only what changed   │
            └─────────────────────────────────────────────┘
                          ▼
            ┌─────────────────────────────────────────────┐
            │ Composable "skills" (Product Shots, Eraser,  │
            │ Tailored Generation = brand-trained model)   │
            │ exposed via API / SDK / MCP / PS-Figma plugin│
            └─────────────────────────────────────────────┘
                          ▼
            Deploy: Bria Cloud / BYOC / on-prem / air-gapped
                          ▼
                  Programmatic validation in CI/CD
```

- **Pro:** structured/repeatable prompting (VGL), legal indemnification, data sovereignty, agent-ready (MCP).
- **Con:** structured control = steeper authoring; enterprise-heavy.
- **Lesson:** **structured prompt specs beat prose** (validatable, diffable, reproducible); legal/provenance is first-class; expose capabilities as composable skills.

---

## 5. Flair.ai — Interactive Creative Canvas  *(Family B)*

Used by Shein, Samsonite, Bonobos, Amazon.

```
 Product cutout
        │
        ▼
 ┌──────────────────────────────────────────────┐
 │ DRAG-&-DROP 3D SCENE CANVAS                   │
 │ user stages props / surfaces / lighting       │
 │ (spatial control BEFORE generation)           │
 └──────────────────────────────────────────────┘
        │ scene layout = control signal
        ▼
 ┌──────────────────────────────────────────────┐
 │ Generate (scene-conditioned diffusion)         │
 │  + Brand rules / templates / brand kit         │
 └──────────────────────────────────────────────┘
        │
        ▼
 ┌──────────────────────────────────────────────┐
 │ Editing: regenerate product, magic erase,      │
 │ upscale, variations, extend, virtual try-on    │
 └──────────────────────────────────────────────┘
        ▼
 Real-time team collaboration → ads / catalog / video
```

- **Pro:** human-directed spatial composition = far less slop, brand-consistent, collaborative.
- **Con:** manual effort per asset, less "one-click at scale."
- **Lesson:** give humans **spatial control of the scene** (props/surfaces/light) instead of hoping a text prompt lands; reusable templates carry brand identity.

---

## 6. Adobe Firefly / GenStudio — Multi-Model Creative Suite  *(Family C)*

```
 ┌───────────────────────────────────────────────────────┐
 │ MODEL ROUTER (one login, many models)                 │
 │ Adobe Firefly • Google Nano-Banana • OpenAI • FLUX •   │
 │ Runway • Luma …  pick best model per job               │
 └───────────────────────────────────────────────────────┘
              │
              ▼
 ┌───────────────────────────────────────────────────────┐
 │ Creative surfaces: Firefly Boards (infinite canvas),   │
 │ Photoshop Generative Fill, Express, Custom Models       │
 └───────────────────────────────────────────────────────┘
              │
              ▼
 ┌───────────────────────────────────────────────────────┐
 │ GenStudio (marketer layer): plan → create → manage →   │
 │ activate → MEASURE, on-brand at scale                  │
 │ + Firefly Services APIs (automate production)          │
 └───────────────────────────────────────────────────────┘
              │
              ▼
 ┌───────────────────────────────────────────────────────┐
 │ Content Credentials / C2PA provenance on every output  │
 │ ("AI-generated" nutrition label) + licensed training   │
 └───────────────────────────────────────────────────────┘
```

- **Pro:** model-agnostic (never locked to one generator), full marketer loop incl. **measurement**, provenance/brand-safety built in.
- **Con:** broad/horizontal — not purpose-built for product-listing fidelity.
- **Lesson:** **abstract the generator behind a router**; close the loop to measurement; attach provenance labels.

---

## Cross-player synthesis — what this means for us

The winning architecture combines the best structural idea from each player:

1. **Photoroom** — composable stages + a dedicated **Auto-QA gate** (structural backbone).
2. **Adobe** — **model-router abstraction** (don't marry one generator).
3. **Google** — **overgenerate → rank → filter** + cached prompt bank (quality & yield).
4. **Bria** — **structured prompt spec** + provenance/indemnification (control & legal).
5. **Flair** — optional **human scene-control** for hero SKUs (anti-slop).
6. **Amazon** — **lock-the-product default** + per-channel variants (safety & social fit).

This skeleton is the basis for [04-architecture.md](../04-architecture.md), which is
gated on the unresolved product-shape decision.
