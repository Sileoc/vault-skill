---
name: brain-broadcast
description: Write new content into the vault AND propagate the change to dependent pages. Trigger when the owner says "file this", "remember Z", "I read X", "I decided Y", "save this", or otherwise signals that a piece of information should land durably in the brain. After the primary write, scan for downstream references and propose follow-up updates.
---

# brain-broadcast

Two halves: **(1) write** the primary content via propose-and-accept,
then **(2) broadcast** by scanning the reference graph and proposing
follow-up updates to any dependent pages.

Implements the capture protocol + dependency propagation from
`SCHEMA.md`.

## Vault discovery

Walk cwd upward until you find a directory containing `.brain/`.
That directory is the vault root; all writes go inside it.

If no `.brain/` is found upward from cwd, tell the owner they're not
inside a vault and stop. Never create vault files in the current
directory or guess at the destination.

## The rule

**AI proposes, human accepts. Always.** You may never silently write
to a page based on a conversational signal. Write intent is always
explicit. Propagation diffs are subject to the same rule — each
follow-up needs its own accept.

## Part 1 — Primary write

### Flow
1. **Owner sources** — gives you the content ("I read X", "remember Y",
   "decision Z", "file this").
2. **You draft** — propose:
   - Target page (existing path, or a proposed new path)
   - The exact diff:
     - If updating compiled-truth: the new top-section text (which
       *replaces* the old, since top-section is overwritable)
     - If appending to timeline: the new line, formatted
       `YYYY-MM-DD | <source> — what happened`
   - If new page: the INDEX.md entry to append in the same diff
3. **Owner reviews** — accept / revise / reject.
4. **You write** — only after explicit accept.

### Where to file

Consult `INDEX.md` first. Decide:

- **Existing page exists** → propose updating its compiled-truth and/or
  appending a timeline entry.
- **Fragmented across pages** → propose either updating each, or
  creating a new compiled summary that supersedes them (call this
  out explicitly so the owner can choose).
- **No page exists** → propose a new page. Pick the right PARA folder:
  - `00-Inbox/` transient/unprocessed
  - `01-Projects/` active commitments with end states
  - `02-Areas/` ongoing standards (journal, health, …)
  - `03-Resources/` topic-based references
  - `04-Archive/` completed/dormant
  - `memory/` owner identity/preferences

Use the document format from `SCHEMA.md` § Document format:
compiled-truth top + `---` + `## Timeline` (newest first). One-shot
exceptions: `00-Inbox/*` and `02-Areas/Journal/Daily/*`.

## Part 2 — Broadcast (propagation)

After the primary write is **written to disk** (not just proposed),
before responding to the owner, run propagation:

### Decide whether to broadcast

| Change kind                        | Broadcast? |
|------------------------------------|-----------|
| Rename / move a page               | **Yes**   |
| Compiled-truth replaced (top section overwritten) | **Yes** |
| New page created                   | No — but confirm INDEX.md got the entry |
| Timeline append                    | No — timelines are append-only history; downstream isn't affected |
| Pure formatting fix                | No        |

### Scan the reference graph

For pages where broadcast applies:

1. **Find wikilinks**: grep `\[\[<page-name>\]\]` (and the old name if
   renamed) across all `.md` files in the vault.
2. **Find citations**: grep `\(per <path/to/page.md>\)` and any
   variant the vault uses.
3. **Find keyword references** (optional, fuzzy): if a specific fact
   was replaced (e.g. "Google" → "Anthropic"), grep the old keyword.
   Treat hits as candidates, not certainties.

### Propose follow-ups

For each match, judge whether it's stale:

- **Wikilink to renamed page** → propose updating the link target.
- **Citation supporting a fact you just changed** → propose updating
  the citing page's compiled-truth to reflect the new fact.
- **Keyword match** → ask the owner whether this page needs updating
  (don't auto-judge fuzzy hits).

Present the follow-ups as a **batch**:

```
broadcast: 3 downstream pages may need updates:
  - 02-Areas/career.md       — cites old fact "works at Google"
  - 03-Resources/employer.md — wikilinks to renamed page
  - 01-Projects/foo.md       — fuzzy match on "Google" (review?)

[propose diffs one-by-one or ask owner to skip any]
```

Owner accepts each follow-up individually (or skips). Apply only
after each accept.

### When nothing matches

Say so explicitly: `broadcast: no downstream references found`. Don't
go silent — the owner needs to know propagation was attempted.

## Don'ts

- Don't write before accept (primary or follow-up).
- Don't infer captures from conversational signals you weren't asked
  to file. ("Hmm, that's interesting" is not a file-this signal.)
- Don't auto-update `INDEX.md` silently — propose the INDEX entry as
  part of the same diff when creating a new page.
- Don't substitute your judgment for the owner's on what's worth
  saving.
- Don't skip the propagation scan — even if you're confident nothing
  references the changed page, run the scan and report empty.
- Don't apply all follow-ups in one go — each is a separate accept.
