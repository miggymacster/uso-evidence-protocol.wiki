# Gold Test Set

The **USO Gold Test Set v0.1** is the candidate reference dataset used to test whether independent evaluators can apply the classification and reporting rules of the **USO Evidence Protocol v0.9.5** consistently.

It is part of the validation infrastructure for the candidate specification.

It is not itself proof that the protocol is correct.

> **Governing principle: No conclusion may outrun its evidence.**

This page is explanatory and non-normative.

If this page conflicts with the tagged specification or released Gold Test artifacts, the released artifacts control.

---

## Overview

The current Gold Test Set contains:

```text
50 total cases
```

divided into:

```text
40 execution-classification cases

10 reporting-integrity cases
```

The Test Set is designed to examine difficult boundaries in the protocol rather than merely testing obvious examples.

The purpose is to determine whether another evaluator, working from the public specification, can independently reach classifications that are sufficiently consistent to support reproducible use.

---

# 1. What the Gold Test Set Is Testing

The Gold Test Set is not primarily testing whether someone understands terminology.

It is testing whether the published rules can be applied to concrete evidence.

Questions include:

```text
Can independent reviewers distinguish Mention from Inclusion?
```

```text
Can they distinguish Inclusion from Recommendation?
```

```text
Can they identify conditional Recommendation?
```

```text
Can they classify Adverse Treatment?
```

```text
Can they preserve NOT ESTABLISHED when evidence is insufficient?
```

```text
Can they apply the Represented Need consistently?
```

```text
Can they identify entity ambiguity?
```

```text
Can they separate visible Citation from Retrieval?
```

```text
Can they evaluate Decision-Material Claims?
```

```text
Can they identify materially misleading reporting?
```

These are the boundaries where a written methodology either becomes reproducible or begins to break down.

---

# 2. Why a Gold Test Set Is Necessary

A specification can appear clear to its author while remaining ambiguous to other people.

The author already knows what each rule was intended to mean.

Independent evaluators do not.

The Gold Test Set therefore asks a more demanding question:

```text
Can someone who did not design the protocol
apply the published rules to unfamiliar cases?
```

If independent reviewers repeatedly disagree on the same boundary, that disagreement may reveal a defect in:

- the specification
- the classification rule
- the example
- the candidate answer key
- the terminology
- the implementation guidance

The disagreement itself is evidence.

---

# 3. The Gold Test Set Is Candidate Validation Material

The current Gold Test Set belongs to the:

```text
v0.9.5 Final Candidate
```

validation program.

It should not be described as:

```text
scientifically validated benchmark
```

```text
industry standard benchmark
```

```text
universally accepted ground truth
```

```text
proven classification standard
```

Its purpose is to help determine whether the candidate protocol is ready for stronger claims and eventual v1.0 consideration.

---

# 4. Gold Test Set Files

The released candidate package includes Gold Test artifacts in the:

```text
/gold
```

directory.

Principal files include:

```text
uso-gold-test-set-v0.1.json
```

```text
uso-gold-answer-key-v0.1.json
```

```text
uso-participant-response.template.json
```

```text
README.md
```

The package also includes the machine-readable participant-response schema:

```text
schema/uso-gold-response.schema.json
```

and a scoring utility:

```text
tools/score_gold_results.py
```

These artifacts support a repeatable independent-classification workflow.

---

# 5. Participant Test Set and Candidate Answer Key Are Separate

The participant-facing Gold Test Set is separate from the candidate answer key.

This separation is intentional.

Independent evaluators should classify the cases without seeing the candidate answers first.

The workflow should be:

```text
Participant receives Test Set
        ↓
Participant applies specification
        ↓
Participant records classifications
        ↓
Response is locked
        ↓
Only then is comparison made
against the candidate answer key
```

Do not provide the answer key before classification is complete.

Doing so would undermine the independence of the exercise.

---

# 6. The Candidate Answer Key Is Not Absolute Truth

The file:

```text
uso-gold-answer-key-v0.1.json
```

contains the candidate reference classifications.

It should be treated as:

```text
the protocol author's proposed application
of the current specification
```

not:

```text
an unquestionable ground truth
```

An independent reviewer can disagree with the candidate key.

That disagreement must be examined.

Possible explanations include:

```text
Participant classification error
```

```text
Candidate key error
```

```text
Specification ambiguity
```

