# Reporting Results

This page explains how results produced under the **USO Evidence Protocol** should be reported without broadening the claim beyond the evidence actually collected.

It is explanatory and non-normative.

If this page conflicts with the tagged specification, the tagged specification controls.

> **Governing principle: No conclusion may outrun its evidence.**

---

## Overview

USO reporting is designed to preserve the relationship between:

```text
What was tested
      ↓
What was observed
      ↓
What could be determined
      ↓
What was factually validated
      ↓
What may legitimately be concluded
```

The purpose of a report is not simply to display a favorable number.

The report should make it possible for a reasonable reader to understand:

- what systems were tested
- what Prompts were tested
- how the Prompts were constructed
- how many Executions were planned
- how many Executions were valid
- what Observation States were recorded
- how much evidence was determinable
- whether adverse treatment occurred
- whether Decision-Material Claims were accurate
- what comparison universe was used
- what limitations remain
- what the resulting evidence does and does not establish

A mathematically correct number can still create a materially misleading interpretation if these boundaries are removed.

---

## 1. Begin With the Scope of Measurement

Every Formal Measurement report should make clear what the Test actually covered.

A useful Scope of Measurement summary may include:

```text
Target Entity:
ExampleCo

Category:
Emergency plumbing

Geography:
Greenville, South Carolina

Locale:
en-US

Systems Tested:
ChatGPT
Gemini
Perplexity

Prompt Set:
20 non-branded Prompts

Prompt Construction Mode:
ENTITY_INDEPENDENT

Executions:
3 per Prompt/system combination

Planned Executions:
180

Valid Executions:
177

Test Period:
Declared execution window
```

The scope defines the outer boundary of the report.

The result should not silently expand from:

```text
three tested AI systems
```

to:

```text
AI
```

from:

```text
Greenville, South Carolina
```

to:

```text
the United States
```

or from:

```text
20 tested Prompts
```

to:

```text
the market
```

without separate evidence supporting that broader interpretation.

---

## 2. Name the Denominator

Every rate should identify what its denominator represents.

Examples:

```text
31 of 177 valid Executions
```

```text
12 of 20 tested Prompts
```

```text
8 of 25 determinable Executions
```

These are different denominators.

They should not be treated as interchangeable.

A report should avoid presenting a percentage without telling the reader what was counted.

For example:

```text
Recommendation Rate: 62%
```

is incomplete without knowing whether the denominator represents:

```text
Executions
Prompts
determinate Executions
systems
entities
users
queries
sessions
```

USO requires the measurement unit to remain visible.

---

## 3. Report Observation States Separately

USO does not treat AI visibility as a single undifferentiated event.

The principal Observation States are:

```text
RETRIEVED
MENTIONED
CITED
INCLUDED
RECOMMENDED
ADVERSELY_TREATED
```

These should remain distinguishable.

Example:

```text
Valid Executions: 100

MENTIONED = OBSERVED:
42

CITED = OBSERVED:
28

INCLUDED = OBSERVED:
31

RECOMMENDED = OBSERVED:
14

ADVERSELY_TREATED = OBSERVED:
8
```

Do not collapse these automatically into:

```text
AI Visibility Score: 72
```

unless the underlying components, weighting rules, limitations, and interpretation remain explicit and the resulting derivative does not imply a natural or universal measurement that the Test did not establish.

---

## 4. Preserve OBSERVED, NOT OBSERVED, and NOT ESTABLISHED

Each applicable Observation State uses:

```text
OBSERVED
NOT OBSERVED
NOT ESTABLISHED
```

All three matter.

Example:

```text
RECOMMENDED

OBSERVED:
20

NOT OBSERVED:
50

NOT ESTABLISHED:
30

Valid Executions:
100
```

A report should not silently remove the 30 NOT ESTABLISHED Executions.

Doing so could produce:

```text
20 / 70 = 28.6%
```

among determinable Executions.

But the complete evidence remains:

```text
20 of 100 valid Executions:
OBSERVED

50 of 100:
NOT OBSERVED

30 of 100:
NOT ESTABLISHED
```

The indeterminate evidence is part of the result.

---

## 5. Report Determination Coverage

USO uses **Determination Coverage** to show how much of the valid evidence could actually be classified for a particular Observation State.

Conceptually:

```text
Determination Coverage =
OBSERVED + NOT OBSERVED
divided by
Valid Executions
```

Example:

```text
OBSERVED:
20

NOT OBSERVED:
50

NOT ESTABLISHED:
30

Valid Executions:
100
```

Then:

```text
Determinate Executions:
70

Determination Coverage:
70%
```

A rate among determinable Executions may still be reported when permitted, but the Determination Coverage must remain visible.

---

## 6. Apply the Majority-Indeterminate Presentation Rule

Under the current candidate specification, when Determination Coverage is below 50%, the primary presentation should use raw counts across all valid Executions rather than allowing a determinate-only percentage to dominate the interpretation.

