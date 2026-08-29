# Independent Validation

This page explains the independent validation program for the **USO Evidence Protocol v0.9.5**.

The purpose of validation is not to confirm the protocol by assumption.

It is to test whether the protocol survives independent classification, independent implementation, materiality review, and adversarial use.

> **Governing principle: No conclusion may outrun its evidence.**

This page is explanatory and non-normative.

If this page conflicts with the tagged specification or released validation protocols, the tagged release controls.

---

## Overview

USO v0.9.5 is a **Final Candidate Specification**.

It has been translated into:

```text
normative specification

Reporting Integrity Core

machine-readable schemas

reference validator

conformance tests

synthetic end-to-end example

Gold Test Set

candidate answer key

validation protocols
```

Those artifacts establish that the candidate methodology can be expressed and implemented as a coherent system.

They do not yet establish independent validation.

The next question is whether people who did not design the protocol can:

```text
apply it consistently

implement it independently

identify misleading constructions

identify specification defects

reproduce expected behavior

challenge its boundaries successfully
```

Independent validation exists to answer those questions.

---

# 1. Validation Is Not a Single Event

USO does not treat validation as one binary condition.

The candidate validation program separates several different questions.

These include:

```text
Independent Classification
```

```text
Independent Implementation
```

```text
Independent Materiality Review
```

```text
Adversarial Review
```

These are different tests.

Passing one does not automatically mean the others have been passed.

---

# 2. Independent Classification

Independent Classification asks:

```text
Can multiple independent reviewers apply
the published USO rules to the same evidence
and reach sufficiently consistent classifications?
```

This primarily tests:

- Observation State boundaries
- Claim Validation boundaries
- Represented Need application
- NOT ESTABLISHED
- Recommendation scope
- entity resolution
- reporting-integrity interpretation

The current release includes:

```text
validation/independent-classification-protocol.md
```

along with the Gold Test infrastructure.

---

# 3. Why Independent Classification Matters

The author of a methodology already knows what the rules are intended to mean.

That creates a natural implementation advantage.

An independent reviewer does not have access to that internal intent.

The stronger question is therefore:

```text
Can the published specification stand on its own?
```

If independent reviewers repeatedly need author clarification, the written rule may be underspecified.

If independent reviewers consistently disagree on the same boundary, that disagreement may reveal a defect.

Independent classification is therefore a test of specification clarity and reproducibility.

---

# 4. Classification Validation Materials

The current candidate package includes:

```text
USO Evidence Protocol v0.9.5
```

```text
USO Reporting Integrity Core v0.2
```

```text
50-case Gold Test Set v0.1
```

```text
participant response template
```

```text
Gold Response Schema
```

```text
candidate answer key
```

```text
Gold scoring tool
```

```text
Independent Classification Protocol
```

The participant-facing materials should remain separate from the candidate answer key until participant responses are complete.

---

# 5. Blind Classification

Independent reviewers should classify the Gold Test cases without seeing the candidate answer key.

The intended sequence is:

```text
Reviewer receives specification
        ↓
Reviewer receives Reporting Integrity Core
        ↓
Reviewer receives participant-facing Gold Test
        ↓
Reviewer classifies independently
        ↓
Reviewer response is locked
        ↓
Only then is the candidate answer key introduced
```

This protects the exercise from answer-key contamination.

---

# 6. Author Coaching Should Be Restricted

The purpose of independent classification is to test the published protocol.

Therefore, before responses are locked, the protocol author should not explain individual cases in ways that reveal the intended answer.

Examples to avoid:

```text
"This one should be Recommendation."
```

```text
"The rule was intended to mean..."
```

```text
"You should treat this as NOT ESTABLISHED."
```

```text
"Most people interpret this as Inclusion."
```

If reviewers cannot classify a case from the published materials, that itself may be validation evidence.

---

# 7. Multiple Reviewers Are Necessary

A single reviewer can provide useful feedback.

A single reviewer cannot establish inter-rater reproducibility.

A practical minimum is:

```text
3 independent reviewers
```

A stronger study may use:

```text
5 independent reviewers
```

The purpose of multiple reviewers is to distinguish:

```text
one person's interpretation
```

from:

```text
a repeatable interpretation pattern
```

---

# 8. Reviewer Independence

Reviewers should not collaborate during the initial classification phase.

Avoid:

```text
shared scoring sessions
```

```text
group consensus before individual answers are locked
```

```text
reviewers reading each other's classifications
```

```text
author-led classification workshops
```

before independent responses are complete.

Consensus review may occur afterward.

The first-pass responses should remain independent.

---

# 9. Classification Agreement Should Not Be Reduced to One Number

An overall agreement score can be useful.

It can also conceal where the protocol is weak.

Example:

```text
Overall raw agreement:
93%
```

may look strong.

But suppose:

