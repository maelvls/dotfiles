---
name: land
description: Take the work in this session all the way to installed, for Maël's own GitHub repos (github.com/maelvls/* only). Finishes the work, opens or updates the PR, requests a GitHub Copilot review, runs /code-review --fix meanwhile, fixes Copilot's findings (reply + re-request until a clean round), waits for green CI, merges, then installs or deploys the merged code per the repo's README/CLAUDE.md/Makefile and checks it runs. Run as `/loop /land` (self-paced) in the session that did the work. Use when Maël says "land it", "finish, review, merge and install", "get Copilot to review then merge", or types the long form "/loop finish the work, then /code-review --fix, wait for Copilot, merge and install".
---

# land

One task, one PR, all the way to "merged and running on Maël's Mac". Run as
`/loop /land` in the session that holds the work: each tick reads where the
PR is and moves it one phase forward, then waits (background waiter +
`ScheduleWakeup` fallback). Unlike `/ship`, `/author` and `/review`, this
skill **merges**: Maël asked for that, and only on his own repos.

## Scope guard (check first, every tick)

Only `github.com/maelvls/*`. Check the repo you are about to push to:

    gh repo view --json nameWithOwner -q .nameWithOwner   # must start with maelvls/

Anything else (gitlab.com/venafi, upstream repos where `maelvls` is only the
fork remote, other GitHub orgs): stop, don't push or merge, and say
`failed: /land only runs on github.com/maelvls/* repos` (point to `/author`
for GitLab MRs). The PR's base repo is what counts: a PR from his fork to
someone else's repo is out of scope even though the head is in maelvls/.

## Phases

Find the PR from the current branch (`gh pr view --json number,state,headRefOid,baseRefName,url`)
and pick up at the first phase not done yet. Derive the state from GitHub and
git each tick, so a `/clear` or a new session can resume.

### 1. Finish the work

Whatever the session was building: complete it, run the repo's tests, vet and
build (`go vet ./... && go test ./... && go build ./...`, `make test`, the
CLAUDE.md commands), and check the change actually works (run the binary,
hit the endpoint). Work in a worktree/branch, never on `main`. Commit with
the repo's style (one clear commit; the global attribution trailer applies).
Push the branch and open the PR if there is none:
`gh pr create --base <default or fork base, e.g. mael-fork on cairn>` with a
short body (what changed and why, how it was tested) ending in
`_[written by Claude]_`.

### 2. Start both reviews

Request Copilot first so it runs while you review:

    gh pr edit N --add-reviewer @copilot

`reviewRequests` then often reads `[]`: that is normal, Copilot is not
listed there. Confirm with
`gh api repos/maelvls/R/issues/N/timeline --jq '.[]|select(.event=="review_requested")|.requested_reviewer.login'`
(shows `Copilot`). If the repo has automatic Copilot review, a review may
already be in, so check before requesting again.

Then start the Copilot waiter in the background (`run_in_background`):

    gh event listen --resource https://github.com/maelvls/R/pull/N \
      --event com.github.pull_request.review.submitted.v1,com.github.pull_request.state.changed.v1 --timeout 30m

It misses events from before it started, so read the PR once it is running.

Meanwhile, on the PR branch with a clean tree, run `/code-review --fix`
(the Skill tool, `args: "--fix"`; it reviews the branch diff and applies the
fixes to the working tree). Re-run tests, commit the fixes as a new commit
("Fixes from /code-review"), push. Skip findings that are wrong and say why
in the report.

### 3. Fix Copilot's findings

Copilot's review author is `copilot-pull-request-reviewer` and its inline
comments come from user `Copilot`. List the comments on the current head:

    gh api repos/maelvls/R/pulls/N/comments --jq '.[]|select(.user.login=="Copilot")|"\(.id) \(.commit_id[:7]) \(.path):\(.line // .original_line)\n\(.body)\n"'
    gh api repos/maelvls/R/pulls/N/reviews --jq '.[]|"\(.user.login) \(.state) \(.commit_id[:7])"'

