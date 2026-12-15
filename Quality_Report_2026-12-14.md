# Case Study Quality Report — December 14, 2026

**Requested by:** Anthony Monaro — "Please run all quality checks on my case study. Check every factual claim against the sources in sources/, flag any quotes or statistics you cannot trace back to a named source, and identify anything that may be AI-generated rather than sourced."

**Verifier:** Claude, in the same session that drafted the documents. **Author and verifier were the same session; findings should be treated accordingly.** This is a draft check, not the independent verification the kit requires before publication.

## Frozen state checked

| Document | Words (wc) | Bytes | SHA-256 (first 12) |
|---|---|---|---|
| Maersk_Additional_Sources.md | 5,313 | 34,257 | 485fdc6dbc3e |
| Maersk_Case.md | 2,213 | 13,298 | 2ac15eb1ee13 |
| Maersk_Supplement.md | 1,253 | 7,674 | 603f059fbbf7 |

Re-read at the end of the checks: all three unchanged. The report is valid for this state.

**After the report**, at the author's request, flagged passages were highlighted in yellow with `<mark>…</mark><sup>F#</sup>` tags. A script confirmed that removing those tags reproduces the frozen text exactly (all three files identical). No wording was changed.

## Summary

| Check | What was examined | Result |
|---|---|---|
| Quotations | 27 block quotations + 18 inline quoted spans (45) | All 27 block quotations and 15 inline spans match a verbatim source word for word; every Clerc quotation sits inside a CEO statement in the cited release. The other 3 inline spans are labels or a title, not quotations. 1 citation error (F24). |
| Figures vs. cited source | 427 figures (excluding years, dates, citation numbers) | 0 contradicted by their source. Calculated figures recomputed (below); 3 calculations in the Main Case are not labelled as calculations (F1, F3, and "34 dual-fuel vessels"). |
| Arithmetic | 8 calculations recomputed | All correct (table below). |
| Cross-document consistency | Every figure in the Main Case and Supplement checked against the Additional Sources | All present; no conflicting values. |
| Links | 16 unique URLs | 16 of 16 load (12 opened earlier in the session, 4 opened during this check). |
| Unsourced / AI-generated content | Every uncited sentence in all three documents reviewed by hand | 27 findings (F1–F27), highlighted in the documents. |
| Source balance | 19 registered sources; 45 quoted spans | All quotations are Maersk's own voice; independent views appear only in paraphrase. |
| Verification debt | `verification-debt.yaml` | 6 open items (VD-001, 003, 004, 005, 006, 007). |

## Arithmetic recomputed

| Claim | Recomputed | OK |
|---|---|---|
| Guidance midpoint moved ~$8.5bn | Feb −0.25 → Nov 8.25 = 8.50 | Yes |
| Ocean ~79% of Q3 EBIT | 2.6 ÷ 3.3 = 78.8% | Yes |
| 34 vessels, ~632,400 TEU | 8 + 26 = 34; 34 × 18,600 = 632,400 | Yes |
| Implied global fleet ~35m TEU | 7.48 ÷ 0.215 = 34.8 | Yes |
| MSC ~2.77m TEU ahead of Maersk | 7.48 − 4.71 = 2.77 | Yes |
| Q1 2025 group margin | 2.6% + 6.8 pp = 9.4% | Yes |
| Top 5 = 65.5% | 21.5 + 13.5 + 12.9 + 10.7 + 6.9 = 65.5 | Yes |
| ~1,000 of ~6,000 = "~15%" | 16.7% | Maersk's own rounding ("around 15%"); quoted as stated |

## Findings (highlighted in the documents)

Severity: **High** = factually wrong or misattributed; **Medium** = unsourced claim presented as fact, or overstated; **Low** = AI interpretation, unlabelled calculation, or a stale caveat.

### Main Case

