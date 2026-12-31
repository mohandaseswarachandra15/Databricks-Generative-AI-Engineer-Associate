# Lecture: The Challenge of Evaluating AI Agents (15 min)

## Overview
Explains why traditional deterministic testing fails for AI agents and why evaluation has to be a continuous process.

## Key Points
- **Deterministic testing:** Same input, same expected output. Tests assert exact values.
- **Why agents break this:**
  - Output varies with temperature and sampling.
  - Agents make tool and reasoning decisions that no one scripted.
  - Responses depend on retrieval, history, and external data.
  - Quality is judged, not asserted.
  - Edge cases are open-ended.
- **Evaluation dimensions:** Multi-step reasoning (intermediate steps, not only the final answer), tool calling accuracy (right tool, right parameters, correct interpretation), retrieval quality (relevant documents, correct synthesis), safety and alignment, and real-world variability.
- **Continuous cycle:** Development (frequent evaluation to catch regressions), pre-deployment (quality bar), production (monitor live traffic), and dataset evolution (new failures become test cases).
- **Dataset design:** Include representative queries, edge cases (ambiguous, out-of-scope, adversarial), and diversity of length, complexity, and user type. Use expected answers for objective questions and guidelines for style or policy.
- **Operational setup:** Track runs with MLflow experiments, govern datasets and traces with Unity Catalog, and log production traces and user feedback.

## Takeaway
Judge agents on quality dimensions with representative datasets, and keep evaluating after launch.
