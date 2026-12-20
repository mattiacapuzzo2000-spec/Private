# H3 boundary test, set B: external list from Capterra

Date of work: 2026-12-20. Worker: H3. Access date for all web evidence: 2026-12-20.
Purpose: test the creation-oriented productivity SaaS definition (perimetro §3, criteria C1 to C5, tests T1 and T2) against a list of products taken from a commercial category site, as required to answer the objection that the definition was built around Canva.

Evidence labels used below: [V-open: URL, accessed 2026-12-20] (page opened and read), [V-snippet: URL] (seen only in a search result or summary, page not opened), [V-meta: URL] (metadata only), [UNVERIFIED: reason].

Legend for the criteria cells: PASS = criterion met on evidence; PASS* = met on product positioning, customer industries not checked; PARTIAL = some evidence, not enough for PASS; FAIL = criterion not met on evidence; UNVERIFIED = could not check.

## 1. Protocol as executed

1. Categories: five Capterra URLs were fetched with curl (-A "Mozilla/5.0"). Four returned HTTP 200 at the slug given: note-taking-software, whiteboard-software, project-management-software, team-communication-software. The slug grammar-checker-software returned 308 with location /proofreading-software/; that target was followed and used as the grammar category (recorded as a deviation, see section 6). The writing-software slug was not needed.
2. Product order: the page's embedded JSON-LD ItemList (script id directory-itemlist-jsonld) carries positions 1 to 25 in page order. Names and vendor profile URLs were extracted from it with python3 -I. The first 10 per category are listed in section 2.
3. Selection: from each category the first 2 products in page order that are not Figma, Canva, Adobe Express, Grammarly or Gamma and are not a sponsored or non-software item. Notion and Miro were included when present, per the protocol. No listing carried a sponsored label (the only "sponsored" string in each page is a sort-menu option; this is not an exhaustive check of ad slots). Skips and their reasons are in section 3.
4. Evidence per product: official homepage opened with curl (-L); help-center export pages opened where curl allowed; Wayback availability API queried for https://<domain>/pricing with timestamp 20220601; Wikipedia wikitext read for founding year; SEC EDGAR or press release located by search for C5.
5. Verdicts applied with the strict reading in the brief.

## 2. Raw first 10 per category (page order)

