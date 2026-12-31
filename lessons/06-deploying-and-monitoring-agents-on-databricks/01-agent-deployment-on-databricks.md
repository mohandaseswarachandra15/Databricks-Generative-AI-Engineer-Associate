# Lecture: Agent Deployment on Databricks (20 min)

## Overview
Covers moving an agent from prototype to production: the four lifecycle stages, Agent Bricks and Agent Runtime, the Agent Bricks CLI workflow, `agent.toml`, and Unity Gateway model access.

## Key Points
- **Four lifecycle stages:** Deploy (Agent Bricks), observe (MLflow tracing), evaluate (scorers on traces), and monitor (backfill and SQL queries on history). The stages are incremental, not strictly sequential.
- **Agent Bricks and Agent Runtime:** Runs your agent server (`DurableAgentServer`) on Databricks Apps. Provides managed compute, a service principal per agent, a unique URL, and an app page for status and logs.
- **What you write vs. what the CLI manages:** You write the model choice, prompts, and custom tools. The CLI wires up model access, sessions and memory, managed tools, tracing, and deployment.
- **Agent Bricks CLI (Beta):**
  - `agentbricks init` scaffolds a project from a LangGraph or OpenAI Agents SDK template.
  - `agentbricks dev` runs it locally with a chat UI at localhost:8000.
  - `agentbricks deploy` provisions the declared resources and deploys to Agent Runtime.
- **agent.toml:** The source of truth for managed resources (memory and session stores, the tracing experiment, and tools). CLI commands edit it, and `deploy` creates missing resources and grants the service principal access.
- **Unity Gateway model access:** The agent names a model service, and calls go through the gateway for guardrails, rate limits, usage tracking, and traffic splitting, without changing agent code.
- **Legacy paths:** Bundle-based legacy agent servers (databricks.yml and app.yaml), and Model Serving for agents logged as MLflow models. Both still work.

## Takeaway
Scaffold, test locally, then deploy with the CLI. Declare resources in agent.toml and route model calls through Unity Gateway.
