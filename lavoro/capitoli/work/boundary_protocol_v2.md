# Boundary test: protocol v2 (set by the CEO, 20 Dec 2026)

Why v2: the first run (H2_boundary_A.md, H3_boundary_B.md) used Capterra's default order, which puts paid "Featured Partners" first. That gave obscure or vertical products (packaging, church, signage, real estate) and 0 products IN, a sample that tests nothing. v2 uses Capterra's "Most Reviews" order, which has no paid placements, so the sample reflects the most used products in each category. Evidence collected in v1 is reused where the product is the same.

## Source and date
- Capterra (Gartner Digital Markets) category pages, order "Most Reviews": `https://www.capterra.com/<category>/?sort=most_reviews`, fetched 20 Dec 2026 with curl. Product names extracted in page order from the embedded JSON.
- The grammar-checker category redirects to proofreading-software.

## Raw lists (first 12 names, page order, 20 Dec 2026)
- graphic-design-software: Canva ; Adobe Photoshop ; Adobe Illustrator ; GIMP ; CorelDRAW Graphics Suite ; Adobe Express ; PicMonkey ; Fotor ; Figma ; Sketch ; Visme ; HoneyBook
- presentation-software: Google Workspace ; Microsoft PowerPoint ; Microsoft 365 ; Canva ; Prezi ; iSpring Suite ; Visme ; Powtoon ; Renderforest ; ONLYOFFICE Workspace ; HeyGen ; Synthesia
- video-editing-software: Dropbox ; Adobe Express ; Movavi Video Editor ; Blender ; Filmora ; Visme ; Adobe Premiere Pro ; AVS Video Editor ; Vizard ; Camtasia ; iMovie ; invideo
- website-builder-software: Google Workspace ; WordPress ; Canva ; Wix ; Squarespace ; Systeme.io ; Weebly ; Appy Pie ; GoDaddy Website Builder ; Marketing 360 ; Divi ; Bitrix24
- prototyping-software: Miro ; Adobe XD ; Figma ; Sketch ; Aha! ; Balsamiq ; Uizard ; Axure RP ; App Builder ; Marvel ; ProtoPie ; Visily
- proofreading-software: Grammarly ; Semrush ; ProWritingAid ; PerfectIt ; Grammar Checker ; Linguix ; Ginger ; Copyscape ; LanguageTool ; Reverso Context ; EmEditor ; GlobalVision
- note-taking-software: Google Workspace ; Basecamp ; Evernote Teams ; ClickUp ; Notion ; Microsoft OneNote ; Zoho Mail ; Fathom ; Aha! ; Google Keep ; Hive ; Notejoy
- whiteboard-software: Zoom Workplace ; Canva ; Webex Suite ; ClickUp ; Visio ; Wrike ; Miro ; Aha! ; Lucidspark ; Padlet ; Creately ; LiveWebinar
- project-management-software: Jira ; Basecamp ; Asana ; Clockify ; Monday AI Work Platform ; ClickUp ; Smartsheet ; Wrike ; Notion ; Toggl ; Airtable ; NetSuite
- team-communication-software: Google Workspace ; Slack ; Trello ; WhatsApp ; Jira ; Zoom Workplace ; Basecamp ; Asana ; TeamViewer ONE ; GoTo Meeting ; Microsoft Teams ; Webex Suite

## Stage A (20 products): the first 2 per category, skipping the 4 cases and Gamma and products already taken
| # | Category | Product | Worker |
|---|---|---|---|
| 1 | graphic design | Adobe Photoshop | H2b |
| 2 | graphic design | Adobe Illustrator | H2b (reuse v1) |
| 3 | presentation | Google Workspace | H3b (reuse v1) |
| 4 | presentation | Microsoft PowerPoint | H2b |
| 5 | video editing | Dropbox | H3b |
| 6 | video editing | Movavi Video Editor | H2b |
| 7 | website builder | WordPress | H2b |
| 8 | website builder | Wix | H2b |
| 9 | prototyping | Miro | H3b (reuse v1) |
| 10 | prototyping | Adobe XD | H2b (reuse v1) |
| 11 | proofreading | Semrush | H3b (reuse v1) |
| 12 | proofreading | ProWritingAid | H2b (reuse v1) |
| 13 | note-taking | Basecamp | H3b |
| 14 | note-taking | Evernote Teams | H3b |
| 15 | whiteboard | Zoom Workplace | H3b |
| 16 | whiteboard | Webex Suite | H3b |
| 17 | project management | Jira | H3b |
| 18 | project management | Asana | H3b |
| 19 | team communication | Slack | H3b |
| 20 | team communication | Trello | H3b |

## Stage B (positive control, up to 6 products)
Stage A tests the edges, but the most reviewed creation products are often desktop software. Stage B holds delivery constant: in each of the 6 creation-related categories (graphic design, presentation, video editing, website builder, prototyping, proofreading), go down the same list and take the first product that is delivered in the browser as its main form (cloud SaaS) and is not a case, Gamma, a suite (Microsoft 365, ONLYOFFICE Workspace) or already in Stage A. Then apply all 5 criteria. Worker H2b. Record which products were skipped and why.

## Rules for verdicts (both workers, same strictness)
- C1 fails if the main form is desktop software in mid-2022 (a later web version is noted but does not change the 2022 verdict), or if the market is one industry (vertical).
- C2 (T1) is read on the official homepage or product page as of today: a creation verb applied to an artifact. Taglines about speed, alignment, work management or communication fail.
- C3 (T2): export to a standard file or publish to a public link or the web.
- C4: a pricing-page snapshot exists near 1 June 2022 in the Wayback availability API, plus founding before 2022. The snapshot content is not read here (the student opens it), so write "snapshot exists" and give the URL.
- C5: official docs plus 1 press release, filing or major news item.
- Suites where the product is not sold or used on its own (Google Workspace, Microsoft 365) are OUT as units; note the creation component inside (Docs, Slides, PowerPoint) in one line.
- Verdicts: IN, OUT (name the failed criterion), BORDERLINE (name exactly what is ambiguous).
- Adobe's www.adobe.com and helpx.adobe.com refuse automated requests here (403, also with a browser). Use news.adobe.com, blog.adobe.com, Adobe's 10-K on SEC EDGAR and Wikipedia, and label accordingly.
