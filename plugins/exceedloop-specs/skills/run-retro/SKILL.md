---
name: run-retro
description: End-of-run retrospective for one agent thread: find what to do differently and write each lesson to a skill patch, Project Awareness, memory or a Plan. Use at the end of a run or when the user says retro.
---

# run-retro

This is a pointer. The live version is kept in ExceedLoop Specs, so it never goes stale.

1. Call `skill_download("run-retro")` on the ExceedLoop Specs MCP server (`exceedloop-specs`) and follow the downloaded skill.
2. If the Specs MCP tools are missing, the server is down or the call fails, tell the user in one line and continue with the task. Specs is never a blocker.
