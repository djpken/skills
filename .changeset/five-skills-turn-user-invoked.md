---
"skills": patch
---

Convert `neat-freak`, `hv-analysis`, `storage-analyzer`, `aihot`, and `khazix-writer` to user-invoked skills (`disable-model-invocation: true`, human-facing one-line descriptions). Every skill in this repo is now reachable only by typing its name; `writing-router-skill` is the sole discovery path. Registries (`README.md`, `README.en.md`, bucket `README.md`s, docs pages) and the invocation-mode conventions in `CLAUDE.md`/`AGENTS.md`/`.agents/invocation.md` are updated to match — the two-mode grouping now only applies when a bucket actually mixes both modes.
