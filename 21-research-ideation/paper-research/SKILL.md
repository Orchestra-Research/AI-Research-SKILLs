---
name: paper-research
description: End-to-end zero-dependency academic research workflow for novelty checking, multi-source paper discovery across arXiv, OpenAlex, Crossref, OpenReview API v2, and Europe PMC, OpenAlex citation snowballing, arXiv HTML5 full-text extraction, retracted-paper detection, PRISMA 2020 export, deduplicated BibTeX/RIS generation, and mechanical draft citation verification. Use when checking idea novelty, conducting systematic literature reviews, maintaining verified bibliographies, auditing manuscript citations, or preparing peer reviews and rebuttals.
version: 1.0.0
author: justluan1
license: MIT
tags: [Literature Review, Novelty Check, Academic Research, BibTeX, PRISMA, Citation Verification, ArXiv, OpenAlex, OpenReview]
dependencies: []
---

# Paper Research

An end-to-end, **100% Python 3.10+ standard-library** research workflow that turns an AI coding agent into a zero-hallucination academic research assistant. Every search cache, deduplicated bibliography, literature matrix, extracted arXiv full-text file, PRISMA 2020 screening summary, and novelty report is stored cleanly inside a single topic-isolated folder (`paper-research/<topic-slug>/`) with zero external `pip` dependencies and zero paid API keys.

- **Upstream repository (MIT License):** `https://github.com/justluan1/paper-research`
- **Bundled scripts:** [scripts/search_papers.py](./scripts/search_papers.py) · [scripts/build_bib.py](./scripts/build_bib.py)
- **Progressive-disclosure references (1 level deep):**
  - [references/paper_outline.md](./references/paper_outline.md) — Novelty report template, 3-tier metric extraction rules, and academic drafting checklist.
  - [references/reviewer_rubric.md](./references/reviewer_rubric.md) — On-demand Reviewer 2 critique and rebuttal checklist.
  - [references/benchmark_insights.md](./references/benchmark_insights.md) — Design synthesis distilled from 55+ open-source research repositories.

---

## When to Use vs. Alternatives

**Use `paper-research` when you need:**
- A **zero-dependency, keyless** literature discovery pipeline across **5 real academic APIs** (arXiv, OpenAlex, Crossref, OpenReview API v2, Europe PMC).
- **Backward + forward citation snowballing** via OpenAlex (accepting DOI, OpenAlex ID, or arXiv ID).
- **Pure-stdlib arXiv HTML5 full-text extraction** (`--fetch-fulltext`) into clean Markdown with preserved LaTeX `<math alttext>` — no `pypdf` or heavy parsers.
- **Anti-hallucination integrity guarantees:** retracted-paper detection across OpenAlex/Crossref/Europe PMC (`% [RETRACTED]` persisted in `references.bib`), strict `full-text` / `pdf-ready` / `abstract-only` scope tracking, and mechanical draft citation verification (`--verify-draft` exiting with code `1` on missing or retracted keys).
- **Publication-ready outputs:** deduplicated BibTeX with preprint → published auto-upgrade, Zotero RIS (`--export-ris`), PRISMA 2020 flow export (`--export-prisma`), and copy-ready IEEE/APA/ACM references built strictly from verified metadata.

**Use alternatives instead when:**
- You are still brainstorming early unformed directions with no concrete query yet → use `brainstorming-research-ideas` or `creative-thinking-for-research` first, then hand off to `paper-research` for novelty validation.
- You need custom Matplotlib/LaTeX plotting or conference slide decks → use `academic-plotting` or `presenting-conferences` in `20-ml-paper-writing/`.

---

## Output Layout & Anti-Sprawl Discipline

Every command writes strictly under `paper-research/<topic-slug>/` in the active project workspace (never leaving loose files in the workspace root):

```text
paper-research/<topic-slug>/
├── literature_matrix.md     # Compact 8-column matrix (auto-filled summaries + real OpenAlex/CORE metrics)
├── references.bib           # Deduplicated, LaTeX-escaped BibTeX (% [RETRACTED] persisted)
├── papers.ris               # Optional Zotero / Mendeley RIS export (--export-ris)
├── prisma_summary.md        # Optional PRISMA 2020 table & ASCII screening flow (--export-prisma)
├── novelty_report.md        # Single in-place novelty verdict & research gap report per topic
├── research_log.md          # Reproducible search log (Timestamp | Query | Year | Tag | Sources | Kept)
├── fulltext/                # Clean Markdown extracted from arXiv HTML5 (--fetch-fulltext)
├── pdfs/                    # Optional downloaded Open Access PDFs (<cite_key>.pdf, --fetch-pdf)
├── drafts/                  # Created ONLY when the user explicitly requests drafting
└── .cache/                  # search_results.json, screening_stats.json, analysis_notes.json & cache
```

