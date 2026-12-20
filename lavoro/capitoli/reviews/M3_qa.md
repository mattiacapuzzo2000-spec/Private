# M3 citation and style QA (Chapters 1 and 2)

Date: 20 December 2026. Manager: M3. Inputs: `drafts/ch1.md`, `drafts/ch2.md`, audits H9 and H10, reviews M1 and M2, `CONVENTIONS.md`, the CEO notes, `content_v4.md`, `ch3_full.md`. Both drafts were edited in place. The pre-edit versions were copied to the scratchpad only.

## 1. Checker numbers, before and after

The checker was run on the prose only: the text between the title and the Appendix (Ch1) or References (Ch2), without headings, table rows, the quoted definition and table captions. Command: `python3 -I check_ai_tells.py`.

| Measure (prose only) | Ch1 before | Ch1 after | Ch2 before | Ch2 after |
|---|---|---|---|---|
| Words (checker count) | 3,615 | 3,481 | 6,578 | 6,322 |
| Change | | -3.7% | | -3.9% |
| AI vocabulary hits | 0 | 0 | 0 | 0 |
| Em dash or en dash (whole file) | 0 | 0 | 0 | 0 |
| Bold in prose (whole file) | 0 | 0 | 0 | 0 |
| "Rather than", "not only/just", participial tails | 0 | 0 | 0 | 0 |
| Sentences | 270 | 248 | 465 | 420 |
| Mean sentence length (words) | 13.1 | 13.7 | 13.8 | 14.7 |
| Longest sentence | 43 | 43 | 48 | 49 |
| Spread (CV) | 0.58 | 0.58 | 0.58 | 0.58 |
| "List of three" flags | 14 | 14 | 20 | 21 |
| First person ("I", "my") | 17 | 3 | 27 | 5 |

Notes on the numbers.
- The list-of-three flags were each read. They are quotations (store, sync, sign, and share; first-time creators, communicators and creative professionals), plan or product names (Professional, Organization and Enterprise; Photoshop, Illustrator and Lightroom) and true lists of named things. None is a rhythm triplet. The one new flag in Ch2 is the 10-K quotation.
- Whole-file runs (with tables, appendix, references and notes) still show 1 AI-vocabulary hit per chapter: "empowers" inside a Google Workspace quotation in the Ch1 appendix, and "empower" inside the title of a Grammarly blog post in the Ch2 reference list. Both are quotations and stay.
- Ch2 prose is 6,322 words against the CEO target of about 6,300. Ch1 was already tight (mean 13 words a sentence), so the cut is 3.7% net. After adding the C2 paragraph and the new source mentions, the pre-existing text is about 8% shorter. I did not cut facts to reach 10%.
- First person: "I" is now kept for a computation (Ch2: "by my computation", 2 times), a reading of a source (Ch1 1.2, Ch2 2.4 and 2.6, "my reading", "my analysis") and a method or verdict choice (Ch1 1.5 "I fetched each page", Ch1 1.5 "I keep IN for the rule's sake"). Everything else ("I could not verify", "I found", "I did not check") became an impersonal sentence.

## 2. Fixes by type

| Type | Count | Where |
|---|---|---|
| Factual or source error corrected | 9 | See section 3 |
| Claim removed because unsupported | 8 | Section 4 |
| Claim hedged or re-attributed (kept, flagged) | 7 | Section 4 |
| Wikipedia use reduced or replaced | 10 | Section 5 |
| New verified source added | 3 | OpenAI (2022), Automattic (n.d.), Lytvyn (2021) |
| APA 7 in-text or reference-list fixes | 23 | Section 6 |
| Cross-reference checks (all pointed to existing sections) | 12 | Section 7 |
| Style: first person removed or reduced | 33 | Section 1 |
| Style: paragraphs tightened (prose rewritten shorter) | 58 | Both chapters |
| Style: numbers as digits ("four" to "4"), jargon "(T1)", "(T2)" dropped, "meaning" tail | 6 | Ch1 Table 1.2, Ch2 intro |

## 3. The audits: each MISMATCH re-verified

I re-checked every MISMATCH myself on 20 December 2026 (SEC filings, the Wayback availability API, Wikipedia, the AFR, Grammarly and OpenAI pages). Six were right, four were wrong or partly wrong.

