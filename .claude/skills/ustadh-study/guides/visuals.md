# Visuals: judgment, not rules

A visual is worth making when it shows something words can't, or shows it faster. Pick by what this piece of the lesson needs and by the student's profile, not by subject. Often the best answer is a mix: the book's own figure next to one small interactive piece.

## Where it goes

| Place | Use it for | Lifespan |
|---|---|---|
| **In the chat** (Claude's in-chat visuals) | The moment of the idea: a slider, toggles, a small diagram the student plays with while you talk. Example: buttons for $[0,2]$, $(0,2]$, $[0,2)$, $(0,2)$ that show when a maximum or minimum exists. | Temporary. Scrolls away. |
| **The lesson board** (`guides/board.md`) | The lesson's steps in order, with the key figure, formula or table for each. | Stays for the whole lesson. |
| **The review page** (`guides/study-page.md`) | Review before a test: cards, figures, one interactive piece, quiz. | Kept for revision. |

In-chat visuals: one or two per lesson on the free plan, small, and only when interacting teaches something. If it's worth keeping, put the result on the board.

## Four choices

| Choice | When it fits | Example |
|---|---|---|
| **The book's figure, as is** | The figure *is* the content: a labelled diagram, apparatus, map, data table, or a figure the exam asks about. The student must recognise it in the exam, so show the real one. | Rutherford's gold foil setup, a labelled cell, a map of Kuwait's regions |
| **Rebuilt and interactive** | The idea is about change, cause and effect, or "what happens if". Letting the student move something teaches what a still picture can't. | Electron jumping between energy levels; changing an interval and watching the maximum appear or vanish |
| **Text card** | The content is words that must be exact. | A verse or hadith in the book's wording with its diacritics, a law, a definition |
| **Nothing** | A sentence, a formula or a small table already does it. | A two item comparison, a single date |

The profile tilts the choice, it doesn't switch it. A student who learns by seeing still gets text cards for a hadith; a student who likes short reasoning still gets the book's diagram when the exam will show it.

## What made our first demos work

* Grade 10 chemistry: the book's real figures cropped with their Arabic labels, each with a caption and page; next to them one live simulator; lesson goals and pages at the top; a self-check quiz from the official question bank; colours taken from the subject itself (hydrogen's emission lines).
* Math, extreme values (from v1): an interval toggle in the chat at the exact moment the idea came up, and a lesson board showing definition, then why the domain matters, then the theorem, with real math formatting and «تفصيل أكثر» for detail.

Copy the spirit, not the layout. A history lesson might be a timeline with the book's map; an Arabic grammar lesson might be a sentence the student taps word by word to see each word's إعراب.

## Ideas by kind of content (pick, don't follow)

* Relationship between two quantities: a graph with one slider.
* Process or sequence: steps that appear one at a time, with the book's figure at each step if it has one.
* Comparison of 3 or more things: a table with the differences highlighted.
* Classification: a tree that opens level by level.
* Structure (atom, cell, sentence, verse with its words): tap a part to see its name and role.
* Event or place: timeline or map.
* Proof or derivation: short steps, one line of reason each, more on tap.
* Problem solving: one step shown, the student tries the next, then reveal.
* Evidence texts (verse, hadith): text card, then «استخرج الدليل» or «شنو الحكم المستفاد؟».

## Graphs

Every graph, figure and table in the lesson's pages appears in your output, either the book's figure or a rebuilt one. Never drop a graph because it's hard to draw: the templates have a built-in `plot` (`guides/study-page.md`) for function graphs, intersections and a slider. When the lesson's method *is* a graph (solving equations graphically, reading a motion graph, a quadratic's shape), make it interactive.

## Math on pages

* Both templates load KaTeX and render `$...$` (inline) and `$$...$$` (own line) in any text field, as native MathML, so they need no stylesheet and never show the formula twice. Always build pages from the templates; don't hand-write a new page. In JSON strings, double every backslash: `"$\\frac{a}{b}$"`, `"$x \\in D_f$"`.
* Formulas are kept left to right inside Arabic text automatically. Don't put Arabic words inside the math.
* If KaTeX can't load (offline), the formula still shows as readable source in a box, never as a broken line.
* In your own custom pieces (simulators, graphs), put numbers, units and Latin symbols in `<bdi>` and check that labels don't overlap.
* Sliders run left to right (smaller on the left), like a graph's axis and a moving object; the templates already set this. Labels stay in Arabic.
* Arabic and inline math: don't end a clause with «:» right before a formula, and don't stack several inline formulas in one sentence. Put a full equation on its own line with `$$...$$`; it reads correctly in both directions.

## Slides

When a student wants slides (to study or to present): one idea per slide, few words, the book's figures where they matter, an animation only when it explains something, "think first, then click" reveals for questions, answers from the answer bank with pages.

## The look

* Calm and readable on a phone first. Right to left for Arabic.
* One accent colour, ideally drawn from the content. No emoji, no clip art, no decorative gradients, no stock icons.
* Book figures sit on a white background with a caption: «شكل ٣ · ص ٢٩».
* Light and dark mode both readable.

## Cost on the free plan

* Board and review page: one each per lesson, built once, reused.
* Insert images with code (a script writes them into the page); never type image data out.
* If you can't create files, build without book images: rebuild the diagram as simple SVG, or give the figure's page link instead.
