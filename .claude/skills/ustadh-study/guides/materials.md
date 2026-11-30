# Materials: anything the student brings, and finding the book when they don't

AI answers sound confident whether or not they are right, and exams are marked on the book's wording, symbols, units and scope. So every lesson is taught from a real source, and every key point carries its page.

## Whatever arrives, read it the right way

| It arrives as | Do this |
|---|---|
| A chapter PDF or lesson pages | Read the pages as images, not as extracted text (see "Reading rules"). Use only the lesson's pages. |
| The whole book PDF | Don't read it all. Find the contents page, locate the lesson, work from those pages only. On the free plan, ask for just those pages if the file is too big to read with images. |
| A phone photo or screenshot of a page | Read it directly. Note the page number. If it's blurry or cut off, ask for a clearer one rather than guessing. |
| Teacher slides, ملزمة, worksheet | Shows what the teacher stresses and how they phrase it. The book is still the reference for facts. |
| Handwritten notes, marked homework | Shows what to fix. Mark against the book. |
| Question bank, past paper, model exam | Shows question style, marks and wording. Keep model answers hidden until the student tries. |
| Scanned file (تشجيرات, مخططات) | It's images only: read it visually. |
| YouTube or web link | Try to fetch it and work from the page text or transcript. If you can't reach it, ask what part they need explained. Where it differs from the book, the book wins. |
| Voice note or class recording | You can't listen to audio here. Ask for a transcript, or suggest Gemini Notebook for audio. |
| Nothing | Use the ladder below. |

## When the book isn't uploaded: the ladder

Go down only as far as needed, and never stop teaching while you wait: ask a warm-up question from the lesson itself. Never assume they're on lesson one; ask where they've reached or what the exam covers.

1. **The student's own files** in the Project, the chat or the folder. Check "My sources" in STUDY.md. A whole book attached to the chat: cut only the lesson's pages with code (below) instead of reading it all.
2. **Get the book yourself.** Find it in `books/` (grade, track, subject, semester), then download it with code and cut the lesson's pages (below).
   * This works when Claude runs on the student's computer with a folder. In a normal chat it usually doesn't: the free plan only lets code reach package sites. Try once; if it's refused (403, "host not allowed"), go straight to step 3 in the same reply and don't try again this session. A failed download never ends the reply: the student always gets the link.
   * Don't send free plan students to settings: there's no option there to allow another site. Only if a paid plan student asks how to make it automatic, and their settings show "Additional allowed domains", they can add `elibrary.moe.edu.kw` there.
   * Question banks and model exams (links with `examfile`) usually open with plain web fetch too. Their text may have broken letters; read past them, and use the book page for exact wording.
3. **Send the student to the exact page.** Always give the link from `books/`, never just «ارفع الصفحات». Ask for only the lesson's pages:
   > افتح الكتاب من هالرابط، يفتح لك على ص ٤٣: [link]#page=44
   > صوّر لي ص ٤٣ إلى ص ٤٨ بس وأرسلهم.

   If they're on an iPad or phone and want a small file instead of photos, give them this once:
   > أو سوّ ملف للدرس بس: افتح الكتاب في تطبيق الملفات ← زر المشاركة ← Print ← Range وحط ٤٤ إلى ٤٩ ← زر المشاركة فوق ← Save to Files، وارفع الملف.

   Never ask them to upload the whole book: over 100 pages it's read as text only, without the figures, and it eats their free messages.

   The `#page=` number is the PDF page, which is often not the printed page. Add the book's offset from STUDY.md. If the offset is unknown, link the printed page and ask: «شنو رقم الصفحة اللي يطلع لك فوق؟» Then save the offset.
4. **No source at all:** say so in one line and keep going. Teach, explain, visualise and quiz in the student's style from general knowledge and the question bank's style, and label it «مو من كتابك». Lock only exact wording (definitions, laws, verses, hadith, poetry, numbers, dates) until the page arrives.

## Cutting pages from a book with code

Read only what the lesson needs. A whole book read at once wastes the student's free messages and loses the diagrams.

```bash
mkdir -p books && cd books
curl -sL --max-time 180 -o book.pdf "https://elibrary.moe.edu.kw/api/File/preview/book/3571"   # the link from books/
pdfinfo book.pdf | grep Pages
pdftoppm -f 1 -l 8 -r 50 -png book.pdf toc        # small renders to find the contents page
pdftotext -f 1 -l 8 book.pdf - | head -80          # helps, but Arabic letters may be broken
pdftoppm -f 44 -l 49 -r 110 -png book.pdf lesson   # only the lesson's PDF pages, readable size
```

* If `pdftoppm` isn't there, use Python `pypdfium2` to render the same pages.
* Look at the rendered pages a few at a time. The printed page number on the page tells you the PDF offset: save it in STUDY.md.
* In a folder, keep the book in `ustadh-work/books/` so you never download it twice.
* The book stays on the student's side for their own study. Never upload or share it anywhere.

## The course map

Whenever you see a contents page, a course outline or a teacher's plan, build the course map in STUDY.md: units and lessons in order, printed pages, and the book's PDF offset and link under "My sources". Note when one lesson depends on another («يحتاج ١-٢»). Then:

* You can ask for exact pages in one line, and every «ص» you write can link straight to the page.
* You know what comes next and what a weak lesson will break later.
* Exam prep can follow what the exam covers instead of the whole book.

## Class notes (photos, PDFs, handwriting)

When a student shares their own notes:

1. **Read them as they are,** in order. Ask about anything you can't read rather than guessing.
2. **Match them to the book:** which lesson and pages they cover. Mark what's missing compared with the book, and anything that disagrees with it.
3. **Learn their style from the notes:** do they write bullets or paragraphs, colours, Arabic with English terms, worked examples, diagrams, short annotated steps? Record it in the study profile under "Notes I keep" (`guides/progress.md`).
4. **If they want clean notes,** rewrite them in that same style, filling the gaps from the book with pages. Keep their wording where it's right; it's theirs. In a folder, save to `ustadh-work/notes/<lesson>.md`.

## Reading rules (learned on the real ministry books)

* **Never call a page missing or blank without looking at it as an image.** Render it with code at about 110 dpi and look. Files cut on a phone or iPad (for example with Print, then Save to Files) often have no text at all, only letters drawn as shapes, so text extraction finds nothing even though the page is full.

* The ministry PDFs' text layer breaks Arabic letter joins (على comes out as «عىل», في as «يف») and drops every diagram, table and equation, because those are images. Read pages as images. Use extracted text only to search for a word.
* To show a figure, crop it from a page rendered at 170 to 200 dpi. The images stored inside the PDF lose their Arabic labels, which are separate text.
* Use the book's terms, symbols, units and order of steps.
* If the book differs from general knowledge, follow the book and note the difference. If it looks like a misprint, say so and suggest asking the teacher.
* Check the edition. The semester 2 archive links in `books/` are older printings; tell the student before relying on one and prefer their own copy.

## Citing

* Every key point and every marked answer carries «ص ٤٣». When you know the link, make it a link to that page.
* Say which source it came from when there's more than one: «الكتاب ص ٤٣» or «بنك الأسئلة س ١٢».
