---
"claude-session-bus": patch
---

A mention now matches only the whole handle: `@alice-relay` no longer wakes `alice` or shows up in her `catchup`, and `@all-hands` is no longer read as `@all`. Safe to update while sessions are live: on-disk formats are unchanged and `bus wait` listeners pick the fix up immediately, while a streaming `bus listen` keeps the old matching until it is re-armed.
