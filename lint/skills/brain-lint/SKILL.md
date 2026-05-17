---
name: brain-lint
description: Run vault health check via the installed brain-lint script. Use when the owner says "lint the brain", "check the vault", or asks for orphan / broken-link / format-violation reports.
---

# brain-lint

Run the installed lint script and surface the results to the owner.

## How

Run the script. Two install paths:

- **Installed via `brain plugin install lint`** (per-vault):
  `.brain/bin/brain-lint`
- **Installed via Claude `/plugin install brain-lint@brain-package`** (global):
  `${CLAUDE_PLUGIN_ROOT}/scripts/brain-lint`

Both behave identically. Pass `--vault <path>` to operate on a vault
that isn't in your cwd ancestry.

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
