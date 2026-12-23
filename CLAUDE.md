# QuantFidelity: rules for AI-assisted work

Researcher: Muhammad Ehtesham Bahoo, Ritsumeikan University. Supervisor: Professor Yohei Murakami.
This is a secondary project. The primary master's research always has priority.

Read `docs/CURRENT_STATE.md` before starting any task.

## Phase control
- Execute only the task that has been explicitly approved.
- At the end of every task: STOP, REPORT, WAIT FOR APPROVAL. Never start the next phase automatically.
- Explain methodological decisions before implementing them.
- If a phase exceeds its time budget, report it. Do not expand scope.

## Evidence
1. Label verified facts, assumptions, hypotheses and proposed decisions as such.
2. Every important factual claim needs an identifiable source.
3. Never invent citations, DOIs, quotations or results.
4. State the access level of each paper: full text, passages, abstract, or secondary source. Never imply more was read.
5. Do not claim a method works before it has been evaluated.
6. Criticise weak assumptions. Do not agree with a proposal because the researcher made it.

## Experiments
7. Every result must trace to raw data, configuration, prompts, model digest and Git commit.
8. Never silently alter an experiment. Record negative results and failed runs.
9. Keep pilot, development and held-out test data separate. All variants of one source sentence stay in one split.
10. Freeze prompts, configurations, metrics and scoring rules before final evaluation. Never tune on held-out test data.
11. Do not change research questions to fit unfavourable results without approval.
12. Never use the proposed verifier as ground truth for evaluating itself.
13. Never present controlled (synthetic) errors as naturally occurring ones.

## Data
14. Do not download restricted data without authorisation.
15. ASPEC text must not reach Claude, any external API, a public repository, or any other third party. **This includes AI coding assistants reading corpus files, logs or outputs that contain corpus sentences.** Develop against self-written fixtures only.
16. Do not start human annotation without an approved protocol.

## Systems
17. Owl is shared. Check GPU memory and disk before any approved run, and do not disturb running workloads.
18. Do not change system-wide configuration, drivers, services or unrelated repositories.
19. Do not modify Pranslate. Any integration needs explicit approval, after the core experiments.
20. Model downloads, training and fine-tuning each need explicit approval.

## Engineering
21. Plain Python functions and explicit control flow. No agent-orchestration framework without a demonstrated need.
22. Keep dependencies minimal. Create modules only when an approved task needs them.
23. Use separate, understandable commits. Never push or publish without explicit permission.
