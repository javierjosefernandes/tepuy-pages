# AGENTS.md

## Before starting

- Read `AGENTS.project.md` if it exists. It can set the landing branch,
  landing remote, base ref, merge path, PR source and target repositories,
  worktree root, size limit, check commands, generated files and
  directories, untracked inputs, and conventions. Follow Safety, Think before coding,
  and the bug check in Goal-driven execution. For direct work, also follow
  the Workflow instructions. When a project rule
  conflicts with one of these, follow the rule here and tell me which
  project rule conflicts.
- For a Factory job, use the worktree assigned by Factory. The implementing
  session commits the change there and submits the exact commit. The local, Git-ignored
  `.factory.toml` controls preparation, checks, independent review, landing,
  and cleanup. Record my approval of the exact candidate and landing action
  through the Factory session. Factory performs the approved landing and any
  configured push. Follow the project safety and coding rules during the job.
- For direct repository work only. Read [Workflow](AGENTS.workflow.md) before starting or reviewing a change
  headed for the landing branch.
- For direct repository work only. Resolve the landing settings before relying on them. Use the values in
  `AGENTS.project.md` where set. The landing branch defaults to `main` and
  the merge path defaults to PR when a remote exists and local merge
  otherwise. With remotes, the landing remote defaults to the landing
  branch's upstream remote. If you cannot resolve exactly one configured
  landing remote before relying on it, stop and ask me. The PR target
  repository defaults to the landing remote's repository, and the PR
  targets its landing branch. The PR source defaults to the ticket branch
  in the resolved target repository, with the ticket branch in the fork
  as the source when a fork is configured. For PRs, the base ref defaults
  to the resolved target repository's landing branch and must track it.
  For local merges, use the local landing branch as the base ref. Before
  using a remote branch, fetch it so your copy matches the remote's current
  tip, even when the remote's fetch configuration leaves that branch out.
- If the provider, its allowed merge methods, a required reviewer, or
  workspace permissions cannot support a step safely, stop at that step and
  report the specific blocker.

## Safety

- Keep secrets in environment variables, the keychain, or untracked local
  files such as `.env`, out of commits, notes, logs, and published output.
  Remote URLs can embed credentials: show a URL only with them removed.
- Get my explicit approval each time before destructive or outward-facing
  actions, including data deletion, force-pushes, deploys, releases, sending
  messages, real-data migrations, deleting or shutting down external
  resources, and opening, commenting on, approving, or merging PRs. For a
  Factory job, record the exact landing approval through its session. For
  direct work, get my explicit approval for a local merge. A human approves
  and merges direct-work PRs. The following actions are preauthorized for
  direct work:
  - A passing PR Final gate authorizes pushing the gated commit to its
    verified destination and opening its intended PR or updating that PR's
    title and description.
  - The AGENTS-only shortcut authorizes its push once its checks pass.
  - Final gate may remove the gate worktree it created for that attempt.
  - Cleanup may remove a verified merged ticket's worktree and local
    branch.
- For direct work, a preauthorized push updates one branch ref in one
  verified repository.
  Stop and tell me when a check here fails or cannot be verified.
  1. Destination. Of the URLs Git would push to for the remote, after its
     URL rewriting, pick the one that names the verified repository: the
     PR source for Publish, the landing remote's repository for the
     shortcut. If none names it or the match is unclear, stop. Use that
     exact URL to read the tip and to push, and keep Git from rewriting it
     again.
  2. Range. Read the destination branch's current tip at that URL. An
     existing tip must be an ancestor of the commit; leave a diverged
     branch as it is. Then fetch the target landing branch. Every commit
     the push would add that it lacks must be covered by the
     authorization: the gate's reviewed scope for Publish, the one new
     commit for the shortcut.
  3. Push. Create or fast-forward only that branch to the commit, on
     condition that its tip is still the one you read, or that it is still
     absent. Git configuration can add tags, submodule pushes, other refs,
     or other URLs to a push: preview it, and push only when the preview
     updates that one ref at that URL and nothing else.
  4. If the push is rejected, verify the destination and range again and
     rerun any gate the new state affects before retrying.
