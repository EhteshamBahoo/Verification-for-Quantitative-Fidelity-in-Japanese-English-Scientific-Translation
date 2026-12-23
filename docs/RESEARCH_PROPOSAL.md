# Preliminary research proposal

Status: draft for supervisor discussion, 2026-12-24. Nothing here has been tested.
Labels: **[F]** verified fact with a source, **[A]** assumption, **[H]** hypothesis, **[P]** proposed decision. Citation keys refer to `literature/references.bib`.

## 1. Problem

A translation can keep every number and still misstate the science: values attached to the wrong entity, "at least" turned into "at most", or "reduced by 30%" turned into "reduced to 30%". We call these **value-preserving quantitative errors**. Checking that the same numbers appear on both sides cannot detect them.

## 2. What is already known

- **[F]** Number mistranslation in MT is an established topic (`wang2021numerical`, `tang2025numerical`).
- **[F]** xCOMET's authors report that number mismatches are among the errors it identifies most easily (`guerreiro2024xcomet`, pp. 987-988). Plain value substitution is therefore a weak target.
- **[F]** ACES includes number, unit-conversion and swapped-assignment items (`amrhein2022aces`, sections 5.3.2, 5.3.3, 5.4).
- **[F]** Schemas linking quantities to entities, properties and qualifiers exist for English scientific text (`harper2021measeval`), and a 2026 paper classifies LLM extraction errors over them (`huang2026meashalu`).
- **[F]** A 2026 preprint describes translated maths items that lost an attribute attached to a quantity while all numbers matched. Its author tried two extensions and reports "no automated method for this defect class" (`beesetty2026taxonomies`, p. 8). The affected languages were Bengali and Chinese, not Japanese.

## 3. Research questions

Original questions, unchanged and still provisional:

- **RQ1.** What types of quantitative semantic errors occur in LLM-generated Japanese-English scientific translations, and how often?
- **RQ2.** Can structured quantitative verification detect errors that numerical matching or general-purpose evaluation misses?
- **RQ3.** Can selective evidence-grounded mediation improve quantitative fidelity over simpler verification and correction, without excessive overhead or unnecessary edits?

**[P] Suggested adjustment, for approval:** centre the paper on RQ1 and RQ2, restricted to value-preserving errors. Treat RQ3 as an ablation, or drop it. Reasons are in section 5.

## 4. Provisional method

1. **Translator:** an LLM translates Japanese to English.
2. **Structured verifier:** extracts claims (entity, property, value, unit, comparator, condition, span, status) from both sides, normalises them and compares them with deterministic code.
3. **Independent reviewer:** an LLM judges fidelity without seeing the verifier's verdict.
4. **Selective mediator:** called on disagreement, detected error or ambiguity; at most one correction, then reverification.

**[H]** The verifier and reviewer make sufficiently different errors for their disagreement to be informative. The pilot must test this first, because the mediator has no purpose without it.

Baselines: B0 unmodified; B1 normalised number matching; B2 direct LLM check and correction; B3 structured verification without mediation; B4 with mediation. Also xCOMET and, **[P]**, a question-answering method such as AskQE, plus a control with the same number of LLM calls as B4.

## 5. Main weaknesses

1. **The mediator is weakly novel.** TRIVE already gates correction on rule checks plus an LLM score, for at most two rounds (`yang2026trive`, section 3). M-MAD already combines consensus checking with a final judge (`feng2025mmad`).
2. **RQ3 is probably underpowered.** B3 and B4 differ only on mediated cases. If 2% of 400 sentences contain a relevant error **[A]**, that is about 8 errors per model, too few to separate two correction methods.
3. **Extraction may be the bottleneck.** On MeasEval, human agreement (Krippendorff's alpha) was 0.943 for quantities but 0.546 for measured entities and 0.334 for qualifiers (`harper2021measeval`, Table 1). Entity links are exactly what the verifier depends on. Newer extractors may do better: Quinex reports 82% F1 for entities in English (`gopfert2026quinex`, abstract). Japanese performance is unknown.
4. **Language pair alone is not novelty.** Japanese-English supports an empirical or dataset contribution, not a methodological one.
5. **ASPEC-JE references are not a gold standard.** The corpus was aligned automatically from comparable abstracts. The authors' own low-similarity example renders "about the 22nd day" as "in 3 weeks" (`nakazawa2016aspec`, p. 2205 and Figure 1).

6. **Errors may be rare.** SALTED flagged only 11-96 numerical-value errors per 100,000 news sentences per system (`raunak2022salted`, Table 5). The pilot must therefore select quantity-dense sentences.
7. **A close system exists.** SIF 2.0 already inspects numbers and units in technical translation, with bounded repair and escalation (`kuzmenko2026sif`).

## 6. Possible contributions

| Type | Candidate | Preliminary view |
|---|---|---|
| Empirical | Rate and types of value-preserving errors in Japanese-English scientific LLM translation | Most defensible, if errors occur often enough |
| Dataset | Bilingual-validated challenge set for value-preserving errors | Defensible; must be built from redistributable text |
| Methodological | Cross-lingual claim-level comparison | Possible; must beat a direct LLM check at equal cost |
| Methodological | Selective mediator | Weak |
| Application | Use in Pranslate | Outside the core paper |

## 7. Feasibility gate

A pilot of about 100 sentences and two or three models comes before any system development. Numerical acceptance criteria will be set in the pilot protocol, before any output is seen. A constraint to plan around: if 0 errors are found in 100 independent sentences, the 95% upper bound on the rate is still about 3%, so the pilot can show that errors are common but cannot show that they are absent.
