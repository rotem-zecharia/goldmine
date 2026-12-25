# sickn33/agentic-awesome-skills

3,946+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.

## tools

<table>
  <tr height="43">
    <td align="center" width="230"><a href="https://chatgpt.com/plugins/plugin_asdk_app_6ae34d602f74819183e75f3190913fd3"><img src="https://images.ctfassets.net/8su2tbn87fck/37ep8OPlSuUYpcTFkkW9NO/1a6381ac6612a83ec6d07b3fac5c5228/Blossom_4k_Icon_1.png?w=250&amp;q=80&amp;fm=webp" width="24" height="24" align="middle" alt=""> <strong>Codex</strong></a></td>
    <td align="center" width="230"><a href="docs/users/claude-code-skills.md"><img src="https://anthropic.gallerycdn.vsassets.io/extensions/anthropic/claude-code/2.1.348/1797365892532/Microsoft.VisualStudio.Services.Icons.Default" width="24" height="24" align="middle" alt=""> <strong>Claude Code</strong></a></td>
    <td align="center" width="230"><a href="docs/users/cursor-skills.md"><img src="https://cursor.com/marketing-static/icon-192x192-light.png" width="24" height="24" align="middle" alt=""> <strong>Cursor</strong></a></td>
    <td align="center" width="230"><a href="docs/users/gemini-cli-skills.md"><img src="https://geminicli.com/icon.png" width="24" height="24" align="middle" alt=""> <strong>Gemini CLI</strong></a></td>
  </tr>
  <tr height="43">
    <td align="center" width="230"><a href="https://github.com/features/copilot"><img src="https://GitHub.gallerycdn.vsassets.io/extensions/github/copilot/1.388.0/1761326434179/Microsoft.VisualStudio.Services.Icons.Default" width="24" height="24" align="middle" alt=""> <strong>GitHub Copilot</strong></a></td>
    <td align="center" width="230"><a href="#choose-your-tool"><img src="https://antigravity.google/assets/image/antigravity-logo.png" width="24" height="24" align="middle" alt=""> <strong>Antigravity</strong></a></td>
    <td align="center" width="230"><a href="docs/users/kiro-integration.md"><img src="https://kiro.dev/apple-icon.png" width="24" height="24" align="middle" alt=""> <strong>Kiro</strong></a></td>
    <td align="center" width="230"><a href="https://opencode.ai/docs/skills/"><img src="https://opencode.ai/apple-touch-icon-v3.png" width="24" height="24" align="middle" alt=""> <strong>OpenCode</strong></a></td>
  </tr>
  <tr height="43">
    <td align="center" width="230"><a href="https://github.com/autohandai/code-cli"><img src="https://avatars.githubusercontent.com/u/139030601?v=4&amp;s=64" width="24" height="24" align="middle" alt=""> <strong>Autohand Code</strong></a></td>
    <td align="center" width="230"><a href="https://orca.dev/docs/agents/supported"><img src="https://orca.dev/apple-icon.png" width="24" height="24" align="middle" alt=""> <strong>Orca</strong></a></td>
    <td align="center" width="230"><a href="https://docs.capy.ai/faq"><img src="https://docs.capy.ai/apple-touch-icon.png" width="24" height="24" align="middle" alt=""> <strong>Capy</strong></a></td>
    <td align="center" width="230"><a href="https://t3.codes/docs/tools"><img src="https://t3.codes/apple-touch-icon.png" width="24" height="24" align="middle" alt=""> <strong>T3 Code</strong></a></td>
  </tr>
</table>

### About the project

