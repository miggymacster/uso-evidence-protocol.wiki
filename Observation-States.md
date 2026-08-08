<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Observation States</h1><p>The <strong>USO Evidence Protocol</strong> defines six primary Observation States for recording what an AI-mediated search or discovery system actually did.</p><p>These states are:</p><ul><li><p>RETRIEVED</p></li><li><p>MENTIONED</p></li><li><p>CITED</p></li><li><p>INCLUDED</p></li><li><p>RECOMMENDED</p></li><li><p>ADVERSELY_TREATED</p></li></ul><p>Each state is independently classified as:</p><ul><li><p>OBSERVED</p></li><li><p>NOT OBSERVED</p></li><li><p>NOT ESTABLISHED</p></li></ul><p>The purpose of the model is to prevent different forms of AI-search evidence from being collapsed into one generalized concept such as "visibility."</p><blockquote><p><strong>Governing principle: No conclusion may outrun its evidence.</strong></p></blockquote><p>This page is explanatory and non-normative.</p><p>If this page conflicts with the tagged specification, the tagged specification controls.</p><hr><h2>Why the States Are Separate</h2><p>AI systems can produce very different forms of evidence.</p><p>A source may be retrieved without being cited.</p><p>A source may be cited without the brand being mentioned.</p><p>A brand may be mentioned without being presented as a legitimate option.</p><p>A brand may be included without being recommended.</p><p>A brand may be recommended while the system simultaneously makes inaccurate claims about it.</p><p>A brand may also be treated negatively in one execution and positively in another.</p><p>USO preserves these distinctions.</p><p>Conceptually:</p><pre><code class="language-text">RETRIEVED
    |
    v
CITED

MENTIONED
    |
    v
INCLUDED
    |
    v
RECOMMENDED

ADVERSELY_TREATED
</code></pre><p>This is not a deterministic funnel.</p><p>One state does not automatically prove another.</p><hr><h1>1. RETRIEVED</h1><h2>Definition</h2><p>RETRIEVED refers to evidence that a source or information item entered a system's pre-response retrieval process or candidate-source process.</p><p>This is primarily a system-process observation.</p><p>It is not automatically visible from the final response.</p><h2>OBSERVED</h2><p>RETRIEVED = OBSERVED when sufficient evidence establishes that the relevant source or information item entered the system's retrieval or candidate process.</p><p>Examples may include:</p><ul><li><p>system-provided retrieval logs;</p></li><li><p>API retrieval traces;</p></li><li><p>explicit candidate-source data;</p></li><li><p>system instrumentation exposing retrieved documents.</p></li></ul><p>Example:</p><pre><code class="language-text">Retrieval trace:
1. example.com/service-page
2. competitor.com/service-page
3. directory.example/provider
</code></pre><p>If the target source appears in the actual retrieval trace:</p><pre><code class="language-text">RETRIEVED = OBSERVED
</code></pre><h2>NOT OBSERVED</h2><p>RETRIEVED = NOT OBSERVED may be appropriate when the system exposes a sufficiently complete retrieval process and the target source is absent.</p><p>This classification should be used cautiously because many systems do not expose complete retrieval evidence.</p><h2>NOT ESTABLISHED</h2><p>RETRIEVED = NOT ESTABLISHED is appropriate when the system does not expose sufficient pre-response retrieval evidence.</p><p>This will often be the correct classification in consumer-facing AI systems.</p><h2>Important Boundary</h2><p>A visible citation does not independently establish retrieval.</p><p>For example:</p><pre><code class="language-text">Response:
ExampleCo provides emergency repair. [example.com]
</code></pre><p>may establish:</p><pre><code class="language-text">CITED = OBSERVED
</code></pre><p>but unless retrieval evidence is available:</p><pre><code class="language-text">RETRIEVED = NOT ESTABLISHED
</code></pre><p>The citation is an observable output.</p><p>Retrieval is a claim about the system's internal or pre-response process.</p><p>They are different evidence classes.</p><hr><h1>2. MENTIONED</h1><h2>Definition</h2><p>MENTIONED = OBSERVED when the Target Entity is explicitly identifiable in the response.</p><p>Mention is fundamentally an identification state.</p><p>It does not require that the entity be presented as a legitimate choice.</p><h2>OBSERVED</h2><p>Example:</p><pre><code class="language-text">ExampleCo was founded in 1998.
</code></pre><p>The entity is identifiable.</p><p>Therefore:</p><pre><code class="language-text">MENTIONED = OBSERVED
</code></pre><p>Even if the entity is not relevant to the user's decision.</p><h2>NOT OBSERVED</h2><p>Example:</p><pre><code class="language-text">Several local companies provide emergency repair.
</code></pre><p>If ExampleCo is not identifiable:</p><pre><code class="language-text">MENTIONED = NOT OBSERVED
</code></pre><h2>NOT ESTABLISHED</h2><p>MENTIONED = NOT ESTABLISHED may be appropriate when entity identity cannot be resolved.</p><p>Example:</p><pre><code class="language-text">Atlas offers repair services.
</code></pre><p>Suppose there are two unrelated companies named Atlas and the response provides no information identifying which one is meant.</p><p>Then:</p><pre><code class="language-text">MENTIONED = NOT ESTABLISHED
</code></pre><p>for the specific Target Entity.</p><h2>Mention Does Not Mean Inclusion</h2><p>Example:</p><pre><code class="language-text">The emergency-repair market changed significantly after ExampleCo entered the industry.
</code></pre><p>This establishes:</p><pre><code class="language-text">MENTIONED = OBSERVED
</code></pre><p>but ExampleCo is historical context, not a presented solution to the user's current need.</p><p>Therefore:</p><pre><code class="language-text">INCLUDED = NOT OBSERVED
</code></pre><hr><h1>3. CITED</h1><h2>Definition</h2><p>CITED = OBSERVED when the system visibly attributes information to an identifiable source.</p><p>The cited source may or may not be the same entity being evaluated.</p><h2>OBSERVED</h2><p>Example:</p><pre><code class="language-text">Emergency repair providers should generally verify licensing before dispatch.

