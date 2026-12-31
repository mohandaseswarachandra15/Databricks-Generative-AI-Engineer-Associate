# Building RAG Agents with Agent Bricks

**Status:** Completed
**Learning plan:** AI Engineering Pathway (Databricks)

## Key Concepts
1. RAG pulls relevant data into the prompt at query time. There are three levels of engineering: prompt, context, and harness. Lakebase is Databricks' managed         Postgres.
2. The pipeline runs ai_parse_document, then ai_prep_search for chunking, and optionally ai_classify and ai_extract. Each chunk has two versions: chunk_to_embed       and chunk_to_retrieve.
3. Embeddings place meaning in vector space, and similarity search (for example, cosine similarity) finds the closest chunks. The index uses approximate nearest       neighbor (HNSW) search.
4. Agent Bricks is a no-code platform for building, optimizing, and governing agents. Genie Spaces give natural-language access to governed structured data.
5. Distance metrics (L2, cosine, inner product) and how ANN indexes trade a little accuracy for speed. BM25 ranks documents by term frequency, inverse document        frequency, and length.

## Summary
1. Retrieval Agents and Lakebase Search: RAG fixes knowledge cutoffs, hallucination, and missing private data. Genie Agents are the managed option, and code-first     custom agents give full control. Lakebase Search adds vector, keyword, and hybrid search inside Postgres.
2. Document Parsing and Chunking: Documents move through ai_parse_document, ai_prep_search, and optionally ai_classify and ai_extract. Embed context-rich chunks,      but return the original text to the LLM. Change Data Feed keeps the index in sync.
3. AI Search on Databricks: Embeddings and cosine similarity drive retrieval. The lecture covers index types, search modes, why deletes matter for accuracy, and       vector optimization (Beta).
4. Agent Bricks and Genie: Agent Bricks is a no-code platform for agents. Genie gives natural-language access to governed data, and can work as a subagent under a     supervisor.
5. Appendix: Covers distance metrics (L2, cosine, inner product), ANN tuning (probes, epsilon, prefilter), and BM25 scoring.

## Important Points
1. Keep chunks within the embedding model's limit, since longer text is silently truncated.
2. Use a small overlap (about 10 to 20 percent) so information isn't lost at chunk boundaries.
3. Embed the context-rich text, but give the LLM the original text.
4. Enable Change Data Feed so updates and deletes sync to the index. Choose TRIGGERED for batch syncs or CONTINUOUS for near-real-time syncs.
5. Use the same embedding model for indexing and querying.
6. Choose a Delta Sync index (managed or self-managed embeddings) or Direct Access, depending on your pipeline.
7. Deletes matter. A retracted policy that stays in the index will still be retrieved and cited.
8. AI Search is governed by Unity Catalog privileges and endpoint ACLs.
9. Vector optimization (Beta) speeds up queries that use APPROX NEAREST BY. Watch the Staleness Percentage, where 0 means fully indexed.
10. Agent Bricks offers agent types such as Knowledge Assistant, Supervisor Agent, Document Intelligence, and Custom Agents.

## Questions / Things to Review
- 

## Hands-on Notes
<!-- Anything you built, ran, or tried. -->
