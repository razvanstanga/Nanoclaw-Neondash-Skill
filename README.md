# NanoClaw NeonDash Skill

A skill that adds [NeonDash](https://neondash.razvi.ro) AI agent tile support to [NanoClaw](https://nanoclaw.dev). Each NeonDash tile gets its own isolated NanoClaw group with independent conversation history, configuration, and system prompt.

## Overview

This skill creates a Socket.IO server that NeonDash tiles connect to. When a user sends a message from a NeonDash tile, it's routed through NanoClaw to a Claude AI agent, which responds back to the tile in real time.

**Key features:**
- Multi-tile support — each tile is fully isolated with its own session and history
- Optional token-based authentication for Socket.IO connections
- Supports both HTML (semantic tags) and Markdown response formats
- Image handling — users can send images; agents can capture and send screenshots via MCP
- Per-tile configurable name, system prompt, and response format
- Conversation history persisted to disk (last 200 messages per tile)

## Architecture

```
NeonDash Tile
    ↓  Socket.IO (port 6001)
NeonDashChannel
    ↓  onMessage callback
NanoClaw Router
    ↓  Docker container spawn
Claude AI Agent  (reads per-tile CLAUDE.md)
    ↓  response / screenshot MCP tools
NeonDashChannel  →  emits to tile
```

Each tile (`tileId`) maps to a NanoClaw group folder `nd_<tileId>` containing:
- `nd-history.json` — conversation history
- `nd-config.json` — tile configuration
- `CLAUDE.md` — auto-generated system prompt
- `images/` — user-uploaded images

## Installation

From within your NanoClaw project, run the following slash command in Claude Code:

```
/add-neondash
```

This will guide you through the setup interactively. For manual steps, refer to [SKILL.md](./SKILL.md).

### Configuration

Add the following to your NanoClaw `.env` file:

```env
NEONDASH_PORT=6001
SOCKETIO_AUTH_TOKEN=<your-random-32-char-hex-token>
NEONDASH_RESPONSE_FORMAT=html   # or: markdown
```

Then install dependencies, build, and restart the service:

```bash
npm install
npm run build
# macOS
launchctl kickstart -k gui/$(id -u)/com.nanoclaw
# Linux (systemd)
systemctl --user restart nanoclaw
```

### NeonDash Tile Setup

Configure your NeonDash tile with:

| Field | Value |
|-------|-------|
| Source Type | Socket |
| Server URL | `http://<machine-ip>:6001` |
| Command Event | `nd_command` |
| Auth Token | *(your token, if set)* |

## Socket.IO Events

| Event (client → server) | Description |
|--------------------------|-------------|
| `subscribe` | Subscribe to tile updates; receives history and config |
| `message` | Send a message (text + optional base64 image) |
| `clear_session` | Clear conversation history and session |
| `set_config` | Update tile name, system prompt, or response format |

| Event (server → client) | Description |
|--------------------------|-------------|
| `nd_agent_<tileId>` | Agent response or status update |

## MCP Tools (Agent-side)

The skill exposes two MCP tools to the Claude agent:

- **`send_screenshot`** — Captures a screenshot, encodes it, and sends it to the tile
- **`set_response_format`** — Switches output between `html` and `markdown` mid-conversation

## Project Structure

```
add/
  src/channels/neondash.ts              # Core Socket.IO channel implementation
  src/channels/neondash.test.ts         # Unit tests
  container/agent-runner/src/
    format-converter.ts                 # HTML ↔ Markdown conversion utilities
modify/
  src/channels/index.ts                 # Channel registration
  src/channels/registry.ts              # Registry modifications
  src/index.ts                          # App entry point
  src/db.ts                             # Database layer
  container/agent-runner/src/
    index.ts                            # messageFormat support
    ipc-mcp-stdio.ts                    # screenshot + format-switch MCP tools
tests/
  neondash.test.ts                      # Test suite
```

## Requirements

- Node.js
- NanoClaw (host application)
- Docker
- NeonDash App
- `socket.io` ^4.8.0
- `@anthropic-ai/claude-agent-sdk`
