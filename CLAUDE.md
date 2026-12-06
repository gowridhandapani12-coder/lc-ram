# LC Ram

Free, interactive Leaving Cert study pages organised by textbook chapter, in the same design as the Leaving Cert Study
Lab (`..\leaving-cert-study`). GitHub: `gowridhandapani12-coder/lc-ram` (public). Live site (GitHub Pages, from `main`):
https://gowridhandapani12-coder.github.io/lc-ram/

## Subjects

| Folder | Subject | Structure |
|--------|---------|-----------|
| `physics/` | Physics | Chapters and sections of *Real World Physics*, 2nd edition (Folens). One page per section. Plan: `physics/COURSE-PLAN.md` |
| `maths/` | Maths (Higher Level) | Chapters and sections of *Active Maths 4*, 2nd edition, Book 1 (Folens ebook: library.folens.ie/active-maths-4-2ed-book1). 15 chapters, 100 sections in `maths/chapters.json` (read from the ebook menu 2026-12-06). Planned as one page per chapter (`ch<n>-<slug>.html`), sections as topics; the hub lists every chapter and marks unbuilt ones "Coming soon" (`CHAPTER_HUBS` in `tools/site.js`). Templates `tools/templates/m<n>.html`, prefix `lrm<n>-`. Built: Chapters 1–10. Plan: `maths/COURSE-PLAN.md` |
| `applied-maths/` | Applied Maths | Chapters of the user's Applied Maths textbook (titles given by the user). One page per chapter, sections as topics. Plan: `applied-maths/COURSE-PLAN.md` |

## Source material and copyright

- The user chose *Real World Physics* (2nd edition, Folens) as the syllabus structure. It's a paid ebook on
  https://library.folens.ie (MY FOLENS login; the user signs in, in their own Chrome). Use it only for the chapter and
  section titles, the order of topics and what each section covers. **Never copy its text, figures, worked examples or
  exercises.** All explanations, labs and questions on these pages are original.
- Chapter list: `physics/chapters.json` (chapters 1–25 from the contents pages; sections listed for chapters 1, 2, 4 (4.1, 4.5 only), 15 and 17 so
  far; read further contents pages to add more).
- Assessment info follows the new Physics specification (written exam 60%, Physics in Practice Investigation 40%).
  Practice questions are labelled as not official SEC papers.

## How pages are built

- `tools/templates/<page>.html` + `<page>.json` → `node tools/build-page.js tools/templates/<page>.html tools/templates/<page>.json`
  writes `<subject>/<file>.html` (config `subject`, default `physics`; sidebar from `<subject>/chapters.json`;
  `bookNote` sets the sidebar footnote). Applied Maths templates are `tools/templates/am<n>.html`; they keep the
  80/20 exam split and "Modelling project skills" (the 40% / Investigation swaps only happen for physics). Templates contain only the page's own data, labs and text; `@@INC start ||| end@@`
  copies the shared blocks (head/CSS, top bar, flashcards, quiz, glossary, router, theme) from
  `tools/reference-page.html` (a copy of the Study Lab's Applied Maths 1.1 page), and `@@SIDEBAR:<section>@@` becomes
  the chapter list from `physics/chapters.json`. Rebuild older pages after adding one so their sidebars link to it.
- Pages that already exist in the Study Lab can be adapted instead: `node tools/adapt-page.js ../leaving-cert-study/physics/<page>.html tools/templates/<page>.json`
  (swaps the localStorage prefix, branding and sidebar; see `ch15-7.json`). Re-run it after adding pages.
- Then `node tools/site.js` adds the subject tabs and regenerates `index.html` and `physics/index.html`.
- File names: physics `ch<chapter>-<section>-<slug>.html`, prefix `lr<chapter><section>-` (e.g. `lr13-`); applied
  maths `ch<chapter>-<slug>.html`, prefix `lra<chapter>-`;
  theme/font keys `lr-theme` / `lr-font`.

## Run it locally

`node server.js`, then http://localhost:5191. Preview config "lcram" (in `..\leaving-cert-study\.claude\launch.json`).

## Quality checks

Same as the Study Lab (`..\leaving-cert-study\physics\CLAUDE.md`): `node --check` the page script, open every tab and
lab (front the browser tab so canvases have a size), no console errors, no horizontal scroll at 375 px, verify every
quiz answer and trainer solution by hand. Then commit (`Add physics <section> page`) and push.

## Usage budget

The user is on the Pro plan and needs most of the weekly allowance for other work. Build only when asked.
