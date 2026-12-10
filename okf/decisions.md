---
type: Reference
description: Design decisions visible in the X Tweet Deleter code and AGENTS.md.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Single file, no dependencies, no build, so the raw `main` URL is the install and update URL.
- API first: uses the same v1.1 endpoints the site uses, not DOM clicking.
- Dry run first, one confirm: scan never deletes; Delete N is the only trigger.
- Bounded load: 3 workers by default, jitter, one retry on 429/5xx, then log and skip.
- Settings persist in localStorage so they survive reloads.
- Keep only `x-tweet-deleter.user.js` at the repo root (referenced by `@downloadURL`, `@updateURL`, and the userscripts catalog); the redundant `x-tweet-deleter-userscript.user.js` copy was removed.
