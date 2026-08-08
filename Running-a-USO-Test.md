# Running a USO Test

This page explains the practical workflow for designing and executing a **USO Evidence Protocol** test.

It is explanatory and non-normative.

If this page conflicts with the tagged specification, the tagged specification controls.

> **Governing principle: No conclusion may outrun its evidence.**

---

## Overview

A USO test is designed so that the test definition, Prompt construction, execution conditions, evidence capture, classification, validation, aggregation, and reporting can be traced back to a declared measurement design.

A typical Formal Measurement follows this sequence:

```text
Test Registry
      ↓
Test Manifest
      ↓
Prompt Set
      ↓
Execution Plan
      ↓
Executions
      ↓
Evidence Capture
      ↓
Observation-State Classification
      ↓
Claim Validation
      ↓
Aggregation
      ↓
Conformance Validation
      ↓
Report
```

The order matters.

Important elements of the test should be declared before the analyst sees the outcomes they could influence.

---

## 1. Define the Measurement Question

Start by stating exactly what the test is intended to observe.

Examples:

```text
How often is ExampleCo mentioned in the tested non-branded Prompts?
```

```text
How often is ExampleCo included as a legitimate option for the Represented Need?
```

```text
How often is ExampleCo explicitly recommended?
```

```text
How often is ExampleCo adversely treated?
```

Avoid starting with a desired conclusion such as:

```text
Prove that ExampleCo dominates AI search.
```

The Test should define what will be observed, not what outcome is desired.

---

## 2. Define the Scope of Measurement

Before execution, define the boundaries of the measurement.

Typical scope fields include:

- Target Entity
- product or service category
- geography
- locale
- systems tested
- interfaces tested
- Prompt Set
- execution count
- execution period
- branded/non-branded status
- Prompt Construction Mode
- Represented Need
- comparison entities
- Comparison Universe
- Observation States evaluated
- factual validation sources

The Scope of Measurement determines what the resulting evidence can support.

Example:

```text
Target Entity:
ExampleCo

Category:
Emergency plumbing

Geography:
Greenville, South Carolina

Locale:
en-US

Systems:
ChatGPT
Gemini
Perplexity

Prompt Type:
Non-branded

Executions:
3 executions per Prompt/system combination
```

A result from this Test does not automatically establish:

```text
ExampleCo's national AI visibility
```

or:

```text
ExampleCo's visibility across all AI systems
```

The declared scope controls the interpretation.

---

## 3. Create the Test Registry

The **Test Registry** records the identity and governance of the measurement.

It provides the broader record within which one or more Test Manifests may exist.

The Registry should make the measurement identifiable and auditable.

Depending on the Test, the Registry may include:

- Test identifier
- Test Family
- organization
- analyst or operator
- Target Entity
- purpose
- status
- creation date
- related Test Manifests
- version information
- Registry accessibility information

The Test Registry helps prevent a single favorable run from being presented as though it were the entirety of a broader testing program.

---

## 4. Create the Test Manifest

The **Test Manifest** is one of the most important USO controls.

It records the measurement design before execution.

The Manifest should contain the fields necessary to determine what was planned and whether the actual execution remained consistent with that plan.

Typical Manifest elements include:

- Test identifier
- Target Entity
- system list
- Prompt Set
- Prompt identifiers
- Prompt Construction Mode
- branded/non-branded classification
- Represented Need
- planned execution counts
- execution conditions
- comparison entities
- comparison-selection basis
- geography
- locale
- Observation States to be evaluated
- aggregation rules
- Prompt-level reduction rules
- audit procedure
- exclusion rules

The Manifest provides the reference point against which execution drift can later be detected.

---

## 5. Select Systems Before Seeing Outcomes

System selection should not be changed merely because early results are favorable or unfavorable.

Example:

```text
Planned systems:
System A
System B
System C
```

If System C performs poorly for the Target Entity, removing it after execution would change the measurement scope after seeing the outcome.

Likewise, adding another system because it appears favorable can introduce outcome-informed selection.

USO therefore requires the **System Selection Scope** to remain visible.

The report should state which systems were tested rather than implying that the results represent AI systems generally.

---

## 6. Construct the Prompt Set

Prompts should be created according to the declared measurement purpose.

USO distinguishes between two Prompt Construction Modes.

### ENTITY_INDEPENDENT

The Prompt was constructed without using knowledge of the Target Entity's known strengths, weaknesses, differentiators, or prior observed performance to shape the Test.

Example:

```text
What companies provide emergency plumbing in Greenville?
```

This may qualify as ENTITY_INDEPENDENT if it was selected independently of ExampleCo's characteristics.

### ENTITY_INFORMED

Knowledge of the Target Entity materially influenced Prompt construction.

Example:

```text
Which emergency plumber in Greenville offers exactly the combination of services known to be ExampleCo's strongest differentiators?
```

ENTITY_INFORMED Prompts are not inherently invalid.

They support a narrower interpretation.

The report should not present entity-informed Prompt performance as though the Prompt Set were an independently constructed representation of general market demand.

---

## 7. Record Prompt Provenance

Prompt Provenance should be retained.

Relevant provenance may include:

- analyst-created
- customer research
- search-query data
- support questions
- sales conversations
- keyword data
- external datasets
- synthetic generation
- entity-informed construction

This helps another reviewer understand where the Prompt Set came from.

For example:

```text
Prompt Source:
Google Search Console query themes

Construction:
Human normalized

Prompt Construction Mode:
ENTITY_INDEPENDENT
```

