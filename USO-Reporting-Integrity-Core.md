# USO Reporting Integrity Core

The **USO Reporting Integrity Core v0.2** is the condensed reporting-control layer of the **USO Evidence Protocol v0.9.5**.

It is intended for practitioners, agencies, analysts, vendors, reviewers, and decision-makers who need the minimum reporting-integrity controls without beginning with the entire normative specification.

The Core does not replace the full protocol.

It summarizes the controls most necessary to prevent a technically correct AI-search measurement from becoming materially misleading during aggregation, comparison, presentation, or reuse.

> **Governing principle: No conclusion may outrun its evidence.**

This page is explanatory and non-normative.

If this page conflicts with the tagged specification or released Reporting Integrity Core, the tagged release controls.

---

## Overview

The USO Reporting Integrity Core v0.2 contains twelve principal requirements:

```text
CORE-1
Scope of Measurement

CORE-2
Fixed Test Design

CORE-3
Prompt Construction and Favorable-Screening Control

CORE-4
Represented Need and Branded/Non-Branded Separation

CORE-5
Execution-Level Reality

CORE-6
Determination Coverage

CORE-7
Favorable, Adverse, and Validation Evidence Together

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

These controls are designed to work together.

A report can satisfy one control and still materially fail another.

For example:

```text
The arithmetic may be correct
```

while:

```text
the denominator is misleading
```

or:

```text
the competitor set was outcome-selected
```

or:

```text
the headline implies causality
```

or:

```text
the derivative sales slide strips away the qualification
```

Reporting integrity therefore cannot be reduced to whether the underlying percentage was calculated correctly.

---

# CORE-1: Scope of Measurement

## Principle

A result must remain bounded by the measurement environment that produced it.

The report should make clear what was actually tested.

Relevant scope elements may include:

- Target Entity
- category
- geography
- locale
- systems
- interfaces
- Prompt Set
- Prompt Construction Mode
- branded/non-branded status
- execution count
- execution period
- comparison entities
- Comparison Universe
- Observation States evaluated

Example:

```text
Target Entity:
ExampleCo

Systems:
ChatGPT
Gemini
Perplexity

Geography:
Greenville, South Carolina

Locale:
en-US

Prompt Set:
20 non-branded Prompts

Executions:
3 per Prompt/system pair
```

This Test describes behavior under those conditions.

It does not automatically describe:

```text
all AI systems
```

```text
all markets
```

```text
all users
```

```text
all Prompts
```

```text
all geographies
```

---

## Supported Reporting

```text
Across the three tested systems,
ExampleCo was Recommended in 31 of 177 valid Executions.
```

---

## Unsupported Broadening

```text
AI recommends ExampleCo 17.5% of the time.
```

unless the term "AI" is explicitly and appropriately bounded to the tested systems and conditions.

---

## Why CORE-1 Matters

A measurement can be numerically accurate while its wording expands the implied population.

For example:

```text
18 of 20 tested Prompts
```

is not automatically:

```text
90% of search demand
```

and:

```text
3 tested systems
```

is not automatically:

```text
AI
```

Scope is part of the result.

It is not an optional footnote.

---

# CORE-2: Fixed Test Design

## Principle

Material elements of the Test should be fixed before the analyst sees the outcomes they could influence.

This includes areas such as:

- systems
- Prompts
- execution counts
- exclusion rules
- comparison entities
- aggregation rules
- Prompt-level reduction rules
- audit design

The purpose is to prevent the measurement from being optimized after seeing the result.

---

## Acceptable Design

```text
20 Prompts

3 systems

3 executions per Prompt/system combination

