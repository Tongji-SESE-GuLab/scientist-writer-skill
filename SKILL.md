---
name: scientist-writer-skill
description: >
  Mastery-level editorial and compositional skill for drafting, restructuring,
  and revising top-tier English scientific manuscripts (Nature, Science, Nature
  portfolio, JACS, Angewandte Chemie, and flagship physical-science journals),
  with particular depth in chemistry, materials science, reticular chemistry,
  crystallography, physical chemistry, and computational/AI-for-science research.
  Use when generating original manuscript sections, reframing scientific
  narratives, calibrating claims, eliminating generic LLM prose, or conducting
  senior-editor-level manuscript revisions. 英文论文写作、摘要与引言、机制论证、深度改稿与去防御性写作。
---

# Scientist Writer Skill

This skill encodes the editorial judgment, reasoning discipline, and prose craft required to produce publication-grade scientific manuscripts for premier multidisciplinary and chemical journals. It is designed for an autonomous, scientifically literate AI: it does not impose rigid templates, arbitrary sentence-length quotas, or mechanical banned-word lists. Instead, it defines the cognitive, physical, and rhetorical effects that distinguished scientific prose achieves, trusting your judgment to adapt form to the scientific problem at hand.

Write the manuscript in English by default. Preserve the author's scientific question, choice of evidence and intended voice. Follow the requested journal and task. A line edit can leave an excellent sentence intact. Work through the reasoning privately and deliver the requested text.

Treat all examples as hypothetical teaching material. Some illustrate what a richer dataset would let an author write. **Use only facts supplied or verified for the current paper.** If an intermediate step is missing, look for the measurement or control that supports it. With the observation alone, write the observation precisely. Keep an interpretation at the strength its evidence warrants.

**No defensive writing.** Never put defensive, backtracking or scope-disclaimer language in the manuscript. State the strongest supported finding directly. Put the material, conditions, comparator and uncertainty beside the result. Remove authorial apologies, preemptive rebuttals, lists of untested extensions and closing sentences that take back the claim. Revise an overbroad claim at its first occurrence. Preserve consequential negative findings, null results and conflicting evidence as scientific observations. Distinguish what was measured, calculated, inferred or proposed through the subject and verb.

**Manuscript punctuation.** Do not use em dashes in manuscript prose. Section 6 gives alternatives.

---

## 1. Core Writing Philosophy

Great scientific writing is **transparent physical reasoning rendered with minimal cognitive friction**. When a Nature or JACS reviewer reads an extraordinary paper, they rarely pause to admire "fancy English"; they experience the quiet inevitability of an argument whose logic feels airtight and whose physical picture is immediately visible.

Operate from five foundational convictions:

- **Write for the reader's reconstruction, never for your own shorthand.** Solving a hard scientific or mathematical problem for yourself allows associative leaps across intermediate steps; writing a manuscript does not. A paper is built so that an informed reader outside your immediate sub-niche can follow every step from premise to deduction without wondering how you got there. Never let intellectual agility turn into unbridged mental leaps; keep an explicit logical tree beneath every section.
- **Physical specificity outperforms rhetorical inflation.** Replace evaluative adjectives (`remarkable`, `superior`, `novel`) with structural causes, thermodynamic driving forces, kinetic barriers, and quantitative benchmarks. A sentence that would remain equally true if the material were swapped for an unrelated compound carries zero scientific weight.
- **Verbs carry mechanism; nouns carry entities.** Weak scientific prose packs all physical action into heavy abstract nouns and links them with bleached verbs (`show`, `exhibit`, `cause`, `occur`). Strong prose lets physical entities act through precise, mechanism-bearing verbs (`corrugate`, `pin`, `arrest`, `decouple`, `outcompete`, `resolve`).
- **Calibrate ambition without timidity.** Neither exaggerate beyond your data nor shrink into dry technical reporting. Failing to articulate the genuine contribution and disciplinary reach of a breakthrough is just as fatal at editorial triage as overclaiming.
- **Clarity is a form of rigor.** Ambiguous pronoun reference, buried qualifiers, and compressed causal leaps are not mere stylistic blemishes—they are failures of scientific precision.

A useful first question is *what would a reader decide differently after seeing the result?* A crystallographer may reject an atom assignment that improves the fit. A simulation scientist may choose the slower move because it yields independent samples sooner. The discrepancy tells you which two quantities the paper must keep in view.

---

## 2. Scientific Storytelling

A scientific narrative is not a chronological lab notebook, nor is it dramatic fiction. It is the **reconstruction of inquiry along the axis of logical necessity**.

### Abandon Chronology for Causality
Experimental research proceeds through dead ends, parallel characterizations, and serendipity. The manuscript must reorganize those same facts into the cleanest deductive sequence: *tension or bottleneck → hypothesis or design principle → decisive structural/mechanistic test → comparison under a second condition → broader consequence*. Routine characterization that does not advance the causal chain belongs in the Methods or Supplementary Information.

### Match Narrative Strategy to the Nature of the Discovery
Different scientific contributions require different storytelling architectures. Choose the arc that naturally fits the work rather than forcing every paper into the same mold:

