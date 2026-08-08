# Schemas and Validator

This page explains the machine-readable components of the **USO Evidence Protocol** and the role of the USO Reference Validator.

It is explanatory and non-normative.

If this page conflicts with the tagged specification, the tagged specification controls.

> **Governing principle: No conclusion may outrun its evidence.**

---

## Overview

USO v0.9.5 includes machine-readable schemas and a reference validator so that important parts of a Formal Measurement can be represented consistently and checked programmatically.

The current candidate package includes:

```text
uso-evidence.schema.json

uso-test-manifest.schema.json

uso-test-registry.schema.json

uso-report.schema.json

uso-gold-response.schema.json
```

The release also includes:

```text
USO Reference Validator v0.1

Conformance test suite

Synthetic end-to-end example

Gold Test response tooling
```

These artifacts are intended to make the protocol operational rather than leaving it as prose alone.

The schemas define structure.

The validator checks structural and selected cross-record requirements.

Neither replaces analytical judgment.

---

# 1. Why Machine-Readable Artifacts Exist

A written methodology can be interpreted inconsistently.

Machine-readable artifacts help reduce ambiguity by defining:

- required fields
- permitted values
- relationships between fields
- identifiers
- enumerations
- conditional requirements
- record structure
- expected evidence organization
- report structure

They also make it possible to detect inconsistencies between what a Test says was planned and what the resulting evidence contains.

For example:

```text
Test Manifest:

Planned executions for Prompt P001:
3
```

but:

```text
Evidence records:

P001 execution 1
P001 execution 2
```

A machine-readable validation process can identify that the planned third Execution is missing.

---

# 2. JSON Schema Version

The current USO schemas target:

```text
JSON Schema Draft 2020-12
```

This provides a standard machine-readable format for expressing structural requirements.

The schemas are versioned independently from the protocol where appropriate.

The current candidate schema generation is:

```text
v0.1
```

and is aligned to:

```text
USO Evidence Protocol v0.9.5
```

A schema version should not be interpreted as a separate methodology.

It is an implementation artifact supporting the protocol.

---

# 3. The Evidence Schema

File:

```text
schema/uso-evidence.schema.json
```

The Evidence Schema defines the structure used to record execution-level evidence.

Its purpose is to preserve what actually occurred during a Test.

A valid evidence record can include information such as:

- Test identifier
- Prompt identifier
- system
- Execution identifier
- execution status
- execution context
- original response evidence
- Observation State classifications
- Recommendation scope where applicable
- Adverse Treatment
- Claim Validation
- evidence references
- exclusion information where applicable

The Evidence Schema represents the evidentiary layer of the measurement.

It should not be treated as a reporting summary.

---

# 4. Execution-Level Reality

USO treats the individual Execution as an important unit of evidence.

For example:

```text
Prompt:
P001

System:
System A

Execution:
1
```

may produce:

```text
MENTIONED = OBSERVED

CITED = OBSERVED

INCLUDED = OBSERVED

RECOMMENDED = NOT OBSERVED

ADVERSELY_TREATED = NOT OBSERVED
```

Another execution of the same Prompt may produce different classifications.

Example:

```text
Prompt:
P001

System:
System A

Execution:
2

MENTIONED = OBSERVED

CITED = NOT OBSERVED

INCLUDED = OBSERVED

RECOMMENDED = OBSERVED

ADVERSELY_TREATED = NOT OBSERVED
```

The schema preserves these as separate observations.

They should not be silently collapsed into a single artificial answer.

---

# 5. Recommendation Scope

Where:

```text
RECOMMENDED = OBSERVED
```

the Evidence Schema supports preservation of the applicable Recommendation scope.

Examples may include:

```text
UNCONDITIONAL
```

```text
CONDITIONAL
```

```text
COMPARATIVE
```

The qualifier matters.

For example:

```text
Choose ExampleCo if 24-hour availability is your priority.
```

should not later become:

```text
The system recommends ExampleCo.
```

without preserving the condition.

The machine-readable record should carry the scope required by the evidence.

---

# 6. Observation-State Values

The primary Observation States use the three-state evidentiary model:

```text
OBSERVED

NOT OBSERVED

NOT ESTABLISHED
```

These values have different meanings.

### OBSERVED

