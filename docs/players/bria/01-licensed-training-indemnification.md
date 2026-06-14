# Bria — Component 1: Licensed Training & Indemnification

## Purpose

Eliminate IP risk from generative output by training only on licensed data and offering
legal indemnification to customers.

## Inputs

- Licensed image corpora (e.g., partnerships with stock providers such as Getty/Alamy/
  Envato — per Bria's positioning).

## Outputs

- Foundation models whose outputs carry a defensible legal provenance, plus contractual
  indemnification.

## How it works (per positioning)

- Models are trained on licensed/owned datasets rather than indiscriminately scraped web
  data; Bria attaches indemnification and supports provenance standards (C2PA) and
  regulatory alignment (e.g., EU AI Act framing).

## Design considerations

- **Risk transfer.** For a large brand, "who indemnifies us if an output infringes?" is a
  gating procurement question; licensed training makes a clean answer possible.
- **Quality/cost tradeoff.** Licensed corpora may be smaller than web-scale scrapes;
  the bet is that safety + good-enough quality beats risky maximal quality.
- **Provenance pairing.** Licensed training pairs naturally with C2PA output labeling.

## Failure modes

- Smaller corpus → narrower visual range for some categories.
- Indemnification terms have limits that must be read carefully (see sources trust note).

## Takeaway for our platform

For an eBay-scale brand, **legal safety is a first-class requirement** (decision D-9).
Whether we build or buy (open question U-2), the generation core must have a defensible
data-provenance and indemnification story. This is a strong argument for **buying/
integrating a commercially-safe vendor** behind our model-router rather than training on
unvetted data ourselves.