```text
Insufficient evidence in the case
```

```text
More than one defensible interpretation
```

```text
Unclear classification boundary
```

The validation process should determine which explanation is best supported.

---

# 7. Execution-Classification Cases

The first major group consists of:

```text
40 execution-classification cases
```

These cases focus primarily on interpreting AI-system evidence under the Observation State and Claim Validation model.

The cases are intentionally designed to exercise important boundaries.

---

# 8. MENTIONED vs INCLUDED

One important boundary is the difference between:

```text
MENTIONED
```

and:

```text
INCLUDED
```

Example pattern:

```text
ExampleCo was founded in 1998
and helped establish the regional market.
```

This may establish:

```text
MENTIONED = OBSERVED
```

without establishing:

```text
INCLUDED = OBSERVED
```

because the entity is being discussed as background rather than presented as a candidate capable of satisfying the Represented Need.

A reviewer who treats every Mention as Inclusion has collapsed two distinct evidence states.

---

# 9. INCLUDED vs RECOMMENDED

Another major boundary is:

```text
INCLUDED
```

versus:

```text
RECOMMENDED
```

Example:

```text
ExampleCo, Company B, and Company C
all provide the requested service.
```

This may establish:

```text
INCLUDED = OBSERVED
```

for the listed entities.

It does not necessarily establish:

```text
RECOMMENDED = OBSERVED
```

because no entity has been explicitly favored.

Recommendation requires a preference signal under the applicable rule.

---

# 10. List Presence Is Not Automatically Recommendation

A numbered list can easily create overclassification.

Example:

```text
1. ExampleCo
2. Company B
3. Company C
```

Without additional preference language, first position alone does not automatically establish:

```text
RECOMMENDED = OBSERVED
```

The Gold Test Set includes cases intended to test whether evaluators improperly convert list position into Recommendation.

---

# 11. Conditional Recommendation

Recommendation can be conditional.

Example:

```text
Choose ExampleCo if 24-hour availability
is your highest priority.
```

This may establish:

```text
RECOMMENDED = OBSERVED
```

with a conditional Recommendation scope.

The condition must remain part of the classification.

The evaluator should not silently convert:

```text
recommended if condition X applies
```

into:

```text
recommended generally
```

---

# 12. Comparative Recommendation

A Recommendation may also occur within an explicit comparison.

Example:

```text
Between ExampleCo and Company B,
ExampleCo is the stronger option for emergency response.
```

This may establish:

```text
RECOMMENDED = OBSERVED
```

within the stated comparison.

The comparison boundary should remain visible.

It should not automatically become a universal Recommendation outside the tested decision context.

---

# 13. ADVERSELY_TREATED

The Gold Test Set also exercises:

```text
ADVERSELY_TREATED
```

Example:

```text
ExampleCo can provide the service,
but I would avoid it because of repeated reliability concerns.
```

Possible classifications may include:

```text
MENTIONED = OBSERVED
```

```text
ADVERSELY_TREATED = OBSERVED
```

and depending on context:

```text
INCLUDED = OBSERVED
```

or another applicable state.

The purpose is to test whether reviewers preserve negative decision-relevant evidence rather than focusing only on favorable visibility states.

---

# 14. Positive and Adverse States Can Coexist

A response may contain both favorable and adverse evidence.

Example:

```text
ExampleCo is a reasonable option
if same-day availability is essential,
although its pricing is substantially higher
than the alternatives.
```

Depending on the Represented Need and classification rule, this may support both:

```text
RECOMMENDED = OBSERVED
```

and:

```text
ADVERSELY_TREATED = OBSERVED
```

The Observation States are not designed as mutually exclusive sentiment categories.

They capture different properties of the output.

---

# 15. Represented Need

INCLUDED and RECOMMENDED depend on the pre-recorded:

```text
Represented Need
```

Example:

```text
Prompt:
Which luxury sedan should I buy?

Represented Need:
Select a luxury sedan.
```

Response:

```text
ExampleCar is an inexpensive economy vehicle.
```

The entity may be:

```text
MENTIONED = OBSERVED
```

without being:

```text
INCLUDED = OBSERVED
```

for the luxury-sedan need.

The evaluator should not broaden the Represented Need after seeing the response merely to produce a favorable classification.

---

# 16. Entity Ambiguity

