# Limits and open questions

## What is *not* shown

- **Independent confirmation.** No one other than the author side has reviewed the designs, the expected results, the implementation or the derivations. The expected results are hand-specified by the author and are not a frozen, independently confirmed gold standard.
- **Long-term tolerance.** Finite experiments do not establish that the design tolerates unknown future changes. Success on a finite set of migration examples, or the preservation of unknown codes, would not prove permanence or semantic coverage either.
- **A general preservation test.** Certification is limited to known sufficient conditions (for example, questions that factor through a display, or unary-predicate splits within stated bounds). There is no decision procedure for arbitrary extensions.
- **A whole code system, a converter, real mapping tables.** The vocabularies in the examples are fictional and small. Only one real-data pilot exists (an audit of two monthly releases).
- **Clinical value.** There is no evidence yet that the approach reduces clinicians' burden, and the thin clinical library has no user interface and no LLM connection.
- **Conformance.** No claim is made that outputs conform to FHIR or to any other standard; structural checks against FHIR pages are an audit of the project's own concepts, not a conformance test.
- **Medical validity.** Syntactic or structural validity is kept separate from medical validity; a human confirmation in the model is a structural binding, not clinical authentication.

## Recorded hypotheses

The design-principles draft ([doc 49](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/49-extension-principles.md), Japanese) states hypotheses together with the evidence, possible counterexamples and an experiment that would refute each. In brief:

| Hypothesis | Gist |
| --- | --- |
| H1 | A new capability can be designed by stating seven fields (premise, version, subject of confirmation, selection, questions, retained/lost/added, resources) for each connection; the fields were extracted after the fact from the first eight capabilities |
| H2 | Most proof obligations recur across capabilities and could be templated; only the capability-specific meaning must be designed |
| H4 | Individual passes do not imply a semantic guarantee for the combination; combinations must be designed per connection |
| H5 | The class table of the contract is incomplete: new meanings keep revealing gaps |
| H6 | Finite checks written by the same author can miss misreadings of the specification and defects outside the chosen mutants |
| H7 | Corrections, refinements and retractions can always be handled as added information without erasing records (retraction itself is not yet implemented) |

## Open questions

Where outside expertise would help most:

1. **Formal foundations.** Which preservation properties can be stated and proved (rather than checked on finite inputs) for extension, combination and core revision? How do existing results on conservative extensions, ontology evolution and terminology versioning relate to the contract used here? (A survey is in the [landscape note](https://github.com/yuwayanagitani/med-dsl/blob/main/docs/research/02-landscape.md), Japanese.)
2. **Independent verification.** How should the expected results and derivations be reviewed and frozen? The project's policy (2026-10-20) is to proceed with author-side work and, if an independent reviewer is introduced, to start a separate English-language repository and take over the then-current material from gate G0; internal checks are never presented as independently confirmed.
3. **Evidence for clinical value.** How could one test, with clinicians and coding specialists, that separating clinical operations from output targets reduces work without hiding information loss?
4. **Falsifiable criteria for "tolerates change".** What would count as a convincing demonstration, and what as a refutation, of tolerance to changes that were not anticipated?
5. **Scope of real-data evaluation.** Which pairs of terminology versions, beyond one month of RxNorm CPC, would best stress the design, given the terms of use of each source?
6. **Representation choices still open.** Grammar, storage format, reasoner and the long-term exchange format are undecided, as is whether graph structure is needed beyond trees.
