# Bria — Component 4: Flexible Deployment (BYOC / On-Prem)

## Purpose

Let enterprises run the models where their data-governance requires — managed cloud,
their own cloud (BYOC), on-prem, or air-gapped.

## Inputs

- Deployment target / environment constraints.

## Outputs

- The same capabilities running under the customer's chosen governance boundary.

## How it works (per positioning)

- Bria offers Bria Cloud, bring-your-own-cloud, and on-prem/air-gapped options, so model
  weights/inference can sit inside the customer's security perimeter.

## Design considerations

- **Data sovereignty.** Large brands may not want catalog imagery or generated assets
  leaving their environment; deployment flexibility is a procurement requirement.
- **Cost/control tradeoff.** Self-hosting gives control but adds ops burden; managed
  cloud is faster to adopt.
- **Coupling to build-vs-buy.** This is central to open question U-2 — a vendor that can
  deploy in our environment narrows the gap between "buy" and "build."

## Failure modes

- On-prem ops complexity slows iteration.
- Air-gapped deployments lag on model updates.

## Takeaway for our platform

Deployment posture is a real selection criterion for any vendor we integrate (open
question U-2). For eBay, prefer options that keep catalog data and generated assets
within an acceptable governance boundary. Note this requirement now so it constrains the
build-vs-buy decision later.
