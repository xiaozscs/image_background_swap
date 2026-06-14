# Adobe Firefly — Component 4: Provenance (Content Credentials / C2PA)

## Purpose

Attach tamper-evident provenance metadata to every generated asset, labeling it as
AI-generated and recording how it was made.

## Inputs

- A generated asset + generation context (model, edits).

## Outputs

- The asset with embedded **Content Credentials** (C2PA) provenance ("nutrition label").

## How it works (per positioning)

- Adobe stamps outputs with Content Credentials implementing the open **C2PA** standard,
  recording AI involvement and edit history; pairs with commercially-safe (licensed)
  training.

## Design considerations

- **Trust & disclosure.** Provenance supports honest disclosure of AI imagery — relevant
  to brand trust and emerging regulation (e.g., EU AI Act).
- **Brand-safety audit trail.** Knowing which model/data produced an asset supports
  compliance and incident response.
- **Open standard.** C2PA is cross-industry (Adobe, Bria, others), so it's a safe,
  durable choice rather than a proprietary tag.

## Failure modes

- Provenance stripped by downstream tools/platforms that don't preserve metadata.
- Treating the label as sufficient compliance without addressing underlying IP/training.

## Takeaway for our platform

Adopt **C2PA / Content Credentials on every output** (our decision D-9), paired with a
licensed/indemnified generation core (Bria's lesson). For an eBay-scale brand, provenance
is both a trust signal and a regulatory hedge. Note the practical caveat: some channels
strip metadata, so provenance is necessary but not by itself a complete disclosure
strategy.
