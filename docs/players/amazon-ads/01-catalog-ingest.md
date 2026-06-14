# Amazon Ads — Component 1: Catalog Ingest

## Purpose

Pull a product's canonical image and metadata into the generator, keyed by ASIN, so
the rest of the pipeline has a clean, known starting point.

## Inputs

- ASIN (product identifier).
- Catalog MAIN image (typically white background, product-page compliant).
- Product metadata: title, category, brand, attributes.

## Outputs

- A normalized work item: source image + structured metadata, ready for segmentation.

## How it works (as observed)

- The advertiser selects an existing product they already sell; the tool reads the
  catalog image and metadata directly. No upload step is required because the asset
  already lives in Amazon's catalog.
- Category/metadata is used downstream to bias theme suggestions.

## Design considerations

- **Single source of truth:** ingesting from the existing catalog avoids version drift
  and guarantees the input is the real, sellable product image.
- **Metadata as a control signal:** category and attributes seed prompt/theme defaults,
  reducing the burden on the user to describe the product.
- **Normalization:** images arrive at varying resolutions; normalize to a working
  resolution and color space before segmentation.

## Failure modes

- Poor-quality or non-compliant source image → poor segmentation downstream.
- Missing/incorrect metadata → weaker theme suggestions.

## Takeaway for our platform

For eBay, the analog is **ingesting from the listing catalog** rather than asking
marketers to upload. Treat metadata (category, attributes) as a first-class control
signal that seeds the prompt bank — this is cheaper and more reliable than free-text
description. Maps to our requirement of a managed, category-keyed prompt bank.
