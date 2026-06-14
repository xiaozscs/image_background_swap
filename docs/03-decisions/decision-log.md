# 03 — Decision Log

ADR-style log. Each entry: **context → options → decision → consequences**. Decisions
already made are `ACCEPTED`. `UNRESOLVED` items block dependent work.

**All previously-open scoping questions (U-1…U-5) are now resolved** — see D-0 and
D-10…D-13.

---

## ACCEPTED decisions

### D-0 — Product shape: phased, interactive-first (resolves former U-1)

- **Context:** Interactive vs. batch determines the UX layer, the human-in-loop approval
  flow, and where we invest first.
- **Options considered:**
  - **A) Interactive self-serve tool only** — per-asset control, pick-the-winner
    (like Flair / Amazon console).
  - **B) Automated batch pipeline only** — mass-generate + auto-QA + auto-rank
    (like Photoroom at scale).
  - **C) Both, phased** — one core engine; interactive first to earn trust and collect
    approval data, then graduate to batch.
- **Decision:** **Option C — phased, interactive-first.** Build one core engine; ship the
  **interactive surface first** to earn trust and collect human-approval data, then
  graduate that data into an **automated batch pipeline**.
- **Why:** De-risks quality and brand trust before scaling; the interactive phase
  generates the labeled approval data (which candidate a human picked) that a batch
  pipeline needs to auto-rank well; the same core engine serves both phases, so no
  rework.
- **Consequences:**
  - Phase 1 = interactive tool over the core pipeline (Flair/Amazon-console-like).
  - Phase 2 = batch orchestrator + exception queue over the *same* pipeline.
  - Auto-QA (D-3) and approval logging (D-6) must be built from Phase 1 so Phase 2 is
    feasible.
- **Unblocks:** [`04-architecture.md`](../04-architecture.md).

### D-1 — Lock the product by default

- **Decision:** Default mode locks product pixels and generates only the background.
  Recontextualization (regenerating the product) is an opt-in advanced mode.
- **Why:** Legal/compliance baseline; high yield; matches Amazon's safe default.
- **Consequence:** Two pluggable generator modes must be supported (see D-2).

### D-2 — Generator is a pluggable strategy (two modes)

- **Decision:** Support **composite/background-swap** (safe, flat, pixels locked) and
  **fine-tuned recontextualization** (rich relighting/occlusion, lower yield ~17%,
  fidelity risk) as selectable strategies.
- **Why:** Different categories/SKUs need different fidelity/diversity tradeoffs.

### D-3 — Composable stages + a dedicated Auto-QA gate

- **Decision:** Model the platform as composable pipeline stages with **Auto-QA as a
  first-class component** (detect defects → auto-fix or reject).
- **Why:** Photoroom's most important structural lesson; quality is a pipeline
  property, not a prompt trick.

### D-4 — Overgenerate → rank → human-approve

- **Decision:** Always produce multiple candidates, rank with metrics, surface top-N
  for human approval. Proposing multiple results is **mandatory**.
- **Why:** Google's yield strategy; humans decide final selection.

### D-5 — Managed, category-keyed prompt bank (prefer structured specs)

- **Decision:** Prompts are a curated, cached, category-keyed bank — not per-job free
  text. Prefer **structured prompt specs** (à la Bria VGL) where feasible.
- **Why:** Reproducible, diffable, validatable; avoids prompt roulette.

### D-6 — Metrics filter, humans decide

- **Decision:** Use CLIP-I/DINO/segmented metrics + IoU mask filtering to filter and
  rank, never as the final verdict.
- **Why:** Metrics correlate only ~0.4 with human judgment.

### D-7 — Start with commodity / functional categories

- **Decision:** Begin with commodity/functional products; defer apparel, glass/
  transparency, human-scale.
- **Why:** Industry results are weak on the hard categories; de-risk first.

### D-8 — Model-router abstraction

- **Decision:** Place the generation model behind a router so models can be swapped/
  upgraded without rewiring the pipeline.
- **Why:** Adobe Firefly's lesson; the model frontier moves fast.

### D-9 — Provenance + legal safety are first-class

- **Decision:** Attach provenance (C2PA / Content Credentials) to outputs; prefer
  licensed/indemnified generation sources.
