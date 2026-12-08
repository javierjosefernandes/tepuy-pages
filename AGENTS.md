# Tepuy Pages

## Project instructions

- Read [AGENTS.project.md](AGENTS.project.md) for the project's tracker, checks, and conventions.
- For Factory tickets, use the assigned worktree. The project's `.factory.toml` defines verification and landing. Reply in the owning session when it asks for a decision.
- For direct work, use an isolated worktree and run the project's checks on the exact revision.

## Safety

- Keep secrets out of commits, logs, notes, and published material. Preserve existing edits, ignored inputs, and nested repositories.
- Get explicit approval for local merges and destructive or outward-facing actions. A human approves and merges direct-work PRs.
- Verify the destination, exact revisions, and outgoing scope before pushing or merging. Fast-forward the approved branch. A requested root-only instruction edit may use the verified landing checkout and direct push after checking permissions and scope.
- Remove only disposable check worktrees you created or the verified merged ticket’s worktree and branch.

## Guidelines

Behavioral guidelines to reduce common LLM coding mistakes. Use them with the project-specific instructions above. They favor caution over speed. Use judgment for trivial tasks.

### Think Before Coding

- State assumptions explicitly and ask when uncertain.
- Surface meaningful interpretations and tradeoffs before choosing.
- Point out a simpler approach and push back when warranted.
- If a requirement is unclear, stop, name what is unclear, and ask.

### Simplicity First

- Write the minimum code that solves the requested problem.
- Skip speculative features, single-use abstractions, unrequested configurability, and error handling for impossible cases.
- If 200 lines can be 50, simplify. Ask whether a senior engineer would find the solution overcomplicated.

### Surgical Changes

- Touch only what the task requires. Match the surrounding style and leave adjacent code, comments, and formatting alone.
- Mention unrelated dead code or broken behavior. Remove pre-existing dead code only when asked.
- Remove imports, variables, and functions your change made unused.
- Make every changed line traceable to the request.

### Goal-Driven Execution

- Define a verifiable result. Test invalid inputs for validation, reproduce a bug before fixing it, and verify behavior before and after a refactor.
- For multi-step work, state a short plan and name the check for each step.
- Run the checks and iterate until the success criteria are met.

Look for smaller diffs, fewer rewrites from overcomplication, and clarifying questions before implementation.
