# Circles, Inc. 🤖

> **A fully automated company.** Humans only build the product. Everything else that keeps the company running is automated.

## CLIs

- 🔵 **[crcl-cli](https://github.com/circlesac/crcl-cli)** — Circles CLI: manage orgs, API keys, and authenticate with circles.ac
- 💬 **[holla-cli](https://github.com/circlesac/holla-cli)** — Almost all of Slack: chat / channels / files / pins / reminders / reactions / canvases + raw API passthrough, multi-workspace
- 📓 **[notas-cli](https://github.com/circlesac/notas-cli)** — Multi-provider notes & docs CLI. Notion first (DB / page / block / comment / search), with an OAuth relay on Cloudflare Workers
- 📧 **[mogcli](https://github.com/circlesac/mogcli)** 🍴 — Microsoft 365 CLI (Go): Mail, Calendar, Drive, Teams, Tasks, Contacts, Word, PowerPoint, Excel, OneNote. Fork of [visionik/mogcli](https://github.com/visionik/mogcli)
- 📋 **[tsk-cli](https://github.com/circlesac/tsk-cli)** — Unified task CLI. Today: Jira (reuses acli's keychain token); GitHub / Asana / Google Tasks / Reminders in progress
- ✅ **[asana](https://github.com/circlesac/asana)** 🍴 — Asana CLI (Go): PKCE OAuth + task / project / team / timesheet
- 👥 **[flex-cli](https://github.com/circlesac/flex-cli)** — [Flex](https://flex.team) HR CLI: users / org tree, time-off and schedule lookup, approval doc download and attachment upload (S3 presigned)
- 📝 **[clova-cli](https://github.com/circlesac/clova-cli)** — CLOVA Note CLI: pull transcripts, summaries, speakers, and audio from [CLOVA Note](https://clovanote.naver.com) in your terminal
- 💛 **katok** 🔒 — KakaoTalk chat reader CLI
- 🎛️ **[slack2-cli](https://github.com/circlesac/slack2-cli)** — Slack app lifecycle: create / import / install / update with automatic manifest fetch
- 🐙 **[gh2-cli](https://github.com/circlesac/gh2-cli)** — GitHub App lifecycle CLI (the GitHub mirror of slack2-cli)
- 🔑 **[aws-sts-login](https://github.com/circlesac/aws-sts-login)** — Captures AWS Console STS temporary credentials via browser automation. MFA TOTP, `credential_process` mode
- 🔐 **[cvlt](https://github.com/circlesac/cvlt-cli)** — Official CLI for Circles Vault. 1Password `op://`-compatible plus `vlt://` GitHub-Secrets-style refs (`read` / `inject` / `run`). The vlt-cli that supersedes shh-env
- 🕵️ **[nosnitch-cli](https://github.com/circlesac/nosnitch-cli)** — *Is your coding agent snitching your code to model training?* Reads the actual account state of codex-cli / ChatGPT-web and reports training-share ON/OFF — fully local
- 🚇 **[cgrok](https://github.com/circlesac/cgrok)** — ngrok-compatible interface over Cloudflare Tunnel. React + Ink TUI
- 📦 **[oneup](https://github.com/circlesac/oneup)** — CalVer versioning (Rust). Handles npm packages and Rust crates, ships with a Claude Code skill and a Pi plugin
- 🧹 **[lint](https://github.com/circlesac/lint)** — Zero-config linter. ESLint + Prettier + Biome in one shot, with shared configs
- 🐳 **mocker** 🔒 — Build macOS VMs with a Dockerfile-compatible syntax, on Apple Virtualization Framework
- 🔎 **lens-cli** 🔒 — `mocr` — macOS Vision-framework OCR CLI (Korean + English)

## Backend Services

- 🗄️ **vault** 🔒 — 1Password Connect–compatible secrets backend service
- 🚦 **prism** 🔒 — OpenAI-compatible LLM proxy with multi-provider weighted load balancing and failover
- 🪲 **entropy** 🔒 — Sentry-compatible error tracking and metrics backend on Cloudflare Workers
- 🥋 **padawan** 🔒 — Agent sandbox / automation runner
- 🏖️ **[sandbox](https://github.com/circlesac/sandbox)** — E2B-compatible sandbox control plane. Use the standard E2B SDK with local Docker containers, Shuru microVMs, or Tart macOS VMs; swap to real E2B in prod by changing one URL

## Libraries

- 🔀 **[mack](https://github.com/circlesac/mack)** — Markdown → Slack BlockKit. Converts Markdown / GitHub-Flavoured Markdown to Slack block objects

## Agents, Skills & Plugins

- 🧠 **skills** 🔒 — Cross-agent skill packs we use across Pi, Claude Code, and OpenClaw. The successor to mcp-docs-server
- 🧩 **[opencode-claude-skills](https://github.com/circlesac/opencode-claude-skills)** — OpenCode plugin that loads Claude Code skills from `.claude/skills/` and the plugin cache as OpenCode tools

## Browser Extensions

- 🔑 **[samltoawsstskeys](https://github.com/circlesac/samltoawsstskeys)** 🍴 — Chrome extension that turns a SAML 2.0 assertion into AWS STS keys. Fork of [prolane/samltoawsstskeys](https://github.com/prolane/samltoawsstskeys)

## Distribution

- 🍺 **[homebrew-tap](https://github.com/circlesac/homebrew-tap)** — Brew tap for the public CLIs above

## Legacy Works

Earlier-generation tools. Archived — either superseded by something better or done their job.

- 🤫 **[shh-env](https://github.com/circlesac/shh-env)** — Run any command with secrets injected from the OS keychain. Superseded by the vlt-cli / shh workflow
- 📚 **[mcp-docs-server](https://github.com/circlesac/mcp-docs-server)** — Serves Markdown docs as an MCP server and ships them on npm. Replaced by the SKILL.md-based `skills` repo
- 🐳 **[docker-cursor-agent](https://github.com/circlesac/docker-cursor-agent)** — Docker wrapper for running cursor-agent in a container, plus an MCP config generator
- 📦 **sdkify** 🔒 — DB schema → SDK auto-generation and publishing
