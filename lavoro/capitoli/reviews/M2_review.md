# M2 review of workers H4 to H8 (Chapter 2)

Reviewer: M2. Date: 20 December 2026. I opened the primary sources myself with the User-Agent "thesis-research-bot (research@example.org)" and the Crossref and OpenAlex APIs. Pages from techcrunch.com returned 403, web.archive.org does not resolve, and the OpenView pages return only a page shell. Those items could not be rechecked.

## 1. Summary

| Worker | Task | Items I checked myself | Errors found | Grade |
|---|---|---|---|---|
| H4 | Figma | about 34 of about 60 | 1 wrong claim of absence (a quote that exists), 1 unresolved conflict (launch year, now decided) | reliable |
| H5 | Canva | about 28 of about 70 | 2 labelling errors, 1 over-read, weak sources flagged correctly | mostly reliable |
| H6 | Adobe Express | about 40 of about 65 | 1 title error (launch post), no numeric errors | reliable |
| H7 | Grammarly | about 27 of about 55 | 2 date misreadings that matter | mostly reliable |
| H8 | Literature | 16 of about 25 usable items | 0 bibliographic errors, 1 gap (Teece abstract not read) | reliable |

All five files separate verified from unverified items honestly. None invented a figure I could find. The weak points are dates read from page text instead of page metadata (H7), labels (H5), and one wrong "not found" (H4).

## 2. Worker by worker

### H4 Figma (reliable)

Checked against the originals, all correct:
- Adobe press release of 15 Sep 2022: USD 200 M net new ARR, above USD 400 M ARR exiting 2022, NDR above 150%, gross margin about 90%, positive operating cash flow, about USD 20 B (half cash, half stock), about 6 M RSUs, "millions of designers and developers and a loyal student following", "pioneered product design on the web", the independence clause.
- Adobe investor deck (PDF text): about 850 employees, "over 2,000 publicly available plugins", gross margin about 90%.
- Figma blog of 1 Feb 2022 (page metadata confirms the date): Enterprise USD 75 and FigJam Enterprise USD 5 per editor per month, FigJam from USD 3 per editor, "launched FigJam into beta last April", Cisco, Dell and Grammarly as design partners, viewer role needing admin approval to claim a paid seat.
- 424B4: incorporation October 2012, "launched Figma Design in 2015", charging began 2017, first sales rep 2018, Enterprise plan 2022, offices in Paris, Berlin and Tokyo in 2022, community monetization "in 2022", 1,014 employees at 31 Dec 2022, revenue 504,874 and 749,011 thousand, cost of revenue 44,500 and 87,514, gross profit 460,374 and 661,497 (so 91.2% and 88.3%), NDR 122% and 134%, 32% of 2023 revenue from the opening deferred balance, 70% of revenue from Organization and Enterprise (FY2024 and Q1 2025), total liquidation preference 330,251 thousand, two-thirds non-designers, Series C secondary at USD 32.00 versus an issue price of USD 1.0978 (the inconsistency is real as printed).

Errors and fixes:
1. H4 says the phrase "rapidly introduce and monetize new products" was not found in the sources. It is in the 424B4: "The early investments we made in our browser-based platform have enabled us to rapidly introduce and monetize new products." The CEO note said not to use it unless found. I found it and used it in 2.3 (How), with the prospectus as the source. The case file (figma.md, C, HOW) is right to cite S1 for it.
2. Launch year. H4 left the conflict open. I decided as follows. The 424B4 says Figma Design was launched in 2015. Figma's own blog of 10 Dec 2024 (opened by me) says "when we first launched Figma in 2016". Wikipedia (citing the Dec 2015 press and Figma's release note "Figma 1.0.0") gives an invite-only preview on 3 Dec 2015 and the first public release on 27 Sep 2016. I could not open the release note text. Decision: the text says "preview in 2015, public release in 2016" and states that the two company documents differ. This agrees with the case file (2016) and corrects the setup document only in nuance (see section 5).

Gaps that remain (all in the chapter notes): 2022 prices of Professional and Organization; FY2022 revenue, NDR, paid customers and MAU; AI absence in 2022 (not checked in release notes); community monetization date (2022 per prospectus, January 2023 per a forum thread). Funding rounds, dates and the Series E valuation rest on Wikipedia only.

### H5 Canva (mostly reliable)

