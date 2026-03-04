# Intent: modify/container/agent-runner/src/ipc-mcp-stdio.ts

Add format-aware messaging and two new MCP tools:

1. Add import: `import { convertMessage, MessageFormat } from './format-converter.js';`

2. Add constant after the existing env var declarations:
   `const messageFormat = (process.env.NANOCLAW_MESSAGE_FORMAT || 'html') as MessageFormat;`

3. In `send_message`: call `convertMessage(args.text, messageFormat)` before writing the IPC file,
   and include `messageFormat` in the IPC data object.

4. Add `send_screenshot` tool between `cancel_task` and `register_group`:
   reads an image file at the given path, base64-encodes it server-side, wraps it in an HTML
   `<img>` tag, converts to the target format via `convertMessage`, and writes to the IPC messages
   directory. Keeps base64 data out of Claude's context window.

5. Add `set_response_format` tool between `send_screenshot` and `register_group`:
   writes a `set_neondash_format` IPC task file so the host's NeonDash channel can update the
   tile's `nd-config.json` and regenerate its `CLAUDE.md`. The agent calls this when the user
   asks to switch between HTML and Markdown formatting.
