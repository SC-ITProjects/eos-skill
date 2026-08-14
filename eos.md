---
description: End-of-session close-out — consolidate memory, push detail down to sub-files, update handoff, commit. Triggers on "close dance", "close out the session", "wrap up the session", "end of session".
---

Run the end-of-session close-out. Be concise and context-frugal: this usually runs when context is already low, so do the highest-value trimming first and don't over-explore.

1. MEMORY HYGIENE (the main job):
   - Open the auto-memory `MEMORY.md` index. Any entry longer than one line (>~200 chars) gets trimmed to a single pointer: `[Title](file.md) — short hook`. Move the removed detail INTO that memory's own `.md` file (create/append it), never leave detail in the index.
   - Prune RESOLVED / DEAD / superseded entries to one line, or delete the index line if fully obsolete (capture anything still useful in the per-file first).
   - If a memory file is itself huge, push its deep detail into a sub-file it links to. Keep always-apply behaviour rules; only push reference/history down.

2. PROJECT CLAUDE.md: if the current project's `CLAUDE.md` has grown, move detail / history / status into `docs/` or a sub-`CLAUDE.md` and leave a one-line pointer. Keep always-apply RULES inline; move only reference/history.

3. HANDOFF (workspace convention): mark yourself inactive in `~/claude-workspace/STATUS.md`, rewrite your `INTENT.md` section (what you finished + what's next), and overwrite `~/claude-workspace/NEXT.md` with a short "where I was / what to do next" bookmark.

4. COMMIT: commit the doc changes path-scoped with a clear message; never touch unrelated or other-session files. Memory files live outside git, so just save them. Push if the workspace convention calls for it.

5. Report a 3-5 line summary: what you consolidated, rough before/after size of MEMORY.md, and what's queued next.

CONSTRAINTS: this is cleanup, not new work. Move text, never lose it. No em dashes (house style). If context is very low, do step 1 (MEMORY.md) only and report what still needs doing.
