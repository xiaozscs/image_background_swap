# Image Background Swap — Design Store

> **Status:** Design substantially complete. **All scoping decisions are resolved**
> (D-0…D-13): phased interactive-first, **build in-house**, material/geometry catalog
> tiering, **paid social first**, **100k+ SKU** scale. The
> [architecture](docs/04-architecture.md) reflects these. See the
> [decision log](docs/03-decisions/decision-log.md) for rationale and residual risks.

## What this repo is

This repository is a **design store**, not application code. Its purpose is to capture
the goal, requirements, market research, and architectural reasoning for a GenAI
platform that swaps the backgrounds of eBay product-listing images (typically plain
white-background "studio" shots) for lifestyle / contextual scenes, so eBay's
**performance marketing team** can use them on social and other marketing channels.

Everything here is written to preserve the *why* behind each choice — including the
caveats and unverified claims surfaced during research — so future readers do not
mistake marketing numbers or untested hypotheses for established fact.

## How to navigate

| File | What's inside |
|------|---------------|
| [`docs/00-goal-and-scope.md`](docs/00-goal-and-scope.md) | Problem statement, audience, success criteria, non-goals |
| [`docs/01-requirements.md`](docs/01-requirements.md) | Functional + non-functional requirements, constraints, out-of-scope |
| [`docs/02-research/market-landscape.md`](docs/02-research/market-landscape.md) | Architecture diagrams for each industry player + cross-player synthesis |
| [`docs/02-research/sources.md`](docs/02-research/sources.md) | Every citation with a trust note (what we believe vs. distrust) |
| [`docs/03-decisions/decision-log.md`](docs/03-decisions/decision-log.md) | ADR-style log of decisions made + open questions |
| [`docs/04-architecture.md`](docs/04-architecture.md) | Proposed system architecture (**drafted** — core engine + phased interactive→batch) |
| [`docs/players/`](docs/players/README.md) | Per-player, per-component design breakdowns (6 players, 33 component files) |

## Reading order for newcomers

1. Start with **00-goal-and-scope** to understand the problem.
2. Read **01-requirements** for what the system must do.
3. Skim **02-research/market-landscape** to see how the industry solves this.
4. Check **03-decisions/decision-log** for what we've decided and what's still open.
5. **04-architecture** is the destination — now drafted, built from the per-player
   component designs in **docs/players/**.