Checked against the originals, all correct: Business Wire release of 13 Sep 2022 (copy on Korea Newswire): "more than 85 million global users", "more than 180 designs every second", "more than 4 million paying customers ... Canva for Teams", "more than tripled in the last twelve months", the six named customers, 35+ print products, "100 million+ library of design assets". Release of 12 Oct 2022: more than 100 million people in 190 countries every month, 15 million more MAU, "Launched in 2013". Startup Daily (6 May 2026): US$962m in 2022, US$1.44bn in 2023, the free cash flow quote. Capital Brief (22 Sep 2025): USD 936 million, up 57%, loss USD 222 million, employee benefits USD 482 million, "past nine years". AFR (26 Jul 2022): Blackbird mark USD 25.6 billion, down USD 14.4 billion. Computerworld (14 Sep 2022): 4.4 million paying customers, USD 200 million at USD 40 billion, Whiteboards "launched last month". Canva release of 10 Apr 2025: "since founding in 2012", "Launched in 2013". Wikipedia raw text: "1 January 2013", Perth, the 2017 profitability and 294,000 customers, Magic Write.

Errors and fixes:
1. The key figures table in H5 labels "more than 85 million" as monthly active users. The release says "global users". Only the 12 Oct release uses "monthly active users" (100 million). The chapter says "global users" for 85 million.
2. H5 attributes the statutory loss of USD 222 million to both Capital Brief and Startup Daily. Startup Daily does not give that figure (it gives combined losses over three years and a 2024 loss). Only Capital Brief is cited for it in the chapter. Capital Brief writes "$" with no currency; the chapter says it is read as US dollars.
3. H5 section 7 says the 2022 release shows "value-based and competition-based framing" for pricing. The release says nothing about pricing. The release only says customers "replace legacy design tools". Not used.
4. The Print21 article (11 million paying users, 3,200 staff, US$1 bn recurring revenue) is correctly flagged weak by H5. It has an error of its own (Melbourne instead of Perth) and conflicts with the company's 4 million. I left all three figures out of the chapter. I recommend deleting the "11m paying users" line from `casi/canva.md` section C.
5. Release date: Business Wire ID gives 13 Sep, Korea Newswire metadata says 15 Sep, Startup Daily 14 Sep. The chapter uses 13 Sep and notes the spread.

Conflicts with the case file, decided: founding year 2012 (company, 10 Apr 2025 release) against 1 Jan 2013 (Wikipedia): the chapter gives both. Teams price: the case file's "US$119.99 per year" and H5's "US$119.99 or US$149.90" stay unverified and out of the text. The flat Teams price for up to 5 people is cited to TechCrunch 3 Sep 2024 as recorded in the case file (retrospective, could not re-open, blocked). Valuation: "$37 billion" (Startup Daily, currency not stated) is not used; the USD 25.6 billion mark (AFR) is used.

Still open: 2022 prices of Pro, Teams, Enterprise; 2022 revenue (two press figures); template and language counts; royalty scheme; creator programme date; Teams launch year (2020 only via TechCrunch 2024).

### H6 Adobe Express (reliable)

