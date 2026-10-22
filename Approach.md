# Approach

## Design choices

After comparing three candidate designs — **A**: a fixed base language with domain definitions; **B**: an extensible meta-model for semantics; **C**: a revisable core with meaning hand-over ([model study](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/05-model-study.md), Japanese) — the project selected, for research purposes, a division of responsibility **by kind of update**:

- an ordinary extension adds **definitions** (with pinned dependency versions);
- adding a new **kind of meaning** requires an explicit semantic module with its own contract;
- revising the **core** requires a meaning hand-over contract.

The base model rests on immutable definition references; a separation of concepts from individual events and assertions; role-structured relations; and context, provenance and use-specific adoption decisions.

```mermaid
flowchart TD
    A["Immutable definition references"] --> B["Pinned definitions and dependency versions"]
    B --> C["Versioned semantic profiles"]
    D["Input from a clinical library or AI"] --> E["Role-structured events and context-qualified assertions"]
    E --> F["Interpretation and use-specific adoption decisions"]
    C --> F
    F --> G["Queries, validation, external mappings"]
    H["Contracts for extension and core revision"] --> B
    H --> C
```

First-order logic is the first candidate for a formal semantic profile; the fragment that is actually executed is restricted separately. The grammar, storage format and reasoner are **undecided**.

## Commitments that shape every experiment

- **Keep the original information.** Input code, system, version, purpose and source are retained and kept apart from anything derived.
- **Humans and AI share evidence.** Observation, clinical judgement, mechanical derivation, AI-generated candidates and human confirmation are distinguished; the shared meaning does not depend on a particular AI model.
- **Trace added information.** Making existing information explicit, adding it from auxiliary information, and adding it without evidence are different things.
- **Report the limits of a mapping.** Exact, broader, narrower, partial overlap, several candidates, no mapping — and "cannot be compared", which is never treated as "no difference".
- **Keep clinical context independent.** Suspicion, negation, history, family history, time and subject are separate from the concept.
- **Separate syntax from meaning.** Type checks do not establish medical validity.
- **Keep external terminologies apart** from the core, with their terms of use tracked in a ledger.
- **Unknown means stop and report.** A consumer that cannot read a new meaning stops and says so; nothing is silently reinterpreted.

## The extension contract

Each new semantic capability is added as an *extension* and must say, in a declaration, what it adds and what it promises. Looking back over the first eight capabilities, seven fields recur (they were extracted afterwards, not assumed in advance):

| Field | What the extension must state |
| --- | --- |
| Premise | what it adds to older meaning, and what it deliberately does not |
| Version | which profile, native specification and dependency versions it is relative to (fixed by hash) |
| Subject of confirmation | what a human confirmation binds |
| Selection of information | which records are used, at which time, under which correction and conflict rules |
| Questions | which questions it can answer, the answer types, and what is out of scope |
| Retained / lost / added | what is kept, what is separated or lost, what is newly added |
| Resources and stopping | cost accounting, reservation, treatment of unfinished work, scope of any certification |

A declaration lists **proof obligations**, each with an evidence strength — *checked against a template*, *derived by hand*, or *finite check* — and guard examples that must fail. A registry checks that declarations are registered, do not interfere with older behaviour, and name what must be re-verified when something they depend on changes. Of the 351 obligations declared so far, 219 are checked against a native template, 8 are derived by hand and 124 rest on finite checks. No obligation is backed by a machine-checked proof, and no hand derivation has been reviewed independently.

## How each capability is studied

Each capability follows the same pattern, in order:

1. **Design note** with predictions and counterexamples written *before* implementation.
2. **Hand-specified expected results** derived from the design, never generated from the implementation's output.
3. **Implementation** as a native module with a specification fixed by hash.
4. **An independent oracle** — a second computation written separately (by the same author) — compared against the implementation over exhaustive enumerations, seeded random inputs and budget sweeps.
5. **Mutation testing**: deliberate meaning-changing edits to the source, each of which should be caught.
6. **Registration** of the extension, then **re-verification** of what it affects, with baselines of earlier behaviour locked by a hash manifest.
7. **A results note** that records what held, what failed (including failed predictions), and what remains unverified.

The cost of a change to the core model is also measured: in stages P2-r and P2-s, adding an optional field and then making it mandatory were carried out as version updates, and the effect on earlier inputs was counted.