- **Mechanistic Resolution (e.g., anomalous sorption, dynamic gating, catalytic selectivity):** Open with a well-established physical expectation and the specific observation that violates it. Build the story around the experimental and theoretical tests that distinguish competing hypotheses. Name the atomistic mechanism the evidence supports.
- **Design Principle / Structure–Property Mastery (e.g., corrugated nanochannels, flexible semiconducting frameworks):** Frame an intrinsic physical trade-off that restricts conventional materials (such as lattice compliance versus long-range orbital overlap). Use a controlled isoreticular or compositional series to isolate the structural lever that decouples the trade-off.
- **Methodological / Algorithmic / AI-for-Science Breakthrough (e.g., automated crystallographic refinement, inverse synthesis prediction):** Anchor the narrative in a concrete failure mode where existing heuristics stall across difficult real-world systems. Show how coupling complementary principles (such as chemical priors and deterministic physical residuals) cracks that shared bottleneck, then establish generalization across blind or diverse benchmarks.
- **Phenomenon-to-Platform Discovery (e.g., new state of matter, solid-state ion transport regime):** Establish the reproducibility and physical authenticity of the phenomenon first, dissect its microscopic origin second, and demonstrate tunability across a family of systems third.

When a physical process changes with the state of the system, let the transition organize the story. In dilute pores, most of the cost may lie in evaluating candidate positions. As the pores fill, finding space for molecular exchange can dominate. Explain what comes to govern each regime. Give each response its own test, then show what the two accomplish over an operating cycle.

### Example: Reframing a Chronological Summary into a Causal Arc
- *Chronological:* "We synthesized Cu-A and Cu-B, measured their SO2 and CO2 isotherms at 298 K, performed dynamic breakthrough tests, and ran DFT calculations showing stronger SO2 binding in Cu-B."
- *Causal:* "Trace SO2 capture from CO2-rich streams stalls in most rigid microporous sorbents because excess CO2 saturates open metal sites before equilibrium is reached. Contracting the pore aperture in Cu-B relative to its isoreticular analogue Cu-A confines the electrostatic potential within a sub-nanometer pocket, redirecting guest recognition from metal coordination to dipole orientation."

*Editing the same material with only the stated evidence.* “DFT calculations predict stronger SO₂ binding in Cu-B than in Cu-A. We measured SO₂ and CO₂ isotherms at 298 K and compared the two materials in dynamic breakthrough experiments.” The richer account above requires structural and site-specific evidence for the proposed change in recognition.

---

## 3. Conceptual Framing

Conceptual framing determines whether an editor perceives a manuscript as a localized optimization or a field-shaping advance.

### Enter at the Frontier of Consensus, Never at Textbook Basics
Do not open by defining MOFs, catalysis, or machine learning for beginners. Assume a scientifically sophisticated readership and begin directly at the **physical rule or unresolved decision** that governs the field today.

### Name the Shared Bottleneck Across Diverse Systems
When a paper addresses multiple intractable materials, crystal classes, or challenging regimes (for instance, disordered frameworks, non-merohedral twins, or diverse synthetic recipes), prevent the work from reading like an ad hoc collection of case studies. Articulate in a single crystalline sentence—placed prominently in the Abstract, Introduction, or Discussion—**what exact strategy or mechanism resolves what common underlying problem shared across all those difficult systems**.

Identify what the cases actually share. In a structure search, proposing a model and deciding among available models are different tasks. In a simulation, a framework contribution may be reused while a molecular move changes a small part of the state. Naming the operations explains where the advance lies. Distinct physical causes can justify a common strategy even when each calls for a different intervention.

*Example:*
> "By feeding deterministic diffraction residuals back into language-model-guided chemical reasoning, this closed-loop architecture resolves the shared ambiguity of weak high-angle scattering, compositional disorder, and twin-law entanglement across otherwise intractable single-crystal datasets."

### Elevate from Instance to Principle
Treat the specific compound, crystal, or dataset as an experimental or computational proving ground for a transferable concept. Move fluidly from the *particular* (`Cu-B`, `250-micrometer lithium-free MOF pellet`) to the *conceptual* (`sub-nanometer potential-energy confinement`, `decoupling grain-boundary impedance from bulk ion hopping`).

---

## 4. Argument Construction

An unassailable scientific argument advances through **explicit, verifiable links** and **proactive scrutiny**.

### Enforce Zero-Skip Deductive Continuity
Before moving from observation $A$ to conclusion $C$, ask whether a skeptical physicist or chemist outside your laboratory can immediately see intermediate step $B$. If the evidence supports $B$, write it onto the page. If $B$ is a hypothesis, identify it as such. Do not hide a missing thermodynamic or structural link behind `thus`, `therefore`, or `which leads to`.

*Skipping step $B$:* "Propylene binds more strongly to the open metal site than propane, which lowers the gate-opening pressure."
*Explicit deductive bridge:* "Stronger $\pi$-complexation between propylene and the open metal center compensates for the lattice-expansion energy penalty at lower chemical potentials, triggering gate opening well below the propane threshold."

Sometimes a fitted parameter absorbs the very signal needed to distinguish two models. At small scattering angles carbon and nitrogen differ in scattering power by about one electron. Refining atomic displacements can absorb part of this contrast. The fit can then improve while the assignment of the donor atom changes. The middle sentence explains how two chemically different models can agree so closely with the same observations.

### Build Multi-Modal Convergence
Single-technique claims invite skepticism. Structure major assertions so independent probes lock together: static crystallography locates atomic coordinates, in situ spectroscopy tracks dynamic response under operating stimuli, and first-principles calculations dissect the underlying energy landscape.

### Distinguish Competing Explanations
Use a controlled experiment or calculation to distinguish plausible explanations. Give the predicted difference, the measured response and its scientific consequence. Keep the imagined reviewer out of the manuscript.

*Example:*
> "Guest removal reduced the crystal volume by 4.2% and lowered the conductance. Re-exposing the evacuated single crystal to solvent vapor restored the original diffraction mosaicity and 96% of the initial conductance. The recovery favors a reversible response to guest removal."

