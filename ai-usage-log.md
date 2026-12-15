# AI Usage Log

Running record of AI tool use for this case study: what was asked, what the AI did, where its output helped, and where it had to be corrected or verified. One entry per session, updated during the session, with a closing summary at the end.

**Author:** Anthony Monaro
**Course:** ITEC-617, Kogod School of Business, American University
**AI tool:** Claude (claude.ai chat with Cowork capabilities, model Claude Opus 5.5), working on a cloud copy of this GitHub repository and pushing changes back to GitHub
**Repository:** github.com/amonaro1/maersk-dt-case-study

---

## Session 1 — Sunday, December 13, 2026, 9:05 PM ET

### Where we left off last session

This is the first session; the repository had just been created from the starter-kit template, and no case work had been done.

### Plan for today

- Connect Claude to the repository and orient it to the kit (README, CLAUDE.md, AGENTS.md).
- Run case setup (`setup-case`): confirm the company, topic, protagonist, course details, and document lengths, and write `case-config.yaml`.
- If the protagonist or decision moment is not yet clear, check first whether the topic will make a good case (`scout-case`).
- Start this log and keep it current.

### Actions taken

| Time (ET) | Action | Key prompt | Result |
|-----------|--------|------------|--------|
| 8:55 PM | Asked how to start a Cowork task | "how to start a cowork task?" | Claude explained that Cowork is now part of Claude and tasks start by describing them in chat. |
| 9:03 PM | Listed my GitHub repositories and attached the case repo | "check again for a repo?" / "yes I do" | Claude found four repos, identified `maersk-dt-case-study` as the newly created one (pushed minutes earlier), cloned it, and confirmed push access. |
| 9:03 PM | Oriented Claude to the project | "Please read README.md and CLAUDE.md so you understand the project structure and your role. Then help me get started." | Claude read README.md, CLAUDE.md, AGENTS.md, `case-config.yaml`, `PROJECT_CONTEXT.md` and the folder layout; confirmed the project is unconfigured with no sources or drafts; summarized deliverables and workflow; began setup with Question 1. |
| 9:05 PM | Started this log | Standard session-start logging prompt from QUICKSTART-CLAUDE-COWORK.md | `ai-usage-log.md` did not exist yet; Claude created it with this entry. |
| 9:14 PM | Ran case setup | "Please run setup-case" | Claude asked the seven setup questions one at a time. |
| 9:16 PM | Chose the topic | "about their current transformation" | Claude ran a web search on Maersk's current strategy before proposing wording (2016 strategy under Skou; Feb 2026 results: Logistics & Services regrouped into Landside, Forwarding, Solutions; USD 180m overhead cut; 2026 EBIT guidance of -$1.5bn to +$1.5bn; ~1,000 corporate roles cut). I accepted its one-sentence topic. |
| 9:17 PM | Chose protagonist and course | "The CEO"; "Fall 2026" | Vincent Clerc, CEO. ITEC-617, Kogod School of Business, American University, Fall 2026. |
| 9:18 PM | Set session length and document lengths | "2 1/2 hours"; "Use the word counts in my assignment: Main Case 1,500 to 3,000 words, Technical Supplement 500 to 1,500, Additional Sources 3,000 to 5,000." | 150-minute session. Claude set targets at range midpoints (2,250 / 1,000 / 4,000) and kept the ranges in the config. |
| 9:19 PM | Wrote setup files | — | Claude wrote `case-config.yaml` and `PROJECT_CONTEXT.md`, and dated `verification-debt.yaml`. Pushed to GitHub. |
| 9:20 PM | Checked the required-documents setting | "Please set documents.required in case-config.yaml to additional_sources, main_case and supplement only." | Claude re-read the pushed file and confirmed the list already had exactly those three documents; no change was needed. |
| 9:21 PM | Started source gathering | "Start gathering those sources" | Claude ran web searches (Maersk 2026 results, Clerc interviews, Maersk AI/digital, earnings-call transcripts, integrator-strategy critics), then captured pages in the built-in browser on my computer, because the cloud workspace's shell is blocked from investor.maersk.com. |
| 9:25–9:45 PM | Saved and registered 7 source files; listed 7 more as needed | — | 3 Maersk results press releases saved as verbatim text (T1); 4 third-party articles saved as paraphrased notes only (T2); 7 sources identified but not yet obtained (T3). `sources/Source_Registry.md` filled in with tier, independence and processing status for all 14. |
| 9:46 PM | Checked the saved files | — | Script confirmed all 14 registry rows are numbered uniquely, tier counts match (3/4/7), and every registered file exists with a provenance header. Claude then checked 13 passages from two of the T1 releases against the live maersk.com pages: all 13 matched exactly, and a deliberately altered control sentence was correctly reported as not found. The Q2 2026 release was not checked this way. |
| 10:08 PM | Asked Claude to write the full package from the existing sources | "start over, but don't get the sources, use the sources that perplexity over wrote over your files. It's in the same sources folder. Now write the Case Study as per the requirements - Main Case 1,500 to 3,000 words, Technical Supplement 500 to 1,500, Additional Sources 3,000 to 5,000" | Claude pulled the repo from GitHub. Only one Perplexity file had been pushed: the Q1 2026 Maersk release (it was added, not overwriting anything). Claude spot-checked 7 passages of it against the live Maersk page (all matched; an altered control sentence was correctly not found) and registered it as T1 (#12). |
| 10:10–10:40 PM | Drafted all three documents in one pass | (same prompt) | `case-study/Maersk_Additional_Sources.md` (~4,300 words), `Maersk_Case.md` (~2,190), `Maersk_Supplement.md` (~1,030), all within the assignment ranges. The kit's workflow calls for one section at a time with author review between sections; at my request Claude wrote all three at once, so I have not yet reviewed any section. |
| 10:41 PM | Checked quotations and figures | — | A script extracted 66 quoted spans from the three documents and searched the four T1 Maersk releases: 52 matched exactly; the other 14 were article titles, single-word mentions, or phrases from notes-only sources. Claude removed quotation marks from the 5 phrases taken from notes-only sources (third-party wording cannot be quoted). A second script confirmed every figure in the Main Case and Supplement also appears in the Additional Sources. Author and verifier were the same session, so these checks are a draft check only. |
| 10:45 PM | Logged verification debt | — | 7 items in `verification-debt.yaml` (VD-001 to VD-007): 2016 strategy start, Clerc's start date, Bernstein targets, CFO succession, Gemini partner, general-knowledge definitions in the Supplement, and Clerc's call remarks known only via The Loadstar. |

### Where AI output was helpful

- Quickly located the right repository among four by its push timestamp, and summarized a large kit (README, AGENTS.md, quickstarts) into the deliverables and next step.
- Found the most recent results (Q3 2026, released Nov 5, 2026) rather than stopping at the February outlook, which changed the picture of the case (see corrections below).
- Found both sides of the strategy debate: a named critic (Bernstein, via The Loadstar) and an independent favourable view (Logistics Viewpoints), plus a CFO interview on the digital transformation itself (Deloitte).
- Grounded the topic in current facts (a search of Maersk's February 2026 results) rather than proposing it from memory, which surfaced the downturn-versus-transformation tension the case can be built on.

### Corrections and verification notes

- **Assumption confirmed:** Claude had inferred the company from the repository name only; I confirmed A.P. Møller – Mærsk A/S during setup.
- **Kit inconsistency resolved:** README.md lists the Teaching Note as optional, but the default config listed it as required. The assignment word counts I supplied cover three documents, so the Teaching Note was removed from the required list (it can still be written on request).
- **Corrected AI default:** Claude recommended the kit's default lengths (2,500 / 1,500 / 2,000 words). I overrode them with the assignment's ranges; note that the kit's default Additional Sources target (2,000) was below the assignment's 3,000-word minimum.
- **Ambiguous answer caught:** I answered "yes" to an either/or semester question; Claude asked again instead of guessing (Fall 2026).
- **Stale template file:** `PROJECT_CONTEXT.md` described the template's own development; setup overwrote it with this case's details.
- **AI error caught — wrong guidance figure:** when proposing the topic, Claude told me Maersk's 2026 outlook ranged from a $1.5bn EBIT loss to a $1.5bn profit, citing The Maritime Executive. Maersk's own 5 Feb 2026 release gives underlying EBIT guidance of −$1.5bn to **+$1.0bn**. The secondary source was wrong (or misread) and Claude repeated it without checking the primary. Corrected in the registry (source #14 carries a warning).
- **Topic premise overtaken by events:** the topic wording I accepted says "through a 2026 shipping downturn." The sources show the downturn forecast in February did not happen: after Strait of Hormuz disruption and port congestion, Maersk raised 2026 EBIT guidance three times, to $8.0–8.5bn by November. The topic needs revisiting before writing; not changed yet, pending my decision.
- **Typo in a company source:** Maersk's Q2 and Q3 2026 releases list the original May EBIT guidance as "1.5-1.0" (minus sign missing). Recorded in capture notes; the Feb release shows −1.5 to 1.0.
- **Conflicting figure between sources:** The Loadstar gives Q4 2024 Ocean profit as ~$1.4bn; Maersk's release says EBIT was USD 1.6bn in Q4 2024. Unresolved; flagged in the notes file.
- **Unverified snippet kept separate:** Bernstein's 10% growth / 6% margin target figures came from a search snippet; the article itself is paywalled. Marked as unverified in the notes.
- **Decision on third-party text:** Claude saved only paraphrased notes for news and consultancy articles (no verbatim text) because the repository will be made public at submission. Consequence: nothing from those four sources can be quoted until I save the full articles myself.
- **Capture method limitation:** the browser text was copied into the T1 files by Claude rather than downloaded directly, so the files are a transcription. Spot-checks above matched, but quoted passages should still be checked against the URLs.
- **My Perplexity sources:** I believed Perplexity had overwritten Claude's source files; the GitHub history shows it added one file (Q1 2026 release) and changed nothing else. If more Perplexity files exist only on my computer, they were not used.
- **Framing decided by Claude, pending my review:** because 2026 turned into a boom, Claude framed the case around what Clerc should do with the windfall and whether 2026 vindicated or exposed the integrator strategy, instead of "investing through a downturn." `case-config.yaml` topic wording has not been changed.
- **Error found in a company source during drafting:** Maersk's own Q1 page compares segment EBIT inconsistently (Ocean "down from USD 743m in the previous quarter. Was USD -153 in Q4 2025"). Only the Q1 values themselves were used, cross-checked against the Q2 release.
- **Quotes from notes-only sources caught:** the first drafts put five third-party phrases in quotation marks (e.g., "as one system", "integrator of logistics"); the quote-tracing script flagged them and they were changed to paraphrase.
- **Unsourced opening detail removed:** the first draft of the Main Case opened "At around 8:00 a.m. Copenhagen time"; that time came from a Maersk investor page that is not a registered source, so it was cut.
- **Facts used for the topic, now sourced:** the Feb 2026 figures first came from search results. Maersk's 5 Feb 2026 release is now saved and registered (source #1), which is how the guidance error above was caught. The Lloyd's List and Maritime Executive items remain unread (T3).

### Closing summary

*(Written at the start of Session 2, December 14, 2026, because Session 1 ended without a closing entry.)*

**Completed:** connected the GitHub repo; configured the case (Maersk, Vincent Clerc, ITEC-617 Fall 2026, 150-minute session, assignment word ranges, three required documents); gathered and registered 14 sources (4 verbatim Maersk releases, 4 paraphrased third-party notes, 6 still to obtain); drafted all three documents within the assignment's ranges (Additional Sources ~4,300 words, Main Case ~2,190, Technical Supplement ~1,030); ran a draft quote and figure check; logged 7 verification-debt items. Everything is pushed to GitHub.

**Not done / carried over:**
- I have not yet reviewed any of the drafts.
- The case framing (deploying the 2026 windfall) was chosen by Claude; `case-config.yaml` still describes a "2026 shipping downturn."
- Verification so far was done by the same session that wrote the drafts, so it counts only as a draft check.
- Q4 2025 earnings-call transcript and Annual Report 2025 not yet obtained.

**Next:** review the Main Case, settle the framing, obtain the transcript, and run an independent verification pass.

---

## Session 2 — Monday, December 14, 2026, 9:38 AM ET

### Where we left off last session

Claude had drafted all three required documents and logged seven unverified claims, but I had not yet reviewed the drafts or confirmed the windfall framing.

### Plan for today

*(Proposed by Claude from last session's next steps; to be confirmed.)*
- Review the Main Case draft and confirm or change the framing; update the topic in `case-config.yaml` to match.
- Obtain the Q4 2025 earnings-call transcript and the Annual Report 2025, to clear verification-debt items VD-001, VD-002 and VD-007.
- Run an independent verification pass on the three documents (a fresh session, not the one that wrote them).
- Revise the drafts based on my review and the verification findings.

### Actions taken

| Time (ET) | Action | Key prompt | Result |
|-----------|--------|------------|--------|
| 9:38 AM | Started Session 2 and this entry | Standard session-start logging prompt | Claude checked GitHub for overnight changes (none), added the missing Session 1 closing summary, and opened this entry. |
| 9:41 AM | Redrafted the Additional Sources document to the assignment's required contents | "Draft, in this order — 12. Additional Sources (3,000–5,000 words). Include: a bibliography with URLs, dates and descriptions; quotes grouped by theme, with who said them; a table of data points with their sources; a timeline of key events" | Claude restructured the document into five sections: themes summary; quotations grouped into seven themes (strategy, volatility, L&S, investment, cost/organisation, network/customers, technology/AI), each with speaker, role, date and source; 64 numbered data points (D1–D64) with sources; a 20-event timeline; and a bibliography of 12 sources with URL, date, access date and a description of each. ~4,160 words (range 3,000–5,000). |
| 9:55 AM | Checked the redraft | — | Script found 23 block quotations, all 23 matching the Maersk release files word for word, each with a speaker line; a deliberately altered control quote was correctly not matched. The 3 unmatched quoted items were labels and an article title, not quotations. Updated one cross-reference in the Technical Supplement that pointed to the old exhibit numbering. Author and verifier were the same session. |
| 9:47 AM | Redrafted the Main Case to the assignment's required elements | "12. Main Case (1,500–3,000 words). Include: a named executive protagonist and their background; an opening scene built on tension or a decision, not company history; hard numbers and dates; real tradeoffs; several perspectives (the protagonist, leadership's rationale and industry analysts); an open ending" | The protagonist's background was not in any source, so Claude searched the web and captured Maersk's official executive profile of Vincent Clerc in the built-in browser (registered as source #15, T1). New structure: opens on the November 5, 2026 guidance raise and the capital-allocation decision; protagonist section; the strategy; 2026 numbers; leadership's rationale; L&S scorecard; analysts' view (skeptics vs. supporters); a four-option tradeoff table; an open ending. Exhibits on guidance, segment EBIT and L&S. |
| 10:05 AM | Updated the Additional Sources to match | — | Added Clerc's profile quotation, timeline entries (1998, 2015–2019, 2019–2022, Jan 2023), a data point and a bibliography entry for source #15, so every Main Case quotation traces through the evidence file. |
| 10:08 AM | Checked both documents | — | Main Case: all 12 quoted spans matched the source files word for word; ~2,180 words (range 1,500–3,000); every figure in it also appears in the Additional Sources. A deliberately altered control quote was correctly not matched. Author and verifier were the same session. |
| 9:50 AM | Started a section-by-section revision of the Main Case | "4–6 discussion questions. Ask Claude for 2–3 opening options and have it pause after each section so you can give feedback." | Claude drafted three alternative openings (Nov 5 windfall; Feb 5 cuts and confession; Q2 Strait of Hormuz crisis), each using only sourced facts and quotations, and paused for my choice before writing further. Discussion questions to be added at the end. |
| 9:51 AM | Redrafted the Technical Supplement to the assignment's required topics | "12. Technical Supplement (500–1,500 words). Cover the industry economics and market size, the competitive landscape, the relevant technology concepts, and a glossary." | The case sources had no market-size or competitor data, so Claude ran three web searches and captured two pages in the built-in browser: the Alphaliner carrier ranking (via trans.info) and UNCTAD's Review of Maritime Transport 2026 press release. Registered 4 new sources (#16–#19) as notes-only (T2); two of them (#18 forwarder ranking, #19 Maersk fleet cap) come from search snippets only. New Supplement: industry economics and market size; competitive landscape (carrier table, MSC's scale vs. Maersk's capped fleet, freight forwarders); integrator model; technology concepts; 12-term glossary. ~1,170 words (range 500–1,500). |
| 10:20 AM | Updated the Additional Sources and checked | — | Added 14 data points (D65–D78) and 4 bibliography entries so every Supplement figure traces to the evidence file; a script confirmed this (no Supplement figure missing from the Additional Sources) and found no quotations in the Supplement. Additional Sources now ~4,900 words, close to the 5,000 ceiling. Main Case opening choice (A/B/C) still pending. |
| 9:57 AM | Asked for an audit of unsourced claims across all three documents | "are there any claims in all the documents that the information could not be sourced?" | Claude scanned the documents for verification flags, † marks and snippet-only sources, listed every Main Case and Supplement sentence without a citation, and reviewed each by hand. Found: 9 general-knowledge statements in the Supplement (†); 2 claims with no source at all (Skou/2016 strategy start; Jany no longer CFO — the Main Case says "then-Chief Financial Officer" and the Supplement "former CFO"); 4 claims resting only on search snippets; and several of Claude's own interpretive sentences in the Main Case that read as fact. No edits made yet; reported to me for a decision. |
| 4:24 PM | Asked Claude to add four updated kit guides (QUICKSTART-CLAUDE-COWORK, QUICKSTART-COPILOT, QUICKSTART-CLAUDE-CODE, STARTER_PROMPT) and keep the originals in a new Originals folder | "Add the following updated documents to my repository. You can create a new folder called "Originals" and save the originals there." | Before changing anything, Claude compared each uploaded file with the copy already in the repository: all four were byte-for-byte identical (matching checksums and sizes) to the versions from the template's initial commit. No files were changed; Claude asked me whether I had attached the wrong versions. |
| 4:26 PM | Asked whether the uploaded guides matched the repo | "is the content the same for each?" | Claude confirmed each upload was identical to the repo copy, and explained how the four guides differ from each other (one per tool). No files changed. |
| 7:24 PM | Ran all quality checks and asked for flagged items to be highlighted in yellow | "Please run all quality checks on my case study. Check every factual claim against the sources in sources/, flag any quotes or statistics you cannot trace back to a named source, and identify anything that may be AI-generated rather than sourced. - make sure to high light in yellow so I can see them" | Claude froze the documents (word counts and checksums), then checked: 45 quoted spans traced to source files (all 27 block quotations and 15 inline spans matched word for word); 427 figures checked against their cited sources (none contradicted); 8 calculations recomputed (all correct); 16 URLs opened (all load); every uncited sentence reviewed by hand. Found 27 issues (F1–F27), written up in `verification-reports/Quality_Report_2026-12-14.md`, and highlighted 41 passages in yellow across the three documents. A script confirmed that removing the highlight tags restores the checked text exactly. Author and verifier were the same session. |
| 7:37 PM | Asked for the highlighted documents in Word or PDF so I can mark them up | "can you turn these into a word or pdf so I can mark it up too?" | Claude converted the three case documents and the quality report to Word (.docx) in `exports/markup/`, keeping the flagged passages as real Word yellow highlights (Home → Text Highlight Color, so they can be cleared in Word) with the F# finding numbers as superscripts. Rendered every file to check layout: Main Case 6 pages, Supplement 4, Additional Sources 18, Quality Report 7. |
| 9:10 PM | Asked where the F4 phrase came from | "where do I find this? is there a link to the source this came from - the strategy he had spent most of the past seven years building F4" | Claude explained that the phrase is not in any source: it was Claude's inference from Maersk's profile of Clerc (source #15: CEO of Ocean & Logistics 2019–2022, Group CEO from January 2023), with "seven years" calculated and "building" Claude's own word. Claude gave the source link and proposed sourced wording. |
| 9:16 PM (my own work, outside Claude) | Reviewed the Word copies, edited one passage, filled in the Verification Pledge, and pushed from GitHub Desktop | — | In the Word copy of the Main Case I replaced F4 with "what the year proved about his strategy." I added the Word files in a folder "word version for personal review", a copy of the quality report at the repository root, and filled in `VERIFICATION_PLEDGE.md`. |

### Where AI output was helpful

- Reorganised the evidence file to the assignment's four required elements in about 15 minutes, while keeping every source traceable to its file in `sources/`.
- Built a numbered data table (D1–D64) that the Main Case and Supplement figures can be checked against.

### Corrections and verification notes

- **Quotes by theme vs. who said them:** only Maersk's own press releases are held verbatim, so every quotation comes from Clerc's prepared CEO statements or company text. Views of the CFO, Bernstein, The Loadstar and Logistics Viewpoints appear as labelled paraphrases, not quotations. The quote section therefore shows almost entirely the company's voice; obtaining the earnings-call transcripts would add Clerc's unscripted words.
- **Bibliography gaps:** the Lloyd's List article's date and URL were not recorded; investor-site links for the annual report and Q4 2025 call point to the investor home page because exact file URLs were not captured.
- **Verification found a misattribution:** both the Main Case and the Additional Sources said Bernstein estimated Maersk's $8bn+ acquisition spend; on The Loadstar's page that figure is the reporter's statement, not Bernstein's (F8).
- **Verification found a claim contradicted by the sources:** the Supplement said Maersk put its capital into logistics and terminals "instead" of ships, but Maersk ordered 34 vessels in 2026 and has a ~1.80m TEU orderbook (F18).
- **Overstatement caught:** "96% utilisation all year" — sources cover only Q1–Q3 (F10).
- **A weak source was upgraded during verification:** the freight-forwarder figures, previously from search snippets only, were all found on the SupplyChain247 page (F19).
- **Length risk flagged:** the Additional Sources is 5,313 words by raw count (over 5,000) but ~4,490 counting words only; depends on how it is counted.
- **Self-audit found an implied claim Claude had not flagged in the text:** calling Patrick Jany "former CFO" (Supplement) states he has left the role, which no registered source confirms (VD-004). Also, the Main Case says the integrator strategy "was not something Clerc had inherited," which is too strong if the strategy began in 2016 under his predecessor (VD-001, unverified either way).
- **Market size is only partly covered:** no registered source gives a dollar size for container shipping or logistics. The Supplement uses volume (12.3bn tons of seaborne trade) and capacity (implied ~35m TEU global fleet, calculated from MSC's share) instead, and says so.
- **Conflicting competitor data left visible:** Alphaliner via The Loadstar describes a Maersk fleet cap of 4.1–4.3m TEU, but the November ranking shows 4.71m TEU. Both are reported with a note rather than one being chosen.
- **Unsupported comparison removed:** Claude's first Supplement draft said forwarders' revenue was "several times" Maersk's L&S revenue; no source gives L&S revenue in dollars, so the comparison was cut before delivery.
- **AI error caught by Claude before delivery:** the first version of the new opening called Maersk "the world's second-largest container business by many measures," a claim from general knowledge with no registered source. Claude flagged it and removed it before handing over the draft. Similarly, "a decade of transformation" was changed to "years of transformation" because the 2016 start date (VD-001) is still unverified.
- **Verification debt cleared:** VD-002 (Clerc became CEO in January 2023) is now confirmed by Maersk's executive profile [15].
- **Background details left out on purpose:** nationality, birth year and education appear only in search snippets of a bio PDF the browser could not open, and sources disagree on whether he joined in 1997 or 1998. The case uses only what the official profile page states (since 1998).
- **Clerc's quotes are prepared statements:** the document now says so explicitly, so readers do not mistake them for interview answers.

### Closing summary

*(Written at the start of Session 3, December 15, 2026, because Session 2 ended without a closing entry.)*

**Completed:** redrafted all three documents to the assignment's required elements (Additional Sources with themed quotes, data table, timeline and annotated bibliography; Main Case with protagonist background, decision-based opening, perspectives, tradeoffs and open ending; Technical Supplement with market size, competitors, technology concepts and glossary); added 5 sources (#15 Clerc profile, #16–#19 industry and competitor data); ran a full quality check (27 findings, F1–F27, highlighted in yellow and written up in `verification-reports/Quality_Report_2026-12-14.md`); produced Word copies for markup. I fixed F4 myself in Word and filled in the Verification Pledge.

**Not done / carried over:**
- Findings F1–F3 and F5–F27 not yet fixed; yellow highlights still in the documents.
- My F4 edit exists only in the Word copy; the Main Case markdown file still has the old wording.
- Main Case opening choice (A/B/C) and the 4–6 discussion questions are still open.
- The Additional Sources may exceed 5,000 words depending on how it is counted.
- No independent verification yet; disclaimers and PDF export not done.

**Next:** fix the findings, apply my F4 edit, settle the opening and add discussion questions, trim the Additional Sources, then run an independent check before export.

---

## Session 3 — Tuesday, December 15, 2026, 12:39 PM ET

### Where we left off last session

Claude had run a full quality check that flagged 27 issues (highlighted in yellow); I reviewed the Word copies, fixed F4 myself and filled in the Verification Pledge, but the remaining fixes had not been made.

### Plan for today

*(Proposed by Claude from last session's carry-over; to be confirmed.)*
- Carry my F4 edit from the Word copy into the Main Case file.
- Decide on and fix findings F1–F3 and F5–F27, then remove the yellow highlights.
- Choose the Main Case opening (A/B/C) and add 4–6 discussion questions.
- Trim the Additional Sources safely under 5,000 words.
- Have the corrected documents checked independently (fresh session), then add AI disclaimers and export PDFs.

### Actions taken

| Time (ET) | Action | Key prompt | Result |
|-----------|--------|------------|--------|
| 12:39 PM | Started Session 3 and this entry | Standard session-start logging prompt | Claude pulled my overnight commit from GitHub and compared my Word copies with the originals: the only wording change is my F4 edit in the Main Case; the Supplement and Additional Sources copies have no wording changes. The root copy of the quality report is identical to the one in `verification-reports/`. Claude added the missing Session 2 closing summary and opened this entry. |
| 12:45 PM | Asked Claude to apply all identified fixes plus my own corrections, and add the CEO bio PDF as a source | "please update all the files with the fixes you identified in all the documents and the fixes that I made in the high lighted red along with comments in this attached main case. Also add the pdf of the ceo bio into the sources." | Claude read my Word comments and red highlights: the $8.5bn figure was unreferenced; Clerc joined in 1997, not 1998; he was CCO 2015–2017 and CEO of Ocean & Logistics only from 2019; source = his Maersk bio PDF. Claude saved the PDF and a machine-extracted text copy in `sources/other/` and registered it as source #20 (T1). The attached Word file contained a garbled version of my F4 edit ("about his strategy he had spent most…"), so Claude used the clean wording from the copy I pushed last night. |
| 12:48 PM | Confirmed opening A and asked for the Additional Sources to be trimmed | "Choose the opening (A, B or C) and add 4–6 discussion questions. - got with opening A Strategy and Identity. Trim the Additional Sources to stay under 5,000 words. - yes trim it." | Opening A (the November 5 windfall) kept; 6 discussion questions added to the Main Case. Additional Sources trimmed from 5,548 to 4,859 raw words (~4,020 words only) by condensing the introduction and overview, removing 4 lower-value quotations and a duplicate digital-indicators table, and shortening bibliography descriptions. |
| 12:50–1:30 PM | Applied the correction round | — | Main Case: protagonist section rewritten from the bio (1997, career path, CCO 2015–2017, EVP 2017, CEO Ocean & Logistics 2019, MBA), Clerc's own "Global Integrator" quotation added, F1–F14 fixed (misattributed $8bn now credited to The Loadstar; "96% all year" corrected; unsourced interpretations removed or recast as questions). Supplement: F16–F21 fixed (incl. the "instead of ships" contradiction); † definitions kept. Additional Sources: F8, F22, F24–F27 fixed; 2016 timeline row removed; bio added to quotes, timeline, data points and bibliography; source conflict (bio vs. web profile) recorded. All yellow highlights removed. Word copies in `exports/markup/` regenerated without highlights. |
| 1:30 PM | Re-checked the corrected documents | — | 33 of 33 targeted fixes confirmed; 0 highlights left; all 39 quotations trace word for word to the six verbatim sources; 432 figures re-traced with none contradicting its source; word counts within range. Added a correction-round addendum to the quality report. Author, verifier and corrector were the same session, so an independent re-check is still needed before I update the Verification Pledge. |
| 12:54 PM | Asked whether the documents were on GitHub as Markdown | "are also these documents pushed to github as MD documents?" | Claude compared GitHub with the local copy: the three Markdown files on GitHub are the latest corrected versions (commit 92ee24d); Word copies are in `exports/markup/`. |
| 1:16 PM | Sent Claude five alignment issues I found in my own review | "Issues to fix or recheck to ensure it all aligns: 1. SCFI glossary entry… 2. Fleet-cap mismatch… 3. Discussion Question 1… 4. Bernstein view… 5. Q1 Ocean source note…" | All five fixed: glossary entries now use † only (4 rows, including SCFI); fleet-cap caveat moved to a footnote; Exhibit 2 shows an estimated Q3 L&S EBIT (≈$260m, method shown) and Question 1 acknowledges the gaps; "commercial risk too high" softened to Bernstein calling the strategy flawed (Main Case and Supplement); Q1 note corrected to say $743m is probably Q1 2025. Re-checked by script; addendum added to the quality report; Word copies regenerated. |
| 4:54 PM | Asked whether anything is still missing before submission | "Considering the attached doc and my 2 page write up can you tell me what is still missing. Can I submit." | Claude compared the Assignment Instructions (updated 12/12/2026) and my draft report with the repository. Not ready yet: the report runs to 3 pages (limit 2); the three case documents have not been exported to PDF with the AI methodology disclaimer; the Verification Pledge still records a "clean" 12/14 run; the log has no record of reading READING_A_CASE.md or of the Perplexity final check the report describes; the case-config topic still says "downturn". The repository is already public. |
| 5:25 PM | Asked Claude to cut the report to two pages, clean up its wording, produce Final Word versions of all documents and archive the markup copies, and recheck the Verification Pledge | "for the write up make the recommended changes… The report is 3 pages; the limit is 2… recheck the verification pledge… do the clean up and update on github and give me a word version… on all the documents end it with Final remove mark up, file those into a new folder as archive." | Report (edited in my own Word file, formatting kept): removed the "Initiative" paragraph (which also removed the unsourced "steadier revenue" claim), one of three "Prompts that worked" and a duplicate date line; tightened four paragraphs and fixed the grammar issues. Rendered: 2 pages. Final Word files (no highlights, no comments) saved in `exports/Final/` for the report, Main Case, Technical Supplement and Additional Sources. Moved both markup folders (`exports/markup/` and `word version for personal review/`) into `archive/`. Claude reviewed the pledge and reported the problems to me rather than editing it. |
| 5:32 PM | Asked Claude to refresh the Verification Pledge, fix the open items, and add an AI disclaimer to every document | "can you refresh the verification pledge… please fix these items in the supplement… Please add a disclaimer at the top, 'This case study was made with AI collaboration'… can you add this to the verification pledge… Please fix." | Supplement: all † general-knowledge statements replaced with definitions sourced to two newly registered glossaries (World Shipping Council [21], Shapiro [22]) or to Maersk's releases; no † left (VD-006 resolved). Additional Sources: unverified Bernstein 10% target removed (VD-003 closed). AI disclosure added at the top of all four documents with the same wording: "This case study was made with AI collaboration (Claude, Perplexity) and reviewed and verified by the author." Report trimmed by four lines to stay at two pages. Pledge: re-verification note added (I re-checked the Main Case; Perplexity used as a second check), item 3 corrected to one open item, VD-007 listed in the open-items table, attachment pointed to the quality report, typos and the stray "H" removed. Date and signature left for me. |
| 6:11 PM | Asked for a plain-language explanation of the last changes | "I don't understand what do you mean by this…" | Claude re-explained the glossary sourcing, the removed Bernstein figure, the AI disclaimer, the re-check and the two report versions in plain terms. |
| 6:12 PM | Asked what remains before submission | "So there is nothing else to do to complete the assignment besides uploading the PDF of the four documents on Canvas right?" | Claude listed the remaining steps: sign and date the pledge, pull then push in GitHub Desktop, make PDFs from `exports/Final/`, test the repository link in a private window, and close this log. |
| 6:13 PM | Closed the session | "Close AI usage log" | Closing summary added below. |

### Where AI output was helpful

- Read my Word comments and red highlights directly from the file and turned each into a sourced correction.
- Showed the arithmetic behind the $8.5bn figure instead of leaving it unexplained.

### Corrections and verification notes

- **My correction of an AI error:** I caught that the Main Case gave Clerc's join year as 1998 and his CCO tenure as 2015–2019. Claude had taken these from Maersk's web profile [15]; Maersk's own bio PDF [20] says 1997 and 2015–2017. Two company sources disagree, and the AI had used only one. I chose the bio PDF.
- **My catch of an unreferenced figure:** the $8.5bn forecast swing had no source on the page. It was Claude's calculation, correct but unlabelled; it is now shown as a calculation.
- **Five alignment issues caught in my own review (all AI-introduced inconsistencies):** a glossary entry that both cited a source and claimed general knowledge; a caveat interrupting the analysis; a discussion question pointing to data the exhibit did not have; a claim resting partly on an unverified snippet that was labelled unverified in one document but not another; and a source note that repeated Maersk's mislabelled comparison without explaining it. Claude's checks had not flagged any of these because each check looked at one document or one rule at a time.
- **Word file issue:** the Main Case Word file I attached had a garbled version of my F4 edit; Claude used the clean version I had pushed earlier and flagged the difference.
- **Verification Pledge needs a second look (raised by Claude):** the pledge I filled in says the last *clean* `/verify-all` run was 12/14/2026. That run was not clean (27 findings, none fixed yet) and was done by the same session that wrote the documents, which the kit says does not count as the publication check. I should update the pledge after the fixes are independently re-verified.

### Closing summary

**Completed in Session 3 (December 15, 2026):**
- Applied every finding from the quality check (F1–F27) and my own Word comments: Clerc's join year (1997) and roles (CCO 2015–2017, CEO of Ocean & Logistics from 2019), the labelled $8.5bn calculation, the misattributed $8bn acquisition figure, the "instead of ships" contradiction, "96% all year", and removal of the AI's unsourced interpretations. All yellow highlights removed.
- Added Clerc's Maersk biography PDF as a source (#20), plus two glossary sources (#21, #22). Source registry now holds 22 sources.
- Main Case: opening A kept; six discussion questions added; Exhibit 2 shows an estimated Q3 L&S EBIT with the method; protagonist background rebuilt from the bio.
- Fixed five cross-document inconsistencies I found in my own review (glossary marking, fleet-cap footnote, Question 1 data gap, Bernstein wording, Q1 source note).
- Trimmed the Additional Sources to 4,894 raw words (~4,050 words) — under the 5,000 limit.
- Verification debt: VD-001, 003, 004 and 005 removed with their claims; VD-002 and VD-006 verified; only VD-007 (Clerc's earnings-call remark, paraphrased from The Loadstar) remains, disclosed in the pledge.
- Added the same AI disclosure to the top of all four documents.
- Two-page report: cut from three pages to two, wording cleaned up, unsourced "steadier revenue" claim removed.
- Final Word versions of the report and the three case documents saved in `exports/Final/`; markup copies moved to `archive/`.
- Verification Pledge refreshed (open item listed, attachment path fixed, typos corrected); date and signature left for me.
- Quality report updated with three addenda covering each correction round.

**Still to do (by me):**
1. Pull in GitHub Desktop, then sign and date `VERIFICATION_PLEDGE.md`, commit and push.
2. Make the PDFs from `exports/Final/` (check the report is two pages in Word) and name them as Canvas requires.
3. Test the public repository link in a private browser window.
4. Upload the report and case PDFs to Canvas.

**Lessons for next time:** verify with a separate session or person, draft one section at a time with review in between, and gather primary sources (bio, earnings-call transcripts) before drafting.
