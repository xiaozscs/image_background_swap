# Flair.ai — Component 3: Brand Rules & Templates

## Purpose

Encode brand identity (palette, props, layouts, look) as reusable templates and rules so
every generated asset stays on-brand and teams don't restage from scratch.

## Inputs

- Brand kit (colors, fonts, approved props/scenes), saved scene layouts.

## Outputs

- Reusable templates and enforced brand constraints applied during generation.

## How it works (per positioning)

- Users save staged scenes as templates and define brand rules; new products are dropped
  into existing templates to produce consistent, on-brand imagery quickly.

## Design considerations

- **Templates = scale lever for interactive tools.** They turn a one-off staged scene
  into a repeatable asset, narrowing the gap between interactive and batch.
- **Brand consistency.** Rules/templates keep a large catalog visually coherent — key for
  a brand like eBay across many categories.
- **Reuse path to batch.** A library of approved templates is exactly what a batch
  pipeline consumes to mass-generate on-brand assets.

## Failure modes

- Over-reliance on a few templates → visual sameness.
- Rules too rigid → stifle needed variety per category.

## Takeaway for our platform

Templates are the bridge from **interactive to batch** (product-shape option C): marketers
stage and approve scenes interactively; approved layouts become **reusable, category-keyed
templates** that feed batch generation. This makes brand consistency a property of the
template library, complementing the structured prompt bank (decision D-5).
