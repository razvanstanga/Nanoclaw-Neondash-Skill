# Intent: modify/src/channels/registry.ts

Add two optional callbacks to `ChannelOpts`:

- `registerGroup?(jid, group)` — allows channels to dynamically register NanoClaw groups at runtime. NeonDash uses this to auto-register a tile as a group on the first `subscribe` command.
- `clearGroupSession?(folder)` — clears the in-memory session dict entry and deletes the DB session row for a given group folder. NeonDash uses this when the user taps "Clear conversation".

Both fields are optional so all existing channels compile without changes.
