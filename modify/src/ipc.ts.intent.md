# Intent: modify/src/ipc.ts

Two changes to `src/ipc.ts`:

1. Add optional `setNeonDashFormat?(folder: string, format: 'html' | 'markdown'): void` to the `IpcDeps` interface.

2. Add a `case 'set_neondash_format':` branch in `processTaskIpc()`:
   - Validates `data.format` is `'html'` or `'markdown'`.
   - Calls `deps.setNeonDashFormat?.(sourceGroup, data.format)` if valid.
   - Logs a warning for invalid format values.

3. Add `format?: string` to the `data` parameter type of `processTaskIpc()` so the new `data.format` access compiles.

All other code is unchanged.
