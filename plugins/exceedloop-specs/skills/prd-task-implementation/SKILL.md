---
name: prd-task-implementation
description: Implement an approved Plan task list in ExceedLoop Specs: readiness, build order, quality gates and task tick sync. Use when a Plan is approved, on go, or when open tasks exist.
---

# prd-task-implementation

This is a pointer. The live version is kept in ExceedLoop Specs, so it never goes stale.

1. Call `skill_download("prd-task-implementation")` on the ExceedLoop Specs MCP server (`exceedloop-specs`) and follow the downloaded skill.
2. If the Specs MCP tools are missing, the server is down or the call fails, tell the user in one line and continue with the task. Specs is never a blocker.