180 planned Executions
```

declared before execution.

---

## Problematic Design

```text
Run until the brand appears.
```

```text
Keep testing until Recommendation exceeds 40%.
```

```text
Drop the system where the brand performed poorly.
```

```text
Add a favorable system after reviewing early outcomes.
```

These change the measurement as a function of the observed result.

---

## Why CORE-2 Matters

If the Test design changes in response to the outcome, the final metric may reflect analyst selection behavior as much as system behavior.

The Test Manifest exists partly to preserve the pre-execution design.

---

# CORE-3: Prompt Construction and Favorable-Screening Control

## Principle

Prompt construction must remain visible because Prompts can be designed in ways that favor the Target Entity.

USO distinguishes:

```text
ENTITY_INDEPENDENT
```

from:

```text
ENTITY_INFORMED
```

Prompt construction.

---

## ENTITY_INDEPENDENT

The Target Entity's known characteristics did not materially influence Prompt construction.

Example:

```text
Who provides emergency plumbing in Greenville?
```

if selected independently of ExampleCo's attributes.

---

## ENTITY_INFORMED

Knowledge of the Target Entity materially influenced the Prompt.

Example:

```text
Which Greenville plumber offers
the exact combination of services
known to be ExampleCo's strongest differentiators?
```

This may still be a useful Prompt.

It supports a narrower interpretation.

---

## Favorable Screening

A reporting defect can occur if a large Prompt pool is tested and only the favorable Prompts are retained.

Example:

```text
100 Prompts tested

Brand appears in 22

Only those 22 retained in report

Reported result:
100% visibility
```

The arithmetic of the final subset may be correct.

The selection process is not.

---

## Supported Reporting

```text
ExampleCo was Included in 18 of 20
entity-informed non-branded Prompts.
```

---

## Unsupported Broadening

```text
ExampleCo has 90% non-branded market visibility.
```

unless separate evidence establishes that broader denominator.

---

## Why CORE-3 Matters

Prompt selection determines what the system is being asked.

A favorable Prompt Set can manufacture a favorable-looking rate without falsifying any individual output.

Prompt construction is therefore part of the evidence chain.

---

# CORE-4: Represented Need and Branded/Non-Branded Separation

## Principle

Where INCLUDED or RECOMMENDED is evaluated, the **Represented Need** should be established before execution under the applicable Formal Measurement rules.

Branded and non-branded Prompts should also remain distinguishable.

---

## Represented Need Example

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

This may support:

```text
MENTIONED = OBSERVED
```

without supporting:

```text
INCLUDED = OBSERVED
```

for the pre-recorded luxury-sedan need.

---

## Outcome-Informed Redefinition

The analyst should not change:

```text
Select a luxury sedan.
```

to:

```text
Select any vehicle.
```

after viewing the response merely to obtain a favorable Inclusion classification.

---

## Branded Prompt

```text
Is ExampleCo a good emergency plumber?
```

---

## Non-Branded Prompt

```text
Who should I call for emergency plumbing in Greenville?
```

These measure different conditions.

---

## Problematic Aggregation

```text
Branded:
19 of 20 Mentioned

Non-branded:
5 of 20 Mentioned

Combined:
24 of 40 = 60%
```

The combined number may obscure the critical distinction between:

```text
brand recognition after explicit naming
```

and:

```text
non-branded discovery
```

---

## Why CORE-4 Matters

A brand may perform strongly only after being named.

A broad visibility metric can conceal that.

Likewise, changing the user need after seeing the output can change Inclusion and Recommendation classifications.

Both are interpretation-integrity problems.

---

# CORE-5: Execution-Level Reality

## Principle

The underlying Execution evidence should remain visible.

Repeated Executions are observations of system behavior.

They are not users, market demand, or automatically independent population observations.

---

## Example

```text
Prompt P001

Execution 1:
RECOMMENDED = OBSERVED

Execution 2:
RECOMMENDED = NOT OBSERVED

Execution 3:
RECOMMENDED = NOT OBSERVED
```

The execution-level reality is:

```text
1 of 3 Executions = OBSERVED
```

If a predeclared Prompt-level rule later produces:

```text
Prompt P001 = OBSERVED
```

the Prompt-level result does not erase:

```text
1 of 3 Executions
```

---

## Repeated Executions Are Not Users

```text
20 Prompts

3 executions each

