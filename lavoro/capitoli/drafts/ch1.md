# Chapter 1. Defining productivity SaaS

## 1.1 Why the thesis needs its own definition

"Productivity SaaS" is a label used by vendors, review sites and investors. It has no settled meaning. The registers behind this thesis and the source search for this chapter returned no scholarly definition of it. The Gartner, IDC and Forrester definitions could not be read (Section 1.3). So the thesis cannot take the label as given.

A loose reading of the label covers a design tool such as Canva, a task tracker such as Trello and a messaging app such as Slack. These products make different things, sell to different buyers and meet AI in different ways. A thesis on how firms change their business model when AI agents produce digital artifacts cannot study all of them. So the thesis defines its own population.

The label is "creation-oriented productivity SaaS" (creation SaaS below), the same wording as in Chapter 3. It is defined by the thesis, not by the literature or by the analyst reports that could be read, and the chapter treats it that way. Its purpose is practical: it says which firms are compared, and it fixes a "before" that can be documented.

The choice is not neutral. An agent in a task tracker produces a ticket, and the ticket has value inside the tracker. An agent in a design tool produces a poster, which goes to a printer, a website or another program. The poster leaves the software. The ticket mostly does not. This difference is the center of the chapter, because it decides who can capture the value of the agent's work.

The chapter has five steps: SaaS (Section 1.2), the productivity label split into jobs (1.3), the definition and its 5 criteria (1.4), a test on 26 products from an external list (1.5), and the 4 cases and the benchmark (1.6). Section 3.8.1 reviews the creativity-support and competition-authority definitions of creation software, so they are not repeated here.

## 1.2 SaaS

The thesis takes SaaS in the sense of the US National Institute of Standards and Technology. The NIST text defines it as follows: "The capability provided to the consumer is to use the provider's applications running on a cloud infrastructure. The applications are accessible from various client devices through either a thin client interface, such as a web browser (e.g., web-based email), or a program interface. The consumer does not manage or control the underlying cloud infrastructure" (Mell & Grance, 2011, p. 2). The quote stops there, before the exceptions the definition lists.

Three points follow. The application runs at the provider, not on the user's machine. The user reaches it through a browser or a program interface. And the user does not manage the infrastructure. The definition says nothing about price, customers or business model, so the thesis adds those itself, and Section 1.4 does.

The first point decides a practical question. A desktop application does not run on the provider's cloud, even when the vendor sells it by subscription. Adobe's filing for fiscal 2021 says it "delivered our flagship applications, including Photoshop, Illustrator and Lightroom, on desktop and mobile devices" and was "taking Creative Cloud to the web, beginning with a public beta version of Photoshop" (Adobe, 2022). In mid-2022 Photoshop was therefore not SaaS in the NIST sense. The thesis keeps that line sharp, because the business model at the start date has to be that of a cloud service.

The second point matters for agents. The NIST definition names two ways in: a thin client and "a program interface" (Mell & Grance, 2011, p. 2). A person uses the first. Software uses the second. So a cloud product with accounts and an interface can be operated by an agent. This is my reading of the text, not a claim made in it. It explains why the thesis requires SaaS and not any software. An agent can open a Canva design through a connector (Canva, 2025). It cannot do the same with an installer on someone's disk, except by driving the screen.

SaaS also changes what a software firm sells. Cusumano et al. (2015) separate services that complement a product from "substitution services, which enable customers to pay for the use of a product without buying the product itself". SaaS is a clear case of the second type. Cusumano (2008) describes the general move of software firms from products to services, and the thesis cites him for that line only.

What is sold has the economics of an information good. The first copy costs a lot to build, and further copies cost little (Shapiro & Varian, 1999). Goldfarb and Tucker (2019) review the fall of replication costs in digital activity. So for a SaaS firm one more user costs little, margins can be high and growth is cheap. This is the "before" of the thesis. Generative AI adds an inference cost to every use and breaks the assumption. Chapter 3 (Section 3.7.1) treats that break, and Chapter 2 describes the pre-AI economics of the cases.

## 1.3 Productivity software and its parts

Directories and analysts split the field into many categories. Capterra, the Gartner Digital Markets directory used for the test in Section 1.5, files the products relevant here under at least 10 separate categories: graphic design, presentation, video editing, website builder, prototyping, proofreading, note-taking, whiteboard, project management and team communication (Capterra, 2026). The English Wikipedia entry for productivity software runs from documents and databases to digital painting and music (Wikipedia contributors, 2026b). That is a usage note, not an authority, and it shows the same mix.

Gartner, IDC and Forrester also use their own market labels. Their definitions could not be compared: the Gartner pages refused automated access, the Forrester glossary path returned a 404 and the IDC page was not followed. Section 3.8.1 reports what secondary sources say about Gartner and IDC.

Without the analysts, the products can still be sorted by the job they do. Table 1.1 sorts by primary job: the job the vendor leads with on its own page. Many products do 2 jobs: Google Docs creates documents and also lets people comment on them. The table puts a product where its leading claim sits.

Table 1.1. Productivity software by primary job

| Job | What the product mainly holds or produces | Examples in this chapter's sample | In the thesis population |
|---|---|---|---|
| Create or edit an artifact | A file or page that can be opened outside the software: graphic, deck, text, design, video, website | Canva, Figma, Wix, Visme | Yes, if the other criteria hold |
| Coordinate work | The state of tasks, projects and roadmaps | Trello, Asana, Jira, Basecamp, Aha! | No |
| Communicate | Messages, calls and meetings | Slack, Zoom, Webex | No |
| Store and share files | Files made elsewhere | Dropbox | No |
| Capture and recall notes | Notes kept as a personal or team memory | Evernote, Notion | No (Notion is discussed in 1.5) |
| Keep records | Customer or business data as source of truth | Salesforce, HubSpot (named in the thesis scope; not tested) | No |

