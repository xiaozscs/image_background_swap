# Bria — Enterprise Visual PaaS

**Family:** B — Generative recontextualization, positioned as "controllable + commercially safe"
**Primary source:** Bria product pages (see [../../02-research/sources.md](../../02-research/sources.md))

## What it is

An enterprise "Visual Platform-as-a-Service" for generative imagery whose differentiators
are **legal safety** (models trained on licensed data with IP indemnification),
**structured controllability** (a "Visual Generative Language" spec instead of prose
prompts), **composable skills** exposed via API/SDK/MCP, and **flexible deployment**
(cloud, BYOC, on-prem/air-gapped).

## Architecture

```
 [Licensed training] (Getty/Alamy/Envato) → IP indemnification, C2PA
        │ models
        ▼
 Input + JSON spec → [VGL structured spec] (lighting, camera, comp, bg, objects)
        ▼
 [Composable skills] (Product Shots, Eraser, Tailored Generation) via API/SDK/MCP/plugins
        ▼
 [Deployment] Bria Cloud / BYOC / on-prem / air-gapped
        ▼
 [CI/CD validation] programmatic checks
```

## Components (designed in this folder)

| # | Component | File |
|---|-----------|------|
| 1 | Licensed training & indemnification | [01-licensed-training-indemnification.md](01-licensed-training-indemnification.md) |
| 2 | VGL structured prompt spec | [02-vgl-structured-spec.md](02-vgl-structured-spec.md) |
| 3 | Composable skills (API/SDK/MCP) | [03-composable-skills.md](03-composable-skills.md) |
| 4 | Flexible deployment (BYOC / on-prem) | [04-deployment.md](04-deployment.md) |
| 5 | CI/CD programmatic validation | [05-cicd-validation.md](05-cicd-validation.md) |

## Strengths / weaknesses / lesson

- **Pro:** structured/repeatable prompting (VGL), legal indemnification, data
  sovereignty, agent-ready (MCP).
- **Con:** structured control has a steeper authoring curve; enterprise-heavy.
- **Lesson for us:** **structured prompt specs beat prose** (validatable, diffable,
  reproducible); legal/provenance is a first-class concern; expose capabilities as
  composable skills.
