# H2 boundary test A: Capterra sample, creation-oriented productivity SaaS

Date of work: 2026-12-20. Evidence accessed: 2026-12-20. Worker: H2. Reviewer: M1.
Population definition and criteria: `appunti/2026-10-30_perimetro_e_domanda_di_ricerca.md`, section 3 (C1 horizontal SaaS, C2 = T1 self-description with a creation verb, C3 = T2 export or publish, C4 incumbent with paid plans in mid-2022, C5 minimum public evidence).

## 1. Protocol as executed

1. Categories fetched with `curl -A "Mozilla/5.0"`. All five slugs returned HTTP 200 with the slug in the planned URL pattern (`https://www.capterra.com/<slug>/`). No slug needed replacement.
2. Product names extracted from the page's embedded JSON-LD `ItemList` (same page order as the visible listing, with position and Capterra URL). This replaces the planned regex on `"name":"..."`, which returns the same order but mixes in navigation names. Positions 1 to 10 recorded below.
3. Selection: first 2 items in page order that are (a) not Figma, Canva, Adobe Express, Grammarly or Gamma, (b) not already taken from an earlier category, (c) not a clear sponsored placement or non-software item. Items skipped by rule (a) or (b) are listed per category.
4. Evidence collected for each product as far as the network allowed. Blocked sources are marked UNVERIFIED in the block.
5. Verdicts: IN, OUT (criterion named) or BORDERLINE (reason given).

## 2. Deviations and limits (read before using the verdicts)