The jobs have different outputs. A creation tool produces a new object. A coordination tool changes the state of a shared list. A communication tool produces a message. A storage tool produces nothing, since it keeps what others made. A records system produces rows that the firm treats as the source of truth. Only the first output is meant to be opened by someone who is not using the software.

The creation literature adds a second angle. Shneiderman (2007) asks how designers of interactive tools "enable more people to be more creative more often". That tradition measures creative outcome. This thesis asks what the product makes and what happens to the output. For that, the useful property of a digital artifact is the one Kallinikos et al. (2013) give in their abstract: digital artifacts are "increasingly editable, interactive, reprogrammable, and distributable". An artifact that can be edited and distributed can also be produced by an agent and sent on. A ticket can be edited too, but it is rarely distributed.

## 1.4 The definition

The thesis defines its population as follows.

> Creation-oriented productivity SaaS: cloud-delivered software products (Mell & Grance, 2011) whose primary value proposition is to enable users to create, edit or transform digital artifacts (for example graphics, presentations, documents, interface designs, videos, websites) that retain value outside the software itself, and that serve primarily horizontal, cross-industry markets.

A product belongs to the population if it passes 5 criteria. All are needed. Table 1.2 states them and the evidence used for each.

Table 1.2. Inclusion criteria

| # | Criterion | What is tested | Evidence | Pass rule |
|---|---|---|---|---|
| C1 | Horizontal SaaS | Cloud delivery as the main form in mid-2022, and use across industries | Company filings, homepage, help pages | Fail if the main form was desktop software in mid-2022 (a later web version is noted, not counted) or the market is one industry |
| C2 | Self-description | The vendor describes the product with a creation verb applied to an artifact | Official homepage or product page, read on 20 Dec 2026 (today's page, not a 2022 page) | Pass for "create", "build", "design", "write", "edit" applied to an artifact. Fail for taglines on speed, alignment, work management, communication or storage |
| C3 | Portability | The artifact can be exported to a standard file or published to a link or the web | Official help pages | Pass if either exists |
| C4 | Incumbent | A pricing or plans page archived in 2022 and a company founded before 2022 | Wayback availability API, company pages | Pass if a 2022 snapshot of the pricing or plans page exists. The snapshot is listed, not read |
| C5 | Minimum public evidence | Official documentation plus 1 dated press release, filing or major news item | Company sites, SEC filings, news | Pass if both exist |

Each criterion does a job. C1 sets the delivery model and the market. C2 and C3 together say what the product is for: its owner says it creates something, and the something can leave. C4 is what makes the firm an incumbent. Mid-2022 is the start date because ChatGPT came out on 30 November 2022 (OpenAI, 2022), so the business model of that date was set before the agent debate. Chapter 2 describes that business model with the entrepreneurial formula (Parolini, 2021). C5 makes sure the later chapters have documents to read.

Note what the definition does not require. It does not require AI features, because selecting firms on the variable the thesis studies would bias the result. It does not require a price model either. Freemium and paid-only products are both inside.

### The artifact as the key

The artifact is the center of the definition for 2 reasons. It is what an agent can now produce. And it is what travels: a design, a deck or a text made inside the product is then used in a place the vendor does not control. So the question for these firms is where the agent works, who pays for it and who keeps the customer when the artifact leaves. The thesis asks it only of products where an artifact exists.

### What is excluded, and why

Each exclusion has a concrete example.

Task and project coordination. Trello, Asana and Jira turn plans into lists. The Trello homepage says "Capture, organize, and tackle your to-dos from anywhere" (Trello, n.d.). A board can be exported as JSON (appendix A.5, A20), but the export is data, and nobody opens it as finished work. The value of the product is the live state of the work.

Communication. Slack and Zoom produce messages and meetings. A Slack workspace owner can export "messages and file links from public channels in JSON format" (Slack, n.d.). That is a log. It is not a thing that a customer uses outside the product.

Storage. Dropbox says it helps users "store, sync, sign, and share" files (Dropbox, n.d.). The files are made somewhere else. Dropbox keeps them. A storage product has no creation event for an agent to take over.

Systems of record. A CRM such as Salesforce or HubSpot keeps customer data that the firm treats as the single source of truth. Its value comes from being the place where the record lives. The artifact test does not apply, and the debate on agents and systems of record is a different one (Chapter 3).

Suites. Microsoft 365 and Google Workspace contain creation tools (Word, PowerPoint, Docs, Slides), but the product sold is the bundle, and the creation part cannot be isolated. They are used as context. The Google Workspace homepage opens with "The better way to work" (Google, n.d.), which is not a creation claim.

Desktop software in 2022. Photoshop, Illustrator, Adobe XD, Microsoft PowerPoint and Movavi Video Editor create artifacts, but they were desktop applications in mid-2022. The test counts mid-2022. A web version that came later does not change the verdict.

AI-native products without a "before". Gamma, Lovable and Bolt are creation tools, but they do not have a documented pre-AI business model to compare. They can be used as benchmarks. They cannot be cases.

Vertical products. A tool built for one industry serves a single market. The discarded first sample of Section 1.5 had many, for example products for churches and for real estate. It fails the horizontal test even if it creates artifacts.

Two limits belong here. The first is about C2. It reads the vendor's words, so it tests positioning, not product behavior. The second is about C3. A published website passes by publishing, but the site stays on the vendor's hosting, so it is less portable than a PDF. Section 1.5 returns to both.

## 1.5 The boundary test

A definition built by the student can be accused of being built around the cases. The usual form of the objection is that "creation-oriented" was drawn to fit Canva. The boundary test answers it. It applies the 5 criteria to products that someone else listed, on a stated date, with fixed rules.

### Protocol

The list comes from Capterra, a Gartner company, in 10 category pages: graphic design, presentation, video editing, website builder, prototyping, proofreading, note-taking, whiteboard, project management and team communication. I fetched each page on 20 December 2026 in the order "Most Reviews" and read the first 12 product names in page order (Capterra, 2026). The lists are in the appendix.

The test has 2 stages. Stage A takes the first 2 products per category, skipping the 4 cases, Gamma and products already taken. That gives 20 products and tests the edges. Stage B is a positive control: does any product other than the cases pass when delivery is held constant? In each of the 6 creation categories, the first product delivered in the browser as its main form was taken, unless it was a case, Gamma, a suite or already in Stage A. That gives 6 products. Suites such as Google Workspace count as out as units, with their creation part noted in one line. Skipped products are logged in the appendix.

The first run was discarded. It used Capterra's default order, which puts paid "Featured Partners" first. The sample was vertical or obscure products (packaging, church, signage, real estate) and 0 of 20 passed. A test that no product can pass tests nothing, and the placements were paid. So the second run uses "Most Reviews", which has no paid placements. The number of reviews is still not market share, and how the reviews are gathered was not checked. First-run evidence is reused only for the same product and is marked as such.

Each product got a cell per criterion. The verdict rule is the same for all 26. IN means every criterion passes on evidence that was read. OUT means a criterion fails on read evidence, or the product is a suite sold as a unit. BORDERLINE means no verified failure but at least one cell is partial, unverified or ambiguous. An unverified cell never produces OUT. A partial cell never produces IN.

C2 needs a plain statement. It is read on the vendor's homepage as it stands on 20 December 2026, not on a 2022 page, and those pages now speak of AI and agents. The test is still useful: it shows how each vendor positions the product today, which is what a thesis on the vendors' response to agents needs. A 2022 reading needs the Wayback snapshots. They are listed in the appendix, and nobody has read them yet.

### Results

Table 1.3 gives the results. P is pass, F is fail, ~ is partial or ambiguous, and ? is unverified. The appendix holds the evidence, the URLs and the access dates.

Table 1.3. Boundary test results (Capterra "Most Reviews", 20 December 2026)

| # | Product | Category | C1 | C2 | C3 | C4 | C5 | Verdict | Reason |
|---|---|---|---|---|---|---|---|---|---|
| A1 | Adobe Photoshop | graphic design | F | ? | ? | P | P | OUT | C1: desktop and mobile in 2022 |
| A2 | Adobe Illustrator | graphic design | F | ? | P | P | P | OUT | C1: desktop and mobile in 2022 |
| A3 | Google Workspace | presentation, notes | P | F | P | P | ~ | OUT | Suite; C2 "The better way to work" |
| A4 | Microsoft PowerPoint | presentation | F | ? | ? | P | P | OUT | C1: desktop main form in 2022 |
| A5 | Dropbox | video editing | P | F | P | P | P | OUT | C2: store, sync, share |
| A6 | Movavi Video Editor | video editing | F | P | ~ | ~ | ~ | OUT | C1: desktop installer |
| A7 | WordPress.com | website builder | P | P | P | P | P | IN | All pass |
| A8 | Wix | website builder | P | P | P | P | P | IN | All pass; see text |
| A9 | Miro | prototyping, whiteboard | P | F | P | ? | P | OUT | C2: speed, align, ship |
| A10 | Adobe XD | prototyping | F | ? | ? | P | P | OUT | C1: desktop and mobile in 2022 |
| A11 | Semrush | proofreading | ~ | F | ~ | P | P | OUT | C2: measure brand visibility |
| A12 | ProWritingAid | proofreading | ~ | P | P | ~ | ~ | BORDERLINE | Writer segment; 2022 plans page (/premium) only, from January |
| A13 | Basecamp | note-taking | P | F | ~ | P | P | OUT | C2: manage projects |
| A14 | Evernote Teams | note-taking | P | F | P | P | P | OUT | C2: capture, organize |
| A15 | Zoom Workplace | whiteboard | ? | F | P | P | P | OUT | C2: connect (meetings) |
| A16 | Webex Suite | whiteboard | ? | ? | P | P | ~ | OUT | Suite; main job meetings |
| A17 | Jira | project management | P | F | P | P | P | OUT | C2: plan and track |
| A18 | Asana | project management | P | F | P | P | P | OUT | C2: plan, automate |
| A19 | Slack | team communication | P | F | ~ | P | ~ | OUT | C2: connect teams |
| A20 | Trello | team communication | P | F | P | P | ~ | OUT | C2: capture, organize to-dos |
| B1 | PicMonkey | graphic design | P | P | P | P | P | IN | All pass |
| B2 | Prezi | presentation | ? | ~ | P | P | P | BORDERLINE | "Platform" headline; 2022 delivery not read |
| B3 | Visme | video list (design tool) | P | P | P | P | P | IN | All pass; C5 item is from 2025 |
| B4 | Squarespace | website builder | P | P | P | P | P | IN | All pass |
| B5 | Aha! | prototyping | P | F | ? | P | P | OUT | C2: product management |
| B6 | Linguix | proofreading | P | ~ | ? | P | P | BORDERLINE | Checker; creation verb only in body |

Count for the 26 products: 5 IN (WordPress.com, Wix, PicMonkey, Visme, Squarespace), 3 BORDERLINE (ProWritingAid, Prezi, Linguix) and 18 OUT. Stage A gives 2 IN, 1 BORDERLINE and 17 OUT. Stage B gives 3 IN, 2 BORDERLINE and 1 OUT.

### What the result shows

Stage A is mostly OUT, and the reasons split in 3. Of the 17, 5 fail on delivery: Photoshop, Illustrator, Adobe XD, PowerPoint and Movavi were desktop products in 2022. Another 11 fail on the vendor's own words (C2): Google Workspace, Dropbox, Miro, Semrush, Basecamp, Evernote, Zoom, Jira, Asana, Slack and Trello describe storage, coordination, measurement or communication. And 1 is a suite sold as a unit (Webex). No Stage A product failed on C3 or C5. So the definition cuts in 2 places: at SaaS delivery and at the artifact.

A low pass rate in Stage A shows that the definition is narrow. It does not show that it is arbitrary. In creation categories the most reviewed products are often desktop software or parts of suites, and in coordination and communication categories they are the products the thesis excludes.

Stage B answers the second question. Holding delivery constant, 3 of 6 products pass all 5 criteria and 2 more are borderline. So the 4 cases are not the only products that satisfy the definition. WordPress.com, Squarespace, Wix, PicMonkey and Visme pass without having been chosen by the thesis. Three are website builders and 2 are design tools. The definition therefore does not reduce to "Canva and its neighbors".

### Borderline and contested cases

Wix is the clearest one. The thesis synthesis of 30 October listed it as borderline because it sells sites and also e-commerce and payments. The criteria say otherwise. Wix describes itself as "a cloud-based web development platform" (Wix.com Ltd., 2022), and its homepage says "Create a website for any industry or creative vision" (Wix.com Ltd., n.d.). Sites are published to the web, a 2022 pricing snapshot exists, and the 20-F was filed on 1 April 2022. Payments are real: the filing says Wix offers "Wix Payments, our proprietary payment service" (Wix.com Ltd., 2022). But the criteria test the primary value proposition, and a secondary function does not fail a criterion. So the verdict is IN. Squarespace gets the same verdict, though its fiscal 2021 filing opens with "an all-in-one platform with everything to sell anything" (Squarespace, Inc., 2022), and its homepage says "Create a website and grow your business" (Squarespace, Inc., n.d.). A reader who finds that wording closer to commerce than to creation would move both products to borderline. I keep IN for the rule's sake, and website builders are not used as cases.

The website-builder verdicts also depend on C3. A published site is on the vendor's hosting. Whether it can be moved to another host was not checked, and the verdict does not claim that it can.

WordPress.com is IN as a hosted service. Its homepage says "Create your WordPress website with built-in hosting" (WordPress.com, n.d.), and the company announced its WordPress Pro plan on 5 April 2022 (WordPress.com, 2022). The open-source WordPress.org is software that the user installs on a server, so it is not SaaS. It is out as a separate unit.

Miro and Notion were named as borderline in the synthesis. Both fail C2 on today's homepage. Miro writes "Speed up product development from ideation to launch. Align teams, break tool silos, and ship what customers need" (Miro, n.d.). Notion's homepage gives the heading "A shared brain for your team and agents" (Notion Labs, n.d.). Both products do make exportable artifacts, a board and a page. So the verdict follows the wording of the vendor, not the behavior of the product. That is the cost of C2 being a positioning test, and a stricter reader could place both at the edge.

Three products stay BORDERLINE. ProWritingAid passes the creation and export tests, but its homepage targets "storytellers", only a plans page from January 2022 could be found (the pricing page has a 2023 snapshot) and the C5 item is a 2021 news article seen in a search result. Prezi calls itself "an interactive presentation platform for educators, trainers, and teams" (Prezi, n.d.), with the verb "builds" only in the body, and its 2022 delivery was not read. Linguix is a checker, and the creation verb applies to messages in the body, not in the headline. Each is a documented doubt. None is a verified failure.

Two limits apply to the whole test. C2 is read on today's pages, as the protocol states. And the C4 snapshots were checked for existence only. Their content is for the student to open.

## 1.6 Where the 4 cases sit

Figma, Canva, Adobe Express and Grammarly are the 4 cases. Chapter 4 develops the 3 grounds for choosing them: each makes a different kind of artifact (interface designs, graphics and presentations, social content, text), each is an incumbent with a documented mid-2022 business model, and each took a different strategy toward agents. This section only places them against the criteria.

All 4 have a pricing or plans page archived in 2022 in the Wayback availability API: Figma on 29 May, Canva on 9 June, Adobe Express on 3 June and Grammarly on 31 May (appendix). The evidence for C1, C3 and C5 is in the case files and in Chapter 2. Only C4 was re-run for this chapter. Each case produces or edits an artifact: designs, graphics, short videos and text. Figma's homepage says "Build with the full-stack creative canvas" (Figma, n.d.). Adobe Express is a product inside Adobe and its revenue is not reported separately (Chapter 2), so it is studied as an embedded case (Yin, 2018). Grammarly edits text that was made in other apps, which is covered by the verb "edit" in the definition.

Gamma is different. TechCrunch reports it as founded in late 2020, according to the founder's LinkedIn profile, with a product first launched in 2022 (TechCrunch, 2025). It creates artifacts, though it was not tested against the first 3 criteria. It fails the incumbent test, because no pre-AI business model is documented for it in this thesis (its 2022 snapshots were not read). So it is unfit as a case and useful as a benchmark. Chapter 6 uses it that way: it shows what a firm born with AI charges for and how it prices the agent's work.

So the population is wider than the sample. At least 5 products other than the cases pass all 5 criteria. The sample is 4 incumbents and 1 benchmark, and the benchmark is the only one of them with no June 2022 to look back at.

## Appendix to Chapter 1. Boundary test protocol and evidence

All web evidence was accessed on 20 December 2026 unless another date is given. Labels: V-open means the page or document was opened and read. V-snippet means seen only in a search result or a reference. REG means reused from the first run (v1). UNVERIFIED means it could not be checked, with the reason. Wayback snapshots are listed for the student to open. Their content was not read.

### A.1 Protocol

- Source: Capterra category pages, URL pattern `https://www.capterra.com/<category>/?sort=most_reviews`, fetched 20 December 2026 with curl. The grammar-checker category redirects to proofreading-software.
- Stage A: first 2 per category, skipping the 4 cases, Gamma and products already taken. Stage B: first browser-delivered product in each of 6 creation categories, skipping cases, Gamma, suites and Stage A products.
- Verdict rules and cell codes: see Table 1.2 and Section 1.5. Same rules for all 26 products.
- The first run (default Capterra order, with paid "Featured Partners" first) gave 0 of 20 IN and is superseded.

### A.2 Raw lists, first 12 names, page order

| Category | Names |
|---|---|
| graphic-design-software | Canva; Adobe Photoshop; Adobe Illustrator; GIMP; CorelDRAW Graphics Suite; Adobe Express; PicMonkey; Fotor; Figma; Sketch; Visme; HoneyBook |
| presentation-software | Google Workspace; Microsoft PowerPoint; Microsoft 365; Canva; Prezi; iSpring Suite; Visme; Powtoon; Renderforest; ONLYOFFICE Workspace; HeyGen; Synthesia |
| video-editing-software | Dropbox; Adobe Express; Movavi Video Editor; Blender; Filmora; Visme; Adobe Premiere Pro; AVS Video Editor; Vizard; Camtasia; iMovie; invideo |
| website-builder-software | Google Workspace; WordPress; Canva; Wix; Squarespace; Systeme.io; Weebly; Appy Pie; GoDaddy Website Builder; Marketing 360; Divi; Bitrix24 |
| prototyping-software | Miro; Adobe XD; Figma; Sketch; Aha!; Balsamiq; Uizard; Axure RP; App Builder; Marvel; ProtoPie; Visily |
| proofreading-software | Grammarly; Semrush; ProWritingAid; PerfectIt; Grammar Checker; Linguix; Ginger; Copyscape; LanguageTool; Reverso Context; EmEditor; GlobalVision |
| note-taking-software | Google Workspace; Basecamp; Evernote Teams; ClickUp; Notion; Microsoft OneNote; Zoho Mail; Fathom; Aha!; Google Keep; Hive; Notejoy |
| whiteboard-software | Zoom Workplace; Canva; Webex Suite; ClickUp; Visio; Wrike; Miro; Aha!; Lucidspark; Padlet; Creately; LiveWebinar |
| project-management-software | Jira; Basecamp; Asana; Clockify; Monday AI Work Platform; ClickUp; Smartsheet; Wrike; Notion; Toggl; Airtable; NetSuite |
| team-communication-software | Google Workspace; Slack; Trello; WhatsApp; Jira; Zoom Workplace; Basecamp; Asana; TeamViewer ONE; GoTo Meeting; Microsoft Teams; Webex Suite |

### A.3 Stage B selection log

| Category | Skipped, in list order | Selected |
|---|---|---|
| graphic design | Canva (case); Photoshop and Illustrator (Stage A); GIMP and CorelDRAW (desktop, not opened); Adobe Express (case) | PicMonkey |
| presentation | Google Workspace and Microsoft 365 (suites); PowerPoint (Stage A); Canva (case) | Prezi |
| video editing | Dropbox and Movavi (Stage A); Adobe Express (case); Blender and Filmora (desktop, not opened) | Visme (a design and presentation tool, a weak fit for the category) |
| website builder | Google Workspace (suite); WordPress and Wix (Stage A); Canva (case) | Squarespace |
| prototyping | Miro and Adobe XD (Stage A); Figma (case); Sketch (desktop, not opened) | Aha! |
| proofreading | Grammarly (case); Semrush and ProWritingAid (Stage A); PerfectIt (Word add-in, not opened); Grammar Checker (vendor not identified) | Linguix |

### A.4 Filings used

- Adobe Form 10-K for fiscal 2021, filed 2022-01-21: https://www.sec.gov/Archives/edgar/data/796343/000079634322000032/adbe-20211203.htm [V-open]. Quotes: "delivered our flagship applications, including Photoshop, Illustrator and Lightroom, on desktop and mobile devices"; "taking Creative Cloud to the web, beginning with a public beta version of Photoshop, which will allow Creative Cloud subscribers to make edits to and collaborate on their files directly in their browser"; "Adobe XD is our all-in-one experience design ("XD") app on desktop and mobile used to build user experiences ("UX") and user interfaces ("UI")".
- Microsoft Corporation Form 10-K for fiscal 2022, filed 2022-07-28: https://www.sec.gov/Archives/edgar/data/789019/000156459022026876/msft-10k_20220630.htm [V-open]. Office segment lists "Office licensed on-premises" and Office 365. The filing does not name PowerPoint.
- Wix.com Ltd. Form 20-F for 2021, filed 2022-04-01: https://www.sec.gov/Archives/edgar/data/1576789/000117891322001359/zk2227541.htm [V-open]. "Wix is a cloud-based web development platform for millions of registered users and creators worldwide"; "This includes Wix Payments, our proprietary payment service".
- Squarespace, Inc. Form 10-K for 2021, filed 2022-03-07: https://www.sec.gov/Archives/edgar/data/1496963/000149696322000005/sqsp-20211231.htm [V-open]. "Squarespace is an all-in-one platform with everything to sell anything".

### A.5 Evidence by product

C1 to C5 as in Table 1.2. "Snap" gives the Wayback snapshot of the pricing or plans page for the student to open.

A1 Adobe Photoshop. C1 F: 10-K quote above. C2 and C3 UNVERIFIED (adobe.com and helpx.adobe.com refuse automated requests). C4 P. Snap: http://web.archive.org/web/20220601220329/https://www.adobe.com/creativecloud/plans.html and http://web.archive.org/web/20220601230157/https://www.adobe.com/products/photoshop.html. Founded 1982 (company, 10-K). C5 P: 10-K.

A2 Adobe Illustrator. As A1. C3 P on a search result (help page https://helpx.adobe.com/illustrator/web/share-and-export/save-and-export/export-documents.html, V-snippet, REG).

A3 Google Workspace. https://workspace.google.com/ [V-open]. H1 "The better way to work"; meta "empowers teams of all sizes to do their best work". C3 P for Docs on a search result (https://support.google.com/docs/answer/49114?hl=en, REG, V-snippet). Snap: http://web.archive.org/web/20220602025200/https://workspace.google.com/pricing.html. Creation components: Docs and Slides. Suite, so out as a unit.

A4 Microsoft PowerPoint. C1 F on the 10-K above plus the usual desktop main form. This is the weakest C1 failure: the filing supports on-premises Office, not PowerPoint by name. Snap: http://web.archive.org/web/20220531043121/https://www.microsoft.com/en-us/microsoft-365/powerpoint. C2 and C3 UNVERIFIED (Microsoft product page did not connect).

A5 Dropbox. https://www.dropbox.com/ [V-open]: "Easily store, sync, sign, and share your files from any device". Snap: http://web.archive.org/web/20220601173801/https://www.dropbox.com/plans (the `/pricing` path only has a 2014 snapshot). C5: 10-K FY2022, filed 2023-02-23 (SEC index [V-meta]). Video review tool Replay is a component.

A6 Movavi Video Editor. https://www.movavi.com/ [V-open]: "Download for Free", "Buy Now". C2 P: "Your simple yet powerful editor for creating wow videos". C4 ~: product page snapshot http://web.archive.org/web/20220529205744/https://www.movavi.com/videoeditor/ ; no pricing snapshot. C5 ~: 2024 anniversary release seen in a search result.

A7 WordPress.com. https://wordpress.com/ [V-open]: meta "Create your WordPress website with built-in hosting, premium themes, and powerful tools." C3 P: https://wordpress.com/support/export/ [V-open] ("export your site's posts, pages, and comments" to an XML file). Snap: http://web.archive.org/web/20220601234321/https://wordpress.com/pricing/. Founded 2005 (Automattic, n.d.: "since our founding in 2005", https://automattic.com/about/, V-open). C5 P: https://wordpress.com/blog/2022/04/05/introducing-wordpress-pro-one-plan-infinite-possibilities/ [V-open, datePublished 2022-04-05]. WordPress.org: self-hosted open-source software, not SaaS, out as a unit.

A8 Wix. https://www.wix.com/ [V-open]: "Create a website for any industry or creative vision."; "Create a custom logo for your brand." Today's meta reads "Build the business you have in mind on a platform trusted by millions." C3 P: https://support.wix.com/en/article/wix-editor-publishing-your-site ("Once you publish, your site is available on the internet for everyone to see", H2b, V-open). Snap: http://web.archive.org/web/20220601222644/https://www.wix.com/upgrade/website/. Founded 2006 (20-F above: "Wix was founded in late 2006", V-open). C5 P: 20-F above.

A9 Miro. https://miro.com/ [V-open]: meta "Speed up product development from ideation to launch. Align teams, break tool silos, and ship what customers need in one AI-powered visual platform." C3 P: https://help.miro.com/hc/en-us/articles/360017572754-How-to-export-your-board (V-snippet, REG). C4 UNVERIFIED: the availability API returns no snapshot for any Miro path I tried. C5 P: Series C release of 2022-01-05 (https://miro.com/newsroom/miro-series-c, V-snippet, REG).

A10 Adobe XD. C1 F: 10-K quote above. Other cells as A1. Snap: http://web.archive.org/web/20220602000548/https://www.adobe.com/products/xd.html.

A11 Semrush. https://www.semrush.com/ [V-open]: "the leading platform to grow and measure brand visibility". Snap (not mid-year): http://web.archive.org/web/20221025165557/https://www.semrush.com/pricing/. C5: 10-K FY2022 (V-snippet, REG).

A12 ProWritingAid. https://prowritingaid.com/ [V-open]: "Plan, write, edit, and publish with the complete toolkit for storytellers." C3 P: https://help.prowritingaid.com/article/301-how-do-i-export-documents-from-the-web-editor [V-open] (download as .docx or text). C4 ~: `/pricing` snapshot 2023-06-09 (http://web.archive.org/web/20230609021017/https://prowritingaid.com/pricing); `/premium` snapshot 2022-01-16 (http://web.archive.org/web/20220116115425/https://prowritingaid.com/Premium). C5 ~: a 2021-07-01 TheNextWeb article seen in a search result (https://thenextweb.com/news/prowritingaid-sets-ai-loose-to-improve-your-writing-like-a-trusted-editor, V-snippet).

A13 Basecamp. https://basecamp.com/ [V-open]: "Manage any project, coordinate every team." C3 ~: account export as HTML backup (https://basecamp.com/help/guides/account/exports, V-snippet). Snap: http://web.archive.org/web/20220529105021/https://basecamp.com/pricing. C5: rename to 37signals, 2022-05-03 (V-snippet).

A14 Evernote Teams. https://evernote.com/ [V-open]: "Capture everything that is, was, or could be important"; "tackle any project with your notes, tasks, and schedule". Snap: http://web.archive.org/web/20220601220344/https://evernote.com/compare-plans. C3 P: export (desktop) per https://help.evernote.com/hc/articles/209005557 (V-snippet). C5: Bending Spoons acquisition announced 2022-11-16 (TechCrunch, V-snippet).

A15 Zoom Workplace. https://www.zoom.com/ [V-open]: "One platform to connect". Snap: http://web.archive.org/web/20220602025202/https://zoom.us/pricing. C5: 10-K for the year ended 2022-01-31, filed 2022-03-07 (SEC index, V-meta).

A16 Webex Suite. webex.com returns 403, so C1 and C2 are UNVERIFIED. Snap: http://web.archive.org/web/20220626101821/https://www.webex.com/pricing/index.html (25 days after the target date). C3 P: whiteboard "Export to PDF" (V-snippet). C5 ~: Cisco 10-K FY2022 does not split out Webex.

A17 Jira. https://www.atlassian.com/software/jira [V-open]: "Turn plans into agent-ready tasks". Snap: http://web.archive.org/web/20220609220353/https://www.atlassian.com/software/jira/pricing. C5: 10-K for the year ended 2026-06-30 (SEC index, V-meta); the FY2022 filing was not retrieved.

A18 Asana. https://asana.com/ [V-open]: "Plan projects, complete tasks, automate workflows, and govern AI actions." Snap: http://web.archive.org/web/20220601011743/https://asana.com/pricing. C5: 10-K FY2023, filed 2023-03-24 (SEC index, V-meta).

A19 Slack. https://slack.com/ [V-open]: "the AI work platform for managing projects, automating workflows, and connecting teams securely". C3 ~: https://slack.com/help/articles/201658943-Export-your-workspace-data [V-open]. Snap: http://web.archive.org/web/20220601140728/https://slack.com/pricing.

A20 Trello. https://trello.com/ [V-open]: "Capture, organize, and tackle your to-dos from anywhere". C3 P: board export to JSON and CSV (https://support.atlassian.com/trello/docs/exporting-data-from-trello/, V-snippet). Snap: http://web.archive.org/web/20220601151451/https://trello.com/pricing.

B1 PicMonkey. https://www.picmonkey.com/ [V-open]: "Create beautiful photos, logos, social media graphics, and facebook covers with PicMonkey's easy yet powerful photo editing and graphic design software." C3 P: https://www.picmonkey.com/help/importing-and-exporting-files/uploading-downloading/downloading-images-to-your-computer [V-open]: "Choose between JPG, PNG, or PDF formats". Snap: http://web.archive.org/web/20220601125605/https://www.picmonkey.com/pricing. Founded 2012 (April 2012 in the article text, 1 March 2012 launch in the infobox); acquired by Shutterstock on 7 September 2021 (Wikipedia contributors, 2026a, V-open; the Shutterstock release and the GeekWire article cited there could not be opened, 403).

B2 Prezi. https://prezi.com/ [V-open]: meta "Prezi is an interactive presentation platform for educators, trainers, and teams."; body "Build, present, and get the room involved" and "Prezi builds it from there". C3 P: "Share your presentation so people can revisit it". Snap: http://web.archive.org/web/20220604075654/https://prezi.com/pricing/. C5 P: https://prezi.com/press/announcements/ [V-open], lists PR Newswire releases including 9 Nov 2022. C1: the 2022 delivery form was not read.

B3 Visme. https://www.visme.co/ [V-open]: "Build branded templates once. Sales, training and every location make presentations, reports and documents from them." C3 P: https://support.visme.co/faqs-downloading-and-publishing-projects/ [V-open] (PNG/JPG, PDF, public link). Snap: http://web.archive.org/web/20220605065221/https://www.visme.co/pricing/. Founded 2013 (https://www.visme.co/company/about/, V-open). C5 P*: company newsroom and About page [V-open] state the 2025 Gearbox Capital recapitalization; no 2022 item found.

B4 Squarespace. https://www.squarespace.com/ [V-open]: "Create a website and grow your business with a free Squarespace trial." Snap: http://web.archive.org/web/20220601232303/https://www.squarespace.com/pricing. Launched 2004 (Wikipedia contributors, 2026c, V-open). No other source found. C5 P: 10-K above.

B5 Aha! https://www.aha.io/ [V-open]: "The World's #1 Product Management Software"; "Build what customers love". Snap: http://web.archive.org/web/20220624150704/https://www.aha.io/pricing. C3 UNVERIFIED.

B6 Linguix. https://linguix.com/ [V-open]: "Linguix: Grammar Checker and AI Writing App"; "Supercharge Your Written Communication"; "Create clear messages that solve tasks and do it fast". Snap: http://web.archive.org/web/20220611025442/https://linguix.com/pricing. C3 UNVERIFIED (a help page says Premium users can export to PDF, V-snippet). C5: Bloomberg Línea, 2022-02-08 (V-snippet).

### A.6 Extra examples from the first run (REG, not in the 26)

- Notion: homepage H1 "A shared brain for your team and agents" [V-open in the first run]; export to PDF, Markdown, CSV and HTML (https://www.notion.com/help/export-your-content). No pricing snapshot near 2022 on `notion.so/pricing` or `notion.com/pricing`; a product page snapshot exists at 2022-05-31 (http://web.archive.org/web/20220531163303/https://www.notion.so/product). Founded 2013.
- monday.com: H1 "The AI workspace for people and agents". Snapshot http://web.archive.org/web/20220601142436/https://monday.com/pricing/.
- Smartsheet: H1 "Where people and AI get work done, together". Snapshot http://web.archive.org/web/20220531180909/https://www.smartsheet.com/pricing.
- Lucidspark: C2 UNVERIFIED (lucid.co returns 403). Not used in the text.

### A.7 Pricing snapshots for the 4 cases and Gamma (for the student to open)

- Figma: http://web.archive.org/web/20220529063644/https://www.figma.com/pricing/
- Canva: http://web.archive.org/web/20220609200854/https://www.canva.com/pricing/
- Adobe Express: http://web.archive.org/web/20220603085014/https://www.adobe.com/express/pricing
- Grammarly: http://web.archive.org/web/20220531140130/https://www.grammarly.com/plans
- Gamma (not used as a pass): http://web.archive.org/web/20220817123807/https://gamma.app/pricing

## References (Chapter 1)

= Adobe. (2022). *Form 10-K for the fiscal year ended December 3, 2021* [Annual report]. U.S. Securities and Exchange Commission. https://www.sec.gov/Archives/edgar/data/796343/000079634322000032/adbe-20211203.htm
= Automattic. (n.d.). *About*. Retrieved December 20, 2026, from https://automattic.com/about/
= Canva. (2025, June 26). *Canva breaks ground as first design connector for OpenAI's ChatGPT* [Press release]. Business Wire. https://www.businesswire.com/news/home/20250626279168/en/Canva-Breaks-Ground-as-First-Design-Connector-for-OpenAIs-ChatGPT
= Capterra. (2026). *Software category pages, order "Most Reviews"* (graphic design, presentation, video editing, website builder, prototyping, proofreading, note-taking, whiteboard, project management and team communication) [Web pages]. Gartner Digital Markets. Retrieved December 20, 2026, from https://www.capterra.com/ (page URLs in Appendix A.1)
= Cusumano, M. A. (2008). The changing software business: Moving from products to services. *Computer, 41*(1), 20-27. https://doi.org/10.1109/MC.2008.29
= Cusumano, M. A., Kahl, S. J., & Suarez, F. F. (2015). Services, industry evolution, and the competitive strategies of product firms. *Strategic Management Journal, 36*(4), 559-575. https://doi.org/10.1002/smj.2235
= Dropbox. (n.d.). *Dropbox homepage*. Retrieved December 20, 2026, from https://www.dropbox.com/
= Figma. (n.d.). *Figma homepage*. Retrieved December 20, 2026, from https://www.figma.com/
= Goldfarb, A., & Tucker, C. E. (2019). Digital economics. *Journal of Economic Literature, 57*(1), 3-43. https://doi.org/10.1257/jel.20171452
= Google. (n.d.). *Google Workspace homepage*. Retrieved December 20, 2026, from https://workspace.google.com/
= Kallinikos, J., Aaltonen, A., & Marton, A. (2013). The ambivalent ontology of digital artifacts. *MIS Quarterly, 37*(2), 357-370. https://doi.org/10.25300/MISQ/2013/37.2.02
= Mell, P., & Grance, T. (2011). *The NIST definition of cloud computing* (NIST Special Publication 800-145). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-145
= Miro. (n.d.). *Miro homepage*. Retrieved December 20, 2026, from https://miro.com/
= Notion Labs. (n.d.). *Notion homepage*. Retrieved December 20, 2026, from https://www.notion.com/
= OpenAI. (2022, November 30). *Introducing ChatGPT*. https://openai.com/index/chatgpt/
= Parolini, C. (2021). *Business planning: Turning an idea into a reality*. Cinzia Parolini. https://iris.unimore.it/handle/11380/1295186
= Prezi. (n.d.). *Prezi homepage* and *Company announcements*. Retrieved December 20, 2026, from https://prezi.com/ and https://prezi.com/press/announcements/
= Shapiro, C., & Varian, H. R. (1999). *Information rules: A strategic guide to the network economy*. Harvard Business School Press.
= Shneiderman, B. (2007). Creativity support tools: Accelerating discovery and innovation. *Communications of the ACM, 50*(12), 20-32. https://doi.org/10.1145/1323688.1323689
= Slack. (n.d.). *Export your workspace data* [Help article]. Retrieved December 20, 2026, from https://slack.com/help/articles/201658943-Export-your-workspace-data
= Squarespace, Inc. (n.d.). *Squarespace homepage*. Retrieved December 20, 2026, from https://www.squarespace.com/
= Squarespace, Inc. (2022). *Form 10-K for the fiscal year ended December 31, 2021* [Annual report]. U.S. Securities and Exchange Commission. https://www.sec.gov/Archives/edgar/data/1496963/000149696322000005/sqsp-20211231.htm
= TechCrunch. (2025, November 10). *AI PowerPoint-killer Gamma hits $2.1B valuation, $100M ARR, founder says*. https://techcrunch.com/2025/11/10/ai-powerpoint-killer-gamma-hits-2-1b-valuation-100m-arr-founder-says/
= Trello. (n.d.). *Trello homepage*. Retrieved December 20, 2026, from https://trello.com/
= Wikipedia contributors. (2026a). *PicMonkey*. Wikipedia. Retrieved December 20, 2026, from https://en.wikipedia.org/wiki/PicMonkey
= Wikipedia contributors. (2026b). *Productivity software*. Wikipedia. Retrieved December 20, 2026, from https://en.wikipedia.org/wiki/Productivity_software
= Wikipedia contributors. (2026c). *Squarespace*. Wikipedia. Retrieved December 20, 2026, from https://en.wikipedia.org/wiki/Squarespace
= Wix.com Ltd. (n.d.). *Wix homepage*. Retrieved December 20, 2026, from https://www.wix.com/
= Wix.com Ltd. (2022). *Form 20-F for the fiscal year ended December 31, 2021* [Annual report]. U.S. Securities and Exchange Commission. https://www.sec.gov/Archives/edgar/data/1576789/000117891322001359/zk2227541.htm
= WordPress.com. (n.d.). *WordPress.com homepage*. Retrieved December 20, 2026, from https://wordpress.com/
= WordPress.com. (2022, April 5). *Introducing WordPress Pro: One plan, infinite possibilities*. WordPress.com Blog. https://wordpress.com/blog/2022/04/05/introducing-wordpress-pro-one-plan-infinite-possibilities/
= Yin, R. K. (2018). *Case study research and applications: Design and methods* (6th ed.). SAGE.

