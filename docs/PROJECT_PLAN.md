# Project plan

Target: complete paper draft by 2027-02-28. Budget: 100-125 researcher hours.
Hours are planning assumptions, not measurements. They exclude annotator time. Every phase ends with a report and an approval gate.

| Phase | Dates | Budget (h) | Depends on | Exit gate |
|---|---|---:|---|---|
| 0. Setup | Dec 24-26 | 8 | None | Supervisor agrees the direction and data route |
| 1. Novelty and feasibility | Dec 26-31 | 18 | Phase 0; access to the AMART paper | GO / CONDITIONAL GO / NO-GO |
| 2. Data and protocol | Jan 1-10 | 20 | Phase 1 GO; data authorisation; annotator confirmed | Protocol approved; splits fixed |
| 3. Implementation | Jan 11-24 | 22 | Phase 2; pilot evidence for each component | Tests pass on self-written fixtures |
| 4. Main experiments | Jan 25-Feb 7 | 12 | Phase 3; frozen configuration; Owl capacity | Runs complete and traceable |
| 5. Validation and analysis | Feb 8-14 | 14 | Phase 4; annotations returned | Statistics reproduced from raw records |
| 6. Writing | Feb 15-28 | 24 | Phase 5 | Supervisor approval |
| **Total** | | **118** | | 7 h below the ceiling |

## Tasks

**Phase 0**
- [x] Repository, governance rules, preliminary proposal, initial literature search
- [ ] Supervisor discussion (questions in `CURRENT_STATE.md`)
- [ ] Obtain AMART and the financial-document paper through the university library

**Phase 1**
- [ ] Complete paper records and searches (forward citations done; gaps listed in `LITERATURE_REVIEW.md`)
- [x] `NOVELTY_DECISION.md`, draft
- [ ] Read AMART in full and finalise the decision
- [ ] `DATA_MANAGEMENT.md`: ASPEC answers from JST, and an openly licensed alternative
- [ ] `PILOT_PROTOCOL.md` with acceptance criteria fixed in advance
- [ ] Pilot, only if approved

**Phase 2**
- [ ] `ANNOTATION_PROTOCOL.md`, ethics answer, annotator calibration
- [ ] Datasets A and B; source-grouped splits; baseline specification

**Phase 3**
- [ ] B1 and B2 first, then B3, then B4 only if the pilot shows useful disagreement

**Phase 4-6**
- [ ] Frozen runs, equal-call control, clustered intervals, error analysis, paper

## Schedule risks

| Risk | Why it matters | Response |
|---|---|---|
| JST approval is slow | Review takes "a few days"; New Year falls in Phase 1 | Apply early if approved; prepare open data in parallel |
| Pilot does not fit Dec 26-31 | It needs data, models, a protocol and an annotator over the holidays | Expect it to move into January; do not skip it |
| Annotation load | 400 sentences x 3 models = 1,200 outputs; at an assumed 2 minutes each, 40 annotator hours before double annotation | Agree capacity first and size the study to it |
| No matching submission deadline | See `CURRENT_STATE.md` | Choose the venue with the supervisor |
| Owl capacity | Shared GPU and limited disk | Schedule with other users; confirm before downloads |

**If time runs short, cut in this order:** mediator (B4), correction experiments, third model, unit conversion. Keep the natural-error study and human validation.