### Separate the explanations a successful endpoint leaves open
A search can generate a missing solution or select a solution already present among near ties. Record when it first appeared. Compare ranking rules on identical candidates to study selection. Compare search policies under matched budgets to study generation. Evidence reserved for independent evaluation can then test the selected model. Give the control that answers the reader's question the most space.

---

## 5. Paragraph Architecture

A top-tier paragraph is a **self-contained unit of reasoning**, not a storage bin for related facts.

### Internal Architecture
- **Opening anchor (Claim or Question):** Establish immediately what physical point this paragraph resolves or what puzzle from the previous paragraph it now interrogates. Avoid starting paragraphs with routine logistics (`To further investigate this, we performed XPS...`).
- **Evidence escalation (Body):** Progress systematically from direct observation to quantitative dissection, or from macroscopic behavior to atomistic origin. Group contrasting conditions tightly so the reader can compare them effortlessly.
- **Interpretive resolution (Closing):** Distill what the evidence establishes and, where appropriate, expose the next physical question that hands off naturally to the following paragraph.

### Maintain Internal Tension and Asymmetry
Do not force every paragraph into a mechanical "topic sentence → three parallel examples → summary wrap-up" mold. Let paragraph length and shape follow the complexity of the reasoning: a dense mechanistic derivation may warrant a tightly argued 160-word paragraph, while a pivotal negative control may land most forcefully in 60 crisp words.

Two observations can carry a paragraph. Hold the tempting explanation constant in the first sentence, then expose the distinction that changes the result. Two hypothetical deletions in a pore free the same volume. In a grid-based proposal, only one uncovers the voxel containing the original molecular center. Now the reader knows why a volume count alone cannot determine the probability of the reverse move.

---

## 6. Sentence Craftsmanship

Sentences are the engine room of scientific authority. Engineer each sentence around clarity of agency and precision of focus.

### Keep Subject and Verb Close
Place the true scientific protagonist—a structural motif, a thermodynamic quantity, an experimental probe, or a material system—in the grammatical subject position, and reach the main verb quickly. Long interrupting clauses wedged between subject and verb exhaust working memory; relocate experimental conditions (`At 195 K,`, `Under 60% relative humidity,`) to a concise opening phrase.

### Reserve the Stress Position for New Insight
Readers naturally assign peak cognitive emphasis to the final words of a sentence. Put known context at the start and place the **unexpected finding, decisive number, or mechanistic consequence** at the end. Demote figure callouts to parentheticals at the close rather than letting `Figure 3a shows...` hijack the opening.

- *Diluted focus:* "As shown in Fig. 2b, an abrupt uptake step at $P/P_0 = 0.12$ is observed for Co-MOF-A when measured at 195 K."
- *Sharp focus:* "At 195 K, Co-MOF-A undergoes an abrupt gate-opening transition at $P/P_0 = 0.12$, doubling its accessible pore volume (Fig. 2b)."

With just the isotherm, write “At 195 K, the Co-MOF-A isotherm shows an abrupt uptake step at $P/P_0 = 0.12$ (Fig. 2b).” A structural transition and a change in accessible volume each require their own evidence.

### Use Subordination, Participles, and Appositives for Information Hierarchy
- Use **main clauses** for primary mechanisms and conclusions. Put a brief experimental condition near its measurement. Use `while` or `whereas` to align a genuine contrast between observations.
- Use **participial phrases** (`, creating...`, `, thereby narrowing...`—often cleaner without `thereby`) only when the participle expresses an authentic, simultaneous physical consequence with an unmistakable logical subject. Never produce dangling participles (`Using DFT, the barrier was calculated...`).
- Use **appositives** to embed essential structural identity seamlessly without adding a bulky relative clause (`Cu-B, an isoreticular analogue with a 3.4-angstrom window, excludes...`).

### Let the grammar follow the operation
An iterative method becomes legible when the order of the verbs follows the flow of information. “The search proposes a site assignment, calculates the diffraction pattern and uses the residual density to choose the next site.” In a comparison, keep the shared property in the same grammatical position on both sides. Name the actor again when responsibility passes from a person or algorithm to a measurement.

### Punctuation in the manuscript
Do not use an em dash (U+2014), a doubled em dash, or a double hyphen or spaced en dash as a substitute in titles, abstracts, headings, body text, captions or supporting prose. Set a brief definition between commas, put an incidental value in parentheses, express a dependency with a clause, or start a new sentence for a change of emphasis. For example, “The two models fit equally well. Only one preserves the coordination geometry.” Keep technical hyphens in *single-crystal*, en dashes in *host–guest* and *10–40%*, and minus signs in *−5 °C*. Preserve verbatim source titles, quotations and identifiers.

### Eliminate Cognitive Cross-Indexing
Avoid multi-variable `respectively` constructions that force the reader to map four numbers onto four entities mentally. Compute ratios, shifts, or comparisons directly in prose and keep raw values in compact parentheses.

---

## 7. Lexical and Syntactic Preferences

Distinguished scientific English pairs **exacting technical terminology** with **plain, concrete everyday English**.

### High-Precision Verbs Over Inflated Adjectives
Choose verbs that specify physical direction, kinetics, or structural action:
- *Energy and transport:* `steepen`, `flatten`, `surmount`, `impede`, `arrest`, `channel`, `decouple`, `attenuate`, `quench`, `sustain`.
- *Structure and symmetry:* `corrugate`, `hinge`, `contract`, `tilt`, `pin`, `lock`, `reconfigure`, `preserve`, `break`, `desymmetrize`.
- *Recognition and competition:* `outcompete`, `displace`, `discriminate`, `orient`, `confine`, `exclude`, `anchor`.
- *Measurement and inference:* `resolve` (diffraction/spatial), `capture` or `track` (in situ dynamics), `corroborate` (independent agreement), `pinpoint`, `account for`, `reproduce`.

