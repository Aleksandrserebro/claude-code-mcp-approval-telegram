# Claude Code MCP Approval Telegram

Control Claude Code from Telegram with **real MCP permission approval flow** — no terminal needed.

> Most projects use keystroke injection to approve Claude Code actions remotely. This project implements the official MCP permission protocol — and documents 7 bugs we found along the way.

## The Problem

When Claude Code wants to perform a dangerous action (delete a file, run a command), it stops and waits for approval. Most Telegram integrations handle this by injecting a `y` keypress into the terminal — a hack that:

- Requires Claude Code to be running in an open terminal
- Can't modify tool parameters before execution (`updatedInput`)
- Gives Claude Code no way to distinguish human approval from a script

We implemented the **official MCP permission protocol** instead.

## How It Works

```
Telegram → urich_api (FastAPI + WebSocket) → urich-daemon → Claude Code CLI → MCP Permission Server
                                                                                        ↓
                                                                             Telegram inline buttons ✅/❌
```

1. User sends a task from Telegram
2. Daemon spawns Claude Code on-demand (no open terminal required)
3. When Claude needs approval — MCP server sends inline buttons to Telegram
4. User taps ✅/❌ — typed response goes back to Claude Code via MCP protocol
5. Result streams back to Telegram in real time

## Key Difference from Other Projects

| Project | Approval approach | Terminal required |
|---|---|---|
| [ccgram](https://github.com/jsayubi/ccgram) | keystroke injection | Yes |
| [claude-telegram-relay](https://github.com/godagoo/claude-telegram-relay) | none (YOLO mode) | No |
| [OpenACP](https://github.com/Open-ACP/OpenACP) | none | Partial |
| **this project** | MCP permission protocol | **No** |

## 7 Bugs We Found in MCP Permission Protocol

While implementing the approval flow, we hit 7 undocumented issues. Documenting them here so others don't have to.

### Bug 1: `updatedInput` is required in Allow response

Claude Code validates MCP responses with Zod. `{"behavior": "allow"}` throws `ZodError: expected record, received undefined`.

```python
# Wrong
{"behavior": "allow"}

# Correct
{"behavior": "allow", "updatedInput": tool_input}
```

Related open issue: [#22710](https://github.com/anthropics/claude-code/issues/22710)

---

### Bug 2: `"approve"` is not a valid behavior — must be `"allow"`

Intuitive naming breaks silently. Claude Code expects the exact string `"allow"`.

```python
behavior_map = {"approve": "allow", "deny": "deny"}
behavior = behavior_map.get(behavior, behavior)
```

---

### Bug 3: Tool input is under `"input"` key, not `"tool_input"`

Claude Code passes tool arguments under `"input"`, not `"tool_input"` as one might expect from the schema naming.

```python
# Wrong
args.get("tool_input", {})

# Correct
args.get("input", {})
```

---

### Bug 4: Empty PreToolUse hook command blocks all tools

A settings file with `{"command": ""}` in a PreToolUse hook causes every tool call to fail on Windows. The fix: remove the hook entirely or don't write it if the command is empty.

Related open issue: [#15897](https://github.com/anthropics/claude-code/issues/15897)

---

### Bug 5: `task_id` race condition in approval flow

MCP callback can arrive before stream-json events are parsed → `task_id` is empty → approval never reaches Telegram.

Fix: track `_current_task_id` in the event loop, set at task start, use as fallback in approval handler.

---

### Bug 6: `uvicorn reload=True` drops WebSocket connection

Uvicorn hot-reload restarts the process and tears down the daemon's WebSocket connection.

```python
reload = os.getenv("DEV", "0") == "1"
```

---

### Bug 7: `message` is required in Deny response

Same Zod validation issue as Bug 1. `{"behavior": "deny"}` fails.

```python
{"behavior": "deny", "message": "Rejected by user"}
```

---

## Architecture Components

- **urich_api** — FastAPI gateway, WebSocket endpoint, Telegram webhook handler
- **urich-daemon** — background process, spawns Claude Code on-demand, WebSocket client
- **mcp_server.py** — stdio JSON-RPC 2.0 MCP permission server
- **approval_server.py** — local HTTP IPC on `127.0.0.1:18999`
- **stream_session.py** — chunk buffering, `editMessageText` at 1 req/sec

## Status

Work in progress. Code will be published when it's ready for others to run.

## Related Issues

- [#22710 — ZodError in Tool Permission Validation (updatedInput undefined)](https://github.com/anthropics/claude-code/issues/22710)
- [#15897 — updatedInput PreToolUse response does not work with multiple hooks](https://github.com/anthropics/claude-code/issues/15897)
- [#33106 — PreToolUse hook deny not enforced for MCP server tool calls](https://github.com/anthropics/claude-code/issues/33106)
- [#37505 — Permission prompts not visible when interacting via Telegram MCP plugin](https://github.com/anthropics/claude-code/issues/37505)

## Author

[@Aleksandrserebro](https://github.com/Aleksandrserebro)
