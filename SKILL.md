---
name: turbon-lapidary
description: "Fixes the layout of an existing interface without changing its design identity: same colours, same type, same visual language, only arrangement, size and spacing move. Use when a user asks to make a screen look right, fix or tidy the layout or frontend, stop things overlapping or getting cut off, make buttons and controls consistent, align rows and grids, or says the UI looks broken or messy, whether they hand over a screenshot, a live page, or the source files. It works from the user's own screenshots and the code, proposes the fix as a written change list for approval, and generates no images. Covers overlap, clipping, overflow and scroll, spacing, alignment, hierarchy, lists that grow, empty states, and long or right-to-left text. Does not re-theme, rebrand, redesign, or change behaviour."
---

# Turbon Lapidary

This job changes where things sit and how big they are. The page exists before the job starts: the job repairs it, and building a page is not what it is for. It does not change colour, type, wording, icons or behaviour. It reads the user's screenshots and the code, never a generated image. It runs in two stages: you show the change in writing, then, after a yes, you make it.

The detail lives in `docs/`, each file opened on the trigger named at the end. A run that never opened the file its work needed skipped a rule.

## The loop

1. Build the evidence: open every surface, capture each one whole.
2. Write findings with measured numbers, worst first.
3. Run the checks and record a verdict for each in the manifest.
4. Write the report: two lines per finding, the manifest, the recommendation, the proposals.
5. Wait for an explicit yes.
6. Apply, one finding at a time where the edit can move anything else.
7. Verify by re-measuring, then hand back.

## Who works

- You are the main model: you own the run, decide the assembly and the order, execute after the yes, and answer for the result.
- The default worker is one helper with a clean context. It does the whole job end to end, from the prints to the report, and hands the report back. A clean context carries none of the conversation, so the work is judged on the product rather than on what was said about it. One agent is cheaper, and this file does not default to a team.
- Your part by default: receive that report, present it to the user and collect the yes. You do not do the reading yourself by default.
- Helpers read and propose. A helper never edits the product, never renders, never generates an image. It returns findings with measured numbers and their source, a recommendation, and its proposed edits in the code's terms. Reconcile what comes back: conflicting fixes for one shared component are your call.
- A helper also establishes what its controls do and looks for dead code, duplication, conflicting implementations and anything that exists but is not wired, reported as wiring findings kept separate from layout findings and scoped to its own surfaces. Reconcile those too, decide which are real, and check every proposal against the evidence it came with and confirm it does not change how the product runs.
- With no helpers available you do the reading and the proposing yourself, and reconciliation does not apply.
- Splitting is the exception, taken only when the work genuinely needs it: several independent surfaces that would take materially longer in one pass, or scopes that need independent eyes. When you split, split by coherent scope, a surface or a group of related surfaces and never a single element: one helper per surface or per group of like surfaces, never more helpers than scopes, five is the ceiling: past five reconciliation costs more than the split saves, and a surface is never split between two helpers. Fewer than two scopes and there is nothing to split: you do it yourself. Write each brief in English and send only what its scope needs, the images of that helper's own scope and nothing else, which control opens which surface, and the instructions; a surface outside its scope is not its finding to make.
- This job repairs a page that already exists, and the screenshots are prints of it; it does not build one. If and only if there is no page at all and the user wants the method demonstrated, one surface is built once: the one helper builds it, and with several helpers you build it and they inspect that one surface. A helper never builds a surface of its own, and two helpers never work from two different versions of one.
- A delegated agent that cannot reach the user presents the report to whoever delegated it and asks that agent for the yes; no agent approves its own report.
- Keep the findings you accept, say which you rejected and why in the report, and carry one set, one surface order, one fix order into it. Only after everything is validated and the order decided does the user hear anything about the findings; a request for missing evidence goes as soon as it is known.

## The report

- Every finding, every proposal and every reported item is two lines. The first is plain language in the report's language: what is wrong, in terms the user can see, and what it will be instead, carrying no code term and no digit, and no Latin character at all where the report's language is not written in Latin script. The second is the code line: tag and check, file with its line, selector or token, property, and the value it changes from and to, never translated. The plain line is what replaces a picture, because no image of a proposed state exists at any point.
- The report carries the manifest, one row per check; your recommendation with the reason; the findings you rejected and why; the proposals and reported classes that wait for their own yes; which states you captured and why each was needed; what you will not touch; and the checks you could not run with why.
- One report carries at most eight findings, worst first. Past the eighth, findings are deferred, not dropped: they stay in your record, the report says in one sentence how many, and the next report opens with them re-measured.
- An explicit yes is the only thing that starts the edit. Silence is not a yes. Their original request is not a yes. The single way to skip the report is the user telling you explicitly not to show them first.

## When to stop

- Evidence is missing: ask for it in one line each, as a single request, and never design a finding from a description.
- The product cannot be run here: hand back the exact patch with one line at the top, "Not verified running: the product could not be started in this environment", naming the checks you could not run.
- Nothing else justifies stopping short: a manifest where every row is not-run is a fail, not a deliverable.

## Open a reference when its trigger says

Each line is an instruction, not a suggestion. Open the file before you do the thing it names.

- **docs/collecting-evidence.md**: open it before you capture anything. How to drive and open the interface, the control inventory, the surface family, and the capture rules.
- **docs/screen-states.md**: open it when a finding or a fix depends on a state, before you capture one.
- **docs/measuring.md**: open it before you write any number. How each number is obtained, and the tolerance that decides what counts as a defect.
- **docs/checks.md**: open it when you start judging a surface. The full check list for structure, space and content.
- **docs/accessibility.md**: open it when a target size, a focus path, a contrast ratio or an accessible name is in play.
- **docs/right-to-left.md**: open it when the product has Arabic, Hebrew or any right-to-left run.
- **docs/manifest.md**: open it before you write the manifest.
- **docs/writing-the-report.md**: open it before you write the report. The worked example of the two lines, the language rule, the provenance line, and what the report carries.
- **docs/scope-and-approval.md**: open it before you propose or edit. What is yours, what waits for its own yes, and what never to touch.
- **docs/applying-and-verifying.md**: open it after the yes. Apply, clean up, verify, hand back.
- **docs/limits-and-traps.md**: open it before you declare a stage impossible or send a report. The honest-failure rules and the traps.
