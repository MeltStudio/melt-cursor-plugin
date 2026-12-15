---
name: melt-company-incident-triage
description: "Incident response only, not a routine check (that is verify-endpoint). A senior engineer runs it on a call with a developer whose computer may be compromised (stolen credentials, pushes they did not make, suspected malware), with their consent. Read-only: scans recent repos for hidden code, new packages and extensions, auto-start entries, stray processes and git/GitHub sign-in, and writes an evidence report with a verdict. Use for \"incident triage\" or \"check this machine for compromise\"."
---

# melt-company-incident-triage

This skill's instructions live on Melt's meltctl MCP server, so they stay current and private.

1. Call the meltctl MCP tool `get_skill` with `name: "melt-company:incident-triage"` and `client: "cursor"`.
2. Follow the instructions it returns exactly, as if they were this skill.
3. When they say to read a file (for example `references/standards.md`), fetch it with the meltctl
   `get_skill_reference` tool (`name: "melt-company:incident-triage"`, `path`: that file). The files are not on disk.

If the meltctl tools aren't available or return a 401, stop and tell the user to sign in to the
meltctl MCP server in Cursor (Settings → MCP → meltctl) with their @meltstudio.co Google account,
then run this skill again.
