---
name: sketchpad-design
description: Build and edit designs in ExceedLoop Sketchpad over MCP: pages, sections, components, tokens and frames, with a render check after each change. Use when the user asks to design, mock up, lay out or restyle a screen or component in Sketchpad.
---

# Sketchpad design

Work in this loop: read, write, render, check. Keep each step small.

1. **Find the project.** `list_projects`, then `get_project` for ids, frames and sections. On a project with many pages pass `pageId` so the answer stays small.
2. **Read the design system first.** `get_tokens` (use `prefix`, for example `brand.color`) and the project's Components page. Use the project's tokens and components. If a part is missing, make it a component in the same project. Do not hard-code colours or sizes that a token already names.
3. **Write in small, atomic batches.** `apply_commands` is atomic and validated. Send one whole part per call (a section, a card, a nav bar). Use `create_page` and `add_section` for new pages and sections. These are tools, not `apply_commands` operations.
4. **Check the shape.** `describe_schema` explains node fields and command shapes. Every node has a `type` (FRAME, TEXT, RECTANGLE, INSTANCE, COMPONENT, CONNECTOR). `x` and `y` are relative to the parent. Token references use dots: `{brand.color.bg}`.
5. **Render and read back.** After a group of changes, `render` each affected frame (`nodeId`, scale 2; `nodeIds` renders up to 10 frames in one call). Read the PNG against the brief. Fix and render again. Do not report the work done without this check. If you cannot view images, use `render` with `format: "text"` and fix every finding.
6. **Keep the canvas clean.** No overlaps between sections, frames, titles or connector labels. Read the page bounds before you place a new part, put it to the right of or below existing parts, and size each section to hold its children with padding.
7. **Save a point you can return to.** `save_version` before a large change. `list_versions` and `restore_version` undo a bad one.

Prefer `get_nodes` (up to 50 ids) to repeated `get_node`, and one `apply_commands` batch to many single edits. Images: `upload_asset` for small files, `create_asset_upload_token` for large ones; both return a ready `fill`.

Hand back text: the frame ids you changed and what you checked. Do not paste images.
