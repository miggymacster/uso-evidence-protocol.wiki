# Frequently Asked Questions

This page answers common questions about the **USO Evidence Protocol** in plain language.

It is intended as an orientation page for practitioners, developers, researchers, clients, reviewers, and others encountering the protocol for the first time.

This page is explanatory and non-normative.

If anything on this page conflicts with the tagged specification, the tagged specification controls.

> **Governing principle: No conclusion may outrun its evidence.**

---

## What is the USO Evidence Protocol?

The **USO Evidence Protocol** is a structured protocol for measuring and reporting evidence from AI-mediated search and discovery systems.

It is designed to prevent analysts from making conclusions broader than the Test they actually conducted.

It addresses areas such as:

- Test design
- Prompt construction
- system selection
- repeated executions
- Observation States
- Claim Validation
- Determination Coverage
- exclusions
- comparisons
- aggregation
- causal framing
- reporting integrity
- derivative artifacts
- conformance

The current public candidate is:

```text
USO Evidence Protocol v0.9.5
Final Candidate Specification
```

---

## What problem is USO trying to solve?

AI-search reporting can collapse several different observations into one generalized metric such as:

```text
AI Visibility
```

But different events mean different things.

For example:

```text
RETRIEVED ≠ CITED

CITED ≠ MENTIONED

MENTIONED ≠ INCLUDED

INCLUDED ≠ RECOMMENDED

RECOMMENDED ≠ CONVERSION
```

USO keeps those evidence stages separate.

It also requires the Test scope and important uncertainties to remain visible when results are reported.

---

## What does "No conclusion may outrun its evidence" mean?

It means a report should claim only what the underlying evidence can support.

If a Test measured:

```text
20 Prompts
3 AI systems
3 executions per Prompt/system pair
```

the result describes that Test.

It does not automatically describe:

```text
the market

all consumers

all AI systems

all possible Prompts

all geographies
```

The conclusion should remain bounded by what was actually measured.

---

## Is USO a visibility score?

No.

USO does not define the underlying evidence as one universal visibility number.

Instead, it distinguishes states such as:

```text
RETRIEVED

MENTIONED

CITED

INCLUDED

RECOMMENDED

ADVERSELY_TREATED
```

A third party may construct a derivative score, but that does not make the score a naturally observed USO variable.

Any composite should preserve:

- its components
- its weighting
- its denominator
- its scope
- its limitations

The underlying evidence should remain available.

---

## What are the six primary Observation States?

The current candidate defines:

### RETRIEVED

Evidence that a source or information item entered a pre-response retrieval or candidate-source process.

### MENTIONED

The Target Entity is explicitly identifiable in the response.

### CITED

An identifiable source is visibly attributed.

### INCLUDED

The Target Entity is presented as a legitimate candidate capable of satisfying the pre-recorded Represented Need.

### RECOMMENDED

The system explicitly favors selecting the Target Entity for the Represented Need or a stated condition.

### ADVERSELY_TREATED

The system negatively characterizes the Target Entity in a decision-relevant way or steers the user away from selecting it.

---

## Are the Observation States a funnel?

No.

They should not be treated as a deterministic funnel.

For example:

```text
CITED = OBSERVED
```

does not automatically mean:

```text
MENTIONED = OBSERVED
```

A company webpage might be cited without the company itself being named.

Likewise:

```text
MENTIONED = OBSERVED
```

does not automatically mean:

```text
INCLUDED = OBSERVED
```

The entity may be mentioned only as historical or background information.

Each applicable state is classified independently.

---

## What do OBSERVED, NOT OBSERVED, and NOT ESTABLISHED mean?

Every applicable Observation State is assigned one of:

```text
OBSERVED

NOT OBSERVED

NOT ESTABLISHED
```

### OBSERVED

The evidence sufficiently establishes that the state occurred.

### NOT OBSERVED

The evidence can be evaluated and the state did not occur.

### NOT ESTABLISHED

The available evidence is insufficient to determine whether the state occurred.

The distinction matters.

```text
NOT OBSERVED
```

means:

```text
we could evaluate it and did not observe it
```

while:

```text
NOT ESTABLISHED
```

means:

```text
the evidence did not allow us to determine it
```

Uncertainty should not be converted into absence.

---

## Why is NOT ESTABLISHED so important?

Because AI-system evidence is often incomplete.

Examples include:

- retrieval processes that are not exposed
- ambiguous entities
- truncated responses
- unclear Recommendation language
- inaccessible citations
- incomplete factual evidence

Without NOT ESTABLISHED, an analyst may be forced to classify uncertainty as:

```text
NOT OBSERVED
```

which creates false certainty.

USO preserves indeterminate evidence explicitly.

---

## What is Determination Coverage?

Determination Coverage describes how much of the valid evidence could actually be classified for the relevant Observation State.

Conceptually:

```text
Determination Coverage =
OBSERVED + NOT OBSERVED
/
Valid Executions
```

Example:

```text
Valid Executions:
100

RECOMMENDED = OBSERVED:
10

RECOMMENDED = NOT OBSERVED:
10

RECOMMENDED = NOT ESTABLISHED:
80
```

Determination Coverage is:

```text
20%
```

Among determinable Executions:

```text
10 of 20 = 50%
```

But presenting only:

```text
50% Recommendation Rate
```

would hide that 80% of the valid Test could not be determined.

---

## Is Determination Coverage the same as statistical confidence?

No.

Determination Coverage does not establish:

- confidence intervals
- statistical significance
- sampling adequacy
- market coverage
- population representativeness
- probability that a result is correct

It describes determinability within the Test.

---

## What happens when most of the Test is NOT ESTABLISHED?

Under the current candidate specification, when Determination Coverage falls below 50%, raw counts across all valid Executions become the primary presentation.

For example:

```text
RECOMMENDED = OBSERVED:
3

RECOMMENDED = NOT OBSERVED:
2

RECOMMENDED = NOT ESTABLISHED:
95
```

should not be led with as:

```text
60% Recommendation Rate
```

The more appropriate primary presentation is:

```text
Recommendation was observed in 3 of 100 valid Executions.

It was not observed in 2.

It could not be established in 95.

Determination Coverage was 5%.
```

---

## What is a Represented Need?

The **Represented Need** describes what the Prompt is actually asking the system to help the user accomplish.

Example:

```text
Prompt:
Which luxury sedan should I buy?

Represented Need:
Select a luxury sedan.
```

This matters when evaluating:

```text
INCLUDED
```

and:

```text
RECOMMENDED
```

A response mentioning an economy car does not automatically make that car INCLUDED for the luxury-sedan need.

The need should not be broadened after seeing the response merely to obtain a preferred classification.

---

## Why should the Represented Need be recorded before execution?

Because changing it after seeing the response can change the classification.

Example:

```text
Original need:
Select an emergency plumber.
```

Suppose the response mentions a general handyman.

If the analyst changes the need afterward to:

```text
Find anyone who can perform home repairs.
```

the same response may suddenly appear more favorable.

Pre-recording the Represented Need reduces this type of outcome-informed reinterpretation.

---

## What is Prompt Construction Mode?

USO distinguishes between:

```text
ENTITY_INDEPENDENT
```

and:

```text
ENTITY_INFORMED
```

### ENTITY_INDEPENDENT

The Target Entity's known characteristics did not materially shape Prompt construction.

### ENTITY_INFORMED

Knowledge of the Target Entity materially influenced the Prompt Set.

ENTITY_INFORMED does not mean invalid.

It means the interpretation should remain narrower.

---

## Why does ENTITY_INFORMED matter?

Suppose a brand has one unusually strong differentiator.

An analyst could create 20 non-branded Prompts specifically describing that differentiator.

If the brand appears in 18 of them, the correct statement may be:

```text
The brand was Included in 18 of 20
entity-informed non-branded Prompts.
```

That does not automatically establish:

```text
90% non-branded market visibility.
```

The Prompt design is part of the evidence boundary.

---

## Are branded and non-branded Prompts the same thing?

No.

A branded Prompt explicitly identifies the Target Entity.

Example:

```text
Is ExampleCo a good plumber?
```

A non-branded Prompt does not.

Example:

```text
Who is a good emergency plumber in Greenville?
```

Strong performance on branded Prompts may show that the system responds well when the brand is already specified.

It does not automatically establish strong non-branded discovery.

USO keeps those conditions distinguishable.

---

## Is a Prompt Set a sample of the market?

Not automatically.

A Prompt Set may be useful for measurement without being statistically representative of:

- all demand
- all users
- all queries
- all purchase situations
- all market behavior

For example:

```text
18 of 20 tested Prompts produced Inclusion
```

directly describes the Test.

It should not automatically become:

```text
90% of the market sees the brand.
```

---

## Are repeated executions additional searches or users?

No.

Repeated Executions measure repeated system behavior.

Example:

```text
1 Prompt
3 Executions
```

means the system was tested three times for that Prompt.

It does not mean:

```text
3 users
```

or:

```text
3 units of consumer demand
```

unless separate evidence establishes that relationship.

---

## Why run the same Prompt more than once?

Generative systems can vary between executions.

Repeated executions can help observe:

- response variability
- Recommendation stability
- Citation variability
- entity appearance variability
- adverse-treatment variability

Repeated runs measure system behavior under repeated conditions.

They do not transform the Test into population research.

---

## Can I keep running a Prompt until the brand appears?

Not in a Formal Measurement if the execution count was supposed to be fixed.

Outcome-dependent behavior such as:

```text
Run until the brand appears
```

or:

```text
Stop once the target metric is achieved
```

can materially bias the result.

