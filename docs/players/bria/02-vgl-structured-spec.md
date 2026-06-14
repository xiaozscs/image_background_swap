# Bria — Component 2: VGL Structured Prompt Spec

## Purpose

Replace fragile prose prompts with a **structured, machine-readable spec** describing the
desired image (lighting, camera, composition, background, objects), so generation is
controllable, reproducible, and diffable.

## Inputs

- A structured spec (e.g., JSON) of scene attributes + the product/input image.

## Outputs

- A generated image matching the spec; changing one field regenerates only what changed.

## How it works (per positioning)

- "Visual Generative Language" (VGL) and related hyper-controllability (Fibo) let users
  declare attributes as structured fields rather than describing them in a sentence. You
  can diff two specs and regenerate selectively.

## Design considerations

- **Reproducibility & diffing.** A spec is versionable and comparable; "change the
  surface to marble, keep everything else" becomes a one-field edit — impossible with
  prose roulette.
- **Validatable.** Structured fields can be validated/constrained (allowed values),
  enabling automated guardrails and brand rules.
- **Authoring curve.** More powerful but less casual than typing a sentence; suits a
  managed prompt bank curated by specialists rather than per-job free text.

## Failure modes

- Over-constrained specs reduce creative variety.
- Spec schema drift across model versions.

## Takeaway for our platform

This directly upgrades our **prompt bank** (decision D-5): each bank entry should be a
**structured spec**, not a sentence — validatable against brand rules, diffable for A/B
testing, and reproducible. This is how we get consistency at scale and is the natural
authoring model for a curated, category-keyed bank.
