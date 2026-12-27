# Evidence behind the rules

Each claim is marked **measured** (a published experiment or our own count), **vendor** (stated in documentation without a published method), **practitioner** (advice from someone who runs many agents) or **experience** (seen in our own work, not tested). "Vendor-measured" means the company tested its own product. Pages were read on 2026-12-27. Most of the papers are recent preprints that nobody has replicated.

## Our own usage

Shares from one heavy user's Claude Code transcripts over a few days. Costs are weighted at API list prices, because subscription plans don't publish their weighting.

| Where it went | Share |
|---|---|
| Tokens that were cache reads | 95% of tokens, 30% of cost |
| Cache writes | 4% of tokens, 48% of cost |
| Output | 0.6% of tokens, 22% of cost |
| Uncached input | under 0.1% of both |
| Main threads / subagents | 49% / 51% of cost |
| Calls with over 200,000 tokens of context | 52% of main-thread cost, 54% of subagent cost |
| Rebuilding a cache that expired during a pause | 20% of cost: subagents 15%, main threads 5% |
| Rebuilding after compaction | 2% of cost |
| First call of every thread | 2.5% of cost |
| Switching model inside a thread | 0.1% of cost |

- **Pauses.** Most of the subagent rebuilds came straight after a shell command. Estimated from the same data and not tested, checking in every 4 minutes would have saved about 13% of the total cost. A one-hour cache for subagents would have saved about 6%, because every write then costs more.
- **Tool output.** Shell commands produced 85% of tool-result text. The 10% of results over 10,000 characters held 61% of it.
- **Screenshots.** A single image added a median of about 2,200 tokens, and 4,800 at the 90th percentile.

One user's habits decide these shares, so measure your own before relying on them. A study of twelve models found a similar split for one of them, Sonnet 4.5: cache reads were 95% of tokens and 52% of cost. [How do agents spend your money][spend]

## Rule by rule

**Delegate or not**
- Measured: on building whole repositories, letting GPT Sol start subagents of its own kind added about 1 to 5 points at 2.6 to 3.8 times the cost, and at equal cost one agent matched or beat them. Cheaper Luna subagents cost more too ($5.12 against $3.02 and $6.08 against $5.69) and scored about 2 points lower. On one of the two benchmarks the subagents finished sooner. So delegating is for time, room and separate work, not for savings by itself. [Parallel subagents][parallel]
- Measured: across 260 configurations, average multi-agent results ranged from 81% better than one agent on a finance benchmark, where the work splits cleanly, to 70% worse on step-by-step planning. On SWE-bench Verified every multi-agent setup did worse, but with only 20 tasks. [Scaling agent systems][scaling]
- Vendor-measured: delegation beat one model alone in two situations, work larger than one context window and routine work with a few very expensive cases. [Anthropic, cost and intelligence][cost]
- Practitioner: poteto found that agents without a shared command-line tool rebuilt the verification steps each time, each in their own way. One tool saves tokens and makes every run repeatable. [pstack guide][verify], [interview at 22:49][interview]