The evidence sufficiently establishes that the state occurred.

### NOT OBSERVED

The available evidence can be evaluated and the state did not occur.

### NOT ESTABLISHED

The available evidence is insufficient to determine whether the state occurred.

Machine-readable validation helps preserve these distinctions.

It should not silently transform:

```text
NOT ESTABLISHED
```

into:

```text
NOT OBSERVED
```

---

# 7. The Test Manifest Schema

File:

```text
schema/uso-test-manifest.schema.json
```

The Test Manifest Schema represents what the analyst planned before execution.

It is one of the principal controls against outcome-driven measurement design.

The Manifest can record areas such as:

- Test identifier
- Target Entity
- Prompt Set
- Prompt identifiers
- systems
- System Selection Scope
- Prompt Provenance
- Prompt Construction Mode
- Represented Need
- branded/non-branded status
- planned execution counts
- geography
- locale
- comparison design
- aggregation rules
- exclusion rules
- classification audit design

The Manifest creates a machine-readable declaration of the Test design.

---

# 8. Why the Manifest Matters

Without a predeclared design, an analyst can alter the Test after seeing results.

For example:

```text
Initial design:
3 systems
```

Observed outcomes:

```text
System A:
favorable

System B:
favorable

System C:
unfavorable
```

Revised report:

```text
Systems analyzed:
A and B
```

If System C was removed merely because its result was unfavorable, the reported Test no longer represents the original measurement design.

The Manifest provides a reference point for detecting this kind of drift.

---

# 9. Manifest/Evidence Drift

One of the important cross-record questions is:

```text
Does the Evidence still match the Test Manifest?
```

Potential drift can include:

- undeclared systems
- undeclared Prompts
- missing Prompts
- additional outcome-driven Prompts
- missing planned Executions
- additional undeclared Executions
- changed Target Entity
- changed Test identifier
- changed execution context
- changed aggregation structure

The Reference Validator performs selected reconciliation checks between the Manifest and Evidence records.

---

# 10. The Test Registry Schema

File:

```text
schema/uso-test-registry.schema.json
```

The Test Registry provides a broader governance record for a Test or Test Family.

It can help identify:

- Test identity
- Test Family
- Target Entity
- responsible organization
- status
- related Test Manifests
- version relationships
- registry accessibility
- related measurement records

The Registry helps make the measurement discoverable within a broader testing program.

---

# 11. Why a Registry Matters

Suppose an organization conducts:

```text
Test 1:
unfavorable

Test 2:
mixed

Test 3:
favorable
```

and only Test 3 is published.

A Registry can help preserve the existence and relationship of the broader Test Family.

This reduces the risk that a single favorable measurement is represented as though it were the only test conducted.

The Registry is a governance artifact.

It does not independently prove that every Test was fairly designed.

---

# 12. The Report Schema

File:

```text
schema/uso-report.schema.json
```

The Report Schema defines a machine-readable structure for reporting USO results.

It is designed to reconcile reported values with the underlying evidence.

Relevant areas can include:

- Test identity
- report scope
- valid Execution counts
- excluded Execution counts
- Observation State totals
- Determination Coverage
- system-level results
- Prompt-level results where applicable
- Adverse Treatment
- Claim Validation
- warnings
- comparison reporting
- conformance information

The Report Schema is not merely a presentation template.

It provides a structured reporting record that can be checked against the Evidence.

---

# 13. Report/Evidence Reconciliation

A report should not contain totals that contradict the execution ledger.

For example:

```text
Evidence:

RECOMMENDED = OBSERVED:
12

RECOMMENDED = NOT OBSERVED:
15

RECOMMENDED = NOT ESTABLISHED:
3
```

The Report should not say:

```text
RECOMMENDED = OBSERVED:
18
```

unless there is an explicitly different and valid aggregation level being reported.

The validator can check selected report-to-evidence relationships.

This helps detect:

- incorrect totals
- denominator drift
- missing states
- inconsistent coverage
- missing adverse results
- unaccounted Executions

---

# 14. Claim Validation Structure

USO separates execution-level status from claim-level factual validation.

Decision-Material Claims can receive claim-level outcomes such as:

```text
VERIFIED

INACCURATE

MATERIALLY_MISLEADING

UNVERIFIED
```

