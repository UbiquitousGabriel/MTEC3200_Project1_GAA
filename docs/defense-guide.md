# Code defense guide: Chalice Reader

Checked against the code on 2026-12-16 (Next.js 16, React 19, DaisyUI 5).

## How a reading becomes a page
1. `data/uua-readings-raw.json` holds the scraped readings.
2. `scripts/build-content.mjs` runs before every `dev`/`build` and turns each one into Markdown with a YAML header in `content/readings/<slug>.md`, using Turndown with a `<br>` → hard-break rule for poems.
3. `lib/readings.ts` reads them with gray-matter and renders them with marked.
4. `app/read/[slug]/page.tsx`: `generateStaticParams()` returns every slug, so Next pre-builds about 1,250 pages; an unknown slug calls `notFound()`, which gives a 404.

## Search and filters
`components/Library.tsx` filters the list in the browser by text (title, author, idea), category chips and topic. **Surprise me** picks a random reading.

## Saving (no accounts)
`lib/storage.ts` uses `localStorage` keys `cr:settings`, `cr:note:<slug>` and `cr:hl:<slug>`. Every call sits in try/catch because storage can be blocked. Data stays on one device and browser.

## Highlights
`lib/highlight.ts` saves a highlight as **character offsets** into the reading's plain text. `selectionToOffsets` measures them from the selection; `paintHighlights` walks the text nodes and wraps those ranges in `<mark>`. This works as long as the text doesn't change.

## Hardest bug: DaisyUI vs. the Reader
The Reader already used `data-theme` for its page colors (Paper, White, Sepia, Night). DaisyUI also uses `data-theme`, so the old styles kept loading or clashing. The fix: turn off DaisyUI's built-in themes, name mine `chalice` and `chalice-dark`, and have the Reader's page colors feed DaisyUI's variables in `globals.css`.

## Likely questions
- *Why static pages?* They're fast, and the content only changes when you re-scrape.
- *What if a link breaks?* 4 UUA pages were broken, so those readings show the listing summary.
- *Limits:* no sync between devices; highlights break if the text changes; permission to republish UUA text is not confirmed (only attributed).