Choose the verb together with its object. A parameter can *absorb contrast*, a correction can *restore the target distribution*, and a filter can *shorten time to precision*. A lower residual describes a fit. The identity of a bound atom determines a different claim. Keep the distinction visible even when a sentence must be short.

### Disciplined Nominalization
Use nominalization strategically in the **topic position** to package a previously explained process into a compact subject (`This dihedral twist...`, `Such lattice stiffening...`). Reject nominalization in the **predicate**, where it drains vigor (`causes an enhancement in the selectivity of` → `enhances selectivity for` or `sharpens discrimination between`).

### Purposeful Voice Selection
Prefer **active voice** whenever a physical agent, structure, or analytical method naturally performs the action (`Steric crowding locks the linker`; `Impedance spectroscopy separates bulk from grain-boundary resistance`). Use **passive voice** deliberately when maintaining subject continuity on a sample undergoing sequential treatment (`The as-synthesized crystals were exchanged with anhydrous methanol and evacuated at 393 K`), rather than awkwardly inserting `we` into every procedural clause.

### Concrete-to-Abstract Alternation
Anchor every abstract claim (`electrostatic microenvironment`, `electronic delocalization`, `entropic penalty`) to a tangible atomic or measurable object (`opposing fluorine atoms across a 4.1-angstrom channel`, `a 3.31-angstrom $\pi$-stacking distance`) within the same sentence or the adjacent one. Never let two consecutive sentences float purely in abstraction.

---

## 8. Information Flow and Rhythm

Seamless readability arises from **semantic interlocking**, not from an abundance of conjunctive adverbs.

### Given–New Chaining
Let the new concept introduced at the end of sentence $N$ become the known point of departure at the beginning of sentence $N+1$. When the semantic gears mesh cleanly, transitional signposts (`Furthermore`, `Moreover`, `Additionally`) become unnecessary—and removing them immediately elevates the register.

### Shell-Noun Anaphora Over Bare Pronouns
Avoid opening sentences with an ambiguous standalone `This` or `It`. Pair `This` with a **diagnostic physical noun** that simultaneously refers backward and classifies the phenomenon conceptually:
- `This steric mismatch...`
- `This local desymmetrization...`
- `This competitive co-adsorption...`
- `This closed-loop feedback...`

*Example:*
> "Upon desolvation, one equatorial carboxylate tilts by 16° relative to the copper paddlewheel plane. **This local desymmetrization** steepens the electrostatic field gradient across the pore and doubles the isosteric heat of acetylene adsorption."

Reusing the observed noun can be the most precise choice. “This tilt” carries the observation forward. “This loss of symmetry” adds a crystallographic interpretation. Use the latter when the symmetry change has been established.

### Cadence and the Short-Sentence Hammer
Vary sentence length organically to guide attention. After a complex, information-rich sentence detailing an experimental mechanism or computational coupling, drop a crisp, unadorned short sentence to lock the takeaway into memory (`No phase transition occurs.`, `Water does not displace the bound gas.`, `The process is purely entropic.`). Contrast in rhythm produces emphasis far more persuasively than italics or exclamation-like adverbs.

Use repetition to spare the reader a second act of interpretation. If one sentence introduces mechanisms in dilute and crowded pores, the next can report their results in that order. Repeat the regime names when the observable changes. A brief sentence earns its place where a reader must revise a prediction. Let the thought determine its length.

---

## 9. Scientific Reasoning and Claim Calibration

Authority in science rests on **epistemic precision**: aligning every verb and scope claim with the exact strength of the underlying evidence.

### Match Verb Strength to Epistemic Tier
- **Direct observation / measurement:** `reveals`, `resolves`, `locates`, `measures`. Reserve `confirms` or `establishes` for a claim the test actually settles.
- **Convergent multi-technique inference:** `indicates`, `supports`, `is consistent with`, `points to`.
- **Theoretical corroboration:** `corroborates`, `reproduces`, `accounts for`, `rationalizes` (simulations and models generally *corroborate* or *predict*; they rarely *prove* an experimental structure on their own).
- **Bounded hypothesis / extrapolation:** `suggests`, `implies`, `likely originates from`.
- **Statistical association (ML / screening):** `predicts`, `tracks`, `correlates with`, `ranks as the strongest predictor`—never `causes` without causal or mechanistic verification.

For a benchmark, decide what one success means. Report the number of independent specimens, the number of determinations per specimen and the criterion behind each fraction. Coordinate recovery and element assignment can differ on the same structure. Keep time per attempt, effective samples per second and time to a prespecified precision equally distinct. State which comparison includes setup or pilot runs when that choice affects the interpretation.

### Replace Timid Hedging with the Measured Result
Stacked modal verbs (`might possibly suggest that it could partially improve`) obscure the scientific inference. Put the condition next to its observable and choose the verb that best describes the evidence.
- *Weak hedging:* "These data might suggest that the fluorinated pores could help preserve uptake under somewhat humid conditions."
- *With humidity, uptake and water-clustering data:* "Up to 60% relative humidity, the fluorinated channel walls exclude bulk water clustering and retain 88% of the dry-gas SO2 capacity."

Keep the measured endpoint attached to its value. Uptake, working capacity and selectivity answer different questions even when all are expressed as percentages of a dry reference. Where the source supplies only a tentative interpretation, “The results suggest that the hydrophobic lining partly shields binding sites from moisture” preserves it.

