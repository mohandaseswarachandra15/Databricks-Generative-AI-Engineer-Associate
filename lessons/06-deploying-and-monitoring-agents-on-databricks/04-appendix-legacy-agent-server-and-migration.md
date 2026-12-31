# Lecture: Appendix - Legacy Agent Server and Migration (30 min, optional)

## Overview
Compares the legacy bundle-based agent server with the recommended Agent Bricks CLI path, explains the DAB files, shows how to migrate an existing agent, and lists the CLI command reference.

## Key Points
- **Two paths:**
  - *Legacy:* Databricks CLI, `databricks.yml` and `app.yaml`, Declarative Automation Bundles (DABs), and a server you write (for example, FastAPI).
  - *Agent Bricks (recommended for new agents):* `agentbricks` CLI, `agent.toml`, no bundles, and `DurableAgentServer` on Agent Runtime.
- **Legacy files:**
  - `agent.py` holds the agent logic.
  - `server.py` wraps it in a web server.
  - `databricks.yml` declares resources and permissions.
  - `app.yaml` maps resources to environment variables with `valueFrom`.
- **agent.toml vs. databricks.yml:** `databricks.yml` describes workspace resources, and your code connects to them. `agent.toml` describes managed capabilities (stores, tracing, tools), and the runtime wires them into the agent.
- **Migration with `--existing`:**
  1. `agentbricks init --framework <langgraph|openai> --existing .` creates a migration folder with instructions and skills.
  2. Give the prompt to a coding agent, which converts the project to `agent.toml` and `DurableAgentServer`.
  3. Run `agentbricks doctor .` to check the conversion (static, no Databricks calls).
  4. Remove the migration folder and skills, then run `agentbricks dev` and `agentbricks deploy`.
- **Migration limits:** Only LangGraph and OpenAI Agents SDK are supported. Existing conversation history does not migrate. Bundle-managed jobs and pipelines are not converted.
- **Command reference (examples):** `login`, `init`, `doctor`, `dev`, `deploy`, `deployments` (list, logs, start, stop, delete), `endpoint invoke`, `tools` (list, add, remove), `memory`, `sessions`, and `tracing`.
- **Model Serving:** Still hosts the models that agents call. Logging an agent as an MLflow model for Model Serving is an older pattern for agents.

## Takeaway
New agents should use the Agent Bricks CLI. Legacy DAB-based projects still work and can be migrated with the guided `--existing` flow.
