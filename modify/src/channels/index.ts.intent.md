# Intent: modify/src/channels/index.ts

Add `import './neondash.js';` under a `// neondash` comment at the end of the barrel file. This triggers the NeonDash channel's `registerChannel()` self-registration call on startup.

All existing channel comment-import blocks are preserved exactly.