| ID | Passage | Issue | Severity | Suggested action |
|---|---|---|---|---|
| F8 | "investment bank Bernstein estimated in 2024 that it had spent more than $8 billion…" | **Misattribution.** On the Loadstar page the $8bn figure is the reporter's statement, not Bernstein's estimate. Also in the Additional Sources (Theme D). | High | Attribute to The Loadstar: "The Loadstar reported in 2024 that Maersk had spent…" |
| F10 | "Maersk's fleet ran at 96% utilisation all year" | **Overstated.** Sources cover Q1–Q3 only. | Medium | "in each of the first three quarters" |
| F5 | "was not something Clerc had inherited and could quietly reshape" | Overstated; if the strategy began in 2016 under his predecessor (VD-001), he partly inherited it. | Medium | "a strategy he had led since 2019" |
| F7 | How an integrator works ("A traditional container line sells… less on the freight-rate cycle") | General knowledge, uncited; partly supported by [5]. | Medium | Cite [5] for the volatility/switching-cost point, or shorten |
| F12 | "On this view, 2026 showed that Maersk was still… a shipping company" | AI extrapolation attributed to the skeptics, who wrote before the 2026 windfall. | Medium | Recast as a question the skeptics' view raises |
| F2 | "a business that would earn steadier returns than a shipping line" | AI framing of the strategy's purpose; uncited. | Low | Cite [5] or remove |
| F4 | "spent most of the past seven years building" | Inference from [15] (CEO Ocean & Logistics from 2019). | Low | Keep with [15] cited, or "since 2019" |
| F6 | "deep knowledge of its logic, and a personal stake" | AI interpretation. | Low | Acceptable as narrative; author's call |
| F9 | "Freight rates had fallen through 2025 as new vessels added capacity." | Uncited (supported by [1], [12]). | Low | Add [1, 12] |
| F11 | "Integration was proving useful in a crisis." | AI judgment. | Low | Remove or attribute |
| F13 | "Terminals was the most consistent performer" | AI judgment (data broadly supports). | Low | Cite [1] "record results" or soften |
| F14 | What each option would "signal" | AI analysis, unsourced. | Low | Keep as discussion prompt or move to questions |
| F1, F3 | "$8.5 billion" midpoint move; "roughly 79%" | Correct calculations, not labelled as calculated in the Main Case. | Low | Add "(calculated)" or a footnote |

Not highlighted: "34 dual-fuel vessels" (8 + 26) is likewise an unlabelled calculation.

### Technical Supplement

| ID | Passage | Issue | Severity | Suggested action |
|---|---|---|---|---|
| F18 | "Maersk put its capital into logistics and terminals instead" | **Contradicted by the sources.** Maersk ordered 34 vessels in 2026 [12, 3] and has a ~1.80m TEU orderbook [16]. | High | Reword: Maersk grew its fleet more slowly than MSC while investing in logistics and terminals |
| F21 | "former CFO Jany" | No source confirms he left (VD-004). | Medium | "Jany, CFO at the time of the interview" |
| F17 | Maersk fleet cap and 13.7% share [19] (also D76 in Additional Sources) | Search snippet only; the article is paywalled beyond its opening; figure conflicts with the 4.71m TEU in [16]. | Medium | Keep with caveat, or remove the cap figure |
| F16 | "disruptions… are temporary… rates could fall sharply [16]" | AI forecast; [16] supports only that a Red Sea return raises effective capacity. | Medium | Attribute the capacity point; drop "fall sharply" or source it |
| F15 | 11 statements marked † (fixed-cost economics, forwarders as customers and rivals, 9 glossary definitions) | General knowledge, no registered source (VD-006). | Low | Keep (standard definitions) or cite an industry glossary such as UNCTAD |
| F20 | "Thinner margins… but steadier" | AI judgment in a table cell. | Low | Remove "but steadier" or support it with the quarterly L&S margins |
| F19 | "These figures come from search snippets and have not been checked…" (also D77/D78 labels) | **Now outdated — good news.** During this check the SupplyChain247 page was opened and all seven forwarder figures/claims were found on it. | Low | Remove the caveat; upgrade source [18] |

### Additional Sources

| ID | Passage | Issue | Severity | Suggested action |
|---|---|---|---|---|
| F8 | Theme D: "Bernstein, via The Loadstar… Maersk had spent more than $8bn" | Same misattribution as in the Main Case. | High | Attribute to The Loadstar |
| F22 | Timeline: 2016 strategy under Søren Skou | No registered source (VD-001). | Medium | Remove, or obtain the Annual Report 2025 |
| F23 | Bernstein's 10% / 6% targets | Search snippet only (VD-003); labelled. | Medium | Keep labelled or remove |
| F24 | "Only the Q1 values used, cross-checked with [2]" | The quoted wording comes from the Q1 release [12], which is not cited in that row. | Low | Add [12] |
| F25 | Bibliography [19]: date given as "2026" | The page shows **June 10, 2026, by Gavin van Marle**. | Low | Complete the entry |
| F26 | Bibliography [13]: "Date and URL not recorded" | Incomplete citation. | Low | Find or remove |
| F27 | "A change of 100,000 FFE… $0.01–0.02bn" | Uncited sentence (values are in [1], [2], [3], [12]). | Low | Add citations |

## Other issues (not highlightable)

- **Additional Sources length risk.** Counted in raw markdown it is 5,313 words, above the 5,000-word ceiling; counting only words (excluding table pipes and dashes) it is about 4,490. How your instructor counts, and whether tables and the bibliography count, decides whether it is over. Trimming ~350 words would remove the risk.
- **Voice balance.** All quotations are Maersk's (12 from Clerc's prepared statements, 15 company statements). No analyst, customer, competitor or independent voice can be quoted because only notes are held for those sources.
- **Main Case opening choice** (A/B/C) is still pending; discussion questions (4–6) are not yet written.

## What was not checked

