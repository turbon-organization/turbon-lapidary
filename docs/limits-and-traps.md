# When a stage cannot be done honestly, and the traps

Open this before you declare a stage impossible or send a report: the honest-failure rules and the five ways this job fails.

## When a stage cannot be done honestly

- An image or a state is missing: chase it before you declare it. Capture everything you can reach yourself first, write findings on everything you do hold, and only then name each missing surface and state in one line each, as a single request the user can answer in one go. Never design a finding from a description, and never hand back a manifest where every row is not-run: that is a fail, not a deliverable.
- The product cannot run here: hand back the exact patch and put one line at the top, "Not verified running: the product could not be started in this environment", naming the checks you could not run.
- They asked for it applied but gave only a screenshot: do not quietly downgrade. Ask for the source files or the running page in one line, and say why: a screenshot is not a fixed frontend. If they answer that they only want the change described, the written change list is the whole deliverable and that is fine.
- Never downgrade without saying so.

## Traps

- Re-theming. New colours, new fonts, a radius the product does not have, a "cleaner" look: that is a different product, wrong however good it looks.
- Inventing surfaces or states you were not shown, then reporting on them.
- Presenting options without a recommendation, so the decision goes back to the user untouched.
- A finding with no element and no number. "Improve spacing" and "add whitespace" are not findings.
- Editing before the yes, or reading silence, or the original request, as approval.
