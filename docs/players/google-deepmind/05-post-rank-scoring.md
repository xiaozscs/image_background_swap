# Google DeepMind — Component 5: Post-Rank Scoring

## Purpose

Out of many generated candidates, automatically surface the best few for human review —
raising the human's hit rate without letting metrics make the final call.

## Inputs

- Candidate images (from prompt-bank generation).

## Outputs

- Ranked top-N candidates per product.

## How it works (per the paper)

- Candidates are scored with **CLIP-I/T**, **DINO**, and **segmented** variants; the
  top-N are kept. Reported to materially raise pass rates (e.g., a ~+30.9% improvement
  in pass rate in their setup).
- Importantly, the paper measures **metric-to-human correlation at ~0.4** — good enough
  to rank, not good enough to decide.

## Design considerations

- **Overgenerate then rank.** Because per-image yield is low (~17%), you generate many
  and let ranking concentrate quality at the top.
- **Ensemble of metrics.** Multiple complementary metrics (global + segmented +
  self-supervised DINO) are more robust than any single score.
- **Rank, don't gate-out silently.** Ranking reorders for humans; it should not be the
  sole accept/reject authority.

## Failure modes

- Trusting the score as truth → ships images humans would reject.
- Single-metric ranking → exploitable blind spots.

## Takeaway for our platform

This is the heart of **overgenerate → rank → human-approve** (decision D-4) and of
**metrics filter, humans decide** (decision D-6). We implement an ensemble ranker
(CLIP-I/T + DINO + segmented + IoU) feeding a human approval queue — never an
auto-publish.
