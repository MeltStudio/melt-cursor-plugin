---
name: melt-dev-onboard
description: "Self-guided first week for new Melt developers: one lesson a day on the practice repo, ending with a first PR and a short quiz. Also grades a new hire's practice PR against its rubric. Use when someone says \"onboard me\", \"I'm new at Melt\", \"start my onboarding\", \"continue onboarding\", \"day 3 of onboarding\", or \"review this onboarding PR\"."
---

# melt-dev-onboard

This skill's instructions live on Melt's meltctl MCP server, so they stay current and private.

1. Call the meltctl MCP tool `get_skill` with `name: "melt-dev:onboard"` and `client: "cursor"`.
2. Follow the instructions it returns exactly, as if they were this skill.
3. When they say to read a file (for example `references/standards.md`), fetch it with the meltctl
   `get_skill_reference` tool (`name: "melt-dev:onboard"`, `path`: that file). The files are not on disk.

If the meltctl tools aren't available or return a 401, stop and tell the user to sign in to the
meltctl MCP server in Cursor (Settings → MCP → meltctl) with their @meltstudio.co Google account,
then run this skill again.
