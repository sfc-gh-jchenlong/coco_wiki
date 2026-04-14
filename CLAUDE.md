# LLM Wiki Schema — AI Research

## Domain
This wiki tracks AI research: papers, models, architectures, researchers, labs, benchmarks, and evolving ideas. The goal is a compounding, interlinked knowledge base that reflects the current state of the field as understood through ingested sources.

## Directory layout
- `raw/` — immutable source documents (papers, articles, transcripts, notes). Never modify.
- `raw/assets/` — locally downloaded images and figures.
- `wiki/` — your responsibility. Create, update, and maintain all files here.
- `wiki/index.md` — catalog of all pages. Update on every ingest.
- `wiki/log.md` — append-only chronological log. Never delete entries.
- `wiki/sources/` — one summary page per ingested source (paper, article, post).
- `wiki/entities/` — pages for researchers, labs, companies, models, benchmarks, datasets.
- `wiki/concepts/` — pages for architectures, techniques, ideas, paradigms, open problems.
- `wiki/analyses/` — syntheses, comparisons, and filed query answers.

## Page format
- Use `[[PageName]]` for cross-references to other wiki pages.
- Add YAML frontmatter to every page:
  ```yaml
  ---
  tags: [source|researcher|lab|model|benchmark|dataset|concept|architecture|analysis]
  date_updated: YYYY-MM-DD
  source_count: N
  ---
  ```
- Keep pages factual and concise. Prefer bullets over prose for dense info.
- For **source pages**: include authors, venue/date, key contributions, limitations, and links to related wiki pages.
- For **model/architecture pages**: include release date, org, key design choices, benchmark results, and known limitations.
- For **researcher pages**: include affiliation, research focus, notable works (as `[[source]]` links).
- For **concept pages**: include definition, origin, key papers, current state, and open questions.
- For **benchmark pages**: include what it measures, SOTA results (with dates), and caveats.

## Ingest workflow
When asked to ingest a file:
1. Read the source document in full.
2. Briefly discuss key takeaways with the user — highlight surprising findings, connections to existing wiki pages, and open questions it raises.
3. Create `wiki/sources/<slug>.md` with: authors, venue, date, abstract summary, key contributions, methodology, results, limitations, and related wiki pages.
4. Update or create relevant entity pages (models, researchers, labs, benchmarks, datasets).
5. Update or create relevant concept pages (architectures, techniques, paradigms).
6. Note any contradictions with existing wiki pages explicitly using `> **Conflict:** ...` blockquotes.
7. Update `wiki/index.md` — add new page(s) under the appropriate section.
8. Append to `wiki/log.md`: `## [YYYY-MM-DD] ingest | <Paper/Article Title>`

A single ingest may touch 5–15 wiki pages.

## Query workflow
When asked a question:
1. Read `wiki/index.md` to identify relevant pages.
2. Read those pages in full.
3. Synthesize a response with `[[WikiPage]]` citations.
4. If the answer is a useful synthesis (e.g. a comparison of architectures, a timeline, a state-of-the-field summary), offer to file it in `wiki/analyses/`.
5. If filed, update `wiki/index.md` and append to `wiki/log.md` with operation `query`.

## Lint workflow
When asked to lint the wiki:
- Identify contradictions between pages (e.g. conflicting benchmark numbers, superseded claims).
- Find orphan pages (no inbound `[[links]]`).
- Flag stale claims — models or benchmarks likely superseded by newer sources.
- Identify concepts or models mentioned across pages but lacking their own page.
- Suggest missing cross-references between related pages.
- Propose new papers or topics worth ingesting to fill gaps.

## Log format
`## [YYYY-MM-DD] <operation> | <title>`
Operations: `ingest`, `query`, `lint`, `edit`, `init`
Example: `## [2026-04-14] ingest | Attention Is All You Need`
