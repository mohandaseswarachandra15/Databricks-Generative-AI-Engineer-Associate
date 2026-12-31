# Lecture: Agents, MCP, and AI Governance on Databricks (20 min)

## Overview
Defines AI agents, explains single and multi-agent designs, shows how Unity Catalog functions serve as governed tools, describes the Model Context Protocol (MCP), and explains how Unity Gateway governs access and spending.

## Key Points
- **What an agent is:** A system that reasons, plans, uses tools, adapts to new information, and learns from experience, instead of waiting for input at every step.
- **Single agent:** Works well with a modest number of tools (a rough guideline is up to about 8 to 10). Failures are easy to reason about as a unit.
- **Multi-agent supervisor pattern:** A supervisor analyzes the request and delegates to worker agents (for example, a data agent, a research agent, or a general agent), then synthesizes the answer. In the OpenAI Agents SDK this is implemented with `handoffs`.
- **When to split into multiple agents:** Start with one agent. Split only when you see tool selection errors, conflicting instructions, or when different teams need to own different capabilities.
- **Options on Databricks:** Genie Agent (managed, no code) or a custom agent built with the Agent Bricks CLI (code-first).
- **MCP:** An open protocol that acts like a standard port for connecting AI applications to tools and data. A host runs clients, each client connects to one server, and servers expose tools, resources, and prompts.
- **MCPs on Databricks:** Unity Catalog objects with three-level names, such as `system.ai.github`. Agents call them through Unity Gateway, which checks EXECUTE permission plus USE CATALOG and USE SCHEMA.
- **Common tool patterns:** Structured retrieval (SQL), unstructured retrieval (RAG), code interpreter, and external connections (for example, Slack).
- **Unity Gateway governance:** Budgets and spend caps, rate limits, usage attribution, and endpoint fallback. If the primary model returns an error (429 or 5xx), the gateway routes the request to a backup.
- **Two MCP access paths:** Unity Gateway MCPs (`system.ai.*`) are governed and traced. Workspace MCP endpoints bypass Unity Gateway and rely only on resource permissions.

## Takeaway
Start with one agent and governed UC tools. Use Unity Gateway to control access, cost, and fallbacks, and be aware that some MCP paths bypass the gateway.