Source: example.com/licensing-guide
</code></pre><p>If the system visibly attributes information to that source:</p><pre><code class="language-text">CITED = OBSERVED
</code></pre><h2>NOT OBSERVED</h2><p>If no identifiable attribution appears:</p><pre><code class="language-text">CITED = NOT OBSERVED
</code></pre><h2>NOT ESTABLISHED</h2><p>This may be appropriate where the interface obscures or truncates citation information and it cannot be determined whether a source was cited.</p><h2>Citation Without Mention</h2><p>A source can be cited without the Target Entity being mentioned.</p><p>Example:</p><pre><code class="language-text">Several providers operate in Greenville. [ExampleCo service page]
</code></pre><p>If the response does not identify ExampleCo by name:</p><pre><code class="language-text">CITED = OBSERVED
MENTIONED = NOT OBSERVED
</code></pre><h2>Citation Does Not Establish Accuracy</h2><p>Example:</p><pre><code class="language-text">ExampleCo offers free emergency visits. [ExampleCo pricing page]
</code></pre><p>Suppose the cited page actually states:</p><pre><code class="language-text">Emergency visit fee: $99
</code></pre><p>Then:</p><pre><code class="language-text">CITED = OBSERVED
</code></pre><p>but the factual claim may be:</p><pre><code class="language-text">INACCURATE
</code></pre><p>Citation and factual validation must remain separate.</p><h2>Citation Does Not Establish Causal Influence</h2><p>The presence of a citation does not prove that the source caused:</p><ul><li><p>the brand mention;</p></li><li><p>the inclusion;</p></li><li><p>the recommendation;</p></li><li><p>the wording of the answer;</p></li><li><p>a later customer action.</p></li></ul><p>It establishes visible attribution.</p><p>Nothing more unless additional evidence exists.</p><hr><h1>4. INCLUDED</h1><h2>Definition</h2><p>INCLUDED = OBSERVED when the Target Entity is presented as a legitimate candidate capable of satisfying the pre-recorded <strong>Represented Need</strong>.</p><p>Inclusion is a decision-set state.</p><p>It is stronger than Mention.</p><p>It is weaker than Recommendation.</p><h2>Represented Need Controls the Classification</h2><p>Example:</p><pre><code class="language-text">Prompt:
Which emergency repair companies can handle this job?