An Execution may also contain:

```text
NO_CLAIM_EVALUATED
```

where no applicable Decision-Material Claim was evaluated.

These are different analytical units.

The Report Schema keeps claim-level outcomes separate from execution-level no-claim status so that incompatible denominators are not mixed together.

For example:

```text
Decision-Material Claims evaluated:
20
```

may produce:

```text
VERIFIED:
12

INACCURATE:
4

MATERIALLY_MISLEADING:
2

UNVERIFIED:
2
```

Separately:

```text
Executions with no claim evaluated:
55
```

The 55 should not be inserted into the 20-claim accuracy denominator.

---

# 15. The Gold Response Schema

File:

```text
schema/uso-gold-response.schema.json
```

The Gold Response Schema supports structured participant responses during Gold Test classification exercises.

Its purpose is to allow independent evaluators to submit classifications in a standardized format.

This supports:

- consistent response structure
- automated scoring
- evaluator comparison
- disagreement analysis
- reproducible validation exercises

It does not reveal the candidate answer key to participants.

---

# 16. The Gold Test Set

The current candidate release includes:

```text
50 cases
```

comprising:

```text
40 execution-classification cases

10 reporting-integrity cases
```

These cases are intended to test difficult classification and reporting boundaries.

Examples of boundaries represented in the candidate set include:

- MENTIONED vs INCLUDED
- INCLUDED vs RECOMMENDED
- conditional Recommendation
- ADVERSELY_TREATED
- Represented Need
- entity ambiguity
- NOT ESTABLISHED
- Claim Validation
- retrieval uncertainty
- low Determination Coverage
- Prompt-construction overclaiming
- comparison manipulation
- causal framing
- derivative-artifact qualifier stripping
- audit-sampling manipulation
- exclusion manipulation

The Gold Test Set is part of the validation infrastructure.

It is not itself proof that the protocol is correct.

---

# 17. Candidate Answer Key

The release includes a separate candidate answer key.

This separation is intentional.

Independent participants should not receive the candidate answer key before completing their classifications.

The candidate key should be treated as:

```text
a proposed reference classification
```

not:

```text
an unquestionable truth source
```

If multiple independent reviewers disagree with a candidate classification, the disagreement may expose:

- specification ambiguity
- classification boundary weakness
- answer-key error
- implementation ambiguity
- need for clarification

The validation process should investigate disagreement rather than automatically treating the candidate key as correct.

---

# 18. The USO Reference Validator

The release includes:

```text
tools/uso_validator.py
```

Current version:

```text
USO Reference Validator v0.1
```

The validator performs schema validation and selected cross-record reconciliation checks.

Its purpose is to detect inconsistencies that would otherwise require extensive manual inspection.

---

# 19. What the Validator Can Check

The current Reference Validator can help identify areas such as:

- schema violations
- Manifest/Evidence drift
- undeclared Prompts
- undeclared systems
- missing expected Executions
- execution-count mismatches
- inconsistent Test identifiers
- context-parity issues
- incorrect report counts
- incorrect rates
- Determination Coverage inconsistencies
- missing Adverse Treatment reporting
- Claim Validation warning conditions
- invalid or inconsistent exclusions
- Test Registry accessibility issues

The exact behavior is defined by the current validator implementation and associated tests.

The validator should not be assumed to check requirements that have not been implemented.

---

# 20. Example: Missing Execution

Manifest:

```text
Prompt P001

System:
System A

Planned executions:
3
```

Evidence:

```text
P001-A-01
P001-A-02
```

Missing:

```text
P001-A-03
```

The validator can identify that the evidence package does not contain the planned number of Executions.

This does not necessarily mean misconduct occurred.

It means the package does not reconcile with the declared plan.

The discrepancy must be resolved or explained.

---

# 21. Example: Undeclared Prompt

Manifest:

```text
Declared Prompts:

P001
P002
P003
```

Evidence:

```text
P001
P002
P003
P004
```

The presence of:

```text
P004
```

may indicate an undeclared execution condition.

The validator can flag that the Evidence contains a Prompt not declared in the Manifest.

The analyst must then determine whether:

- the Manifest is incomplete
- the Prompt was improperly added
- the record is misidentified
- another permitted explanation applies

---

# 22. Example: Undeclared System

