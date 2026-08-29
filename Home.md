# USO Evidence Protocol Wiki

Welcome to the documentation and implementation guide for the **USO Evidence Protocol**.

USO provides a structured evidence framework for observing, classifying, validating, aggregating, and reporting AI-mediated search behavior without allowing conclusions to exceed what the underlying test actually establishes.

> **Governing principle: No conclusion may outrun its evidence.**

## Current Candidate Release

**USO Evidence Protocol v0.9.5**  
Status: **Final Candidate Specification**

The current candidate release includes:

- USO Evidence Protocol v0.9.5
- USO Reporting Integrity Core v0.2
- machine-readable Evidence, Test Manifest, Test Registry, Report, and Gold Response schemas
- reference validator
- initial conformance test suite
- 50-case Gold Test Set
- independent classification protocol
- independent implementation protocol
- independent materiality and adversarial review protocol

The candidate is undergoing independent validation before consideration of v1.0.

It must not currently be represented as an established industry standard or scientifically proven methodology.

## Canonical Sources

The wiki is explanatory and non-normative.

The canonical normative source is the tagged USO specification contained in the public repository and its associated release.

If material in this wiki conflicts with a tagged specification, **the tagged specification controls**.

Current canonical repository:

https://github.com/miggymacster/uso-evidence-protocol

Current release:

https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5

## What Problem USO Addresses

AI-search reporting frequently collapses distinct stages of evidence into a single visibility or performance number.

USO requires those stages to remain distinguishable.

Core distinctions include:

**Retrieval is not citation.**

**Citation is not mention.**

**Mention is not inclusion.**

**Inclusion is not recommendation.**

**Recommendation is not conversion.**

**Observation is not causation.**

A Prompt Set is also not automatically a market, repeated executions are not additional demand, and a tested subset of AI systems does not establish universal AI behavior.

## Observation States

USO currently defines six primary Observation States:

- RETRIEVED
- MENTIONED
- CITED
- INCLUDED
- RECOMMENDED
- ADVERSELY_TREATED

Each classified state uses:

- OBSERVED
- NOT OBSERVED
- NOT ESTABLISHED

These states are independently classified.

One state does not automatically establish another.

## Claim Validation

Decision-material factual claims may be classified as:

- VERIFIED
- INACCURATE
- MATERIALLY_MISLEADING
- UNVERIFIED
- NO_CLAIM_EVALUATED, where properly applicable

Classification of what an AI system said and validation of whether the statement is true are separate operations.

## Where to Start

### Practitioners and Agencies

Start with:

**USO Reporting Integrity Core v0.2**

The Core contains the minimum controls for defensible reporting.

### Researchers and Methodologists

Start with:

**USO Evidence Protocol v0.9.5**

Then review the Gold Test Set and independent validation materials.

### Developers and Vendors

Start with:

- Evidence Schema
- Test Manifest Schema
- Test Registry Schema
- Report Schema
- USO Reference Validator

### Independent Reviewers

Start with:

- Gold Test Set
- Independent Classification Protocol
- Independent Implementation Protocol
- Independent Materiality and Adversarial Review Protocol

## Current Validation Status

Completed:

- candidate specification
- reporting Core
- machine-readable schemas
- synthetic end-to-end implementation
- reference validator
- initial conformance suite
- Gold Test Set
- validation protocols
- external instrument benchmark E108 covering `MENTIONED` and `CITED`: 78 of 79 determinable comparisons agreed with the candidate answer key; scope limitations and an entity-resolution boundary were documented. See [[E108 Independent Instrument Benchmark]] for the benchmark design, results, limitations, and proposed controlled rerun.

Still pending:

- independent human classification study
- empirical inter-rater analysis
- independent implementation
- independent materiality/adversarial review
- final v1.0 promotion decision
- Add E108 benchmark to validation status

## Contributing

Specification defects, classification disagreements, implementation ambiguities, and potential adversarial exploits should be submitted through the repository's GitHub Issues system.

Material changes to the protocol are governed by the candidate specification's normative freeze and change-control requirements.

## License

The USO Evidence Protocol candidate materials are released under **CC BY 4.0**.

## Author

**A. L. MacFarland**

Specification Owner, USO Evidence Protocol