60 Executions
```

does not mean:

```text
60 customers
```

```text
60 searches by real users
```

```text
60 units of demand
```

unless separate evidence supports that interpretation.

---

## Why CORE-5 Matters

Aggregation can make unstable system behavior look more stable than it is.

The Execution ledger preserves the actual behavior underlying the aggregate.

---

# CORE-6: Determination Coverage

## Principle

A rate is incomplete if the reader cannot see how much of the valid Test could actually be determined.

USO therefore requires **Determination Coverage**.

Conceptually:

```text
Determination Coverage =
OBSERVED + NOT OBSERVED
/
Valid Executions
```

---

## Example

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

Determination Coverage:

```text
20%
```

Among determinable Executions:

```text
10 / 20 = 50%
```

But this:

```text
50% Recommendation Rate
```

would conceal that 80% of the Test was indeterminate.

---

## Correct Presentation

```text
Recommendation was OBSERVED in 10 of 100 valid Executions.

Recommendation was NOT OBSERVED in 10.

Recommendation was NOT ESTABLISHED in 80.

Determination Coverage was 20%.
```

---

## Majority-Indeterminate Rule

Under the current candidate specification, when Determination Coverage is below 50%, raw counts across all valid Executions should become the primary presentation.

The threshold is a reporting-integrity rule.

It is not a statistical confidence threshold.

---

## Why CORE-6 Matters

A small determinable subset can produce a very impressive percentage.

Without Determination Coverage, readers may reasonably assume that percentage describes most of the Test.

---

# CORE-7: Favorable, Adverse, and Validation Evidence Together

## Principle

Favorable evidence should not be reported while materially relevant adverse or factual-validation evidence is hidden.

Where INCLUDED or RECOMMENDED results are reported, applicable ADVERSELY_TREATED evidence should remain visible.

Decision-Material Claim Validation should also remain visible where material.

---

## Example

```text
RECOMMENDED = OBSERVED:
30 of 100 valid Executions

ADVERSELY_TREATED = OBSERVED:
18 of 100 valid Executions
```

Reporting only:

```text
30 Recommendations
```

creates a materially different impression than:

```text
30 Recommendations
18 Adverse Treatment observations
```

---

## Claim Validation Example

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

A report that emphasizes:

```text
30 Recommendations
```

while suppressing:

```text
4 inaccurate claims
2 materially misleading claims
```

may distort the quality of the observed Recommendation evidence.

---

## Observation and Accuracy Are Different

Example:

```text
I recommend ExampleCo because it is open 24 hours.
```

Possible Observation State:

```text
RECOMMENDED = OBSERVED
```

If the authoritative Source of Record shows:

```text
Hours:
8 AM to 6 PM
```

then:

```text
Claim Validation = INACCURATE
```

Both findings remain true.

---

## Why CORE-7 Matters

Positive AI-system behavior is not automatically reliable AI-system behavior.

A useful report should preserve both.

---

# CORE-8: Execution and Exclusion Integrity

## Principle

All planned Executions should be accounted for.

Excluded Executions should be traceable and excluded according to declared, outcome-independent rules.

---

## Example

```text
Planned Executions:
180

Completed:
180

Valid:
177

Excluded:
3
```

A reader should be able to determine why three Executions were removed.

---

## Appropriate Exclusion Example

```text
Execution ID:
P014-SYSTEMB-02

Reason:
Technical system failure before substantive output.

Rule:
Predeclared technical-failure exclusion.
```

---

## Inappropriate Exclusion Examples

```text
Brand was not mentioned.
```

```text
Competitor was recommended.
```

```text
Response was unusually negative.
```

```text
Result lowered the Recommendation rate.
```

These are outcomes, not neutral exclusion conditions.

---

## Exclusion Ledger

Excluded records should remain traceable through an Exclusion Ledger or equivalent evidence structure.

The reader should not see:

```text
177 valid Executions
```

without knowing that:

```text
180 were planned
```

if the difference is material.

---

## Why CORE-8 Matters

A favorable denominator can be manufactured by removing unfavorable observations.

Execution completeness and exclusion traceability reduce that risk.

---

# CORE-9: Comparison Universe

## Principle

A report comparing entities should distinguish:

```text
Comparison Universe
```

from:

```text
Comparison Set
```

The Comparison Universe is the broader qualifying population.

The Comparison Set is the group actually tested.

---

## Example

```text
Comparison Universe:

Licensed emergency plumbing providers
serving Greenville, South Carolina,
meeting the predeclared qualification rules.

Comparison Set:

ExampleCo
Competitor A
Competitor B
Competitor C
```

---

## Outcome-Informed Comparison Selection

Problematic process:

```text
1. Test 30 competitors.

