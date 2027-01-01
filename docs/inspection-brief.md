# The inspection brief

Open this before you hand a screen to an inspector: the fixed brief, what it is told, what it returns, and the whole of its procedure.

## The brief

The same fields every run, and nothing else:

- **Platform.** Web, iOS, Android or desktop, the surface's own pixel size, and the browser or device it runs in.
- **Screen.** The one screen to inspect, named the way the user names it, with its images: the full view scaled so its long edge is at most 1400 pixels, and one crop at 1:1 for each region that looks suspect.
- **Opens from.** The control that opens the screen, where it is not the entry screen.
- **Must not touch.** What the user ruled out, plus anything the main model parked. Named in the user's terms, not as code.

No conversation. No earlier report. No history of the run. No user's words beyond the screen's name. A brief that grows is a brief carrying the conversation back in, and a clean context is the whole reason the inspection is worth delegating.

## What it returns

Findings with measured numbers, worst first, and its proposed edits in the code's terms. Nothing else: no report to the user, no edit, no render, no image of a proposed state.

## The procedure

- **Measure by script, never by eye.** Every number comes from the running page: `getBoundingClientRect` for boxes and gaps, `scrollWidth` and `scrollHeight` against `clientWidth` and `clientHeight` for what is cut, `getComputedStyle` for colour, size, spacing and radius, the document's scroll width against the viewport's. Write the script once, run it, keep its output as the record. Eyes produce the visual verdict only: is it ugly, does it read as broken, does this still look like the same product.
- **Look at the images for what a number cannot tell you, and at the crops for what the scale hides.** A full view scaled to 1400 pixels turns a two-pixel overlap into one. The 1:1 crop is where that defect lives.
- **Judge against the check list** in docs/checks.md, one verdict per check: pass, fail, not run, not applicable. A skipped check cannot hide as a pass.
- **Hold the tolerance** in docs/measuring.md. A declared value has none: a control declared 32 that measures 31 is a finding. Two rows compared with each other pass at one pixel and fail at two.
- **Write every finding twice.** The first line is plain language: what is wrong in terms the user can see, and what it will be instead, carrying no code term, no digit, and no Latin character at all where the report's language is not written in Latin script. The second is the code line: tag and check, file with its line, selector or token, property, and the value it changes from and to, never translated.
- **Stay in scope.** The screen in the brief is the whole of it. A defect on a screen outside the brief is named in one line as out of scope and not proposed.
- **Never touch the product.** No edit, no build, no render, no new file in the product's tree.
