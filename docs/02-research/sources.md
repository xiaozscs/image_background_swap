# 02 — Sources & Trust Notes

Every claim used in this design store, with a URL and an explicit note on **how much
we trust it**. The point is to prevent marketing numbers and untested hypotheses from
being laundered into "fact." Trust ratings are our own editorial judgment.

Legend: 🟢 primary/credible · 🟡 use with caveats · 🔴 unverified / treat as hypothesis.

---

## Google DeepMind — product recontextualization

- **arXiv 2503.08729** — "Generating Product Recontextualization Images" (per-product
  LoRA + synthetic data augmentation; 8-question binary human rubric; ~17% per-image /
  ~45% per-product pass; metrics↔human correlation ≈ 0.4).
  - URL: https://arxiv.org/abs/2503.08729
  - 🟢 Peer-style research paper from a credible lab. Pass-rate and correlation figures
    are from *their* eval setup — directionally trustworthy, not a guarantee for our data.

## Amazon Ads — Image Generator

- Amazon Ads product/marketing pages claiming **+10.3% ROAS, +40% mobile CTR, 5x
  products** from AI-generated imagery.
  - 🟡 **Self-reported, on-platform marketplace search** (not social). Gains appear to
    be mostly **CTR, not CVR**. Will **not** transfer 1:1 to eBay's social channels.
- SellerMetrics critique of Amazon's image generator.
  - 🟡 Third-party commentary; useful counterbalance to Amazon's own numbers, but it's
    opinion/SEO content, not a controlled study.

## Photoroom

- Photoroom API documentation and product pages (background removal, PhotoFix,
  background generator, AI shadows, reposition, Analyze/Auto-QA, image→video).
  - URL: https://www.photoroom.com/api
  - 🟢 Primary product docs for capability descriptions.
- "3M images/day" and customer list (Amazon, Depop, Decathlon, Back Market); Smartly
  case study **+72% CTR, +18% ROAS**.
  - 🟡 Vendor marketing / customer-supplied case study. Plausible, but self-interested.

## Bria.ai

- Bria product/platform pages (Visual PaaS, Product Shots, Tailored Generation, VGL /
  Fibo controllability, licensed training + indemnification, API/HuggingFace/GitHub,
  MCP, BYOC/on-prem).
  - URL: https://bria.ai
  - 🟢 for *capability and positioning* description. 🟡 for legal-safety claims — the
    indemnification/licensing posture is real and notable, but exact terms are
    contractual and not independently audited here.

## Flair.ai

- Flair product pages (drag-drop 3D scene canvas, brand rules/templates, editing
  tools, real-time collaboration; customers incl. Shein, Bonobos, Samsonite, Amazon).
  - URL: https://flair.ai
  - 🟢 for capability description. 🟡 customer logos are marketing claims.

## Adobe Firefly / GenStudio

- Adobe Firefly + GenStudio pages (multi-model router incl. Adobe/Google/OpenAI/FLUX/
  Runway/Luma; Firefly Boards; Custom Models; GenStudio marketer loop; Firefly Services
  APIs; Content Credentials / C2PA provenance; commercially-safe licensed training).
  - URL: https://www.adobe.com/products/firefly.html
  - 🟢 for capability description. 🟡 "commercially safe" is Adobe's framing.

## Academic — identity / logo preservation

- Product2Img (prompt-free background generation) and WACV'25 work on identity/logo
  preservation; evaluation via CLIP-I / DINO + segmented variants + IoU mask filtering.
  - 🟢 research methods we adopt (metrics as filters). Specific paper URLs to be
    re-collected and pinned here in a follow-up pass.

---

## Claims we explicitly DISTRUST or could not verify

- 🔴 **"AI slop hurts engagement."** We could not find a credible study establishing
  this. Treat it as a **guardrail hypothesis**, not a fact. Do not cite it as evidence.
- 🔴 **Any vendor ROAS/CTR uplift number** as a predictor of *our* results. All are
  self-reported, on different channels/audiences, often measuring CTR rather than
  conversion. Useful as existence proofs, not as forecasts.
- 🟡 **Image-similarity metrics (CLIP-I, DINO)** as a quality verdict. They correlate
  only **~0.4** with human judgment — filters, not judges.

---

## Research method notes

- Search engines (Google/Bing/DuckDuckGo) repeatedly **blocked or geo-routed** generic
  queries (Google needs JS; Bing/DDG returned localized junk or bot challenges).
  **Fetching authoritative product/paper pages directly** was the reliable path and is
  how most sources above were collected.
- Some academic URLs still need to be pinned precisely (flagged 🟢 above with a TODO).
