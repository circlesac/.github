# Circles

> Tools and services we build for ourselves at Circles — open-sourced when they might be useful to others.

대부분 TypeScript 로 짠 작은 CLI 들과, 그 CLI 들이 기대는 몇 개의 서비스로 이루어져 있습니다. 사내 워크플로우(Slack, Notion, Jira, Asana, AWS, Cloudflare, …)를 터미널에서 끝내는 게 목표입니다.

설치는 대부분 Homebrew tap 한 줄로 됩니다:

```sh
brew tap circlesac/tap
brew install <name>
```

---

## CLIs

### Workspace & Communication
- **[holla-cli](https://github.com/circlesac/holla-cli)** — Feature-complete Slack CLI (메시지/스레드/검색/canvas)
- **[notas-cli](https://github.com/circlesac/notas-cli)** — Feature-complete Notion CLI (OAuth 지원)
- **[mogcli](https://github.com/circlesac/mogcli)** — Microsoft Graph CLI (Mail, Calendar, OneDrive, To-Do, Contacts)
- **[slack2-cli](https://github.com/circlesac/slack2-cli)** — Slack 앱 라이프사이클 CLI (생성/설치/관리)
- **[asana](https://github.com/circlesac/asana)** — Asana 터미널 클라이언트

### Tasks & HR
- **[tsk-cli](https://github.com/circlesac/tsk-cli)** — 통합 태스크 매니저 (Jira / Asana / GitHub Issues …)
- **[flex-cli](https://github.com/circlesac/flex-cli)** — Flex HR CLI (유저 검색, 조직도, 크레덴셜)

### Cloud & DevEx
- **[crcl-cli](https://github.com/circlesac/crcl-cli)** — Circles 본체 CLI (org / API key / circles.ac 인증)
- **[vlt-cli](https://github.com/circlesac/vlt-cli)** — 1Password 호환 시크릿 CLI (Circles Vault 연동)
- **[shh-env](https://github.com/circlesac/shh-env)** — OS 키체인의 시크릿을 env 로 주입해 명령 실행 (`.env` 없이)
- **[aws-sts-login](https://github.com/circlesac/aws-sts-login)** — 브라우저 자동화로 AWS Console STS 임시 자격증명 캡처
- **[cgrok](https://github.com/circlesac/cgrok)** — Cloudflare 기반 ngrok 호환 터널
- **[oneup](https://github.com/circlesac/oneup)** — CalVer 기반 버전 관리 (Rust)
- **[lint](https://github.com/circlesac/lint)** — ESLint + Prettier + Biome 을 묶은 zero-config 린터

---

## Solutions & Libraries

- **[sandbox](https://github.com/circlesac/sandbox)** — Docker / E2B / CodeSandbox / CF Sandbox 위에 얹는 thin abstraction (Padawan compute 용)
- **[opencode-claude-skills](https://github.com/circlesac/opencode-claude-skills)** — Claude Code skills 를 OpenCode tool 로 로드하는 미니멀 플러그인
- **[homebrew-tap](https://github.com/circlesac/homebrew-tap)** — 위 CLI 들의 Homebrew tap

---

## Stack

대부분 **TypeScript + Bun**, 배포는 **Homebrew tap / npm / GitHub Releases**, 런타임 인프라는 **Cloudflare Workers** 위주입니다.
