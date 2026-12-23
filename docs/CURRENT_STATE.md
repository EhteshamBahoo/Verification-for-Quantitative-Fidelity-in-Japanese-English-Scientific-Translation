# Current state

Updated 2026-12-24. **Task 00 complete. Task 01 drafted, blocked on the AMART paper.** No experiments run, no models or datasets downloaded, no system code written.

## Verified facts

**Environment**
- Mac: Apple M4, 24 GB memory, 533 GB free, Git 2.50.1, `uv` installed. System Python is 3.15.2; Python 3.11 is not on the path. Local Ollama has only `qwen2.5:7b` (Q4_K_M).
- Owl (read-only check): RTX PRO 6000 Blackwell Max-Q, 97,887 MiB. **59,395 MiB was already in use.** `/home` is 92% full with **37 GB free**. Python 3.10.12.
- Owl's Ollama models: `gpt-oss:20b`, `gpt-oss:20b-131072`, `nemotron-3-nano`, `deepseek-r1:70b` (42.5 GB), `llama3` (Q4_0).
- Owl did not respond through the `Owl` SSH alias from the current network; `Global-Owl` worked.

**ASPEC-JE** ([corpus page](https://jipsti.jst.go.jp/aspec/), [terms](https://jipsti.jst.go.jp/aspec/terms_en.html); the Japanese terms prevail)
- Free of charge, by application form. JST says review may take a few days.
- Use is limited to the purpose stated in the application and to the users listed on it.
- Data may not be provided to third parties, and must be stored securely.
- The licence ends on the last day of the fiscal year (March 31). Extension requires notice at least one month earlier. At expiry all data must be destroyed and a written report sent to JST.
- Splits: train 3,008,500; dev 1,790; devtest 1,784; test 1,812 sentence pairs.
- Sentence pairs were aligned automatically from comparable abstracts, so references are not always exact translations.

**ParaNatCom, a possible open alternative** ([page](https://www2.nict.go.jp/astrec-att/member/mutiyama/paranatcom/index.html))
- Nature Communications abstracts, 2014-2017, with Japanese translations by three agencies. The readme states CC BY 4.0 for the dataset. Not downloaded; size in sentences not checked.
- Two drawbacks: the Japanese is itself translated from English, and models may have memorised the public English originals.

**Venues** ([ACL 2027 call](https://www.aclweb.org/portal/content/acl-2027-first-call-papers), [ARR dates](https://aclrollingreview.org/dates))
- ACL 2027 is in Kyoto, August 17-22, 2027. Its submission deadline is **January 4, 2027**, before our experiments would start.
- No later 2027 ARR cycle was listed on 2026-12-24.
- ARR guarantees review only to submissions with a qualified service contributor.

**Literature:** see `LITERATURE_REVIEW.md` and `NOVELTY_MATRIX.md`.

## Unverified assumptions

1. Value-preserving errors occur often enough in current LLM output to study.
2. Claims can be extracted from Japanese and English reliably enough to compare.
3. The verifier and the reviewer fail on different cases.
4. A bilingual annotator has roughly 40 or more hours available.
5. ASPEC contains enough suitable sentences, and models have not memorised them. It has been public for years, so contamination is plausible.
6. Suitable multilingual models fit Owl's free disk and memory.
7. AMART does not address quantities. Only secondary descriptions have been seen.

## Unresolved questions

- Does JST allow a student to apply, corpus sentences to be quoted in a paper, and translations or annotations to be released? The terms do not answer these directly.
- Is ParaNatCom acceptable despite its translated Japanese? Can some originally Japanese CC BY text be added from J-STAGE? Licences there vary and have not been checked.
- Which venue does February 28 serve?

## Decisions needed from the supervisor

| # | Decision | Recommendation |
|---|---|---|
| 1 | Main contribution: error study and benchmark, or mediator system | Error study and benchmark; mediator as an optional ablation |
| 2 | Venue and paper type | Choose now; it determines length and deadline |
| 3 | Who applies to JST, and which users are listed | Supervisor or lab as applicant, if JST requires or prefers it |
| 4 | Data source for the released benchmark | ParaNatCom or other openly licensed text; ASPEC for internal analysis only |
| 5 | Bilingual annotators, their hours and any payment | Confirm before the study is sized |
| 6 | Whether ethical review is needed | Ask the university before annotation starts |
| 7 | Use of Owl: GPU schedule and disk space for models | Agree with the other users first |
| 8 | Stopping rule if the pilot fails | Agree it before the pilot |

## Next steps

1. **Blocked:** read AMART in full (PDF needed) and finalise `NOVELTY_DECISION.md`.
2. **Needs approval:** Task 02, drafting `PILOT_PROTOCOL.md` and `DATA_MANAGEMENT.md`. Documents only.
