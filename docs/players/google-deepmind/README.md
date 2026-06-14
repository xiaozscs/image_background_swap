# Google DeepMind — Product Recontextualization

**Family:** B — Generative recontextualization (product regenerated via fine-tune/control)
**Primary source:** arXiv 2503.08729 (see [../../02-research/sources.md](../../02-research/sources.md))

## What it is

A research pipeline that, from only a few images of a single product, fine-tunes a
generator (per product) so it can render that product in **new contexts, lighting, and
viewpoints** — true recontextualization, not flat compositing. The headline insight is
that you make this work through **synthetic data augmentation + aggressive filtering +
overgenerate-and-rank**, judged by a strict human rubric.

## Architecture

```
 Few input images of one product
        ▼
 [Synthetic data augmentation]  novel views, new contexts, negatives, VLM captions
        ▼
 [Training-data filtering]      CLIP-I/T + Seg-CLIP + mask IoU cutoff
        ▼
 [LoRA fine-tune]               rank↔steps = fidelity↔diversity dial
        ▼
 [Generate w/ prompt bank]      cached, category-keyed
        ▼
 [Post-rank scoring]            CLIP-I/T, DINO, Seg → top-N
        ▼
 [Human eval rubric]            8 yes/no Qs → ~17%/img, ~45%/product pass
```

## Components (designed in this folder)

| # | Component | File |
|---|-----------|------|
| 1 | Synthetic data augmentation | [01-synthetic-data-augmentation.md](01-synthetic-data-augmentation.md) |
| 2 | Training-data filtering | [02-training-data-filtering.md](02-training-data-filtering.md) |
| 3 | LoRA fine-tune | [03-lora-finetune.md](03-lora-finetune.md) |
| 4 | Prompt-bank generation | [04-prompt-bank-generation.md](04-prompt-bank-generation.md) |
| 5 | Post-rank scoring | [05-post-rank-scoring.md](05-post-rank-scoring.md) |
| 6 | Human evaluation rubric | [06-human-eval-rubric.md](06-human-eval-rubric.md) |

## Strengths / weaknesses / lesson

- **Pro:** true relighting, occlusion, and novel viewpoints — the fidelity ceiling
  Family A can't reach.
- **Con:** low yield (~17% per image), per-SKU training cost, and a fidelity↔diversity
  tradeoff that must be tuned.
- **Lesson for us:** quality at the frontier comes from **overgenerate → rank → filter**,
  a cached prompt bank, and synthetic negatives — and metrics only filter; **humans
  decide** (metrics correlate ~0.4 with human judgment).
