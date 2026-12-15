---
name: melt-company-verify-endpoint
description: Verifies a computer you use for work (your laptop, or any other machine signed into GitHub, work email, Slack or client tools) against Melt's endpoint-security baseline, including how GitHub is signed in, then submits the result. Use when you say "run the endpoint check", "verify my laptop", "security self-check", "check my device", or are asked to attest your device.
---

# melt-company-verify-endpoint

This skill's instructions live on Melt's meltctl MCP server, so they stay current and private.

1. Call the meltctl MCP tool `get_skill` with `name: "melt-company:verify-endpoint"` and `client: "cursor"`.
2. Follow the instructions it returns exactly, as if they were this skill.
3. When they say to read a file (for example `references/standards.md`), fetch it with the meltctl
   `get_skill_reference` tool (`name: "melt-company:verify-endpoint"`, `path`: that file). The files are not on disk.

If the meltctl tools aren't available or return a 401, stop and tell the user to sign in to the
meltctl MCP server in Cursor (Settings → MCP → meltctl) with their @meltstudio.co Google account,
then run this skill again.