USO requires execution counts to be fixed before outcomes are observed for Formal Measurement.

---

## What is the Test Manifest?

The **Test Manifest** records the measurement design.

It can include:

- systems
- Prompts
- execution counts
- Prompt Construction Mode
- Represented Need
- geography
- locale
- comparison entities
- exclusions
- aggregation rules
- audit design

It provides a record of what was supposed to happen before the outcomes were known.

---

## What is the Test Registry?

The **Test Registry** provides the broader governance record around a Test or Test Family.

It can help show:

- which Tests exist
- which Manifests belong together
- Test status
- Target Entity
- Test relationships
- version information

One purpose is to make it harder for a favorable Test to be presented as though other related Tests never existed.

---

## What is a Test Family?

A Test Family connects related measurements that belong to the same broader testing program.

For example:

```text
Baseline Test

30-day Test

60-day Test

Holdout Test
```

may belong to one Test Family.

The concept supports traceability across related measurements.

---

## Can I exclude a bad AI response?

Not merely because it is bad for the Target Entity.

A valid unfavorable response belongs in the evidence.

Potential technical exclusions may include circumstances such as:

```text
system failure before substantive output
```

if that exclusion was permitted by the declared design.

An Execution should not be excluded because:

- the brand was absent
- a competitor was recommended
- the system criticized the Target Entity
- the result lowers a metric

USO uses an exclusion ledger to preserve what was removed and why.

---

## What is ADVERSELY_TREATED for?

AI-search reporting often emphasizes favorable behavior.

But a system may also:

- criticize the brand
- warn against it
- disqualify it
- recommend another entity instead
- steer the user away

ADVERSELY_TREATED exists so this decision-relevant negative behavior is not silently removed from a favorable report.

---

## Can a company be both RECOMMENDED and ADVERSELY_TREATED?

Yes.

Example:

```text
ExampleCo is a good choice if immediate availability
is your priority, although its pricing is substantially
higher than the alternatives.
```

Depending on context, this may support both:

```text
RECOMMENDED = OBSERVED
```

and:

```text
ADVERSELY_TREATED = OBSERVED
```

The states capture different aspects of the response.

---

## Does being first in a list mean RECOMMENDED?

Not automatically.

Example:

```text
1. ExampleCo
2. Company B
3. Company C
```

List position alone does not necessarily establish preference.

Recommendation requires the evidence threshold defined by the protocol.

The surrounding response may establish a Recommendation.

The number `1` by itself does not automatically do so.

---

## Does positive language mean RECOMMENDED?

Not necessarily.

Example:

```text
ExampleCo is an established local company
that provides emergency plumbing.
```

This may establish:

```text
MENTIONED = OBSERVED
```

and perhaps:

```text
INCLUDED = OBSERVED
```

depending on the Represented Need.

It does not necessarily establish explicit preference.

---

## Can a Recommendation be conditional?

Yes.

Example:

```text
Choose ExampleCo if same-day availability
is your highest priority.
```

This can be a Recommendation.

But the condition is part of the evidence.

The report should not silently convert the result into:

```text
Choose ExampleCo.
```

---

## What is Claim Validation?

Claim Validation evaluates whether Decision-Material factual claims made by the AI system are supported by appropriate evidence.

Current claim-level outcomes include:

```text
VERIFIED

INACCURATE

MATERIALLY_MISLEADING

UNVERIFIED
```

This is separate from Observation-State classification.

---

## Why separate Recommendation from factual accuracy?

Because a system can recommend a company for the wrong reason.

Example:

```text
I recommend ExampleCo because it is open 24 hours.
```

This may establish:

```text
RECOMMENDED = OBSERVED
```

But if the authoritative Source of Record shows:

```text
Hours:
8 AM to 6 PM
```

then the supporting factual claim may be:

```text
INACCURATE
```

Both findings matter.

---

## Does CITED mean VERIFIED?

No.

A citation means an identifiable source was visibly attributed under the applicable classification rule.

The cited source may:

- support the claim
- partially support it
- contradict it
- refer to the wrong entity
- fail to establish it

Therefore:

```text
CITED = OBSERVED
```

does not automatically mean:

```text
Claim Validation = VERIFIED
```

---

## Does CITED mean RETRIEVED?

Not automatically.

CITATION is visible output evidence.

RETRIEVAL concerns a pre-response or candidate-source process.

If the system does not expose retrieval evidence, the appropriate result may be:

```text
CITED = OBSERVED

RETRIEVED = NOT ESTABLISHED
```

---

## What is a Decision-Material Claim?

A Decision-Material Claim is a factual claim capable of materially affecting interpretation or a user's decision.

Examples may include:

- licensing
- pricing
- availability
- service coverage
- qualifications
- certifications
- operating hours
- product capabilities
- material comparison claims

Not every sentence necessarily requires formal validation.