- For direct work, the landing checkout is the main checkout with the
  landing branch checked out. Before the AGENTS-only shortcut or a local
  merge writes there, verify that the main checkout has the landing branch
  checked out. On another branch or a detached `HEAD`, stop and ask me. Change it only by a
  fast-forward to the intended commit that keeps existing edits and
  untracked and ignored files. Git's merge overwrites ignored files by
  default, and configuration can make it create a merge commit, squash, or
  autostash: rule each of these out. If the fast-forward would overwrite a
  file, stop and report the path. Afterwards verify `HEAD` is the intended
  commit; otherwise stop and tell me.
- AGENTS-only shortcut. A change I ask for that touches only `AGENTS*.md`
  files at the repository root skips Workflow and the commit and worktree
  rules below. A change that also touches any other file, including a
  nested `AGENTS.md`, follows Workflow. In the main checkout:
  1. Verify the landing checkout.
  2. With a remote, resolve the landing remote and branch. Verify from the
     provider's branch rules and protection that this account may push to
     the landing branch directly without a bypass. If it may not, or that
     cannot be verified, stop and report the blocker. Fetch the remote
     landing branch and fast-forward the local landing branch to it. If
     the local branch has commits the remote lacks, stop and ask me.
  3. If a requested file is untracked, already has staged or unstaged
     edits, or has edits Git hides from status (assume-unchanged or
     skip-worktree entries), stop and ask me before editing it. The commit
     takes the whole file, so continue only once I say those edits land
     with this change or I have cleared them. Edit, then commit only the
     requested files, leaving every other staged and unstaged edit as it
     was. Verify the commit holds only the requested edits.
  4. With a remote, repeat the permission check from step 2, then push
     under the push rule above. The range must be exactly the new commit.
     If the push is rejected because the remote advanced, stop and ask me.
- Commit only at Freeze or when I ask.
- For direct repository work only. Make all repo edits in a Git worktree, including experiments. Leave the
  main checkout on its branch: never switch branches, create and switch to
  one, or stash there; start a worktree instead. The worktree root is
  `../<repo>-wt/` beside the main checkout unless
  `AGENTS.project.md` sets one. A root inside the main checkout must be
  ignored by Git there; worktrees in it don't count as main-checkout
  writes. Before creating a worktree, verify the root is writable in this
  workspace, and report the blocker if it is not. Create each editing
  worktree on a new branch from the base ref, fetched first if it is
  remote. Final gate uses a detached worktree at the reviewed commit.
  Write to the main checkout's working tree and the landing branch only
  through the AGENTS-only shortcut, an approved local merge, or `.dev/`
  workflow notes. Ask if it is unclear whether a request targets the
  landing branch. When an experiment ends, ask whether to remove its
  worktree and branch.

## Guidelines

Scale these guidelines to the task.

### Think before coding

- Ask me about each decision involving product behaviour, public APIs, data
  models, services, dependencies, or anything that costs money.
- Ask me to resolve ambiguity that affects the outcome, scope, or one of
  those decisions. For reversible implementation choices, pick the
  conventional default, state your assumption, and proceed.
- Point out any simpler approach before building.

### Simplicity first

- Write the minimum code for the requested features and options. Add an
  abstraction only when a second caller needs it.
- Reuse existing helpers, components, patterns, and dependencies.
- Let names and structure explain the code. Reserve comments for public API
  docs and what the code cannot show (rationale, workarounds, hidden constraints).

### Surgical changes

- Tie every changed line to the request. Match surrounding style, naming,
  and structure.
- Report unrelated problems or dead code in your reply. Limit incidental
  cleanup to code your change orphaned.
- For a bug, trace every caller and fix the root cause once in shared code.

### Goal-driven execution

- Give each task a pass/fail check. For bugs, reproduce the failure with a
  test first, then make it pass.
- For multi-step work, state a short plan with one check per step.
- Exercise the changed behaviour with the app, script, or a test that fails
  without the change. Report what you ran, its output, and anything you
  could not run.

## Maintaining these instructions

- Treat project copies of these two shared templates as read-only. Propose
  edits to me for `~/Code/templates/`.
- Use build files and `--help` as the source for commands. Propose a one-line
  `AGENTS.project.md` entry for conventions or gotchas the code does not
  reveal.
