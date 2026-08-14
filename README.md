# /eos — end-of-session close-out for Claude Code

A slash command for [Claude Code](https://claude.com/claude-code) that closes out a session cleanly: trims the memory index, pushes detail down into per-topic files, updates any handoff notes, and commits.

## Install

Drop `eos.md` into your `~/.claude/commands/` directory:

```bash
curl -o ~/.claude/commands/eos.md https://raw.githubusercontent.com/SC-ITProjects/eos-skill/main/eos.md
```

Then run `/eos` at the end of a session.

## Notes

- Step 1 (memory hygiene) works out of the box if you're using Claude Code's auto-memory (`MEMORY.md` index + per-topic files).
- Step 3 (handoff) references `STATUS.md` / `INTENT.md` / `NEXT.md` files in a shared workspace — that's an optional multi-machine convention. Delete or adapt that step if you don't use one.
- Step 4 commits doc/memory changes with git. Skip or adapt if your setup differs.