- Paraphrased claims from notes-only sources [4]–[7], [16]–[19] were checked against the notes files, not the original articles (except [18], confirmed this session).
- The three T1 releases copied by Claude were spot-checked against the live pages earlier (13 + 7 passages); not every sentence has been re-verified.
- No independent verifier has read the documents.

---

## Addendum — correction round, December 15, 2026

**Corrections made by:** Claude (same session that wrote the documents and ran the check above), applying (a) the fixes proposed for F1–F27 and (b) the author's comments and red highlights in the attached Word copy of the Main Case. **Author, verifier and corrector were all the same session; per the kit, these corrections still need a check by someone who did not make them.**

**Author's corrections (Word comments on the Main Case):**
- The $8.5bn midpoint figure was "not referenced anywhere" → now labelled as calculated, with the arithmetic shown.
- Clerc joined Maersk in **1997**, not 1998, per his Maersk biography PDF → corrected.
- He was Chief Commercial Officer **2015–2017**, and CEO of Ocean & Logistics only from **2019** → corrected (Executive Vice President from 2017 added).
- Source for these: the CEO biography PDF, now added as source **[20]** (`sources/other/maersk-vincent-clerc-bio.pdf`). Maersk's web profile [15] gives the older dates; the conflict is recorded in the Additional Sources (3f) and the author chose [20].
- F4 wording replaced by the author's edit ("what the year proved about his strategy").

**Re-check after corrections (same session):**
- 33 of 33 targeted fixes confirmed present, with the old wording gone; 0 highlights remain.
- 42 quoted spans: all quotations trace word for word to the six verbatim sources (the 3 unmatched items are a section title, a label and an article title).
- 432 figures re-traced: no figure contradicts its cited source; the unmatched items are labelled calculations, list numbers, date fragments and the discrepancy table's own descriptions.
- New content added in this round: one quotation from the CEO bio, his career and education from the bio, 6 discussion questions, and analyst-question framing (F12). Every added factual statement cites [20], [15], [5], [12] or [3].
- Word counts (raw / words only): Additional Sources 4859 / 4019; Main Case 2438 / 2291; Supplement 1328 / 1188. All within the assignment ranges on either count.
- Verification debt: VD-001, VD-004 and VD-005 removed with their claims; VD-002 verified; VD-003, VD-006 and VD-007 remain (all labelled in the text).

**Still not done:** independent re-verification; earnings-call transcript for VD-007.

## Addendum 2 — author's alignment review, December 15, 2026

Five issues raised by the author and fixed (same session; re-checked by script, not independently):

1. **SCFI and three other glossary entries** carried both a citation and the † general-knowledge mark → citations removed; the definitions are marked † only.
2. **Fleet-cap mismatch** parenthetical moved out of the Supplement's competitive analysis into a footnote; the conflict remains recorded in Additional Sources 3f.
3. **Discussion Question 1** relied on Q3 segment EBIT that Maersk did not state → Exhibit 2 now shows an estimated Q3 L&S EBIT of ≈$260m with the method ($218m ÷ 5.5% × 1.13 × 5.8%, from [1] and [3]); Terminals is left as not stated, and the question acknowledges both. Added as D31a in the Additional Sources.
4. **Bernstein "commercial risk too high"** in the Main Case option table and the Supplement softened to the verified point (Bernstein called the strategy flawed in 2024 [7]).
5. **Q1 Ocean source note** corrected: Maersk's page labels $743m as "the previous quarter," but the previous quarter (Q4 2025) was –$153m, so $743m is probably Q1 2025 (unconfirmed; not used). Updated in Additional Sources 3f and the Source Registry.

Re-check: 38 quotations still trace word for word; no glossary row carries both † and a citation; "commercial risk" no longer appears outside article titles; word counts Main Case ~2,370, Supplement ~1,190, Additional Sources 4,915 raw / ~4,070 words, all within range.

## Addendum 3 — open items closed and AI disclosure added, December 15, 2026

- **VD-006 (general-knowledge definitions) resolved:** every † statement in the Technical Supplement was replaced. Definitions now cite the World Shipping Council glossary [21], the Shapiro logistics glossary [22], or how Maersk's own releases use the term [1], [3], [18]. The two general-knowledge sentences were rewritten from sources or removed; the "drayage" entry was dropped. No † marks remain.
- **VD-003 (Bernstein 10% target) resolved by removal:** the unverified 10% growth target was removed from the Additional Sources; the 6% margin target remains, sourced to The Loadstar [6].
- **VD-007 remains open and is disclosed** in the Verification Pledge: Clerc's earnings-call remark is paraphrased from The Loadstar because the transcript was not obtained.
- **AI disclosure added** at the top of the Main Case, Technical Supplement, Additional Sources and the two-page report, with identical wording.
- Re-check: 38 quotations trace word for word; every source cited in the Supplement has a bibliography entry; word counts Main Case ~2,390, Supplement ~1,220, Additional Sources 4,894 raw / ~4,050 words; the report still renders at two pages.
