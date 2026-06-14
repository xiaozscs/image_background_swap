# 04 — Architecture

> **STATUS: ACTIVE.** Unblocked by decision **D-0** (product shape = phased,
> interactive-first) in the [decision log](03-decisions/decision-log.md#d-0--product-shape-phased-interactive-first-resolves-former-u-1).
>
> This document synthesizes the per-player component designs in
> [players/](players/README.md) and the accepted decisions (D-0…D-9) into a single
> proposed architecture for our platform.

---

## 1. The shape of the system

One **core engine** (a composable image pipeline behind a model-router) is wrapped by
**two interfaces delivered in phases**:

- **Phase 1 — Interactive surface** (ship first): marketers drive per-asset generation,
  review candidates, and approve winners. Earns trust and **collects labeled approval
  data**.
- **Phase 2 — Batch orchestrator** (graduate later): mass-generate across the catalog,
  auto-QA, auto-rank using the Phase-1 approval data, with a human **exception queue**.

```
                 ┌──────────────────────────────────────────────┐
   PHASE 1       │              INTERACTIVE SURFACE             │
   (first)       │  staging • candidate gallery • approve/edit   │
                 └──────────────────────────────────────────────┘
                 ┌──────────────────────────────────────────────┐
   PHASE 2       │              BATCH ORCHESTRATOR              │
   (later)       │  job queue • auto-rank • exception queue      │
                 └──────────────────────────────────────────────┘
                                    │  both call the same  │
                                    ▼                      ▼
 ┌───────────────────────────── CORE ENGINE ─────────────────────────────┐
 │ Ingest → Cutout → Relight → [Generate]* → Shadow → Reposition →        │
 │ Auto-QA gate → Overgenerate→Rank → Human approval → Variant export +   │
 │ provenance                                                             │
 │                                                                        │
 │   * Generate sits behind a MODEL ROUTER, driven by the PROMPT BANK     │
 └────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Design principles (from accepted decisions)

| Principle | Source decision |
|-----------|-----------------|
| Lock the product by default; recontextualization is opt-in | D-1, D-2 |
| Quality is a **pipeline property**: composable stages + a dedicated Auto-QA gate | D-3 |
| **Overgenerate → rank → human-approve**; multiple results mandatory | D-4 |
| Prompts are a managed, category-keyed **structured** bank, not prose | D-5 |
| **Metrics filter, humans decide** | D-6 |
| Start with commodity/functional categories | D-7 |
| Generation sits behind a **model-router** | D-8 |
| **Provenance + legal safety** are first-class | D-9 |

---

## 3. The core engine — stage by stage

Each stage is an independent, swappable component with a stable interface (Photoroom's
composability lesson). Stages can be re-invoked by the Auto-QA gate to auto-fix defects.

| # | Stage | Responsibility | Player precedent |
|---|-------|----------------|------------------|
| 1 | **Ingest** | Pull listing image + metadata from catalog; normalize resolution/color | Amazon C1 |
| 2 | **Cutout / matting** | Soft-alpha segmentation; lock product pixels | Photoroom C1, Amazon C2 |
| 3 | **Relight / harmonize** | Match product lighting/color to target scene (bounded, never changes true color) | Photoroom C2 |
| 4 | **Generate** | Produce background (composite mode) or recontextualize (advanced mode); behind model-router, driven by prompt bank | Amazon C4, Google, Bria, Flair |
| 5 | **Shadow / contact** | Synthesize contact shadow/reflection consistent with scene light | Photoroom C4 |
| 6 | **Reposition** | Place/scale/pad to a machine-checkable channel spec (paid-social: 1:1, 4:5, 9:16 — D-12) | Photoroom C5 |
| 7 | **Auto-QA gate** | Validate vs. spec + brand rules; auto-fix deterministic defects by re-invoking stages; reject semantic/identity failures | Photoroom C6 ⭐, Bria C5 |
| 8 | **Overgenerate → Rank** | Generate N candidates; ensemble-rank (CLIP-I/T + DINO + segmented + IoU); surface top-N | Google C5 |
| 9 | **Human approval** | Binary rubric incl. logo/scale/hallucination/safety/"would a marketer ship this?"; logged as labeled data | Google C6, Amazon C6 |
| 10 | **Variant export + provenance** | Render per-channel aspect ratios; stamp C2PA/Content Credentials | Amazon C5, Adobe C4 |

### Two generator modes (Stage 4 strategy — D-2, scaled per D-13)

- **Composite / background-swap (default — and the *only* mode that scales):** product
  pixels locked; only background generated. High yield, compliant, flatter. Adds relight
  (3) + shadow (5) to beat Amazon's flat look. **At the 100k+ SKU target (D-13), this is
  the workhorse** — it has no per-SKU training cost.
- **Recontextualization (advanced, opt-in, hero SKUs only):** per-product fine-tune (LoRA)
  with synthetic augmentation + filtering for true relighting/occlusion/novel views.
  Lower yield (~17% per image) and per-SKU training cost mean it **cannot be the default
  at catalog scale**. Reserved for a curated set of **high-value hero SKUs** (Google's
  pipeline). See [§3.1](#31-scale-reality-d-13).

#### 3.1 Scale reality (D-13)

At hundreds of thousands of SKUs:

- **Composite mode is the default**; recontextualization is a deliberate, budgeted
  exception for hero SKUs only.
- **Humans cannot review 100k+ images** → the **Auto-QA gate (§6)** + **auto-ranking
  trained on Phase-1 approval data** are load-bearing, not optional.
- Throughput, GPU cost, and queue management become first-order architectural concerns
  (see §9, §13).

---

## 4. Model router (D-8) — wrapping our in-house models (D-10)

The Generate stage never calls a model directly. It calls a **router** with a uniform
interface, so models are swappable and policy-governed. Per **D-10 we build the
generation core in-house**, so the router primarily fronts *our own* models — but it
still lets us A/B-benchmark external models and evolve components independently.

```
 GenerateRequest { mode, structured_spec, product_cutout, constraints }
        │
        ▼
 ┌──────────────── MODEL ROUTER ────────────────┐
 │ • route by job type (composite / recontext /  │
 │   video) and policy                           │
 │ • enforce licensed-data/safe-model policy (D-9)│
 │ • normalize output to a uniform result         │
 └───────────────────────────────────────────────┘
        ▼
 candidate model(s): IN-HOUSE models (primary) | external models (benchmark/fallback)
```

- **D-10 (build in-house):** we own the models; the router fronts them so the rest of the
  pipeline is model-agnostic and we can benchmark against external models objectively.
- The router is where **licensed-data / provenance policy (D-9)** is enforced — and since
  we build, **we** must source licensed/owned training data and own indemnification.

---

## 5. Prompt bank (D-5) — structured, not prose

Each entry is a **structured spec** (Bria VGL lesson), category-keyed, versioned, and
curated centrally — not free text typed per job.

```jsonc
// illustrative schema, not final
{
  "id": "kitchen-marble-morning-v3",
  "category": "home.kitchen.smallappliance",
  "scene": { "surface": "marble_counter", "setting": "kitchen", "time": "morning" },
  "lighting": { "direction": "left", "softness": "soft", "temperature": "warm" },
  "camera": { "angle": "eye_level", "distance": "medium" },
  "composition": { "product_position": "center", "product_scale_pct": 55 },
  "constraints": { "no_text": true, "no_people": true },
  "brand_rules_ref": "ebay-default-v1"
}
```

- **Validatable** against brand rules; **diffable** for A/B testing; **reproducible**.
- Enables programmatic spec-conformance validation in Auto-QA (Bria C5).
- In Phase 1, approved interactive **staged scenes become new bank entries / templates**
  (Flair C3) — the interactive→batch bridge.

---

## 6. Auto-QA gate (D-3) ⭐ — the structural backbone

The most important component. Distinct from human approval: it removes obvious failures
so humans only spend attention on genuine judgment calls. Without it, Phase 2 batch is
infeasible.

```
 candidate ─► [ Auto-QA ] ─► verdict
                 │
   checks: aspect ratio / framing vs. channel spec
           stray text / unwanted objects
           missing or inconsistent contact shadow
           outpainted-region artifacts (from reposition/expansion)
           spec-conformance (structured prompt spec)
           brand-safety rules
           identity/segment metric + IoU (is it still the product?)
                 │
     ┌───────────┼─────────────┐
     ▼           ▼             ▼
  PASS      AUTO-FIX        REJECT
 (→rank)  (re-invoke      (→regenerate
           a stage)        or discard)
```

- **Auto-fix** deterministic defects (re-crop, re-reposition) by re-invoking stages.
- **Reject** semantic/identity failures back to generation or out.
- Rules encode channel spec **and** brand-safety policy.

---

## 7. Ranking + approval workflow (D-4, D-6)

```
 N candidates ─► [Ensemble Rank] ─► top-K ─► [Human approval] ─► approved asset(s)
                  CLIP-I/T + DINO                 binary rubric
                  + segmented + IoU               (logo, scale, hallucination,
                  (rank only, ~0.4 corr)           safety, "would I ship this?")
                       │                                  │
                       └─ metrics FILTER ────── humans DECIDE
                                                          │
                                              approval event LOGGED as
                                              labeled training data → Phase 2
```

- Metrics **rank**, never auto-publish (Google's ~0.4 metric-to-human correlation).
- Every approval/rejection is **logged with the candidate + spec** — this dataset is what
  lets Phase 2 auto-rank trustworthily.

---

## 8. Phase 1 — Interactive surface (ship first)

Wraps the core engine with a human-driven front end (Flair/Amazon-console lesson). UI
specifics deferred per scope; the **capabilities** are:

- Pick a product (from catalog ingest) and a category-keyed template/spec from the bank.
- Optional **scene staging** (Flair C1) for hero SKUs: spatial control of props/surface/
  light → layout-conditioned generation.
- **Candidate gallery** (overgenerate→rank) → human picks/edits (local edit tools:
  erase, regenerate-region, upscale, extend — Flair C4).
- **Approve** → export per-channel variants + provenance.
- Collaboration + a clear, logged **approval workflow** (Flair C5).

**Goal of Phase 1:** earn trust, and accumulate the labeled approval dataset.

---

## 9. Phase 2 — Batch orchestrator (graduate later)

Wraps the *same* core engine for scale (Photoroom/Bria/Adobe-Services lesson):

- **Job queue** over catalog segments (start commodity categories — D-7).
- Mass-generate → **Auto-QA** → **auto-rank** (now tuned on Phase-1 approval data).
- **Exception queue:** only borderline/failed items go to humans; high-confidence passes
  flow through.
- **Programmatic spec validation** (Bria C5) + Auto-QA together form the automated gate.

Phase 2 is only as good as Phase 1's Auto-QA and approval data — which is exactly why
interactive-first (D-0) is the right sequence.

---

## 10. Measurement loop (Adobe C3)

Generation does not end at "image produced." Each exported asset — and the human approval
that selected it — is linked to **downstream channel performance**, feeding back to
improve the prompt bank, templates, and ranker.

> ⚠️ Define success on **conversion/value**, not just CTR. The research repeatedly shows
> AI imagery lifts clicks more than conversions; optimizing for CTR alone is a trap.

Channel scope is now decided (**D-12, paid social first**): the loop targets Meta/IG (then
TikTok), where spend attribution makes the conversion/value signal cleanest.

---

## 11. Provenance & legal (D-9, D-10)

- Every output stamped with **C2PA / Content Credentials** (Adobe C4). Caveat: some
  channels strip metadata — provenance is necessary, not a complete disclosure strategy.
- **Because we build in-house (D-10), we own the IP risk.** The generation core must be
  trained on **licensed/owned data**, and we must establish our own indemnification and
  provenance posture (we cannot lean on a vendor's). This is the largest added obligation
  created by the build-in-house decision and should be resourced explicitly (legal + data
  licensing).

---

## 12. Resolved scope & remaining risks

All former open questions (U-1…U-5) are now **resolved** (see
[decision log](03-decisions/decision-log.md)):

| Was | Decision | Architectural impact |
|-----|----------|----------------------|
| U-1 product shape | **D-0** phased, interactive-first | Two interfaces, one core engine |
| U-2 build vs. buy | **D-10** build in-house | Router fronts our own models; we own training-data/IP/legal |
| U-3 catalog scope | **D-11** tier by material/geometry | Tier-1 opaque-solids first; pass-rate gate to promote tiers |
| U-4 channel scope | **D-12** paid social first | Aspect ratios 1:1 / 4:5 / 9:16; conversion-not-CTR measurement |
| U-5 volume | **D-13** 100k+ SKUs | Composite is the default; Auto-QA + auto-rank are load-bearing |

**Top residual risks (not blockers, but track them):**

- **Build-in-house execution risk (D-10):** needs ML/research + MLOps team, licensed
  training data, and legal indemnification — slower and heavier than buying. Highest-risk
  decision on the board; justified only by the 100k+ scale (D-13).
- **Recontextualization economics:** does not scale; strictly a hero-SKU exception.
- **Human-review bottleneck at 100k+:** mitigated only if Auto-QA + auto-ranking are
  genuinely good — quality of the Phase-1 approval dataset is critical.

---

## 13. Proposed roadmap

| Milestone | Delivers | Gated on |
|-----------|----------|----------|
| **M0 — Core engine (composite mode)** | Stages 1–10 in composite mode, behind router, with Auto-QA + rank + approval | — |
| **M0b — In-house model + data licensing** | Train initial composite-mode model on licensed/owned data; provenance/indemnification posture | D-10 (parallel to M0) |
| **M1 — Interactive surface (Phase 1)** | Marketer tool: bank/templates, candidate gallery, approve/edit, variant export (1:1/4:5/9:16) + provenance | M0 |
| **M2 — Approval data + measurement** | Logged approvals as labeled data; link assets to paid-social conversion/value | M1, D-12 |
| **M3 — Batch orchestrator (Phase 2)** | 100k+ SKU generation, auto-rank on M2 data, exception queue | M1–M2, D-13 |
| **M4 — Recontextualization mode (hero SKUs)** | Per-SKU LoRA + synthetic aug for a curated hero set | M0b |
| **M5 — Extensions** | Image→video for social; (apparel/Tier-3 deferred — D-11) | M1 |

---

## 14. Summary

The architecture is **one composable core engine** (lock-by-default pipeline + model
router + structured prompt bank + Auto-QA gate + overgenerate→rank→human-approve +
provenance), exposed **interactive-first then batch** (D-0). It takes the single best
structural idea from each player — Photoroom's Auto-QA backbone, Adobe's router and
measurement loop, Google's rank-and-filter, Bria's structured specs and legal safety,
Flair's human scene-control, and Amazon's lock-the-product default — and sequences the
build to de-risk quality before scaling.
