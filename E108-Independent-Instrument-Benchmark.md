<html>
<body>
<!--StartFragment--><html><head></head><body><h1>E108 Independent Instrument Benchmark</h1><p>E108 was an external instrument benchmark using the <strong>USO Gold Test Set v0.1</strong> and <strong>USO Evidence Protocol v0.9.5</strong>.</p><p>The benchmark tested how one independently developed instrument, citation-check, classified evidence against the frozen USO candidate answer key.</p><blockquote><p><strong>Governing principle: No conclusion may outrun its evidence.</strong></p></blockquote><p>This page is explanatory and non-normative. The tagged specification, released Gold Test artifacts, and original benchmark report control if this summary conflicts with them.</p><h2>Benchmark Design</h2><p>The benchmark was conducted by <strong>Artur Ferreira</strong> using citation-check.</p><p>The instrument classifications were frozen before the USO answer key was opened. This prevented the classifications from being revised after the expected answers became known.</p><p>The instrument was evaluated only where its declared measurement scope overlapped with the USO Observation States.</p><p>citation-check supported:</p><ul><li><p><code inline="">MENTIONED</code></p></li><li><p><code inline="">CITED</code></p></li></ul><p>It did not support:</p><ul><li><p><code inline="">RETRIEVED</code></p></li><li><p><code inline="">INCLUDED</code></p></li><li><p><code inline="">RECOMMENDED</code></p></li><li><p><code inline="">ADVERSELY_TREATED</code></p></li></ul><p>Unsupported states were not treated as instrument errors. They were examined separately to determine how much of the Gold Test Set remained outside the instrument’s measurement coverage.</p><h2>Comparable Results</h2><p>Across <code inline="">MENTIONED</code> and <code inline="">CITED</code>, 79 state-classification comparisons were determinable.</p><p>The instrument agreed with the candidate USO answer key on:</p><pre><code class="language-text">78 of 79 determinable comparisons
</code></pre><p>Results by state:</p>
Observation State | Agreement
-- | --
MENTIONED | 39 of 40
CITED | 39 of 39
Total | 78 of 79

<p>The correct interpretation is therefore:</p><ul><li><p>45 slots where the answer key and instrument both returned <code inline="">NOT_ESTABLISHED</code>;</p></li><li><p>115 slots where the answer key reached a concrete classification but the instrument did not measure the applicable state;</p></li><li><p>42 observed signals within those 115 slots that remained outside the instrument’s positive-detection coverage.</p></li></ul><p>The 115 slots represent evaluative coverage that a broader instrument could potentially attempt.</p><p>They are not 115 instrument errors.</p><h2>G040: Missing Evidence</h2><p>Case <code inline="">G040</code> contained a truncated response.</p><p>citation-check returned:</p><pre><code class="language-text">CITED: NOT_ESTABLISHED
</code></pre><p>The available observable surface did not contain enough evidence to determine whether a citation was present.</p><p>The case was therefore excluded from the comparable agreement calculation. It was not forced into either agreement or disagreement.</p><p>G040 illustrates two different reasons an instrument may decline to classify a state:</p><ol><li><p>The state is outside the instrument’s measurement scope.</p></li><li><p>The evidence required to determine the state is absent from the observable surface.</p></li></ol><p>Both may result in <code inline="">NOT_ESTABLISHED</code>, but the reason should be recorded.</p><h2>What E108 Established</h2><p>E108 established the behavior of:</p><ul><li><p>one version of one instrument;</p></li><li><p>against one frozen 50-case test set;</p></li><li><p>using static supplied evidence;</p></li><li><p>within two supported Observation States.</p></li></ul><p>Within that boundary:</p><pre><code class="language-text">Agreement was 78 of 79 determinable comparisons.
</code></pre><p>The benchmark also exposed:</p><ul><li><p>an entity-identity requirement not fully encoded in the tested instrument;</p></li><li><p>115 concretely adjudicated slots outside the instrument’s coverage;</p></li><li><p>42 observed signals that a broader instrument could potentially detect;</p></li><li><p>the need to separate instrument refusal from missing observable evidence.</p></li></ul><h2>What E108 Did Not Establish</h2><p>E108 did not:</p><ul><li><p>validate the USO Evidence Protocol;</p></li><li><p>establish full implementation conformance;</p></li><li><p>complete the independent-validation program;</p></li><li><p>test live-query behavior;</p></li><li><p>establish that the results generalize to other datasets;</p></li><li><p>prove general citation-detection accuracy;</p></li><li><p>evaluate instrument performance for <code inline="">RETRIEVED</code>, <code inline="">INCLUDED</code>, <code inline="">RECOMMENDED</code>, or <code inline="">ADVERSELY_TREATED</code>;</p></li><li><p>establish that the candidate answer key is infallible.</p></li></ul><p>The benchmark should not be represented as scientific validation of USO or certification of citation-check.</p><h2>Controlled Rerun</h2><p>A proposed controlled rerun is identified as:</p><pre><code class="language-text">E108-R1
</code></pre><p>The rerun is separate from the original E108 record.</p><p>Its planned controls include:</p><ul><li><p>the same frozen 160-slot key;</p></li><li><p>classification before answer-key exposure;</p></li><li><p>uniform predeclared rules;</p></li><li><p>scoring of all 160 slots;</p></li><li><p>separate reporting of the 115 determinable slots;</p></li><li><p>direct comparison with the original E108 run.</p></li></ul><p>Rules added for previously unsupported Observation States represent an extension of the instrument, not a correction to the original E108 result.</p><p>E108-R1 results should not be added to this page until the rerun has been completed and its outputs frozen.</p><h2>Related Wiki Pages</h2><ul><li><p>[[Gold Test Set]]</p></li><li><p>[[Independent Validation]]</p></li><li><p>[[Observation States]]</p></li><li><p>[[Conformance and Status]]</p></li><li><p>[[Version History]]</p></li></ul><h2>External Record</h2><p>Original benchmark report:</p><p><a href="https://thegeolab.net/e108-gold-test-instrument-benchmark/">https://thegeolab.net/e108-gold-test-instrument-benchmark/</a></p><h2>Status</h2><pre><code class="language-text">Benchmark:
E108

Protocol:
USO Evidence Protocol v0.9.5

Gold Test Set:
v0.1

Benchmark type:
External instrument benchmark

Supported states evaluated:
MENTIONED and CITED

Comparable agreement:
78 of 79

Protocol validation completed:
No

Full implementation conformance established:
No

Controlled rerun:
Proposed as E108-R1
</code></pre></body></html><!--EndFragment-->
</body>
</html>