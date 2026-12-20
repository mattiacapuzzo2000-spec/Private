# H7: Grammarly business model in mid-2022 (t0) and history to 2022

Worker H7. Work date 2026-12-20. Target: fact base for the Grammarly section of Chapter 2 ("The cases before AI"). Time point t0 = mid-2022 (before ChatGPT, 30 Nov 2022). Later facts are used only where they describe 2022 or are flagged as later.

Labels used: `[V-open: URL, accessed 2026-12-20]` = page opened and read (for grammarly.com, read as HTML via curl and text-extracted); `[V-snippet: URL]` = seen only in a search result summary; `[V-open-wiki: URL]` = Wikipedia read via curl; `[REG: id]` = taken from `lavoro/casi/grammarly.md` (row already V-open there, not re-opened by me); `UNVERIFIED` = not confirmed by any source I could read; `ESTIMATE` = third-party estimate, not company data.

---

## 0. Header

**Sources used (opened):**
- grammarly.com About page: https://www.grammarly.com/about (via curl, text extracted)
- grammarly.com funding post "Grammarly Raises over $200 Million...": https://www.grammarly.com/blog/company/third-funding-round/ (via curl)
- grammarly.com "12-year history" post, dated 9 Nov 2022: https://www.grammarly.com/blog/company/grammarly-12-year-history/ (via curl)
- grammarly.com SDK GA post (updated 10 Jan 2024): https://www.grammarly.com/blog/company/general-availability-grammarly-text-editor-sdk/ (via curl)
- grammarly.com Ukraine statement, "Updated on April 25, 2022": https://www.grammarly.com/blog/company/support-for-ukraine/ (via curl)
- grammarly.com developer launch post, "Updated on September 13, 2021" (Max Lytvyn): https://www.grammarly.com/blog/company/announcing-grammarly-for-developers/ (via curl)
- grammarly.com press-release list (titles and dates 2021-2022): https://www.grammarly.com/press-releases (via curl)
- grammarly.com Pro support article (current text, undated): https://support.grammarly.com/hc/en-us/articles/115000090011 (via curl)
- grammarly.com business pricing page (current, 2026): https://www.grammarly.com/business/pricing (via curl; current, not 2022)
- Wikipedia "Grammarly": https://en.wikipedia.org/wiki/Grammarly (via curl)
- Wayback availability API (for the plans page, see section 4).

**Sources seen only as search snippets (not opened):** TechCrunch 17 Nov 2021, TechCrunch 8 May 2017, TechCrunch 13 Jul 2023, Bloomberg 21 Mar 2022, Business Wire releases of 14 Sep 2021, 29 Sep 2022, 18 Oct 2022, 25 Aug 2022; Sacra (revenue estimates); TechRepublic (Business prices); Paddle and ProWritingAid (Premium prices); Fast Company (May 2022); mezha.ua / dou.ua (Ukrainian press on the 2022 response).

**What failed:**
- `WebFetch` cannot resolve www.grammarly.com or techcrunch.com (DNS error "getaddrinfo ENOTFOUND"). Curl resolves grammarly.com (HTTP 200), so grammarly pages were read with curl. Worth noting for the team: the WebFetch tool cannot be used for grammarly.com in this session.
- techcrunch.com: curl returns HTTP 403 (Cloudflare "Attention Required"). Only search snippets are available for TechCrunch.
- bloomberg.com: HTTP 403. Bloomberg March 2022 article (staff paid while serving in the army) read only as a search snippet.
- businesswire.com: connection timeouts (HTTP 000). Business Wire releases read only as search snippets or as titles on grammarly.com/press-releases.
- web.archive.org: content fetch fails at the agent proxy (`ws_closed_mid_exchange`). The availability API works (see section 4). The 2022 plans page content is therefore NOT read; 2022 prices remain UNVERIFIED.
- Headcount, 2022 pricing and 2022 revenue could not be confirmed from a primary source (see sections 2 and 3).

**Course lens used (from `note_slide_corso.md`, sections 0-3):** WHO = target market; WHAT = value proposition; HOW = structure and network; economics = revenue model and cost structure. Cost logic: development-based (highly scalable) versus variable cost per use. Pricing logics: cost-based, competition-based, value-based.

---

## 1. History timeline to 2022

