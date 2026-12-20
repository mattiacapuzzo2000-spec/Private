# H1 source sheet for Chapter 1 (Defining productivity SaaS)

Date: 2026-12-20. Worker H1, reporting to M1.

## Header

**What I searched.**
- Registers: `bibliografia/academic_register.csv`, `bibliografia/grey_register.csv`, `literature_review/_verification/master_register.csv` (grep on SaaS, cloud, productivity, artifact, information goods, systems of record/engagement, case study method, and the author names in the plan).
- Stream sources and reviews: `literature_review/CR/` (review and sources.csv, section 2.1 on definitions), `BM/`, `PR/`, `PL/`, `SP/`. The CR sources.csv has no cite_status column, so CR rows below are labelled "stream list only".
- Crossref (`api.crossref.org/works/<DOI>`, and bibliographic query) for DOIs. OpenAlex for abstracts and title searches.
- NIST SP 800-145 PDF, downloaded from `nvlpubs.nist.gov` (5 pages, read with pdftotext). The SaaS definition is on printed page 2.
- Wikipedia lead sections (Productivity software, Software as a service, Digital artifact), only as a check on usage.
- One web search for Moore (2011).

**What failed.**
- Gartner glossary pages return HTTP 403 (SaaS and productivity software). Gartner market text is only available as secondary snippets in CR032.
- Forrester `/glossary/` returns HTTP 404.
- IDC `getdoc.jsp` returns a 301 that I did not follow. IDC taxonomy is only available as a snippet in CR033.
- Moore 2011 ("systems of engagement"): no primary document found. The search gave only blog and slide commentary, and no link to Altimeter. **UNVERIFIED.**
- Kallinikos, Aaltonen and Marton 2013 and Faulkner and Runde 2019 were not found by OpenAlex title search. Crossref bibliographic search found both.
- Cusumano (2004) book: OpenAlex has a record (title and year match, no DOI). Register row BM088 is `check_first`, so I do not cite it.
- Crossref returned a non-JSON response once for Cusumano 2008. The metadata from the first successful call is used.
- Gerring (case selection) and Yin's text were not searched beyond the register.

**Labels used.** V-open (I read the page or PDF), V-meta (Crossref or OpenAlex metadata, and where stated the abstract), V-snippet, REG (register row with its own verification), UNVERIFIED. Abstracts are not full text. Where I quote an abstract, the label says so.

**Counts.** About 22 sources in total. 4 are NEW to the registers (verified on Crossref or OpenAlex with abstracts). 18 have a verification label from this session, and 4 of those rest on register rows only (REG). 6 or more items are UNVERIFIED or not citable yet (listed in section G).

---

## A. Cloud computing and SaaS (definition)

### A1. Mell, P., & Grance, T. (2011). *The NIST definition of cloud computing* (NIST Special Publication 800-145). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-145

- Register id: NIST (academic_register.csv, chapter 1.1). No master_register row. cite_status: blank in academic_register.
- Verification: V-open: https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf (accessed 2026-12-20). Metadata also V-meta: Crossref https://api.crossref.org/works/10.6028/NIST.SP.800-145 (accessed 2026-12-20), which lists Mell and Grance, 2011, report, NIST.
- Use in Chapter 1: the SaaS definition in 1.2. The NIST text sets SaaS as the consumer using the provider's applications, with the consumer not managing the infrastructure. It does not mention productivity, business model, or pricing, so the thesis has to add those itself.
- Quote (read by me, printed page 2):
  - Cloud: "Cloud computing is a model for enabling ubiquitous, convenient, on-demand network access to a shared pool of configurable computing resources (e.g., networks, servers, storage, applications, and services) that can be rapidly provisioned and released with minimal management effort or service provider interaction."
  - SaaS: "The capability provided to the consumer is to use the provider’s applications running on a cloud infrastructure. The applications are accessible from various client devices through either a thin client interface, such as a web browser (e.g., web-based email), or a program interface. The consumer does not manage or control the underlying cloud infrastructure including network, servers, operating systems, storage, or even individual application capabilities, with the possible exception of limited user-specific application configuration settings." (Footnote 2 is removed from the text after "infrastructure".)

---

## B. Software business models: from products to services and SaaS

### B1. Cusumano, M. A., Kahl, S. J., & Suarez, F. F. (2015). Services, industry evolution, and the competitive strategies of product firms. *Strategic Management Journal, 36*(4), 559–575. https://doi.org/10.1002/smj.2235

