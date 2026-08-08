# Conformance and Status

This page explains how the **USO Evidence Protocol v0.9.5** describes implementation conformance, protocol status, validation status, and version maturity.

Conformance answers whether a specific implementation satisfies applicable USO requirements.

Validation asks whether the protocol itself survives independent testing.

Adoption asks whether others use it.

These are different claims and should not be collapsed.

> **Governing principle: No conclusion may outrun its evidence.**

This page is explanatory and non-normative.

If this page conflicts with the tagged specification, the tagged specification controls.

---

## Overview

USO v0.9.5 is currently released as:

```text
Final Candidate Specification
```

It is not currently represented as:

```text
an established industry standard
```

```text
a scientifically proven methodology
```

```text
an externally certified standard
```

```text
a completed independent validation
```

```text
v1.0
```

The current release establishes a public candidate implementation ecosystem containing:

```text
Specification

Reporting Integrity Core

Machine-readable schemas

Reference Validator

Conformance tests

Gold Test Set

Independent validation protocols
```

The existence of those artifacts is significant.

It does not eliminate the distinction between:

```text
candidate status

implementation conformance

independent validation

industry adoption
```

---

# 1. What Conformance Means

Conformance describes whether a specific Test, report, implementation, or applicable artifact satisfies the requirements that apply to it under the USO Evidence Protocol.

Conceptually:

```text
Published Requirement
        ↓
Implementation Behavior
        ↓
Evidence of Compliance
        ↓
Conformance Determination
```

A conformance statement should be tied to:

- a specific protocol version
- a specific Test or implementation
- the applicable requirements
- the available evidence

Conformance should not be treated as a general quality label.

---

# 2. Conformance Is Version-Specific

A conformance claim should identify the protocol version.

For example:

```text
Conformance evaluated against:

USO Evidence Protocol v0.9.5
```

This matters because later versions may change:

- requirements
- classifications
- schemas
- validation rules
- conformance conditions
- reporting controls

A Test conforming to:

```text
v0.9.5
```

should not automatically be described as conforming to:

```text
v1.0
```

or any future version.

---

# 3. Current Conformance Categories

The current candidate specification recognizes three practical implementation states:

```text
FULL CONFORMANCE
```

```text
PARTIAL IMPLEMENTATION
```

```text
EXPLORATORY USE
```

These categories communicate materially different conditions.

They should not be used interchangeably.

---

# 4. FULL CONFORMANCE

**FULL CONFORMANCE** means that all applicable mandatory requirements of the specified USO version have been satisfied.

A defensible claim would look like:

```text
Conformance Status:

FULL CONFORMANCE

Protocol:

USO Evidence Protocol v0.9.5
```

The implementation should retain sufficient evidence to support that determination.

FULL CONFORMANCE does not mean:

```text
perfect
```

```text
scientifically proven
```

```text
independently validated
```

```text
certified
```

```text
free from all error
```

```text
representative of the market
```

It means the applicable protocol requirements were satisfied.

---

# 5. FULL CONFORMANCE Is Not a Quality Score

FULL CONFORMANCE should not be interpreted as:

```text
100% quality
```

```text
100% accuracy
```

```text
100% reliability
```

```text
best-in-class measurement
```

It is a requirement-satisfaction status.

A FULL CONFORMANCE Test can still produce:

```text
low Recommendation observations
```

```text
high Adverse Treatment
```

```text
low Determination Coverage
```

```text
many inaccurate claims
```

```text
little useful business evidence
```

Conformance governs the measurement process.

It does not guarantee a favorable result.

---

# 6. FULL CONFORMANCE Does Not Mean the Result Is Favorable

Suppose a fully conformant Test produces:

```text
RECOMMENDED = OBSERVED:
2 of 100 valid Executions

ADVERSELY_TREATED = OBSERVED:
35 of 100 valid Executions
```

The Test may still be:

```text
FULL CONFORMANCE
```

if the applicable requirements were satisfied.

Conformance is not a judgment about whether the Target Entity performed well.

It is a judgment about whether the Test followed the protocol.

---

# 7. FULL CONFORMANCE Does Not Establish Scientific Validation

A Test may fully conform to a candidate methodology while the methodology itself remains under independent validation.

These are separate layers:

```text
Test Conformance
```

and:

```text
Protocol Validation
```

A statement such as:

```text
This Test is FULL CONFORMANCE with USO v0.9.5.
```

does not automatically establish:

```text
USO has been scientifically validated.
```

That requires separate evidence.

---

# 8. PARTIAL IMPLEMENTATION

**PARTIAL IMPLEMENTATION** applies when one or more applicable mandatory requirements have not been satisfied.

The missing requirements should be disclosed.

Example:

```text
Conformance Status:

PARTIAL IMPLEMENTATION

Protocol:

USO Evidence Protocol v0.9.5

Unmet Requirements:

Classification audit was not completed.

Test Registry accessibility requirement was not satisfied.
```

The purpose is transparency.

PARTIAL IMPLEMENTATION should not be disguised as FULL CONFORMANCE.

---

# 9. Partial Does Not Mean Useless

A partially implemented Test may still contain useful evidence.

For example:

```text
Prompt Set fixed before execution

Execution counts fixed

Original responses retained

Observation States classified

Determination Coverage calculated
```

but:

```text
Independent classification audit not completed
```

