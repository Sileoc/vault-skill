# vault-skill

A Claude Code plugin bundling three skills for personal note-taking
brains (Karpathy-style LLM Wiki on PARA-organized markdown vaults).

## What's inside

- **brain-query** — answer "what do I know about X" by reading
  `INDEX.md` first, then the relevant pages, with citations.
- **brain-lint** — vault health check: orphans, stale INDEX, format
  violations, broken `[[wikilinks]]`. Runs the bundled
  `scripts/brain-lint` Python script. Proposes fixes, never auto-fixes.
- **brain-broadcast** — write new content + propagate downstream:
  after a primary write is accepted, scans the reference graph
  (wikilinks, citations, keywords) and proposes follow-up edits to
  any dependent pages. AI proposes, human accepts each one.

All three skills auto-discover the vault by walking cwd upward
looking for a `.brain/` directory. No configuration needed.

## Install

```
/plugin marketplace add Sileoc/vault-skill
/plugin install vault-skill
```

The three skills become available everywhere; they activate when you
mention the right trigger phrases inside a directory that is (or is
under) a vault marked by `.brain/`.

## Paired with

[`vault-template`](https://github.com/Sileoc/vault-template) — the
PARA folder scaffold + `SCHEMA.md` protocol doc that vault-skill
operates on. Bootstrap a new vault with `degit Sileoc/vault-template
~/my-brain`.

## Add a new skill

1. Create `skills/<your-skill>/SKILL.md` with a name + description in
   frontmatter, then the skill body.
2. Include a "Vault discovery" section so the skill knows where the
   vault root is (walk cwd up for `.brain/`).
3. Bump `version` in `.claude-plugin/plugin.json`.
4. Commit and push. Users get it via `/plugin marketplace update`.

## Working principle

**AI proposes, human accepts. Always.** No autonomous capture, no
silent writes. Every skill in this plugin enforces this — see each
SKILL.md.
