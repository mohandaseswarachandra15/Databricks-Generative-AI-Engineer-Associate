# Lecture: Finding Success with Generative AI

## Overview
Most organizations can build a demo quickly. Turning it into a production capability that moves a business number is harder, and it depends mainly on data, platform choices, operating decisions, and security.

## Key Points
- **Data is the advantage:** Frontier models are available to every competitor. Your customers, contracts, catalog, and policies are not.
- **Data-native architecture:** Run the model where the governed data already lives instead of exporting data to a separate AI stack. Exporting adds egress cost, latency, fragmented governance, and compliance risk. Policy is enforced before the query runs.
- **AI Functions:** Apply a model to data with one SQL call or notebook line, for example `ai_classify`, `ai_extract`, `ai_summarize`, `ai_translate`, `ai_mask`, `ai_parse_document`, and the general-purpose `ai_query`.
- **Compound AI systems:** Real applications combine a model with retrieval, tools, classical ML, memory, guardrails, and evaluation. The model is only one component.
- **Databricks AI across five stages:** Access a model (Foundation Model APIs), build (Agent Framework and Agent Bricks), prepare and serve data (AI Search, Delta), deploy (serving endpoints, Databricks Apps, Genie), and govern and monitor (Unity Gateway, MLflow tracing, Unity Catalog).
- **Organizational adoption:** This is mainly an operating-model and behavior change. The lecture stresses urgency, AI literacy for every team, a clear strategy with two or three use cases, budget for experimentation, and reskilling.
- **Foundation-first roadmap:** Six steps in order: strategy and alignment, use-case selection, data foundation, governed build and deploy, operating model, and roles and upskilling.
- **LLM security risks (OWASP Top 10 for LLM Applications):** Prompt injection (LLM01), data leakage (LLM02), data and model poisoning (LLM04), excessive agency (LLM06), system prompt leakage (LLM07), and vector and embedding weaknesses (LLM08).
- **Defense in depth:** Unity Catalog controls access and lineage, Unity Gateway applies guardrails and monitoring to traffic, inference tables provide audit trails, and the Databricks AI Security Framework (DASF) structures the controls.
- **Evaluation:** Use LLM-as-judge scoring with `mlflow.genai.evaluate()` to measure correctness, relevance, groundedness, and safety at scale.

## Takeaway
Success comes from governed data, a platform that keeps data in place, a foundation-first rollout, and continuous evaluation and security controls.
