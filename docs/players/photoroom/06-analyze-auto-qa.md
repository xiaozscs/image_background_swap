# Photoroom — Component 6: Analyze / Auto-QA  ⭐

> The single most important architectural lesson across all players: **QA is a
> first-class component, not an afterthought.**

## Purpose

Automatically detect defects in a generated image and either auto-fix them or reject the
image — before a human ever sees it.

## Inputs

- Candidate composite (post-reposition).
- The target spec (framing, ratio, allowed content).

## Outputs

- A verdict (pass / auto-fixed / reject) + diagnostics, and a corrected image when
  auto-fixable.

## How it works

- An "Analyze" capability inspects the image for defects — wrong crop/aspect ratio,
  stray/unwanted text, background defects, poor composition — and triggers automated
  fixes (e.g., re-crop, re-reposition, regenerate) via the same API stages.

## Design considerations

- **QA as a stage, callable in the chain.** Because QA is itself an API stage, it can
  run mid-pipeline and invoke other stages to fix what it finds — a closed correction
  loop, not just a report.
- **Auto-fix vs. reject.** Cheap, deterministic defects (framing, ratio) are auto-fixed;
  semantic/identity defects are rejected and sent back to generation or to a human.
- **QA rules encode the spec + brand safety.** The rule set is where compliance and
  brand-safety policy live.
- **Distinct from human approval.** Auto-QA removes obvious failures so humans spend
  attention only on genuine judgment calls.

## Failure modes

- QA too lenient → defects reach humans/channels.
- QA too strict / bad auto-fix → throughput collapses or fixes introduce new defects.

## Takeaway for our platform

This is the backbone of our architecture (**decision D-3**). We implement a dedicated
**Auto-QA gate** that: (1) validates against the channel spec, (2) auto-fixes
deterministic defects by re-invoking pipeline stages, (3) rejects semantic/identity
failures, and (4) passes only survivors into overgenerate→rank→human-approve (D-4, D-6).
Auto-QA is what makes batch mode (product-shape option B/C) feasible at all.
