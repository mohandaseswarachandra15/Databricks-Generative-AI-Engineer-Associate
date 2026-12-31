# Lecture: Building Agents with Popular Frameworks on Databricks (20 min)

## Overview
Surveys agent frameworks, with a focus on the OpenAI Agents SDK: orchestration patterns, prototyping tools, loading governed Unity Catalog tools, multi-agent design, other frameworks, MLflow tracing, and the two Agent Bricks starting points.

## Key Points
- **LLM-driven orchestration:** The model decides the next step. The agent uses tools, and handoffs delegate work to specialist sub-agents.
- **Code-driven orchestration:** Your code controls the flow, which gives predictability over speed and cost. Patterns include structured outputs for routing, agent chaining (research, outline, draft, critique, revise), evaluation loops, and parallel execution.
- **Prototyping tools:** `@function_tool` (OpenAI Agents SDK), `@tool` (LangChain), and plain typed functions (DSPy). The framework reads each function's name, type hints, and docstring to build the tool schema, so clear docstrings matter.
- **Prototype to governed tool:** Prototype locally, register the logic as a Unity Catalog function, then load it with `UCFunctionToolkit`. Python agents should use this toolkit rather than the older MCP path.
- **Managed MCP servers:** Useful for MCP-native clients (for example, coding assistants) and for services that are only offered over MCP.
- **Multi-agent concepts:** Supervisor agents, handoffs, and worker specialization.
- **Other frameworks:** LangChain, LangGraph, and DSPy. DSPy's strength is optimizing prompts and modules rather than defining tools. Deployment requires wrapping the agent with the MLflow `ResponsesAgent` interface.
- **MLflow tracing:** Agents produce a tree of spans, with a root span and child spans of types such as TOOL, CHAT_MODEL, and RETRIEVER. Traces can be stored in Unity Catalog tables.
- **Agent Bricks CLI (Beta):** `agentbricks init`, `agentbricks dev`, and `agentbricks deploy` form the recommended path for new code-first agents. Genie Agents remain the no-code option.

## Takeaway
Prototype tools freely, but register them in Unity Catalog and load them with UCFunctionToolkit. Use MLflow spans to see what each step did.