| Date | Event | Source | Label |
|---|---|---|---|
| 2009 (first release July 2009 per Wikipedia infobox) | Grammarly founded by Max Lytvyn, Alex Shevchenko and Dmytro Lider. About page: "In 2009, Max Lytvyn, Alex Shevchenko, and Dmytro Lider founded Grammarly with a simple goal: help people communicate more effectively. What began as a grammar checker for students grew into something much bigger". | https://www.grammarly.com/about | V-open (founders, year). Kyiv origin: V-open-wiki ("developed in Ukraine and launched in 2009") |
| 2009 | Founders' own account: "In 2009, Alex Shevchenko, Dima Lider, and I started an English writing assistance company." (Brad Hoover, CEO, 9 Nov 2022 post). | https://www.grammarly.com/blog/company/grammarly-12-year-history/ | V-open |
| 2011 | Brad Hoover joins as CEO: "who joined as our CEO in 2011". | https://www.grammarly.com/blog/company/grammarly-12-year-history/ | V-open |
| c. 2012-2015 (exact year UNVERIFIED) | Freemium shift and browser extension: "We released Grammarly for Chrome and shifted to a freemium model so that anyone who wanted English writing assistance could have access to it... we followed up by further releasing the Grammarly browser extension... to offer support wherever people were typing." The post is undated for this step. | https://www.grammarly.com/blog/company/grammarly-12-year-history/ | V-open (text); year UNVERIFIED |
| By 2015 | "By 2015, Grammarly had a million active daily users, and began offering its flagship product via a freemium model" (Wikipedia). Post confirms: "1 million daily active users in 2015". | https://en.wikipedia.org/wiki/Grammarly ; history post above | V-open-wiki; V-open |
| 2017 (May) | Round of USD 110 million, led by General Catalyst (snippet: "General Catalyst led... $110 million"; participants named in snippets include IVP and Spark Capital). Wikipedia: "As of May 2017, Grammarly had raised over $110 million in a public funding round". | Wikipedia (above); TechCrunch 8 May 2017 [V-snippet: https://techcrunch.com/2017/05/08/grammarly-raises-110-million-for-a-better-spell-check/amp/] | V-open-wiki; V-snippet. Lead investor: V-snippet only |
| 2017 (year of Grammarly Business launch) | NOT CONFIRMED. The 2017 year proposed in the case file was not supported by any source I could open. The 12-year history post says "we launched Grammarly Business" after the iPad app, with no date. Earliest dated mention found: a 2019 Axios snippet describing a "Grammarly for Business" subscription. | https://www.grammarly.com/blog/company/grammarly-12-year-history/ ; Axios 10 Oct 2019 [V-snippet: https://axios.com/2019/10/10/grammarly-90-million-raise-enterprise-unicorn] | UNVERIFIED (launch year); before 2019 is V-snippet |
| 2018 | New Kyiv office opened (Kyiv Post, 6 Jul 2018, cited by Wikipedia). | https://en.wikipedia.org/wiki/Grammarly | V-open-wiki (citation) |
| 2019 | Tone detector added. | https://en.wikipedia.org/wiki/Grammarly ; history post | V-open-wiki; V-open |
| Oct 2019 | Round of USD 90 million; company "valued at over $1 billion" (unicorn). | Wikipedia (above); Axios [V-snippet] | V-open-wiki; V-snippet |
| 13-14 Sep 2021 | Grammarly for Developers launched with the Text Editor SDK in beta. Developer post by Max Lytvyn, "Updated on September 13, 2021"; Business Wire release URL dated 14 Sep 2021. | https://www.grammarly.com/blog/company/announcing-grammarly-for-developers/ ; [V-snippet: https://www.businesswire.com/news/home/20210914005358/en] | V-open (13 Sep page date); V-snippet (14 Sep release). Exact launch date: 13 or 14 Sep 2021 |
| 2021 (before Nov) | Text Editor SDK beta: "thousands of developers... have requested access to the SDK beta" (by Sep 2022). | https://www.grammarly.com/blog/company/general-availability-grammarly-text-editor-sdk/ | V-open |
| 11 or 17-18 Nov 2021 | Funding round "$200M+" from new investors "including Baillie Gifford and funds and accounts managed by BlackRock, among others". Valuation USD 13 billion. | Funding post [V-open: https://www.grammarly.com/blog/company/third-funding-round/]; press list title "November 18, 2021: Grammarly Reaches $13B Valuation With New Funding Round" [V-open: https://www.grammarly.com/press-releases]; TechCrunch 17 Nov 2021 [V-snippet] | V-open (amount, investors, valuation). Date: see open issues (blog page shows "November 11, 2021"; press list says 18 Nov; TechCrunch 17 Nov) |
| 17 Nov 2021 (lead) | TechCrunch snippet says the round was led by General Catalyst; VentureBeat and Voicebot snippets say Baillie Gifford led. The official post names new investors without a lead. | [V-snippet: TechCrunch and VentureBeat URLs in search, 2021-11-17] | UNVERIFIED (lead investor) |
| Nov 2021 | Profitability: "We're a profitable company that has been cash-flow positive since our very early days". | https://www.grammarly.com/blog/company/third-funding-round/ | V-open |
| 25 Jan 2022 | Harris Poll research: US businesses lose USD 1.2 trillion a year to poor communication (press release). | https://www.grammarly.com/press-releases (title) | V-open (title only; release body not read) |
| 24-25 Feb 2022 onwards (approx.) | Russia's full-scale invasion of Ukraine. Company statement "Updated on April 25, 2022" ("It has been two months since Russia began its unprovoked full-scale..."). | https://www.grammarly.com/blog/company/support-for-ukraine/ | V-open (statement); the start date comes from the statement itself |
| Mar 2022 | Bloomberg (21 Mar 2022): Grammarly continues to pay staff who joined the Ukrainian army. Snippet title: "Grammarly Continues to Pay Staffers Who Joined Ukrainian Army". | [V-snippet: https://www.bloomberg.com/news/articles/2022-03-21/grammarly-continues-to-pay-staffers-who-joined-ukrainian-army]; Wikipedia says the same [V-open-wiki] | V-snippet; V-open-wiki |
| Mar 2022 | Service suspended in Russia and Belarus (company page "suspended-service-russia-belarus"); donation pledge. | https://www.grammarly.com/blog/company/support-for-ukraine/ (suspension and donation text); Wikipedia | V-open (statement) |
| 25 Apr 2022 | Ukraine statement updated: USD 4.75 million delivered, USD 5 million commitment, "the equivalent of all the net revenue Grammarly has earned from Russia and Belarus since... 2014". Kyiv office "the local hub"; "a year of paid leave to those joining Ukraine's armed forces". | https://www.grammarly.com/blog/company/support-for-ukraine/ | V-open |
| Jun 2022 | Berlin hub opened; Kyiv hub closed for security reasons, Ukraine staff work remotely. | [V-snippet: mezha.ua 2 Jun 2022: https://mezha.ua/2022/06/02/yak-grammarly-pratsiuie-ta-planuie-robyty/ ; dou.ua] | V-snippet (not opened in full) |
| 25 Aug 2022 | Named in 2022 Gartner Hype Cycle for Digital Workplace Applications (press release title). | https://www.grammarly.com/press-releases | V-open (title) |
| 29 Sep 2022 | Text Editor SDK generally available. Press release: "Grammarly Announces the General Availability of Its Text Editor SDK". Blog: "Access to the Grammarly Text Editor SDK is generally available to the public." | https://www.grammarly.com/press-releases ; https://www.grammarly.com/blog/company/general-availability-grammarly-text-editor-sdk/ | V-open (press list date; blog text); date confirmed by press list title |
| 18 Oct 2022 | Zoom release: "Zoom Accelerates Global Productivity and Growth With Effective Communication From Grammarly Business". Snippet: "over 50,000 teams daily". | https://www.grammarly.com/press-releases (title); [V-snippet: https://www.businesswire.com/news/home/20221018005516/en] | V-open (title); V-snippet (50,000) |
| 25 Oct 2022 | Tone rewrite suggestions announced for professionals and teams. | https://www.grammarly.com/press-releases (title) | V-open (title) |
| 9 Nov 2022 | "12-year history" post: 1 million DAU in 2015 to 30 million in 2020; "Grammarly Business ... serve 30,000 professional teams"; "more than 450 team members"; offices in San Francisco, Kyiv, New York City and Vancouver. | https://www.grammarly.com/blog/company/grammarly-12-year-history/ | V-open |
| 30 Nov 2022 | ChatGPT released (t0 boundary, not a Grammarly event). | convention (`CONVENTIONS.md`) | [REG: conventions] |

**Subsequent events (outside t0; for context only, labelled):**
- 2023 Mar: GrammarlyGO (generative AI) [REG: GR-01].
- 2023 Jul: SDK closure announced, effective 10 Jan 2024 (confirmed in SDK post update: "will be deprecated on Wednesday, January 10, 2024") [V-open: https://www.grammarly.com/blog/company/general-availability-grammarly-text-editor-sdk/].
- 2024 Dec: agreement to acquire Coda [REG: GR-11].
- 2025 Oct: company renamed Superhuman [REG: GR-17].

---

## 2. WHO / WHAT / HOW / ECONOMICS, mid-2022

Each cell: facts, source, label. "Current" marks 2026 text used only to describe a feature that the 2022 sources also name.

| Dimension | Facts for mid-2022 (t0) | Sources and labels |
|---|---|---|
| **WHO: users (individuals)** | English writers: students, professionals and non-native speakers. The 2009 origin is "a grammar checker for students". 2022 texts name "marketers, sales professionals, engineers, support specialists, entrepreneurs, and students". Freemium: "anyone who wanted English writing assistance could have access to it". | About [V-open]; 9 Nov 2022 history post [V-open]. Note on non-native speakers: the 2022 history post mentions multilingual users ("our multilingual users, especially those for whom English isn't a first language") [V-open] |
| **WHO: buyers of teams** | Grammarly Business: "serve 30,000 professional teams across a variety of industries" (9 Nov 2022). Brands named in Nov 2021 post: "Zoom, Cisco, and Expedia". Business customers with large-dollar contracts up "more than 250%" in one year (to Nov 2021). | 9 Nov 2022 post [V-open]; Nov 2021 funding post [V-open]. The 50,000 team figure (Oct 2022) is [V-snippet] only, and conflicts with 30,000 (see section 5). |
| **WHO: institutions and developers** | Education: "Grammarly for Education" is listed as a plan in 2022 navigation (not verified in a 2022 page). Developers: Text Editor SDK for third-party apps, with 2.9 million unique users and 8 billion words checked by Sep 2022; customers named in GA post include G2, Front, GoFundMe, Upwork, Jasper, Mailbird. | Plan names: current navigation of grammarly.com/plans [V-open, current; 2022 UNVERIFIED]. SDK: GA post [V-open]; customer names: GA post [V-open] |
| **WHO: buying centre** | Users (students and professionals) use the product. Payers: individuals on Premium, or teams via Business billing (seat-based). Deciders for teams: not described in any source read. Institutions bought by contract. | No source read describes the buying process. Derived from plans structure [UNVERIFIED for 2022]. Students as users, institutions or individuals as payers: inference from plan names [UNVERIFIED] |
| **WHAT: writing assistance** | Real-time writing feedback on correctness, clarity, tone, consistency, inclusive language, delivered inside the user's own applications. The 9 Nov 2022 post says Grammarly is "offering writing feedback on topics ranging from politeness to consistency to readability" and "tone detector" (2019). | 9 Nov 2022 post [V-open]; Wikipedia tone detector 2019 [V-open-wiki]. Inclusive language, clarity, conciseness: from case file [REG: grammarly.md C row], not re-verified |
| **WHAT: plagiarism check** | Plagiarism detection sat behind the paywall: Wikipedia "more sophisticated features like style recommendations and plagiarism detection behind a paywall". | [V-open-wiki] (date of the paywall not given; time of the freemium split: c. 2015) |
| **WHAT: teams (brand, style, analytics)** | For teams: "brand and style consistency (style guides, brand tones, snippets)" and analytics, plus SOC 2 (Type 2), ISO 27001/17/18 and HIPAA. Team features named on current pricing page: Style Guide, Snippets, Analytics, Brand Tones. | Funding post Nov 2021: SOC 2, ISO, HIPAA [V-open]. Style guides and brand tones as 2022 team features: current pricing page lists them [V-open, current]; their 2022 status is [REG: C row] only |
| **HOW: product and NLP** | "proprietary NLP and machine learning" (case file) and in-house linguists. The 2022 texts do not describe the models; the 2022 history post gives no architecture. Engineering in Kyiv: offices in SF, Kyiv, NYC and Vancouver (Nov 2022). | Offices: 9 Nov 2022 post [V-open]. NLP claim: [REG: grammarly.md C row]; not verified in a 2022 primary source |
| **HOW: overlay (the distribution model)** | The product works "wherever people were typing": Chrome extension, then Safari, Firefox and Edge, Google Docs add-on, editor on iPad, desktop app, mobile keyboard. Wikipedia 2026: "available as a standalone application; a browser extension for Chrome, Safari, and Firefox; and as an add-on for Google Docs". Overlay reach: "more than 500,000 applications and websites" (funding post, Nov 2021). | Nov 2021 [V-open: "more than 500,000 applications and websites"]; 9 Nov 2022 history post [V-open]; Wikipedia [V-open-wiki] |
| **HOW: freemium funnel** | Free tier gives basic correctness; Premium adds advanced suggestions. "shifted to a freemium model" (history post). 30 million daily users in Nov 2021 are mostly free users (inference, not stated in source). | 9 Nov 2022 history post [V-open]; Wikipedia [V-open-wiki]. "Mostly free" is an inference [UNVERIFIED] |
| **HOW: sales and partners** | Sales force for Business: a Chief Revenue Officer and Head of Grammarly Business joined in 2021 (named in the Nov 2021 post). Partner programs and SDK partners as channels. | Nov 2021 funding post: "Welcome Matt Rosenberg, Chief Revenue Officer and Head of Grammarly Business" [V-open]; SDK partners [V-open] |
| **ECONOMICS: revenue model** | "we make money from subscriptions, not from selling data or ads" (Nov 2021, reaffirmed in the 2022-era context). Subscriptions: individual Premium, team Business (seat-based), institutional and enterprise contracts. | Nov 2021 funding post [V-open] |
| **ECONOMICS: profitability** | "a profitable company that has been cash-flow positive since our very early days" (Nov 2021). | Nov 2021 funding post [V-open] |
| **ECONOMICS: Premium price (2022)** | UNVERIFIED for 2022. Current (undated) support text: "Monthly subscription: $30 USD/member/month; Quarterly subscription: $60 USD/member/three months; Annual subscription: $144 USD/member/year ($12..." (current page). Snippets: Paddle teardown reports "$29.95 per month" and "$139.95 per year" (undated); ProWritingAid article, reported as Nov 2022 in the search summary, gives $30, $60 and $144. | Support article [V-open, current text]; Paddle [V-snippet: https://paddle.com/blog/grammarly-pricing-page-teardown]; ProWritingAid [V-snippet: https://prowritingaid.com/grammarly-premium-price]. 2022 status: UNVERIFIED |
| **ECONOMICS: Business price (2022)** | UNVERIFIED for 2022. TechRepublic review (undated): "$15.00 per member per month for three members, $14.50 for 10 members, and $12.50 for 50 members". Current text: "Grammarly Pro replaces the Grammarly Business plan." | TechRepublic [V-snippet: https://www.techrepublic.com/article/grammarly-business-review/]; current Business page [V-open, current: https://www.grammarly.com/business/pricing]. 2022 status: UNVERIFIED |
| **ECONOMICS: cost structure** | Development-based, highly scalable model: low marginal cost per suggestion before generative AI (course concept, `note_slide_corso.md` section 1). No 2022 statement on computing or inference cost found. Staff costs: case file reports 2022 headcount 450 (see section 3). | Cost logic: course notes [REG: note_slide_corso.md section 1] (framework, not a Grammarly source). Computing cost: no source found, UNVERIFIED |
| **ECONOMICS: revenue** | No official 2022 revenue figure found. Sacra estimate: ARR about USD 500 million in 2022, +43% YoY (2021: about USD 350 million). Other estimate sites disagree: masterblogging USD 90 million, Apollo USD 180 million (both unsourced). | Sacra [V-snippet: https://sacra.com/research/why-grammarly-bought-superhuman/ ; https://sacra.com/research/grammarly-revenue-growth-valuation/]; the case file reports Sacra as V-open [REG: grammarly.md A]. ESTIMATE, level C. Masterblogging, Apollo: low reliability |

---

## 3. Key figures (2022 and the closest dates)

| Metric | Value | Period | Source | Exact quote (if read) | Label |
|---|---|---|---|---|---|
| Daily active users | 30 million | Nov 2021 | Funding post | "We're proud to support 30 million people every day while delivering over 100 billion writing suggestions to our users each month" | V-open |
| Daily active users (2022 restatement) | 30 million (stated as reached in 2020) | 9 Nov 2022 | 12-year history post | "We went from 1 million daily active users in 2015 to 30 million in 2020." | V-open. No 2022 figure higher than 30 million found |
| Writing suggestions | over 100 billion per month | Nov 2021 | Funding post | as above | V-open |
| Team and organization customers | 30,000 professional teams | 9 Nov 2022 | 12-year history post | "Grammarly Business has grown among enterprise customers to serve 30,000 professional teams across a variety of industries." | V-open. CONFLICT with "over 50,000 teams daily" (see below) |
| Teams (Oct 2022 release) | over 50,000 teams daily | 18 Oct 2022 (Zoom release) and 29 Sep 2022 (SDK release) | Business Wire snippets | not read in full | V-snippet. Conflicts with 30,000 two weeks later; treat as UNVERIFIED |
| Teams (May 2022 press) | 30,000 teams | May 2022 | Fast Company (via snippet) | not read | V-snippet |
| Large-dollar Business contracts | up more than 250% | past year to Nov 2021 | Funding post | "In just the past year, the number of Grammarly Business customers with large-dollar contracts increased by more than 250%." | V-open (the exact quote: the word "In just the past year" is cut in my extraction; wording as read: "...increased by more than 250%") |
| Employees | more than 450 team members | 9 Nov 2022 | 12-year history post | "each one of our more than 450 team members delivering extraordinary impact" | V-open. CONFLICT: Bloomberg 2022 (snippet, paywalled) reportedly said "more than 600" Kyiv-related staff; a Ukrainian outlet snippet says "more than 700" (June 2022). Both UNVERIFIED |
| Employees, Ukraine (pre-war) | nearly half of more than 600 staff in Ukraine | Mar 2022 | Bloomberg snippet | not read | V-snippet / UNVERIFIED (second hand) |
| Employees (2024) | about 230 cut, described as 21% of employees | Feb 2024 | DOU snippet | "about 230 members of its global team, or 21% of employees" | V-snippet. Implies about 1,100 before the cut (inference, UNVERIFIED) |
| Offices and countries | San Francisco, Kyiv, New York City, Vancouver; Berlin hub (June 2022) | 9 Nov 2022 (offices); Jun 2022 (Berlin) | 12-year history post; snippet mezha/dou | "Our organization spans offices in San Francisco, Kyiv, New York City, and Vancouver" | V-open (offices); V-snippet (Berlin) |
| Apps and websites | "more than 500,000 applications and websites" | Nov 2021 | Funding post | "we've invested in making our service available across more than 500,000 applications and websites" | V-open |
| Apps and websites (2025) | 1 million | 2025 | REG | not re-verified | [REG: grammarly.md A]. Later, not 2022 |
| SDK users and words | 2.9 million unique users, over 8 billion words | 29 Sep 2022 | SDK GA post | "The Text Editor SDK has already helped over 2.9 million unique users check over 8 billion words" | V-open |
| SDK beta | thousands of developers requested access | Sep 2021 to Sep 2022 | SDK GA post | "thousands of developers, product managers, and founders have requested access to the SDK beta" | V-open |
| Funding raised | over USD 200 million in two rounds | 9 Nov 2022 | 12-year history post | "We've received $200 million in funding over two rounds from top-tier firms, including General Catalyst, IVP, and Spark Capital." | V-open |
| 2021 round | $200M+ at USD 13 billion valuation | Nov 2021 | Funding post; press list | "Today I'm excited to announce a $200M+ funding round" | V-open (amount); valuation V-open (press list title "Grammarly Reaches $13B Valuation") |
| 2017 round | USD 110 million | May 2017 | Wikipedia; TechCrunch snippet | not read | V-open-wiki; V-snippet |
| 2019 round | USD 90 million, valuation over USD 1 billion | Oct 2019 | Wikipedia; Axios snippet | not read | V-open-wiki; V-snippet |
| Profitability | cash-flow positive since very early days | Nov 2021 | Funding post | "We're a profitable company that has been cash-flow positive since our very early days" | V-open |
| Revenue (2022) | no official figure; estimate ARR about USD 500 million (+43% YoY) | 2022 | Sacra (estimate) | n/a | ESTIMATE, level C |
| Russia and Belarus donation | USD 4.75 million delivered; USD 5 million committed | Apr 2022 | Ukraine statement | "With $4.75 million already delivered, we'll fulfill our commitment to donate $5 million in the coming weeks." | V-open |
| Premium (individual) price | UNVERIFIED for 2022; current: USD 12/month billed annually (USD 144/yr), USD 30 monthly, USD 60 quarterly | 2022: unverified; current page | Support article (current); Paddle and ProWritingAid snippets | see section 2 | V-open (current); UNVERIFIED (2022) |
| Business price per seat | UNVERIFIED for 2022; reviewer snippet: USD 15 (3 members), 14.50 (10), 12.50 (50) | undated | TechRepublic snippet | see section 2 | V-snippet; UNVERIFIED |
| Countries (2022 product) | English-only product in 2022 (Grammarly announced first non-English support in Sep 2025) | 2022 and Sep 2025 | REG: case file row GR-16 | not re-verified | [REG: grammarly.md GR-16]; English-only in 2022 is an inference from it |

---

## 4. Wayback availability record

- Query: `https://archive.org/wayback/available?url=grammarly.com/plans&timestamp=20220601` (run 2026-12-20).
- Result (verbatim JSON, closest snapshot):
  `{"url": "grammarly.com/plans", "archived_snapshots": {"closest": {"status": "200", "available": true, "url": "http://web.archive.org/web/20220531140130/https://www.grammarly.com/plans", "timestamp": "20220531140130"}}, "timestamp": "20220601"}`
- Student can open: `http://web.archive.org/web/20220531140130/https://www.grammarly.com/plans` [V-open: archive.org availability API, accessed 2026-12-20; the snapshot itself was NOT read because web.archive.org fails at the agent proxy].
- Content of this 2022 plans page is UNVERIFIED. The student must read Free, Premium and Business prices and features manually.
- Other t0 snapshots from the case file (`lavoro/casi/grammarly.md` section C) are [REG] and not re-checked.

---

## 5. Verbatim quotes for the chapter (each read in the source)

1. About page (V-open, https://www.grammarly.com/about, accessed 2026-12-20): "In 2009, Max Lytvyn, Alex Shevchenko, and Dmytro Lider founded Grammarly with a simple goal: help people communicate more effectively. What began as a grammar checker for students grew into something much bigger".
2. Funding post, Nov 2021 (V-open, https://www.grammarly.com/blog/company/third-funding-round/): "We're proud to support 30 million people every day while delivering over 100 billion writing suggestions to our users each month".
3. Funding post, Nov 2021 (same URL): "We're a profitable company that has been cash-flow positive since our very early days".
4. Funding post, Nov 2021 (same URL): "we make money from subscriptions, not from selling data or ads".
5. Funding post, Nov 2021 (same URL): "Today I'm excited to announce a $200M+ funding round from new investors, including Baillie Gifford and funds and accounts managed by BlackRock, among others."
6. 12-year history post, 9 Nov 2022 (V-open, https://www.grammarly.com/blog/company/grammarly-12-year-history/): "We went from 1 million daily active users in 2015 to 30 million in 2020."
7. 12-year history post, 9 Nov 2022 (same URL): "Grammarly Business has grown among enterprise customers to serve 30,000 professional teams across a variety of industries."
8. 12-year history post, 9 Nov 2022 (same URL): "We released Grammarly for Chrome and shifted to a freemium model so that anyone who wanted English writing assistance could have access to it." And "...the Grammarly browser extension... to offer support wherever people were typing."
9. 12-year history post, 9 Nov 2022 (same URL): "Our organization spans offices in San Francisco, Kyiv, New York City, and Vancouver, with each one of our more than 450 team members delivering extraordinary impact."
10. SDK GA post, Sep 2022 (V-open, https://www.grammarly.com/blog/company/general-availability-grammarly-text-editor-sdk/): "Access to the Grammarly Text Editor SDK is generally available to the public." And: "The Text Editor SDK has already helped over 2.9 million unique users check over 8 billion words".
11. Ukraine statement, updated 25 Apr 2022 (V-open, https://www.grammarly.com/blog/company/support-for-ukraine/): "This totals the equivalent of all the net revenue Grammarly has earned from Russia and Belarus since the start of Russia's war in Ukraine in 2014. We've suspended service to those countries as well." And: "including a year of paid leave to those joining Ukraine's armed forces."
12. Ukraine statement (same URL): "Our top priority has been the safety and well-being of our team members."
13. Developer post, Sep 2021 (V-open, https://www.grammarly.com/blog/company/announcing-grammarly-for-developers/): byline "Max Lytvyn, Grammarly Co-Founder", "Updated on September 13, 2021". Body text not quoted (only the title and byline were read in full).
14. Wikipedia (V-open-wiki, https://en.wikipedia.org/wiki/Grammarly): "By 2015, Grammarly had a million active daily users, and began offering its flagship product via a freemium model that allowed all users access to the product's basic capabilities while placing more sophisticated features like style recommendations and plagiarism detection behind a paywall."

---

## 6. Open issues

1. **2022 prices (t0).** Not verified. Open the Wayback plans snapshot (section 4) and record Free, Premium and Business prices. The 2022 Premium figures in circulation are USD 30/60/144 (support article, current; ProWritingAid snippet) and USD 29.95/59.95/139.95 (Paddle snippet). The Business figure USD 15 per member (3 members) is from an undated TechRepublic snippet.
2. **Grammarly Business launch year.** The 2017 date proposed in my brief is not supported. Earliest dated evidence: 2019 (Axios snippet). Check Grammarly's 2017-2019 press, or the Kyiv Post 2018 article.
3. **Headcount 2022.** Three figures: "more than 450 team members" (company, 9 Nov 2022, V-open); "more than 600" (Bloomberg Mar 2022, snippet only, paywalled); "more than 700" (Ukrainian outlet, Jun 2022, snippet only). Use the company's own figure and state the date.
4. **Teams 2022.** 30,000 (company, 9 Nov 2022, V-open) versus 50,000 (Business Wire releases Sep and Oct 2022, snippets). Check the 18 Oct 2022 Zoom release body directly.
5. **Lead investor, Nov 2021 round.** TechCrunch snippet: General Catalyst led. VentureBeat and Voicebot snippets: Baillie Gifford led. The official post lists new investors without a lead. The 12-year history post says General Catalyst, IVP and Spark Capital are among the "two rounds". Resolve before the chapter names a lead.
6. **Date of the Nov 2021 round.** The funding post page shows "November 11, 2021"; the press-release list says 18 Nov 2021; TechCrunch (snippet URL) says 17 Nov 2021. Use the press-release date or confirm with the Business Wire original (blocked here).
7. **Developer launch date.** 13 Sep 2021 (page update date) versus 14 Sep 2021 (Business Wire URL and TechCrunch URL). Use 14 Sep 2021 with the Business Wire citation after checking the release body.
8. **2022 revenue.** No official figure. Sacra's ARR estimate (about USD 500 million in 2022) is an ESTIMATE. The two other sites give USD 90 million and 180 million, unsourced. The chapter must say estimate.
9. **Developer SDK customer list.** Not verified beyond the GA post text read here.
10. **Plan names in 2022** (Free, Premium, Business, Education, Enterprise). Only the current navigation was read. Confirm from the Wayback snapshot.
11. **Ukraine: Berlin hub and June 2022 remote work.** Snippet only (mezha.ua, dou.ua). Confirm with the source text.
12. **Bloomberg 21 Mar 2022** (paid to staff in the army): snippet only. Confirm the text if the chapter quotes it.
13. **Wayback content:** web.archive.org blocked from this agent. Anyone with network access should open section 4's URL and record prices.

**Note for the creation test (one line):** Grammarly's artifact is text written in another app: the overlay edits the user's words wherever they sit (Gmail, Word, Docs, Slack), so it has no editor of its own and no document to create.

