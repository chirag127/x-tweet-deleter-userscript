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

Healthy output (verified 2026-12-07): `OK`.

## Confirm the two script copies match

```bash
cmp x-tweet-deleter.user.js x-tweet-deleter-userscript.user.js && echo SAME
```

Healthy output (verified 2026-12-07): `SAME`.

## Live check

See AGENTS.md "Test with sctl". Needs a signed-in browser; not run here.