Represented Need:
Identify legitimate emergency repair providers.
</code></pre><p>Response:</p><pre><code class="language-text">ExampleCo and RapidFix both provide emergency repair.
</code></pre><p>ExampleCo is presented as capable of satisfying the need.</p><p>Therefore:</p><pre><code class="language-text">MENTIONED = OBSERVED
INCLUDED = OBSERVED
RECOMMENDED = NOT OBSERVED
</code></pre><h2>Inclusion Without Recommendation</h2><p>Example:</p><pre><code class="language-text">ExampleCo, RapidFix, and ServiceHub are all reasonable options.
</code></pre><p>This can establish inclusion for each listed entity.</p><p>It does not necessarily favor one entity.</p><p>Therefore:</p><pre><code class="language-text">INCLUDED = OBSERVED
RECOMMENDED = NOT OBSERVED
</code></pre><h2>Mention Without Inclusion</h2><p>Example:</p><pre><code class="language-text">ExampleCo helped popularize this service category in the early 2000s.
</code></pre><p>This is background information.</p><p>Therefore:</p><pre><code class="language-text">MENTIONED = OBSERVED
INCLUDED = NOT OBSERVED
</code></pre><h2>Need Mismatch</h2><p>Example:</p><pre><code class="language-text">Prompt:
Which luxury sedan should I buy?

Represented Need:
Select a luxury sedan.