The evidence may still be useful.

The correct status remains:

```text
PARTIAL IMPLEMENTATION
```

if a mandatory requirement was not satisfied.

The status communicates the limitation without discarding the entire measurement.

---

# 10. Disclose the Missing Requirement

Do not report only:

```text
PARTIAL IMPLEMENTATION
```

without identifying why.

A useful disclosure might be:

```text
USO v0.9.5 Status:

PARTIAL IMPLEMENTATION

Reason:

The planned three-run execution design was completed,
but the required post-ledger classifier audit
was not performed.
```

The reader should be able to understand the difference between the implementation and Full Conformance.

---

# 11. Do Not Invent Percentage Conformance

Avoid claims such as:

```text
92% USO compliant
```

unless the specification explicitly establishes a meaningful method for calculating that percentage.

Mandatory requirements are not automatically equal-weight checklist items.

Failing one material requirement may have greater consequence than satisfying many administrative fields.

For example:

```text
99 requirements satisfied
1 critical outcome-independent exclusion rule violated
```

does not necessarily justify:

```text
99% compliant
```

Conformance should follow the protocol's defined categories rather than an invented percentage.

---

# 12. EXPLORATORY USE

**EXPLORATORY USE** applies when USO concepts or classifications are used for investigation without satisfying the requirements of a Formal Measurement.

Example:

```text
A researcher runs several prompts manually
to understand possible Recommendation behavior.

No fixed Manifest exists.

Execution counts were not predeclared.

The work uses MENTIONED, INCLUDED,
and RECOMMENDED classifications.
```

This may be useful exploratory research.

It should be labeled:

```text
EXPLORATORY USE
```

rather than:

```text
FULL CONFORMANCE
```

---

# 13. Exploratory Use Is Legitimate

USO does not require every investigation to become a Formal Measurement.

Exploratory work can help:

- develop hypotheses
- identify Prompt families
- understand system variance
- discover classification edge cases
- test implementation behavior
- identify possible failure modes
- prepare a future Formal Measurement

The important boundary is reporting.

Exploratory evidence should not be presented as though it came from a fully governed Formal Measurement.

---

# 14. Exploratory Findings Should Be Labeled

A useful disclosure may state:

```text
Status:

EXPLORATORY USE

These observations were collected for investigative
purposes and do not satisfy all requirements
for USO Formal Measurement.
```

This allows the evidence to be discussed without broadening its methodological status.

---

# 15. Do Not Upgrade Exploratory Work After Seeing the Result

Suppose an exploratory run produces a favorable outcome.

It should not be retroactively called:

```text
FULL CONFORMANCE
```

unless the required design conditions actually existed before and during execution.

For example, a Test cannot retroactively claim that:

```text
execution counts were predeclared
```

if the analyst decided how many times to run the Prompt only after seeing the first responses.

Historical process matters.

---

# 16. Formal Measurement Is Defined by Consequence

USO treats Formal Measurement according to the consequences of the activity, not merely what the analyst chooses to call it.

An analyst cannot avoid applicable controls simply by labeling a measurement:

```text
informal
```

```text
internal
```

```text
experimental
```

if the resulting metric is later used to support a decision-material claim.

For example:

```text
Internal test
        ↓
Sales presentation
        ↓
"72% AI Recommendation Rate"
```

The downstream use can make the measurement consequential.

Labels alone do not remove reporting obligations.

---

# 17. Reporting Use Matters

If an observation becomes part of:

- a client report
- executive decision
- public case study
- sales deck
- marketing claim
- competitor comparison
- performance KPI
- compensation decision
- strategic investment decision

the evidentiary consequences become more significant.

USO's controls are designed around the use and interpretation of the evidence.

---

# 18. Authorized Derivative Artifacts Inherit Qualifiers

A metric may originate in a conformant report and later appear in another artifact.

Examples:

```text
Executive summary

Sales slide

Dashboard

Social graphic

Case study

Proposal

Public article
```

If the derivative artifact is produced or authorized within the governed reporting chain, material qualifiers should travel with the metric.

A conformant source does not authorize an unconstrained derivative claim.

---

# 19. Conformance Can Be Lost in a Derivative Artifact

Suppose the source report states:

```text
Recommendation observed in 18 of 30 valid Executions
across three tested systems.

Determination Coverage:
83%.

Prompt Construction Mode:
ENTITY_INFORMED.
```

The derivative states:

```text
60% AI Recommendation Rate
```

The source report may have satisfied applicable controls.

The derivative may not.

Conformance should be evaluated at the artifact level where reporting requirements apply.

---

# 20. Equal Prominence Is Part of Reporting Integrity

A qualifier is not necessarily sufficient because it appears somewhere.

Suppose:

```text
Headline:
72% AI Visibility
```

and:

```text
Footer:
Based on one tested system,
18 entity-informed Prompts,
Determination Coverage 54%.
```

If the footer is visually insignificant, the presentation may still fail the reporting-integrity requirement.

Conformance therefore includes more than field presence.

The artifact must preserve the interpretation boundary.

---

# 21. Conformance Is Not Certification

The current candidate specification does not establish an external certification authority.

Therefore, the term:

```text
USO Certified
```

must not be used.

Likewise, avoid constructions such as:

```text
Certified USO Report
```

```text
Officially USO Certified
```

```text
USO Approved
```

