# Novelty comparison matrix

Status: **preliminary**, 2026-12-24. Classifications may change after AMART is read in full. The current decision is in `NOVELTY_DECISION.md`.

## 1. Coverage by paper

Y = covered, P = partly, N = not found in what we read, ? = not checked or not accessible. See `LITERATURE_REVIEW.md` for access levels.

| Paper | Number values | Units | Comparators | Entity-quantity link | Cross-lingual | Conditional correction | Adjudicator | Scientific text | JA-EN |
|---|---|---|---|---|---|---|---|---|---|
| Tang 2025 | Y | P | N | N | Y | N | N | N | N |
| AMART 2026 | ? | ? | ? | ? | Y | P (secondary) | ? | ? | ? |
| TRIVE 2026 | N | N | N | N | Y | Y | N | N | ? |
| ACES 2022 | Y | Y | ? | P | Y | N | N | N | P |
| MeasEval 2021 | Y | Y | P | Y | N | N | N | Y | N |
| MeasHalu 2026 | Y | Y | P | Y | N | N | N | Y | N |
| xCOMET 2024 | Y | ? | ? | ? | Y | N | N | ? | ? |
| CEF 2026 | ? | ? | ? | P | Y | N | N | ? | P (EN-JA) |
| AskQE 2025 | P | ? | ? | ? | Y | N | N | P | N |
| M-MAD 2025 | ? | ? | ? | ? | Y | N | Y | ? | N |
| MAATS 2025 | P | ? | ? | ? | Y | ? | P | ? | P |
| AIDA 2026 | ? | ? | ? | ? | Y | N | Y | ? | N (EN-JA) |
| SIF 2.0 2026 | Y | Y | N | N | Y | Y | N | Y (technical) | N |
| SALTED 2022 | Y | Y | N | N | Y | N | N | N | N |
| Quinex 2026 | Y | Y | ? | Y | N | N | N | Y | N |
| Beesetty 2026 | Y | N | N | P (observed, no method) | Y | N | N | N | N |

## 2. Classification of proposed contributions

| # | Contribution | Preliminary class | Main evidence |
|---|---|---|---|
| 1 | Numerical translation verification | **Already established** | Wang 2021; Tang 2025; xCOMET on number mismatches |
| 2 | Structured entity-quantity verification | **Substantially overlapping** | MeasEval supplies the schema and MeasHalu the error classes, both in English extraction |
| 3 | Quantitative semantic verification across languages | **Potentially distinct** | ACES 5.4 has swapped-assignment items but no quantity-specific analysis that we found. CEF and AskQE are generic competitors. Beesetty reports no automated method |
| 4 | Multi-agent translation verification | **Already established** | MAATS, TRIVE, AIDA, Briva-Iglesias |
| 5 | Conditional mediator for conflicts | **Substantially overlapping** | TRIVE (gated correction); M-MAD (consensus, then judge); AIDA (arbiter). The trigger on verifier-reviewer disagreement was not found elsewhere, but it is a small difference |
| 6 | Evidence-grounded quantitative correction | **Substantially overlapping** | SIF 2.0 (bounded repair with evidence); Tang's extract-and-convert post-editing. Correcting relations rather than values was not found |
| 7 | The combination, in scientific translation | **Substantially overlapping** | SIF 2.0 already joins inspection, repair and escalation for technical text. It has no entity-quantity check that we found |

## 3. Novelty by type

- **Methodological:** weak, unless claim-level comparison clearly beats a direct LLM check with the same number of calls.
- **Empirical:** the strongest candidate, namely how often value-preserving errors occur in this setting.
- **Dataset:** plausible, if built from redistributable text and validated by bilingual annotators.
- **Application:** possible, but not enough for a full paper.

## 4. Strongest argument against publishing

> Number errors are already studied, and modern metrics detect them. The remaining relational errors may be so rare in current LLM output that the paper must rely on synthetic errors, which ACES and DEMETR already provide. The architecture joins known parts: a MeasEval-style schema, an LLM judge, and gated correction as in TRIVE. The verifier depends on entity extraction, where even human annotators agree only moderately. A single prompt asking a strong LLM to check the quantities may do as well at lower cost. Changing the language pair does not repair any of this.

The pilot must be able to confirm this argument, not only refute it.

## 5. Preliminary recommendation

**CONDITIONAL GO, for a narrower paper.** See `NOVELTY_DECISION.md`. Conditions:

1. AMART is read in full and does not already cover quantity relations.
2. The pilot finds value-preserving errors in natural LLM output at a rate that supports analysis.
3. A direct LLM check does not already detect nearly all of them.
4. A bilingual annotator and a usable data source are confirmed.

If condition 2 or 3 fails, the recommendation becomes NO-GO for the system paper.
