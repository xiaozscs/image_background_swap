# Adobe Firefly — Component 2: Creative Surfaces

## Purpose

Provide the human-facing tools where generation actually happens — infinite canvas,
in-context editing, quick-create, and brand-custom models.

## Inputs

- User intent expressed in a creative tool (canvas, fill, template, custom model).

## Outputs

- Generated/edited creative within the user's working surface.

## How it works (per positioning)

- Surfaces include **Firefly Boards** (infinite ideation canvas), **Photoshop Generative
  Fill** (in-context editing), **Express** (quick templated creation), and **Custom
  Models** (brand-trained generation).

## Design considerations

- **Meet users where they work.** Generative power embedded in familiar tools beats a
  standalone generator for adoption.
- **Spectrum of control.** From quick templates (Express) to fine in-context edits
  (Generative Fill) to ideation (Boards) — different effort/control levels for different
  users, echoing Flair's staging and Amazon's presets.
- **Custom models = brand identity.** Brand-trained models parallel Bria's Tailored
  Generation and Flair's templates.

## Failure modes

- Surface sprawl/complexity for casual users.
- Custom-model upkeep as brand evolves.

## Takeaway for our platform

UI specifics are deferred per scope, but the principle stands: provide a **spectrum of
control surfaces** (quick templates → guided staging → fine edits) over the *same* core
pipeline. This matches product-shape option C — start with a guided interactive surface,
keep the heavy lifting in the shared engine behind it.
