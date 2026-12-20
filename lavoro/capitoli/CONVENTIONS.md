# Shared conventions for Chapters 1 and 2 (all agents read this first)

Thesis: *Productivity SaaS in the age of agentic AI: strategic responses for business model evolution* (MSc ITEM, Università Cattolica). Written in English. Work date: 20 December 2026. Freeze date for evidence: 30 November 2026 (later events only in footnotes).

## Where things are
- Thesis synthesis (Italian): `appunti/2026-10-30_perimetro_e_domanda_di_ricerca.md` (§3 population and criteria, §4 cases, §5 lens).
- Setup document sent to the supervisor (English, final): `lavoro/documento_impostazione/content_v4.md`. Chapters 1 and 2 must be consistent with it.
- Case files: `lavoro/casi/{figma,canva,adobe_express,grammarly,gamma}.md` (A fact sheet, B history, C business model in 2022 with evidence labels, D AI moves, G gaps).
- Course framework notes: `lavoro/note_slide_corso.md` (entrepreneurial formula, cost structure, pricing logics, buying centre).
- Registers: `lavoro/bibliografia/academic_register.csv`, `grey_register.csv`; `lavoro/literature_review/_verification/master_register.csv` (column `cite_status`: ok / read_before_citing / check_first); stream reviews `lavoro/literature_review/{BM,CR,PR,PL,ST,EN,SP,AG}/*_review.md`.
- Chapter 3 draft (already written, do not repeat it at length): `lavoro/literature_review/chapter3/ch3_full.md`.
- Mattia's style skill: `/tmp/claude-0/-home-user-Private/9c543320-0eeb-5593-9662-185026d07e5d/scratchpad/humanize/` (SKILL.md, references/voice-samples.md, references/ai-tells.md, scripts/check_ai_tells.py).
- Outputs: workers write to `lavoro/capitoli/work/`, managers write reviews to `lavoro/capitoli/reviews/` and drafts to `lavoro/capitoli/drafts/`.

## Evidence rules (non-negotiable)
1. Never invent a fact, number, date, quote, page number, DOI or reference. If you cannot verify something, write `UNVERIFIED` next to it and say why.
2. Every factual claim carries a source and a label:
   - `[V-open: URL, accessed YYYY-MM-DD]` you opened the page or document and read the claim there;
   - `[V-meta: Crossref/OpenAlex URL, accessed date]` you verified bibliographic metadata only (not the content);
   - `[V-snippet: URL]` seen only in a search snippet or secondary source;
   - `[REG: id]` taken from a register or case file row that already carries a V-open label (give the row or source id);
   - `[M]` from memory, not verified (avoid; must be flagged).
3. Exact quotes: only if you read them yourself in the source, with page or URL. Put them in double quotes.
4. Academic references: verify DOIs on `https://api.crossref.org/works/<DOI>` (or OpenAlex). Use APA 7. Cite only sources in the registers or newly verified ones (mark them NEW). Do not cite `check_first` sources. For `read_before_citing` sources cite only the general argument, not specific findings.
5. Company figures: prefer primary sources (SEC filings, annual reports, official press releases, official pricing and help pages). Third-party figures must say who reported them.
6. Time point: Chapter 2 describes the business models in **mid-2022 (t0, before ChatGPT, released 30 Nov 2022)**. Facts from later years can be used only if they describe 2022 (for example Figma's 2025 S-1 reporting 2022 revenue), and you must say when they were published.

## Network notes
- Wayback snapshots (`web.archive.org/web/...`) time out from this container. The availability API `https://archive.org/wayback/available?url=...&timestamp=20220601` works: use it to record that a 2022 snapshot exists and give its URL for the student to open manually.
- SEC EDGAR works with curl and the User-Agent `thesis-research-bot (research@example.org)`. Never put any personal name or email in requests.
- G2 and gartner.com refuse automated requests; Capterra (a Gartner company) and Wikipedia work.
- Crossref and OpenAlex APIs work.

## Writing rules (for anyone drafting prose)
- Follow the humanize SKILL.md: point first, concrete, plain words, uneven sentences (mean under about 18 words), connectors So/Also/But, digits for numbers, flat verdicts, repeat nouns.
- Never use the em dash character (—) or en dash as a connector. No markdown bold in running prose. No "not just/not only... but also", no "rather than" constructions, no participial tails, no AI vocabulary list words (crucial, pivotal, landscape, leverage, robust, highlight, underscore, foster, enhance, navigate, seamless, comprehensive, delve...).
- No deliberate errors of any kind. The student will do a manual pass.
- Academic register, APA 7 author-date citations: (Mell & Grance, 2011); (Foss & Saebi, 2017, p. 201); (Figma, 2025). Organizations as authors: (Adobe, 2022).
- Checker: `python3 -I /tmp/claude-0/-home-user-Private/9c543320-0eeb-5593-9662-185026d07e5d/scratchpad/humanize/scripts/check_ai_tells.py FILE`.
