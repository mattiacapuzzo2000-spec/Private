# M1 review of workers H1, H2b and H3b (Chapter 1)

Date: 20 December 2026. Reviewer: M1. Files reviewed: `work/H1_ch1_sources.md`, `work/boundary_protocol_v2.md`, `work/H2b_boundary_v2.md`, `work/H3b_boundary_v2.md`. The v1 files (`H2_boundary_A.md`, `H3_boundary_B.md`) were used only for the Notion, monday.com, Smartsheet and Lucidspark evidence. All my checks were made on 20 December 2026.

## 1. Grades

| Worker | Grade | Why |
|---|---|---|
| H1 (literature) | Mostly reliable | Metadata matches Crossref on every DOI I re-ran. Labels are honest and the gaps are listed. Two small errors (below). Weak on one point: no analyst definition of productivity software was read, so section 1.3 rests on Wikipedia usage and on the Capterra category names. |
| H2b (boundary, 8 Stage A + 6 Stage B) | Mostly reliable | Good selection log, filings read, quotes mostly exact. But 1 quote was a paraphrase in quote marks, 2 Wayback cells were wrong (PowerPoint, Adobe), the C5 rule for WordPress.com was stricter than the protocol, and 2 cells that could be closed in a few calls were left open (PicMonkey C3, Visme C3). 5 of 14 verdicts changed after my checks. |
| H3b (boundary, 12 Stage A) | Mostly reliable | Honest about what failed. But it did not retry the 9 Wayback timeouts, and Evernote was left BORDERLINE although the vendor verb ("capture") is the same one that failed Trello. 2 of 12 verdicts changed. |

## 2. Verdict rule applied to all 26 products (same strictness)

The protocol gives the criteria but not how to combine the cells. I used one rule for every product:
- IN: all 5 criteria PASS on evidence I or a worker read.
- OUT: at least 1 criterion has a verified FAIL, or the product is a suite sold as a unit (protocol rule). The failed criterion is named.
- BORDERLINE: no verified FAIL, but at least 1 cell is PARTIAL, UNVERIFIED or ambiguous.
- UNVERIFIED cells never produce OUT on their own. PARTIAL cells never produce IN.
- C2 is read on today's homepage or product page (protocol). A verb like "capture", "manage", "align", "connect" fails; "create", "build", "design", "write", "edit" applied to an artifact passes.
- C4 passes if a Wayback snapshot of the product's pricing or plans page dated in 2022 exists (the protocol says "near 1 June 2022"; I note the date, and flag any snapshot more than 2 months away). A snapshot of another path of the same product (for example Adobe's plans page) counts, and the path is named.
- C5 follows the protocol text literally: official documentation plus 1 dated press release, filing or major news item. The protocol sets no year, so a later item counts and its date is recorded.

## 3. Changes to verdicts and cells

