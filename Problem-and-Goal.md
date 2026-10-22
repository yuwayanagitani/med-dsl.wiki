# Problem and goal

## The problem

Clinical records outlive the systems and the code versions that produced them. Meanwhile medical knowledge is corrected, categories are split or merged, codes are retired, regulations differ by country and purpose, and software — now including AI — keeps changing. Migration tools between two code systems or two versions address one pair at a time. They do not by themselves give a principled account of **what must stay stable, what may change, and what information is lost or added when something changes**.

MedDSL treats this as a design question for the code system itself. Migration support and "semantic diff" auditing are used as *intermediate* experiments to test a design; a working converter would not count as reaching the goal.

## Goal hierarchy

| Level | Aim |
| --- | --- |
| Final goal | Establish a medical code system that tolerates change in principle |
| Foundational research | Define what counts as change and what must be preserved; design the mechanisms for representation, meaning, extension and compatibility |
| Intermediate goal | Test the design through existing code systems: migration support and audits of what is preserved, lost or added between versions |
| Applications | A thin clinical library that separates clinicians' operations from the back-end systems (records, billing, classifications); information organized so that AI and humans can share it |

The applications are considered from the start of the design, because they constrain it — for example, clinicians should never have to handle raw codes or a DSL — but they are not implemented as products. Details: [vision](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/vision.md) (Japanese).

## Kinds of change considered

The baseline study ([change model](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/02b-change-model.md), Japanese) distinguishes eight kinds of change, each with its own question about what must be preserved:

| ID | Change | Example |
| --- | --- | --- |
| C1 | Display or notation | another name, translation, screen layout |
| C2 | Adding a concept within the existing expressive power | a new disease subtype or drug |
| C3 | Adding attributes, relations or constraints | specimen, method, route, multi-participant procedures |
| C4 | Adding a domain, purpose or region | accounting or research classification next to clinical findings |
| C5 | Revising definitions or knowledge | splitting a concept, withdrawing a subsumption |
| C6 | Changing an individual assertion or record | suspected → confirmed, later negation, correction, disagreement |
| C7 | Changing the expressive power itself | new temporal operators, probabilistic claims |
| C8 | Changing the core, implementation or external connections | parser, reasoner, record or billing systems |

The study also lists candidate invariants, three design alternatives and 14 worked cases and counterexamples.

## Research questions (as framed in this project)

1. **What should "tolerating change" mean?** For each kind of change, which properties must be preserved and which may legitimately change (for example, a corrected definition versus a preserved old assertion)?
2. **Which representation and extension mechanism can absorb new concepts, relations and even new kinds of meaning without silently altering what existing records mean?**
3. **What can be guaranteed by derivation under stated assumptions, what only by finite checking, and where do guarantees stop?** (A recurring example: two extensions that are each safe may not be safe together.)
4. **How can AI-generated candidates be kept distinguishable from information confirmed by a person, and how can the requirements of an output target be checked against what was actually recorded — without guessing the missing information?**

## Non-goals

- Not a general converter between code systems, and not a claim of coverage of any code system.
- Not clinical decision support; syntactic or structural validity is never presented as medical validity.
- No claim of conformance to FHIR or any other external standard.
- Mapping information is never invented: unknown attributes stay unknown, and "cannot be compared" is never reported as "no difference".
