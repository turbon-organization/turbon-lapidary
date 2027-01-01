# The report: format, language, provenance

Open this before you write the report: the two lines and the worked example, the language rule, the provenance line, the no-image rule, what the report carries, and the yes gate.

## What the report says and how it is laid out

- Open the report with a provenance line: whose product this is, or that there was none and the surface is your own demonstration. When you authored the surface, say in the body of the report, not in a footnote, that it demonstrates the method and is not a description of the user's screen.
- With no product there are no tokens to reuse, and the promise this file opens with, same colours and same type, has nothing to keep. Say so in the body of the report in plain words: these values are mine, not the product's. Name the scale and the colours you set, declare them once, use them everywhere, and mark the token rule in docs/scope-and-approval.md and the "a value that appears nowhere in the product is a re-theme" clause as not applicable, replaced by one declared scale applied consistently.
- The report is a written change list, not a picture. Nothing is rendered to show the proposed state, and no image of a proposed state exists at any point.
- Every finding, every proposal and every reported item is two lines, in this order, and the order never varies. The first line is plain language in the report's language: what is wrong, in terms the user can see on their own screen, and what it will be instead. The second line is the code line: the finding's tag and check, the file with its line, the selector or token, the property, and the value it changes from and to. The code line sits on its own line so it never runs into the first, and it is never translated.
- The plain line carries no code term and no digit. A class name, a property, a selector, a file name, a token, a value: any of those inside it is a defect in the report, not a style choice. Numbers belong on the code line and in the manifest, because a value in the middle of a sentence is exactly what a non-developer cannot approve.
- Where the report's language is not written in Latin script, the plain line carries no Latin character at all: mixing the two flips the line's direction and the reader loses it. A term with no plain equivalent in their language goes on the code line, never in brackets inside the plain line. A control whose own label is in another script is named in the plain line by where it sits and what it does, and its label goes on the code line.
- The plain line is what replaces a picture of the proposed state, because the report shows none. It has to stand on its own: someone reading only the first line should be able to say yes or no to it.

Two findings as the report presents them, with the plain lines in a right-to-left script as an illustration. The rule is the same in any language.

```text
آخر صف في القايمة بيتقطع عند آخر الكارت ومفيش طريقة توصله. المفروض القايمة تبقى ليها مساحة تتحرك جواها، وآخر صف يفضل ظاهر كامل.
F3 · Clipping · list.css:42 · .row-list · max-height 412px → calc(100% - 48px), overflow-y auto

العلامة اللي جنب المبلغ واقفة في الناحية الغلط فالمبلغ بيتقري مقلوب. المفروض تفضل جنب الأرقام على شمالهم زي ما بتتكتب.
F7 · Right-to-left · amount.css:118 · .amount-cell · direction rtl → ltr
```

The tag and the check name are part of the code line, on the second line, never on the first.
- The report also carries which states you captured and why each one was needed, your recommendation with the reason, the findings you rejected and why, the structural, wiring, wording and figure proposals with what each changes and costs, what you will not touch, and the checks you could not run with why.
- The only images in the report are the screenshots the evidence came from, attached as evidence. They are never altered, annotated or redrawn to show a proposal.
- An explicit yes to this report is the only thing that starts the edit. Silence is not a yes. Their original request is not a yes. The single way to skip the report is the user telling you explicitly not to show them first. If they answer with changes, revise the report and ask again for the parts that changed.

## Language

- The skill, every brief or prompt you write, and everything agent-facing are in English.
- The report you present to the user, and the handback, are in the user's own language: the language of their own messages and their account content, not the language the request happened to be typed in.
- If the user's own language cannot be determined, use the request's language and say so in the report.
- Do not translate identifiers, labels, file paths or code.
