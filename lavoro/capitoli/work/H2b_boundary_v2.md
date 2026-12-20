# H2b boundary test v2: Capterra "Most Reviews" sample, Stage A (8 products) and Stage B positive control (6 products)

Date of work: 2026-12-20. Evidence accessed: 2026-12-20. Worker: H2b. Manager: M1. Protocol: `lavoro/capitoli/work/boundary_protocol_v2.md`. Conventions: `lavoro/capitoli/CONVENTIONS.md`.

## 0. Header: what failed and what was reused

- **Adobe host.** `www.adobe.com`, `helpx.adobe.com` and `business.adobe.com` return 403 or do not resolve. C2 (homepage) and C3 (help pages) for Adobe products are UNVERIFIED. Adobe's FY2021 10-K (SEC EDGAR, filed 2022-01-21) was read directly and gives the 2022 delivery form for Photoshop, Illustrator and XD. This resolves the v1 BORDERLINE verdicts for Illustrator and XD.
- **Microsoft host.** `www.microsoft.com/en-us/microsoft-365/powerpoint` did not connect. The Microsoft FY2022 10-K (SEC EDGAR, filed 2022-07-28) was read. Microsoft product pages are UNVERIFIED.
- **Wayback.** Snapshots do not load from this container. The availability API works and is the only C4 evidence used. Snapshot content is not read, as the protocol says.
- **Wikipedia API.** Rate-limited after one call. Wikipedia article pages were read directly instead.
- **WordPress.com homepage.** Returned HTTP 429 on this run. The WordPress.org homepage was read instead and is labelled as such.
- **Reused from v1.** Adobe Illustrator (H2 v1 sec 5.2, re-checked against the 10-K), Adobe XD (H2 v1 sec 5.10, re-checked against the 10-K), ProWritingAid (H3 v1 sec 4.2, homepage re-read today, Wayback re-queried). Each block says "reused from v1".
- **Founding years.** Taken from Wikipedia infoboxes, SEC filings, or WebSearch snippets. Where sources disagree, UNVERIFIED is stated.
- **Stage B skipped products** were not opened live unless stated. Skip reasons for desktop-only products (GIMP, CorelDRAW, Blender, Filmora, Sketch, PerfectIt) rest on the product's known delivery form and are marked UNVERIFIED in the log.

Labels: `[V-open: URL, accessed 2026-12-20]` page or document opened and read. `[V-meta: URL, accessed 2026-12-20]` index or API metadata only. `[V-snippet: URL]` read only in a search result or wiki reference. `[REG: v1 section]` reused from v1. `UNVERIFIED` could not be checked (reason stated).

Filings: Adobe 10-K FY2021, filed 2022-01-21, accession 0000796343-22-000032, `https://www.sec.gov/Archives/edgar/data/796343/000079634322000032/adbe-20211203.htm` [V-open, accessed 2026-12-20]. Microsoft 10-K FY2022, filed 2022-07-28, accession 0001564590-22-026876, `https://www.sec.gov/Archives/edgar/data/789019/000156459022026876/msft-10k_20220630.htm` [V-open, accessed 2026-12-20]. Squarespace 10-K FY2021, filed 2022-03-07, accession 0001496963-22-000005, `https://www.sec.gov/Archives/edgar/data/1496963/000149696322000005/sqsp-20211231.htm` [V-open, accessed 2026-12-20]. Wix 20-F FY2021, filed 2022-04-01, accession 0001178913-22-001359, `https://www.sec.gov/Archives/edgar/data/1576789/000117891322001359/zk2227541.htm` [V-open, accessed 2026-12-20]. Submission indexes: `https://data.sec.gov/submissions/CIK0000796343.json`, `CIK0000789019.json`, `CIK0001496963.json`, `CIK0001576789.json` [V-meta, accessed 2026-12-20].

---

## 1. Stage B selection log

Rule (protocol): in each creation-related category, go down the v2 "Most Reviews" list (first 12 names, `lavoro/capitoli/work/boundary_protocol_v2.md`) and take the first product that is browser SaaS in its main form and is not a case, Gamma, a suite, or already in Stage A. Skipped items are listed in order.

| Category | Skipped while going down the list (position) | Reason | Selected |
|---|---|---|---|
| graphic-design-software | 1 Canva | Case (`lavoro/casi/canva.md`) | |
| | 2 Adobe Photoshop | In Stage A (row 1) | |
| | 3 Adobe Illustrator | In Stage A (row 2) | |
| | 4 GIMP | Desktop application (UNVERIFIED live: Wikipedia lists desktop-first open-source software) | |
| | 5 CorelDRAW Graphics Suite | Desktop application (UNVERIFIED live) | |
| | 6 Adobe Express | Case (`lavoro/casi/adobe_express.md`) | |
| | **7 PicMonkey** | First browser SaaS not excluded | **PicMonkey** |
| presentation-software | 1 Google Workspace | Suite (excluded as unit) | |
| | 2 Microsoft PowerPoint | In Stage A (row 4) | |
| | 3 Microsoft 365 | Suite (excluded as unit) | |
| | 4 Canva | Case | |
| | **5 Prezi** | First browser SaaS not excluded | **Prezi** |
| video-editing-software | 1 Dropbox | In Stage A (row 5, H3b) | |
| | 2 Adobe Express | Case | |
| | 3 Movavi Video Editor | In Stage A (row 6) | |
| | 4 Blender | Desktop application (UNVERIFIED live) | |
| | 5 Filmora | Desktop application (UNVERIFIED live) | |
| | **6 Visme** | First browser SaaS not excluded | **Visme** (note: a design and presentation tool, the weakest fit for a video category) |
| website-builder-software | 1 Google Workspace | Suite | |
| | 2 WordPress | In Stage A (row 7) | |
| | 3 Canva | Case | |
| | 4 Wix | In Stage A (row 8) | |
| | **5 Squarespace** | First browser SaaS not excluded | **Squarespace** |
| prototyping-software | 1 Miro | In Stage A (row 9, H3b) | |
| | 2 Adobe XD | In Stage A (row 10) | |
| | 3 Figma | Case | |
| | 4 Sketch | Mac desktop application (UNVERIFIED live) | |
| | **5 Aha!** | First browser SaaS not excluded | **Aha!** |
| proofreading-software | 1 Grammarly | Case | |
| | 2 Semrush | In Stage A (row 11, H3b) | |
| | 3 ProWritingAid | In Stage A (row 12) | |
| | 4 PerfectIt | Microsoft Word add-in and desktop software (UNVERIFIED live) | |
| | 5 Grammar Checker | Generic name, vendor not identified in this run, so not checked | |
| | **6 Linguix** | First browser SaaS not excluded | **Linguix** |

