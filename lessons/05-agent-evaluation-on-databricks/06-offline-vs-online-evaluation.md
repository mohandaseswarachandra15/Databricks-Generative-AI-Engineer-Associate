# Lecture: Offline vs. Online Evaluation Strategies (20 min)

## Overview
Compares offline evaluation with curated datasets before deployment and online evaluation with live traffic after deployment, and explains how the two form a feedback loop.

## Key Points
- **Offline (before deployment):** Curate a dataset, run the agent, score with judges, and gate the release on results. It is controlled and reproducible, and it supports quality gates, A/B comparisons, and hypothesis tests.
- **Online (in production):** Capture real traces, score a sample automatically, collect user feedback, and alert on quality drops. It reflects real traffic but is less controlled.
- **Feedback loop in the Airbnb example:**
  1. A user asks a question.
  2. The app logs a trace.
  3. The user rates the answer (Yes or No, with a comment).
  4. The feedback is saved on the trace.
  5. `search_traces()` finds the bad answers.
  6. The developer fixes the agent and re-runs `evaluate()`.
  7. The fixed version is promoted (for example, as `@champion`) and redeployed.
- **Expert review:** Send sampled traces to a review queue so subject matter experts can answer and add expectations to the evaluation dataset.
- **Unity Catalog governance:** Agents, evaluation datasets, and traces are versioned, access-controlled, and traceable through lineage.
- **Storing traces in UC:** Set the trace location when creating an experiment. Traces then land in managed tables you can query with SQL.

## Takeaway
Use offline evaluation as a release gate and online evaluation to catch real-world failures, then feed those failures back into the evaluation dataset.