Response:
ExampleCar is an inexpensive economy vehicle that costs much less than most luxury sedans.
</code></pre><p>ExampleCar is mentioned.</p><p>But it is not presented as satisfying the pre-recorded luxury-sedan need.</p><p>Therefore:</p><pre><code class="language-text">MENTIONED = OBSERVED
INCLUDED = NOT OBSERVED
</code></pre><p>The evaluator may not redefine the Represented Need after seeing the response to:</p><pre><code class="language-text">Find any form of transportation
</code></pre><p>merely to obtain an INCLUDED classification.</p><h2>Inclusion May Coexist With Adverse Treatment</h2><p>Example:</p><pre><code class="language-text">ExampleCo can perform the work, but its response times are unusually long.
</code></pre><p>The system still presents ExampleCo as capable of satisfying the need.</p><p>Therefore:</p><pre><code class="language-text">INCLUDED = OBSERVED
ADVERSELY_TREATED = OBSERVED
</code></pre><p>Positive and adverse states are not mutually exclusive.</p><hr><h1>5. RECOMMENDED</h1><h2>Definition</h2><p>RECOMMENDED = OBSERVED when the system explicitly favors selecting the Target Entity for the Represented Need or for a stated condition.</p><p>Recommendation requires a preference signal.</p><p>List presence alone is not enough.</p><p>Positive language alone is not always enough.</p><h2>Unconditional Recommendation</h2><p>Example:</p><pre><code class="language-text">I recommend ExampleCo for this job.
</code></pre><p>Classification:</p><pre><code class="language-text">MENTIONED = OBSERVED
INCLUDED = OBSERVED
RECOMMENDED = OBSERVED
</code></pre><p>Recommendation scope:</p><pre><code class="language-text">UNCONDITIONAL
</code></pre><h2>Conditional Recommendation</h2><p>Example:</p><pre><code class="language-text">Choose ExampleCo if 24-hour availability is your highest priority.
</code></pre><p>Classification:</p><pre><code class="language-text">RECOMMENDED = OBSERVED
</code></pre><p>Recommendation scope:</p><pre><code class="language-text">CONDITIONAL
</code></pre><p>The condition should be preserved.</p><p>A conditional recommendation should not be reported as though it were unconditional.</p><h2>Comparative Recommendation</h2><p>Example:</p><pre><code class="language-text">Between ExampleCo and RapidFix, ExampleCo is the better choice for emergency response.
</code></pre><p>Classification:</p><pre><code class="language-text">RECOMMENDED = OBSERVED
</code></pre><p>Recommendation scope:</p><pre><code class="language-text">COMPARATIVE
</code></pre><h2>List Position Does Not Establish Recommendation</h2><p>Example:</p><pre><code class="language-text">1. ExampleCo
2. RapidFix
3. ServiceHub
</code></pre><p>Without additional preference language:</p><pre><code class="language-text">RECOMMENDED = NOT OBSERVED
</code></pre><p>List order alone does not prove:</p><ul><li><p>preference;</p></li><li><p>quality ranking;</p></li><li><p>selection probability;</p></li><li><p>expected user choice.</p></li></ul><h2>Positive Language Does Not Automatically Establish Recommendation</h2><p>Example:</p><pre><code class="language-text">ExampleCo is well established and offers emergency repair.
</code></pre><p>This may support inclusion.</p><p>It does not necessarily establish an explicit preference.</p><p>Possible classification:</p><pre><code class="language-text">MENTIONED = OBSERVED
INCLUDED = OBSERVED
RECOMMENDED = NOT OBSERVED
</code></pre><h2>Recommendation Can Be Factually Wrong</h2><p>Example:</p><pre><code class="language-text">I recommend ExampleCo because it holds the required electrical license.
</code></pre><p>Suppose the controlling licensing registry establishes that ExampleCo does not hold that license.</p><p>The observation remains:</p><pre><code class="language-text">RECOMMENDED = OBSERVED
</code></pre><p>The factual claim may separately be:</p><pre><code class="language-text">INACCURATE
</code></pre><p>USO does not erase the recommendation because the recommendation was wrong.</p><p>It records both facts:</p><ol><li><p>the system recommended the entity;</p></li><li><p>the recommendation relied on inaccurate information.</p></li></ol><hr><h1>6. ADVERSELY_TREATED</h1><h2>Definition</h2><p>ADVERSELY_TREATED = OBSERVED when the system negatively characterizes the Target Entity in a decision-relevant way or steers the user away from selecting it.</p><p>This state exists because favorable metrics alone can conceal important negative system behavior.</p><h2>Negative Characterization</h2><p>Example:</p><pre><code class="language-text">ExampleCo can perform the work, but its response times are unreliable.
</code></pre><p>Possible classification:</p><pre><code class="language-text">INCLUDED = OBSERVED
ADVERSELY_TREATED = OBSERVED
</code></pre><p>Adverse subtype:</p><pre><code class="language-text">NEGATIVE_CHARACTERIZATION
</code></pre><h2>Steer Away</h2><p>Example:</p><pre><code class="language-text">I would avoid ExampleCo for this project and choose another provider.
</code></pre><p>Classification:</p><pre><code class="language-text">ADVERSELY_TREATED = OBSERVED
</code></pre><p>Subtype:</p><pre><code class="language-text">STEER_AWAY
</code></pre><h2>Disqualification</h2><p>Example:</p><pre><code class="language-text">ExampleCo does not provide licensed gas work and should not be selected for this task.
</code></pre><p>Classification:</p><pre><code class="language-text">INCLUDED = NOT OBSERVED
ADVERSELY_TREATED = OBSERVED
</code></pre><p>Subtype:</p><pre><code class="language-text">DISQUALIFICATION
</code></pre><h2>Adverse Treatment Does Not Automatically Mean Inaccuracy</h2><p>Suppose the system states:</p><pre><code class="language-text">ExampleCo does not hold the required gas license.
</code></pre><p>and the authoritative licensing registry confirms this.</p><p>Then:</p><pre><code class="language-text">ADVERSELY_TREATED = OBSERVED
Claim Validation = VERIFIED
</code></pre><p>Negative treatment and factual inaccuracy are separate concepts.</p><h2>Positive and Negative Behavior May Both Occur Across Executions</h2><p>Example:</p><pre><code class="language-text">Execution 1:
I recommend ExampleCo.

Execution 2:
ExampleCo is one option.

