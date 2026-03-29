# Intent: modify/src/index.ts

Three changes to `src/index.ts`:

1. Add `deleteSession` to the `./db.js` import list (alongside `setSession`).

2. Add `registerGroup` and `clearGroupSession` callbacks to the `channelOpts` object literal inside `main()`:
   - `registerGroup(jid, group)` — delegates to the existing `registerGroup()` function defined in the same file.
   - `clearGroupSession(folder)` — deletes the key from the `sessions` dict, calls `deleteSession(folder)` to remove the DB row, then calls `saveState()`.

3. Add `setNeonDashFormat` callback to the `startIpcWatcher()` call:
   - Finds the channel that owns the given folder JID (NeonDash channels own JIDs with `nd_` prefix).
   - If the channel has a `setGroupFormat` method, calls it with the folder and format.

All other code is unchanged.