For each comment not yet answered: fix it if it is right (test it), or
decide it is wrong. Push the fixes as new commits (no force-push, so the
shas in replies stay valid), then reply in its thread:

    gh api -X POST repos/maelvls/R/pulls/N/comments/<id>/replies -f body="Fixed in <sha>: <one line>.

    _[written by Claude]_"

or, when declining, one line on why (also ending in `_[written by Claude]_`).

One Copilot round is the default. Re-request Copilot (`--add-reviewer @copilot`)
and wait again only when the round found a real bug: something that breaks
in normal use, or loses or corrupts data. Don't run another round when the
comments only cover rare edge cases, docs or style, or problems
`/code-review` already found: fix or answer them and go on to phase 4.
Successive rounds find less each time, for about 10 minutes each. Never
more than 2 rounds.

### 4. Green CI, then merge

Wait for checks without polling:

    gh pr checks N || gh event listen --resource https://github.com/maelvls/R/pull/N \
      --event com.github.pull_request.check_suite.status.changed.v1 --timeout 30m

Fix real failures (back to the fix/review loop); rerun flakes once
(`gh run rerun --failed`). No CI at all is fine. Then merge with the method
the repo uses (look at `gh repo view --json squashMergeAllowed,mergeCommitAllowed,rebaseMergeAllowed`
and recent merges; squash by default), a clean subject `<title> (#N)` and a
short body, and `--delete-branch` unless it is a long-lived branch:

    gh pr merge N --squash --subject "<title> (#N)" --body "<why, 1-3 lines>"

Never merge with failing checks, unresolved conflicts, or a Copilot comment
you neither fixed nor answered.

### 5. Install or deploy

Find how this repo is installed, in this order: the repo's CLAUDE.md, the
README "Install" section, a Makefile `install` target, launchd plists
(`com.maelvls.<name>`), then `go install ./cmd/<name>` or `go install .`.
Known ones: botwatch `go install . && launchctl kickstart -k gui/502/com.maelvls.botwatch`;
slackcli, glcli, claudenotify `make install`; cairn `go install ./cmd/cairn && cairn skill install`
(base branch `mael-fork`). A GitHub Pages site (maelvls.github.io) or anything
deployed by CI: wait for the deploy workflow run instead and open the URL.

Build from the merged base, not the PR branch: if the main checkout
`~/code/maelvls/<name>` is clean, `git pull --ff-only` there and install;
if it has local changes, don't touch them: install from a temporary
`git worktree add --detach $CLAUDE_JOB_DIR/tmp/<name> origin/<base>`
and remove it afterwards.

Verify it is live: the binary on PATH is the new one (`which`, `--version` or
a flag the PR added), a launchd agent restarted (`launchctl print gui/502/com.maelvls.<name> | grep -E 'state|pid'`),
a symlinked skill now matches the repo, the server answers. Clean up the
merged worktree/branch you created.

## Gating on Maël

Ask (don't guess) only for his calls: a Copilot or /code-review finding that
changes behaviour he chose, a merge conflict with someone else's work, a
deploy that touches something shared or remote, or a failing check you can't
explain. Use `~/.claude/bin/ask-mael ask --from land --context "<PR link, what>" "<question>"`
(see `~/.claude/skills/assistant/ASKING.md`), wait with a background
`ask-mael wait <id>`, and put the question under `needs input:` in the tick
report. Everything else, decide and say what you decided.

## Each tick

1. Scope guard, then work out the phase from the PR and git.
2. Do every step you can now; start the waiter for the next event (Copilot
   review, checks, ask-mael) with `run_in_background`.
3. Report in a few lines: PR link, phase, what was fixed (with shas), what it
   waits on.
4. `ScheduleWakeup` 1200s as a fallback (the waiter wakes you sooner), with
   `noop: true` if nothing moved, and the `/loop /land` prompt.
5. When installed and verified: final report (PR link, merge sha, what was
   installed and how it was checked, Copilot/code-review findings fixed or
   declined) with a `result:` line, then `ScheduleWakeup` with `stop: true`.