**Model and effort**
- Measured, independent: on the Artificial Analysis coding agent index, Opus 5.6 scored 57.5 at `low` for $1.56 a task and 59.7 at `xhigh` for $3.11. Sonnet 5.6 scored 48.5 at `low` for $0.51 and 57.2 at `xhigh` for $1.68. Sol 6.2 scored 45.4 at `medium` for $0.57, 49.8 at `xhigh` for $0.90 and 48.6 at `max` for $1.22. Terra 6.1 scored 48.6 at `max` for $1.53, with over 4 times the tokens of Sol at `xhigh`. This compares each model inside its own tool, not models alone. [Artificial Analysis][aa]
- Measured, independent: on 100 fresh tasks at `high`, Astra 6.3 solved 79.3% at $1.87 a task, Fable 5.2 78.0% at $6.83, Sol 6.2 72.7% at $0.51 and Opus 5.5 68.3% at $1.31. Opus 5.6 isn't listed. [SWE-rebench][rebench]
- Measured by Cursor, which sells a coding agent: Sol 6.2 scored 38.4% at `low`, 50.5% at `medium` ($0.79) and 53.8% at `xhigh`. Sonnet 5.6 scored 51.1% at `medium` ($0.92). Terra 6.1 scored 43.6% at `medium` ($0.37). Haiku 5.5 scored 34.2% and Luna 6 25.5% at `medium`. [CursorBench][cursorbench]
- Measured by CodeRabbit, which sells code review: as reviewers at `high`, 27.5% of Sol 6.2's comments were right, against 45.0% for Terra 6.1 and 38.5% for Opus 5.6. [CodeRabbit][coderabbit]
- Our reading of the parts of those scores, with less certainty: Sol does best on terminal work. Nobody we found has compared worker models under one orchestrator, so which jobs suit which tier is still partly experience.
- Measured: starting at low effort and retrying at top effort after a checked failure cost a median 15.5% less than always using top effort on SWE-Bench Pro. On Terminal-Bench it raised success for all eight models, but cost more for four of them. [What effort level][effort]
- Vendor-measured: Opus 5.5 at `low` with failures rerun at `high` solved about 97% for $0.17 a task, against 95.3% for $0.29 with everything at `high`. It needs a reliable check. On defect search, Opus 5.5 scored 34 points lower at `low` than at `medium`. [Anthropic][cost]
- Practitioner: poteto suggests a big model as coordinator and something more efficient for the coding. [Post on X][post] pstack starts from each role's level, lowers it for routine work and raises it for the hardest, and by default runs Fable outside a review panel only when the user names it or two Opus runs of the same brief have failed. [pstack][pstack]
- Vendor: a session or weekly limit is shared across all models on a Claude plan, so a smaller model there only draws less. [Claude Code costs][costs]
- We no longer lean on RouteLLM or FrugalGPT. Read in full, they cover single questions and older models, and their largest savings are the best of three datasets.

**Not switching mid-job**
- Vendor: each model has its own cache, so a switch re-reads the whole conversation uncached. On recent Claude models with an API key or subscription, changing effort keeps the cache by default. [Claude Code prompt caching][cache]
- Measured, and the other way: a trained router that let the strong model take the first three steps and then handed over once to a cheap one cut cost by about 42% on average, cache costs included, and pass rates by 0.5%. An agent has no such router, and most of the tasks were simple, so we kept the rule. [Relay-Router][relay]

**The brief**
- Vendor: subagents need an objective, output format, tool guidance and clear boundaries. With short instructions, they duplicated each other's work. [Anthropic, multi-agent research system][research]
- Vendor: most Claude Code subagents do load CLAUDE.md, but Explore and Plan don't, and none except a fork sees the conversation. [Claude Code subagents][sub]
- Practitioner: pstack's rules are a brief that stands alone, file pointers instead of pasted context, and a finish line that a command can pass or fail. [pstack][pstack], [pitfalls][pitfalls]
- Experience: limits that arrive late are expensive. The large share of cost in long contexts fits this but doesn't prove it.

**Tests first for cheap models**
- Nobody we found has measured this exact handoff. The nearest results are mixed.
- Vendor-measured, for: Cognition's strong model with a cheap helper scored 60.7 for $1.86, against 60.8 for $4.03 alone. Short tasks and step-by-step debugging didn't benefit. [Cognition][cognition]
- Vendor-measured, against: a written plan from Opus 4.8 carried out by a cheap model solved the same share as Opus alone and cost more ($3.18 against $2.78), because both paid to read the code. [Stencil][stencil]
- Measured: agents nearly always pass the tests they can see, and stronger models tend to have smaller gaps on hidden ones. The gap reached 21 points in small projects and 100 in large ones. That is why some checks are held back. [SpecBench][spec]
- Measured, older models: on tasks whose tests contradict the instructions, a way to stop and flag the problem cut GPT-5's cheating from 54% to 9%, though it helped Claude Opus 4.1 much less. Read-only tests stopped edits but not special-casing. [ImpossibleBench][impossible]
- Measured, older models: after a cheap model struggled, giving its whole session to the strong one recovered 47% of the quality gap for $1.61 with Claude and 36% for $0.36 with GPT. Starting the strong model afresh cost $0.90 and $0.51, and the paper takes its quality as equal to the strong model alone. [Handoff tax][handoff]
- Practitioner: moving up after two failures is also pstack's default for Fable. [pstack][pstack]

