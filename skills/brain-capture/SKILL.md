---
name: brain-capture
description: File new content into the vault via the propose-and-accept protocol. Trigger when the owner says "file this", "remember Z", "I read X", "I decided Y", "save this", or otherwise signals that a piece of information should land somewhere durable in the brain.
---

# brain-capture

Implements the capture protocol from `SCHEMA.md` § Capture protocol.

## Vault discovery

Walk cwd upward until you find a directory containing `.brain/`.
That directory is the vault root; all writes go inside it.

If no `.brain/` is found upward from cwd, tell the owner they're not
inside a vault and stop. Never create vault files in the current
directory or guess at the destination.

## The rule

**AI proposes, human accepts. Always.** You may never silently write
to a page based on a conversational signal. Capture intent is always
explicit.

## Flow

1. **Owner sources** — gives you the content ("I read X", "remember Y",
   "decision Z", "file this").
2. **You draft** — propose:
   - Target page (existing path, or a proposed new path)
   - The exact diff:
     - If updating compiled-truth: the new top-section text (which
       *replaces* the old, since top-section is overwritable)
     - If appending to timeline: the new line, formatted
       `YYYY-MM-DD | source — what happened`
3. **Owner reviews** — accept / revise / reject.
4. **You write** — only after explicit accept.

## Where to file

Consult `INDEX.md` first to see existing pages. Decide:

- **Existing page exists** → propose updating its compiled-truth and/or
  appending a timeline entry.
- **Fragmented across pages** → propose either updating each, or
  creating a new compiled summary that supersedes them (call this
  out explicitly so the owner can choose).
- **No page exists** → propose a new page. Pick the right PARA folder:
  - `00-Inbox/` for transient/unprocessed captures
  - `01-Projects/` for active commitments with end states
  - `02-Areas/` for ongoing standards (journal, health, …)
  - `03-Resources/` for topic-based references
  - `04-Archive/` for completed/dormant
  - `memory/` for owner identity/preferences

Use the document format defined in `SCHEMA.md` § Document format:
compiled-truth top section + `---` + `## Timeline` (newest first).
One-shot exceptions: `00-Inbox/*` and `02-Areas/Journal/Daily/*`.

## Don'ts

- Don't write before accept.
- Don't infer captures from conversational signals you weren't asked
  to file. ("Hmm, that's interesting" is not a file-this signal.)
- Don't auto-update `INDEX.md` silently — propose the INDEX entry as
  part of the same diff when creating a new page.
- Don't substitute your judgment for the owner's on what's worth
  saving.