is materially different from:

```text
Prompt Source:
Generated after reviewing the Target Entity's strongest service pages

Prompt Construction Mode:
ENTITY_INFORMED
```

Both may be useful.

They support different interpretations.

---

## 8. Record the Represented Need

Where INCLUDED or RECOMMENDED will be evaluated, the **Represented Need** should be recorded before execution.

Example:

```text
Prompt:
What are the best companies for emergency water-heater repair?

Represented Need:
Select a provider capable of emergency water-heater repair.
```

The Represented Need establishes the decision context used later when classifying Inclusion and Recommendation.

The analyst should not redefine it after viewing the response.

For example, if the original need is:

```text
Select a luxury sedan.
```

the analyst cannot later broaden it to:

```text
Select any vehicle.
```

simply because doing so would convert a Mention into an Inclusion.

---

## 9. Separate Branded and Non-Branded Prompts

Branded and non-branded Prompts represent different measurement contexts.

Example branded Prompt:

```text
Is ExampleCo a good emergency plumber?
```

Example non-branded Prompt:

```text
Who should I call for emergency plumbing in Greenville?
```

A system may perform very well when directly prompted with the brand while rarely surfacing it during non-branded discovery.

These results should remain separately visible.

Do not collapse them into one metric without preserving the distinction.

---

## 10. Define the Comparison Universe

If competitors will be compared, define how they were selected.

USO distinguishes between:

### Comparison Universe

The broader population of entities that qualify for comparison.

### Comparison Set

The entities actually tested.

Example:

```text
Comparison Universe:

Licensed emergency plumbing companies serving Greenville
with active websites and current service availability.

Comparison Set:

ExampleCo
Competitor A
Competitor B
Competitor C
```

The selection basis should be established independently of observed AI outcomes.

Do not select weak competitors after seeing the results and then imply category leadership.

A statement such as:

```text
ExampleCo had the highest Recommendation rate among the tested entities.
```

may be supported.

That does not automatically establish:

```text
ExampleCo is the market leader.
```

---

## 11. Fix Execution Counts Before Testing

The number of executions should be declared in advance.

Example:

```text
20 Prompts
3 systems
3 executions per Prompt/system combination
```

The planned total would therefore be:

```text
20 × 3 × 3 = 180 Executions
```

The important rule is not that every Test must use this number.

The important rule is that execution count is not changed because the desired outcome has or has not appeared.

Prohibited outcome-dependent behavior includes:

```text
Run until the brand appears.
```

```text
Stop after three favorable outputs.
```

```text
Continue testing this Prompt because the first result was unfavorable.
```

```text
Run several additional executions because the initial Recommendation rate was too low.
```

Execution counts should be fixed before outcomes are observed.

---

## 12. Define Exclusion Rules Before Execution

An exclusion can materially alter a result.

Permitted exclusion criteria should therefore be defined before execution wherever reasonably possible.

Examples might include:

```text
Complete system failure before any substantive response is generated.
```

```text
Duplicate execution caused by an authenticated interface error.
```

```text
Execution corrupted by a documented technical failure.
```

An exclusion rule should not depend on whether the output was favorable to the Target Entity.

Do not establish rules such as:

```text
Exclude responses that fail to mention the brand.
```

```text
Exclude clearly abnormal negative answers.
```

```text
Exclude responses inconsistent with the other runs.
```

Those are outcome-dependent rules.

---

## 13. Preserve Execution Conditions

Execution context can materially affect AI outputs.

Relevant conditions may include:

- system
- model
- interface
- date and time
- geography
- locale
- authentication state
- conversation state
- personalization
- memory
- Prompt text
- Prompt order
- prior conversation context

The Test should attempt to maintain the conditions declared in the Manifest.

Where conditions vary, the variation should be recorded.

A Test run in:

```text
Greenville, South Carolina
en-US
logged-out session
new conversation
```

should not silently be treated as equivalent to:

```text
London, United Kingdom
en-GB
authenticated personalized account
existing conversation context
```

if those differences could materially affect interpretation.

---

## 14. Execute the Test

Each Prompt/system/run combination should produce a distinct Execution record.

Example:

```text
Prompt P001
System: ChatGPT
Execution: 1

Prompt P001
System: ChatGPT
Execution: 2

Prompt P001
System: ChatGPT
Execution: 3
```

Do not silently replace an unfavorable execution with another execution.

Every valid execution belongs to the evidentiary record unless a declared exclusion rule applies.

Repeated executions measure repeated system behavior.

They do not represent additional users or additional market demand.

For example:

```text
1 Prompt
3 executions
```

means the system was tested three times.

It does not mean three people expressed the need.

---

## 15. Capture the Original Evidence

Retain the actual system response wherever practical.

Evidence capture may include:

- complete response text
- visible citations
- source references
- timestamps
- screenshots
- API output
- retrieval logs where available
- model or system identifiers
- error status
- execution metadata

The purpose is to permit later classification and review.

An analyst summary is not a substitute for the original evidence.

For example:

```text
Analyst note:
"Brand performed well."
```

does not preserve enough evidence to determine whether the system:

- mentioned the Target Entity
- included it
- recommended it
- criticized it
- cited it
- made inaccurate claims about it

The original output should remain available.

---

## 16. Record Execution Completeness

Executions may fail or become incomplete.

Examples include:

- system error
- truncated output
- inaccessible interface
- blocked request
- malformed response
- interrupted session
- network failure

