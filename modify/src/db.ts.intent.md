# Intent: modify/src/db.ts

Add a `deleteSession` export immediately after `setSession` (around line 517):

```typescript
export function deleteSession(groupFolder: string): void {
  db.prepare('DELETE FROM sessions WHERE group_folder = ?').run(groupFolder);
}
```

This is called by the `clearGroupSession` callback in `src/index.ts` when a NeonDash tile clears its conversation. All other code is unchanged.
