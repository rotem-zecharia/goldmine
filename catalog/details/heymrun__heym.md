# heymrun/heym

Build agentic systems. Run them with confidence. Orchestrate agents, automate business processes, inspect every execution, and keep humans in control. Deploy Heym on your own infrastructure(k8s - dock

## features

The workflow definition connects the build experience to execution. The runtime uses that definition to coordinate nodes and tools, while execution state feeds the interfaces people use to inspect, review, and consume the results.

| Part of the system | How it fits |
|--------------------|-------------|
| **Build and inspect** | The canvas, AI Assistant, templates, and Expression DSL create and edit workflow definitions. The same canvas can attach to an active execution for inspection. |
| **Orchestrate and execute** | The executor coordinates agents, deterministic nodes, sub-workflows, parallel branches, retries, and review checkpoints. |
| **Connect tools and data** | Nodes and agent tools reach models, HTTP APIs, MCP servers, internal knowledge, persistent memory, databases, queues, and files. |
| **Operate and improve** | History, traces, costs, analytics, alerts, logs, and OpenTelemetry reveal runtime behavior. Evals support prompt and model iteration; access controls and human review shape how systems run. |
| **Serve people and applications** | REST and SSE endpoints, MCP tools, Portal conversations, Board jobs, and workflow-backed dashboards provide ways to invoke systems and use their results. |

<div align="center">

![Heym Banner](./docs/screenshots/heym-banner-standalone.webp)

</div>

---

## ✨ Key Capabilities

## tools

- **Visual and AI-assisted authoring.** Build and inspect workflow graphs on the canvas, generate or revise them through the AI Assistant using text or voice, and reuse templates.
- **Agents and deterministic logic.** Combine LLM and Agent nodes with conditions, switches, loops, merges, data transformations, and sub-workflow calls. Use expressions in supported node fields.
- **Multi-agent orchestration.** Give an orchestrator named sub-agents and sub-workflows to call. Independent sub-agent calls can execute concurrently.
- **Knowledge and persistent memory.** Retrieve documents through RAG using Qdrant or PostgreSQL with pgvector. Enable per-agent knowledge graphs to retain facts across runs, with configurable sharing between agents.
- **Tools and integrations.** Connect communication services, developer tools, productivity apps, databases, queues, and storage through built-in nodes, HTTP APIs, and MCP. Use MCP Call nodes for deterministic tool invocation.
- **Skills and custom behavior.** Attach reusable `SKILL.md` instructions and optional Python tools to agents, create or revise skills with AI, install plugins, or implement custom nodes with typed configuration and execution handlers.

### Run: Execute and Coordinate Work

- **Parallel execution and recovery.** Run independent nodes concurrently, synchronize branches with Merge, and configure retries, backoff, error paths, and model fallback.
- **Schedules and triggers.** Start workflows through cron, webhooks, messaging integrations, inbox events, WebSocket messages, and Heym platform events.
- **Browser and coding agents.** Automate browser tasks with Playwright and AI-assisted selector recovery. Run Codex or OpenCode Go against a repository as workflow steps, with diff and pull-request outputs.
- **Agentic Kanban Board.** Cards are persistent agentic jobs. Moving a card into a column runs its ordered workflow chain with card content, comments, history, and previous outputs, then writes results back to the card.
- **Load distribution.** Share eligible background runs across Heym instances through PostgreSQL, with execution weights configured in **Settings → Instances**.

### Observe: Understand Execution and Cost

- **History and live execution.** Open a production run from History or a Board card, inspect its saved state, and follow live node progress, Debug logs, and final output.
- **Traces and model costs.** Inspect model requests, responses, tool calls, input/output tokens, latency, and errors. Calculate USD costs with maintained model pricing and custom overrides, and explore historical spending by model and time range.
- **Analytics, logs, and alerts.** Track execution volume, success rates, and duration; review logs; set alerts for errors, duration, token or USD spend, and run count. Export workflow, node, and Agent tool spans through OpenTelemetry.

### Evaluate & Control: Improve Behavior and Keep Humans Involved

- **Evals and analysis.** Run repeatable prompt evaluations across models, compare expected and actual outputs, and review historical results. The Workflow Analyzer uses execution context to create a shared, editable Markdown report on purpose, step behavior, and improvement areas.
- **Human review.** Agent checkpoints pause execution for acceptance, edits, or refusal, then continue from a saved execution snapshot. A review branch can notify people through existing integrations.
- **Security and access.** Configure input guardrails, encrypted credentials, team sharing, execution tokens, and workflow authentication. Sign in with JWT authentication or OIDC SSO through providers such as Keycloak, Okta, Entra ID, Auth0, and Google.

### Expose: Put Systems to Work

- **REST, SSE, and MCP.** Invoke workflows from applications, stream execution events, or publish workflows as tools for MCP clients.
- **Portal and Chat.** Publish workflow-backed chat interfaces with streaming, uploads, and conversation history. Use the Chat tab to call workflows and work wit

## installation

Prefer to watch it first? **[Set Up Heym Locally in Under 2 Minutes](https://www.youtube.com/watch?v=P6YvlupUboU)** walks the whole path: clone the repository, start PostgreSQL and create your account on a local instance.

```bash
git clone https://github.com/heymrun/heym.git
cd heym
./run.sh

# OR: with .env file (run.sh auto-generates SECRET_KEY and ENCRYPTION_KEY)
git clone https://github.com/heymrun/heym.git
cd heym
cp .env.example .env
./run.sh
```

Open **http://localhost:4017** to create your account and start building. `run.sh` starts PostgreSQL, the backend, and the frontend, and generates `SECRET_KEY` and `ENCRYPTION_KEY` when needed.

**Prerequisites:** [Bun](https://bun.sh/), [Python 3.11+](https://python.org/), [UV](https://github.com/astral-sh/uv), and [Docker](https://docker.com/). For containers, use the [deployment options below](#deployment). See [ENVIRONMENT-VARIABLES.md](ENVIRONMENT-VARIABLES.md) for every setting and its default.

---

<a id="deployment"></a>

## Deployment

Heym runs on your infrastructure with **PostgreSQL as its core database**. The standard Compose setup includes PostgreSQL, the backend, and the frontend, with local volumes for persistent files. RabbitMQ and Redis are integrations you connect when a workflow needs them. RAG can use the built-in PostgreSQL/pgvector backend or an external Qdrant server; S3 is available through its integration node.

### Docker Compose

Use Docker Compose and Python 3 for production deployment:

```bash
cp .env.example .env
./deploy.sh              # Build and deploy (auto-generates keys if empty)
./deploy.sh --down       # Stop services
./deploy.sh --logs       # View logs
./deploy.sh --restart    # Restart services
```

> Register your admin account first, then set `ALLOW_REGISTER=false` in `.env` and restart to close registration in production.

### Prebuilt Docker Image

The release image bundles the frontend and backend. The examples below connect it to an existing PostgreSQL database on the host; set `DATABASE_URL` to your database address and credentials. On Linux, add `--add-host=host.docker.internal:host-gateway` when using that hostname.

<details>
<summary><b>Docker commands with persistent files, plugins, and coding-agent workspaces</b></summary>

```bash
# Docker with .env file
git clone https://github.com/heymrun/heym.git
cd heym
cp .env.example .env
# Generate required keys and write them into the placeholder lines copied from
# .env.example (replace in place: appending with >> would create duplicate entries):
SECRET_KEY=$(python3 -c "import secrets; print(secrets.token_urlsafe(32))")
ENCRYPTION_KEY=$(python3 -c "import secrets; print(secrets.token_hex(32))")
sed -i.bak "s|^SECRET_KEY=.*|SECRET_KEY=${SECRET_KEY}|; s|^ENCRYPTION_KEY=.*|ENCRYPTION_KEY=${ENCRYPTION_KEY}|" .env && rm -f .env.bak
docker run --env-file .env \
  -e DATABASE_URL=postgresql+asyncpg://postgres:postgres@host.docker.internal:6543/heym \
  -p 4017:4017 \
  --shm-size 2g \
  -e FILE_STORAGE_DIR=/app/data/files \
  -e HEYM_PLUGINS_DIR=/app/data/plugins \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$(pwd)/data/files:/app/data/files" \
  -v "$(pwd)/data/plugins:/app/data/plugins" \
  -v heym-codex-workspaces:/app/data/codex-workspaces \
  -v heym-opencode-workspaces:/app/data/opencode-workspaces \
  ghcr.io/heymrun/heym:latest

# OR: minimal, no .env file
docker run \
  -e ENCRYPTION_KEY=$(python3 -c "import secrets; print(secrets.token_hex(32))") \
  -e SECRET_KEY=$(python3 -c "import secrets; print(secrets.token_hex(32))") \
  -e DATABASE_URL=postgresql+asyncpg://postgres:postgres@host.docker.internal:6543/heym \
  -e FILE_STORAGE_DIR=/app/data/files \
  -e HEYM_PLUGINS_DIR=/app/data/plugins \
  -p 4017:4017 \
  --shm-size 2g \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$(pwd)/data/files:/app/data/files" \
  -v "$(pwd)/data/plugins:/app/data/plugins" \
  -v heym-codex-workspaces:/app/data/codex-workspaces \
  -v heym-opencode-workspaces:/app/data/op

## configuration

Configure reasoning effort, temperature, and fallback models for Agent execution. LLM nodes support text, vision, structured output, and provider-native Batch API mode for supported endpoints, with live status branches and per-item results. Agent message history is automatically compressed as it approaches the model context limit, with compression events visible in Debug logs, History, and Traces. See the [LLM node](frontend/src/docs/content/nodes/llm-node.md) and [Agent node](frontend/src/docs/content/nodes/agent-node.md) references.

---

## Execution Behavior

### Parallel Execution

Independent nodes run concurrently based on graph dependencies. Use the **Merge** node to synchronize parallel branches and combine their results. The graph defines the execution order. See [Parallel Execution](frontend/src/docs/content/reference/parallel-execution.md).

### Browser Automation and Auto Heal

Playwright nodes support visual steps, AI-generated actions, and full-code browser automation. Enable **Auto Heal** to use page context for selector recovery when an action fails. See the [Playwright node](frontend/src/docs/content/nodes/playwright-node.md) reference for configuration.

### Node-Level Error Handling

Configure **retry on failure** and **error branching** on nodes:

```
Input ──→ HTTP ──→ Output
               └─── error ──→ Error Handler
```

- **Retry**: automatically re-run a failed node with configurable attempts and backoff
- **Error branch**: route failures to a dedicated path instead of stopping the workflow
- **Error context**: access `$nodeName.error` in downstream nodes

---

## 🔍 Observability, Evaluations, and Control

### Execution History and Live State

Inspect saved inputs, outputs, node results, errors, timing, and execution logs. History connects a run to its trigger and, in a cluster, the instance that executed it.

### Open any production run live

Open a **Running** entry from either History dialog or the run list inside a Board card, and Heym attaches the editor to that exact execution over SSE. This works for runs started by webhooks, schedules, chat, MCP, integrations, or the Agentic Kanban Board. Completed
nodes are restored immediately; the current and pending nodes keep pulsing; Debug logs and the
final output arrive incrementally. Leaving the editor disconnects only the observer and never
cancels the production run.

### LLM Traces

Inspect model requests and responses, tool-call details, per-call timing, token usage, errors, and skills passed to the model. Use traces alongside workflow history to follow the relationship between model behavior and the surrounding execution. See [Traces](frontend/src/docs/content/tabs/traces-tab.md).