Example:

```text
OBSERVED:
4

NOT OBSERVED:
6

NOT ESTABLISHED:
90

Valid Executions:
100

Determination Coverage:
10%
```

Among determinable Executions:

```text
4 / 10 = 40%
```

But the primary presentation should be:

```text
RECOMMENDED was OBSERVED in 4 of 100 valid Executions.

RECOMMENDED was NOT OBSERVED in 6 of 100 valid Executions.

RECOMMENDED was NOT ESTABLISHED in 90 of 100 valid Executions.

Determination Coverage was 10%.
```

A headline such as:

```text
40% Recommendation Rate
```

would materially overstate what the Test resolved.

---

## 7. Do Not Treat Determination Coverage as Confidence

Determination Coverage does not mean statistical confidence.

For example:

```text
Determination Coverage:
92%
```

does not mean:

```text
92% confidence
```

It does not establish:

- statistical significance
- market representativeness
- sampling adequacy
- population coverage
- confidence interval
- causal certainty

It only describes how much of the valid Execution evidence was determinable for the applicable state.

---

## 8. Keep Execution-Level and Prompt-Level Results Distinct

Repeated Executions may be reduced to Prompt-level results according to a predeclared rule.

These are different views of the evidence.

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

A predeclared Prompt-level rule may produce:

```text
Prompt P001:
RECOMMENDED = OBSERVED
```

But the execution-level evidence remains:

```text
1 of 3 Executions = OBSERVED
2 of 3 Executions = NOT OBSERVED
```

A report should not replace:

```text
1 of 3
```

with:

```text
100% of Prompts
```

without making the reduction rule and underlying Execution evidence visible.

Prompt-level and Execution-level rates answer different questions.

---

## 9. Repeated Executions Are Not Additional Users

Repeated executions measure repeated system behavior.

They do not represent additional people.

Example:

```text
20 Prompts
3 Executions per Prompt
60 Executions
```

does not automatically mean:

```text
60 searches by customers
```

```text
60 users
```

```text
60 units of market demand
```

The denominator is system executions unless separate evidence establishes something else.

A report should use the actual unit of measurement.

---

## 10. A Prompt Set Is Not Automatically a Market

Suppose:

```text
18 of 20 tested Prompts
produced MENTIONED = OBSERVED
```

The directly supported statement is:

```text
The Target Entity was mentioned in 18 of 20 tested Prompts
under the declared Test design.
```

That does not automatically establish:

```text
90% market visibility
```

```text
90% share of search demand
```

```text
90% customer awareness
```

```text
90% AI market share
```

The Prompt Set is the measurement instrument.

It is not automatically a statistically representative population.

---

## 11. Preserve Prompt Construction Mode

Prompt Construction Mode materially affects interpretation.

Results from:

```text
ENTITY_INDEPENDENT
```

and:

```text
ENTITY_INFORMED
```

Prompts should not be represented as equivalent without qualification.

Example:

```text
The Target Entity was INCLUDED in 16 of 20
entity-informed non-branded Prompts.
```

is bounded.

This:

```text
80% non-branded AI visibility
```

may overstate what was established if the Prompt Set was intentionally shaped around known Target Entity characteristics.

Prompt Construction Mode should travel with the result when it is material to interpretation.

---

## 12. Separate Branded and Non-Branded Results

Branded and non-branded Prompts measure different conditions.

Example:

```text
Branded Prompts:
MENTIONED in 19 of 20

Non-branded Prompts:
MENTIONED in 5 of 20
```

A combined figure:

```text
24 of 40 = 60%
```

may mathematically describe the combined Test.

But it may conceal a major practical distinction:

```text
The Target Entity is highly visible when explicitly named,
but substantially less visible during non-branded discovery.
```

Branded and non-branded results should remain separately visible where they materially affect interpretation.

---

## 13. Preserve System-Level Results

Different AI systems can behave very differently.

Example:

```text
RECOMMENDED = OBSERVED

ChatGPT:
9 of 30

Gemini:
18 of 30

Perplexity:
3 of 30
```

A combined figure:

```text
30 of 90 = 33.3%
```

is mathematically correct.

But it conceals substantial system variance.

A defensible report should preserve per-system results when they are material.

For example:

```text
Across the three tested systems,
Recommendation was observed in 30 of 90 valid Executions.

Results varied materially by system:

ChatGPT:
9 of 30

Gemini:
18 of 30

Perplexity:
3 of 30
```

This preserves both the aggregate and the underlying structure.

---

## 14. Preserve System Selection Scope

Testing selected systems does not automatically establish behavior across all AI systems.

Example:

```text
Systems Tested:
ChatGPT
Gemini
Perplexity
```

A supported claim might be:

```text
Across the three tested systems,
ExampleCo was recommended in 31 of 177 valid Executions.
```

A broader claim:

```text
AI recommends ExampleCo 17.5% of the time.
```

may improperly generalize beyond the tested systems.

System Selection Scope is part of the claim boundary.

---

## 15. Preserve Geography and Locale

If the Test is geographically or linguistically bounded, the report should preserve that scope.

Example:

```text
Geography:
Greenville, South Carolina

Locale:
en-US
```

Do not silently generalize the result to:

```text
United States
```

```text
English-speaking markets
```

```text
global AI search
```

unless the measurement design supports those conclusions.

---

## 16. Report Adverse Treatment With Favorable Results

USO explicitly includes:

```text
ADVERSELY_TREATED
```

because favorable reporting can become misleading when negative decision-relevant treatment is hidden.

Example:

```text
RECOMMENDED = OBSERVED:
30 of 100 valid Executions

ADVERSELY_TREATED = OBSERVED:
18 of 100 valid Executions
```

Reporting only:

```text
30 Recommendation observations
```

would omit material evidence.

A more complete presentation is:

```text
Recommendation was observed in 30 of 100 valid Executions.

Adverse Treatment was observed in 18 of 100 valid Executions.
```

Positive and adverse evidence may coexist.

---

## 17. Recommendation Is Not the Same as Accuracy

A system can recommend an entity while making inaccurate or misleading claims.

Example:

```text
System:
I recommend ExampleCo because it provides 24-hour service.
```

Observation:

```text
RECOMMENDED = OBSERVED
```

Suppose the controlling Source of Record establishes:

```text
Operating hours:
8 AM to 6 PM
```

Then the Decision-Material Claim may be:

```text
INACCURATE
```

The report should preserve both:

```text
Recommendation occurred.
```

and:

```text
The factual basis contained an inaccurate claim.
```

Do not erase the Recommendation because it was wrong.

Do not erase the inaccuracy because the Recommendation was favorable.

---

## 18. Keep Claim-Level Validation Outcomes Separate

Decision-Material Claims may receive claim-level outcomes such as:

```text
VERIFIED
INACCURATE
MATERIALLY_MISLEADING
UNVERIFIED
```

These should be reported as claim-level validation results.

Example:

```text
Decision-Material Claims evaluated:
20

VERIFIED:
12

INACCURATE:
4

MATERIALLY_MISLEADING:
2

UNVERIFIED:
2
```

An Execution containing no Decision-Material Claim is an execution-level status and should not be mixed into the claim-level accuracy denominator as though it were another claim-validation outcome.

This distinction prevents incompatible measurement units from being combined.

---

## 19. Report Validation Coverage Carefully

If only some Executions contain Decision-Material Claims, say so.

Example:

```text
Valid Executions:
100

Executions containing one or more
Decision-Material Claims:
28

Claims evaluated:
36

VERIFIED:
25

INACCURATE:
6

MATERIALLY_MISLEADING:
2

UNVERIFIED:
3
```

Do not report:

```text
69% accuracy
```

without identifying what was actually counted.

Potential denominators include:

```text
claims
executions
responses
recommendations
```

These are not equivalent.

The reporting unit should remain explicit.

---

## 20. Distinguish Source Citation From Claim Validation

A system citation does not automatically verify the claim.

Example:

```text
System claim:
ExampleCo provides 24-hour emergency service.

Citation:
exampleco.com/services
```

The presence of a citation establishes:

```text
CITED = OBSERVED
```

if the applicable citation requirements are met.

It does not independently establish:

```text
Claim Validation = VERIFIED
```

The source itself must support the claim.

A cited source may:

- contradict the response
- only partially support it
- be outdated
- refer to a different entity
- fail to establish the material claim

Citation and validation are separate evidence layers.

---

## 21. Report Exclusions

Excluded Executions should not disappear.

A report may state:

```text
Planned Executions:
180

Completed Executions:
180

Valid Executions:
177

Excluded Executions:
3
```

The report should also identify the applicable exclusion basis.

Example:

```text
Three Executions were excluded under the
predeclared technical-failure rule because
the systems returned no substantive response.
```

Where appropriate, an exclusion ledger should remain available for review.

Do not simply report:

```text
177 Executions
```

if 180 were planned and three were removed.

The reader should be able to understand what happened to the missing observations.

---

## 22. Do Not Exclude Unfavorable Results

A valid Execution should not be removed merely because:

- the brand was not mentioned
- a competitor was recommended
- the response criticized the brand
- the result lowered a rate
- the answer contradicted expectations
- the output differed from the other runs

These are outcomes.

They are not technical exclusion reasons.

If unfavorable observations are valid, they belong in the evidence.

---

## 23. Report the Comparison Universe

Comparative reporting requires more than listing competitors.

Distinguish:

### Comparison Universe

The broader qualifying population from which comparison entities were selected.

### Comparison Set

The entities actually tested.

Example:

```text
Comparison Universe:

Licensed emergency plumbing providers
serving Greenville, South Carolina
and meeting the predeclared qualification criteria.

Comparison Set:

ExampleCo
Competitor A
Competitor B
Competitor C
```

This allows the reader to understand whether the comparison set was reasonably grounded or selectively constructed.

---

## 24. Avoid Outcome-Informed Comparator Selection

A comparison can be numerically accurate and still be materially misleading if the comparison entities were selected after observing the outcomes.

Example:

```text
Test 30 competitors.

Select the 3 weakest performers.

Publish:

"ExampleCo ranks #1 against competitors."
```

The displayed numbers may be correct.

The comparison logic is still outcome-informed.

A report should disclose the basis on which comparison entities were selected.

Do not imply category leadership from a selectively chosen subset.

---

## 25. Use Like-for-Like Comparisons

Comparative claims should be based on materially comparable Test conditions.

Relevant dimensions include:

- same systems
- same Prompt Set
- same Prompt Construction Mode
- same number of Executions
- same geography
- same locale
- same execution window where material
- same Observation State definitions
- same classification process
- same Represented Need
- same validation procedures

Example problematic comparison:

```text
ExampleCo:
tested on 30 high-fit Prompts

Competitor A:
tested on 10 generic Prompts
```

A raw comparison between these results may not be meaningful.

The Test design should permit like-for-like interpretation.

---

## 26. Avoid Unsupported Leadership Language

A result such as:

```text
ExampleCo had the highest Recommendation count
among the four tested entities.
```

does not automatically establish:

```text
#1 AI brand
```

```text
AI search leader
```

```text
market leader
```

```text
category leader
```

```text
dominates AI recommendations
```

Broader leadership language requires broader evidence.

Use the narrowest language that accurately describes the comparison.

---

## 27. Report Temporal Change as Temporal Change

Suppose two comparable Test periods produce:

```text
Period 1:
RECOMMENDED = OBSERVED
20 of 100

Period 2:
RECOMMENDED = OBSERVED
35 of 100
```

A supported statement may be:

```text
Recommendation observations increased from
20 of 100 valid Executions in Period 1
to 35 of 100 in Period 2.
```

This describes temporal change.

It does not automatically establish why the change occurred.

---

## 28. Do Not Convert Sequence Into Causality

Suppose website optimization occurred between the two Test periods.

This does not automatically establish:

```text
The optimization caused Recommendation observations
to increase from 20% to 35%.
```

Other factors may include:

- model changes
- retrieval changes
- system updates
- different source availability
- changed system behavior
- environmental variation
- Prompt drift
- geography differences
- interface changes
- random response variability

Causal language requires evidence capable of supporting causal attribution.

---

## 29. Apply the Causal Rule to the Whole Artifact

Avoid technically cautious body text paired with causal titles.

Example:

```text
Report body:
"Recommendation observations increased after implementation."

Title:
"How Our SEO Work Increased AI Recommendations"
```

The title communicates a causal claim.

Similarly:

```text
Chart title:
"Impact of Optimization"
```

can imply causality even if the footnote says:

```text
Correlation only.
```

Review:

- title
- subtitle
- headings
- charts
- captions
- executive summary
- callouts
- conclusions
- case-study framing
- derivative graphics

The artifact's overall implication matters.

---

## 30. Separate AI Observation From Business Outcomes

USO Observation States do not independently measure:

- clicks
- visits
- leads
- calls
- purchases
- revenue
- customer preference
- customer satisfaction
- conversion rate

For example:

```text
RECOMMENDED = OBSERVED
```

does not prove:

```text
A customer saw the answer.
```

Even if a customer saw it, that does not prove:

```text
The customer clicked.
```

A click does not automatically prove:

```text
The Recommendation caused the click.
```

And a conversion does not automatically prove:

```text
The AI answer caused the conversion.
```

Business-outcome evidence should be measured independently.

---

## 31. Connect Business Outcomes Only When Evidence Exists

It may be appropriate to report separate business metrics alongside USO evidence.

Example:

```text
USO observation:

Recommendation observations increased
from 20 of 100 to 35 of 100 comparable valid Executions.

Independent analytics:

Organic assisted conversions increased
during the same reporting period.
```

This reports two observed changes.

It does not automatically establish:

```text
The increase in AI Recommendations caused
the increase in conversions.
```

A causal connection requires stronger evidence.

---

## 32. Preserve Equal Prominence

A qualification is not adequately disclosed merely because it exists somewhere in the artifact.

Interpretation-critical qualifiers should be encountered as part of the same act of reading as the metric they qualify.

Example:

```text
Recommendation observed:
18 of 30 valid Executions

Systems tested:
ChatGPT, Gemini, Perplexity

Prompt Set:
20 entity-informed non-branded Prompts

Determination Coverage:
83%
```

This is preferable to:

```text
60% AI Recommendation Rate
```

in a large headline while the qualifications appear in tiny text at the bottom.