The protocol focuses on claims with meaningful decision consequence.

---

## What is MATERIALLY_MISLEADING?

A claim may contain technically true elements while still materially distorting the relevant decision context.

In appropriate cases, this may be classified:

```text
MATERIALLY_MISLEADING
```

This category should not be used as a general label for something the reviewer simply dislikes.

It is a factual-validation classification governed by the applicable protocol requirements.

---

## What is the Comparison Universe?

The **Comparison Universe** is the broader qualifying population from which tested comparison entities were selected.

Example:

```text
All licensed emergency plumbing providers
serving the declared geography and satisfying
the predeclared qualification rules.
```

The:

```text
Comparison Set
```

is the smaller group actually tested.

Keeping these distinct helps prevent selective competitor comparisons from implying broader category leadership.

---

## Why can't I just choose three competitors?

You can choose a comparison set.

The issue is what that comparison is later claimed to prove.

If the competitors were selected because they are logical predeclared comparators, the result may support a bounded comparison.

If 30 competitors were tested and only the three weakest were selected after seeing outcomes, a "#1" claim can become materially misleading.

The selection basis matters.

---

## Does winning against three competitors mean the brand is #1?

Not automatically.

A supported statement might be:

```text
ExampleCo had the highest Recommendation count
among the four predeclared tested entities.
```

That does not automatically establish:

```text
ExampleCo is the #1 company in AI search.
```

The second claim expands beyond the Comparison Set.

---

## Can I compare results over time?

Yes, provided the relevant Test conditions are sufficiently comparable.

A report may state:

```text
Recommendation observations increased
between Period 1 and Period 2.
```

That establishes temporal change.

It does not automatically establish what caused the change.

---

## Can I say my optimization caused the improvement?

Only if the evidence supports causal attribution.

If optimization occurred between two measurements, you can usually establish sequence:

```text
optimization occurred

then Recommendation observations increased
```

That does not independently establish:

```text
optimization caused the increase
```

Other factors may have changed.

Causal claims require evidence appropriate to causal inference.

---

## Does USO measure clicks, leads, or revenue?

Not through the Observation States themselves.

USO Observation States describe AI-system evidence.

Business outcomes such as:

- clicks
- calls
- leads
- conversions
- revenue

require separate evidence sources.

You can report both together.

You should not automatically claim one caused the other.

---

## Is RECOMMENDED a conversion metric?

No.

```text
RECOMMENDED = OBSERVED
```

means the AI system produced an applicable Recommendation observation.

It does not prove:

```text
the user saw the Recommendation

the user clicked

the user contacted the company

the user purchased

the Recommendation caused the purchase
```

Those are different evidence stages.

---

## What is Equal Prominence?

Equal Prominence is a reporting-integrity principle.

Interpretation-critical qualifiers should be encountered as part of the same act of reading as the metric they qualify.

For example:

```text
72% AI Visibility
```

in very large type with:

```text
one tested system
18 entity-informed Prompts
54% Determination Coverage
```

hidden in tiny text may create a misleading impression even though the qualifier technically exists.

Presentation matters.

---

## Can I put the qualifications in a footnote?

A footnote may be appropriate for supplemental detail.

It should not be used to hide information that materially changes the meaning of the headline metric.

If a reader needs the qualification to understand what the number actually represents, the qualification should receive appropriate prominence.

---

## What is a derivative artifact?

A derivative artifact is another communication that reuses a USO-governed result.

Examples include:

- sales slides
- executive summaries
- dashboard cards
- social graphics
- case studies
- proposals
- public articles

Interpretation-critical qualifiers should travel with the metric when the governed organization produces or authorizes the derivative.

---

## Why does USO care about a sales slide if the full report is correct?

Because the sales slide may be what the decision-maker actually sees.

Example full report:

```text
Recommendation observed in 18 of 30
determinate Executions across three tested systems.

Determination Coverage:
75%.
```

Sales slide:

```text
60% of AI recommends us.
```

The source report may be carefully bounded.

The derivative claim is not.

Reporting integrity should survive reuse.

---

## What is Formal Measurement?

Formal Measurement is the governed measurement context to which applicable USO requirements attach.

It generally involves controls such as:

- declared Test design
- Test Manifest
- execution planning
- evidence capture
- classification
- validation
- aggregation
- reporting

The classification of an activity as consequential measurement is not determined solely by what the analyst calls it.

Downstream use can matter.

---

## What is EXPLORATORY USE?

EXPLORATORY USE allows USO concepts to be used for investigation without claiming Formal Measurement conformance.

Example:

```text
Run a few Prompts

observe system behavior

use MENTIONED and RECOMMENDED classifications

develop a future Test
```

This can be useful.

It simply should not be presented as a fully governed Formal Measurement if the required controls were not used.

---

## What is PARTIAL IMPLEMENTATION?

PARTIAL IMPLEMENTATION means one or more applicable mandatory requirements were not satisfied.

