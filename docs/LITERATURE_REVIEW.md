# Literature review

Status: initial search, 2026-12-24. **This is not the full Phase 1 review.**

Access levels: **Full** = whole text read. **Passages** = full text obtained, but only the relevant sections read. **Abstract** = abstract only. **Secondary** = known only through search summaries or metadata.

"Not checked" means the information was not looked for or not seen. It does not mean the paper lacks it.

## 1. Seed papers

| Paper | Access | Languages | Relevant content | Overlap |
|---|---|---|---|---|
| Tang et al. 2025, `tang2025numerical` | Full (HTML) | ZH-EN, EN-ZH | Ten number types; 4,930 items (Table II). Large units are hardest: average pass rates 81.9% EN-ZH and 78.0% ZH-EN. Post-editing extracts number pairs with an LLM and converts them by rule (section III-B, Table V). No category for physical units, comparators or entity links | High on numbers; none on relations |
| AMART 2026, `li2026amart` | **Secondary.** Publisher page refused access; no open copy found | Not known | Search summaries describe agents at sentence, chunk and word level, with a second reflective stage run only when errors are detected | Potentially high. **Must be read in full** |
| TRIVE 2026, `yang2026trive` | Passages | Seven, including Japanese | Corrects only if rule checks fail or the LLM score is below 85; at most 2 iterations (section 3). Its rules check line breaks, tags, JSON, repetition and length, not quantities | High on conditional correction |
| Briva-Iglesias 2025, `brivaiglesias2025agents` | Passages | Includes EN-ES | Translator, adequacy, fluency and editor agents; legal-domain pilot; mentions number and currency formatting | Medium on agents |
| ACES 2022, `amrhein2022aces` | Passages | Many, including JA-EN for number items | Number edits at three difficulty levels (5.3.2); unit conversion using quantulum3 and Pint (5.3.3); swapped assignment such as year-city pairs (5.4) | High for Dataset B |
| MeasEval 2021, `harper2021measeval` | Passages | English | Quantity, unit, modifier, measured entity, property, qualifier and three relations. Alpha: quantity 0.943, entity 0.546, qualifier 0.334 (Table 1). Best system F1 for entity: 0.437 (Table 2) | High for the claim schema |
| xCOMET 2024, `guerreiro2024xcomet` | Passages | Trained on 36 pairs (DA data) | Error spans with severity. Number mismatches are among the errors most easily identified (pp. 987-988) | Strong baseline for value errors |
| Pielka et al. 2025, `pielka2025financial` | Abstract (Crossref) | DE-EN | Heuristic matching, then a trained error detector on sentence pairs. Small tuned models beat GPT-4 on this task. Whether it targets numbers is not stated in the abstract | Medium; needs full text |
| AIDA Agents 2026, `dirosa2026aida` | Passages (2 pages) | EN to 11 languages | Translators, an arbiter/rater, a post-editor and a re-rater. The first arbiter runs only when there are several candidates (section 2) | Medium on adjudication |
| TransAgents 2025, `wu2025transagents` | Passages | Literary; ZH-EN and others | Role-based company simulation with bounded iteration and early stopping. The paper's actual title is "(Perhaps) Beyond Human Translation..." | Low |

## 2. Additional papers found

| Paper | Access | Why it matters |
|---|---|---|
| Beesetty 2026, `beesetty2026taxonomies` | Passages | **Closest statement of the gap.** Translated maths items lost an attribute tied to a quantity while number sets stayed identical; "no automated method for this defect class" (p. 8). Single-author preprint; the finding is incidental to its main topic |
| MeasHalu 2026, `huang2026meashalu` | Passages | Classifies LLM errors over quantities, units, modifiers and relations in scientific text. English extraction, not translation |
| CEF 2026, `raha2026cef` | Passages | Cross-checks source and translation through generated questions. On translation, it aligned with 78.4% of human-marked semantic errors in the WMT25 EN-JA data (Table 3). Its high relation score (35 of 38, Table 4) comes from summarisation, not translation |
| AskQE 2025, `ki2025askqe` | Passages | Question answering to detect critical MT errors, including biomedical data. Language pairs are from English |
| Wang et al. 2021, `wang2021numerical` | Passages | Behavioural tests of number translation: integers, decimals, numerals, separators. Reports unit errors |
| Kaye 2026, `kaye2026localisation` | Passages | EN-DE number, date and time formatting; extends Tang et al. |
| CHI 2026, `katwe2026chi` | Passages | Entity, relation and quantity scores for summaries. English only; cross-lingual use is listed as future work |
| M-MAD 2025, `feng2025mmad` | Passages | Debate with a consensus check, then a final judge. Evaluation only, no correction |
| MAATS 2025, `wang2025maats` | Passages | Category-specific evaluators and an editor that resolves conflicts by severity. Includes Japanese |
| MQM-APE 2024, `lu2024mqmape` | Passages | Keeps only errors whose correction improves quality, using a pairwise verifier |
| DEMETR 2022, `karpinska2022demetr` | Passages | Includes an incorrect-number perturbation; Japanese is among its ten source languages |
| 岩國 et al. 2025, `iwakuni2025word` (romanisation of the name unconfirmed) | Abstract | EN-JA financial text with altered numbers and names; xCOMET tends to over-flag correct tokens. Non-reviewed technical report |

## 3. Search log

- English and Japanese web searches on number translation, quantity-entity errors, QA-based MT evaluation, debate and adjudication, ASPEC with LLMs, and Japanese quantity expressions.
- Semantic Scholar citations: Wang et al. 2021 (13 found) and AMART (3 found). The query for Tang et al. was rate-limited and must be repeated.
- **Not done:** CiNii, J-STAGE, IEEE and ACM database searches; systematic backward citation search.

No paper measuring value-preserving quantitative errors in Japanese-English scientific translation was found. **This is absence of evidence from a limited search, not proof of a gap.**

## 4. Record template

```
Key:                     Title / authors / year / venue:
DOI or official URL:     Peer-reviewed or preprint:
Access level:            Date read:
Research problem:        Language pairs:
Dataset and size:        Error categories:
Model architecture:      Verification method:
Conflict resolution:     Correction method and limit:
Metrics:                 Main results (with table):
Limitations (stated):    Limitations (ours):
Overlap with proposal:   Supporting page/section/table:
```
