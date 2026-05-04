# backdoor — AI-Accessible App Skill for Claude Code

A Claude Code skill that wires up any app so AI agents can fully operate it: find their way around, take actions, verify results, and diagnose problems without human help.

## What it does

Most apps are built for humans. Buttons have visual labels, errors show toasts, and pages prove they loaded by looking right. AI agents work differently — they need stable IDs to find elements, machine-readable error messages to self-correct, and structured endpoints to verify that operations succeeded.

This skill gives you a 40-minute checklist to close that gap. It covers four layers:

| Layer | What it gives AI |
|---|---|
| **Discoverability** | A map of every page, stable `data-testid` labels on all UI elements, and typed schemas on every API response |
| **Operability** | An MCP server so Claude can call any endpoint as a tool, self-describing error messages with recovery hints, and auth that works for both browser and agent |
| **Verifiability** | A smoke test that checks data actually loaded (not just that the page appeared), a `/api/smoke-test` health endpoint, and a `/api/verify/{operation}` pattern for confirming writes succeeded |
| **Troubleshooting** | `/api/health` and `/api/health/detailed` with per-subsystem status and suggested next steps, structured JSON logs with a queryable `/api/logs` endpoint, and a `/api/debug/state` runtime snapshot |

## Install

### Option A — copy manually

```bash
mkdir -p ~/.claude/skills/backdoor
curl -o ~/.claude/skills/backdoor/SKILL.md \
  https://raw.githubusercontent.com/fredhead88/backdoor/main/SKILL.md
```

### Option B — clone

```bash
git clone https://github.com/fredhead88/backdoor ~/.claude/skills/backdoor
```

Claude Code auto-discovers skills in `~/.claude/skills/`. No registration step needed — the skill is available immediately after the file is in place.

## Usage

In any Claude Code session, just ask:

> "Make this app AI-accessible"
> "Add AI hooks to this project"
> "Set up agent-browser for this app"
> "Make this easier to troubleshoot with AI"

Claude will invoke the skill and walk through the four-layer checklist with you.

You can also invoke it explicitly:

```
/backdoor
```

## What's in the skill

The [`SKILL.md`](./SKILL.md) file is the skill itself. It contains:

- Step-by-step setup instructions for each of the four layers
- Copy-pasteable code for every pattern (FastAPI, Next.js App Router, nginx, Playwright)
- A 30-item master checklist
- A pitfalls table covering the 10 most common failure modes

## Stack

The skill targets:
- **Backend:** FastAPI (Python), `fastapi-mcp >= 0.4.0`, `structlog`
- **Frontend:** Next.js App Router, React, TanStack Query, Zustand
- **Infrastructure:** nginx (SSE proxy config included)
- **Testing:** Playwright, or shell + curl + jq for lightweight smoke tests

The patterns generalize to other stacks — the concepts (health endpoints, `data-testid`, structured errors, MCP) are not framework-specific.

## The four layers in plain English

**Finding things:** The app publishes a map of itself and puts stable labels on every button and table. AI finds elements by label, not by fragile CSS selectors or visual position.

**Doing things:** The app is wired as an MCP server so Claude can call any API directly as a tool. Each tool explains when to use it and what valid inputs look like. Bad inputs return errors with explicit recovery hints.

**Checking if it worked:** A smoke test hits every page and API, confirms real data loaded, and writes a structured JSON report. After any write operation, AI can call a verify endpoint to get proof it succeeded.

**Figuring out what broke:** Health endpoints tell AI which subsystem failed and what to try next. Logs are structured so AI can search by service and error type. A debug snapshot shows live system state — queue depths, active requests, recent errors.

## License

MIT