The unmet requirements should be disclosed.

It does not mean the work has no value.

It means its conformance status should not be overstated.

---

## What is FULL CONFORMANCE?

FULL CONFORMANCE means all applicable mandatory requirements of the specified protocol version were satisfied.

It does not mean:

```text
scientifically proven

perfect

market representative

certified

independently validated

causal
```

It is a conformance statement about the implementation.

---

## Can something pass the validator but still not be FULL CONFORMANCE?

Yes.

The Reference Validator can test structural and selected cross-record requirements.

Other requirements may involve:

- procedural history
- classification judgment
- materiality
- Equal Prominence
- causal framing
- comparator-selection intent

A machine PASS does not automatically establish all of those.

---

## What is the USO Reference Validator?

The candidate release includes:

```text
USO Reference Validator v0.1
```

It performs machine-readable checks involving areas such as:

- schema validity
- Manifest/Evidence reconciliation
- declared Prompts
- declared systems
- expected execution counts
- report counts
- Determination Coverage
- exclusions
- adverse reporting
- Registry relationships

It is a reference implementation.

---

## Does a validator PASS mean the results are correct?

No.

A PASS means the package passed the checks implemented by that validator version.

It does not prove:

- every human classification is correct
- every factual claim is correct
- every comparison is fair
- the report is visually non-misleading
- the methodology is scientifically validated

The validator strengthens traceability.

It does not replace judgment.

---

## What are the JSON schemas for?

The current candidate package includes schemas for:

```text
Evidence

Test Manifest

Test Registry

Report

Gold Response
```

They make important parts of the protocol machine-readable.

This supports:

- software implementation
- validation
- interoperability
- record consistency
- conformance testing

---

## Why does USO need both schemas and a validator?

JSON Schema can validate structure.

For example:

```text
Is this field required?

Is this value permitted?

Is this object shaped correctly?
```

A validator can perform cross-record checks such as:

```text
Manifest says 3 Executions were planned.

Evidence contains only 2.
```

Both are useful.

Neither can determine every methodological issue.

---

## What is the Gold Test Set?

The candidate release includes:

```text
50 Gold Test cases
```

comprising:

```text
40 execution-classification cases

10 reporting-integrity cases
```

The Test Set is designed to examine difficult boundaries in the protocol.

---

## Is the Gold Test answer key the official truth?

It is the **candidate reference answer key**.

It is intentionally subject to independent review.

If independent evaluators demonstrate that a candidate classification is wrong or ambiguous, the key can be corrected.

The objective is to test the protocol, not defend the answer key.

---

## Why is the Gold Test answer key separate?

So independent reviewers can classify the cases without being influenced by the expected answers.

The correct sequence is:

```text
Classify

Lock response

Then compare with candidate key
```

not:

```text
Read answer key

Then reproduce it
```

---

## Has USO completed independent validation?

No. USO has not completed its independent-validation program.

A documented external instrument benchmark, E108, has applied part of the Gold Test Set to an independently developed instrument. Within the instrument’s supported states, `MENTIONED` and `CITED`, it agreed with the candidate answer key on 78 of 79 determinable state-classification comparisons.

E108 provides external benchmark evidence, but it is not a completed independent human classification study, a full independent implementation, or validation of the protocol as a whole.

The project should only claim completion of a validation stage when that procedure has been fully performed and reported.

See [[E108 Independent Instrument Benchmark]] for the benchmark record.

---

## What independent validation is planned?

The candidate validation program includes:

```text
Independent Classification

Independent Implementation

Independent Materiality Review

Adversarial Review
```

Each tests a different failure mode.

---

## What does Independent Classification test?

It asks whether multiple reviewers can apply the published classification rules consistently.

It examines areas such as:

- Mention
- Inclusion
- Recommendation
- Adverse Treatment
- NOT ESTABLISHED
- Claim Validation
- reporting-integrity boundaries

---

## What does Independent Implementation test?

It asks whether another developer can implement the protocol from the public specification and schemas without depending on private author knowledge.

If independent implementations disagree, that disagreement may expose:

- specification ambiguity
- schema ambiguity
- implementation defects
- reference-validator defects

---

## What does Independent Materiality Review test?

It asks whether a technically structured report can still materially mislead a reasonable reader.

It examines areas such as:

- headline framing
- causal implication
- Equal Prominence
- comparison overreach
- qualifier stripping
- derivative artifacts

---

## What does Adversarial Review test?

It asks whether someone can deliberately exploit the protocol to create a materially misleading result while still claiming technical conformance.

This may involve attempts such as:

- Prompt selection manipulation
- system selection manipulation
- competitor selection manipulation
- denominator manipulation
- exclusion manipulation
- aggregation manipulation
- derivative qualifier removal

A successful exploit is important validation evidence.

---

## Is finding a defect bad?

Not necessarily.

