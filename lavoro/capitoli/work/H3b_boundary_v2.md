# H3b boundary test v2: Stage A rows 3, 5, 9, 11, 13 to 20

Date of work: 2026-12-20. Worker: H3b (manager M1). Protocol: `lavoro/capitoli/work/boundary_protocol_v2.md`. Access date for all web evidence: 2026-12-20.

Labels: `[V-open: URL, accessed 2026-12-20]` page opened and read. `[V-meta: URL, accessed 2026-12-20]` index or bibliographic metadata only. `[V-snippet: URL]` read only in a search result or summary. `[v1]` evidence reused from H2_boundary_A.md or H3_boundary_B.md, re-checked where marked. `UNVERIFIED: reason`.

Criteria cells: PASS, PASS* (positioning horizontal, customer industries not checked), PARTIAL, FAIL, BORDERLINE, UNVERIFIED.

## 0. Sample and what failed

Sample: the 12 products in protocol Stage A rows 3, 5, 9, 11, 13 to 20, taken from the Capterra "Most Reviews" lists in the protocol. The category lists were not fetched again in this run. Positions below are the protocol's positions.

What failed or limited the run:

- Wayback availability API: client timeout (5 seconds) on three attempts for the pricing pages of Dropbox, Basecamp, Evernote, Zoom, Webex, Atlassian Jira and Asana. Those C4 cells are UNVERIFIED because the query failed, not because a snapshot is absent. Miro returned an upstream 403, as in v1. Slack and Trello returned snapshots on the first attempt.
- webex.com (homepage and help pages) returned HTTP 403 to curl. Webex C2 is UNVERIFIED.
- help.evernote.com returned a Cloudflare challenge (403). Evernote export evidence comes from search snippets.
- Several vendor help URLs returned 404 (Dropbox help, Atlassian Jira and Trello help, Asana developer docs). Their evidence comes from search snippets.
- Zoom: zoom.com and zoom.us product URLs returned the Zoom 404 page. The homepage at zoom.com was read.
- Asana CIK: my first guess (1651562) belongs to Coursera. The EDGAR company search returned 1477720 for Asana, Inc. Filings used are from CIK 1477720.
- Atlassian FY2022 10-K was not located in the EDGAR submissions file. The FY2026 10-K is used as the C5 filing, labelled.
- Wikipedia "Miro (company)" is an unrelated company (founded 1936, Paris). Not used.
- Reused from v1 and re-checked today: Google Workspace, Miro, Semrush. Homepage wording is unchanged.

## 1. Product blocks

### 1.1 Google Workspace (presentation #1; note-taking #1; team communication #1). Reused from v1, re-checked.

