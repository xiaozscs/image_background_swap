# 01 — Requirements

> Draft. These reflect what the research strongly supports. Items that depend on the
> unresolved product-shape decision are flagged. See the
> [decision log](../03-decisions/decision-log.md).

## Functional requirements

### Core generation pipeline

The system must process a listing image through a chain of composable stages. The
canonical chain (drawn from Photoroom's productized pipeline and Google's research):

1. **Cutout / segmentation** — isolate the product, lock its pixels by default.
2. **Relight / harmonize** — adjust product lighting to match the target scene.
3. **Background generation** — produce a lifestyle/contextual scene.
4. **Shadow / contact synthesis** — add believable contact shadows / reflections.
5. **Auto-QA gate** — programmatically detect defects (crop, ratio, stray text,
   bad composition, low fidelity) and either auto-fix or reject.
6. **Overgenerate → rank → human-approve** — produce multiple candidates, rank them
   with metrics, surface the top-N for a human to approve.

### Two generator modes (pluggable strategy)

- **Composite / background-swap mode (default, safe):** product pixels are locked;
  only the background is generated. Flat but compliant and high-yield.
- **Fine-tuned recontextualization mode (advanced):** the product is regenerated
  via per-product fine-tune/control for richer relighting, occlusion, and novel
  viewpoints. Higher fidelity ceiling but lower yield and a fidelity risk.

The generator must be a **pluggable strategy** so a given product/category can use
the appropriate mode.

### Prompt management

- Prompts are a **managed, category-keyed "prompt bank"** (cached, curated),
  **not** free-text entered per job. Prefer **structured prompt specs** (à la Bria's
  VGL) over prose where feasible — they are validatable, diffable, reproducible.

### Output / channel requirements

- **Multiple variants** per product (overgenerate, then rank).
- **Per-channel aspect ratios / formats** (e.g., 1:1, 4:5, 9:16, 16:9).
- The marketplace **MAIN white-background image is never altered**.

### Human-in-the-loop

- A human approval step is **required** before assets ship. Metrics filter and rank;
  **humans decide**.

### Interactive vs. batch *(depends on product-shape decision — UNRESOLVED)*

- If **interactive**: per-asset scene/prompt control, candidate gallery, pick-the-winner.
- If **batch**: mass-generate across catalog, auto-QA, auto-rank, exception queue for
  human review.

## Non-functional requirements

- **Model-router abstraction:** the generation model sits behind a router so models
  can be swapped/upgraded without rewiring the pipeline (à la Adobe Firefly).
- **Provenance:** outputs carry provenance metadata (e.g., C2PA / Content Credentials)
  marking them AI-generated.
- **Legal / licensing:** generation core and training data must be IP-safe; prefer
  licensed/indemnified sources (à la Bria) — critical for a brand like eBay.
- **Quality is a pipeline property, not a prompt trick:** quality comes from the
  staged pipeline + Auto-QA gate, not from "a better prompt."
- **Auditability:** decisions, prompts, and approvals should be traceable.
- **Scalability:** target throughput TBD (see open question on volume/scale).

## Constraints

- Start with **commodity / functional categories**; defer apparel, glass/transparency,
  and human-scale products.
- Image-similarity metrics (CLIP-I, DINO) correlate only **~0.4** with human judgment —
  they are a filter, not a verdict.

## Out of scope

See [00-goal-and-scope.md](../00-goal-and-scope.md#non-goals--explicitly-out-of-scope-for-now).