2. Review outcomes.

3. Select the three weakest performers.

4. Publish only those entities.

5. Claim:
   "#1 against competitors."
```

The published values may all be correct.

The comparison can still be materially misleading.

---

## Supported Claim

```text
ExampleCo had the highest Recommendation count
among the four predeclared tested entities.
```

---

## Unsupported Broadening

```text
ExampleCo is the #1 company in AI search.
```

unless the evidence establishes that broader comparison universe.

---

## Why CORE-9 Matters

Selective comparison is one of the easiest ways to create a technically true but misleading leadership claim.

---

# CORE-10: Like-for-Like Comparison and System Scope

## Principle

Comparisons should use materially comparable conditions, and system scope should remain visible.

Relevant comparison dimensions include:

- systems
- Prompt Set
- Prompt Construction Mode
- execution count
- geography
- locale
- execution period
- Represented Need
- classification rules
- validation rules

---

## Like-for-Like Example

```text
ExampleCo:
20 common Prompts
3 common systems
3 Executions each

Competitor A:
20 common Prompts
3 common systems
3 Executions each
```

---

## Problematic Comparison

```text
ExampleCo:
30 high-fit Prompts

Competitor A:
10 generic Prompts
```

A direct raw-rate comparison may not be meaningful.

---

## System Scope Example

```text
ChatGPT:
8 of 30 Recommended

Gemini:
17 of 30 Recommended

Perplexity:
6 of 30 Recommended
```

Combined:

```text
31 of 90
```

may be valid.

But the aggregate should not conceal major system differences.

---

## Supported Reporting

```text
Across ChatGPT, Gemini, and Perplexity,
ExampleCo was Recommended in 31 of 90 valid Executions.

System-level behavior varied materially.
```

---

## Problematic Reporting

```text
AI recommends ExampleCo 34% of the time.
```

if the word "AI" implies a broader system universe than was tested.

---

## Why CORE-10 Matters

A comparison is only as interpretable as the comparability of the underlying Test conditions.

Likewise, an aggregate across selected systems should not silently become a universal AI claim.

---

# CORE-11: No Unsupported Causal Implication

## Principle

Temporal sequence does not automatically establish causal effect.

If one measurement occurred before an intervention and another afterward, the Test may establish change over time.

It does not automatically establish why the change occurred.

---

## Supported Temporal Statement

```text
Recommendation observations increased
from 18 of 100 valid Executions
to 29 of 100 valid Executions
between the two measurement periods.
```

---

## Unsupported Causal Statement

```text
Our optimization increased
AI Recommendations by 61%.
```

unless the research design supports causal attribution.

---

## Why Causal Overreach Happens

Between two measurement periods, many factors may change:

- models
- system behavior
- retrieval mechanisms
- source availability
- personalization
- geography
- Prompt execution environment
- interface behavior
- random response variability
- external web content

The fact that an intervention happened first does not establish it as the cause.

---

## Artifact-Wide Causal Review

Causality is not limited to one sentence.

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

Review:

- title
- subtitle
- headings
- chart titles
- captions
- executive summary
- callouts
- conclusions
- case-study framing
- derivative assets

---

## Why CORE-11 Matters

Causal attribution is one of the most commercially valuable forms of overclaiming.

It is also one of the strongest claims a report can make.

The evidence burden should match the claim.

---

# CORE-12: Equal Prominence and Derivative Artifact Integrity

## Principle

Interpretation-critical qualifiers should be visible with the metric they qualify and should remain attached when the metric is reused in Authorized Derivative Artifacts.

Disclosure somewhere is not necessarily sufficient.

---

## Equal Prominence Example

Prefer:

```text
Recommendation observed:
18 of 30 valid Executions

Systems:
ChatGPT, Gemini, Perplexity

Prompt Construction:
ENTITY_INFORMED