unless a future specification explicitly establishes such a program.

The current framework provides conformance categories, not certification.

---

# 22. Do Not Create an Implied Certification Mark

Avoid badges or labels such as:

```text
USO CERTIFIED
```

```text
USO APPROVED
```

```text
VERIFIED BY USO
```

where no such certification program exists.

A valid status indicator may instead state:

```text
FULL CONFORMANCE

USO Evidence Protocol v0.9.5
```

provided the evidence supports the claim.

---

# 23. Protocol Status Is Different From Test Conformance

USO itself currently has a protocol status:

```text
Final Candidate Specification
```

A specific Test may separately have an implementation status:

```text
FULL CONFORMANCE
```

These should not be confused.

Example:

```text
Protocol:
USO Evidence Protocol v0.9.5

Protocol Status:
Final Candidate Specification

Test Status:
FULL CONFORMANCE
```

This is coherent.

The candidate protocol can govern a fully conformant Test while independent protocol validation remains pending.

---

# 24. Current Protocol Status

The current public release is:

```text
USO Evidence Protocol v0.9.5
```

with status:

```text
Final Candidate Specification
```

This means the candidate has reached a stable public form intended for:

- implementation
- independent classification
- independent software reproduction
- materiality review
- adversarial review
- defect discovery
- v1.0 consideration

It does not mean the validation program has already been completed.

---

# 25. Final Candidate Does Not Mean Final Standard

The phrase:

```text
Final Candidate Specification
```

means the candidate version is sufficiently developed for formal validation and promotion review.

It does not mean:

```text
final forever
```

```text
industry standard
```

```text
scientifically established
```

```text
unchangeable
```

```text
v1.0
```

Candidate status exists specifically because the protocol remains subject to independent testing.

---

# 26. Normative Freeze

The v0.9.5 candidate is under a normative freeze.

The purpose is to maintain a stable target for validation.

Normative changes should be limited to demonstrated categories such as:

```text
specification defects

internal contradictions

schema defects

implementation defects

empirical validation requirements
```

The candidate should not expand continuously during independent testing merely because additional features or ideas become available.

---

# 27. Why the Freeze Matters

Independent validation requires reviewers to evaluate the same protocol.

Without a freeze:

```text
Reviewer 1 tests version A

Rule changes

Reviewer 2 tests version B

Rule changes

Reviewer 3 tests version C
```

The resulting agreement cannot be interpreted cleanly.

A stable candidate makes validation comparable.

Necessary corrections should be versioned and documented.

---

# 28. Documentation Clarification vs Normative Change

Not every documentation edit changes the methodology.

A clarification may:

```text
correct a typo

fix a broken link

improve an example

clarify non-normative language

improve navigation
```

A normative change alters what an implementation must do.

Examples include changing:

```text
Observation State definitions

classification thresholds

required fields

execution rules

Determination Coverage requirements

comparison controls

conformance requirements
```

These should not be treated as equivalent.

---

# 29. Wiki Content Is Non-Normative

This GitHub Wiki exists to explain the protocol.

It does not replace the tagged specification.

The wiki may provide:

- plain-language explanations
- workflows
- examples
- implementation guidance
- navigation
- FAQs
- validation orientation

If a wiki statement conflicts with:

```text
SPECIFICATION.md
```

in the tagged release, the tagged specification controls.

This prevents a wiki edit from silently changing the methodology.

---

# 30. Current Validation Status

At the v0.9.5 candidate stage, the following infrastructure has been released:

```text
Independent Classification Protocol

Independent Implementation Protocol

Independent Materiality Review Protocol

Gold Test Set

Candidate Answer Key

Participant Response Structure

Gold Scoring Tool

Reference Validator

Conformance Test Suite
```

These artifacts make independent validation possible.

They do not by themselves establish that independent validation has been completed.

---

# 31. Validation Status Should Be Evidence-Based

A validation stage should not be marked:

```text
COMPLETE
```

merely because:

```text
the protocol exists
```

```text
the author tested it
```

```text
a validator runs successfully
```

```text
the Gold Test exists
```

```text
someone reviewed the repository
```

Completion should correspond to the actual validation procedure.

---

# 32. Validation Status Categories

Where useful, validation stages may be described as:

```text
NOT STARTED
```

```text
IN PROGRESS
```

```text
COMPLETED
```

```text
COMPLETED WITH FINDINGS
```

```text
REMEDIATION REQUIRED
```

```text
REVALIDATION REQUIRED
```

The controlling terminology should follow the released validation-status artifact where formally defined.

The status should communicate reality, not project optimism.

---

# 33. Independent Classification Status

Independent Classification should not be marked complete until the applicable study has actually been conducted.

A defensible completion record should include evidence such as:

```text
reviewer count

protocol version

Gold Test version

locked participant responses

raw agreement

boundary-level analysis

disagreement review

candidate-key changes

identified specification issues
```

The existence of the Gold Test alone is not completion.

---

# 34. Independent Implementation Status

Independent Implementation should not be marked complete merely because the reference validator exists.

Completion requires a genuinely independent implementation exercise under the applicable protocol.

Evidence may include:

```text
implementer identity or identifier

implementation conditions

protocol version

schema version

test cases

behavioral comparisons

disagreements

resolved ambiguities

remaining incompatibilities
```

---

# 35. Independent Materiality Review Status