| Audit row | Auditor said | My check | Action |
|---|---|---|---|
| H9 16 (1.3) | Section 3.8.1 does not name Forrester | Confirmed. `ch3_full.md` 3.8.1 names IDC and Gartner only | Text now says "what secondary sources say about Gartner and IDC" |
| H9 37 (Table 1.3, A12) | "2022 pricing page only from January" is wrong | Confirmed with the Wayback API: `/pricing` has 2023-06-09, `/premium` has 2022-01-16 | Cell now reads "2022 plans page (/premium) only, from January" |
| H9 49 (1.5) | "(Squarespace, n.d.)" does not match the reference | Confirmed (reference author is "Squarespace, Inc.") | In-text now "Squarespace, Inc., n.d." |
| H9 77 (1.6) | "Gamma is the only one of the five" refers to a group without Gamma | The five were the sample (4 cases plus Gamma), so the auditor misread it, but the sentence was ambiguous | Reworded: "Of those 5, Gamma is the only one that cannot be asked..." |
| H9 94 (App. B1) | Wikipedia gives a launch date, not a founding date | Wrong. The PicMonkey article says "Founded 2012 in Seattle" in the infobox and "founded in April 2012" in the text; the infobox launch date is 1 March 2012 | Kept "Founded 2012" and added the two dates |
| H9 115 (refs) | Wikipedia pages in the appendix have no entries | Confirmed | Three APA entries added (PicMonkey, Productivity software, Squarespace). Automattic and Wix now cite a primary source |
| H10 42 (2.3) | "USD 10 billion for the Series E in June 2021" | Confirmed. Wikipedia: "$10 billion by the end of May 2021"; Series E of USD 200 million in June 2021 | Two separate statements now |
| H10 72 (2.4) | "across its funds" is not in the AFR article | Wrong. The article says "adopting a 'strengthened' valuation methodology across all its venture funds" | Text now quotes "strengthened" and says "across all its funds" |
| H10 99 (2.5) | Adobe 10-K quote is shortened | Confirmed in the 10-K: "directed towards first-time creators, communicators and creative professionals" | Quote and Table row corrected; "mainly people who are new to creating" |
| H10 142 (2.6) | Grammarly "was about to release" a desktop app | Confirmed. The funding post says the apps for Windows and Mac "launched this week" | Text says the company "had just launched desktop apps for Windows and Mac" |
| H10 172 (refs) | Page title of the SDK post differs | Wrong. The page title is "After Successful Beta Release, Grammarly for Developers' Text Editor SDK Is Now Generally Available" | Kept (set in sentence case per APA) |

H10 rows that were UNVERIFIED and that I could resolve:
- Row 81 (Canva "original pricing... four years"): the quote is in `casi/canva.md` (line 74, TechCrunch 3 Sep 2024). Kept, with the case file as the trace.
- Row 129 (Grammarly for Developers, September 2021): the launch post (opened) shows "Updated on September 13, 2021" and "closed beta starting today". New reference Lytvyn (2021).
- Row 138 (2.9 million users, 8 billion words): both figures are on the SDK post. Kept.
- Row 152 (Figma users invited collaborators): the 424B4 says "Users started inviting their collaborators to join them in Figma". Kept.
- Row 90 (Capital Brief date): 22 September 2025 confirmed; the byline is Bronwen Clune, so the entry is now Clune (2025) per APA.
- Rows 130 and 132 (SDK GA date, USD 13 billion): supported by the press-release list (M2). Kept and flagged in Notes.
- H9 row 23 (ChatGPT date): OpenAI's "Introducing ChatGPT" post is reachable and dated 30 November 2022. Cited in Ch1 1.4 and Ch2 intro.

## 4. UNVERIFIED claims

