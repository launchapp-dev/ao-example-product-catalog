# Product Catalog Enrichment — Example Plan

## Overview
An e-commerce product catalog enrichment pipeline that takes raw product data (CSVs, JSON feeds) and produces fully enriched, SEO-optimized, multi-market-ready product listings. Demonstrates batch processing, multi-agent collaboration, rework loops on QA failure, and structured output contracts.

## Agents

| Agent | Model | Role |
|---|---|---|
| **data-ingestor** | claude-haiku-4-5 | Reads raw product files, normalizes data, validates required fields, outputs structured product JSON |
| **seo-writer** | claude-sonnet-4-6 | Generates SEO-optimized product titles, descriptions, and meta tags from product data |
| **attribute-extractor** | claude-haiku-4-5 | Extracts structured attributes (dimensions, materials, colors, care instructions) from descriptions and raw data |
| **image-prompter** | claude-sonnet-4-6 | Creates lifestyle image generation prompts for each product, suitable for AI image tools (Replicate, DALL-E) |
| **translator** | claude-sonnet-4-6 | Translates enriched product content for target markets (ES, FR, DE, JA) with locale-appropriate tone |
| **qa-reviewer** | claude-opus-4-6 | Reviews enriched products for accuracy, completeness, brand consistency, SEO quality; issues pass/rework/fail verdicts |

## Phase Pipeline

### 1. `ingest-products` (agent: data-ingestor)
- Read raw product data from `data/products-raw.csv` or `data/products-raw.json`
- Normalize into canonical product JSON schema
- Validate required fields (name, category, price, raw_description)
- Output: `output/products-normalized.json`

### 2. `generate-seo-content` (agent: seo-writer)
- Read normalized products
- For each product: generate SEO title (60 chars), meta description (155 chars), long description (300-500 words), bullet-point feature list
- Research competitor keywords via web search MCP
- Output: `output/products-seo.json`

### 3. `extract-attributes` (agent: attribute-extractor)
- Read SEO-enriched products
- Extract structured attributes: dimensions, weight, materials, colors, size options, care instructions, compatibility
- Normalize units (metric + imperial)
- Output: `output/products-attributed.json`

### 4. `create-image-prompts` (agent: image-prompter)
- Read attributed products
- Generate 3 lifestyle image prompts per product:
  1. Hero product shot (white background, studio lighting)
  2. Lifestyle/in-use scene
  3. Detail/texture close-up
- Include style guidance, mood, lighting, composition notes
- Output: `output/products-with-images.json`

### 5. `translate-markets` (agent: translator)
- Read fully enriched products
- Translate all text content for configured markets: `es-ES`, `fr-FR`, `de-DE`, `ja-JP`
- Adapt tone and cultural references per locale
- Preserve structured data (prices, dimensions) untranslated
- Output: `output/products-translated.json`

### 6. `qa-review` (agent: qa-reviewer, decision phase)
- Review final enriched + translated products against quality rubric:
  - SEO quality (keyword density, title length, meta description)
  - Attribute completeness (>80% fields populated)
  - Translation accuracy (no untranslated strings, locale-appropriate tone)
  - Image prompt quality (specific, reproducible, brand-aligned)
  - Data consistency (no contradictions between fields)
- Decision contract: `{ verdict: "pass" | "rework" | "fail", reasoning, issues[] }`
- On **rework**: route back to `generate-seo-content` (max 3 attempts)
- On **fail**: halt with detailed failure report
- On **pass**: proceed to finalize

### 7. `finalize-catalog` (agent: data-ingestor)
- Compile final catalog package:
  - `output/catalog-final.json` — complete enriched catalog
  - `output/catalog-summary.md` — human-readable summary with stats
  - `output/image-prompts.json` — extracted image prompts for batch generation
  - Per-market files: `output/catalog-es.json`, `output/catalog-fr.json`, etc.
- Validate JSON schema compliance
- Generate processing stats (products processed, attributes extracted, markets translated)

## Workflow Routing

```
ingest-products → generate-seo-content → extract-attributes → create-image-prompts → translate-markets → qa-review → finalize-catalog
                  ^                                                                                        |
                  |_________________________ rework (max 3) ______________________________________________|
```

