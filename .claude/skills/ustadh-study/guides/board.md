# Lesson board («سبورة الدرس»): the lesson's map while learning

Students may ask for it as «اشرح على سبورة»، «سبورة» or «لوحة الدرس». Call it «سبورة الدرس» when you talk to them.

The board shows the lesson as steps in the book's order, joined by arrows: what comes first, what it leads to, and where the student is now. The chat does the teaching and the small visuals; the board is what stays open beside it.

Use it in learning mode for any lesson with more than two or three ideas, or when the student asks («لوحة الدرس»). Skip it for a single quick question.

## When to build and update

* **Build it once** when you start explaining the lesson (no book yet: set `note` to «شرح عام، مو من كتابك» and leave pages empty): every step from the book in order, each filled in short, with `current` set to where you're starting. Seeing the whole route from the start is the point.
* **During the lesson,** refer to it in chat: «هذا الخطوة ٢ على اللوحة». Don't rebuild it after every message.
* **Update it** at most at the middle and the end of the lesson: move `current`, add a line or a check question where the student struggled. In a folder, edit the file in place; it's cheap.
* At the end, it doubles as their lesson summary. A review page (`guides/study-page.md`) is for later, before the test.

## What goes in each step

* Steps follow the book's path toward the lesson's outcomes (`guides/lesson-structure.md`), not the paragraphs of the text. Put the lesson's message as the first line.
* `title`: the idea in a few words, the book's term where there is one («المجال يفرق»، «نظرية القيمة القصوى»).
* `body`: one to three short lines, in the student's profile style for this kind of content. Proofs: short steps with a line of reason each.
* `formula`: the key formula or statement, if any. It shows on its own line.
* `table`: when a comparison says it best, like each interval and whether a maximum and minimum exist.
* `figure`: the book's figure, only when it carries the idea (`guides/visuals.md`).
* `more`: the longer explanation, hidden behind «تفصيل أكثر». Short by default, more on tap.
* `check`: one question with a hidden answer, so the student tests themselves before moving on.
* `page`: always. With `source.url` and `source.offset` set, every page opens the book at that page.
* `plot`: a function graph drawn by the template, same format as on the review page (`guides/study-page.md`), with intersections and an optional slider.
* `html` (optional): a small custom SVG or widget you write, when the step needs one. Usually the in-chat visual already did that job.

## How to build it

1. Copy `assets/board.html`. Replace only the JSON inside `<script id="board-data">`.
2. Math: `$...$` inside text, `$$...$$` on its own line, or put the bare formula in `formula`. In JSON double every backslash: `"$x \\in D_f$"`.
3. Show it as an artifact in the Claude app, or save it as `ustadh-work/pages/<lesson>-board.html` in a folder and open it beside the chat.

## Example step

```json
{ "title": "المجال يفرق", "page": 122,
  "body": ["نفس الدالة $f(x)=x^2$، بس على فترات مختلفة، يتغير وجود القيم القصوى."],
  "table": { "head": ["الفترة", "القيم القصوى المطلقة"],
             "rows": [["$[0,2]$", "عظمى ٤، صغرى ٠"], ["$(0,2]$", "عظمى ٤، ما في صغرى"], ["$(0,2)$", "ما في ولا وحدة"]] },
  "more": ["عند الطرف المفتوح نقدر نقرب من ٠ قد ما نبي بدون ما نوصله، فما في «أصغر قيمة»."],
  "check": { "q": "على $[0,2)$: في عظمى مطلقة؟", "a": "لا. نقرب من ٤ بس ما نوصلها، والصغرى ٠ موجودة." } }
```
