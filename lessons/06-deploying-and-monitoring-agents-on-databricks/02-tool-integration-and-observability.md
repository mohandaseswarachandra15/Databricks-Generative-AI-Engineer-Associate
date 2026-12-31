# Lecture: Tool Integration and Observability (20 min)

## Overview
Explains how deployed agents discover and call external tools through MCP, how an Agent Bricks project declares those tools, and how MLflow Tracing provides the observability base for monitoring.

## Key Points
- **MCP (Model Context Protocol):** An open protocol that lets AI applications connect to external tools and data through one standard interface, so each integration does not need custom code.
- **Participants:** The host is the AI application. Each client inside it connects to one server. Servers expose tools (functions), resources (read-only data), and prompts (templates). Tools are the most common integration point.
- **Three MCP types on Databricks:**
  - *Databricks-provided* (for example, `system.ai.dbsql`, `system.ai.genie_one_mcp`, `system.ai.github`), hosted by Databricks.
  - *External*: a third-party or self-hosted server you register.
  - *Custom*: your own server on Databricks Apps, connected directly.
- **Protocol flow:** `tools/list` discovers tools at runtime, and `tools/call` runs one. Newer MCP versions are stateless. Databricks MCPs still use the earlier initialize handshake. Tool errors return `isError: true` so the model can retry.
- **Declaring managed MCP tools:** `agentbricks tools add` writes a `[[tools]]` entry to `agent.toml` with `id`, `auth`, and `source`.
  - `auth = user` (default): the tool runs with the requesting user's permissions.
  - `auth = app`: the tool runs with the agent's service principal. Use this for automated callers such as curl or CI jobs, which otherwise fail with `MCP_USER_AUTH_REQUIRED`.
- **Custom MCP servers in code:** Return them from `build_mcp_servers()` in `agent/mcps.py`.
- **Tracing:** `mlflow.openai.autolog()` records model and tool calls automatically. `@mlflow.trace` and `mlflow.start_span()` add custom spans. Each span records inputs, outputs, timing, type, and status.
- **Production tracing settings:** Use the lighter `mlflow-tracing` package, background logging (`MLFLOW_ENABLE_ASYNC_TRACE_LOGGING`), and sampling (`MLFLOW_TRACE_SAMPLING_RATIO`).
- **Unity Catalog trace storage:** Recommended for production. Choose it when creating the experiment (you cannot add it later). Writing traces needs a SQL warehouse, and access is controlled through table permissions.

## Takeaway
Declare tools in configuration, choose user or app authorization deliberately, and trace everything before you try to monitor it.