- Register id: BM068. cite_status: ok (master_register).
- Verification: V-meta: Crossref (accessed 2026-12-20) and abstract read via Crossref. Crossref dates the online version 2014-03-03, and print is volume 36 issue 4, so APA year 2015 follows the print volume. The 2015 year is from the register and the volume and issue; check against the journal's print issue if strict.
- Use: the substitution services point. The abstract (V-meta, abstract read) says the authors identify "substitution services, which enable customers to pay for the use of a product without buying the product itself." This supports saying SaaS is a service that replaces a purchased product with paid use, which is the core of section 1.2.
- Note: the abstract does not give a page. Do not add a page number.

### B2. Cusumano, M. A. (2008). The changing software business: Moving from products to services. *Computer, 41*(1), 20–27. https://doi.org/10.1109/MC.2008.29

- Register id: BM069. cite_status: read_before_citing (master_register). Cite only the general argument (software firms moving from products to services), not specific findings.
- Verification: V-meta: Crossref (accessed 2026-12-20): Cusumano, M. A. (2008), Computer 41(1), 20–27, IEEE. Abstract not read; I did not get it on the second call.
- Use: the product-to-service shift in section 1.2 as the general line of the field. Cite only the general argument.

### B3. Cusumano, M. (2010). Cloud computing and SaaS as new computing platforms. *Communications of the ACM, 53*(4), 27–29. https://doi.org/10.1145/1721654.1721667

- Register id: BM070. cite_status: ok (master_register).
- Verification: V-meta: Crossref (accessed 2026-12-20). Abstract read: "To become an industry platform, vendors must open their infrastructure technology to other product companies." (Crossref abstract, V-meta.) This is about platforms, not SaaS economics.
- Use: the SaaS-as-platform framing for 1.2 (cloud products with APIs). Use it cautiously, with the abstract as the only text I read.

### B4. Cusumano, M. A. (2004). *The business of software: What every manager, programmer, and entrepreneur must know to thrive and survive in good times and bad*. Free Press.

- Register id: BM088. cite_status: **check_first** (master_register), not_found. **Do not cite yet.** OpenAlex has a record with title, author and year 2004 (no publisher or DOI). Verification label: UNVERIFIED for the publisher. M1 or the student must check it before using it.

### B5. Gawer, A., & Cusumano, M. A. (2014). Industry platforms and ecosystem innovation. *Journal of Product Innovation Management, 31*(3), 417–433. https://doi.org/10.1111/jpim.12105

- Register ids: BM075, PL001. cite_status: ok (master_register).
- Verification: V-meta: Crossref (accessed 2026-12-20). Crossref dates the online version 2013-09-04. Print volume 31 issue 3 gives 2014, which matches the register.
- Use: a platform reference for the SaaS-as-platform point in 1.2 and for agent access in 1.2. Use only as the general argument. Chapter 3 and PL stream cover platform theory.

### B6. Ma, D., & Seidmann, A. (2015). Analyzing software as a service with per-transaction charges. *Information Systems Research, 26*(2), 360–378. https://doi.org/10.1287/isre.2015.0571

- Register id: PR011. cite_status: ok (master_register).
- Verification: V-meta: Crossref (accessed 2026-12-20). Abstract not read.
- Use: a formal SaaS pricing model (per-transaction charges). Supports saying that SaaS pricing is an economics question, which Chapter 1 can mention in one line. Do not attribute findings.

### B7. Niculescu, M. F., & Wu, D. J. (2014). Economics of free under perpetual licensing: Implications for the software industry. *Information Systems Research, 25*(1), 173–199. https://doi.org/10.1287/isre.2013.0508

- Register id: PR012. cite_status: ok (master_register). Also CR023 in the CR stream list.
- Verification: V-meta: Crossref (accessed 2026-12-20).
- Use: free versions and the software industry, to connect freemium to Chapter 2. Not needed for the Chapter 1 definition.

### B8. Gu, X., Kannan, P. K., & Ma, L. (2018). Selling the premium in freemium. *Journal of Marketing, 82*(6), 10–27. https://doi.org/10.1177/0022242918807170

- Register id: CR022 (stream list only, no cite_status column). **Not in the three registers.** Effectively NEW to the registers.
- Verification: V-meta: Crossref (accessed 2026-12-20).
- Use: freemium as a SaaS model. Ch1 may mention freemium in the business-model paragraph. Chapter 2 is the main home for it.

