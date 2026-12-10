---
type: Reference
description: Local commands for checking the userscript, with healthy output.
tags: [userscript, commands]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

There is no build, package.json or test suite.

## Syntax check

```bash
node --check x-tweet-deleter.user.js && echo OK
```

Healthy output (verified 2026-12-10): `OK`.

## Live check

See AGENTS.md "Test with sctl". Needs a signed-in browser; not run here.
