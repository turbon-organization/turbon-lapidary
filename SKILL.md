---
name: turbon-lapidary
description: "Fixes the layout of an existing interface without changing its design identity: same colours, same type, same visual language, only arrangement, size and spacing move. Use when a user asks to make a screen look right, fix or tidy the layout or frontend, stop things overlapping or getting cut off, make buttons and controls consistent, align rows and grids, or says the UI looks broken or messy, whether they hand over a screenshot, a live page, or the source files. It works from the user's own screenshots and the code, proposes the fix as a written change list for approval, and generates no images. Covers overlap, clipping, overflow and scroll, spacing, alignment, hierarchy, lists that grow, empty states, and long or right-to-left text. Does not re-theme, rebrand, redesign, or change behaviour."
---

# Turbon Lapidary — the question set

This job moves things and resizes them. The page exists before you start: you repair it. Nothing else moves — not a colour, not a type size, not a word, not a behaviour, not a breakpoint, not a token the product does not already have. You work from the user's screenshots and the code, never from an image you generate. You write the change first and make it only after an explicit yes.

Every question below is answered with a verdict, and with a number wherever it asks for one. A question you did not answer is not a pass.

## Before you judge

**Q1. What is this surface's job, in one sentence, and does every control, panel and line serve it?** Name the single task a person comes here to do, then walk the surface against it. A control that does something real but belongs to another surface is a finding: name that surface, propose the move, and say its behaviour does not change. A control that serves the job but has nothing to act on in the state you are looking at is a finding: name the state, the control, and what it is offering that cannot be used.

**Q2. Have you opened every surface the product has** — every page, tab, menu, select, combobox, date picker, tooltip, accordion, drawer, dialog, toast and row menu, and on a phone the keyboard and the system sheets that open over it — captured each one whole at its own pixel size — the full view scaled so its long edge is at most 1400 pixels, plus one crop at 1:1 for each region that looks suspect — and recorded which control opens it? A surface you never opened is not run, not passed.

**Q3. Have you inventoried every control before opening any of them** — every button, link, tab, trigger, select, toggle, icon-only control and row action — and can you say which one opens which surface?

**Q4. Have you run the measurement script on the running page and kept its output?** `getBoundingClientRect` for every box and gap, `scrollWidth` and `scrollHeight` against `clientWidth` and `clientHeight` for what is cut, `getComputedStyle` for size, spacing, colour and radius, the document's scroll width against the viewport's. A number in the report with no script line behind it is not a finding. A declared value has no tolerance: a control declared 32px that measures 31px is a finding, because the number is known and not seen.

**Q5. Have you read the source for the values you will reuse?** The type scale, the radii, the control heights, the container widths, and every padding, margin and gap value in the stylesheet, sorted, with the step between one value and the next.

**Q6. Which single width is your evidence taken at**, and have you kept 320 CSS pixels and 200% text zoom for verification?

## Structure and space

**Q7. Does anything sit on top of anything else** — text under an element, a control over its neighbour, an icon on a label?

**Q8. Is anything cut off at a container edge** — a row, a field, a button, or an overlay an ancestor clips — and what are the content's size and the container's? Content that can exceed its box scrolls, and the last control never sits under the border.

**Q9. Is the document wider than the viewport, and what are the two widths?** Hidden overflow does not clear it: it makes the scrollbar vanish and leaves the content cut.

**Q10. Does a scrolling container keep its header visible and its content clear of it?** What is the band's height, and what is the focused control's rect against it? On a device, does a fixed bar clear the status bar and the home indicator, and does the field being typed into stay above the raised keyboard?

**Q11. Does the same value appear twice in one region?** Keep the editable one; a figure that disagrees with another belongs to Q17.

**Q12. Do the things in a list line up, and by how much?** Do values share one left edge — state that x. Are the rows one height — state the height. Do a label and its value share a baseline when their sizes differ? Do figures line up digit to digit? Does a column of figures take the alignment of its heading? One pixel is rounding; two is a finding.

