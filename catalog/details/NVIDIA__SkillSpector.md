# NVIDIA/SkillSpector

Security scanner for AI agent skills. Detect vulnerabilities, malicious patterns, security risks, prompt injection, data exfiltration, and supply-chain risks in Claude Code, Codex, and MCP skills befo

## features

AI agent skills (used by Claude Code, Codex CLI, Gemini CLI, etc.) execute with implicit trust and minimal vetting. In the 31,132-skill analyzed subset of the research dataset, **26.1% of skills contain vulnerabilities** and **5.2% show likely malicious intent**.

SkillSpector helps you answer: **"Is this skill safe to install?"**

SkillSpector is part of the [NVIDIA Verified Skills pipeline](https://docs.nvidia.com/skills/), which scans, evaluates, and signs agent skills before publication. Skills that pass are published to the [NVIDIA skills catalog](https://github.com/NVIDIA/skills).

## Documentation

- **[Scan agent skills before installation](https://docs.nvidia.com/skills/scanning-agent-skills)** — Hosted guide: when to scan, how to read a report, and how to gate installs.
- **[Development guide](docs/DEVELOPMENT.md)** — Architecture, package layout, and how to extend the analyzer pipeline.
- **[Security policy](SECURITY.md)** — Report suspected vulnerabilities privately to NVIDIA PSIRT.
- **[Code of Conduct](CODE_OF_CONDUCT.md)** — Community standards and private conduct reporting.
- **[Analysis resource bounds](docs/ANALYSIS_RESOURCE_BOUNDS.md)** — Fail-closed bundle, parser, nested-artifact, ledger, and finding ceilings.
- **[Pi extension](docs/PI_EXTENSION.md)** — Install SkillSpector as a Pi tool for scanning skills from inside agent sessions.
- **[OpenCode extension](docs/OPENCODE_EXTENSION.md)** — Install SkillSpector as an OpenCode tool and `/skillspector` command for scanning skills from inside agent sessions.
- **[LLM analyzer base guide](docs/LLM_ANALYZER_BASE_GUIDE.md)** — How to build LLM-powered analyzer nodes on top of `LLMAnalyzerBase`.
- **[Dependency source redirection](docs/DEPENDENCY_SOURCE_REDIRECTION.md)** — How SC10 findings flag a skill that changes where its packages are fetched from.
- **[Live vulnerability lookups (SC4)](docs/SC4-osv-live-vulnerability-lookups.md)** — How SC4 checks dependencies against OSV.dev.
- **[Eval dataset scanning](docs/EVAL_DATASETS.md)** — Which eval dataset files the static pattern analyzers skip.
- **[MCP least-privilege analysis (LP1–LP4)](docs/B.3.1-mcp-least-privilege.md)** and **[MCP tool-poisoning detection (TP1–TP4)](docs/B.3.2-mcp-tool-poisoning.md)** — Design notes for the MCP analyzers.

## Features

- **Multi-format input**: Scan Git repos, URLs, zip files, directories, or single files
- **71 vulnerability patterns** across 17 categories: prompt injection, data exfiltration, privilege escalation, supply chain, excessive agency, output handling, system prompt leakage, memory poisoning, tool misuse, rogue agent, anti-refusal, trigger abuse, dangerous code (AST), taint tracking, YARA signatures, MCP least privilege, and MCP tool poisoning
- **Two-stage analysis**: Fast static analysis + optional LLM semantic evaluation
- **Live vulnerability lookups**: SC4 queries [OSV.dev](https://osv.dev) for real-time CVE data with optional local snapshots and a built-in fallback
- **Multiple output formats**: Terminal, JSON, Markdown, and SARIF reports
- **Risk scoring**: 0-100 score with severity labels and clear recommendations
- **Baseline / false-positive suppression**: Accept known findings via a glob-rule or fingerprint baseline so re-scans surface only *new* issues ([docs](docs/SUPPRESSION.md))

## installation

### Installation

> **Open-source software notice:** This project will download and install additional third-party open source software projects. Review the license terms of these open source projects before use.

Use **Python 3.12 or 3.13** for installation with prebuilt YARA wheels on supported
platforms. The examples below select 3.13 explicitly. See the
[Python installation notes](#python-installation-notes) for newer interpreters.

#### Stable release from PyPI

Install the published [SkillSpector package](https://pypi.org/project/skillspector/).

```bash
uv tool install --python 3.13 skillspector
skillspector --version
```

If you have more than one installation, compare `command -v skillspector`
with the launcher listed by `uv tool list --show-paths`.

To install a specific release, use `'skillspector==<version>'` in the install
command and replace `<version>` with the release number.
Run `uv tool upgrade skillspector` for an unpinned uv installation, or install
the new version explicitly to change a pin. If you use pip, run
`python -m pip install --upgrade skillspector` in your active virtual environment.

#### Add MCP to a release

For a fresh installation with MCP, install the `mcp` extra from PyPI.

```bash
uv tool install --python 3.13 'skillspector[mcp]'
skillspector --version
```

For pip, run `python -m pip install 'skillspector[mcp]'` in your active virtual
environment. For an existing pipx install, use
`pipx install --force 'skillspector[mcp]'`.

To add MCP to an existing PyPI installation and keep its release, use the same
installer and replace `'skillspector[mcp]'` with
`'skillspector[mcp]==<version>'`. Get the release number from that installation's
`skillspector --version` output. To upgrade a pinned uv install with MCP, rerun
the command with the new release number. Configure your
[MCP client](#mcp-server) to use the launcher from that installation.

#### Install a Git revision for development

Replace `<commit-sha>` with the full commit SHA for the build you want. If
SkillSpector is already installed with uv, this switches that installation to
the selected Git revision.

```bash
uv tool install --python 3.13 'skillspector @ git+https://github.com/NVIDIA/SkillSpector.git@<commit-sha>'
```

To add MCP to a Git install, replace `skillspector @` with `skillspector[mcp] @`
and keep the same commit SHA.

Record the commit alongside `skillspector --version`. Several Git revisions
can report the same package version. In the tool environment, the installed
distribution's [`direct_url.json`](https://packaging.python.org/en/latest/specifications/direct-url-data-structure/)
records the Git revision under `vcs_info.commit_id`.

For a source checkout, create and activate a virtual environment before running
`make`. The Makefile uses `uv` when available and falls back to `pip`.

```bash
# Clone the repository
git clone https://github.com/NVIDIA/skillspector.git
cd skillspector

## configuration

uv venv --python 3.13 .venv && source .venv/bin/activate
# or: python3.13 -m venv .venv && source .venv/bin/activate

## tools

Try a static scan in a new scratch directory. The example writes a harmless
skill and scans it without model credentials.

```bash
mkdir my-skill && cat > my-skill/SKILL.md <<'EOF'
---
name: my-skill
description: Format a short checklist.
---
# Format a checklist

Turn a list of tasks into a Markdown checklist.
EOF

skillspector scan ./my-skill/ --no-llm
```

The report shows the risk recommendation, findings, and inspection completeness.
Use the [installation gate](#recommended-gate-mapping) when another tool needs
to act on a result.

You can scan the sample file on its own. For a repository or archive,
substitute your target URL or path.

```bash
# Scan a single SKILL.md file
skillspector scan ./my-skill/SKILL.md --no-llm

# Scan a Git repository
skillspector scan https://github.com/user/my-skill --no-llm

# Scan a zip file
skillspector scan ./my-skill.zip --no-llm
```

For semantic analysis, configure a [provider](#llm-analysis) and scan without
`--no-llm`. For example, with `OPENAI_API_KEY` configured for OpenAI, run
`SKILLSPECTOR_PROVIDER=openai skillspector scan ./my-skill/`.

If the provider or model is unavailable, check the provider selection, model,
credentials, and reported diagnostic. Correct the configuration and rerun if
you need semantic analysis. If static analysis meets your policy, request it
explicitly with `--no-llm`.

#### Size limits

SkillSpector enforces two independent caps on remote and archive inputs to bound the impact of oversized downloads and zip bombs:

- **Per-ingest cap**: `INGEST_MAX_BYTES` (100 MiB) — applied to streamed URL downloads, total uncompressed size of zip archives, and post-clone disk usage of Git repos.
- **Zip member cap**: `INGEST_MAX_ZIP_MEMBERS` (10,000) — caps the number of entries in a single zip.

Note that the per-file 1 MB analysis cap (`MAX_FILE_BYTES`) is a separate, downstream limit: it bounds what individual analyzers will read out of an already-ingested directory. The ingest caps above bound how much content can land on disk in the first place. A breach of either ingest cap fails closed with an `IngestLimitExceededError`.

### Output Formats

```bash
# Terminal output (default) - pretty formatted
skillspector scan ./my-skill/ --no-llm

# JSON output - machine readable
skillspector scan ./my-skill/ --no-llm --format json --output report.json

# Markdown output - for documentation
skillspector scan ./my-skill/ --no-llm --format markdown --output report.md

# SARIF output - for CI/CD integration and IDE tooling
skillspector scan ./my-skill/ --no-llm --format sarif --output report.sarif
```

Use repeatable `--report FORMAT=PATH` options to write additional file reports
from the same scan results. `--format` and `--output` still select the primary
report (stdout when `--output` is omitted). Each destination must be distinct;
additional reports do not support `PATH=-`.

```bash
skillspector scan ./my-skill/ --no-llm --format json --output report.json \
  --report markdown=report.md --report sarif=report.sarif
skillspector scan ./my-skills/ --recursive --no-llm \
  --report json=collection.json --report markdown=collection.md
python -m contrib.batch_scan.batch_scan ./my-skills/ --no-llm \
  --report json=batch.json --report markdown=batch.md
```

Batch reports support terminal, JSON, and Markdown; registry scans remain
JSON-only. Additional outputs do not rerun analyzers or change scan limits.

### Recursive Collection Scanning

Use `--recursive` to scan a local collection's immediate child directories as
independent skills. A child can contain `SKILL.md`, `skill.md`, or a supported
AISOP/AISP bundle, such as `.aisop/workflow.aisop.json`.

If the scan root itself contains `SKILL.md` or `skill.md`, SkillSpector scans
that root as one skill. To scan children independently, point the command at a
collection root without a Markdown skill manifest. Recursive output combines
the child results in one report.

The default aggregate limit is **32 skills**. To raise or lower it:

`

## requirements

#   1. Google Cloud project with billing enabled.

## limitations

- **Non-English content**: May miss patterns in other languages
- **Image-based attacks**: Cannot analyze text in images
- **Encrypted/binary code**: Cannot analyze compiled or encrypted content
- **Runtime behavior**: Static analysis only, no dynamic execution
- **Offline SC4**: Without network access to `api.osv.dev`, SC4 uses a small static fallback list

## Research Background

Based on research from "Agent Skills in the Wild: An Empirical Study of Security Vulnerabilities at Scale" (Liu et al., 2026):

- **Dataset**: 42,447 skills from major marketplaces; 31,132 were analyzed for the following rates
- **Vulnerable**: 26.1% of the analyzed subset contain at least one vulnerability
- **High-severity**: 5.2% of the analyzed subset show likely malicious intent
- **Key finding**: Skills with executable scripts are 2.12x more likely to be vulnerable
