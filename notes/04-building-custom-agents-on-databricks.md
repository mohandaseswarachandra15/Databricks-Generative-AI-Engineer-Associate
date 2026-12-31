# Building Custom Agents on Databricks

**Status:** Completed
**Learning plan:** AI Engineering Pathway (Databricks)

## Key Concepts
1. An agent reasons, plans, uses tools, and adapts. MCP (Model Context Protocol) is a standard way for agents to discover and call tools. A supervisor agent delegates    work to specialist agents.
2. The OpenAI Agents SDK supports LLM-driven orchestration (the model decides the next step) and code-driven orchestration (your code controls the flow).                 UCFunctionToolkit loads governed Unity Catalog functions as agent tools.
   
## Summary
1. Agents, MCP, and AI Governance: Start with one agent and split into a supervisor setup only when needed. MCP standardizes tool access. Unity Gateway controls          budgets, rate limits, and fallbacks.
2. Building Agents with Popular Frameworks: Covers OpenAI Agents SDK orchestration patterns, turning prototype tools into governed Unity Catalog tools with               UCFunctionToolkit, and MLflow spans for observability.

## Important Points
1. Start with a single agent. Split into multiple agents only when you see tool selection errors, conflicting instructions, or when different teams own different      capabilities.
2. A single agent works well with a modest number of tools (roughly up to 8 to 10).
3. Unity Gateway enforces budgets, rate limits, and fallbacks. Fallback routes a request to a backup model after a 429 or 5xx error.
4. Some MCP paths bypass Unity Gateway, so check which path you use when governance matters.
5. Register prototype tools in Unity Catalog so they are governed and reusable.
6. Code-driven patterns include routing with structured outputs, agent chaining, evaluation loops, and parallel execution.
7. mEach MLflow trace is a tree of spans with types such as TOOL, CHAT_MODEL, and RETRIEVER.
8. The Agent Bricks CLI (in Beta) is the recommended path for new code-first agents.

## Questions / Things to Review
- 

## Hands-on Notes
<!-- Anything you built, ran, or tried. -->
