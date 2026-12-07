---
type: Reference
description: How the single-file X Tweet Deleter userscript is structured.
tags: [userscript, x, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `x-tweet-deleter.user.js`, `@grant none`, `@noframes`, matches x.com and twitter.com.

- Auth: `bearer()` reads `window.__INITIAL_STATE__`, then scans page HTML, then uses a built-in public web-client bearer. `x-csrf-token` is the `ct0` cookie; no cookie means an error.
- `ownUserId()`: session user id, else profile link handle plus `users/show.json`.
- `scan()`: pages `statuses/user_timeline.json` (count 200, `max_id` via BigInt minus 1) up to 3200 entries, filters by date range, keyword and reposts, stops at the From date or the cap. Builds the dry-run list only.
- `start()` / `runQueue()`: N workers (default 3, max 5) call `statuses/destroy/:id.json` with DELETE, 150-400 ms jitter. Pause and Stop flags are checked per item.
- `destroy()`: one retry after 2.2 s on 429 or 5xx.
- UI: draggable, resizable panel with a collapse chip. Alt+Shift+D toggles it, ignored while typing. An 800 ms URL poll re-mounts the panel after SPA navigation.