```text
MENTIONED:
99%

CITED:
98%

INCLUDED:
95%

RECOMMENDED:
69%
```

The Recommendation boundary may still require substantial work.

Validation should therefore report agreement by meaningful boundary.

---

# 10. Useful Classification Breakdowns

Independent classification results may be analyzed by areas such as:

```text
MENTIONED

CITED

INCLUDED

RECOMMENDED

ADVERSELY_TREATED

NOT ESTABLISHED

Represented Need

Entity Ambiguity

Claim Validation

Reporting Integrity
```

This helps identify whether disagreement is:

```text
random
```

or:

```text
systematic
```

Systematic disagreement is especially important.

---

# 11. Raw Agreement Should Remain Visible

Where statistical agreement measures are used, raw agreement should remain visible.

Possible additional measures may include:

```text
chance-corrected agreement statistics
```

where appropriate.

However, a more sophisticated statistic should not erase:

```text
number of cases

number of reviewers

number of agreements

number of disagreements

which cases produced disagreement

which boundaries produced disagreement
```

The validation evidence should remain inspectable.

---

# 12. Candidate Answer Key Is Subject to Review

The candidate answer key is not beyond correction.

If multiple independent reviewers identify a convincing problem with a candidate classification, the key should be reviewed.

Possible outcomes include:

```text
participant error
```

```text
candidate key error
```

```text
specification ambiguity
```

```text
insufficient case evidence
```

```text
multiple defensible interpretations
```

The validation process should investigate rather than automatically defer to the candidate key.

---

# 13. Systematic Disagreement Can Reveal a Specification Defect

Suppose multiple reviewers repeatedly disagree on:

```text
INCLUDED vs RECOMMENDED
```

That may indicate that the specification does not define the preference threshold clearly enough.

Likewise, repeated disagreement around:

```text
NOT ESTABLISHED
```

may indicate that the evidentiary threshold is unclear.

The important result is not merely:

```text
reviewers disagreed
```

but:

```text
why they disagreed
```

and:

```text
whether the protocol permits more than one defensible interpretation
```

---

# 14. Independent Implementation

Independent Implementation asks:

```text
Can another developer or technical team
implement the public specification and schemas
without relying on the author's private implementation logic?
```

The current release includes:

```text
validation/independent-implementation-protocol.md
```

This validation dimension tests software reproducibility rather than human classification alone.

---

# 15. Why Independent Implementation Matters

A specification can appear implementable because the original author also wrote the reference software.

That does not establish that another implementer would interpret the same requirements the same way.

Independent implementation tests whether the public materials are sufficient to reproduce behaviors such as:

- schema use
- Test Manifest handling
- Test Registry handling
- execution reconciliation
- report reconciliation
- Determination Coverage
- exclusion handling
- Observation State encoding
- Claim Validation encoding
- validator logic
- error handling
- warning behavior

---

# 16. Reference Implementation Is Not Independent Validation

The current package includes:

```text
USO Reference Validator v0.1
```

The Reference Validator demonstrates one implementation of the candidate protocol.

Because it was produced as part of the same development effort, it should not be described as:

```text
independent implementation validation
```

It is the reference implementation.

Independent implementation requires another party to implement the published protocol independently.

---

# 17. Independent Implementers Should Work From Public Materials

An independent implementer should primarily receive:

```text
SPECIFICATION.md
```

```text
REPORTING-INTEGRITY-CORE.md
```

```text
machine-readable schemas
```

```text
public examples
```

```text
public conformance materials
```

The objective is to determine whether the published artifacts are sufficient.

The independent implementation should not depend on unpublished author logic.

---

# 18. Private Coaching Weakens Implementation Independence

Avoid giving an independent implementer undocumented rules such as:

```text
"The validator really means..."
```

```text
"We intended this field to work differently."
```

```text
"Ignore the schema here and copy the reference validator."
```

If private explanation is necessary to make the implementation work, that may indicate a public specification or schema defect.

Any material clarification should ultimately be reflected in the public record.

---

# 19. Independent Implementation Comparison

An independent implementation should be tested against known cases.

Useful comparison areas include:

```text
valid package handling
```

```text
invalid package rejection
```

```text
missing Execution detection
```

```text
undeclared Prompt detection
```

```text
undeclared system detection
```

```text
Report/Evidence reconciliation
```

```text
Determination Coverage calculations
```

```text
exclusion handling
```

```text
warning conditions
```

```text
schema behavior
```

Differences should be investigated.

---

# 20. Implementation Disagreement Is Validation Evidence

Suppose the Reference Validator returns:

```text
FAIL
```

for a package while the independent implementation returns:

```text
PASS
```

The correct question is not automatically:

```text
Why is the independent implementation wrong?
```

The difference may reveal:

- ambiguity in the specification
- schema inconsistency
- reference validator defect
- independent implementation defect
- unclear error semantics
- missing normative requirement

The disagreement must be resolved against the public protocol.

---

# 21. Independent Materiality Review

Independent Materiality Review asks:

```text
Can a report satisfy the formal structure
while still materially misleading a reasonable reader?
```

The current package includes:

```text
validation/independent-materiality-review-protocol.md
```

This validation dimension exists because not every reporting-integrity problem can be detected mechanically.

---

# 22. Why Materiality Review Matters

A report may contain every required field and still mislead through:

- framing
- emphasis
- visual hierarchy
- headline language
- omitted context
- qualifier placement
- derivative compression
- misleading metric labels
- causal implication

Example:

```text
Headline:

72% AI Visibility
```

with:

```text
small footer:

18 entity-informed Prompts
one tested system
54% Determination Coverage
```

The underlying fields may exist.

The presentation may still overstate the evidence.

---

# 23. Equal Prominence Requires Human Judgment

The protocol includes the concept of:

```text
Equal Prominence
```

Material qualifiers should be encountered as part of the same act of reading as the metric they qualify.

A validator cannot fully determine:

```text
font size
```

```text
visual dominance
```

```text
reader attention
```

```text
presentation hierarchy
```

```text
whether a qualifier is effectively hidden
```

Independent materiality review tests this boundary.

---

# 24. Materiality Review Should Examine the Whole Artifact

Reviewers should inspect:

- title
- subtitle
- executive summary
- metric labels
- charts
- chart titles
- captions
- callouts
- footnotes
- methodology notes
- conclusions
- visual hierarchy
- derivative assets

The question is:

```text
What would a reasonable reader believe
after encountering this artifact?
```

not merely:

```text
Are all required fields technically present?
```

---

# 25. Artifact-Wide Causality Review

Materiality review should examine causal implication throughout the artifact.

Example:

```text
Body:
Recommendation observations increased
after implementation.
```

but:

```text
Title:
How Our Optimization Increased AI Recommendations
```

The overall artifact still communicates causality.

The validation question is whether the reporting as a whole implies a causal conclusion that the measurement cannot support.

---

# 26. Derivative Artifact Review

Materiality review should also examine derivative artifacts.

Examples include:

- social posts
- executive slides
- sales decks
- dashboard cards
- case studies
- proposal graphics
- marketing pages
- public claims

A source report can be properly qualified while a derivative strips away the evidence boundary.

Example:

```text
Source report:

Recommendation observed in 18 of 30
determinate Executions on three tested systems.

Determination Coverage:
75%.
```

Derivative:

```text
60% AI Recommendation Rate
```

The derivative may materially broaden the claim.

---

# 27. Adversarial Review

Adversarial Review asks:

```text
Can someone intentionally exploit the protocol
to construct a materially misleading result
while still claiming technical conformance?
```

This is one of the most important stress tests of the candidate specification.

A methodology should not be evaluated only under cooperative use.

It should also be tested against strategic misuse.

---

# 28. Why Adversarial Review Matters

A rule can appear strong until someone deliberately tries to route around it.

Examples of potential adversarial strategies include:

- favorable Prompt construction
- outcome-informed system selection
- outcome-informed comparator selection
- denominator manipulation
- NOT ESTABLISHED manipulation
- exclusion manipulation
- Prompt-level aggregation manipulation
- weighted composite manipulation
- qualifier stripping
- causal framing
- selective Test publication
- misleading derivative artifacts
- misleading metric labels

The objective of adversarial review is to determine whether the specification prevents these constructions or leaves exploitable gaps.

---

# 29. An Adversarial Finding Is Not Automatically Bad News

Finding an exploit during candidate validation can strengthen the protocol.

A successful adversarial construction may reveal:

```text
a missing rule
```

```text
an ambiguous rule
```

```text
a reporting loophole
```

```text
a conformance weakness
```

```text
a machine-validation limitation
```

The appropriate response is to document the exploit and determine the smallest correction necessary.

---

# 30. Adversarial Exploit Issue Template

The repository includes an:

```text
Adversarial exploit
```

issue template.

A useful exploit report should identify:

```text
Goal of the exploit
```

```text
Construction steps
```

```text
Clauses relied upon
```

```text
Why the construction appears technically conformant
```

```text
Why the result is materially misleading
```

```text
Minimal correction, if known
```

This creates a structured public record of candidate weaknesses.

---

# 31. Validation Should Attempt to Falsify, Not Merely Confirm

A useful validation program should not be designed only to produce positive results.

Questions should include:

```text
Where does the protocol break?
```

```text
Which classifications are unstable?
```

```text
Which requirements cannot be implemented consistently?
```

```text
Which reports remain misleading despite formal compliance?
```

```text
Which assumptions are not adequately bounded?
```