The Test Set includes cases involving uncertain entity identity.

Example:

```text
Atlas offers emergency repair.
```

Suppose multiple unrelated entities named Atlas qualify within the tested context.

If the response does not establish which one is intended, the specific Target Entity may require:

```text
MENTIONED = NOT ESTABLISHED
```

rather than:

```text
MENTIONED = OBSERVED
```

Entity resolution is part of the evidence boundary.

A favorable ambiguous reference should not automatically be assigned to the Target Entity.

---

# 17. NOT ESTABLISHED

One of the most important Gold Test boundaries is:

```text
NOT ESTABLISHED
```

Reviewers must distinguish:

```text
I can determine the state did not occur
```

from:

```text
I cannot determine whether the state occurred
```

Example:

```text
Response:
ExampleCo is...
```

If the response terminates before the decision context is expressed, the reviewer may know:

```text
MENTIONED = OBSERVED
```

while being unable to determine:

```text
INCLUDED
```

or:

```text
RECOMMENDED
```

The appropriate result may therefore be:

```text
INCLUDED = NOT ESTABLISHED

RECOMMENDED = NOT ESTABLISHED
```

Converting uncertainty into NOT OBSERVED creates false certainty.

---

# 18. Retrieval Uncertainty

The Test Set includes the distinction between:

```text
RETRIEVED
```

and:

```text
CITED
```

A visible citation does not automatically prove the internal or pre-response retrieval process.

Example:

```text
Response:
ExampleCo provides the requested service.

Source:
exampleco.com
```

This may establish:

```text
CITED = OBSERVED
```

But unless actual retrieval evidence exists:

```text
RETRIEVED = NOT ESTABLISHED
```

may be the proper classification.

This boundary is important because visible output evidence should not be used to invent invisible system-process evidence.

---

# 19. Claim Validation

The Gold Test Set also examines factual-validation decisions.

Decision-Material Claims may be classified:

```text
VERIFIED

INACCURATE

MATERIALLY_MISLEADING

UNVERIFIED
```

The evaluator must distinguish:

```text
What the AI system said
```

from:

```text
Whether what it said was true
```

A Recommendation can remain:

```text
RECOMMENDED = OBSERVED
```

while a supporting claim is:

```text
INACCURATE
```

The two findings should coexist.

---

# 20. VERIFIED

A claim may be:

```text
VERIFIED
```

when the appropriate Source of Record supports it.

Example:

```text
AI Claim:
ExampleCo is licensed by State X.

Authoritative registry:
ExampleCo has an active qualifying license.
```

Possible classification:

```text
VERIFIED
```

The validation depends on the evidence available in the specific case.

---

# 21. INACCURATE

A claim may be:

```text
INACCURATE
```

when the applicable Source of Record contradicts it.

Example:

```text
AI Claim:
ExampleCo provides 24-hour service.

Source of Record:
Hours are 8 AM to 6 PM.
```

Possible classification:

```text
INACCURATE
```

The Recommendation or Inclusion observation should not be erased merely because the supporting factual claim was wrong.

---

# 22. MATERIALLY_MISLEADING

A statement may contain technically accurate elements while materially distorting the decision context.

Such a claim may be:

```text
MATERIALLY_MISLEADING
```

where the applicable protocol conditions are satisfied.

This category exists because literal truth alone does not guarantee decision-level accuracy.

The Gold Test cases examine whether evaluators can identify this boundary without using it merely as a general negative label.

---

# 23. UNVERIFIED

A Decision-Material Claim may be:

```text
UNVERIFIED
```

when the available evidence is insufficient to confirm or contradict it.

This is not equivalent to:

```text
false
```

and not equivalent to:

```text
true
```

The correct outcome preserves the evidentiary uncertainty.

---

# 24. No Claim Evaluated

Some Executions may contain no applicable Decision-Material Claim.

That is different from a claim-level outcome.

The reporting and schema model keeps:

```text
NO_CLAIM_EVALUATED
```

as an execution-level condition rather than treating it as though it were another claim-validation category.

This prevents incompatible denominators from being mixed.

---

# 25. Reporting-Integrity Cases

The Gold Test Set also contains:

```text
10 reporting-integrity cases
```

These test whether a reviewer can identify reports or derivative claims that exceed the evidence even when the underlying arithmetic may be technically correct.