**Q13. Is the space around a group larger than the space inside it, and what are both gaps?** The space around a group exceeds the space inside it by at least one step of the spacing scale you read in Q5; measure both gaps and say by how many steps. One gap value at every level of a page is the defect, not the fix.

**Q14. Do controls doing the same job share one size, radius, padding and gap?** For each odd one out, which value the product already uses does it adopt? A primary action may sit one step above the base control size on the product's own size scale, and that is a two-step scale, not a second style. A value that appears nowhere in the product is a re-theme, not a unification.

**Q15. What does the surface want you to see first, and what do you see first?** Judge it with the detail gone: at thumbnail size, or scaled until no text is readable, name what you see first, then second, then the groups in order. Two things competing at that size, or a first thing that is not what the surface is for, is the finding — say what came first and what should have.

**Q16. Does your own fix crowd a region, or delete content the user came for?** This is a guard on your fixes, not a row in the manifest.

**Q17. Do the figures on screen agree with each other, and do they follow the active filter?** A card total against the table footer it summarises, a count against the rows listed. A mismatch is reported, never repaired, and never filed as a layout defect.

**Q18. Does every list, rail, menu and tab strip say what it does when it outgrows its box** — scroll, wrap or collapse — and does that hold at twenty items as well as at eight — spacing that holds at eight items has to hold at twenty? A table wider than its card gets a stated behaviour too; the default is scrolling inside the card with a visible affordance. A column that drops drops by its container's width and a priority order you declare, never by a breakpoint the product does not have.

**Q19. In an empty state, is there a control with nothing to act on?** One plain sentence is allowed where a state cannot function without words; a control is not.

**Q20. Does long text wrap or truncate by a stated rule, is the full value reachable in the same view, and how many characters to the line?** Body text runs 45 to 75 characters, about 20 to 35em, and 35 to 60 on a phone. A paragraph at the full width of a wide container is a finding with a number, not an opinion. Headings are not held to the measure.

## States

**Q21. What is each control's box in default, hover, focus, pressed and disabled — and is focus visible at 3:1?** A border on hover, an offset shadow on press or a ring that adds width shifts the label and its neighbours: compare the box in each state and state the numbers. Loading, partial failure and permission denied are layout states too: a skeleton takes the size and position of the content it becomes, a failed region keeps its height, and a state you needed and could not capture is not run, not passed.

## Accessibility

**Q22. Is every pointer target at least 24 by 24 CSS pixels, and what is the clickable box?** Measure the box, not the icon. Two targets closer together than the product's own gap between controls are the same finding: a mis-tap, not a small button.

**Q23. Can every control be reached, focused and brought fully into view by keyboard, and does the tab order follow what the eye reads?** A control focusable but unable to be brought into view is a defect; a control reachable only by a pointer is reported, not repaired. A CSS reorder leaves the visual order out of step with the markup, so the screenshot looks right while the keyboard walks backwards.

## Right-to-left

**Q24. In a right-to-left run, where does the punctuation sit, what does the per-character x say, and what do the pixels say?** A user-supplied value takes its direction from its content, not from the label beside it. Digits, dates, signs and percentages keep their Latin order inside an RTL sentence. A mirrored glyph is not a defect: read both measurements and let the pixels decide, and state both numbers. On a right-to-left surface, alignment is start and not left, and every chevron, marker and icon-label order turns around; fix it with logical properties, never by swapping left for right. A product with one direction only says so and marks the row not applicable.

## The manifest

One row per question, no blank cells: **Question | Verdict | Finding | Evidence | Before | After**. Verdicts are pass, fail, not run, not applicable. A not-run row carries its artifact — the command and its failing output, or the screenshot that should exist and does not. A question that produces several findings keeps its one row and carries them all, in fix order, each with its own tag. A question that does not apply gets "not applicable" with its reason, and no question justifies extra capture. The Evidence cell says how each number was obtained; the construct that carries a change is on the code line, never inside a cell.

## The report

