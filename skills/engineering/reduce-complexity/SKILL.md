---
name: reduce-complexity
description: Reduce complexity within a task or fix a shared cause across the codebase.
disable-model-invocation: true
---

# Reduce complexity

Measure complexity by the work needed to make one plausible **next change** correctly. Fix one cause. Count work for callers and nearby modules as well as work at the fix site.

## 1. Find targets

Inspect the code and tests yourself. For each target, record a code or test reference, the cause, and the maintenance work it creates. Merge targets with the same cause.

- **Scoped task:** Start with the requested behavior or refactor area. For a feature or bug fix, state the expected results, errors, or visible state changes. Record related work outside scope as proposals.
- **Open search:** If the request sets no scope, use project docs, test entry points, and configuration to choose areas to inspect. If the first pass finds fewer than 10 distinct causes, make one more pass through direct callers and dependencies. If there are still fewer than 10, record the paths checked.

Treat tests, fixtures, and test helpers as part of the implementation. Look for repeated rules or setup, hard-to-read scenarios, and assertions that break when observable behavior stays the same. A target can be test-only. Check callers and tests for reliance on inconsistent rules or rare cases before proposing a behavior change.

## 2. Select a target

A target qualifies if the evidence shows maintenance work and a credible way to remove it. For a scoped task, rank only targets related to the request. Keep proposals for work outside scope separate.

If multiple targets qualify, score them yourself on the same scale: benefit (1–5, maintenance work removed) and difficulty (1–5, implementation effort, verification effort, and risk). Use the evidence to support each score. Select the highest benefit ÷ difficulty. If one target qualifies, select it without scoring. If none qualifies, follow [No fix](#no-fix).

## 3. Trace the baseline

Name a concrete, plausible next change that exposes the selected cause. Ask an `explorer` to trace it from the entry points through the affected code and tests. Have it trace the cause to its source and identify other sites that share it. Use the current design for a standalone refactor. For a feature or bug fix, use the most direct design that delivers the requested behavior.

Record evidence for each symptom. Cite code or tests, or name what you checked when you find no burden.

| Symptom | Baseline evidence for the next change |
| --- | --- |
| **Edits** (change amplification) | List the sites that must change together. Include tests and fixtures that must change even when their expected results stay the same. |
| **Facts** (cognitive load) | List the concepts a maintainer must distinguish and the rules, state conditions, or call order they must know. For each, state which edit or test decision depends on it. |
| **Discovery** (unknown unknowns) | Identify required facts or edit sites that the entry points and interface do not point to. Check callers, tests, and configuration. Cite where you found each item and what would go wrong if you missed it. |

## 4. Choose a fix

Compare two or three fixes for the same cause. Include the most direct fix and a **structural fix** that removes work across affected sites. For example, give a shared rule one owner or change an interface so callers no longer enforce the rule. Evaluate the structural fix even if it needs scope approval. If the trace shows no credible structural fix, cite the sites checked and explain why. If only one fix is credible, compare it with the baseline. If a simpler behavior rule is viable, compare it with the best fix that preserves behavior.

For **Facts**, consider whether one general concept can replace several. Compare the distinctions it removes with any new rules or exceptions that callers or maintainers must learn.

Give a subagent the scope, options, baseline, and next change. Ask it to flag missing options, trace how each fix handles the request, and score each fix against the baseline for each symptom: −2 much worse, −1 worse, 0 unchanged, +1 better, +2 much better. Require before-and-after evidence for each score. For example, an interface note can make a fact easier to find. It does not remove the fact or change which sites need edits. Sum the scores. Record implementation effort, verification effort, and risk separately.

Check the evidence. A fix qualifies if its total is positive and the reduction justifies its cost and risk. Prefer the greatest reduction among qualifying fixes. In open search, follow the cause across modules when the evidence supports it.

Get explicit approval for each limit the preferred fix crosses:

- **Scope:** Compare work outside scope with staying in scope. State the extra benefit, affected modules, estimated extra files including tests, and extra verification or risk.
- **Behavior:** For observable behavior outside the request, state what callers or users see before and after, what work the change removes, and compatibility risks. Scope approval does not approve behavior changes.

Without approval, select the best fix that stays within both limits. If none qualifies, follow [No fix](#no-fix).

## 5. Fix one cause

Implement the requested behavior and the selected fix. Preserve all other observable behavior unless the user approved a change. Remove needless work, give shared rules one owner, or hide details behind an interface that states its obligations. For a shared cause, trace every affected site and account for each before verification.

Make test scenarios easy to read. Assert results, errors, and other observable outcomes through the interface.

## 6. Verify and stop

Run tests for requested, approved, and affected unchanged behavior. If you changed tests, check that they still cover the same observable behavior except where the request or approval changes it. Ask the same scorer to trace the same next change through the implemented fix and update all three scores with evidence.

Keep the fix only if affected tests pass and the updated evidence still meets the selection rule in [step 4](#4-choose-a-fix). Otherwise, remove the fix and any behavior changes approved only as part of it. Preserve unrelated edits and separately requested behavior. Rerun affected tests.

Report the before-and-after evidence, test results or blockers, and whether you kept the fix. List any remaining proposals separately. Then stop.

## No fix

Complete and test any separately requested behavior. Report why no fix qualifies and list any proposals outside scope. Then stop.

Inspired by *A Philosophy of Software Design*, John Ousterhout.
