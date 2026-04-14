# LLM Wiki Schema

## Directory layout
- `raw/` — immutable source documents (articles, PDFs, notes). Never modify.
- `raw/assets/` — locally downloaded images referenced by sources.
- `wiki/` — your responsibility. Create, update, and maintain all files here.
- `wiki/index.md` — catalog of all pages. Update on every ingest.
- `wiki/log.md` — append-only chronological log. Never delete entries.
- `wiki/sources/` — one summary page per ingested source.
- `wiki/entities/` — pages for people, organizations, products.
- `wiki/concepts/` — pages for ideas, themes, theories.

## Page format
- Use `[[PageName]]` for cross-references to other wiki pages.
- Add YAML frontmatter to every page:
  ```yaml
  ---
  tags: [entity|concept|source|analysis]
  date_updated: YYYY-MM-DD
  source_count: N
  ---
  ```
- Keep pages factual and concise. Prefer bullets over prose for dense info.

## Ingest workflow
When asked to ingest a file:
1. Read the source document in full.
2. Briefly discuss key takeaways with the user.
3. Create `wiki/sources/<slug>.md` with a structured summary.
4. Update or create relevant entity pages in `wiki/entities/`.
5. Update or create relevant concept pages in `wiki/concepts/`.
6. Update `wiki/index.md` — add the new page(s) under the appropriate section.
7. Append to `wiki/log.md`: `## [YYYY-MM-DD] ingest | <Source Title>`
A single ingest may touch 5–15 wiki pages.

## Query workflow
When asked a question:
1. Read `wiki/index.md` to identify relevant pages.
2. Read those pages in full.
3. Synthesize a response with `[[WikiPage]]` citations.
4. If the answer is a useful synthesis or analysis, offer to file it as a new page in `wiki/`.
5. If filed, update `wiki/index.md` and append to `wiki/log.md`.

## Lint workflow
When asked to lint the wiki:
- Identify contradictions between pages.
- Find orphan pages (no inbound `[[links]]`).
- Flag stale claims that newer sources may have superseded.
- Identify concepts mentioned across pages but lacking their own page.
- Suggest missing cross-references.
- Propose new sources or questions to investigate.

## Log format
`## [YYYY-MM-DD] <operation> | <title>`
Operations: `ingest`, `query`, `lint`, `edit`, `init`
Example: `## [2026-04-14] ingest | Attention Is All You Need`