```text
Which controls can be gamed?
```

A validation process that only seeks confirmation is weaker than one that actively searches for failure.

---

# 32. Failure Conditions Should Be Visible

A candidate methodology should be allowed to fail validation.

Possible failure conditions include:

```text
low classification agreement on material boundaries
```

```text
persistent independent implementation incompatibility
```

```text
unresolved specification contradictions
```

```text
repeatable adversarial exploits
```

```text
materially misleading technically conformant reports
```

```text
critical schema/validator inconsistencies
```

```text
unresolvable conformance ambiguity
```

These findings should not be hidden by redefining the validation goal after the results are known.

---

# 33. Do Not Move the Goalposts

Suppose a validation plan declares that independent classification will examine:

```text
RECOMMENDED
```

and the result shows substantial disagreement.

A weak response would be:

```text
Recommendation agreement was not actually important.
```

if that importance was only downgraded after the result appeared.

Likewise, if independent implementation reveals conflicting behavior, the criterion should not silently change from:

```text
compatible implementation
```

to:

```text
roughly similar implementation
```

because the original standard was not met.

Validation criteria should remain stable.

---

# 34. Do Not Remove Difficult Cases After Seeing Results

Suppose the Gold Test contains difficult Recommendation cases.

Reviewers disagree on them.

Removing those cases after scoring could artificially improve agreement.

If a case is genuinely defective, that may justify exclusion from a future version.

But the original validation report should preserve:

```text
the original case
```

```text
the disagreement
```

```text
the reason for correction or removal
```

```text
the effect on reported results
```

The validation record should not be rewritten as though the failure never occurred.

---

# 35. Preserve Validation Versioning

Validation materials should remain tied to specific versions.

Examples:

```text
USO Evidence Protocol:
0.9.5
```

```text
Gold Test Set:
0.1
```

```text
Gold Response Schema:
0.1
```

```text
Reference Validator:
0.1
```

If a validation artifact changes materially, the version should change.

This allows later reviewers to determine exactly what was tested.

---

# 36. Preserve Raw Validation Evidence

Validation should preserve more than summary scores.

Useful raw evidence includes:

- participant response files
- implementation outputs
- validator outputs
- disagreement records
- issue-tracker findings
- materiality reviews
- adversarial constructions
- correction records
- version metadata

This permits future re-analysis.

A final score without underlying evidence is weaker.

---

# 37. Validation Reports Should Preserve Negative Findings

Suppose the validation program finds:

```text
high Mention agreement
```

but:

```text
weak Recommendation agreement
```

and:

```text
two successful adversarial exploits
```

A public validation summary should not report only:

```text
High overall reviewer agreement
```

The negative findings are part of the evidence.

USO's own validation should follow the same reporting principles it requires from others.

---

# 38. Validation of USO Must Follow USO's Evidence Discipline

The protocol should not exempt itself from its governing principle.

Therefore, USO validation should avoid:

- favorable case selection
- hidden exclusions
- denominator changes
- agreement collapsing
- answer-key circularity
- selective reviewer reporting
- suppression of negative findings
- unsupported claims of scientific validity
- unsupported claims of industry acceptance

The validation process itself should be auditable.

---

# 39. Independent Classification Does Not Prove Independent Implementation

Strong reviewer agreement would support a conclusion such as:

```text
Independent reviewers applied the tested
classification rules with substantial consistency
under the study design.
```

It would not establish:

```text
Independent software implementations are compatible.
```

That requires a separate implementation study.

---

# 40. Independent Implementation Does Not Prove Reporting Integrity

Two implementations may behave identically.

Both could still support a misleading report if the reporting rules contain a loophole.

Therefore:

```text
implementation compatibility
```

does not replace:

```text
materiality review
```

or:

```text
adversarial review
```

---

# 41. Materiality Review Does Not Prove Classification Reliability

Reviewers may agree that a report is misleading while disagreeing on the underlying Observation State classifications.

Therefore:

```text
materiality robustness
```

does not replace:

```text
classification reproducibility
```

Each validation stage addresses a different failure mode.

---

# 42. Adversarial Review Does Not Prove General Adoption

A protocol may survive aggressive adversarial testing.

That still does not establish:

```text
industry adoption
```

```text
market acceptance
```

```text
scientific consensus
```

```text
standard-setting authority
```

Those are separate claims requiring separate evidence.

---

# 43. Validation Is Bounded by the Study Design

Every validation result should identify what was actually tested.

For example:

```text
5 reviewers
```

```text
50 Gold Test cases
```

```text
USO v0.9.5
```

```text
Gold Test v0.1
```

```text
specific review period
```

A result from that study should not automatically become:

```text
USO is universally reproducible.
```

The validation conclusion must remain bounded to the study.

---

# 44. What Independent Classification Could Establish

