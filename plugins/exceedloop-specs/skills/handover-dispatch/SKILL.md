---
name: handover-dispatch
description: Send read or implementation work to ExceedLoop Specs handover workers: create, body, ready, check and collect results. Use when you dispatch work to workers instead of running it in this session.
---

# handover-dispatch

This is a pointer. The live version is kept in ExceedLoop Specs, so it never goes stale.

1. Call `skill_download("handover-dispatch")` on the ExceedLoop Specs MCP server (`exceedloop-specs`) and follow the downloaded skill.
2. If the Specs MCP tools are missing, the server is down or the call fails, tell the user in one line and continue with the task. Specs is never a blocker.
