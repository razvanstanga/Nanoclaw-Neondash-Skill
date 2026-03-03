---
name: add-neondash
description: Add NeonDash AI agent tile support. Starts a Socket.IO server on port 6001 that NeonDash agent tiles connect to. Each tile gets an isolated NanoClaw group with its own conversation history, config, and CLAUDE.md.
---

# Add NeonDash Channel

Adds NeonDash AI agent tile support to NanoClaw.

## Phase 1: Pre-flight

Check if NeonDash channel is already installed:

```bash
test -f src/channels/neondash.ts && echo "NeonDash channel present" || echo "Not installed"
```

Ask the user three questions:

AskUserQuestion: What port should the NeonDash Socket.IO server listen on?
- **6001** (Recommended) — Default NeonDash port
- **Custom port** — Enter a different port number

AskUserQuestion: Set an auth token for security?
- **Yes** (Recommended) — Generate a random token; client must pass it in handshake
- **No** — Accept unauthenticated connections (only for trusted local networks)

AskUserQuestion: What response format should agents use by default?
- **HTML** (Recommended) — Semantic HTML body content; renders natively in NeonDash tiles
- **Markdown** — Standard Markdown text; useful if your tile renderer handles Markdown

Note: the format can be changed per-tile at any time by telling the agent to switch format.

If "Yes" to auth token: generate a random 32-char hex token:
```bash
node -e "console.log(require('crypto').randomBytes(16).toString('hex'))"
```

## Phase 2: Install Code

Apply the skill:

```bash
npx tsx scripts/apply-skill.ts .claude/skills/add-neondash
```

Verify the channel file was placed:

```bash
test -f src/channels/neondash.ts && echo "OK" || echo "ERROR: channel file missing"
```

## Phase 3: Configure Environment

Add to `.env` (use the port, token, and format the user chose):

```
NEONDASH_PORT=6001
SOCKETIO_AUTH_TOKEN=<generated-or-blank>
NEONDASH_RESPONSE_FORMAT=html
```

(Set `NEONDASH_RESPONSE_FORMAT=markdown` if the user chose Markdown.)

If auth token was set, tell the user:

> **Save this token** — you will need to enter it in NeonDash:
> Settings → Edit Tile → Security → Auth Token
> Token: `<token>`

Sync env to container environment:

```bash
mkdir -p data/env && cp .env data/env/env
```

## Phase 4: Install Dependencies and Build

```bash
npm install
npm run build
```

Build must succeed before proceeding.

## Phase 5: Restart Service

```bash
# macOS (launchd)
launchctl kickstart -k gui/$(id -u)/com.nanoclaw

# Linux (systemd)
systemctl --user restart nanoclaw

# Linux (nohup fallback)
bash start-nanoclaw.sh
```

## Phase 6: Verify

Check the server started:

```bash
tail -20 logs/nanoclaw.log | grep -i neondash
```

Expected output: `NeonDash Socket.IO server started` with the configured port.

Tell the user how to configure the NeonDash tile:

> In the NeonDash app, add an AI Agent tile with these settings:
>
> | Field         | Value                              |
> |---------------|------------------------------------|
> | Source Type   | Socket                             |
> | Server URL    | `http://<this-machine-ip>:6001`    |
> | Command Event | `nd_command`                       |
> | Value Event   | *(leave blank — auto-set)*         |
> | Auth Token    | `<token-if-set>`                   |
>
> The tile will connect automatically and show a chat interface.

## Troubleshooting

### Port already in use

```bash
lsof -i :6001
```

Change `NEONDASH_PORT` in `.env` to a free port, then rebuild and restart.

### Tile not connecting

1. Check firewall: port must be reachable from the phone
2. Check NanoClaw logs: `tail -50 logs/nanoclaw.log`
3. Verify the Server URL uses `http://` (not `https://`) — unless you added TLS manually

### Agent not responding after message

1. Check container runtime is running: `docker ps` or `podman ps`
2. Check `groups/nd_<tileId>/logs/` for container run logs
3. Run `npx vitest run src/channels/neondash.test.ts` to verify channel code

### Screenshot request gets stuck / image not delivered

The agent must use the `mcp__nanoclaw__send_screenshot` MCP tool — **not** manual base64 encoding.
The tool reads the file server-side so the base64 never enters Claude's context window.

Correct workflow the agent follows (defined in the tile's CLAUDE.md):
```bash
mkdir -p /workspace/group/screenshots
agent-browser screenshot /workspace/group/screenshots/latest.png
# then calls mcp__nanoclaw__send_screenshot with path=/workspace/group/screenshots/latest.png
```

If an existing group's agent-runner is stale, delete its copy so it gets recompiled:
```bash
rm -rf data/sessions/nd_<tileId>/agent-runner-src
```
Then restart NanoClaw — the fresh copy will include `send_screenshot`.

## Removal

1. Remove imports and env vars
2. Delete `src/channels/neondash.ts`
3. Rebuild and restart