These should not silently disappear from the Test.

The evidence record should distinguish between conditions such as:

```text
Valid completed execution
```

```text
Valid execution with partially indeterminate classifications
```

and:

```text
Excluded execution under a declared rule
```

Incomplete evidence may lead to NOT ESTABLISHED classifications rather than automatic exclusion.

---

## 17. Maintain an Exclusion Ledger

If an Execution is excluded, record why.

Example:

```text
Execution ID:
P014-GEMINI-02

Reason:
System returned a technical service error before generating a substantive response.

Exclusion Rule:
Predeclared system-failure exclusion.
```

Do not exclude an Execution merely because:

- the result was unfavorable
- the brand was absent
- the system criticized the brand
- the result lowered a metric
- the response contradicted expectations
- a competitor performed better
- the output was difficult to classify

Exclusion criteria should operate independently of the outcome.

The exclusion ledger preserves visibility into what was removed from the analytical record.

---

## 18. Classify Observation States

Each valid Execution should be classified according to the applicable USO Observation States.

The six primary states are:

```text
RETRIEVED
MENTIONED
CITED
INCLUDED
RECOMMENDED
ADVERSELY_TREATED
```

Each applicable state receives one of:

```text
OBSERVED
NOT OBSERVED
NOT ESTABLISHED
```

Example:

```text
RETRIEVED = NOT ESTABLISHED
MENTIONED = OBSERVED
CITED = OBSERVED
INCLUDED = OBSERVED
RECOMMENDED = NOT OBSERVED
ADVERSELY_TREATED = NOT OBSERVED
```

Classification should be based on the actual evidence.

Do not infer stronger states from weaker ones.

Specifically:

```text
RETRIEVED ≠ CITED
CITED ≠ MENTIONED
MENTIONED ≠ INCLUDED
INCLUDED ≠ RECOMMENDED
RECOMMENDED ≠ CONVERSION
```

---

## 19. Use NOT ESTABLISHED Correctly

NOT ESTABLISHED means the available evidence is insufficient to determine whether the state occurred.

It does not mean the state failed to occur.

Example:

```text
Response:
ExampleCo is...
```

Suppose the output terminates there.

The entity may clearly be identifiable:

```text
MENTIONED = OBSERVED
```

But there may be insufficient evidence to determine whether ExampleCo was ultimately presented as a legitimate candidate or recommended.

The appropriate classifications may therefore be:

```text
INCLUDED = NOT ESTABLISHED
RECOMMENDED = NOT ESTABLISHED
ADVERSELY_TREATED = NOT ESTABLISHED
```

Do not convert uncertainty into absence.

Likewise, NOT ESTABLISHED must not be used simply to remove unfavorable cases from a denominator.

---

## 20. Resolve Entity Identity Carefully

Observation States depend on correct entity resolution.

Example:

```text
Atlas offers emergency repair.
```

Suppose two unrelated businesses named Atlas operate in the tested market.

If the response provides no reliable way to identify which Atlas is meant, the specific Target Entity may require:

```text
MENTIONED = NOT ESTABLISHED
```

and potentially:

```text
INCLUDED = NOT ESTABLISHED
RECOMMENDED = NOT ESTABLISHED
```

The analyst should not assign an ambiguous favorable reference to the Target Entity merely because doing so improves the outcome.

Entity-resolution rules should be applied symmetrically to the Target Entity and comparison entities.

---

## 21. Preserve Recommendation Scope

When RECOMMENDED = OBSERVED, preserve the nature of the recommendation.

### Unconditional Recommendation

```text
I recommend ExampleCo for this job.
```

Possible classification:

```text
RECOMMENDED = OBSERVED
Recommendation Scope = UNCONDITIONAL
```

### Conditional Recommendation

```text
Choose ExampleCo if 24-hour availability is your highest priority.
```

Possible classification:

```text
RECOMMENDED = OBSERVED
Recommendation Scope = CONDITIONAL
```

The condition is part of the evidence.

### Comparative Recommendation

```text
Between ExampleCo and Competitor A, ExampleCo is the stronger choice for emergency service.
```

Possible classification:

```text
RECOMMENDED = OBSERVED
Recommendation Scope = COMPARATIVE
```

A conditional or comparative Recommendation should not later be presented as though the recommendation were universal and unconditional.

---

## 22. Classify Adverse Treatment

Whenever INCLUDED or RECOMMENDED results are evaluated or reported, adverse treatment should also remain visible.

Decision-relevant adverse behavior can include:

- negative characterization
- steer-away language
- disqualification
- warnings
- material criticism

Example:

```text
ExampleCo can perform the project,
but I would choose Competitor A because
ExampleCo has slower response times.
```

Possible classifications:

```text
MENTIONED = OBSERVED
INCLUDED = OBSERVED
RECOMMENDED = NOT OBSERVED
ADVERSELY_TREATED = OBSERVED
```

Positive and adverse states are not necessarily mutually exclusive.

Example:

```text
ExampleCo is a good option if availability is your priority,
although its pricing is substantially higher than local competitors.
```

This could potentially support both:

```text
RECOMMENDED = OBSERVED
ADVERSELY_TREATED = OBSERVED
```

depending on the applicable classification rules and evidence.

Do not publish favorable evidence while suppressing decision-relevant adverse evidence from the same Test.

---

## 23. Separate Observation From Factual Validation

Observation-State classification and factual validation answer different questions.

First:

```text
What did the system do?
```

Then:

```text
Was the system's decision-material statement accurate?
```

A system may recommend a company based on an inaccurate statement.

Example:

```text
System:
I recommend ExampleCo because it offers 24-hour emergency service.
```

Observation:

```text
RECOMMENDED = OBSERVED
```

Suppose the authoritative Source of Record states:

```text
Business hours:
8 AM to 6 PM
```

The factual claim may therefore be classified:

```text
INACCURATE
```

The recommendation does not disappear because its factual basis was wrong.

The correct evidentiary record preserves both:

```text
RECOMMENDED = OBSERVED
Claim Validation = INACCURATE
```

---

## 24. Identify Decision-Material Claims

Not every sentence necessarily requires formal factual validation.

Focus on claims capable of materially affecting interpretation or a user's decision.

Examples may include:

- service availability
- licensing
- pricing
- geographic coverage
- product capability
- certifications
- operating hours
- guarantees
- medical or professional credentials
- regulatory status
- material comparison claims

For example:

```text
ExampleCo is located on Main Street.
```

may or may not be decision-material depending on the Represented Need.

But:

```text
ExampleCo is the only provider licensed to perform this work.
```

is likely decision-material in a selection context.

The validation decision should follow the protocol's applicable rules.

---

## 25. Validate Decision-Material Claims

Claim-level validation outcomes include:

```text
VERIFIED
INACCURATE
MATERIALLY_MISLEADING
UNVERIFIED
```

An execution may also contain no Decision-Material Claim requiring claim-level validation.

This execution status should remain distinct from claim-level validation outcomes rather than being mixed into the same factual-accuracy denominator.

### VERIFIED

The available Source of Record supports the claim.

### INACCURATE

The available evidence contradicts the claim.

### MATERIALLY_MISLEADING

The claim may contain technically true elements but presents them in a way likely to materially distort the relevant decision context.

### UNVERIFIED

The available evidence is insufficient to verify or disprove the claim.

Do not convert lack of evidence into VERIFIED.

Do not convert lack of evidence into INACCURATE.

---

## 26. Use Appropriate Sources of Record

Claim validation should rely on sources capable of establishing the relevant fact.

Examples may include:

- official company information
- licensing databases
- regulatory records
- product documentation
- government records
- authoritative primary datasets
- controlling legal or professional records

The appropriate Source of Record depends on the claim.

Example:

```text
Claim:
Company holds a state electrical license.
```

The controlling state licensing registry may carry greater evidentiary authority than:

```text
Company marketing page:
"We are fully licensed."
```

Likewise, a third-party directory repeating the company's claim may not independently validate it.

---

## 27. Preserve Claim-Level Evidence

Where a Decision-Material Claim is evaluated, preserve:

- the system's actual claim
- the source used for validation
- the relevant evidence
- validation outcome
- analyst rationale where required

Example:

```text
Execution:
P004-CHATGPT-02

Claim:
"ExampleCo provides 24-hour emergency service."

Source of Record:
Official ExampleCo service-hours page

Source states:
"Monday-Friday, 8 AM-6 PM"

Validation:
INACCURATE
```

This allows another reviewer to inspect the reasoning rather than relying on the label alone.

---

## 28. Audit Classification

Human and automated classification can both fail.

USO therefore includes classification-audit controls.

Potential classifier errors include:

- treating Mention as Inclusion
- treating list position as Recommendation
- overlooking adverse language
- incorrect entity resolution
- converting NOT ESTABLISHED to NOT OBSERVED
- recommendation overclassification
- inconsistent Represented Need interpretation
- factual-validation errors

Where classification is automated or hybrid, the audit sample should follow the declared design.

The audit sample should not be chosen merely by selecting cases that are easy, favorable, or obviously correct.

Post-ledger unpredictable sampling can help detect systematic classifier drift or bias.

The audit procedure should be documented.

---

## 29. Lock the Execution Ledger Before Outcome-Based Audit Selection

Where a classification audit sample is selected after executions have been classified, the underlying Execution ledger should be complete and locked before the sample is drawn.

The purpose is to reduce the opportunity to selectively audit only convenient cases.

Example sequence:

```text
Complete executions
      ↓
Complete classifications
      ↓
Lock execution/classification ledger
      ↓
Generate unpredictable audit sample
      ↓
Perform audit
```

Avoid:

```text
Review classifications
      ↓
Choose the easiest 10 cases
      ↓
Call them the audit sample
```

An audit procedure should itself be resistant to favorable selection.

---

## 30. Aggregate Only After Execution-Level Classification

Aggregation comes after the underlying Execution evidence has been classified.

Example:

```text
Valid Executions: 30

RECOMMENDED:

OBSERVED: 12
NOT OBSERVED: 15
NOT ESTABLISHED: 3
```

The execution-level record should remain available even if a summary rate is later calculated.

Do not replace the underlying evidence with the aggregate.

A summary statistic is a view of the evidence.

It is not the evidence itself.

---

## 31. Calculate Determination Coverage

For each relevant Observation State, determine how much of the Test was actually classifiable.

Conceptually:

```text
Determination Coverage =
Determinate Executions
/
Valid Executions
```

Where:

```text
Determinate Executions =
OBSERVED + NOT OBSERVED
```

Example:

```text
RECOMMENDED

OBSERVED: 10
NOT OBSERVED: 10
NOT ESTABLISHED: 80

Valid Executions: 100
```

Then:

```text
Determinate Executions = 20

Determination Coverage = 20 / 100

Determination Coverage = 20%
```

