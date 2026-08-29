# Version History

This page records the public version lineage of the **USO Evidence Protocol** and explains how protocol, schema, validator, and validation-artifact versions relate to one another.

It is explanatory and non-normative.

The authoritative history for a specific release is the corresponding tagged repository release, specification, changelog, and archived release artifacts.

> **Governing principle: No conclusion may outrun its evidence.**

---

## Current Public Release

```text
Protocol:
USO Evidence Protocol

Version:
0.9.5

Status:
Final Candidate Specification

Release Date:
August 8, 2026

Git Tag:
v0.9.5

Release Commit:
fbfcfe3
```

Canonical release:

https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5

Canonical repository:

https://github.com/miggymacster/uso-evidence-protocol 

## Post-Release Validation Activity

### E108 External Instrument Benchmark

On August 24, 2026, results were published from an external instrument benchmark using the frozen **USO Gold Test Set v0.1** and **USO Evidence Protocol v0.9.5**.

The independently developed instrument supported `MENTIONED` and `CITED`. It agreed with the candidate answer key on 78 of 79 determinable state-classification comparisons.

The benchmark documented:

- one disagreement involving name presence and entity identity;
- 160 classifications outside the instrument’s supported scope;
- 115 concretely adjudicated slots beyond that scope;
- 42 `OBSERVED` signals within those 115 slots;
- 45 slots where the answer key also returned `NOT_ESTABLISHED`.

E108 is a post-release validation record. It is not a new protocol version, a change to the frozen candidate answer key, or completion of the independent-validation program.

No normative specification, schema, validator, or released Gold Test artifact was changed as a result of the original E108 benchmark.

**USO Evidence Protocol v0.9.5 remains the current public release.**

See [[E108 Independent Instrument Benchmark]] for the complete record.

---

# v0.9.5

## Status

```text
Final Candidate Specification
```

v0.9.5 is the first public candidate release intended to function as a stable target for:

- independent classification
- independent implementation
- materiality review
- adversarial review
- schema implementation
- conformance testing
- public defect reporting
- potential v1.0 consideration

It should not currently be represented as:

```text
an established industry standard
```

```text
a scientifically proven methodology
```

```text
an independently validated standard
```

```text
an external certification system
```

---

## Principal Protocol Components

The v0.9.5 release establishes the candidate evidence architecture governing areas including:

```text
Scope of Measurement

Test Registry

Test Manifest

Test Family

System Selection Scope

Prompt Provenance

Prompt Construction Mode

Represented Need

Fixed Execution Counts

Execution Completeness

Exclusion Integrity

Observation States

Claim Validation

Determination Coverage

Prompt-Level Aggregation

Comparison Universe

Comparison Set

Like-for-Like Comparison

Causal Framing

Equal Prominence

Authorized Derivative Artifacts

Conformance
```

---

## Observation States

The candidate defines six principal Observation States:

```text
RETRIEVED

MENTIONED

CITED

INCLUDED

RECOMMENDED

ADVERSELY_TREATED
```

Each applicable state is classified as:

```text
OBSERVED

NOT OBSERVED

NOT ESTABLISHED
```

These states remain independently classified.

The protocol does not treat them as one interchangeable concept of "visibility."

---

## Evidence Distinctions

v0.9.5 formalizes the principle that:

```text
RETRIEVED ≠ CITED

CITED ≠ MENTIONED

MENTIONED ≠ INCLUDED

INCLUDED ≠ RECOMMENDED

RECOMMENDED ≠ CONVERSION
```

The release also separates:

```text
Observation
```

from:

```text
Factual Validation
```

and:

```text
Temporal Change
```

from:

```text
Causal Attribution
```

---

## Claim Validation

Decision-Material Claims may receive claim-level outcomes including:

```text
VERIFIED

INACCURATE

MATERIALLY_MISLEADING

UNVERIFIED
```

Execution-level status where no applicable claim was evaluated remains distinct from the claim-level validation denominator.

This prevents incompatible measurement units from being collapsed.

---

## Determination Coverage

v0.9.5 formalizes **Determination Coverage** as a reporting-integrity control.

Conceptually:

```text
Determination Coverage =
Determinate Executions
/
Valid Executions
```

where:

```text
Determinate Executions =
OBSERVED + NOT OBSERVED
```

The protocol preserves:

```text
NOT ESTABLISHED
```

rather than converting indeterminate evidence into absence.

---

## Majority-Indeterminate Presentation Rule

The v0.9.5 candidate includes a reporting boundary for situations where most valid Executions are indeterminate.

When Determination Coverage is below 50%, raw counts across all valid Executions become the primary presentation rather than allowing a determinate-only percentage to dominate interpretation.

This rule is a reporting-integrity boundary.

