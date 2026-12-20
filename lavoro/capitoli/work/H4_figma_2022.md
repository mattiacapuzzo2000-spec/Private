# H4 fact base: Figma's business model at t0 (mid-2022) and its history to 2022

Worker: H4. Prepared 20 December 2026 (thesis work date). Evidence cut-off for the thesis: 30 November 2026. All web items accessed 2026-12-20 unless stated. Sources are cited by the keys below.

## Header

### Source key (opened and read by me unless marked otherwise)

| Key | Source | Level | URL |
|---|---|---|---|
| ADOBE-PR | Adobe, "Adobe to Acquire Figma", press release, 15 Sep 2022 (HTML read; PDF copy read and matches) | A (acquirer's statement on Figma metrics) | https://news.adobe.com/news/news-details/2022/adobe-to-acquire-figma ; PDF: https://news.adobe.com/assets/downloads/pdfs/2022/09/09152022adobetoacquirefigma.pdf |
| ADOBE-DECK | Adobe, "Adobe's Acquisition of Figma", investor presentation, 15 Sep 2022 (PDF text extracted) | A (acquirer) | https://www.adobe.com/cc-shared/assets/investor-relations/pdfs/bd98723y4hruejbfd.pdf |
| ADOBE-CALL | Adobe Q3 FY2022 earnings call script, 15 Sep 2022 (PDF text extracted) | A (acquirer) | https://www.adobe.com/cc-shared/assets/investor-relations/pdfs/ee98734bnf893.pdf |
| FIG-BLOG-22 | Figma blog, "Design needs everyone: new plans for companies that design together", 1 Feb 2022, by Amanda Kleha (Chief Customer Officer) | A | https://www.figma.com/blog/design-needs-everyone-new-plans-for-companies-that-design-together/ |
| FIG-BLOG-FEB22 | Figma blog, "What's new in Figma: February 2022" (read; no prices in it) | A | https://www.figma.com/blog/whats-new-in-figma-february-2022/ |
| P424 | Figma, Inc., final IPO prospectus (Rule 424(b)(4)), 31 Jul 2025 (full text extracted, 1,079,604 characters). Figures are 2023, 2024 and Q1 2025; FY2022 appears only in narrative and balance-sheet headcount | A | https://www.sec.gov/Archives/edgar/data/1579878/000162828025037014/figma424b4.htm |
| TC-FIGJAM | TechCrunch, "Figma introduces a whiteboard tool called FigJam", 21 Apr 2021 | C (press) | https://techcrunch.com/2021/04/21/figma-introduces-a-whiteboard-tool-called-figjam/ |
| WIKI | Wikipedia, "Figma" (funding dates and early history; each date cited there to press such as VentureBeat, TechCrunch, Forbes, BNN Bloomberg; I did not open those originals) | C (secondary aggregator) | https://en.wikipedia.org/wiki/Figma |
| PRICING-NOW | Figma pricing page as displayed on 2026-12-20 (current, NOT t0; read only to confirm the page exists and that plan names still match) | A (current) | https://www.figma.com/pricing/ |
| WB-API | Internet Archive availability API, queried 2026-12-20 for figma.com/pricing/ and figma.com/ at timestamp 20220601 (see section 4) | A (index only, no page content) | https://archive.org/wayback/available?url=figma.com/pricing/&timestamp=20220601&format=json |
| RELEASES | "Figma Releases" blog (blogspot), FigJam paid plans and Enterprise, Feb 2022. Third-party mirror, repeats FIG-BLOG-22 prices | C | https://figmareleases.blogspot.com/2022/02/introducing-figjam-paid-plans-and-figma.html |
| WS-PRICING | Third-party pricing sites found by web search (not opened as primary) | C / unverified | e.g. saaspricepulse, 360quadrants, saasgenius (see section 4) |

### What worked
- Adobe press release (HTML and PDF), Adobe investor deck and call script, both read in full for the relevant passages. All figures in the Adobe documents are Adobe's own statement of Figma metrics as of 15 Sep 2022, not audited.
- Prospectus (424B4) downloaded from the URL already used in the case file. Full text searched for 2022, gross margin, net dollar retention, paid customers, self-serve, plans, employees, offices, funding (preferred stock table, note 10).
- Figma blog of 1 Feb 2022: this is the only primary 2022 source for plan prices I could open.
- Wayback availability API answered (snapshot URLs obtained, see section 4).

### What failed or was not possible
- **web.archive.org is not reachable from this container** (curl exit 6, "Could not resolve host"). The 2022 pricing snapshot could not be opened or read. Only the availability API result is recorded.
- archive.ph and the Wayback CDX endpoint also unreachable (no response).
- Adobe "Figma Fast Facts" PDF URL returns a soft 404 (an Adobe newsroom page dated 9 Dec 2026, not a fact sheet). Not used.
- Adobe investor-relations text is in PDFs; the Adobe pages in web search were used only through the PDFs I opened.
- Guessed URLs that returned 404: TechCrunch 3 Dec 2015 (Series A), TechCrunch 15 Feb 2019 (Series C), a guessed Figma blog URL for the Series D. Funding dates therefore rest on WIKI, not on the original articles.
- No 2022 Figma help-center or pricing page was found in search that carries 2022 prices. Professional and Organization 2022 prices remain UNVERIFIED (section 4).
- FY2022 revenue, FY2022 gross margin, FY2022 net dollar retention and FY2022 paid customers are not in the 424B4. Figma had no public filing for 2022 (IPO July 2025). No primary 2022 revenue figure was found.

---

## 1. History to 2022: timeline

| Date | Event | Source | Label |
|---|---|---|---|
| Oct 2012 | Figma, Inc. incorporated in Delaware. Dylan Field CEO "since October 2012" | P424 ("We were incorporated in the State of Delaware in October 2012") | V-open P424 |
| 2012 | Dylan Field and Evan Wallace start the company while studying at Brown; Field takes a Thiel Fellowship and leaves college after two and a half years | P424 (director bio: "Field attended Brown University for two and a half years before accepting a Thiel Fellowship"); WIKI (Field named Thiel Fellow in 2012) | V-open P424; WIKI |
| Jun 2013 | Seed round, USD 3.8 M (lead Index Ventures and Terrence Rohan) | WIKI. Cross-check: P424 preferred table shows Series Seed liquidation preference USD 3,889 thousand | WIKI; V-open P424 (amount roughly matches) |
| 3 Dec 2015 | Invite-only preview opens; Series A USD 14 M led by Greylock (Dec 2015) | WIKI (preview date and Series A, citing VentureBeat and TechCrunch, 3 Dec 2015) | C / WIKI, originals not opened |
| 2015 (per P424) | "We launched Figma Design in 2015 using powerful WebGL technology to bring design into the browser for the first time." Note conflict with 2016 in the case file | P424 | V-open P424 |
| 27 Sep 2016 | First public release | WIKI (citing Figma launch note; not opened) | C / WIKI. **Conflict with P424 (2015)** |
| 2017 | "as we began charging for Figma in 2017, this drove conversions from free to paid plans" | P424 | V-open P424 |
| Feb 2018 | Series B USD 25 M (lead Kleiner Perkins) | WIKI; P424 preferred table Series B USD 24,995 thousand liquidation preference | WIKI; V-open P424 (amount) |
| 2018 | Organization plan launched; first sales rep hired the same year | P424: "We hired our first sales rep in 2018, the same year we launched our Organization plan." | V-open P424 |
| Feb 2019 | Series C USD 40 M (lead Sequoia) | WIKI (citing TechCrunch 15 Feb 2019, not opened); P424 Series C USD 40,000 thousand | WIKI; V-open P424 (amount) |
| 2019 | Community resources launched (templates, plugins, assets); plugins arrive | P424: "In 2019, we launched our Community resources for Figma" | V-open P424 |
| Apr 2020 | Series D USD 50 M (lead Andreessen Horowitz), valuation about USD 2 B | WIKI (citing Forbes, 30 Apr 2020); P424 Series D USD 49,883 thousand liquidation preference | WIKI (valuation is press-reported); V-open P424 (amount) |
| 2020 | First office outside the US, London (EMEA hub) | P424 | V-open P424 |
| 21 Apr 2021 | FigJam launched as whiteboard tool (beta). Figma Feb 2022 blog: "We launched FigJam into beta last April" | TC-FIGJAM; FIG-BLOG-22 | V-open TC-FIGJAM; V-open FIG-BLOG-22 |
| Jun 2021 | Series E USD 200 M at USD 10 B valuation (lead Durable Capital Partners per WIKI; Bloomberg-sourced report dated 24 Jun 2021). P424 Series E liquidation preference USD 197,574 thousand | WIKI (citing BNN Bloomberg, 24 Jun 2021); P424 | WIKI (valuation); V-open P424 (amount) |
| 1 Feb 2022 | FigJam out of beta; paid FigJam plans; new Enterprise plan. Enterprise and FigJam prices: USD 75 and USD 5 per editor per month; FigJam paid plans "start at $3 per editor" | FIG-BLOG-22 (primary quote); RELEASES (same prices) | V-open FIG-BLOG-22 |
| Feb 2022 | Enterprise plan: custom workspaces, delegated admin, SCIM role setting, guest access policy (feature list in FIG-BLOG-22) | FIG-BLOG-22; FIG-BLOG-FEB22 (repeats launch) | V-open FIG-BLOG-22 |
| Apr 2022 | Secondary sales of Series C preferred stock by 5% holders (Greylock, Kleiner Perkins, Sequoia) at USD 32.00 per share, 78,125 shares each (USD 2.5 M each). **Flag:** the preferred table shows an original Series C issue price of USD 1.0978 per share, so the USD 32.00 figure needs checking before use | P424 (related-party transactions) | V-open P424 (price as printed; inconsistent, do not use as a valuation) |
| 2022 | Offices opened in Paris, Berlin and Tokyo (first Japan and Asia-Pacific office) | P424: "In 2022, we launched two more offices in Europe, in Paris and Berlin, and opened our first Japan and Asia-Pacific office in Tokyo." | V-open P424 |
| 2022 | Community members enabled to monetize their content ("In 2022, we also enabled our community members to monetize the content that they created and published") | P424. **Conflict to check:** a Figma forum thread and a 2023 platform post place native paid resources in January 2023 (not opened in full; see section 5) | V-open P424; C (conflict) |
| 2022 | Enterprise plan launched in 2022 (P424 repeats the Feb 2022 launch) | P424 | V-open P424 |
| 2022 | Google for Education partnership (FigJam and Figma on Chromebooks) | WIKI (citing Google announcement, not opened) | C / WIKI |
| 15 Sep 2022 | Adobe agrees to acquire Figma for about USD 20 B, "approximately half cash and half stock", plus about 6 M RSUs for CEO and employees; close expected in 2023; Field to stay as CEO | ADOBE-PR | V-open ADOBE-PR |
| 15 Sep 2022 | Adobe deck: "~850 employees" (headcount at announcement) | ADOBE-DECK | V-open ADOBE-DECK |
| 31 Dec 2022 | 1,014 employees | P424: "The number of our employees has grown from 1,014 as of December 31, 2022 to 1,646 as of March 31, 2025." | V-open P424 |
| Beyond 2022 (out of t0 scope, only for orientation) | Deal abandoned 18 Dec 2023; IPO 31 Jul 2025 at USD 33 (prospectus dated 31 Jul 2025 per case file) | Not re-verified in this session (case file S38; P424 confirms the 2022 merger agreement and 2023 termination in its narrative, line on "mutually agreed to terminate the Merger Agreement in 2023") | V-open P424 (termination in 2023 only) |

Note on the 2012 founding year: Adobe's call script says Figma was "launched ... as the first design tool purpose-built for the web in 2012" (ADOBE-CALL, p. 5-6). That reads as a founding date, not a product launch. The prospectus and Wikipedia date the product to 2015-2016.

---

## 2. Business model at t0 (mid-2022): WHO, WHAT, HOW, ECONOMICS

Framework follows the course (Parolini, 2021; note_slide_corso.md section 0): WHO = target market and buying centre; WHAT = value proposition; HOW = firm structure, channels and network; ECONOMICS = revenue model and cost structure.

| Dimension | Facts at mid-2022 (t0) | Source(s) | Label |
|---|---|---|---|
| **WHO: customer segments** | (a) Designers and "a new generation of millions of designers and developers and a loyal student following" (Adobe, 15 Sep 2022). (b) Product teams: "product designers, developers, students and knowledge workers" (Adobe deck slide "Devoted of millions of product designers, developers, students and knowledge workers around the globe"). (c) Enterprises: Cisco, Dell and Grammarly named as design partners for the Enterprise plan ("After nearly a year of working closely with companies like Cisco, Dell, and Grammarly"). (d) Free users on Starter and free education plans (education offer present in 424B4 for "students and educators"; date of origin not confirmed for 2022). | ADOBE-PR; ADOBE-DECK; FIG-BLOG-22; P424 | V-open (each) |
| **WHO: users vs payers vs deciders** (buying centre) | User: designers, developers, PMs, marketers, project managers (Adobe deck user-role chart lists Designer, Developer, Project Manager, Marketer, Other; no shares printed in the text I extracted). Payer: the organization on paid plans, billed per seat. Decider: team or design leader and, for Enterprise, IT/admins (Enterprise features: SCIM, admin delegation, guest policy). In 2022 the non-designer share of users is not disclosed; the 2025 prospectus says two-thirds of MAU are non-designers. | ADOBE-DECK; FIG-BLOG-22 (admin features); P424 (MAU 2025) | V-open; 2022 split UNVERIFIED |
| **WHAT: value proposition** | Browser-based design tool, "web-first", multiplayer interface design: "Figma's web-based, multi-player capabilities" (Adobe). Design systems and libraries; collaboration in one link. Adobe: Figma "is making it possible for everyone who designs interactive mobile and web applications to collaborate through multi-player workflows, sophisticated design systems and a rich, extensible developer ecosystem." FigJam whiteboard (beta Apr 2021, out of beta and paid 1 Feb 2022). Developer ecosystem: "over 2,000 publicly available plugins, which have been utilized by millions of users" and "dozens of widgets" (Adobe deck, Sep 2022). | ADOBE-PR; ADOBE-DECK; FIG-BLOG-22; TC-FIGJAM | V-open |
| **WHAT: product portfolio** | Two products at t0: Figma (all-in-one product design platform) and FigJam (online whiteboard for teams) (Adobe deck "Figma products" slide). No generative AI product at t0 in the sources I opened (not checked against 2022 release notes; flag, see section 5). | ADOBE-DECK | V-open ADOBE-DECK; AI absence UNVERIFIED |
| **WHAT: plans at t0** | Starter (free), Professional (paid, individuals and small teams), Organization (paid, multiple teams; since 2018), Enterprise (paid, multiple products or brands; launched 2022). Early plans: "Starter (our free plan) and Professional (our paid plan)". Current (2025) plan descriptions are in P424, same names. | P424 (plans section and history); FIG-BLOG-22 (Enterprise) | V-open P424; V-open FIG-BLOG-22 |
| **HOW: architecture** | Web-first, WebGL and WebAssembly rendering in the browser (P424: "After experimenting with a powerful technology called WebGL ... they launched Figma"). | P424; WIKI (architecture: Skew, C++, WebGL, WebAssembly) | V-open P424; WIKI |
| **HOW: channels and sales motion** | Product-led growth with a self-service option on Figma.com: "We have an automated and highly efficient self-service option, available through Figma.com." Plus direct sales: "We have a direct sales process through which we partner with customers to set up new accounts, upgrade customers across plans, and expand existing accounts." First sales rep hired 2018. The split between self-serve and sales revenue in 2022 is NOT disclosed. | P424 (business model section, 2025 filing describing the model; history states the 2018 sales hire) | V-open P424 (model as of 2025, applied to 2022 with caution) |
| **HOW: community and ecosystem** | Community resources since 2019 (templates, plugins, assets); "community members to monetize the content that they created and published" in 2022 (P424). Community count in 2022: "over 2,000 publicly available plugins" (Adobe deck). In 2025: 250,000 Community resources and more than 10,000 plugins and widgets (P424). | P424; ADOBE-DECK | V-open |
| **HOW: partners and acquisitions** | Adobe acquisition agreement (15 Sep 2022). Partnership with Google for Education (2022, secondary). Investments through Figma Ventures (e.g. USD 200,000 in Stackblitz, April 2022, per P424 related-party section). | ADOBE-PR; WIKI; P424 | V-open ADOBE-PR, P424; WIKI |
| **HOW: geography and offices** | London (2020), Paris and Berlin (2022), Tokyo (2022). Users "outside the United States" most of the time; in 2025 85% of MAU and 53% of revenue were non-US (Q1 2025, not 2022). | P424 | V-open P424 |
| **HOW: community events** | Config conference (annual) exists by 2025; 2022 edition not checked. | none opened | UNVERIFIED for 2022 |
| **ECONOMICS: revenue model** | Subscription sold "per seat": "Access to Figma is sold as an annual or monthly subscription, per seat." (P424, 2025 description of model). In 2022 prices are stated "per editor per month" (FIG-BLOG-22). Freemium: free Starter plan and free education plans; paid plans billed per seat. Deferred revenue: 32% of 2023 revenue came from the deferred balance at 31 Dec 2022 (P424, note on deferred revenue), i.e. annual prepayment is common. | P424 (business model; deferred revenue note); FIG-BLOG-22 | V-open P424; V-open FIG-BLOG-22 |
| **ECONOMICS: 2022 list prices** | Enterprise: USD 75 per editor per month (Figma and FigJam priced per editor). Enterprise FigJam: USD 5 per editor per month. FigJam paid plans from USD 3 per editor (Organization-type unlimited shared whiteboards). Starter: free, FigJam includes three shared whiteboards with unlimited collaborators. **Professional and Organization 2022 prices: UNVERIFIED.** Third-party pages say Professional USD 12 per editor per month billed annually (USD 15 monthly) and Organization USD 45 per editor per month billed annually. These match the case file V-snippet numbers, but no primary 2022 price list was opened. | FIG-BLOG-22 (Enterprise, FigJam: primary); RELEASES (same); WS-PRICING (Professional and Organization: UNVERIFIED) | Enterprise and FigJam: V-open FIG-BLOG-22; Professional and Organization: UNVERIFIED |
| **ECONOMICS: unit economics stated by Adobe (Sep 2022)** | Expected net new ARR 2022 about USD 200 M; total ARR above USD 400 M exiting 2022; NDR "greater than 150 percent"; gross margin about 90%; positive operating cash flow; TAM about USD 16.5 B by 2025. These are Adobe's statements about Figma's own numbers (management figures as of 15 Sep 2022, not audited). | ADOBE-PR; ADOBE-DECK; ADOBE-CALL | V-open (acquirer statement; treat as claim) |
| **ECONOMICS: cost structure** | Development-based cost base (engineering and design staff; about 850 employees in Sep 2022; 1,014 at 31 Dec 2022). Cost of revenue is mainly technical infrastructure and hosting (2025 description in P424). Gross margin 2023 (computed from income statement): 91.2%; 2024: 88.3%. The variable cost per use is hosting cost; AI inference costs are a 2025 addition (P424), not a 2022 cost line. Operating margin is not in the sources for 2022. | P424 (income statement lines: 2023 revenue 504,874; cost of revenue 44,500; gross profit 460,374 thousand USD; 2024 revenue 749,011; cost of revenue 87,514; gross profit 661,497; cost of revenue description) | V-open P424 (computed ratios are mine, from printed values) |
| **ECONOMICS: funding and valuation** | Total convertible preferred liquidation preference across Seed to Series E: USD 330.3 M (USD 330,251 thousand, P424 note 10). Series E 2021 at USD 10 B valuation (press). Acquisition price USD 20 B (2022). | P424; WIKI (valuation); ADOBE-PR | V-open P424; WIKI (valuation) |
| **ECONOMICS: growth** | Expected net new ARR of about USD 200 M in 2022 (Adobe). Start-of-year ARR is not stated; my arithmetic from the Adobe figures (above USD 400 M exiting minus about USD 200 M added) implies about USD 200 M at the start of 2022, but this is not a reported number. NDR "benefited from the introduction of both FigJam and our new Enterprise plan" in Q1 2022 (P424; no number given for 2022). | ADOBE-PR; P424 | V-open |

---

## 3. Key figures

| Metric | Value | Period | Source | Exact quote if read | Label |
|---|---|---|---|---|---|
| Total ARR, exiting 2022 | "surpassing $400 million in total ARR exiting 2022" | 31 Dec 2022 (expected) | ADOBE-PR | "surpassing $400 million in total ARR exiting 2022" | V-open ADOBE-PR (acquirer projection) |
| Net new ARR, 2022 | "approximately $200 million in net new ARR this year" | FY2022 (expected) | ADOBE-PR | "is expected to add approximately $200 million in net new ARR this year" | V-open ADOBE-PR |
| Net dollar retention, 2022 | "greater than 150 percent" (best-in-class) | 2022 (expected at Sep 2022) | ADOBE-PR; ADOBE-DECK | "best-in-class net dollar retention of greater than 150 percent" | V-open ADOBE-PR. The 424B4 gives no 2022 number; it gives 122% at 31 Dec 2023 (below) |
| Net dollar retention, 2023 | 122% (later year, shows the drop) | 31 Dec 2023 | P424 | "Our Net Dollar Retention Rate was 122% and 134% as of December 31, 2023 and 2024, respectively" | V-open P424 |
| Net dollar retention, 2024 | 134% | 31 Dec 2024 | P424 | as above | V-open P424 |
| Gross margin, 2022 | "gross margins of approximately 90 percent" | FY2022 (Sep 2022 statement) | ADOBE-PR; ADOBE-DECK ("Efficient business model, with gross margins of ~90 percent") | "With gross margins of approximately 90 percent and positive operating cash flows" | V-open ADOBE-PR |
| Gross margin, 2023 (computed) | 91.2% (460,374 / 504,874) | FY2023 | P424 income table | n/a (computed by me) | V-open P424 + own computation |
| Gross margin, 2024 (computed) | 88.3% (661,497 / 749,011) | FY2024 | P424 | n/a | V-open P424 + own computation |
| Operating cash flow | "positive operating cash flows" | 2022 (Adobe) | ADOBE-PR | "Figma has built an efficient, high-growth business" | V-open ADOBE-PR (qualitative) |
| Revenue, FY2022 | NOT FOUND in P424 or ADOBE documents | FY2022 | P424 gives 2023 and 2024 only | n/a | UNVERIFIED (gap). Do not state |
| Revenue, FY2023 | USD 504.9 M (504,874 thousand) | FY2023 | P424 | "Our revenue was $504.9 million and $749.0 million for the years ended December 31, 2023 and 2024" | V-open P424 |
| Revenue, FY2024 | USD 749.0 M | FY2024 | P424 | as above | V-open P424 |
| Total addressable market | "approximately $16.5 billion by 2025" | 2022 projection to 2025 | ADOBE-PR; ADOBE-DECK | "Figma has a total addressable market of $16.5 billion by 2025" | V-open ADOBE-PR |
| Employees, 2022 | About 850 (Sep 2022) | 15 Sep 2022 | ADOBE-DECK ("~850 employees") | "~850 employees" | V-open ADOBE-DECK |
| Employees, 31 Dec 2022 | 1,014 | 31 Dec 2022 | P424 | "The number of our employees has grown from 1,014 as of December 31, 2022 to 1,646 as of March 31, 2025." | V-open P424 |
| Users, 2022 | "millions of designers and developers and a loyal student following" (no number) | 2022 | ADOBE-PR | "Figma has attracted a new generation of millions of designers and developers and a loyal student following." | V-open ADOBE-PR (qualitative, no MAU figure) |
| MAU, 2022 | NOT FOUND | 2022 | none | n/a | UNVERIFIED (gap) |
| MAU, Q1 2025 (later reference) | "over 13 million monthly active users" | Q1 2025 | P424 | "we had over 13 million monthly active users" | V-open P424 |
| Share of MAU outside US | 85% | Q1 2025 | P424 | "approximately 85% of our monthly active users were based outside of the United States" | V-open P424 (2025, not 2022) |
| Share of revenue outside US | 53% | Q1 2025 | P424 | "53% of our revenue came from non-U.S. markets during the same period" | V-open P424 (2025, not 2022) |
| Paid customers, 2022 | NOT FOUND | 2022 | none | n/a | UNVERIFIED (gap) |
| Paid customers, Mar 2025 (later reference) | "approximately 450,000" | 31 Mar 2025 | P424 | "approximately 450,000 Paid Customers globally as of March 31, 2025" | V-open P424 |
| Paid customers above USD 10k ARR (as printed) | 7,233 (Dec 2023); 10,517 (Dec 2024); 8,007 (Mar 2024); 11,107 (Mar 2025) | as stated | P424 KBM table | n/a (table column order inferred from header and NDR row) | V-open P424 (order inferred) |
| Paid customers above USD 100k ARR (as printed) | 630 (Dec 2023); 963 (Dec 2024); 701 (Mar 2024); 1,031 (Mar 2025) | as stated | P424 | n/a | V-open P424 (order inferred) |
| Revenue share from Organization and Enterprise plans | "approximately 70%" | FY2024 and Q1 2025 | P424 | "approximately 70% of our revenue for each of the year ended December 31, 2024 and the three months ended March 31, 2025, came from customers on Organization and Enterprise plans" | V-open P424 |
| Top ten customers, share of revenue | "less than 10%" | FY2023 and FY2024 | P424 | "Our top ten customers on a combined basis accounted for less than 10% of our revenue" | V-open P424 |
| Share of 2023 revenue from opening deferred balance | 32% | FY2023 | P424 | "Approximately 32% of revenue recognized during the year ended December 31, 2023 was from the deferred revenue balance as of December 31, 2022" | V-open P424 |
| Community resources and plugins | 2022: "over 2,000 publicly available plugins"; 2025: "over 250,000 Community resources" and "more than 10,000 plugins and widgets" | 2022 and 2025 | ADOBE-DECK (2022); P424 (2025) | see quotes | V-open |
| Countries with users | "users in over 150 countries" | 2025 | P424 | "today we have users in over 150 countries" | V-open P424 (2025) |
| Fortune 500 use | 95% (Fortune 500), 78% (Forbes Global 2000) | Mar 2025 | P424 | "95% of the Fortune 500 and 78% of the Forbes Global 2000" | V-open P424 (2025) |
| Enterprise plan price, t0 | USD 75 per editor per month | from 1 Feb 2022 | FIG-BLOG-22 | "cost $75 per editor per month and $5 per editor per month, respectively" | V-open FIG-BLOG-22 |
| FigJam Enterprise price, t0 | USD 5 per editor per month | from 1 Feb 2022 | FIG-BLOG-22 | as above | V-open FIG-BLOG-22 |
| FigJam paid price, t0 | "plans start at $3 per editor" | from 1 Feb 2022 | FIG-BLOG-22 | "For unlimited shared whiteboards for your entire organization, plans start at $3 per editor." | V-open FIG-BLOG-22 |
| Professional price, t0 | USD 12 per editor per month billed annually (USD 15 monthly) | 2022 | WS-PRICING (third-party) | n/a | UNVERIFIED (secondary only) |
| Organization price, t0 | USD 45 per editor per month, annual billing | 2022 | WS-PRICING (third-party; 360quadrants "Figma Pricing 2022") | n/a | UNVERIFIED (secondary only) |
| Starter price, t0 | Free | 2022 | FIG-BLOG-22 ("free on the Starter plan" for FigJam; Figma Starter "Like Figma" wording) and P424 ("Our Starter plan is free") | "Our Starter plan is free and is designed for working on personal projects." | V-open P424 (current definition); V-open FIG-BLOG-22 (2022 FigJam free) |
| Series E | USD 200 M at USD 10 B (June 2021) | Jun 2021 | WIKI (press); P424 (amount USD 197,574 thousand liquidation preference) | n/a | WIKI (valuation); V-open P424 (amount) |
| Series D | USD 50 M at about USD 2 B (April 2020) | Apr 2020 | WIKI (press); P424 (USD 49,883 thousand) | n/a | WIKI; V-open P424 |
| Series C | USD 40 M (Feb 2019) | Feb 2019 | WIKI; P424 (USD 40,000 thousand) | n/a | WIKI; V-open P424 |
| Series B | USD 25 M (Feb 2018) | Feb 2018 | WIKI; P424 (USD 24,995 thousand) | n/a | WIKI; V-open P424 |
| Series A | USD 14 M (Dec 2015) | Dec 2015 | WIKI; P424 (USD 13,910 thousand, Series A) | n/a | WIKI; V-open P424 (amount) |
| Seed | USD 3.8 M (June 2013) | Jun 2013 | WIKI; P424 (USD 3,889 thousand) | n/a | WIKI; V-open P424 (amount) |
| Total liquidation preference, Seed to E | USD 330.3 M | 31 Dec 2024 / 31 Mar 2025 | P424 note 10 | "Total ... 330,251" (thousands) | V-open P424 |
| Acquisition price, Adobe | About USD 20 B, about half cash and half stock; plus about 6 M RSUs | 15 Sep 2022 | ADOBE-PR | "approximately $20 billion, comprised of approximately half cash and half stock" | V-open ADOBE-PR |
| Series C secondary price, Apr 2022 | USD 32.00 per share (78,125 shares by each of Greylock, Kleiner Perkins, Sequoia) | Apr 2022 | P424 | n/a | V-open P424, but inconsistent with Series C issue price USD 1.0978; do not use as valuation |

---

## 4. Pricing 2022: plan names and list prices

- **Plan names at t0 (verified):** Starter (free), Professional, Organization, Enterprise. The 424B4 gives the same four names and says "in 2022, we launched our Enterprise plan" (P424). FigJam used Starter (free) and paid tiers from February 2022 (FIG-BLOG-22).
- **Unit and billing (verified for 2022 by the Feb 2022 blog):** prices quoted "per editor per month". The 424B4 describes the 2025 model as "per seat" subscriptions, annual or monthly.
- **Verified 2022 list prices:** Enterprise Figma USD 75 per editor per month; Enterprise FigJam USD 5 per editor per month; FigJam paid plans from USD 3 per editor (FIG-BLOG-22, 1 Feb 2022, primary).
- **Unverified 2022 list prices:** Professional USD 12 per editor per month billed annually (USD 15 monthly); Organization USD 45 per editor per month billed annually. Sources: third-party pricing sites found by search, one of them describing itself as "Figma Pricing 2022". No primary source opened. Do not state as fact in the chapter.
- **Viewers and commenters free:** the case file says viewers did not need a paid seat (V-snippet, launchspace.net). Not verified in a primary source in this session.
- **Wayback (WB-API), for the student to open manually:**
  - Pricing page, target 20220601: closest snapshot 20220529063644. URL: http://web.archive.org/web/20220529063644/https://www.figma.com/pricing/ (API result: status 200, available: true; returned by the API on 2026-12-20).
  - Homepage, target 20220601: closest snapshot 20220601160023. URL: http://web.archive.org/web/20220601160023/https://www.figma.com/
  - API query without the www prefix returned the same pricing snapshot.
  - I could not open these from the container (web.archive.org does not resolve here). The student should open the pricing URL, save a PDF, and confirm the list prices and seat names.
- **Current pricing page** (PRICING-NOW, 2026-12-20): exists with the same plan names. Current prices differ from 2022 (Figma restructured seats in 2025, per P424 and the case file). Not used as t0 evidence.

---

## 5. Verbatim quotes useful for the chapter

All quotes below were read by me in the source named. Quotes are exact apart from the stated cuts.

1. ADOBE-PR (press release, 15 Sep 2022): "Figma has attracted a new generation of millions of designers and developers and a loyal student following."
2. ADOBE-PR: "The company is expected to add approximately $200 million in net new ARR this year, surpassing $400 million in total ARR exiting 2022, with best-in-class net dollar retention of greater than 150 percent. With gross margins of approximately 90 percent and positive operating cash flows, Figma has built an efficient, high-growth business."
3. ADOBE-PR: "Founded by Dylan Field and Evan Wallace in 2012, the company pioneered product design on the web."
4. ADOBE-PR, Dylan Field: "With Adobe's amazing innovation and expertise, especially in 3D, video, vector, imaging and fonts, we can further reimagine end-to-end product design in the browser, while building new tools and spaces to empower customers to design products faster and more easily."
5. ADOBE-PR (transaction): "Adobe has agreed to acquire Figma for approximately $20 billion, comprised of approximately half cash and half stock, subject to customary adjustments."
6. ADOBE-PR: "Until the transaction closes, each company will continue to operate independently."
7. ADOBE-DECK (Figma overview slide): "Efficient business model, with gross margins of ~90 percent"; "Thriving developer ecosystem, with dozens of widgets and over 2,000 publicly available plugins, which have been utilized by millions of users"; "~850 employees".
8. ADOBE-CALL (Adobe Q3 FY2022 call script, around p. 5-6): "delivering world-class ARR growth and net dollar retention with a disciplined and efficient operating model."
9. FIG-BLOG-22 (Figma, 1 Feb 2022): "Starting today, companies can use Figma and FigJam on the Enterprise plan, which cost $75 per editor per month and $5 per editor per month, respectively."
10. FIG-BLOG-22: "Like Figma, FigJam will be free on the Starter plan, with access to unlimited personal whiteboards and three shared whiteboards with unlimited collaborators. For unlimited shared whiteboards for your entire organization, plans start at $3 per editor."
11. FIG-BLOG-22: "We launched FigJam into beta last April because we wanted to learn from our users."
12. FIG-BLOG-22: "As all types of teams embraced FigJam and more people contributed to the design process, Figma began to feel a bit crowded and overwhelming for users and administrators."
13. P424 (prospectus, 2025), history: "In Figma's early days, our customers could choose from one of two plans: Starter (our free plan) and Professional (our paid plan)."
14. P424, history: "As teams grew with Figma, companies started to standardize their systems and processes on our platform."
15. P424: "Users started inviting their collaborators to join them in Figma, and as we began charging for Figma in 2017, this drove conversions from free to paid plans."
16. P424: "We hired our first sales rep in 2018, the same year we launched our Organization plan."
17. P424: "in 2022, we launched our Enterprise plan, with features like custom team workspaces, advanced security, and private APIs to meet the needs of our largest customers."
18. P424 (business model, 2025 description): "Access to Figma is sold as an annual or monthly subscription, per seat."
19. P424: "We have an automated and highly efficient self-service option, available through Figma.com."
20. P424: "We have a direct sales process through which we partner with customers to set up new accounts, upgrade customers across plans, and expand existing accounts."
21. P424: "In 2022, our Net Dollar Retention Rate benefited from the introduction of both FigJam and our new Enterprise plan in the three months ended March 31, 2022."
22. P424: "In 2022, we also enabled our community members to monetize the content that they created and published."
23. P424: "In 2022, we launched two more offices in Europe, in Paris and Berlin, and opened our first Japan and Asia-Pacific office in Tokyo."
24. P424: "The number of our employees has grown from 1,014 as of December 31, 2022 to 1,646 as of March 31, 2025."
25. P424: "We launched Figma Design in 2015 using powerful WebGL technology to bring design into the browser for the first time."

Quotes NOT to use: the phrase "rapidly introduce and monetize new products" (case file wording; not found in the text I read); the Starter "up to 2 editors" language (third-party only).

---

## 6. Open issues

1. **Professional and Organization 2022 prices**: UNVERIFIED. Only third-party sources. Needs the Wayback pricing page (opened by the student) or a Figma help article from 2022. Until then, state only the verified Enterprise, FigJam and Starter facts.
2. **Launch year conflict**: P424 says the product launched in 2015 ("We launched Figma Design in 2015"); WIKI gives a December 2015 invite-only preview and a public release on 27 Sep 2016; the case file says 2016. Adobe's call script calls 2012 the launch year. Choose one line for the chapter (suggest: founded 2012, product in preview 2015 and public 2016 per WIKI, noting P424 wording).
3. **Community monetization date**: P424 says 2022; a Figma forum thread and a 2023 platform post say paid resources on the Community were opened natively in January 2023 and earlier paid resources went through third-party payments. Keep "2022 (per P424)" with a note; check a Figma 2022 blog or help article.
4. **Series C secondary price**: P424 shows USD 32.00 per share for an April 2022 secondary purchase; the preferred table shows an original Series C issue price of USD 1.0978. Probably a split or a different class, but not explained in my extract. Do not use as a valuation point.
5. **Funding dates and valuations** (Seed to Series E): amounts match the P424 preferred table, but dates and lead investors come from WIKI, which cites press I did not open. The original TechCrunch and Forbes pieces were not fetched (guessed URLs 404). Primary Figma or investor press releases for the rounds were not found. The Series E valuation of USD 10 B is press-reported (BNN Bloomberg per WIKI).
6. **FY2022 revenue**: not in the 424B4 (only 2023 and 2024). No primary source for FY2022 revenue found. The ARR figures from Adobe (USD 400 M exiting 2022) are the only 2022 scale metric.
7. **FY2022 NDR and paid customers**: not disclosed in the 424B4. The 2022 NDR is only "greater than 150 percent" from Adobe (expected, Sep 2022).
8. **AI features at t0**: the case file says no generative AI features existed at t0 (first native AI features Nov 2023). I did not check the 2022 release notes, so the claim is not verified in this session.
9. **Self-serve vs sales share in 2022**: not disclosed. The 424B4 describes the model in 2025 only.
10. **Adobe figures are the acquirer's statements**: all ARR, NDR, gross margin and cash flow figures for 2022 come from Adobe's September 2022 materials, prepared with Figma management information. They are not audited and were never reported in a Figma filing.
11. **Wayback**: t0 pricing and homepage snapshots identified but not read. Student to open and confirm the 2022 prices.
12. **Adobe fact sheet**: the Figma Fast Facts PDF link on the Adobe press page returns a soft 404. No Adobe investor slide with additional Figma metrics found beyond the deck above.
13. **Adobe headcount vs Figma headcount**: Adobe deck "~850 employees" (Sep 2022) vs P424 1,014 at 31 Dec 2022. Both are cited; the difference is three months and possibly definitional.
14. **Chapter wording**: avoid the phrase "rapidly introduce and monetize new products" (case file wording, not found in the sources read).
15. **Case file S12 and the 2026 "Adobe deal" and "Weavy" items** are outside t0 and were not re-checked here.

## Tool note on labels

Labels used: V-open (opened and read by me in the source named, accessed 2026-12-20); V-open P424 (figure from the prospectus text I extracted; computed ratios are marked); WIKI (secondary aggregator, original press not opened); C (press or third-party); UNVERIFIED (no primary source found, or conflict). No [M] (from memory) items are used in this file.
