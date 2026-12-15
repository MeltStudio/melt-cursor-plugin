---
name: melt-company-daily-report-reminders
description: Sends Slack DM reminders to people missing today's daily report in Melt Connect, after skipping anyone on a holiday in their country or out of office all day. Shows the list and sends only on your yes. For the People team, or a PM covering. Use for "daily reminders", "who hasn't reported", "recordar el daily".
---

# melt-company-daily-report-reminders

This skill's instructions live on Melt's meltctl MCP server, so they stay current and private.

1. Call the meltctl MCP tool `get_skill` with `name: "melt-company:daily-report-reminders"` and `client: "cursor"`.
2. Follow the instructions it returns exactly, as if they were this skill.
3. When they say to read a file (for example `references/standards.md`), fetch it with the meltctl
   `get_skill_reference` tool (`name: "melt-company:daily-report-reminders"`, `path`: that file). The files are not on disk.

If the meltctl tools aren't available or return a 401, stop and tell the user to sign in to the
meltctl MCP server in Cursor (Settings → MCP → meltctl) with their @meltstudio.co Google account,
then run this skill again.
