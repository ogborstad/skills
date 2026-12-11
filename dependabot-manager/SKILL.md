---
name: dependabot-manager
description: >-
  Merge and clear the open Dependabot pull requests in the current GitHub
  repository, respecting CI and branch-protection gates. Use this whenever the
  user wants to act on existing automated dependency-update PRs — e.g. "manage
  dependabot", "merge the green dependency PRs and tell me which are stuck",
  "clear the dependabot backlog", or any request to merge / triage / sort out /
  clean up
  dependency-bump PRs (even when phrased as "the bot's PRs" and without the word
  "skill"). It merges PRs whose checks are green, enables GitHub auto-merge for
  those still running CI, runs the project's own linter/formatter autofix to
  clear lint-only failures, asks Dependabot to rebase conflicts, and reports
  whatever stays blocked. Do NOT use it to set up, add, configure, or disable
  Dependabot (creating dependabot.yml), to write a GitHub Actions auto-merge
  workflow, to run npm audit or fix vulnerabilities, to bump a dependency by
  hand, or for other update bots like Renovate.
---

# Dependabot Manager

Dependabot opens a steady stream of dependency-update PRs. Reviewing each one by
hand is tedious, but blindly merging them defeats the point of having CI — a
bumped dependency can break the build. The job of this skill is to clear the
backlog *safely*: merge everything that's green, let GitHub auto-merge the ones
still building, and surface only the PRs that genuinely need a human.

The guiding principle is **trust the gates, not the version number**. We don't
treat a major bump as scarier than a patch — CI is what tells us whether an
update is safe. If the checks pass, it merges; if they're still running, GitHub
merges it for us the moment they go green. And if they fail on something the
project's own linter or formatter can fix in a single command, it applies that
fix and lets CI re-run — only failures that aren't a one-command fix get left
for a human.

## Preflight

Confirm the environment before touching anything:

```bash
gh auth status                                   # must be logged in
gh repo view --json nameWithOwner -q .nameWithOwner   # must print owner/repo
```

If `gh` isn't authenticated or the directory isn't a GitHub repo (no remote),
stop and tell the user what's missing rather than guessing.

## Step 1 — Detect the repo's allowed merge methods

Different repos allow different merge strategies, and a hard-coded `--squash`
will fail on a repo that only permits merge commits. Detect what's allowed once,
up front, and prefer **squash → merge commit → rebase**:

```bash
gh repo view --json squashMergeAllowed,mergeCommitAllowed,rebaseMergeAllowed
```

Map the first allowed option to its merge flag and reuse it for every PR:
`--squash`, `--merge`, or `--rebase`.

## Step 2 — Find the open Dependabot PRs

```bash
gh pr list --author "app/dependabot" --state open \
  --json number,title,headRefName,mergeable,mergeStateStatus,statusCheckRollup,url
```

> **Fine-grained token:** if this fails with "Resource not accessible by
> personal access token", `gh` is logged in with a fine-grained token, which
> cannot read check runs. Drop `statusCheckRollup` from the field list and read
> CI status from Actions instead (see Step 3).

`app/dependabot` is the author handle the GitHub CLI uses for the Dependabot
app. If the list is empty, report "No open Dependabot PRs — nothing to do" and
stop. (Older repos may also have a `dependabot-preview` author; check it too if
the user mentions stale PRs and the primary query comes back empty.)

## Step 3 — Classify each PR

For every PR, work out two things from the JSON you already fetched.

**CI status** — derive it from the `statusCheckRollup` array, where each entry
has a `status`/`conclusion` (checks) or `state` (statuses):

- **green** — every entry is `SUCCESS`, `NEUTRAL`, or `SKIPPED`, *or the array
  is empty* (no CI configured — see the note below).
- **failing** — any entry is `FAILURE`, `ERROR`, `CANCELLED`, `TIMED_OUT`, or
  `ACTION_REQUIRED`.
- **pending** — any entry is `PENDING`, `IN_PROGRESS`, `QUEUED`, `EXPECTED`,
  `REQUESTED`, or `WAITING`.

Without `statusCheckRollup` (fine-grained token, Step 2), read the Actions runs
for the PR's head commit instead:

```bash
sha=$(gh pr view <num> --json headRefOid --jq .headRefOid)
gh run list --commit "$sha" --json name,status,conclusion
```

Map them the same way: `status` other than `completed` is **pending**; a
`conclusion` of `failure`, `cancelled`, `timed_out`, `startup_failure` or
`action_required` is **failing**; `success`, `neutral` and `skipped` are
**green**. This sees only GitHub Actions, not external status checks or apps,
so an empty list is **not** proof of "no CI": treat it as **pending** and
rely on `--auto` merge, which GitHub only completes when the required checks
pass.

When a PR has a mix, **failing wins over pending wins over green** — never merge
or auto-merge something that has a hard failure.

**Mergeability** — from `mergeable` (`MERGEABLE` / `CONFLICTING` / `UNKNOWN`)
plus `mergeStateStatus` for the nuance:

