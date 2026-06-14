# Amazon Ads — Component 3: Theme / Prompt Input

## Purpose

Let the advertiser steer the generated background with minimal effort — typically a
theme selection or a short text prompt — rather than a complex prompt-engineering task.

## Inputs

- Product category/metadata (from ingest).
- User selection: a theme/preset or a short free-text prompt.

## Outputs

- A generation directive (theme + optional text) passed to background generation.

## How it works (as observed)

- The tool offers themed presets and accepts short prompts. Category metadata biases
  the suggestions so the user starts from sensible defaults.
- The interaction is deliberately lightweight — aimed at non-expert advertisers.

## Design considerations

- **Low-effort steering.** Presets lower the skill floor; most advertisers are not
  prompt engineers.
- **Guardrails over freedom.** Constraining input to themes/short prompts reduces the
  chance of off-brand or unsafe outputs versus open free-text.
- **Reproducibility gap.** Free text is hard to reproduce or diff — a known weakness
  that Bria's structured-spec approach addresses (see Bria VGL component).

## Failure modes

- Vague prompts → generic, samey backgrounds.
- Off-distribution themes → poor fidelity or unsafe content.

## Takeaway for our platform

Amazon's preset-driven steering validates our **managed, category-keyed prompt bank**
(decision D-5). We go a step further than free text: prefer **structured prompt specs**
(à la Bria VGL) so prompts are validatable, diffable, and reproducible — fixing the
reproducibility gap inherent in Amazon's short-text approach.
