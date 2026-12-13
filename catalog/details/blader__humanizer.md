# blader/humanizer

Agent skill that removes signs of AI-generated writing from text

## tools

| What you want | What to ask |
|---|---|
| Just the rewrite | `Humanize this:` followed by the text |
| The rewrite and a short explanation | `Humanize this and show the edits.` |
| Feedback only | `Review this for AI writing patterns. Don't rewrite it.` |
| A file edit | `Humanize the prose in docs/launch-post.md.` |

You can also use `/humanizer` in clients that support skill shortcuts. When editing files, Humanizer reads each one in full, preserves code, data, metadata and link targets, and reports how much it covered.

Humanizer can add a specific fact even when it’s absent from your draft. Check new details before you publish. If you need a strict copyedit, ask it to use only the facts you supplied.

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

### Install as an agent plugin

For the Codex marketplace, use these commands instead of the standalone skill install.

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

This installs Humanizer for every agent the Skills CLI supports, including Gemini CLI, GitHub Copilot and Windsurf. Omit `--global` to install in the current project. You can also copy [SKILL.md](SKILL.md) into your agent’s skill folder.

## How it works

Humanizer starts by asking who’s reading. Take the same update about a faster export.

**For the release notes**

> Exporting a 2 GB file now takes 11 minutes, down from 14.

**For a personal essay**

> The export dropped from 14 minutes to 11. On Tuesday I used those three minutes to ring my dad back. He was still at the post office.

If that call was in your draft, it belongs in the essay. Humanizer looks for details worth keeping, places where the reader needs more context and sentences that sound out of character. It reads the result back against the original before returning it.

## The 26 patterns

The first five are good places to start. A single word or punctuation mark tells you little about who wrote a sentence. The examples below illustrate edits, with full instructions and exceptions in [SKILL.md](SKILL.md).

### A. Staging instead of stating

| # | Pattern | Before | After |
|---|---|---|---|
| 1 | **Not X but Y** | It’s more than a new key. It’s a milestone. I finally have my own place. | This key opens the first place I’ve ever had to myself. |
| 2 | **One-line closers and dramatic fragments** | The printer jammed. Again. And again. Three times in ten minutes. | The printer jammed three times in ten minutes. |
| 3 | **Sayings that sound deep** | Trust is the currency of remote work. We rely on each other across time zones. | If I promise you a draft by the time you wake up in London, you should be able to read it over breakfast. |
| 4 | **Staged run-up before the point** | Here's what you need to know. The last ferry leaves at noon. | Catch the noon ferry. It's the last one of the day. |
| 5 | **Arguing with no one** | Don't get me wrong, I just want a refund. | Could you refund me, please? |

### B. Rhythm by rule

| # | Pattern | Before | After |
|---|---|---|---|
| 6 | **Forced triads** | The workshop offers connection, collaboration and peer feedback. | Bring a draft. You’ll read someone else’s work, and they’ll read yours. |
| 7 | **Repeated sentence openings** | She checked the address. She checked the door number. She knocked. | She checked the address against the number on the door before she knocked. |
| 8 | **Dashes as the universal connector** | It rained — the tent leaked — we left. | We left when the tent started leaking in the rain. |
| 9 | **Stacked qualifiers** | It could potentially cost more if we go over 50 seats. | Once we go over 50 seats, we might have to pay more. |
| 10 | **Hyphenated pairs everywhere** | The proces
