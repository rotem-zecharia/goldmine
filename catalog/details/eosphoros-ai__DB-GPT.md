# eosphoros-ai/DB-GPT

Open-Source Product for Controlled Data Agents

## features

### Business context before queries

“Revenue” can mean different date attribution, refund treatment, and scope. The Semantic Center organizes schema metadata, business meanings, metric formulas, and published versions so an agent can work from explicit definitions rather than guess them again for each question.

### Expert methods, not just answers

Use specialized plugins for queries, analysis, SQL optimization, metadata and architecture, or financial analysis. Skills package reusable instructions and scripts; workflows make steps, dependencies, and tool configuration explicit.

### Reusable results

Deliver query tables, charts, analytical reports, and editable dashboards—not only chat messages. Inspect the execution, review the result, request changes, and retain the artifact for the next task.

### Human control over consequential actions

Models, tools, data sources, and runtime access depend on deployment and task configuration. Dashboard plans and proposed edits can be reviewed before application. **Controlled execution is not a guarantee of absolute safety**: use least-privilege credentials, appropriate isolation, and independent review.

## Product modules

### A shared starting point

![The current DB-GPT home interface: natural-language input, model selection, and expert entry points](assets/readme-en/home.png)

Start with a question, a file, or a database. Choose a model and the relevant expert, clarify the objective, and move into a query, analysis, or dashboard task.

### 1. Dashboards: from plan to board view

Start with a plan or template, generate a draft, edit widgets and queries, and enter Preview to present the full board.

![The generated Walmart dashboard in Preview: total sales, active stores, weekly trend, and Top 10 stores](assets/readme-en/generated-dashboard.png)

*This is the actual Walmart dashboard generated and saved during the product demo, shown in Preview board view. Its four widgets include sales and store KPIs, a weekly trend, and a Top 10 ranking. It is a saved draft, not a publicly published board.*

- Define metrics, charts, and filters before generation.
- Adjust widgets, layout, query configuration, and filtering.
- Discuss changes with the AI assistant and review proposals before applying them.
- Save drafts; publish or share only when the result and access scope are ready.

The featured Walmart board uses an example dataset. Its values illustrate this case, not current company performance.

### 2. Plugins and Skills: reusable expertise

Select an expert plugin for the task and bind its data, knowledge context, and permitted tools. Skills package domain instructions, methods, and scripts.

![The English plugin interface with five data-expert categories](assets/readme-en/plugins.png)

| Expert | Typical work |
| --- | --- |
| Data Query | Clarify the question and metric, inspect and execute SQL, export results |
| Data Analysis | Inspect data, analyze trends and composition, prepare reports and dashboards |
| SQL Optimization | Inspect SQL and execution plans, propose changes for review |
| Metadata & Architecture | Organize data dictionaries, relationships, and modeling recommendations |
| Financial Analysis | Read financial materials and structure comparisons, subject to configuration and data prerequisites |

Plugins provide methods, not data permissions. Review third-party instructions, scripts, dependencies, and tool access before installing them.

### 3. Data sources: reliable connections

Manage database connections and select the source for each task. Queries, analysis, and dashboards can work from the same connection inventory and metadata context.

![Full English database catalog: all 27 types, with environment availability preserved](assets/readme-en/datasource-catalog-full.png)

Supports data sources including MySQL, PostgreSQL, SQLite, DuckDB, ClickHouse, Apache Doris, StarRocks, Oracle, MSSQL, Neo4j, and TuGraph.

- Configure and inspect database connections.
- Bind a tas

## installation

### Option 1: installer for macOS and Linux

Download and review the script before running it:

```bash
curl -fsSL https://raw.githubusercontent.com/eosphoros-ai/DB-GPT/main/scripts/install/install.sh -o install.sh
less install.sh
bash install.sh
```

Follow the wizard to choose a profile and configure a model provider. Then use the directory and startup command printed by the installer:

```bash
cd ~/.dbgpt/DB-GPT
uv run dbgpt start webserver --profile <profile>
```

Replace `<profile>` with your configured profile and open [http://localhost:5670](http://localhost:5670).

<details>
<summary>Existing source checkout: keep your current branch</summary>

From the repository root:

```bash
bash scripts/install/install.sh --profile openai --repo-dir "$(pwd)"
uv run dbgpt start webserver --profile openai
```

`--repo-dir` reuses the current checkout instead of cloning or switching branches. Provider credentials and required services still need configuration.

With dependencies installed and an appropriate TOML configuration, the backend can also be started directly:

```bash
.venv/bin/python packages/dbgpt-app/src/dbgpt_app/dbgpt_server.py -c configs/dbgpt-proxy-openai.toml
```

For frontend development, run `npm run dev -- --hostname 127.0.0.1 --port 3000` inside `web/`. A running UI does not prove model inference or data access is ready.

</details>

### Option 2: PyPI

Use Python 3.10 or newer:

```bash
pip install dbgpt-app
dbgpt start
```

Complete provider setup before using the interface. PyPI releases, `main`, and feature branches may differ; use the corresponding source checkout to test branch-specific features.

See the [documentation](http://docs.dbgpt.cn/docs/overview/) for additional installation and configuration options.

## Developer ecosystem

- **DB-GPT:** the platform for data agents, tools, execution, and analytical applications.
- **[DB-GPT-Hub](https://github.com/eosphoros-ai/DB-GPT-Hub):** Text-to-SQL training and evaluation resources.
- **[dbgpts](https://github.com/eosphoros-ai/dbgpts):** applications, agents, and workflow ecosystem.
- **[Contributing](CONTRIBUTING.md):** development, testing, and contribution guidelines.

Consult current documentation for provider support, drivers, and dependencies instead of treating historical model lists as compatibility guarantees.

## Vision and evolution

Make trustworthy data work open and composable: help users complete an analysis while enabling teams to retain business context, reusable methods, and analytical artifacts.

Development directions include semantic consistency, task evaluation, execution diagnostics, portable Skills and workflows, and supervised recurring tasks. Track proposals and priorities through [Issues](https://github.com/eosphoros-ai/DB-GPT/issues) and [Discussions](https://github.com/orgs/eosphoros-ai/discussions), without assuming unconfirmed release dates.

## Community

- [Report an issue or suggest a feature](https://github.com/eosphoros-ai/DB-GPT/issues)
- [Discuss usage and design](https://github.com/orgs/eosphoros-ai/discussions)
- [Explore community projects](https://github.com/eosphoros-ai/community)
- [Follow DB-GPT on X (Twitter)](https://x.com/DBGPT_AI)
- [Join Discord](https://discord.gg/7uQnPuveTY)
- [Join Slack](https://join.slack.com/t/slack-inu2564/shared_invite/zt-29rcnyw2b-N~ubOD9kFc7b7MDOAM1otA)
- [Meet the contributors](https://github.com/eosphoros-ai/DB-GPT/graphs/contributors)

Contribute reproducible cases, fixes, documentation, Skills, and workflows. Include the version, configuration method, and a minimal reproduction when reporting a problem; remove secrets and sensitive data from logs.

## Contribution

For detailed guidelines, see [how to contribute](https://github.com/eosphoros-ai/DB-GPT/blob/main/CONTRIBUTING.md). Contributions to code, documentation, Skills, workflows, and reproducible examples are welcome.

### Contributors Wall

<a href="https://github.com/eosphoros-ai/DB-GPT/graphs/contributors">
  <img src=
