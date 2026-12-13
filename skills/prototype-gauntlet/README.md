# prototype-gauntlet


Part of the [**xtras**](../../README.md) plugin.

Runs every UI prototype past rounds of independent critics before you see it, so your feedback goes on the design questions only you can answer instead of first-draft noise.

## Why

Designing a debate feature for Billion, the first prototypes drew three reactions in a row: "very noisy and not clean", "crude", and "your UI and steps are confusing even ME". Each problem was one a reviewer who hadn't built the thing would have caught. I asked for "adversarial reviews and rounds of that before showing me any prototypes".

Three rounds later, the prototype was one I could actually judge, and I approved it for a full build. Here's what the critics caught that the builder couldn't see:

- **Round 1:** the three "layouts" were really one app's list, detail and chat, each with a different idea of what a reply points at. There was no visible way to respond, and nine hues where the reference used one. These were collapsed into one flow.
- **Round 2:** the screens contradicted each other on counts, times and quotes, and the composer opened the keyboard before you could do anything. Every screen now renders from one data set.
- **Round 3:** both critics said a first-time reader could follow it. The two blockers left were wording.

## How it works

1. **Build at the fidelity it'll be judged at:** real app chrome at device size, real content, one data set behind every screen, and alternatives only where a real choice exists.
2. **Write a critic brief:** audience, design principles, colour rules, the references, and your earlier reactions in your own words.
3. **Screenshot every screen and fix render bugs** before any critic sees them.
4. **Two fresh critics in parallel:** one walks it as a first-time reader, one judges visual design and interaction against the reference. Both can read the source to measure contrast and alignment.
5. **Fix, then send a new pair** with the earlier findings, up to three rounds.
6. **Show you** the screens, what each round caught, and what's still open, written as decisions for you to make.

It builds on [critique-loop](../critique-loop/README.md) and uses its taste file, and on [show-me](../show-me/README.md) for capturing screens.
