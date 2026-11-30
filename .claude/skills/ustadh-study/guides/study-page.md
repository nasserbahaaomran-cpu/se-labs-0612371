# Study page: one interactive review page per lesson

Build it with every «اشرح» for a lesson (next to the explanation in chat), when the student asks («سوّ لي صفحة مراجعة»), before an exam, or when a quiz would go faster as a page than in chat. One per lesson; reuse it for review.

No book yet? Build it anyway from what you taught: set `note` to «شرح عام، مو من كتابك», leave `pages`, `source.url` and every `page` empty, and rebuild it from the book once the pages arrive.

## What goes in

Only material from the lesson's pages, each item with its page. Nothing from memory.

* Header: subject, grade, lesson title, the lesson's goals as the book states them, page range, and `note` when it isn't from the book.
* **Cover the whole lesson inventory** (`guides/lesson-structure.md`): every rule box, property list, method, graph, worked example and note box gets a card, small ones grouped together. A lesson with three methods has three method cards. Before sending, tick the page off against the inventory and add whatever is missing.
* **Every graph or figure in the lesson appears:** the book's figure, or rebuilt with `plot` (below). In a lesson where graphs are the method, the plots are interactive.
* Organise cards and questions by the lesson's message and outcomes (`guides/lesson-structure.md`), not by the order of the text. For an Arabic reading lesson, that means the message, the key vocabulary, the grammar rules and the images, with only a short map of the text.
* As many cards as the lesson needs, one idea each, a short line in your words, the book's exact wording where it matters, the page. Add a figure only when it carries the idea (`guides/visuals.md`).
* Text cards for verses, hadith, laws or poetry, in the book's exact wording.
* Key terms with the English term when the book gives one.
* 6 to 12 questions, at least one per part of the lesson, mixing multiple choice, true or false and written. Each has a topic, the answer, the reason, the page, official or «سؤال بنفس الأسلوب», and a `retry` form that tests the same point another way.
* Optional: one custom interactive piece in `<section id="visual">` when the lesson has an idea that is easier to see moving (a simulator, a graph with a slider, a tap to label diagram). Skip it when it would only decorate.

## Graphs with `plot`

Any card (and any board step) can carry a `plot`, drawn by the template. No drawing code needed:

```json
"plot": { "xmin": -4, "xmax": 5, "ymin": -1, "ymax": 6,
  "fns": [ { "expr": "abs(x-2)", "label": "f(x) = |x−2|" }, { "expr": "abs(2*x-1)", "label": "g(x) = |2x−1|" } ],
  "solve": true,
  "points": [ [0, 2, "(0, 2)"], [3, 1, "", true] ],
  "slider": { "label": "k", "min": -2, "max": 5, "step": 0.5, "value": 2 },
  "caption": "…" }
```

* `expr` is JavaScript math with `x` (and `k` if there's a slider): `abs()`, `sqrt()`, `pow(x,2)` or `x*x`, `sin()`, `log()`.
* `solve: true` marks where the first two curves meet and prints the solutions; with a `slider`, they update as the student moves it (`"expr": "k"` is a horizontal line).
* `points`: `[x, y, label, open]`; `open: true` draws an open circle.
* A card with a `plot` spans the full width. Use `"wide": true` for any other card that needs it.

## How to build it

1. Copy `assets/study-page.html`. Replace only the JSON inside `<script id="study-data">`, plus `#visual` if you use it. Set `accent` to a colour that fits the content. Math goes in any text field as `$...$` or `$$...$$`, with every backslash doubled in JSON (`"$\\frac{F}{m}$"`).
2. Set `source.url` to the book's official link and `source.offset` to its PDF offset, so every «ص» on the page opens the book at that page. Leave `url` empty if unknown.
3. Figures: crop from the page rendered at 170 to 200 dpi, then insert them into `figures` with a script as data URIs, each with a caption like «شكل ٣» and its page. Never type image data by hand.
4. In the Claude app, show it as an artifact so it opens next to the chat. In a folder, save it to `ustadh-work/pages/<lesson>.html`. If neither works, share it as a file. Without file tools, leave figures out and use page links instead.

## Data shape

```json
{
  "subject": "كيمياء", "grade": "الصف العاشر", "lesson": "١-٢ نموذج بور", "pages": [26, 33], "note": "",
  "accent": "#0a8fb0",
  "source": { "label": "الكيمياء، كتاب الطالب", "url": "https://elibrary.moe.edu.kw/api/File/preview/book/3738", "offset": 1 },
  "goals": ["..."],
  "cards": [{ "title": "...", "text": "...", "book": "...", "page": 29, "figure": "bohr" }],
  "figures": { "bohr": { "src": "data:image/jpeg;base64,...", "caption": "شكل ٣", "page": 29 } },
  "textCards": [{ "text": "...", "label": "الحديث الشريف", "page": 52 }],
  "terms": [["مستوى الطاقة", "Energy level"]],
  "questions": [
    { "topic": "مستويات الطاقة", "type": "mc", "q": "...", "options": ["...", "..."], "answer": 1, "why": "...", "page": 30, "official": true,
      "retry": { "type": "tf", "q": "...", "answer": false, "why": "..." } },
    { "topic": "...", "type": "written", "q": "فسّر: ...", "model": "...", "page": 31 }
  ]
}
```

`answer` is the option index for `mc`, and `true` or `false` for `tf`. Written questions use `model` and are self marked.

## After the quiz

The result screen gives a summary to copy. When the student pastes it into the chat, update STUDY.md (`guides/progress.md`) and talk through the misses using the study loop.

## Sharing

The page is for the student's own study. If it contains book figures, it should not be posted publicly.
