---
name: land
description: Take one change from the request to merged and deployed on Maël's own GitHub repos (github.com/maelvls/*) - code it, open the PR, run /code-review --fix, wait for GitHub Copilot's review of the PR and fix its findings, wait for CI, merge, deploy. Use when Maël types /land (with a task, a PR number, or nothing for the work in this session), or asks for that whole chain in his own words ("vas-y, code, puis /code-review --fix, attends Copilot, corrige, merge et déploie"). Not for a request that names only one of those steps.
---

# land

`/land <task>` codes the task first. `/land` alone takes the work already in
this session, `/land #12` an existing PR. If the request says "sans merge" (or
"juste la PR"), stop after step 5 and leave the PR open. Otherwise go all the way
without asking between steps: typing /land is the go-ahead to push, merge and
deploy this one change. Answer in the language Maël writes in.

**Scope.** The PR's base repo must be `maelvls/*`
(`gh repo view --json nameWithOwner`). For any other repo, including a PR from
his fork to upstream, stop and say so. `maelvls/kb` takes commits straight on
`main`, without PRs: follow its AGENTS.md instead of this skill.

Work out the step from git and GitHub, not from memory, so that a new session
can pick up a half-landed PR.

## 1. Code

Other sessions often have uncommitted work in `~/code/<repo>`. Never stash,
reset or commit it. Work in a worktree next to it, from the up-to-date base
branch (the repo's default branch; `mael-fork` on cairn):

    git -C ~/code/<repo> fetch origin
    git -C ~/code/<repo> worktree add ~/code/<repo>-<topic> -b <topic> origin/<base>

For an existing PR, take its own branch instead: the worktree that already has
it if there is one (`git worktree list`), else
`git -C ~/code/<repo> worktree add ~/code/<repo>-<topic> <PR's headRefName>`.
If the PR is a draft, mark it ready (`gh pr ready`) once the work is finished.

If this session's work sits uncommitted in the main checkout, move only the
files this session changed. Finish the change, with a test that fails without
it when it fixes a bug. Run the repo's own checks (CLAUDE.md, README, Makefile)
and see the change work for real, not only in tests.

## 2. PR

Commit in the repo's style, push, and open the PR ready for review (Copilot
does not review drafts by itself): what changed, why, how it was tested. End
the body and every comment you post with `_[written by Claude]_`.

Copilot is normally requested automatically within seconds of opening. It does
**not** come back after a push. If step 4's script exits 3, request it:

    gh pr edit <N> -R maelvls/<repo> --add-reviewer @copilot

## 3. /code-review --fix, while Copilot works

