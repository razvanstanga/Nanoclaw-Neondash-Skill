# Intent: modify/container/agent-runner/src/ipc-mcp-stdio.ts

Add two MCP tools between the `cancel_task` tool and the `register_group` tool:

1. `send_screenshot` — reads an image file at the given path, base64-encodes it server-side,
   wraps it in an HTML `<img>` tag, and writes it to the IPC messages directory. Keeps base64
   data out of Claude's context window.

2. `set_response_format` — writes a `set_neondash_format` IPC task file so the host's NeonDash
   channel can update the tile's `nd-config.json` and regenerate its `CLAUDE.md` to use either
   HTML or Markdown formatting. The agent calls this when the user asks to switch formats.
