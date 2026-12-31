# Lecture: Agent Bricks and Genie (no-code agents and structured data)

## Overview
Introduces Agent Bricks, Databricks' no-code platform for building, optimizing, and governing production agents, and Genie, natural-language access to structured data through Genie Spaces.

## Key Points
- **Agent Bricks:** A unified control plane for production agents over enterprise data. It supports agent types such as Knowledge Assistant, Supervisor Agent, Document Intelligence, Classification, Information Extraction, and Custom Agents (the lecture notes Custom LLM flows as legacy where available).
- **Business context:** Agent Bricks uses schemas, business definitions, and custom semantics to choose the right tables and join data correctly.
- **Open and multi-model:** Access models from OpenAI, Anthropic, Google, and open-source providers, and switch models without re-architecting.
- **Unified governance:** Track agents, MCP servers, models, and tools with clear ownership and permissions.
- **Development cycle:** Define the problem, configure and evaluate on your data, then continuously improve.
- **Playground export:** An agent built in the Playground can be exported to Databricks Apps as a project that uses the OpenAI SDK.
- **Genie Spaces:** A curated natural-language interface to governed data. You define data context and instructions, and Genie answers with SQL-backed results.
- **Genie agent:** A Genie Space used as a specialized worker inside an app or multi-agent system. It can be reached through a managed MCP endpoint or used as a subagent under a supervisor.
- **Choosing:** Use Agent Bricks when you want managed optimization, built-in evaluation, and fast deployment with no agent code. Use code-first frameworks when you need full control over orchestration or custom tools.

## Takeaway
Use Agent Bricks for low-code agents with built-in evaluation, and Genie for natural-language questions over structured data. They can work together in a supervisor setup.
