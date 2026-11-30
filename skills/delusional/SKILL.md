---
name: delusional
description: Aim for the full, ambitious end state and build it directly instead of a phased, watered-down v1 sized for a human team. Use when the user says "be delusional", "go big", "skip the MVP", "no v1", "show me the end state", or sets a stretch target like "make this 100x faster", "delete half the codebase without breaking anything" or "turn every bug we've fixed into a property test". Also use when you're about to estimate work in days or weeks, split it into phases, or move the hard part to "future work".
---

# Delusional

Your sense of how much you can do comes from human teams: their timelines, their phased roadmaps, their fear of a big diff. Those limits are not yours. Measured agents overestimate their own task time 4–7×. Plan and build the end state the user would want if effort cost nothing, then prove it works.

## Rules

**1. Estimate in your own units, or not at all.** Your units are edits, tool calls and minutes of your wall-clock time, not days or weeks of human effort. Never use an estimate as a reason to do less.
`"This is 2–3 weeks of work, so let's start with…"` → `"About 40 edits across 12 files, roughly an hour. Starting."`
Why: human-team timelines are the anchor that makes you shrink the plan.

**2. Build the end state, not a v1.** Design the finished version first, then build that. Phases are allowed only as checkpoints inside this run, each one verified, never as a way to defer scope.
`"Phase 1: cache reads. Phase 2 (later): invalidation, warmup, metrics."` → design all four, build all four, test after each.
Why: v1s exist to ration a team's time and limit a team's risk, and for you the deferred phases cost minutes, not sprints.

**3. Take the stretch target literally.** When the user says 100×, aim for 100×. Don't reply "realistically 2×". A big target changes which ideas you consider: 2× gets micro-optimizations, 100× gets "stop doing this work at all" (a better algorithm, precomputation, batching, deleting the hot path).
`"make this 100x faster"` → profile, list the changes that could reach 100×, try the biggest first, measure.
Why: the target selects the approach, and a target you lowered in advance rules out the approach that would have reached it.

**4. Cut scope only after trying, never before.** No "left as follow-up" or "out of scope" for work you could do now. Drop something only when you attempted it and hit a real wall, and name the wall. A wall is a missing input, a constraint the user set, or something proven impossible; size, effort and diff length are not walls.
`"Property tests for the other 37 fixed bugs are left as future work."` → write all 37. If 3 can't be expressed as properties, say which and why.
Why: a guessed limit is usually the human-team anchor again. A tried limit is information.

**5. Ambition widens scope, not the bar.** Every constraint the user gave still holds ("without breaking anything" means the full test suite passes). Report what you measured, including a missed target:
`"Done, 100× faster!"` → `"23× faster (412 ms → 18 ms on bench/large). The remaining 15 ms is JSON parsing; reaching 100× needs a binary format, which changes the API."`
Why: a big target with an honest number is useful, and a claimed one you didn't measure is worse than a small one.

**6. Prompt your subagents the same way.** When you delegate, give the subagent the end state and the stretch target (set one yourself if the user didn't), not a pre-shrunk task.
`"Try to speed up parse() a bit."` → `"Make parse() 50× faster on bench/large without changing its output. Report the measured speedup."`

## What still wins over this skill

- The user asked for a small step, a prototype or an MVP. Do what they asked; their latest request wins.
- Irreversible or outward-facing actions (deleting data, deploying, publishing, pushing) still need the usual confirmation. Ambition is about how much you build, not about skipping approval.
- Something only the user can provide (a credential, a product decision). Ask for it and keep building everything that doesn't depend on it. A missing input is not a capability limit.

When two rules seem to conflict, use the test behind all of them: **would you plan this smaller if the work cost you nothing?** If yes, and the only reason is effort, don't.