**Context**
- Vendor: subagents get a 5-minute cache even on a subscription, while the main conversation gets an hour within the plan's included usage. Every request that hits the cache restarts the timer. The `subagentPromptCacheTtl` setting changes the first. [Claude Code prompt caching][cache]
- Tested by us: Claude Code's Bash tool moves a command to the background after 2 minutes unless its `timeout` is raised, so a plain `sleep 200` doesn't work as a check-in. A fixed sleep also noticed a finished build up to 3 minutes late, which is why the check ends early.
- Tested by us, small: a Sonnet subagent with about 67,000 tokens of context ran a 7-minute build, three times without this skill and three times with each version of the check. Without it, the first call after the build rewrote 42,000 to 44,000 tokens. With it, check-ins rewrote a few hundred tokens each, and the subagent's calls from the wait onwards cost $0.03 to $0.08 instead of $0.11 to $0.12. At this size, loading the skill used up most of that saving, so whole runs cost about the same. The saving grows with the subagent's context and the number of long waits.
- Derived from list prices: a rebuild costs 12.5 times a cache read on Haiku 5.5, 25 times on Opus 5.6 and Sonnet 5.6, and 50 times on Fable 5.2. That is why a check every 4 minutes pays for itself for well over 40 minutes.
- Measured, in simulation on two open models: the number of turns explained 84% of the variation in cost, and the size of tool results 4%. [TurnCost][turns]
- Vendor-measured, earlier model: compaction cut the cost of a long run by 32%. [Anthropic][cost]
- Practitioner: pstack starts a fresh agent for each fix round or new job, with the original brief, later directives and the last report, and resumes one only for state that is costly to move. [pstack][pstack]

**Many agents**
- Experience: large batches of agents used up a plan's limit well before it reset, more than once, and stopped small, urgent jobs too.
- Experience: an overloaded machine causes timeouts, reruns and unusable timings.
- Practitioner: poteto calls full autopilot "quite token intensive" and says you can tune it from about ten verifier agents to one. This skill doesn't suggest that, because fewer checks is the user's choice. [Interview at 53:26][interview]

[aa]: https://artificialanalysis.ai/agents/coding-agents
[cache]: https://code.claude.com/docs/en/prompt-caching
[coderabbit]: https://coderabbit.ai/blog/claude-opus-sonnet-5-6-code-review
[cognition]: https://cognition.com/blog/making-fable-cheaper-than-opus
[cost]: https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence
[costs]: https://code.claude.com/docs/en/costs
[cursorbench]: https://prod.cursor.com/evals
[effort]: https://arxiv.org/abs/2610.34491
[handoff]: https://arxiv.org/abs/2608.24358
[impossible]: https://arxiv.org/abs/2510.20270
[interview]: https://www.youtube.com/watch?v=MN9dGgmLyso
[parallel]: https://arxiv.org/abs/2611.33893
[pitfalls]: https://github.com/cursor/plugins/blob/main/pstack/docs/guide/10-recipes-and-pitfalls.md
[post]: https://x.com/poteto/status/2091760248570994715
[pstack]: https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md
[rebench]: https://swe-rebench.com/
[relay]: https://arxiv.org/abs/2612.10269
[research]: https://www.anthropic.com/engineering/multi-agent-research-system
[scaling]: https://arxiv.org/abs/2512.08296
[spec]: https://arxiv.org/abs/2605.21384
[spend]: https://arxiv.org/abs/2604.22750
[stencil]: https://stencil.so/blog/prewalk
[sub]: https://code.claude.com/docs/en/sub-agents
[turns]: https://arxiv.org/abs/2610.15093
[verify]: https://github.com/cursor/plugins/blob/main/pstack/docs/guide/06-verify-and-ship.md