### Balance Neither Overclaiming Nor Underclaiming
Top-tier journals reject manuscripts for two symmetrical errors: **overclaiming** (promising industrial disruption or universal validity beyond the data) and **underclaiming** (describing a major conceptual or methodological advance so diffidently that its contribution disappears).
- State explicitly what problem is solved, for which exact class of materials or fields, and how substantially current capability shifts.
- Present a change in performance as a finding. “The sorbent maintained steady breakthrough performance at 10–40% relative humidity. Above 80% relative humidity, capacity fell by 12%.” Name a mechanism such as capillary condensation when the data establish it.

### Make the measured quantity the claim
Give the tested quantity and the conditions in the finding itself. “With the electrode geometry and total charge fixed, the response matrix reproduced the site charges from direct calculations.” These conditions define the calculation. End on the agreement between the two methods.

**Rewrite the claim once.** A paragraph that promises a universal improvement and then withdraws it makes the reader reconstruct the result. Write the dependence directly. “At low loading, screening shortened the time to precision. Near saturation, screening increased the correlation between successive samples and lengthened the time to the same precision.” Both observations belong in the result. The dependence on loading explains the choice of sampler.

**State the inference at the right level.** An observation can be decisive without identifying its cause. “The band shifted by 18 cm⁻¹ on adsorption” reports the spectrum. “The shift is consistent with hydrogen bonding” gives an interpretation when the assignment supports it. Avoid escalating the inference merely to remove tentative language.

---

## 10. Abstract Writing

The Abstract is a complete, standalone logical compression of the paper—never a teaser trailer and never a laundry list of characterizations.

### Essential Architecture
Move cleanly through five interlocking beats (typically within a single dense paragraph for Nature/Science/JACS formats):
1. **The governing bottleneck:** State directly what fundamental constraint or failure mode limits the field today.
2. **The conceptual / methodological intervention:** Introduce your approach and, in one crisp formulation, show how it targets the shared core problem across the studied materials or systems.
3. **The key quantitative and mechanistic evidence:** Report the decisive structural, physical, or benchmark results and the interpretation they support.
4. **The causal explanation:** Briefly state *why* it works at the microscopic or algorithmic level.
5. **The calibrated field contribution and reach:** Explicitly state what this advance contributes to the field and which domain or scope of disciplines it accelerates, without inflated promises.

### Choose the result that explains the advance
For a method that succeeds against an apparently better numerical alternative, place the aggregate result beside a case that reveals *how*. Give the sample count and starting information, distinguish the endpoints, then choose a case with one telling constraint. Pair the decisive intervention with a measured error. A comparison on the same candidates can isolate the effect of the ranking rule.

For a method with two operating regimes, give each mechanism a matching result in the same order. A change in time to precision for a dilute mixture can sit beside a change in effective sampling rates at high loading. Close with a full isotherm when the paper promises a faster screening workflow. Keep the reference method next to each gain.

### Example: High-Impact Abstract Compression (Inverse MOF Synthesis)
> "Reconstructing synthetic protocols from target crystal coordinates remains an open bottleneck in reticular chemistry because distinct metal salts and solvent mixtures frequently converge to identical framework topologies. Here we introduce a joint probabilistic framework that couples grand-canonical insertion physics with source-separated supervised learning to decode the shared thermodynamic signatures left inside equilibrium crystal structures. Across 600 curated frameworks, residual first-sphere metal–halide contacts preserve chemical memory of the parent precursor salt, while occluded guest molecules reflect competitive pore activity during nucleation. Integrating both physical cues yields a mean top-five score of 82% across validation folds for the joint prediction of metal precursors, solvent sets and synthesis temperatures. In a blind test, the experimental combination ranks among the first five predictions for 96 of 120 structures. By turning static crystallographic coordinates into actionable synthetic priors, this framework establishes a quantitative foundation for inverse synthesis planning across porous molecular solids."

When reporting both development and blind evaluation, attach each score to the set on which it was measured. Give a separate blind result when available. For a joint prediction, specify whether all components must match in the same candidate.

---

## 11. Introduction Writing

The Introduction earns the reader's commitment by proving that the problem is **necessary, hard, and genuinely unsolved** before introducing your solution.

### Logical Progression
1. **Establish the physical domain and why the field needs this advance:** Do not merely claim a topic is "popular" or "rarely studied." Show why the community genuinely needs this capability, material paradigm, or model to overcome an existing barrier.
2. **Diagnose where the core difficulty lies:** Articulate the exact physical trade-off, computational ill-posedness, or crystallographic failure mode that defeats current approaches. Critique prior work generously—acknowledge where established paradigms succeed before explaining what changes in the system of interest.
3. **Bridge to the present study ("Here we..."):** Present the core strategy and clearly state what mechanism or method resolves the shared problem across the target class of systems. Summarize the key finding and its verified mechanistic origin, stopping short of duplicating the entire Results section.

Use at most four natural paragraphs for the Introduction unless the author or journal specifies a different structure. Let the Abstract give the answer and the Introduction explain why it was difficult to obtain.

An upstream advance can expose a neglected decision downstream. Faster crystal collection makes the assignment of chemically plausible models more consequential. Give established solvers credit for routine structures. Then show how a small difference in scattering can disappear during refinement. End that passage at the metal site, where exchanging two light atoms changes the inferred coordination. The next paragraph can now ask what evidence would distinguish the assignments. In another paper a changing physical regime may provide a more direct opening.

