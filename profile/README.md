# Circles, Inc. 🤖

> **A fully automated company.** Humans only build the product. Everything else that keeps the company running is automated.

## Projects

- 🌐 **[crcl-cli](https://github.com/circlesac/crcl-cli)** — The Circles CLI itself: org / API key management and circles.ac OAuth
- 💬 **[holla-cli](https://github.com/circlesac/holla-cli)** — Almost all of Slack: chat / channels / files / pins / reminders / reactions + raw API passthrough, multi-workspace
- 📓 **[notas-cli](https://github.com/circlesac/notas-cli)** — Multi-provider notes & docs CLI. Notion first (DB / page / block / comment / search), with an OAuth relay on Cloudflare Workers
- 📧 **[mogcli](https://github.com/circlesac/mogcli)** 🍴 — Microsoft 365 CLI (Go): Mail, Calendar, Drive, Teams, Tasks, Contacts, Word, PowerPoint, Excel, OneNote. Fork of [visionik/mogcli](https://github.com/visionik/mogcli)
- 📋 **[tsk-cli](https://github.com/circlesac/tsk-cli)** — Unified task CLI. Today: Jira (reuses acli's keychain token); GitHub / Asana / Google Tasks / Reminders in progress
- ✅ **[asana](https://github.com/circlesac/asana)** — Asana CLI (Go): PKCE OAuth + task / project / team / timesheet
- 👥 **[flex-cli](https://github.com/circlesac/flex-cli)** — [Flex](https://flex.team) HR CLI: users / org tree, time-off and schedule lookup, approval doc download and attachment upload (S3 presigned)
- 🎛️ **[slack2-cli](https://github.com/circlesac/slack2-cli)** — Slack app lifecycle: create / import / install / update with automatic manifest fetch
- 🔐 **[vlt-cli](https://github.com/circlesac/vlt-cli)** — `op`-compatible secrets CLI. Talks to Circles Vault over the 1Password Connect protocol
- 🗄️ **vault** 🔒 — Backend service for vlt-cli. Stores secrets, exposes a 1Password Connect–compatible API
- 🤫 **[shh-env](https://github.com/circlesac/shh-env)** — Run any command with secrets injected from the OS keychain — no `.env` files
- 🔑 **[aws-sts-login](https://github.com/circlesac/aws-sts-login)** — Captures AWS Console STS temporary credentials via browser automation. MFA TOTP, `credential_process` mode
- 🔑 **[samltoawsstskeys](https://github.com/circlesac/samltoawsstskeys)** 🍴 — Chrome extension that turns a SAML 2.0 assertion into AWS STS keys. Fork of [prolane/samltoawsstskeys](https://github.com/prolane/samltoawsstskeys)
- 🚇 **[cgrok](https://github.com/circlesac/cgrok)** — ngrok-compatible interface over Cloudflare Tunnel. React + Ink TUI
- 📦 **[oneup](https://github.com/circlesac/oneup)** — CalVer versioning (Rust). Handles npm packages and Rust crates, ships with a Claude Code skill and a Pi plugin
- 🧹 **[lint](https://github.com/circlesac/lint)** — Zero-config linter. ESLint + Prettier + Biome in one shot, with shared configs
- 🏖️ **[sandbox](https://github.com/circlesac/sandbox)** — E2B SDK-compatible control plane. Pick Docker / Shuru microVM / Tart macOS VM as the backend; envd-lite (Go) runs inside the VM
- 🧩 **[opencode-claude-skills](https://github.com/circlesac/opencode-claude-skills)** — Auto-loads Claude Code skills from `.claude/skills/` and the plugin cache as OpenCode tools
- 🧠 **skills** 🔒 — Cross-agent skill packs we use across Pi, Claude Code, and OpenClaw. The successor to mcp-docs-server
- 🚦 **prism** 🔒 — LLM routing proxy with multi-provider load balancing and failover
- 🪲 **entropy** 🔒 — Sentry-compatible error tracking and metrics backend
- 🍺 **[homebrew-tap](https://github.com/circlesac/homebrew-tap)** — Brew tap for the CLIs above (currently 12 formulas)

## Legacy Works

Earlier-generation tools. Archived — either superseded by something better or done their job.

- 📚 **[mcp-docs-server](https://github.com/circlesac/mcp-docs-server)** — Serves Markdown docs as an MCP server and ships them on npm. Replaced by the SKILL.md-based `skills` repo
- 🐳 **[docker-cursor-agent](https://github.com/circlesac/docker-cursor-agent)** — Docker wrapper for running cursor-agent in a container, plus an MCP config generator
- 📦 **sdkify** 🔒 — DB schema → SDK auto-generation and publishing
