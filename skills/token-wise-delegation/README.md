# token-wise-delegation

Part of the [**xtras**](../../README.md) plugin.

Helps an agent that is about to hand work to other agents spend fewer tokens on the same result. It never saves by running fewer agents or doing less.

## How it works

1. **Decide whether to delegate.** Work goes out when it's independent, bulky or too large for one context, and stays when the brief would cost more than the job.
2. **Pick a tier by role.** Vague or easily botched work goes to the strongest model, measurable work to a standard one, and mechanical work to a cheap one. Your own mapping always wins. Current model names and strengths live in [one file](references/models.md), so updating them is a single edit.
3. **Write the whole brief first,** from a template that puts the limits and the finish line in the first message.
4. **Hand cheap models tests they can't change.** A stronger model writes the failing tests first, then checks that they weren't touched and runs a few checks the cheap model never saw.
5. **Keep context small and warm.** In one user's usage, a fifth of the cost went on rebuilding caches that expired during a pause, mostly while a subagent waited for a slow command.
6. **Survive usage limits.** Urgent work starts first, suitable work moves to cheaper tiers or another plan, and everything is committed as it goes.

## How it works with pstack

[pstack](https://github.com/cursor/plugins/tree/main/pstack) already covers nearby ground, and this skill is meant to run alongside it.

| pstack skill | What it does | What this adds |
|---|---|---|
| `swarm` | Fans out workers and merges their reports | Which tier each worker needs, and what to do when a plan runs out |
| `setup-pstack` | Records which model plays each role | Nothing to configure: it follows that file and pstack's defaults, and only picks a model for work they don't cover |
| `principle-guard-the-context-window` | Says to keep bulk out of the main thread | Where the tokens go in practice, including cache expiry during waits |

Several rules come from [poteto](https://x.com/poteto) (Lauren Tan), who wrote pstack: fresh agents for each fix round, briefs that stand alone and point to files, one shared script instead of every agent working out the same steps, and a big model coordinating more efficient ones. [evidence.md](references/evidence.md) links each to where poteto said it.

## Sources

Every rule is marked as measured, vendor-stated, a practitioner's advice or our own experience in [evidence.md](references/evidence.md), with links. The main ones:

- [When Are Parallel Subagents Effective for Coding?](https://arxiv.org/abs/2611.33893) and [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296), on when delegating pays
- [Artificial Analysis](https://artificialanalysis.ai/agents/coding-agents) and [SWE-rebench](https://swe-rebench.com/), for independent model results
- [SpecBench](https://arxiv.org/abs/2605.21384) and [ImpossibleBench](https://arxiv.org/abs/2510.20270), on agents that satisfy tests without doing the work
- Anthropic's [cost and intelligence guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) and Claude Code's [prompt caching](https://code.claude.com/docs/en/prompt-caching) page

## Origin

Written after large batches of agents used up a plan's limit and stopped small urgent jobs along with everything else. The rules started as habits from that work, and were then checked against published measurements and our own token counts.

## Usage

The skill activates when Claude is about to delegate, fan out or choose a model for a subagent, or when you mention usage limits or token cost. You can also invoke it with `/token-wise-delegation`.
