# Lecture: Production Evaluation and Monitoring (30 min)

## Overview
Covers scorers for production quality checks, multi-turn judges for whole conversations, sampling strategies, the scorer lifecycle, managing scorers, backfilling historical traces, and querying traces in Unity Catalog. Several features are Beta or Experimental.

## Key Points
- **Scorers vs. judges:** A scorer is any evaluation function. A judge is a scorer that uses an LLM.
- **Four scorer types:**
  - *Built-in judges:* Safety, RelevanceToQuery, Correctness, RetrievalRelevance, RetrievalGroundedness, RetrievalSufficiency, ToolCallEfficiency, and ToolCallCorrectness.
  - *Guidelines judges:* plain-English pass/fail rules (`Guidelines`, `ExpectationsGuidelines`).
  - *Custom prompt judges:* `make_judge()` with reserved template variables and custom value types.
  - *Custom function scorers:* `@scorer` with optional aggregations such as mean, min, and max. These run remotely and must be self-contained, with imports inside the function and no class-based scorers.
- **Multi-turn judges (Experimental):** Evaluate whole sessions. Examples include ConversationCompleteness, UserFrustration, ConversationalSafety, and KnowledgeRetention. Sessions are grouped by the `mlflow.trace.session` value, and a conversation is considered complete after a configurable buffer (default 5 minutes).
- **Setup for production monitoring:** Set a monitoring SQL warehouse on the experiment before registering scorers. The job runs as the user who registered the first scorer, who needs CAN USE on the warehouse and CAN EDIT on the experiment. Scorers run on serverless compute.
- **Sampling strategy:** Match the rate to the cost and risk:
  - Safety scorers: 100 percent.
  - Expensive LLM judges: about 5 to 10 percent.
  - Development tuning: 30 to 50 percent.
  - Lightweight custom scorers: varies.
  - The limit is 20 scorers per experiment.
- **Scorer lifecycle:** Created (in code), Registered (`.register()`), Running (`.start()`), Stopped (`.stop()`, can restart), and Deleted (`delete_scorer()`, permanent). Lifecycle methods return new instances, so reassign them (`scorer = scorer.start(...)`).
- **Management:** `list_scorers()` audits active scorers, `get_scorer()` retrieves one by name, and `.update()` changes its sampling rate.
- **Backfill:** `backfill_scorers()` runs registered and started scorers on older traces. With no time range, it covers the last seven days. It returns a job ID for tracking.
- **Unity Catalog traces:** Query them with SQL through a SQL warehouse. Access needs explicit MODIFY and SELECT grants, since ALL_PRIVILEGES is not enough.

## Takeaway
Monitor with a focused set of scorers, sample by risk and cost, treat safety as a 100 percent check, and backfill when you add new scorers.
