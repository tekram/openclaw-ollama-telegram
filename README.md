# OpenClaw + Telegram + Ollama: Control Your Dev Machine From Your Phone

**100% local. 100% private. $0 LLM costs.**

Run shell commands, git workflows, and coding agents on your local machine — from Telegram on your phone. The local AI understands your intent and drives the right tools: `git` for version control, `pytest` for testing, `claude` for AI-powered coding, or any shell command you need.

The AI runs entirely on your hardware via [Ollama](https://ollama.com/). No data leaves your machine, no API keys to pay for, no cloud LLM subscriptions.

```
Phone (Telegram)
  → OpenClaw Gateway (your PC, localhost:18789)
    → Local LLM (Ollama, gpt-oss:20b)              ← free, private, on your hardware
      → git (status, commit, push, log, etc.)
      → shell (pytest, docker, npm, any command)
      → Claude Code CLI (code review, refactoring)  ← optional, paid
      → Codex CLI, OpenCode, Pi                     ← optional alternatives
    → Response back to Telegram
```

The local LLM acts as a **natural language router** — you describe what you want in plain English, and it translates that into the right tool calls. You don't need to remember exact commands.

## Why?

You're away from your desk but need to:
- Check `git status` or push a commit
- Run tests
- Ask an AI to fix a bug or review code
- Execute any shell command on your dev machine

Other solutions require cloud LLM APIs ($$$) or expose your code to third-party servers. This setup:

| | This Setup | Cloud-based alternatives |
|---|---|---|
| **LLM cost** | **$0** — Ollama runs locally | $20+/month per API |
| **Privacy** | **Everything stays on your machine** | Code sent to cloud APIs |
| **Internet required?** | Only for Telegram messages | Yes, for every LLM call |
| **Data retention** | **You control it all** | Varies by provider |
| **Speed** | Depends on your GPU/CPU | Depends on API latency |

> **Optional paid add-on:** If you want to use Claude Code or Codex as a coding agent (for complex refactoring, code review, etc.), those tools use their own API keys. But the core setup — running commands from Telegram via a local AI — is completely free.

## Hardware Requirements

gpt-oss:20b is a 20B parameter model (~13GB download). You need:

- **RAM**: 16GB minimum (model loads into RAM if no GPU)
- **GPU (recommended)**: Any GPU with 12GB+ VRAM for fast inference (NVIDIA, AMD, or Apple Silicon)
- **CPU-only**: Works but slower — expect 5-15 seconds per response depending on your CPU
- **Disk**: ~13GB free for the model

> Apple Silicon Macs (M1/M2/M3/M4) work particularly well — Ollama uses the unified memory efficiently. A MacBook with 16GB RAM handles this model comfortably.

## Prerequisites

| Tool | Install | Cost |
|------|---------|------|
| [Node.js](https://nodejs.org/) | Required for OpenClaw | Free |
| [Ollama](https://ollama.com/) | Local LLM runtime | Free |
| [OpenClaw](https://github.com/nicobailon/openclaw) | `npm install -g openclaw` | Free |
| Telegram Bot | Create via [@BotFather](https://t.me/BotFather) | Free |
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | Optional — for coding agent tasks | Paid (API key) |

## Setup

### 1. Install OpenClaw

```bash
npm install -g openclaw
openclaw setup          # Interactive wizard — connect Telegram bot here
openclaw doctor         # Verify everything works
```

### 2. Download the Right Model

```bash
ollama pull gpt-oss:20b    # ~13GB download
```

> **Why gpt-oss:20b?** Other models (qwen3-coder, deepseek-coder) call wrong tool names (`shell`, `run` instead of `exec`), causing every command to fail. gpt-oss:20b reliably uses the correct `exec` tool name that OpenClaw expects.

### 3. Configure OpenClaw

Edit `~/.openclaw/openclaw.json`. The critical sections:

```jsonc
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "ollama/gpt-oss:20b"        // Set as primary model
      },
      "models": {
        "ollama/gpt-oss:20b": {}                // MUST be in this whitelist!
      },
      "maxConcurrent": 4,
      "subagents": { "maxConcurrent": 8 }
    }
  },
  "models": {
    "providers": {
      "ollama": {
        "api": "ollama",                         // NOT "openai-completions"
        "apiKey": "ollama-local",
        "baseUrl": "http://127.0.0.1:11434",     // NO /v1 suffix
        "models": [
          {
            "id": "gpt-oss:20b",
            "name": "gpt-oss:20b",
            "reasoning": false,
            "input": ["text"],
            "contextWindow": 131072,
            "maxTokens": 16384,
            "cost": { "input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0 }
          }
        ]
      }
    }
  },
  "channels": {
    "telegram": {
      "botToken": "<YOUR_BOT_TOKEN>",            // From @BotFather
      "dmPolicy": "pairing",
      "enabled": true,
      "groupPolicy": "allowlist",
      "streamMode": "partial"
    }
  },
  "gateway": {
    "bind": "loopback",
    "mode": "local",
    "port": 18789
  }
}
```

A full example config is available at [`openclaw.example.json`](./openclaw.example.json).

### 4. Start the Gateway

```bash
openclaw gateway run --port 18789 --verbose
```

> **Important (Windows users):** Do NOT use `openclaw gateway start` — it uses Windows Scheduled Tasks which are unreliable (exits immediately, leaves zombie processes). Use `gateway run` instead.

> **Important (everyone):** Do NOT use `ollama launch openclaw` — it reverts your config to legacy mode with wrong API settings and a different model.

### 5. Test It

Send a message to your Telegram bot:

```
What is 2 + 2?
```

Then try a shell command:

```
Run git status in /path/to/your/project
```

Check the logs to confirm the right model is being used:

```bash
# Log location (varies by OS)
# Windows: C:\tmp\openclaw\openclaw-YYYY-MM-DD.log
# Linux/Mac: /tmp/openclaw/openclaw-YYYY-MM-DD.log
```

Look for: `agent model: ollama/gpt-oss:20b` and `tool=exec`

## Usage Examples

Just message your Telegram bot in plain English. The local LLM figures out which tool to call.

### Git — version control from your phone
```
What's the status of ~/my-project?
Show me the last 5 commits in ~/my-project
Push my changes in ~/my-project
Commit everything in ~/my-project with message "fix: login timeout"
```

### Shell — run any command
```
Run pytest -m unit in ~/my-project
Run docker ps
How much disk space do I have left?
```

### Coding Agents — AI-powered development (optional)
```
Use Claude Code to review the last 3 commits in ~/my-project
Use Claude Code to fix the login bug in ~/my-project
```

The [coding-agent skill](https://github.com/nicobailon/openclaw) bundled with OpenClaw handles routing to Claude Code, Codex, OpenCode, or Pi. These coding agents use their own API keys (paid), but the core command execution is 100% free via the local LLM.

### Multi-step workflows
```
Run git add -A && git commit -m "fix: typo" && git push in ~/my-project
Run npm install && npm run build in ~/my-project
```

## Config Gotchas

These are the issues we ran into getting this working, so you don't have to:

### 1. Model must be in the whitelist

Even if you set `agents.defaults.model.primary` to `"ollama/gpt-oss:20b"`, the model **also** needs to be in `agents.defaults.models`:

```json
"models": {
  "ollama/gpt-oss:20b": {}    // Without this, agent falls back to another model
}
```

### 2. API must be "ollama", not "openai-completions"

```json
"api": "ollama"              // Correct — native Ollama API with proper tool calling
"api": "openai-completions"  // Wrong — legacy mode, tools don't work properly
```

### 3. baseUrl must NOT have /v1

```
"baseUrl": "http://127.0.0.1:11434"       // Correct
"baseUrl": "http://127.0.0.1:11434/v1"    // Wrong
```

### 4. Stop gateway before editing configs

The running gateway overwrites `~/.openclaw/agents/main/agent/models.json` on startup. Always stop it first, edit, then restart.

### 5. Delete sessions after config changes

Cached sessions remember old model/tool configs:

```bash
rm ~/.openclaw/agents/main/sessions/*.jsonl
rm ~/.openclaw/agents/main/sessions/sessions.json
```

## Troubleshooting

### Model calls wrong tool names (shell, run instead of exec)
Wrong model is being used. Verify gpt-oss:20b is primary AND in the whitelist (see gotcha #1).

### "config reload skipped (invalid config)"
Old gateway process still running from a previous version. Find and kill it:

```bash
# Windows
powershell "Get-NetTCPConnection -LocalPort 18789 | Select-Object OwningProcess"
powershell "Stop-Process -Id <PID> -Force"

# Linux/Mac
lsof -i :18789
kill <PID>
```

Then restart: `openclaw gateway run --port 18789 --verbose`

### Gateway shows "stopped" or exits immediately (Windows)
Use `openclaw gateway run` instead of `openclaw gateway start`.

### Nuclear Reset

When nothing else works:

```bash
# 1. Kill any process on port 18789
# 2. Delete cached sessions
rm ~/.openclaw/agents/main/sessions/*.jsonl
rm ~/.openclaw/agents/main/sessions/sessions.json
# 3. Verify openclaw.json is correct
# 4. Fresh start
openclaw gateway run --port 18789 --verbose
```

## Key Files

| File | Purpose |
|------|---------|
| `~/.openclaw/openclaw.json` | Main config — models, channels, gateway |
| `~/.openclaw/agents/main/agent/models.json` | Agent model config (overwritten by gateway) |
| `~/.openclaw/agents/main/sessions/` | Session state cache (delete for fresh start) |
| Gateway logs | Check when things break |

## Privacy & Security

### What stays local

- **The LLM** — gpt-oss:20b runs entirely on your machine via Ollama. Your prompts, code, and command outputs never touch a cloud API.
- **The gateway** — runs on `localhost:18789` with `"bind": "loopback"`. Not exposed to the internet.
- **Your code** — never sent to any third-party service. The AI reads and executes locally.

### What goes over the internet

- **Telegram messages** — your prompts and responses travel through Telegram's servers (encrypted in transit). This is the only external service in the pipeline.
- **Coding agents (optional)** — if you choose to use Claude Code or Codex, those tools make their own API calls. The core setup doesn't require them.

### Recommendations

- Be mindful of destructive commands from Telegram (`rm -rf`, `git push --force`, etc.) — they execute with your user's permissions.
- Don't share your Telegram bot token or OpenClaw gateway token.
- Consider using `"dmPolicy": "pairing"` (default) so only you can interact with the bot.

## License

MIT