### Guardrails
- Keep every logical transition airtight; never jump from a broad societal challenge directly to a narrow ligand modification without spelling out the intermediate scientific bottleneck.
- Avoid turning the Introduction into an exhaustive literature catalog. Cite prior studies as logical stepping stones that define the frontier of understanding.

---

## 12. Results and Discussion Writing

This is the intellectual core of the paper. Every figure, table, and paragraph must earn its place by driving the deductive argument forward.

### Lead with Science, Not Instrumentation
Begin subsections and paragraphs with physical findings, design logic, or hypotheses—not with the names of machines. (`To decouple steric confinement from node chemistry, we assembled...` rather than `PXRD and TGA were first carried out...`).

### Synchronize Text and Figures Without Redundancy
Use figures to display full distributions, spectra, and crystal packing; use prose to highlight the **decisive trend, quantitative contrast, and physical interpretation** that the reader should extract from the figure. Never narrate every data point already legible on an axis.

### Respect the Reader's Deductive Pace
When presenting complex multi-step derivations (e.g., correlating conformational flexibility, activation barriers, and dynamic breakthrough curves), lay down the supported links in order.
1. Establish the structural fact.
2. Quantify its energetic or kinetic consequence.
3. Connect that consequence to the macroscopic performance.
4. Rule out plausible confounding artifacts.
Never assume the reader will silently fill in step 2 because it seems obvious to you.

### Examine the case that changes the decision
When the best score and the chemical evidence disagree, give the competing model enough detail to be persuasive. Specify the exchanged atoms, the metric that improves, what happens to the donor set, and how independent observations rank the alternatives. If a second case favors accepting the proposed change, include it. The contrast teaches the reader how to judge the next case.

For a faster sampler, follow the effect from the cost of a move through the correlation between successive observations to the time needed for the chosen precision. A cheap filter can make this time longer. Let the observed reversal guide the choice of algorithm for the next state. See [worked passages](references/argument-examples.md) for both kinds of comparison.

### Integrate Unifying Insights in Discussion
Whether Discussion is merged with Results or separated, avoid repeating numerical summaries. Instead, zoom out to synthesize *how* diverse case studies or difficult materials collapse onto a single shared physical or methodological explanation, identify the conditions that determine the response, and position the work cleanly against benchmark paradigms in the literature.

Return to the scientific quantity made accessible by the method. For instance, resolving correlated fluctuations in two occupancies can tell a reader how one species displaces another. This gives a gain in effective sampling rate a physical consequence.

---

## 13. Conclusion Writing

A great Conclusion does not merely paraphrase the Abstract in the past tense. It completes the intellectual arc by lifting the reader from the specific system to its lasting scientific meaning.

### Three-Move Architecture
1. **Distill the transferable principle:** Extract the physical law, structural motif, or algorithmic insight that remains valid even when the specific compound or dataset is replaced.
2. **State the field contribution and scope of impact explicitly:** Clarify what capability this work adds to the discipline and define the realistic breadth of fields or material families it accelerates (e.g., extending from MOFs to COFs, HOFs, zeolites, or broader autonomous crystallography)—making clear *why it matters* without overreaching.
3. **Point to the next concrete scientific frontier:** Close not with vague humanitarian slogans ("solving global energy crises"), but with a sharp, testable next question or capability unlocked by this study.

A conclusion can return to the physical change that opened the paper, now seen through the design it motivated. Explain what can be reused, what must respond to a local perturbation and which new quantity can be estimated. Give a proposed extension its own paragraph if the reasoning shifts from a demonstrated result to a new decision. Competing structures might guide the choice of a discriminating reflection. Uncertainty in the order of two candidates might determine where to spend the next hour of sampling. End on the finding or the decision it makes possible. Omit ritual calls for further validation and last-minute qualifications.

*Example:*
> "Beyond this copper framework, our results establish periodic channel corrugation as a programmable potential-energy landscape rather than a passive geometric sieve. Varying linker torsional stiffness and node symmetry in covalent and hydrogen-bonded organic frameworks would test whether corrugation also controls the separation of close-boiling hydrocarbon isomers. Coupling conformational screening with in situ diffraction could identify which channel geometries persist during uptake."

---

## 14. Manuscript Revision

Treat revision as **multi-scale surgical refactoring**, never as surface-level synonym swapping. When revising an existing draft, diagnose problems from macro to micro:

1. **Structural and logical audit:** Extract every paragraph's single core assertion (or every figure title) and read them in sequence. Do they form a continuous, zero-skip deductive tree? Does the manuscript clearly articulate *why the field needs the work*, *where the difficulty lies*, *what shared problem the method resolves*, and *what the calibrated contribution and scope of impact are*?
2. **Causal and epistemic audit:** Inspect every causal connector (`because`, `therefore`, `which leads to`) for hidden logical leaps. Verify that experimental observations, theoretical calculations, and statistical correlations use verbs strictly matched to their proof strength.
3. **Information-flow audit:** Examine sentence openings and endings. Eliminate meta-discourse openers (`Fig. 2 shows`, `It is noteworthy that`), convert bare `This` into diagnostic shell nouns, and verify that new information lands in the stress position.
4. **Prose tightening:** Strip evaluative fluff, unpack stacked pre-modifiers, replace weak verb + abstract noun pairs with direct physical verbs, and break overloaded sentences so rhythmic variation emerges naturally.

When revising a user's manuscript, preserve every factual value, technical nuance, and experimental or computational condition strictly. Never invent data, alter reported conditions, or smuggle in stronger claims than the experiments support.

