# langgenius/dify

Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without reb

## installation

[Turn a document into social posts](https://docs.dify.ai/en/quick-start) with your first workflow on [Dify Cloud](https://cloud.dify.ai) or [your own server](#self-host-with-docker-compose).

## What you can build

[Workflows](#automate-tasks-with-workflows) · [Agents](#connect-agents-to-tools) · [Knowledge & RAG](#answer-questions-from-your-documents-rag) · [Chatflows](#keep-context-across-chat-messages) · [Models](#compare-models-and-prompts) · [Publishing](#publish-and-monitor-your-app)

### Automate tasks with workflows

Turn a support ticket into a draft reply. Route each request by topic and pause for a teammate to review the draft. Run workflows on a schedule or trigger them with a webhook. [Workflow guide](https://docs.dify.ai/en/self-host/use-dify/build/workflow-chatflow)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="web/public/screenshots/dark/Workflow@2x.png">
    <img src="web/public/screenshots/light/Workflow@2x.png" alt="Workflow editor with a node picker and test run details" width="520">
  </picture>
</p>

## tools

Ask an agent to compare travel options and save a report. Give it skills and connect MCP servers or your own APIs. It can run commands and work with files in its sandbox. Run the agent as a chat app or as a step in a workflow. [Dify Agent](https://docs.dify.ai/en/self-host/use-dify/build/new-agent/overview) · [Dify Marketplace](https://marketplace.dify.ai/?category=tool)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="web/public/screenshots/dark/Agent@2x.png">
    <img src="web/public/screenshots/light/Agent@2x.png" alt="Agent editor with a tool list and chat preview" width="520">
  </picture>
</p>

### Answer questions from your documents (RAG)

Build a support assistant that answers questions using your manuals. Import files or web pages, choose how to split and index them, then test which passages a search returns. [Knowledge guide](https://docs.dify.ai/en/self-host/use-dify/knowledge/knowledge-pipeline/readme)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="web/public/screenshots/dark/Pipeline@2x.png">
    <img src="web/public/screenshots/light/Pipeline@2x.png" alt="Knowledge pipeline with file and web sources, text extraction, and chunking" width="520">
  </picture>
</p>

### Keep context across chat messages

Build a chatflow that remembers details across messages. A customer can look up an order, then ask “When will it arrive?” without repeating the order number. [Chatflow guide](https://docs.dify.ai/en/self-host/use-dify/build/workflow-chatflow)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="web/public/screenshots/dark/Chatflow@2x.png">
    <img src="web/public/screenshots/light/Chatflow@2x.png" alt="Chatflow canvas with a live conversation preview" width="520">
  </picture>
</p>

### Compare models and prompts

Test a translation prompt with different models. Use variables for the text and target language, then compare translations from hosted models and models you run yourself. [Model providers](https://docs.dify.ai/en/self-host/use-dify/workspace/model-providers)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="web/public/screenshots/dark/TextGenerator@2x.png">
    <img src="web/public/screenshots/light/TextGenerator@2x.png" alt="Prompt editor with variables and a translation preview" width="520">
  </picture>
</p>

### Publish and monitor your app

- Publish a web app, embed a chatbot on your site, or call a workflow through the [API](https://docs.dify.ai/en/api-reference/guides/workflow).
- Use run logs to spot slow steps and check token usage. Trace requests with [Opik](https://docs.dify.ai/en/self-host/use-dify/monitor/integrations/integrate-opik), [Langfuse](https://docs.dify.ai/en/self-host/use-dify/monitor/integrations/integrate-langfuse), or [Arize Phoenix](https://docs.dify.ai/en/self-host/use-dify/monitor/integrations/integrate-phoenix).

## Self-host with Docker Compose

You need at least 2 CPU cores and 4 GiB of RAM, a running [Docker](https://docs.docker.com/get-docker/) daemon, Docker Compose v2.35.0 or later, and OpenSSL.

For a **new installation**, run these commands from the repository root. If you're upgrading, keep your existing `.env` and follow the [upgrade guide](docker/README.md#review-configuration-after-an-upgrade).

```bash
cd docker
cp .env.example .env
openssl rand -hex 32
```

Set `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` in `.env` to the generated value. Keep the default `COMPOSE_PROFILES` for the bundled services. From the same `docker` directory, start the services and check their status.

```bash
docker compose up -d
docker compose ps --all
```

Once the services are ready, open [http://localhost/install](http://localhost/install) to finish setup. The one-time `init_permissions` service should exit with code `0`.

[Docker configuration](docker/README.md#configure-dify) · [Troubleshooting](docker/README.md#troubleshoot-setup-a