It should not be interpreted as a statistical sufficiency threshold.

---

## Prompt Construction

v0.9.5 distinguishes:

```text
ENTITY_INDEPENDENT
```

from:

```text
ENTITY_INFORMED
```

Prompt construction.

ENTITY_INFORMED Prompts are not prohibited.

Their construction mode narrows the claims that can reasonably be derived from the resulting Test.

---

## Represented Need

Where INCLUDED or RECOMMENDED is evaluated, the candidate requires the applicable **Represented Need** to be preserved according to the Formal Measurement rules.

This reduces outcome-informed reinterpretation of what the Prompt was actually asking the system to satisfy.

---

## Execution Integrity

The candidate includes controls covering:

```text
fixed Execution counts

outcome-independent continuation

outcome-independent stopping

Execution completeness

exclusion rules

Exclusion Ledger

context preservation
```

A Test should not continue until a favorable result appears or stop merely because a preferred result has already been obtained.

---

## Comparison Integrity

v0.9.5 distinguishes:

```text
Comparison Universe
```

from:

```text
Comparison Set
```

and prohibits outcome-informed comparison selection where it would materially distort the interpretation.

A claim about the tested comparison entities should not automatically become a claim about an entire market or category.

---

## Reporting Integrity

The candidate contains controls addressing:

```text
denominator visibility

Determination Coverage

Adverse Treatment

Claim Validation

per-system differences

branded vs non-branded context

Prompt Construction Mode

Comparison Universe

causal restraint

Equal Prominence

derivative-artifact integrity
```

The objective is to preserve the evidence boundary throughout the reporting chain.

---

## Artifact-Wide Causal Framing

v0.9.5 applies causal restraint to the artifact as a whole.

Causal implication may occur through:

- titles
- headings
- chart labels
- captions
- executive summaries
- conclusions
- case-study language
- derivative artifacts

Avoiding the word "cause" in one paragraph does not make an artifact non-causal if the overall framing still communicates causal attribution.

---

## Authorized Derivative Artifacts

The candidate extends reporting integrity beyond the source report.

Relevant derivative artifacts can include:

```text
Executive summaries

Sales presentations

Dashboards

Case studies

Social graphics

Proposals

Marketing materials
```

Interpretation-critical qualifiers should remain attached to governed metrics when reused in Authorized Derivative Artifacts.

---

# USO Reporting Integrity Core v0.2

The v0.9.5 release includes:

```text
USO Reporting Integrity Core v0.2
```

The Core provides a condensed practitioner-facing implementation layer mapped to the full candidate specification.

Its principal controls are:

```text
CORE-1
Scope of Measurement

CORE-2
Fixed Test Design

CORE-3
Prompt Construction and favorable-screening controls

CORE-4
Represented Need and branded/non-branded separation

CORE-5
Execution-Level Reality

CORE-6
Determination Coverage

CORE-7
Favorable, adverse, and validation evidence together

CORE-8
Execution and Exclusion Integrity

CORE-9
Comparison Universe

CORE-10
Like-for-Like Comparison and System Scope

CORE-11
No Unsupported Causal Implication

CORE-12
Equal Prominence and Derivative Artifact Integrity
```

The Core does not replace the full specification.

The tagged specification remains normative.

---

# Machine-Readable Schemas v0.1

The v0.9.5 candidate package includes the first public machine-readable schema set.

Current schema generation:

```text
v0.1
```

Target:

```text
JSON Schema Draft 2020-12
```

Released schemas include:

```text
uso-evidence.schema.json

uso-test-manifest.schema.json

uso-test-registry.schema.json

uso-report.schema.json

uso-gold-response.schema.json
```

These schemas are aligned to the v0.9.5 candidate.

---

## Evidence Schema v0.1

The Evidence Schema provides the machine-readable representation for execution-level evidence.

It supports areas such as:

```text
Execution identity

system context

Observation States

Recommendation scope

Adverse Treatment

Claim Validation

execution completeness

evidence references
```

---

## Test Manifest Schema v0.1

The Test Manifest Schema represents the declared Formal Measurement design.

It supports controls involving:

```text
systems

Prompts

execution counts

Prompt Construction Mode

Represented Need

geography

locale

comparisons

aggregation

exclusions

audit design
```

---

## Test Registry Schema v0.1

The Test Registry Schema supports broader Test governance and Test Family traceability.

It provides a machine-readable record connecting related measurement artifacts.

---

## Report Schema v0.1

The Report Schema provides a structured representation of USO reporting outputs.

It supports reconciliation between:

```text
underlying Evidence
```

and:

```text
reported counts, rates, coverage, validation,
adverse evidence, and conformance information
```

---

## Gold Response Schema v0.1

