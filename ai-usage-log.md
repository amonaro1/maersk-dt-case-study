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

### Where AI output was helpful

- Quickly located the right repository among four by its push timestamp, and summarized a large kit (README, AGENTS.md, quickstarts) into the deliverables and next step.

### Corrections and verification notes

- **Unconfirmed assumption:** Claude inferred the company is A.P. Møller – Mærsk A/S from the repository name only. This has not been confirmed yet and is the open setup question.
- **Kit inconsistency to check against the Assignment PDF:** README.md lists the Teaching Note as optional, but the default `case-config.yaml` lists `teaching_note` under `documents.required`. Needs a decision during setup; the Assignment Instructions PDF governs.
- **Stale template file:** `PROJECT_CONTEXT.md` still describes the template's own development (Spring 2026, maintainer notes), not this case. Setup will overwrite it.

### Closing summary

*(To be added at the end of the session.)*