| Product | Worker verdict | M1 verdict | Why |
|---|---|---|---|
| WordPress.com | BORDERLINE | IN | I read wordpress.com today: meta "Create your WordPress website with built-in hosting, premium themes, and powerful tools" (C2, now direct). C5: WordPress.com blog post "Introducing WordPress Pro: One Plan, Infinite Possibilities", dated 2022-04-05 (opened, `datePublished` 2022-04-05). H2b asked for a dated 2022 item, which is stricter than the protocol. |
| PicMonkey | BORDERLINE | IN | C3 closed: the help page "downloading images to your computer" says "Choose between JPG, PNG, or PDF formats" (opened). Page is current (2026), not 2022. |
| Visme | BORDERLINE | IN | C3 closed: help pages on downloading and publishing (opened; PNG/JPG and PDF downloads, public link). C5: the company newsroom and About page (opened) give the 2025 Gearbox Capital recapitalization. No 2022 item found, so this is the weakest IN (see Notes for Mattia). Poor fit for its video category slot, but the slot rule was followed. |
| ProWritingAid | OUT | BORDERLINE | No cell is a verified FAIL. C1: writer segment ("storytellers"), not an industry. C4: `prowritingaid.com/pricing` has only a 2023-06-09 snapshot, but `prowritingaid.com/premium` has one at 2022-01-16 (path of the plans page, content not read; 4.5 months from the target date). C5: only a 2021-07-01 TheNextWeb article seen in a search result and the vendor's own 2022 recap. H2b's OUT rested on C4 and C5, which are not verified fails under the rule. |
| Evernote Teams | BORDERLINE (leans OUT) | OUT (C2) | Homepage today: "Capture everything that is, was, or could be important" and "tackle any project with your notes, tasks, and schedule". Same verb as Trello ("Capture, organize, and tackle your to-dos"), which H3b failed. C4 now PASS: `evernote.com/compare-plans` snapshot 2022-06-01. |
| Wix | IN | IN (kept) | See section 4. |
| Prezi | BORDERLINE | BORDERLINE (kept, reasons changed) | Market is not the problem (educators, trainers and teams are cross-industry). The reasons are C2 (meta: "an interactive presentation platform"; body: "Build, present, and get the room involved" and "Prezi builds it from there") and C1 delivery in 2022 (not read). C5 closed: Prezi announcements page lists PR Newswire releases (for example 9 Nov 2022). |
| Adobe Photoshop, Illustrator, XD | OUT (C1) | OUT (C1) | Unchanged. C4 cell corrected from FAIL to PASS: Adobe's plans page `adobe.com/creativecloud/plans.html` has a snapshot at 2022-06-01, and the product pages `photoshop.html` (2022-06-01) and `xd.html` (2022-06-02) too. H2b only tried the `/pricing` path. |
| Microsoft PowerPoint | OUT | OUT (C1) | C4 cell corrected: `microsoft.com/en-us/microsoft-365/powerpoint` has a snapshot at 2022-05-31 (H2b wrote "no snapshot"). The C1 verdict rests on the Microsoft 10-K (Office licensed on-premises plus Office 365) and on the usual desktop main form. The 10-K does not name PowerPoint, so I flag it in Notes. |
| Google Workspace | OUT | OUT (suite, C2) | C4 cell: `workspace.google.com/pricing.html` snapshot 2022-06-02 (H3b: UNVERIFIED). |
| Dropbox, Basecamp, Zoom, Jira, Asana | OUT (C2) | OUT (C2) | C4 cells closed, see section 5. |
| Webex Suite | OUT | OUT (suite) | C2 still UNVERIFIED (webex.com returns 403). OUT rests on the suite rule and the primary job (meetings). |
| Miro | OUT (C2) | OUT (C2) | C4: the availability API returned nothing for every Miro path I tried, so C4 is UNVERIFIED, not FAIL. |

Net result (26 products): IN 5 (WordPress.com, Wix, PicMonkey, Visme, Squarespace), BORDERLINE 3 (ProWritingAid, Prezi, Linguix), OUT 18. Stage A: IN 2, BORDERLINE 1, OUT 17. Stage B: IN 3, BORDERLINE 2, OUT 1 (Aha!). WordPress.org (self-hosted code) is not a SaaS and is OUT as a separate unit; it is not counted among the 26.

## 4. The Wix decision

The thesis synthesis (30 Oct) lists Wix as borderline because it sells sites and also e-commerce and payments. H2b gave IN. I checked against the criteria, not the synthesis.
- C1: Wix 20-F FY2021 (opened): "Wix is a cloud-based web development platform for millions of registered users and creators worldwide". Customers are businesses of any kind. PASS.
- C2: the homepage body (opened) says "Create a website for any industry or creative vision" and "Create a custom logo for your brand". The meta and H1 today are about the business ("Build the business you have in mind", "A website for the future you're building"). The creation verb is applied to a website, an artifact. PASS.
- C3: "Once you publish, your site is available on the internet" (help page, H2b). PASS on the criterion as written (publish to the web).
- C4: snapshot of `wix.com/upgrade/website` at 2022-06-01 (re-queried). PASS.
- C5: 20-F FY2021, filed 2022-04-01 (opened). PASS.
Squarespace has the same issue and it is sharper: its 10-K FY2021 (opened) opens with "Squarespace is an all-in-one platform with everything to sell anything", while its homepage says "Create a website and grow your business". H2b did not record this. I keep IN because C2 is defined on the homepage, and I report the filing wording in the chapter. Payments sit inside the product (20-F: "This includes Wix Payments, our proprietary payment service", opened). The criteria test the primary value proposition, and the 20-F and the homepage both put the site first. A secondary function does not fail a criterion. So the verdict is IN, and Squarespace and WordPress.com get the same verdict for the same reasons. The synthesis doubt stays as a doubt about the criteria, and I say so in the text: C3 is satisfied by publishing, but a published site lives on the vendor's hosting, so the artifact is less portable than a PDF or a PNG. I did not check whether a Wix site can be moved to another host, so I did not write it as fact. This is the clearest case where the criteria are looser than the intuition behind the thesis. The chapter says it plainly.

## 5. Wayback re-queries (one at a time, 2 s apart, 20 Dec 2026)

