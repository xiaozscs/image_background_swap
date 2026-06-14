# Google DeepMind — Component 6: Human Evaluation Rubric

## Purpose

Make the final accept/reject judgment with a strict, explicit, repeatable human rubric —
the ground truth the whole pipeline optimizes toward.

## Inputs

- Top-N ranked candidates per product.

## Outputs

- Binary accept/reject per image; aggregate pass rates.
  (Reported: ~17% per image, ~45% per product in their setup.)

## How it works (per the paper)

- Human raters answer **8 binary (yes/no) questions** per image, covering at least:
  product fidelity, **logo fidelity**, correct **scale**, absence of **hallucinations**,
  **safety**, and a holistic "**would a business owner actually use this?**".
- An image passes only if it satisfies the rubric.

## Design considerations

- **Binary questions reduce rater variance.** Yes/no is more consistent than 1–5 scales.
- **Holistic gate.** The "would you actually use this?" question catches images that
  pass every technical check but still look off — a crucial backstop.
- **Rubric defines "quality."** The metrics (component 5) are only proxies for this; the
  rubric is the real objective.
- **Yields are sobering.** ~17% per image is a realistic expectation for frontier
  recontextualization — plan capacity and cost around low yield.

## Failure modes

- Vague rubric → inconsistent raters, unreliable ground truth.
- Skipping the holistic question → technically-correct but unusable images pass.

## Takeaway for our platform

Adopt a **binary human rubric** as the definition of done (operationalizes decision D-6),
explicitly including **logo fidelity, scale, hallucination, safety, and a holistic
"would a marketer ship this?"** question. Logged rubric outcomes are the labeled dataset
that powers product-shape option C's graduation from interactive to batch. Budget for
**low per-image yield** in any throughput planning (open question U-5).