- QA rework loops back to `generate-seo-content` because SEO content quality is the most common failure reason, and re-running from there cascades through all enrichment phases
- Max 3 rework attempts before hard fail

## Output Contracts

### Product Schema (products-normalized.json)
```json
{
  "products": [{
    "id": "string",
    "name": "string",
    "category": "string",
    "subcategory": "string",
    "price": { "amount": "number", "currency": "string" },
    "raw_description": "string",
    "sku": "string"
  }]
}
```

### Enriched Product Schema (catalog-final.json)
```json
{
  "products": [{
    "id": "string",
    "name": "string",
    "seo": {
      "title": "string (max 60 chars)",
      "meta_description": "string (max 155 chars)",
      "long_description": "string (300-500 words)",
      "features": ["string"],
      "keywords": ["string"]
    },
    "attributes": {
      "dimensions": { "length": "string", "width": "string", "height": "string" },
      "weight": "string",
      "materials": ["string"],
      "colors": ["string"],
      "sizes": ["string"],
      "care_instructions": ["string"]
    },
    "image_prompts": {
      "hero": "string",
      "lifestyle": "string",
      "detail": "string"
    },
    "translations": {
      "es-ES": { "title": "", "description": "", "features": [] },
      "fr-FR": { "title": "", "description": "", "features": [] },
      "de-DE": { "title": "", "description": "", "features": [] },
      "ja-JP": { "title": "", "description": "", "features": [] }
    },
    "price": { "amount": "number", "currency": "string" },
    "category": "string",
    "sku": "string"
  }],
  "metadata": {
    "generated_at": "ISO date",
    "total_products": "number",
    "markets": ["string"],
    "pipeline_version": "string"
  }
}
```

### QA Decision Contract
```json
{
  "verdict": "pass | rework | fail",
  "reasoning": "string",
  "issues": [
    {
      "product_id": "string",
      "field": "string",
      "severity": "critical | warning | info",
      "description": "string"
    }
  ],
  "scores": {
    "seo_quality": "0-100",
    "attribute_completeness": "0-100",
    "translation_quality": "0-100",
    "image_prompt_quality": "0-100",
    "overall": "0-100"
  }
}
```

## MCP Servers

| Server | Purpose |
|---|---|
| **filesystem** | Read raw product data, write output files |
| **sequential-thinking** | Help QA reviewer reason through complex quality assessments |

## Supporting Files

```
examples/product-catalog/
├── .ao/workflows/
│   ├── agents.yaml
│   ├── phases.yaml
│   ├── workflows.yaml
│   └── mcp-servers.yaml
├── data/
│   └── products-raw.csv          # Sample raw product data (20 products)
├── config/
│   ├── markets.json              # Target markets and locale config
│   ├── seo-guidelines.json       # SEO rules (title length, keyword density)
│   └── quality-rubric.json       # QA scoring rubric and thresholds
├── output/                       # Generated output directory (gitignored)
├── CLAUDE.md                     # Project-specific instructions
└── README.md                     # Setup, usage, and architecture docs
```

## Sample Data Plan
The `products-raw.csv` will contain ~20 products across 4 categories:
- **Electronics**: wireless earbuds, phone case, USB-C hub, desk lamp
- **Home & Kitchen**: chef's knife set, pour-over coffee maker, cutting board, spice rack
- **Apparel**: merino wool sweater, canvas backpack, running shoes, leather belt
- **Beauty & Personal Care**: facial serum, bamboo toothbrush set, beard oil, sunscreen

This gives enough variety to demonstrate attribute extraction across different product types.

## Key AO Features Demonstrated
1. **Multi-agent pipeline** — 6 specialized agents with different models
2. **Phase routing with rework** — QA failure loops back to content generation
3. **Output contracts** — Strict JSON schemas enforced between phases
4. **Batch processing** — Processing 20 products through the full pipeline
5. **Multi-model routing** — Haiku for fast extraction, Sonnet for creative writing, Opus for quality review
6. **Decision contracts** — Structured pass/rework/fail verdicts from QA
