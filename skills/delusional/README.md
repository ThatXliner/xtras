# delusional

Part of the [**xtras**](../../README.md) plugin.

Stops Claude from planning like a human team. Left to itself, Claude answers "make search good" with a six-phase roadmap and "about 7 to 9 working days". It answers "make this 100× faster" with "realistically, 2×", and it leaves the hard 37 property tests as "future work". This skill makes it design the finished version, build it in one run, aim at the target you actually set, and report the measured result honestly, including a miss.

## Why

> your prompts should feel a little delusional
> • make this 100x faster
> • delete half the codebase without breaking anything
> • turn every bug we've fixed into a property test
>
> — [@poteto](https://x.com/poteto)

> Models don't know how capable they are. They'll regularly estimate work to take days/weeks, then get it done in an hour. You should push them. "Ignore how long a human team would take or how they'd phase this into a watered-down v1. Show me the full, ambitious end-state and what it takes to build that directly."
>
> — [@CryptoCred](https://x.com/CryptoCred)

The research agrees on the cause. Agents anchor on human developer timelines and overestimate their own task time by 4–7×. A smaller target then gets a smaller approach. This skill moves that prompt from something you have to type each time into Claude's default.

## How it works

**One test.** Would Claude plan this smaller if the work cost it nothing? If the only reason to shrink is effort, it doesn't shrink.

**Six rules**, each with a bad and a good example in [`SKILL.md`](SKILL.md):

| Rule | Instead of | It does |
|---|---|---|
| Estimate in its own units | "2–3 weeks of work" | "about 40 edits, roughly an hour" |
| End state, not v1 | Phase 1 now, phases 2–4 "later" | designs all of it, builds it with verified checkpoints |
| Take the target literally | "realistically 2×" | aims for 100×, which brings in algorithmic changes and deleting work |
| Cut scope only after trying | "left as future work" | does it, or names the wall it hit |
| Scope widens, the bar doesn't | "Done, 100× faster!" | "23×, 412 → 18 ms. The rest needs an API change." |
| Delegate the same way | "speed up parse() a bit" | "make parse() 50× faster, report the measured speedup" |

**Guardrails.** If you ask for an MVP, you get an MVP. Deploys, pushes and deletes still need confirmation. When Claude is missing something only you can provide, such as a credential or a product decision, it asks for it and builds everything else in the meantime.

## Verification

Two sonnet subagents got the same request: add typo tolerance, ranking, facets and autocomplete to a Postgres ILIKE search, with a plan and a time estimate. The one without the skill gave six phases and "7 to 9 working days, 1.5 to 2 calendar weeks". The one with the skill designed the whole system in one pass, with a relevance test set and a measured baseline, and estimated "60 to 90 minutes of my time". It listed only the steps that really need the user: running the production migrations, saying where popularity data lives, and judging the ranking weights.

## Compared with

- [**agent-estimation**](https://github.com/zhanghandong/agent-estimation) fixes the estimate: count in tool-call rounds, not human days. `delusional` also fixes what follows from a bad estimate: phased v1s, lowered targets and deferred scope.
- pstack's **outcome-oriented-execution** principle drops compatibility shims during planned migrations. `delusional` applies to any task and is about scope and ambition.

## Sources

- [@poteto, "your prompts should feel a little delusional"](https://x.com/poteto) and [@CryptoCred's follow-up](https://x.com/CryptoCred), Nov 2026.
- Garikaparthi, [*Can LLMs Perceive Time? An Empirical Investigation*](https://arxiv.org/abs/2604.00010) (ICLR 2026 workshop): pre-task estimates overshoot actual runtime 4–7×, and 5–10× in multi-step agentic settings.
- Ofengenden & Andriushchenko, [*AgentTime: Can Agents Estimate and Control Their Own Runtime?*](https://arxiv.org/abs/2610.09944): agents' forecasts tend to overestimate their natural runtimes, and their estimates for "a skilled human" run 3–4× longer than for themselves.
- METR, [*Measuring AI Ability to Complete Long Tasks*](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/): the length of task agents can complete doubles about every 7 months, so a model's training-era sense of its limits goes stale quickly.

## Usage

The skill activates when you set a stretch target or say "go big", "be delusional", "skip the MVP" or "show me the end state". It also activates when Claude is about to estimate in days, split work into phases or defer the hard part. Invoke it directly with `/delusional`.
