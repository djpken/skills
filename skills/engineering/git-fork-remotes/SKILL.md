---
name: git-fork-remotes
description: Sets up git remotes after forking a repo — origin becomes your fork, upstream becomes the original — and fixes branch tracking to match.
disable-model-invocation: true
---

## Steps

1. **Classify remotes.** Run `git remote -v`. Run `gh api user --jq .login` to get your GitHub username; match it against each remote URL's `github.com/<owner>/<repo>` segment. The remote whose owner matches you is the **fork**; any other is **upstream** (the original project). If `gh` is unavailable or a URL's owner can't be determined (SSH alias, self-host), ask rather than guess.
   - Completion: every remote classified as fork or upstream, none left unknown.

2. **Rename to convention.** Target: `origin` = fork, `upstream` = original.
   - Remote named `origin` is upstream, another remote is the fork: `git remote rename origin upstream` then `git remote rename <fork-remote> origin`.
   - Only one remote exists (the original, as `origin`), no fork remote yet: ask for the fork URL, then `git remote rename origin upstream` and `git remote add origin <fork-url>`.
   - Already correct: skip renaming.
   - Completion: `git remote -v` shows `origin` → fork URL, `upstream` → original URL.

3. **Fix branch tracking.** List every local branch with `git branch --format='%(refname:short)'` — not just what `git config --get-regexp branch\..*\.remote` shows, since untracked branches are silently absent from that dump. For each branch not tracking `origin` (unless the user says that branch is meant to mirror upstream only), run `git branch --set-upstream-to=origin/<branch> <branch>`.
   - Completion: every local branch from the full list tracks `origin`, none skipped.

4. **Verify and report.** Show final `git remote -v` and `git config --get-regexp 'branch\..*\.(remote|merge)'`. State which remote is which: push goes to your fork (`origin`) by default, `git fetch upstream` pulls original-project updates.

## Notes

- Never delete a remote — rename only.
- Don't guess account ownership when the URL is ambiguous — ask.
