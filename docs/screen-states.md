# States

Open this when a finding or a fix depends on a state, before you capture one: the vocabulary of states, which ones earn a capture, the three states a run usually misses, and the check that judges them.

## Which states exist, and which earn a capture

- One image per state a finding or fix depends on, and none for a state nothing depends on. Default, scrolled, empty, long list, long text, right-to-left, selected, error, loading, partial failure, permission denied is a vocabulary to pick from, not a matrix to fill: images are the largest cost in the loop, and a state earns its capture. Partial failure is where part of the surface arrived and part did not; permission denied is where the user may not see the region at all. A state you needed and could not get is unrun, not passed: record it and chase it under docs/limits-and-traps.md. A state you did not need is not an unrun check and is not chased.

## The States check

**States.** A control's box does not change between default, hover, focus, pressed and disabled: a border on hover, an offset shadow on press, a ring that adds width, a bold label each shifts the label and its neighbours by a pixel or two. Compare the element's box in each state and state the numbers. Keyboard focus is visible on every interactive element at 3:1 against the adjacent colours, and is neither clipped by overflow: hidden nor covered by the sticky band. A ring below 3:1 is reported under Reported and not repaired here. A control with no focus indicator at all is a fail, not a not-applicable, fixed with the focus style the product already uses and reported if it has none.
Loading, partial failure and permission denied are layout states. A skeleton takes the size and position of the content it becomes; a box that differs from the loaded content is a layout defect, fixed here, not excused as a loading detail. A partial failure keeps the failed region in place at its own height and says so there; a region that collapses and pulls the page up after it is the same defect. Permission denied is a surface with its own layout, showing no control that needs the permission it lacks. None of the three is not-applicable where a finding or fix depends on it: a state you needed and cannot capture is unrun, like any other, and chased under docs/limits-and-traps.md.
