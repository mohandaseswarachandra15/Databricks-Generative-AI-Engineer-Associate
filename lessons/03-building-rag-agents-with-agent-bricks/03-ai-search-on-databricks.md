# Lecture: AI Search on Databricks (20 min)

## Overview
The theory behind AI Search: embeddings, similarity search, endpoints and indexes, index types, search modes, managed vs. custom RAG, Unity Catalog governance, and vector optimization for Unity Catalog tables.

## Key Points
- **Embeddings:** Text becomes a fixed-length vector (often 1024 numbers). Texts with similar meaning land close together. The same embedding model must be used for indexing and querying.
- **Similarity search:** The query is embedded, compared with stored vectors (for example, by cosine similarity), and the top chunks are returned with scores.
- **Scale:** AI Search uses approximate nearest neighbor (ANN) search with the HNSW algorithm, so lookups stay fast across very large indexes.
- **Endpoints and indexes:** An endpoint serves queries. An index holds vectors and synced columns.
- **Three index types:**
  - *Databricks-managed embeddings (Delta Sync):* you choose a text column and embedding model, and Databricks computes and syncs embeddings.
  - *Self-managed embeddings (Delta Sync):* you precompute embeddings in the source table. You cannot convert this later to managed.
  - *Direct Access:* you write vectors through the API with no automatic sync.
  - A *full-text (BM25) index* is in Beta and runs only on storage-optimized endpoints.
- **Search modes:** Semantic (vector), keyword (BM25), and hybrid (merged with reciprocal rank fusion, RRF).
- **Why CDF matters for RAG:** Without change tracking, you re-embed everything or accept stale data. Insert-only pipelines leave retracted documents in the index, so the agent can cite them. CDF-driven sync processes inserts, updates, and deletes.
- **Managed vs. custom RAG:** Managed RAG (Genie Agents) handles the whole pipeline. Custom RAG (AI SQL functions plus AI Search) gives full control.
- **Governance:** Unity Catalog privileges control the data, and endpoint ACLs control access to the endpoint. System tables provide audit and lineage.
- **AI Search vs. Lakebase Search:** AI Search is a fully managed search service over UC data, suited to search bars, recommendations, and document RAG. Lakebase Search runs inside Postgres and can JOIN operational data in one query.
- **Vector optimization (Beta):** `ENABLE VECTOR OPTIMIZATION` on a vector column lets queries written with `APPROX NEAREST BY` search only the nearest regions. Predictive Optimization builds and refreshes the index. `DESCRIBE INDEX` reports a Staleness Percentage, where 0 means fully indexed.

## Takeaway
AI Search gives managed vector, keyword, and hybrid retrieval with Unity Catalog governance, and it depends on consistent embeddings and synced changes.