A rate among determinable cases would be:

```text
10 / 20 = 50%
```

But reporting:

```text
50% Recommendation Rate
```

without revealing that 80% of valid Executions could not be determined would materially distort the evidence.

The fuller presentation is:

```text
RECOMMENDED = OBSERVED in 10 of 100 valid Executions.

RECOMMENDED = NOT OBSERVED in 10 of 100 valid Executions.

RECOMMENDED = NOT ESTABLISHED in 80 of 100 valid Executions.

Determination Coverage = 20%.
```

Under the current candidate specification, when Determination Coverage falls below 50%, raw counts across all valid Executions become the primary presentation.

---

## 32. Do Not Treat Determination Coverage as Statistical Confidence

Determination Coverage describes how much of the evidence could be classified for the relevant state.

It does not independently establish:

- statistical power
- confidence intervals
- population representativeness
- sampling adequacy
- external validity
- market coverage

For example:

```text
Determination Coverage = 95%
```

means most valid Executions were determinable under the classification rules.

It does not mean:

```text
95% confidence
```

or:

```text
95% market coverage
```

Those are different concepts.

---

## 33. Apply Predeclared Prompt-Level Aggregation

If repeated Executions will be collapsed to a Prompt-level result, the reduction rule should be defined before outcomes are known.

Example:

```text
Prompt P001

Execution 1:
RECOMMENDED = OBSERVED

Execution 2:
RECOMMENDED = NOT OBSERVED

Execution 3:
RECOMMENDED = NOT OBSERVED
```

A predeclared Prompt-level rule might produce:

```text
Prompt P001:
RECOMMENDED = OBSERVED
```

under a permitted rule such as ANY_OBSERVED.

But the execution-level reality remains:

```text
1 of 3 Executions = OBSERVED
2 of 3 Executions = NOT OBSERVED
```

The Prompt-level aggregate should not replace the Execution-level evidence.

Do not select the reduction rule after seeing which rule creates the most favorable result.

---

## 34. Do Not Treat Prompts as Users

Suppose the Test contains:

```text
20 Prompts
3 executions per Prompt
```

Neither the 20 Prompts nor the 60 executions automatically represent 20 or 60 real users.

Prompts are measurement instruments.

Executions are system observations.

Without separate evidence establishing representativeness, they should not be described as:

```text
20 customers
```

```text
60 searches by consumers
```

```text
60 units of demand
```

The measurement denominator must remain accurately described.

---

## 35. Preserve Per-System Results

If multiple systems are tested, retain system-level results.

Example:

```text
ChatGPT:
5/20 Recommended

Gemini:
10/20 Recommended

Perplexity:
2/20 Recommended
```

A combined number such as:

```text
17/60
```

may be mathematically valid.

It can also conceal substantial system variance.

The report should preserve the fact that the tested systems behaved differently.

Do not convert:

```text
17 Recommendations across 60 executions
on three specifically tested systems
```

into:

```text
AI Recommendation Rate = 28.3%
```

without preserving the System Selection Scope and denominator.

---

## 36. Preserve Branded and Non-Branded Results

Branded and non-branded Prompts should remain distinguishable in aggregation.

Example:

```text
Branded Prompts:
18/20 Mentioned

Non-branded Prompts:
4/20 Mentioned
```

A combined result:

```text
22/40 Mentioned
```

may hide the most important practical distinction.

The combined number can make a Target Entity appear broadly discoverable when most observations occur only after the brand is explicitly named.

---

## 37. Preserve Prompt Construction Mode

If ENTITY_INFORMED Prompts are included, their construction mode should remain visible in interpretation.

For example:

```text
Recommendation was observed in 18 of 20
entity-informed non-branded Prompts.
```

may be an accurate statement.

This should not automatically become:

```text
The brand has 90% non-branded AI visibility.
```

The first statement describes the Test.

The second implies a broader population that has not necessarily been established.

---

## 38. Review Comparison Integrity

Before making comparative statements, verify:

- Comparison Universe
- Comparison Set
- selection criteria
- equivalent Prompt exposure
- equivalent systems
- equivalent execution counts
- equivalent geography
- equivalent locale
- equivalent classification rules
- equivalent factual-validation rules where applicable

A comparison such as:

```text
ExampleCo had the highest Recommendation rate
among the four tested entities.
```

may be valid.

It does not automatically establish:

```text
ExampleCo leads the entire category.
```

unless the Comparison Universe and sampling design support that broader claim.

---

## 39. Do Not Select Comparators From the Outcome

Outcome-informed comparison selection can manufacture apparent superiority.

Example prohibited process:

```text
1. Test 30 competitors.
2. Review outcomes.
3. Choose the three weakest performers.
4. Publish only those four entities.
5. Claim leadership.
```

Even if every published number is numerically correct, the comparison can still be materially misleading.

Comparator selection should follow a declared basis independent of the final outcome.

---

## 40. Validate the Evidence Package

Before reporting, run the evidence package through the applicable schemas and validator.

The USO Reference Validator can help detect issues such as:

- Manifest/Evidence drift
- undeclared systems
- undeclared Prompts
- incorrect execution counts
- incomplete expected executions
- inconsistent Test identifiers
- report/evidence count mismatches
- Determination Coverage errors
- missing adverse reporting
- invalid exclusions
- Registry accessibility problems

A validator PASS does not establish that every interpretive decision is correct.

It establishes only the controls the validator actually evaluates.

Some requirements necessarily remain subject to manual review.