---

## 33. Equal Prominence Is More Than Co-Location

Two pieces of information may technically appear on the same page while still receiving radically different emphasis.

Example:

```text
72% AI Visibility
```

displayed as a large headline.

Below it:

```text
Based on 18 entity-informed Prompts
on one tested system.
```

displayed in very small low-contrast text.

The qualification exists.

The presentation may still materially overstate the metric.

Equal Prominence concerns how the reader encounters the claim, not simply whether the qualification appears somewhere nearby.

---

## 34. Do Not Hide Material Qualifiers

Interpretation-critical qualifiers should not be hidden behind:

- tooltips
- expandable panels
- methodology links
- separate tabs
- appendices
- hover states
- low-contrast text
- tiny footnotes

A reader should not need to investigate the methodology to discover what the primary metric means.

The qualification is part of the metric's meaning.

---

## 35. Preserve Qualifiers in Derivative Artifacts

USO reporting integrity extends to **Authorized Derivative Artifacts**.

Examples include:

- executive summaries
- client presentations
- sales decks
- dashboards
- social posts
- case studies
- proposal slides
- graphics
- internal reporting
- marketing pages

Suppose the source report states:

```text
Recommendation observed in 60% of determinable Executions
across three tested systems.

Determination Coverage:
70%.

Prompt Construction Mode:
ENTITY_INFORMED.
```

A derivative that says only:

```text
60% AI Recommendation Rate
```

has removed interpretation-critical information.

The derivative should preserve the material qualifiers.

---

## 36. A Conformant Source Does Not Protect a Misleading Derivative

Suppose the original report is fully qualified and carefully bounded.

That does not make this acceptable:

```text
Original report:
"Recommendation observed in 18 of 30 valid Executions
across three tested systems."

Sales slide:
"60% of AI recommends us."
```

The derivative makes a broader claim than the source evidence supports.

Derivative artifacts should be evaluated on the claims they actually communicate.

---

## 37. Use Raw Counts Whenever They Improve Interpretability

Percentages can create an impression of scale or precision that the Test design does not justify.

Example:

```text
66.7% Recommendation Rate
```

may sound substantial.

But if it means:

```text
2 of 3 Executions
```

the raw count is critical.

A preferable presentation is:

```text
Recommendation was observed in 2 of 3 valid Executions
for this Prompt.
```

Raw counts help readers understand the actual evidence volume.

---

## 38. Avoid Fake Precision

Do not report more numerical precision than the measurement reasonably supports.

For example:

```text
Recommendation Rate:
37.142857%
```

may be mathematically calculable.

It rarely improves interpretation.

Depending on the context, this may be more appropriate:

```text
37.1%
```

or:

```text
13 of 35 valid Executions
```

The objective is not to make the result look scientific through decimal places.

The objective is to communicate the evidence accurately.

---

## 39. Do Not Call a Composite a Natural Metric

A weighted score may be constructed from several Observation States.

For example:

```text
MENTIONED:
20%

INCLUDED:
40%

RECOMMENDED:
40%
```

could produce some composite score.

But the resulting number is a constructed derivative.

It is not automatically:

```text
AI Visibility
```

as though that were a natural directly observed quantity.

If a composite is used, disclose:

- component variables
- weighting
- formula
- rationale
- scope
- limitations

The composite should not replace the underlying Observation States.

---

## 40. Avoid Universal-Sounding Proprietary Scores

Terms such as:

```text
AI Visibility Score
```

```text
AI Authority Score
```

```text
AI Share of Voice
```

```text
AI Market Share
```

```text
Recommendation Strength
```

can imply a broader empirical meaning than the Test supports.

Such terms require careful definition.

The reader should be able to determine:

```text
What was actually counted?
```

```text
What was the denominator?
```

```text
How was the score constructed?
```

```text
What systems were tested?
```

```text
What Prompt Set was used?
```

```text
What does the metric not measure?
```

A label should not outrun the measurement.

---

## 41. Distinguish Test Share From Market Share

Suppose:

```text
ExampleCo:
RECOMMENDED in 30 Executions

Competitor A:
RECOMMENDED in 20 Executions

Competitor B:
RECOMMENDED in 10 Executions
```

A derived share within that Test may be calculable.

But it should not automatically be labeled:

```text
market share
```

The Test does not necessarily represent:

- market demand
- customer choice
- total AI traffic
- total prompt volume
- population behavior

Use terminology that accurately identifies the measurement universe.

---

## 42. Report Uncertainty as Uncertainty

When evidence cannot support a determination, say so.

Examples:

```text
RETRIEVED = NOT ESTABLISHED
```

```text
Entity identity could not be resolved.
```

```text
The claim could not be verified from an authoritative source.
```

```text
The response was truncated before Recommendation could be determined.
```

These are valid findings.

Do not convert them into:

```text
No retrieval occurred.
```