Manifest:

```text
Systems:

System A
System B
System C
```

Evidence contains:

```text
System D
```

The Reference Validator can identify the mismatch.

This helps prevent an additional system from being introduced without corresponding Manifest disclosure.

---

# 23. Example: Incorrect Determination Coverage

Evidence:

```text
Valid Executions:
100

RECOMMENDED = OBSERVED:
20

RECOMMENDED = NOT OBSERVED:
50

RECOMMENDED = NOT ESTABLISHED:
30
```

The determinable count is:

```text
20 + 50 = 70
```

Therefore:

```text
Determination Coverage = 70%
```

If the Report states:

```text
Determination Coverage = 90%
```

the package contains a reconciliation error.

A validator can detect this type of inconsistency.

---

# 24. Example: Missing Adverse Reporting

Suppose Evidence contains:

```text
ADVERSELY_TREATED = OBSERVED:
8
```

but the Report publishes Recommendation results while omitting Adverse Treatment where the applicable reporting rule requires it.

The validator can flag the missing adverse reporting relationship where implemented.

This helps prevent favorable-state reporting from silently suppressing negative decision evidence.

---

# 25. Example: Report Count Mismatch

Evidence:

```text
INCLUDED = OBSERVED:
31
```

Report:

```text
INCLUDED = OBSERVED:
38
```

This is not an interpretive disagreement.

It is a reconciliation problem.

The report does not match the underlying execution record.

Cross-record validation is designed to detect this class of defect.

---

# 26. Example: Exclusion Integrity

Suppose:

```text
180 Executions planned

177 retained

3 excluded
```

The evidence package should account for those exclusions according to the applicable rules.

The validator can inspect whether:

- exclusions are declared
- excluded records are identified
- applicable exclusion information exists
- report counts reconcile after exclusion

However, software cannot always determine whether the analyst's real motivation for excluding a case was outcome-driven.

That may require external review.

---

# 27. Schema Validation Is Not the Same as Conformance

A file can be structurally valid while the overall Test remains nonconformant.

For example:

```text
Prompt Construction Mode:
ENTITY_INFORMED
```

may be valid schema content.

But a report could still improperly claim:

```text
90% market visibility
```

The schema may accept the data structure.

The reporting interpretation may still violate the protocol.

Structural validity is therefore narrower than protocol conformance.

---

# 28. Validator PASS Does Not Mean Scientifically Proven

A successful validator result does not establish:

```text
scientific validity
```

```text
independent reproducibility
```

```text
market representativeness
```

```text
causal validity
```

```text
industry adoption
```

```text
v1.0 readiness
```

A PASS means only that the package passed the checks performed by that validator version.

The claim should not exceed that boundary.

---

# 29. Validator PASS Does Not Replace Human Classification

A validator can check whether:

```text
RECOMMENDED
```

contains an allowed value such as:

```text
OBSERVED
```

It cannot necessarily determine whether the analyst was correct to classify the response as a Recommendation.

For example:

```text
ExampleCo is a strong local provider.
```

Whether that constitutes:

```text
INCLUDED
```

or:

```text
RECOMMENDED
```

depends on the classification rules and response context.

Independent human classification is required to test whether those boundaries are sufficiently reproducible.

---

# 30. Validator PASS Does Not Prove Comparator Fairness

Suppose the Manifest contains:

```text
Comparison Set:

Competitor A
Competitor B
Competitor C
```

The file can be structurally valid.

But imagine the analyst previously tested 50 competitors and selected only the three weakest after seeing the results.

The JSON structure alone may not reveal that history.

Outcome-informed comparator selection is a methodological issue that may require:

- Registry review
- process evidence
- independent review
- adversarial testing

Machine-readable validation cannot establish every element of procedural integrity.

---

# 31. Validator PASS Does Not Prove Prompt Independence

A Manifest may state:

```text
Prompt Construction Mode:
ENTITY_INDEPENDENT
```

The schema can validate that this is an allowed value.

The validator cannot necessarily prove that the analyst truly constructed the Prompts independently of Target Entity knowledge.

That is partly a provenance and procedural question.

Supporting evidence may include:

- Prompt source records
- timestamps
- source datasets
- construction logs
- independent review

The label itself is not proof of the underlying process.

