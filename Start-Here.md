# Start Here

This page is the quickest way to understand where to begin with the **USO Evidence Protocol**.

USO is designed to keep AI-search observations, factual validation, aggregation, and reporting within the limits of the evidence actually collected.

> **Governing principle: No conclusion may outrun its evidence.**

## First: What USO Is

USO is an evidence and reporting framework for AI-mediated search and discovery systems.

It is intended to help practitioners distinguish between things that are often collapsed together in AI-search reporting.

For example:

**Retrieval is not citation.**

**Citation is not mention.**

**Mention is not inclusion.**

**Inclusion is not recommendation.**

**Recommendation is not conversion.**

The framework also separates:

- what the system produced;
- whether the output was factually accurate;
- how often a state occurred;
- how much of the test was actually determinable;
- what systems and Prompts were tested;
- what conclusions the resulting evidence can support.

## Current Status

The current release is:

**USO Evidence Protocol v0.9.5**  
**Status: Final Candidate Specification**

The candidate package includes:

- the full USO Evidence Protocol;
- USO Reporting Integrity Core v0.2;
- machine-readable schemas;
- reference validator;
- conformance tests;
- Gold Test Set;
- independent validation protocols.

A partial-scope external instrument benchmark, E108, has been published. It evaluated `MENTIONED` and `CITED` against the candidate answer key and produced agreement on 78 of 79 determinable state-classification comparisons.

E108 does not complete the independent-validation program. See [[E108 Independent Instrument Benchmark]] for the benchmark record.

Independent validation remains in progress before consideration of v1.0.

USO v0.9.5 must not currently be represented as an established industry standard or scientifically proven methodology.

## Choose Your Path

### I Need to Report AI Search Results

Start with:

**USO Reporting Integrity Core v0.2**

The Core contains the minimum reporting controls intended for practical use.

It addresses:

- Scope of Measurement;
- Prompt construction;
- execution counts;
- Determination Coverage;
- adverse treatment;
- Claim Validation;
- exclusions;
- competitor selection;
- system scope;
- causal framing;
- presentation integrity;
- derivative artifacts.

Use the Core if your immediate question is:

> How do I report AI-search results without overstating what the test proves?

---

### I Want to Understand the Full Methodology

Read:

**USO Evidence Protocol v0.9.5**

The full specification defines:

- Test design;
- Test Manifests;
- Test Registries;
- Prompt Provenance;
- Prompt Construction Mode;
- Represented Need;
- Observation States;
- Claim Validation;
- execution integrity;
- exclusion integrity;
- aggregation;
- comparison rules;
- reporting requirements;
- causal boundaries;
- conformance;
- validation requirements.

Use the full specification if you are:

- designing a formal test;
- implementing USO in software;
- conducting methodological review;
- evaluating conformance;
- developing a benchmark.

---

### I Am Building Software

Start with the schemas:

- `uso-evidence.schema.json`
- `uso-test-manifest.schema.json`
- `uso-test-registry.schema.json`
- `uso-report.schema.json`
- `uso-gold-response.schema.json`

Then review:

- the full synthetic example;
- the USO Reference Validator;
- the conformance test suite.

The schemas define structure.

The validator also performs cross-record checks that JSON Schema alone cannot express.

Examples include:

- Manifest/Evidence drift;
- missing expected Executions;
- undeclared Prompts;
- undeclared systems;
- execution-count mismatches;
- incorrect Determination Coverage;
- missing adverse-treatment reporting;
- invalid exclusions;
- report/evidence reconciliation failures.

---

### I Want to Test Whether USO Is Reproducible

Start with:

**USO Gold Test Set v0.1**

The Gold Test Set contains 50 candidate reference cases covering:

- MENTIONED vs INCLUDED;
- INCLUDED vs RECOMMENDED;
- conditional Recommendation;
- ADVERSELY_TREATED;
- Represented Need;
- entity ambiguity;
- NOT ESTABLISHED;
- Claim Validation;
- retrieval uncertainty;
- low Determination Coverage;
- prompt-construction overclaiming;
- Comparison Universe manipulation;
- causal framing;
- derivative-artifact stripping;
- audit-sampling manipulation;
- exclusion manipulation.

For independent testing, use the participant-facing Gold Test Set.

Do not give participants the candidate answer key before classification is complete.

---

### I Am an Independent Reviewer

Use the applicable validation protocol:

**Independent Classification Protocol**

Use this to test whether independent evaluators classify the same evidence consistently.

**Independent Implementation Protocol**

Use this to test whether another implementer can produce compatible software behavior from the public specification and schemas.

**Independent Materiality and Adversarial Review Protocol**

Use this to attempt to construct a materially misleading report that still appears technically conformant.

If such a construction succeeds, it may indicate a specification defect.

---

## The Basic USO Workflow

A Formal Measurement generally follows this structure:

```text
Test Registry
      ↓
Test Manifest
      ↓
Prompt Set
      ↓
Executions
      ↓
Execution Evidence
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
      ↓
Derivative Reporting