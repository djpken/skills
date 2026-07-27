# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A collection of agent skills (`SKILL.md` files) for Claude Code and other Agent-Skills-standard harnesses. There is no application to build or run — the "code" is the skills themselves, plus the READMEs, docs pages, and plugin manifest that index them. There is no lint/test/build step; `npm` is only used for changesets (release versioning), not for running or testing anything.

## Commands

- `npx changeset` — record a changeset for a change about to be released.
- `npm run version` — apply pending changesets (bumps `package.json` version, updates `CHANGELOG.md`).
- `scripts/link-skills.sh` — symlink every skill in `skills/` into `~/.claude/skills` and `~/.agents/skills` for local testing. Dev-only, not a supported installer (see the script's own header comment) — do not modify it or its behavior on request. Re-run it after adding, removing, or renaming a skill.

## Architecture: the invariants that span multiple files

Skills live under `skills/<bucket>/<skill-name>/SKILL.md`. The buckets are:

- `engineering/` — daily code work
- `productivity/` — daily non-code workflow tools
- `misc/` — kept around but rarely used, not promoted
- `personal/` — tied to my own setup, not promoted
- `in-progress/` — drafts not yet ready to ship
- `deprecated/` — no longer used

`engineering/` and `productivity/` are the **promoted** buckets. Every promoted skill must be referenced in two registries kept in sync by hand: the top-level `README.md` and `.claude-plugin/plugin.json`. Skills in the non-promoted buckets must appear in **neither** registry.

Separately, every bucket (promoted or not) has its own `skills/<bucket>/README.md` listing every skill in that bucket with a one-line description, name linked to its `SKILL.md`. When a bucket (or the top-level README) mixes both invocation modes, split its entries into **User-invoked** and **Model-invoked** sections; when every skill in scope shares one mode, use a flat list instead.

**Invocation mode** (see `.agents/invocation.md`): every `SKILL.md` is either user-invoked (`disable-model-invocation: true` in frontmatter, human-facing description, reachable only by typing its name) or model-invoked (frontmatter omits that flag, model-facing description with rich trigger phrasing so auto-invocation fires). A user-invoked skill may invoke a model-invoked skill in its own prose, but never another user-invoked skill — user-invoked skills have no description, so nothing but the human can reach them.

**Docs pages**: skills in `engineering/` or `productivity/` also get a human-facing page at `docs/<bucket>/<skill-name>.md`, published externally on whatever docs domain this repo points at (URL pattern: `<docs-domain>/skills-<skill-name>`, regardless of bucket — the docs path is just repo organization; pick and record the domain in `.agents/writing-docs.md` before the first page ships). Adding, renaming, or changing the behavior of a promoted skill means creating or re-syncing this page per the template and conventions in `.agents/writing-docs.md`. A skill moving into/out of a promoted bucket gains/loses its page; a rename moves the file (`docs/<bucket>/<old>.md` → `docs/<bucket>/<new>.md`). Every link on a docs page is absolute — these pages are published externally, so a repo-relative link breaks.

**Domain vocabulary** (`CONTEXT.md`): canonical terms used across skills. Prefer these terms over ad hoc synonyms when editing skills that touch the same domain concepts. Created lazily — only once the first term is resolved (see the `domain-modeling` skill, once one exists in this repo).