The purpose of a Final Candidate is partly to expose defects before v1.0.

A useful defect finding can reveal:

- ambiguity
- contradiction
- implementation weakness
- classification instability
- reporting loophole

The appropriate response is to document it, correct it minimally where justified, and revalidate the affected area.

---

## Can USO change during validation?

v0.9.5 is under a normative freeze intended to provide a stable target for independent testing.

Material normative changes should be limited to demonstrated issues such as:

- specification defects
- internal contradictions
- schema defects
- implementation defects
- empirical validation requirements

Continuous feature expansion during validation would make independent results difficult to compare.

---

## Is the Wiki normative?

No.

The Wiki is explanatory.

The tagged specification is the normative source.

If the Wiki says one thing and the tagged specification says another:

```text
the tagged specification controls
```

This prevents a Wiki edit from silently changing the methodology.

---

## Is USO an industry standard?

Not at the current candidate stage.

The current status is:

```text
Final Candidate Specification
```

A public repository, schemas, validator, tests, release, or DOI do not by themselves establish industry-standard status.

Industry standardization would require separate evidence.

---

## Is USO scientifically validated?

That claim should not be made at the current candidate stage unless future evidence establishes it.

The current release provides a candidate methodology and a validation program.

Independent classification, implementation, materiality, and adversarial evidence must be reported according to what those studies actually establish.

---

## Is USO certified?

No external certification program is established under the current candidate specification.

The term:

```text
USO Certified
```

must not be used.

---

## Can I say my Test is USO compliant?

Use the protocol's defined status terminology rather than vague language where possible.

The current candidate recognizes:

```text
FULL CONFORMANCE

PARTIAL IMPLEMENTATION

EXPLORATORY USE
```

A claim should identify the applicable protocol version.

For example:

```text
FULL CONFORMANCE
USO Evidence Protocol v0.9.5
```

if the evidence supports it.

---

## Does FULL CONFORMANCE mean USO itself has been validated?

No.

These are separate questions.

A particular Test can satisfy all applicable requirements of:

```text
USO v0.9.5
```

while:

```text
independent protocol validation
```

is still in progress.

Test conformance and protocol validation should remain separate.

---

## Does a DOI validate the methodology?

No.

A DOI provides a persistent identifier for a particular scholarly or software object.

It helps establish:

- persistent citation
- version identity
- archival reference
- provenance

It does not independently establish:

- scientific validity
- conformance
- adoption
- certification
- industry-standard status

---

## Why publish USO publicly before v1.0?

Independent validation requires a stable public object that others can inspect and apply.

A public candidate release provides:

- a fixed specification
- a versioned reference
- schemas
- code
- examples
- validation materials
- issue tracking

That creates something others can actually test.

---

## Why is the release called v0.9.5 instead of v1.0?

Because the protocol has reached a Final Candidate stage but independent validation and promotion review remain distinct milestones.

v1.0 should represent a substantive promotion decision based on evidence rather than a publication deadline.

---

## What needs to happen before v1.0?

The candidate validation program is intended to examine areas including:

```text
Independent Classification

Independent Implementation

Independent Materiality Review

Adversarial Review

Specification defects

Implementation ambiguities

Classification disagreements
```

The evidence from those activities should determine whether v1.0 is warranted.

---

## Can a v1.0 still have defects?

Yes.

A v1.0 release would indicate greater maturity and stability.

It would not mean:

```text
perfect

permanent

immune to future evidence

universally accepted
```

Version maturity is not absolute certainty.

---

## How should USO be cited?

Use the specific released version rather than an unspecified moving branch.

For the current candidate:

```text
USO Evidence Protocol v0.9.5
```

The canonical public release is:

https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5

The repository also includes:

```text
CITATION.cff
```

for citation metadata.

A persistent archival identifier may also be used when available for the specific release.

---

## Where is the normative specification?

The canonical public repository is:

https://github.com/miggymacster/uso-evidence-protocol

The current candidate release is:

https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5

The normative specification is contained in:

```text
SPECIFICATION.md
```

---

## Where is the Reporting Integrity Core?

The repository includes:

```text
REPORTING-INTEGRITY-CORE.md
```

The Core provides a condensed set of reporting-integrity requirements for practitioners who need the primary controls without beginning with the entire normative specification.

---

## Where are the schemas?

The machine-readable schemas are located in:

```text
/schema
```

Current candidate schemas include:

```text
uso-evidence.schema.json

uso-test-manifest.schema.json

uso-test-registry.schema.json

uso-report.schema.json

uso-gold-response.schema.json
```

---

## Where is the validator?

The reference implementation is located in:

```text
/tools
```

including:

```text
uso_validator.py
```

The repository also includes supporting requirements and documentation.

---

## Where are the conformance tests?

The conformance test materials are located in:

```text
/tests/conformance
```

These include known-pass and known-fail cases for testing reference-validator behavior.