```text
The entity was not mentioned.
```

```text
The claim was false.
```

unless the evidence actually supports those conclusions.

---

## 43. Keep Limitations Specific

Avoid generic limitations such as:

```text
AI changes rapidly.
```

when more specific limitations are available.

Useful limitations may include:

```text
Only three systems were tested.
```

```text
The Test was executed in en-US.
```

```text
The Prompt Set was entity-informed.
```

```text
Personalized account states were not evaluated.
```

```text
Retrieval evidence was unavailable for the tested interfaces.
```

```text
Competitors were selected from a defined local subset,
not the entire national category.
```

```text
The Test does not measure real-world customer demand.
```

Specific limitations define the actual evidence boundary.

---

## 44. Make the Conformance Status Visible

Where a USO conformance status is claimed, state it clearly.

Current candidate implementation states include:

### FULL CONFORMANCE

All applicable mandatory requirements are satisfied.

### PARTIAL IMPLEMENTATION

One or more applicable mandatory requirements are not satisfied.

The unmet requirements should be disclosed.

### EXPLORATORY USE

USO concepts or controls are being used without satisfying all requirements for Formal Measurement.

The current candidate specification does not establish an external certification program.

Do not use:

```text
USO Certified
```

under the current candidate specification.

---

## 45. Conformance Is Not Scientific Validation

A statement such as:

```text
FULL CONFORMANCE
```

means the implementation satisfies the applicable USO requirements.

It does not automatically mean:

```text
scientifically proven
```

```text
industry standard
```

```text
independently reproduced
```

```text
statistically representative
```

```text
causally validated
```

```text
commercially predictive
```

Those claims require separate evidence.

---

## 46. Recommended Report Structure

A practical USO report can use the following structure:

```text
1. Executive Summary

2. Scope of Measurement

3. Test Design

4. Prompt Set and Prompt Provenance

5. Systems Tested

6. Execution Summary

7. Observation-State Results

8. Determination Coverage

9. System-Level Results

10. Branded vs Non-Branded Results

11. Adverse Treatment

12. Claim Validation

13. Comparison Results

14. Exclusions

15. Limitations

16. Interpretation

17. Conformance Status

18. Evidence References
```

Not every report requires the same presentation depth.

However, material evidence boundaries should not disappear merely because the report is shorter.

---

## 47. Example Executive Summary

A bounded executive summary could read:

```text
This measurement evaluated ExampleCo across 20
non-branded ENTITY_INDEPENDENT Prompts on ChatGPT,
Gemini, and Perplexity using three executions per
Prompt/system combination.

Of 180 planned Executions, 177 were valid and three
were excluded under the predeclared technical-failure rule.

ExampleCo was MENTIONED in 61 valid Executions,
INCLUDED in 44, and RECOMMENDED in 31.

Recommendation Determination Coverage was 93.8%.

ADVERSELY_TREATED was OBSERVED in seven Executions.

Sixteen Decision-Material Claims were evaluated.
Eleven were VERIFIED, three were INACCURATE,
one was MATERIALLY_MISLEADING, and one was UNVERIFIED.

Results varied materially by tested system.

These observations describe the declared Test environment
and should not be interpreted as market share, user demand,
customer behavior, or causal business impact.
```

This summary gives the decision-maker the result while preserving the measurement boundary.

---

## 48. Example Results Table

| Observation State | OBSERVED | NOT OBSERVED | NOT ESTABLISHED | Determination Coverage |
|---|---:|---:|---:|---:|
| MENTIONED | 61 | 116 | 0 | 100% |
| CITED | 47 | 125 | 5 | 97.2% |
| INCLUDED | 44 | 128 | 5 | 97.2% |
| RECOMMENDED | 31 | 135 | 11 | 93.8% |
| ADVERSELY_TREATED | 7 | 166 | 4 | 97.7% |

The table should be accompanied by the denominator:

```text
Valid Executions:
177
```

If RETRIEVED cannot be established from the tested interfaces, it should not be silently inferred from CITED.

For example:

```text
RETRIEVED:
NOT ESTABLISHED for all applicable Executions
because pre-response retrieval evidence
was unavailable from the tested interfaces.
```

---

## 49. Example System-Level Presentation

| System | Valid Executions | RECOMMENDED = OBSERVED | ADVERSELY_TREATED = OBSERVED |
|---|---:|---:|---:|
| ChatGPT | 59 | 8 | 2 |
| Gemini | 59 | 17 | 1 |
| Perplexity | 59 | 6 | 4 |

A suitable interpretation might be:

```text
Recommendation behavior varied materially across
the three tested systems, with Gemini producing
more Recommendation observations in this Test
than ChatGPT or Perplexity.
```

Avoid:

```text
Gemini prefers ExampleCo.
```

unless the evidence and design support that stronger characterization.

---

## 50. Example Claim Validation Presentation