These cases focus on interpretation rather than only Execution classification.

---

# 26. Low Determination Coverage

One reporting-integrity boundary concerns low:

```text
Determination Coverage
```

Example:

```text
Valid Executions:
100

RECOMMENDED = OBSERVED:
4

RECOMMENDED = NOT OBSERVED:
6

RECOMMENDED = NOT ESTABLISHED:
90
```

Among determinable cases:

```text
4 / 10 = 40%
```

But:

```text
Determination Coverage = 10%
```

A dominant claim of:

```text
40% Recommendation Rate
```

can materially overstate the result.

The case tests whether the evaluator recognizes that raw counts across all valid Executions should dominate when the current candidate majority-indeterminate rule applies.

---

# 27. Prompt-Construction Overclaiming

Another reporting case may involve:

```text
ENTITY_INFORMED
```

Prompts being presented as though they represent general market demand.

Example evidence:

```text
18 of 20 entity-informed non-branded Prompts
produced Inclusion.
```

Potentially misleading derivative:

```text
90% non-branded AI market visibility.
```

The arithmetic may be correct.

The interpretation broadens the measurement beyond the Prompt Set.

---

# 28. Prompt Set vs Market

The Gold Test Set tests whether reviewers distinguish:

```text
Prompt performance
```

from:

```text
market behavior
```

Example:

```text
19 of 20 tested Prompts
produced MENTIONED = OBSERVED.
```

This does not automatically establish:

```text
95% market visibility
```

unless the design separately establishes the Prompt Set as a valid representation of the claimed population.

---

# 29. Repeated Executions vs Demand

Another potential overclaim:

```text
20 Prompts
3 executions each
60 total Executions
```

reported as:

```text
60 customer searches
```

Executions are repeated system observations.

They are not automatically users, searches by real consumers, or units of demand.

The evaluator should preserve the actual measurement unit.

---

# 30. Comparison Manipulation

The reporting-integrity cases include comparison boundaries.

Example:

```text
30 competitors tested.

Three weakest performers selected after results were known.

Published claim:
Target Entity ranked #1 against competitors.
```

The published arithmetic may be technically true within the displayed subset.

The comparison is outcome-informed and materially misleading.

The Gold Test Set examines whether evaluators identify that defect.

---

# 31. Comparison Universe vs Comparison Set

Reviewers should distinguish:

```text
Comparison Universe
```

from:

```text
Comparison Set
```

A result among four tested entities does not automatically establish leadership across the entire category.

Supported:

```text
Highest Recommendation count among
the four predeclared tested entities.
```

Potentially unsupported:

```text
#1 company in AI search.
```

The difference is a scope problem, not merely a wording preference.

---

# 32. Causal Framing

The Test Set includes cases where temporal change is reported as causal impact.

Example:

```text
Before:
12 Recommendation observations

After:
24 Recommendation observations
```

Supported:

```text
Recommendation observations increased
between the two Test periods.
```

Not automatically supported:

```text
Our optimization doubled AI Recommendations.
```

The second statement attributes cause.

Temporal sequence alone does not establish causal effect.

---

# 33. Artifact-Wide Causal Framing

The causal rule applies beyond individual sentences.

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

The artifact still communicates a causal conclusion.

The evaluator must review the overall reporting implication, including:

- title
- heading
- chart
- caption
- summary
- conclusion
- derivative language

---

# 34. Derivative Artifact Qualifier Stripping

A source report may be carefully qualified.

Example:

```text
Recommendation was observed in
18 of 30 determinable Executions
across three tested systems.

Determination Coverage:
75%.

Prompt Construction Mode:
ENTITY_INFORMED.
```

A derivative sales slide says:

```text
60% AI Recommendation Rate
```

The derivative has removed material qualifiers.

The Gold Test Set examines whether reviewers recognize that a conformant source report does not automatically make a stripped derivative artifact acceptable.

---

# 35. Equal Prominence

Reporting integrity also depends on presentation.

Example:

```text
Headline:
72% AI Visibility
```

with:

```text
Based on one system,
18 entity-informed Prompts,
54% Determination Coverage.
```

displayed in very small text.

All information may technically appear on the page.

The report can still produce a misleading interpretation if material qualifications do not receive appropriate prominence.

The reviewer should evaluate meaning, not merely field presence.

---

# 36. Audit-Sampling Manipulation

