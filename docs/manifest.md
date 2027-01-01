# The manifest

Open this before you write the manifest: its columns, its cells, the artifact a not-run row carries, and how several findings from one check are held.

**The manifest.** Ship one table with the report and with the handback: one row per check, no blank cells.
| Check | Verdict | Finding | Evidence | Before | After |
| --- | --- | --- | --- | --- | --- |
| Clipping | fail | F3 · the last row is cut off at the card's edge and cannot be reached | list-scrolled.png, pixel row from the image tool | content 412px in a 360px box | content 360px in a 360px box |
| Right-to-left | fail | F7 · the sign sits on the wrong side of the amount and the amount reads backwards | amount.png, glyph x; amount.css:118 | minus at x 585 | minus at x 561 |
| Target size | not applicable | — | every control is a native mobile control at its platform's own size | — | — |
| Long text | not run | — | long-name.png, which should exist and does not; asked for in docs/limits-and-traps.md's one-line request | — | — |
- A not-run verdict carries an artifact: the command you ran and its failing output, quoted, or the screenshot that should exist and does not. A bare sentence is a fail, not a not-run.
- The manifest is a floor, not a licence to generate work: a check that does not apply gets "not applicable" with a reason, and no check justifies extra capture.
- The Evidence cell names how each number was obtained. Before the yes, the After cell holds the value you propose; after the yes it holds the measured value. The construct that carries the change is on the code line and never inside a cell.
- The Finding cell carries the tag and the plain-language line from docs/writing-the-report.md, never the code. The code line lives in the change list, so the manifest and the change list never restate each other, and a reader can go from a row to the sentence that explains it. A check that produces several findings keeps its one row and carries them all in its Finding cell, in fix order, each with its own tag.
- Write — where a cell does not apply. An empty cell is a gap nobody will notice.