Stage B products: PicMonkey, Prezi, Visme, Squarespace, Aha!, Linguix (6, one per category). No Stage B product repeats a Stage A product. Visme also appears in the graphic-design list (position 11) and the presentation list (position 7), but it was not taken there because an earlier product was selected in each of those categories.

---

## 2. Evidence blocks: Stage A

### A1. Adobe Photoshop (graphic-design-software, row 1)

- Vendor: Adobe Inc. (SEC CIK 0000796343). Founded 1982 [V-open: 10-K FY2021, `https://www.sec.gov/Archives/edgar/data/796343/000079634322000032/adbe-20211203.htm`, Item 1, accessed 2026-12-20].
- Official URL: https://www.adobe.com/products/photoshop.html. UNVERIFIED: curl returns 403 (adobe.com refuses automated requests).
- Delivery 2022 (C1): desktop. The FY2021 10-K says Adobe has "delivered our flagship applications, including Photoshop, Illustrator and Lightroom, on desktop and mobile devices", and that Adobe is "taking Creative Cloud to the web, beginning with a public beta version of Photoshop" [V-open: 10-K FY2021, accessed 2026-12-20]. Main form in mid-2022 is desktop with mobile and a web beta. Verdict C1: FAIL. Later web version noted, not counted.
- C2 self-description: UNVERIFIED (homepage blocked).
- C3 export or publish: UNVERIFIED (help pages blocked). The 10-K says the web beta lets subscribers "edit and collaborate on their files directly in their browser" [V-open: 10-K FY2021]. This is a web beta, not a mid-2022 export feature.
- C4 pricing snapshot: Wayback API for `adobe.com/products/photoshop/pricing` and `adobe.com/products/photoshop/plans` at 20220601: NO SNAPSHOT [V-meta: https://archive.org/wayback/available?url=adobe.com/products/photoshop/pricing&timestamp=20220601, accessed 2026-12-20]. FAIL on the protocol path.
- C5: PASS. Adobe 10-K FY2021, filed 2022-01-21 [V-open, accessed 2026-12-20]. Initial release 19 Feb 1990 [V-open: https://en.wikipedia.org/wiki/Adobe_Photoshop, accessed 2026-12-20].
- Primary job: create.
- Verdict: **OUT**. C1 fails: desktop and mobile main form in mid-2022 per the 10-K. C2, C3 UNVERIFIED because Adobe is blocked. C4 fails on the protocol path.

### A2. Adobe Illustrator (graphic-design-software, row 2) [REUSED FROM v1 and re-checked]

- [REG: H2 v1 sec 5.2]. Vendor and URL as in v1; adobe.com blocked.
- Re-check today: 10-K FY2021 states "We have delivered our flagship applications, including Photoshop, Illustrator and Lightroom, on desktop and mobile devices" [V-open: 10-K FY2021, accessed 2026-12-20]. This settles C1 for 2022: desktop and mobile main form. The v1 snippet of a beta web version is later and is noted, not counted.
- C1: FAIL (desktop and mobile in mid-2022). Changed from v1 BORDERLINE.
- C2: UNVERIFIED (homepage blocked).
- C3: PASS on snippet from v1 (export to PNG, JPEG, AI, PDF, SVG; [V-snippet: https://helpx.adobe.com/illustrator/web/share-and-export/save-and-export/export-documents.html]). Not re-opened.
- C4: Wayback `adobe.com/products/illustrator/pricing` 20220601: no snapshot (v1, re-queried today: [V-meta, accessed 2026-12-20]). FAIL on the protocol path.
- C5: PASS. Adobe 10-K FY2021 (above).
- Primary job: create.
- Verdict: **OUT** (C1: desktop and mobile in 2022). Changed from v1 BORDERLINE.

### A3. Microsoft PowerPoint (presentation-software, row 4)

- Vendor: Microsoft Corporation (SEC CIK 0000789019). Founded 1975: UNVERIFIED in this run.
- Official URL: https://products.office.com/en-us/powerpoint (redirects to Microsoft pages). Microsoft's current product page did not connect (curl timed out). UNVERIFIED for the current self-description.
- Delivery 2022 (C1): PowerPoint is sold inside Office and Microsoft 365, and also licensed on premises. Microsoft FY2022 10-K: Office Commercial covers "Office licensed on-premises" and Office 365 subscriptions [V-open: 10-K FY2022, accessed 2026-12-20]. PowerPoint for the web existed by 2020 [V-meta: Wayback snapshot products.office.com/en-us/powerpoint, 20200421063444]. Main form mid-2022: desktop application, with a web version alongside. Verdict C1: FAIL (desktop main form; web noted).
- C2: UNVERIFIED (Microsoft homepage and product page not read).
- C3: UNVERIFIED for the help page (not opened). PowerPoint saves and exports files, but no official help page was read in this run.
- C4: Wayback `microsoft.com/en-us/microsoft-365/buy/compare-all-microsoft-365-products` 20220531180915: snapshot exists [V-meta: https://archive.org/wayback/available?url=microsoft.com/en-us/microsoft-365/buy/compare-all-microsoft-365-products&timestamp=20220601, accessed 2026-12-20; snapshot http://web.archive.org/web/20220531180915/https://www.microsoft.com/en-us/microsoft-365/buy/compare-all-microsoft-365-products]. This is the suite price page, not PowerPoint alone. PowerPoint's own pricing page: NO SNAPSHOT (`microsoft.com/en-us/microsoft-365/powerpoint`, [V-meta, accessed 2026-12-20]).
- C5: PASS. Microsoft 10-K FY2022, filed 2022-07-28 (Office Commercial segment) [V-open, accessed 2026-12-20].
- Suite note: PowerPoint is a component of Microsoft 365 and is also sold standalone. The protocol excludes suites as units. Here the product is PowerPoint, so the component is assessed directly. The Microsoft 365 creation component is PowerPoint, Word and Excel together.
- Primary job: create.
- Verdict: **OUT** (C1: desktop main form in 2022, web version alongside; C2 and C3 UNVERIFIED).

### A4. Movavi Video Editor (video-editing-software, row 6)

- Vendor: Movavi (company founded 2004 per the company's about page [V-snippet: https://www.movavi.com/about/ via WebSearch, accessed 2026-12-20]; founder listed as Sergey Pavlishin in CB Insights [V-snippet: https://www.cbinsights.com/company/movavi], which the CB Insights snippet supports).
- Official URL: https://www.movavi.com/ [V-open, accessed 2026-12-20].
- Delivery 2022 (C1): desktop. The current homepage shows "Download for Free", "Buy Now" and "Mac version" for the Movavi Video Editor product [V-open: https://www.movavi.com/, accessed 2026-12-20]. Free version is a download with a watermark and a 60-second limit [V-open: same page]. Wayback `movavi.com/videoeditor/` has a snapshot at 20220529205744 [V-meta, accessed 2026-12-20]. Content not read. Verdict C1: FAIL (desktop installer in 2022; the current page is still a download).
- C2 self-description: PASS. Homepage H2: "Your simple yet powerful editor for creating wow videos" [V-open: https://www.movavi.com/, accessed 2026-12-20]. Creation verb "creating" applied to videos.
- C3 export or publish: PARTIAL. The free-version limits in the homepage text mention exports with watermark [V-open: same page]. Export formats and publish-to-web were not verified in a help page.
- C4: PARTIAL. Snapshot of the product page `movavi.com/videoeditor/` exists (20220529205744). Pricing page `movavi.com/pricing`: NO SNAPSHOT [V-meta: https://archive.org/wayback/available?url=movavi.com/pricing&timestamp=20220601, accessed 2026-12-20]. Mid-2022 paid prices: UNVERIFIED.
- C5: PARTIAL. WebSearch found a 2024 company anniversary release (20 years since founding, 12 Sept 2024) [V-snippet: https://markets.financialcontent.com/concordmonitor/article/getnews-2024-9-12-movavi-the-company-celebrates-20-years-since-its-founding]. No 2022 item read.
- Primary job: create (video).
- Verdict: **OUT** (C1: desktop application in 2022). C2 passes, so the verdict depends on the delivery form and not on the self-description.

### A5. WordPress (website-builder-software, row 7)

Two units, as the protocol requires.

- **WordPress.com (hosted SaaS, Automattic).** Owner Automattic, founded 2005 [V-open: https://en.wikipedia.org/wiki/Automattic, accessed 2026-12-20 (infobox)]. WordPress.com launched 21 Nov 2005 [V-open: https://en.wikipedia.org/wiki/WordPress.com, accessed 2026-12-20 (infobox)].
- **WordPress.org (open-source software, self-hosted).** Not a SaaS. Installed on the user's own web server. Not a desktop product, but not a cloud SaaS either. Treated as a separate unit below.

WordPress.com:
- Official URL: https://wordpress.com/ (HTTP 429 on this run). Homepage not read. C2 is taken from the WordPress.org homepage, labelled below.
- Delivery 2022 (C1): browser SaaS (hosted dashboard, site on the vendor's servers). Verdict C1: PASS. Horizontal: any website, blog or app.
- C2: PASS on WordPress.org self-description, not the WordPress.com page: "Open source software which you can use to easily create a beautiful website, blog, or app." [V-open: https://wordpress.org/, accessed 2026-12-20]. Creation verb "create" applied to a website. Label: this is the open-source homepage.
- C3 export or publish: PASS. WordPress.com's export guide: "export your site's posts, pages, and comments" into an XML file [V-open: https://wordpress.com/support/export/, accessed 2026-12-20]. This is the current guide. Publishing to the public web is the core function. Note: the export guide is current (2026), not 2022.
- C4 pricing snapshot: snapshot exists. `https://wordpress.com/pricing` at 20220601234321: http://web.archive.org/web/20220601234321/https://wordpress.com/pricing/ [V-meta: https://archive.org/wayback/available?url=wordpress.com/pricing&timestamp=20220601, accessed 2026-12-20]. Founded 2005 (before 2022). PASS.
- C5: PARTIAL. Automattic press page exists [V-open: https://automattic.com/press/, accessed 2026-12-20 (HTTP 200)], but no dated 2022 WordPress.com item was read. WebSearch found an Automattic PR Newswire release on the Atavist acquisition [V-snippet: https://www.prnewswire.com/news-releases/automattic-parent-company-of-wordpresscom-acquires-atavist-publishing-platform-and-award-winning-magazine-300670176.html], date not confirmed in this run. UNVERIFIED for a 2022 item.
- Primary job: create (websites and posts) and publish.
- Verdict: **BORDERLINE** for WordPress.com. C1, C2, C3, C4 pass. C5 needs one dated 2022 item confirmed.

WordPress.org (open source): OUT as a unit. Self-hosted software, not a SaaS. The protocol criterion of cloud SaaS is not met in the sense used for the sample. Note: the protocol names cloud SaaS as the delivery of interest; the open-source code is a separate product class.

### A6. Wix (website-builder-software, row 8)

- Vendor: Wix.com Ltd. (SEC CIK 0001576789). Founded 2006 [V-open: https://en.wikipedia.org/wiki/Wix.com, accessed 2026-12-20 (infobox)].
- Official URL: https://www.wix.com/ [V-open, accessed 2026-12-20].
- Delivery 2022 (C1): browser SaaS (site builder and hosting in the vendor's cloud). Wix 20-F FY2021 describes the business as online services [V-open: 20-F FY2021, accessed 2026-12-20]. PASS, horizontal.
- C2 self-description: PASS. Homepage: "Create a website for any industry or creative vision"; "Create a custom logo for your brand" [V-open: https://www.wix.com/, accessed 2026-12-20]. Creation verbs applied to artifacts.
- C3 publish: PASS. Help page: "Once you publish, your site is available on the internet for everyone to see" [V-open: https://support.wix.com/en/article/wix-editor-publishing-your-site, accessed 2026-12-20].
- C4 pricing snapshot: snapshot exists for `wix.com/upgrade/website` at 20220601222644 [V-meta: https://archive.org/wayback/available?url=wix.com/upgrade/website&timestamp=20220601, accessed 2026-12-20; snapshot http://web.archive.org/web/20220601222644/https://www.wix.com/upgrade/website/]. Also the `wix.com/pricing` path has closest snapshot 2023-02-04, and `wix.com/plans` closest 2024-04-15 [V-meta, accessed 2026-12-20]. Founded 2006. PASS (on the 2022 path).
- E-commerce and payments: Wix Payments and online sales are part of the platform [V-open: 20-F FY2021: "accept payments for goods and services sold online ... This includes Wix Payments, our proprietary payment service" (accessed 2026-12-20)]. The payment function is a component. It does not change C1 to C4.
- C5: PASS. Wix 20-F FY2021, filed 2022-04-01 (accession 0001178913-22-001359) [V-open, accessed 2026-12-20].
- Primary job: create (websites), with transactions (commerce and payments) as a component.
- Verdict: **IN**. All five criteria pass. Note: e-commerce and payments are a secondary function; the primary job is creation.

### A7. Adobe XD (prototyping-software, row 10) [REUSED FROM v1 and re-checked]

- [REG: H2 v1 sec 5.10]. Vendor Adobe Inc.; adobe.com blocked.
- Re-check today: 10-K FY2021: "Adobe XD is our all-in-one experience design ('XD') app on desktop and mobile used to build user experiences" [V-open: 10-K FY2021, accessed 2026-12-20].
- C1: FAIL (desktop and mobile app in mid-2022). Changed from v1 BORDERLINE (the v1 verdict did not have the 10-K).
- C2: UNVERIFIED (homepage blocked). The 10-K wording "used to build user experiences" is a filing description, not the product's own homepage.
- C3: UNVERIFIED (share and export help not opened, blocked).
- C4: Wayback `adobe.com/products/xd/pricing` 20220601: no snapshot (v1 [V-meta]). FAIL on the protocol path.
- C5: PASS. Adobe 10-K FY2021 [V-open]. Maintenance-mode press from 2024 (v1 snippets) is after t0 and is noted only.
- Primary job: create (interface design).
- Verdict: **OUT** (C1 desktop and mobile in 2022; C4 fails on the protocol path).

### A8. ProWritingAid (proofreading-software, row 12) [REUSED FROM H3 v1, re-checked]

- [REG: H3 v1 sec 4.2]. Vendor ProWritingAid, https://prowritingaid.com/.
- Re-check today: homepage title "ProWritingAid | The Complete Toolkit for Storytellers"; meta: "Plan, write, edit, and publish with the complete toolkit for storytellers. Build your craft, strengthen your writing habit, and finish your story." [V-open: https://prowritingaid.com/, accessed 2026-12-20].
- Delivery 2022: browser (Web Editor) and desktop apps (v1 [REG: H3 v1 sec 4.2]).
- C1: FAIL or unclear. The self-description targets storytellers and writers (a writer segment, not cross-industry).
- C2: PASS. "write, edit, and publish" applied to text.
- C3: PASS. Web Editor export via Menu > Export, .docx [REG: H3 v1, help article 301, accessed 2026-12-20].
- C4: FAIL on the protocol path. Wayback `prowritingaid.com/pricing` at 20220601: closest snapshot 2023-06-09 [V-meta: https://archive.org/wayback/available?url=prowritingaid.com/pricing&timestamp=20220601, accessed 2026-12-20]. No 2022 snapshot. The v1 verdict was BORDERLINE with C4 UNVERIFIED; the protocol says a snapshot must exist, so the verdict is stricter here.
- C5: UNVERIFIED. No 2022 press release or filing found (v1 [REG: H3 v1]).
- Founding year: UNVERIFIED (v1 snippet gives 2011 under another name; not opened).
- Primary job: create (text).
- Verdict: **OUT** (C4: no 2022 pricing snapshot; C5 not met; C1 writer segment). Changed from v1 BORDERLINE under the same protocol.

---

## 3. Evidence blocks: Stage B (positive control)

### B1. PicMonkey (graphic-design-software, Stage B)

- Vendor: PicMonkey (founded April 2012, launched 1 March 2012, Seattle) [V-open: https://en.wikipedia.org/wiki/PicMonkey, accessed 2026-12-20 (infobox and history)]. Acquired by Shutterstock, 7 Sept 2021, USD 110M cash [V-open: Wikipedia, accessed 2026-12-20; ref: https://www.geekwire.com/2021/shutterstock-pays-110m-acquire-picmonkey-photo-editing-graphic-design-software-maker/ and https://web.archive.org/web/20211016142729/https://investor.shutterstock.com/news-releases/news-release-details/shutterstock-acquires-picmonkey-leading-creative-design-platform, cited by Wikipedia, not opened in this run].
- Official URL: https://www.picmonkey.com/ [V-open, accessed 2026-12-20].
- Delivery 2022 (C1): browser SaaS. Homepage describes "photo editing and graphic design software" with templates and stock content [V-open: https://www.picmonkey.com/, accessed 2026-12-20]. Desktop not mentioned. PASS (browser main form, verified on the current page; 2022 form not separately read).
- C1 horizontal: PASS. Social media graphics, photos, logos, marketing; not one industry.
- C2 self-description: PASS. "Create beautiful photos, logos, social media graphics, and facebook covers with PicMonkey's easy yet powerful photo editing and graphic design software." [V-open: https://www.picmonkey.com/, accessed 2026-12-20]. Creation verb applied to artifacts.
- C3 export or publish: UNVERIFIED. No help page read. The homepage does not describe export.
- C4 pricing snapshot: snapshot exists. `https://www.picmonkey.com/pricing` at 20220601125605: http://web.archive.org/web/20220601125605/https://www.picmonkey.com/pricing [V-meta: https://archive.org/wayback/available?url=picmonkey.com/pricing&timestamp=20220601, accessed 2026-12-20]. Founded 2012. PASS.
- C5: PASS. Shutterstock acquisition (7 Sept 2021) [V-snippet: https://web.archive.org/web/20211016142729/https://investor.shutterstock.com/news-releases/news-release-details/shutterstock-acquires-picmonkey-leading-creative-design-platform]. Earlier release: BusinessWire, 4 June 2019, collaboration features [V-snippet: https://www.businesswire.com/news/home/20190604005228/en/PicMonkey-Launches-Real-Time-Collaboration-Features-Empowers-People-to-Create-Together]. Not opened in this run (the live BusinessWire page did not connect).
- Primary job: create (images and graphics).
- Verdict: **BORDERLINE**. C1, C2, C4, C5 pass. C3 export is UNVERIFIED, so the protocol's C3 criterion is not confirmed.

### B2. Prezi (presentation-software, Stage B)

- Vendor: Prezi Inc. (launched 5 April 2009; headquarters San Francisco and Budapest) [V-open: https://en.wikipedia.org/wiki/Prezi, accessed 2026-12-20 (infobox)].
- Official URL: https://prezi.com/ [V-open: https://prezi.com/, accessed 2026-12-20].
- Delivery 2022 (C1): browser platform. A desktop app existed in 2022 (not verified in this run). Main form: web. Verdict C1: BORDERLINE (not fully verified for 2022; the current homepage describes the platform as browser-based by its workflow, but no 2022 page was read).
- C1 market: BORDERLINE. Homepage names "educators, trainers, and teams" [V-open: https://prezi.com/, accessed 2026-12-20]. Education and training are the first two named segments, so the market is not clearly horizontal.
- C2 self-description: PARTIAL. Meta: "Prezi is an interactive presentation platform for educators, trainers, and teams." (no creation verb on an artifact). Body: "Or describe what you're covering in a sentence and Prezi builds it from there" and "Bring slides from PowerPoint, Google Slides, Canva, or a PDF" [V-open: https://prezi.com/, accessed 2026-12-20]. The verb "builds" applied to a presentation is in the body, but the self-description headline is "platform".
- C3 export or publish: PASS. "share the link afterward" and "share one link that keeps working after the session" [V-open: https://prezi.com/, accessed 2026-12-20]. Publish to a public link.
- C4 pricing snapshot: snapshot exists. `https://prezi.com/pricing/` at 20220604075654 [V-meta: https://archive.org/wayback/available?url=prezi.com/pricing&timestamp=20220601, accessed 2026-12-20; snapshot http://web.archive.org/web/20220604075654/https://prezi.com/pricing/]. Founded 2009. PASS.
- C5: PARTIAL. WebSearch found 2022 press releases: 29 April 2022 board appointment; 23 June 2022 Prezi Video milestone [V-snippet: https://prnewswire.com/news-releases/prezi-video-passes-200-000-organization-mark-rolls-out-new-features-and-survey-findings-301573466.html]; a Prezi announcements page [V-snippet: https://prezi.com/press/announcements/]. Release texts not opened. The 23 June item is on Prezi Video, a video meetings feature, not the core presentation tool.
- Primary job: communicate (presenting and sharing) with creation as a component.
- Verdict: **BORDERLINE**. C2 partial (platform headline, body verb "builds"); C1 market names educators first; C3, C4, C5 pass or partly pass.

### B3. Visme (video-editing-software, Stage B; a design tool in the video list)

- Vendor: Visme. Founded 2013 by Payman Taei (company's own About page) [V-snippet: https://visme.co/company/about, via WebSearch, accessed 2026-12-20]. CB Insights and LinkedIn list 2014 [V-snippet: https://www.cbinsights.com/company/easy-webcontent]. The company's own date (2013) is used; the conflict is noted.
- Official URL: https://www.visme.co/ [V-open, accessed 2026-12-20].
- Delivery 2022 (C1): browser SaaS (web platform for design and presentations). 2022 form not read directly; PASS on current homepage evidence.
- C1 market: PASS. Homepage lists business functions (sales, training, marketing, HR) and company sizes; not vertical [V-open: https://www.visme.co/, accessed 2026-12-20].
- C2 self-description: PASS. "Build branded templates once. Sales, training and every location make presentations, reports and documents from them." [V-open: https://www.visme.co/, accessed 2026-12-20]. Creation verbs applied to artifacts ("build templates", "make presentations, reports and documents").
- C3 export or publish: PARTIAL. Homepage: "export it to your LMS with SCORM" (for courses) [V-open: same page]. General file export formats and public-link sharing were not verified in a help page.
- C4 pricing snapshot: snapshot exists. `https://www.visme.co/pricing/` at 20220605065221 [V-meta: https://archive.org/wayback/available?url=visme.co/pricing&timestamp=20220601, accessed 2026-12-20; snapshot http://web.archive.org/web/20220605065221/https://www.visme.co/pricing/]. Founded 2013 (company). PASS.
- C5: PARTIAL. Gearbox Capital investment, 2025 (after t0) [V-snippet: https://www.visme.co/newsroom/gearbox-capital-investment/ via WebSearch, accessed 2026-12-20]. Post-2022 release; no 2022 item confirmed. PARTIAL.
- Primary job: create (visual content: presentations, reports, documents).
- Verdict: **BORDERLINE**. C1, C2 pass; C3 partial; C5 has only a post-t0 item. The video category is a poor match for this product.

### B4. Squarespace (website-builder-software, Stage B)

- Vendor: Squarespace, Inc. (SEC CIK 0001496963). Launched January 2004 (Wikipedia infobox) [V-open: https://en.wikipedia.org/wiki/Squarespace, accessed 2026-12-20]. Dorm-room origin in April 2003 [V-snippet: https://www.squarespace.com/press-coverage/2016/4/22/how-squarespace-went-from-a-dorm-room-to-platform via WebSearch, accessed 2026-12-20]. Founding year used: 2003 (company's own account; Wikipedia launch date 2004). Both before 2022.
- Official URL: https://www.squarespace.com/ [V-open, accessed 2026-12-20].
- Delivery 2022 (C1): browser SaaS. 10-K FY2021 describes an online platform for building websites [V-open: 10-K FY2021, `https://www.sec.gov/Archives/edgar/data/1496963/000149696322000005/sqsp-20211231.htm`, accessed 2026-12-20]. PASS.
- C1 market: PASS. Homepage: "Create a website and grow your business with a free Squarespace trial." Market is every business and creator; not one industry.
- C2 self-description: PASS. Homepage meta: "Create a website and grow your business..." [V-open: https://www.squarespace.com/, accessed 2026-12-20]. Creation verb applied to a website.
- C3 publish: PASS. A Squarespace site is published to the public web (the 10-K describes sites seen "on the web") [V-open: 10-K FY2021]. Export help article not read; not required once publish is confirmed.
- C4 pricing snapshot: snapshot exists. `https://www.squarespace.com/pricing` at 20220601232303 [V-meta: https://archive.org/wayback/available?url=squarespace.com/pricing&timestamp=20220601, accessed 2026-12-20; snapshot http://web.archive.org/web/20220601232303/https://www.squarespace.com/pricing]. Founded 2003. PASS.
- C5: PASS. Squarespace 10-K FY2021, filed 2022-03-07 (accession 0001496963-22-000005) [V-open, accessed 2026-12-20].
- Primary job: create (websites), with commerce as a component (10-K describes commerce solutions).
- Verdict: **IN**. All five criteria pass.

### B5. Aha! (prototyping-software, Stage B)

- Vendor: Aha! Software. Founded spring 2013 in Menlo Park by Brian de Haaff and Chris Waters; launch press release dated 12 Aug 2013 [V-snippet: https://www.aha.io/company/history and https://www.aha.io/blog/aha-launches-beautiful-roadmapping-software, via WebSearch, accessed 2026-12-20].
- Official URL: https://www.aha.io/ [V-open, accessed 2026-12-20].
- Delivery 2022 (C1): browser SaaS (roadmap and product management). PASS on current homepage; 2022 form not separately read.
- C1 market: PASS. Product management across industries (not one vertical).
- C2 self-description: FAIL. Title "The World's #1 Product Management Software"; H1 "Build what customers love"; meta: "Aha! is the world's #1 product management software ... build lovable products" [V-open: https://www.aha.io/, accessed 2026-12-20]. The verb "build" is applied to products and strategy; the tagline is work management and planning, which the protocol fails.
- C3 export or publish: UNVERIFIED (help pages not read).
- C4 pricing snapshot: snapshot exists. `https://www.aha.io/pricing` at 20220624150704 [V-meta: https://archive.org/wayback/available?url=aha.io/pricing&timestamp=20220601, accessed 2026-12-20; snapshot http://web.archive.org/web/20220624150704/https://www.aha.io/pricing]. Founded 2013. PASS.
- C5: PASS. 2013 launch release [V-snippet, WebSearch above]; 2022 product announcement posts exist [V-snippet: https://www.aha.io/blog/the-top-9-aha-launches-in-q1-2022, accessed via WebSearch].
- Primary job: coordinate (roadmaps and planning).
- Verdict: **OUT** (C2 fails: work-management tagline; primary job coordinate).

### B6. Linguix (proofreading-software, Stage B)

- Vendor: Linguix (founded 2018 per several directories; founder names conflict across sources) [V-snippet: https://www.cbinsights.com/company/linguix, via WebSearch, accessed 2026-12-20]. UNVERIFIED as a single founding year; the directories conflict on founders.
- Official URL: https://linguix.com/ [V-open, accessed 2026-12-20].
- Delivery 2022 (C1): browser SaaS. Homepage: "Linguix browser extension and Web Editor" and "on any website, across all browsers" [V-open: https://linguix.com/, accessed 2026-12-20]. PASS on browser main form (2022 form not separately read; extension and web editor).
- C1 market: PASS. Any user writing on any website; team and student segments named [V-open: homepage].
- C2 self-description: PARTIAL. Title "Linguix: Grammar Checker and AI Writing App" (the source title uses a dash, here replaced by a colon); H1 "Supercharge Your Written Communication"; body "Create clear messages that solve tasks and do it fast" [V-open: https://linguix.com/, accessed 2026-12-20]. The creation verb "Create" applied to messages is present, but the headline is about communication and the product is a checker.
- C3 export or publish: UNVERIFIED. Web Editor exists; export to a standard file was not verified. Text is copied into destinations.
- C4 pricing snapshot: snapshot exists. `https://linguix.com/pricing` at 20220611025442 [V-meta: https://archive.org/wayback/available?url=linguix.com/pricing&timestamp=20220601, accessed 2026-12-20; snapshot http://web.archive.org/web/20220611025442/https://linguix.com/pricing]. Founding (2018 per directories): before 2022. PASS on the snapshot; founding UNVERIFIED as a single source.
- C5: PASS. Bloomberg Línea, 8 Feb 2022: a USD 1M raise [V-snippet: https://www.bloomberglinea.com/2022/02/08/exclusive-linguix-raises-1m-to-help-spanish-and-portuguese-speakers/, via WebSearch, accessed 2026-12-20].
- Primary job: communicate (writing assistance for messages). No single label fits exactly; communicate is the closest of the four.
- Verdict: **BORDERLINE**. C1, C4, C5 pass. C2 partial (creation verb on messages, headline about communication). C3 UNVERIFIED.

---

## 4. Summary table

| # | Product | Stage | Category | Delivery 2022 | C1 | C2 | C3 | C4 | C5 | Primary job | Verdict | One-line reason |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Adobe Photoshop | A | graphic design | Desktop and mobile; web beta (10-K FY2021) | FAIL | UNVERIFIED (adobe.com blocked) | UNVERIFIED | FAIL (no snapshot at adobe pricing paths) | PASS (10-K FY2021) | create | OUT | C1 fails: desktop main form in 2022 per Adobe's 10-K. |
| 2 | Adobe Illustrator | A (v1 reused, re-checked) | graphic design | Desktop and mobile (10-K FY2021) | FAIL | UNVERIFIED | PASS (snippet, v1) | FAIL (no snapshot, v1 and re-query) | PASS (10-K FY2021) | create | OUT | C1 fails: desktop and mobile in 2022; v1 BORDERLINE resolved. |
| 3 | PicMonkey | B | graphic design | Browser SaaS (current homepage) | PASS | PASS | UNVERIFIED | PASS (snapshot 2022-06-01) | PASS (Shutterstock 2021; BusinessWire 2019) | create | BORDERLINE | C3 export unverified; other criteria pass. |
| 4 | Microsoft PowerPoint | A | presentation | Desktop; web version alongside (10-K FY2022) | FAIL | UNVERIFIED (Microsoft page not reached) | UNVERIFIED | PARTIAL (suite page snapshot 2022-05-31; product page no snapshot) | PASS (10-K FY2022) | create | OUT | Desktop main form in 2022; suite component; C2 and C3 unverified. |
| 5 | Prezi | B | presentation | Browser main form; desktop app existed (unverified) | BORDERLINE (educators and trainers named first) | PARTIAL (platform headline; body "builds") | PASS (share link) | PASS (snapshot 2022-06-04) | PARTIAL (2022 press releases, not core) | communicate (create as component) | BORDERLINE | Market and self-description are borderline; C5 items are not core-product news. |
| 6 | Movavi Video Editor | A | video editing | Desktop installer (download page) | FAIL | PASS ("creating wow videos") | PARTIAL (watermark in free version; formats unverified) | PARTIAL (product page snapshot 2022-05-29; no pricing snapshot) | PARTIAL (2024 anniversary release only) | create | OUT | Desktop installer in 2022 fails C1; self-description passes. |
| 7 | WordPress (WordPress.com; WordPress.org as separate unit) | A | website builder | WordPress.com hosted SaaS; WordPress.org self-hosted OSS | PASS (WordPress.com) | PASS (WordPress.org homepage used) | PASS (XML export; publish) | PASS (snapshot 2022-06-01; founded 2005) | PARTIAL (no dated 2022 item confirmed) | create | BORDERLINE | WordPress.com passes C1 to C4; C5 needs one dated 2022 item; OSS unit is not SaaS. |
| 8 | Wix | A | website builder | Browser SaaS | PASS | PASS ("Create a website for any industry") | PASS (publish to web) | PASS (wix.com/upgrade/website snapshot 2022-06-01) | PASS (20-F FY2021, filed 2022-04-01) | create (commerce and payments as component) | IN | All five criteria pass; e-commerce and payments are a secondary component. |
| 9 | Adobe XD | A (v1 reused, re-checked) | prototyping | Desktop and mobile app (10-K FY2021) | FAIL | UNVERIFIED | UNVERIFIED | FAIL (no snapshot, v1) | PASS (10-K FY2021) | create | OUT | C1 fails: desktop and mobile app in 2022 per Adobe's 10-K; v1 BORDERLINE changed. |
| 10 | ProWritingAid | A (v1 reused, re-checked) | proofreading | Browser Web Editor plus desktop | BORDERLINE (writers and storytellers) | PASS ("write, edit, and publish") | PASS (Web Editor export, .docx) | FAIL (closest snapshot 2023-06-09; none in 2022) | UNVERIFIED | create | OUT | No 2022 pricing snapshot on the protocol path and no 2022 press item; writer segment. |
| 11 | Squarespace | B | website builder | Browser SaaS (10-K FY2021) | PASS | PASS ("Create a website") | PASS (sites published to the public web) | PASS (snapshot 2022-06-01; founded 2003) | PASS (10-K FY2021, filed 2022-03-07) | create (commerce as component) | IN | All five criteria pass. |
| 12 | Visme | B | video editing (design tool in video list) | Browser SaaS | PASS | PASS ("Build branded templates ... make presentations") | PARTIAL (SCORM export; formats unverified) | PASS (snapshot 2022-06-05; founded 2013) | PARTIAL (2025 release only, after t0) | create | BORDERLINE | C1 and C2 pass; C3 partial; C5 item is post-2022; poor fit for a video category. |
| 13 | Aha! | B | prototyping | Browser SaaS | PASS | FAIL (work-management tagline) | UNVERIFIED | PASS (snapshot 2022-06-24; founded 2013) | PASS (2013 launch release; 2022 posts) | coordinate | OUT | Work-management tagline fails C2; primary job coordinate. |
| 14 | Linguix | B | proofreading | Browser extension and Web Editor | PASS | PARTIAL ("Create clear messages"; communication headline) | UNVERIFIED | PASS (snapshot 2022-06-11; founded 2018 per directories) | PASS (Bloomberg Línea, 8 Feb 2022) | communicate | BORDERLINE | Creation verb sits on messages in the body; headline is communication; export unverified. |

**Count (14 rows).** IN = 2 (Wix, Squarespace). BORDERLINE = 5 (PicMonkey, Prezi, WordPress.com, Visme, Linguix). OUT = 7 (Photoshop, Illustrator, PowerPoint, Movavi, Adobe XD, ProWritingAid, Aha!). WordPress.org is a separate unit and is OUT as a non-SaaS product; it is not counted as a row.

Note for M1: the Stage A verdicts for Adobe products rest on the 10-K filing for delivery, since adobe.com is blocked. C2 and C3 for Adobe are UNVERIFIED in every row, and no Adobe verdict is IN.

## 5. Open items for M1

1. Adobe host: allow `www.adobe.com` and `helpx.adobe.com` to close C2 and C3 for Photoshop, Illustrator and XD.
2. Microsoft: open `www.microsoft.com` (curl timed out here) to close PowerPoint C2 and C3, and verify Microsoft's founding year (1975) which is UNVERIFIED in this run.
3. WordPress.com homepage returned HTTP 429. Re-fetch `https://wordpress.com/` later for a direct C2 reading. Also find one dated 2022 Automattic or WordPress.com item for C5.
4. Stage B C3 is UNVERIFIED for PicMonkey and Linguix. Help pages for export would settle it.
5. Founding years in conflict: Visme (2013 company vs 2014 in CB Insights), Linguix (2018 per directories, founder names conflict), Movavi (2004 per about page, source is a WebSearch snippet). Use the company's own statement and label the conflict.
6. Stage B video category: Visme is a design tool. M1 should decide whether the video slot should instead use Filmora or Blender (desktop, so both would be OUT by the same rule) or move to the next browser SaaS in the list (none found in the first 12 names).
7. Protocol deviation to note: the v2 C4 rule (snapshot near 1 June 2022) gave FAIL for Photoshop, Illustrator, XD and ProWritingAid. This is a strict reading, the same as the protocol. ProWritingAid v1 BORDERLINE is now OUT under that rule.