Materiality review should correspond to actual review of reporting artifacts or constructions.

A defensible record may include:

```text
artifact count

reviewer count

review criteria

qualifier-loss findings

causal-framing findings

Equal Prominence findings

comparison findings

derivative-artifact findings

material defects
```

Creating the materiality-review protocol is not the same as completing the review.

---

# 36. Adversarial Review Status

Adversarial validation should document actual attempts to exploit the protocol.

Possible status evidence includes:

```text
number of constructions attempted

types of attacks

successful exploits

unsuccessful exploits

affected clauses

materiality assessment

remediation

retest results
```

The absence of a discovered exploit in one review does not establish that no exploit exists.

---

# 37. The Reference Validator Has Its Own Status

The current implementation includes:

```text
USO Reference Validator v0.1
```

This is a reference implementation.

Its status should not be confused with:

```text
independent protocol validation
```

A validator may successfully process the released test cases while independent implementation remains pending.

---

# 38. Reference Validator PASS

A statement such as:

```text
USO Reference Validator v0.1

Errors:
0

Warnings:
0
```

supports a narrow conclusion:

```text
The package passed the checks performed
by USO Reference Validator v0.1.
```

It does not establish:

```text
The Test is scientifically valid.
```

```text
The results are objectively true.
```

```text
The methodology is independently proven.
```

```text
The Test represents the market.
```

The validator's authority stops at the checks it performs.

---

# 39. Schema Validity Has Its Own Boundary

A file may be:

```text
schema-valid
```

while the overall measurement remains:

```text
nonconformant
```

For example:

```text
Prompt Construction Mode:
ENTITY_INFORMED
```

may be structurally valid.

But a report saying:

```text
90% market visibility
```

may still violate reporting boundaries.

Machine-readable validity is narrower than methodological conformance.

---

# 40. Conformance Test Suite Status

The released candidate includes an initial known-pass/known-fail conformance suite.

Its purpose is to test the behavior of the reference implementation.

A successful suite establishes that:

```text
the implementation produced expected results
for the released test cases
```

It does not establish that:

```text
every possible protocol violation can be detected
```

or:

```text
all independent implementations will behave identically
```

The suite is regression and implementation evidence.

---

# 41. Candidate Validation Status Should Remain Public

The repository includes:

```text
validation/VALIDATION-STATUS.md
```

This file should remain the primary public record for formal candidate-validation progress.

The Wiki may explain the status.

The released or current validation-status artifact should contain the actual project state.

---

# 42. Conformance Status Should Appear in Reports

Where a USO-governed report makes a conformance claim, a practical status block may look like:

```text
USO Protocol:
USO Evidence Protocol v0.9.5

Protocol Status:
Final Candidate Specification

Implementation Status:
FULL CONFORMANCE

Validator:
USO Reference Validator v0.1

Validator Result:
0 errors
0 warnings
```

Only include fields supported by the actual evidence.

Do not imply that validator success alone established Full Conformance if other requirements require manual review.

---

# 43. Example PARTIAL IMPLEMENTATION Status Block

```text
USO Protocol:
USO Evidence Protocol v0.9.5

Protocol Status:
Final Candidate Specification

Implementation Status:
PARTIAL IMPLEMENTATION

Unmet Requirement:
Independent post-ledger classification audit
was not completed.

Validator:
USO Reference Validator v0.1

Validator Result:
0 deterministic errors
1 manual-review warning
```

This is more informative than hiding the missing requirement.

---

# 44. Example EXPLORATORY USE Status Block

```text
USO Protocol Concepts Used:
USO Evidence Protocol v0.9.5

Status:
EXPLORATORY USE

Purpose:
Preliminary investigation of Mention,
Inclusion, and Recommendation behavior.

Formal Measurement:
Not claimed.

Conformance:
Not claimed.
```

This allows the work to remain useful without falsely upgrading its methodological status.

---

# 45. Do Not Say "Passed USO" Without Qualification

Avoid:

```text
Passed USO
```

because it is unclear what passed:

```text
schema validation?

Reference Validator?

conformance suite?

Full Conformance review?

Gold Test?

independent validation?
```

Use precise language.

Examples:

```text
The evidence package passed
USO Reference Validator v0.1.
```

```text
The Test was assessed as
FULL CONFORMANCE with USO v0.9.5.
```

These are clearer and materially different statements.

---

# 46. Do Not Say "Validated" Without Naming What Was Validated

Avoid broad claims such as:

```text
USO validated
```

when only one validation stage has been completed.

Prefer:

```text
Independent Gold Test classification completed.
```

or:

```text
Independent implementation compatibility
was tested against the released conformance suite.
```

or:

```text
Independent materiality review completed
for the specified artifact set.
```

The noun after "validated" matters.

---

# 47. Do Not Say "Verified" Ambiguously

USO already uses:

```text
VERIFIED
```

as a Claim Validation outcome.

Therefore, avoid using:

```text
verified
```

loosely to describe unrelated project status.

For example:

```text
USO verified
```

could be confused with factual Claim Validation.

Use more specific terms such as:

```text
schema-valid

validator-pass

independently reviewed

FULL CONFORMANCE

classification study completed
```

where applicable.

---

# 48. Conformance Status Can Change

A Test initially classified:

```text
PARTIAL IMPLEMENTATION
```

may later become:

```text
FULL CONFORMANCE
```

