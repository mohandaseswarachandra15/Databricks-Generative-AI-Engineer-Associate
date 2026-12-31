# Lecture: Retrieval Agents and Lakebase Search on Databricks (30 min)

## Overview
Explains why retrieval agents are needed, how the prompt, context, and harness engineering levels differ, which managed and custom retrieval options Databricks offers, and how Lakebase Search adds search inside an operational Postgres database.

## Key Points
- **Why retrieval:** LLMs have knowledge cutoffs, can hallucinate, and lack private data. RAG injects relevant external data into the prompt at query time.
- **Four-stage RAG pipeline:** Indexing (ingest, parse, chunk, embed, index), retrieval (route and search), generation (grounded, cited answer), and a feedback loop (traces and human feedback).
- **Three levels of engineering:**
  - *Prompt engineering* manages instructions and examples.
  - *Context engineering* manages everything the model sees: retrieval, memory, tools, and governance.
  - *Harness engineering* adds the runtime around the model: sandboxes, storage, feedback loops, guardrails, and observability.
- **Genie Agent (managed, recommended):** Attach a Unity Catalog volume of documents and governed tables, add instructions and sample questions, and Databricks handles parsing, chunking, indexing, and search with no pipeline code.
- **Custom agent (code-first):** Built with the Agent Bricks CLI (in Beta). Gives essentially unlimited control, but takes hours to days.
- **Declarative vs. code-first:** Declarative setup takes minutes and is optimized automatically. Code-first offers full control and manual tuning. The two can work together, since a custom agent can call a Genie Agent as a tool.
- **Knowledge source types:** UC volume files, an AI Search index, or a UC table with a content column (for example, documents from SharePoint or Confluence connectors).
- **Unity Ontology:** A shared, governed business context layer that agents can use. The lecture notes that it is outside this course's scope.
- **Lakebase:** Databricks' managed Postgres, with separated storage and compute.
- **Lakebase Search (GA):** Combines `lakebase_vector` (approximate nearest neighbor), `lakebase_text` (BM25 keyword search), and hybrid search (reciprocal rank fusion). Vector search matches meaning, keyword search matches exact terms, and hybrid search merges both.

## Takeaway
Use Genie Agents for quick, high-quality document and data Q&A, and code-first agents for novel or complex workflows. Lakebase Search is useful when your data already lives in an operational database.
