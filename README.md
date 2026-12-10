# gUFO-Unicode Core

A gUFO ontology of the core character model in The Unicode Standard, Version 18.0.0. Namespace `https://hiltonroscoe.com/ns/gufo/unicode#`. Turtle prefix `unicode`.

The pin is chapter 2, General Structure, and chapter 3, Conformance, of the core specification. The HTML in `references/` is the authoritative text of that version. No corrigendum after Version 18.0.0 is pinned. Chapters other than 2 and 3 are not leaves of this claim. The HTML remains the Unicode Consortium's text. The ontology is CC BY 4.0; see `LICENSE`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. The spine declares `cov:clauseNumber` and does not import the vocabulary. Upstreams are the default-branch tips named in `ci/upstream.lock`. Workflows call `HiltonRoscoe/gufo-ci` at `@main`.

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `unicode:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

```
references/chapter-2.html          pinned chapter 2
references/chapter-3.html          pinned chapter 3
ontology/foundational.ttl          spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl     spine examples, empty of domain individuals
ontology/character-model.ttl       code points, forms, schemes, conformance
ontology/character-model-abox.ttl  enumerations and examples
ontology/alignment.ttl             normalization forms align with UAX #15
ontology/references.ttl            T2 citation records, not loaded by the gate
ontology/clauses.ttl               leaf manifest
ontology/coverage.ttl              one coverage entry per leaf
ontology/extracted-manifest.txt    re-extraction of references/
ontology/provisions.tsv            requirement rows; empty for this HTML
cq/                                competency questions the gate executes
docs/clause-map.md                 clause to phase map
eventb/                            Camille text and the Event-B coverage registry
```

The reference rows are in the spine comment and in `docs/clause-map.md`. Modules of this specification import one another. They do not import an annex ontology: the core cites Version 18.0 of each annex, and those ontologies model a dated revision.

Event-B source is the Camille text under `eventb/`. `eventb/behavior-coverage.ttl` imports `https://hiltonroscoe.com/ns/gufo/eventb-coverage#` and does not import the character model. No reasoned module names that vocabulary. A Rodin save is not committed. The ontology text remains CC BY 4.0.