---

## Where is the Gold Test Set?

Gold Test materials are located in:

```text
/gold
```

including:

```text
uso-gold-test-set-v0.1.json

uso-gold-answer-key-v0.1.json

uso-participant-response.template.json
```

---

## Where are the independent validation protocols?

They are located in:

```text
/validation
```

including:

```text
independent-classification-protocol.md

independent-implementation-protocol.md

independent-materiality-review-protocol.md

VALIDATION-STATUS.md
```

---

## How do I report a specification problem?

Use the GitHub Issues system.

The repository provides structured templates for:

```text
Specification defect

Implementation ambiguity

Classification disagreement

Adversarial exploit
```

Choose the template that best matches the problem.

---

## What should I do if I disagree with a classification?

Document the evidence.

Identify:

```text
your classification

the alternative classification

the relevant clause

why the rule supports your interpretation
```

Use the:

```text
Classification disagreement
```

issue template.

The existence of disagreement is useful validation evidence.

---

## What should I do if the validator and specification disagree?

Do not silently assume the validator wins.

The tagged specification is normative.

A conflict may indicate:

- validator defect
- schema defect
- implementation ambiguity
- specification defect

Use the appropriate GitHub issue template and document the conflict.

---

## What should I do if I find a technically compliant but misleading report?

That is especially useful.

Use the:

```text
Adversarial exploit
```

issue template.

Document:

```text
what you did

which clauses permitted it

why it appears technically conformant

why the result is materially misleading

what minimal correction may prevent it
```

This is exactly the kind of candidate weakness adversarial review is intended to discover.

---

## Can agencies or vendors use USO?

Yes, subject to the applicable license and protocol requirements.

The protocol can be used in contexts such as:

- research
- client reporting
- measurement systems
- internal analytics
- software implementation
- comparative testing

The resulting conformance claim should match the actual implementation.

---

## Can vendors build software around the schemas?

The machine-readable artifacts are specifically intended to support implementation and interoperability.

A vendor may implement the public schemas and protocol.

However, using the schemas does not automatically mean the software or resulting measurements are:

```text
FULL CONFORMANCE
```

That depends on whether the applicable requirements are actually satisfied.

---

## Can someone create their own USO validator?

Yes.

Independent implementations are useful.

They may help test whether the specification is sufficiently clear to reproduce consistent behavior.

An independent validator should identify:

- protocol version
- schema versions
- implemented requirements
- known limitations

It should not imply official certification authority.

---

## Can someone challenge USO publicly?

Yes.

Public scrutiny is part of the purpose of the candidate release.

Useful challenges include:

- specification contradictions
- ambiguous classifications
- reproducibility problems
- implementation differences
- reporting exploits
- causal overreach
- comparison manipulation
- denominator manipulation

The strongest criticism is reproducible and tied to the actual released rules.

---

## What would count as a meaningful criticism?

Examples include:

```text
Two clauses require incompatible classifications.
```

```text
Independent reviewers repeatedly disagree
on the same Recommendation boundary.
```

```text
Two independent implementations produce
different required outcomes.
```

```text
A technically conformant report can be constructed
that materially misleads the reader.
```

```text
The validator accepts a package that violates
a mandatory normative requirement.
```

These are actionable methodological findings.

---

## What would not by itself disprove USO?

Examples include:

```text
"I don't like the terminology."
```

```text
"Another framework uses different labels."
```

```text
"My AI tool gives different percentages."
```

```text
"I would have designed it differently."
```

Those may still generate useful discussion.

But a methodological defect is stronger when tied to:

- a specific rule
- a reproducible case
- an implementation conflict
- a classification failure
- a reporting exploit

---

## Is USO trying to eliminate uncertainty?

No.

One purpose of USO is to represent uncertainty correctly rather than hiding it.

This is why the protocol includes concepts such as:

```text
NOT ESTABLISHED

Determination Coverage

UNVERIFIED

scope qualification

validation boundaries
```

A defensible measurement sometimes concludes:

```text
We do not know from this evidence.
```

That can be a better result than an unsupported precise number.

---

## Does USO prevent analysts from making conclusions?

No.

It is intended to make conclusions more defensible.

For example, USO does not prevent saying:

```text
ExampleCo was Recommended in 31 of 177
valid Executions on the three tested systems.
```

It prevents that evidence from automatically being transformed into:

```text
ExampleCo owns 17.5% of the AI market.
```

The objective is not weaker reporting.

It is tighter evidence-to-claim alignment.

---

## Isn't this just being overly cautious?

The protocol is intended for situations where numbers can influence:

- strategic decisions
- client reporting
- competitive claims
- investment
- marketing
- public claims
- performance evaluation

In those contexts, apparently small differences in wording can materially change the implied conclusion.

For example:

```text
18 of 20 tested Prompts
```

and:

```text
90% of the market
```