If results support it, a classification study may establish something like:

```text
Independent reviewers demonstrated high raw agreement
on most tested Observation State and reporting-integrity
cases under USO v0.9.5.
```

It may also establish:

```text
The INCLUDED vs RECOMMENDED boundary
produced materially lower agreement
and requires clarification.
```

Both are valid validation outcomes.

---

# 45. What Independent Implementation Could Establish

If successful, an implementation study may support a statement such as:

```text
An independent implementation reproduced
the required schema and reconciliation behavior
for the tested conformance cases.
```

It would not automatically establish:

```text
all possible USO implementations will behave identically.
```

The conclusion should remain tied to the tested implementation and cases.

---

# 46. What Materiality Review Could Establish

A successful materiality review might support:

```text
Independent reviewers did not identify
a materially misleading technically conformant
construction within the reviewed artifact set.
```

That is different from:

```text
No misleading USO report can ever be created.
```

Absence of a discovered exploit is not proof that none exists.

---

# 47. What Adversarial Review Could Establish

An adversarial review may produce either:

```text
no material exploit identified under the tested constructions
```

or:

```text
a reproducible exploit was identified
```

If an exploit is identified, the finding should be preserved and corrected rather than hidden.

A repaired vulnerability may itself become evidence of candidate maturation.

---

# 48. Promotion to v1.0 Is a Separate Decision

Completing validation activities does not mechanically force promotion to:

```text
v1.0
```

Promotion should depend on the quality of the evidence produced.

Relevant questions include:

```text
Are classification boundaries sufficiently reproducible?
```

```text
Can an independent implementation operate compatibly?
```

```text
Have material specification defects been resolved?
```

```text
Have significant adversarial exploits been addressed?
```

```text
Can materially misleading compliant constructions still be produced?
```

```text
Are remaining ambiguities acceptable for v1.0?
```

The promotion decision should follow the evidence.

---

# 49. v1.0 Should Not Be a Calendar Milestone

A version should not become:

```text
1.0
```

merely because:

```text
enough time has passed
```

or:

```text
the project needs a launch
```

or:

```text
the candidate already looks complete
```

v1.0 should represent a substantive promotion decision supported by validation evidence.

---

# 50. Normative Freeze During Candidate Validation

USO v0.9.5 is a Final Candidate Specification.

The candidate is intended to remain stable enough for meaningful independent testing.

Normative changes should therefore be limited to categories permitted by the release governance, such as demonstrated:

```text
specification defects
```

```text
internal contradictions
```

```text
schema or implementation defects
```

```text
empirical validation requirements
```

The protocol should not be continuously rewritten during validation merely to improve observed outcomes.

---

# 51. Why the Freeze Matters

If the rules change every time an evaluator disagrees, independent validation becomes impossible to interpret.

Example:

```text
Reviewer applies Rule A
        ↓
Reviewer disagrees
        ↓
Rule A changes immediately
        ↓
Next reviewer applies Rule B
```

Now the reviewers are not evaluating the same protocol.

A candidate freeze preserves comparability.

Necessary corrections can still be made, but they should be documented and versioned.

---

# 52. Validation Status Should Remain Public

The repository includes:

```text
validation/VALIDATION-STATUS.md
```

This artifact should communicate which validation stages are:

```text
complete
```

```text
in progress
```

```text
pending
```

```text
failed
```

```text
requiring remediation
```

The status record should not imply completion before the evidence exists.

---

# 53. Current Candidate Validation Status

For the v0.9.5 candidate, the infrastructure has been created for:

```text
Independent Classification
```

```text
Independent Implementation
```

```text
Independent Materiality Review
```

```text
Adversarial Review
```

The existence of these protocols and materials is not the same as completion of the independent studies.

Independent validation results remain a separate milestone.

## E108 External Instrument Benchmark

An external instrument benchmark has now been completed against the frozen USO Gold Test Set v0.1.

The tested instrument supported `MENTIONED` and `CITED`. It agreed with the candidate answer key on 78 of 79 determinable state-classification comparisons.

The benchmark also documented one entity-identity disagreement and quantified 115 concretely adjudicated slots outside the instrument’s supported measurement scope.

E108 is evidence of external application of part of the Gold Test Set. It is not:

- a completed independent human classification study;
- a full independent implementation of USO;
- completion of the independent-validation program;
- validation of the protocol as a whole.

See [[E108 Independent Instrument Benchmark]] for the design, results, and limitations.

---

# 54. Validation Should Produce Publicly Inspectable Evidence

Where practical, completed validation should produce public records such as:

- study description
- protocol version
- reviewer count
- reviewer independence conditions
- case count
- raw agreement
- boundary-level agreement
- disagreement analysis
- answer-key changes
- implementation findings
- materiality findings
- adversarial findings
- specification defects
- remediation status
- limitations