- **Name** · Agentic Awesome Skills (AAS), formerly **Antigravity Awesome Skills**.
- **Official links** · [GitHub repository](https://github.com/sickn33/agentic-awesome-skills) · [aaskills.tech](https://aaskills.tech/) · [Workbench](https://aaskills.tech/workbench/)
- **Licenses** · [MIT](LICENSE) for original code, [CC BY 4.0](LICENSE-CONTENT) for original writing. [Third-party terms](#license) apply to imported skills.
- **Research** · [Catalog statistics and downloadable data](https://aaskills.tech/research/) · [Studies using AAS and citation guide](#aas-for-researchers).
- **Independence** · AAS is community-run and unaffiliated with any company or organization.

<details>
<summary><strong>Release and distribution details</strong></summary>

**Current release: V23.3.0.** AAS Core supports local catalog inspection, agent-owned selection, stack validation, and plan preview. Apply and recovery remain experimental. [Read the AAS Core preview guide](docs/users/aas-core.md) for

## installation

### From selection to use

If the official AAS Core plugin lists a skill but cannot open its files, ask for its [catalog link and matching release](docs/users/aas-core.md#when-core-lists-a-skill-but-cannot-open-it). Choose **Install from GitHub** on that skill's page to review the full folder and copy the Codex project commands.

If you already know which skill you want, [install it directly](#install-selected-skills-directly). To review a set selected by your agent, [prepare a release checkout](docs/users/getting-started.md#prepare-the-github-release-checkout) and follow the [Core guide](docs/users/aas-core.md). Review the IDs in `aas-stack.json`, validate the manifest and preview the plan. Use `node "$AAS_SOURCE/tools/bin/aas.js" stack install-preview` with that manifest to see what the installer would change.

### Install selected skills directly

With [GitHub CLI](https://cli.github.com/) and `gh skill` available, preview and install one skill from the current release. This example uses Codex at user scope:

```sh
gh skill preview sickn33/agentic-awesome-skills skills/brainstorming/SKILL.md@v23.3.0
gh skill install sickn33/agentic-awesome-skills skills/brainstorming/SKILL.md --agent codex --scope user --pin v23.3.0
```

To update a pinned skill, preview it at the newer release tag and repeat the install with that tag. See the [installation and update guide](docs/users/getting-started.md#install-and-update-without-npm) for other agents, switching from an npm install, downloading a ZIP, and updating a Git clone.

## Choose Your Tool

Some [compatible tools](#compatible-tools) use the skills of an underlying agent. For direct installation, these are common `gh skill install` destinations. Run `gh skill install --help` for the full list in your version of GitHub CLI.

| Tool | GitHub CLI `--agent` value |
| --- | --- |
| Codex | `codex` |
| Claude Code | `claude-code` |
| Cursor | `cursor` |
| Gemini CLI | `gemini-cli` |
| Antigravity 2.0 | `antigravity2.0` |
| Antigravity CLI | `antigravity-cli` |
| GitHub Copilot | `github-copilot` |
| Kiro CLI | `kiro-cli` |
| OpenCode | `opencode` |
| AdaL | `adal` |

For a host without a dedicated flag, check which agent or skill directory it uses. You can pass `--dir <directory>` instead of `--agent` and `--scope`.

## Recommended Specialized Plugins

Install a focused pack when you want a ready-made set of skills for a specific job. These packs deliver skill files to Claude Code or Codex. The [AAS Core plugin](#aas-core-agent-first-preview) helps you find and compare skills across the catalog.

[Browse all packs](https://aaskills.tech/plugins/) · [Installation guide](docs/users/plugins.md) · [Plugin files](plugins/)

<details>
<summary><strong>Compare specialized packs by task and skill count</strong></summary>

<!-- specialized-plugins:start -->

| Plugin | Skills | Best for |
| --- | ---: | --- |
| AAS Web App Builder | 19 | Frontend and full-stack developers shipping modern web apps. |
| AAS Product Design Studio | 17 | Builders who want richer UI, brand, portfolio, and visual product work. |
| AAS Security Engineer | 12 | Authorized security testing, audit, and hardening teams. |
| AAS Secure App Builder | 12 | Application developers who want security embedded while building features. |
| AAS Documents & Presentations | 7 | Users creating, editing, converting, and automating office documents. |
| AAS Data Analytics & Business Intelligence | 16 | Operators, analysts, and builders working with product analytics, SQL, dashboards, and experiments. |
| AAS Agent & MCP Builder | 17 | Developers building agentic apps, MCP tools, RAG systems, and evaluation loops. |
| AAS QA & Test Automation | 14 | Engineers and QA teams writing, debugging, and stabilizing test suites. |
| AAS DevOps & Cloud | 18 | Teams shipping infrastructure, deployments, and operational workflows. |
| AAS Marketing, SEO & Growth | 17 | Founders and growth teams creating content, SEO systems, experiments, and email camp
