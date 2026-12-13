---
name: prototype-gauntlet
description: Put a UI prototype, mockup or design exploration through rounds of independent critics before the user sees it, so what they judge is the design, not first-draft noise. Use whenever you build screens, flows or mockups for the user to give feedback on (HTML mocks, clickable prototypes, "show me a few options", "prototype this"), even if they didn't ask for a review. Skip it for a one-line tweak the user dictated exactly.
---

# Prototype gauntlet

A first-draft prototype wastes the user's judgement. They spend their feedback on noise ("very noisy", "crude", "your UI and steps are confusing even me") that a reviewer who didn't build it would have caught, and never get to the design questions only they can answer. You can't catch it yourself: you know what every label means and where every button is, so you see the intent, not the screen.

This skill runs the prototype through rounds of fresh critics first. It is [critique-loop](../critique-loop/SKILL.md) specialised for prototypes; use that skill's taste file, references and round rules where this one is silent.

## 1. Build it at the fidelity it will be judged at

Critics and the user both judge what they see. A wireframe gets judged as crude, whatever the idea.

- **Real chrome at real size.** Phone status bar, nav header, the actual device width (for example 402×874 pt). Match the visual reference the user named or liked (an app they pointed at, a teammate's mockup), not a generic style.
- **Real content.** Pull real records, quotes and numbers from the project, and check each quote against its source. Mark any invented people or posts as fictional. No lorem ipsum.
- **One data set behind every screen.** Every count, name, time and quote comes from one object that all screens render. When screens are written separately they contradict each other (a badge of 3 over an inbox of 2), and critics will spend a round on it.
- **Options must be real alternatives.** If "layouts A, B and C" are really one app's list, detail and chat, they are one flow. Build that flow, and offer alternatives only where a real choice exists.

## 2. Write the critic brief

Save it as `brief.md` next to the screenshots. It is the only context critics get:

- **Product and audience,** with the least expert reader spelled out (for example "zero prior political knowledge").
- **What the design must do:** the principles from the design doc or issue, and any semantic rules (what each colour means, what may never appear, such as like counts).
- **The bar:** the references to match, what the user already rejected, and the user's reactions **verbatim**.
- **Each screen:** filename and one line on what it shows.

## 3. Screenshot and self-check

Render every screen in a real browser engine at device size (Playwright or the harness's preview tools) and save PNGs. Open each one before any critic does, and fix render bugs first: CSS class collisions, clipped or overlapping elements, fixed bars covering content, doubled quote marks, text wrapping in buttons. A critic round spent on a rendering bug is wasted.

## 4. Two fresh critics, in parallel

Spawn two subagents at once (strongest model, highest effort, foreground). Give both the brief, the screenshots and the path to the prototype source, so they can measure colours, contrast and alignment instead of guessing. Tell them: don't edit files, be blunt, give every finding a screen and region, rank fixes by how much they'd change the user's reaction, and end with **PASS** ("I'd show this next to the reference without wincing") or **FAIL**.

- **First-time comprehension.** Walk every screen as the least expert reader from the brief, then as the user. For each element: what does it look like it means, and is that what it means? Can they find how to do each main task? Count the labels, marks and states they must learn, against the reference's count.
- **Visual design and interaction.** Against the reference: hue count and whether each colour keeps its one meaning, alignment edges, contrast ratios, the hierarchy of each screen, whether actions are visible and look tappable, and whether screens agree with each other.

Both critics also look for the failures below, which first drafts reliably have.

### What critics keep catching

- **No visible way in.** The main action hides behind a long-press or only appears on a screen the user hasn't reached yet.
- **Screens contradict each other.** Counts don't add up, the same post targets different things on different screens, a quote changes.
- **Signal stacking.** Every item carries several accents (coloured verbs, badges, timestamps, buttons, boxes). Keep at most one accent per item and make the rest gray.
- **Borrowed meanings.** A green seal reads as "verified account", a Δ as a warning sign, a red underline as a typo, a dashed box as an empty slot. A colour used for a rule (red = challenges) and also for decoration.
- **Unlabelled authorship.** Nothing says who wrote, split or summarised the content, so the product's voice passes as a user's or a source's.
- **Implied verdicts.** A tally, a highlight or a colour that reads as one side winning.
- **Defaults that override the user.** A preselected option that silently changes what they chose.

## 5. Fix, then send a new pair

Fix every finding that names a bug, a contradiction or a broken rule, then the highest-ranked taste fixes. Restructure when both critics name the same structural problem; don't patch around it. Re-render, re-check, and send a **new** pair with the earlier rounds' findings listed so they can confirm each fix. Never reuse a critic: it approves its own suggestions.

Stop when both pass, or after round 3. If round 3 fails, fix the blockers it named and show the work anyway, with what's still open.

## 6. Show it

- The screenshots inline, grouped by flow, plus a link to the clickable file.
- One line per round: what the critics caught and what changed.
- **Still open,** written as decisions for the user, not as defects you could have fixed (a missing verb, a product rule, a screen that doesn't exist yet).
- Where the briefs and each round's findings are saved.

When the user then rejects something, add the rule to their taste file in their words, so the next gauntlet catches it.