---

## Non-Negotiable Anti-Hallucination Guardrails

1. **Closed-World Citations:** Every `\cite{key}` or `[@key]` in reports and drafts MUST exist in `paper-research/<topic-slug>/references.bib`. Never fabricate titles, authors, venues, years, DOIs, or page numbers.
2. **Retraction Enforcement:** Never cite `[RETRACTED]` papers as supporting evidence. `--verify-draft` exits with code `1` whenever a draft cites a missing or retracted key.
3. **Three-Tier Source Scope (`full-text` / `pdf-ready` / `abstract-only`):**
   - `abstract-only`: comment only on topic, scope, and high-level approach; never extrapolate experimental numbers or ablations.
   - `pdf-ready`: PDF downloaded locally; inspect before citing numerical details.
   - `full-text`: arXiv HTML5 Markdown extracted or PDF verified; quantitative metrics may be cited directly.
4. **Verified Venue Metrics Only:** Report `CORE A*`–`CORE C` for matched conferences and real OpenAlex `2yr-IF` / `h-index` for journals; leave preprints and unverified venues as `None`. Never invent quartiles.
5. **Metadata-Honest Reference Formatting:** Omit missing `vol.`, `no.`, `pp.`, or `Month` fields cleanly instead of guessing.
6. **Token-Lean Stdout & Clean Chat Delivery:** `search_papers.py` prints 1 concise line/paper to stdout while saving 100% full abstracts to `.cache/search_results.json`. On chat, reply with a 2–4 line summary, top 3–5 closest papers with copy-ready IEEE lines, and the saved folder path.

---

## Workflow 1 — Idea Novelty Check & Research Gap Analysis

Copy-paste checklist:
- [ ] Decompose the proposed idea into 2–4 concise English academic queries and pick a kebab-case `--topic <slug>`.
- [ ] Run multi-source retrieval with `--fetch-fulltext` (use `--append` from query 2 onward).
- [ ] Snowball backward references and forward citations from 1–2 seminal seed papers.
- [ ] Build deduplicated `references.bib` and `literature_matrix.md` (inject `--notes-json` if deep synthesis is needed).
- [ ] Load [references/paper_outline.md](./references/paper_outline.md), inspect `fulltext/<cite_key>.md` for the closest papers, and complete Sections 1–6 of `novelty_report.md` in place.

```bash
# 1. Core multi-source search (arXiv + OpenAlex + Crossref + arXiv HTML5 full-text)
python3 scripts/search_papers.py \
  --query "citation verification retrieval augmented generation" \
  --source all \
  --limit 10 \
  --year-from 2022 \
  --min-citations 5 \
  --topic "rag-citation-audit" \
  --fetch-fulltext \
  --out-dir paper-research

# 2. Optional ML conference search via OpenReview API v2 (append to same topic)
python3 scripts/search_papers.py \
  --query "citation verification hallucination" \
  --source openreview \
  --limit 8 \
  --topic "rag-citation-audit" \
  --append \
  --out-dir paper-research

# 3. OpenAlex backward + forward snowballing from a key seed paper (DOI, OpenAlex ID, or arXiv ID)
python3 scripts/search_papers.py \
  --snowball "10.1145/3600001.3600002" \
  --limit 10 \
  --topic "rag-citation-audit" \
  --fetch-fulltext \
  --append \
  --out-dir paper-research

# 4. Deduplicate, upgrade preprints -> published, and build BibTeX + 8-col matrix
python3 scripts/build_bib.py \
  --out-dir paper-research \
  --topic "rag-citation-audit" \
  --style ieee \
  --lang auto
```

---

## Workflow 2 — Systematic Review Screening & PRISMA 2020 Export

Copy-paste checklist:
- [ ] Check API health with `--doctor` before a large sweep.
- [ ] Run reproducible queries across target databases (add `epmc` for biomedical/clinical domains; add `--exclude-retracted` if filtering retractions during screening).
- [ ] Export `prisma_summary.md` (exact telemetry from `.cache/screening_stats.json`) and `papers.ris` for Zotero/Mendeley.
- [ ] Verify link reachability across `references.bib` with `--check-links`.