Endpoint: `https://archive.org/wayback/available?url=<path>&timestamp=20220601`.

| Product | Path tried | Closest snapshot | Result |
|---|---|---|---|
| Dropbox | `dropbox.com/pricing` | 2014-08-27 | No 2022 snapshot on this path |
| Dropbox | `dropbox.com/plans` | 2022-06-01 17:38:01 | PASS |
| Basecamp | `basecamp.com/pricing` | 2022-05-29 10:50:21 | PASS |
| Evernote | `evernote.com/compare-plans` | 2022-06-01 22:03:44 | PASS (`/pricing`: 2017 only) |
| Zoom | `zoom.us/pricing` | 2022-06-02 02:52:02 | PASS |
| Webex | `webex.com/pricing/index.html` | 2022-06-26 10:18:21 | PASS (25 days after target; `/pricing`: 2016) |
| Jira | `atlassian.com/software/jira/pricing` | 2022-06-09 22:03:53 | PASS |
| Asana | `asana.com/pricing` | 2022-06-01 01:17:43 | PASS |
| Google Workspace | `workspace.google.com/pricing.html` | 2022-06-02 02:52:00 | PASS (`/pricing`: 2023-12-21) |
| Miro | `miro.com/pricing`, `/plans`, `/` | none | UNVERIFIED (the API returns no snapshot; earlier run had a 403) |
| Adobe | `adobe.com/creativecloud/plans.html`, `products/photoshop.html`, `products/xd.html` | 2022-06-01 / 2022-06-01 / 2022-06-02 | PASS |
| PowerPoint | `microsoft.com/en-us/microsoft-365/powerpoint` | 2022-05-31 04:31:21 | PASS |
| Also re-queried and confirmed as in the worker files | WordPress.com, Wix, PicMonkey, Prezi, Squarespace, Aha!, Linguix, Trello, Slack, Semrush, Visme, Movavi (product page only) | as recorded | Match |
| ProWritingAid | `/pricing`, `/premium` | 2023-06-09; 2022-01-16 | PARTIAL |
| Notion (extra) | `notion.so/pricing`, `notion.com/pricing` | none; product page 2022-05-31 | No pricing snapshot |

Snapshot contents were not read (protocol). The student opens them.

## 6. Spot checks and errors, by worker

### H1 (25 items in the sheet; I re-checked 13, more than 50%)
- NIST SP 800-145: downloaded the PDF, the SaaS definition matches the quoted text (footnote marker removed correctly). Verified.
- Crossref re-run for 12 DOIs (Cusumano et al. 2015, Cusumano 2008, 2010, Gawer & Cusumano 2014, Kallinikos et al. 2013, Faulkner & Runde 2019, Goldfarb & Tucker 2019, Yoo et al. 2010, Ko et al. 2011, Shneiderman 2007, Saltan & Smolander 2021, Eisenhardt 1989). 11 returned the same authors, title, volume, issue and pages as H1; the Eisenhardt call failed twice (API error, not a mismatch), and the register row already carries a V-open for it. Crossref gives no article number for Ko et al. (2011).
- Abstracts re-read on Crossref: Kallinikos et al. (quote exact), Cusumano et al. 2015 (quote exact), Shneiderman 2007 (quote exact). Goldfarb & Tucker: the second call failed; the sentence also appears in Chapter 3, so I kept it as H1 recorded.
- Errors found: (1) H1 wrote "Article 21" for Ko et al. from memory; I dropped it, and I do not cite Ko et al. in the chapter. (2) H1's counts ("about 22 sources, 4 NEW") do not match the sections (about 30 entries). Harmless. (3) H1 wrote the Eisenhardt page range as "532-[end UNVERIFIED]"; the register and the setup document give 532-550; I do not use the end page in Chapter 1.
- Not re-opened: Wikipedia lead of "Productivity software" (the quote is used only as usage and attributed as such).
- Decisions from the CEO notes applied: Parolini (2021) citable; Shapiro & Varian (1999) general argument only; Moore (2011) not cited; Gartner, IDC and Forrester not quoted.
- Gap that I could not close: no analyst definition of productivity software. The chapter says so.