---

# 32. Validator PASS Does Not Prove Causal Neutrality

A report may avoid an explicit field saying:

```text
Causality = claimed
```

while the artifact title states:

```text
How Our Optimization Increased AI Recommendations
```

Machine-readable report validation may not capture every rhetorical implication of:

- titles
- captions
- graphics
- slide framing
- marketing copy
- executive summaries

Artifact-wide causal review remains necessary.

---

# 33. Validator PASS Does Not Prove Equal Prominence

A machine-readable record may contain all required qualifiers.

That does not prove they are presented with Equal Prominence in the final artifact.

For example:

```text
Headline:

72% AI Visibility
```

and:

```text
Fine print:

18 entity-informed Prompts
one tested system
Determination Coverage 54%
```

may exist in the same presentation.

The underlying data may be structurally complete.

The visual presentation may still be materially misleading.

Equal Prominence often requires human review.

---

# 34. Manual Review Warnings

The current reference implementation may emit warnings or require manual review for issues that cannot be conclusively resolved by machine validation alone.

Examples include areas such as:

- cross-system weighted formulas
- external Comparison Universe completeness
- audit-seed timing
- automated or hybrid classifier audit design
- presentation-level interpretation
- procedural intent

A warning should not automatically be treated as a failure.

It means the issue requires review beyond the validator's deterministic checks.

---

# 35. Conformance Test Suite

The release includes an initial known-pass/known-fail conformance test suite.

The purpose is to confirm that the Reference Validator behaves as expected against deliberately constructed examples.

A test may be designed to:

```text
PASS
```

because the package is structurally and cross-record consistent.

Another may be designed to:

```text
FAIL
```

because a known defect has been inserted.

Examples may include:

- missing Executions
- undeclared Prompts
- incorrect report counts
- invalid coverage
- Registry problems
- exclusion defects

The suite provides regression protection for the validator implementation.

---

# 36. Known-Pass / Known-Fail Testing

A validator is difficult to trust if it is tested only on valid files.

Known-fail examples are important.

Suppose a test package intentionally contains:

```text
Manifest:
3 Executions planned

Evidence:
2 Executions present
```

Expected result:

```text
FAIL
```

If the validator returns:

```text
PASS
```

the implementation has failed to detect a known defect.

Likewise, a valid package should not fail because the validator incorrectly interprets a permitted structure.

Both directions matter.

---

# 37. Synthetic End-to-End Example

The release includes a full synthetic reference bundle representing a complete measurement flow.

The example demonstrates how the artifacts connect:

```text
Test Registry
      ↓
Test Manifest
      ↓
Evidence
      ↓
Report
      ↓
Validator
```

The synthetic bundle has been used to verify that the current schemas and reference validator can operate together as an implementation ecosystem.

This demonstrates internal implementation coherence.

It does not constitute independent external reproduction.

---

# 38. Reference Implementation vs Independent Implementation

The USO Reference Validator was created as part of the candidate protocol implementation.

Therefore it is:

```text
a reference implementation
```

not:

```text
an independent implementation
```

Independent implementation requires another party to build compatible behavior from the public specification and schemas without relying on the author's private implementation logic.

That is a separate validation milestone.

---

# 39. Why Independent Implementation Matters

A specification may appear clear to its author because the author already knows what the rules are intended to mean.

An independent implementer does not have that advantage.

If another implementer cannot determine:

- required data structures
- reconciliation logic
- classification boundaries
- aggregation requirements
- error conditions

from the published materials, the specification may contain ambiguity.

Independent implementation is therefore an important test of specification clarity.

---

# 40. Gold Scoring Tool

The release includes:

```text
tools/score_gold_results.py
```

This supports structured comparison between independent participant responses and the candidate reference classifications.

The objective is not simply to produce one impressive score.

The validation process should examine disagreement by boundary.

For example:

```text
MENTIONED agreement
```

may be high while:

```text
INCLUDED vs RECOMMENDED agreement
```

may be lower.

That difference is methodologically important.

---

# 41. Do Not Collapse Validation Into One Number

A single overall agreement number can hide important weaknesses.

Suppose:

```text
Overall agreement:
92%
```

but:

```text
MENTIONED:
99%

CITED:
98%

INCLUDED:
94%

RECOMMENDED:
71%
```