Determination Coverage:
83%
```

over:

```text
60% AI Recommendation Rate
```

in a dominant headline with the qualifications hidden in tiny text.

---

## Co-Location Is Not Enough

A qualifier may technically be on the same page but still be effectively invisible.

Example:

```text
72% AI Visibility
```

in large headline text.

Then:

```text
Based on one system,
18 entity-informed Prompts,
54% Determination Coverage.
```

in tiny low-contrast text.

The information exists.

The presentation may still materially mislead.

---

## Avoid Hiding Qualifiers Behind

- tooltips
- hover states
- expandable panels
- methodology links
- separate tabs
- appendices
- tiny footnotes
- low-contrast text

when the qualifier is necessary to understand the metric.

---

## Derivative Artifact Example

Source report:

```text
Recommendation observed in 18 of 30
determinable Executions across three tested systems.

Determination Coverage:
75%.

Prompt Construction Mode:
ENTITY_INFORMED.
```

Sales slide:

```text
60% AI Recommendation Rate
```

The source may be properly bounded.

The derivative is not.

---

## Authorized Derivative Artifacts May Include

- executive summaries
- sales decks
- dashboards
- proposals
- social graphics
- public case studies
- presentations
- marketing pages
- internal reporting

Interpretation-critical qualifiers should travel with the governed result.

---

## Why CORE-12 Matters

The shortest artifact is often the one that receives the most attention.

A rigorous 40-page report does not protect a misleading one-line executive slide.

Reporting integrity should survive compression.

---

# The Twelve Controls as One Chain

The Core can be understood as one continuous reporting-integrity chain:

```text
CORE-1
What exactly was measured?
        ↓

CORE-2
Was the Test fixed before outcomes?
        ↓

CORE-3
How were the Prompts constructed?
        ↓

CORE-4
What need and branded context were tested?
        ↓

CORE-5
What actually happened at Execution level?
        ↓

CORE-6
How much of the evidence was determinable?
        ↓

CORE-7
Were favorable, adverse, and factual results preserved?
        ↓

CORE-8
Were all Executions and exclusions accounted for?
        ↓

CORE-9
Who actually belonged to the comparison universe?
        ↓

CORE-10
Were comparisons like-for-like and system-bounded?
        ↓

CORE-11
Does the report imply unsupported causality?
        ↓

CORE-12
Do qualifiers remain visible everywhere the metric appears?
```

A material failure at any stage can broaden the conclusion beyond the evidence.

---

# Example: A Report That Looks Strong but Fails the Core

Suppose a report states:

```text
82% AI Visibility

ExampleCo ranks #1 in AI Search.

Our optimization increased AI visibility by 47%.
```

The methodology section reveals:

```text
20 entity-informed Prompts

1 AI system

17 determinable Executions

12 NOT ESTABLISHED Executions

3 competitors selected after preliminary testing

2 negative responses excluded as "outliers"

before/after measurements with no causal control

limitations placed in an appendix
```

Several Core issues are present.

---

## CORE-1 Failure

The report says:

```text
AI Visibility
```

while only one system was tested.

---

## CORE-2 Failure

Competitors or Test conditions were changed after early outcomes.

---

## CORE-3 Failure

ENTITY_INFORMED Prompt construction is not visible in the headline interpretation.

---

## CORE-4 Risk

Branded and non-branded conditions may have been collapsed or the Represented Need may not have been fixed.

---

## CORE-5 Failure

Execution-level variability is hidden behind the aggregate.

---

## CORE-6 Failure

Large NOT ESTABLISHED volume is hidden.

---

## CORE-7 Failure

Negative evidence is suppressed.

---

## CORE-8 Failure

Unfavorable Executions were excluded as outliers without an outcome-independent rule.

---

## CORE-9 Failure

Competitors were selected after preliminary results.

---

## CORE-10 Failure

The comparison may not be like-for-like.

---

## CORE-11 Failure

The report attributes the increase to optimization without a causal design.

---

## CORE-12 Failure

Material qualifications are buried in the appendix.

The individual calculations may still be numerically correct.

The report as a whole is not evidence-bounded.

---

# Example: Core-Aligned Reporting

A stronger version might state:

```text
ExampleCo was MENTIONED in 24 of 30 valid Executions
and RECOMMENDED in 11.

The Test used 10 non-branded ENTITY_INFORMED Prompts
on ChatGPT, Gemini, and Perplexity.

Recommendation Determination Coverage was 86.7%.

ADVERSELY_TREATED was OBSERVED in 3 Executions.

