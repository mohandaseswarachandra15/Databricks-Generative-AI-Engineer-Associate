# Lecture: Appendix - Core Search Primitives (20 min)

## Overview
Reference material on the search building blocks behind Lakebase retrieval: distance metrics, ANN indexing, query-time tuning, and BM25 ranking. A short section on a research retrieval approach is also included.

## Key Points
- **Distance metrics** (chosen with the operator class when creating a `lakebase_ann` index):
  - *L2 (Euclidean)*, `vector_l2_ops`, the straight-line distance. Use it when absolute distance matters and vectors are not normalized.
  - *Cosine similarity*, `vector_cosine_ops`, the angle between vectors. This is the default for most text embeddings.
  - *Inner product*, `vector_ip_ops`. For unit-normalized vectors it gives the same ranking as cosine and is faster.
- **ANN with IVF:** Vectors are clustered around centroids when the index is built. At query time only the nearest partitions are scanned, trading a little recall for large speedups over exact search.
- **Query-time settings:**
  - `lakebase_ann.probes`: number of partitions scanned. More means better recall and slower queries.
  - `lakebase_ann.epsilon`: number of candidates reranked at full precision.
  - `lakebase_ann.prefilter`: applies cheap non-vector filters before reranking (on or off).
  - The default `auto` works in most cases.
- **BM25 full-text search** (`lakebase_bm25`): scores by term frequency, inverse document frequency, and length normalization. It is more accurate than Postgres `ts_rank` because it uses corpus-wide statistics. Results are returned with Block-Max WAND top-K pushdown, and scores are negative, so sort ascending.
- **Instruct-Retriever-2 (research):** A lightweight fine-tuning recipe with wide search (parallel query paths) and deep search (follow-up steps), followed by a merge and rerank. It is presented as research, not as a Databricks product feature.

## Takeaway
Pick the distance metric that matches your embedding model, use ANN for scale, and tune probes and epsilon to balance recall against speed.
