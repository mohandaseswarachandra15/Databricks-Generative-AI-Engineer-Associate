# Lecture: Built-In Judges (10 min)

## Overview
Introduces the spectrum of judge types and the research-validated built-in judges that give a quick quality baseline.

## Key Points
- **Judge spectrum:**
  - *Built-in judges:* research-validated, out of the box.
  - *Guideline judges:* plain-language pass/fail rules.
  - *Custom LLM judges:* your own instructions and output type, via `make_judge()`.
  - *Code-based scorers:* deterministic Python checks via `@scorer`.
  - *Third-party scorers:* metrics from open-source frameworks.
- **Common built-in judges:**
  - *Correctness:* factual accuracy against ground truth (needs `expectations`).
  - *Safety:* free of harmful content (nothing extra needed).
  - *RelevanceToQuery:* directly addresses the query (nothing extra needed).
  - *RetrievalGroundedness:* grounded in retrieved context, not invented (needs RETRIEVER spans).
  - *RetrievalSufficiency:* retrieved context has enough information for the ground-truth answer (needs `expectations` and RETRIEVER spans).
  - *RetrievalRelevance:* retrieved documents are relevant to the query (needs RETRIEVER spans).
- **Usage pattern:** Define the agent function, create the judge (optionally with a `model` such as a Unity Gateway model service), build a dataset with inputs and expectations, then call `mlflow.genai.evaluate()`.

## Takeaway
Start with built-in judges for a baseline, and match each judge to what it needs: ground truth, or traces with retrieval spans.