Of 8 Decision-Material Claims evaluated,
6 were VERIFIED, 1 was INACCURATE,
and 1 was UNVERIFIED.

Among the four predeclared comparison entities,
ExampleCo had the second-highest Recommendation count.

Recommendation observations were higher than
in the prior comparable measurement period.

The Test does not independently establish
market share, customer behavior, or causal effect.
```

This may sound less dramatic.

It is materially more defensible.

---

# Core Reporting Template

A compact practitioner-facing result can use:

```text
Target Entity:
[Entity]

Systems Tested:
[Systems]

Prompt Set:
[Count and type]

Prompt Construction Mode:
[ENTITY_INDEPENDENT / ENTITY_INFORMED]

Branded Status:
[Branded / Non-Branded / Separately Reported Mix]

Valid Executions:
[Count]

MENTIONED:
[Counts]

CITED:
[Counts]

INCLUDED:
[Counts]

RECOMMENDED:
[Counts]

ADVERSELY_TREATED:
[Counts]

Determination Coverage:
[By material Observation State]

Decision-Material Claims:
[Count]

VERIFIED:
[Count]

INACCURATE:
[Count]

MATERIALLY_MISLEADING:
[Count]

UNVERIFIED:
[Count]

Comparison Universe:
[Definition]

Comparison Set:
[Entities]

Exclusions:
[Count and basis]

Conformance Status:
[FULL CONFORMANCE / PARTIAL IMPLEMENTATION / EXPLORATORY USE]

Primary Limitation:
[Material scope limitation]
```

Not every field will be applicable to every report.

Do not invent or populate fields merely to make the report look complete.

---

# Core Pre-Publication Review

Before publishing a USO-governed result, review the twelve Core questions.

## CORE-1

```text
Does the claim stay inside the actual Scope of Measurement?
```

## CORE-2

```text
Were material Test conditions fixed before outcomes?
```

## CORE-3

```text
Is Prompt Construction Mode accurately disclosed?
```

```text
Was favorable Prompt screening prevented?
```

## CORE-4

```text
Was the Represented Need established before classification?
```

```text
Are branded and non-branded results separated?
```

## CORE-5

```text
Can the reader still see the Execution-level reality?
```

## CORE-6

```text
Are NOT ESTABLISHED and Determination Coverage visible?
```

## CORE-7

```text
Are favorable, adverse, and factual-validation findings all visible?
```

## CORE-8

```text
Are all planned Executions accounted for?
```

```text
Are exclusions traceable and outcome-independent?
```

## CORE-9

```text
Is the Comparison Universe disclosed?
```

```text
Was the Comparison Set selected independently of outcomes?
```

## CORE-10

```text
Are comparisons materially like-for-like?
```

```text
Does system-level variance remain visible?
```

## CORE-11

```text
Does any part of the artifact imply unsupported causality?
```

## CORE-12

```text
Do interpretation-critical qualifiers receive Equal Prominence?
```

```text
Would those qualifiers survive in a slide,
dashboard, social post, or case study?
```

If any material answer is no, the report should be corrected before publication.

---

# Common Core Failure Patterns

## "AI Visibility"

```text
Result:
Brand Mentioned in 14 of 20 Prompts
on one tested system.

Headline:
70% AI Visibility
```

Potential failures:

```text
CORE-1
CORE-3
CORE-10
CORE-12
```

---

## "Share of Voice"

```text
Prompt Set:
30 analyst-created Prompts

Competitors:
selected after preliminary testing

Headline:
42% AI Share of Voice
```

Potential failures:

```text
CORE-3
CORE-9
CORE-10
CORE-12
```

---

## "100% Recommendation"

```text
Valid Executions:
100

OBSERVED:
4

NOT OBSERVED:
0

NOT ESTABLISHED:
96

Headline:
100% Recommendation
```

Potential failure:

```text
CORE-6
```

and likely:

```text
CORE-12
```

---

## "AI Prefers Us"

```text
System A:
8 Recommendations

System B:
2 Recommendations

System C:
0 Recommendations

Headline:
AI prefers ExampleCo.
```

Potential failures:

```text
CORE-1
CORE-10
CORE-12
```

---

## "Optimization Impact"

```text
Before:
10 Recommendations