- Vendor and URL: Google, https://workspace.google.com/ [V-open: https://workspace.google.com/, accessed 2026-12-20].
- Delivery: browser SaaS suite, with mobile apps.
- C1: PASS*. Meta: "empowers teams of all sizes to do their best work" [V-open: same URL].
- C2: FAIL. H1 "The better way to work" [V-open: same URL]. No creation verb applied to an artifact at product level.
- C3: PASS for Docs. Download to PDF and Word, and publish to web [v1: V-snippet, https://support.google.com/docs/answer/49114?hl=en].
- C4: UNVERIFIED. The closest snapshot is 2023-12-21, outside 2022 [v1: V-meta, https://archive.org/wayback/available?url=workspace.google.com/pricing&timestamp=20220601].
- C5: PARTIAL. Alphabet FY2022 10-K, Workspace not split out [v1: V-snippet, https://www.sec.gov/Archives/edgar/data/1652044/000165204423000016/goog-20221231.htm].
- Founding: 2006 [v1: V-open, https://en.wikipedia.org/wiki/Google_Workspace].
- Creation component: Docs and Slides. One line only.
- Primary job: coordinate, store and communicate.
- Verdict: OUT. Suite, which the perimetro excludes as a unit. Product self-description fails T1.

### 1.2 Dropbox (video editing #1)

- Vendor: Dropbox, Inc. (SEC CIK 0001467623). URL: https://www.dropbox.com/.
- Delivery: browser SaaS plus desktop client. Client use is UNVERIFIED beyond the homepage.
- Homepage title and meta: "Easily store, sync, sign, and share your files from any device" [V-open: https://www.dropbox.com/, accessed 2026-12-20]. H1 "Less uploading. Less explaining. More doing." [V-open: same].
- C1: PASS*. The business page says "Everything your business needs to work efficiently" [V-open: https://www.dropbox.com/business, accessed 2026-12-20]. Industries not checked.
- C2: FAIL. The self-description is store, sync, sign and share. Video appears only in the Replay product, below.
- C3: PASS by letter. Share links and export are described in the homepage wording and the Replay export help; comments export to CSV, JSON, XML and plain text [V-snippet: https://help.dropbox.com/view-edit/dropbox-replay-feedback]. No export of an edited artifact was found.
- C4: UNVERIFIED. Wayback timeout (three attempts).
- C5: PASS. FY2022 10-K, filed 2023-02-23, accession 0001467623-23-000012 [V-meta: https://data.sec.gov/submissions/CIK0001467623.json, accessed 2026-12-20].
- Founding: 2007 [V-open: https://en.wikipedia.org/wiki/Dropbox, infobox "May 2007"; accessed 2026-12-20].
- Creation component: Dropbox Replay is a review tool (video, image, audio, PDF markup). Dropbox has no native annotated PDF report [V-snippet: https://dropbox-replay.canny.io/community/p/export-pdf-reports-for-version-history-proof-tracking]. One line only.
- Primary job: store and share.
- Verdict: OUT. Failed C2. The main product stores and shares files; the video tool is review, not creation.

### 1.3 Miro (prototyping #1). Reused from v1, re-checked.

- Vendor and URL: Miro, https://miro.com/ [V-open: https://miro.com/, accessed 2026-12-20].
- Delivery: browser SaaS.
- Homepage title "AI Innovation Workspace | Miro". Meta: "Speed up product development from ideation to launch. Align teams, break tool silos, and ship what customers need in one AI-powered visual platform." H1 "Human collaboration at the speed of AI" [V-open: https://miro.com/, accessed 2026-12-20].
- C1: PASS (customer names in the 2022 Series C release: Cisco, Dell, Deloitte, HP, Kaiser Permanente, Liberty Mutual, Okta) [v1: V-snippet, https://miro.com/newsroom/miro-series-c].
- C2: FAIL. Speed, align and ship. No creation verb applied to an artifact.
- C3: PASS. PDF and image export; public link via "Anyone with the link" [v1: V-snippet, https://help.miro.com/hc/en-us/articles/360017572754-How-to-export-your-board].
- C4: UNVERIFIED. Wayback upstream 403 [V-meta: https://archive.org/wayback/available?url=miro.com/pricing&timestamp=20220601, accessed 2026-12-20].
- C5: PASS. Series C release, 2022-01-05, USD 400 million [v1: V-snippet, https://miro.com/newsroom/miro-series-c].
- Founding: 2011 [v1: V-snippet, Miro newsroom].
- Creation component: diagrams and boards. One line only.
- Primary job: coordinate (visual collaboration).
- Verdict: OUT. Self-description fails T1 on speed and alignment.

### 1.4 Semrush (proofreading #2). Reused from v1, re-checked.

- Vendor and URL: Semrush, https://www.semrush.com/ [V-open: https://www.semrush.com/, accessed 2026-12-20].
- Delivery: browser SaaS.
- Homepage meta: "Semrush is the leading platform to grow and measure brand visibility across AI search, SEO, PPC, social, and more." H1 "Be found and chosen everywhere search happens" [V-open: same URL].
- C1: PARTIAL (marketing and SEO functions across sectors; customer industries not checked).
- C2: FAIL. Measurement and visibility, no creation verb applied to an artifact.
- C3: PARTIAL. SEO Writing Assistant Word add-on [v1: V-snippet, https://www.semrush.com/news/243204-microsoft-word-add-on-now-available-for-seo-writing-assistant/].
- C4: PASS. Snapshot exists at 2022-10-25 (not mid-year) [v1: V-meta, https://archive.org/wayback/available?url=semrush.com/pricing&timestamp=20220601; snapshot http://web.archive.org/web/20221025165557/https://www.semrush.com/pricing/]. Snapshot content not read.
- C5: PASS. FY2022 10-K [v1: V-snippet, https://www.sec.gov/Archives/edgar/data/1831840/000162828023008111/semr-20221231.htm].
- Founding: 2008 [v1: V-open, https://en.wikipedia.org/wiki/Semrush].
- Creation component: writing assistant, a sub-feature. One line only.
- Primary job: analyze and measure.
- Verdict: OUT. Failed C2. Measurement is the main job.

### 1.5 Basecamp (project management #2; note-taking #2)

- Vendor: 37signals LLC (trading as Basecamp). URL: https://basecamp.com/.
- Delivery: browser SaaS. Desktop and mobile apps not checked.
- Homepage meta: "Basecamp puts everything you need to get work done in one place. It's the calm, organized way to manage projects, work with clients, and communicate company-wide." H1 "Manage any project, coordinate every team. Master your company with Basecamp." [V-open: https://basecamp.com/, accessed 2026-12-20].
- C1: PASS* (general project work; industries not checked).
- C2: FAIL. "Get work done", "manage projects", "coordinate every team". No creation verb applied to an artifact.
- C3: PARTIAL. Account export as an HTML backup with files, downloadable as a zip, valid three days [V-snippet: https://basecamp.com/help/guides/account/exports, accessed 2026-12-20 via search summary]. The export is a backup, not one artifact.
- C4: UNVERIFIED. Wayback timeout (three attempts).
- C5: PASS (snippets). Company renamed back to 37signals on 2022-05-03 [V-snippet: https://daringfireball.net/linked/2022/05/03/37signals]. Basecamp 4 press release, 2022-09-27 [V-snippet: https://www.businesswire.com/news/home/20220927005977/en/Helping-Small-Businesses-Cut-Complexity-37signals-Launches-Basecamp-4].
- Founding: 1999 [V-open: https://en.wikipedia.org/wiki/Basecamp_(software), infobox].
- Creation component: none material (documents and messages are secondary).
- Primary job: coordinate.
- Verdict: OUT. Failed C2. Project coordination is the main job.

### 1.6 Evernote Teams (note-taking #3)

- Vendor: Evernote Corporation, acquired by Bending Spoons (announced 2022-11-16, completed 2023-01-03) [V-snippet: https://techcrunch.com/2022/11/16/bending-spoons-acquires-evernote-marking-the-end-of-an-era/; completion date V-snippet: https://www.willkie.com/news/2023/01/willkie-advises-bending-spoons-in-acquisition].
- URL: https://evernote.com/. Plans: https://evernote.com/compare-plans [V-open, accessed 2026-12-20].
- Delivery: browser and desktop apps. Export is desktop-only [V-snippet: https://help.evernote.com/hc/articles/209005557, "not possible to perform exports on Evernote Web"].
- Homepage meta: "Our note taking app helps you capture and prioritize ideas, projects and to-do lists, so nothing falls through the cracks." H1 "Your second brain" [V-open: https://evernote.com/, accessed 2026-12-20].
- C1: PASS* (individuals and teams; industries not checked).
- C2: BORDERLINE. Notes are artifacts, but the verb is "capture", applied to ideas and to-do lists. The vendor also uses "second brain", a storage metaphor.
- C3: PASS. ENEX, HTML and PDF export (desktop) [V-snippet: https://help.evernote.com/hc/articles/209005557; PDF help via search summary].
- C4: UNVERIFIED. Wayback timeout; Evernote pricing page not read.
- C5: PASS (snippets). 2022-11-16 acquisition announcement, TechCrunch [V-snippet, above].
- Founding: 2007 [V-open: https://en.wikipedia.org/wiki/Evernote, text "founded in 2007"].
- Creation component: notes. Counted under C2 above.
- Primary job: store and recall.
- Verdict: BORDERLINE (leans OUT). C2 is ambiguous. The main value is the store of notes, not their creation.

### 1.7 Zoom Workplace (whiteboard #1)

- Vendor: Zoom Video Communications (SEC CIK 0001585521). URL: https://www.zoom.com/.
- Delivery: browser and desktop SaaS.
- Homepage title "One platform to connect | Zoom". Meta: "Modernize workflows with Zoom's trusted collaboration tools: including video meetings, Zoom Chat, VoIP phone, webinars, whiteboard, contact center, and events." [V-open: https://www.zoom.com/, accessed 2026-12-20].
- C1: UNVERIFIED (industries not checked; horizontal wording).
- C2: FAIL. "One platform to connect", meetings and telephony. No creation verb applied to an artifact.
- C3: PASS. Whiteboard export to PDF and PNG via the web portal [V-snippet: https://community.zoom.com/t5/Zoom-Whiteboard/I-wish-we-could-save-a-whiteboard-as-a-pdf-and-import-a-pdf-ppt/m-p/86217; export steps via search summary; desktop support inconsistent].
- C4: UNVERIFIED. Wayback timeout.
- C5: PASS. FY2022 10-K (fiscal year ended 2022-01-31), filed 2022-03-07, accession 0001585521-22-000037 [V-meta: https://data.sec.gov/submissions/CIK0001585521.json, accessed 2026-12-20].
- Founding: 2011 [V-open: https://en.wikipedia.org/wiki/Zoom_Video_Communications, infobox "April 21, 2011"].
- Creation component: Zoom Whiteboard (diagrams, boards). One line only.
- Primary job: communicate.
- Verdict: OUT. Suite of communication tools (the perimetro excludes video communication). C2 fails on the vendor's own wording.

### 1.8 Webex Suite (whiteboard #3; team communication)

- Vendor: Cisco Systems (SEC CIK 0000858877). Webex is not reported separately. URL: https://www.webex.com/.
- Delivery: browser and desktop SaaS.
- Homepage: UNVERIFIED. webex.com returned HTTP 403 "Access Denied" for the homepage and for the product pages tried.
- C1: UNVERIFIED (homepage blocked).
- C2: UNVERIFIED (homepage blocked).
- C3: PASS. Whiteboard export "Export to PDF" from the three-dot menu [V-snippet: https://help.webex.com/en-us/article/nytdb92/Use-the-whiteboard-in-meetings, via search summary]. PNG export not found.
- C4: UNVERIFIED. Wayback timeout.
- C5: PARTIAL. Cisco FY2022 10-K, filed 2022-09-08, accession 0000858877-22-000013 [V-meta: https://data.sec.gov/submissions/CIK0000858877.json, accessed 2026-12-20]. Webex is not split out.
- Founding: 1995 [V-open: https://en.wikipedia.org/wiki/Webex, infobox].
- Creation component: Webex Whiteboards. One line only.
- Primary job: communicate (meetings).
- Verdict: OUT. Suite sold as a unit, and the main job is meetings. C2 is UNVERIFIED because the vendor page could not be read.

### 1.9 Jira (project management #1; team communication #5)

- Vendor: Atlassian (SEC CIK 0001650372, Atlassian Corp). URL: https://www.atlassian.com/software/jira.
- Delivery: browser SaaS, with apps.
- Title "Jira | Project Management for the AI Era | Atlassian Jira". H1 "Turn plans into agent-ready tasks". Meta: "Jira brings teams together ... with AI agents that orchestrate, plan, and track projects at scale." [V-open: https://www.atlassian.com/software/jira, accessed 2026-12-20].
- C1: PASS* (software and business teams; industries not checked).
- C2: FAIL. Orchestrate, plan and track. No creation verb applied to an artifact.
- C3: PASS. Export work items to CSV, with all fields and up to 10,000 items asynchronously [V-snippet: https://support.atlassian.com/automation/kb/how-to-export-issues-from-jira-cloud-in-csv-format/, via search summary]. Word export only through third-party apps.
- C4: UNVERIFIED. Wayback timeout on atlassian.com/software/jira/pricing.
- C5: PASS. Atlassian 10-K for fiscal year ended 2026-06-30, filed 2026-08-14, accession 0001650372-26-000036 [V-meta: https://data.sec.gov/submissions/CIK0001650372.json, accessed 2026-12-20]. FY2022 10-K not retrieved.
- Founding: 2002 (Atlassian, and Jira launched 2002) [V-open: https://en.wikipedia.org/wiki/Jira_(software), "When launched in 2002"; https://en.wikipedia.org/wiki/Atlassian, infobox "2002"].
- Creation component: none material (issues and tickets are work records).
- Primary job: coordinate. The output is a coordinated task list.
- Verdict: OUT. Failed C2. The output is a coordinated task list, not an artifact that keeps value outside the software.

### 1.10 Asana (project management #3; team communication #8)

- Vendor: Asana, Inc. (SEC CIK 0001477720). URL: https://asana.com/.
- Delivery: browser SaaS, with apps.
- Title "Asana: AI Project Management Software & Agentic Workflows". Meta: "Asana is a work and project management platform where humans + agents work together. Plan projects, complete tasks, automate workflows, and govern AI actions." H1 "Supercharge your teams with AI" [V-open: https://asana.com/, accessed 2026-12-20].
- C1: PASS* (unchecked).
- C2: FAIL. "Plan projects, complete tasks, automate workflows". No creation verb applied to an artifact.
- C3: PASS. Projects export to CSV or JSON [V-snippet: https://asana.com/inside-asana/export-to-csv, via search summary; help article: https://help.asana.com/s/article/project-importing-and-exporting]. No PDF export found.
- C4: UNVERIFIED. Wayback timeout.
- C5: PASS. FY2023 10-K (fiscal year ended 2023-01-31), filed 2023-03-24, accession 0001477720-23-000012 [V-meta: https://data.sec.gov/submissions/CIK0001477720.json, accessed 2026-12-20].
- Founding: 2008 [V-open: https://en.wikipedia.org/wiki/Asana_(software), infobox "December 16, 2008"].
- Creation component: none material.
- Primary job: coordinate. The output is a task list.
- Verdict: OUT. Failed C2. Task and project coordination.

### 1.11 Slack (team communication #2)

- Vendor: Slack Technologies, owned by Salesforce since 2021 (ownership not checked in this run; labelled UNVERIFIED). URL: https://slack.com/.
- Delivery: browser and desktop SaaS, with mobile apps.
- Title "Slack | AI Work Platform & Productivity Tools". H1 "Your team and agents work together in channels". Meta: "Boost productivity and save time with Slack, the AI work platform for managing projects, automating workflows, and connecting teams securely." [V-open: https://slack.com/, accessed 2026-12-20].
- C1: PASS* (unchecked).
- C2: FAIL. Connecting teams and managing projects. No creation verb applied to an artifact.
- C3: PARTIAL. Workspace owners can export messages and file links from public channels in JSON format [V-open: https://slack.com/help/articles/201658943-Export-your-workspace-data, accessed 2026-12-20]. The export is message logs.
- C4: PASS. Snapshot exists: http://web.archive.org/web/20220601140728/https://slack.com/pricing [V-meta: https://archive.org/wayback/available?url=slack.com/pricing&timestamp=20220601, accessed 2026-12-20]. Snapshot content not read.
- C5: PARTIAL. Official help page read. No 2022 press release or filing checked.
- Founding: 2013 (public launch, August 2013) [V-open: https://en.wikipedia.org/wiki/Slack_(software)]. Company incorporation year not checked.
- Creation component: none material.
- Primary job: communicate.
- Verdict: OUT. Messaging product. The export is message logs, not artifacts.

### 1.12 Trello (team communication #3)

- Vendor: Atlassian (Trello, created 2011 by Fog Creek Software) [V-open: https://en.wikipedia.org/wiki/Trello]. URL: https://trello.com/.
- Delivery: browser SaaS, with apps.
- Title "Capture, organize, and tackle your to-dos from anywhere". H1 "Capture, organize, and tackle your to-dos from anywhere." Meta: "The ultimate tool to boost your productivity ... stay efficient with Inbox, Boards, and Planner" [V-open: https://trello.com/, accessed 2026-12-20].
- C1: PASS* (unchecked).
- C2: FAIL. Capture, organize, tackle to-dos. No creation verb applied to an artifact.
- C3: PASS, technically. Boards export to JSON and CSV from the board menu (CSV needs a Premium workspace) [V-snippet: https://support.atlassian.com/trello/docs/exporting-data-from-trello/, via search summary]. The export is board data.
- C4: PASS. Snapshot exists: http://web.archive.org/web/20220601151451/https://trello.com/pricing [V-meta: https://archive.org/wayback/available?url=trello.com/pricing&timestamp=20220601, accessed 2026-12-20]. Snapshot content not read.
- C5: PARTIAL. Wikipedia history read [V-open: https://en.wikipedia.org/wiki/Trello]. No 2022 press release or filing checked.
- Founding: 2011 [V-open, above].
- Creation component: none material.
- Primary job: coordinate (boards and cards).
- Verdict: OUT. Failed C2. The exported data is a task board, not an artifact.

## 2. Summary table

| # | Product | Category | Delivery | C1 | C2 | C3 | C4 | C5 | Primary job | Verdict | One-line reason |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 3 | Google Workspace | presentation (#1), note-taking (#1) | Browser SaaS suite | PASS* | FAIL ("The better way to work") | PASS for Docs (PDF/Word, publish to web) | UNVERIFIED (closest 2023-12-21) | PARTIAL (FY2022 10-K, Workspace not split) | Coordinate, store, communicate | OUT | Suite as a unit; product self-description fails T1; Docs and Slides are the creation parts |
| 5 | Dropbox | video editing (#1) | Browser SaaS plus desktop client | PASS* | FAIL ("store, sync, sign, and share") | PASS (share links; Replay comments CSV/JSON) | UNVERIFIED (API timeout) | PASS (FY2022 10-K, filed 2023-02-23) | Store and share | OUT | Storage and sharing product; Replay is a review tool, not creation |
| 9 | Miro | prototyping (#1) | Browser SaaS | PASS (Cisco, Dell, Deloitte and others; v1 snippet) | FAIL ("Speed up", "Align", "ship") | PASS (PDF and image export) | UNVERIFIED (upstream 403) | PASS (Series C, 2022-01-05) | Coordinate | OUT | Self-description is speed and alignment; diagrams are a secondary creation component |
| 11 | Semrush | proofreading (#2) | Browser SaaS | PARTIAL | FAIL ("grow and measure brand visibility") | PARTIAL (Word add-on) | PASS (snapshot 2022-10-25) | PASS (FY2022 10-K) | Analyze and measure | OUT | Measurement suite; writing assistant is a sub-feature |
| 13 | Basecamp | project management (#2), note-taking (#2) | Browser SaaS | PASS* | FAIL ("get work done", "manage projects") | PARTIAL (account HTML backup) | UNVERIFIED (API timeout) | PASS (rename 2022-05-03; Basecamp 4 release 2022-09-27) | Coordinate | OUT | Project coordination; export is a backup, not an artifact |
| 14 | Evernote Teams | note-taking (#3) | Desktop export; browser and apps | PASS* | BORDERLINE ("capture and prioritize ideas"; "second brain") | PASS (ENEX, HTML, PDF; desktop export) | UNVERIFIED (API timeout) | PASS (Bending Spoons acquisition, 2022-11-16) | Store and recall | BORDERLINE (leans OUT) | Notes are artifacts, but the verb is capture and the main value is storage |
| 15 | Zoom Workplace | whiteboard (#1) | Browser and desktop SaaS | UNVERIFIED | FAIL ("One platform to connect") | PASS (whiteboard PDF/PNG) | UNVERIFIED (API timeout) | PASS (FY2022 10-K, filed 2022-03-07) | Communicate | OUT | Suite of communication tools; whiteboard is one module |
| 16 | Webex Suite | whiteboard (#3), team communication | Browser and desktop SaaS | UNVERIFIED (homepage 403) | UNVERIFIED (homepage 403) | PASS (whiteboard PDF) | UNVERIFIED (API timeout) | PARTIAL (Cisco FY2022 10-K, Webex not split) | Communicate | OUT | Suite sold as a unit; main job is meetings; C2 unverified |
| 17 | Jira | project management (#1), team communication (#5) | Browser SaaS | PASS* | FAIL ("Turn plans into agent-ready tasks") | PASS (CSV export of work items) | UNVERIFIED (API timeout) | PASS (Atlassian FY2026 10-K, filed 2026-08-14) | Coordinate (task list) | OUT | Output is a coordinated task list, not an artifact that keeps value outside the software |
| 18 | Asana | project management (#3), team communication (#8) | Browser SaaS | PASS* | FAIL ("Plan projects, complete tasks") | PASS (CSV/JSON export) | UNVERIFIED (API timeout) | PASS (FY2023 10-K, filed 2023-03-24) | Coordinate (task list) | OUT | Task list tool; fails C2 |
| 19 | Slack | team communication (#2) | Browser and desktop SaaS | PASS* | FAIL ("connecting teams") | PARTIAL (JSON message export) | PASS (snapshot 2022-06-01) | PARTIAL (help page read; no 2022 item) | Communicate | OUT | Messaging product; export is message logs |
| 20 | Trello | team communication (#3) | Browser SaaS | PASS* | FAIL ("Capture, organize, and tackle your to-dos") | PASS technically (JSON/CSV board export) | PASS (snapshot 2022-06-01) | PARTIAL (Wikipedia history; no 2022 item) | Coordinate (boards and cards) | OUT | Board tool; export is board data, not artifacts |

Count: IN 0, BORDERLINE 1 (Evernote Teams), OUT 11.

Reading of the result: no product in this sample passes all five criteria. Eleven fail on C2, which tests the vendor's own creation verb. The one borderline case (Evernote Teams) fails only in ambiguity, not clearly. Every OUT verdict rests on C2 or on a primary job of communication, coordination or storage, and none rests on delivery. Google Workspace, Zoom Workplace and Webex Suite are suites. The perimetro excludes suites as units, so their verdicts do not test the definition on the product itself.

## 3. Open items for M1

- Retry the Wayback availability API for Dropbox, Basecamp, Evernote, Zoom, Webex, Jira and Asana pricing. Those C4 cells are UNVERIFIED because of timeouts.
- Open the Webex homepage and the Evernote help center from a browser. C2 for Webex and the Evernote export pages are not confirmed.
- Retrieve the Atlassian FY2022 10-K to replace the FY2026 filing for Jira C5 in the mid-2022 window.
- Check Slack's 2022 ownership and any 2022 filing (Salesforce) to close C5 for Slack.