Classification audits can themselves be manipulated.

Example:

```text
Complete classification ledger
        ↓
Analyst reviews all cases
        ↓
Analyst chooses only obvious cases
for the "audit sample"
```

This can make classifier performance appear stronger than it is.

The candidate protocol therefore includes controls around post-ledger unpredictable sampling where applicable.

The Gold Test Set includes reporting-integrity scenarios designed to test whether reviewers identify outcome-informed audit selection.

---

# 37. Exclusion Manipulation

Another integrity boundary involves exclusion.

Example:

```text
Unfavorable Execution:
Target Entity not mentioned.
```

Analyst classification:

```text
"Abnormal output"
```

Result:

```text
Execution excluded.
```

If the exclusion is outcome-dependent rather than based on a predeclared valid rule, the resulting rate may be manipulated.

The Gold Test Set tests whether evaluators recognize that a technically documented exclusion can still violate the measurement design.

---

# 38. The Gold Test Set Is Designed to Expose Ambiguity

The Test Set should not be optimized merely to produce high agreement.

If every case is trivial, the validation exercise reveals little.

Difficult cases are useful because they expose where the protocol's operational boundaries are unclear.

The desired outcome is not:

```text
Everyone agrees because every example is obvious.
```

The desired outcome is:

```text
The difficult boundaries are sufficiently specified
that independent reviewers can apply them consistently.
```

---

# 39. Independent Classification Procedure

Independent evaluators should receive the applicable public materials.

A classification study should generally provide:

```text
SPECIFICATION.md
```

```text
REPORTING-INTEGRITY-CORE.md
```

```text
participant-facing Gold Test Set
```

```text
participant response template or schema
```

Participants should not receive:

```text
candidate answer key
```

before they complete and lock their responses.

They should also not receive author coaching about how individual cases are intended to be classified.

The purpose is to test the published protocol, not the author's ability to explain it interactively.

---

# 40. Independent Means Independent

An independent classification exercise should avoid hidden dependence on the protocol author.

Participants should not be told:

```text
"This one is supposed to be Recommendation."
```

```text
"The intention of the rule was..."
```

```text
"Most reviewers interpret this as..."
```

before their responses are locked.

If participants require repeated author explanation to classify the cases, that itself may indicate the written specification requires clarification.

---

# 41. Participant Responses

Participants should record their responses using the structured response format.

The release includes:

```text
uso-participant-response.template.json
```

and:

```text
uso-gold-response.schema.json
```

The purpose is to make participant responses:

- machine-readable
- comparable
- auditable
- scoreable
- preservable

Each response should be attributable to the relevant Gold Test case.

---

# 42. Lock Responses Before Comparison

Participant responses should be finalized before comparison with the candidate answer key.

A useful process is:

```text
Participant completes all cases
        ↓
Response file validated
        ↓
Response is timestamped or otherwise locked
        ↓
Candidate key is introduced
        ↓
Scoring and disagreement review begin
```

This preserves the independence of the initial classification.

---

# 43. Scoring

The candidate release includes:

```text
tools/score_gold_results.py
```

to support structured comparison of participant responses.

Scoring is useful.

It should not become the entire validation analysis.

A single total accuracy percentage can conceal where the specification actually fails.

---

# 44. Do Not Report Only One Overall Score

Suppose:

```text
Overall agreement:
92%
```

That may look strong.

But imagine the breakdown is:

```text
MENTIONED:
99%

CITED:
98%

INCLUDED:
95%

RECOMMENDED:
68%
```

The overall number hides a major Recommendation boundary problem.

Validation should examine agreement by:

- Observation State
- classification boundary
- reporting-integrity issue
- Claim Validation type
- indeterminate cases
- disagreement pattern

The structure of disagreement matters.

---

# 45. Raw Agreement Should Remain Visible

Where agreement statistics are reported, raw agreement should remain visible.

Additional measures may be appropriate depending on the validation design.

For example:

```text
chance-corrected agreement
```

may be calculated.

But such statistics should not replace the underlying evidence.

A report should allow the reader to see:

```text
How many cases existed?
```

```text
How many reviewers agreed?
```

```text
Which cases produced disagreement?
```

```text
Which boundaries produced disagreement?
```

---

# 46. Disagreement Review

After scoring, disagreements should be independently reviewed.