- **Sponsored placement not testable.** Each Capterra category page defaults to the sort option `sortby-sponsored` (`data-testid="sortby-sponsored"`, `aria-selected="true"`). The page data carries no per-listing "sponsored" flag, so rule 3(c) could only be applied by name and by product type, not by a placement marker. The order used is the default order, which may reflect paid placement. This is a limit on the ordering itself, not only on the sample.
- **Adobe host blocked.** `www.adobe.com` and `business.adobe.com` do not resolve from this session (WebFetch: `getaddrinfo ENOTFOUND www.adobe.com`; curl returns 403 on adobe.com product pages). Adobe product self-descriptions could not be read on the official site. Four of the ten products are Adobe products (Illustrator, Premiere Pro, XD, Experience Manager). Their C2 evidence is UNVERIFIED. Adobe EDGAR filings were reachable and are used for C5.
- **help.miro.com blocked.** Miro help center returns a Cloudflare challenge (HTTP 403, "Just a moment..."), and WebFetch cannot resolve the host. Miro export evidence comes from search snippets and is marked V-snippet. Wayback query for `miro.com/pricing` returned upstream 403.
- **Planpoint official site not reached.** `planpoint.com` fails TLS verification in curl even with the proxy CA bundle, and no official Planpoint URL appeared in search. Planpoint evidence comes from the Capterra page and third-party news.
- **Wayback path rule.** The protocol query uses `<domain>/pricing`. For Adobe products and Proclaim, the API returned no snapshot at that path. That does not prove no pricing page was archived at another path. Those C4 cells stay UNVERIFIED.
- **Wayback date.** The API returns the closest snapshot to 2022-06-01. The MYPACKBRAIN snapshot (2022-05-26) falls within the mid-2022 window. The AeriCast snapshot (2022-11-28) does not; it is recorded but flagged.
- **Protocol rule 3(c) on non-software items.** None of the 10 selected items is a non-software item. Four of the ten (MYPACKBRAIN, AeriCast, Proclaim by Logos, Planpoint Viewer) are software for a vertical or a non-creation job. They are eligible under the protocol as written and are kept in the sample. Dropbox (video list, position 3) and Google Workspace (presentation position 4, website position 3) were not reached and are not in the sample. They would be reached under the protocol only if an earlier item were skipped.
- **Thesis exclusion not applied to suites.** The thesis population section excludes suites (Microsoft 365, Google Workspace) and the Notion, Wix, Miro borderline set. The protocol names only five exclusions. Following the protocol as written, Miro is included (it is one of the thesis's borderline names), and no suite entered the sample by position. The suite exclusion would only matter if a suite were reached, and none was.
- **Founding years** are UNVERIFIED unless a source says so. Only Miro (2011, newsroom snippet) and NCH/VideoPad (1993, Wikipedia snippet) have a founding year from a source. MYPACKBRAIN 2020 comes from a single directory listing (Enterprise League snippet).

Labels: `[V-open: URL, accessed 2026-12-20]` page opened and read. `[V-meta: URL, accessed 2026-12-20]` bibliographic or index metadata only. `[V-snippet: URL]` read only in a search result snippet. `UNVERIFIED` could not be checked (reason stated).

## 3. Raw first-10 lists (Capterra JSON-LD `ItemList`, page order)

Source: each category page at `https://www.capterra.com/<slug>/` [V-open, accessed 2026-12-20].

**graphic-design-software** (numberOfItems 234): 1 MYPACKBRAIN; 2 Adobe Illustrator; 3 PhotoPad; 4 Canva; 5 Adobe Photoshop; 6 GIMP (GNU Image Manipulation Program); 7 CorelDRAW Graphics Suite; 8 Adobe Express; 9 PicMonkey; 10 Fotor.

**presentation-software** (numberOfItems 157): 1 AeriCast; 2 Proclaim by Logos; 3 Visme; 4 Google Workspace; 5 Microsoft PowerPoint; 6 Microsoft 365; 7 Canva; 8 Prezi; 9 iSpring Suite; 10 Powtoon.

**video-editing-software** (numberOfItems 410): 1 Adobe Premiere Pro; 2 VideoPad; 3 Dropbox (listed as Dropbox Business); 4 Adobe Express; 5 Movavi Video Editor; 6 Blender; 7 Filmora; 8 Visme; 9 AVS Video Editor; 10 Vizard.

**website-builder-software** (numberOfItems 736): 1 Planpoint Viewer; 2 Adobe Experience Manager; 3 Google Workspace; 4 WordPress; 5 Canva; 6 Wix; 7 Squarespace; 8 Systeme.io; 9 Weebly; 10 Appy Pie.

**prototyping-software** (numberOfItems 44): 1 Miro; 2 Adobe XD; 3 Figma; 4 Sketch; 5 Aha!; 6 Balsamiq; 7 Uizard; 8 Axure RP; 9 App Builder (Indigo Studio); 10 Marvel.

## 4. Selection (rule 3)

| Category | Positions 1 to 10 skipped | Selected (first 2 eligible) |
|---|---|---|
| graphic-design-software | 4 Canva (rule a); 8 Adobe Express (rule a) | MYPACKBRAIN (pos 1), Adobe Illustrator (pos 2) |
| presentation-software | 7 Canva (rule a) | AeriCast (pos 1), Proclaim by Logos (pos 2) |
| video-editing-software | 4 Adobe Express (rule a) | Adobe Premiere Pro (pos 1), VideoPad (pos 2) |
| website-builder-software | 5 Canva (rule a) | Planpoint Viewer (pos 1), Adobe Experience Manager (pos 2) |
| prototyping-software | 3 Figma (rule a) | Miro (pos 1), Adobe XD (pos 2) |

Rule (b): no product repeated across categories. Rule (c): no item removed as sponsored (see deviation on sort). Items 3 to 10 of the graphic and presentation lists, and Dropbox, were not needed.

---

## 5. Product blocks

### 5.1 MYPACKBRAIN (graphic-design-software, pos 1)

- Vendor: MYPACKBRAIN (company name in footer "© 2025 MYPACKBRAIN", [V-open: https://www.mypackbrain.com/, accessed 2026-12-20]).
- Official URL: https://www.mypackbrain.com/
- Delivery: cloud SaaS. Capterra field "Deployment (Cloud/SaaS/Web)" [V-open: https://www.capterra.com/p/232032/MYPACKBRAIN/, accessed 2026-12-20].
- C1 horizontal: FAIL. The homepage positions it for brands' packaging: "Everything you need to manage your brand's labelling and packaging artworks" [V-open: https://www.mypackbrain.com/, accessed 2026-12-20]. The product serves a packaging-design vertical, not a cross-industry market.
- C2 self-description: PARTIAL. Homepage H1 reads "The most advanced labelling and packaging artwork automation software" (no creation verb on an artifact). The Capterra vendor description uses "Design, manage & automate packaging artwork" [V-open: capterra page above], which applies a creation verb to an artifact. Count as partial.
- C3 export or publish: UNVERIFIED. No export or publish help page opened.
- C4 incumbent: PARTIAL. Wayback snapshot of `mypackbrain.com/pricing`: `http://web.archive.org/web/20220526194535/https://www.mypackbrain.com/pricing`, timestamp 20220526 [V-meta: https://archive.org/wayback/available?url=mypackbrain.com/pricing&timestamp=20220601, accessed 2026-12-20]. The snapshot exists; its content (paid plans) was not opened, because snapshots do not load here. UNVERIFIED for paid plans.
- C5 public evidence: UNVERIFIED for a press, filing or news item. Found only a customer case study (Itarus Limited) and directory listings [V-snippet: https://www.casestudies.com/company/mypackbrain/case-study/itarus-limited-customer-case-study]. Not a press release or news item.
- Founding year: 2020, single source [V-snippet: https://enterpriseleague.com/company/mypackbrain].
- Primary job: create (packaging artwork) for brand owners.
- Verdict: **OUT** (C1: vertical packaging-artwork tool). Also C5 not met.

### 5.2 Adobe Illustrator (graphic-design-software, pos 2)

- Vendor: Adobe Inc. (SEC CIK 0000796343).
- Official URL: https://www.adobe.com/products/illustrator.html. Blocked (curl 403; host not resolvable from WebFetch). UNVERIFIED for homepage text.
- Delivery: desktop application as the main product. A beta web version exists [V-snippet: https://helpx.adobe.com/illustrator/web/share-and-export/save-and-export/export-documents.html]. Desktop-first is UNVERIFIED for the current product page.
- C1 horizontal: UNVERIFIED. Adobe describes creative professionals and businesses across sectors [V-snippet: 10-K FY2025 index, see C5]; no sector-level statement opened.
- C2 self-description: UNVERIFIED (homepage blocked).
- C3 export or publish: PASS on snippet evidence. Adobe help: export to PNG, JPEG, AI, PDF, SVG via "Share > Publish and export" [V-snippet: https://helpx.adobe.com/illustrator/web/share-and-export/save-and-export/export-documents.html]. Not opened, because Adobe is blocked. Editable file and package export also in the snippet.
- C4 incumbent: Subscription revenue reported in 10-K. Wayback query `adobe.com/products/illustrator/pricing&timestamp=20220601`: no snapshot returned [V-meta: https://archive.org/wayback/available?url=adobe.com/products/illustrator/pricing&timestamp=20220601, accessed 2026-12-20]. Mid-2022 paid plan: UNVERIFIED.
- C5 public evidence: PASS (filing). Adobe FY2025 10-K filed 2026-01-15, accession 0000796343-26-000003 [V-meta: https://data.sec.gov/submissions/CIK0000796343.json, accessed 2026-12-20]. The 10-K text itself was not opened. Subscription revenue figure ($22.80 billion total customer-group subscription revenue, FY2025) [V-snippet: https://www.adobe.com/cc-shared/assets/investor-relations/pdfs/adbe-10k-fy25-final.pdf].
- Primary job: create.
- Verdict: **BORDERLINE**. C1 cannot be confirmed as cloud-delivered, since the product is desktop-first with a beta web version (per snippet). C2 cannot be checked. Reclassify after the Adobe host is allowed.

### 5.3 AeriCast (presentation-software, pos 1)

- Vendor: AeriCast (vendor name from `aericast.com`; legal entity not found).
- Official URL: https://www.aericast.com/
- Delivery: app-based receiver and cloud-linked signage. Homepage describes "Just download AeriCast Receiver app" [V-open: https://www.aericast.com/, accessed 2026-12-20; schema description on Capterra page]. Delivery class UNVERIFIED beyond that.
- C1 horizontal: FAIL. Homepage H1 "Streamlined Conference Room & Digital Signage Solution" [V-open: https://www.aericast.com/, accessed 2026-12-20]. Product is meeting-room and signage hardware-adjacent.
- C2 self-description: FAIL. Vendor description: "Wireless presentations from your laptop. Turn screens to digital signage when room not in use." [V-open: https://www.aericast.com/, accessed 2026-12-20]. No creation verb applied to an artifact.
- C3 export or publish: UNVERIFIED. Digital signage shows content; no export or publish of artifacts found.
- C4 incumbent: Wayback snapshot `https://www.aericast.com/pricing` at 20221128182338 (closest to 20220601), i.e. Nov 2022, outside mid-2022 [V-meta: https://archive.org/wayback/available?url=aericast.com/pricing&timestamp=20220601, accessed 2026-12-20]. Mid-2022 paid plans: UNVERIFIED. Capterra lists a paid per-feature model with a free version [V-snippet: https://www.capterra.co.nz/software/1029919/aericast].
- C5 public evidence: UNVERIFIED. No press release, filing or news item found.
- Founding year: UNVERIFIED.
- Primary job: communicate (presenting, signage).
- Verdict: **OUT** (C2 fails; C1 meeting-room vertical; C5 not met).

### 5.4 Proclaim by Logos (presentation-software, pos 2)

- Vendor: Faithlife Corporation (Logos Bible Software). Press release 10 Aug 2020 on Faithlife Proclaim 3.0 [V-snippet: https://rushtopress.org/faithlife-equips-churches-to-create-advanced-worship-and-sermon-presentations-with-the-release-of-proclaim-3-0/].
- Official URL: https://proclaim.logos.com/ [V-open, accessed 2026-12-20]. Logos product page https://www.logos.com/proclaim redirected there.
- Delivery: both. Homepage meta: "Proclaim is a cloud-based presentation software" [V-open: https://proclaim.logos.com/?ssi=0, accessed 2026-12-20]. Capterra: "With unlimited installs available on Mac and PC" [V-open: https://www.capterra.com/p/265496/Proclaim/, accessed 2026-12-20].
- C1 horizontal: FAIL. "Proclaim is a cloud-based presentation software built specifically for churches" [V-open: https://proclaim.logos.com/?ssi=0, accessed 2026-12-20]. Church vertical.
- C2 self-description: PASS. "so you can design slides, create presentations, and record or stream sermons" [V-open: https://proclaim.logos.com/?ssi=0, accessed 2026-12-20]. Verb "design" and "create" applied to slides and presentations.
- C3 export or publish: PARTIAL. Capterra description says "Teams can also publish sermons automatically" [V-open: capterra page above]. Export file formats: UNVERIFIED.
- C4 incumbent: Wayback `logos.com/proclaim/pricing&timestamp=20220601`: no snapshot [V-meta: https://archive.org/wayback/available?url=logos.com/proclaim/pricing&timestamp=20220601, accessed 2026-12-20]. Mid-2022 paid plans: UNVERIFIED. Logos says Proclaim is "available for free download" [V-snippet: https://www.logos.com/grow/?p=81660].
- C5 public evidence: PASS (press release). Faithlife Proclaim 3.0 release, 10 Aug 2020 [V-snippet: https://rushtopress.org/faithlife-equips-churches-to-create-advanced-worship-and-sermon-presentations-with-the-release-of-proclaim-3-0/]. Not opened in full.
- Founding year: UNVERIFIED.
- Primary job: create (church slides and sermon media).
- Verdict: **OUT** (C1: church vertical; C4 UNVERIFIED).

### 5.5 Adobe Premiere Pro (video-editing-software, pos 1)

- Vendor: Adobe Inc.
- Official URL: https://www.adobe.com/products/premiere.html. Blocked (WebFetch ENOTFOUND; curl 403). UNVERIFIED for all page content.
- Delivery: UNVERIFIED (desktop-first is the common understanding but is not verified here).
- C1: UNVERIFIED.
- C2: UNVERIFIED.
- C3: UNVERIFIED (export formats not opened).
- C4: Wayback `adobe.com/products/premiere/pricing&timestamp=20220601`: no snapshot [V-meta: https://archive.org/wayback/available?url=adobe.com/products/premiere/pricing&timestamp=20220601, accessed 2026-12-20]. Paid subscription: UNVERIFIED for mid-2022 (Adobe subscription revenue structure from 10-K [V-snippet: https://www.adobe.com/cc-shared/assets/investor-relations/pdfs/adbe-10k-fy25-final.pdf]).
- C5: PASS (filing index), see 5.2 [V-meta: https://data.sec.gov/submissions/CIK0000796343.json, accessed 2026-12-20].
- Primary job: create (video).
- Verdict: **BORDERLINE**. Cannot be decided on verified evidence; main criteria (C1 delivery, C2, C3) are UNVERIFIED because Adobe is blocked.

### 5.6 VideoPad Video Editor (video-editing-software, pos 2)

- Vendor: NCH Software (Australian company, founded 1993 per Wikipedia [V-snippet: https://wikipedia.com/wiki/NCH_Software]).
- Official URL: https://www.nchsoftware.com/videopad/index.html [V-open, accessed 2026-12-20].
- Delivery: desktop download only. Page title "Video Editing Software for Everyone. Download Free, Windows & Mac. Easy Movie Editor." [V-open: https://www.nchsoftware.com/videopad/index.html, accessed 2026-12-20]. No browser or cloud version found.
- C1: FAIL (not SaaS; desktop download).
- C2: PARTIAL. Page H1 "VideoPad Video Editor"; title "Easy Movie Editor". "Editor" is a noun. The verb "edit" applied to movies appears in the title only; count as partial.
- C3: PASS on snippet evidence. Export formats AVI, WMV, MPG, 3GP, MP4, MOV, MKV, GIF, plus direct upload to YouTube, Vimeo, Flickr [V-snippet: https://www.nchsoftware.com/software/editing.html].
- C4: Wayback `nchsoftware.com/videopad/pricing&timestamp=20220601`: no snapshot [V-meta: https://archive.org/wayback/available?url=nchsoftware.com/videopad/pricing&timestamp=20220601, accessed 2026-12-20]. Freeware with optional paid versions [V-snippet: https://wikipedia.com/wiki/VideoPad_Video_Editor]. Mid-2022 paid plans: UNVERIFIED.
- C5: UNVERIFIED. No press release, filing or news item opened.
- Founding year: 1993 (company), first VideoPad release 2008 [V-snippet: https://wikipedia.com/wiki/NCH_Software].
- Primary job: create (video).
- Verdict: **OUT** (C1: desktop-only download). Also C5 UNVERIFIED.

### 5.7 Planpoint Viewer (website-builder-software, pos 1)

- Vendor: Planpoint (name from Capterra; official domain not reached).
- Official URL: UNVERIFIED. `https://www.planpoint.com/` fails TLS (curl exit 60, also with proxy CA bundle). No official URL in search results.
- Delivery: cloud SaaS, embeddable widget. Capterra deployment "Cloud/SaaS/Web" and "embedded into websites through HTML and website builders such as WordPress, Wix, and Webflow" [V-open: https://www.capterra.com/p/10050993/Planpoint/, accessed 2026-12-20].
- C1 horizontal: FAIL. "Planpoint is interactive floor plan software that allows real estate professionals to showcase property listings and manage inventory." [V-open: capterra page above]. Real estate vertical.
- C2 self-description: PARTIAL. Vendor text: "enables the creation of customizable stacking plans and site maps" [V-open: capterra page above]. Official homepage UNVERIFIED.
- C3 export or publish: PASS on embed evidence (embed into websites) [V-open: capterra page above]. Export files: UNVERIFIED.
- C4 incumbent: UNVERIFIED. Wayback query not run (domain not confirmed). Recent launch reported: "Planpoint Exits Stealth" [V-snippet: https://commercialobserver.com/2026/10/floor-plans-platform-planpoint/]. Date of launch not confirmed, and the article is dated 2026, so C4 likely fails, but that is not verified.
- C5 public evidence: PARTIAL. Commercial Observer article (2026) is a news item [V-snippet: https://commercialobserver.com/2026/10/floor-plans-platform-planpoint/]. Date is after t0; usable only as C5 evidence, not as a t0 fact.
- Founding year: UNVERIFIED.
- Primary job: communicate (sales showcase of listings).
- Verdict: **OUT** (C1: real estate vertical). C4 likely fails; UNVERIFIED.

### 5.8 Adobe Experience Manager (website-builder-software, pos 2)

- Vendor: Adobe Inc.
- Official URL: https://business.adobe.com/products/experience-manager/... (UNVERIFIED path; host not resolvable in this session).
- Delivery: enterprise cloud platform [V-snippet: https://business.adobe.com/blog/basics/adobe-experience-manager]. Cloud-native described by the snippet source.
- C1 horizontal: PARTIAL. Enterprise platform for "large organizations more than small ones" per third-party reviews [V-snippet: https://slashdot.org/software/p/Adobe-Experience-Manager]. Cross-industry claim: UNVERIFIED.
- C2 self-description: PARTIAL. "a marketer- and developer-friendly content management system for building and managing digital experiences" [V-snippet: https://www.adobe.com/hu/marketing/experience-manager.html] (non-US locale page; text not opened in full).
- C3 export or publish: PARTIAL. Publishing web pages is the product's core function per the same snippet source; file export not verified.
- C4 incumbent: UNVERIFIED. Wayback not run for AEM pricing path (no AEM pricing page confirmed).
- C5 public evidence: PASS (filing index), see 5.2 [V-meta: https://data.sec.gov/submissions/CIK0000796343.json, accessed 2026-12-20].
- Primary job: store and communicate (content management and publishing at enterprise scale). Creation is not the primary value proposition.
- Verdict: **OUT** (primary job is communicate and store; creation is not the primary value; enterprise-only). Low confidence: homepage not reached.

### 5.9 Miro (prototyping-software, pos 1)

- Vendor: Miro (founded 2011, per Miro newsroom snippet [V-snippet: https://miro.com/press-room/]; RealtimeBoard renamed Miro 2019 per third-party snippet [V-snippet: https://research.contrary.com/reports/miro]).
- Official URL: https://miro.com/ [V-open, accessed 2026-12-20].
- Delivery: cloud browser application. Homepage: "one AI-powered visual platform" [V-open: https://miro.com/, accessed 2026-12-20]. Cloud delivery is asserted by the homepage and not contradicted.
- C1 horizontal: PASS. Use cases on homepage span "Research", "Roadmap & Planning" and product development across teams [V-open: https://miro.com/, accessed 2026-12-20]. Cross-industry customer evidence: UNVERIFIED beyond these use cases.
- C2 self-description: FAIL. "Speed up product development from ideation to launch. Align teams, break tool silos and ship what customers need in one AI-powered visual platform." [V-open: https://miro.com/, accessed 2026-12-20]. No creation verb applied to an artifact. Verb "ship" and "align" are coordination verbs.
- C3 export or publish: PASS on snippet evidence. Board export as PDF, image or CSV; SVG and "anyone with the link" sharing described in third-party guides [V-snippet: https://help.miro.com/hc/en-us/articles/360017572754-Board-export; third-party: https://clickup.com/blog/how-to-export-from-miro/]. PNG status disputed across sources; official help page not opened (blocked).
- C4 incumbent: Wayback `miro.com/pricing&timestamp=20220601`: API error upstream 403 [V-meta: https://archive.org/wayback/available?url=miro.com/pricing&timestamp=20220601, accessed 2026-12-20]. UNVERIFIED for mid-2022 paid plans.
- C5 public evidence: PASS. Series C press release, January 2022 [V-snippet: https://miro.com/it/newsroom/miro-series-c/]; newsroom release 18 May 2022 [V-snippet: https://miro.com/newsroom/miro-next/]; release 14 Oct 2025 [V-snippet: https://miro.com/newsroom/miro-puts-ai-where-teams-work/].
- Founding year: 2011 [V-snippet: https://miro.com/press-room/].
- Primary job: coordinate (collaborative whiteboard for teams).
- Verdict: **OUT** (C2 fails: coordination language; primary job coordinate, consistent with the thesis exclusion of coordination tools). Note: thesis lists Miro as borderline; this test resolves it against the definition.

### 5.10 Adobe XD (prototyping-software, pos 2)

- Vendor: Adobe Inc.
- Official URL: https://www.adobe.com/products/xd.html. Blocked (curl 403; WebFetch ENOTFOUND). UNVERIFIED for all page content.
- Delivery: UNVERIFIED (desktop application historically; not verified here).
- C1: UNVERIFIED.
- C2: UNVERIFIED (homepage blocked).
- C3: UNVERIFIED (share and export not opened).
- C4: Wayback `adobe.com/products/xd/pricing&timestamp=20220601`: no snapshot [V-meta: https://archive.org/wayback/available?url=adobe.com/products/xd/pricing&timestamp=20220601, accessed 2026-12-20]. Mid-2022 paid plan: UNVERIFIED.
- C5 public evidence: PARTIAL. Adobe's maintenance-mode statement is reported in press and community threads; no official Adobe page opened. "Adobe halts further investment in XD following failed $20bn Figma acquisition attempt" [V-snippet: https://alternativeto.net/news/2024/2/adobe-halts-further-investment-in-xd-following-failed-20bn-figma-acquisition-attempt]; "Adobe's given up on UI design" [V-snippet: https://www.creativebloq.com/news/future-of-adobe-xd]. Also The Register, 31 Jan 2024 [V-snippet: https://www.theregister.com/2024/01/31/adobe_no_plans_to_invest/].
- Founding year: UNVERIFIED.
- Primary job: create (interface design), but product is in maintenance mode, not in development (per press).
- Verdict: **BORDERLINE**. C1 and C2 cannot be checked; the product's status (maintenance mode, no new features) weakens the case for an active creation product. Reclassify after the Adobe host is allowed.

---

## 6. Summary table

| Product | Capterra category | Delivery | C1 | C2 | C3 | C4 | C5 | Primary job | Verdict | One-line reason |
|---|---|---|---|---|---|---|---|---|---|---|
| MYPACKBRAIN | graphic-design-software | Cloud SaaS (Capterra) | FAIL | PARTIAL | UNVERIFIED | PARTIAL (2022-05-26 snapshot; plans UNVERIFIED) | UNVERIFIED | create | OUT | Vertical: packaging artwork for brands; no press item found. |
| Adobe Illustrator | graphic-design-software | Desktop plus beta web (snippet) | BORDERLINE (UNVERIFIED) | UNVERIFIED | PASS (snippet) | UNVERIFIED | PASS (10-K index) | create | BORDERLINE | Desktop-first; adobe.com blocked, cannot verify self-description. |
| AeriCast | presentation-software | App receiver plus signage | FAIL | FAIL | UNVERIFIED | PARTIAL (2022-11-28 snapshot, outside mid-2022) | UNVERIFIED | communicate | OUT | Meeting-room and signage; no creation verb. |
| Proclaim by Logos | presentation-software | Cloud plus Mac/PC installs | FAIL | PASS | PARTIAL | UNVERIFIED | PASS (2020 press release) | create | OUT | Church vertical ("built specifically for churches"). |
| Adobe Premiere Pro | video-editing-software | UNVERIFIED | UNVERIFIED | UNVERIFIED | UNVERIFIED | UNVERIFIED | PASS (10-K index) | create | BORDERLINE | Adobe host blocked; no verified evidence on main criteria. |
| VideoPad | video-editing-software | Desktop download only | FAIL | PARTIAL | PASS (snippet) | UNVERIFIED (no 2022 snapshot) | UNVERIFIED | create | OUT | Desktop download (Windows and Mac), not SaaS. |
| Planpoint Viewer | website-builder-software | Cloud embed | FAIL | PARTIAL | PASS (embed) | UNVERIFIED (likely recent launch) | PARTIAL (2026 news, after t0) | communicate | OUT | Real estate vertical; official site unreachable. |
| Adobe Experience Manager | website-builder-software | Enterprise cloud (snippet) | PARTIAL | PARTIAL | PARTIAL | UNVERIFIED | PASS (10-K index) | store and communicate | OUT | Enterprise CMS; publishing and management, not creation (low confidence). |
| Miro | prototyping-software | Cloud browser app | PASS | FAIL | PASS (snippet) | UNVERIFIED (API 403) | PASS (press releases 2022, 2025) | coordinate | OUT | Homepage uses coordination language, no creation verb. |
| Adobe XD | prototyping-software | UNVERIFIED | UNVERIFIED | UNVERIFIED | UNVERIFIED | UNVERIFIED | PARTIAL (press on maintenance mode) | create | BORDERLINE | In maintenance mode per press; Adobe host blocked. |

**Count:** OUT = 7 (MYPACKBRAIN, AeriCast, Proclaim by Logos, VideoPad, Planpoint Viewer, Adobe Experience Manager, Miro); BORDERLINE = 3 (Adobe Illustrator, Adobe Premiere Pro, Adobe XD); IN = 0.

**Read this before using the result.** No product is IN on verified evidence. Four of the ten are Adobe products, and Adobe's own pages were unreachable, so every Adobe verdict is BORDERLINE or rests on the 10-K index only. M1 should not read the seven OUT verdicts as a clean boundary result until the Adobe host is allowed and the Miro help center is reachable. Fixes that would settle the open cells: allow `www.adobe.com` and `business.adobe.com` (Illustrator, Premiere Pro, XD, AEM homepages, export help, pricing), allow `help.miro.com` (export and sharing), and supply the official Planpoint domain.

## 7. Open items for M1

1. Confirm the Adobe host is allowed, then re-run C1, C2, C3 for Illustrator, Premiere Pro, XD and AEM. Expected effect: Illustrator and Premiere Pro depend on desktop versus cloud delivery.
2. Confirm the Planpoint official domain, then run the Wayback query and the C2 homepage check.
3. Mid-2022 pricing (C4) is UNVERIFIED for 8 of 10 products, because snapshots did not load or the path differed. The Wayback availability API result is recorded per product above.
4. Sponsored placement could not be tested on the page data. If M1 needs that rule, the Capterra default sort (`sortby-sponsored`) would have to be replaced by a fixed sort, and the category lists re-fetched with that sort.
5. The thesis exclusions for suites and for coordination tools were not used as filters, following the protocol. Miro was tested and resolves OUT on C2.