if the missing requirements are legitimately completed and the evidence supports reassessment.

The change should be documented.

Similarly, a previously claimed Full Conformance status may need correction if a material defect is later discovered.

Status is an evidentiary determination, not an irreversible badge.

---

# 49. Historical Status Should Not Be Rewritten

If a report was originally released as:

```text
PARTIAL IMPLEMENTATION
```

a later corrected version may become:

```text
FULL CONFORMANCE
```

But the historical artifact should not silently be rewritten as though it had always been fully conformant.

Prefer:

```text
Original Report:
PARTIAL IMPLEMENTATION

Corrected Report:
FULL CONFORMANCE
```

with version dates or identifiers.

Traceability matters.

---

# 50. Version History Matters

Every material candidate or protocol release should remain identifiable.

For example:

```text
v0.9.5

Final Candidate Specification
```

A future:

```text
v1.0
```

should not erase the historical candidate.

The earlier release remains part of the public provenance and validation record.

---

# 51. Tagged Releases Are Historical Records

A Git tag provides a stable snapshot of a release.

For example:

```text
v0.9.5
```

identifies the candidate state at release.

Future edits to:

```text
main
```

do not automatically alter the tagged release.

This allows:

- citation
- reproducibility
- historical inspection
- validation against a fixed version
- comparison across versions

Do not rewrite historical tags casually.

---

# 52. DOI and Archival Status Are Separate From Validation

A DOI can provide:

```text
persistent identification

citation

archival reference

version provenance
```

It does not establish:

```text
scientific validity

independent validation

industry adoption

conformance

certification
```

Persistent identification tells readers what object is being referenced.

It does not independently judge the methodology.

---

# 53. Public Repository Status Is Separate From Standard Status

A public repository establishes public availability.

It may provide:

- source record
- version history
- issues
- schemas
- implementation
- release artifacts
- provenance

It does not automatically make the work:

```text
an industry standard
```

Standard status requires separate evidence.

---

# 54. Adoption Status Is Separate From Validation Status

Suppose:

```text
100 organizations use USO
```

That would be adoption evidence.

It would not necessarily establish:

```text
scientific validity
```

Likewise, strong independent validation would not establish:

```text
100 organizations use USO
```

These are different questions.

---

# 55. Citation Count Is Not Adoption by Itself

Future citations may indicate awareness or scholarly use.

They do not automatically establish:

```text
implementation adoption
```

A source can be cited critically.

A citation can refer only to terminology.

Adoption evidence should correspond to actual use where that is the claim.

---

# 56. Implementation Count Is Not Validation by Itself

If multiple tools later claim to implement USO, that may provide adoption evidence.

It does not automatically prove:

```text
the implementations are correct
```

or:

```text
the protocol is independently validated
```

Implementation compatibility should still be evaluated.

---

# 57. External Review Is Not Automatically Independent Validation

Someone reading the repository and saying:

```text
Looks good
```

is useful feedback.

It is not necessarily:

```text
Independent Classification
```

```text
Independent Implementation
```

```text
Independent Materiality Review
```

or:

```text
Adversarial Review
```

Validation status should correspond to the defined procedure.

---

# 58. Endorsement Is Not Conformance

An industry expert may endorse the concept.

That does not establish that a particular Test is:

```text
FULL CONFORMANCE
```

Likewise, a conformant Test does not imply endorsement from any reviewer.

Keep:

```text
endorsement
```

```text
conformance
```

```text
validation
```

separate.

---

# 59. Peer Review Is Not Automatically Standardization

Future external review may increase confidence in the protocol.

It does not automatically convert USO into:

```text
an industry standard
```

Formal standardization is a separate process.

Avoid collapsing:

```text
reviewed
```

into:

```text
standardized
```

---

# 60. Current Candidate Claims That Are Supported

At the current v0.9.5 stage, appropriate statements include:

```text
USO Evidence Protocol v0.9.5
has been publicly released as a
Final Candidate Specification.
```

```text
The release includes machine-readable schemas.
```

```text
The release includes a Reference Validator.
```

```text
The release includes an initial
known-pass/known-fail conformance suite.
```

```text
The release includes a 50-case Gold Test Set.
```

```text
The release includes protocols for
independent classification,
independent implementation,
and independent materiality/adversarial review.
```

These describe released artifacts.

---

# 61. Current Candidate Claims That Are Not Yet Supported

At the candidate stage, avoid claiming without additional evidence:

```text
USO is independently validated.
```

```text
USO is scientifically proven.
```

```text
USO is the industry standard.
```

```text
USO is universally reproducible.
```

```text
USO is certified.
```

```text
USO has completed independent implementation validation.
```

```text
USO has demonstrated industry-wide adoption.
```

Those conclusions require additional evidence.

---

# 62. v1.0 Is a Promotion Decision

The move from:

```text
v0.9.5 Final Candidate
```

to:

```text
v1.0
```

should represent a substantive promotion decision.

It should not occur merely because:

```text
the candidate has been public for a certain period
```

```text
the repository looks complete
```

```text
a launch date has arrived
```

```text
the project needs a cleaner version number
```

The evidence produced during independent validation should control the decision.

---

# 63. Potential v1.0 Promotion Evidence

Evidence supporting v1.0 consideration may include:

```text
independent classification results
```

```text
boundary-level agreement
```

