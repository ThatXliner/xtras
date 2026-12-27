---
name: token-wise-delegation
description: Get the same work from delegated agents for fewer tokens, by choosing their model, effort and brief. Load this before starting any subagent, even one, and before exploring the code for a job you'll delegate. Use when the user says to use, spin up or kick off agents, run work in parallel, or hand work to a cheaper model or another tool such as Codex. Also load it before answering a question about which model an agent should get, or about usage limits, quota or token cost. Not for work you'll do yourself.
---

# Token-wise delegation

The aim is the same work, at the same parallelism, for fewer tokens. Never drop agents, scope or checks to save usage unless the user asks.

Every call resends the agent's whole context. That is cheap while the prompt cache is warm and at least 12 times dearer once it expires, so context size, extra calls and pauses matter as much as the model.

## 1. Delegate or do it yourself

Delegate work that is independent of yours, produces bulky output you don't need to keep, or won't fit in one context. Do it yourself when the brief and the checking would take longer than the work, or when each step depends on the last. Keep a feature and its own tests with one agent, because splitting them makes both read the same code (section 4 is the exception).

For bulk mechanical edits, ask one agent for a script that does them all. When several agents will repeat the same steps, such as starting the app and logging in, write one script first and name it in every brief.

## 2. Pick the model and effort

If the user has a model mapping, it wins, effort levels included: `pstack-models.md` in the project's `.claude/` (or `.claude/rules/`), then the same under `~`, or a rule in their instructions. A pstack role with no line keeps pstack's default. Use this table only for work none of these cover.

| The work | Tier | Effort |
|---|---|---|
| Vague goal, judged by eye, or easy to get subtly wrong (concurrency, security, migrations) | strongest | default |
| Clear goal that a test or measurement decides | standard | default |
| Mechanical and fully specified, with a check that catches mistakes | cheap | default |
| Reading or searching a lot to return a short answer | cheap; standard if it needs judgment | low or default |

- Between two tiers, the higher one at lower effort is often the better buy. For reviews and bug hunts, though, keep at least the default effort, because low effort misses far more.
- If a reliable check catches failures, you can run a batch at low effort and rerun only the failures at higher effort or a higher tier.
- Set the model when the agent starts. Changing it later re-reads everything uncached.

Before naming a model, read `references/models.md` for current names, strengths and prices.

## 3. Write the whole brief first

Late corrections are expensive because the agent carries its full history into the rework, so put every hard limit in the first message. Point to files instead of pasting them.

```
Goal: <the result, and why it's wanted>
Start from: <files, commit, docs to read; what's already ruled out>
Scope: <what to change; what not to touch>
Limits: <budgets, edge cases, compatibility, style rules>
Done when: <commands that must pass, with the expected result>
Stop and report if: <a test looks wrong, a limit can't be met, scope must grow>
Save progress: <commit to branch X after each working step>
Slow commands: <if any may run over 4 minutes, copy in the Waits rule from section 5>
Report: <what you need back, in under N lines; long output goes in a file>
```

An agent doesn't see your conversation or this skill, and may not see the user's instruction files, above all on another provider, so copy in the rules that apply.

## 4. Hand work to a cheap model tests-first

Use this for a sizeable, separate job whose behaviour tests can pin down. On short fixes, step-by-step debugging and judgment calls, the handoff costs more than it saves.

1. The stronger model writes the brief and the tests, runs them, and confirms they fail because the feature is missing, not because of a typo or bad import. It commits them, and holds back a few extra checks, saved outside the repo, that the cheap model isn't told about.
2. The cheap model makes the tests pass. Its brief says: don't edit, skip or loosen a test, raise a limit or special-case a test's inputs; if a test looks wrong, stop and say why.
3. The stronger model checks that `git diff <tests-commit> -- <test paths and config>` is empty, reads the rest of the diff, and runs the full suite and the extra checks itself.

If two attempts fail, give the job to a fresh agent one tier up, starting from the tests commit, with the brief and a short note of what failed, not the failed session.

## 5. Keep context small and warm

- **Waits:** a subagent's cache usually lasts 5 minutes, so one silent 10-minute command makes it re-read everything at the full write price. In a subagent, start a slow command with the Bash tool's `run_in_background`, as `(<command>; echo EXIT=$?) > build.log 2>&1`. Then repeat this check until it shows `EXIT=`, with the Bash tool's `timeout` set to 230000, because the default cuts it off at 2 minutes:
  `for i in $(seq 20); do grep -q ^EXIT= build.log; [ $? = 1 ] || break; sleep 10; done; tail -3 build.log`
  Waiting silently for a monitor or notification lets the cache expire just the same. If it will take over an hour, leave it running, report that and end the turn; the caller continues with a fresh agent. A main thread's cache may last an hour; there, wait for the notification.
- **Calls and output:** make independent reads and commands in one step, since every step re-reads the whole context. Send long output to a file and read the part you need (`npm test > t.log 2>&1; tail -30 t.log`).
- **Screenshots:** each costs a few thousand tokens again on every later call. Crop or shrink them, or have a separate agent look at them and reply in text.
- **Fresh agents:** give a fix round or the next job to a fresh agent, with the original brief, every later change and the last report. Resume an old one only for state that is hard to move, such as a running server. Within a long job, compact at a finished step, before a long pause rather than after it.

## 6. Run many agents without stalling

- Start urgent work first. When a plan's limit runs out, everything on it stops, small urgent jobs included.
- If the limit is a risk, keep the parallelism and move suitable work to cheaper tiers, or to another provider, whose plan has its own limit.
- Have every agent commit as it goes, so a stop loses nothing. After the reset, continue all of them, urgent first.
- On one machine, make heavy jobs (builds, benchmarks, renders) take turns behind a lock, and let deploys and tests jump the queue. Overload causes timeouts and useless timings. A subagent waiting its turn uses the check from section 5.

## Evidence

If the user questions a rule or asks for numbers, read `references/evidence.md` before answering.
