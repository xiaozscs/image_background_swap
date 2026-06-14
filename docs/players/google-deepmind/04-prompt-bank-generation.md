# Google DeepMind — Component 4: Prompt-Bank Generation

## Purpose

Drive generation with a curated, cached set of category-appropriate prompts instead of
ad-hoc free text, so outputs are consistent and reproducible.

## Inputs

- Product category/attributes.
- Per-product LoRA adapter.

## Outputs

- A set of generated candidate images per product (one or more per prompt).

## How it works (per the paper)

- Generation uses a **cached, category-keyed prompt bank** — reusable scene/context
  prompts appropriate to the product category — rather than bespoke prompts per run.

## Design considerations

- **Reproducibility & coverage.** A fixed bank guarantees consistent scene coverage
  across products and over time; you can A/B prompts systematically.
- **Caching = cost & speed.** Reusing curated prompts avoids re-deriving them and keeps
  outputs comparable.
- **Category-keying.** Different categories need different scene vocabularies; keying the
  bank to category keeps prompts relevant.

## Failure modes

- Stale/narrow bank → samey outputs.
- Wrong category mapping → irrelevant scenes.

## Takeaway for our platform

Directly validates our **managed, category-keyed prompt bank** (decision D-5). We extend
it with **structured prompt specs** (Bria VGL style) so each bank entry is a validatable,
diffable object rather than a sentence. The bank is curated centrally and versioned, not
authored per job.
