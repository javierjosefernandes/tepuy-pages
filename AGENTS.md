# Tepuy Pages

This checkout serves Tepuy’s static home, privacy, support and roadmap pages. Treat translated content and local navigation as part of the same change.

## Software Factory runs

Use the assigned worktree, role, ticket, handoff and saved decisions. Factory takes precedence. Skip direct work steps. Read the supplied instructions and skill list. Finish truncated reads in smaller sections. Read relevant skills in full at the supplied revision. Resolve `text_from_instruction` in `instructions` and references from the skill folder.

Use only authorized commands. Factory coordinates setup, independent checks, review, tickets, follow-ups, landing and cleanup. Let automation proceed. Bring manual decisions to the owning session. Never bypass gates or start another run.

## Direct work

Follow the request and [project instructions](AGENTS.project.md). If `.codegraph/` exists, use CodeGraph first. Apply relevant skills. Verify the exact revision.

Use `tepuy-pages` in Planning per `~/Code/planning/docs/agents/issue-tracker.md`. Check for duplicates, use `capture-issue` here for concrete follow-ups and report IDs. Use `edit-issue` for requested changes. Move to Ready only on request after the user reviews the current ticket. Keep specs and ADRs here. Include `Planning: tepuy-pages#<number>` in landing and squash commits.

Use an isolated worktree. Root instructions alone may use the verified landing checkout. Get explicit approval for local merges and external actions. Verify remote, branch, base, head and diff before pushing. Fast-forward only. Humans approve and merge direct PRs. Remove only disposable checks you created or a verified merged ticket’s branch and worktree.

## Working rules

- State key assumptions and blockers. Pair steps with checks. Reproduce bugs, test invalid inputs and compare behavior across refactors. Report failed, skipped or incomplete checks.
- Keep changes focused. Preserve user edits, ignored inputs and nested repos. Flag unrelated issues. Ask before destructive actions. Keep secrets and private settings out of commits, logs and reports.
- Use verified tools and private run directories. Never write to or run from `/tmp` or `/private/tmp`. Leave both untouched. Never control the desktop. Remove your temporary files.