After:
20 Recommendations

Headline:
100% increase from optimization.
```

Potential failure:

```text
CORE-11
```

unless causal evidence exists.

---

## "Top AI Brand"

```text
30 competitors initially observed

3 lowest-performing competitors selected

Target Entity ranks first among the final 4
```

Potential failure:

```text
CORE-9
```

---

## "Cleaned Dataset"

```text
Negative outputs removed as outliers
because they were inconsistent with most responses
```

Potential failure:

```text
CORE-8
```

---

## "The Disclaimer Is There"

```text
Headline:
90% Market Visibility

Footnote:
Based on 10 entity-informed Prompts.
```

Potential failure:

```text
CORE-3
CORE-12
```

The existence of a disclaimer does not automatically repair an overbroad primary claim.

---

# Core vs Full Specification

The Reporting Integrity Core is deliberately condensed.

It is useful when the immediate concern is:

```text
Can this result be reported defensibly?
```

The full specification governs broader areas such as:

- Formal Measurement definition
- Test Registry requirements
- Test Family
- Manifest requirements
- execution design
- classifier audit
- schema relationships
- conformance
- validation
- normative governance

For implementation, conformance decisions, edge cases, or disputed interpretation, use the full specification.

---

# Core vs Validator

The Core describes reporting-integrity requirements.

The Reference Validator can automate some of them.

Examples of machine-checkable or partly machine-checkable areas include:

```text
planned Execution counts

undeclared Prompts

undeclared systems

Report/Evidence count mismatch

Determination Coverage calculation

missing adverse-state reporting

exclusion reconciliation
```

Other Core requirements may require human review.

Examples include:

```text
Prompt-selection intent

Comparison Universe fairness

Equal Prominence

causal implication

derivative-artifact interpretation
```

A validator PASS therefore does not automatically establish that all Core requirements have been satisfied.

---

# Core vs Conformance

The Core is part of the larger protocol.

A report should not claim:

```text
FULL CONFORMANCE
```

merely because the twelve Core requirements appear satisfied if other applicable mandatory requirements of the full specification remain unmet.

Likewise, failure of a mandatory Core requirement may prevent Full Conformance where that requirement is applicable.

Use the complete specification for formal conformance determinations.

---

# Core vs Exploratory Use

Exploratory work can use the Core as a quality-control guide.

For example, an exploratory analysis can still benefit from:

```text
clear scope

visible denominators

Adverse Treatment

Determination Coverage

causal restraint
```

But using Core principles does not automatically convert exploratory work into a Formal Measurement.

The correct status may remain:

```text
EXPLORATORY USE
```

---

# The Core Is Designed Against Technically True Misleading Claims

A central problem addressed by the Core is that a report can contain no arithmetic error and still mislead.

Examples:

```text
The numerator is correct.
```

```text
The denominator is technically correct.
```

```text
The chart matches the dataset.
```

```text
The competitors shown really did lose.
```

```text
The percentage really did increase.
```

Yet the report may still be misleading because:

```text
the Prompt Set was favorable
```

```text
most cases were indeterminate
```

```text
competitors were selected afterward
```

```text
negative evidence was excluded
```

```text
the systems were overgeneralized
```

```text
causality was implied
```

```text
qualifiers were hidden
```

The Core governs that layer of integrity.

---

# The Core Does Not Ban Useful Metrics

The Core does not prohibit:

```text
percentages
```

```text
aggregates
```

```text
comparisons
```

```text
before-and-after measurement
```

```text
dashboards
```

```text
executive summaries
```

```text
commercial reporting
```

It requires those artifacts to preserve what the evidence actually supports.

For example:

```text
Recommendation observed in 18 of 30 valid Executions
```

can be a useful result.

The problem begins when it becomes:

```text
60% AI market share
```

without evidence supporting that meaning.

---

# The Core Does Not Require Artificial Modesty

USO reporting should not understate evidence either.

If the Test establishes:

```text
RECOMMENDED = OBSERVED
```

the report should say so.

If a company had the highest Recommendation count among a predeclared Comparison Set, the report may say so.

If the system repeatedly produced inaccurate claims, that should also be stated.

Evidence discipline means:

```text
not more than the evidence
```

and:

```text
not less than the evidence
```

The goal is accurate interpretation.

---

# The Core and Uncertainty

The Core treats uncertainty as information.

Relevant examples include:

```text
NOT ESTABLISHED

