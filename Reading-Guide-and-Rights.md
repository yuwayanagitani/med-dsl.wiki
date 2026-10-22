# Reading guide and rights

## Where to start in the repository

The detailed documents are written in Japanese. Repository: https://github.com/yuwayanagitani/med-dsl

| If you want to know | Read |
| --- | --- |
| The purpose, the goal hierarchy, what counts as evidence | [docs/vision.md](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/vision.md) |
| The design memo and the model | [docs/architecture.md](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/architecture.md) |
| The stages in order, with links to every design and result note | [docs/progress.md](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/progress.md) and [docs/roadmap.md](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/roadmap.md) |
| What the experiments suggest and how it could be refuted | [docs/research/49-extension-principles.md](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/49-extension-principles.md) |
| The kinds of change and the candidate invariants | [docs/research/02b-change-model.md](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/02b-change-model.md) |
| Comparison with existing approaches (FHIR ConceptMap, HAPI FHIR, ROBOT and others) | [docs/research/02-landscape.md](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/02-landscape.md) |
| The real-data audit and its predictions | [docs/research/84-p2-u-results.md](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/84-p2-u-results.md) |
| The neuro-symbolic and EDA analogies used to explain the application goals, and their limits | [docs/research/engineering-analogies.md](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/engineering-analogies.md) |

Most stages have three notes: a design (with predictions and counterexamples), a hand-specified list of cases and expectations, and a results note.

## Running it

The library under `src/` is Python with JSON input and output and uses only the standard library. From a clone of the repository:

```
PYTHONPATH=src python3 -m med_dsl --fixture examples/p0/definition-extension.json
python3 -m unittest discover -s tests
python3 -m unittest discover -s tests/p2
python3 scripts/research/check-extensions.py
python3 scripts/research/evaluate-p1-d.py --cli
```

The examples are fictional. The real-data tools (`scripts/research/audit-cpc-versions.py`, `query-rxnorm-history.py`) need the release files, which are not in the repository.

## Rights and terms of use

**View only; all rights reserved.** Copyright (c) 2026 yuwayanagitani.

- No licence is granted to use, copy, modify, distribute or sell any part of the repository or this wiki. A public open-source licence has deliberately not been adopted.
- While the repository is public on GitHub, GitHub's Terms of Service (section D.5) allow other GitHub users to view and fork it within GitHub's functionality. Nothing beyond that is granted.
- Third-party material (for example HL7 FHIR specifications and NLM's RxNorm) is not included and remains under its own terms; the notice above does not apply to it.
- No patient data or confidential master data is included.

RxNorm notice: This product uses publicly available data from the U.S. National Library of Medicine (NLM), National Institutes of Health, Department of Health and Human Services; NLM is not responsible for the product and does not endorse or recommend this or any other product.

Permission requests: please contact the repository owner via GitHub.