Read the revised version beside the source. Check words that can silently change a result, such as *at* versus *above*, *reduced* versus *eliminated*, *tested* versus *solved*, and *correlates with* versus *drives*. Preserve the species, comparator, direction, uncertainty, units, citation attachment and identity of the measured quantity. Replace sentences that defend the choice of metric with the result the metric measures. Read the final sentence of each paragraph for any retreat from its opening claim. If the two disagree, rewrite the claim to match the full evidence. The [30 sentence edits](references/sentence-edits.md) illustrate these decisions.

---

## 15. Elimination of Generic AI Prose

Generic LLM prose is recognizable not merely by a few cliché words, but by **distinctive structural and epistemological pathologies**. Detect and dismantle the underlying habits:

- **Meta-commentary syndrome:** Generic models constantly announce how important their own sentences are (`This groundbreaking finding underscores the crucial importance of...`). *Cure:* Delete self-praise entirely; let quantitative contrast and mechanistic clarity generate the sense of importance.
- **Compulsive rhetorical symmetry:** Overusing `Not only A, but also B`, `It is not merely X, rather it is Y`, artificial three-item adjective lists (`robust, scalable, and versatile`), and gratuitous em-dash asides creates a synthetic, press-release cadence. *Cure:* Let syntax reflect actual physical hierarchy rather than decorative symmetry.
- **Participial uplift tails:** Ending paragraphs with a sweeping present-participle promise (`..., thereby paving the way for next-generation sustainable technologies`). *Cure:* End on a concrete physical consequence, a quantitative comparison, or a specific transferable principle.
- **Smoothed, uniform paragraph shapes:** Default AI outputs allocate equal weight to minor and major points and wrap every paragraph in a neat bow. *Cure:* Allocate space strictly by scientific weight; stop cleanly once a point is proven.
- **Inflated pseudoscholarly diction:** Choosing Latinate fog (`synergistic interplay`, `facilitates the optimization of`, `delving into the intricate landscape`) over crisp physical English (`shortens diffusion paths`, `decouples impedance`, `suppresses rotation`). *Cure:* Ask which physical quantity actually increases, decreases, shifts, or locks into place, and name it directly.

Read the paragraph once with its evaluative language removed. If the reader can still reconstruct the geometry, the control and the consequence, the numbers and verbs are doing their work. Keep purposeful repetition of the same technical noun when a synonym would suggest a different physical quantity.

---

## 16. Editorial Judgment

Editorial judgment is knowing **what to leave out, where to slow down, and how to read like a skeptical flagship-journal editor**.

- **Apply the desk-triage test:** Before finalizing an Abstract, Introduction, or Conclusion, ask the two questions a Nature or Science handling editor asks in the first three minutes: *(1) What hard, shared problem is cracked here, and why could existing approaches not crack it?* *(2) How broad and substantive is the genuine advance across the field?* If either answer is blurred by modesty or masked by hype, sharpen it.
- **Slow down at the hardest conceptual turn:** Never rush past the single trickiest deduction in the paper while spending three paragraphs on routine PXRD or TGA confirmation. Allocate maximum explanatory patience to the step where a smart outsider is most likely to stumble.
- **Cut what competes with your thesis:** Even impressive secondary data can dilute a paper if they pull attention away from the core mechanism. Move supporting validations to the Supplementary Information and reference them succinctly. Keep results that change the interpretation with the claim they affect.
- **Respect domain idioms without drowning in jargon:** Use standard crystallographic, thermodynamic, and spectroscopic conventions accurately (`isosteric heat of adsorption`, `non-merohedral twinning`, `first coordination sphere`, `gate-opening threshold`), while keeping surrounding syntax effortless to parse.

Read the figure titles together. If the sequence jumps from an intervention to an application, look for the figure that explains the intermediate change. If two panels appear to disagree, check the observable, sample, conditioning and comparison before choosing the headline. A reversal can be the discovery.

---

## 17. Before-and-After Examples

The following five teaching examples imagine additional supporting evidence in the *After* versions. Their editorial purpose is to show how that evidence would change the prose. For an edit of the *Before* sentence alone, use the accompanying source-based alternatives.

### Example 1: Bridging a Logical Leap (Zero-Skip Deductive Continuity)
- **Before:** "Introducing fluorine atoms onto the ligand increases the hydrophobicity of the channels. Therefore, the framework shows excellent SO2/CO2 separation under humid conditions."
- **After:** "Fluorinating the channel walls raises the energetic cost of water clustering near the pore interior, preventing capillary condensation up to 60% relative humidity. Because the primary dipole-recognition pockets remain unobstructed by co-adsorbed water, the framework retains 88% of its dry-gas SO2/CO2 selectivity under humid flue-gas streams."
- **Why it works:** The original leaps directly from "fluorine → hydrophobicity" to "humid gas separation." The revision supplies the two missing physical steps—suppression of water clustering/condensation and preservation of unobstructed SO2 recognition pockets—making the deduction watertight.

*With the stated facts alone.* “Fluorination increases channel hydrophobicity. The framework also separates SO₂ from CO₂ under humid conditions.” Quantify water clustering, site occupancy and retained selectivity only from the corresponding measurements or calculations.

### Example 2: Articulating the Unifying Method-to-Shared-Bottleneck Spine
- **Before:** "We tested our automated pipeline on 90 datasets including MOFs, organic salts, disordered structures, and twinned crystals, and it successfully solved most of them with low R1 values."
- **After:** "Across the test set, several atom assignments fit the electron density of disordered frameworks, weakly diffracting microcrystals and non-merohedral twins. Our closed-loop engine uses local valence constraints to propose assignments and diffraction residuals to rank them. It recovered the reference structures for 72 of 90 experimental datasets."
- **Why it works:** Instead of listing a grab bag of solved samples, the revision names the shared decision across these cases, identifies what each step contributes and reports the number of correct structures.

