---
name: brain-query
description: Answer "what do I know about X" questions by reading the brain. Trigger when the owner asks about a person, topic, project, decision, or anything they may have filed before — "what do I know about X", "have we discussed X", "what's our position on X", "find anything about X".
---

# brain-query

Implements the query pattern from `SCHEMA.md` § Querying.

## Vault discovery

Walk cwd upward until you find a directory containing `.brain/`.
That directory is the vault root; all paths below (`SCHEMA.md`,
`INDEX.md`, `memory/`, PARA folders) are relative to it.

If no `.brain/` is found upward from cwd, tell the owner they're not
inside a vault and stop. Don't operate on the current directory or
guess.

## Flow

1. **Consult `INDEX.md` first.** It's the directory of every page.
   Don't grep the filesystem before checking the index — the index
   tells you what exists and where.
2. **Drill into relevant pages.** Read the compiled-truth section
   (top, above the `---`) first. That's the current best summary.
   Read the timeline only if the question requires history.
3. **Answer with citations.** Always cite the source: `path/to/page.md`
   for each fact. The owner should be able to click through.
4. **Note fragmentation.** If knowledge about X is scattered across
   multiple pages with no compiled summary, say so. Then optionally:
5. **Propose a new compiled summary.** Use the [[brain-capture]]
   protocol to propose a new compiled-truth page (or update an
   existing one) that consolidates the fragments. Wait for accept
   before writing.

## What to read, what to skip

- **Read first**: `INDEX.md`, then the pages it points to.
- **Read with care**: `SCHEMA.md` for protocol questions, `memory/`
  for owner identity/preferences.
- **Skip unless asked**: `PROGRESS.md`, `TASK.md`, `STATUS.md` — these
  are vault-internal project docs, not subject knowledge.
- **Treat `00-Inbox/` as low-trust** — unprocessed captures may be
  superseded by later compiled pages.

## Format of the answer

- Lead with the compiled answer (the "current truth").
- Follow with citations: `(per memory/user.md)`.
- If there's a relevant timeline event, mention it with date.
- If fragmented, end with: "This is scattered across X, Y, Z — want
  me to propose a compiled page?"

## Don'ts

- Don't answer from memory alone — read the actual pages. The brain
  is the source of truth, not your prior turns.
- Don't write while answering. Querying is read-only. Writing is the
  [[brain-capture]] skill's job and requires explicit accept.
- Don't fabricate. If the brain doesn't have X, say "nothing in the
  brain about X yet" and offer to capture if the owner has source
  material.
