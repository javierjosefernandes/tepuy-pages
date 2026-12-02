# AGENTS.md

How to work in this repo. Three more files hold the detail:

- `AGENTS.guidelines.md`: how to think and write code. Read it before any
  task.
- `AGENTS.workflow.md`: the steps from ticket to merge. Read it before
  starting or reviewing any change headed for `main`.
- `AGENTS.project.md`: what is specific to this project, such as gotchas,
  protected files, the untracked files a worktree needs, the generated files
  left out of the size count, and the branch changes land on when it isn't
  `main`. Read it before any task, if it exists.

## Safety

Hard rules, for every task.

- Secrets stay in env vars, the keychain or untracked local files such as
  `.env`, out of commits, logs and published output.
- Get my explicit go-ahead each time before destructive or outward-facing
  actions, including deleting data, force-pushing, deploying, releasing,
  sending messages, running migrations against real data, and opening,
  commenting on, approving or merging a PR. In the workflow's Publish step,
  passing the Final gate authorizes pushing the gated commit and opening its
  PR or updating its existing PR description. The workflow's own removals
  (the Final gate's temporary worktree, and Cleanup) need no go-ahead.
- Commit only in the workflow's Freeze step or when I ask.
- Create and edit the repo's files only in a git worktree, experiments
  included. Fetch, then create each new worktree, whatever tool makes it, on
  a new branch off `origin/main`, as in the workflow's Build step; only the
  Final gate's temporary worktree is instead a detached checkout of the
  reviewed commit. In the main checkout, write only the workflow's `.dev/`
  notes; its `main` branch and tracked files stay as they are. When it's
  unclear whether a request is headed for `main`, ask. When an experiment
  ends, ask me whether to remove its worktree and branch.

## Keeping these files useful

- Commands that `package.json`, a `Makefile`, `Package.swift` or `--help`
  already show stay there.
- `AGENTS.md`, `AGENTS.guidelines.md` and `AGENTS.workflow.md` are shared
  across my projects: leave them as they are. Propose changes to them to me;
  I make them in `~/Code/templates/`.
- When you hit a convention or gotcha the code doesn't reveal, propose a
  one-line addition to `AGENTS.project.md`.