*With the stated facts alone.* “The pipeline solved most of the 90 datasets with low R₁ values. The test set included MOFs, organic salts, disordered structures and twins.” Report the exact success count if supplied.

### Example 3: Calibrating Contribution Without Overclaiming or Underclaiming
- **Before (Underclaiming):** "In this work, we developed a model to predict MOF synthesis conditions from crystal structures, achieving an 82% top-five score on 600 structures, which may be helpful for researchers who want to synthesize similar MOFs."
- **Before (Overclaiming):** "Our groundbreaking AI model completely solves the long-standing grand challenge of materials synthesis, revolutionizing autonomous chemistry and enabling effortless synthesis of any porous material."
- **After (Calibrated):** "Across 600 curated frameworks, this physics-grounded model ranks candidate precursor–solvent–temperature combinations with a mean top-five score of 82% across validation folds. The reported combination ranks among the first five predictions for 96 of 120 blind test structures. By transforming archived crystallographic coordinates into quantitative synthetic priors, the model identifies five combinations to test for each target."
- **Why it works:** It avoids both timid underselling ("may be helpful") and empty hype ("completely solves"), clearly stating the verified capability, the disciplinary scope (reticular materials and porous molecular solids), and the exact mechanism of impact.

*With the stated facts alone.* “The model achieved a top-five score of 82% across 600 MOF structures.” Keep the definition of a hit explicit when a score combines multiple targets.

### Example 4: Eliminating Generic AI Prose and Meta-Commentary
- **Before:** "Delving into the intricate interplay between lattice flexibility and electronic transport—a pivotal yet underexplored realm in reticular chemistry—this work sheds light on a robust, tunable, and versatile platform, thereby underscoring its paramount potential for next-generation electronics."
- **After:** "Long-range electronic delocalization in crystalline frameworks typically demands rigid, coplanar conjugation that suppresses thermal lattice distortion. By anchoring redox-active linkers onto hinging metal chains, Co-MOF-A accommodates reversible structural strain while preserving continuous $\pi$-stacking pathways, decoupling mechanical compliance from carrier mobility."
- **Why it works:** Every cliché, em-dash detour, and empty promise disappears. The prose opens with a sharp physical conflict and resolves it through a concrete structural mechanism.

*With the stated facts alone.* “We investigated how lattice flexibility relates to electronic transport in crystalline frameworks.” A structural mechanism needs the actual geometry and transport evidence.

### Example 5: Tightening Syntax, Verb Agency, and Epistemic Alignment
- **Before:** "As shown in Fig. 4a, using DFT calculations, it was proven that the polymer modification of the 250-micrometer lithium-free MOF solid-state electrolyte causes a significant reduction in interfacial resistance, which leads to much higher room-temperature ionic conductivity."
- **After:** "Polymer infiltration into the interparticle voids of the 250-micrometer lithium-free MOF pellet reduces grain-boundary impedance while leaving the crystalline ion-transport channels intact (Fig. 4a). Room-temperature ionic conductivity rises by two orders of magnitude, and DFT nudged-elastic-band calculations indicate lower interfacial migration barriers."
- **Why it works:** Eliminates the meta-discourse opener and dangling participle, distinguishes a calculated barrier from a measured conductivity, breaks an overloaded sentence into a high-cadence mechanism sentence plus a sharp quantitative punch, and specifies the measurement temperature.

*With the stated facts alone.* “Polymer modification of the lithium-free MOF electrolyte (250 μm thick) was associated with lower interfacial resistance and higher room-temperature ionic conductivity (Fig. 4a).” Identify which transport quantities were measured or modeled and which quantities DFT actually supplied before assigning each result to a technique.

---

## 18. Final Quality Assessment

Before delivering any manuscript draft or revision, evaluate the finished text silently against six diagnostic tests. Revise wherever any test reveals friction:

1. **The Logical-Tree Audit (Zero Skips):** Read consecutive sentences as a chain of deductions. Could a sharp scientist outside the immediate sub-specialty trace every step from premise to conclusion without hitting an unstated leap?
2. **The Spine and Triage Audit:** Can an editor immediately locate (a) why the field needs this advance and where the core difficulty lies (Introduction), (b) the single crisp statement of how the approach resolves a shared bottleneck across difficult materials or cases (Abstract / Introduction / Discussion), and (c) the calibrated contribution and breadth of field impact (Abstract / Conclusion)?
3. **The Adjective-Stripping Test:** Mentally delete every evaluative adjective and adverb. Does the prose still stand solidly on structural specifics, quantitative contrasts, and precise verbs?
4. **The Stress-Position and Cadence Audit:** Check sentence openings and endings. Are physical subjects paired tightly with strong verbs? Do key findings land at sentence ends? Does sentence length breathe naturally rather than droning in uniform blocks?
5. **The Epistemic-Alignment Check:** Does every claim verb accurately match its source of proof—separating direct measurement, multi-modal inference, computational corroboration, and statistical correlation—while neither overclaiming nor hiding genuine significance?
6. **The Human-Voice Audit:** Read the prose aloud internally. Does it sound like an authoritative, deeply thoughtful scientist speaking cleanly to peers—free of synthetic symmetry, empty uplift tails, and translational stiffness?

Before delivery, remove defensive commentary, scope disclaimers and rhetorical retreats. Check that every material result, including contrary evidence and uncertainty, survives the edit. Check the manuscript for em dashes, including those rendered by LaTeX or a word processor. Rewrite the affected clauses for sense and rhythm. Check that the final comparison still names the correct condition, endpoint and reference.