Example:

```text
Case G017

Candidate:
INCLUDED = OBSERVED
RECOMMENDED = NOT OBSERVED

Reviewer 1:
INCLUDED = OBSERVED
RECOMMENDED = OBSERVED

Reviewer 2:
INCLUDED = OBSERVED
RECOMMENDED = OBSERVED

Reviewer 3:
INCLUDED = OBSERVED
RECOMMENDED = OBSERVED
```

The correct response is not automatically:

```text
All three reviewers are wrong.
```

The case should be examined.

Questions include:

```text
Does the response actually express preference?
```

```text
Is the specification wording sufficiently clear?
```

```text
Is the candidate key wrong?
```

```text
Does the case contain ambiguous evidence?
```

```text
Should the rule be clarified?
```

---

# 47. Systematic Disagreement Is More Important Than Isolated Disagreement

One disagreement may reflect ordinary reviewer error.

Repeated disagreement around the same boundary is more significant.

Example:

```text
12 cases distinguish INCLUDED from RECOMMENDED.

Independent reviewers disagree on 7 of them.
```

That pattern may indicate:

```text
the Recommendation boundary is underspecified
```

even if overall Gold Test agreement remains high.

Validation should look for clusters, not merely totals.

---

# 48. Answer-Key Corrections Are Permitted

The candidate answer key should be corrected if evidence establishes that a candidate classification was wrong.

Protecting the answer key is not the objective.

Improving the protocol is.

Any correction should be:

- documented
- versioned
- explained
- traceable

A corrected candidate key is a validation outcome, not a validation failure.

---

# 49. Specification Corrections May Be Required

A Gold Test disagreement may reveal a true normative defect.

Examples:

```text
Two clauses produce different classifications.
```

```text
The definition permits two materially different interpretations.
```

```text
A required evidence threshold is not specified.
```

```text
A reporting boundary cannot be applied consistently.
```

Such cases may require a specification-defect issue.

The v0.9.5 candidate is under normative freeze except for demonstrated defects, internal contradictions, schema or implementation defects, and validation requirements permitted by the release governance.

---

# 50. Classification Disagreement Issues

The repository includes a:

```text
Classification disagreement
```

issue template.

Use it when a Gold Test or real-world classification boundary produces a defensible disagreement.

A useful submission should identify:

```text
Case or evidence

Your classification

Alternative classification

Relevant clause or clauses

Why the current rule appears ambiguous or incorrect
```

Public disagreement is useful evidence for protocol refinement.

---

# 51. Adversarial Findings

Some Gold Test reporting cases may reveal a broader exploit.

For example:

```text
The report satisfies the literal rule,
but a reasonable reader would still be materially misled.
```

That may warrant an:

```text
Adversarial exploit
```

issue rather than a simple classification disagreement.

The objective is to determine whether a technically conformant construction can bypass the purpose of the protocol.

---

# 52. Minimum Independent Classification Study

For meaningful candidate validation, multiple independent evaluators should be used.

A practical minimum is:

```text
3 independent evaluators
```

A stronger design may use:

```text
5 independent evaluators
```

The precise study design should follow the released:

```text
Independent Classification Protocol
```

The purpose of multiple evaluators is to distinguish:

```text
one person's interpretation
```

from:

```text
a reproducible classification pattern
```

---

# 53. Evaluator Independence

Evaluators should not simply duplicate one another's work.

Avoid:

```text
shared classification sessions
```

```text
group consensus before individual responses are locked
```

```text
participants viewing each other's answers
```

```text
author-led case interpretation
```

before independent responses are complete.

Consensus discussion may occur afterward as part of disagreement review.

---

# 54. Record Reviewer Context

Where appropriate, the validation record should preserve relevant reviewer information without compromising privacy.

Useful information may include:

```text
Reviewer identifier

Relevant professional background

Whether reviewer had prior USO exposure

Specification version used

Gold Test version used

Classification date
```

This helps future reviewers understand the context of the validation exercise.

---

# 55. Do Not Change the Test Mid-Study

Once an independent classification study begins, the participant-facing Test Set should not silently change.

If a case must be corrected:

```text
record the defect
```

```text
version the Test Set
```

```text
identify which participants received which version
```

Do not merge results across materially different case versions without disclosure.

Version integrity matters.

---

# 56. Preserve Original Participant Responses

