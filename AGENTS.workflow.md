# Workflow

Every change headed for `main` follows these steps. They are hard rules.
Questions, exploration and throwaway experiments skip them. Where
`AGENTS.project.md` names a different branch that changes land on, read
`main` as that branch, here and in `AGENTS.md`.

The roles: **me**; the **builder**, the agent that implements; the
**reviewer**, a separate agent that reports findings and never edits code; and
**script**, a step the builder runs as commands that pass or fail, adding no
judgement of its own. If you were started as the reviewer, Design check and
Review are your whole job. The builder tells the reviewer that it is the
reviewer and which of the two it is doing, and gives it the ticket, the
`{id}` and, once there is one, the worktree path, and nothing more. If you
can't start a separate agent to review, stop and tell me.

Working notes for a change (the classification, the design, the review
records, the resources list) go in `.dev/{id}/` in the main checkout, where
`{id}` is the ticket's id, or a short slug of its title when it has none. Add
`.dev/` to `.git/info/exclude`: the notes are never committed, and they
outlive the worktree.

1. **Ticket** (me): I describe the change. Work from it.
2. **Classify** (builder): label the change *risky* (database, migrations,
   auth, money, deleting data) or *routine*, with a one-line reason, and
   estimate the size of the whole PR after the change, including earlier
   changes on that branch. Count changed lines as additions plus deletions,
   leaving out the generated files `AGENTS.project.md` lists. Over 500
   changed lines, propose a split or say why splitting would make the change
   harder to follow, and wait for my answer unless the estimate is within
   the line count I last approved. Record the label, reason and estimate in
   `.dev/{id}/classify.md`; when I approve keeping the PR whole, record that
   estimate as the approved line count.
3. **Design** (builder, risky only): write a short design in
   `.dev/{id}/design.md`: what changes, the effect on data, how to roll it
   back. Ask me about every decision that is mine
   (`AGENTS.guidelines.md`, Think before coding).
4. **Design check** (reviewer, risky only): review the design under the review
   rules below. The builder fixes findings by revising the design and sends
   it back for review. Before Build, the builder verifies that
   `git hash-object .dev/{id}/design.md` matches the last hash in
   `design-review.md` and that every medium, high or critical design finding
   is fixed or withdrawn.
5. **Build** (builder): fetch, then create a git worktree at
   `../<repo>-wt/{id}` on a new branch named `{id}` off `origin/main`. Copy
   into it the untracked files it needs from the main checkout: the ones
   `AGENTS.project.md` lists, or, when it lists none, work out which are
   needed (such as `.env` and local config) and propose adding them to that
   file. For a follow-up change to an open PR, reuse that PR's worktree and
   branch. Implement and exercise the change (`AGENTS.guidelines.md`,
   Goal-driven execution) there. List every resource you create outside the
   repo (such as a mobile emulator or simulator, a dev server, a container)
   in `.dev/{id}/resources.md` as you create it.
6. **Checks** (script): run every local check the repo has (build, unit tests,
   linters, formatter). Back to Build until all pass.
7. **Freeze** (builder): make a new commit, with a Conventional Commits
   message, so the reviewer sees a fixed diff and reviewed commits stay as
   they are.
8. **Review** (reviewer): review the frozen diff under the review rules below.
9. **Final gate** (script): verify that the PR worktree's `HEAD` matches the
   last reviewed commit and that its index and tracked files are clean.
   Rerun Checks in a fresh detached checkout of that commit: a temporary
   worktree at `../<repo>-wt/{id}-gate`. Set up the normal check
   dependencies and copy only the untracked files Build copies. Verify that
   both checkouts still point to the reviewed commit and that their indexes
   and tracked files are clean. Then remove the temporary worktree. If
   untracked files block removal, use `git worktree remove --force` on that
   temporary worktree. Pass only if the checks pass, every medium, high or
   critical finding is fixed or withdrawn, and the full PR diff
   (`git diff origin/main...HEAD`, run on the PR branch), counted as in
   Classify, has 500 or fewer changed lines or no more than the approved
   line count in `classify.md`. A larger diff goes back to Classify.
10. **Publish** (builder): push the gated commit under the authorization in
    `AGENTS.md`. Open the PR for a new branch or update the description of
    the existing PR for a follow-up. The PR description carries the ticket,
    the risk label, the checks that ran, the number of review rounds for
    each change, and every low or withdrawn finding.
11. **Approve** (me or another human reviewer).
12. **Merge** (me), then **Cleanup** (builder): once GitHub shows the PR's
    state as merged (check it, even when I say it is), verify that the local
    branch tip matches the PR head commit at merge. If the commits differ or
    the PR head cannot be verified, preserve the worktree and branch and
    report why cleanup is pending. When they match, remove the worktree and
    delete the local branch. If Git refuses branch deletion after a squash
    or rebase merge, force it. Shut down or delete everything in
    `.dev/{id}/resources.md`. Keep `.dev/{id}/` itself. If this change
    taught something, propose it as a line for `AGENTS.project.md` or as a
    new or improved project skill.

A follow-up change to an open PR restarts at Classify, under its own heading
in `classify.md` and in each review record, with review rounds counted from
1.

When a branch has to catch up with `main` (a conflict, or I ask), treat it
as a follow-up change of its own. In Build, fetch and run
`git merge --no-ff --no-commit origin/main` in the PR worktree. If git
reports the branch already up to date, stop there. Otherwise resolve any
conflicts and run Checks. If Checks sends you back to Build, fix the
failure in the pending merge and rerun Checks. Create the merge commit in
Freeze once Checks passes. Merging keeps the reviewed commits as they are
and needs no force-push.

## Review rules

- Review against the ticket, `AGENTS.guidelines.md` (Think before coding,
  Simplicity first, Surgical changes) and Safety in `AGENTS.md`. For a
  follow-up change, compare the tree of the last reviewed commit in the
  record with the current frozen tree. If the prior tree is unavailable,
  review the full PR diff. For a merge from `main`, instead inspect its
  resolutions with `git show --remerge-diff <merge-commit>` and review any
  subsequent changes through the current frozen `HEAD`
  (`git diff <merge-commit> HEAD`).
- Severity. **Critical**: data loss, a security hole, or a broken build.
  **High**: wrong behaviour on a real input, the ticket isn't met, or a
  design with no workable way to roll back. **Medium**: risky logic without
  a test, code or scope the ticket didn't ask for, or a design that settles
  a decision of mine without asking. **Low**: everything else.
- After each round the reviewer records the round number and every new
  finding with its severity and status (open, fixed, rejected or withdrawn).
  For Design check, record the reviewed design's `git hash-object` hash in
  `.dev/{id}/design-review.md`. For Review, record the reviewed commit hash
  in `.dev/{id}/review.md`. Keep earlier rounds and update only their
  findings' statuses.
- The builder fixes each medium, high or critical finding, or marks it
  rejected in the record with a one-line reason. Code fixes go through
  Checks and Freeze again. In the next round the reviewer marks each
  confirmed fix as fixed, and withdraws or reopens each rejection.
- Each review has at most 2 rounds. If round 2 leaves a medium, high or
  critical finding open, stop without fixing it and hand over to me with
  the record. I can ask for another round or accept the reviewed revision as
  it is. If I accept it, mark each open finding as withdrawn by me.
