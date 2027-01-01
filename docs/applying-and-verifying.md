# Apply, verify, hand back

Open this after the yes: how to apply, what to clean up, how to verify, and what the handback contains.

## Apply

- Apply what the report described, at the level it named. Anything you find that the report did not cover: stop, report it, propose.
- Same colours, same type scale, same wording, same behaviour. No refactor, no rename, no new dependency, no reformatting, no restructuring of anything the report did not name.
- Change one finding at a time when the edit can move anything else: a new scroll container, a re-flowed row, a resized list item, anything that changes a container's height or the flow of a region. Re-measure after each of those before starting the next. Edits that cannot move anything else, a radius or a padding inside a fixed box, can go in one pass.
- Then clean up test files. Anything you created on the machine to test with, an HTML page you built to try the fix on included, is deleted once the skill is done with it. Test files only: never delete anything else, and never a file you did not create. Before deleting, offer the deletion to the user as a message they can approve or reject, and say what will be deleted. A surface you authored as the report's subject is not a test file: it stays, and docs/writing-the-report.md says how the report declares it.

## Verify

- Verification is two things: re-run the same measurement and compare the numbers, and look at the running product where it can be run. Neither alone is verification, and no render stands in for either: you never verify by producing an image of the proposed state.
- The comparison is a script diff, not a look: the before and after outputs of the same measurement script, element by element, with the difference printed. A screen whose numbers did not move is not sent to a model at all; only the screens the diff changed go back for the visual verdict, each as one full view scaled to 1400 pixels plus a 1:1 crop of the changed region.
- Re-measure the numbers from your findings after the change and put the measured value in the manifest's After cell, next to the old one.
- Re-run the page-width check after every change that can move anything else, and state the document width against the viewport width each time.
- Right-to-left: re-run both measurements, the per-character x and the glyph positions in the pixels, and compare them with the before numbers.
- Verify at 320 CSS pixels wide as well as at the width the evidence was taken at, and at 200% text zoom. Those are the accessibility standard's two floors, for reflow and for resized text. At 320 and at 200% nothing is lost, nothing is cut, and the page does not scroll in two directions. Text zoom is its own run: a fixed pixel height that clips a label once the text is doubled is a fail the width check cannot see.
- If the product is fixed-width, say the fix is verified at one width and why. Say which widths and which text sizes you used.
- Check the sibling surfaces that use the component you changed, where siblings exist, and say which you checked and which you could not reach. If none exist, say none exist rather than claiming a check. One fixed surface and four broken ones is not a fix.
- Confirm you changed no behaviour and no colour: no new interaction, no removed feature, no renamed label, no re-ordered navigation, unless the user asked for it. If a changed file appears that no finding explains, revert it.
- State what you could not verify and what you still need.

## What you hand back

The report first, with the manifest, the change list in fix order and everything docs/writing-the-report.md lists, plus the findings deferred past the cap.
After the yes: the manifest with the measured after values, the patch or the files changed with what changed in each, the level you changed (shared definition or single surface) and why, any proposal you parked, which test files were deleted and which the user kept, and what you still need.
