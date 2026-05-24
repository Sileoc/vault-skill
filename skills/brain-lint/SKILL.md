---
name: brain-lint
description: Run vault health check via the installed brain-lint script. Use when the owner says "lint the brain", "check the vault", or asks for orphan / broken-link / format-violation reports.
---

# brain-lint

Run the installed lint script and surface the results to the owner.

## Vault discovery

Walk cwd upward until you find a directory containing `.brain/`.
That directory is the vault root; the script auto-discovers it the
same way, so just run it from inside the vault (or any subdirectory).

If no `.brain/` is found upward from cwd, tell the owner they're not
inside a vault and stop. Don't guess.

## How

Run the script:

```
${CLAUDE_PLUGIN_ROOT}/scripts/brain-lint
```

It walks up from cwd to find the vault root. To target a vault
outside cwd ancestry, pass `--vault <path>`.

The script exits non-zero when there are issues. Do not auto-fix.
Per the brain's working principle (`SCHEMA.md` § Capture protocol),
propose fixes as diffs and wait for explicit accept before writing.

## Output to surface

- Orphan pages (on disk but not in `INDEX.md`)
- Stale INDEX entries (in `INDEX.md` but missing on disk)
- Format violations (compiled-truth pages missing `---` or `## Timeline`)
- Broken `[[wikilinks]]`

For each category, group by likely fix:
- Orphans → propose INDEX entries (need a one-line summary; ask the owner if unclear)
- Stale entries → propose INDEX removal or relocate the file
- Format violations → propose adding the missing separator/section
- Broken wikilinks → propose either creating the target page or fixing the link target
