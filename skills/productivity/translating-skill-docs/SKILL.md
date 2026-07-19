---
name: translating-skill-docs
description: Add a translated SKILL.<locale>.md sibling for every skill in a target repo, in a given locale and register, without changing runtime behavior.
disable-model-invocation: true
---

# Translating Skill Docs

## Input

Two things, both required before writing a single file:

- **locale** — the target code (`zh-TW`, `ja-JP`, `pt-BR`, …).
- **register** — the standard *written* form of that locale, plus the markers that signal drift into a vernacular or dialect. Example: standard written `zh-TW` excludes the Cantonese vernacular markers `嘅 喺 唔 咗 呢個 嗰 佢哋` — a locale code alone doesn't guarantee this, since it pins region and script, not register, and Cantonese vernacular is written in Traditional characters too. Don't guess this — ask, or derive it from a style the human partner points to.

## What gets translated / left untouched

| Translate | Leave untouched |
| --- | --- |
| `SKILL.md` body prose | `name:` frontmatter (byte-identical — it's the invocation key) |
| `description:` frontmatter | code blocks, commands, file paths, URLs |
| every reference file a `SKILL.md` points to via a context pointer | `CLAUDE.md`, `RELEASE-NOTES.md` |
| `README.md` | plugin manifests (`.claude-plugin/plugin.json` etc.) — they point at folders, not files, so new `.<locale>.md` siblings never break them |

## Steps

1. **Pin locale and register.** State the locale code and its forbidden-marker list out loud before writing anything. Completion: both are named explicitly, or the human partner confirms "no known drift risk" for a locale you're unsure about.
2. **Record the decision once.** Check `docs/adr/` for an existing ADR on bilingual coexistence (sibling-file translation vs. replacing English content). If none exists, write one: sibling files, source `SKILL.md` never edited, `name:` never translated, so upstream merges stay conflict-free. Completion: exactly one ADR covers this decision — don't write a second one for a second locale.
3. **Translate every skill.** For each `skills/*/SKILL.md`, create `SKILL.<locale>.md` beside it: translate the body and the `description:` value, copy `name:` verbatim. Completion: every directory under `skills/` has a `SKILL.<locale>.md`, and `diff <(grep '^name:' SKILL.md) <(grep '^name:' SKILL.<locale>.md)` is empty for all of them.
4. **Translate what each skill points to.** Any reference file a `SKILL.md` discloses to (a context pointer into `references/` or similar) gets the same sibling treatment: `<file>.<locale>.md`. Completion: every disclosed reference file reachable from a translated skill has a translated sibling.
5. **Translate the README, then link it.** Create `README.<locale>.md` as a full translation. Add one line at the top of `README.md` linking to it. Completion: the link resolves and `README.<locale>.md` exists.
6. **Register check — run it, don't eyeball it.** Grep every new `.<locale>.md` file for the forbidden markers pinned in step 1. Zero hits required. A hit anywhere means retranslate that file, not patch the sentence — register drift tends to be file-wide, not line-wide.

   ```bash
   grep -nE '嘅|喺|唔|咗|呢個|嗰|佢哋' -- $(git ls-files '*.zh-TW.md')
   ```

   (swap the pattern and file glob for the locale/register pinned in step 1 — drop
   any marker that also occurs in standard written text, e.g. bare `係` inside `關係`)
7. **Leave the rest alone.** Confirm `CLAUDE.md`, `RELEASE-NOTES.md`, and plugin manifests are untouched in the diff — they're deliberately out of scope (see the ADR).

## Done means

Every `skills/*/SKILL.md` and every reference file it points to has a `<locale>` sibling, `README.<locale>.md` exists and is linked from `README.md`, the register grep in step 6 returns nothing, and `git diff --stat` shows no changes to `name:` fields, `CLAUDE.md`, `RELEASE-NOTES.md`, or plugin manifests.
