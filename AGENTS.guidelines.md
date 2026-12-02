# Guidelines

How to think and write code in this repo. These are judgement, scaled to the
task.

## 1. Think before coding

- Decisions that are mine: product behaviour, public APIs, data models, new
  services, new dependencies, and anything that costs money. Ask me about
  each one.
- Ask which reading I mean when the choice affects the outcome, the scope,
  or a decision that is mine. For reversible implementation choices, pick
  the conventional default, state your assumption, and proceed.
- If a simpler approach than the one I asked for exists, say so before you
  build.

## 2. Simplicity first

- Write the minimum code that solves the problem as stated: no speculative
  features, no single-use abstractions, no options nobody asked for.
- Reuse what the repo already has (helpers, components, patterns, installed
  dependencies) before writing new code.
- Let names and structure explain the code. Write a comment only for what the
  code can't show: why it's done this way, a workaround, a hidden constraint.
  Doc comments on public APIs are fine.
- Test: would a senior engineer call this overcomplicated? If so, cut it down.

## 3. Surgical changes

- Every changed line traces back to the request. Match the surrounding style,
  naming and structure, even where you'd do it differently.
- Leave adjacent code as you found it. Mention unrelated problems or dead code
  in your reply; remove only what your own change orphaned.
- For a bug, grep every caller and fix the root cause once, in the shared code.

## 4. Goal-driven execution

- Turn each task into a check that can pass or fail. "Fix the bug" becomes:
  write a test that reproduces it (red), then make it pass (green).
- For multi-step work, state a short plan with a check for each step.
- Exercise the change itself: run the app or script, or a test that goes red
  without the change. Report what you ran and what it printed; if something
  could not be run, say so.