Checked against the originals, all correct: Adobe blog 13 Dec 2021 (USD 9.99 a month or USD 99 a year, Single App USD 20.99, up to 1 million free assets, 175 million Stock photos, 20,000 fonts, "Today, we are launching", the five example users, the ContentCal sentence, Quick Actions, "just a few clicks"); FY2022 10-K (revenue 17,606; Digital Media USD 12.84 billion; Creative USD 10.46 billion; Digital Media ARR USD 13.97 billion; segment table with Digital Media revenue 12,842, cost of revenue 561, gross profit 12,281, 96%; total cost of revenue 2,165; cost of subscription revenue wording; "task-based, template-first"; "product-led growth strategy"; "first-time creators and communicators"; "does not review operating expenses on a segment by segment basis"; the platform-dependence sentence); Q1 10-Q "Creative Cloud Express" and Q2 10-Q "Adobe Express" (rename window 30 Mar to 29 Jun 2022); Q4 FY2022 8-K (net new Digital Media ARR USD 1.91 billion; the 10-K's USD 1.82 billion increase is the same figure after the USD 87 million Russia reduction); MAX release of 18 Oct 2022 (43 million K-12, 22,000 fonts, 193 million assets, eight million Chegg students, up to 10 nonprofit users, AI-driven template recommendations, Wix and Meta, generative AI "soon", no beta label on Express features); Adobe blog 18 Oct 2022 (Embed SDK "in beta", Acrobat, Stock, Creative Cloud desktop).

Errors and fixes:
1. H6 calls the launch post "Introducing Adobe Express". The page title is "Creative Cloud Express, a new suite of tools that helps anyone create" (author Scott Belsky, per page metadata). "Introducing Adobe Express" is a heading inside the text. The body says Adobe Express, so it was edited after the rename. The chapter cites the true title and says the text was probably edited later.
2. The price in the case file (USD 99.99 a year) is wrong. The primary source says USD 99. Corrected in the chapter. The case file `casi/adobe_express.md` sections A and C should be fixed.
3. "New Adobe Express beta in October 2022": not supported (no beta label in the 18 Oct release; the only beta is the Embed SDK). Not written.
4. Rename bound: the case file says "by 19 Jul 2022 at the latest". The two 10-Qs bound it between 30 Mar and 29 Jun 2022. Used in the chapter.

Not re-checked by me (blocked): TechCrunch 19 May 2016 and 13 Dec 2021 (including the Ashley Still quote, which is also in the case file), TechCrunch 17 Oct 2022, the July 2022 education post, the Adobe Community thread. These are marked in the chapter references and notes.

### H7 Grammarly (mostly reliable)

Checked against the originals, all correct: About page (2009, three founders, "a grammar checker for students"); funding post (30 million people every day, 100 billion suggestions, profitable and cash-flow positive, "subscriptions, not from selling data or ads", 500,000 applications and websites, more than 250%, Zoom, Cisco, Expedia, Baillie Gifford and BlackRock); history post (30,000 teams, more than 450 team members, 1 million daily users in 2015 to 30 million in 2020, freemium shift, "wherever people were typing", tone detector 2019, offices); SDK general availability post (2.9 million unique users, 8 billion words, GA, deprecation note); press release list (USD 13B headline on 18 Nov 2021, SDK GA 29 Sep 2022, Zoom release 18 Oct 2022, tone rewrite 25 Oct 2022); the current support page (USD 30, 60, 144); the Sacra statement (ARR about USD 500 M in 2022, 43% growth, which Sacra states in passing).

Errors and fixes:
1. H7 says the funding post "shows November 11, 2021". That date belongs to an embedded tweet. Page metadata: published 17 Nov 2021, modified 4 Apr 2023. The press list says 18 Nov 2021. The chapter says "November 2021" and lists the post as 17 Nov 2021.
2. H7 treats the history post as a 9 Nov 2022 source. Page metadata: first published 1 Apr 2021, modified 9 Nov 2022 (the page says "Updated on November 9, 2022"). So "30,000 professional teams" and "more than 450 team members" may be April 2021 values. The chapter follows the CEO note (company figure 30,000, not the 50,000 snippet) and states both dates. The 450 headcount is not used.
3. H7 quotes the post line "We've received $200 million in funding over two rounds". That sentence does not fit the November 2021 round alone (more than USD 200 million). It is not used.
4. Grammarly Business launch year: the case file says 2017, unsupported (H7 is right). Not used.
5. The 50,000 teams figure (Business Wire snippets) and the headcounts of 600 and 700 (snippets) are not verified. Not used.

Still open: 2022 prices (the USD 144 is from today's page); revenue (only Sacra's estimate, which I label as an analyst estimate); Grammarly for Education in 2022; the year of the freemium shift (not given by the company; Wikipedia says by 2015).

### H8 literature (reliable)

Checked by me through Crossref and OpenAlex: Pauwels and Weiss (2008, DOI with the "014" ending, Journal of Marketing 72(3), 14-31), Holm and Günzel-Jensen (2017), Gu, Kannan and Ma (2018, Journal of Marketing 82(6), 10-27; the journal correction by H8 is right), Shi, Zhang and Srinivasan (2019, Marketing Science 38(1), 150-169), Zott, Amit and Massa (2011), Teece (2010, metadata only), Coda (2012), Foss and Saebi (2017), Siggelkow (2002). The verbatim abstract sentences quoted by H8 match for Coda, Zott et al., Foss and Saebi, Pauwels and Weiss, Holm and Günzel-Jensen, Gu et al. and Shi et al. The IRIS Unimore record of Parolini (2021) matches (ISBN 9791220083751, monograph, 2021).

Notes:
1. Crossref gives 2016 as the issue year of Foss and Saebi because that is the online date. Volume 43(1) is 2017, so the reference uses 2017.
2. OpenAlex has no abstract for Teece (2010). H8's note says the abstract was read through Semantic Scholar (per register). I could not confirm it. The chapter uses only the general argument (create, deliver, capture) and the notes ask Mattia to check it.
3. The OpenView PLG pages return only a page shell here, so the title and date of Bartlett (2016) are unverified. The reference has a flagged placeholder.
4. H8's blocking issues (Foss and Saebi definition unread, Kumar unread, Johnson et al. and Katz and Shapiro unverified) are respected: none of these four is cited.

## 3. Decisions on conflicts (worker files against case files and each other)

| Item | Conflict | Decision | Basis |
|---|---|---|---|
| Figma launch year | 424B4 2015; Figma blog Dec 2024 2016; Wikipedia preview 3 Dec 2015, release 27 Sep 2016 | "Preview 2015, public release 2016", both company statements named | 424B4 and Figma blog opened by me |
| Figma quote "rapidly introduce and monetize new products" | H4 not found; case file uses it | Exists in the 424B4; used with the prospectus as source | 424B4 text search |
| Figma employees | 850 (Adobe, Sep 2022) and 1,014 (31 Dec 2022) | Both with dates | Adobe deck; 424B4 |
| Figma 2022 metrics | Only Adobe's claims | Presented as the acquirer's unaudited claims | Adobe release |
| Figma Series C secondary USD 32.00 | Against issue price 1.0978 | Not used | 424B4 as printed |
| Canva founded | 2012 (company) against 1 Jan 2013 (Wikipedia) | Company's 2012 and the Wikipedia date, both stated | Release of 10 Apr 2025; Wikipedia |
| Canva 2022 revenue | USD 962 M (Startup Daily) against USD 936 M (Capital Brief) | Both, as press-reported figures | Both articles opened |
| Canva paying users | 4 M for Teams (company), 4.4 M (Computerworld), 11 M (Print21) | Company and Computerworld figures only; Print21 dropped | Release; Computerworld |
| Canva valuation | USD 25.6 B (AFR) against "$37 billion" (currency unknown) | USD 25.6 B, labelled as Blackbird's mark | AFR |
| Canva Teams and Pro 2022 prices | Several candidates | Not stated; snapshot URLs in the notes | None readable |
| Adobe Express Premium annual price | USD 99 (Adobe blog) against USD 99.99 (case file) | USD 99 | Adobe blog opened by me |
| Adobe Express rename | "By 19 Jul 2022" (case file) | Between 30 Mar and 29 Jun 2022 | Two 10-Qs opened by me |
| Adobe Express beta in October 2022 | Case file premise | Not written | 18 Oct 2022 release has no beta label |
| Grammarly teams | 30,000 (company) against 50,000 (snippet) | 30,000, with the page dates | History post metadata |
| Grammarly Nov 2021 round date | 11 Nov (wrong), 17 Nov, 18 Nov | "November 2021"; reference dated 17 Nov (page metadata) | Funding post metadata; press list |
| Grammarly Business launch | 2017 (case file) | No year given | No source |
| Gu et al. (2018) journal | Marketing Science (brief) | Journal of Marketing | Crossref |
| PLG source | Bush (2019) | Bartlett (OpenView, 2016), flagged | CEO note; H8 |

## 4. Facts I could not verify (not in the chapter text as fact)

- 2022 prices: Figma Professional and Organization; Canva Pro, Teams and Enterprise; Adobe Express Premium in June 2022; Grammarly Premium and Business.
- Figma: FY2022 revenue, NDR, paid customers, MAU; absence of AI features in 2022 release notes; date of community monetization; Series E valuation and funding dates (Wikipedia only); release note text of Figma 1.0.0.
- Canva: 2022 revenue (two figures); Teams launch year; royalty scheme; template and language counts; currency of Capital Brief.
- Adobe Express: Adobe's rename announcement; earnings call statements; TechCrunch pieces (blocked).
- Grammarly: 2022 revenue (Sacra estimate only); headcount; Business launch year; Education plan in 2022; Bartlett (2016) title and date; the 50,000 figure.
- Literature: the Foss and Saebi definition with a page number; Parolini (2021) content and pages; Teece (2010) abstract; Coda 1984 original.

## 5. Differences from the setup document

The setup document is `lavoro/documento_impostazione/content_v4.md`, already sent to the supervisor. These are the statements that the verified evidence contradicts or does not support. Each line says what to tell the supervisor if it comes up.

1. Figma: "launched its design tool in the browser in 2016". Partly contradicted. The 424B4 says 2015. Figma's own blog (Dec 2024) says 2016. Wikipedia gives a preview in Dec 2015 and the public release on 27 Sep 2016. Safe wording: "invite-only preview in 2015, public release in 2016".
2. Figma: "In 2022 it sold paid editor seats ... with gross margins around 90%". The "around 90%" for 2022 is only Adobe's unaudited statement of 15 Sep 2022 and should be attributed to Adobe. The first audited-style figure (GAAP income statement) is 91.2% for 2023, computed from the 424B4. The per-editor price is verified in 2022 only for Enterprise (USD 75) and FigJam (USD 5 and from USD 3). The 2022 prices of Professional and Organization are unverified.
3. Canva: "Founded in Australia in 2012". Canva's own wording says 2012. Wikipedia says 1 Jan 2013 and Perth. Not a contradiction, but a source conflict.
4. Canva: "freemium model (Pro per person, Teams at a flat price)". Not verified for 2022. The flat Teams price for up to 5 people is documented only retrospectively (TechCrunch, Sep 2024, as recorded in the case file). No 2022 price page was readable.
5. Adobe Express: "It is the challenger to Canva". Not supported by primary evidence. Adobe's FY2021 and FY2022 10-Ks do not name Canva. Only press framing was found (snippets).
6. Adobe Express: "with Premium at USD 9.99 a month since 2021". Supported at launch (13 Dec 2021, Adobe blog). The annual price is USD 99, not USD 99.99. The June 2022 price is unverified. "Renamed in 2022" is supported (30 Mar to 29 Jun 2022).
7. Grammarly: "Started in 2009 as a grammar checker that works on top of other apps". Contradicted in part. The company's About page says it began as "a grammar checker for students". The browser extension and the freemium shift came later (the company gives no year; Wikipedia says by 2015). The overlay model is a later feature of the formula, not the 2009 starting point.
8. Grammarly: "The price did not move (USD 144 a year)". Not verified for 2022. USD 144 comes from today's support page and the plans page. The 2022 snapshot could not be read.
9. Framework paragraph: "Linked changes in 2 or more components ... are a business model change (Foss & Saebi, 2017)". The abstract of Foss and Saebi supports only the point that the field lacks construct clarity. Their definition was not read. The rule is the thesis's own (the chapter says so).
10. Sections 4 and 5 on AI moves (2023 to 2026) were out of scope for this chapter and were not checked.
11. Supported without change: Figma founded 2012, Adobe's USD 20 billion offer in 2022 and the 2023 termination (the 424B4 confirms the 2023 termination), Spark as the origin of Adobe Express, Grammarly founded in 2009, Normann (1977), Coda (2012, original 1984), Parolini (2021).

## 6. Chapter draft: weakest points

1. The 2022 economics of Canva and Grammarly rest on press reports and a third-party estimate. No 2022 price is stated for any case except Figma Enterprise and Adobe Express at launch.
2. Many historical facts (Figma funding and valuation, Canva 2017 to 2022 history, Grammarly freemium date) come through Wikipedia, and three Canva statements come from TechCrunch pieces I could not reopen.
3. The statements on cost structure for Canva, Adobe Express and Grammarly are inferences from margins, filings and the course framework. No company states its cost per use for 2022.

## 7. Checker summary (prose only: tables, references, notes and headings excluded)

Command: `python3 -I check_ai_tells.py` on the prose of `lavoro/capitoli/drafts/ch2.md` (title and 2.1 to 2.7 text, without tables).

```
AI-tell check: prose (6578 words by the checker's count; 6,466 by my word count)
AI vocabulary: 0
Em dashes: 0   Bold in prose: 0
negative parallelism / "rather than" / participial tails: 0
list of three: 20 flagged, all true lists of named things (products, places, partners)
Sentence length: 465 sentences, mean 13.8 words, shortest 3, longest 48, spread (CV) 0.58
```

On the whole file (with tables and references) the checker reports 1 AI-vocabulary hit, in the title of a Grammarly blog post inside the reference list ("to empower effective communication"), and 41 markdown headings. Both are expected.