The Gold Response Schema supports structured participant responses during independent classification studies.

It enables:

```text
machine-readable reviewer responses

scoring

agreement analysis

disagreement review
```

---

# USO Reference Validator v0.1

The v0.9.5 candidate package includes:

```text
USO Reference Validator v0.1
```

The validator performs schema validation and selected cross-record reconciliation.

Current checks include areas such as:

```text
Manifest/Evidence drift

undeclared Prompts

undeclared systems

expected Execution counts

context parity

Report/Evidence count reconciliation

Determination Coverage

Adverse Treatment reporting

Claim Validation warnings

exclusions

Registry accessibility
```

The validator is a reference implementation.

It is not an independent implementation.

---

## Validator Boundary

A validator PASS means only that the package passed the checks performed by that validator version.

It does not independently establish:

```text
scientific validity

market representativeness

correct human classification

causal validity

independent reproducibility

industry adoption
```

Some USO requirements necessarily remain subject to human or adversarial review.

---

# Initial Conformance Suite

The candidate includes an initial known-pass/known-fail conformance suite.

Its purpose is to test whether the Reference Validator behaves as expected against intentionally valid and intentionally defective packages.

This creates regression evidence for the reference implementation.

It does not establish that every possible protocol violation can be detected automatically.

---

# Synthetic End-to-End Example

The v0.9.5 package includes a full synthetic reference Test demonstrating the relationship between:

```text
Test Registry
      ↓
Test Manifest
      ↓
Execution Evidence
      ↓
Report
      ↓
Reference Validator
```

The synthetic package demonstrates internal implementation coherence.

It does not constitute independent external reproduction.

---

# Gold Test Set v0.1

The candidate includes:

```text
50 Gold Test cases
```

consisting of:

```text
40 execution-classification cases

10 reporting-integrity cases
```

The Test Set exercises boundaries including:

```text
MENTIONED vs INCLUDED

INCLUDED vs RECOMMENDED

conditional Recommendation

ADVERSELY_TREATED

Represented Need

entity ambiguity

NOT ESTABLISHED

Claim Validation

retrieval uncertainty

Determination Coverage

Prompt-construction overclaiming

Comparison Universe manipulation

causal framing

derivative-artifact stripping

audit-sampling manipulation

exclusion manipulation
```

---

# Candidate Gold Answer Key v0.1

The Gold Test package includes a separate:

```text
candidate answer key
```

The word **candidate** is important.

The answer key is subject to independent review.

It should not be treated as unquestionable ground truth.

Independent disagreement may expose:

```text
participant error

candidate-key error

specification ambiguity

insufficient case evidence

classification instability
```

---

# Independent Validation Protocols

The v0.9.5 release includes procedures for:

```text
Independent Classification

Independent Implementation

Independent Materiality Review
```

and adversarial examination of the candidate.

These protocols define how the candidate can be challenged independently.

The existence of the protocols is not the same as completion of the validation studies.

---

# Current Validation Boundary

At release of v0.9.5:

```text
Candidate specification:
COMPLETE

Reporting Integrity Core:
COMPLETE

Machine-readable schemas:
COMPLETE

Reference implementation:
AVAILABLE

Initial conformance suite:
AVAILABLE

Gold Test infrastructure:
AVAILABLE

Independent validation procedures:
AVAILABLE

Independent classification results:
PENDING

Independent implementation results:
PENDING

Independent materiality/adversarial results:
PENDING

v1.0 promotion decision:
PENDING
```

The current project status should remain bounded accordingly.

---

# Normative Freeze

v0.9.5 is intended to serve as a stable candidate target.

Normative changes during the validation period should be limited to demonstrated categories such as:

```text
Specification defects

Internal contradictions

Schema defects

Implementation defects

Empirical validation requirements
```

Feature expansion should not be mixed casually with candidate defect correction.

---

# Why the Candidate Is Frozen

Independent validation requires a stable object.

Without a freeze:

```text
Reviewer A tests one rule
        ↓
Rule changes
        ↓
Reviewer B tests another rule
        ↓
Results are no longer directly comparable
```

Necessary corrections remain possible.

They should be:

```text
documented

versioned

traceable

revalidated where material
```

---

# Future Versioning

Future releases should preserve clear distinctions between:

```text
Protocol version

Reporting Core version

Schema version

Reference Validator version

Gold Test version

Validation artifact version
```

These components may evolve at different rates.

For example:

```text
Protocol:
1.0

Validator:
1.1
```

could be possible in the future if a validator implementation changes without altering the normative protocol.

Version numbers should communicate what actually changed.

---

# Future v1.0

A future:

```text
USO Evidence Protocol v1.0
```

should represent a substantive promotion decision.