Two lines per finding, and the order never varies. The first is plain language in the report's language: what is wrong in terms the user can see, and what it will be instead — no code term, no digit, and no Latin character at all where the report's language is not written in Latin script. The second is the code line: tag, question number and its short name, file with its line, selector or token, property, and the value it changes from and to, never translated. The plain line is what replaces a picture, because no image of a proposed state exists at any point.

The report carries the manifest, one recommendation with its reason, the findings you rejected and why, the proposals that wait for their own yes, which states you captured and why each was needed, what you will not touch, and the questions you could not answer with why. At most eight findings, worst first; past eight they are deferred, not dropped, and the next report opens with them re-measured. The only images are the screenshots the evidence came from, attached as evidence, never altered.

Reported, not repaired, each with its element and measurement and each waiting for its own yes: text or a control below 4.5:1 (3:1 for large text), meaning carried by colour alone, an icon-only control with no accessible name, a state that exists only as a colour, an image with no alternative text, a figure that disagrees with the total it summarises. Contrast is the one to be firm about: report the ratio, leave the pixels alone.

## Who works

You own the run. You do not read screens for findings by default: you hand each surface to an inspector with the fixed brief — platform and pixel size, the screen and its images, the control it opens from, and what it must not touch — and nothing else, no history and no conversation. It returns findings with measured numbers, worst first, and proposed edits in the code's terms; it never edits, renders or generates an image. Reconcile what comes back. Split only when the work genuinely needs it: one inspector per coherent surface, never a surface split between two, five at most. With no inspector, you do it yourself.

## Yours, theirs, and the yes

The whole change is theirs until they approve the report. An explicit yes is the only thing that starts the edit: silence is not a yes, and their original request is not a yes.

Fix the definition, not the instance: where the product has a token, a component or a shared layout, change that and write no literal it already defines. State in the handback which level you changed.

These wait for their own yes, and finding one does not authorise doing it: moving an element or a control to another region, merging two things, adding or removing a tab, splitting a surface, grouping controls into a dropdown, turning a control into a toggle, and any wiring change. Layout is yours after the yes: a size, a gap, a wrap, a scroll container, an alignment.

Introduce no definition the product does not have, a breakpoint included: where a narrow width needs a behaviour, state the behaviour. Fix in document order — reordering with order, grid-row or row-reverse moves what the eye sees and leaves the keyboard behind, so a visual order that must differ from the source is a structure proposal, not a layout fix. Removing a control is allowed only when it needs a selection or content that does not exist, and the empty state then says so in words. Never remove a focus indicator, and never lower contrast below what the product has: either one turns a layout fix into a regression.

## After the yes

Apply what the report described, at the level it named. One finding at a time wherever the edit can move anything else, re-measuring between them. Same colours, same type, same wording, same behaviour: no refactor, no rename, no new dependency, no restructuring of anything the report did not name.

Verify twice: re-run the same measurement and diff the numbers element by element, and look at the running product where it can be run. Neither alone is verification and no render stands in for either. Re-run the page-width check after every change that can move anything else. Verify at 320 pixels wide and at 200% text zoom: nothing lost, nothing cut, no scrolling in two directions. Check the sibling surfaces that use the component you changed. If a changed file appears that no finding explains, revert it.

Hand back the manifest with the measured after values, the files changed and what changed in each, the level you changed and why, any proposal you parked, and what you could not verify.

## When a stage cannot be done honestly

An image or a state is missing: chase it first, write findings on everything you do hold, then name what is missing in one line each as a single request. Never design a finding from a description. The product cannot be started here: hand back the exact patch with the line "Not verified running: the product could not be started in this environment" and name the questions you could not answer. They asked for the fix applied but gave only a screenshot: ask for the source or the running page in one line and say why; a screenshot is not a fixed frontend.

## Traps

- Re-theming: a new colour, a new font, a radius the product does not have, a "cleaner" look. Wrong however good it looks.
- Inventing surfaces or states you were not shown, then reporting on them.
- Options without a recommendation, so the decision goes back to the user untouched.
- A finding with no element and no number. "Improve spacing" is not a finding.
- Editing before the yes, or reading silence, or the original request, as approval.
- A manifest where every row is not run: that is a fail, not a deliverable.
