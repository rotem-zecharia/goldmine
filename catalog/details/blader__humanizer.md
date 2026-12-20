# blader/humanizer

Agent skill that removes signs of AI-generated writing from text

## tools

| What you want | What to ask |
|---|---|
| Just the rewrite | `Humanize this:` followed by the text |
| The rewrite and a short explanation | `Humanize this and show the edits.` |
| Feedback only | `Review this for AI writing patterns. Don't rewrite it.` |
| A file edit | `Humanize the prose in docs/launch-post.md.` |

In clients that support skill shortcuts, you can also run `/humanizer`. On files, Humanizer reads the whole file first, leaves code, data, metadata, and link targets untouched, and reports what it covered.

Humanizer can add specific facts that weren't in your draft, so check new details before you publish. For a strict copyedit, ask it to use only the facts you supplied.

## installation

### Claude Code

```text
/plugin marketplace add blader/humanizer
/plugin install humanizer@humanizer
```

The plugin requires Claude Code 2.1.142 or newer. On older versions, run `npx skills add blader/humanizer --global --agent claude-code`.

### Codex

```bash
npx skills add blader/humanizer --global --agent codex
```

Or install it through the Codex plugin marketplace instead of the standalone skill:

```bash
codex plugin marketplace add blader/humanizer
codex plugin add humanizer@humanizer
```

### Cursor

```bash
npx skills add blader/humanizer --global --agent cursor
```

### GitHub CLI

```bash
gh skill preview blader/humanizer humanizer
gh skill install blader/humanizer humanizer
```

GitHub CLI uses the latest release by default. Add `--scope user` to install across projects.

### pi

```bash
pi install git:github.com/blader/humanizer
```

Add `-l` for the current project. Run `pi update --extensions` for updates.

### Claude.ai and Claude Desktop

[Download the ZIP](https://github.com/blader/humanizer/archive/refs/heads/main.zip) or choose **Code → Download ZIP**. Upload it as a skill in Settings.

### Other agents

```bash
npx skills add blader/humanizer --global --agent '*'
```

This installs Humanizer for every agent the Skills CLI supports, including Gemini CLI, GitHub Copilot, and Windsurf. Omit `--global` to install in the current project. You can also copy [SKILL.md](SKILL.md) into your agent's skill folder.

## How it works

The same export speedup reads differently depending on where it goes:

**Release notes**

> Exporting a 2 GB file now takes 11 minutes, down from 14.

**Blog post**

> Getting a 2 GB export down from 14 minutes to 11 sounds small on paper, until you're the one staring at the progress bar before a client call.

Humanizer reads the full draft before changing anything, keeping specific details that sound like the writer and rewriting passages that feel generic or stiff. Before returning the edit, it checks the rewrite against the original so quotes, numbers, and conclusions stay intact.

## The 26 patterns

The patterns are ordered strongest first. One word or punctuation mark rarely proves much on its own, so the weaker patterns only trigger when other tells show up nearby. Full rules and exceptions are in [SKILL.md](SKILL.md).

### A. Staging instead of stating

| # | Pattern | Before | After |
|---|---|---|---|
| 1 | **Not X but Y** | It's not just a faster build tool. It's a workflow upgrade that saves hours every week. | The new build tool runs faster and saves hours every week. |
| 2 | **One-line closers and dramatic fragments** | We cut cold starts in half. No hacks. No workarounds. That's the real win. | We cut cold starts in half without adding workarounds. |
| 3 | **Sayings that sound deep** | Trust is the currency of remote work. At its core, it's about keeping commitments across time zones. | Remote teams depend on people keeping commitments across time zones. |
| 4 | **Staged run-up before the point** | Here's what you need to know. The migration has to finish before Friday. | The migration has to finish before Friday. |
| 5 | **Arguing with no one** | I'm not saying we should skip testing, but we need to ship the fix today. | We need to ship the fix today. |

### B. Rhythm by rule

| # | Pattern | Before | After |
|---|---|---|---|
| 6 | **Forced triads** | The workshop offers connection, collaboration, and peer feedback on drafts. | You read each other's drafts and give feedback. |
| 7 | **Repeated sentence openings** | We checked the logs. We checked the config. We restarted the worker. | We checked the logs and config, then restarted the worker. |
| 8 | **Dashes as the universal connector** | The rollout — delayed twice already — starts Monday — assuming QA signs off. | The rollout, already delayed twice, starts Monday if QA signs off. |
| 9 | **Stacked qualifiers** | It could potentially cost more if we go over 50 seats. | Going over 50 seats could cost more. |
| 10 | **Hy
