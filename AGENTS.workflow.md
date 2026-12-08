# Workflow

Follow these steps for direct repository work headed for the landing branch.
Questions, exploration, read-only audits, and throwaway experiments skip them.
Resolve the landing settings using [AGENTS.md](AGENTS.md#before-starting).
For a Factory job, use the project’s Factory configuration and session workflow.
Follow the project safety and coding rules throughout.

The **builder** implements the change and runs **script** steps as pass/fail
commands. The **reviewer** is a human or an agent instance that did not
author the change, and its only tasks are the assigned review and its
record. Tell the reviewer its role and step (Design check or Review). Give
it only the ticket, `{id}`, these instructions with `AGENTS.project.md`,
the review records, and the design and commits under review with the
repository path to read them. Stop and tell me if a separate reviewer is
unavailable.

Resolve worktree paths under the worktree root and `.dev/{id}/` note paths
to absolute paths from the main checkout. Use the ticket ID for `{id}`. Keep
notes untracked by listing `.dev/` in the repository's shared exclude file
(`info/exclude` in the common Git directory), not in a tracked file.

A worktree is **clean** when its index and tracked files match its `HEAD`,
counting edits Git hides from status (assume-unchanged or skip-worktree
entries).

Tell me about each transition, including retries, in one line with the
previous step, its outcome, and the next step. After Publish, after Cleanup,
or on handoff, give one line per step with its outcome or `skipped`.

## Steps

1. **Ticket** (me). Start from my ticket or issue. Ask for it and wait if
   one is missing.
2. **Classify** (builder). Record the ticket, a `risky` (database,
   migrations, auth, money, data deletion) or `routine` label, a one-line
   reason, and estimated branch diff size in `.dev/{id}/classify.md`. For a
   PR follow-up, record the intended PR URL there. The **branch diff** runs
   from the merge base of the ticket branch and `<landing-ref>` to the
   ticket branch. `<landing-ref>` is the local landing branch for local
   merges and the base ref, fetched first, for PRs. Count additions plus
   deletions, excluding generated files and directories listed in
   `AGENTS.project.md`. The size limit defaults to 500 lines. If the count
   exceeds the limit and my last approved count (if any), propose a split
   or explain why keeping the change whole is clearer. Wait for my answer
   and record the approved count. If a routine change proves risky at any
   step, pause, record the new label and reason here, and complete Design
   and Design check before continuing.
3. **Design** (builder, risky only). In `.dev/{id}/design.md`, summarize the
   change, its effect on data, and how to roll it back. Ask me about each of
   my decisions in [Think before coding](AGENTS.md#think-before-coding).
4. **Design check** (reviewer, risky only). Apply the [review rules](#review-rules)
   to the design. Before Build, the builder verifies that the current
   design hash matches the last one in `design-review.md` and every
   blocking finding is cleared.
5. **Build** (builder). On the first entry, create `{id}` under the
   worktree root on branch `{id}` using [Safety](AGENTS.md#safety). For
   retries, review fixes, and follow-ups, reuse the existing worktree after
   verifying that Git lists that path as a worktree on branch `{id}`. Keep
   the [worktree record](#worktree-record) from the first session on. Use
   the untracked inputs listed in `AGENTS.project.md` or identify the
   needed inputs (such as `.env` or local config) and propose listing
   them. Copy only missing inputs from the main checkout, leaving existing
   files as they are, and record the worktree-relative paths of the copies
   in `.dev/{id}/worktree-inputs.md`.
   Implement and exercise the change per
   [Goal-driven execution](AGENTS.md#goal-driven-execution).
   In `.dev/{id}/resources.md`, log each resource as you create it outside
   the repo and note which resources the feature needs after merge.
6. **Checks** (script). Run every check command the project declares in
   `AGENTS.project.md` or its build files (build, unit tests, linters,
   formatter). Return to Build on failure, then rerun Checks until all pass.
   If a required check cannot run, stop and report the blocker. If the
   project declares no checks, propose suitable ones or tell me there are
   none, ask me, and record my answer in `classify.md`. Record a gate I
   approve without checks as such.
7. **Freeze** (builder). Create a new commit with a Conventional Commits
   message. Preserve prior reviewed commits. Measure the committed branch
   diff. If it exceeds Classify's size limit and any approved count, apply
   the Classify approval rule before Review.
8. **Review** (reviewer). Apply the [review rules](#review-rules) to the
   frozen commit and verify the risk label. If a risky change was labeled
   routine, apply the reclassification rule in Classify before resuming
   Review. For risky changes, verify the design matches its checked hash
   and compare the code's data changes and rollback to that design. Return
   a changed design or material deviation to Design and Design check.
9. **Final gate** (script). Number each attempt. Give it its own record
   `.dev/{id}/gate-<n>.md` and inventory `.dev/{id}/gate-<n>-files.txt`,
   and leave earlier attempts' files unchanged.
   - Verify the ticket worktree's `HEAD` is the last reviewed commit and
     the worktree is clean. If it moved or is dirty, fail the attempt and
     return to Build.
   - Create a detached worktree for that commit at a fresh path, one that
     does not exist and that no registered worktree uses, by default
     `{id}-gate-<n>` under the worktree root. If that path is taken, leave
     it as it is and use another fresh path under the root. If none is
     available, stop and report the blocker.
   - Copy only the recorded untracked inputs from the ticket worktree and
     set up normal check dependencies.
   - Verify both worktrees are at that commit and clean, rerun Checks in
     the gate worktree, and verify both again. If either changed, fail the
     attempt and return to Build.
   - Save a [snapshot](#worktree-record) of the gate worktree, leaving out
     the copied inputs, as the inventory.
   - Remove the gate worktree this attempt created, and only that one,
     with all its files, even if the attempt fails.
   - For risky changes, verify the current design hash matches the hashes
     recorded for Design check and for the reviewed commit. On a mismatch,
     fail the attempt and return to Design.
   - Measure the branch diff against the landing ref, fetched first if it
     is remote. If it exceeds the size limit and any approved count, apply
     the Classify approval rule.
   - Pass only if every verification and check passes, every blocking
     finding is cleared, and the branch diff is within the limit or
     approved count. Record the outcome, gated commit, reviewed scope,
     design hash for risky changes, each check with its outcome, and the
     intended destination: the landing branch and, for PRs, the source and
     target repositories and branches and any PR URL.
   - A failed attempt authorizes nothing and voids the gate behind any
     approval or pending merge request for that commit. Record the cause.
     When a required check fails, return to Build to fix the cause, which
     sends the fix through Checks, Freeze, and Review, or record my
     acceptance of that check as flaky. Either way, publish or merge only
     after a fresh passing attempt. An earlier passing record still serves
     Cleanup for a merge completed before the failure.
10. **Publish** (builder, PR only). Publish the gated commit from the
    passing gate record to branch `{id}` in the source repository, for a PR
    into the target repository's landing branch.
    - Resolve remote aliases to GitHub host, `owner/repo`, and branch, and
      verify the configured source and target match the gate record.
    - For a follow-up, read the live PR's state, URL, source repository and
      branch, target branch, and head from the provider. Verify the PR URL
      in `classify.md` is open and its URL, source, and target match the
      gate record. If they differ, stop and ask me. Verify
      they and its head match the last entry in `.dev/{id}/publication.md`.
      If the live head differs or that entry is unavailable, publish only
      from a Review of the branch diff and a Final gate run after you saw
      that head. If you have no such Review and gate, return to Review for
      the branch diff and rerun Final gate. If the PR closed unmerged, stop
      and ask me. A replacement PR needs a Review of the branch diff and a
      new Final gate.
    - Push the gated commit under the push rule in
      [Safety](AGENTS.md#safety). For a follow-up, the destination tip must
      be the live PR head just verified.
    - Open the PR with an explicit source and target repository and branch,
      or update its title and description.
    - Read the live PR and verify its source, target, and head, and for a
      follow-up its URL, against the gate record. If they differ, stop and
      ask me. Otherwise append the live URL, source, target, and head with
      the gate attempt to `publication.md` as the last verified
      publication.
    - The description includes the ticket, risk label, checks run, review
      rounds per change, every low, withdrawn, or accepted finding, the
      target, and the merge command with the gated commit as the expected
      head. For a new PR, add that command once the URL exists.
11. **Approve** (me or another human reviewer, PR only). First the builder
    runs the [merge checks](#merge-checks) and reports the result. Approval
    is a human's explicit approval of the verified PR URL, source, target,
    head, and reviewed scope. The builder records it with those values in
    `.dev/{id}/approval.md`. When branch rules demand a provider review,
    that is required too.
12. **Merge** (PRs: a human merger with the builder; local merges: the
    builder). Record the passing gate attempt for this merge in
    `.dev/{id}/merge.md` before the merge or merge request.
    - For PRs, when the merger tells the builder they are ready, the
      builder reruns the [merge checks](#merge-checks), confirms the
      recorded approval covers the current identity and reviewed scope, and
      reports the result. Immediately after a pass, the merger submits a
      direct merge or a queue request for the PR URL with the gated commit
      as the provider-enforced expected head (GitHub:
      `gh pr merge --match-head-commit`). If the provider rejects the
      request for a head mismatch, handle it as a changed head under
      [Identity](#merge-checks).
    - The builder follows a queued or asynchronous request to a verified
      outcome, also when the submission itself is uncertain. While it is
      pending, rerun the identity and scope checks whenever the PR or its
      target changes. A failed recheck, any identity change, a failed gate
      attempt, or a withdrawn approval invalidates the request: the merger
      cancels it or removes it from the queue and verifies that it is
      gone. Return to the affected step and obtain fresh approval before
      retrying. If the request merged after it was invalidated, or its
      outcome cannot be verified, keep the ticket worktree and branch,
      report the status to me, and wait for my direction before Cleanup.
    - For local merges, verify the landing checkout under
      [Safety](AGENTS.md#safety). The landing tip must be an ancestor of
      the gated commit. If the branches diverged, follow catch-up in the
      ticket worktree and gate the new commit. Compare both the incoming
      commits and the actual diff from the current landing tip to the
      gated commit with the scope of the passing Review. If either extends
      outside that scope, return to Review for the branch diff, then Final
      gate. If the landing scope widened, remeasure the branch diff and
      apply Classify's count approval rule before seeking merge approval.
    - Record the landing tip and gated commit in `merge.md` and get my
      approval for that exact range. Ask me to hold other writes to the
      landing checkout and branch until the merge is done. If they cannot
      be kept stable, stop and report the blocker.
    - Immediately before merging, verify the landing checkout, the landing
      tip, and the gated commit again. If either end changed, repeat the
      range and size checks as applicable and get fresh approval. Run the
      Safety fast-forward to the gated commit.
13. **Cleanup** (builder). When a check here fails or cannot be verified,
    or an action fails, keep the ticket worktree and branch and report the
    reason and paths.
    1. Verify the merge yourself, even if I say it is merged. For a PR,
       the provider shows the recorded PR URL merged into the recorded
       target with the gated head. For a local merge, the gated commit is
       reachable from the landing branch. For a PR closed without merging,
       stop and ask me. Use the gate attempt last recorded in `merge.md`.
    2. Verify the ticket branch tip is that gated commit and the ticket
       worktree has branch `{id}` checked out at it.
    3. Inspect the ticket worktree. Preserve tracked edits, staged or not.
       Take a [snapshot](#worktree-record) and sort each path:
       - A nested repository is preserved with its contents, also inside
         a directory I approve. Removing one is a separate destructive
         action outside Cleanup.
       - A recorded input copy is disposable when it matches its main
         checkout source by file type and content or symlink target. A
         copy that no longer exists passes.
       - A [workflow output](#worktree-record) is disposable when its path
         and file type match the inventory of the gate attempt in
         `merge.md`. A symlink's target must match in every directory.
         For regular files outside generated directories listed in
         `AGENTS.project.md`, the content digest must match too.
       - Every other path is unknown and preserved, also inside generated
         directories. Report it with its inspected type and digest or
         symlink target.
    4. I can approve deleting reported untracked or ignored paths. For
       each path I approve, and each entry of an approved directory,
       record its inspected type and digest or symlink target from that
       report. Tracked or staged files and nested repositories stay.
    5. Delete disposable and approved paths one file at a time, then
       remove the directories that emptied. Immediately before each
       deletion, verify that the exact path is still untracked or ignored,
       still qualifies, and still has its inspected state. Preserve and
       report a path that changed, became staged or tracked, or belongs to
       a nested repository. A changed approved path needs my fresh
       approval. Then repeat the inspection in 3.
    6. Immediately before removing the worktree, repeat check 2 and
       confirm that removing it loses nothing: the worktree is clean, and
       every file and symlink on disk outside its `.git` is the working
       copy of a tracked entry. Git's status misses files inside nested
       repositories and submodule directories, so check for those directly.
       Then remove the worktree with Git's ordinary removal, never forced.
       Otherwise keep the worktree and branch and report the paths.
    7. Immediately before deleting branch `{id}`, verify that no worktree
       has that ref checked out or is rebasing or bisecting it. Use Git's
       ref identity to resolve case variants. Count aliases of the ticket
       ref as in use and treat refs Git verifies as distinct separately.
       Then delete the ticket ref in one update that succeeds only while
       it still points to the gated commit. If a check fails or the ref
       identity cannot be verified, keep the branch and report why.
    8. Keep `.dev/{id}/`. Get my explicit approval before stopping or
       deleting any resource in `.dev/{id}/resources.md`. Propose any
       lesson as an `AGENTS.project.md` entry or a new or improved project
       skill.

## Merge checks

The builder runs these for a PR before approval and again immediately before
merging. A check that fails or cannot be verified, such as a failed fetch,
stops the merge.

1. **Identity.** Read the live PR and compare its state, URL, source,
   target, and head with the last entry in `publication.md`.
   - Closed without merging: stop and ask me before any replacement.
   - A change you cannot verify against the intended PR and destination:
     stop and ask me.
   - A changed head: return to Review. Send any change to reviewed code
     through Checks and Freeze first.
   - A changed URL, source, or target: run check 2, and return to Review if
     it fails.
   - After any verified change, rerun Final gate, append the verified
     identity with that gate attempt to `publication.md` as the new
     baseline, and obtain fresh approval for that identity and scope.
2. **Scope.** Fetch the PR's current target branch. Compare the changes
   the intended merge method would introduce into that target with the
   passing Review's scope, including unchanged changes carried forward
   from earlier passing reviews. Verify the effects on the current
   candidate, including the paths changed by automatic merge resolutions.
   If the merge would introduce changes outside that scope, return to
   Review for the full branch diff against the current target, rerun
   Final gate, and obtain approval for the new scope. If the landing
   scope widened, remeasure the branch diff and apply Classify's count
   approval rule before seeking merge approval.
3. **Gate.** The latest gate attempt for the head passed and names this
   destination.
4. **Provider checks.** The PR has provider checks, they include every
   check the project declares, and they pass on the merge candidate: the
   head merged with the current target tip. If the PR route has no provider
   checks or they omit a declared check, stop and report the blocker before
   approval. A gate I approved without checks does not cover this. When the
   target advances, earlier results are stale.
5. **Freshness.** Verify from the target's branch rules that up-to-date
   checks or a merge queue require the provider checks in check 4 to pass
   on the fresh candidate for the chosen merge route and account. Treat
   freshness as unenforced if you cannot verify that coverage or if the
   account or route can bypass it, even when no bypass is used.
   - Enforced: rely on those requirements at merge time after the target
     advances.
   - Unenforced: without my recorded waiver for this PR and route, stop and
     ask me for one, and record my decision in `approval.md`. A waiver
     covers only the provider's enforcement. Immediately before merging
     under it, verify passing provider checks on the candidate formed from
     the gated head and the current target tip, such as a head that already
     contains that tip. A failed check or missing or stale evidence blocks
     the merge. The merger submits only a direct merge, never a queued or
     asynchronous request.
6. **Route.** The chosen route enforces the expected head. If it cannot,
   stop before the request and report the blocker. The target repository
   and landing branch must stay fixed from this check through the
   provider's final outcome. Use provider enforcement when it exists.
   Otherwise the merger arranges it with everyone who can retarget the PR.
   If a stable target cannot be arranged, stop before the request and
   report the blocker. Before a queued or asynchronous request, the merger
   verifies they can cancel it and check its outcome. If either control is
   missing, stop and report the blocker.

## Worktree record

Cleanup uses this record to tell workflow outputs from unknown files.

- A **snapshot** lists every untracked and ignored file and symlink in the
  worktree with its path, file type, and content digest (regular file) or
  link target (symlink). Use one digest method throughout, such as Git's
  object hash without filters. Compare symlinks by target without
  following them. List each nested repository, a directory with its own
  `.git` entry or a bare repository, as one entry without its contents.
- In `.dev/{id}/worktree-log.md`, keep a snapshot of the ticket worktree
  from the start and end of each session there and from immediately before
  and after each command that writes untracked or ignored files, such as
  input copies, dependency setup, and Checks. Log each such command with
  the paths it created or changed.
- A path is a **workflow output** only when a logged command created it
  (absent before, present after), every later change to it falls inside a
  logged command, and it is unchanged between all other consecutive
  snapshots, including each session's start against the previous end and
  its current state against the last one. Treat every other path as
  unknown, including one whose origin, current state, or continuity you
  cannot verify.

## Follow-ups

For a follow-up to an open PR or a catch-up merge, restart at Classify with
its own heading in `classify.md` and each review record. Restart the round
count at 1 and keep unresolved findings from earlier headings in scope.

To catch up, use the same landing ref as in Classify, fetched in Build if
it is remote. If the ticket branch already contains it, stop: there is
nothing to catch up. Otherwise start a merge of the landing ref into the
ticket worktree with Git's default merge strategy, not a configured one,
as a merge commit left uncommitted. Resolve conflicts and run Checks. Fix
any check failures in the pending merge and rerun Checks. Commit the merge
in Freeze once Checks passes.

## Review rules

Review against the ticket, `AGENTS.project.md`,
[Guidelines](AGENTS.md#guidelines) (Think before coding, Simplicity first,
Surgical changes), and [Safety](AGENTS.md#safety).

- Review the branch diff for new changes and local follow-ups. For PR
  follow-ups, use the last gated head published for the intended PR URL in
  `classify.md` and the same target, as recorded in `publication.md`.
  Compare it to frozen `HEAD`, or to the merge's first parent for a catch-up
  merge. Review the branch diff instead if a matching baseline is
  unavailable or is outside that history, if the merge base recorded for it
  is not an ancestor of the current merge base of `<landing-ref>` and
  `HEAD`, if a catch-up merge's second parent is not an ancestor of
  `<landing-ref>`, or if more than one catch-up merge follows the baseline.
- For a catch-up merge, also inspect each conflict resolution against what
  an automatic merge would produce (Git's remerge diff), and every change
  from the merge commit to the frozen `HEAD`.

### Severity

| Severity | Finding |
| --- | --- |
| Critical | Data loss, security hole, or broken build |
| High | Wrong behaviour on real input, unmet ticket requirements, a risky change labeled routine, or a design with no workable rollback |
| Medium | Untested risky logic, unrequested code or scope, or a design or diff that settles one of my decisions without asking |
| Low | All other findings |

Medium, high, and critical findings are **blocking**.

### Rounds

- Each round, the reviewer records its number and every new finding with
  severity and status (`open`, `fixed`, `rejected`, `withdrawn`, or
  `accepted`). For Design check, record the **design hash**, the Git
  object hash of `design.md`, in `.dev/{id}/design-review.md`. For Review,
  record in `.dev/{id}/review.md` the commit hash, risk label, scope
  (branch diff or incremental with its PR URL and baseline), the merge base
  of `<landing-ref>` and the commit, and checked design hash for risky
  changes. Record the comparison endpoints and any catch-up merge inspected
  so the actual changes reviewed can be reconstructed. Keep earlier
  rounds, updating only finding statuses there.
- A blocking finding is **cleared** when the reviewer marks it `fixed` or
  `withdrawn` or I accept it. A review passes when every blocking finding
  is cleared: Design check then proceeds to Build and Review to Final
  gate. A passing Review's **reviewed scope** is the commits and changes
  covered by the comparisons it records. An incremental Review includes
  the changes carried forward unchanged from earlier passing Reviews.
- The builder fixes each blocking finding or marks it `rejected` with a
  one-line reason. A rejected finding stays blocking. Resubmit revised
  designs and send code fixes through Checks and Freeze. In the next round,
  the reviewer marks confirmed fixes `fixed` and withdraws or reopens each
  rejection.
- Design check and Review each count their own rounds across revisions of
  the change. Only when round two or a later round ends with an uncleared
  blocking finding, stop and hand me the record. I can authorize another
  round or accept eligible findings by name. Record my decision with the
  exact design hash or commit hash, and mark only the named findings
  `accepted` for that hash. A finding that establishes a Safety violation
  or an unmet requirement of this workflow, such as a risky design with no
  workable rollback, is not eligible and blocks until it is fixed. Every
  other finding is eligible.
