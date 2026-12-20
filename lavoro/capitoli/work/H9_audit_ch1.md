# H9 audit of Chapter 1 (`lavoro/capitoli/drafts/ch1.md`, sections 1.1 to 1.6, reference list, appendix where the text relies on it)

Date of work: 2026-12-20. Auditor: H9. Manager: M3. Brief: `lavoro/capitoli/briefs/audit_and_M3_brief.md`. Conventions: `lavoro/capitoli/CONVENTIONS.md`. The draft was not edited.

Labels used in the Check column: "opened" means the page or filing was fetched and read on 2026-12-20. "Crossref" and "OpenAlex" are API metadata checks. "Worker file" means the file cited in the row was read.

## Totals

- Claims checked: 118
- OK: 89
- MISMATCH: 6
- UNVERIFIED: 23 (of which 4 are UNVERIFIED-UNREACHABLE)

MISMATCH rows: 16, 37, 49, 77, 94, 115. See the list at the end.

Scope notes: the Chapter 4 and Chapter 6 cross-references cannot be checked because those drafts are not in `lavoro/capitoli/drafts/`. The Chapter 2 draft was only checked where Chapter 1 points to it.

## Table

| # | section | claim (short) | citation | check done | status | fix |
|---|---|---|---|---|---|---|
| 1 | 1.1 | Wikipedia definition of productivity software, quoted | Wikipedia (2026) | Opened en.wikipedia.org/wiki/Productivity_software. Quote verbatim (the space before commas in the fetched text is link markup) | OK | none |
| 2 | 1.1, 1.3 | Wikipedia names "office productivity software" as another name | Wikipedia (2026) | Opened the same page. Phrase verbatim | OK | none |
| 3 | 1.2 | NIST SaaS definition quoted up to "infrastructure" | Mell & Grance (2011, p. 2) | Downloaded NIST SP 800-145 PDF. Wording verbatim. The SaaS definition sits on the page printed as 2 | OK | Source sentence continues after "infrastructure". Per APA, mark the cut with an ellipsis inside the quotation |
| 4 | 1.2, 1.4 | NIST "a program interface" | Mell & Grance (2011, p. 2) | Read in the same PDF | OK | none |
| 5 | 1.2 | Adobe 10-K: "delivered our flagship applications, including Photoshop, Illustrator and Lightroom, on desktop and mobile devices" | Adobe Inc. (2022) | Opened 10-K for FYE December 3, 2021 (SEC). Verbatim | OK | none |
| 6 | 1.2 | Adobe 10-K: "taking Creative Cloud to the web, beginning with a public beta version of Photoshop" | Adobe Inc. (2022) | Same filing. Verbatim | OK | none |
| 7 | 1.2 | Adobe 10-K filing date and fiscal year (reference list) | Adobe Inc. (2022) | Same filing: "Date: January 21, 2022" and "fiscal year ended December 3, 2021" | OK | none |
| 8 | 1.2 | An agent can open a Canva design through a connector | Canva (2025), Business Wire | Business Wire returned "Access Denied". Canva homepage returned 403 | UNVERIFIED-UNREACHABLE | Open the release in a browser and confirm the date 26 June 2025 and the connector wording |
| 9 | 1.2 | Cusumano et al. (2015) quote "substitution services, which enable customers to pay for the use of a product without buying the product itself" | Cusumano, Kahl & Suarez (2015) | Crossref abstract. Verbatim | OK | none |
| 10 | 1.2 | Cusumano (2008) describes the general move from products to services | Cusumano (2008) | Crossref metadata only. Article not read. Register says read_before_citing | UNVERIFIED | Keep as general argument only. Open the article before submission |
| 11 | 1.2 | First copy costs a lot, further copies cost little | Shapiro & Varian (1999) | Book not opened. Register row LENS07 has metadata only | UNVERIFIED | Keep as general argument. Check the book |
| 12 | 1.2 | Goldfarb & Tucker review the fall of replication costs in digital activity | Goldfarb & Tucker (2019) | OpenAlex abstract: review of "reduction in ... replication costs" | OK | none |
| 13 | 1.2 | Chapter 3 Section 3.7.1 treats the break in the economics of information goods | ch3_full.md, Section 3.7.1 | Heading "Information goods and the premise AI weakens" exists and matches | OK | none |
| 14 | 1.2 | Chapter 2 describes the pre-AI economics of the cases | ch2 draft | Chapter 2 draft exists. Not checked in depth | OK | none |
| 15 | 1.3 | Capterra files the relevant products under at least 10 categories, listed | Capterra (2026) | Opened the graphic-design category page. The 10 categories match Appendix A.2 | OK | none |
| 16 | 1.3 | "Section 3.8.1 reports what secondary sources say about them" (Gartner, IDC, Forrester) | ch3_full.md, Section 3.8.1 | Section 3.8.1 names IDC and Gartner. Forrester does not appear in the section | MISMATCH | Change to "Section 3.8.1 reports what secondary sources say about Gartner and IDC." Or add Forrester to Chapter 3 |
| 17 | 1.3 | Gartner refused automated access; Forrester glossary returned 404; IDC page not followed | Gartner; Forrester; IDC | Not re-run. Worker file H1_ch1_sources.md (lines 17, 116 to 123) records the same outcomes. Gartner refuses automated requests per CONVENTIONS | UNVERIFIED-UNREACHABLE | none, status recorded |
| 18 | 1.3 | Kallinikos et al. quote "increasingly editable, interactive, reprogrammable, and distributable" | Kallinikos et al. (2013) | Crossref abstract. Verbatim | OK | none |
| 19 | 1.3 | Shneiderman quote "enable more people to be more creative more often" | Shneiderman (2007) | Crossref abstract (question form). Verbatim phrase | OK | none |
| 20 | 1.3 | Table 1.1: Notion "discussed in 1.5" | internal cross-reference | Notion appears in Table 1.3 section 1.5 | OK | none |
| 21 | 1.4 | "creation-oriented productivity SaaS" is the same wording used in Chapter 3 | ch3_full.md line 5 | Found in the Chapter 3 purpose paragraph | OK | none |
| 22 | 1.4 | Chapter 3 reviews the creativity-support and competition-authority definitions in Section 3.8.1 | ch3_full.md, Section 3.8.1 | Section 3.8.1 covers the creativity support tool tradition and competition authorities | OK | none |
| 23 | 1.4 | ChatGPT came out on 30 November 2022 | none in the text | Not checked in this run. Date is in CONVENTIONS, not sourced | UNVERIFIED | Add a primary source (OpenAI announcement) or cite Chapter 2 |
| 24 | 1.4 | Chapter 2 describes the business model with the entrepreneurial formula (Parolini, 2021) | ch2 draft; academic_register FR01 | Chapter 2 draft mentions the formula. Register row FR01 has metadata (IRIS Unimore handle) | OK | none |
| 25 | 1.4 | Parolini (2021) supplies the entrepreneurial formula | Parolini (2021) | Book not opened. Notes for Mattia say so | UNVERIFIED | Open the book and confirm the framework before submission |
| 26 | 1.4 | Trello homepage: "Capture, organize, and tackle your to-dos from anywhere" | Trello (n.d.) | Opened trello.com. Verbatim | OK | none |
| 27 | 1.4 | Slack export: "messages and file links from public channels in JSON format" | Slack (n.d.) | Opened the Slack help article. Verbatim | OK | none |
| 28 | 1.4 | Dropbox: "store, sync, sign, and share" | Dropbox (n.d.) | Opened dropbox.com. Verbatim in the page description | OK | none |
| 29 | 1.4, 1.5 | Google Workspace homepage opens with "The better way to work" | Google (n.d.) | Opened workspace.google.com. Verbatim | OK | none |
| 30 | 1.4 | Debate on systems of record is treated in Chapter 3 | ch3_full.md, Section 3.3 | Section 3.3 "SaaSpocalypse" debate covers systems of record | OK | none |
| 31 | 1.5 | Protocol: first 12 names per Capterra category page, order "Most Reviews" | Capterra (2026); Appendix A.2 | Fetched graphic-design-software?sort=most_reviews. First 12 names match Appendix A.2 exactly. One of ten category pages sampled | OK | none |
| 32 | 1.5 | First run used Capterra default order with paid Featured Partners, 0 of 20 passed | worker file H2_boundary_A.md (v1) | Not re-run. Only the v1 file was read | UNVERIFIED | Keep as the v1 record. Note that the v1 pass count was not re-run |
| 33 | 1.5 | Table 1.3 totals: 5 IN, 3 BORDERLINE, 18 OUT | Table 1.3 | Recounted the 26 rows | OK | none |
| 34 | 1.5 | Stage A: 2 IN, 1 BORDERLINE, 17 OUT; Stage B: 3 IN, 2 BORDERLINE, 1 OUT | Table 1.3 | Recounted rows A1 to A20 and B1 to B6 | OK | none |
| 35 | 1.5 | Stage A failure split: 5 on delivery, 11 on C2, 1 suite (Webex); no failure on C3 or C5 | Table 1.3 | Recounted the Stage A cells. Delivery fails: A1, A2, A4, A6, A10. C2 fails: 11 rows. No F in C3 or C5 | OK | none |
| 36 | 1.5 | Stage B pass set: WordPress.com, Squarespace, Wix, PicMonkey, Visme pass; three website builders and two graphic tools | Table 1.3; M1_review section 3 | Matches the table and M1 | OK | none |
| 37 | 1.5 | Table row A12 (ProWritingAid): "2022 pricing page only from January" | Wayback availability API; Appendix A.5 A12 | Re-queried today: /pricing has snapshot 2023-06-09 only. /premium (the plans page) has 2022-01-16 | MISMATCH | Change the Reason cell to "2022 plans page (/premium) only, from January" |
| 38 | 1.5 | Verdicts for the 26 products (including WordPress.com IN, PicMonkey IN, Visme IN, ProWritingAid BORDERLINE, Evernote OUT, Prezi BORDERLINE) | H2b_boundary_v2.md; H3b_boundary_v2.md; M1_review.md section 3 | Compared all 26 verdicts with the M1 final verdicts. All match | OK | none |
| 39 | 1.5 | Adobe C4 PASS for Photoshop, Illustrator and XD via plans and product pages | Wayback availability API; M1_review section 5 | Re-queried today: plans.html, photoshop.html and xd.html have 2022 snapshots (M1 dates). Path differs from /pricing, as stated in the appendix | OK | none |
| 40 | 1.5 | Microsoft PowerPoint C4 PASS (snapshot 2022-05-31) | Wayback availability API; Appendix A.5 A4 | Re-queried: microsoft.com/en-us/microsoft-365/powerpoint, snapshot 20220531043121 | OK | none |
| 41 | 1.5 | Miro: no Wayback snapshot, C4 UNVERIFIED | Wayback availability API | Re-queried miro.com/pricing for 2022: no snapshot | OK | none |
| 42 | 1.5 | Wix describes itself as "a cloud-based web development platform" | Wix.com Ltd. (2022), 20-F | Opened the 20-F (SEC). Verbatim | OK | none |
| 43 | 1.5 | Wix homepage: "Create a website for any industry or creative vision" | Wix.com Ltd. (n.d.) | Opened wix.com. Verbatim | OK | none |
| 44 | 1.5 | Wix filing: "Wix Payments, our proprietary payment service"; 20-F filed 1 April 2022 | Wix.com Ltd. (2022) | Opened the 20-F. Quote verbatim. Filing date "April 1, 2022" found in the filing | OK | none |
| 45 | 1.5 | Thesis synthesis of 30 October listed Wix as borderline (sites and e-commerce and payments); also Notion and Miro | appunti/2026-10-30_perimetro_e_domanda_di_ricerca.md, line 73 | Read the line. It lists Notion, Wix and Miro as "al confine" | OK | none |
| 46 | 1.5 | Squarespace 10-K: "an all-in-one platform with everything to sell anything" | Squarespace, Inc. (2022) | Opened the 10-K for FY2021. Verbatim | OK | none |
| 47 | 1.5 | The 10-K "opens with" that sentence | Squarespace, Inc. (2022) | It is the first sentence of Item 1 Business, Overview | OK | none |
| 48 | 1.5 | Squarespace homepage: "Create a website and grow your business" | Squarespace, Inc. (n.d.) | Opened squarespace.com. Verbatim in the page description. The full description continues "with a free Squarespace trial" | OK | none |
| 49 | 1.5 | In-text "(Squarespace, n.d.)" | reference list: Squarespace, Inc. (n.d.) | APA 7 author must match the reference list | MISMATCH | Change to "(Squarespace, Inc., n.d.)" |
| 50 | 1.5 | WordPress.com homepage: "Create your WordPress website with built-in hosting" | WordPress.com (n.d.) | Opened wordpress.com. Verbatim in the page description | OK | none |
| 51 | 1.5 | WordPress.com announced the WordPress Pro plan on 5 April 2022 | WordPress.com (2022) | Opened the blog post. datePublished 2022-04-05 | OK | none |
| 52 | 1.5 | Miro: "Speed up product development from ideation to launch. Align teams, break tool silos, and ship what customers need" | Miro (n.d.) | Opened miro.com. Verbatim. The sentence continues "in one AI-powered visual platform" | OK | Add "..." or the full sentence. Style only |
| 53 | 1.5 | Notion homepage: "A shared brain for your team and agents" | Notion Labs (n.d.) | Opened notion.com today. Verbatim | OK | Notes for Mattia item 6 says the Notion homepage was not re-opened. It was re-opened today, so update the note |
| 54 | 1.5 | monday.com "The AI workspace for people and agents"; Smartsheet "Where people and AI get work done, together" | Appendix A.6 (first run) | Opened both homepages today. Verbatim | OK | none |
| 55 | 1.5 | Prezi: "an interactive presentation platform for educators, trainers, and teams"; "Build, present, and get the room involved"; "Prezi builds it from there" | Prezi (n.d.) | Opened prezi.com. Description verbatim. Both body phrases found | OK | none |
| 56 | 1.5 | Linguix: the creation verb appears in the body ("Create clear messages that solve tasks and do it fast"), not in the headline | Appendix A.5 B6 | Opened linguix.com. Body phrase verbatim. Headline "Grammar Checker and AI Writing App" present | OK | none |
| 57 | 1.5 | ProWritingAid: "storytellers" and "Plan, write, edit, and publish with the complete toolkit for storytellers" | Appendix A.5 A12 | Opened prowritingaid.com. Verbatim | OK | none |
| 58 | 1.5 | Visme C5 item is from 2025 (Gearbox Capital recapitalization) | Visme (company About page) | Opened visme.co/company/about. "In 2025, Gearbox Capital partnered with Visme" | OK | none |
| 59 | 1.5 | Visme homepage: "Build branded templates once. Sales, training and every location make presentations, reports and documents from them." | Appendix A.5 B3 | Opened visme.co. Verbatim | OK | none |
| 60 | 1.5 | PicMonkey help page: "Choose between JPG, PNG, or PDF formats" | Appendix A.5 B1 | Opened the help page. Verbatim | OK | none |
| 61 | 1.5 | PicMonkey homepage description: "Create beautiful photos, logos, social media graphics, and facebook covers with PicMonkey's easy yet powerful photo editing and graphic design software." | Appendix A.5 B1 | Opened picmonkey.com. Verbatim | OK | none |
| 62 | 1.5 | Movavi: "Your simple yet powerful editor for creating wow videos"; "Download for Free"; "Buy Now" | Appendix A.5 A6 | Opened movavi.com. All verbatim | OK | none |
| 63 | 1.5 | Semrush: "the leading platform to grow and measure brand visibility" | Appendix A.5 A11 | Opened semrush.com. Verbatim | OK | none |
| 64 | 1.5 | Homepage quotes for Asana, Slack, Jira, Basecamp, Evernote, Zoom, Aha! and Trello (Stage A and B rows) | Appendix A.5 | Opened each homepage. Asana, Slack, Jira, Basecamp, Evernote, Zoom, Aha! quotes verbatim. Aha! "The World's #1 Product Management Software" and "Build what customers love" verbatim | OK | none |
| 65 | 1.5 | Adobe 10-K: "make edits to and collaborate on their files directly in their browser" | Appendix A.4 (Adobe Inc., 2022) | Full quote found in the filing | OK | none |
| 66 | 1.5 | Adobe 10-K: "Adobe XD is our all-in-one experience design ..." | Appendix A.4 | Found in the filing (the filing uses curly quotes around XD, UX and UI) | OK | none |
| 67 | 1.5 | Wayback snapshots exist for the four cases' pricing pages (Figma 29 May, Canva 9 June, Adobe Express 3 June, Grammarly 31 May 2022) | Wayback availability API; Appendix A.7 | Re-queried all four. Dates match | OK | none |
| 68 | 1.5 | Wayback: Wix (2022-06-01), Squarespace, WordPress.com, PicMonkey, Prezi, Semrush (2022-10-25), Webex (2022-06-26) have 2022 snapshots | Wayback availability API; Appendix A.5 | Re-queried Wix, Prezi, Semrush, Webex and Dropbox /plans. All match. Squarespace, WordPress.com and PicMonkey were re-queried by M1 and match | OK | none |
| 69 | 1.5 | Prezi C5 item: press release of 9 November 2022 | Prezi (company announcements); Appendix A.5 B2 | Opened prezi.com/press/announcements. PRNewswire item "Nov. 9, 2022" present (Zoom partner award) | OK | none |
| 70 | 1.5 | C4 snapshots checked for existence only, not content | Table 1.2; Section 1.5 | Statement of method. Consistent with the worker files | OK | none |
| 71 | 1.6 | All four cases have a 2022 pricing or plans snapshot (dates as above) | Wayback availability API | Same re-query as row 67 | OK | none |
| 72 | 1.6 | Figma homepage: "Build with the full-stack creative canvas" | Figma (n.d.) | Opened figma.com. Verbatim | OK | none |
| 73 | 1.6 | Adobe Express revenue not reported separately, so an embedded case (Yin, 2018) | Yin (2018); case file adobe_express.md | Not checked (case file not read in this run) | UNVERIFIED | Check the case file before submission |
| 74 | 1.6 | Canva C2 and C3 rest on the case files | case file canva.md; Canva homepage | Canva homepage returned 403. The text does not quote Canva | UNVERIFIED-UNREACHABLE | Notes for Mattia item 8 already says so. Keep |
| 75 | 1.6 | Gamma founded in late 2020, product launched 2022 (TechCrunch, 2025) | TechCrunch (2025) | Opened the article. It says "founded in late 2020, according to Lee's LinkedIn, with its product first launching in 2022" | OK | Add the attribution: "according to the founder's LinkedIn profile, as TechCrunch reports" |
| 76 | 1.6 | Gamma has no documented pre-AI business model | Gamma pricing snapshot 2022-08-17; Notes for Mattia item 7 | Gamma homepage returned 403 today. Snapshot exists (Appendix A.7) but its content was not read | UNVERIFIED | Open the 2022 snapshot as Notes for Mattia item 7 asks |
| 77 | 1.6 | "Gamma is the only one of the five that cannot be asked what it looked like in June 2022" | internal logic; section 1.5 IN list | Gamma is not one of the five IN products (WordPress.com, Wix, PicMonkey, Visme, Squarespace). The sentence refers to a group that does not include Gamma | MISMATCH | Replace with "Gamma is the only product in this chapter that cannot be asked what it looked like in June 2022." |
| 78 | 1.6 | "At least 5 other products pass the same test as the 4 cases" | section 1.5 Table 1.3 | Five IN rows in the table | OK | none |
| 79 | 1.6 | Chapter 4 develops the three grounds for choosing the cases; Chapter 6 uses Gamma as benchmark | Chapter 4 and Chapter 6 drafts | Neither draft is in lavoro/capitoli/drafts/. Cannot be checked | UNVERIFIED | Check when those drafts exist |
| 80 | 1.2 to 1.4 | Other items in the text that depend on Chapter 2 (the 2022 business model) | ch2 draft | Only the entrepreneurial formula reference was checked (row 24) | UNVERIFIED | H10 covers Chapter 2 |
| 81 | 1.4 | Table 1.2 C4 criterion and method (Wayback availability API) | Table 1.2 | Method matches the API results used in rows 37 to 41 | OK | none |
| 82 | App A.4 | Adobe 10-K filed 2022-01-21; URL | SEC filing | Opened. Filing date and URL confirmed | OK | none |
| 83 | App A.4 | Wix 20-F filed 2022-04-01; URL | SEC filing | Opened. Filing date confirmed | OK | none |
| 84 | App A.4 | Squarespace 10-K filed 2022-03-07 | SEC filing | Opened. Auditor's report dated March 7, 2022 | OK | none |
| 85 | App A.4 | Microsoft 10-K FY2022 filed 2022-07-28; "Office licensed on-premises" | SEC filing | Not re-opened in this run | UNVERIFIED | Open the filing and confirm the quoted phrase |
| 86 | App A.5 A4 | PowerPoint desktop main form in 2022 rests on the 10-K and not on a page that names PowerPoint | Notes for Mattia item 2 | Not checked beyond the 10-K row | UNVERIFIED | Find a 2022 Microsoft page, as Notes item 2 asks |
| 87 | App A.5 A5 | Dropbox 10-K FY2022 filed 2023-02-23 | SEC submissions | data.sec.gov list shows 10-K filings from 2024 to 2026 in the first page. 2023 entry not seen | UNVERIFIED | Check the 2023 entry in the EDGAR index |
| 88 | App A.5 A15 | Zoom 10-K for the year ended 2022-01-31, filed 2022-03-07 | SEC submissions | First page of filings shows 2024 to 2026 only. Not confirmed | UNVERIFIED | Check the EDGAR index |
| 89 | App A.5 A17 | Atlassian (Jira) 10-K for the year ended 2026-06-30 | SEC submissions | Atlassian 10-K filed 2026-08-14 seen. Year end not read | UNVERIFIED | Confirm the fiscal year end |
| 90 | App A.5 A7 | WordPress.com "founded 2005" (Automattic) | Wikipedia, Automattic | Opened the article. "Founded 2005" in the article | OK | Wikipedia. Replace with a primary source (see Wikipedia table) |
| 91 | App A.5 A8 | Wix founded 2006 | Wikipedia, Wix.com | Opened the article. "Founded 2006" | OK | Wikipedia. Replace with a primary source |
| 92 | App B4 | Squarespace "launched 2004" | Wikipedia, Squarespace | Infobox launched 2004-01 | OK | Wikipedia, minor background. Replace with a primary source |
| 93 | App B4 | Squarespace "the company traces its start to 2003" | none | No source given. Not checked | UNVERIFIED | Add a source or delete |
| 94 | App B1 | PicMonkey "Founded 2012" | Wikipedia, PicMonkey | Infobox gives "launched 2012-03-01", not a founding date | MISMATCH | Change to "launched 2012 (Wikipedia)" |
| 95 | App B1 | PicMonkey acquired by Shutterstock on 7 September 2021 | Wikipedia, PicMonkey; Shutterstock release (not opened) | Wikipedia says "On September 7, 2021, PicMonkey was acquired by Shutterstock". Shutterstock release and GeekWire article not opened (403) | OK | Wikipedia. Replace with the Shutterstock release if it can be opened |
| 96 | App, other facts | Founding years (Movavi, Visme 2013, Aha!, Linguix), Basecamp rename 2022-05-03, Evernote Bending Spoons 2022-11-16, Miro Series C 2022-01-05, Movavi 2024 release, Notion founded 2013 | Appendix A.5 and A.6 | Not re-checked in this run | UNVERIFIED | Worker files H2b and H3b hold the evidence. Spot-check before submission |
| 97 | Refs | DOI 10.6028/NIST.SP.800-145: Mell & Grance (2011), NIST SP 800-145 | Crossref | Authors Mell P M and Grance T. Year 2011. Title matches | OK | none |
| 98 | Refs | DOI 10.1109/MC.2008.29: Cusumano (2008), Computer 41(1) 20-27 | Crossref | Author Cusumano M.A. Year 2008. Title "The Changing Software Business: Moving from Products to Services". Pages 20-27. Matches | OK | none |
| 99 | Refs | DOI 10.1002/smj.2235: Cusumano, Kahl & Suarez (2015), SMJ 36(4) 559-575 | Crossref | Authors, title, volume, issue and pages match. Crossref "issued" date is 2014-03-03 (online); the print year is 2015 | OK | Keep 2015 (print issue year). Note the online date in the worker file |
| 100 | Refs | DOI 10.1257/jel.20171452: Goldfarb & Tucker (2019), JEL 57(1) 3-43 | Crossref (two attempts returned an empty response); OpenAlex | OpenAlex: "Digital Economics", 2019, JEL 57(1) 3-43, authors Avi Goldfarb and Catherine E. Tucker. Crossref not confirmed | UNVERIFIED | Retry Crossref. Metadata otherwise matches |
| 101 | Refs | DOI 10.25300/MISQ/2013/37.2.02: Kallinikos, Aaltonen & Marton (2013), MISQ 37(2) 357-370 | Crossref | Authors, year, title, volume, issue and pages match | OK | none |
| 102 | Refs | DOI 10.1145/1323688.1323689: Shneiderman (2007), CACM 50(12) 20-32 | Crossref | Author, year (December 2007), title, volume, issue and pages match | OK | none |
| 103 | Refs | Parolini (2021): no DOI; IRIS handle | academic_register FR01 | Register row has V-open metadata (ISBN 9791220083751). DOI check not applicable | OK | none |
| 104 | Refs | Shapiro & Varian (1999): no DOI | academic_register LENS07 | Register row has V-open metadata. DOI check not applicable | OK | none |
| 105 | Refs | Yin (2018), 6th ed.: no DOI | academic_register MTH02 | Register row has V-open metadata. DOI check not applicable | OK | none |
| 106 | Refs | Adobe Inc. (2022) reference entry: fiscal year ended December 3, 2021 | SEC filing | Matches the 10-K cover | OK | none |
| 107 | Refs | Wix.com Ltd. (2022) reference entry: 20-F, filed 1 April 2022 | SEC filing | Matches | OK | none |
| 108 | Refs | Squarespace, Inc. (2022) reference entry: 10-K fiscal year ended December 31, 2021 | SEC filing | Matches the cover page | OK | none |
| 109 | Refs | WordPress.com (2022, April 5) blog reference | WordPress.com blog | Date and title match | OK | none |
| 110 | Refs | TechCrunch (2025, November 10) reference | TechCrunch URL | URL date 2025/11/10; page opened, status 200 | OK | none |
| 111 | Refs | Canva (2025, June 26) press release reference | Business Wire | Not opened (Access Denied). See row 8 | UNVERIFIED-UNREACHABLE | See row 8 |
| 112 | Refs | Notion Labs (n.d.) entry carries the note "(read in the first run of the boundary test)" | reference list | APA 7 does not allow this annotation in the entry | OK | Delete the annotation. Homepage now read directly (row 53) |
| 113 | Refs | Orphan check, in-text to list: every in-text author-year (Wikipedia, Mell & Grance, Adobe Inc., Canva, Cusumano x2, Shapiro & Varian, Goldfarb & Tucker, Parolini, Capterra, Shneiderman, Kallinikos, Trello, Slack, Dropbox, Google, Wix.com Ltd. x2, Squarespace, WordPress.com x2, Miro, Notion Labs, Prezi, Figma, Yin, TechCrunch) has an entry | reference list | Checked each in-text citation against the list. All present except the Squarespace author form (row 49) | OK | none |
| 114 | Refs | Orphan check, list to text: every reference is cited in the text | reference list | All 25 entries are cited in sections 1.1 to 1.6 | OK | none |
| 115 | Refs | Wikipedia pages cited in the appendix (Automattic, Wix.com, Squarespace, PicMonkey, WordPress.org) are not in the reference list | Appendix A.5 and B | Bare URLs in the appendix, no list entries | MISMATCH | Add APA entries for the Wikipedia pages used, or move the URLs out of the citation trail |
| 116 | Refs | Appendix sources not in the reference list (TheNextWeb, GeekWire, Bloomberg Linea, financialcontent, Capterra category URLs, Visme About, Prezi announcements) | Appendix A.5 | Present as bare URLs in the appendix | UNVERIFIED | Decide whether appendix URLs need list entries. Not checked in full |
| 117 | 1.1 to 1.6 | Em dash character in the text | ch1.md | Searched the file: 0 occurrences | OK | none |
| 118 | 1.5 | Wix C2 quote is from the 2022 homepage? | Wix homepage (today) | Today's homepage is read. The 2022 page was not read. Stated in the draft as a limit | UNVERIFIED | Keep the limit stated in section 1.5 |