- `CONFLICTING` / `mergeStateStatus: DIRTY` → real merge conflict.
- `mergeStateStatus: BEHIND` → no conflict, just behind the base branch and
  needs Dependabot to rebase.
- `UNKNOWN` → GitHub is still computing mergeability; re-fetch that PR after a
  few seconds before deciding.

> **No CI configured:** if `statusCheckRollup` is empty for every PR, the repo
> has no checks gating these merges. Treat the PRs as mergeable, but say so
> plainly in the report — the user asked to *respect* CI, so they should know
> there were no gates to respect.

## Step 4 — Act on each PR

| Situation | Action |
|---|---|
| green + mergeable | **Merge now**: `gh pr merge <num> --<method> --delete-branch` |
| pending + mergeable | **Enable auto-merge**: `gh pr merge <num> --auto --<method> --delete-branch` — GitHub merges it when checks pass |
| failing | **Try the project's autofix** (see Step 5). If it clears the failure, push and enable auto-merge; otherwise leave it for a human and report which check failed |
| conflict (`DIRTY`) or `BEHIND` | **Ask Dependabot to rebase**: `gh pr comment <num> --body "@dependabot rebase"` |

A few things that come up in practice:

- **Auto-merge not available.** Enabling auto-merge fails on repos where the
  feature is turned off. Don't fight it — fall back to reporting the PR as
  "pending, auto-merge unavailable" so the user can re-run later once checks are
  green. Never poll or block waiting for CI; that's what auto-merge is for.
- **Branch protection requires a review.** If a merge is rejected because an
  approving review is required, approve and retry once:
  `gh pr review <num> --approve`. Dependabot is the PR author, so approving its
  PR is allowed and is the intended way to satisfy this gate.
- **Don't force it.** If a merge is blocked for a reason you can't safely
  resolve (required check not yet passing, an unexpected protection rule), leave
  it and report it. The skill's value is in being trustworthy, not in merging
  100% of PRs no matter what.

## Step 5 — Try the project's autofix on a failing PR

A lot of Dependabot failures aren't real breakages — they're lint or formatting
churn the project's own tooling can clear in one command (a renamed lint rule, a
reformat, an import-order nit). Skipping those just hands you manual busywork.
So before giving up on a red PR, try to clear it with the linter or formatter's
**own** autofix.

The boundary matters: **autofix means the tool's `--fix`, nothing more.** Don't
hand-edit code to chase a green build — a change you don't fully understand is
exactly how a "dependency bump" quietly becomes a behavior change. If `--fix`
doesn't clear the failure, that's the signal a human should look at it, not a
cue to start editing.

Walk through it like this:

1. **Only start from a clean tree.** Run `git status`; if there are uncommitted
   changes, don't touch anything — report and move on. Note the current branch
   so you can return to it.
2. **Check out the PR branch:** `gh pr checkout <num>`.
3. **Run the project's own autofix.** Find it from the repo's config rather than
   guessing — typically a `lint`/`format` script in `package.json` run in fix
   mode (`npm run lint -- --fix`), or the tool directly (`oxlint --fix`,
   `eslint . --fix`, `prettier --write .`, `ruff check --fix`, `gofmt -w .`,
   `cargo fmt`). Use whatever the project actually uses.
4. **Re-check locally.** Re-run the linter. If it produced no changes, or the
   check still fails, this isn't a one-command fix: discard the changes
   (`git checkout -- .`), return to the original branch, and leave the PR for a
   human with the failing check named in the report.
5. **If it's clean now, commit and push to the PR branch:**
   `git commit -am "Auto-fix lint for <dependency> bump"` then `git push`.
6. **Let CI re-judge — don't merge by hand.** The push re-runs the checks, so
   enable auto-merge and let the gates confirm your fix:
   `gh pr merge <num> --auto --<method> --delete-branch`. If anything is still
   wrong (a test the linter couldn't touch), auto-merge simply won't fire and
   the PR waits for a human — which is the outcome we want.
7. **Return to where you started:** `git checkout <original-branch>`.

## Step 6 — Report

End with a concise summary grouped by outcome so the user can see at a glance
what happened and what's left:

```
## Dependabot run — owner/repo

Merged now (2):
  #41  Bump vite 8.0.16 → 8.0.18           <url>
  #40  Bump eslint 9.1.0 → 9.2.0            <url>

Auto-merge enabled (2):
  #42  Bump react 18 → 19  (CI running)              <url>
  #37  Bump eslint-config 2.1 → 2.2  (lint autofixed, re-running)  <url>

Left for a human — CI failing (1):
  #39  Bump tailwindcss 4.3 → 5.0  (`npm run test` failed, not a lint autofix)  <url>

Rebase requested (1):
  #38  Bump react-dom (merge conflict)      <url>
```

Always include the PR number, a short title, and the link. Name the failing
check for anything left for a human — that's the first thing they'll want to
look at — and when you autofixed a PR, say what the fix was so the re-merge
isn't a surprise.