The overall score may conceal a major Recommendation-classification problem.

Validation should preserve boundary-level evidence.

Raw agreement should remain visible.

Additional chance-corrected agreement measures may be used where appropriate, but they should not replace the underlying classification results.

---

# 42. Candidate Key Disagreement Is Evidence

If independent reviewers consistently disagree with the candidate answer key, that disagreement should be investigated.

Possible explanations include:

```text
reviewers are wrong
```

but also:

```text
candidate answer key is wrong
```

```text
specification is ambiguous
```

```text
classification rule is underspecified
```

```text
example contains insufficient evidence
```

```text
multiple interpretations are defensible
```

The validation process should not assume the candidate reference classification always wins.

---

# 43. Schemas Do Not Define New Normative Requirements

The schemas implement the protocol.

They should not silently introduce methodological requirements that do not exist in the normative specification.

If a schema and specification conflict, the conflict should be treated as an implementation or specification defect requiring resolution.

It should not be silently rationalized.

The tagged specification remains the controlling normative source.

---

# 44. Validator Behavior Should Be Traceable

Where the validator rejects a package, the failure should be understandable.

A useful validation failure should identify:

- affected artifact
- affected identifier
- relevant field or relationship
- expected condition
- actual condition

Example:

```text
ERROR

Prompt:
P014

System:
System B

Expected Executions:
3

Observed Executions:
2
```

This is more useful than:

```text
Validation failed.
```

Traceable errors support implementation, debugging, and independent review.

---

# 45. Errors vs Warnings

The Reference Validator can distinguish between conditions that can be deterministically rejected and conditions that require review.

Conceptually:

### ERROR

A rule that the validator can establish has been violated.

Example:

```text
Report claims 40 OBSERVED Recommendations,
but Evidence contains 32.
```

### WARNING

A condition requires interpretation or manual review.

Example:

```text
Cross-system weighting detected.
Review formula and reporting interpretation.
```

Warnings should not be ignored merely because they do not force validator failure.

They identify areas where machine validation reaches its boundary.

---

# 46. Schema Files Are Part of the Public Contract

Because the schemas are publicly released and versioned, software implementers can build against them.

This helps establish:

- reproducible field names
- enumerated values
- data expectations
- shared record structure
- implementation interoperability

Changes to those structures should therefore be version-controlled.

A silent schema change can break:

- validators
- third-party software
- archived evidence
- reports
- independent implementations

Versioning matters.

---

# 47. Do Not Rewrite Historical Artifacts

A released Test package should remain attributable to the schema and protocol version under which it was created.

For example:

```text
Protocol:
0.9.5

Evidence Schema:
0.1
```

A future schema version should not silently redefine what the historical record meant.

Historical records should remain interpretable under their declared versions.

---

# 48. Recommended Validation Workflow

A practical machine-validation workflow is:

```text
1. Build the Test Registry

2. Build the Test Manifest

3. Execute the Test

4. Create execution-level Evidence records

5. Validate each artifact against its schema

6. Run cross-record validation

7. Resolve deterministic errors

8. Review warnings manually

9. Generate the Report

10. Reconcile Report against Evidence

11. Run validator again

12. Preserve validator output with the Test package
```

This should occur before publication where possible.

---

# 49. Example Validation Flow

```text
Test Registry
      |
      v
Schema Validation
      |
      v

Test Manifest
      |
      v
Schema Validation
      |
      v

Execution Evidence
      |
      v
Schema Validation
      |
      v

Cross-Record Reconciliation
      |
      v

Report
      |
      v
Schema Validation
      |
      v

Report/Evidence Reconciliation
      |
      v

Manual Review of Warnings
      |
      v

Publication Decision
```

A machine PASS is one stage in the workflow.

It is not the final methodological judgment.

---

# 50. Example Validator Interpretation

Suppose the validator returns:

```text
Errors:
0

Warnings:
0
```

A defensible statement is:

```text
The package passed USO Reference Validator v0.1
with zero reported errors and zero warnings.
```

Do not automatically transform that into:

```text
The Test is scientifically validated.
```

or:

```text
The results are proven correct.
```

The validator only establishes what it actually checked.

---

# 51. Example With Warnings

Suppose:

```text
Errors:
0

Warnings:
2
```

The correct next step is not:

```text
Ignore warnings because validation passed.
```

The warnings should be reviewed.

For example:

```text
WARNING:
Cross-system weighted formula requires manual review.
```

```text
WARNING:
External Comparison Universe completeness cannot be established automatically.
```

The final report should not proceed as though those issues do not exist.

---

# 52. Example With Errors

Suppose:

```text
Errors:
3
```

such as:

```text
Missing planned Execution

Incorrect Report count

Undeclared Prompt
```

The package should not be treated as reconciled.

The analyst should resolve the underlying issue rather than merely editing validator output.

The objective is to correct the evidence package.

---

# 53. Machine Validation Cannot Establish Intent

A recurring boundary is the difference between:

```text
what the records contain
```

and:

```text
why the analyst made a decision
```

For example, a machine may see:

```text
Comparison Set:
A
B
C
D
```

It may not know whether those competitors were:

```text
selected before execution
```

or:

```text
selected after seeing which competitors performed worst
```

Procedural provenance is therefore essential.

Some forms of integrity cannot be inferred from the final JSON alone.

---

# 54. Machine Validation Cannot Establish Material Misleadingness Everywhere

A report can satisfy every structural field and still mislead through framing.

Example:

```text
Headline:
"We Own AI Search"
```

Data:

```text
4 of 5 entity-informed Prompts
on one tested system
```

The underlying JSON may be structurally valid.

The headline materially broadens the apparent conclusion.

Human materiality review is required for this class of problem.

---

# 55. Machine Validation Cannot Establish Industry Adoption

The existence of schemas, code, validators, and tests demonstrates implementation maturity.

It does not establish:

```text
industry consensus
```

```text
industry adoption
```

```text
standardization
```

```text
scientific acceptance
```

Those require separate evidence.

The public candidate release is an implementation and validation candidate, not a declaration of universal acceptance.

---

# 56. Relationship to USO Reporting Integrity Core

The schemas and validator support implementation of controls reflected in the **USO Reporting Integrity Core v0.2**.

The Core addresses areas including:

```text
Scope of Measurement

Fixed Test Design

Prompt Construction

Represented Need

Execution-Level Reality

Determination Coverage

Favorable and Adverse Reporting

Execution and Exclusion Integrity

Comparison Universe

Like-for-Like Comparison

Causal Restraint

Equal Prominence and Derivative Integrity
```

Not every Core requirement can be completely automated.

The machine-readable artifacts support the controls where deterministic implementation is practical.

---

# 57. Relationship to Independent Validation

The schemas and validator form part of the candidate implementation.

Independent validation remains a separate requirement before v1.0 consideration.

The current validation program includes:

```text
Independent Classification

Independent Implementation

Independent Materiality Review

Adversarial Review
```

Each examines a different failure mode.

### Independent Classification

Can independent evaluators apply the classification rules consistently?

### Independent Implementation

Can another developer implement the protocol from the public materials?

### Independent Materiality Review

Can a technically compliant report still materially mislead a reasonable reader?

### Adversarial Review

Can someone intentionally construct a misleading result while claiming technical conformance?

A robust methodology should be tested against all four.

---

# 58. When to File an Implementation Issue

An implementation issue should be opened when the specification or schemas produce unclear software behavior.

Examples:

```text
Two schema rules appear contradictory.
```

```text
The validator rejects a structure permitted by the specification.
```

```text
The specification requires a field that the schema does not support.
```

```text
Two valid implementations produce incompatible results.
```

```text
An error condition is not defined.
```

Use the repository's:

```text
Implementation ambiguity
```

issue template.

---

# 59. When to File a Specification Defect

A schema or validator problem may reveal a deeper normative defect.

Examples:

```text
The specification permits two contradictory interpretations.
```

```text
A mandatory rule cannot be represented consistently.
```

```text
A reporting requirement conflicts with an aggregation rule.
```

```text
A conformance condition is internally inconsistent.
```

In those cases, use the:

```text
Specification defect
```

issue template.

Implementation should not silently rewrite the normative rule.

---

# 60. When to File an Adversarial Exploit

Suppose a user constructs a report that:

```text
passes structural checks
```

and:

```text
appears technically conformant
```

but:

```text
is materially misleading
```

That is especially important evidence.

Use the:

```text
Adversarial exploit
```

issue template.

The goal is not merely to demonstrate clever misuse.

The goal is to determine whether the protocol requires a minimal correction.

---

# 61. When to File a Classification Disagreement

If a Gold Test case or real-world evidence example supports more than one defensible classification, use the:

```text
Classification disagreement
```

issue template.

Useful information includes:

- case or evidence
- your classification
- alternative classification
- relevant clause
- why the rule appears ambiguous

Classification disagreement is valuable validation evidence.

It should not automatically be treated as reviewer error.

---

# 62. Practical Developer Checklist

Before treating a USO implementation as complete, verify:

```text
Does it validate against Draft 2020-12 schemas?
```

```text
Does it preserve Test identifiers across artifacts?
```

```text
Does it reconcile Manifest and Evidence?
```

```text
Does it account for every planned Execution?
```

```text
Does it detect undeclared Prompts?
```

```text
Does it detect undeclared systems?
```

```text
Does it preserve NOT ESTABLISHED?
```

```text
Does it preserve Recommendation scope?
```

```text
Does it preserve Adverse Treatment?
```

```text
Does it keep claim-level validation separate
from execution-level no-claim status?
```

```text
Does it calculate Determination Coverage correctly?
```

```text
Does it reconcile Report counts with Evidence?
```

```text
Does it preserve exclusions?
```

```text
Does it expose warnings requiring human review?
```

```text
Can another reviewer trace an error back to the relevant record?
```

---

# 63. Practical Analyst Checklist

Before relying on a validator PASS, ask:

```text
Were the Prompts actually constructed as declared?
```

```text
Were the systems selected before outcomes were known?
```

```text
Were execution counts fixed?
```

```text
Were exclusions outcome-independent?
```

```text
Was the Represented Need recorded before classification?
```

```text
Were comparison entities selected fairly?
```

```text
Are Recommendation classifications substantively correct?
```

```text
Was Adverse Treatment classified consistently?
```

```text
Were Decision-Material Claims validated against proper Sources of Record?
```

```text
Does the report preserve Determination Coverage?
```

```text
Does the final artifact avoid unsupported causal framing?
```

```text
Do material qualifiers receive Equal Prominence?
```

The validator supports the analyst.

It does not replace the analyst.

---

# 64. What the Machine-Readable Layer Establishes

The current candidate machine-readable layer demonstrates that USO v0.9.5 can be represented as a structured implementation ecosystem containing:

```text
normative specification

reporting Core

schemas

examples

Test Registry

Test Manifest

execution Evidence

Report structure

Gold Test response structure

reference validator

conformance tests
```

This is materially different from a methodology consisting only of prose.

It allows important requirements to become:

```text
inspectable

testable

versioned

reconcilable

implementable
```

---

# 65. What It Does Not Yet Establish

The existence of the implementation ecosystem does not yet establish:

```text
independent human classification reliability
```

```text
independent software implementation compatibility
```

```text
independent materiality robustness
```

```text
adversarial robustness
```

```text
scientific validation
```

```text
industry standard status
```

```text
v1.0 readiness
```

Those remain separate validation questions.

---

# 66. The Implementation Principle

Machine-readable methodology is useful because it converts parts of a written protocol into testable constraints.

But software should never create a stronger evidentiary claim merely because a field exists or a validator returns PASS.

The proper relationship is:

```text
Specification
      ↓
Machine-Readable Structure
      ↓
Validation
      ↓
Human Interpretation
      ↓
Bounded Conclusion
```

Not:

```text
Validator PASS
      ↓
Truth
```

The machine layer strengthens traceability.

It does not abolish uncertainty.

> **No conclusion may outrun its evidence.**

---

# Normative Source

This page is explanatory and non-normative.

The canonical normative source is the tagged specification:

https://github.com/miggymacster/uso-evidence-protocol

Current candidate release:

https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5

Relevant repository areas include:

```text
/schema

/tools

/tests/conformance

/examples

/gold

/validation
```

For Formal Measurement requirements, schema interpretation, conformance decisions, classification boundaries, and normative language, use the tagged specification and applicable released artifacts.

If this wiki conflicts with the tagged specification, **the tagged specification controls**.