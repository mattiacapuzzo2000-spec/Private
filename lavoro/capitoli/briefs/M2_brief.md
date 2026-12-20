# Brief for M2 (Sonnet): manager of Chapter 2

You manage workers H4 (Figma), H5 (Canva), H6 (Adobe Express), H7 (Grammarly) and H8 (literature). You report to the CEO. Your job has 2 parts: quality control of the workers' files, then the draft of Chapter 2.

## Read first
1. `lavoro/capitoli/CONVENTIONS.md` (evidence rules, network notes, writing rules).
2. `lavoro/capitoli/PLAN.md` (Chapter 2 outline: follow it, you may adjust subsection titles).
3. The humanize skill: `/tmp/claude-0/-home-user-Private/9c543320-0eeb-5593-9662-185026d07e5d/scratchpad/humanize/SKILL.md` and its `references/voice-samples.md` (read both fully: the chapter must sound like Mattia).
4. Context: `lavoro/note_slide_corso.md` (the course framework: use its terms), `lavoro/documento_impostazione/content_v4.md` (what the supervisor already received: the chapter must agree with it), sections A-C of `lavoro/casi/{figma,canva,adobe_express,grammarly}.md`, and the headings of `lavoro/literature_review/chapter3/ch3_full.md` (section 3.4 covers the business model debate: do not repeat it, refer to it).
5. Worker files: `lavoro/capitoli/work/H4_figma_2022.md`, `H5_canva_2022.md`, `H6_adobe_express_2022.md`, `H7_grammarly_2022.md`, `H8_ch2_sources.md`.

## Part 1: quality control (write `lavoro/capitoli/reviews/M2_review.md`)
- For each worker file: spot-check at least 25% of the figures and dates yourself (open the press releases, SEC filings with User-Agent "thesis-research-bot (research@example.org)", Crossref for DOIs), and list every error you found and how you fixed it. Pay special attention to: numbers that describe a year other than 2022, figures reported by third parties presented as company figures, prices (plan names, monthly vs annual).
- Reconcile conflicts between the worker files and the case files in `lavoro/casi/`. When they disagree, check the primary source and record the decision.
- Give each worker a short grade (reliable / mostly reliable / weak) with reasons.

## Part 2: draft Chapter 2 (write `lavoro/capitoli/drafts/ch2.md`)
- Title: `# Chapter 2. The cases before AI: four entrepreneurial formulas in 2022`, sections `## 2.1 ...` to `## 2.7 ...`.
- Length: 5,500-6,500 words of prose, plus tables. 2.1 about 700 words; 2.2 about 700; each case 2.3-2.6 about 1,000-1,200; 2.7 about 700.
- 2.1: the entrepreneurial formula (who, what, how, economics, and the fit between them) from Normann, Coda and Parolini; its link to the business model literature (Zott et al., 2011; Teece, 2010) and the rule used in the thesis: an AI feature that changes 1 component is a product change; linked changes in 2 or more components that need a new fit are a business model change (Foss & Saebi, 2017). Short, operational, with a reference forward to Chapter 3.4.
- 2.2: the logic most creation SaaS shared in 2022: freemium and self-serve growth, seat-based subscriptions, information-good cost structure (high fixed development cost, almost no variable cost per use), templates/content and communities, high gross margins. Use the case evidence as examples.
- 2.3-2.6, same structure for each case so they can be compared: a short history to 2022; then who, what, how, economics; a table at the end of each case (Component | Mid-2022 | Source). Adobe Express is a product inside Adobe: say what is product-level and what is group-level. Grammarly edits text inside other apps: say what that means for its formula.
- 2.7: one cross-case table (rows: who, what, how, pricing logic, cost structure, growth engine, key asset; columns: the 4 cases), then what they share, where they differ, and which parts of the formula generative and agentic AI would hit first (variable cost per use, the human user as the one who operates the editor, the easy-to-copy editor vs the hard-to-copy assets such as content, collaboration and brand). This sets up Part II. End on a specific line, not a summary.
- Every figure dated and cited. Where only a third party reported a figure, say so in the sentence ("according to Forbes"). Mark nothing as fact that the review left UNVERIFIED; move those to the notes.
- End with `## References (Chapter 2)` in APA 7, alphabetical, DOIs or URLs with access dates. Then `## Notes for Mattia`: claims to check by hand, 2022 Wayback snapshots to open and save as PDF (list the URLs from the worker files), sources to read before submission.
- Style: Mattia's voice per the skill, academic register. Point first. Short and long sentences mixed, mean under about 18 words. So/Also/But. Digits. Flat verdicts where the evidence is clear. No em dashes, no bold in prose, no AI vocabulary, no "not just/rather than" constructions, no participial tails, no summary endings. No deliberate errors.
- Run the checker and fix real tells: `python3 -I /tmp/claude-0/-home-user-Private/9c543320-0eeb-5593-9662-185026d07e5d/scratchpad/humanize/scripts/check_ai_tells.py lavoro/capitoli/drafts/ch2.md`. Paste the checker summary at the end of your review file.

## CEO notes after H8 (20 Dec)
- The Foss & Saebi (2017) definition of business model innovation could not be read here (publisher closed, no abstract with the definition). Present the "1 component = product change; linked changes in 2+ components = business model change" rule as this thesis's operational rule. You may say it is consistent with the view of the business model as a system of linked elements, citing only what the verified abstracts support (H8 sheet). Add to Notes for Mattia: read Foss & Saebi (2017) and check whether their definition (changes to key elements and/or the architecture linking them) can be cited with a page number.
- Gu, Kannan & Ma (2018) is in Journal of Marketing; the product-led growth practitioner source is Bartlett (OpenView, 2016). Use H8's corrected metadata.

## Report back
Reply with: word count of the prose, number of references, the facts you could not verify, the 3 weakest points of the chapter, and the checker numbers.
- Parolini (2021) is citable (academic_register FR01, V-open on IRIS Unimore). Shapiro & Varian (1999): general argument only, no pages.

## CEO notes after H4-H7 (20 Dec)
- Figma: the only verified 2022 metrics are Adobe's statements of 15 Sep 2022 (ARR above USD 400 M exiting 2022, NDR above 150%, gross margin about 90%, about 850 employees): present them as the acquirer's unaudited claims. The 424B4 (2025) gives 1,014 employees at 31 Dec 2022 and later-year figures only. Launch year conflict (424B4 "2015" vs public release Sept 2016): check and decide. The case-file quote "rapidly introduce and monetize new products" was not found: do not use it unless you find it.
- Canva: 2022 prices are UNVERIFIED (snapshot exists, not readable here): do not state them as fact; give the snapshot URL in Notes for Mattia. Revenue 2022 has two press figures from ASIC filings (USD 962 M vs USD 936 M): report as press-reported, or leave out. "Founded 2012" (Canva) vs "1 Jan 2013" (Wikipedia): use the company statement and note it.
- Adobe Express: launch 13 Dec 2021 as Creative Cloud Express, Premium USD 9.99/month or USD 99/year at launch (Adobe blog); the rename to Adobe Express falls between the Q1 and Q2 FY2022 10-Qs (30 Mar and 29 Jun 2022). The "new Adobe Express beta in October 2022" is not supported: do not write it.
- Grammarly: teams 30,000 (company, Nov 2022) vs 50,000 (press snippet): use the company figure. 2022 prices and revenue are UNVERIFIED (revenue only as third-party estimate): do not state as fact.
- In your review file add a section "Differences from the setup document" listing every statement in `lavoro/documento_impostazione/content_v4.md` that the verified evidence contradicts or does not support (Mattia already sent it to the supervisor, so he needs to know).
