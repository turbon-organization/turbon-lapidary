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

For Claude Code, a personal skill goes in `~/.claude/skills/turbon-lapidary/`, so that path holds `SKILL.md`. Other agents have their own skills directory; the requirement is the same, `SKILL.md` at the root of the folder.

## Files

| Path | What it holds |
| --- | --- |
| `SKILL.md` | The whole method: the questions to answer, the loop, who does what, the measurement rules and the check list, the report format, and the approval gate. |

## Licence

MIT. See `LICENSE`.
