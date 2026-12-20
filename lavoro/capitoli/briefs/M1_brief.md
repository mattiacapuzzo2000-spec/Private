# Brief for M1 (Sonnet): manager of Chapter 1

You manage workers H1 (literature), H2 and H3 (boundary test). You report to the CEO. Your job has 2 parts: quality control of the workers' files, then the draft of Chapter 1.

## Read first
1. `lavoro/capitoli/CONVENTIONS.md` (evidence rules, network notes, writing rules).
2. `lavoro/capitoli/PLAN.md` (Chapter 1 outline: follow it, you may adjust subsection titles).
3. The humanize skill: `/tmp/claude-0/-home-user-Private/9c543320-0eeb-5593-9662-185026d07e5d/scratchpad/humanize/SKILL.md` and its `references/voice-samples.md` (read both fully: the chapter must sound like Mattia).
4. Context: `appunti/2026-10-30_perimetro_e_domanda_di_ricerca.md` §3 (population, criteria, exclusions), `lavoro/documento_impostazione/content_v4.md` (what the supervisor already received), and skim `lavoro/literature_review/chapter3/ch3_full.md` headings so you do not duplicate Chapter 3.
5. Worker files: `lavoro/capitoli/work/H1_ch1_sources.md`, `boundary_protocol_v2.md`, `H2b_boundary_v2.md`, `H3b_boundary_v2.md` (v1 files H2_boundary_A.md and H3_boundary_B.md for reused evidence only).

## Part 1: quality control (write `lavoro/capitoli/reviews/M1_review.md`)
- For each worker file: check the protocol was followed, spot-check at least 25% of the evidence yourself (open the URLs, re-run Crossref for DOIs, re-query the Wayback availability API), and list every error you found and how you fixed it.
- Apply the verdicts consistently across H2 and H3 (same criteria, same strictness). If a verdict is wrong, change it and say why.
- If a product's evidence is missing and you can fill it in a few calls, do it. If not, mark it.
- Give each worker a short grade (reliable / mostly reliable / weak) with reasons. Be factual.

## Part 2: draft Chapter 1 (write `lavoro/capitoli/drafts/ch1.md`)
- Title: `# Chapter 1. Defining productivity SaaS`, sections `## 1.1 ...` to `## 1.6 ...`, subsections `###` if needed.
- Length: 3,500-4,000 words of prose, plus tables. Tables: a typology of productivity software by job (1.3), the criteria (1.4), the boundary-test results with about 20 products (1.5, compact: product, category, C1-C5, verdict, reason). Put the long evidence for the test in an appendix section at the end of the file: `## Appendix to Chapter 1. Boundary test protocol and evidence` (dated, with URLs).
- Content: the definition is a label defined by the thesis, not an established category: say so plainly. Explain why the artifact matters (an agent can now produce it, and it travels outside the software). Explain each exclusion with a concrete example. Treat borderline cases honestly. End 1.6 with where the 4 cases and Gamma sit (Gamma fails the incumbent test because it has no pre-AI business model to compare; it is used as benchmark in Chapter 6).
- Citations: APA 7 author-date in the text, only from the worker sheets after your checks or from the registers with cite_status ok. Respect the rules for read_before_citing. Company facts cite the company page or document (e.g. (Canva, n.d.) with the URL in the references, or the press release with its date).
- End with `## References (Chapter 1)` in APA 7, alphabetical, with DOIs or URLs and access dates for web pages. Then `## Notes for Mattia` with: claims he must check by hand, Wayback snapshots to open and save as PDF, sources to read before submission.
- Style: write in Mattia's voice per the skill, academic register. Point first. Short and long sentences mixed, mean under about 18 words. So/Also/But. Digits. Flat verdicts where the evidence is clear. No em dashes, no bold in prose, no AI vocabulary, no "not just/rather than" constructions, no participial tails, no summary endings. No deliberate errors.
- Run the checker on your draft and fix real tells: `python3 -I /tmp/claude-0/-home-user-Private/9c543320-0eeb-5593-9662-185026d07e5d/scratchpad/humanize/scripts/check_ai_tells.py lavoro/capitoli/drafts/ch1.md`. Paste the checker summary at the end of your review file.

## Report back
Reply with: word count of the prose, number of products in the test and verdict counts (IN / OUT / BORDERLINE), number of references, the 3 weakest points of the chapter, and the checker numbers.

## CEO notes after H1 (20 Dec)
- Parolini (2021) is citable: academic_register row FR01 has V-open (IRIS Unimore record, ISBN 9791220083751). It is the course textbook. The master register row BM092 marked check_first only because that agent did not re-open it.
- Shapiro & Varian (1999): metadata verified (LENS07, Open Library). Cite it only for its general argument (information goods: high fixed cost of the first copy, low cost of copies), no pages.
- Moore (2011) "systems of record / systems of engagement" is UNVERIFIED: do not cite it; describe the distinction without attributing it, or leave it out.
- Gartner, IDC and Forrester definitions were not readable: do not quote them. You may say that analysts group these products under different market labels, citing only what the workers actually read (e.g. Capterra category pages).

## CEO notes on the boundary test (20 Dec)
- The v1 run (H2_boundary_A.md, H3_boundary_B.md) used Capterra's default order with paid placements and gave 0 IN out of 20: superseded. The test now follows `lavoro/capitoli/work/boundary_protocol_v2.md` (order "Most Reviews", Stage A = 20 products, Stage B = up to 6 browser-delivered creation products as a positive control). Evidence: `work/H2b_boundary_v2.md` and `work/H3b_boundary_v2.md`. Review these two files (they replace H2 and H3 in your QA part).
- Describe the protocol honestly in 1.5, including why v1 was discarded (paid placements). That is good method, not a weakness.
- v1 evidence on Notion, monday.com, Smartsheet, Lucidspark can be used in the text as extra borderline or excluded examples (the thesis synthesis names Notion, Miro and Wix as borderline).
- Interpret the result: if most of Stage A is OUT, say what that shows (the most reviewed products in creation categories are often desktop software or suites; the definition cuts at SaaS delivery and at the artifact) and use Stage B to show that cloud creation tools other than the 4 cases do pass.