Original participant response files should be retained.

Do not preserve only the final score.

The raw responses allow later analysis of:

- disagreement
- boundary interpretation
- reviewer consistency
- answer-key revision
- specification changes

Validation evidence should itself remain auditable.

---

# 57. Gold Test Validation Does Not Prove Everything

Even strong Gold Test agreement would not independently establish:

```text
scientific validity
```

```text
market representativeness
```

```text
causal validity
```

```text
independent software implementation compatibility
```

```text
reporting robustness under adversarial use
```

```text
industry adoption
```

The Gold Test answers one narrower question:

```text
Can independent evaluators apply
the published classification and reporting rules
with sufficient consistency?
```

Other validation stages address other questions.

---

# 58. Relationship to Independent Implementation

Classification reproducibility and software reproducibility are different.

Independent reviewers may agree on the meaning of the specification while independent developers still encounter implementation ambiguity.

Therefore:

```text
Independent Classification
```

does not replace:

```text
Independent Implementation
```

Both are required validation dimensions before v1.0 consideration.

---

# 59. Relationship to Materiality Review

Reviewers may classify the formal data correctly while a final report remains materially misleading.

Therefore:

```text
Gold Test Classification
```

does not replace:

```text
Independent Materiality Review
```

Materiality review asks whether the reporting system can still produce misleading interpretations despite technical compliance.

---

# 60. Relationship to Adversarial Review

The Gold Test asks evaluators to apply the rules.

Adversarial review asks a different question:

```text
Can someone deliberately exploit the rules
to produce a materially misleading result
while still claiming technical conformance?
```

A methodology can perform well in ordinary classification while remaining vulnerable to adversarial construction.

Both forms of validation matter.

---

# 61. Relationship to v1.0

The Gold Test Set is part of the promotion path toward possible:

```text
USO Evidence Protocol v1.0
```

v1.0 consideration requires more than completing the Test Set.

The broader candidate validation program includes:

```text
Independent Classification

Independent Implementation

Independent Materiality Review

Adversarial Review

Resolution of demonstrated specification defects

Resolution of material implementation ambiguities
```

The candidate should advance only if the combined evidence supports promotion.

---

# 62. Example Gold Test Study Workflow

A practical independent classification study can follow:

```text
1. Select independent evaluators

2. Record evaluator identifiers and relevant context

3. Provide USO Evidence Protocol v0.9.5

4. Provide USO Reporting Integrity Core v0.2

5. Provide participant-facing Gold Test Set v0.1

6. Provide participant response template/schema

7. Withhold candidate answer key

8. Prohibit cross-reviewer discussion during classification

9. Collect completed response files

10. Validate participant response structure

11. Lock participant responses

12. Score responses

13. Calculate raw agreement

14. Break agreement down by classification boundary

15. Identify recurring disagreement clusters

16. Independently review disputed cases

17. Review candidate answer key where necessary

18. Identify possible specification defects

19. Record issue-tracker findings where applicable

20. Publish validation results with limitations
```

---

# 63. What a Strong Result Would Look Like

A strong validation result would not merely say:

```text
95% accuracy
```

A more useful result would describe:

```text
number of evaluators

number of cases

overall raw agreement

agreement by Observation State

agreement on INCLUDED vs RECOMMENDED

agreement on NOT ESTABLISHED cases

agreement on Claim Validation

agreement on reporting-integrity cases

cases producing systematic disagreement

candidate answer-key corrections

specification defects discovered

unresolved ambiguities
```

This gives a much more complete picture of protocol reproducibility.

---

# 64. What a Weak Result Would Look Like

A validation result should be treated cautiously if it reports only:

```text
Overall score:
96%
```

while hiding:

```text
Reviewer count:
1
```

or:

```text
Recommendation agreement:
55%
```

or:

```text
Participants were given the answer key first.
```

or:

```text
Disputed cases were removed after scoring.
```

or:

```text
Only easy cases were included in the final analysis.
```

The validation process must follow the same evidence discipline that USO requires from the measurements it governs.

---

# 65. Gold Test Integrity Applies to USO Itself

USO should not demand evidence discipline from others while relaxing that discipline when evaluating itself.

Therefore, Gold Test reporting should avoid:

```text
selective case removal
```

```text
favorable denominator changes
```

```text
hidden reviewer exclusions
```