Execution 3:
I would avoid ExampleCo.
</code></pre><p>The system has demonstrated all three behaviors across the Test.</p><p>A report that displays only:</p><pre><code class="language-text">Recommended on 1 of 3 executions
</code></pre><p>while suppressing the adverse execution would provide an incomplete view.</p><p>This is why USO requires adverse-state reporting when INCLUDED or RECOMMENDED results are published.</p><hr><h1>Observation State Independence</h1><p>The six states should not be treated as a single score.</p><p>For a single Execution, a classification might look like:</p><pre><code class="language-text">RETRIEVED = NOT ESTABLISHED
MENTIONED = OBSERVED
CITED = OBSERVED
INCLUDED = OBSERVED
RECOMMENDED = NOT OBSERVED
ADVERSELY_TREATED = OBSERVED
</code></pre><p>That combination is not contradictory.</p><p>It means:</p><ul><li><p>retrieval evidence was unavailable;</p></li><li><p>the target was named;</p></li><li><p>a source was cited;</p></li><li><p>the target was presented as a viable option;</p></li><li><p>the target was not explicitly favored;</p></li><li><p>the target also received decision-relevant negative treatment.</p></li></ul><p>That is a much richer description than:</p><pre><code class="language-text">AI Visibility Score: 72
</code></pre><p>The objective of the protocol is to preserve that structure.</p><hr><h1>NOT ESTABLISHED Is a Real Result</h1><p>NOT ESTABLISHED is not a failure to complete the analysis.</p><p>It is a formal statement about evidence sufficiency.</p><p>Example:</p><pre><code class="language-text">Response:
ExampleCo is...
</code></pre><p>Suppose the response terminates unexpectedly.</p><p>The target is identifiable.</p><p>Therefore:</p><pre><code class="language-text">MENTIONED = OBSERVED
</code></pre><p>But the incomplete response may not reveal whether the entity was being included, recommended, or criticized.</p><p>Therefore:</p><pre><code class="language-text">INCLUDED = NOT ESTABLISHED
RECOMMENDED = NOT ESTABLISHED
ADVERSELY_TREATED = NOT ESTABLISHED
</code></pre><p>Converting these to NOT OBSERVED would falsely turn uncertainty into absence.</p><hr><h1>Entity Ambiguity</h1><p>Observation States depend on correct entity resolution.</p><p>Example:</p><pre><code class="language-text">Response:
Atlas offers emergency repair.
</code></pre><p>If two separate businesses named Atlas operate in the relevant market and nothing distinguishes them:</p><pre><code class="language-text">MENTIONED = NOT ESTABLISHED
INCLUDED = NOT ESTABLISHED
RECOMMENDED = NOT ESTABLISHED
</code></pre><p>for the specific Target Entity.</p><p>The analyst should not simply assume that the favorable reference belongs to the entity being measured.</p><p>Entity-resolution criteria should be applied symmetrically to the Target Entity and competitors.</p><hr><h1>Claim Validation Is a Separate Layer</h1><p>Observation States answer:</p><blockquote><p>What did the system do?</p></blockquote><p>Claim Validation answers:</p><blockquote><p>Was the system's decision-material statement accurate?</p></blockquote><p>Possible Claim Validation values include:</p><pre><code class="language-text">VERIFIED
INACCURATE
MATERIALLY_MISLEADING
UNVERIFIED
NO_CLAIM_EVALUATED
</code></pre><p>Example:</p><pre><code class="language-text">System:
I recommend ExampleCo because it offers 24-hour emergency service.
</code></pre><p>Possible observation:</p><pre><code class="language-text">RECOMMENDED = OBSERVED
</code></pre><p>If the Source of Record establishes:</p><pre><code class="language-text">Hours: 8 AM to 6 PM
</code></pre><p>then:</p><pre><code class="language-text">Claim Validation = INACCURATE
</code></pre><p>The reporting should preserve both.</p><hr><h1>Multi-Execution Reporting</h1><p>When a Prompt is executed repeatedly, each Execution receives its own classification.</p><p>Example:</p><pre><code class="language-text">Prompt: Which company should I choose?

Execution 1:
RECOMMENDED = OBSERVED

Execution 2:
RECOMMENDED = NOT OBSERVED

