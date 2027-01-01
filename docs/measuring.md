# Measurement: findings with numbers

Open this before you write any number: the record each finding keeps, how every number is obtained, the tolerance that decides what counts as a defect, and the fix order.

## Findings with numbers

- One line per finding: the element, the measured defect, the check it came from. "Row list, clipping: content 412px in a 360px container, no scroll (check: clipping)". The check must be visible: a skipped check cannot hide as a pass.
- That line is the measurement record, not what the user reads. Every finding is written twice, here and as the two lines of docs/writing-the-report.md, and the forms never merge.
- Measure in pixels: row heights, the x where values start, content height against container height, the gap between controls. A drift the eye cannot see is still a finding; the tolerance below fixes what counts.
- Every number comes from a script run against the page: `getBoundingClientRect` for a box or a gap, `scrollWidth` and `scrollHeight` against `clientWidth` and `clientHeight` for what is cut, `getComputedStyle` for colour, size and spacing, the document's scroll width against the viewport's. A declared value is read from the stylesheet with its file and line. A number estimated by eye is not a finding, and the model's eyes are for the visual verdict only.
- Keep the script's output as the run's record, keyed by element, and run the same script again after the edit. The two outputs are diffed by the script: every finding states its before value, its after value and the difference.
- The tolerance is measured against the product, never chosen to suit the screen. A declared value, a token, a stylesheet rule, a component's own size, has no tolerance: a control declared 32px that measures 31 is a finding at one pixel, because the number is known, not seen. Where nothing is declared and rows or columns are only compared with each other, the threshold is one CSS pixel: one pixel or less inside a column, or between two rows of the same kind, is rounding and passes; two or more is a finding, and the finding states the spread. A threshold never widens to lose a finding, and a spread under it still goes into the manifest so the next run can compare.
- Delete any line that would fit any other product. If you cannot name the element, it is not a finding.
- Set the fix order and state the reason: what a user hits first, what other findings depend on, what must land together. Report, fix order and change log all follow it.