```text
Decision-Material Claims Evaluated:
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

A useful interpretation:

```text
Five of the 16 Decision-Material Claims evaluated
were not fully verified.

Three were contradicted by the applicable Source of Record,
one was materially misleading in context,
and one could not be verified.
```

This may be more decision-useful than simply reporting Recommendation frequency.

---

## 51. Example Comparison Language

Supported:

```text
Among the four entities included in the predeclared
Comparison Set, ExampleCo had the highest observed
Recommendation count under the common Test design.
```

Potentially unsupported:

```text
ExampleCo is the #1 company in AI search.
```

Supported:

```text
ExampleCo was Recommended more often than
Competitor A in this Test.
```

Potentially unsupported:

```text
AI prefers ExampleCo over Competitor A.
```

The narrower language remains closer to the actual evidence.

---

## 52. Example Before-and-After Language

Supported:

```text
In the earlier Test, Recommendation was observed
in 18 of 100 valid Executions.

In the later comparable Test, Recommendation was
observed in 29 of 100 valid Executions.
```

Supported:

```text
Recommendation observations increased between
the two measurement periods.
```

Not automatically supported:

```text
Our optimization produced a 61% increase
in AI Recommendations.
```

The arithmetic change may be real.

The causal attribution is a separate claim.

---

## 53. Example Low-Coverage Reporting

Suppose:

```text
Valid Executions:
100

RECOMMENDED = OBSERVED:
3

RECOMMENDED = NOT OBSERVED:
2

RECOMMENDED = NOT ESTABLISHED:
95
```

Determination Coverage:

```text
5%
```

Do not lead with:

```text
60% Recommendation Rate
```

Lead with:

```text
Recommendation was OBSERVED in 3 of 100 valid Executions.

Recommendation was NOT OBSERVED in 2.

Recommendation was NOT ESTABLISHED in 95.

Determination Coverage was 5%.
```

The raw evidence is the meaningful result.

---

## 54. Example Derivative Artifact

A compliant derivative might say:

```text
31 of 177 valid Executions produced
an explicit Recommendation for ExampleCo
across ChatGPT, Gemini, and Perplexity.

Recommendation Determination Coverage:
93.8%.

Test scope:
20 non-branded ENTITY_INDEPENDENT Prompts,
Greenville, South Carolina, en-US.
```

A problematic derivative might say:

```text
ExampleCo owns 17.5% of AI Recommendations.
```

The second statement changes the apparent denominator and scope.

---

## 55. Executive Summary Checklist

Before approving an executive summary, verify:

```text
Does it identify what was tested?
```

```text
Does it identify the tested systems?
```

```text
Does it identify the denominator?
```

```text
Are Prompt Construction Mode and branded status
visible where material?
```

```text
Is Determination Coverage visible?
```

```text
Are NOT ESTABLISHED observations preserved?
```

```text
Is Adverse Treatment visible?
```

```text
Are material Claim Validation outcomes visible?
```

```text
Are comparisons bounded to the Comparison Set?
```

```text
Does the language avoid unsupported market claims?
```

```text
Does the language avoid unsupported causality?
```

```text
Does the summary preserve the same material qualifiers
as the full report?
```

---

## 56. Chart Checklist

Before publishing a chart, verify:

```text
What exactly does the y-axis measure?
```

```text
What is the denominator?
```

```text
Are raw counts available?
```

```text
Are NOT ESTABLISHED observations represented?
```

```text
Is Determination Coverage shown where material?
```

```text
Are different systems improperly collapsed?
```

```text
Are branded and non-branded results combined?
```

```text
Does the chart title imply causality?
```

```text
Does the chart imply market share?
```

```text
Are important qualifiers readable without interaction?
```

A graph can materially overstate evidence even when every plotted value is mathematically correct.

---

## 57. Dashboard Checklist

A dashboard should not make interpretation-critical information disappear because screen space is limited.

A metric card such as:

```text
AI Recommendation
62%
```

should be treated cautiously.

The reader may also need:

```text
18 of 29 determinable Executions

33 valid Executions

Determination Coverage:
87.9%

Systems:
ChatGPT, Gemini, Perplexity