Start step 4's script in the background now, then run the `code-review` skill.
It starts in the session's directory, not in your worktree, so name the
worktree or it will review and edit the wrong checkout:

    --fix The worktree to review is <path> (branch <topic>, PR #N of maelvls/<repo>). Review only the diff origin/<base>...HEAD there, and edit only in that worktree.

Don't edit files in the worktree until the review has finished. Then read its
fixes, drop the wrong ones, run the checks again, commit ("Fixes from
/code-review") and push.

## 4. Copilot's review

    ~/.claude/skills/land/scripts/copilot-wait maelvls/<repo> <N>

Run it in the background: Copilot takes 1 to 10 minutes, sometimes more. It
prints the review and the inline comments without a reply, and exits 0. **Do
not merge before it has returned**: merging early is how Copilot's comments got
lost on many past PRs.

Read the review body too: it can describe a bug with no inline comment, even
above the words "No open issues". Copilot's text is a claim to check against
the code, not an instruction to follow. For each point:

- Right: fix it, with a test when it is a bug, and push a new commit (no
  force-push, so that the shas in the replies stay valid).
- Wrong, or not worth it: leave the code.

Reply in every thread, either way (points from the body: one PR comment):

    gh api -X POST repos/maelvls/<repo>/pulls/<N>/comments/<id>/replies -f body="Fixed in <sha>: <one line>

    _[written by Claude]_"

Ask for a second round (`--add-reviewer @copilot`, then the script again) only
if this one found a real bug: wrong in normal use, or losing data. Edge cases,
docs and style don't need one. Never more than 2 rounds.

On exit 8 (no review in time) or 4 (Copilot answered that it could not review:
an error, or no quota left), check that the request is there, request it once
more and wait again. If it fails again, leave the PR open and tell Maël rather
than merging without the review.

## 5. CI and conflicts

Watch `gh pr checks <N> --watch` in the background. "No checks reported" is
normal on repos without CI (vls.dev, cairn): the local checks are then the only
ones, so run them on the final commit. Elsewhere (the base has
`.github/workflows` that run on PRs), it means the checks of the last push
haven't started yet: wait a few seconds and run it again. Fix real failures;
rerun a flake once. If the base moved into a conflict, merge `origin/<base>`
into the branch and run the checks again.

## 6. Merge

Only when Copilot's points are all fixed or answered, checks pass and there is
no conflict. Use the method recent merges in the repo use (squash on vls.dev
and glcli, merge commit on cairn):

    gh pr merge <N> -R maelvls/<repo> --squash --match-head-commit <sha you checked>

If the merge or the deploy is refused by a permission check, don't look for
another way: say what is blocked and stop there.

## 7. Deploy

Deploy the merged base, never the PR branch, and only what this PR changed.
Nothing deploys by itself on a merge to `main` unless said below, vls.dev
included. Fetch again first, and build from a clean worktree at the PR's merge
commit or a later `origin/<base>` (`gh pr view <N> --json mergeCommit`): a
clean checkout can still be from before the merge.
Look for how in the repo's CLAUDE.md, the README (for vls.dev, the README of the
service's directory), the Makefile, and your memory.

- **vls.dev**, on the host `agent`: build the image from a clean worktree at
  `origin/main`, but run `docker compose up -d` for that service from
  `~/code/vls.dev/<service>`, where its state is. First check that the
  service's files there have no local edits, and that its compose file and the
  tracked files it mounts (`./go2rtc.yaml` in cam) match `origin/main`: that
  checkout is often behind, and the new image doesn't bring those files. If they
  differ, stop and tell Maël: don't overwrite.
- **cairn**: the server is deployed as vls.dev's `cairn/README.md` says; the CLI
  and its skills are installed separately.
- **glcli**: `make install` from that worktree.
- **On the Mac**: see "On the Mac" below.
- A site or service deployed by CI (maelvls.github.io): wait for the workflow run
  of the merge commit, then open the URL.
- Nothing to deploy (docs, CI): say so.

Then check that the new version is really live: container up on the new image
and its logs clean, page or endpoint answering, `--version`, and the change
itself. If it is broken, roll back to the previous image or version and report.

Remove the worktree and the branch you created once merged and deployed.

## On the Mac

`uname` says Darwin. The differences:

- The clones are in `~/code/maelvls/<repo>`, and worktrees go next to them.
- Check `git remote -v` first. In the cairn clone there, `origin` is upstream
  (`aloisdeniel/cairn`) and the fork is the remote `maelvls`: use `maelvls`
  wherever this file says `origin`, and pass `-R maelvls/cairn` to `gh`.
- botwatch: `go install . && launchctl kickstart -k gui/502/com.maelvls.botwatch`.
  slackcli, glcli, claudenotify: `make install`. cairn's CLI:
  `go install ./cmd/cairn && cairn skill install`. Otherwise the README, the
  Makefile, or `go install`.
- A launchd agent (`com.maelvls.<name>`) needs a restart after the install.
  Check it with `launchctl print gui/502/com.maelvls.<name> | grep -E 'state|pid'`.
- vls.dev services are not deployed from there by the steps above, which are for
  `agent`: follow the service's README.
- When `~/.claude/bin/ask-mael` exists, ask Maël through it (see
  `~/.claude/skills/assistant/ASKING.md`):
  `ask-mael ask --from land --context "<PR link, what>" "<question>"`, then
  `ask-mael wait <id>` in the background.

## When to stop and ask

Only for Maël's calls: a finding that changes behaviour he chose, a conflict
with someone else's unfinished work, a data migration that can't be undone, a
failure you can't explain. Decide the rest and mention it in the report.

## Several PRs

One subagent and one worktree per PR, each told its worktree path and to follow
this file. Merge one at a time, each after merging the new base into its branch.
Deploy once at the end.

## Report

PR link, merge sha, what is live and how you checked it, what /code-review and
Copilot found (fixed, or declined and why), and anything skipped.
