# xtras

[![X-commit Tokens](https://img.shields.io/endpoint?url=https%3A%2F%2Fgist.githubusercontent.com%2FThatXliner%2Fcffd977aeb3539c0571ee27356d3a0b3%2Fraw%2Fx-commit-tokens.json)](skills/x-commit/README.md)
[![X-humanizer Tokens](https://img.shields.io/endpoint?url=https%3A%2F%2Fgist.githubusercontent.com%2FThatXliner%2Fcffd977aeb3539c0571ee27356d3a0b3%2Fraw%2Fx-humanizer-tokens.json)](skills/x-humanizer/README.md)
[![X-names Tokens](https://img.shields.io/endpoint?url=https%3A%2F%2Fgist.githubusercontent.com%2FThatXliner%2Fcffd977aeb3539c0571ee27356d3a0b3%2Fraw%2Fx-names-tokens.json)](skills/x-names/README.md)
[![X-issues Tokens](https://img.shields.io/endpoint?url=https%3A%2F%2Fgist.githubusercontent.com%2FThatXliner%2Fcffd977aeb3539c0571ee27356d3a0b3%2Fraw%2Fx-issues-tokens.json)](skills/x-issues/README.md)

**xtras** bundles my Claude Code skills into one plugin. The prefix tells you what kind of skill it is.

### `x-`: opinionated

My taste in commits, prose, naming and issues. Take them if you agree.

- **[x-commit](skills/x-commit/README.md)** — commit the way I want, not the way Claude defaults to: gitmoji + conventional commits, atomic enforcement, why-not-what messaging.
- **[x-humanizer](skills/x-humanizer/README.md)** — strip the AI tells out of generated prose by fixing rhythm and sentence mechanics.
- **[x-names](skills/x-names/README.md)** — name variables, fields, types and functions so the call site alone tells the reader what they hold: units in names, no `data`/`Manager`, verbs that keep one meaning.
- **[x-issues](skills/x-issues/README.md)** — "defer to gh issue" files one short, plain-language issue per idea in the right repo, without duplicates, then gets back to work.

### Other utilities

Tools for specific jobs, some you call and some that step in on their own.

- **[better-tools](skills/better-tools/README.md)** — reach for `rg`, `fd`, `sd`, and `jq` instead of `grep`, `find`, and `sed`, and `sculta` instead of headless Blender for mesh modeling, with silent fallback when they aren't installed.
- **[repo-gc](skills/repo-gc/README.md)** — clean up uncommitted work, unpushed branches, stashes and stale worktrees in one repo or every repo in your projects folder, deleting only what's provably on GitHub, then report the storage freed.
- **[skill-token-compression](skills/skill-token-compression/README.md)** — cut a skill's token cost without turning its rules into riddles: measure by load level, cut material instead of sentences, and check the result on a fresh reader before shipping.
- **[show-me](skills/show-me/README.md)** — after a UI change, screenshot the exact screen that changed in the real app (simulator, desktop window or dev server) and show it in the chat, before and after, without being asked. Preview only; never pushes. Not pstack's `show-me-your-work`, which keeps a decision log for long runs.
- **[critique-loop](skills/critique-loop/README.md)** — have independent critic subagents review creative work (video, art, UI visuals, sound, copy) against your references and taste, and revise until they pass, before you see it.
- **[prototype-gauntlet](skills/prototype-gauntlet/README.md)** — put UI prototypes and mockups through up to three rounds of fresh critics (a first-time reader and a visual designer) so the first version you see is worth your feedback.
- **[delusional](skills/delusional/README.md)** — one-shot the fullest, best version of what you asked for instead of a working first pass: plans the best version first, builds all of it with every path handled, takes stretch targets like "100× faster" literally, and reports measured results.
- **[token-wise-delegation](skills/token-wise-delegation/README.md)** — before handing work to other agents, pick the model, effort and brief that get the same result for fewer tokens, without running fewer agents. Works alongside pstack's `swarm` and follows its model mapping.

## Installation

```bash
claude plugin marketplace add ThatXliner/claude-plugins
claude plugin install xtras
```

## License

MIT
