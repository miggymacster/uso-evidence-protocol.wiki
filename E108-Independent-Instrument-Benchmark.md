# E108 Independent Instrument Benchmark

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
| **Concrete