# Photoroom — Modular Chained API Pipeline

**Family:** A — Composite pipeline (productized)
**Primary source:** Photoroom API docs (see [../../02-research/sources.md](../../02-research/sources.md))

## What it is

A production image API exposing background-swap as a set of **composable stages** that
can be chained in any order, with a **first-class Auto-QA ("Analyze") stage** that
detects defects and auto-fixes them. Reportedly processes ~3M images/day and powers
Amazon, Depop, Decathlon, and Back Market.

## Architecture

```
 Raw upload
   ▼
 [Background Removal] → [PhotoFix relight] → [Background Generator]
   → [AI Shadows] → [Reposition to spec] → [Analyze / Auto-QA → auto-fix]
   → [Image→Video / Composition / Virtual Model / Flat Lay / Ghost Mannequin]
   ▼
 channel-ready assets
```

## Components (designed in this folder)

| # | Component | File |
|---|-----------|------|
| 1 | Background removal | [01-background-removal.md](01-background-removal.md) |
| 2 | PhotoFix relight | [02-photofix-relight.md](02-photofix-relight.md) |
| 3 | Background generator | [03-background-generator.md](03-background-generator.md) |
| 4 | AI shadows | [04-ai-shadows.md](04-ai-shadows.md) |
| 5 | Reposition to spec | [05-reposition.md](05-reposition.md) |
| 6 | Analyze / Auto-QA | [06-analyze-auto-qa.md](06-analyze-auto-qa.md) |
| 7 | Extensions (video / virtual model / etc.) | [07-extensions.md](07-extensions.md) |

## Strengths / weaknesses / lesson

- **Pro:** stages are independently composable; **Auto-QA is a product, not an
  afterthought**; marketplace-spec compliance built in. Smartly case study: +72% CTR,
  +18% ROAS (vendor-reported).
- **Con:** template sameness risk; it's a black-box vendor (build-vs-buy implications).
- **Lesson for us (most important across all players):** model the platform as
  **composable stages + a dedicated Auto-QA gate** (our decision D-3).