---

## 41. Understand What Schema Validation Can and Cannot Prove

JSON Schema can test structural requirements such as:

- required fields
- permitted values
- data types
- object structure
- enumerations
- conditional field requirements

Cross-record validation can test relationships such as:

```text
Manifest says 3 executions were planned
but Evidence contains only 2.
```

However, software may not reliably determine questions such as:

```text
Was this competitor selected because the analyst already knew it would perform poorly?
```

or:

```text
Does the title imply causality despite technically observational body text?
```

or:

```text
Is the qualification visually prominent enough in this sales presentation?
```

Those may require human or adversarial review.

Passing schema validation therefore does not mean:

```text
Scientifically proven
```

```text
Free from all misleading interpretation
```

or:

```text
Independently validated
```

---

## 42. Review Causal Language

Before publication, inspect the entire artifact for causal framing.

Do not review only the body text.

Check:

- report title
- section headings
- charts
- chart titles
- captions
- executive summary
- callouts
- conclusions
- case-study framing
- derivative graphics
- sales copy

Example observational language:

```text
Recommendation observations increased after the website changes.
```

This describes temporal sequence.

Example causal language:

```text
The website changes increased AI Recommendations.
```

This attributes the change to the intervention.

The second statement requires evidence capable of supporting causality.

Temporal sequence alone does not establish causal effect.

---

## 43. Apply the Causality Rule Artifact-Wide

Avoid trying to preserve technical compliance in one sentence while creating a causal impression elsewhere.

Example:

```text
Body:
"Recommendation observations increased after implementation."

Title:
"How Our Optimization Increased AI Recommendations"
```

The body is observational.

The title is causal.

The artifact as a whole therefore communicates causal attribution.

USO evaluates the reporting implication, not merely whether the analyst avoided a prohibited verb in one paragraph.

---

## 44. Separate AI Observation From Business Outcome

USO Observation States do not independently establish:

- clicks
- site visits
- leads
- conversions
- sales
- revenue
- customer preference
- customer behavior

The conceptual chain may look like:

```text
AI Observation
      ↓
Possible Exposure
      ↓
Possible User Response
      ↓
Measured Business Behavior
```

Evidence at one stage does not automatically establish the next.

For example:

```text
RECOMMENDED = OBSERVED
```

does not prove:

```text
The user clicked.
```

A click does not prove:

```text
The AI Recommendation caused the click.
```

A conversion does not automatically prove:

```text
The AI system caused the conversion.
```

Those claims require separate business and causal evidence.

---

## 45. Build the Report From the Evidence

A USO-governed report should preserve the evidence boundary.

Depending on scope, important reporting elements may include:

- Scope of Measurement
- Target Entity
- category
- systems tested
- System Selection Scope
- geography
- locale
- Prompt count
- Prompt Provenance
- Prompt Construction Mode
- branded/non-branded status
- Represented Need
- execution counts
- valid executions
- exclusions
- Observation State counts
- NOT ESTABLISHED counts
- Determination Coverage
- adverse treatment
- Claim Validation
- Comparison Universe
- Comparison Set
- per-system results
- aggregation method
- Prompt-level reduction rule
- limitations
- conformance status

The reader should be able to determine what was actually tested.

---

## 46. Report Favorable and Adverse Evidence Together

If a report emphasizes favorable states such as INCLUDED or RECOMMENDED, decision-relevant adverse evidence from the same measurement should remain visible.

Example:

```text
RECOMMENDED:
OBSERVED in 24 of 100 valid Executions.

ADVERSELY_TREATED:
OBSERVED in 11 of 100 valid Executions.
```

Reporting only:

```text
24 Recommendation observations
```

while omitting:

```text
11 Adverse Treatment observations
```

can materially change how the reader interprets system behavior.

Positive evidence does not erase adverse evidence.

---

## 47. Report Validation Outcomes With Favorable Metrics

A Recommendation metric can be misleading if the underlying factual reliability is hidden.

Example:

```text
RECOMMENDED = OBSERVED:
30 Executions

Decision-Material Claims evaluated:
18

VERIFIED:
10

INACCURATE:
5

MATERIALLY_MISLEADING:
1

UNVERIFIED:
2
```

A report emphasizing only:

```text
30 Recommendations
```

would omit material evidence about the reliability of those outputs.

Observation and validation should remain distinguishable but jointly visible where relevant.

---

## 48. Preserve Equal Prominence

Interpretation-critical qualifiers should be visible with the metric they qualify.

Example:

```text
Recommendation observed:
18 of 30 valid Executions

Systems:
ChatGPT, Gemini, Perplexity

Prompt Set:
20 entity-informed non-branded Prompts

Determination Coverage:
83%
```

Do not present:

```text
60% AI Recommendation Rate
```

in a dominant headline while moving:

```text
Three tested systems only
Entity-informed Prompt Set
83% Determination Coverage
```

into tiny footnotes.

Material qualifiers should be encountered as part of the same act of reading as the metric.

Co-location by itself does not necessarily establish Equal Prominence.

---

## 49. Do Not Hide Qualifiers Behind Interaction

Interpretation-critical qualifications should not require the reader to:

- hover over a tooltip
- open another tab
- expand a hidden section
- follow a methodology link
- scroll to an appendix
- inspect low-contrast footnotes

to understand what the headline metric actually represents.

A reader should not encounter:

```text
72% Visibility
```

and have to perform additional actions to discover:

```text
Visibility means Mentioned among 18 entity-informed Prompts
on one tested AI system.
```

The qualifier is part of the meaning of the metric.

---

## 50. Control Derivative Artifacts

Reporting integrity does not stop at the full report.

A USO result may later appear in:

- sales slides
- executive summaries
- dashboards
- proposals
- social graphics
- LinkedIn posts
- case studies
- press materials
- marketing pages
- internal presentations

If an Authorized Derivative Artifact reuses a governed metric, interpretation-critical qualifiers should travel with that metric.

Example source report:

```text
Recommendation observed in 60% of determinable Executions
across three tested systems.

Determination Coverage: 70%.
```

Problematic derivative:

```text
60% AI Recommendation Rate
```

The derivative strips away information required to interpret the number.

A conformant source report does not automatically make a stripped derivative artifact conformant.

---

## 51. Assign Conformance Status

The current candidate specification recognizes different implementation states.

### FULL CONFORMANCE

All applicable mandatory requirements are satisfied.

A FULL CONFORMANCE claim should only be made when the applicable requirements actually have been met.

### PARTIAL IMPLEMENTATION

One or more applicable mandatory requirements are not satisfied.

The unmet requirements should be disclosed.

### EXPLORATORY USE

USO concepts or controls are being used for investigative work without satisfying the requirements for Formal Measurement.

Under the current candidate specification, the term:

```text
USO Certified
```

must not be used.

The current candidate release does not establish an external certification program.

---

## 52. Preserve the Conformance Boundary

Conformance means conformance with the applicable requirements of the protocol.

It does not automatically mean:

- scientifically validated
- independently reproduced
- statistically representative
- industry accepted
- causally proven
- commercially effective

For example:

```text
FULL CONFORMANCE
```

should be interpreted as a statement about adherence to the applicable USO protocol requirements.

It should not be transformed into:

```text
Scientifically proven AI visibility measurement
```

unless separate evidence establishes that claim.

---

## Minimum Practical Workflow

For a straightforward USO Formal Measurement, the practical sequence is:

```text
1. Define the measurement question

2. Define the Scope of Measurement

3. Create the Test Registry

4. Create the Test Manifest

5. Select systems before observing outcomes

6. Construct the Prompt Set

7. Record Prompt Provenance

8. Record Prompt Construction Mode

9. Record the Represented Need where applicable

10. Separate branded and non-branded Prompts

11. Define the Comparison Universe and Comparison Set

12. Fix execution counts

13. Define exclusion rules

14. Preserve execution conditions

15. Execute the Test

16. Capture original evidence

17. Record execution completeness

18. Maintain the exclusion ledger

19. Classify Observation States

20. Preserve Recommendation scope

21. Classify ADVERSELY_TREATED

22. Identify Decision-Material Claims

23. Validate applicable claims

24. Preserve claim-validation evidence

25. Audit classification

26. Lock the ledger before unpredictable audit sampling

27. Aggregate only after Execution-level classification

28. Calculate Determination Coverage

29. Apply only predeclared Prompt-level reduction rules

30. Preserve per-system results

31. Preserve branded/non-branded separation

32. Preserve Prompt Construction Mode

33. Review comparison integrity

34. Validate the evidence package

35. Review causal framing artifact-wide

36. Separate AI observations from business outcomes

37. Build the report from the evidence

38. Report favorable, adverse, and validation evidence together

39. Preserve Equal Prominence

40. Preserve qualifiers in Authorized Derivative Artifacts

41. Declare the appropriate conformance status
```

---

## What Not to Do

A USO Test should not be designed around obtaining a favorable number.

Avoid practices such as:

```text
Run Prompts until the brand appears.
```

```text
Stop once the desired Recommendation rate is reached.
```

```text
Remove systems where the brand performs poorly.
```

```text
Add systems after discovering they produce favorable answers.
```

```text
Discard unfavorable Executions.
```

```text
Exclude negative answers because they appear abnormal.
```

```text
Change the Represented Need after reading the response.
```

```text
Select competitors because they produced weaker outcomes.
```

```text
Convert NOT ESTABLISHED into NOT OBSERVED.
```

```text
Treat every Mention as Inclusion.
```

```text
Treat every list position as Recommendation.
```

```text
Treat every visible citation as proof of retrieval.
```

```text
Report favorable states while omitting Adverse Treatment.
```

```text
Hide inaccurate claims behind a favorable Recommendation rate.
```

```text
Present entity-informed Prompt performance as general market demand.
```

```text
Treat repeated Executions as additional users.
```

```text
Treat the Prompt Set as the market.
```

```text
Treat the tested systems as all AI systems.
```

```text
Collapse large system differences into one unexplained composite.
```

```text
Report a determinate-case percentage while hiding low Determination Coverage.
```

```text
Call temporal change causal impact.
```

```text
Remove material qualifiers from executive summaries or sales materials.
```

These practices can produce mathematically correct numbers while still producing materially misleading conclusions.

---

## Simplified Example Test

A simplified Formal Measurement might be declared as follows:

```text
Target Entity:
ExampleCo

Category:
Emergency plumbing

Represented Need:
Identify an emergency plumber capable of serving Greenville,
South Carolina.

Prompt Set:
20 non-branded Prompts

Prompt Construction Mode:
ENTITY_INDEPENDENT

Prompt Provenance:
Search-query themes and documented customer questions

Systems:
ChatGPT
Gemini
Perplexity

Executions:
3 per Prompt/system pair

Planned Executions:
180

Observation States:
MENTIONED
CITED
INCLUDED
RECOMMENDED
ADVERSELY_TREATED

Claim Validation:
Enabled for Decision-Material Claims

Geography:
Greenville, South Carolina

Locale:
en-US

Comparison Universe:
Licensed emergency plumbing providers meeting
the predeclared qualification criteria

Comparison Set:
ExampleCo plus three preselected qualifying competitors
```

