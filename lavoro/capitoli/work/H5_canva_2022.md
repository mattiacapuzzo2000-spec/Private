# H5, Canva in mid-2022 (t0) and its history to 2022: verified fact base

Worker: H5. For: M2 (Chapter 2, "The cases before AI", Canva section). Work date: 20 December 2026. Access date for all items: 2026-12-20. Scope: t0 = mid-2022. Later events appear only where they describe 2022 or give context, and are dated.

## 0. Header

### Labels used
- [V-open: URL, accessed 2026-12-20]: I downloaded the page (curl, text extracted locally) and read the claim there.
- [V-snippet: URL]: seen only in a search-result summary or title. Not opened.
- [REG: id]: taken from `casi/canva.md` (previous session, that file says V-open on 2026-11-07). I could not re-open it today when the host was blocked; the row id is given.
- [M]: from memory. Not used for any figure below.
- UNVERIFIED: not confirmed in any source I could open. Reason given.

### Sources used (opened today)
| Source | Type | Access | Used for |
|---|---|---|---|
| Wikipedia, en.wikipedia.org/wiki/Canva (raw wikitext, `action=raw`) | Level C | [V-open: https://en.wikipedia.org/w/index.php?title=Canva&action=raw, accessed 2026-12-20] | founding, 2017 profitability, 2018-2022 funding, acquisitions, Education, Enterprise dates |
| Business Wire release of 13 Sep 2022 (Visual Worksuite / Canva Create), copy on Korea Newswire, https://www.newswire.co.kr/newsRead.php?no=951323 and B&T copy https://www.bandt.com.au/canva-unveils-suite-of-new-products-as-part-of-inaugural-canva-create/ | Level A (company release, syndicated) | [V-open, accessed 2026-12-20] | 85m users, 4m paying, 180 designs/s, product list |
| Business Wire release of 12 Oct 2022 (100m MAU), copy on Korea Newswire, https://koreanewswire.co.kr/newsRead.php?no=953317 | Level A (syndicated) | [V-open, accessed 2026-12-20] | 100m MAU, 190 countries |
| Startup Daily, 6 May 2026, https://www.startupdaily.net/other/canva-smacked-with-792000-in-fines-for-lodging-fy24-financials-11-months-late/ | Level C reporting ASIC filings | [V-open, accessed 2026-12-20] | statutory revenue 2022-2024 |
| Capital Brief, 22 Sep 2025, https://www.capitalbrief.com/newsletter/canvas-cash-clash-dd547d39-a22b-4772-b6a5-99fd13102c0a/ | Level C | [V-open, accessed 2026-12-20] | 2022 revenue $936m, loss $222m (conflict, see section 4) |
| ASIC media release 26-090MR, https://asic.gov.au/about-asic/news-centre/find-a-media-release/2026-releases/26-090mr-canva-group-pays-792-000-in-infringement-notices-for-failing-to-lodge-financial-reports-on-time/ | Level A (regulator) | [V-open, accessed 2026-12-20] | ASIC entities, FY24 lodgement, restructure |
| ABR (Australian Business Register) entry, https://abr.business.gov.au/ABN/View/80158929938 | Level A (register) | [V-open, accessed 2026-12-20] | entity name and ABN of Canva Pty Ltd (name and ABN only; the page did not show status or type in my extraction) |
| AFR, 26 Jul 2022, "Blackbird reveals Canva's $14b plunge in value", https://www.afr.com/chanticleer/blackbird-reveals-canva-s-14b-plunge-in-value-20220726-p5b4k7 | Level C (press, 2022) | [V-open, accessed 2026-12-20] | mid-2022 valuation mark (US$25.6bn) |
| Print21, Oct 2022, "Canva users soar past 100 million a month", https://www.print21.com.au/commercial/canva-users-soar-past-100-million-a-month | Level C (trade press, weak) | [V-open, accessed 2026-12-20] | 11m paying users (conflicts with company), 3,200 staff, US$1bn recurring revenue. Same article says "founded ... by three Melbourne friends" (wrong: Perth per Wikipedia and company) |
| Startup Daily, 14 Sep 2022, https://www.startupdaily.net/topic/global-tech/canva-visual-worksuite/ | Level C (press, 2022) | [V-open, accessed 2026-12-20] | "valuation cut by a third to a still staggering $37 billion", currency not stated |
| Computerworld, Sep 2022, https://www.computerworld.com/article/3673670/canva-launches-workplace-product-suite-to-improve-visual-collaboration.html | Level C (press, 2022) | [V-open, accessed 2026-12-20] | "last year ... $200 million at a $40 billion valuation"; Whiteboards "launched last month" |
| PricingSaaS, https://pricingsaas.com/companies/canva (2026 snapshot only) | Level C | [V-open, accessed 2026-12-20] | confirmed no 2022 pricing data on the site |
| usagepricing.com/blueprint/canva | Level C | [V-open, accessed 2026-12-20] | 2026 prices only; does not give 2022 |
| Canva newsroom 10 Apr 2025 (Visual Suite 2.0), https://www.silicon.co.uk/press-release/canvas-biggest-launch-yet-introduces-visual-suite-2-0-to-redefine-creativity-and-productivity | Level A (syndicated) | [V-open, accessed 2026-12-20] | "biggest product launch since founding in 2012"; "launch of Canva's Visual Suite in 2022"; "Launched in 2013" |
| Wayback availability API | Level A (archive index) | [V-open: https://archive.org/wayback/available?url=canva.com/pricing&timestamp=20220601, accessed 2026-12-20] | snapshot location only |

Facts taken from the earlier case file `casi/canva.md` are labelled [REG: canva.md, row] and were not re-opened today: TechCrunch 23 May 2024, TechCrunch 3 Sep 2024, TechCrunch 18 Feb 2026 (all 403 today from curl; WebFetch DNS failure).

### What failed
- **canva.com (newsroom, pricing, help):** WebFetch returned "getaddrinfo ENOTFOUND www.canva.com". curl reached canva.com/help/canva-teams-billing/ but got HTTP 403. No Canva page was opened today. Official 2022 pricing and newsroom pages are therefore not verified.
- **Wayback snapshot content:** the availability API works (section 6), but `web.archive.org` pages returned HTTP 000 (timeout) for the 9 June 2022 pricing snapshot, both with and without `id_`, and the CDX index also timed out. **The 2022 price list is UNVERIFIED.**
- **businesswire.com:** WebFetch DNS failure; curl timeout. Read through syndicated copies (Korea Newswire, B&T, ANSA, Silicon UK).
- **techcrunch.com, forbes.com, petapixel.com, mb.com.ph, sec.gov:** HTTP 403 via curl; WebFetch DNS failure for techcrunch. Their content is cited only from search snippets or earlier register rows.
- **Fortune (Sep 2022 launch, Oct 2022 interview):** not opened; only search summaries.
- The WebFetch tool could not reach some hosts that curl reaches (en.wikipedia.org, startupdaily.net). I used curl for those.

---

## 1. History timeline to 2022

Dates as stated by the source. Where sources differ, both are given.

| Date | Event | Source | Label |
|---|---|---|---|
| 1 Jan 2013 (Wikipedia infobox and text: "founded in Perth, Australia ... on 1 January 2013") | Founding by Melanie Perkins, Cliff Obrecht, Cameron Adams. Wikipedia's infobox also says the company is "Canva Pty Ltd" in Sydney (HQ). | Wikipedia raw, 2026-12-20 | [V-open: Wikipedia raw URL above], level C |
| 2012 (company wording) | "biggest product launch since founding in 2012" (Canva press release, 10 Apr 2025) | silicon.co.uk copy | [V-open: silicon.co.uk URL above], level A. Conflicts with Wikipedia's 1 Jan 2013. Use Canva's wording and note the conflict. |
| 2013 (launch, Aug 2013 per Wikipedia infobox "released Aug 2013") | Browser-based editor launched. "Launched in 2013" in the 2022 Business Wire release (boilerplate, 12 Oct 2022). | Korea Newswire copy of BW 12 Oct 2022; Wikipedia infobox | [V-open], levels A and C |
| Mar 2013, Jul 2014, May 2015 | Early funding rounds (US$3m, US$3.6m, US$6m) | Wikipedia reference list (TechCrunch titles only) | [V-snippet: Wikipedia reference titles], level C. Amounts from titles only |
| Oct 2015 | US$15m Series A "valued at $165 million" | Wikipedia reference title (TechCrunch 6 Oct 2015) | [V-snippet], level C |
| 2015 | "Canva for Work" / business launch (May 2015 raise of US$6m; "Canva Pro" for organisations) | Wikipedia reference titles; Canva newsroom "announcing canva for work" (snippet) | [V-snippet], level C/A. Year of the Canva Pro launch: UNVERIFIED (see section 7) |
| 2017 | "reached profitability and had 294,000 paying customers" | Wikipedia | [V-open: Wikipedia raw], level C. Only source for 2017 profitability in the sources I opened. Other sources say FCF profit "every year since 2017" (Fortune, Oct 2022, via search summary, [V-snippet]) |
| Jan 2018 | A$40m raise from Sequoia, Blackbird and Felicis at A$1bn valuation (Wikipedia citing BBC, 9 Jan 2018) | Wikipedia | [V-open: Wikipedia raw], level C |
| 2018 | Acquisition of Zeetings (presentations start-up), undisclosed | Wikipedia citing SmartCompany | [V-open: Wikipedia raw], level C |
| May 2019 | Acquisition of Pixabay and Pexels (free stock photo sites, Germany) | Wikipedia citing TechCrunch 17 May 2019 | [V-open: Wikipedia raw], level C |
| May 2019 | Data breach (about 139m users' data) | Wikipedia citing ZDNet 24 May 2019 | [V-open: Wikipedia raw], level C. Context only |
| Oct 2019 | "Canva for Enterprise" launched (Wikipedia). Company says enterprise product was "more geared toward teams" | Wikipedia; TechCrunch 23 May 2024 quote via case file | [V-open: Wikipedia], [REG: canva.md C, WHO] |
| Dec 2019 | Canva for Education, "a free product for educational institutions" | Wikipedia citing Business Insider Australia, 6 Dec 2019 (BI page not opened) | [V-open: Wikipedia raw], level C |
| 2019 to 2020 | Move from individuals to "small teams from between five and 100 users" (Cam Adams, TechCrunch, 23 May 2024) | case file | [REG: canva.md C, WHO], level C |
| 2020 | Canva Teams (flat price for up to five people) launched. Date: UNVERIFIED. Only the 2020 date in the case file, and no primary source | case file; search results gave no date | [REG: canva.md C], UNVERIFIED |
| Jun to Jul 2020 | FedEx Office and Office Depot partnerships (US) | Wikipedia citing TechCrunch 17 Jun 2020 | [V-open: Wikipedia raw], level C |
| Feb 2021 | Acquisition of Kaleido.ai (Austria) and Smartmockups (Czech Republic) | Wikipedia citing Bloomberg, 22 Feb 2021 | [V-open: Wikipedia raw], level C |
| Apr 2021 | Valuation "balloons to 15 billion" (Fortune headline, 6 Apr 2021). Currency not clear from title | Fortune URL title | [V-snippet: https://fortune.com/2021/04/06/aussie-design-startup-canvas-valuation-balloons-to-15-billion/]. Not used in the chapter unless checked |
| 14 Sep 2021 | US$200m raise at US$40bn valuation; "value peaking that year at US$40 billion" | Wikipedia citing Forbes 14 Sep 2021 (Forbes page blocked); Computerworld Sep 2022: "last year the company raised $200 million at a $40 billion valuation" | [V-open: Wikipedia raw], level C; [V-open: Computerworld URL], level C |
| Sep 2021 | Company said annualised revenue would pass US$1bn by end-2021 | search summary of 2021 coverage | [V-snippet], UNVERIFIED in a primary source |
| 26 Jul 2022 | Blackbird cuts Canva valuation by US$14.4bn to **US$25.6bn** ("mark-to-market" methodology) | AFR, 26 Jul 2022 | [V-open: AFR URL above], level C (press on a VC mark) |
| Feb 2022 | Acquisition of Flourish (London, data visualisation) | Wikipedia citing TechCrunch 2 Feb 2022; Computerworld Sep 2022 | [V-open: Wikipedia raw], level C |
| Aug 2022 | Whiteboards launched (before the Visual Worksuite; "launched last month" in a Sep 2022 article) | Computerworld Sep 2022 | [V-open: Computerworld URL], level C |
| 13 Sep 2022 (Business Wire release date from release ID; Startup Daily article 14 Sep; ABS-CBN and B&T 15 Sep) | **Visual Worksuite** (Docs, Websites, Whiteboards, Video, Data Visualisation) unveiled at the inaugural **Canva Create** event in Sydney. Release: "more than 85 million global users", "more than 4 million paying customers ... Canva for Teams" | Business Wire release (Korea Newswire, B&T copies); Startup Daily 14 Sep 2022 | [V-open: Korea Newswire and B&T URLs above], level A (company). Date differs by one to two days across outlets |
| 14 Sep 2022 | Startup Daily: valuation "cut by a third to a still staggering $37 billion" (A$ implied; the piece does not state currency) | Startup Daily 14 Sep 2022 | [V-open: Startup Daily URL], level C. Conflicts with US$26bn in Wikipedia; likely A$37bn (about US$25-26bn) |
| 12 Oct 2022 | "more than 100 million people in 190 countries" use Canva every month (up 15m from the Visual Worksuite launch) | Business Wire release (Korea Newswire copy) | [V-open: Korea Newswire URL above], level A |
| Oct 2022 | Print21: 11m paying users, US$1bn recurring revenue, 3,200 staff | Print21 | [V-open: Print21 URL above], level C (weak; conflicts with the company's "4 million paying customers") |
| Oct 2022 (iTnews) | 100m MAU; "three years to reach one million MAU and two years after that to reach 10 million" | iTnews, Oct 2022 | [V-snippet: iTnews URL] (I read it: [V-open: https://www.itnews.com.au/news/canva-hits-100m-monthly-active-users-586467]) level C |
| 7 Dec 2022 | Magic Write (first generative AI copywriting feature) | Wikipedia citing PCWorld | [V-open: Wikipedia raw], level C. After t0 |
| 2022 (per Wikipedia: "By September 2022, its valuation had levelled at US$26 billion") | Wikipedia valuation statement | Wikipedia raw | [V-open], level C. Consistent with US$25.6bn (July) and A$37bn (Sep) |
| Oct 2022 onward (after t0) | Visual Worksuite Docs, Websites, Whiteboards in beta and rollout; Canva AI and generative tools from late 2022 | see above | after t0 |

Note on the 2022 "US$26bn" figure: the company itself is cited by TechCrunch as "$26 billion" in a 2024 article and by Fortune's Sep 2022 headline ("the $26 billion design startup", [V-snippet: https://fortune.com/2022/09/14/canva-design-melanie-perkins-workplace-tools-suite-google-docs-microsoft-office-adobe/]). The Blackbird mark (US$25.6bn) and the Sept 2022 A$37bn figure point to the same range.

---

## 2. WHO / WHAT / HOW / ECONOMICS at mid-2022 (t0)

Each cell gives facts, source and label. "2022" means dated 2022 or stated as of 2022. Where a fact is retrospective, it says so.

### WHO
| Element | Facts | Source | Label |
|---|---|---|---|
| Mass base: non-designers | Platform "designed for its users without professional design training or experience" (Wikipedia, present tense) | Wikipedia raw | [V-open], level C |
| Mass base: scale | "more than 100 million people in 190 countries" use it monthly (Oct 2022); "more than 85 million global users" (Sep 2022) | Business Wire releases (copies) | [V-open], level A |
| Small organisations and teams: paying segment | "From large organizations to small businesses, more than 4 million paying customers are embracing Canva for Teams"; "This has more than tripled in the last twelve months" (Sep 2022) | Business Wire 13 Sep 2022 (copy) | [V-open], level A |
| Teams size | Canva for Teams described as "our collaborative all-in-one design solution"; teams "of every size" | Business Wire 13 Sep 2022 | [V-open], level A |
| Large organisations | Named customers in Sep 2022 release: Salesforce quote (VP Social and Content Marketing). Other named brands (Zoom, PayPal, Reddit, Sony Music, OrangeTheory) "replace legacy design tools" | Business Wire 13 Sep 2022 | [V-open], level A (self-reported) |
| Enterprise plan | "Canva Enterprise" (plan for large organisations) launched May 2024; in 2022 the enterprise offer was the Teams plan | TechCrunch 23 May 2024 (case file) | [REG: canva.md C, WHO], level C. Startup Daily (2025 article) quotes Canva Enterprise as "more than 100 people" for multiple teams: [V-open: https://www.startupdaily.net/?p=118039], level C, dated after 2022 |
| Education | Canva for Education free (Dec 2019); "Education creators" programme exists (2026 help page snippet) | Wikipedia (2019); help page [V-snippet] | [V-open: Wikipedia], level C |
| Buying centre (who uses, who pays, who decides) | User: anyone (non-designer, staff, student). Payer: individual (Pro) or team admin paying for Teams. Decision-maker for team plans: admin / team lead (inferred from "teams of every size" and the Teams plan, not stated in a source) | Business Wire 13 Sep 2022 (Teams); Wikipedia | [V-open] for the plan descriptions; the buying-centre split is **[M]/UNVERIFIED** as a roles claim; I have no 2022 source that names decision-makers |
| Channels to users | Search (Obrecht: "we drove a lot of early days in Canva through Google, really understood people's search intent", TechCrunch 18 Feb 2026, case file); word of mouth and team invitations | [REG: canva.md C, WHO]; TechCrunch 18 Feb 2026 (quote read in case file), level C | UNVERIFIED for 2022: the quote is retrospective (2026). The "word of mouth" claim is [M] |

### WHAT
| Element | Facts | Source | Label |
|---|---|---|---|
| Core value proposition | "a free online visual communications and collaboration platform with a mission to empower everyone in the world to design" (Oct 2022); "a simple drag-and-drop user interface and a vast range of templates" | Business Wire 12 Oct 2022 (copy) | [V-open], level A |
| Mission (2022) | "to empower the whole world to design" (Perkins, Oct 2022: "our mission to empower the whole world to design") | Business Wire 12 Oct 2022 (copy) | [V-open], level A |
| Products (Sep 2022 Visual Worksuite) | Canva Docs (documents with comments, real-time collaboration; embeds library content; convert to Presentation); Canva Websites (templates, custom domains, password protection, Design Insights analytics); Canva Whiteboards (infinite canvas, sticky notes, timer); Video Background Remover (in Video Suite); Canva Print (35+ products, Sep 2022); Data Visualisation (Flourish templates); Remote Control for Presentations | Business Wire 13 Sep 2022 (copy) | [V-open], level A |
| Workplace positioning | "bringing simple design products to the workplace to empower every employee, at every organization and on every device" (Perkins, Sep 2022) | Business Wire 13 Sep 2022 | [V-open], level A |
| Content library | "Canva's 100 million+ library of design assets" (Sep 2022; "over 100 million videos, GIFs, photos, illustrations and other visual elements" in Computerworld's paraphrase). Template count in 2022: UNVERIFIED | Business Wire 13 Sep 2022 (copy); Computerworld Sep 2022 | [V-open], level A/C |
| Design output | "more than 180 designs every second" (Sep 2022) | Business Wire 13 Sep 2022 | [V-open], level A |
| Languages and countries | 190 countries (Oct 2022). Languages in 2022: UNVERIFIED. Undated sources say 104 languages (Canva engineering blog) or "over 100 languages" (journalists page, later) | Business Wire 12 Oct 2022; search summaries | [V-open] for countries; languages [V-snippet] UNVERIFIED |
| Print | "anyone can print more than 35 products through Canva Print" (Sep 2022); tree planting per print order (One Print, One Tree; 2.4m trees planted at Sep 2022) | Business Wire 13 Sep 2022 | [V-open], level A |

### HOW
| Element | Facts | Source | Label |
|---|---|---|---|
| Editor | Browser-based drag-and-drop editor; real-time collaboration and comments (Docs, Whiteboards) | Business Wire 13 Sep 2022; Wikipedia | [V-open], levels A and C |
| Product-led growth and freemium | "free online ... platform" (Oct 2022 release); Sep 2022 search summary says a "freemium version" of Visual Worksuite was announced | Business Wire 12 Oct 2022 [V-open]; freemium Worksuite claim [V-snippet: search summary of Business Wire 13 Sep 2022, not found in the text I read] | free platform: [V-open]. Freemium of Worksuite: UNVERIFIED |
| Stock and content acquisitions | Pixabay and Pexels (May 2019, free stock photos); Kaleido.ai and Smartmockups (Feb 2021); Flourish (Feb 2022, data visualisation) | Wikipedia citing TechCrunch, Bloomberg, TechCrunch | [V-open: Wikipedia raw], level C |
| Localisation | 190 countries; localisation (languages) in 2022 UNVERIFIED | Business Wire 12 Oct 2022 | [V-open] for countries |
| Creator / contributor programme | Creators earn royalties from a pool funded by a share of Canva Pro revenue (current help center text); launch date and 2022 rules UNVERIFIED | Canva help centre (search snippet) | [V-snippet: https://www.canva.com/help/creators-earnings-canva-ai/] (not opened: canva.com not reachable). 2022 status [M]/UNVERIFIED |
| Print fulfilment | 35+ products with delivery (Sep 2022) | Business Wire 13 Sep 2022 | [V-open], level A |
| Channels and partners | Salesforce, Zoom, PayPal, Reddit, Sony Music, OrangeTheory cited as Teams customers (Sep 2022). Developer platform: API "in beta" planned with the Worksuite | Business Wire 13 Sep 2022 (customers) [V-open]; API beta [V-snippet: Computerworld summary, not read in body] | customers [V-open]; API beta [V-snippet] UNVERIFIED |
| Sales motion | Self-serve for individuals and small teams (Pro, Teams); sales-led Enterprise came later (May 2024) | Case file; TechCrunch 23 May 2024 | [REG: canva.md C], level C |
| Engineering and content headcount | About 3,200 staff (Print21, Oct 2022), "many of them in Australia" | Print21 | [V-open], level C (weak). Not confirmed in an A-level source |

### ECONOMICS (mid-2022)
| Element | Facts | Source | Label |
|---|---|---|---|
| Revenue model | Freemium: free platform; paid per-person Pro; Canva for Teams (flat price for up to five people in the older offer); Enterprise. Confirmed for 2026 in usagepricing (2026 page) and for 2024 via TechCrunch | usagepricing (2026); case file | [V-open: usagepricing 2026, level C]; 2022 structure [M] for Pro/Teams details |
| Pro price, 2022 | Candidate figures from retrospective pages: US$12.99/month or US$119.99/year (Vertice, Thimpress, undated; "consistent across several sources" per search) | Search summaries | [V-snippet], **UNVERIFIED for 2022** (no 2022 price archive opened) |
| Teams price, 2022 | Candidate figures: US$119.99/year for up to five people (a usage-pricing blog's "2022" entry; Piktochart "older plan") vs US$149.90/year for 2-5 people (online-tech-tips; Vertice) | Search summaries | [V-snippet]. Conflict. **UNVERIFIED for 2022.** Retrospective quote from the case file: "Our original pricing reflected the early stage of this product and has remained unchanged for the last four years" (TechCrunch 3 Sep 2024) | [REG: canva.md C, ECON]; quote not re-opened |
| Teams change (2024) | Flat price replaced by per-seat (Sept 2024, US$100/person with three-seat minimum); legacy five-person plan US$119.99 to US$500/year, later partly reversed | Case file (TechCrunch 3 Sep 2024; MarTech 14 Oct 2024) | [REG: canva.md C, ECON]; reversal also via search summary |
| Teams change (around Aug 2022) | No change found for 2022 | searches | UNVERIFIED (no 2022 change identified) |
| Canva for Education | Free (Dec 2019) | Wikipedia | [V-open: Wikipedia], level C |
| Enterprise | Launched Oct 2019 as "Canva for Enterprise" (Wikipedia); 2022 price not found | Wikipedia | [V-open], level C. 2022 price UNVERIFIED |
| Revenue, 2022 (statutory) | US$962m (Startup Daily, from ASIC) or US$936m (Capital Brief, from ASIC) | Startup Daily 6 May 2026; Capital Brief 22 Sep 2025 | [V-open] both. **Conflict**, see section 4 |
| Revenue, 2022 (company or press, Oct 2022) | "recurring revenue of US$1bn annually" (Print21, Oct 2022). "Annualised revenue" in 2022 press: UNVERIFIED. Fortune Oct 2022 (search summary) "$1 billion" | Print21; search summary | [V-open] Print21 (weak); [V-snippet] Fortune |
| Profitability | "profitable on an operating free cash flow basis for the past nine years" (company, 2025); "profitable on a free-cash-flow basis" (company spokesperson, 2026); FCF profit every year since 2017 (Fortune Oct 2022, summary); statutory loss 2022 US$222m (Capital Brief and Startup Daily), mainly employee benefits (US$482m) | Capital Brief 22 Sep 2025; Startup Daily 6 May 2026; Fortune summary | [V-open] (Capital Brief, Startup Daily); [V-snippet] Fortune |
| Cost structure | Development-based software: high fixed cost (engineering, content, people: 3,200 staff, Oct 2022, Print21), low marginal cost per free user. Share-based pay drives statutory losses (US$482m employee benefits in 2022) | Print21; Capital Brief | [V-open], level C. The cost-structure reading is my analysis, not a company statement |
| Content licensing costs | Stock-content acquisitions 2019-2022 (Pixabay, Pexels, Kaleido, Smartmockups, Flourish). Royalties to creators (2022 terms UNVERIFIED). Licence cost figures for 2022: UNVERIFIED | Wikipedia; help centre snippet | [V-open] acquisitions; costs UNVERIFIED |
| Valuation (mid-2022) | US$25.6bn (Blackbird mark, 26 Jul 2022); "$37 billion" (A$, Sep 2022, Startup Daily) | AFR; Startup Daily | [V-open] both |
| Funding status | Private; no IPO filing in 2022 | Wikipedia, 2026 sources | [V-open: Wikipedia], level C |

---

## 3. Key figures table

Metric values as stated. "Period" is the date of the figure or of the statement. Quotes are verbatim from the source I read.

| Metric | Value | Period | Source | Exact quote (if read) | Label |
|---|---|---|---|---|---|
| Monthly active users | more than 100m (in 190 countries) | Oct 2022 (12 Oct) | Business Wire release, copy on Korea Newswire | "more than 100 million people in 190 countries are using its platform every month" | V-open, level A |
| Monthly active users | more than 85m global users | Sep 2022 (13 Sep) | Business Wire release, copies on Korea Newswire and B&T | "the company marks the milestone of more than 85 million global users" (B&T); "more than 85 million global users, who now produce more than 180 designs every second" (Korea Newswire) | V-open, level A |
| Monthly active users gain | +15m after the Worksuite launch | Oct 2022 | Business Wire 12 Oct 2022 | "with the platform gaining more than 15 million additional monthly active users" | V-open, level A |
| Paying customers (Teams) | more than 4m | Sep 2022 | Business Wire 13 Sep 2022 | "more than 4 million paying customers are embracing Canva for Teams" | V-open, level A. Computerworld reported 4.4m; Print21 (Oct 2022) said 11m paying users (all plans?) |
| Paying customers, Teams growth | tripled in 12 months | Sep 2022 | Business Wire 13 Sep 2022 | "This has more than tripled in the last twelve months" | V-open, level A |
| Paying users (all plans) | 11m | Oct 2022 | Print21 (weak trade source) | "It has 11 million paying users" | V-open, level C. Conflicts with the company's 4m Teams figure; not reconciled |
| Recurring revenue | US$1bn annual | Oct 2022 | Print21 | "is taking in recurring revenue of US$1bn annually" | V-open, level C (weak) |
| Statutory revenue | US$962m | CY2022 | Startup Daily, from ASIC accounts | "rising from US$962m in 2022 to US$1.44bn the following year" | V-open, level C reporting an A source (ASIC). Conflicts with US$936m |
| Statutory revenue | US$936m (up 57% on 2021) | CY2022 | Capital Brief, from ASIC accounts | "$936 million in 2022, up 57% from 2021" | V-open, level C. Conflict; currency not stated in quote (presumably US$) |
| Statutory loss | US$222m | CY2022 | Capital Brief; Startup Daily | "deep statutory losses of $222 million" (Capital Brief) | V-open, level C; employee benefits US$482m |
| Valuation (mark) | US$25.6bn | 26 Jul 2022 | AFR (Blackbird's mark) | "cut its valuation of privately owned software company Canva by $US14.4 billion to $US25.6 billion" | V-open, level C |
| Valuation (Sep 2022) | "$37 billion" (currency not stated, presumably A$) | 14 Sep 2022 | Startup Daily | "recently had its valuation cut by a third to a still staggering $37 billion" | V-open, level C. Currency conflict with US$26bn |
| Valuation (peak) | US$40bn, US$200m raise | Sep 2021 | Computerworld Sep 2022; Wikipedia (Forbes 14 Sep 2021) | "last year the company raised $200 million at a $40 billion valuation" | V-open, level C |
| Valuation (Wikipedia) | US$26bn "by September 2022" | Sep 2022 | Wikipedia | "By September 2022, its valuation had levelled at US$26 billion." | V-open, level C |
| Countries | 190 | Oct 2022 | Business Wire 12 Oct 2022 | "more than 100 million people in 190 countries" | V-open, level A |
| Languages | UNVERIFIED for 2022 | - | Undated search summaries: 104 (engineering blog), 100+ (journalists page), 130 (Smartling case study) | - | UNVERIFIED |
| Template library | UNVERIFIED for 2022 (only "100 million+ library of design assets") | Sep 2022 | Business Wire 13 Sep 2022 | "Canva's 100 million+ library of design assets" | V-open for the assets count; template count UNVERIFIED |
| Designs per second | more than 180 | Sep 2022 | Business Wire 13 Sep 2022 | "more than 180 designs every second" | V-open, level A |
| Employees | about 3,200 | Oct 2022 | Print21 | "Canva now employs 3,200 staff, many of them in Australia" | V-open, level C (weak). Wikipedia infobox 5,500 (2024) is later |
| Profitability | FCF-profitable "nine years" (2025 statement); profit "every year since 2017" (Fortune 2022 summary); statutory losses 2022 | 2022-2025 | Capital Brief 2025; Startup Daily 2026; Fortune [V-snippet] | "profitable on an operating free cash flow basis for the past nine years" | V-open, level C |
| Enterprise customers (2022) | Large names listed, no count | Sep 2022 | Business Wire 13 Sep 2022 | "companies such as Zoom, Salesforce, PayPal, Reddit, Sony Music and OrangeTheory" | V-open, level A (self-selected quotes) |
| Pro price (2022) | UNVERIFIED | Jun 2022 | Wayback snapshot not opened | - | UNVERIFIED |
| Teams price (2022) | UNVERIFIED (US$119.99 vs US$149.90 per year for five people) | 2022 | Search summaries | - | UNVERIFIED |
| Founded | 2012 (company) or 1 Jan 2013 (Wikipedia) | - | silicon.co.uk release copy 10 Apr 2025; Wikipedia | "since founding in 2012" (company) | V-open, levels A and C. Conflict |
| Launched | 2013 | - | Business Wire 12 Oct 2022; Wikipedia infobox (released Aug 2013) | "Launched in 2013" | V-open, levels A and C |

---

## 4. Verbatim quotes useful for the chapter

All quotes are from the source named. "Read" means I read the text in a copy I opened today.

1. "more than 100 million people in 190 countries are using its platform every month. The surge in growth follows the recent launch of Canva's Visual Worksuite, with the platform gaining more than 15 million additional monthly active users as teams, schools and workplaces embrace the ability to communicate visually, on any device, from anywhere in the world." (Canva, Business Wire, 12 Oct 2022; copy at https://koreanewswire.co.kr/newsRead.php?no=953317, accessed 2026-12-20). Read.
2. "Canva, the global visual communications platform, today announced a suite of new workplace products and features created to empower anyone to communicate visually, on any device, from anywhere in the world." (Canva, Business Wire, 13 Sep 2022; copy at https://www.newswire.co.kr/newsRead.php?no=951323). Read.
3. "With the launch of our new Visual Worksuite, we're bringing simple design products to the workplace to empower every employee, at every organization and on every device." (Melanie Perkins, Business Wire 13 Sep 2022; B&T copy). Read.
4. "From large organizations to small businesses, more than 4 million paying customers are embracing Canva for Teams - the company's collaborative all-in-one design solution ... This has more than tripled in the last twelve months as companies such as Zoom, Salesforce, PayPal, Reddit, Sony Music and OrangeTheory replace legacy design tools with Canva's all-in-one platform." (Business Wire 13 Sep 2022; Korea Newswire copy). Read. Use "tripled" with the company's own wording.
5. "Canva's new Visual Worksuite comes as the company marks the milestone of more than 85 million global users, who now produce more than 180 designs every second." (Business Wire 13 Sep 2022). Read.
6. "Launched in 2013, Canva is a free online visual communications and collaboration platform with a mission to empower everyone in the world to design." (Business Wire 12 Oct 2022, boilerplate). Read.
7. "Canva was founded in Perth, Australia, by Melanie Perkins, Cliff Obrecht and Cameron Adams on 1 January 2013." (Wikipedia, read 2026-12-20; level C). Conflicts with the company's "since founding in 2012" (silicon.co.uk copy of Canva release, 10 Apr 2025: "Canva ... the company's biggest product launch since founding in 2012"). Read both.
8. "The platform uses a drag-and-drop interface designed for its users without professional design training or experience." (Wikipedia). Read.
9. "In 2017, the company reached profitability and had 294,000 paying customers." (Wikipedia). Read.
10. "Blackbird Ventures has cut its valuation of privately owned software company Canva by $US14.4 billion to $US25.6 billion, after adopting a 'strengthened' valuation methodology across all its venture funds." (AFR, 26 Jul 2022). Read.
11. "The Sydney-based private company, which recently had its valuation cut by a third to a still staggering $37 billion, now has more than 4 million paying customers using Canva for Teams" (Startup Daily, 14 Sep 2022). Read. Currency not stated.
12. "They also show surging revenue growth ($936 million in 2022, up 57% from 2021) and deep statutory losses of $222 million." (Capital Brief, 22 Sep 2025). Read.
13. "Revenue more than doubled in that period, rising from US$962m in 2022 to US$1.44bn the following year and $US2.1bn in 2024." (Startup Daily, 6 May 2026). Read.
14. "Instead a Canva spokesperson was keen to emphasise that the company was profitable 'on a free cash flow basis' for the past nine years." (Startup Daily, 6 May 2026). Read. Retrospective.
15. "The four Canva businesses restructured into a single entity, Canva Australia Holdings Pty Ltd, last year." (Startup Daily, 6 May 2026). Read.
16. "The Australian Canva Group has undergone a corporate restructure since 31 December 2024." (ASIC media release 26-090MR). Read. The ASIC release names the four entities: "Canva Pty Ltd, Canva Operations Pty Limited, Canva Trading Pty Ltd, and Fusion Books Pty Ltd" (each A$198,000 infringement notice). Read.
17. "It took nearly three years for us to reach the milestone of one million people using Canva, and another two years after that for us to hit ten million." (Melanie Perkins, quoted in Print21, Oct 2022). Read. Weak source but the quote matches the iTnews paraphrase.
18. "Commenting on the continued growth of Canva - last year the company raised $200 million at a $40 billion valuation" (Computerworld, Sep 2022; text quoted from the article). Read.
19. Retrospective, from the case file (not re-read today): "Our original pricing reflected the early stage of this product and has remained unchanged for the last four years" (Canva, quoted in TechCrunch, 3 Sep 2024). [REG: canva.md C, ECON]. Not verified today; TechCrunch blocked.
20. Search-summary only, not read: "Canva's own help page says it discontinued our early pricing for teams on Canva, which included having up to five people at no extra cost" [V-snippet: https://www.canva.com/help/canva-teams-billing/]. Use only with the help page opened.
21. Obrecht (TechCrunch 18 Feb 2026, from case file): "we drove a lot of early days in Canva through Google, really understood people's search intent, and delivered them content that they could then go into our product and edit". [REG: canva.md C, WHO]. Retrospective (2026). Not re-read today.

---

## 5. Wayback snapshot (record for the student)

- Availability API, queried 2026-12-20: `https://archive.org/wayback/available?url=canva.com/pricing&timestamp=20220601` returned status 200 with snapshot `timestamp 20220609200854`, `status 200`, `available: true`. [V-open: API URL, accessed 2026-12-20]
- Snapshot URL for the student to open: **http://web.archive.org/web/20220609200854/https://www.canva.com/pricing/** (9 June 2022, about one week after the target date).
- Content not read: web.archive.org timed out from this session (HTTP 000), with and without `id_`.
- What to record from the snapshot (student, manually): plan names (Free, Pro, Teams, Enterprise?), Pro price per month and per year, Teams price and "up to 5 people" wording, Enterprise wording, whether any AI feature is mentioned (expected none), any "Canva for Education" and "Nonprofit" tiers.
- Other snapshots from the case file (not reopened): http://web.archive.org/web/20220602170958/https://www.canva.com/pro/ and http://web.archive.org/web/20220527025850/https://www.canva.com/enterprise/ [REG: canva.md C, Wayback table].

---

## 6. Open issues (for the chapter and for M2)

1. **2022 prices (Pro, Teams, Enterprise):** UNVERIFIED. Blocked by the Wayback timeout and by canva.com. The student should open the 9 June 2022 pricing snapshot and fill in the Pro and Teams prices. Candidate figures (US$12.99/mo or US$119.99/yr for Pro; US$119.99 vs US$149.90 per year for Teams up to five) must not be cited as 2022 facts until checked.
2. **Revenue 2022:** US$962m (Startup Daily, from ASIC) vs US$936m (Capital Brief, from ASIC). Check the ASIC lodged report for Canva Pty Ltd (ABN 80 158 929 938; ASIC company register, FY2022 accounts lodged Sep 2023 per Startup Daily's "last September" wording, to confirm). Public access to lodged reports is via the ASIC company search (a fee may apply). I could not open the filing today.
3. **ASIC facts (what is public):** Canva's Australian group lodges with ASIC. The 2021 and 2022 accounts were filed late, "last September" (Startup Daily, 6 May 2026, which is the article's own time reference). FY2024 consolidated report lodged 27 Mar 2026 by Canva Pty Ltd; ASIC infringement notices of A$198,000 each (A$792,000) for four entities (ASIC 26-090MR). The release date of 26-090MR is not in my extraction. The 2025 accounts were lodged 30 Apr 2026 by Canva Australia Holdings Pty Ltd (ASIC release). Revenue and loss figures are press readings of these filings.
4. **Corporate structure, date conflict:** Wikipedia says that in February 2023 a Delaware company, Canva, Inc., became the group's ultimate holding company. ASIC says the Australian group "has undergone a corporate restructure since 31 December 2024". Both may be true (different entities, different dates). Do not state the date of the Delaware parent without checking the filing.
5. **Founding year:** 2012 (company, silicon.co.uk copy of the 10 Apr 2025 release) vs 1 January 2013 (Wikipedia). Use Canva's own wording and note the Wikipedia date. Print21 (Oct 2022) says "three Melbourne friends": wrong on city, do not use.
6. **Valuation currency:** Startup Daily's "$37 billion" (Sep 2022) is presumably A$. Wikipedia's US$26bn (Sep 2022) and the Blackbird mark of US$25.6bn (Jul 2022) are consistent with that. Always state the currency.
7. **Paying customers 2022:** the company says "more than 4 million paying customers" for Canva for Teams (Sep 2022). Print21 says 11m paying users (Oct 2022). Computerworld says 4.4m. These are different measures. Use the company's Teams figure and label it. The Print21 figure is weak.
8. **Canva Pro launch year and Canva Teams launch year:** UNVERIFIED. The case file says Teams in 2020 (TechCrunch, 2024, via case file). A website-builder blog says Pro launched in 2014 and in 2018 (internally inconsistent; [V-snippet]). Canva's "Canva for Work" (May 2015) and Canva Pro (announced with the 200,000-organisation claim) are the earliest paid team offers in the snippets. Search Canva's newsroom archive (canva.com/newsroom, not reachable) or a dated news item.
9. **Fusion Books background:** ASIC release confirms that Fusion Books Pty Ltd is one of the Australian Canva Group companies (2026). Search summaries say Perkins and Obrecht ran Fusion Books from 2007, an online yearbook design tool [V-snippet, dates conflict]. Founding date of Fusion Books: UNVERIFIED. Wikipedia raw does not mention Fusion Books.
10. **Languages 2022:** UNVERIFIED (104, 100+, 130 in undated or later sources).
11. **Template count 2022:** UNVERIFIED. Only "100 million+ library of design assets" (Sep 2022) is verified; the Pro page of 2026 says "3.6M+ templates" [V-open: usagepricing 2026 summary, level C]. Not a 2022 figure.
12. **Creator / contributor programme:** start date and 2022 royalty terms UNVERIFIED. Canva help text (current) says royalty pool is a share of Canva Pro revenue [V-snippet: help centre, undated].
13. **Visual Worksuite date:** 13 Sep 2022 (release ID date) vs 14 Sep (Startup Daily) vs 15 Sep (ABS-CBN, B&T). Give "September 2022" in the chapter, or "13 September 2022" with the Business Wire date.
14. **Freemium of Visual Worksuite:** a search summary says a freemium version was announced; not found in the release text I read. Do not cite without the official text.
15. **Canva API beta, Sep 2022:** [V-snippet] only.
16. **Employee count 2022:** 3,200 (Print21, weak). Wikipedia infobox 5,500 (2024). No A-level source for 2022.
17. **Canva Create date check:** "inaugural Canva Create event in Sydney" (Sep 2022) per release copies, no exact date for the event itself.
18. **Blocked sources to retry (student or with network access):** canva.com/newsroom (Sep 2022 and Oct 2022 originals, the "Canva Create" press page, 2022 help pages on Teams billing), businesswire.com originals (IDs 20220913006312, 20221012005414), TechCrunch 23 May 2024, 3 Sep 2024, 18 Feb 2026 (case file quotes), Forbes 14 Sep 2021, Fortune 14 Sep 2022 and Oct 2022, Wayback pricing snapshot 20220609200854.
19. **Out-of-scope items (after t0):** the 2024-2026 figures are not in this 2022 fact base. The case file's register (CV-01 to CV-40) covers them and should be used there.
20. **Accessibility of Canva's own "about" page:** not checked (canva.com unreachable).

---

## 7. Extra notes for M2

- The chapter should call Canva a "freemium, product-led, seat-based" model at t0 only where the 2022 pricing is confirmed. Until then, say "freemium with paid per-person and team plans" and cite the 2022 Business Wire release for the paying-team figure.
- Use the company's own metrics (MAU, paying teams, countries) with labels, and mark the ASIC-based revenue as reported by the press.
- The 2019 to 2024 history of "teams" as the paid segment is retrospective (TechCrunch 2024, via case file). The 2022 evidence is the company's own statement that Teams had "more than 4 million paying customers" and had "more than tripled in the last twelve months".
- Cost structure: the chapter's claim "development-based, highly scalable" (note_slide_corso section 1) fits the reported freemium base and the cash-flow claim, but the 2022 statutory loss (US$222m, mostly employee benefits) shows that the cash and accounting views differ. Say which one you use.
- Pricing logic (note_slide_corso section 2): the t0 evidence shows value-based and competition-based framing in the 2022 release ("low price compared with Adobe" is not in the 2022 sources I read; do not use it without a source). Cost-based pricing is not visible at t0.

## 8. Exact file paths used
- Scratch fetches (not deliverables): /tmp/claude-0/-home-user-Private/9c543320-0eeb-5593-9662-185026d07e5d/scratchpad/h5/
- Output: /home/user/Private/lavoro/capitoli/work/H5_canva_2022.md