- **Why:** Brand-safety and IP risk matter for eBay; Bria/Adobe precedent.

### D-10 — Build the generation core in-house (resolves former U-2)

- **Context:** Source the generation/fine-tune core by building it, buying a vendor, or
  a hybrid (route to a vendor first, build later behind the model-router).
- **Decision:** **Build in-house from the start.**
- **Why (as chosen):** full control over quality and roadmap; owned IP; better unit
  economics at the targeted 100k+ SKU scale (D-13) where per-image vendor fees dominate.
- **Consequences / risks (recorded candidly):**
  - Requires an **ML/research team** and **MLOps/infra** investment up front.
  - We own the **legal/IP risk** — we must source **licensed/owned training data** and
    establish our own indemnification/provenance posture (D-9). This is the single
    biggest added burden vs. buying from a commercially-safe vendor like Bria.
  - **Slower time-to-first-value** than integrating a vendor.
  - The **model-router (D-8) still applies** internally — wrap our own model(s) behind it
    so components can evolve independently and external models can be A/B benchmarked.
  - This is the **highest-risk option** of the three offered; it is justified only by the
    large scale target (D-13). If scale assumptions change, revisit.

### D-11 — Catalog scope: tier by material/geometry difficulty (resolves former U-3)

- **Context:** Which categories to start with and how to expand (beyond the D-7 guardrail
  of "start commodity").
- **Decision:** **Tier the catalog by material/geometry difficulty, not business
  category.** Expansion to the next tier is gated on **measured pass-rate** in the
  current tier.
- **Tiers (initial proposal):**
  - **Tier 1 (start):** opaque, solid, rigid objects — home goods, kitchen
    small-appliances, tools, sporting goods, electronics accessories, packaged consumer
    products.
  - **Tier 2 (later):** semi-complex — matte multi-part assemblies, soft-but-simple goods.
  - **Tier 3 (deferred):** apparel/soft goods, glass/transparent, jewelry/reflective,
    large furniture, human-scale.
- **Why:** Output quality is driven by cutout + relight difficulty, which tracks material
  and geometry far more than merchandising category.
- **Consequences:** Need a per-tier pass-rate metric and a gate before promoting a tier.

### D-12 — Channel scope: paid social first (resolves former U-4)

- **Context:** Target paid social, organic social, or on-site first.
- **Decision:** **Paid social first** (Meta/Instagram, then TikTok).
- **Why:** Clearest measurement and ROAS signal (closes Adobe's measurement loop, D-9
  research lesson); well-defined formats; real spend attribution.
- **Consequences:**
  - Required aspect ratios: **1:1, 4:5, 9:16** (drives the reposition/export stage).
  - **Measure conversion/value, not just CTR** — the recurring research caveat (AI imagery
    tends to lift clicks more than conversions).
  - Organic social and on-site are later expansions.

### D-13 — Volume target: 100k+ SKUs (catalog-scale) (resolves former U-5)

- **Context:** What volume Phase 2 (batch) must handle; this sizes infra and cost.
- **Decision:** **Design Phase 2 for hundreds of thousands of SKUs and up (catalog
  scale).**
- **Why:** Matches eBay's catalog reality and the in-house build economics (D-10).
- **Consequences / risks (recorded candidly):**
  - Significant **batch infra and GPU budget**; throughput, queuing, and cost become
    first-order architectural concerns.
  - **Recontextualization mode (per-SKU LoRA) does NOT scale to 100k+** at ~17% yield and
    per-SKU training cost. Therefore: **composite/background-swap is the default at
    scale**; recontextualization is reserved for a **small set of high-value hero SKUs**.
  - Strongly reinforces the need for a robust **Auto-QA gate (D-3)** and **auto-ranking
    trained on Phase-1 approval data (D-0)** — humans cannot review 100k+ images.
  - Phase 1 interactive pilot still starts small; the 100k+ target governs Phase 2 design.

---

## Process decision

### P-1 — This repo is a design store, captured as markdown

- **Decision:** Store goals, requirements, research, and decisions as markdown in this
  repo, preserving caveats and trust notes.
- **Why:** Durable decision record; iterate section-by-section; avoid losing research
  context in chat.
