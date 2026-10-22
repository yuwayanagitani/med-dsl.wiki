# MedDSL (working title)

**A research project on medical code systems that tolerate change.**

Medical codes are revised, split, deprecated and replaced, while the records written with them must stay interpretable for decades. MedDSL asks what a code system would need in order to absorb such changes — new concepts, corrected knowledge, new kinds of meaning, new software and AI — *without silently changing what existing records mean*, and it tries to answer with small, falsifiable experiments rather than assertions.

The long-term goal is a code system that tolerates change *in principle*. That is a direction that sets requirements, not a claim: no finite experiment here is treated as a guarantee about unknown future changes.

> **Please read this first**
> - This is an early research prototype. It is **not** for diagnosis, treatment or insurance billing.
> - Everything reported here was checked **by the author side only**. There has been **no independent review**. Much of the writing and code was produced with an AI assistant under the author's direction (see [How the work was done](How-the-Work-Was-Done)).
> - All examples are fictional. No patient data is included.
> - The repository is **view-only, all rights reserved** (see [Reading guide and rights](Reading-Guide-and-Rights)).

## Status at a glance (as of 2026-10-22)

| Aspect | State |
| --- | --- |
| Stage | Research prototype in Python with JSON input and output. The repository history starts on 2026-10-18 |
| Implemented (internally verified) | Stage P0 (22 acceptance cases), stage P1 (20 conditions) and stage P2: 25 extension declarations with 351 proof obligations, about 1,700 fictional example files, 802 unit tests |
| Tried on real data | Version-update audit of two monthly releases of the RxNorm Current Prescribable Content (81,468 concepts in the older release), plus a query of the RxNorm API for 170 concepts missing from the newer release |
| Not established | Independent review; a general preservation test; a whole code system; a converter; real mapping tables; any proof of long-term tolerance; clinical usefulness; FHIR conformance |
| Language | Detailed documents (113 research notes) are in Japanese. These wiki pages are an English summary |

## Pages

1. [Problem and goal](Problem-and-Goal) — what is being asked, the kinds of change considered, the research questions
2. [Approach](Approach) — the design choices, the extension contract and the way each capability is studied
3. [Results so far](Results-So-Far) — what was built, selected findings (including failed predictions), the real-data pilot
4. [Limits and open questions](Limits-and-Open-Questions) — what is *not* shown and where outside expertise would help
5. [How the work was done](How-the-Work-Was-Done) — authorship, AI assistance, verification practice, sources
6. [Reading guide and rights](Reading-Guide-and-Rights) — where to start in the repository, how to run it, terms of use

## A 20-minute path for a prospective supervisor

1. [Problem and goal](Problem-and-Goal) and [Limits and open questions](Limits-and-Open-Questions) of this wiki.
2. [Vision and design principles](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/vision.md) (Japanese) — the purpose hierarchy and what counts as evidence.
3. [Extension design principles, draft](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/49-extension-principles.md) (Japanese) — what the experiments suggest, with hypotheses and ways to refute them.
4. [Results of the real-data audit](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/84-p2-u-results.md) (Japanese) — predictions fixed before the run, and the ones that failed.

Repository: https://github.com/yuwayanagitani/med-dsl
