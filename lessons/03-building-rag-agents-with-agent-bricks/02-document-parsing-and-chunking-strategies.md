# Lecture: Document Parsing and Chunking Strategies for AI Search (30 min)

## Overview
Covers how raw documents become searchable data: parsing, classifying, extracting fields, chunking, and loading chunks into an AI Search index that stays in sync with its source.

## Key Points
- **Pipeline:** Raw PDF in a UC volume → `ai_parse_document` (text and layout as VARIANT) → `ai_prep_search` (chunking) → optional `ai_classify` and `ai_extract` → enriched chunks sent to AI Search.
- **ai_parse_document:** Uses generative AI models for OCR, layout analysis, figure descriptions, and bounding boxes, and returns structured JSON. The `variant_explode` function is used to unnest the elements.
- **ai_classify:** Labels content from a set of categories you define, for example `invoice`, `receipt`, `contract`, or `report`.
- **ai_extract:** Pulls named fields, for example an invoice ID, date, and total, from parsed text.
- **ai_prep_search:** Splits text into semantic chunks using AI-based boundary detection rather than fixed character counts.
- **Chunking principles:**
  - Chunks must fit the embedding model's context window (for example, 512 tokens). Longer text is silently truncated.
  - A small overlap (about 10 to 20 percent) protects information at boundaries.
  - Small chunks are precise but may lose context. Large chunks keep context but can dilute the signal.
  - "Lost in the middle": models often miss details buried in long contexts.
- **Two columns per chunk:**
  - `chunk_to_embed` is context-enriched text (for example, with title and section) used to compute the vector.
  - `chunk_to_retrieve` is the original text that the LLM reads when answering.
- **Creating an index:** Key parameters are `endpoint_name`, `source_table_name`, `index_name`, `pipeline_type`, `primary_key`, `embedding_source_column`, `embedding_model_endpoint_name` (for example, `databricks-gte-large-en`), and `columns_to_sync`.
- **Change Data Feed (CDF):** Enable it on the chunks table (`delta.enableChangeDataFeed = true`) so only changed rows are re-synced.
- **Sync modes:** TRIGGERED syncs on demand (batch). CONTINUOUS syncs automatically (near real time, more compute).

## Takeaway
Parse, chunk for the embedding model's limits, embed context-rich text, but return the original text to the LLM, and keep the index in sync with CDF.
