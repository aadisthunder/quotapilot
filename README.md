# QuotaPilot

**Local-first macOS app that stops your AI coding-agent quota from going to waste.**

> This public repository is the issue tracker and feedback hub for **QuotaPilot** (linked from **Report → Open GitHub Issues** inside the app). QuotaPilot's application source code is closed/private.

---

## About

AI coding subscriptions reset on rolling windows — 5-hour sessions, weekly caps, and monthly allowances. Unused compute does not roll over.

QuotaPilot runs 100% locally on your Mac (macOS 11.0+, Apple Silicon & Intel) with zero servers and zero network ports:

- **Tracks live quota across agents** — Reads usage via each agent's own CLI probe (`claude`, `codex`, `agy`) and counts down reset windows locally.
- **Paces your working days** — Spreads your weekly (or monthly) allowance across your chosen working days and notifies you when you are behind schedule or burning too fast.
- **Runs queued tasks in the background** — Executes your backlog headlessly in parallel background sessions when quota is available or right before a reset.
- **Keeps your code safe** — Supports read-only runs inside a disposable macOS `sandbox-exec` APFS clone, or isolated git worktrees / checkpoint commits when writing files.
- **Privacy-first by default** — No credential scraping; probes run inside `~/.quotapilot/probe`, and all task data stays on your Mac.

## Supported agents

| Agent | CLI | Tracking |
| :--- | :--- | :--- |
| Claude Code | `claude` | `claude -p /usage` |
| OpenAI Codex | `codex` | `codex login status` *(optional opt-in usage check on Sync All)* |
| Google Antigravity | `agy` | `agy -p /usage` (Gemini + Claude/GPT pools) |

## Reporting an issue

Use the [**Issues**](https://github.com/aadisthunder/quotapilot/issues) tab to report bugs or request features. Opening **Report → Open GitHub Issues** in QuotaPilot automatically pre-fills three safe diagnostic fields:

- **QuotaPilot version**
- **macOS version**
- **Plan**

When filing an issue, include:

1. Steps to reproduce (or what you expected to happen).
2. Which agent (`claude`, `codex`, `agy`) and mode (Read-only vs. Read & write) were involved, if applicable.

> **Do not post sensitive data.** Never include private repository paths, task prompts, license keys, API tokens, or terminal logs containing proprietary code in public issues. For private or account-related help, email [support@quotapilot.in](mailto:support@quotapilot.in).

## Links

| Resource | URL |
| :--- | :--- |
| Download | [quotapilot.in/download](https://quotapilot.in/download) |
| Pricing & Plans | [quotapilot.in/pricing](https://quotapilot.in/pricing) |
| Help & Docs | [quotapilot.in/support](https://quotapilot.in/support) |
| Direct Support | [support@quotapilot.in](mailto:support@quotapilot.in) |
| Privacy · Terms | [Privacy](https://quotapilot.in/privacy) · [Terms](https://quotapilot.in/terms) |
