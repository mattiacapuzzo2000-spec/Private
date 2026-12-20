# Plan: Chapters 1 and 2 (Part I)

Started 20 Dec 2026. Budget: within the 5-hour window, at most about 35% of the weekly budget.

## Organization
- CEO (Opus, main session): plan, chapter outlines, briefs, final integration, Word files, commit.
- Managers (Sonnet): M1 Chapter 1, M2 Chapter 2, M3 citation and style QA. They review and correct the workers' files, then draft.
- Workers (Haiku): data gathering and checks, one file each in `work/`.
- Subagents cannot launch their own subagents, so the CEO launches the workers and assigns each one to a manager; the managers supervise through the files (review notes in `reviews/`).

| Agent | Model | Reports to | Task | Output |
|---|---|---|---|---|
| H1 | Haiku | M1 | Literature for Ch1 (SaaS, software business, productivity and creation software, typologies) | `work/H1_ch1_sources.md` |
| H2 | Haiku | M1 | Boundary test, products 1-10 | `work/H2_boundary_A.md` |
| H3 | Haiku | M1 | Boundary test, products 11-20 | `work/H3_boundary_B.md` |
| H4 | Haiku | M2 | Figma in 2022 | `work/H4_figma_2022.md` |
| H5 | Haiku | M2 | Canva in 2022 | `work/H5_canva_2022.md` |
| H6 | Haiku | M2 | Adobe Express in 2022 | `work/H6_adobe_express_2022.md` |
| H7 | Haiku | M2 | Grammarly in 2022 | `work/H7_grammarly_2022.md` |
| H8 | Haiku | M2 | Literature for Ch2 (entrepreneurial formula, business model concept, freemium, SaaS economics) | `work/H8_ch2_sources.md` |
| M1 | Sonnet | CEO | Review H1-H3, draft Ch1 | `reviews/M1_review.md`, `drafts/ch1.md` |
| M2 | Sonnet | CEO | Review H4-H8, draft Ch2 | `reviews/M2_review.md`, `drafts/ch2.md` |
| H9, H10 | Haiku | M3 | Audit every citation and number in Ch1 / Ch2 | `work/H9_audit_ch1.md`, `work/H10_audit_ch2.md` |
| M3 | Sonnet | CEO | Apply audits, style pass with the humanize checker, consistency with the setup document and Ch3 | `reviews/M3_qa.md`, final drafts |

## Chapter 1. Defining productivity SaaS (target 3,500-4,000 words)
1.1 Why the thesis needs its own definition. "Productivity SaaS" is an industry label with no settled meaning in the literature; the thesis needs a population that can be defended.
1.2 SaaS. The NIST definition (Mell & Grance, 2011); from products to services in software (Cusumano, 2008, 2010); what the SaaS delivery model means for the business model (subscription, continuous updates, one code base, near-zero marginal cost) and why it matters for agents (cloud products have APIs and accounts an agent can use).
1.3 Productivity software and its parts. Where the term comes from (personal productivity and office software), how vendors and analysts group the market, and why the label mixes different jobs: creating artifacts, coordinating work, communicating, storing files, keeping records. A short typology table.
1.4 The definition. Creation-oriented productivity SaaS, the 5 inclusion criteria (horizontal SaaS; T1 self-description with a creation verb; T2 portability of the artifact; incumbent with a 2022 business model; minimum public evidence), and why the artifact is the key: it is what an agent can now produce. What is excluded and why.
1.5 The boundary test. Protocol (external list from Capterra categories, date, rules), results table for about 20 products, the borderline cases (Notion, Miro, Wix and similar) and what they teach.
1.6 Where the 4 cases sit. Figma, Canva, Adobe Express and Grammarly pass every test; Gamma fails the incumbent test and is used as benchmark. (Selection logic itself goes to Chapter 4; here 1 paragraph.)

## Chapter 2. The cases before AI (target 5,500-6,500 words)
2.1 The lens: the entrepreneurial formula (Normann, 1977; Coda, 1984/2012; Parolini, 2021): who, what, how, plus economics and the fit between them; how it relates to the business model literature (Zott et al., 2011; Teece, 2010; Foss & Saebi, 2017) and the rule used later (1 component = product change, linked changes in 2 or more = business model change). Keep it short; Chapter 3.4 does the debate.
2.2 The common logic of creation SaaS in 2022: freemium and product-led growth, seat-based subscriptions, information-good cost structure (high fixed development cost, almost no variable cost), templates and communities, high gross margins.
2.3 Figma in 2022 (history to 2022, who, what, how, economics, table).
2.4 Canva in 2022 (same structure).
2.5 Adobe Express in 2022 (same structure; embedded unit inside Adobe).
2.6 Grammarly in 2022 (same structure).
2.7 Comparison: one cross-case table of the 4 formulas at t0, what they share, where they differ, and which parts of the formula AI would hit (sets up Part II). End on a specific line.

## Status
- [x] Phase 1 workers H1-H8 (done 20 Dec; H2 and H3 superseded by protocol v2: H2b, H3b)
- [x] Boundary test v2 (H2b, H3b): 26 products
- [x] Phase 2 managers M1, M2
- [x] Phase 3 audits H9 (118 claims), H10 (173 claims) and QA M3
- [x] CEO integration, Word files (`word/`), notes for Mattia (`note_per_mattia.md`), commit (20 Dec 2026)