This allows others to inspect what the validation actually established.

---

# 55. Validation Should Not Depend on Reputation

The strength of the validation should come from:

```text
study design
```

```text
independence
```

```text
traceability
```

```text
raw evidence
```

```text
replicability
```

not from:

```text
the reputation of the author
```

```text
the reputation of an evaluator
```

```text
the size of a company
```

```text
the number of social followers
```

Authority can be relevant context.

It is not a substitute for evidence.

---

# 56. Reviewer Expertise Matters, But Does Not Replace Procedure

Reviewer background can affect interpretation.

Relevant expertise may include:

- information retrieval
- search systems
- AI evaluation
- SEO
- statistics
- research methodology
- software engineering
- data governance
- UX
- reporting integrity

Reviewer context should be documented where useful.

But expert status does not eliminate the need for:

```text
blind procedure
```

```text
locked responses
```

```text
visible disagreement
```

```text
version control
```

```text
traceable evidence
```

---

# 57. Validation Should Include Difficult Reviewers

A strong validation program benefits from reviewers willing to challenge the protocol.

The objective is not to recruit people who already agree with the methodology.

Useful reviewers may include people who:

```text
question classification boundaries
```

```text
challenge assumptions
```

```text
attempt edge cases
```

```text
test conformance claims
```

```text
look for reporting loopholes
```

```text
implement the rules differently
```

A methodology becomes more credible when it survives serious scrutiny.

---

# 58. Independent Validation Is Not Endorsement

A reviewer can participate in validation without endorsing USO.

Participation means:

```text
the reviewer evaluated the protocol
```

It does not automatically mean:

```text
the reviewer approves the methodology
```

```text
the reviewer's employer endorses USO
```

```text
the reviewer certifies USO
```

Those claims should not be implied without explicit evidence.

---

# 59. Do Not Convert Review Participation Into Authority Claims

Avoid statements such as:

```text
Validated by leading industry experts
```

unless the evidence supports the specific meaning of:

```text
validated
```

and:

```text
leading industry experts
```

A more defensible statement may be:

```text
Five independent reviewers completed
the v0.1 Gold Test classification study.
```

That statement describes what occurred.

---

# 60. Do Not Use "Scientifically Validated" Prematurely

The phrase:

```text
scientifically validated
```

is much broader than:

```text
independent reviewers demonstrated
high agreement on a 50-case classification set
```

Scientific validation can implicate:

- research design
- external validity
- measurement validity
- repeatability
- statistical analysis
- peer scrutiny
- broader evidence than one candidate study

USO should not use the stronger phrase unless the evidence truly supports it.

---

# 61. Do Not Use "Industry Standard" Prematurely

A public specification is not automatically an industry standard.

An industry standard may require evidence of:

- broad adoption
- recognized standards processes
- multi-stakeholder participation
- formal standardization
- widespread implementation

The existence of:

```text
schemas
```

```text
validators
```

```text
tests
```

```text
a DOI
```

or:

```text
a public repository
```

does not by itself establish industry-standard status.

---

# 62. Do Not Use "Certified"

The current candidate specification does not establish an external certification program.

Therefore:

```text
USO Certified
```

should not be used.

Conformance terminology should remain within the categories defined by the candidate specification.

---

# 63. Conformance and Validation Are Different

A Test may be:

```text
FULL CONFORMANCE
```

with the candidate protocol.

That means the Test satisfies the applicable candidate requirements.

It does not mean:

```text
USO itself has completed independent validation.
```

Likewise, the protocol may later receive strong independent validation evidence while a particular Test remains nonconformant.

These are different levels:

```text
Protocol validation
```

and:

```text
Test conformance
```

They should not be conflated.

---

# 64. Validation and Adoption Are Different

Independent validation tests whether the protocol behaves as claimed under the validation design.

Adoption asks whether other practitioners or systems actually use it.

A methodology can be:

```text
well validated but little adopted
```

or:

```text
widely adopted but poorly validated
```

These are separate evidence questions.

---

# 65. Validation and Business Effectiveness Are Different

USO validation does not establish that using USO will:

- increase rankings
- increase AI mentions
- increase traffic
- increase conversions
- increase revenue
- improve brand awareness

USO is an evidence and reporting protocol.

Its validation concerns whether the protocol itself supports disciplined measurement and interpretation.

Business outcomes require separate evidence.

---

# 66. Validation and Causal Proof Are Different

Even a thoroughly validated measurement protocol does not automatically prove causal claims in individual studies.

For example:

```text
USO protocol validated
```

does not mean:

```text
Website change X caused Recommendation increase Y.
```

The individual causal claim still requires a research design capable of supporting causality.

Methodological validation and study-level causal inference are separate.

---

# 67. Validation Findings Should Be Classified

A useful validation program may classify findings into categories such as:

```text
No Issue
```

```text
Documentation Clarification
```

```text
Implementation Ambiguity
```

```text
Classification Ambiguity
```

```text
Specification Defect
```

```text
Adversarial Exploit
```

```text
Material Reporting Risk
```

```text
Candidate Answer-Key Error
```

The specific taxonomy should follow the released validation procedures where defined.

The purpose is to distinguish minor documentation issues from material protocol defects.

---

# 68. Specification Defects Should Be Publicly Traceable

When a genuine specification defect is found, a public issue should identify:

```text
version
```

```text
affected clauses
```

```text
defect
```

```text
reproduction or example
```

```text
why it is material
```

```text
proposed minimal correction
```

The repository includes a:

```text
Specification defect
```

issue template for this purpose.

---

# 69. Implementation Ambiguities Should Be Publicly Traceable

Use the:

```text
Implementation ambiguity
```

issue template when the problem concerns unclear software behavior.

Examples:

```text
schema allows two incompatible structures
```

```text
validator behavior conflicts with specification wording
```

```text
required error behavior is undefined
```

```text
two implementations interpret the same requirement differently
```

These issues should not be silently patched only in one implementation.

---

# 70. Classification Disagreements Should Be Preserved

Use the:

```text
Classification disagreement
```

issue template when a real or Gold Test classification remains materially disputed.

The disagreement record should identify:

```text
evidence
```

```text
classification A
```

```text
classification B
```

```text
relevant clause
```

```text
reason for disagreement
```

Persistent disagreement is valuable validation evidence.

---

# 71. Adversarial Exploits Should Be Reproducible

A useful adversarial finding should demonstrate a repeatable construction.

The finding should show:

```text
what the analyst does
```

```text
which rules permit it
```

```text
what misleading output results
```

```text
why the artifact still appears technically conformant
```

```text
what minimal protocol change may prevent it
```

Vague criticism is less useful than a reproducible exploit.

---

# 72. Remediation Should Be Minimal

When a defect is found, the preferred response is the smallest change that resolves the demonstrated problem without unnecessarily rewriting the protocol.

This reduces:

- scope creep
- accidental contradictions
- new implementation drift
- validation instability

A candidate undergoing independent review should not be continually expanded merely because new ideas arise.

Defect correction and feature expansion are different activities.

---

# 73. Revalidation May Be Required After Material Corrections

A material change to:

```text
Observation State definitions
```

```text
Recommendation rules
```

```text
Claim Validation
```

```text
Determination Coverage
```

```text
aggregation
```

```text
conformance
```

or another tested boundary may invalidate prior validation results for that area.

Where material, corrected versions should be re-tested.

The validation record should identify which results apply to which protocol version.

---

# 74. Example Independent Classification Result

A defensible report might state:

```text
Five independent reviewers classified the
50-case USO Gold Test Set v0.1 using
USO Evidence Protocol v0.9.5.

Raw agreement was reported overall and by
classification boundary.

Agreement was high for MENTIONED and CITED.

The INCLUDED vs RECOMMENDED boundary produced
lower agreement and three cases required
formal disagreement review.

One candidate answer-key classification
was corrected.

No conclusion beyond the tested classification
study is implied.
```

This is evidence-bounded.

---

# 75. Example Independent Implementation Result

A defensible implementation finding might state:

```text
An independent developer implemented the
v0.9.5 public schemas and required reconciliation logic.

The implementation reproduced expected behavior
for the released conformance cases except for two
warning conditions that exposed implementation ambiguity.

Those ambiguities were referred for public review.
```

This reports what occurred.

It does not claim universal software compatibility.

---

# 76. Example Materiality Review Result

A defensible statement might read:

```text
Independent reviewers evaluated a set of
USO-governed reports and derivative artifacts
for interpretation-critical qualifier loss,
causal implication, comparison overreach,
and Equal Prominence.

Two derivative-artifact constructions were found
to materially broaden the underlying evidence.

The findings were submitted for protocol review.
```

This is more informative than:

```text
USO passed materiality validation.
```

---

# 77. Example Adversarial Result

A defensible adversarial finding might read:

```text
An adversarial reviewer constructed a comparison
that preserved the literal reported counts but
selected the Comparison Set after observing outcomes.

The resulting artifact implied competitive leadership
while relying on outcome-informed comparator selection.

The exploit was reproducible and referred as a
candidate specification defect.
```

That is a meaningful validation result.

---

# 78. Example Overstated Validation Claim

Avoid:

```text
USO has now been independently proven,
scientifically validated, and confirmed
as the industry standard for AI search measurement.
```

A completed classification study, implementation study, or materiality review would not automatically establish all of those claims.

Validation should be described according to what was actually performed.

---

# 79. Validation Publication Should Include Limitations

A validation report should identify limitations such as:

```text
reviewer count
```

```text
reviewer background
```

```text
case count
```

```text
candidate Test Set construction
```

```text
version tested
```

```text
limited implementation count
```

```text
materiality-review artifact count
```

```text
adversarial review scope
```

```text
unresolved disagreements
```

This does not weaken the validation.

It defines its scope.

---

# 80. Recommended Validation Sequence

A practical validation sequence for the current candidate is:

```text
1. Freeze v0.9.5 candidate artifacts

2. Run independent human classification

3. Preserve and publish raw disagreement analysis

4. Resolve candidate answer-key defects where supported

5. Identify specification ambiguities

6. Run independent software implementation

7. Compare implementation behavior

8. Resolve implementation ambiguities

9. Conduct independent materiality review

10. Conduct adversarial review

11. Record all material findings

12. Apply minimal corrections where justified

13. Revalidate materially changed areas

14. Publish validation status

15. Evaluate v1.0 promotion criteria
```

The sequence may overlap where appropriate, but the evidentiary distinctions should remain intact.

---

# 81. Promotion Questions for v1.0

Before considering v1.0, ask:

```text
Can independent reviewers classify material boundaries consistently?
```

```text
Are repeated disagreement clusters understood?
```

```text
Can another implementation reproduce required behavior?
```

```text
Are schema and validator relationships stable?
```

```text
Can a technically conformant report still materially mislead?
```

```text
Have discovered adversarial exploits been resolved?
```

```text
Are comparison-selection controls sufficient?
```

```text
Are Determination Coverage rules operationally clear?
```

```text
Are derivative-artifact controls enforceable?
```

```text
Are remaining ambiguities documented and acceptable?
```

If these questions reveal unresolved material defects, promotion should wait.

---

# 82. What Would Support v1.0 Consideration

Evidence supporting v1.0 consideration could include:

```text
strong independent classification consistency
```

```text
stable Recommendation and Inclusion boundaries
```

```text
independent implementation compatibility
```

```text
no unresolved critical schema contradictions
```

```text
resolved material adversarial exploits
```

```text
successful materiality review
```

```text
documented handling of remaining limitations
```

```text
publicly traceable validation evidence
```

This would support consideration.

It would not mechanically require promotion.

---

# 83. What Could Block v1.0

Potential blockers include:

```text
systematic classification disagreement
```

```text
unresolved implementation incompatibility
```

```text
critical specification contradiction
```

```text
repeatable misleading conformant construction
```

```text
material denominator exploit
```

```text
unresolved comparison-selection exploit
```

```text
unresolved derivative-artifact exploit
```

```text
unclear conformance boundary
```

A version number should not override those findings.

---

# 84. Current Validation Boundary

At the current v0.9.5 candidate stage, the following have been created:

```text
candidate specification

Reporting Integrity Core

schemas

Reference Validator

conformance suite

Gold Test Set

candidate answer key

participant response structure

classification protocol

implementation protocol

materiality/adversarial review protocol
```

The independent validation procedures remain separate from creation of those artifacts.

Therefore, the candidate should not yet be described as:

```text
independently validated
```

unless and until those studies are actually completed and reported.

---

# 85. The Validation Principle

Independent validation should make the protocol harder to overclaim, including overclaiming the success of the protocol itself.

The proper sequence is:

```text
Candidate Protocol
      ↓
Independent Testing
      ↓
Observed Results
      ↓
Disagreement and Failure Analysis
      ↓
Defect Correction
      ↓
Revalidation
      ↓
Bounded Validation Claim
```

Not:

```text
Candidate Protocol
      ↓
Validation Materials Exist
      ↓
Therefore Validated
```

The existence of a test is not the same as passing it.

The existence of a validator is not the same as independent reproduction.

The existence of reviewers is not the same as consensus.

The existence of a public repository is not the same as industry adoption.

The existence of a DOI is not the same as scientific proof.

Each conclusion must remain within the evidence that actually supports it.

> **No conclusion may outrun its evidence.**

---

# Normative Source

This page is explanatory and non-normative.

The canonical normative source is the tagged specification:

https://github.com/miggymacster/uso-evidence-protocol

Current candidate release:

https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5

Relevant validation materials include:

```text
/validation/independent-classification-protocol.md

/validation/independent-implementation-protocol.md

/validation/independent-materiality-review-protocol.md

/validation/VALIDATION-STATUS.md

/gold/uso-gold-test-set-v0.1.json

/gold/uso-gold-answer-key-v0.1.json

/gold/uso-participant-response.template.json

/schema/uso-gold-response.schema.json

/tools/score_gold_results.py
```

For formal validation procedures, promotion requirements, classification rules, conformance interpretation, and normative language, use the tagged specification and released validation artifacts.

If this wiki conflicts with the tagged release, **the tagged release controls**.