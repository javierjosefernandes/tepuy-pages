# Tepuy Pages

## Direct work

Read the [project instructions](AGENTS.project.md) for Planning, repository conventions and checks.

- Use an isolated worktree and check the exact revision. For requested edits limited to root instructions, you may use the verified landing checkout and an authorized direct push.
- Get explicit approval for local merges and external actions. A human approves and merges direct-work pull requests.
- Verify permissions, destination, revisions and outgoing changes before pushing or merging. Fast-forward only the approved branch.
- Remove only disposable check worktrees you created or a verified merged ticket’s worktree and branch.

## Working rules

- State assumptions that affect the outcome and raise blockers early. Pair each step of a plan with a check.
- Keep changes small, follow local conventions and remove leftovers from your work. Report unrelated problems separately.
- Reproduce bugs before fixing them, test invalid inputs and compare behavior before and after refactors. Report failed, skipped or incomplete checks.
- Preserve existing edits, ignored inputs and nested repositories. Keep secrets and private settings out of commits, logs and reports. Ask before taking destructive actions yourself.
- Use private run directories. Never write to or run from `/tmp` or `/private/tmp`. Leave their contents untouched. Do not control the desktop.