### B9. Saltan, A., & Smolander, K. (2021). Bridging the state-of-the-art and the state-of-the-practice of SaaS pricing: A multivocal literature review. *Information and Software Technology, 133*, 106510. https://doi.org/10.1016/j.infsof.2021.106510

- Register ids: PR019 (read_before_citing), AI06 (ok in academic_register). Use the general argument only.
- Verification: V-meta: Crossref (accessed 2026-12-20).
- Use: a multivocal review that SaaS pricing is under-studied in the academic literature. Cite only that general point.

---

## C. Productivity software, office software, knowledge-work software

No academic or analyst definition of "productivity SaaS" was found in the registers. The gaps are listed here.

### C1. Productivity software (Wikipedia usage check, not a scholarly source)

- Verification: V-open: https://en.wikipedia.org/wiki/Productivity_software (accessed 2026-12-20). Not for citation as an authority.
- Quote (read by me, lead): "Productivity software (also called personal productivity software or office productivity software) is application software used for producing information (such as documents, presentations, worksheets, databases, charts, graphs, digital paintings, electronic music and digital video)."
- Use: shows the common lay meaning and the office-suite origin, and that the label now covers more than office work. Chapter 1 should cite a scholarly or analyst source instead, or present this only as usage.

### C2. Gartner (Collaborative work management, market definition)

- Register id: CR032 (stream list) and master_register CR032: cite_status: read_before_citing. Verification: V-snippet only, via secondary summaries (CR review says so). Gartner pages refused (HTTP 403).
- Use: Gartner's category is "task-driven workspaces to plan, coordinate and automate work", as summarized in the CR review (CR review, section 2.1). The CR review says Notion sits in a separate "collaborative content workspace" bucket. Cite only with "as reported by" wording. **Do not cite the Gartner page directly until someone opens it.**

### C3. IDC (Worldwide Software Taxonomy)

- Register id: CR033 (stream list). Verification: V-snippet only, via a vendor listing. IDC getdoc page not followed.
- Use: lists collaborative applications, content workflow and management, and "creative applications" as separate functional markets, per the CR review. **Use only as "reported by" wording.**

### C4. Forrester

- Forrester glossary: HTTP 404 on the glossary path tested. Not verified.
- Forrester SaaS and AI pieces are in the master register (SP016, SP017, verified). They are commentary, not definitions. Use only for the SaaS-pocalypse context, if at all.

**Gap.** No Gartner, IDC or Forrester glossary definition of productivity software was read. The student should open the Gartner and IDC pages in a browser and add them as V-open if M1 wants them in Chapter 1.

---

## D. Creation and creative software

### D1. Shneiderman, B. (2007). Creativity support tools: Accelerating discovery and innovation. *Communications of the ACM, 50*(12), 20–32. https://doi.org/10.1145/1323688.1323689

- Register id: CR001 (stream list only). Verification: V-meta: Crossref (accessed 2026-12-20). Abstract read: "How can designers of programming interfaces, interactive tools, and rich social environments enable more people to be more creative more often?" (V-meta, abstract.)
- Use: the creativity support tool tradition. Chapter 1 can cite it for the creation framing (the tool helps people make things) and the different tradition from office productivity. Quote is from the abstract, not the full text.

### D2. Frich, J., MacDonald Vermeulen, L., Remy, C., Biskjaer, M. M., & Dalsgaard, P. (2019). Mapping the landscape of creativity support tools in HCI. *Proceedings of the 2019 CHI Conference on Human Factors in Computing Systems*, 1–18. https://doi.org/10.1145/3290605.3300619

- Register id: CR003 (stream list only). Verification: V-meta: Crossref (accessed 2026-12-20). No abstract on Crossref. **I did not read the paper.** The claim that the field is weak on shared definitions comes from the CR review, not from my reading. Mark it as "per CR review".
- Use: the landscape of creativity support tools. Cite for the existence of the field, not for any specific finding, unless M1 has the paper read.

### D3. Ko, A. J., Abraham, R., Beckwith, L., Blackwell, A., Burnett, M., Erwig, M., Scaffidi, C., Lawrance, J., Lieberman, H., Myers, B., Rosson, M. B., Rothermel, G., Shaw, M., & Wiedenbeck, S. (2011). The state of the art in end-user software engineering. *ACM Computing Surveys, 43*(3), Article 21, 1–44. https://doi.org/10.1145/1922649.1922658

