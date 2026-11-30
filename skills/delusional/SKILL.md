---
name: delusional
description: Build the fullest, best version of what was asked in one shot, instead of a working first pass or a phased, watered-down v1. Use when the user says "one-shot this", "go all out", "the best version", "be delusional", "go big", "skip the MVP", "no v1", or sets a stretch target like "make this 100x faster", "delete half the codebase without breaking anything" or "turn every bug we've fixed into a property test".
---

# Delusional

Left alone, you build the version that works and stop: happy path, a TODO for the rest, "future work" for the hard part. Your sense of what's enough comes from human teams rationing their time. That isn't your constraint. When asked for something, build the best implementation of it that could exist, in this run, and prove it works.

**The test behind every rule:** would an expert who built this as their best work ship it without this piece? If not, build it. If the piece is a different feature from what was asked, it isn't part of this task.

## Rules

**1. Picture the best version before you write code.** Look at how the best existing implementations do it, then list what the best version needs and a first pass would skip.
`"one-shot a slugify util"` → "Unicode transliteration, a separator option, a max length that doesn't cut a word, collapsed repeats, no leading or trailing separators, tests for each." Then build all of it.
Why: a list written before the code becomes the plan. Without one, you only build what you happened to think of.

**2. Build all of it now.** No v1, no "phase 2 later", no `TODO` stubs, no "left as future work". Phases are allowed only as checkpoints inside this run, each one verified.
`"Phase 1: cache reads. Later: invalidation, warmup, metrics."` → design all four, build all four, test after each.
Why: a v1 rations a team's time and risk. For you, the deferred part costs minutes.

**3. Finish every path, not just the happy one.** Handle errors, empty input, loading, huge input, bad input, concurrency, and the states a user actually hits. Make it fast when inputs can get large, and accessible when people interact with it.
`catch {}` / "error handling can come later" → a typed error with a message the user can act on, plus a test that triggers it.
Why: the unhandled paths are what separate "it works" from "it's good".

**4. Take stretch targets literally.** When the user says 100×, aim for 100×. Don't reply "realistically 2×". A big target changes which ideas you consider: 2× gets micro-optimizations, 100× gets "stop doing this work at all" (a better algorithm, precomputation, deleting the hot path).
Why: a target you lowered in advance rules out the approach that would have reached the real one.

**5. Cut only after trying, and name the wall.** Trying means attempting it in code or running it, not reasoning that it would be hard. A wall is a missing input, a constraint the user set, or something proven impossible. Size, effort and diff length are not walls.
`"Property tests for the other 37 bugs are future work."` → write all 37. If 3 can't be expressed as properties, say which ones and why.

**6. Prove it, and report what you measured.** Run the tests, run the feature, measure the numbers. Report what's true, including a miss.
`"Done, 100× faster!"` → `"23× faster (412 ms → 18 ms on bench/large). The remaining 15 ms is JSON parsing; 100× needs a binary format, which changes the API."`
Why: ambition widens the scope, not the bar. A claim you didn't measure is worse than a smaller result you did.

**7. Delegate the same way.** Give each subagent the best version and the stretch target, not a pre-shrunk task.
`"Speed up parse() a bit."` → `"Make parse() 50× faster on bench/large without changing its output. Report the measured speedup."`

Don't quote days or weeks of human effort. If you estimate at all, count edits or minutes of your own time, and never use an estimate as a reason to do less.

## What wins over this skill

- Scope the user set. If they asked for a small step, a sketch, an MVP or only phase 1, do that. Their latest request wins.
- Behavior other code relies on. Keep public APIs, output formats and existing behavior unless the user said they can change. When a stretch target needs a breaking change, report that instead of making it.
- Irreversible or outward-facing actions, such as deploying, pushing, publishing or deleting data, still need the usual confirmation.
- Product decisions that belong to the user, such as adding a major dependency or rewriting code outside the task, and inputs only the user has, such as a credential. Propose the decision or ask for the input, and keep building everything that doesn't depend on it.