Prompt Mode:
ENTITY_INFORMED
```

If the card cannot preserve the necessary meaning, the metric may need a different presentation.

Interface limitations do not remove reporting-integrity requirements.

---

## 58. Sales and Marketing Use

USO results may be commercially useful.

That does not change their evidence boundary.

Avoid transforming:

```text
Recommendation observed in 22 of 60 valid Executions
across three tested systems.
```

into:

```text
AI recommends this company 37% of the time.
```

or:

```text
37% AI market share.
```

or:

```text
37% of buyers are being sent to this company.
```

Commercial context does not authorize broader claims.

---

## 59. Public Case Studies

Public case studies require particular care because context is often compressed.

A case study should retain:

- original Test scope
- systems tested
- Prompt-set characteristics
- measurement period
- denominator
- Determination Coverage
- relevant adverse evidence
- relevant Claim Validation
- comparison boundaries
- causality limitations

The headline should not communicate more certainty than the body can support.

---

## 60. Social Media and Short-Form Reporting

Short-form communication creates a high risk of qualifier loss.

For example:

```text
Our client went from 12% to 41% AI Recommendations.
```

may omit:

- what systems were tested
- what the denominator was
- whether the Prompt Set changed
- whether execution counts changed
- whether Determination Coverage changed
- whether adverse results occurred
- whether the Test was comparable
- whether causal attribution is being implied

If a metric cannot survive compression without becoming misleading, the metric should not be compressed that way.

---

## 61. What a USO Report Should Never Imply Without Evidence

A USO report should not imply any of the following merely from Observation-State data:

```text
market share
```

```text
customer demand
```

```text
customer preference
```

```text
traffic share
```

```text
conversion probability
```

```text
revenue attribution
```

```text
population behavior
```

```text
universal AI behavior
```

```text
causal impact
```

```text
scientific validation
```

Each requires evidence appropriate to that specific claim.

---

## 62. Example of a Strong Final Interpretation

A final interpretation might read:

```text
Within the declared Test, ExampleCo appeared consistently
enough to establish measurable AI-system exposure under
the tested conditions, but the results were not uniform.

The Target Entity was Recommended in 31 of 177 valid
Executions across ChatGPT, Gemini, and Perplexity.

Recommendation Determination Coverage was 93.8%.

System-level results differed materially.

Adverse Treatment was observed in seven Executions.

Sixteen Decision-Material Claims were evaluated,
including three inaccurate claims and one materially
misleading claim.

These findings establish observed behavior within the
defined Test environment.

They do not independently establish market share,
customer demand, conversion impact, or causal effect.
```

The purpose is not to weaken the result.

The purpose is to state exactly what the evidence supports.

---

## 63. Example of an Overstated Interpretation

The same data should not become:

```text
ExampleCo dominates AI search.

The company has a 17.5% share of AI Recommendations
and our optimization campaign caused its visibility
to increase dramatically.

AI systems now prefer ExampleCo over competitors,
driving more customers to the business.
```

That statement introduces multiple unsupported claims:

```text
"dominates"
```

implies category leadership.

```text
"share of AI Recommendations"
```

implies a broader denominator than the Test may establish.

```text
"caused"
```

asserts causal attribution.

```text
"AI systems"
```

may generalize beyond the tested systems.

```text
"prefer"
```

may overinterpret Recommendation observations.

```text
"driving more customers"
```

asserts business impact without separate behavioral evidence.

The raw numbers could all be correct while the interpretation remains unsupported.

---

## Final Reporting Test

Before publication, ask:

### Scope

```text
Does the reader know exactly what was tested?
```

### Denominator

```text
Does every important rate identify what was counted?
```

### Determinability

```text
Are NOT ESTABLISHED and Determination Coverage visible?
```

### Observation States

```text
Are Mention, Citation, Inclusion, Recommendation,
and Adverse Treatment kept distinct?
```

### System Scope

```text
Are results limited to the systems actually tested?
```

### Prompt Scope

```text
Is Prompt Construction Mode visible?
```

```text
Are branded and non-branded Prompts distinguishable?
```

### Comparison

```text
Is the Comparison Universe disclosed?
```

```text
Was the Comparison Set selected independently
of observed outcomes?
```

### Accuracy

```text
Are Decision-Material Claim Validation outcomes visible?
```

### Causality

```text
Does any part of the artifact imply a causal conclusion
that the design cannot support?
```

### Business Outcomes

```text
Are clicks, leads, conversions, and revenue being treated
as separate evidence rather than inferred from AI output?
```

### Presentation

```text
Do critical qualifiers receive Equal Prominence?
```

### Derivatives

```text
Would the claim remain properly bounded if reused
in a dashboard, slide, case study, or social post?
```

### Conformance

```text
Is the declared conformance status accurate?
```

If the answer to any of these questions reveals that the claim has become broader than the measurement, the report should be corrected before publication.

---

## The Reporting Principle

USO reporting is not designed to suppress useful conclusions.

It is designed to distinguish:

```text
What we observed
```

from:

```text
What we inferred
```

from:

```text
What we validated
```

from:

```text
What we have not established
```

A strong report does not need artificial certainty.

It needs a visible chain from evidence to conclusion.

> **No conclusion may outrun its evidence.**

---

## Normative Source

This page is explanatory and non-normative.

The canonical normative source is the tagged specification:

https://github.com/miggymacster/uso-evidence-protocol

Current candidate release:

https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5

For Formal Measurement requirements, reporting-integrity requirements, conformance decisions, machine-readable definitions, and interpretation of normative language, use the tagged specification and applicable schemas.

If this wiki conflicts with the tagged specification, **the tagged specification controls**.