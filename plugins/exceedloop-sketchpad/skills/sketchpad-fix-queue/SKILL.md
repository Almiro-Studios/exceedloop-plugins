---
name: sketchpad-fix-queue
description: Work the Sketchpad fix queue: open Ask agent to fix requests and review comments on a design. Use when the user asks you to handle fixes, review comments or small edits that people filed in the Sketchpad editor.
---

# Sketchpad fix queue

People file "Ask agent to fix" requests in the editor. Take a whole batch in one session.

1. `list_fixes` for the project or page to see the open requests.
2. For each fix: `get_fix` (the comment and the screenshots), then `update_fix` with status `in-progress`.
3. Make the edit with `apply_commands`. Keep it as small as the request. Use the project's tokens and components.
4. `render` the changed frame and check it against the comment.
5. `update_fix` with status `done` and a short resolution: what you changed and on which node ids.

For plain review comments use `list_comments`, `reply_comment` and `resolve_comment`. Resolve a comment only after the change is rendered and checked. If a request is unclear, reply on the comment with one question and leave it open.