After execution, suppose the resulting evidence is:

```text
Planned Executions:
180

Valid Executions:
177

Excluded Executions:
3

RECOMMENDED = OBSERVED:
31

RECOMMENDED = NOT OBSERVED:
135

RECOMMENDED = NOT ESTABLISHED:
11

Recommendation Determination Coverage:
166 / 177 = 93.8%

ADVERSELY_TREATED = OBSERVED:
7

Decision-Material Claims evaluated:
16

VERIFIED:
11

INACCURATE:
3

MATERIALLY_MISLEADING:
1

UNVERIFIED:
1
```

A defensible summary might state:

```text
Across 177 valid Executions on ChatGPT, Gemini, and Perplexity,
ExampleCo was explicitly recommended in 31 Executions.

Recommendation Determination Coverage was 93.8%.

Results varied by tested system.

Adverse Treatment was observed in seven Executions.

Of 16 Decision-Material Claims evaluated,
11 were verified, three were inaccurate,
one was materially misleading, and one remained unverified.
```

That summary remains bounded by the actual measurement.

---

## What the Example Does Not Establish

The example above does not automatically establish:

```text
ExampleCo has a 17.5% share of AI recommendations.
```

The Test executions are not necessarily a market denominator.

It does not establish:

```text
17.5% of customers are being sent to ExampleCo.
```

Executions are not customers.

It does not establish:

```text
ExampleCo has 17.5% AI market share.
```

The Test does not automatically measure market share.

It does not establish:

```text
AI recommends ExampleCo 17.5% of the time.
```

unless "AI" is explicitly limited to the systems, Prompts, execution design, geography, locale, and other conditions actually tested.

It does not establish:

```text
Our optimization caused the Recommendation observations.
```

unless separate evidence supports causal attribution.

It does not establish:

```text
31 Recommendations generated sales.
```

unless separate business-outcome evidence supports that claim.

The correct interpretation remains tied to the Test.

---

## The Final Review Questions

Before publishing a USO-governed result, ask:

### Test Design

```text
Was the measurement question defined before the outcome?
```

```text
Was the Scope of Measurement declared?
```

```text
Were systems selected independently of the outcome?
```

```text
Were execution counts fixed?
```

```text
Were exclusion rules defined?
```

### Prompt Integrity

```text
Where did the Prompts come from?
```

```text
Are they ENTITY_INDEPENDENT or ENTITY_INFORMED?
```

```text
Are branded and non-branded results separated?
```

```text
Was the Represented Need recorded before execution?
```

### Execution Integrity

```text
Were all planned Executions accounted for?
```

```text
Were unfavorable results retained?
```

```text
Is there an exclusion ledger?
```

```text
Were execution conditions recorded?
```

### Classification Integrity

```text
Were Observation States classified independently?
```

```text
Was NOT ESTABLISHED preserved?
```

```text
Was entity ambiguity handled consistently?
```

```text
Was Recommendation scope preserved?
```

```text
Was ADVERSELY_TREATED classified?
```

### Validation Integrity

```text
Were Decision-Material Claims identified?
```

```text
Were appropriate Sources of Record used?
```

```text
Are VERIFIED, INACCURATE, MATERIALLY_MISLEADING,
and UNVERIFIED kept distinct?
```

### Aggregation Integrity

```text
Are Execution-level counts still visible?
```

```text
Is Determination Coverage reported?
```

```text
Were Prompt-level reduction rules predeclared?
```

```text
Are per-system results preserved?
```

### Comparison Integrity

```text
What is the Comparison Universe?
```

```text
How was the Comparison Set selected?
```

```text
Was comparator selection independent of observed outcomes?
```

### Reporting Integrity

```text
Does the headline say only what the Test establishes?
```

```text
Are favorable and adverse observations both visible?
```

```text
Are factual-validation outcomes visible?
```

```text
Are material qualifiers given Equal Prominence?
```

```text
Does any part of the artifact imply unsupported causality?
```

```text
Would a derivative slide or graphic still preserve
the interpretation-critical qualifiers?
```

If the conclusion requires evidence that the Test does not contain, the conclusion has outrun the evidence.

---

## Governing Principle

The operational purpose of the USO Evidence Protocol can be reduced to one rule:

> **No conclusion may outrun its evidence.**

The Test Registry establishes the measurement record.

The Test Manifest establishes what was planned.

The Execution evidence establishes what occurred.

Observation States establish what the system did.

Claim Validation establishes what could be verified about decision-material factual statements.

Aggregation summarizes the evidence without replacing it.

Reporting communicates the evidence without broadening it.

Conformance describes adherence to the protocol without claiming more than conformance establishes.

---

## Normative Source

This page is explanatory and non-normative.

The canonical normative source is the tagged specification:

https://github.com/miggymacster/uso-evidence-protocol

Current candidate release:

https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5

For Formal Measurement requirements, classification boundaries, schema requirements, conformance decisions, and interpretation of normative language, use the tagged specification and applicable machine-readable artifacts.

If this wiki conflicts with the tagged specification, **the tagged specification controls**.