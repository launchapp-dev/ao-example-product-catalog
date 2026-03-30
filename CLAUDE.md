# Product Catalog Enrichment — Agent Context

## What This Project Does

This is an e-commerce product catalog enrichment pipeline. It takes raw product data (CSV) and transforms
it into fully enriched, SEO-optimized, multi-market-ready product listings through a chain of specialized agents.

## Directory Layout

```
product-catalog/
├── .ao/workflows/          # AO agent and workflow definitions
├── data/
│   └── products-raw.csv   # INPUT: raw product data (edit this to process new products)
├── config/
│   ├── markets.json        # Target market locales and translation rules
│   ├── seo-guidelines.json # SEO rules, brand voice, category overrides
│   └── quality-rubric.json # QA scoring thresholds and weights
├── output/                 # GENERATED: all pipeline outputs land here
│   ├── products-normalized.json    # After ingest-products phase
│   ├── products-seo.json           # After generate-seo-content phase
│   ├── products-attributed.json    # After extract-attributes phase
│   ├── products-with-images.json   # After create-image-prompts phase
│   ├── products-translated.json    # After translate-markets phase
│   ├── catalog-final.json          # FINAL: complete enriched catalog
│   ├── catalog-summary.md          # Human-readable pipeline report
│   ├── image-prompts.json          # Standalone image prompts for batch generation
│   ├── catalog-es.json             # Spain market catalog
│   ├── catalog-fr.json             # France market catalog
│   ├── catalog-de.json             # Germany market catalog
│   └── catalog-ja.json             # Japan market catalog
└── README.md
```

## Pipeline Stages

Each output file is the result of one pipeline phase. If a phase fails, check the corresponding output file
from the previous phase — the next phase reads from it.

| Phase | Reads | Writes | Agent |
|---|---|---|---|
| ingest-products | data/products-raw.csv | output/products-normalized.json | data-ingestor (Haiku) |
| generate-seo-content | products-normalized.json | products-seo.json | seo-writer (Sonnet) |
| extract-attributes | products-seo.json | products-attributed.json | attribute-extractor (Haiku) |
| create-image-prompts | products-attributed.json | products-with-images.json | image-prompter (Sonnet) |
| translate-markets | products-with-images.json | products-translated.json + catalog-*.json | translator (Sonnet) |
| qa-review | products-translated.json | (decision only) | qa-reviewer (Opus) |
| finalize-catalog | products-translated.json | catalog-final.json + catalog-summary.md | data-ingestor (Haiku) |

## Adding New Products

To process new or additional products:
1. Add rows to `data/products-raw.csv` following the existing column format
2. Run the full `enrich-catalog` workflow: `ao workflow run enrich-catalog`
3. Or run `ao daemon start` for fully autonomous processing

## Partial Re-runs

If you only need to refresh part of the pipeline:
- `ao workflow run seo-only` — regenerates SEO, attributes, images, translations (skips ingest)
- `ao workflow run translate-only` — re-runs translation pass only

## Output Schema

The `catalog-final.json` file is the canonical output. It contains:
```json
{
  "metadata": { "generated_at", "pipeline_version", "total_products", "markets", "qa_scores" },
  "products": [
    {
      "id", "sku", "name", "category", "price",
      "seo": { "title", "meta_description", "long_description", "features", "keywords" },
      "attributes": { "dimensions", "weight", "materials", "colors", "sizes", ... },
      "image_prompts": { "hero": {...}, "lifestyle": {...}, "detail": {...} },
      "translations": { "es-ES": {...}, "fr-FR": {...}, "de-DE": {...}, "ja-JP": {...} }
    }
  ]
}
```

## QA Review Logic

The `qa-reviewer` agent scores the catalog and issues a verdict:
- **pass** (score ≥ 85): proceed to finalize
- **rework** (score 70-84): loop back to `generate-seo-content` (max 3 attempts)
- **fail** (score < 70): halt — check `output/products-normalized.json` for data quality issues

## Agents and Models

- `data-ingestor` uses `claude-haiku-4-5` — fast, cost-effective for structured data parsing
- `seo-writer` uses `claude-sonnet-4-6` — high-quality creative copywriting
- `attribute-extractor` uses `claude-haiku-4-5` — fast extraction from structured inputs
- `image-prompter` uses `claude-sonnet-4-6` — creative prompt engineering
- `translator` uses `claude-sonnet-4-6` — nuanced multilingual localization
- `qa-reviewer` uses `claude-opus-4-6` — thorough quality assessment with sequential-thinking
