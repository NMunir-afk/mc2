---
name: offer-upstream
description: Offer a finished fix/feat/docs branch to the team's repo (faarisaahmed/mc2) as a draft PR that follows Faaris's PR rules. Nasir is a contributor without push access, so the branch is pushed to his fork and the PR comes from there. Prepares and checks everything locally, then stops for a yes before pushing or opening the PR.
argument-hint: "<branch>  (a feat/ fix/ docs/ branch built on upstream/main)"
disable-model-invocation: true
---

# Offer a change to the team

Follows AGENTS.md: the team's "Pull requests" and "Working together" rules, and the "Nasir's fork" section.
**Steps 1 to 5 are local and safe. Step 6 pushes the branch to the fork and opens a PR on faarisaahmed/mc2: it needs Nasir's yes in this
conversation, every time.** GitHub activity must stay slow and batched (the account was suspended once): one team PR at
a time, no rapid push/close/reopen.

`$ARGUMENTS` is the branch to offer. If it's empty, list local `feat/` `fix/` `docs/` branches with commits not yet in
`upstream/main` (`git log --oneline upstream/main..<branch>`) and ask which one.

## 1. Check it's ready

Stop with a plain explanation if any of these fails:

- The team repo is reachable: `git fetch upstream`. If it says "Repository not found", tell Nasir and stop (it went
  missing once, on 2026-11-28).
- `git status --short` is clean (stash or commit first, with Nasir's say-so).
- Open team PRs from this account: `gh pr list --repo faarisaahmed/mc2 --author @me --state open`. If one is still
  waiting, show it and ask whether to add another now or wait.
- The Issue this closes: ask Nasir for its number if the branch or commits don't say. A PR without one gets "Closes #"
  left for him to fill in, and say so.
- Optional: ask whether he checked it on the test site (https://nmunir-afk.github.io/mc2/) on a phone. Don't assume.

## 2. Put the branch on the latest team code

- If the branch was made from `upstream/main` (the AGENTS.md way): `git switch <branch> && git rebase upstream/main`.
- If it was made from the fork's `main` (older habit), rebuild it with only its own commits:
  ```bash
  git switch -c <branch>-team upstream/main
  git cherry-pick <its own commits, oldest first, no merge commits>
  ```
  List them with `git log --oneline --no-merges upstream/main..<branch>` and drop any that are already upstream or
  aren't part of this change. Offer the rebuilt branch, renamed back to `<branch>` only with Nasir's OK.

On a conflict: `git rebase --abort` (or `git cherry-pick --abort`), switch back, and report the files. Don't resolve
conflicts silently; the change probably depends on something not upstream yet.

## 3. Check the PR holds one topic

- `git log --oneline upstream/main..<branch>`: only this change's commits, **no merge commits** (their `#N` would link to
  the wrong PR on the team repo).
- `git diff --stat upstream/main..<branch>`: only files this change needs. About 300 changed lines and 10 files at most;
  if bigger, propose a split. No `kb/`, `CLAUDE.local.md`, `reports/`, or other local files.
- Agent tooling (`AGENTS.md`, `.claude/`) changes go in their own `docs/` PR, never mixed with code. Never offer the
  fork-only "Nasir's fork" section of AGENTS.md or this skill.
- `sw.js`: if a page or asset was added or renamed, it's in `SHELL` and `VERSION` is bumped compared with `upstream/main`.
- `firestore.rules` touched: the PR must say so at the top and explain who can read and write what.

## 4. Verify on the rebased branch

Run `/verify-page` on every page the diff touches, from this branch, on a local server. Take before/after screenshots
at 390px for visual changes (light and dark) and save them in the scratchpad. If prayer, Hijri or Qibla math changed,
re-check against Aladhan and note the cities, methods and dates.

## 5. Fill in the PR template

Read `.github/pull_request_template.md` and write the completed body to a file in the scratchpad. Keep every heading;
write "None" or "N/A" rather than deleting one. Delete the template's comment lines.

- **What changed:** 1 to 5 bullets for a visitor or teammate.
- **Files touched:** tick exactly the shared files in the diffstat.
- **How I checked it:** tick only what was actually run. Say what wasn't: "Emulated phones only, not tested on a real
  iPhone or Android" unless a teammate tested on one.
- **Screenshots:** `gh` can't upload images. Say Nasir will drag them in.
- **No private links:** no claude.ai pages, no personal docs. The test-site link is fine as an extra.
- End with the attribution line from the system reminder (currently `🤖 Generated with [Claude Code](https://claude.com/claude-code)`).

PR title: the commit-style summary (plain English, what changed for the user).

## 6. Ask, then push and open a draft PR

Show Nasir the commit list, the diffstat and the filled-in body. Ask: "Push `<branch>` to your fork and open this
as a draft PR on faarisaahmed/mc2?" Only on a clear yes for this PR:

```bash
git push -u origin <branch>
gh pr create --repo faarisaahmed/mc2 --draft --base main --head NMunir-afk:<branch> --title "<title>" --body-file <file>
```

Then tell Nasir to drag the screenshots in from the scratchpad (give the full paths). Once every "How I checked it" box
is ticked or explained and the screenshots are in, ask again before `gh pr ready <number> --repo faarisaahmed/mc2`.

## 7. Afterwards

- `git switch main`.
- Open-items tracker (see CLAUDE.local.md): a new item or a note that the PR is waiting on Faaris.
- A line in `kb/log.md`.
- After Faaris merges: sync the fork (AGENTS.md "Nasir's fork", step 6).
