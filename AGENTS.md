# AGENTS.md — IADB Vault Instructions

This Obsidian vault is a **Second Brain** (Tiago Forte's methodology: **PARA** + **CODE**) used to manage content related to working contracts with the Inter-American Development Bank (IADB / BID). Any agent working here must follow these rules.

## 1. Vault structure (PARA)

| Folder | Purpose |
|---|---|
| `00 - Inbox/` | Capture. Everything new lands here first. Also the daily-notes folder (format `YYYY-MM-DD`). |
| `01 - Projects/` | Short-term efforts with a goal and an end/deadline (e.g. a specific contract, deliverable, proposal, consultancy engagement). |
| `02 - Areas/` | Ongoing responsibilities with no end date (e.g. finances/invoicing, IADB relationship management, professional development, compliance/admin). |
| `03 - Resources/` | Topics of ongoing interest / reference material (e.g. IADB policies, procurement rules, templates, technical references, methodologies). |
| `04 - Archive/` | Inactive items from the other three: completed or cancelled projects, areas no longer maintained, outdated resources. |

Folder numbering and names are fixed; do not rename or renumber them. Keep sub-folder nesting shallow (one level per project/area/topic is usually enough). Organize by **actionability**, not by type or by file format.

## 2. Creating notes

- **Every new note is saved in `00 - Inbox/`**, no exception, unless the user explicitly names another destination.
- Do not file notes into Projects/Areas/Resources/Archive on your own initiative. Moving happens only when the user asks (see §4).
- File names: descriptive, human-readable, in the language of the content, no leading numbers or dates unless it is a daily note. Avoid characters illegal in Obsidian/Windows paths (`\ / : * ? " < > |`, and `# ^ [ ]`).
- Format: Markdown with YAML frontmatter (see §3). Use `[[wikilinks]]` for links between notes, not Markdown links. Never break existing links; when renaming or moving a note, links keep working in Obsidian because they resolve by name, but verify no duplicate names are introduced.
- Preferred language: match the user's language in the request (Spanish or English); IADB official terms may stay in their original language.
- Never overwrite or delete an existing note without checking its contents first and confirming with the user.

## 3. Note conventions

Frontmatter template for new notes:

```yaml
---
created: YYYY-MM-DD
tags: []
status: inbox        # inbox | active | reference | archived
para:                # project | area | resource | archive (filled in when filed)
project:             # [[Project name]] — when relevant
---
```

- Start with a one-line summary or purpose, then the content. Prefer **progressive summarization**: keep the original text, and bold / highlight only the key passages when asked to distill.
- Capture only what **resonates or is useful** — be a curator, not a collector.
- Link generously to related notes (`[[...]]`) and, for projects, to the project's index note.
- Actionable items use Markdown task syntax: `- [ ] task` (add `📅 YYYY-MM-DD` for due dates).
- Tags are lowercase, hyphenated (`#iadb`, `#contract`, `#invoice`, `#meeting`).
- Do not store secrets, credentials, or personal/sensitive contract data beyond what the user supplied.

## 4. Pruning and filing ("prune" / "move notes where they belong")

When the user asks to prune the inbox or move notes to where they belong, apply PARA by **actionability** — ask of each note: *"In which active project is this most useful?"* and go through the list in this order:

1. **Project** — related to a current contract, deliverable or goal with an outcome/deadline → `01 - Projects/<Project name>/`
2. **Area** — related to an ongoing responsibility with a standard to maintain → `02 - Areas/<Area name>/`
3. **Resource** — a topic of interest or reference material that may be useful later → `03 - Resources/<Topic>/`
4. **Archive** — no longer relevant, finished, or inactive → `04 - Archive/`

Procedure:

1. List the notes in `00 - Inbox/` and read each one before deciding.
2. Propose the destination of each note in a short table (note → destination → reason). If a placement is ambiguous, ask the user; otherwise proceed when they have explicitly requested the move.
3. Move (do not copy) files with `mv`, preserving content and file names. Create the destination sub-folder if needed (e.g. `01 - Projects/<Contract name>/`).
4. Update frontmatter (`status`, `para`, `project`) to match the new location.
5. Check that wikilinks still resolve (no orphaned or duplicate names).
6. Report what moved where and anything left in the inbox and why.

Additional rules:
- Placeholder/starter notes (e.g. the default `Welcome.md`, empty notes) are **deleted only with user confirmation**.
- When a project finishes, move its whole folder to `04 - Archive/` (keep the folder intact). Resources and Areas are archived the same way when they become inactive.
- Items can move between folders over time (a Resource can become part of a Project, a Project into the Archive). Prefer the **most actionable** location.
- Daily notes stay in `00 - Inbox/` until their content is extracted and filed, then the daily note itself may be archived.
- Do not merge, rewrite, or summarize notes during pruning unless asked.

## 5. CODE workflow (Capture → Organize → Distill → Express)

- **Capture**: new content goes to the Inbox (§2).
- **Organize**: PARA filing on request (§4).
- **Distill**: when asked, produce summaries — highlight key points, add an executive summary at the top; keep the original below.
- **Express**: when asked, turn notes into deliverables (reports, proposals, emails, presentations) from the relevant project folder, citing the source notes via wikilinks.

## 6. Technical constraints

- Vault root: the directory containing this file. Do not modify `.obsidian/` (settings, plugins, workspace) unless explicitly asked.
- The `obsidian-git` community plugin is installed; the vault may be synced via Git. Do not run `git` commands or create `.git` metadata unless asked.
- Paths contain spaces (`00 - Inbox`): always quote them in shell commands.
- Use UTF-8 and LF line endings; do not create non-Markdown files (except attachments the user supplies) and put attachments next to the note that uses them or in the same project/resource folder.
- Keep this file and `CLAUDE.md` in the vault root; update them if the vault conventions change.
