---
name: sketchpad-live-demo
description: Present a Sketchpad design as a live walk-through with captions, revealing parts step by step. Use when the user asks to demo, present or walk through a design with viewers.
---

# Sketchpad live demo

Order matters.

1. `live_start`. Give the user the URL. The result lists the pages.
2. Prepare every graphic **hidden** with `apply_commands` (`visible: false`) before you invite viewers. Do not call `render` during the live view.
3. Show each step with **one** `live_control` call: `reveal: [ids]` (and `hide: [ids]`, at most 30 ids together), plus `follow` or `camera`, plus a `caption`. Use `wait: "settled"` so the call returns when the speech and animation of the step are done.
4. `live_manage` ends or manages the session.

Captions are narration for the viewers about the current step only. Do not write stage directions, replies to the user or status text. Hidden nodes stay readable by anyone with the link, so keep confidential or unreleased content out of them.
