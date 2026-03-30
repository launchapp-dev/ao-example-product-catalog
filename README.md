# Product Catalog Enrichment

Autonomous e-commerce catalog pipeline — ingest raw product data, generate SEO copy, extract attributes, create image prompts, translate for 4 markets, and QA review before publishing.

## Workflow Diagram

```
data/products-raw.csv
         │
         ▼
┌─────────────────────┐
│   ingest-products   │  data-ingestor (Haiku)
│  normalize + validate│
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ generate-seo-content│  seo-writer (Sonnet)
│ title, desc, keywords│
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  extract-attributes │  attribute-extractor (Haiku)
│ dims, materials, etc│
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  create-image-prompts│  image-prompter (Sonnet)
│  hero/lifestyle/detail│
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  translate-markets  │  translator (Sonnet)
│  es/fr/de/ja        │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│     qa-review       │  qa-reviewer (Opus)
│  score + verdict    │
└─────────┬───────────┘
          │
    ┌─────┴──────┐
    │            │
  pass         rework ──────────────────────────────────────┐
    │            │                                           │
    │           fail          (max 3 attempts)               │
    │            │                                    back to generate-seo-content
    ▼            ▼
┌─────────────────────┐
│  finalize-catalog   │  data-ingestor (Haiku)
│  catalog-final.json │
└─────────────────────┘
         │
         ▼
  output/
  ├── catalog-final.json
  ├── catalog-summary.md
  ├── image-prompts.json
  ├── catalog-es.json
  ├── catalog-fr.json
  ├── catalog-de.json
  └── catalog-ja.json
```

## Quick Start

```bash
cd examples/product-catalog
ao daemon start

# Monitor progress
ao daemon stream --pretty

# Or run the workflow directly
ao workflow run enrich-catalog

# Check outputs
cat output/catalog-summary.md
```

## Agents

| Agent | Model | Role |
|---|---|---|
| **data-ingestor** | claude-haiku-4-5 | Reads raw CSV, normalizes to canonical JSON, validates required fields |
| **seo-writer** | claude-sonnet-4-6 | Generates SEO titles (60 chars), meta descriptions (155 chars), long descriptions (300-500 words), keyword lists |
| **attribute-extractor** | claude-haiku-4-5 | Extracts dimensions, materials, colors, care instructions, certifications, compatibility |
| **image-prompter** | claude-sonnet-4-6 | Creates 3 image prompts per product: hero shot, lifestyle scene, detail close-up |
| **translator** | claude-sonnet-4-6 | Localizes content for es-ES, fr-FR, de-DE, ja-JP with cultural adaptation |
| **qa-reviewer** | claude-opus-4-6 | Scores catalog on 4 dimensions; issues pass/rework/fail verdict with specific issues |

## AO Features Demonstrated

| Feature | Where |
|---|---|
| **Multi-agent pipeline** | 6 specialized agents, each with a distinct model and role |
| **Multi-model routing** | Haiku for fast extraction, Sonnet for creative content, Opus for QA |
| **Phase routing with rework** | QA failure loops back to `generate-seo-content` (max 3 attempts) |
| **Output contracts** | Strict JSON schemas flow between phases; each phase reads the previous output |
| **Decision contracts** | `qa-review` emits structured `{ verdict, reasoning, issues[], scores }` |
| **Batch processing** | 20 products processed through full pipeline in single run |
| **Command + agent phase mixing** | Pipeline uses agent phases; easily extended with command phases for scripts |

## Partial Workflows

```bash
# Refresh only SEO content (already have normalized data)
ao workflow run seo-only

# Re-run translations only (e.g., adding a new market)
ao workflow run translate-only
```

## Requirements

**No API keys required** — all agents use Claude via the AO daemon.

**MCP Servers used:**
- `@modelcontextprotocol/server-filesystem` — read/write product data files
- `@modelcontextprotocol/server-sequential-thinking` — structured reasoning for QA review

**Optional (for production use):**
- Replicate or DALL-E API key — to submit `output/image-prompts.json` for actual image generation
- Shopify/WooCommerce API — to push `catalog-final.json` directly to your storefront

## Input Format

Edit `data/products-raw.csv` to add your own products. Required columns:

| Column | Required | Notes |
|---|---|---|
| `id` | No | Auto-generated if missing |
| `sku` | No | Auto-generated if missing |
| `name` | **Yes** | Product display name |
| `category` | **Yes** | Top-level category |
| `subcategory` | No | Sub-category |
| `price` | **Yes** | Numeric, USD |
| `currency` | No | Default: USD |
| `brand` | No | Brand name |
| `raw_description` | Recommended | Source text for SEO + attributes |

## Output Structure

```
output/
├── products-normalized.json    # Post-ingestion canonical data
├── products-seo.json           # + SEO content added
├── products-attributed.json    # + structured attributes added
├── products-with-images.json   # + image prompts added
├── products-translated.json    # + all translations added
├── catalog-final.json          # Complete enriched catalog (FINAL)
├── catalog-summary.md          # Human-readable pipeline report
├── image-prompts.json          # Standalone prompts for image generation APIs
├── catalog-es.json             # Spain (es-ES) market catalog
├── catalog-fr.json             # France (fr-FR) market catalog
├── catalog-de.json             # Germany (de-DE) market catalog
└── catalog-ja.json             # Japan (ja-JP) market catalog
```

## QA Scoring

The `qa-reviewer` agent scores the catalog on 4 weighted dimensions:

| Dimension | Weight | What's Checked |
|---|---|---|
| SEO Quality | 30% | Title length, meta description, keyword density, bullet count |
| Attribute Completeness | 25% | Required + recommended fields per product category |
| Translation Quality | 25% | All 4 markets present, no untranslated strings, length ratios |
| Image Prompt Quality | 20% | All 3 types, min word count, negative prompts, specificity |

- **Score ≥ 85**: Pass — catalog finalized
- **Score 70-84**: Rework — loops back to SEO generation (max 3 attempts)
- **Score < 70**: Fail — re-examine input data quality