## MISMATCH rows (for the fix list)

- Row 16, section 1.3: Section 3.8.1 does not cover Forrester. Fix the sentence or add Forrester to 3.8.1.
- Row 37, section 1.5, Table 1.3 row A12: the 2022 snapshot is the plans page /premium, not the pricing page. Fix the Reason cell.
- Row 49, section 1.5: "(Squarespace, n.d.)" should be "(Squarespace, Inc., n.d.)" to match the reference list.
- Row 77, section 1.6: "Gamma is the only one of the five" refers to a group that does not include Gamma. Rewrite the sentence.
- Row 94, appendix B1: Wikipedia gives a launch date of 2012, not a founding date. Fix the wording.
- Row 115, reference list: Wikipedia pages used in the appendix have no entries.

## Wikipedia citations and what each supports

| Wikipedia citation | Where in Chapter 1 | Supports | Status | Action (CEO rule) |
|---|---|---|---|---|
| Wikipedia (2026), "Productivity software" | 1.1 and 1.3 | The usage note: the label comes from office productivity software, and the list in the definition mixes documents, databases and video. Quote and "office productivity software" verified | OK | No primary definition of productivity software was found. Keep as usage note only. List in Notes for Mattia as "replace with a primary source" if one is found |
| Wikipedia, "Automattic" | Appendix A.5 A7 | Automattic founded 2005 (owner of WordPress.com) | OK | Replace with a primary source (automattic.com about page) |
| Wikipedia, "Wix.com" | Appendix A.5 A8 | Wix founded 2006 | OK | Replace with a primary source, for example the 20-F history section |
| Wikipedia, "Squarespace" | Appendix B4 | Squarespace launched 2004 (infobox). Minor background | OK | Replace with a primary source (10-K history). The 2003 start claim has no source (row 93) |
| Wikipedia, "PicMonkey" | Appendix B1 | Launched 2012 (infobox); acquired by Shutterstock on 7 September 2021 | OK for the acquisition, MISMATCH on "founded" (row 94) | Replace the acquisition date with the Shutterstock release, which was not opened (403). Fix the founding wording |

All five Wikipedia citations are in the appendix or section 1.1 and 1.3 only. None supports a claim in sections 1.2 to 1.6 that a primary source does not also support.

## Notes for M3

- Rows 8, 17, 74, and 111 are UNVERIFIED-UNREACHABLE (Business Wire, Gartner, Forrester and IDC, Canva homepage). They are not MISMATCH.
- Visme's C5 item (2025) is confirmed by the company About page (row 58), so Notes for Mattia item 3 is accurate.
- Notes for Mattia item 6 (Notion homepage not re-opened) is out of date: the homepage was re-opened today (row 53).
- Prezi C5 date (9 November 2022) is confirmed (row 69).
- All 26 boundary verdicts and all counts in the text match the table and the M1 review.
- No em dash character in the draft (row 117).
