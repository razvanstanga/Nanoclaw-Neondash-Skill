# Intent: modify/container/agent-runner/src/index.ts

Add `messageFormat` support so NeonDash tiles can choose between HTML and Markdown responses:

1. Add `messageFormat?: 'html' | 'markdown'` field to `ContainerInput` interface.

2. Add `messageFormat?: 'html' | 'markdown'` field to `ContainerOutput` interface.

3. After parsing stdin in `main()`, if `containerInput.messageFormat` is not set, read it from
   `/workspace/group/nd-config.json` (field `messageFormat`). Fall back to `'html'` if the file
   doesn't exist or can't be parsed.

4. Pass `NANOCLAW_MESSAGE_FORMAT: containerInput.messageFormat || 'html'` to the MCP server env
   inside the `mcpServers.nanoclaw.env` block.

5. Include `messageFormat: containerInput.messageFormat` in the `writeOutput` call inside the
   `message.type === 'result'` branch so the host can forward the format back to the channel.

All other code is unchanged.