- Register id: CR010 (stream list only). Verification: V-meta: Crossref (accessed 2026-12-20). Abstract read (Crossref): "Most programs today are written not by professional software developers, but by people with expertise in other domains working towards goals for which they need computational support."
- Use: the end-user tradition. It supports the claim that many artifacts (spreadsheets, documents, designs) are made by non-professionals, which is part of the population argument in 1.3 and 1.4.
- Note: the article number is not in Crossref. I have written "Article 21" from memory, which is **UNVERIFIED**. Use "1–44" only, or check the DOI page.

### D4. Creative software artifacts and the CR review

- The CR review (`literature_review/CR/CR_review.md`, section 2.1) gives the three definition logics: function (CMA), artifact type (Commission: "interactive product design software", "other creative design software", "digital assets"), and workforce (Figma's IPO prospectus, CR030, which uses an IDC study of the "global workforce engaged in software design"). The sources are CR025, CR027, CR030. I did not open these documents. They are V-open in the CR review, per its own labels. Use them with "as quoted in the CR review" wording unless M1 checks them.
- CR030 (Figma final prospectus, 2025) is V-open in the CR sources list only if the CR review marks it that way. My check did not open it.

---

## E. Typologies and digital artifacts

### E1. Kallinikos, J., Aaltonen, A., & Marton, A. (2013). The ambivalent ontology of digital artifacts. *MIS Quarterly, 37*(2), 357–370. https://doi.org/10.25300/MISQ/2013/37.2.02

- Register id: **NEW** (not in the registers). Verification: V-meta: Crossref (accessed 2026-12-20) and OpenAlex abstract (accessed 2026-12-20). Abstract read.
- Quote (abstract, V-meta, no page): "Digital artifacts are embedded in wider and constantly shifting ecosystems such that they become increasingly editable, interactive, reprogrammable, and distributable."
- Use: the core digital artifact definition for E. Chapter 1 can cite it for "what an artifact is" in the sense of a digital thing whose value depends on other artifacts and on context. It also matters for the agent argument: artifacts are editable and distributable, so an agent can produce and change them.
- Caveat: the article's full text was not read. Page numbers are not given.

### E2. Faulkner, P., & Runde, J. (2019). Theorizing the digital object. *MIS Quarterly, 43*(4), 1279–1302. https://doi.org/10.25300/MISQ/2019/13136

- Register id: **NEW**. Verification: V-meta: Crossref (accessed 2026-12-20) and OpenAlex abstract (accessed 2026-12-20). Abstract read.
- Quote (abstract, V-meta, no page): "Prompted by perceived shortcomings of prevailing conceptualizations of digital technology in IS, we propose a theory aimed at capturing both the ontological complexity of digital objects qua objects, and how their identity and use is bound up with various social associations."
- Use: the "digital object" term and its social positioning. Chapter 1 can cite it for the claim that a digital object's identity depends on its social use, which helps define the artifact as a bundle of data and use. Note the abstract also mentions "secondary markets for software," which is relevant to SaaS.
- Caveat: the paper is about digital objects in general. It does not define productivity software.

### E3. Yoo, Y., Henfridsson, O., & Lyytinen, K. (2010). The new organizing logic of digital innovation: An agenda for information systems research. *Information Systems Research, 21*(4), 724–735. https://doi.org/10.1287/isre.1100.0322

- Register id: **NEW**. Verification: V-meta: Crossref (accessed 2026-12-20) and OpenAlex abstract (accessed 2026-12-20). Abstract read.
- Quote (abstract, V-meta, no page): "In this essay, we argue that pervasive digitization gives birth to a new type of product architecture: the layered modular architecture."
- Use: the layered view (devices, networks, services, contents). Chapter 1 can cite it to say a SaaS product sits in the services and contents layers, which matters for the agent argument (an agent operates on the content layer through services).
- Caveat: a research commentary, not an empirical study.

### E4. Goldfarb, A., & Tucker, C. E. (2019). Digital economics. *Journal of Economic Literature, 57*(1), 3–43. https://doi.org/10.1257/jel.20171452

- Register id: **NEW**. Verification: V-meta: Crossref (accessed 2026-12-20) and OpenAlex abstract (accessed 2026-12-20). Abstract read.
- Quote (abstract, V-meta, no page): "In this review, we emphasize the reduction in five distinct economic costs associated with digital economic activity: search costs, replication costs, transportation costs, tracking costs, and verification costs."
- Use: replication cost falls to near zero, which gives the economic side of the information-good argument for Chapter 1.2 and 2.2 (high fixed cost, near-zero variable cost).

### E5. Shapiro, C., & Varian, H. R. (1999). *Information rules: A strategic guide to the network economy*. Harvard Business School Press.

- Register ids: LENS07 (academic_register, verification: openlibrary, "V-open" by its own row), PR001 (master_register, cite_status: **check_first**, verification: flagged).
- **Conflict.** The academic register says V-open; the master register says check_first and flagged. Under rule 4, do not cite until M1 resolves. The publisher is taken from the register's openlibrary link, not re-checked by me.
- Use if cleared: the information goods definition (high fixed cost, low reproduction cost, versioning) for E. This is the usual reference, but I have not read it.

### E6. Bakos, Y., & Brynjolfsson, E. (1999). Bundling information goods: Pricing, profits, and efficiency. *Management Science, 45*(12), 1613–1630. https://doi.org/10.1287/mnsc.45.12.1613

- Register id: PR002 (master_register, cite_status: ok). Volume and pages from the stream list, not re-checked by me. Label: REG.
- Use: bundling of information goods (suite logic: Adobe and Microsoft bundles). Relevant to the typology in 1.3.

### E7. Nambisan, S., Lyytinen, K., Majchrzak, A., & Song, M. (2017). Digital innovation management: Reinventing innovation management research in a digital world. *MIS Quarterly, 41*(1), 223–238. https://doi.org/10.25300/misq/2017/41:1.03

- Register id: BM084 (master_register, cite_status: ok). Verified on Crossref this session (authors, MISQ 41(1) 223–238, 2017). Label: V-meta.
- Use: digital innovation as a field, for the framing of digital artifacts. Optional.

### E8. Systems of record and systems of engagement (Moore, 2011)

- Verification: **UNVERIFIED.** No primary source found. The web search only showed commentary that attributes the distinction to Moore (2011), often calling it "A Sea Change in Enterprise IT". No link to Altimeter Group was confirmed.
- Register: SP032 (master_register, cite_status: ok) is a 2026 grey piece, "From 'System of Record' to 'System of Intelligence'", which contains the typology. Its full author list is truncated in the register. Label: REG (not the Moore source).
- Use: only as "a distinction used in the industry" until M1 finds the Moore original. Do not cite Moore 2011 by name yet.

### E9. Collaboration software categories

- See C2 and C3 (Gartner CR032, IDC CR033). Both are snippet-level.

### E10. Warning: the Wikipedia "Digital artifact" page is a different sense

- Verification: V-open: https://en.wikipedia.org/wiki/Digital_artifact (accessed 2026-12-20).
- Its lead defines a digital artifact as "any undesired or unintended alteration in data introduced in a digital process". This is an error or distortion in data, not the Kallinikos sense. **Do not use it.** Flag this if anyone searches for a definition online.

---

## F. Methods for defining a population and a boundary

### F1. Eisenhardt, K. M. (1989). Building theories from case study research. *Academy of Management Review, 14*(4), 532–[end page UNVERIFIED]. https://doi.org/10.5465/amr.1989.4308385

- Register id: MTH01 (academic_register). cite_status: blank in academic_register. No master row.
- Verification: V-meta: Crossref (accessed 2026-12-20). Crossref confirms: Eisenhardt, K. M. (1989), Academy of Management Review, 14(4), start page 532. **End page not returned.** Put UNVERIFIED for the end page or check the journal.
- Use: the case population and case selection point. **Abstract and text not read by me.** Do not attribute a specific finding.

### F2. Yin, R. K. (2018). *Case study research and applications: Design and methods* (6th ed.). SAGE.

- Register id: MTH02 (academic_register). Verification: openlibrary link per register, not re-checked by me. Label: REG (metadata). Use only for the general case design point. Confirm the publisher before citing.

### F3. Gerring (case selection)

- Not in any register. Not searched in this session. **Gap.** Not verified.

### F4. Garousi, Felderer and Mäntylä (2019), guidelines for grey literature reviews

- Register id: MTH05 (academic_register). Verification: V-meta per register. Not re-checked. Use for the grey-literature inclusion rule if the thesis needs it. Not a Chapter 1 definition source.

---

## G. Gaps and items not to cite yet

1. **Cusumano (2004) book (BM088):** check_first. OpenAlex record only. Do not cite yet.
2. **Shapiro and Varian (1999) (LENS07 vs PR001):** conflicting cite_status. Hold until M1 decides.
3. **Parolini (2021) (BM092):** check_first, not_found. Do not cite. Chapter 2 needs it; flag to M2.
4. **Moore (2011):** not found as a primary source. UNVERIFIED.
5. **Eisenhardt (1989) end page:** missing. UNVERIFIED.
6. **Ko et al. (2011) article number:** "Article 21" is from memory. UNVERIFIED.
7. **Gartner, IDC, Forrester definitions:** not read. Gartner (403), Forrester (404), IDC (301, not followed). Only snippets exist.
8. **Gerring:** not searched.
9. **Frich et al. (2019), Cox et al. (2025), Shneiderman (2007 full text):** Frich read as metadata only; Cox 2025 (CR006, arXiv) not verified in this session.
10. **Wikipedia:** usage only; no citation as an authority. The "Digital artifact" page uses a different sense.
11. **Figma 10-K and IPO prospectus (CR030, CR031) and CMA and Commission documents (CR025, CR027):** cited by the CR review. Not opened by me; M1 should not use them for Ch1 claims without checking.

---

## Usable definitions

Verbatim definitions I read (source, page or abstract, and label).

1. **NIST SaaS definition.** Mell, P., & Grance, T. (2011), NIST SP 800-145, printed page 2. V-open: https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf (accessed 2026-12-20).
   > "The capability provided to the consumer is to use the provider’s applications running on a cloud infrastructure. The applications are accessible from various client devices through either a thin client interface, such as a web browser (e.g., web-based email), or a program interface. The consumer does not manage or control the underlying cloud infrastructure including network, servers, operating systems, storage, or even individual application capabilities, with the possible exception of limited user-specific application configuration settings."
   (Footnote 2 removed from the quote.)

2. **NIST cloud computing definition.** Mell & Grance (2011), NIST SP 800-145, printed page 2. V-open (same URL).
   > "Cloud computing is a model for enabling ubiquitous, convenient, on-demand network access to a shared pool of configurable computing resources (e.g., networks, servers, storage, applications, and services) that can be rapidly provisioned and released with minimal management effort or service provider interaction."

3. **Digital artifacts.** Kallinikos, Aaltonen & Marton (2013), MISQ 37(2), 357–370. Abstract only (V-meta: Crossref and OpenAlex, accessed 2026-12-20). No page.
   > "Digital artifacts are embedded in wider and constantly shifting ecosystems such that they become increasingly editable, interactive, reprogrammable, and distributable."

4. **Digital objects.** Faulkner & Runde (2019), MISQ 43(4), 1279–1302. Abstract only (V-meta, accessed 2026-12-20). No page.
   > "Prompted by perceived shortcomings of prevailing conceptualizations of digital technology in IS, we propose a theory aimed at capturing both the ontological complexity of digital objects qua objects, and how their identity and use is bound up with various social associations."

5. **Digital economics and replication cost.** Goldfarb & Tucker (2019), JEL 57(1), 3–43. Abstract only (V-meta, accessed 2026-12-20). No page.
   > "In this review, we emphasize the reduction in five distinct economic costs associated with digital economic activity: search costs, replication costs, transportation costs, tracking costs, and verification costs."

6. **End-user programming.** Ko et al. (2011), ACM Computing Surveys 43(3), 1–44. Abstract only (V-meta, accessed 2026-12-20). No page.
   > "Most programs today are written not by professional software developers, but by people with expertise in other domains working towards goals for which they need computational support."

7. **Creativity support tools.** Shneiderman (2007), CACM 50(12), 20–32. Abstract only (V-meta, accessed 2026-12-20). No page.
   > "How can designers of programming interfaces, interactive tools, and rich social environments enable more people to be more creative more often?"

8. **Substitution services (SaaS as use without ownership).** Cusumano, Kahl & Suarez (2015), SMJ 36(4), 559–575. Abstract only (V-meta, accessed 2026-12-20). No page.
   > "substitution services, which enable customers to pay for the use of a product without buying the product itself"

Not usable: the Wikipedia "Digital artifact" lead (different meaning), and the Gartner, Forrester and IDC definitions (not read).