Promotion should depend on evidence such as:

```text
independent classification results

classification-boundary stability

independent implementation results

materiality-review findings

adversarial-review findings

resolved specification defects

resolved implementation ambiguities

stable schema behavior

documented remaining limitations
```

v1.0 should not be treated merely as the next calendar release.

---

# What v1.0 Would Not Mean

Even if the candidate is promoted, v1.0 would not automatically mean:

```text
perfect

permanent

universally adopted

scientifically proven in every sense

immune from future revision

industry standard by declaration
```

Version maturity is not absolute certainty.

Future evidence may still justify revision.

---

# Historical Releases

The public tagged repository should remain the authoritative record of historical releases.

Do not rewrite historical tags merely to make them reflect later knowledge.

A historical candidate should remain identifiable as the candidate that existed at that time.

For example:

```text
v0.9.5
Final Candidate Specification
```

should remain available even after a later version is published.

---

# Unreleased Development History

Development work that occurred before the first public candidate release may be reflected in:

```text
repository history

CHANGELOG.md

development artifacts

issue history
```

This Wiki does not attempt to reconstruct or assign formal public-release status to every internal draft.

Only publicly released versions should be presented here as formal releases unless supporting records establish otherwise.

---

# Release Record Template

Future versions can be added to this page using the following format:

```text
Version:
X.Y.Z

Status:
Candidate / Stable / Maintenance / Other Defined Status

Release Date:
YYYY-MM-DD

Tag:
vX.Y.Z

Primary Changes:
- change
- change
- change

Validation Status:
- classification
- implementation
- materiality
- adversarial

Known Limitations:
- limitation
- limitation

Supersedes:
prior version

Canonical Release:
release URL
```

This keeps version history concise and auditable.

---

# Versioning Principles

USO version history should preserve five rules.

## 1. Do Not Rewrite History

A historical release should remain the artifact that actually existed.

## 2. Version Material Changes

Changes that alter implementation or interpretation should be traceable.

## 3. Separate Documentation From Normative Change

A typo correction is not equivalent to changing an Observation State definition.

## 4. Preserve Validation Scope

Validation performed against one version should not automatically be attributed to a later materially different version.

## 5. Preserve the Claim Boundary

A newer version number should not imply stronger validation, adoption, or authority unless corresponding evidence exists.

---

# Current Public Version Summary

| Component | Version | Status |
|---|---:|---|
| USO Evidence Protocol | 0.9.5 | Final Candidate Specification |
| USO Reporting Integrity Core | 0.2 | Candidate Core |
| Evidence Schema | 0.1 | Released |
| Test Manifest Schema | 0.1 | Released |
| Test Registry Schema | 0.1 | Released |
| Report Schema | 0.1 | Released |
| Gold Response Schema | 0.1 | Released |
| USO Reference Validator | 0.1 | Reference Implementation |
| Gold Test Set | 0.1 | Candidate Validation Set |
| Candidate Gold Answer Key | 0.1 | Candidate Reference |
| Independent Validation Results | — | Pending |
| USO Evidence Protocol v1.0 | — | Not Yet Released |

---

# Citation and Version Identity

When citing USO, identify the specific version.

Prefer:

```text
USO Evidence Protocol v0.9.5
```

rather than:

```text
USO Evidence Protocol
```

when version identity matters.

The canonical public release for the current candidate is:

https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5

The repository includes:

```text
CITATION.cff
```

for machine-readable citation metadata.

A persistent archival identifier may also be used when available for the specific release.

---

# Changelog

Detailed release changes should remain recorded in:

```text
CHANGELOG.md
```

The Changelog is the appropriate location for detailed implementation and release notes.

This Wiki page provides the higher-level public lineage.

---

# The Versioning Principle

A version number is a statement about the identity and maturity of an artifact.

It should not be used to imply evidence that does not exist.

Therefore:

```text
Public release
```

does not mean:

```text
validated
```

```text
Candidate
```

does not mean:

```text
industry standard
```

```text
1.0
```

would not mean:

```text
perfect
```

and:

```text
newer
```

does not automatically mean:

```text
more scientifically established
```

Every status claim remains subject to the same governing principle as the protocol itself.

> **No conclusion may outrun its evidence.**

---

# Normative Source

This page is explanatory and non-normative.

The canonical normative source for each released version is its tagged specification and release artifacts.

Current repository:

https://github.com/miggymacster/uso-evidence-protocol

Current candidate release:

https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5

Relevant files include:

```text
/SPECIFICATION.md

/CHANGELOG.md

/CITATION.cff

/RELEASE-MANIFEST.json

/validation/VALIDATION-STATUS.md
```

If this Wiki conflicts with a tagged specification or release artifact, **the tagged release controls**.