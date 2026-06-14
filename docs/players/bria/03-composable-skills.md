# Bria — Component 3: Composable Skills (API / SDK / MCP)

## Purpose

Expose each capability (background removal, eraser, product shots, brand-tailored
generation) as an independent "skill" that can be called and composed programmatically —
including by AI agents via MCP.

## Inputs

- A capability call (skill name + parameters + image/spec).

## Outputs

- The skill's result, chainable into further skills.

## How it works (per positioning)

- Capabilities are offered as discrete endpoints across API/SDK plus integrations
  (HuggingFace, GitHub, Photoshop/Figma plugins) and **MCP**, so both humans and agents
  can orchestrate them. "Tailored Generation" produces a brand-trained model as a skill.

## Design considerations

- **Composability mirrors Photoroom.** Independent skills chain into pipelines; the same
  structural lesson (decision D-3) from a different vendor.
- **Agent-ready (MCP).** Exposing skills to agents enables automated orchestration —
  relevant to a future batch/agentic pipeline.
- **Brand model as a skill.** "Tailored Generation" packages a brand-trained model as a
  callable unit — clean way to inject brand identity.

## Failure modes

- Too-granular skills increase orchestration complexity.
- Agent orchestration without strong QA gates amplifies errors at scale.

## Takeaway for our platform

Reinforces our **composable-stages** backbone (decision D-3) and our **model-router**
(decision D-8): each stage is a skill behind a stable interface. **MCP/agent-readiness**
is a forward-looking option for batch mode (product-shape B/C) — but only safe when each
skill output passes the Auto-QA gate.
