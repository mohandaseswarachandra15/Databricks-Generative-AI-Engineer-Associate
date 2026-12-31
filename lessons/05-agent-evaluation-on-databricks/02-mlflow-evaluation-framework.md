# Lecture: MLflow's Evaluation Framework (20 min)

## Overview
Introduces the three components of MLflow agent evaluation and the `mlflow.genai.evaluate()` function that runs them, plus how tracing supports evaluation and debugging.

## Key Points
- **Three components:**
  - *Evaluation dataset:* what to test (inputs, expectations, optional outputs).
  - *Scorers:* how to grade (built-in, guideline, custom, or code scorers).
  - *Predict function:* how to call the agent (optional if outputs already exist).
- **`mlflow.genai.evaluate()`:** Calls the agent for each row, traces each call, runs every scorer, and logs the run. It returns a run ID and aggregated metrics, such as `correctness/mean`.
- **Workflow:** Validate the data, generate outputs with `predict_fn` (skipped if outputs exist), trace every call, run the scorers on every row, then aggregate and log results.
- **predict_fn requirements:** Accept input keys as keyword arguments, return a JSON-serializable dictionary, be instrumented with MLflow Tracing, and emit exactly one trace per call.
- **Per-row results:** Stored on each row's trace, retrieved with `mlflow.search_traces(run_id=...)`.
- **Span types:** AGENT (reasoning), CHAT_MODEL (model calls), TOOL (tool calls), RETRIEVER (retrieval), and CHAIN (sequences), plus others such as EMBEDDING and GUARDRAIL.
- **Why tracing matters:** Some judges, such as RetrievalSufficiency, need traces to see what was retrieved. Traces also show whether failures come from retrieval, tool choice, or reasoning.
- **OpenTelemetry compatible:** Traces can be exported to external observability tools.
- **Production:** The same scorers can run on production traces, and Unity Gateway applies permissions and budgets to judge model calls.

## Takeaway
Define the dataset, the scorers, and the agent function, then let `mlflow.genai.evaluate()` run, trace, score, and log everything.
