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

### Where AI output was helpful

- Quickly located the right repository among four by its push timestamp, and summarized a large kit (README, AGENTS.md, quickstarts) into the deliverables and next step.
- Grounded the topic in current facts (a search of Maersk's February 2026 results) rather than proposing it from memory, which surfaced the downturn-versus-transformation tension the case can be built on.

### Corrections and verification notes

- **Assumption confirmed:** Claude had inferred the company from the repository name only; I confirmed A.P. Møller – Mærsk A/S during setup.
- **Kit inconsistency resolved:** README.md lists the Teaching Note as optional, but the default config listed it as required. The assignment word counts I supplied cover three documents, so the Teaching Note was removed from the required list (it can still be written on request).
- **Corrected AI default:** Claude recommended the kit's default lengths (2,500 / 1,500 / 2,000 words). I overrode them with the assignment's ranges; note that the kit's default Additional Sources target (2,000) was below the assignment's 3,000-word minimum.
- **Ambiguous answer caught:** I answered "yes" to an either/or semester question; Claude asked again instead of guessing (Fall 2026).
- **Stale template file:** `PROJECT_CONTEXT.md` described the template's own development; setup overwrote it with this case's details.
- **Facts used for the topic are not yet sources:** the Feb 2026 figures above came from web search results (Maersk press release, Maritime Executive, Lloyd's List). They are not yet saved in `sources/` and must be added and registered before being used in any document.

### Closing summary

*(To be added at the end of the session.)*