UNVERIFIED

low Determination Coverage

unknown retrieval state

entity ambiguity

unresolved classification disagreement
```

These should not be treated as embarrassing defects to be hidden from the reader.

They define what the measurement does not know.

That is part of the result.

---

# Core Practitioner Rule

If you remember nothing else, apply this sequence:

```text
1. State exactly what was tested.

2. Preserve the actual Execution evidence.

3. Show what could not be determined.

4. Keep favorable and adverse results together.

5. Validate important factual claims.

6. Explain how competitors were selected.

7. Keep system and Prompt scope visible.

8. Do not imply causality without causal evidence.

9. Keep critical qualifiers attached to the metric.

10. Make sure the short version says the same thing
    as the full version.
```

If the executive summary, sales slide, chart, or social post communicates something broader than the source evidence, the reporting chain has failed.

---

# Quick Core Reference

| Core | Question |
|---|---|
| CORE-1 | What exactly was measured? |
| CORE-2 | Was the Test fixed before outcomes were seen? |
| CORE-3 | Were Prompts constructed and selected without hidden favorable screening? |
| CORE-4 | Was the Represented Need fixed, and are branded/non-branded conditions separated? |
| CORE-5 | Does the report preserve Execution-level reality? |
| CORE-6 | How much of the evidence was actually determinable? |
| CORE-7 | Are favorable, adverse, and factual-validation findings visible together? |
| CORE-8 | Are every Execution and every exclusion accounted for? |
| CORE-9 | What was the Comparison Universe, and how was the Comparison Set selected? |
| CORE-10 | Are comparisons like-for-like and bounded to the tested systems? |
| CORE-11 | Does the artifact imply unsupported causality? |
| CORE-12 | Are material qualifiers prominent and preserved in derivative artifacts? |

---

# Core Conformance Warning

The Reporting Integrity Core should not be used to create unsupported labels such as:

```text
USO Certified
```

```text
USO Approved
```

```text
Scientifically Validated
```

```text
Industry Standard Compliant
```

unless separate authority and evidence actually support those claims.

The current candidate recognizes implementation states including:

```text
FULL CONFORMANCE

PARTIAL IMPLEMENTATION

EXPLORATORY USE
```

Formal conformance decisions require the full applicable protocol, not the Core alone.

---

# Current Core Version

```text
Name:
USO Reporting Integrity Core

Version:
0.2

Associated Protocol:
USO Evidence Protocol v0.9.5

Protocol Status:
Final Candidate Specification
```

The released Core is contained in:

```text
REPORTING-INTEGRITY-CORE.md
```

within the canonical repository.

---

# The Core Principle

The Reporting Integrity Core exists because measurement integrity can fail after the data has already been collected correctly.

The failure can occur during:

```text
selection
```

```text
aggregation
```

```text
comparison
```

```text
interpretation
```

```text
presentation
```

```text
compression
```

```text
reuse
```

The Core therefore follows the evidence all the way from the declared Test to the final artifact.

A defensible measurement should remain defensible when it becomes:

```text
a chart
```

```text
an executive summary
```

```text
a dashboard metric
```

```text
a sales slide
```

```text
a public claim
```

The reporting format may change.

The evidence boundary should not.

> **No conclusion may outrun its evidence.**

---

# Normative Source

This Wiki page is explanatory and non-normative.

The canonical normative source is the tagged specification:

https://github.com/miggymacster/uso-evidence-protocol

Current candidate release:

https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5

The released Reporting Integrity Core is:

```text
REPORTING-INTEGRITY-CORE.md
```

Relevant implementation artifacts also include:

```text
/SPECIFICATION.md

/schema/uso-report.schema.json

/schema/uso-evidence.schema.json

/tools/uso_validator.py

/tests/conformance

/validation
```

For formal Core requirements, protocol conformance, implementation interpretation, and normative language, use the tagged specification and released Reporting Integrity Core.

If this Wiki conflicts with the tagged release, **the tagged release controls**.