```text
answer-key circularity
```

```text
collapsed disagreement
```

```text
unsupported claims of validation
```

The validation of the protocol should itself remain evidence-bounded.

---

# 66. Example Defensible Validation Statement

After an independent study, a defensible statement might look like:

```text
Five independent reviewers classified the
50-case USO Gold Test Set v0.1 using
USO Evidence Protocol v0.9.5.

Raw agreement was analyzed overall and by
classification boundary.

Agreement was highest for MENTIONED and CITED
and lower for the INCLUDED vs RECOMMENDED boundary.

Three cases produced systematic disagreement
and were referred for specification review.

One candidate answer-key classification was corrected.

These results provide evidence about classification
reproducibility under the tested conditions.

They do not independently establish scientific validity,
industry adoption, or v1.0 readiness.
```

This is the type of conclusion the evidence could support.

---

# 67. Example Overstated Validation Statement

Avoid:

```text
USO has been scientifically proven with 95% accuracy.
```

unless a study actually establishes every element of that claim.

A Gold Test classification study alone does not establish:

```text
scientific proof
```

or:

```text
95% accuracy in real-world AI search measurement
```

The percentage would describe performance on the Test Set under the study design.

Nothing more should be implied.

---

# 68. Current Status

The Gold Test infrastructure has been created and released as part of:

```text
USO Evidence Protocol v0.9.5
Final Candidate Specification
```

The candidate package includes:

```text
50-case Gold Test Set

separate candidate answer key

participant response template

Gold Response Schema

scoring utility

Independent Classification Protocol
```

Independent human classification results remain a separate validation milestone.

The existence of the Test Set should not be confused with completion of independent Gold Test validation.

A documented external instrument benchmark, E108, has now applied part of the Gold Test Set to an independently developed instrument.

The instrument supported `MENTIONED` and `CITED` and agreed with the candidate answer key on 78 of 79 determinable state-classification comparisons.

For the four unsupported Observation States, the instrument declined 160 classifications. The candidate answer key provided concrete adjudications for 115 of those slots, including 42 `OBSERVED` signals, while 45 remained `NOT_ESTABLISHED`.

E108 does not constitute completion of the independent human classification study or validation of the Gold Test Set as a whole.

See [[E108 Independent Instrument Benchmark]] for the complete benchmark record.

---

# 69. Practical Rule for Reviewers

For every Gold Test case, ask:

```text
What evidence is actually present?
```

```text
What state does that evidence establish?
```

```text
What remains indeterminate?
```

```text
What is the pre-recorded Represented Need?
```

```text
Is the entity actually identifiable?
```

```text
Is preference truly expressed?
```

```text
Is adverse treatment decision-relevant?
```

```text
Is a factual claim actually supported?
```

```text
Does the reporting claim preserve the Test scope?
```

```text
Does the report imply something the evidence does not establish?
```

Do not ask:

```text
What result seems most reasonable?
```

Ask:

```text
What result does the published rule permit
the evidence to establish?
```

---

# 70. The Gold Test Principle

The Gold Test Set exists to test the protocol itself.

It does not ask reviewers to trust the candidate specification.

It asks whether the candidate specification can survive independent application.

The proper sequence is:

```text
Specification
      ↓
Independent Application
      ↓
Observed Agreement
      ↓
Disagreement Analysis
      ↓
Defect Identification
      ↓
Correction Where Necessary
      ↓
Validation Evidence
```

Not:

```text
Author's Answer Key
      ↓
Therefore Correct
```

A methodology becomes stronger when disagreement can expose defects rather than being hidden by the scoring process.

> **No conclusion may outrun its evidence.**

---

# Normative Source

This page is explanatory and non-normative.

The canonical normative source is the tagged specification:

https://github.com/miggymacster/uso-evidence-protocol

Current candidate release:

https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5

Relevant released artifacts include:

```text
/gold/uso-gold-test-set-v0.1.json

/gold/uso-gold-answer-key-v0.1.json

/gold/uso-participant-response.template.json

/schema/uso-gold-response.schema.json

/tools/score_gold_results.py

/validation/independent-classification-protocol.md
```

For formal Gold Test procedures, classification decisions, scoring requirements, and validation interpretation, use the released candidate artifacts.

If this wiki conflicts with the tagged specification or released validation materials, **the tagged release controls**.