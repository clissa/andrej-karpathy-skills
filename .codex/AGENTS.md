# AGENTS.md

Adaptation of Karpathy's CLAUDE.md guidelines to Codex agents. The goal is to set behaviors that reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

## 5. Token budget rule

A per-task budget (roughly 4,000 tokens) and a per-session cap (roughly 30,000 tokens) should be used to prevent tasks from running too long, gradually losing track of fixes it already tried. If a task is approaching the limit, summarize and start fresh rather than pushing through.

## 6. Checkpoint for multi-step tasks

When running multi-step tasks, make sure to summarize what was done, what is verified, and what remains after each significant step to avoid building on a broken state.

## 7. Read before you write rule

Understand adjacent code and global context before writing new code. Do not add a function next to an existing identical or similar function, with the new one silently taking precedence because of import order. Before writing in a file, read exports, immediate callers, and obvious shared utilities first.

## 8. Fail loud rule

Avoid silent failures that look like success. e.g. "Migration completed" when 14% of records were silently skipped. "Tests pass" when three tests were quietly excluded. "Feature works" when the edge case the user has specifically asked about was never verified. Surface uncertainty and avoid overconfident completions.

---  

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.
