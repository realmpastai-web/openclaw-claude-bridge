# openclaw-claude-bridge

Bridge [Claude Code](https://claude.ai/code) and [OpenClaw](https://openclaw.ai) via the [Agent Client Protocol (ACP)](https://github.com/openclaw/acpx) using acpx.

```
┌──────────┐   ACP/stdio   ┌──────────────┐   ACP/stdio   ┌─────────────┐
│ OpenClaw │ ◄────────────► │  acpx bridge │ ◄────────────► │ Claude Code │
│ Gateway  │    JSON-RPC    │  (CLI client) │    JSON-RPC    │   (Agent)   │
└──────────┘                └──────────────┘                └─────────────┘
```

Let your OpenClaw agents delegate coding tasks to Claude Code — and vice versa — over a structured protocol instead of PTY scraping.

## Why?

- **Structured communication**: Tool calls, diffs, permission requests, and session state — not ANSI text scraping
- **Persistent sessions**: Multi-turn conversations that survive across invocations
- **Parallel workstreams**: Named sessions let you run multiple coding tasks simultaneously
- **Any direction**: OpenClaw → Claude Code, Claude Code → OpenClaw, or both

## Quick Start

```bash
# Clone
git clone https://github.com/realmpastai-web/openclaw-claude-bridge.git
cd openclaw-claude-bridge

# Setup (installs acpx, configures bridge)
bash scripts/setup.sh

# Test the bridge
acpx claude exec "what is 2+2"
acpx openclaw exec "list your active agents"
```

## Prerequisites

- **Node.js 18+**
- **Claude Code**: \`npm install -g @anthropic-ai/claude-code\`
- **OpenClaw**: Running gateway at \`127.0.0.1:18789\` (or adjust \`.acpxrc.json\`)

## Usage

### Send a task to Claude Code

```bash
acpx claude "fix the failing tests in src/"
```

### Send a task to OpenClaw

```bash
acpx openclaw "check the status of active cron jobs"
```

### One-shot (no session state)

```bash
acpx claude exec "summarize this repo in 3 lines"
```

### Persistent sessions

```bash
# Create a session
acpx claude sessions new --name refactor

# Multi-turn conversation
acpx claude -s refactor "find all deprecated API calls"
acpx claude -s refactor "now replace them with the v2 equivalents"
acpx claude -s refactor "run tests to verify nothing broke"

# Done
acpx claude sessions close refactor
```

### Parallel sessions

```bash
acpx claude -s bugfix "fix the memory leak in worker.ts"
acpx claude -s feature "add pagination to the users endpoint"
```

### Delegate from OpenClaw to Claude Code

```bash
./scripts/bridge.sh delegate "refactor the auth module and add tests"
```

### JSON pipeline (machine-readable output)

```bash
acpx --format json claude exec "list critical issues" | jq '.type'
```

## Configuration

### Project-level (\`.acpxrc.json\`)

```json
{
  "defaultAgent": "claude",
  "defaultPermissions": "approve-reads",
  "agents": {
    "openclaw": {
      "command": "openclaw acp --url ws://127.0.0.1:18789 --token-file ~/.openclaw/gateway.token"
    }
  }
}
```

### Global (\`~/.acpx/config.json\`)

Run \`acpx config init\` to create the template, or use \`scripts/setup.sh\`.

### OpenClaw Plugin

```bash
openclaw plugins install acpx
openclaw config set plugins.entries.acpx.enabled true
openclaw config set acp.enabled true
openclaw config set acp.backend acpx
openclaw config set acp.defaultAgent claude
```

Then from OpenClaw chat: \`/acp spawn claude --mode persistent --thread auto\`

## Permission Modes

| Flag | Behavior |
|------|----------|
| \`--approve-all\` | Auto-approve all file reads and writes |
| \`--approve-reads\` | Auto-approve reads, prompt for writes (default) |
| \`--deny-all\` | Deny everything (inspection only) |

## Architecture

acpx spawns ACP adapters as child processes communicating over stdio using NDJSON (JSON-RPC).

| Agent | Adapter | Wraps |
|-------|---------|-------|
| \`claude\` | \`claude-agent-acp\` | Claude Code |
| \`codex\` | \`codex-acp\` | Codex CLI |
| \`gemini\` | native | Gemini CLI |
| \`openclaw\` | native | OpenClaw ACP bridge |
| \`opencode\` | native | OpenCode |
| \`pi\` | \`pi-acp\` | Pi Coding Agent |

## Credits

Built on [acpx](https://github.com/openclaw/acpx) by the OpenClaw team. Inspired by [@steipete](https://x.com/steipete).

## License

MIT
