# CLAUDE.md

@AGENTS.md

## Claude Code specifics

- The instructions in `AGENTS.md` (imported above) are the single source of truth for this vault. Edit them there, not here, to avoid drift.
- Create new notes with the Write tool directly in `00 - Inbox/`; use Bash `mv` (with quoted paths) only for pruning/filing when the user asks.
- Before moving or deleting notes, read them (Read tool) and show a short plan table; don't ask about the obvious cases once the user has requested the prune.
- Never save notes outside the vault root, and never write to `.obsidian/`.
