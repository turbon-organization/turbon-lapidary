# Turbon Lapidary

A skill for repairing the layout of an interface that already exists, without changing its design.

It works from screenshots of the running product and from the code. It measures what is wrong, writes the fix as a change list you approve, and applies it only after you say yes. It never draws a mockup, never re-themes, and never changes behaviour.

## Before and after

<table>
  <tr>
    <td valign="top" width="50%"><img src="before-after-desktop.png" width="100%" alt="The renders page on desktop, before and after one pass of the skill"></td>
    <td valign="top" width="50%"><img src="before-after-mobile.png" width="100%" alt="The same page at 390 px wide, before and after one pass of the skill"></td>
  </tr>
  <tr>
    <td valign="top" colspan="2" align="center"><img src="before-after-invoices.png" width="62%" alt="An invoices page at 1280 px and at 320 px, before and after one pass of the skill"></td>
  </tr>
</table>

Same page, same data in each pair. Every defect the pass fixed carries a frame: red where it was broken, green on the same region once it is clean.

## What it catches

Overlap, clipping and overflow, horizontal page overflow, scroll containers and sticky bars, columns and rows that do not line up, uneven grouping and spacing, controls that do not match each other, hit targets that are too small, states that shift the layout, controls a keyboard cannot reach, hierarchy and density, lists that grow, empty, loading and failed states, long text, and right-to-left text.

## How it works

Two stages. First the change is shown in writing: a manifest giving every check a verdict with its measured numbers, and a change list where each finding is two lines, one in plain language and one naming the file, selector and property. Nothing is applied at that stage. After an explicit yes it applies the changes one at a time where they can move something else, re-measures, and hands back what changed.

Each finding carries the number it came from and how that number was obtained, so a claim can be checked rather than trusted.

## Install

Put the folder where your agent loads skills from. For an agent that reads a `SKILL.md`, that is the whole install: the folder, with `SKILL.md` at its root.

For Claude Code, a personal skill goes in `~/.claude/skills/turbon-lapidary/`, so that path holds `SKILL.md` and `docs/`. Other agents have their own skills directory; the requirement is the same, `SKILL.md` at the root of the folder.

## Files

| Path | What it holds |
| --- | --- |
| `SKILL.md` | The core: the loop, who does what, the report format, and the trigger list for the documents below. |
| `docs/collecting-evidence.md` | Driving the interface and capturing it: control inventory, surface family, capture rules. |
| `docs/screen-states.md` | Which states to capture and what each one must show. |
| `docs/measuring.md` | How every number is obtained, and the tolerance that decides what counts as a defect. |
| `docs/checks.md` | The check list for structure, space and content. |
| `docs/accessibility.md` | Hit targets, keyboard reach, and the defects that are reported rather than repaired. |
| `docs/right-to-left.md` | Right-to-left text and geometry. |
| `docs/manifest.md` | The manifest: columns, cells, and what a not-run row must carry. |
| `docs/writing-the-report.md` | The two lines, the worked example, the language rule, and the yes gate. |
| `docs/scope-and-approval.md` | What may be changed, what waits for its own approval, and what never to touch. |
| `docs/applying-and-verifying.md` | Applying, cleaning up, verifying, and the handback. |
| `docs/limits-and-traps.md` | When a stage cannot be done honestly, and the ways this work fails. |

Only `SKILL.md` is read at the start. Each document in `docs/` is opened when its trigger fires, so a run that is planning or reporting does not carry the check list.

## Licence

MIT. See `LICENSE`.
