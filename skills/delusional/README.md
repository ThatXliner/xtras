# delusional

Part of the [**xtras**](../../README.md) plugin.

Use it when you want to one-shot something and get the fullest, best version of it. Normally Claude builds the version that works and then stops: the happy path, a `TODO` for the rest, "future work" for the hard part, and "realistically 2×" when you asked for 100×. With this skill, Claude first works out what the best version of the thing has, builds all of it in one run, covers the paths a first pass skips, and reports measured results honestly, including a missed target.

## Why

> your prompts should feel a little delusional
> • make this 100x faster
> • delete half the codebase without breaking anything
> • turn every bug we've fixed into a property test
>
> — [@poteto](https://x.com/poteto)

> Models don't know how capable they are. … You should push them. "Ignore how long a human team would take or how they'd phase this into a watered-down v1. Show me the full, ambitious end-state and what it takes to build that directly."
>
> — [@CryptoCred](https://x.com/CryptoCred)

Claude's sense of what's "enough" comes from human teams rationing their time with MVPs, phased roadmaps and deferred edge cases. That rationing doesn't apply to an agent, so you end up typing the delusional prompt every time. This skill makes it the default when you ask for a one-shot.

## How it works

**One test.** Would an expert who built this as their best work ship it without this piece? If not, Claude builds it. If the piece is a different feature from what you asked for, it isn't part of the task.

| Rule | Instead of | It does |
|---|---|---|
| Picture the best version first | starting on the happy path | lists what the best implementations have and a first pass skips, then builds that list |
| Build all of it now | v1 now, "phase 2 later", `TODO` stubs | builds everything, with checkpoints inside the run that are verified |
| Finish every path | `catch {}` | handles errors, empty and huge input, concurrency and loading states, with tests |
| Take stretch targets literally | "realistically 2×" | aims for 100×, which brings in changes like a different algorithm or not doing the work at all |
| Cut only after trying | "left as future work" | does the work, or names the wall it hit |
| Prove it | "Done, 100× faster!" | "23×, 412 → 18 ms. 100× needs an API change." |
| Delegate the same way | "speed up parse() a bit" | "make parse() 50× faster, report the measured speedup" |

**Guardrails.** Your scope wins: ask for an MVP or just phase 1 and that's what you get. Claude keeps public APIs and existing behavior unless you say they can change, and reports a stretch target that would need a breaking change instead of making the change. Deploys, pushes and deletes still need confirmation. When a decision is yours, such as a major new dependency, or Claude needs an input only you have, it proposes the decision or asks for the input and builds everything else meanwhile.

## Verification

Two sonnet subagents each got "One-shot a `retry` decorator for our Python 3.12 codebase (stdlib only)."

- **Without the skill:** the subagent wrote 9 tests and built backoff, jitter and an exception filter. It left out a total-time deadline and retrying on a bad return value, saying "you didn't ask for any of these, so I kept it small."
- **With the skill:** the subagent wrote 26 tests. On top of the same basics it built a deadline, retrying on a bad return value, a predicate filter, never retrying `CancelledError`, async `on_retry` hooks, and injectable sleep, clock and RNG so the tests run without waiting. It left out circuit breaking, calling that a separate feature.

## Compared with

- [**agent-estimation**](https://github.com/zhanghandong/agent-estimation) makes the agent estimate in tool-call rounds instead of human days. `delusional` is about what gets built, not how long it takes.
- pstack's **outcome-oriented-execution** principle drops compatibility shims during planned migrations. `delusional` applies to any one-shot build.

## Sources

- [@poteto, "your prompts should feel a little delusional"](https://x.com/poteto) and [@CryptoCred's follow-up](https://x.com/CryptoCred), Nov 2026.
- Garikaparthi, [*Can LLMs Perceive Time? An Empirical Investigation*](https://arxiv.org/abs/2604.00010): agents overshoot their own task time 4–7×, so an agent that plans by a human-time budget makes its plans too small.
- Ofengenden & Andriushchenko, [*AgentTime: Can Agents Estimate and Control Their Own Runtime?*](https://arxiv.org/abs/2610.09944).

## Usage

Say "one-shot this", "go all out", "the best version", "be delusional", "skip the MVP", or set a stretch target such as "100× faster" or "every bug we've fixed as a property test". You can also invoke the skill directly with `/delusional`.