### H2b (14 products; I re-checked all 14 on C4 and 11 on other cells, about 80%)
Opened and compared: wordpress.com, prezi.com, picmonkey.com, visme.co, wix.com, squarespace.com homepages; Adobe 10-K FY2021, Wix 20-F FY2021, Squarespace 10-K FY2021 and Microsoft 10-K FY2022 on EDGAR; Prezi announcements page; PicMonkey and Visme help pages; Visme About and newsroom.
Errors found and fixes:
1. Adobe quote. H2b wrote the 10-K says the web beta lets subscribers "edit and collaborate on their files directly in their browser". The filing says "make edits to and collaborate on their files directly in their browser". I use the exact words in the appendix.
2. PowerPoint C4 "NO SNAPSHOT" was wrong (snapshot 2022-05-31). Fixed.
3. Adobe C4 FAIL was an artefact of the path tried. Fixed (PASS on plans and product pages).
4. WordPress.com C5 was held to a 2022 date that the protocol does not require. Closed with a 2022-04-05 item. C2 now read on wordpress.com.
5. PicMonkey C3 and Visme C3 closed (help pages).
6. ProWritingAid: OUT changed to BORDERLINE (verdict rule).
7. Prezi: the C1 market reason was weak (see section 3); C5 closed.
8. Wix meta description and H1 today differ from the quote H2b gave; the quote is still on the page body. Recorded.
9. Stage B skip reasons for GIMP, CorelDRAW, Blender, Filmora, Sketch and PerfectIt rest on the product's usual form and were not opened (marked UNVERIFIED by H2b). I did not open them either. Flagged in Notes for Mattia.
10. Stage B video slot: the Capterra list gives no browser SaaS video editor in the first 12 names except Visme (and Vizard at position 9 was not tested). The slot is weak. I kept it and say so.
Not re-opened and still labelled snippet: Movavi founding, Visme 2014 founding conflict (the company page says 2013, which I opened), Aha! and Linguix founding, PicMonkey Shutterstock release (the investor page returns 403 to me; GeekWire returns a challenge page), Linguix C3 (a help page says Premium users can export to PDF; I could not open it).

### H3b (12 products; I re-checked 12 on C4 and 6 on other cells, 60%)
Opened: Evernote homepage, Slack export help page (the quote "Workspace Owners and Admins can export messages and file links from public channels in JSON format" is exact). Wayback re-queried for every row.
Errors and fixes:
1. 9 C4 cells "UNVERIFIED (API timeout)" closed (section 5), 8 as PASS; Miro stays UNVERIFIED.
2. Evernote C2 changed to FAIL (consistency with Trello), verdict OUT.
3. H3b rejected the first 3 attempts at the API with a 5-second client timeout; the API answers in 1-3 seconds when queried one at a time. No product was dropped.
4. Jira C5 uses a 2026 filing. The protocol allows it (no year), but it is weak evidence for 2022. Recorded.
5. Slack ownership by Salesforce was left UNVERIFIED by H3b; I do not use it in the chapter.
6. Webex C2 and C1 remain UNVERIFIED (403). The OUT verdict rests on the suite rule.
Reading of the result in H3b ("none rests on delivery") holds except for Zoom and Webex, which are suites.

## 7. Protocol deviations and limits to state in the chapter
- C2 is read on today's homepage, which is written for the AI era (Miro: "Human collaboration at the speed of AI", Jira: "agent-ready tasks"). A 2022 homepage might read differently. The protocol asks for the current page, and the chapter says so.
- C1 for the 12 Stage A products with "PASS*" was not checked industry by industry; only positioning was read.
- The Capterra lists are one commercial directory, fetched once, on 20 Dec 2026. Capterra's order "Most Reviews" is by count of reviews, not by market share.
- Snapshot contents (C4) were not read by anyone. The student must open them.

## 8. Checker summary
Command: `python3 -I .../humanize/scripts/check_ai_tells.py lavoro/capitoli/drafts/ch1.md`.

Prose only (sections 1.1 to 1.6 without tables, headings and the quoted definition; 3,665 words by the checker's count):
- AI vocabulary: 0 hits.
- Em dashes: 0. Bold in running prose: 0 (table captions and appendix labels were set in plain text).
- Sentences: 270, mean 13.2 words, shortest 3, longest 56, spread (CV) 0.61.
- "List of three" flags: 14. All checked: 8 are quotations or exact names (for example "store, sync, sign, and share", "Photoshop, Illustrator and Lightroom"), 6 are true lists (Trello, Asana and Jira; Gamma, Lovable and Bolt; the 4 listed exclusions; Wix, PicMonkey and Visme). No rewrite needed.
- No "rather than", "not only", "not just" or sentence-initial Moreover/Furthermore.

Whole file (prose plus tables, appendix, references, notes; 8,268 words): the sentence statistics are distorted by table rows (longest "sentence" 711 words), so the prose-only run above is the one that counts. The same run flags "empowers" once, inside a quotation from the Google Workspace meta description in the appendix.