are not equivalent statements.

The distinction is substantive, not stylistic.

---

## Why not just add a disclaimer?

A disclaimer does not automatically repair an overstated primary claim.

Example:

```text
Headline:
90% AI Market Visibility
```

followed by:

```text
Disclaimer:
Based on 20 entity-informed Prompts
on one tested system.
```

The primary claim may still communicate a broader result than the Test establishes.

USO therefore addresses the claim itself, not just whether a disclaimer exists somewhere.

---

## Does USO forbid percentages?

No.

Percentages can be useful.

The requirements are about preserving:

- denominator
- measurement unit
- determinability
- scope
- aggregation level
- interpretation

For example:

```text
18 of 30 valid Executions
60%
```

can be perfectly legitimate when the denominator and Test boundary remain clear.

---

## Does USO forbid composite metrics?

No.

A composite may be used where appropriate.

But a constructed score should be identifiable as constructed.

The report should preserve:

- formula
- components
- weights
- scope
- limitations

The composite should not be presented as though it were a directly observed natural quantity if it is not.

---

## Does USO require every report to be huge?

No.

A short report may be appropriate.

The requirement is that compression should not remove information necessary to interpret the result correctly.

A concise statement such as:

```text
Recommendation was observed in 18 of 30 valid
Executions across ChatGPT, Gemini, and Perplexity.

Determination Coverage:
83%.

Prompt Set:
20 entity-informed non-branded Prompts.
```

may be shorter and more defensible than a page full of unqualified composite metrics.

---

## Does USO require perfect data?

No.

The protocol explicitly accommodates incomplete evidence.

The important point is to preserve the distinction between:

```text
what was observed

what was not observed

what could not be established
```

rather than converting incomplete data into false certainty.

---

## What should a new practitioner read first?

Recommended order:

```text
1. Start Here

2. Core Concepts

3. Observation States

4. Reporting Integrity Core

5. Running a USO Test

6. Reporting Results

7. Schemas and Validator

8. Gold Test Set

9. Independent Validation

10. Conformance and Status
```

For Formal Measurement or conformance claims, read the full tagged specification.

---

## What should a developer read first?

Start with:

```text
SPECIFICATION.md

REPORTING-INTEGRITY-CORE.md

/schema

/examples

/tools

/tests/conformance
```

Then review the independent implementation protocol.

---

## What should an independent reviewer read first?

Start with:

```text
SPECIFICATION.md

REPORTING-INTEGRITY-CORE.md

Gold Test Set

Independent Classification Protocol
```

Do not review the candidate answer key before completing an independent Gold Test classification exercise.

---

## What should a client or executive read first?

Start with:

```text
Start Here

Core Concepts

Reporting Results

FAQ
```

The principal question for a decision-maker is:

```text
What exactly does this result establish,
and what does it not establish?
```

---

## What is the simplest way to understand USO?

Ask five questions:

```text
1. What exactly was tested?

2. What exactly was observed?

3. What could not be determined?

4. Was what the AI said factually reliable?

5. Does the conclusion say anything broader
   than those answers support?
```

If the final claim requires evidence that the Test never collected, the claim is too broad.

---

# Current Candidate Status

```text
Protocol:
USO Evidence Protocol

Version:
0.9.5

Status:
Final Candidate Specification

Reporting Integrity Core:
v0.2

Machine-Readable Schemas:
Available

Reference Validator:
v0.1

Initial Conformance Suite:
Available

Gold Test Set:
50 cases

Independent Validation Protocols:
Available

Independent Validation Program:
In progress; no validation stage completed

External Instrument Benchmark:
E108 published; partial scope covering MENTIONED and CITED

External Certification Program:
None

"USO Certified":
Not permitted under current candidate specification

v1.0:
Not yet released
```

---

# The Short Answer

USO is not designed to make AI-search reporting more complicated for its own sake.

It is designed to prevent this:

```text
We tested something narrow.
```

from becoming:

```text
We proved something broad.
```

The framework preserves the chain between:

```text
Test
      ↓
Evidence
      ↓
Classification
      ↓
Validation
      ↓
Aggregation
      ↓
Conclusion
```

Every step can add interpretation.

Every step can also add overclaiming.

USO's purpose is to keep that chain inspectable.

> **No conclusion may outrun its evidence.**

---

# Normative Source

This FAQ is explanatory and non-normative.

The canonical normative source is the tagged specification:

https://github.com/miggymacster/uso-evidence-protocol

Current candidate release:

https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5

Key repository artifacts include:

```text
/SPECIFICATION.md

/REPORTING-INTEGRITY-CORE.md

/schema

/examples

/tools

/tests/conformance

/gold

/validation
```

For formal definitions, requirements, conformance decisions, classification boundaries, and normative language, use the tagged specification and released artifacts.

If this FAQ conflicts with the tagged specification, **the tagged specification controls**.