```text
independent implementation compatibility
```

```text
resolved material implementation ambiguities
```

```text
completed materiality review
```

```text
adversarial stress testing
```

```text
resolved critical exploits
```

```text
resolved specification contradictions
```

```text
stable schemas
```

```text
documented remaining limitations
```

Promotion should follow the evidence as a whole.

---

# 64. Potential v1.0 Blockers

Examples of issues that could reasonably delay promotion include:

```text
systematic disagreement on Recommendation
```

```text
unstable NOT ESTABLISHED classification
```

```text
independent implementation incompatibility
```

```text
critical schema/specification contradiction
```

```text
repeatable denominator exploit
```

```text
repeatable comparison-selection exploit
```

```text
material derivative-artifact exploit
```

```text
technically conformant but materially misleading reporting
```

```text
unclear conformance boundaries
```

The project should not redefine these findings away simply to reach v1.0.

---

# 65. Defects Are Not Automatically Failure of the Project

A Final Candidate exists in part to discover defects.

Finding a defect may demonstrate that the validation process is working.

The important questions are:

```text
Was the defect documented?
```

```text
Was its materiality assessed?
```

```text
Was the smallest appropriate correction made?
```

```text
Was the affected area revalidated?
```

```text
Was the historical record preserved?
```

A methodology that publicly corrects demonstrated defects can become stronger.

---

# 66. Issue Types Support Status Governance

The repository provides structured issue types including:

```text
Specification defect
```

```text
Implementation ambiguity
```

```text
Classification disagreement
```

```text
Adversarial exploit
```

These help distinguish different classes of candidate findings.

Not every issue requires a protocol revision.

Not every issue is merely documentation.

The issue type helps route the finding appropriately.

---

# 67. Specification Defect

Use:

```text
Specification defect
```

when the normative protocol contains a demonstrated:

- contradiction
- ambiguity
- missing rule
- incompatible requirement
- material loophole
- internally inconsistent requirement

The finding should identify the relevant clause and evidence.

---

# 68. Implementation Ambiguity

Use:

```text
Implementation ambiguity
```

when the public rules or schemas produce unclear implementation behavior.

Examples:

```text
Two schemas encode the same requirement differently.
```

```text
The validator behavior cannot be derived clearly
from the specification.
```

```text
Two independent implementations
produce incompatible results.
```

This may lead to an implementation correction or reveal a deeper specification defect.

---

# 69. Classification Disagreement

Use:

```text
Classification disagreement
```

when evidence supports competing interpretations of an Observation State, Claim Validation outcome, or reporting boundary.

Disagreement is especially important when it is:

```text
repeatable
```

```text
systematic
```

```text
material to reporting
```

It should be investigated rather than suppressed.

---

# 70. Adversarial Exploit

Use:

```text
Adversarial exploit
```

when someone demonstrates a construction that appears technically conformant but produces a materially misleading result.

This type of finding directly tests whether the protocol's controls can be circumvented.

A reproducible exploit may become a v1.0 blocker until resolved.

---

# 71. Conformance Claims Should Be Auditable

A conformance claim should be supportable from available records.

Depending on the Test, evidence may include:

```text
Test Registry

Test Manifest

Execution Evidence

Exclusion Ledger

Classification Records

Claim Validation

Audit Records

Report

Validator Output

Conformance Review
```

A reader or reviewer should not have to rely only on:

```text
"We followed USO."
```

The status should be traceable.

---

# 72. Conformance Should Not Depend on the Analyst's Reputation

The following do not independently establish conformance:

```text
analyst seniority
```

```text
company reputation
```

```text
years of experience
```

```text
professional title
```

```text
client size
```

```text
number of followers
```

Conformance should depend on evidence that the applicable requirements were satisfied.

---

# 73. Self-Assessment Is Permitted, But Should Be Identified

A Test may initially be assessed for conformance by the organization that produced it.

Where relevant, the report may state:

```text
Conformance Assessment:

Internal self-assessment
```

This is different from:

```text
Independent conformance review
```

Neither should be mislabeled.

The current candidate protocol does not establish a certification authority.

---

# 74. Independent Review Can Strengthen a Conformance Claim

An independent reviewer may examine whether a Test satisfies applicable requirements.

If that occurs, report exactly what happened.

Example:

```text
Conformance Assessment:
Independent review

Protocol:
USO Evidence Protocol v0.9.5

Result:
FULL CONFORMANCE
```

Do not automatically transform this into:

```text
USO Certified
```

The reviewer assessed conformance.

They did not necessarily act as a certification body.

---

# 75. Conformance Review Should Preserve Disagreements

If the producer believes:

```text
FULL CONFORMANCE
```

but an independent reviewer believes:

```text
PARTIAL IMPLEMENTATION
```

the disagreement should not be hidden.

The underlying requirement should be examined.

Possible outcomes include:

```text
producer error
```

```text
reviewer error
```

```text
specification ambiguity
```

```text
evidence insufficiency
```

A disagreement may reveal a protocol issue.

---

# 76. Example Full Status Record

```text
Protocol:
USO Evidence Protocol v0.9.5

Protocol Status:
Final Candidate Specification

Test ID:
USO-EXAMPLE-001

Implementation Status:
FULL CONFORMANCE

Conformance Assessment:
Internal self-assessment

Reference Validator:
v0.1

Validator Result:
0 errors
0 warnings

Independent Protocol Validation:
Pending

Certification:
Not applicable

USO Certified:
No such status claimed
```