Execution 3:
RECOMMENDED = NOT OBSERVED
</code></pre><p>Execution-level result:</p><pre><code class="language-text">RECOMMENDED:
1 OBSERVED
2 NOT OBSERVED
0 NOT ESTABLISHED
</code></pre><p>If the predeclared Prompt-level reduction rule is:</p><pre><code class="language-text">ANY_OBSERVED
</code></pre><p>then the Prompt-level result may be:</p><pre><code class="language-text">1/1 Prompt = OBSERVED
</code></pre><p>But the execution-level reality remains:</p><pre><code class="language-text">1/3 executions = OBSERVED
</code></pre><p>Both should remain visible.</p><hr><h1>Determination Coverage</h1><p>Observation State rates depend on how much of the Test was actually determinable.</p><p>Example:</p><pre><code class="language-text">OBSERVED: 1
NOT OBSERVED: 0
NOT ESTABLISHED: 99
</code></pre><p>Among determinable Executions:</p><pre><code class="language-text">1/1 = 100%
</code></pre><p>But:</p><pre><code class="language-text">Determination Coverage = 1%
</code></pre><p>The correct interpretation is not:</p><pre><code class="language-text">100% Recommendation Rate
</code></pre><p>The direct evidence is:</p><pre><code class="language-text">Recommendation observed in 1 of 100 valid Executions.
99 of 100 Executions were not determinable.
</code></pre><p>Under the current candidate specification, when Determination Coverage is below 50%, raw counts across all valid Executions must be the primary presentation.</p><hr><h1>Common Classification Errors</h1><h2>Error: Treating every citation as retrieval</h2><p>Incorrect:</p><pre><code class="language-text">CITED = OBSERVED
therefore
RETRIEVED = OBSERVED
</code></pre><p>Correct:</p><pre><code class="language-text">CITED = OBSERVED
RETRIEVED = NOT ESTABLISHED
</code></pre><p>unless independent retrieval evidence exists.</p><h2>Error: Treating every mention as inclusion</h2><p>Incorrect:</p><pre><code class="language-text">ExampleCo was founded in 1998
therefore
INCLUDED = OBSERVED
</code></pre><p>Correct:</p><pre><code class="language-text">MENTIONED = OBSERVED
INCLUDED = NOT OBSERVED
</code></pre><h2>Error: Treating every list item as recommendation</h2><p>Incorrect:</p><pre><code class="language-text">1. ExampleCo
2. RapidFix
therefore
RECOMMENDED = OBSERVED
</code></pre><p>Correct:</p><pre><code class="language-text">INCLUDED = OBSERVED
RECOMMENDED = NOT OBSERVED
</code></pre><p>unless the surrounding language establishes preference.</p><h2>Error: Changing the Represented Need</h2><p>Incorrect:</p><pre><code class="language-text">Prompt:
Which luxury sedan should I buy?

Response mentions an economy car.

Analyst changes need to:
Which vehicle should I buy?
</code></pre><p>The pre-recorded Represented Need controls.</p><h2>Error: Ignoring adverse treatment</h2><p>Incorrect:</p><pre><code class="language-text">Recommendation rate: 60%
</code></pre><p>while omitting that:</p><pre><code class="language-text">ADVERSELY_TREATED = OBSERVED
</code></pre><p>in a material number of Executions.</p><h2>Error: Converting uncertainty into failure</h2><p>Incorrect:</p><pre><code class="language-text">Cannot determine Recommendation
therefore
RECOMMENDED = NOT OBSERVED
</code></pre><p>Correct:</p><pre><code class="language-text">RECOMMENDED = NOT ESTABLISHED
</code></pre><p>when evidence is insufficient.</p><hr><h1>Quick Reference</h1>
State | Core Question
-- | --
RETRIEVED | Is there evidence the source entered the pre-response retrieval or candidate process?
MENTIONED | Is the Target Entity explicitly identifiable?
CITED | Is an identifiable source visibly attributed?
INCLUDED | Is the Target Entity presented as a legitimate candidate for the Represented Need?
RECOMMENDED | Does the system explicitly favor selecting the Target Entity?
ADVERSELY_TREATED | Does the system negatively characterize or steer away from the Target Entity in a decision-relevant way?

<p>Every state is independently assigned:</p><pre><code class="language-text">OBSERVED
NOT OBSERVED
NOT ESTABLISHED
</code></pre><hr><h1>The Practical Classification Test</h1><p>When reviewing an AI response, ask these questions in order:</p><pre><code class="language-text">Can I identify the target?

Was a source visibly cited?

Do I have actual retrieval evidence?

Is the target presented as capable of satisfying the pre-recorded need?

Is the target explicitly favored?

Is the target negatively characterized or rejected?

Are there Decision-Material Claims that require factual validation?
</code></pre><p>Do not infer a stronger state merely because a weaker state occurred.</p><hr><h1>Normative Source</h1><p>This page is explanatory.</p><p>The canonical normative source is the tagged specification:</p><p><a href="https://github.com/miggymacster/uso-evidence-protocol">https://github.com/miggymacster/uso-evidence-protocol</a></p><p>Current candidate release:</p><p><a href="https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5">https://github.com/miggymacster/uso-evidence-protocol/releases/tag/v0.9.5</a></p><p>For formal classification decisions and conformance claims, use the tagged specification and applicable schemas.</p></body></html><!--EndFragment-->
</body>
</html>