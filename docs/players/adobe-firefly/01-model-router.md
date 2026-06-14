# Adobe Firefly — Component 1: Model Router

## Purpose

Avoid lock-in to any single generator by routing each job to the best available model
behind one interface.

## Inputs

- A generation job + (optional) model preference/policy.

## Outputs

- The chosen model's result, returned through a uniform interface.

## How it works (per positioning)

- Adobe exposes its own Firefly models alongside third-party models (Google, OpenAI,
  FLUX, Runway, Luma, etc.) under one login/surface, letting users pick the best model
  per task.

## Design considerations

- **The frontier moves fast.** A router lets you adopt a better model without rewiring the
  pipeline — decoupling capability from architecture.
- **Per-job routing.** Different jobs (photoreal product vs. stylized scene vs. video)
  suit different models; routing can be policy-driven.
- **Uniform interface.** Downstream stages (QA, ranking, export) shouldn't care which
  model produced the pixels.
- **Governance.** A router is also the place to enforce which models are licensed/safe to
  use (ties to provenance + legal safety).

## Failure modes

- Inconsistent output characteristics across models complicate QA/branding.
- Routing policy complexity; cost variance across models.

## Takeaway for our platform

This is our **decision D-8 (model-router abstraction)**, validated by the most mature
player. Our generation stage sits behind a router so we can swap/upgrade models freely
and enforce a licensed/safe-model policy (decision D-9) at the routing layer. It also
de-risks **build-vs-buy** (U-2): start by routing to a vendor, swap to an in-house model
later without architectural change.