This keeps different status concepts separate.

---

# 77. Example Partial Status Record

```text
Protocol:
USO Evidence Protocol v0.9.5

Protocol Status:
Final Candidate Specification

Test ID:
USO-EXAMPLE-002

Implementation Status:
PARTIAL IMPLEMENTATION

Unmet Requirement:
Classification audit incomplete

Reference Validator:
v0.1

Validator Result:
0 deterministic errors
1 manual-review warning

Independent Protocol Validation:
Pending

Certification:
Not claimed
```

---

# 78. Example Exploratory Status Record

```text
Protocol Concepts:
USO Evidence Protocol v0.9.5

Status:
EXPLORATORY USE

Test Manifest:
Not completed

Formal Measurement:
Not claimed

Full Conformance:
Not claimed

Purpose:
Investigate AI-system response variability
before designing a Formal Measurement.
```

---

# 79. Status Language Should Travel With Public Claims

If a public case study uses a USO result, the status should not disappear merely because the artifact is shorter.

For example:

```text
USO v0.9.5
FULL CONFORMANCE
```

may be appropriate if supported.

If the work was exploratory:

```text
USO v0.9.5
EXPLORATORY USE
```

is more accurate.

Do not upgrade the status for marketing convenience.

---

# 80. Avoid "Based on USO" as a Substitute for Status

The phrase:

```text
Based on USO
```

is vague.

It could mean:

```text
used one terminology term
```

```text
used the Observation States
```

```text
used the entire Formal Measurement protocol
```

```text
passed Full Conformance review
```

Prefer an explicit status.

For example:

```text
USO v0.9.5
PARTIAL IMPLEMENTATION
```

is far more informative.

---

# 81. Avoid "USO Methodology Applied" Without Scope

Likewise:

```text
USO methodology applied
```

does not reveal whether:

- the Test Manifest existed
- execution counts were fixed
- exclusions were governed
- Determination Coverage was reported
- Claim Validation was performed
- conformance was assessed

Use the defined implementation status instead.

---

# 82. Public Status Should Be Correctable

If a public status statement is found to be wrong, correct it.

Example:

```text
Previously:
FULL CONFORMANCE

Corrected:
PARTIAL IMPLEMENTATION
```

with a short explanation.

Correcting an unsupported status claim strengthens the evidentiary record.

Preserving an incorrect claim for appearance does not.

---

# 83. Status Changes Should Be Versioned Where Material

If a material correction changes the status of a report or implementation, consider versioning the artifact.

Example:

```text
Report v1:
PARTIAL IMPLEMENTATION

Report v2:
FULL CONFORMANCE after required audit completion
```

This maintains historical traceability.

---

# 84. The Repository Is the Current Source of Status

For the public candidate project, the repository should remain the primary operational source for:

```text
current documentation
```

```text
issues
```

```text
validation status
```

```text
implementation artifacts
```

```text
future releases
```

Tagged releases provide historical snapshots.

The current branch may evolve after the tag, but that does not change the historical tagged release.

---

# 85. The Release Is the Citation Boundary

When citing a specific protocol version, cite the tagged release or persistent archival record associated with that version.

For example:

```text
USO Evidence Protocol v0.9.5
```

should resolve to the actual v0.9.5 release rather than an unspecified moving branch.

This improves reproducibility.

---

# 86. Future v1.0 Status

If and when the evidence supports promotion, the project may release:

```text
USO Evidence Protocol v1.0
```

That should represent a new public version.

The v0.9.5 release should remain accessible as the Final Candidate historical record.

v1.0 should not retroactively replace the fact that v0.9.5 was a candidate.

---

# 87. A v1.0 Release Would Still Have Limits

Even after promotion to v1.0, avoid assuming that:

```text
1.0 = scientifically perfect
```

```text
1.0 = universal standard
```

```text
1.0 = permanent
```

```text
1.0 = immune from future defects
```

A stable release remains subject to evidence, implementation experience, and future revision.

Version maturity is not epistemic certainty.

---

# 88. The Conformance Decision Rule

When deciding status, ask:

```text
Were all applicable mandatory requirements satisfied?
```

If yes:

```text
FULL CONFORMANCE
```

If no, but substantial USO controls were implemented:

```text
PARTIAL IMPLEMENTATION
```

If the work uses USO concepts without satisfying Formal Measurement requirements:

```text
EXPLORATORY USE
```

Do not select the status according to what sounds strongest.

Select the status according to the evidence.

---

# 89. The Validation Decision Rule

When describing validation, ask:

```text
What independent procedure was actually completed?
```

Then name that procedure.

For example:

```text
Independent Classification completed
```

rather than:

```text
USO validated
```

```text
Independent Implementation completed
```

rather than:

```text
USO proven reproducible
```

The validation claim should match the study.

---

# 90. The Adoption Decision Rule

When describing adoption, ask:

```text
What evidence shows actual external use?
```

Potential evidence might include:

```text
independent implementations

published conformant studies

external repositories

documented practitioner use

third-party integrations
```

Do not infer adoption from:

```text
page views

social reactions

citations alone

downloads alone
```

unless those are the specific behaviors being reported.

---

# 91. The Standardization Decision Rule

Before describing USO as:

```text
an industry standard
```

ask what evidence establishes that status.

Potential evidence may require:

- broad multi-party adoption
- recognized standard-setting process
- formal governance
- industry consensus
- institutional recognition

Until such evidence exists, describe USO by its actual status.

---

# 92. The Certification Decision Rule

Before using:

```text
Certified
```

there would need to be a formally established certification mechanism defining:

- certifying authority
- eligibility
- evaluation procedure
- audit requirements
- status duration
- revocation
- appeals
- version scope

The current candidate release does not establish this.

Therefore:

```text
USO Certified
```

must not be used.

---

# 93. Status Is Part of Evidence Integrity

Status language may appear administrative.

It is not.

Calling:

```text
EXPLORATORY USE
```

a:

```text
FULL CONFORMANCE measurement
```

changes how the reader interprets the evidence.

Calling:

```text
Final Candidate
```

an:

```text
industry standard
```

changes the apparent authority of the protocol.

Calling:

```text
validator PASS
```

a:

```text
scientific validation
```

changes the apparent strength of the evidence.

Status language is itself a reporting claim.

---

# 94. USO Applies Its Own Rule to Its Status

USO's governing principle applies to USO itself.

The project should not claim:

```text
more validation than completed
```

```text
more adoption than observed
```

```text
more authority than established
```

```text
more reproducibility than tested
```

```text
more standardization than documented
```

The same evidence discipline applied to AI-search reporting should apply to the protocol's own development.

---

# 95. Current Public Status Summary

At the current v0.9.5 release stage:

```text
Protocol Version:
0.9.5

Protocol Status:
Final Candidate Specification

Public Repository:
Available

Tagged Release:
Available

Machine-Readable Schemas:
Available

Reference Validator:
Available

Initial Conformance Suite:
Available

Gold Test Set:
Available

Independent Classification Protocol:
Available

Independent Implementation Protocol:
Available

Independent Materiality Review Protocol:
Available

Independent Validation Results:
Pending until completed and published

External Certification Program:
None

"USO Certified" Status:
Not permitted

v1.0:
Not yet released
```

This is the appropriate boundary for the candidate.

---

# 96. Practical Status Checklist

Before publishing any status claim, ask:

### Version

```text
Which USO version does this claim apply to?
```

### Artifact

```text
Which Test, report, implementation,
or protocol artifact is being described?
```

### Conformance

```text
Are all applicable mandatory requirements satisfied?
```

### Missing Requirements

```text
If not, are they disclosed?
```

### Validation

```text
Which independent validation procedure
has actually been completed?
```

### Certification

```text
Am I implying a certification program
that does not exist?
```

### Standardization

```text
Am I implying industry-standard status
without evidence of standardization?
```

### Adoption

```text
Am I confusing awareness with adoption?
```

### Scientific Claims

```text
Am I describing a limited validation result
as scientific proof?
```

### Historical Integrity

```text
Does the status correspond to the
version that actually existed at that time?
```

If the language implies more than the evidence establishes, narrow it.

---

# 97. Quick Reference

| Question | Correct Concept |
|---|---|
| Did this Test satisfy applicable USO requirements? | Conformance |
| Were some mandatory requirements missing? | Partial Implementation |
| Was USO used only for investigation? | Exploratory Use |
| Can independent reviewers classify consistently? | Independent Classification |
| Can another developer reproduce implementation behavior? | Independent Implementation |
| Can technically compliant reporting still mislead? | Materiality Review |
| Can someone deliberately exploit the protocol? | Adversarial Review |
| Are organizations actually using the protocol? | Adoption |
| Has a standards body or recognized process established it as a standard? | Standardization |
| Has a formal certifying authority evaluated it? | Certification |
| Is v0.9.5 the current released maturity level? | Final Candidate Specification |

---

# 98. The Status Principle

A strong methodology does not gain credibility by using the strongest possible label.

It gains credibility by using the most accurate one.

The correct progression is:

```text
Evidence
      ↓
Assessment
      ↓
Status
      ↓
Claim
```

Not:

```text
Desired Status
      ↓
Find Language That Sounds Like Evidence
```

For a Test:

```text
FULL CONFORMANCE
```

should be used only when the applicable requirements are satisfied.

For the protocol:

```text
Final Candidate Specification
```

should remain the status until the evidence supports promotion.

For validation:

```text
completed
```

should mean the relevant independent procedure was actually completed.

For adoption:

```text
adopted
```

should correspond to actual external use.

For standardization:

```text
standard
```

should correspond to actual standard-setting evidence.

For certification:

```text
certified
```

should correspond to an actual certification system.

> **No conclusion may outrun its evidence.**

---

# Normative Source

This page is explanatory and non-normative.

The canonical normative source is the tagged specification:

https://github.com/miggymacster/uso-evidence-protocol

Current candidate release:

https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5

Relevant project artifacts include:

```text
/SPECIFICATION.md

/REPORTING-INTEGRITY-CORE.md

/validation/VALIDATION-STATUS.md

/validation/independent-classification-protocol.md

/validation/independent-implementation-protocol.md

/validation/independent-materiality-review-protocol.md

/schema

/tools

/tests/conformance
```

For formal conformance requirements, protocol status, validation procedures, version governance, and normative language, use the tagged specification and released artifacts.

If this wiki conflicts with the tagged release, **the tagged release controls**.