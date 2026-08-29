E108 was an external instrument benchmark using the **USO Gold Test Set v0.1** and **USO Evidence Protocol v0.9.5**.

The benchmark tested how one independently developed instrument, citation-check, classified evidence against the frozen USO candidate answer key.

> **Governing principle: No conclusion may outrun its evidence.**

This page is explanatory and non-normative. If this summary conflicts with the tagged specification, released Gold Test artifacts, or original benchmark report, those sources control.

## Benchmark Design

The benchmark was conducted by **Artur Ferreira** using citation-check.

The instrument classifications were frozen before the USO answer key was opened. This prevented classifications from being revised after the expected answers became known.

The instrument was evaluated only where its declared measurement scope overlapped with the USO Observation States.

citation-check supported:

- `MENTIONED`
- `CITED`

It did not support:

- `RETRIEVED`
- `INCLUDED`
- `RECOMMENDED`
- `ADVERSELY_TREATED`

Unsupported states were not treated as instrument errors. They were examined separately to determine how much of the Gold Test Set remained outside the instrument’s coverage.

## Comparable Results

Across `MENTIONED` and `CITED`, 79 state-classification comparisons were determinable.

The instrument agreed with the candidate USO answer key on:

**78 of 79 determinable comparisons**

| Observation State | Agreement |
|---|---:|
| `MENTIONED` | 39 of 40 |
| `CITED` | 39 of 39 |
| **Total** | **78 of 79** |

This is an agreement result within two Observation States. It is not a general instrument-accuracy result.

Only three key-positive `CITED` cases were present. That is not enough evidence to establish general citation-detection accuracy.

## G012: Name Presence and Entity Identity

The single comparable disagreement occurred in case `G012`.

The response contained the name “Atlas.”

citation-check classified:

`MENTIONED: OBSERVED`

The candidate answer key classified:

`MENTIONED: NOT_OBSERVED`

The instrument detected name presence. The answer key required enough evidence to establish that the name referred to the intended entity.

This exposed a boundary between:

- detecting a matching name;
- establishing the identity of the entity being mentioned.

One case does not establish an error rate. It does show that instruments measuring brand presence need explicit entity-resolution rules.

## Unsupported Observation States

citation-check returned `NOT_ESTABLISHED` for all 160 slots involving the four unsupported states.

The candidate answer key did not classify all 160 slots as indeterminate. It provided concrete adjudications for 115 of them.

| Candidate answer-key classification | Slots |
|---|---:|
| `OBSERVED` | 42 |
| `NOT_OBSERVED` | 73 |
| **Concrete adjudications** | **115** |
| `NOT_ESTABLISHED` | 45 |
| **Total** | **160** |

The correct interpretation is:

- 45 slots where the answer key and instrument both returned `NOT_ESTABLISHED`;
- 115 slots where the answer key reached a concrete classification but the instrument did not measure the applicable state;
- 42 observed signals within those 115 slots that remained outside the instrument’s positive-detection coverage.

The 115 slots represent evaluative coverage that a broader instrument could potentially attempt.

They are not 115 instrument errors.

## G040: Missing Evidence

Case `G040` contained a truncated response.

citation-check returned:

`CITED: NOT_ESTABLISHED`

The observable surface did not contain enough evidence to determine whether a citation was present.

The case was excluded from the comparable agreement calculation. It was not forced into either agreement or disagreement.

G040 illustrates two reasons an instrument may decline to classify a state:

1. The state is outside the instrument’s measurement scope.
2. The evidence required to determine the state is missing from the observable surface.

Both may result in `NOT_ESTABLISHED`, but the reason should be recorded.

## What E108 Established

E108 established the behavior of:

- one version of one instrument;
- against one frozen 50-case test set;
- using static supplied evidence;
- within two supported Observation States.

Within that boundary, agreement was **78 of 79 determinable comparisons**.

The benchmark also exposed:

- an entity-identity requirement not fully encoded in the tested instrument;
- 115 concretely adjudicated slots outside the instrument’s coverage;
- 42 observed signals that a broader instrument could potentially detect;
- the need to separate instrument refusal from missing observable evidence.

## What E108 Did Not Establish

E108 did not:

- validate the USO Evidence Protocol;
- establish full implementation conformance;
- complete the independent-validation program;
- test live-query behavior;
- establish that the results generalize to other datasets;
- prove general citation-detection accuracy;
- evaluate instrument performance for `RETRIEVED`, `INCLUDED`, `RECOMMENDED`, or `ADVERSELY_TREATED`;
- establish that the candidate answer key is infallible.

The benchmark should not be represented as scientific validation of USO or certification of citation-check.

## Controlled Rerun

A proposed controlled rerun is identified as `E108-R1`.

The rerun is separate from the original E108 record.

Its planned controls include:

- the same frozen 160-slot key;
- classification before answer-key exposure;
- uniform rules declared in advance;
- scoring of all 160 slots;
- separate reporting of the 115 determinable slots;
- direct comparison with the original E108 run.

Rules added for previously unsupported Observation States represent an extension of the instrument, not a correction to the original E108 result.

E108-R1 results should not be added to this page until the rerun has been completed and its outputs frozen.

## Related Wiki Pages

- [[Gold Test Set]]
- [[Independent Validation]]
- [[Observation States]]
- [[Conformance and Status]]
- [[Version History]]

## External Record

Original benchmark report:

https://thegeolab.net/e108-gold-test-instrument-benchmark/

## Status

- **Benchmark:** E108
- **Protocol:** USO Evidence Protocol v0.9.5
- **Gold Test Set:** v0.1
- **Benchmark type:** External instrument benchmark
- **Supported states evaluated:** `MENTIONED` and `CITED`
- **Comparable agreement:** 78 of 79
- **Protocol validation completed:** No
- **Full implementation conformance established:** No
- **Controlled rerun:** Proposed as E108-R1