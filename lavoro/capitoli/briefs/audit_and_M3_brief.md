# Brief for the audit workers (H9 Chapter 1, H10 Chapter 2, Haiku)

Read `lavoro/capitoli/CONVENTIONS.md` first. You audit one draft: H9 `lavoro/capitoli/drafts/ch1.md`, H10 `lavoro/capitoli/drafts/ch2.md`. Do not edit the draft.

Checks:
1. Every in-text citation has an entry in the chapter's reference list, and every reference is cited at least once (list orphans both ways).
2. Every DOI resolves on `https://api.crossref.org/works/<DOI>` and the metadata match (authors, year, title, journal, volume, pages). Report each mismatch with the correct value.
3. Every number, date, price and quote in the text: find its source (the cited document, the worker files in `lavoro/capitoli/work/`, or the case files in `lavoro/casi/`). Open the URL when it is a web page or filing and confirm the value. Status: OK / MISMATCH (give the correct value and source) / UNVERIFIED (could not confirm).
4. Quotes must be verbatim. Report any difference.
5. Anything that describes a year other than the one the text says (for Chapter 2: mid-2022).

Output: H9 `lavoro/capitoli/work/H9_audit_ch1.md`, H10 `lavoro/capitoli/work/H10_audit_ch2.md`: a header with totals (claims checked, OK, MISMATCH, UNVERIFIED), then a table: # | section | claim (short) | citation | check done | status | fix. Never use the em dash character. Reply with the totals and the list of MISMATCH rows.

# Brief for M3 (Sonnet): citation and style QA, manager of H9 and H10

Read `lavoro/capitoli/CONVENTIONS.md`, the humanize skill (`SKILL.md`, `references/voice-samples.md`, `references/ai-tells.md` in `/tmp/claude-0/-home-user-Private/9c543320-0eeb-5593-9662-185026d07e5d/scratchpad/humanize/`), the two drafts, the reviews `lavoro/capitoli/reviews/M1_review.md` and `M2_review.md`, and the audits `lavoro/capitoli/work/H9_audit_ch1.md` and `H10_audit_ch2.md`.

Tasks (edit `drafts/ch1.md` and `drafts/ch2.md` in place, log every change in `lavoro/capitoli/reviews/M3_qa.md`):
1. Check the audits: re-verify every MISMATCH yourself before fixing it (auditors can be wrong too). Fix the text and references. Remove or flag (in Notes for Mattia) any claim that stays UNVERIFIED.
2. Consistency: same terms across both chapters and with `lavoro/documento_impostazione/content_v4.md` and `lavoro/literature_review/chapter3/ch3_full.md` (the population label, the criteria names, who/what/how/economics, t0 mid-2022, the 4 cases and Gamma, the 7 strategies named as in the setup document). Same figures for the same facts. Cross-references between chapters ("see Section 3.4") must point to sections that exist.
3. APA 7: author-date format in text, reference list format, alphabetical order, DOIs as https://doi.org/..., access dates for web pages, organization authors.
4. Style pass with the humanize skill: run the checker on both files, fix real tells (em dashes, bold in prose, AI words, triplets, negative parallelism, participial tails, monotone sentence lengths, summary endings). Keep every fact; add none; do not change citations or quotes. Make the prose about 10% tighter where it is wordy. No deliberate errors.
5. Report in `M3_qa.md`: the changes, the checker numbers before and after for each chapter, and a final list of open issues for Mattia.

Reply with: the checker numbers before/after, the count of fixes by type, and the open issues.

## CEO notes for M3 (20 Dec)
- Wikipedia: a thesis should not lean on it. Where a Wikipedia citation supports a fact that a primary source in the worker files also supports, cite the primary source. Where Wikipedia is the only source, keep the fact only if it is minor background (e.g. a launch date already bounded by company statements), keep "Wikipedia contributors" as author per APA 7, and list it in Notes for Mattia as "replace with a primary source".
- First person: "I" is acceptable sparingly (a computation, a choice of method). Keep it rare and consistent across both chapters.
- Chapter 2 is slightly above its target (checker count 6,578 words of prose). Trim to about 6,300 while tightening.
- Chapter 3 cross-references: they must point to sections that exist in `lavoro/literature_review/chapter3/ch3_full.md` and say what that section says.
- Write `lavoro/capitoli/reviews/differences_from_setup_document.md`: one short list, merged from M1 and M2 reviews, of statements in the setup document sent to the supervisor that the verified evidence corrects or does not support (with the corrected statement and source). Mattia needs this before the next call with the supervisor.
- Chapter 1, section 1.1 opens with a Wikipedia definition of productivity software. Do not open a thesis chapter on Wikipedia. Remove that quote; keep the point that the registers and the search found no scholarly definition. Any claim about where the label comes from (office software) stays only if a verified source in H1 supports it; otherwise drop it.
- Chapter 1, 1.5: C2 is read on today's homepages. Make sure the text says so plainly and explains why it is still useful (it tests how vendors position the product now; a 2022 reading needs the snapshots, listed in Notes for Mattia).
- Audit notes: Coda (2012) is in the registers (academic_register FR07, master BM085); the auditor's surname search missed it. Gu et al. (2018), Pauwels & Weiss (2008) and Shi et al. (2019) are NEW sources verified by H8 (see `work/H8_ch2_sources.md`): fine to cite. Bartlett (2016) is unverified: cite product-led growth as a practitioner term without an unverifiable reference, or keep it only with a verified URL.
- H9 suggests keeping the Wikipedia usage note in 1.1. The CEO decision stands: remove it from the opening (it may stay, if needed, as a footnote-style mention in 1.3, flagged in Notes for Mattia).
- The ChatGPT release date (30 Nov 2022) needs a source: OpenAI's "Introducing ChatGPT" post of 30 Nov 2022 (try https://openai.com/index/chatgpt/; if unreachable, cite it with the URL and flag it as to be checked).
- Wikipedia pages used in the Chapter 1 appendix: give them APA entries or replace them with primary sources.
