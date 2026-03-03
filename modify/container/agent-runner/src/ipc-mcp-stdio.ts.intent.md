# Intent: modify/container/agent-runner/src/ipc-mcp-stdio.ts

Add the `send_screenshot` MCP tool between the `cancel_task` tool and the `register_group` tool.

The tool reads an image file at the given path, base64-encodes it server-side, wraps it in an
HTML `<img>` tag, and writes it to the IPC messages directory — identical to how `send_message`
works but for binary image files. This keeps base64 data out of Claude's context window.