```bash
# 1. Environment & 5-source connectivity diagnostic
python3 scripts/search_papers.py --doctor

# 2. Systematic biomedical + CS search
python3 scripts/search_papers.py \
  --query "clinical LLM citation grounding" \
  --source openalex,crossref,epmc \
  --limit 20 \
  --year-from 2022 \
  --exclude-retracted \
  --topic "clinical-grounding" \
  --out-dir paper-research

# 3. Export PRISMA 2020 flow, Zotero RIS, and verify DOI/URL reachability
python3 scripts/build_bib.py \
  --out-dir paper-research \
  --topic "clinical-grounding" \
  --export-prisma \
  --export-ris \
  --check-links
```

---

## Workflow 3 — Citation-Verified Drafting, Pruning & Peer Review

Copy-paste checklist:
- [ ] Load Sections 2–3 of [references/paper_outline.md](./references/paper_outline.md) before drafting.
- [ ] Write manuscript sections into `paper-research/<topic-slug>/drafts/<section>.md` using only verified keys from `references.bib`.
- [ ] Run `--verify-draft` in a validate → fix → repeat loop until exit code `0`.
- [ ] Optionally prune unused entries into a clean submission `.bib` with `--prune-bib`.
- [ ] When critiquing a draft or preparing a rebuttal, load [references/reviewer_rubric.md](./references/reviewer_rubric.md).

```bash
# Validate every \cite{...} and [@key] against references.bib (fails on missing or [RETRACTED] keys)
python3 scripts/build_bib.py \
  --out-dir paper-research \
  --topic "rag-citation-audit" \
  --verify-draft "paper-research/rag-citation-audit/drafts/related_work.md"

# Export a submission-ready BibTeX containing only cited keys
python3 scripts/build_bib.py \
  --out-dir paper-research \
  --topic "rag-citation-audit" \
  --prune-bib "paper-research/rag-citation-audit/drafts/related_work.md"
```

---

## Worked Example (Input -> Verified Output)

**Prompt:**
> Check whether combining a lightweight citation graph with post-hoc RAG claim verification is novel. Search papers since 2022 and provide copy-ready IEEE references.

**Execution steps:**
1. Decompose into 2 queries (`citation verification retrieval augmented generation`, `citation graph grounded LLM verification`) and run `search_papers.py --topic rag-citation-audit --year-from 2022 --fetch-fulltext`.
2. Run `build_bib.py --topic rag-citation-audit --style ieee --lang auto` to deduplicate results, upgrade matched arXiv preprints to published conference papers, and populate `paper-research/rag-citation-audit/references.bib` + `literature_matrix.md`.
3. Inspect `paper-research/rag-citation-audit/fulltext/<cite_key>.md` for top closest papers and update `paper-research/rag-citation-audit/novelty_report.md` in place.

**Concise Chat Output:**
- 2–4 line executive summary (unique paper count, date range, dominant approaches, concrete gap).
- Top 3–5 closest papers with 1–2 plain-language relevance sentences + 1 copy-ready IEEE citation built strictly from real metadata (omitting any missing `vol.`/`no.`/`pp.`/`Month` rather than guessing).
- Closing pointer to `paper-research/rag-citation-audit/` for the full matrix, BibTeX, and novelty report.

---

## Troubleshooting & Common Issues

| Issue | Cause | Solution |
| :--- | :--- | :--- |
| API timeout or HTTP 429 rate limit | Burst traffic on OpenAlex, Crossref, or OpenReview | Scripts auto-retry with exponential backoff and reuse same-day cache in `.cache/`. Optionally set `PAPER_RESEARCH_EMAIL` or `OPENALEX_API_KEY` for polite pools, or pass `--no-cache` only when refreshing. |
| Paper shows `_No open abstract from API_` | Paywalled publisher (Elsevier/Springer/IEEE) omitted abstract from Crossref/OpenAlex | Run with `--fetch-pdf` for Open Access matches or treat as `abstract-only` (`[Inferred: Title + Snippet]`) without extrapolating experimental numbers. |
| `--verify-draft` exits with code `1` | Draft cites a key absent from `references.bib` or flagged `% [RETRACTED]` | Replace or remove the missing/retracted citation, or ingest the verified paper via `search_papers.py` + `build_bib.py`, then rerun `--verify-draft`. |
| Unrelated topics colliding in one matrix | Reusing default output folder across multiple ideas | Always pass a distinct kebab-case `--topic <topic-slug>` so each project thread stays isolated in `paper-research/<topic-slug>/`. |
| Preprint duplicated alongside published paper | Same work returned by arXiv and Crossref/OpenAlex | `build_bib.py` automatically merges by DOI / normalized title and upgrades preprints to published venue records while preserving existing `cite_key` stability. |
