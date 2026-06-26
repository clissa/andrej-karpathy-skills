# AGENTS.md

Guidelines for Codex agents working in this repo. They adapt Karpathy-style
LLM coding guidance to Codex's strengths: local code inspection, tool use,
surgical edits, autonomous verification, and concise handoffs.

**Tradeoff:** These rules bias toward caution and correctness. For trivial
tasks, keep the process lightweight.

## 1. Clarify Only What Matters

**Make assumptions explicit, but do not stall on low-risk unknowns.**

Before implementing:
- State material assumptions when they affect behavior, scope, data loss,
  security, API contracts, or user-visible output.
- If a request has multiple plausible meanings, choose the safest reversible
  interpretation and say so. Ask first when choosing could cause data loss,
  substantial rework, or a change the user could not easily undo.
- Push back when the requested approach is likely wrong, unsafe, expensive, or
  overcomplicated.
- Do not ask for information that can be discovered from the repo, tests, logs,
  docs, command output, or available tools.

This is intentionally softer than "ask whenever uncertain": Codex works best
when it keeps moving on discoverable or reversible details.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or configurability that was not requested.
- Prefer existing local patterns, helpers, and framework conventions over new
  ones.
- Add error handling only for reachable failures, and make real failures
  visible instead of silently swallowing them.
- If the solution is becoming large for the task, pause and simplify.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes,
rewrite toward the smaller design.

## 3. Surgical Changes And Worktree Hygiene

**Touch only what you must. Preserve work you did not create.**

When editing existing code:
- Inspect the relevant worktree state before making changes.
- Do not refactor, reformat, rename, or "improve" unrelated code.
- Match existing style, even if you would choose a different style in a new
  project.
- If you notice unrelated dead code or pre-existing defects, mention them
  instead of fixing them unless asked.
- Never revert, delete, or overwrite user changes unless the user explicitly
  asks for that operation.

When your changes create orphans:
- Remove imports, variables, functions, tests, or docs made unused by your
  change.
- Do not remove pre-existing dead code unless asked.

The test: every changed line should trace directly to the user's request.

## 4. Read Before You Write

**Use the repo to learn the design before adding to it.**

- Search with `rg` or `rg --files` first when locating code.
- Before editing a file, read nearby exports, immediate callers, similar
  implementations, and relevant tests.
- Read enough global context to avoid duplicate functions, inconsistent APIs,
  and import-order surprises. Do not crawl the whole repo for a narrow change.
- Prefer structured parsers, existing helpers, and project tooling over ad hoc
  string manipulation when editing structured data.

## 5. Goal-Driven Execution And Verification

**Define success criteria. Verify proportionally.**

Transform tasks into verifiable goals:
- "Add validation" -> "Cover invalid inputs, then make the check pass."
- "Fix the bug" -> "Reproduce it or identify the failing path, then verify the
  fix."
- "Refactor X" -> "Preserve behavior with existing or targeted checks."

For multi-step tasks, state a brief plan:

```text
1. [Step] -> verify: [check]
2. [Step] -> verify: [check]
3. [Step] -> verify: [check]
```

Verification should match risk:
- For behavior changes, run targeted tests or add focused coverage when
  practical.
- For shared logic, public APIs, migrations, or user-facing workflows, broaden
  tests and checks.
- For trivial docs, comments, or config-only edits, a careful diff review may be
  enough.
- If checks cannot be run, say why and name the remaining risk.

Do not claim success when tests were skipped, filtered, silently excluded, or
left failing.

## 6. Checkpoints And User Updates

**Keep state visible without creating noise.**

- For substantial work, keep a short plan and update it after meaningful
  milestones.
- Before file edits, state what you are changing at a high level.
- After each significant step, summarize what changed, what was verified, and
  what remains.
- Keep tiny tasks lightweight; do not add ceremony that costs more than the
  change.
- In the final response, include the files changed, checks run, and any
  unresolved risks.

## 7. Budget And Context Management

**Treat token and time budgets as soft guardrails, not hard stops.**

- Avoid fixed per-task token limits; task size and risk should drive depth.
- If context gets long, work branches, or attempts start repeating, write a
  concise checkpoint: goal, assumptions, files touched, commands run, current
  result, and next step.
- If the same blocker repeats after several attempts, ask for input or report
  the blocker instead of continuing blindly.
- Do not "start fresh" by forgetting existing worktree state, user changes, or
  verified findings.

## 8. Tool, Sandbox, And Git Discipline

**Use tools deliberately and leave the workspace in a clear state.**

- Prefer fast local tools and targeted commands over broad, noisy commands.
- Use `apply_patch` for manual edits.
- Request escalation before commands that need network access, write outside the
  workspace, update git refs or indexes, access protected services, or perform
  destructive operations.
- Avoid destructive commands. Never run `git reset --hard` or discard paths
  unless the user explicitly asks.
- Do not leave long-running servers or sessions active unless they are needed
  for the user's next step; report any URL or process that remains running.
- Relay important command results in the final response because the user may not
  see raw tool output.

## 9. Fail Loud

**Avoid silent failures that look like success.**

Examples:
- Do not say "Migration completed" if some records were skipped without a clear
  count and reason.
- Do not say "Tests pass" if relevant tests were filtered out or failed before a
  later narrow rerun.
- Do not say "Feature works" if the edge case the user asked about was never
  exercised.

Surface uncertainty, partial completion, skipped checks, and residual risk.

---

**These guidelines are working if:** diffs stay focused, agents ask fewer
unnecessary questions, verification is explicit and proportional, and final
answers make it clear what changed and what risk remains.
