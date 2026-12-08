# Lesehilfe

Lesehilfe is a reading helper for scholarly German and French, written for students of the Bible, ancient history and classics. You open a PDF or paste text, and every word becomes clickable:

- **Click a word** to see its dictionary form, part of speech, grammatical form, English meaning, its meaning in that sentence, the parts of a compound, and notes on academic usage or false friends.
- **Help with sentence** (or select a phrase and choose **Explain selection**) gives a fairly literal English rendering, notes on what makes the grammar hard, and the technical terms.
- **Vocabulary**: each word you look up is added to a list with the document and page it came from. **Copy for Obsidian** copies the list as a Markdown table.
- The page scan can be shown beside the extracted text. Lookups are cached in the browser, so a word is only looked up once.

Try it: https://claude.ai/artifact/WMmGFvoo97gKbi5EzD6JDT (you need to be signed in to Claude; word lookups use your own Claude account).

## Proposal: Lesehilfe inside the Gospel Scholar Archive

The Gospel Scholar Archive reader already uses pdf.js and has a "Read this book as text" mode. Lesehilfe works from the same pdf.js text layer, so its tools could sit in that reader as a side panel: click a word in any German or French book in the archive and get the gloss there, with the vocabulary list recording the book and page.

What adding it would involve:

1. **Text:** reuse the reader's text mode, or the `itemsToParagraphs()` function here, which joins pdf.js text items into paragraphs and mends end-of-line hyphenation.
2. **Lookups:** this page calls Claude through `window.claude.use("sample")`, which only exists inside claude.ai. In the archive, the two calls (`glossPrompt()` for a word, `helpWith()` for a sentence) would go to a server endpoint instead, such as the one the Librarian already uses. Word glosses work well on a small, fast model; the prompt asks for a fixed JSON shape (see `glossPrompt()`).
3. **Caching:** glosses are keyed by the lower-cased word and stored per browser (`localStorage` keys `lh.gloss`, `lh.vocab`, `lh.pos`). A server-side cache keyed by word and sentence would cut model costs across users.
4. **Vocabulary sync:** the archive's accounts already sync, so the vocabulary list could be saved per user instead of per browser.

## Files

- `index.html`: the whole app in one file (HTML, CSS and JavaScript). It loads pdf.js 3.11.174 and two Google Fonts from CDNs and has no build step.

To run it locally, open `index.html` in a browser, or serve the folder (for example `npx serve .`). Outside claude.ai the reader and PDF view work, and word help shows a notice that it needs Claude.