### 2.1 Grammar category, requested slug grammar-checker-software, served as /proofreading-software/
Source: [V-open: https://www.capterra.com/proofreading-software/, accessed 2026-12-20] (page title "Best Proofreading"; numberOfItems 70 in JSON-LD).
1. Grammarly (/p/170306/Grammarly-Business/)
2. Semrush (/p/151962/SEMrush/)
3. ProWritingAid (/p/170745/ProWritingAid/)
4. PerfectIt (/p/208453/PerfectIt/)
5. Grammar Checker (/p/211358/Grammar-Checker/)
6. Linguix (listed as Linguix; profile /p/184108/Textly/)
7. Ginger (/p/151872/Ginger-Page/)
8. Copyscape (/p/179608/Copyscape/)
9. LanguageTool (/p/179761/LanguageTool/)
10. Reverso Context (/p/203493/Reverso-Context/)

### 2.2 Note-taking: [V-open: https://www.capterra.com/note-taking-software/, accessed 2026-12-20] (numberOfItems 158)
1. Google Workspace (/p/247901/Google-Workspace/)
2. Basecamp (/p/56808/Basecamp/)
3. Evernote Teams (/p/154969/Evernote-Business/)
4. ClickUp (/p/158833/ClickUp/)
5. Notion (/p/186596/Notion/)
6. Microsoft OneNote (/p/227211/Microsoft-OneNote/)
7. Zoho Mail (/p/174694/Zoho-Mail/)
8. Fathom (/p/276054/Fathom/)
9. Aha! (/p/144020/Aha/)
10. Google Keep (/p/233847/Google-Keep/)

### 2.3 Whiteboard: [V-open: https://www.capterra.com/whiteboard-software/, accessed 2026-12-20] (numberOfItems 92)
1. Lucidspark (/p/211643/LucidSpark/)
2. Zoom Workplace (/p/144037/Zoom-Video-Conferencing/)
3. Canva (/p/168956/Canva/)
4. Webex Suite (/p/237272/Webex/)
5. ClickUp (/p/158833/ClickUp/)
6. Visio (/p/201133/Visio/)
7. Wrike (/p/76113/Wrike/)
8. Miro (/p/128955/Miro/)
9. Aha! (/p/144020/Aha/)
10. Padlet (/p/207199/Padlet/)

### 2.4 Project management: [V-open: https://www.capterra.com/project-management-software/, accessed 2026-12-20] (numberOfItems 1421)
1. Monday AI Work Platform (/p/147657/monday-com/)
2. Smartsheet (/p/79104/Smartsheet/)
3. Wrike (/p/76113/Wrike/)
4. Axonator (/p/10006924/Structure/)
5. Airtable (/p/146652/Airtable/)
6. Premier Construction Software (/p/133101/Premier/)
7. Bitrix24 (/p/113540/Bitrix24/)
8. Planisware Orchestra (/p/146320/Planisware-Orchestra/)
9. Accelo (/p/225762/Accelo/)
10. Contruent (/p/119702/Contruent/)

### 2.5 Team communication: [V-open: https://www.capterra.com/team-communication-software/, accessed 2026-12-20] (numberOfItems 366)
1. Lucidspark (/p/211643/LucidSpark/)
2. Homebase (/p/153076/Homebase/)
3. 7shifts (/p/123038/7shifts-Restaurant-Scheduling/)
4. Connecteam (/p/153140/Connecteam/)
5. Google Workspace (/p/247901/Google-Workspace/)
6. Slack (/p/135003/Slack/)
7. Trello (/p/211559/Trello/)
8. WhatsApp (/p/180345/WhatsApp/)
9. Jira (/p/19319/JIRA/)
10. Zoom Workplace (/p/144037/Zoom-Video-Conferencing/)

## 3. Selection log

Products selected (10):
- Proofreading: Semrush (2nd in page order, first eligible after Grammarly, which is excluded), ProWritingAid (3rd, second eligible).
- Note-taking: Google Workspace (1st, eligible), Notion (5th; included under the Notion preference rule, in place of Basecamp, the 2nd eligible product).
- Whiteboard: Lucidspark (1st, eligible), Miro (8th; included under the Miro preference rule, in place of Zoom Workplace, the 2nd eligible product). Canva skipped (excluded by rule a).
- Project management: monday.com (listed as Monday AI Work Platform, 1st), Smartsheet (2nd).
- Team communication: Lucidspark skipped as a duplicate (already selected in whiteboard, so the set would otherwise hold 9 unique products). Homebase (2nd) and 7shifts (3rd) selected as the next two eligible products.

Skipped and why:
- Grammarly: excluded by rule a.
- Canva: excluded by rule a.
- Basecamp: second eligible in note-taking, not taken because the Notion preference rule applies to that category.
- Zoom Workplace: second eligible in whiteboard, not taken because the Miro preference rule applies. Also a video-communication product, which the perimetro excludes.
- Lucidspark (team communication): duplicate of the whiteboard selection.
- No Figma, Adobe Express or Gamma entries appeared in the first 10 of any category.

Judgement calls to be aware of: Semrush (an SEO suite) and Google Workspace (a suite) meet rules a and b as written, so they were included. Their results are informative for the boundary test, not a bug in the selection.

## 4. Product blocks

### 4.1 Semrush (proofreading-software, #2)
- Vendor and official URL: Semrush, https://www.semrush.com/ [V-open: https://www.semrush.com/, accessed 2026-12-20; redirect to the same site].
- Delivery: browser/cloud SaaS. The homepage presents a web platform; no desktop-only download is the main product [V-open: https://www.semrush.com/, accessed 2026-12-20].
- C2 self-description (verbatim, homepage meta description): "Semrush is the leading platform to grow and measure brand visibility across AI search, SEO, PPC, social, and more." Homepage H1: "Be found and chosen everywhere search happens" [V-open: https://www.semrush.com/, accessed 2026-12-20]. No creation verb applied to an artifact. FAIL.
- C3 export/publish: SEO Writing Assistant has a Microsoft Word add-on [V-snippet: https://www.semrush.com/news/243204-microsoft-word-add-on-now-available-for-seo-writing-assistant/]. A Semrush blog post reports an "Export to DOC" option for the SEO content template brief [V-snippet: URL not captured, location UNVERIFIED]. No export of the writing-assistant output itself was found. PARTIAL.
- C1 cross-industry: the product serves marketing and SEO functions across sectors. Customer industries not checked. PARTIAL.
- C4 incumbent: paid subscriptions in 2022 confirmed by the FY2022 10-K, which says subscriptions were nearly all revenue in 2022 [V-snippet: https://www.sec.gov/Archives/edgar/data/1831840/000162828023008111/semr-20221231.htm, accessed 2026-12-20]. Wayback availability for https://semrush.com/pricing, timestamp 20220601: [V-meta: https://archive.org/wayback/available?url=semrush.com/pricing&timestamp=20220601, accessed 2026-12-20] returns snapshot http://web.archive.org/web/20221025165557/https://www.semrush.com/pricing/ (timestamp 2022-10-25, in 2022 but not mid-year). PASS.
- C5 minimum evidence: FY2022 10-K [V-snippet: https://www.sec.gov/Archives/edgar/data/1831840/000162828023008111/semr-20221231.htm]; FY2022 results release, revenue USD 254.3 million [V-snippet: https://www.semrush.com/news/241366-semrush-announces-fourth-quarter-and-full-year-2022-financial-results/]. PASS.
- Founding year: 2008 [V-open: https://en.wikipedia.org/wiki/Semrush, accessed 2026-12-20, infobox "founded 2008"].
- Primary job: analyze and measure (marketing visibility and SEO). Create is a side module.
- Verdict: OUT. Fails C2: the self-description is measurement and visibility, not creation of an artifact. The writing tool is a sub-feature, so the primary value does not rest on artifacts.

### 4.2 ProWritingAid (proofreading-software, #3)
- Vendor and official URL: ProWritingAid, https://prowritingaid.com/ [V-open: https://prowritingaid.com/, accessed 2026-12-20].
- Delivery: browser (Web Editor) and desktop apps. Browser delivery confirmed by the Web Editor help article [V-open: https://help.prowritingaid.com/article/301-how-do-i-export-documents-from-the-web-editor, accessed 2026-12-20].
- C2 self-description (verbatim, homepage meta description): "Plan, write, edit, and publish with the complete toolkit for storytellers." Homepage H1: "Draft Freely, Edit Wisely" [V-open: https://prowritingaid.com/, accessed 2026-12-20]. Creation verbs (write, edit) applied to text. PASS.
- C3 export: the Web Editor export is described: open the document, use Menu, then Export [V-open: https://help.prowritingaid.com/article/301-how-do-i-export-documents-from-the-web-editor, accessed 2026-12-20]. The .docx format for new documents is from the search summary of the same article [V-snippet: same URL]. PASS.
- C1 cross-industry: the self-description targets storytellers and writers. Cross-industry use is not shown. FAIL or unclear; this is a writer segment.
- C4 incumbent: no Wayback snapshot for 2022. The API returns a closest snapshot of 2023-06-09 [V-meta: https://archive.org/wayback/available?url=prowritingaid.com/pricing&timestamp=20220601, accessed 2026-12-20; snapshot http://web.archive.org/web/20230609021017/https://prowritingaid.com/pricing], which is outside 2022. A third-party March 2022 comparison gives monthly, annual and lifetime prices [V-snippet: search result, URL not captured; third-party, treat with caution]. UNVERIFIED for the official 2022 pricing page.
- C5 minimum evidence: no press release or filing found for 2022 [UNVERIFIED]. The company's about page says it is an independent software company [V-snippet: https://prowritingaid.com/about-us].
- Founding year: UNVERIFIED. A third-party snippet gives 2011 under the name Orpheus Technology [V-snippet, not opened].
- Primary job: create (text: write and edit).
- Verdict: BORDERLINE. Passes T1 and T2 clearly, which is the strongest case in this set. It does not pass C1 on cross-industry evidence (writers and storytellers), and C4 and C5 cannot be documented for mid-2022. Under the strict brief it does not meet all criteria.

### 4.3 Google Workspace (note-taking-software, #1)
- Vendor and official URL: Google (Google Workspace), https://workspace.google.com/ [V-open: https://workspace.google.com/, accessed 2026-12-20].
- Delivery: browser/cloud suite plus mobile apps; cloud SaaS.
- C2 self-description: homepage H1 "The better way to work". Homepage meta description: "Learn how the suite of secure, online tools from Google Workspace empowers teams of all sizes to do their best work." [V-open: https://workspace.google.com/, accessed 2026-12-20]. No creation verb applied to an artifact at product level. FAIL. The Docs sub-product self-describes as "You can create, find, and download files like: Documents, Spreadsheets, Presentations, Forms, Videos" [V-open: https://support.google.com/docs/answer/49114?hl=en, accessed 2026-12-20], which is a creation statement for Docs only.
- C3 export: Docs download to PDF and Word: File, then Download, then format [V-snippet: https://support.google.com/docs/answer/49114?hl=en; format steps from community and help results, accessed 2026-12-20]. Publish to web: File, then Share, then Publish to web [V-snippet: search summary of Google community threads]. PASS for Docs.
- C1 cross-industry: "teams of all sizes" [V-open: https://workspace.google.com/]. Industries not checked. PASS*.
- C4 incumbent: no Wayback snapshot for 2022. The closest is 2023-12-21 [V-meta: https://archive.org/wayback/available?url=workspace.google.com/pricing&timestamp=20220601, accessed 2026-12-20; snapshot http://web.archive.org/web/20231221073511/https://workspace.google.com/pricing]. Paid Workspace in 2022 is implied by the Alphabet FY2022 filing, which is not broken out for Workspace in the search summary [V-snippet: https://www.sec.gov/Archives/edgar/data/1652044/000165204423000016/goog-20221231.htm; UNVERIFIED for a Workspace-specific 2022 figure]. UNVERIFIED for the 2022 pricing page.
- C5 minimum evidence: Alphabet FY2022 10-K, filed 2023-02-03 [V-snippet: https://www.sec.gov/Archives/edgar/data/1652044/000165204423000016/goog-20221231.htm]. Workspace not separated in the revenue line. PARTIAL.
- Founding year: 2006 [V-open: https://en.wikipedia.org/wiki/Google_Workspace, accessed 2026-12-20; article category "Internet properties established in 2006"].
- Primary job: coordinate, store and communicate (suite). Docs is the creation piece, not separable under the perimetro.
- Verdict: OUT. The product is a suite, and the perimetro excludes suites where the product cannot be isolated. Docs passes T2, but the product-level self-description does not pass T1.

### 4.4 Notion (note-taking-software, #5, included by the Notion preference rule)
- Vendor and official URL: Notion Labs (Notion), https://www.notion.com/ [V-open: https://www.notion.com/, accessed 2026-12-20].
- Delivery: browser, desktop and mobile apps; cloud SaaS. Browser export and app use confirmed by the help page [V-open: https://www.notion.com/help/export-your-content, accessed 2026-12-20].
- C2 self-description: homepage H1 "A shared brain for your team and agents." Homepage meta description: "Notion is where your company’s knowledge and context lives so your team and agents can get more done, faster." [V-open: https://www.notion.com/, accessed 2026-12-20]. No creation verb applied to an artifact. FAIL (strict reading of T1).
- C3 export: the help page covers export of a page to PDF, Markdown, CSV and HTML (workspace export) [V-open: https://www.notion.com/help/export-your-content, accessed 2026-12-20; the format list is from the search summary of the same page, V-snippet]. Note: the help article says workspace PDF export is being removed, rolling out until 2026-08-31 [V-snippet: same URL]. PASS (single-page PDF and Markdown remain).
- C1 cross-industry: the help page navigation lists Enterprise, Small businesses, Startups segments [V-open: https://www.notion.com/help/export-your-content, accessed 2026-12-20]. Industries not checked. PARTIAL to PASS*.
- C4 incumbent: no Wayback snapshot for 2022. Closest is 2024-11-16 [V-meta: https://archive.org/wayback/available?url=notion.com/pricing&timestamp=20220601, accessed 2026-12-20; snapshot http://web.archive.org/web/20241116224846/https://www.notion.com/pricing]. Paid plans are described on the pricing page today. Paid plans in mid-2022 UNVERIFIED.
- C5 minimum evidence: no official 2022 release found. A 2020 raise at a USD 2 billion valuation, reported by TechCrunch [V-snippet: https://techcrunch.com/2020/04/01/notion-hits-2-billion-valuation-in-new-raise/]. Not a 2022 item. PARTIAL.
- Founding year: 2013 [V-open: https://en.wikipedia.org/wiki/Notion_(productivity_software), accessed 2026-12-20, "founded in 2013"].
- Primary job: store and coordinate (team knowledge base, docs and tasks).
- Verdict: BORDERLINE. The known borderline case. Passes T2 cleanly. Fails T1 on the self-description ("shared brain", "knowledge and context"), so under the strict brief it is not IN. Mid-2022 pricing and an official 2022 item are not verified.

### 4.5 Lucidspark (whiteboard-software, #1)
- Vendor and official URL: Lucid Software, product Lucidspark. Official URL https://lucid.co/lucidspark was not reachable: curl returned HTTP 403 "Access Denied" for https://lucid.co/, https://lucidspark.com/ and https://lucid.co/lucidspark/, and WebFetch reports that lucid.co does not resolve from this session [UNVERIFIED: access blocked; this is the vendor's own domain, not a guess of another site].
- Delivery: browser/cloud web app. Share link and Export features described in the help center [V-snippet: help.lucid.co article, found by search; URL not opened]; community thread opened [V-open: https://community.lucid.co/product-questions-3/lucidspark-export-to-multi-page-pdf-with-embedded-links-6412, accessed 2026-12-20].
- C2 self-description: UNVERIFIED. The 2020 launch wording is a "cloud-based virtual whiteboard where teams can work together in real-time" [V-snippet: https://spectrumequity.com/news/lucid-launches-virtual-whiteboard-application-lucidspark-extending-its-visual-collaboration-suite]. That wording has no creation verb applied to an artifact; treated as FAIL on available evidence, flagged UNVERIFIED on the current homepage.
- C3 export: the help center lists PDF, JPEG, PNG and SVG under Export in the More menu [V-snippet: help.lucid.co article, URL not captured]. A multi-page PDF workaround is described in the community thread [V-open: https://community.lucid.co/product-questions-3/lucidspark-export-to-multi-page-pdf-with-embedded-links-6412, accessed 2026-12-20]. PASS.
- C1 cross-industry: UNVERIFIED (homepage blocked, customer list not read).
- C4 incumbent: no Wayback snapshot for lucidspark.com/pricing [V-meta: https://archive.org/wayback/available?url=lucidspark.com/pricing&timestamp=20220601, accessed 2026-12-20; empty result]. UNVERIFIED.
- C5 minimum evidence: PR Newswire release, August 2022, Slack apps for Lucidspark and Lucidchart, with enterprise rollout across workspaces [V-snippet: https://prnewswire.com/news-releases/lucid-software-broadens-enterprise-offerings-with-enhanced-slack-apps-for-lucidspark-and-lucidchart-301599512.html]. PASS.
- Founding year: UNVERIFIED (Wikipedia pages for Lucid Software returned not found).
- Primary job: coordinate (visual collaboration and whiteboarding).
- Verdict: BORDERLINE, leaning OUT. C1 and C2 cannot be checked on the vendor's current site, and the only self-description found ("virtual whiteboard ... work together") points to coordination. Re-run this product once lucid.co is allowed in the session network.

### 4.6 Miro (whiteboard-software, #8, included by the Miro preference rule)
- Vendor and official URL: Miro, https://miro.com/ [V-open: https://miro.com/, accessed 2026-12-20].
- Delivery: browser/cloud SaaS.
- C2 self-description: homepage H1 "Human collaboration at the speed of AI". Homepage meta description: "Speed up product development from ideation to launch. Align teams, break tool silos and ship what customers need in one AI-powered visual platform." [V-open: https://miro.com/, accessed 2026-12-20]. The verbs are speed up, align and ship, with no creation verb applied to an artifact. FAIL.
- C3 export: "Save as PDF" and image export from the Board menu [V-snippet: https://help.miro.com/hc/en-us/articles/360017572754-How-to-export-your-board; page returned HTTP 403 to curl, search summary used]. Sources conflict on PNG; not relied on. Public link via Share and "Anyone with the link" [V-snippet: https://help.miro.com/hc/en-us/articles/360017730813-Sharing-Boards-and-Inviting-Collaborators]. PASS.
- C1 cross-industry: the 2022 Series C release names customers Cisco, Dell, Deloitte, HP, Kaiser Permanente, Liberty Mutual and Okta [V-snippet: https://miro.com/newsroom/miro-series-c, search summary; per Built In Austin coverage of the same round, https://www.builtinaustin.com/2022/01/05/miro-raises-400m-series-c-hiring]. Spans technology, health and finance. PASS.
- C4 incumbent: Wayback API returned HTTP 403 upstream error for miro.com/pricing [V-meta: https://archive.org/wayback/available?url=miro.com/pricing&timestamp=20220601, accessed 2026-12-20]. UNVERIFIED.
- C5 minimum evidence: Series C release, 2022-01-05, USD 400 million at USD 17.5 billion valuation [V-snippet: https://miro.com/newsroom/miro-series-c]; Built In Austin coverage [V-snippet: https://www.builtinaustin.com/2022/01/05/miro-raises-400m-series-c-hiring]. PASS.
- Founding year: UNVERIFIED. The Wikipedia title "Miro Company" is an unrelated game manufacturer, so it was not used.
- Primary job: coordinate (visual collaboration across teams).
- Verdict: OUT. Passes C1, C3 and C5, but the self-description is about speed, alignment and shipping, not creating an artifact. Primary job is coordination.

### 4.7 monday.com (project-management-software, #1, listed as "Monday AI Work Platform")
- Vendor and official URL: monday.com, https://monday.com/ [V-open: https://monday.com/, accessed 2026-12-20].
- Delivery: cloud SaaS, browser and mobile apps.
- C2 self-description: homepage H1 "The AI workspace for people and agents". Homepage meta description: "Get more work done with AI agents that work side by side with your people. Execute, manage, and operate together on one AI Workspace to drive business results." [V-open: https://monday.com/, accessed 2026-12-20]. FAIL.
- C3 export: Board export to Excel (three-dot menu, More actions, Export board to Excel) and PDF export for boards and dashboards [V-snippet: https://support.monday.com/hc/en-us/articles/26989749858578-Export-from-monday-to-Excel; page returned HTTP 403 to curl]. PASS (export exists; the export is of data and reports, not a creation artifact).
- C1 cross-industry: horizontal positioning; industries not checked. PASS*.
- C4 incumbent: Wayback snapshot http://web.archive.org/web/20220601142436/https://monday.com/pricing/ (timestamp 2022-06-01 14:24:36) [V-meta: https://archive.org/wayback/available?url=monday.com/pricing&timestamp=20220601, accessed 2026-12-20]. Snapshot exists for the requested date; its content was not read (snapshots do not load here). PASS on existence of a 2022 listing.
- C5 minimum evidence: FY2022 Form 20-F, revenue USD 519.0 million in 2022, up 68% [V-snippet: https://www.sec.gov/Archives/edgar/data/1845338/000117891323000966/zk2329322.htm]. PASS.
- Founding year: 2012 [V-open: https://en.wikipedia.org/wiki/Monday.com, accessed 2026-12-20, infobox "founded 2012 (as dapulse)"].
- Primary job: coordinate (work management).
- Verdict: OUT. Fails C2. Work management (coordination) is the primary job, which the perimetro excludes.

### 4.8 Smartsheet (project-management-software, #2)
- Vendor and official URL: Smartsheet, https://www.smartsheet.com/ [V-open: https://www.smartsheet.com/, accessed 2026-12-20].
- Delivery: cloud SaaS.
- C2 self-description: homepage H1 "Where people and AI get work done, together". Homepage meta description: "Smartsheet is the Execution Hub where people and AI get work done together, with the governance and visibility enterprises need." [V-open: https://www.smartsheet.com/, accessed 2026-12-20]. FAIL.
- C3 export: File, then Export, then Excel or PDF [V-open: https://help.smartsheet.com/articles/770623-exporting-sheets-reports-from-smartsheet, accessed 2026-12-20; the step details are from the search summary of the same article]. PASS.
- C1 cross-industry: enterprise positioning; industries not checked. PASS*.
- C4 incumbent: Wayback snapshot http://web.archive.org/web/20220531180909/https://www.smartsheet.com/pricing (timestamp 2022-05-31 18:09:09) [V-meta: https://archive.org/wayback/available?url=smartsheet.com/pricing&timestamp=20220601, accessed 2026-12-20]. Snapshot exists; content not read. Subscription revenue in the fiscal year ended 2023-01-31 was USD 713.7 million [V-snippet: https://www.sec.gov/Archives/edgar/data/1366561/000136656123000030/smar-20230131.htm], which confirms paid subscriptions in 2022. PASS.
- C5 minimum evidence: FY2023 Form 10-K [V-snippet: https://www.sec.gov/Archives/edgar/data/1366561/000136656123000030/smar-20230131.htm]. PASS.
- Founding year: 2005 [V-open: https://en.wikipedia.org/wiki/Smartsheet, accessed 2026-12-20, infobox "founded 2005"].
- Primary job: coordinate (execution of work).
- Verdict: OUT. Fails C2. Exported sheets are work data, not creative artifacts.

### 4.9 Homebase (team-communication-software, #2)
- Vendor and official URL: Homebase, https://www.joinhomebase.com/ [V-open: https://www.joinhomebase.com/, accessed 2026-12-20; the homepage redirects from joinhomebase.com]. The Wikipedia entry for "Homebase (software company)" was read for the founding year (see below).
- Delivery: cloud SaaS with a mobile app ("one easy app") [V-open: https://www.joinhomebase.com/, accessed 2026-12-20].
- C2 self-description: homepage meta description: "Build schedules, track time, run payroll and hire in one easy app. 150,000+ small businesses use Homebase to manage hourly teams." Homepage H1: "Schedule. Manage. Pay. All from one easy app." [V-open: https://www.joinhomebase.com/, accessed 2026-12-20]. "Build" is applied to schedules. A work schedule is an operational record, not a creative artifact of the kind listed in the perimetro. BORDERLINE on the verb, FAIL on the artifact type.
- C3 export: timesheets download as CSV, Download or Export in the upper right of the Timesheets tab [V-snippet: https://support.joinhomebase.com/hc/en-us/articles/235007248-Exporting-Timesheets-for-Payroll; page returned HTTP 401 to curl]. Schedule export to a printable PDF is on the free schedule maker tool: "Export to PDF ... Download a clean landscape PDF in one step" [V-open: https://www.joinhomebase.com/schedule-maker-tool, accessed 2026-12-20]. PARTIAL: the PDF export belongs to a free standalone tool, not the core product.
- C1 cross-industry: "150,000+ small businesses" across hourly teams [V-open: https://www.joinhomebase.com/, accessed 2026-12-20]. Industries not checked. PARTIAL.
- C4 incumbent: Wayback API returned HTTP 403 upstream error for joinhomebase.com/pricing [V-meta: https://archive.org/wayback/available?url=joinhomebase.com/pricing&timestamp=20220601, accessed 2026-12-20]. UNVERIFIED.
- C5 minimum evidence: 2021 Series C of USD 71 million, BusinessWire, 2021-07-29 [V-snippet: https://www.businesswire.com/news/home/20210729005066/en]. Outside 2022. No 2022 item found. PARTIAL.
- Founding year: 2014 [V-open: https://en.wikipedia.org/wiki/Homebase_(software_company), accessed 2026-12-20, "founded in 2014"].
- Primary job: coordinate and pay (workforce scheduling, time tracking, payroll).
- Verdict: OUT. Workforce management and payroll are the primary job. The schedule is an operational record, and the only PDF export is on a free side tool.

### 4.10 7shifts (team-communication-software, #3)
- Vendor and official URL: 7shifts, https://www.7shifts.com/ [V-open: https://www.7shifts.com/, accessed 2026-12-20].
- Delivery: cloud SaaS, web and mobile.
- C1 cross-industry: FAIL. The homepage meta description is "Restaurant Scheduling, Payroll, and Retention tools in one app" [V-open: https://www.7shifts.com/, accessed 2026-12-20]. Restaurant-only, so vertical.
- C2 self-description: "Make team communication, tip management, and labor compliance easy." [V-open: https://www.7shifts.com/, accessed 2026-12-20]. The creation verb is applied to team communication, not to an artifact. FAIL.
- C3 export: reports export as CSV (Export CSV buttons under Reports) [V-snippet: https://kb.7shifts.com/hc/en-us/articles/4417504768915-Scheduled-Hours-Wages-Report; page returned HTTP 403 to curl]. These are operational data, not creation artifacts. FAIL on the artifact sense of T2.
- C4 incumbent: Wayback snapshot http://web.archive.org/web/20220602164134/https://www.7shifts.com/pricing (timestamp 2022-06-02 16:41:34) [V-meta: https://archive.org/wayback/available?url=7shifts.com/pricing&timestamp=20220601, accessed 2026-12-20]. Snapshot exists; content not read. PASS on existence.
- C5 minimum evidence: USD 80 million Series C, February 2022, led by SoftBank Vision Fund 2 [V-snippet: https://www.restaurantdive.com/news/7shifts-raises-80m-to-grow-workforce-management-tech/618699]. PASS.
- Founding year: 2014 [V-open: https://en.wikipedia.org/wiki/7shifts, accessed 2026-12-20, infobox "founded 2014"].
- Primary job: coordinate (restaurant scheduling and labor).
- Verdict: OUT. Fails C1 outright (vertical, restaurants), fails C2, and its exports are operational data.

## 5. Summary table

| Product | Capterra category | Delivery | C1 | C2 | C3 | C4 | C5 | Primary job | Verdict | One-line reason |
|---|---|---|---|---|---|---|---|---|---|---|
| Semrush | proofreading-software (#2) | Browser/cloud SaaS | PARTIAL (marketing functions across sectors) | FAIL ("grow and measure brand visibility") | PARTIAL (Word add-on; "Export to DOC" for brief, snippet) | PASS (snapshot 2022-10-25; FY2022 10-K subscriptions) | PASS (FY2022 10-K, snippet) | Analyze/measure | OUT | Self-description is measurement; writing is a sub-feature |
| ProWritingAid | proofreading-software (#3) | Browser Web Editor + desktop | FAIL/unclear (storytellers and writers) | PASS ("Plan, write, edit, and publish") | PASS (Web Editor export, .docx) | UNVERIFIED (no 2022 snapshot; closest 2023-06-09) | UNVERIFIED (no press release found) | Create (text) | BORDERLINE | Strongest T1 and T2 case here, but writer-only market and no verified 2022 pricing or press item |
| Google Workspace | note-taking-software (#1) | Browser/cloud suite + mobile | PASS* ("teams of all sizes") | FAIL at product level ("The better way to work"); Docs self-describes as creating files | PASS for Docs (download PDF/Word) | UNVERIFIED (no 2022 snapshot; closest 2023-12-21) | PARTIAL (FY2022 Alphabet 10-K, Workspace not split) | Coordinate, store, communicate | OUT | Suite not isolable (perimetro exclusion); product self-description fails T1 |
| Notion | note-taking-software (#5, preferred) | Browser/desktop/mobile | PARTIAL to PASS* (Enterprise, SMB, Startups) | FAIL ("A shared brain for your team and agents") | PASS (PDF, Markdown, CSV, HTML) | UNVERIFIED (no 2022 snapshot; closest 2024-11-16) | PARTIAL (2020 raise, TechCrunch; no 2022 official item) | Store and coordinate | BORDERLINE | Known borderline: T2 clean, T1 fails on "shared brain" wording |
| Lucidspark | whiteboard-software (#1) | Browser/cloud web app | UNVERIFIED (vendor site blocked) | UNVERIFIED (homepage blocked; 2020 wording "virtual whiteboard" fails T1) | PASS (PDF, JPEG, PNG, SVG; help snippet) | UNVERIFIED (no snapshot) | PASS (Aug 2022 PR Newswire, snippet) | Coordinate (visual collaboration) | BORDERLINE (leans OUT) | Current vendor page blocked; available wording points to coordination |
| Miro | whiteboard-software (#8, preferred) | Browser/cloud SaaS | PASS (Cisco, Dell, Deloitte, HP, Kaiser, Liberty Mutual, Okta; snippet) | FAIL ("Speed up", "Align", "ship": no artifact creation verb) | PASS (PDF and image export; PNG conflicting) | UNVERIFIED (Wayback API 403) | PASS (Series C release 2022-01-05, snippet) | Coordinate | OUT | Self-description is speed and alignment, not creating an artifact |
| monday.com | project-management-software (#1) | Cloud SaaS | PASS* | FAIL ("Get more work done", "Execute, manage, and operate") | PASS (Excel and PDF export, snippet) | PASS (snapshot 2022-06-01 14:24:36) | PASS (FY2022 20-F, snippet) | Coordinate | OUT | Work management; coordination is the primary job |
| Smartsheet | project-management-software (#2) | Cloud SaaS | PASS* (enterprise) | FAIL ("Execution Hub ... get work done together") | PASS (Excel and PDF export, help center) | PASS (snapshot 2022-05-31; FY2023 10-K subscriptions) | PASS (FY2023 10-K, snippet) | Coordinate | OUT | Execution tool; exports are work data, not artifacts |
| Homebase | team-communication-software (#2) | Cloud SaaS + mobile | PARTIAL (150,000+ SMBs, hourly teams) | BORDERLINE ("Build schedules"; schedule is not a creative artifact) | PARTIAL (timesheet CSV; schedule PDF on free tool) | UNVERIFIED (Wayback API 403) | PARTIAL (2021 Series C; no 2022 item) | Coordinate and pay | OUT | Workforce scheduling and payroll; schedule is an operational record |
| 7shifts | team-communication-software (#3) | Cloud SaaS (web and mobile) | FAIL (restaurants only) | FAIL ("Make team communication ... easy") | FAIL (CSV reports are operational data) | PASS (snapshot 2022-06-02) | PASS (Series C Feb 2022, snippet) | Coordinate (restaurant labor) | OUT | Vertical restaurant labor tool; fails C1 outright |

Count: IN 0, BORDERLINE 3 (ProWritingAid, Notion, Lucidspark), OUT 7 (Semrush, Google Workspace, Miro, monday.com, Smartsheet, Homebase, 7shifts).

Reading of the result: no product meets all five criteria on the evidence. The three borderline cases are the writing tool, the knowledge base and the whiteboard. Every OUT verdict is driven by C2 (no creation verb applied to an artifact in the vendor's own words) or by C1 (vertical market), not by delivery. The result is consistent with the perimetro: the definition excludes coordination, communication and storage products as the perimetro states, and it does not depend on Canva, which was excluded from this list by rule a.

## 6. Deviations from the protocol

1. Grammar slug: grammar-checker-software returned HTTP 308 to /proofreading-software/. The redirect target was used as the grammar category. Writing-software was not tried.
2. Product list source: positions and names come from the JSON-LD ItemList in each page, not from the visible list. The first 10 per category are the first 10 positions. The JSON-LD was complete at positions 1 to 25.
3. Preference rules applied: Notion (note-taking) and Miro (whiteboard) were included in place of the second eligible product in those categories (Basecamp and Zoom Workplace respectively).
4. Duplicate: Lucidspark appears in whiteboard and team communication. It was counted once, and team communication took the next eligible products (Homebase and 7shifts).
5. Semrush and Google Workspace are included under rules a and b as written. The perimetro treats suites as excluded; this is shown in the verdicts, not in the selection.
6. Wayback: the availability API returns the closest snapshot to the date, which may fall outside 2022. Closest snapshots for Google Workspace (2023-12-21), ProWritingAid (2023-06-09) and Notion (2024-11-16) are not 2022 listings and are not counted as C4 evidence. Lucidspark returned no snapshot. Miro and Homebase returned HTTP 403 upstream errors from the API.
7. Blocked sources: lucid.co (Lucidspark homepage) returned HTTP 403 and does not resolve through WebFetch from this session. Several help-center pages (Miro export, monday export, Homebase timesheets, 7shifts KB) returned 401 or 403 to curl. Their content is marked V-snippet and rests on search summaries.
8. Wayback snapshot contents were not read (snapshots do not load here, as the brief notes). C4 "PASS" for monday, Smartsheet, 7shifts and Semrush means a snapshot exists for 2022; it does not verify the page content.
9. Founding years: Miro and Lucid could not be verified. The Wikipedia "Miro Company" page is an unrelated game company and was not used. The Wikipedia "Homebase" title is a different company (UK DIY chain); the software company page was used instead. ProWritingAid's 2011 date is from a third-party snippet only and is UNVERIFIED.
10. Limit of C1: cross-industry evidence was taken from homepage wording, positioning, or (for Miro) a press release naming customers. Full customer lists were not read for any product except Miro. C1 entries marked PASS* are not verified against customer data.
11. Sponsored placements: none found in the listing pages; the check was a text search for "sponsored", not a review of ad slots.
12. Tool calls: about 50 in total, within the brief's range.

## 7. Open items for M1

- Re-run Lucidspark once lucid.co is allowed in the session network, to read its homepage self-description and customer list. Verdict may move from BORDERLINE to OUT on C2 if the current wording has no creation verb.
- Verify the Wayback 2022 pricing snapshots for Semrush (2022-10-25 is not mid-year), Miro and Homebase (API returned 403).
- Open the Miro and monday.com export help pages from a browser to convert V-snippet labels to V-open.
- ProWritingAid founding year and a 2022 press item are still missing for C4 and C5.
- Google Workspace: confirm a Workspace-specific 2022 revenue or subscription statement in the Alphabet FY2022 10-K before treating C5 as PASS.
