# Results so far

All results are from **author-side (internal) verification**; none has been independently reviewed. Counts are as of 2026-10-22. Examples use fictional vocabularies, units and policies unless stated otherwise.

## What was built

| Stage | What it covers | Scale |
| --- | --- | --- |
| P0 | Role-structured facts, definitions and entailment over a closed fragment; assertions with confirmation, time and correction; stopping on unknown capabilities; comparison of supporting bindings before and after a change | 22 acceptance cases, 37 JSON examples |
| P1 | Typed finite forecasts, reification of relations into events with the original history kept, countermodels for model coverage, certification of limited compositions | 20 conditions, 80 JSON examples, 417 required paths |
| P2 | The extension contract and the capabilities added through it (below) | 25 declarations, 351 obligations, 533 guard examples |

Across all stages: 802 unit tests in four suites; the later stages were run on Python 3.14 and 3.11. P2 capabilities, each added through the contract in [Approach](Approach):

| Stage | Capability |
| --- | --- |
| P2-b | Splitting a concept: returns a candidate set and an information request, and never converts into the old state |
| P2-c | Using several splits together: preservation decided exhaustively when they share symbols (unary predicates) |
| P2-e | Assertions with validity periods; reference time kept apart from target period; corrections limited to a period |
| P2-f | Quantities with units: exact rational and interval conversion and comparison |
| P2-g | Measurement records bound to a human confirmation of their *content*; corrections; context |
| P2-h | Typed display projection (rounding): which questions are still answerable from the display alone |
| P2-i, P2-j | Period-valued quantities, and their display |
| P2-k | Refining a record whose period is unknown, without erasing the original |
| P2-l | A version-update procedure, demonstrated by revising a unit table |
| P2-m | Longitudinal comparison of two measurements of the same slot (arithmetic relations only) |
| P2-n | Declaring inheritance between extensions |
| P2-o | A thin clinical-library layer: record, confirm and correct, then diagnose whether the requirements declared by an output target are met |
| P2-p | Whether a satisfied output can be expressed in a target structure (structure read from fetched FHIR R5 pages) without rounding, closing or filling in |
| P2-q | Observation status and code mapping and Provenance output, chosen by the *caller's declaration* rather than by the library |
| P2-r, P2-s | A core change measured as a version update: an optional field, then a mandatory one |
| P2-t | Provenance activity coding and the revision entity |
| P2-u | A terminology version-update audit, applied to real data (below) |

## Selected findings

These were stated as predictions or counterexamples in the design notes before the code was written, and then checked.

1. **Individually safe extensions can be unsafe together.** Two definition additions can each extend every old model, yet their combination adds a conclusion about old terms. The preservation of combined splits is decided exhaustively for up to four splits and ten symbols; this is not a general test. ([case K04](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/04-cases.md), [P2-c results](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/26-p2-c-results.md))
2. **A display can lose the distinction a question needs.** 1.21 and 1.24 round to the same display, but differ on "at least 1.22". Retrieving the original from an attachment is not the same as the display preserving the distinction. ([P2-h results](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/42-p2-h-results.md))
3. **Correcting a whole claim and then narrowing to a period erases the part outside the period.** A correction limited to a period is a different policy, so time and measurement had to be combined in a dedicated extension rather than by composing the existing ones. ([P2-i results](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/45-p2-i-results.md))
4. **Making a field mandatory did not silently reinterpret old inputs.** Of 762 old inputs, 703 were rejected by their version pin, 59 were identical and 0 changed meaning; unknown values must be written explicitly as `unknown` rather than inferred. ([P2-s results](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/78-p2-s-results.md))
5. **A confirmed correction whose corrector is unknown cannot carry a revision relation**, because the corresponding Provenance field is required. The case is reported as its own state instead of being filled in. ([P2-t results](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/81-p2-t-results.md))
6. **Absence from a release is not retirement** (real data, below).

Across these experiments the same kinds of obligation recurred (pinning versions, binding confirmation to content, separating record time from target time, never resurrecting corrected records, preserving unknowns, accounting for resources, not promoting AI-derived content to clinical claims); only the capability-specific meaning changed. This is an observation from a small number of cases, recorded as a hypothesis in the [design-principles draft](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/49-extension-principles.md), not as a result.

## Real-data pilot: two monthly releases of RxNorm CPC

The audit takes the concepts of an older release and reports, for each, whether it continues in the newer release and how its names, relations and attributes differ. Continuity means only that the same (source, identifier) is present; successors are never guessed. The classification of attributes (definitional versus administrative) is a **declared policy**, the author's assumption; undeclared attributes become requests for information.

Releases: RxNorm Current Prescribable Content of 2026-09-08 and 2026-10-05 (RxNorm is a product of the U.S. National Library of Medicine; see [rights](Reading-Guide-and-Rights)).

| Result | Value |
| --- | --- |
| Concepts in the older release | 81,468 |
| Continuing in the newer release | 81,298 |
| — with no difference in names, relations or attributes | 79,699 (98.0%) |
| — differing only in an administrative attribute (NDC) | 1,229 |
| — changed (definitional attributes and/or relations) | 370 |
| Missing from the newer release | 170 |
| New in the newer release | 322 |

Every difference in relations was tied to a concept entering or leaving the release. The 170 missing concepts were then queried through the RxNorm API (the full release, which carries official history files, needs a personal UMLS licence and has not been acquired): **70 (41.2%) are still active in RxNorm** and only fell outside the CPC's scope, **100 (58.8%) are obsolete**, and **none has a designated replacement**. Absence from the CPC therefore is not evidence of retirement, and the audit's refusal to name a successor agrees with RxNorm's own state for this month. This is one pair of months only. Raw data and responses are not in the repository; the documents hold aggregates. ([results](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/84-p2-u-results.md), [API query](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/85-p2-u-api-query.md))

## Failed predictions and misses

Predictions were fixed before each run, and the misses are recorded rather than adjusted:

- The expectation that a notable share of the 170 missing concepts would be *remapped* to a replacement was wrong (0 of 170).
- Two predicted ranges for the number of changed concepts mixed up rows and concepts, and an inference about how a policy change would affect the result was wrong.
- A hand-specified table in one stage had an error that only appeared when it was expanded; mutation testing of a checker found three missed mutants; one mutant escaped in the audit stage and a case was added afterwards (documented as such).

These show the value of recording predictions, and also the limit of checks written by one author (see [Limits and open questions](Limits-and-Open-Questions)).
