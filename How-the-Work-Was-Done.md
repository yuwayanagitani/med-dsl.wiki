# How the work was done

This page is about provenance and method, so that the results elsewhere in this wiki can be weighed correctly.

## Authorship and AI assistance

The project is carried out by one person, the repository owner, together with an AI coding assistant (Claude, from Anthropic).

- **The owner** sets the goals and the scope, chooses between options and approves each step. These decisions are recorded in the repository as dated "user decisions" (for example, the policy on independent review of 2026-10-20 and the licensing decision of 2026-10-22).
- **The assistant** drafted the research notes, the implementation, the tests and the internal reviews under those instructions. Some commits (36 of 75) carry a `Co-Authored-By` trailer; the trailer was not applied to every commit, so the history alone does not show how much each part owes to the assistant.
- **Consequently**, every check in this project is author-side. The internal review run (AI-001) was performed by the same AI agent as adjudicator, finder and reviewer; it is documented as an internal run and is **not** an independent review ([record](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/17-internal-run-ai-001.md), Japanese).

The git history is public. The first commit is dated 2026-10-18, and the history reaches 75 commits by 2026-10-22; the work proceeded quickly with AI assistance.

## Verification practice

- **Predictions and counterexamples first.** Each stage's design note states predictions and counterexamples before the implementation exists; the results note reports which held and which failed.
- **Expected results are hand-specified** from the design and are never produced from the implementation's output.
- **A separate oracle** recomputes results for comparison. It is written by the same author, so a shared misreading of the specification is possible; this is listed as an open risk.
- **Mutation testing** with deliberate source edits, including their misses.
- **Locked baselines.** Earlier behaviour is fixed by a hash manifest, and every new stage has to leave it unchanged or declare the change.
- **Two Python versions** (3.14 and 3.11) for the later stages.
- **Separation of claims.** Documents distinguish what is formalized, what is demonstrated on finite examples, and what is unresolved; fictional examples are never mixed with real data.

## External sources

External material (specifications and terminology releases) is handled through a ledger of 22 entries giving publisher, version, retrieval time, SHA-256 of what was retrieved, the role in the project, and the pages stating the terms of use ([ledger](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/03-materials.json), [data-access decisions](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/03-data-access.md)). Retrieved data is kept out of the repository. Publishing a specification page, retrieving data, using it to develop an own system and sharing derivatives are treated as separate permissions, and material whose conditions are unresolved (for example WHO ICD-11 content, LOINC, SNOMED CT) has not been imported.

The real-data pilot used the two RxNorm CPC release files obtained from the National Library of Medicine, and the RxNorm API for 170 concepts at no more than 5 requests per second. Both are described in [Results so far](Results-So-Far).

## Independent review policy

The repository does not seek an independent reviewer. On 2026-10-20 the owner decided to proceed as author-side research, implementation and internal verification. Should an independent reviewer be introduced later, the plan is a separate English-language repository started from the then-current material at gate G0 ([policy](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/29-review-repository-policy.md), Japanese). Until then the flags `independent_review` and `evaluation_frozen` stay false in the project's records, and internal results are never described as independently confirmed.
