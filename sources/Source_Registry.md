# Source Registry

Central registry of all source materials for the case study, with quality tier classification.

> **Note**: This file is auto-maintained by `/add-sources`. You do not need to edit it manually.
>
> If you previously used `Source_Links.md`, that file is kept for reference. This registry replaces it.

---

## Source Summary

| Tier | Count | Description |
|------|-------|-------------|
| T1 — Primary | 6 | Full-text source in `sources/` folder |
| T2 — Partial | 10 | Partial text, search-derived, or paywalled |
| T3 — Referenced | 6 | Cited but not in repo; unverified |
| **Total** | **22** | |

> **Read before using any source (2026-12-13):**
> - The T1 files are Maersk press releases. Three were captured in the built-in browser and **copied into the files by Claude**; the Q1 release (#12) was captured by Perplexity. Treat them as VERBATIM text but spot-check any passage you quote against the URL.
> - The four T2 files are **paraphrased notes**, not article text. Nothing in them may be quoted. Third-party articles were deliberately not copied in full because this repository will be made public at submission. To quote one, save it yourself (browser Print → Save as PDF into the same subfolder) and it can be re-registered as T1.
> - T3 items are sources identified as needed but not yet obtained.

### Tier Definitions

- **Tier 1 (T1)**: Full-text primary source physically present in the `sources/` folder. Can be read and quoted directly. Examples: full transcript, downloaded PDF, complete article text.
- **Tier 2 (T2)**: Partial text available — extracted quotes, search snippets, or paywalled content where only key passages were captured. Source exists but cannot be fully verified.
- **Tier 3 (T3)**: Referenced only — cited in the case but the full source is not in the repository. May be from AI general knowledge, web search results, or sources that could not be downloaded. Requires verification before publication.

### Independence Classification

Tier measures **access** (do we have the full text?). Independence measures **interest** (who made this, and what do they gain?). A full-text transcript of a vendor-sponsored podcast is T1 *and* compromised — both facts must be recorded.

- **INDEPENDENT** — No commercial, employment, or personal interest in how the subject is portrayed. Example: a staff reporter at a general-interest outlet.
- **INTERESTED** — Producer has a stake: a consultancy summarizing its own report, a vendor whose product appears, a law firm selling related counsel, a podcast episode with a sponsor in the same industry, an interviewer with a long professional relationship to the subject.
- **COMPANY** — Produced or controlled by the case subject: press releases, filings, blog posts, official bios, company-supplied roadmaps.
- **UNKNOWN** — Could not establish. Treat as INTERESTED until resolved.

Record the *specific* interest, not just the label: "INTERESTED — episode sponsored by Outshift by Cisco (AI vendor)" or "INTERESTED — McKinsey partner summarizing McKinsey's own report; 18-year colleague of the protagonist."

Note: a company-produced source can be excellent evidence *of what the company says*. The classification is not a quality judgment — it is a caution about which claims the source can settle on its own.

### Processing Status

Record how the text reached its current form. This governs whether it can support verbatim quotation:

- **VERBATIM** — Official transcript, published article text, or filing. Quotable directly.
- **EDITED** — The source states it was edited (e.g., "edited for clarity and length"). **Cannot support verbatim quotation** — use indirect speech, or quote with an explicit note that the source is an edited transcript.
- **ASR** — Machine speech-to-text with no human correction and no audio available for adjudication. Expect corrupted names and terms. Quote only with the bracket convention, and never claim verbatim accuracy.
- **EXTRACTED** — Text pulled from a PDF (layout artifacts possible, content faithful). Quotable with care.

A source that is EDITED or ASR may still be T1 for access purposes, but the case must not assert that its quotations are verbatim.

---

## Primary Interviews & Transcripts

| # | Source | Tier | Date | Speakers | Independence | Local File | Key Content |
|---|--------|------|------|----------|--------------|------------|-------------|
| 8 | Maersk Q4 2025 earnings call (results for FY2025) | T3 | 2026-02-05 | Vincent Clerc (CEO), Patrick Jany (CFO), analysts | COMPANY (call); transcript publisher third-party | — not held. Maersk's investor site posts a webcast but no transcript was found; third-party transcripts exist (e.g., roic.ai, GuruFocus, MarketScreener), likely paywalled and possibly machine-transcribed | Verbatim source for Clerc's admission that L&S fell short of its 6% EBIT target (reported by Loadstar, #6). Needed for any direct quote |
| 9 | Maersk Q3 2026 earnings call | T3 | 2026-11-05 | Vincent Clerc (CEO), CFO, analysts | COMPANY (call); transcript publisher third-party | — not held | Most recent Clerc statements on strategy, capital allocation, and 2027 outlook |
| 15 | Maersk executive profile: "Vincent Clerc" | T1 | undated (accessed 2026-12-14) | Corporate web page — VERBATIM (Claude-copied capture) | COMPANY | `other/maersk-clerc-leadership-profile-accessed-2026-12-14.md` | With Maersk since 1998; CEO from January 2023; CEO Ocean & Logistics 2019–2022 leading the transformation to become "the integrator of container logistics"; Chief Commercial Officer 2015–2019; leadership roles in the USA and Denmark |
| 20 | Maersk CEO biography PDF: "BIO — Vincent Clerc" | T1 | undated (added 2026-12-15) | Company PDF — original PDF plus machine-extracted text | COMPANY — Clerc's first-person bio | `other/maersk-vincent-clerc-bio.pdf`; text in `other/maersk-vincent-clerc-bio-text-2026-12-15.md` | Born 1972; Swiss; joined Maersk 1997; full career summary (Finance Business Partnering 1997–2004; trade roles in New Jersey, Copenhagen, Beijing; Chief Trade and Marketing Officer 2012–15; CCO Maersk Line 2015–17; EVP 2017; CEO Ocean & Logistics 2019; CEO 2023); MBA Columbia/LBS 2009; strategic vision "to become the Global Integrator". Conflicts with #15 on join year and CCO dates — #20 used per author |

---

## Financial Sources

| # | Source | Tier | Date | Type | Independence | Local File | Key Data |
|---|--------|------|------|------|--------------|------------|----------|
| 1 | Maersk press release: "Maersk delivered a strong 2025 with progress across the business" | T1 | 2026-02-05 | Results press release — VERBATIM (Claude-copied capture) | COMPANY — Maersk's own release | `financial/maersk-fy2025-results-release-2026-02-05.md` | FY2025 revenue $54.0bn, EBITDA $9.5bn, EBIT $3.5bn; Q4 Ocean EBIT −$153m; L&S "not yet at full potential"; ~1,000 of ~6,000 corporate roles cut ($180m); L&S regrouped into Landside/Forwarding/Solutions; 2026 guidance EBIT −1.5 to 1.0bn; Clerc statement |
| 2 | Maersk press release: "Maersk delivers strong Q2 and raises full year guidance" | T1 | 2026-08-13 | Results press release — VERBATIM (Claude-copied capture) | COMPANY — Maersk's own release | `financial/maersk-q2-2026-results-release-2026-08-13.md` | Q2 revenue $15.8bn (+20%), EBIT $1.6bn; Strait of Hormuz disruption; Q1 Ocean EBIT −$192m; L&S margin 5.1%; Suape ($350m) and Lien Chieu (>$1.7bn) investments; Clerc: "new era of heightened volatility", must keep investing in infrastructure and scale |
| 3 | Maersk press release: "Maersk converts market opportunities into significantly higher earnings and raises full-year guidance" | T1 | 2026-11-05 | Results press release — VERBATIM (Claude-copied capture) | COMPANY — Maersk's own release | `financial/maersk-q3-2026-results-release-2026-11-05.md` | Q3 revenue $18.1bn (+27%), EBIT $3.3bn; 2026 EBIT guidance raised to $8.0–8.5bn; full guidance trail Feb→Nov; L&S revenue +13%, margin 5.8%; 26 dual-fuel vessels ordered; Clerc cites AI-infrastructure cargo demand |
| 10 | Maersk Annual Report 2025 (PDF) | T3 | 2026-02-05 | Annual report | COMPANY | — not held. investor.maersk.com (shell access to that host is blocked in this workspace; download it in your browser and drop it into `financial/`) | Strategy, business model, segment targets, technology/digital disclosures, risk management |
| 11 | Maersk Interim Report Q3 2026 (PDF) | T3 | 2026-11-05 | Interim report | COMPANY | — not held; same route as #10 | Segment detail behind #3, L&S subsegment figures |
| 12 | Maersk press release: "Maersk delivered volume growth across all businesses in Q1" | T1 | 2026-05-07 | Results press release — VERBATIM (captured by Perplexity, added by author) | COMPANY — Maersk's own release | `financial/maersk-q1-2026-results-release-2026-05-07.md` | Q1 EBIT $340m, EBITDA $1.8bn; Ocean volume +9.3%, EBIT −$192m; L&S revenue +8.7%; 8 vessels ordered; World Gateway II; guidance maintained. 7 passages spot-checked against live page 2026-12-13, all matched. Maersk's own page mislabels some segment comparisons (e.g., Ocean 'down from USD 743m in the previous quarter. Was USD -153 in Q4 2025'): the previous quarter was Q4 2025 at –$153m, so $743m is probably Q1 2025 (year-on-year); unconfirmed, not used |

---

## News Coverage

| # | Source | Tier | Date | Publication | Author | Independence | Key Content |
|---|--------|------|------|-------------|--------|--------------|-------------|
| 6 | "Maersk overhauls logistics and forwarding after profit slump" — notes in `news/loadstar-maersk-overhauls-logistics-notes-2026-02-05.md` | T2 | 2026-02-05 | The Loadstar | Gavin van Marle | INDEPENDENT — trade-press staff reporter | Reporter's judgment that the "integrator of logistics" concept has given way to a more pragmatic approach; reports Clerc acknowledging L&S fell short of 6% EBIT target. Paraphrased notes only |
| 7 | "Commercial risk to Maersk from its integrator strategy is 'too high'" — notes in `news/loadstar-bernstein-integrator-risk-notes-2024-03-08.md` | T2 | 2024-03-08 | The Loadstar | Alexander Whiteman | INDEPENDENT reporter relaying INTERESTED sell-side analyst (Bernstein) | Bernstein: strategy "looks flawed"; $8bn+ of M&A since 2020; targets of 10% organic growth / 6% EBIT margin missed. Paywalled — only opening seen; target figures from search snippet only |
| 13 | "Maersk faces 'crunch year' for integrator strategy" | T3 | unknown (likely early 2023; URL https://lloydslist.maritimeintelligence.informa.com/LL1143854/Maersk-faces-crunch-year-for-integrator-strategy) | Lloyd's List | unknown | INDEPENDENT — trade press | Frames the downturn and 2M exit as a stress test of the 2016 strategy. Paywalled; not read |
| 14 | "Maersk Predicts Difficult Times for Industry After a Strong Performance" | T3 | 2026-02-05 | The Maritime Executive | staff | INDEPENDENT | Feb 2026 outlook coverage. **Warning:** its search snippet gives the 2026 worst/best-case as a $1.5bn loss to $1.5bn profit, but Maersk's own release (#1) gives EBIT guidance of −1.5 to +1.0bn. Do not use its figures without checking |

---

## Industry & Analyst Reports

| # | Source | Tier | Date | Publisher | Independence | Local File | Key Data |
|---|--------|------|------|-----------|--------------|------------|----------|
| 4 | "Digital transformation reshapes Maersk from shipping giant to global logistics integrator" (interview with CFO Patrick Jany) | T2 | 2025-05-20 | Deloitte Denmark | INTERESTED — consultancy thought-leadership content built around a Maersk executive; Deloitte promotes its CFO programme alongside | `reports/deloitte-jany-digital-transformation-notes-2025-05-20.md` (paraphrased notes) | Three-phase digital transformation (platform rebuild done; deployment ongoing; scaling integrated experiences begun); "happy flow" process lesson; GenAI customer-service tool; AI cash forecasting; 13 logistics offerings; many small AI wins over one big bet |
| 5 | "Maersk's Integrated Logistics Strategy Is Gaining Traction" | T2 | 2026-04-29 | Logistics Viewpoints (ARC Advisory Group) | INDEPENDENT of Maersk; ARC sells supply-chain technology research, which may colour the coordination-technology framing | `reports/logistics-viewpoints-integrated-strategy-notes-2026-04-29.md` (paraphrased notes) | Structure now credible; hard part is making ocean, terminals, inland, warehousing, air, customs act as one system; disruption is the real test; goal is revenue quality and switching costs |
| 16 | Alphaliner fleet ranking 10 Nov 2026, via trans.info — notes in `industry/alphaliner-ranking-via-transinfo-notes-2026-11.md` | T2 | 2026-11 | trans.info (Alphaliner data) | staff | INDEPENDENT | Carrier capacity and shares (MSC 21.5%, Maersk 13.5%, CMA CGM 12.9%, COSCO 10.7%, Hapag-Lloyd 6.9%); top-10 85%; orderbook 15.12m TEU (~44% of fleet); Drewry fleet-growth forecasts 2027–29 |
| 17 | UNCTAD press release on Review of Maritime Transport 2026 — notes in `industry/unctad-rmt-2026-press-release-notes-2026-11-26.md` | T2 | 2026-11-26 | UNCTAD | — | INDEPENDENT — UN body | Seaborne trade 12.3bn tons in 2025 (+1.9%); zero growth 2026; containerized trade +3.3% 2026; Hormuz traffic down ~95% by early March; spot rates more than doubled Jan–Aug 2026 |
| 18 | Armstrong & Associates Top 25 Freight Forwarders 2026, via SupplyChain247 — notes in `industry/armstrong-forwarder-ranking-search-notes-2026.md` | T2 (notes; figures confirmed on page 2026-12-14) | 2026 | SupplyChain247 / Logistics Management | — | INDEPENDENT | K+N and DSV tied first; 2025 revenue DSV $37.4bn, DHL $35.5bn, K+N $33.8bn; DSV's acquisitions (UTi, Panalpina, Agility GIL, DB Schenker). Seven figures and claims confirmed on the SupplyChain247 page on 2026-12-14 |
| 19 | Alphaliner on MSC passing 20% share and Maersk's fleet cap, via The Loadstar — notes in `industry/alphaliner-maersk-share-via-loadstar-search-notes-2026.md` | T2 (search snippet only) | 2026-06-10 | The Loadstar | Gavin van Marle | INDEPENDENT | Maersk share 13.7%, lowest in ~20 years; deliberate fleet cap ~4.1–4.3m TEU from early 2024. Conflicts with #16 fleet size; unverified |
| 21 | World Shipping Council, "Glossary of shipping terms" — notes in `industry/world-shipping-council-glossary-notes-2026-12-15.md` | T2 | undated (accessed 2026-12-15) | World Shipping Council | — | INDUSTRY ASSOCIATION (carriers, incl. Maersk) — used for definitions only | TEU, FEU, freight rates |
| 22 | Shapiro, "Essential Logistics Terms Explained" — notes in `industry/shapiro-logistics-glossary-notes-2026-12-15.md` | T2 | undated (accessed 2026-12-15) | Shapiro | — | COMMERCIAL (customs broker/forwarder) — used for definitions only | BAF, LCL, TEU |

---

## Other Sources

| # | Source | Tier | Date | Type | Independence | URL/File | Key Content |
|---|--------|------|------|------|--------------|----------|-------------|

---

## Source Credibility Notes

| Source Type | Typical Credibility | Typical Tier | Notes |
|-------------|-------------------|--------------|-------|
| SEC Filings | Highest | T1 | Legally required accuracy |
| Direct Interviews | High | T1 | First-hand accounts, verify transcript accuracy |
| Earnings Calls | High | T1-T2 | Official statements; T1 if full transcript available |
| Major Publications | Medium-High | T1-T2 | T1 if full text downloaded; T2 if paywalled |
| Company Blog/PR | Medium | T1-T2 | Self-reported; useful for quotes and dates |
| Industry Reports | Medium-High | T1-T2 | T1 if full report; T2 if excerpts only |
| Social Media | Low | T3 | Verify independently before citing |
| AI-generated claims | Unverified | T3 | Must be sourced before publication |
| Sponsored podcasts/webinars | Medium | T1-T2 | Check for a sponsor read; classify INTERESTED and name the sponsor |
| Consultancy interviews/reports | Medium-High | T1-T2 | INTERESTED when the firm summarizes its own research or sells related services |
| Vendor technical content | Medium | T2-T3 | INTERESTED by construction; useful for product facts, not for market claims |

---

*Updated by `/add-sources`. Last updated: 2026-12-13 (Session 1 — initial source gathering by Claude).*
