# Generative AI Fundamentals

**Status:** Completed
**Learning plan:** AI Engineering Pathway (Databricks)

## Key Concepts
1. Generative AI creates new content (text, images, code, audio, video, synthetic data). It sits inside AI, machine learning, and deep learning. Predictive AI chooses from fixed options, while generative AI produces something new.
2. Your governed data is the advantage, not the model. A data-native architecture keeps the model next to the data. AI Functions (ai_classify, ai_extract, ai_query, and others) run models from SQL.
   
## Summary
Introduction to Generative AI: Generative AI creates new content, unlike predictive AI, which picks labels or numbers. LLMs predict tokens rather than looking up facts. Most teams should adapt models through context engineering and RAG, not by training them.
Finding Success with Generative AI: Your governed data is the real advantage, and the model is a commodity. The lecture covers AI Functions, the OWASP LLM security risks, defense in depth, and a six-step foundation-first adoption roadmap.

## Important Points
  1. LLMs predict the next token and don't look up facts. Without supplied data, they can hallucinate.
  2. Choose a model by weighing privacy, quality (tested on your own data), cost, and latency.
  3. Context engineering is the main way to adapt a model. RAG is the highest-leverage form of it.
  4. Fine-tuning and pre-training are rare. Use them only when changing what the model sees isn't enough.
  5. Policies are enforced before the query runs, not filtered afterward.
  6. Real applications are compound AI systems that combine models, retrieval, tools, memory, guardrails, and evaluation.
  7. Key OWASP LLM risks are prompt injection (LLM01), data leakage (LLM02), poisoning (LLM04), excessive agency (LLM06), system prompt leakage (LLM07), and vector      weaknesses (LLM08).
  8. Use defense in depth: Unity Catalog for assets, Unity Gateway for traffic, and inference tables for audit.
  9. Adopt foundation-first: strategy, use-case selection, data foundation, governed build, operating model, then roles and upskilling.

## Questions / Things to Review
- 

## Hands-on Notes
<!-- Anything you built, ran, or tried. -->
