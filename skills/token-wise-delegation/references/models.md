# Current models by tier

Checked 2026-12-27. If this is more than about two months old, or a name is rejected, check the pages below and update this file. It is the only file in the skill that names models for you to use.

| Tier | Claude (Agent tool name) | OpenAI (Codex) |
|---|---|---|
| strongest | Opus 5.6 (`opus`); Fable 5.2 (`fable`) if Opus has failed or the user names it | `gpt-6.3-astra` |
| standard | Sonnet 5.6 (`sonnet`), or `opus` at `low` for harder changes | `gpt-6.2-sol` at `medium` or above |
| cheap | Haiku 5.5 (`haiku`) | `gpt-6.1-terra` at `medium`, `gpt-6-luna` for the simplest jobs |

Use only names your tool lists as available. If it offers other versions, pick the one from the same family, but don't assume it performs the same: Sol and Terra changed a lot between 5.6, 6.1 and 6.2.

## What each is good at

From independent and third-party tests; numbers and limits are in `evidence.md`.

- **Opus 5.6:** the best choice for hard changes to a real codebase. `low` scored within about 2 points of `xhigh` at half the cost, so try `low` before a smaller model at high effort.
- **Sonnet 5.6 and Sol 6.2:** about equal for well-specified work. Sol does relatively well on terminal work, and worse on repository changes and questions about a codebase. At `low` it drops sharply. As a reviewer it raises many false alarms.
- **Terra 6.1:** cheap at `medium`. Don't run it at `max`, where it used over 4 times the tokens of Sol at `xhigh` for a slightly lower score and a higher cost. As a reviewer it raised fewer false alarms than Sol.
- **Haiku 5.5 and Luna 6:** only small, fully specified jobs with a check. Both fall off steeply on hard tasks, and results for Haiku disagree between tests.

## Effort

- **Claude:** `low` to `max`. Start at the model's default. Go to `xhigh` or `max` only when a lower level has failed.
- **Codex:** a subagent inherits the parent's model and effort unless you set them. OpenAI's own example runs a Luna explorer at `high` and a Sol reviewer at `medium`.

## Relative Claude API prices

| | Input | 5-minute cache write | 1-hour cache write | Cache read | Output |
|---|---|---|---|---|---|
| Fable 5.2 | $8 | $10 | $16 | $0.20 | $40 |
| Opus 5.6 | $4 | $5 | $8 | $0.20 | $20 |
| Sonnet 5.6 | $2 | $2.50 | $4 | $0.10 | $10 |
| Haiku 5.5, prompts up to 100k tokens | $0.10 | $0.125 | $0.20 | $0.01 | $0.50 |

Prices are per million tokens. Haiku 5.5 costs five times as much once a prompt passes 100,000 tokens, so keep its jobs short. Subscription plans don't publish how they weigh each kind of token, so treat these as a guide to proportions there.

## Pages

- Claude models: https://platform.claude.com/docs/en/about-claude/models/overview
- Claude prices: https://platform.claude.com/docs/en/about-claude/pricing
- Codex models: https://developers.openai.com/codex/models
- Codex subagents: https://developers.openai.com/codex/subagents
- Independent coding-agent results: https://artificialanalysis.ai/agents/coding-agents and https://swe-rebench.com/
