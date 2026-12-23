# Novelty decision (draft)

Date: 2026-12-24. Status: **draft, pending a full reading of AMART** (`li2026amart`), which we could not access.

## Recommendation: CONDITIONAL GO, narrowed

Do not continue with the multi-agent system as the main contribution. Continue with a study of **value-preserving quantitative errors**: translations in which every number survives but its entity, comparator, condition or type of change does not.

**Proposed central question:** In LLM translation of Japanese scientific text containing several quantities, how often do value-preserving errors occur, and which existing checks detect them?

The original RQ1-RQ3 stay on record until the change is approved.

## Closest prior work

| Work | What it already does | What we did not find in it |
|---|---|---|
| SIF 2.0, `kuzmenko2026sif` (preprint) | Post-translation inspection of technical text for terms, numbers, units and formulas, with bounded repair, escalation, rejection and recorded evidence. English-Ukrainian | Any check of which entity a number belongs to. It tests literal preservation of protected elements |
| SALTED, `raunak2022salted` | High-precision detectors for numerical values, large numbers, physical units and currencies | Relational errors; Japanese; LLM translators |
| Tang et al., `tang2025numerical` | Number accuracy of LLMs; extract-and-convert correction | Relations, comparators, scientific text |
| TRIVE, `yang2026trive` | Correction only on failed checks, at most two rounds | Quantity-specific checks |
| MeasEval, MeasHalu, Quinex | Quantity-entity-property schemas, error classes and extractors for English | Comparison across languages |
| CEF and AskQE, `raha2026cef`, `ki2025askqe` | Detect meaning errors in translation by question answering | Separate results for quantities |
| Beesetty, `beesetty2026taxonomies` (preprint) | Observes value-preserving errors in translated maths items; reports no automated method | A systematic study or a detector |
| AMART, `li2026amart` | Error-triggered reflective correction (secondary sources only) | **Unknown** |

## Classification

| # | Contribution | Decision | Change from the first matrix |
|---|---|---|---|
| 1 | Numerical translation verification | Already established | Strengthened by SALTED |
| 2 | Structured entity-quantity verification | Substantially overlapping | Unchanged |
| 3 | Cross-lingual quantitative semantic verification | Potentially distinct | Unchanged; the strongest remaining claim |
| 4 | Multi-agent translation verification | Already established | Unchanged |
| 5 | Conditional mediator | Substantially overlapping | Unchanged |
| 6 | Evidence-grounded quantitative correction | Substantially overlapping | Strengthened by SIF 2.0 |
| 7 | Combination in scientific translation | Substantially overlapping | **Downgraded** from "insufficient evidence" because of SIF 2.0 |

## Strongest argument against publishing

The errors may be too rare to study. SALTED ran its detectors on 100,000 news sentences translated English to German by three commercial systems. It flagged 11 to 96 numerical-value errors and 6 to 46 physical-unit errors per system (Table 5). Those detectors favour precision over recall, the text was not selected for numbers, and relational errors were not covered, so the figures do not transfer directly. They still make a low base rate a serious possibility. If errors are rare, only synthetic examples remain, and ACES and DEMETR already offer synthetic number errors.

## What this means for the pilot

1. **Do not sample at random.** Select sentences with at least two quantities, or with a comparator or a change expression. Report the result as a rate *within that selected group*, never as general prevalence.
2. **Finding nothing is informative only up to a point.** With 0 errors in 100 independent sentences, the 95% upper bound is about 3%.
3. **B3 versus B4 needs disagreements.** In an exact paired test, at least six discordant cases, all favouring one method, are needed for two-sided p < 0.05. If mediation affects fewer cases than that, RQ3 cannot be answered.
4. **The main competitor is one direct prompt to a strong LLM (B2).** If B2 finds nearly all value-preserving errors, a structured verifier has no detection advantage.

## Conditions for a full GO

| # | Condition | How it is checked |
|---|---|---|
| 1 | AMART does not already cover quantity relations | Full reading |
| 2 | Value-preserving errors occur naturally in the selected group | Pilot, judged by a bilingual annotator |
| 3 | B2 and xCOMET miss a meaningful share of them | Pilot |
| 4 | Data and annotator are secured | Supervisor |

Numerical thresholds for 2 and 3 belong in `PILOT_PROTOCOL.md` and must be approved before any output is examined. **If condition 2 or 3 fails: NO-GO.**

## Limits of this review

- One paper was read in full; the others in passages, abstracts or secondary descriptions (see `LITERATURE_REVIEW.md`).
- "Did not find" refers to the passages read and to keyword searches of the extracted text.
- IEEE and ACM were not searched directly. CiNii returned little and two queries failed. J-STAGE was reached only through web search.
- Backward citation searching is incomplete.
