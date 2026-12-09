# Hi, I'm `lostxiaoq` 👋

I build **zero-dependency security & context-budget DevTools for AI coding agents** (Claude Code, Codex, Cursor, Gemini CLI, MCP servers, and Agent Skills) and contribute surgical, test-verified bug fixes across open-source AI agent & MCP ecosystems.

### Flagship Project

- **[`session-loom`](https://github.com/lostxiaoq/session-loom)** ([Live Browser Demo](https://lostxiaoq.github.io/session-loom/)) — `git blame` tells you *who*; `session-loom` tells you *why*. Zero-dependency local archive, 30-day Claude purge shield, cross-agent file blame, deterministic `AGENTS.md` distiller, FTS5/CJK search & MCP server across **10 AI coding agents**.

---

## 🛠️ Zero-Dependency AI Agent DevTools Suite

Every tool below has **zero third-party runtime dependencies**, emits **SARIF 2.1.0** for GitHub Code Scanning, and runs offline or in CI:

| Project | Stack | What It Solves | Latest |
| :--- | :---: | :--- | :---: |
| **[`context-doctor`](https://github.com/lostxiaoq/context-doctor)** | Python | Audits startup token bloat, mirror drift, `.claude/settings.json` hook RCE / wildcard permissions, Trojan Source, prompt-boundary breakout, image exfiltration beacons, and runtime/TLS env injection across `CLAUDE.md`, `AGENTS.md`, Cursor rules, Skills, and MCP configs (`CD001`–`CD023`). | `v1.6.0` |
| **[`mcp-vet`](https://github.com/lostxiaoq/mcp-vet)** | TypeScript | `go vet` for MCP servers — checks Claude / OpenAI (incl. `--strict-openai`) / Gemini schema compatibility, tool poisoning, deceptive annotations, `outputSchema` compliance, `.mcp.json` secrets/Docker/IMDS SSRF, cycle-safe `$ref` auto-fixing, and SHA-256 rug-pull lockfiles (`MV001`–`MV021`, `MC001`–`MC009`, `MVLOCK`). | `v1.6.0` |
| **[`skill-vet`](https://github.com/lostxiaoq/skill-vet)** | Python | Supply-chain security scanner, auto-fixer, SHA-256 lockfile verifier, and scaffolder for Agent Skills (`SKILL.md`, `scripts/`, `references/`): catches Trojan Source, dynamic `exec`/`eval`, compiled binary drops, symlink/link escapes, IMDS SSRF, and host persistence tampering (`SV001`–`SV021`, `SVLOCK`). | `v1.6.0` |
| **[`agent-vet-action`](https://github.com/lostxiaoq/agent-vet-action)** | GitHub Action | One-step composite GitHub Action orchestrating all 3 tools + dual SHA-256 lockfile gates with unified 6-Run SARIF 2.1.0, PR baseline regression diffs, `min-grade` quality gates, inline PR annotations, and standalone SVG badges. | `v1.7.0` (`@v1`) |

### One-Step CI Gate (`agent-vet-action@v1`)

```yaml
- uses: actions/checkout@v4
- uses: lostxiaoq/agent-vet-action@v1
  with:
    context-max-tokens: 8000
    min-grade: "B"
    sarif-output: agent-vet.sarif
    fail-on-error: "true"
```

---

## 🤝 Open-Source Contributions

Focused on reproducible, TDD-verified bug fixes in Python & TypeScript across MCP servers, coding-agent harnesses, and developer CLIs — including merged contributions to [`chigwell/telegram-mcp`](https://github.com/chigwell/telegram-mcp), [`WeftCut/WeftCut`](https://github.com/WeftCut/WeftCut), and [`deepcoldy/botmux`](https://github.com/deepcoldy/botmux).