Removed from the text:
1. Ch1 1.1/1.3: Wikipedia definition quote and "the label comes from the office suite" (no verified source in H1 other than Wikipedia).
2. Ch1 App. B4: "the company traces its start to 2003" (no source).
3. Ch2 2.2: Bartlett (2016) attribution of "product-led growth" (title and date unverified). Reference deleted.
4. Ch2 2.4: Canva 2017 profitability with 294,000 paying customers (Wikipedia only; the company's own "nine years" statement covers profitability).
5. Ch2 2.4: Wikipedia quote "without professional design training or experience". Replaced by Canva's own mission wording.
6. Ch2 2.6: "over 50,000 teams" (search snippet, never opened).
7. Ch2 2.6: a chief revenue officer in 2021 (only a sidebar link on the funding page).
8. Ch2 2.6: "Engineering was in Kyiv" (the post lists an office, not engineering).

Kept and hedged or flagged in Notes for Mattia (still UNVERIFIED here):
- Ch1: Canva (2025) connector release (Business Wire "Access Denied"); Gamma "no documented pre-AI business model" (now worded as "not documented in this thesis", snapshot unread); Adobe Express revenue not reported separately (rests on the FY2022 10-K read for Ch2); several appendix dates (Dropbox, Zoom, Atlassian filings; founding years of Movavi, Visme, Aha!, Linguix).
- Ch2: Parolini (2021), Normann (1977), Teece (2010) abstract, Coda 1984 origin; the Adobe investor deck figures (plugins, 850 employees; the auditor got 403); three TechCrunch articles on Canva and two on Adobe Express (403); Canva release dates; 2022 prices (not in the text); the absence of generative AI in 2022 sources.

## 5. Wikipedia (CEO rule)

- Ch1 1.1 no longer opens on Wikipedia. The point that the registers and the search found no scholarly definition stays.
- Ch1 1.3 keeps one short usage note (Wikipedia contributors, 2026b): the definition runs from documents and databases to digital painting and music. The CEO allowed this in 1.3. It is flagged in Notes for replacement.
- Ch1 appendix: Automattic (founding 2005, company About page) and the Wix 20-F ("founded in late 2006") replace two Wikipedia entries. PicMonkey and Squarespace keep Wikipedia (minor background, Shutterstock release 403) with APA entries and a Notes item.
- Ch2: Wikipedia is the only source for the Figma preview and release dates (bounded by two company statements), the Series E valuation, Canva's founding date conflict, acquisitions, Canva for Education, Magic Write date, Grammarly's freemium year and the free-version limits. All are minor background, all keep "Wikipedia contributors" as author, and all are listed in Notes as "replace with a primary source". Where a primary source existed, it was used (Canva's boilerplate for the mission).

## 6. APA 7

- Reference lists use `= ` lines, alphabetical, author-date, DOIs as https://doi.org/..., sentence-case titles, italic titles.
- "(accessed 2026-12-20)" removed from static documents (filings, press releases, articles). "Retrieved December 20, 2026, from URL" kept for pages that change (homepages, help and support pages, Wikipedia, Sacra, Grammarly n.d.).
- Worker annotations removed from entries ("read by worker H6", "read in the case file", "title taken from the URL", "read in the first run"). They are in the Notes.
- Organization authors unified: "Adobe" in both chapters (was "Adobe Inc." in Ch1), "Squarespace, Inc." and "Wix.com Ltd." with matching in-text forms.
- Capital Brief (2025) became Clune (2025). Placed alphabetically between Cattell and Coda.
- Added: OpenAI (2022); Automattic (n.d.); Lytvyn (2021); Wikipedia contributors (2026a to c) in Ch1. Removed: Bartlett (2016).
- Orphan check, both directions, run by script and by hand: every in-text citation has an entry and every entry is cited (Ch1: 32 entries; Ch2: 46 entries). The one-line parser flags (Cusumano et al., Gu et al. and others) were false alarms from "et al." and "and" forms.
- Ch1 Table 1.2: "(T1)" and "(T2)" removed (jargon from the protocol file).

## 7. Consistency checks

Cross-references, checked against the headings of `ch3_full.md`:
- Ch1: 3.7.1 (Information goods and the premise AI weakens) ok; 3.8.1 (Definitions and taxonomies; creativity-support tradition and competition authorities) ok, and the Gartner and IDC wording now matches it; Chapter 3 for systems of record (3.3) ok; Chapter 4 (methodology and case choice), Chapter 6 (comparison with Gamma as benchmark) ok against the setup document.
- Ch2: 3.4.1 (business model and entrepreneurial formula) ok; 3.4.4 (no peer-reviewed source on product-led growth) ok; 3.7.1 ok; 3.7.3 (freemium assumes zero marginal cost) ok; "Section 3.5" for the premise that building a tool gets cheaper changed to 3.5.2 (the section that says it); Chapter 5 (strategies, includes cost-driven pricing) ok.
- Terms: "creation-oriented productivity SaaS" and "creation SaaS" match Chapter 3 (3.0) and the setup document; the 5 criteria are C1 to C5 and named the same in the text, the table and the appendix; who, what, how, economics in the same order as the setup document; t0 is mid-2022 in both chapters; "4 cases" plus Gamma as benchmark; Adobe Express studied as an embedded case.
- Figures: the same figure is used for the same fact in both chapters (Adobe Express USD 9.99 a month; 30 November 2022 for ChatGPT, now with the same source; Gamma launched 2022).
- The 7 strategies are not named in Chapters 1 or 2. Nothing to align. Chapter 3 Table 3.0 names them S1 to S7 (In-product agent, Access for external agents, Hosting third-party agents, Context as asset, Hybrid monetisation, Scope expansion, AI-native acquisitions) and the setup document uses a different wording (Own agent, Used by external agents, Hosting other firms' agents, Proprietary context for agents, Cost-driven pricing, Expanding scope, Buying AI-native companies). That is for the CEO, not for these chapters.

## 8. Open issues for Mattia

1. C2 is read on today's homepages. The text says so (1.5, Table 1.2) and says why it is still useful. A 2022 reading needs the Wayback snapshots, listed in Notes. Nobody has read any snapshot.
2. Wix and Squarespace are IN by the rule. Decide whether to keep the rule. Whether a Wix site can move to another host was not checked.
3. Wikipedia remains for minor background in both chapters (list in each Notes section). Replace or delete before submission.
4. Teece (2010) and Parolini (2021): the description of the formula rests on the course notes and the register. Add page numbers from the books.
5. Chapter 3 (3.8.2) says "five cases" (4 incumbents plus Gamma), while Chapters 1 and 2 say "4 cases" and "benchmark". Align the wording in Chapter 3.
6. TechCrunch, the Adobe investor deck, Business Wire originals and the Canva (2025) release could not be opened by the auditors. Their facts are marked in Notes.
7. Canva 2022 revenue (USD 936 or 962 million, currency assumed) needs the ASIC filing.
8. No 2022 price is in Chapter 2 except Figma Enterprise and FigJam, and Adobe Express at launch. The snapshots listed in the Notes are the way to fill the gap.
9. Grammarly: the Business launch year, the Education plan in 2022 and the 2022 headcount are not verified. The dates of the 30,000 teams are now bounded by the September 2021 post.
10. The setup document statements that the evidence does not support are in `reviews/differences_from_setup_document.md`. Read it before the next call with the supervisor.
