# Bolon et al. (2005) — Specificity versus stability in computational protein design

## Source

Bolon, Daniel N., Robert A. Grant, Tania A. Baker, and Robert T. Sauer (2005). [Specificity versus stability in computational protein design](https://doi.org/10.1073/pnas.0506124102). *Proceedings of the National Academy of Sciences of the United States of America*, 102(36), 12724–12729. Published online August 29, 2005; issue dated September 6, 2005. [Open full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC1200299/) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/16129838/).

## Overview

Bolon and colleagues redesign the interface of the bacterial adaptor protein SspB so that two distinct subunits preferentially assemble together instead of forming dimers with identical partners. They compare a design that optimizes the desired heterodimer's stability with a design that both favors the heterodimer and penalizes the two competing homodimers. Computational predictions are evaluated with protein expression, equilibrium denaturation, subunit-exchange assays, and crystallography.

The combined strategy produces a substantially more specific heterodimer, despite sacrificing its absolute stability. The positive-only strategy produces a stable desired complex but also permits stable competing complexes. This is direct evidence that maximizing the quality of a target considered in isolation can fail to realize the desired distribution of outcomes.

Under the project's razor, this is a genuine instance of negative selection: undesirable molecular states are selectively suppressed through altered interaction energies, and the suppression contributes substantively to the resulting population of assemblies. It is not merely a loss function written with a negative sign. The study also contains a second, distinct instance: computational pruning of rotamers that cannot participate in an optimum. These two levels should not be conflated.

## Relevant ideas

### 1. Positive design versus negative design

**Source:** p. 12724, abstract and introduction; pp. 12728–12729, Discussion.

The authors distinguish maximizing favorable interactions in a desired conformation from increasing unfavorable interactions in competing conformations. Both approaches change the same underlying molecular system, but direct design effort toward different states. Natural recognition depends on affinity, concentrations, and competition from other macromolecules; a stable complex is not necessarily a specific one.

In the redesigned system, let A and B denote different subunits. The target is AB; competing assemblies are AA and BB. Positive design can improve AB while leaving AA and BB viable. Negative design changes the physical compatibility of AA and BB, while positive design preserves useful compatibility between A and B.

**Project interpretation:** this is selection at the level of state occupancy, not deletion of a structural component or destruction of a molecule. The designer constructs new amino acid sequences that impose a selective physical pressure against unwanted assemblies. Homodimers remain possible, particularly when their corresponding partner is absent. Suppression is probabilistic and context-dependent rather than a logical veto.

The paper therefore illustrates a mechanism distinct from SELEX counterselection, which physically depletes unwanted molecular variants from a library. Here the engineered molecules themselves change the probabilities of subsequent assembly.

### 2. Similarity and correlated responses of competing alternatives

**Source:** p. 12724, introduction, paragraph beginning with the discussion of successful reengineering of protein–protein interactions.

The authors explicitly acknowledge that positive-only design has produced successful proteins, including an independently folding zinc-finger design, catalytic functions introduced into scaffolds, and a novel fold (references 1–4). They propose an explanation for why explicit negative design is not always required: if target-stabilizing changes have relatively uncorrelated effects on alternatives, favorable changes to the target may incidentally increase its advantage. Conversely, when alternatives are structurally similar, changes may stabilize them together.

**Project interpretation:** the relevant quantity is not merely whether an intervention improves the target but whether it discriminates between target and competitor. Where both respond similarly to the same intervention, improving the target alone may barely change its relative advantage. This provides a distinct rationale for exclusion beyond informational asymmetry: positive and negative effects may be coupled, necessitating interventions that break the coupling.

The structural-similarity explanation is the authors' hypothesis. The SspB comparison supports its plausibility but does not directly measure a distribution of mutation-effect correlations across systems or establish a threshold at which negative design becomes necessary. The observed example should not be promoted into a universal empirical law.

### 3. Formalizing specificity as an energy difference

**Source:** pp. 12724–12725, Methods, Computational Design; p. 12726, Table 1 and Computational Design results.

The desired assembly competes with alternative assemblies in the exchange equilibrium

$$
2AB \rightleftharpoons AA + BB.
$$

The stability design minimizes a calculated target energy, $E_{AB}$. The specificity design minimizes

$$
E_{\mathrm{opt}}=2E_{AB}-E_{AA}-E_{BB}.
$$

Here the calculated energies concern the modeled protein structures. The two negative terms reward sequences that make the competing homodimers less favorable. The coefficient of two reflects exchange stoichiometry. The denatured states are not explicitly included; the model uses a sequence-independent unfolded reference.

The corresponding thermodynamic quantity, if actual standard Gibbs free energies of the assemblies were available, would be

$$
\Delta G^\circ_{\mathrm{exchange}}=G^\circ_{AA}+G^\circ_{BB}-2G^\circ_{AB},
\qquad K_{\mathrm{exchange}}=\exp\left(-\frac{\Delta G^\circ_{\mathrm{exchange}}}{RT}\right).
$$

A positive exchange free energy favors the heterodimer side under the corresponding equilibrium conditions. This equation is a thermodynamic interpretation, not a claim that the paper's calculated force-field scores are measured free energies. Species concentrations and total subunit composition also matter.

**Why this qualifies:** the mathematical formulation is a scalar optimization, which by itself would fail the project definition. It qualifies because its negative terms represent distinct physical competitor states and the selected sequences demonstrably reduce their occupancy. The sign convention is incidental; the discriminating physical consequence is essential.

**Boundary:** the objective is a soft, compensatory preference, not a guaranteed exclusion constraint. An extreme predicted penalty against competitors can offset poor predicted target stability. A minimum acceptable target stability constraint or a multiobjective formulation would be a possible extension, not a method demonstrated in this paper.

### 4. Direct comparison and quantitative evidence

**Source:** pp. 12725–12727, Computational Design, Dimerization Preferences and Thermodynamic Stability; Tables 1–2; Figs. 1–2.

The authors vary four interface positions in each subunit (12, 15, 16 and 101), holding the remaining structure fixed. Figure 1 depicts the symmetric wild-type interface and the two asymmetric redesigned interfaces. The four-letter sequences below describe only those four positions, not the complete proteins.

**Calculated results (Table 1; kcal/mol):**

| Design | Interface sequences A/B | Target energy | Specificity objective |
|---|---|---:|---:|
| Wild type | LAYV/LAYV | -76.3 | 0.0 |
| Stability | FAFI/LALI | -84.1 | -33.4 |
| Specificity | LSLA/YGFM | -66.7 | -62.9 |

The positive-only design is predicted to have the most favorable target energy. The combined design has the greatest calculated relative preference for heterodimerization, even though its target energy is less favorable than the wild-type value. Interestingly, the stability-only design also receives a favorable calculated specificity score when its competitors are assessed afterward. Experiments subsequently show that this predicted incidental specificity is not realized.

**Experimental results (Table 2):** the positive values below are the reported free energies of dissociation/unfolding at 30°C without urea, extrapolated from a two-state denaturation model. Higher values indicate greater stability. They are not directly comparable in magnitude or sign with the calculated scores above.

| Species or sample | Urea midpoint (M) | Dissociation/unfolding free energy (kcal/mol) |
|---|---:|---:|
| Wild-type LAYV homodimer | 6.7 | 23.6 |
| FAFI homodimer | 6.7 | 24.3 |
| LALI homodimer | 6.7 | 25.6 |
| FAFI + LALI mixture | 6.7 | 25.6 |
| LSLA homodimer | 3.6 | 14.5 |
| YGFM homodimer | 4.0 | 17.5 |
| LSLA/YGFM heterodimer | 4.6 | 20.1 |

The FAFI + LALI value is an effective fit for a mixture of dimer species with similar stability, not a separately isolated heterodimer stability measurement. The combined-design heterodimer is less stable than wild-type SspB and the positive-only design mixture, but more stable than either of its own homodimers. Relative preference is achieved principally by producing much less stable competing states.

The authors estimate 99% heterodimer occupancy for an equimolar LSLA/YGFM mixture from the denaturation data (p. 12726; Fig. 2A). This is a model-derived equilibrium estimate, not a direct count of molecules or evidence of 99% occupancy in arbitrary environments.

Three complementary experimental observations matter:

- Analytical ultracentrifugation finds all four individual mutant proteins capable of forming dimers at the reported concentration. The design does not render competing assemblies impossible.
- Urea denaturation curves (Fig. 2A) distinguish the combined-design heterodimer from its less stable homodimers. The positive-only mixture has a curve indistinguishable from the corresponding homodimers. The two-state model is supported by additional concentration-dependence and circular-dichroism checks for LSLA, reported without displayed data.
- Ion-exchange chromatography after 24 hours of subunit exchange (Fig. 2B) shows wild-type and positive-only samples redistributing among dimer species, whereas the combined-design heterodimer remains the only detectable species. Heating or denaturant treatment yielded the same result according to the authors, addressing the alternative explanation of slow dissociation (data not shown).

**Established result:** for these tested designs, explicit competitor destabilization achieves specificity at an absolute stability cost. This is evidence for complementarity of positive and negative design, not an experimental comparison with negative-only design.

### 5. Constructing discriminatory interactions

**Source:** p. 12726, Computational Design, Fig. 1; p. 12728, Fig. 3 and structural discussion.

The specificity design makes complementary asymmetric side-chain packing possible: bulky Tyr, Phe, and Met groups in one subunit pair with smaller Leu, Leu, and Ala groups in the other; a small Gly accommodates an opposing Ser. The corresponding symmetric homodimer interfaces pack less effectively in the model.

The authors note that buried Ser is unusual in protein design because of its polar character, yet its shape makes it useful in this interface. Cysteine was deliberately excluded to avoid complications from disulfide formation. They suggest it could improve target stability, but do not test that possibility here.

**Project interpretation:** a feature may be worth constructing or retaining not because it maximizes the target's score in isolation but because it helps discriminate against an alternative. The presence of new structural features is fully compatible with negative selection. The Cys restriction is a separate, minor example of feasibility screening by anticipated experimental complications, not a new general mechanism.

### 6. Negative design requires credible models of undesirable states

**Source:** pp. 12724–12726, Methods and Computational Design; p. 12729, Discussion.

The search holds the protein backbone fixed to make calculations tractable. But a real competing conformation may relax, moving atoms to alleviate steric overlaps. With a steep repulsive van der Waals potential and a rigid backbone, small modeled overlaps can produce enormous, physically misleading penalties. Without correction, the authors found their optimization selecting sequences with poor predicted heterodimer stability because of large predicted penalties to the homodimers.

They cap unfavorable van der Waals terms at 5 kcal/mol per interaction in the homodimer calculations only. The target uses the standard potential. The cap reduces reliance on precise magnitudes of severe clashes and is intended to approximate structural relaxation. This is a heuristic correction, not a demonstrated universal physical limit, nor a cap on total homodimer energy.

**Project interpretation:** this is a failure of the representation of rejected alternatives. A competitor may be rejected only in an overly rigid model while remaining viable in the real system. Excessively rewarding modeled failure can sacrifice useful target properties without achieving the intended exclusion. The remedy is to improve the model of the competing state and, where appropriate, bound uncertain penalties.

This is a particularly important counterweight to the assumption that identifying what is bad is always easier than specifying what is good. Explicit negative design may require substantial knowledge of how an unwanted state can adapt in response to the intervention.

### 7. Dead-end elimination as a distinct computational mechanism

**Source:** pp. 12724–12725, Methods, Computational Design; pp. 12725–12726, Results and Discussion; references 22–23.

The authors use the ORBIT protein-design software and the dead-end elimination (DEE) algorithm to optimize side-chain geometry. The stability-only search reportedly reduces a space of $10^{16}$ possible rotamer combinations to its final solution in approximately one minute on the reported hardware. For the combined design, each candidate homodimer sequence is first restricted to rotamers consistent with that sequence, then optimized by DEE. The resulting homodimer energies are precomputed, making subsequent evaluations of heterodimer candidates cheaper.

The final specificity optimization uses Monte Carlo search, with $10^9$ total steps reported; the best solution appears after $7.7\times10^4$ steps. Ten repetitions with different random seeds give the same solution. The authors regard this as evidence suggesting global optimality; repeated agreement does not establish a proof.

**Algorithmic context (external antecedents, not derived by Bolon et al.):** DEE eliminates rotamers shown by energy bounds to be incapable of belonging to a minimum-energy configuration in a specified discrete energy model. Desmet et al. (1992, ref. 23) provide the foundational theorem, and Pierce et al. (2000, ref. 22) develop stronger elimination criteria using conformational splitting. A sound exclusion bound protects the modeled optimum, not necessarily the physically best protein.

The paper thus demonstrates that positive-only design at the level of objectives can employ negative selection at the level of its search algorithm. Conversely, a negative-design objective can be optimized using a stochastic algorithm rather than exclusively through eliminative search. The objective and solver are logically separate.

### 8. Structural verification, representational adequacy, and cumulative refinement

**Source:** pp. 12727–12728, Predicted vs. Experimental Stabilities and Crystal Structure of the Heterodimer; Figs. 2C and 3; Table 3.

The measured and calculated stability values correlate positively ($R=0.78$, Fig. 2C), but the authors describe the correlation as insufficient for detailed prediction. Approximate potentials and structural relaxation are offered as explanations. The predicted advantage of the positive-only heterodimer over its homodimers is a concrete failed prediction. A sound computational exclusion rule cannot repair an inaccurate physical model.

The specificity-design heterodimer was crystallized, initially producing symmetry-averaged electron density at the engineered side chains. The researchers engineered an 18-residue relative tail extension to bias against equivalent packing, obtained a C2 crystal, and resolved the structure at 2.0 Å (Table 3; [PDB 1ZSZ](https://www.rcsb.org/structure/1ZSZ)). Figure 3 compares wild-type and redesigned folds, experimental electron density, and modeled side-chain geometries. The main-chain RMSD is 0.4 Å, comparable to the variation between wild-type crystal structures, and most designed side-chain arrangements are approximately correct. Phe-16 shows a substantial angular discrepancy, with weak density and high B factors suggesting possible multiple conformations.

The experimental structure scores about 1 kcal/mol more favorably under the design energy function than the computed design. The authors suggest that the relevant rotamers might have been selected had they been included. A richer rotamer library could improve accuracy while greatly increasing computational cost. This illustrates representational omission rather than a failure necessarily attributable to the solver.

The authors also propose varying additional interface residues in a second design stage, because unchanged symmetric interactions probably stabilize the competing homodimers. Whether progressive local redesign is more efficient than allowing all positions to vary at once is explicitly left open (p. 12728). This is a promising connection to cumulative adaptation and staged search, not an established performance result.

The crystallographic intervention itself is a narrow auxiliary instance of suppressing an unwanted experimental arrangement to reveal distinguishable structure. The chromatography and purification steps are ordinary separation methods already represented in the catalogue. Neither warrants a separate entry.

### 9. Intellectual lineage and applications

**Source:** p. 12724, introduction; pp. 12728–12729, Discussion and references.

The authors credit Wilson, Mace and Agard (1991, ref. 5) and Yue and Dill (1992, ref. 6) in their account of negative design. The latter investigates sequences that favor a target fold while avoiding degeneracy with alternatives. They particularly credit Havranek and Harbury (2003, ref. 7) with a theoretical framework for specificity optimization. Kortemme et al. (2004, ref. 8) and Ali et al. (2005, ref. 10) are cited as other approaches. Their own earlier study (2004, ref. 9) used a designed SspB heterodimer to investigate adaptor-mediated substrate delivery.

The authors claim, with a qualification about their knowledge, the first direct experimental comparison of stability and specificity strategies in computational protein design. This should not be interpreted as a claim to have invented negative design. The earlier antecedents are significant because the terminology and rationale developed independently of the project's broader framework.

The proposed applications include designing specific protein interaction pairs and biochemical signaling networks. This paper establishes a particular assembly preference, not the successful construction of an entire orthogonal signaling network.

## Key quotations

All quotations are brief excerpts verified against the supplied PDF. The surrounding interpretation is paraphrase rather than quotation.

1. **“effects are more likely to be correlated”** — p. 12724, introduction, final paragraph of left column. This identifies the authors' proposed reason for competitor destabilization: structural similarity can couple the consequences of target-directed changes across different states.
2. **“specificity was achieved at the cost of stability.”** — p. 12729, Discussion, first paragraph. This captures the central experimentally supported trade-off: the relative preference for the desired state can improve while its absolute stability falls.
3. **“model accurately the energetic effects of destabilizing mutations”** — p. 12729, Discussion, second paragraph. This identifies a central modeling challenge: negative design depends on knowing how competing states actually respond, including their ability to relax.

## Synthesis

### Selective suppression can be encoded in a constructed system

Negative selection need not be a sequential procedure that removes candidates from a list. Here the designed system generates a selective pressure, altering the distribution of possible molecular assemblies. The effect emerges when the molecules interact. Construction of a new structure and subsequent suppression of alternative states are complementary parts of the process.

The project definition already encompasses this: selective suppression can alter a population or system without literal elimination. No expansion of the definition is necessary. The common pattern's iterative candidate-testing loop is one implementation, not a requirement for every qualifying mechanism.

### Relative performance versus absolute quality

As an abstract analogy, let $s_T$ be a desirable state's score (higher is better) and $s_C$ a competitor's score. Its relative advantage is $m=s_T-s_C$. A change improves the margin when $\Delta s_T-\Delta s_C>0$, even if $\Delta s_T<0$. A target can therefore get worse in isolation while becoming more competitive. For multiple competitors, their joint influence and accessibility matter; a single gap need not capture aggregate competition.

This is an original cross-disciplinary synthesis rather than an additional finding of the paper. Its connection to the SspB result is direct, but a proposed general correlation principle needs broader testing. It also shows why comparisons must measure both relative and absolute performance. A system with a uniquely preferred yet insufficiently stable state may still fail.

### Connections to the existing framework

- **Biology:** SELEX counterselection suppresses binding to unwanted targets by depleting a candidate pool; thymic negative selection removes self-reactive cells. Protein negative design instead alters interaction propensities. All discriminate against unwanted alternatives, but the units and mechanisms differ.
- **Computer science:** DEE is an instance of sound search-space pruning, akin to dominance-based exclusion. The negative-design objective itself is not a proof of infeasibility. Candidate elimination and physical state suppression belong at different levels of explanation.
- **Psychology and decision-making:** the paper's energy penalty is compensatory, unlike a hard veto. The example cautions against treating every negative criterion as non-compensatory.
- **Engineering and design:** a useful analogy is an engineered interface that admits intended interactions while obstructing incompatible ones. Specificity is a property of relations among configurations, not just individual component quality. This is not equivalent to indiscriminate subtraction.
- **Cybernetics:** changing physical couplings can enable desired outcomes by preventing competing interactions. Unchanged favorable symmetric interactions suggest a possible role for staged adaptation, but the paper does not establish component independence or the efficiency gains studied by Ashby.
- **Scientific method and epistemology:** the actual measurement of competing assemblies serves as an independent check against model-predicted exclusion. Experiments on the target alone would not distinguish the central claims.
- **Economics, risk, and uncertainty:** the result qualifies the via negativa intuition about asymmetric knowledge. Knowing the alternatives and accurately modeling their response may make negative design more expensive or difficult. The rationale here is discrimination under coupled responses, not the general superiority of removal under uncertainty.

## Limitations and boundaries

1. **Scope of evidence:** a single SspB redesign system with two selected engineered designs and wild-type comparison. No systematic sample of design problems or mutation correlations establishes general superiority. The two objectives also use different search procedures, so this is not a fully controlled factorial comparison of objectives and solvers.
2. **No negative-only arm:** the successful method combines positive and negative design. The paper cannot establish that competitor penalties alone are sufficient or more effective than constructive design.
3. **Finite competitor set:** AA and BB are explicitly modeled. Unfolded states, alternative folds, aggregation, and other cellular partners are not comprehensively evaluated. Specificity against known competitors does not establish universal selectivity or physiological functionality.
4. **Partial suppression:** homodimers remain physically possible. The 99% result is a calculated conditional occupancy, supported by exchange experiments, not proof of absolute exclusion. Protein concentration, composition, and conditions matter.
5. **Absolute performance:** the specificity-design target is itself less stable. The earlier observation of poor solubility for truncated variants (p. 12726, footnote) also underscores the importance of properties beyond the modeled objective.
6. **Model and measurement limits:** the fixed backbone, discrete rotamers, approximate force field, constant unfolded reference, and capped competing-state energies limit accuracy. The small-set stability correlation and the predicted but unrealized positive-only specificity make this explicit. The structure validates much of the target geometry but does not directly establish all homodimer geometries or energies. Some corroborating experiments are reported without displayed data.
7. **Search versus reality:** DEE soundness is conditional on the modeled discrete energy problem. Monte Carlo convergence across seeds is suggestive, not a proof. The true optimum may be outside the candidate representation.
8. **Source inconsistencies:** the Methods amino-acid list on p. 12724 omits Met, which appears in the reported YGFM solution. The crystallography Methods on p. 12725 list both Gly-15 and Phe-15, whereas the design Results, Table 1 and Fig. 3 indicate Phe-16. The modeled homodimer label YFGM/YFGM on p. 12726 also conflicts with YGFM elsewhere. These discrepancies are present in the supplied print text; the residue identities used in this review follow the consistent Results, tables and figures, without assuming how the Methods list arose. They limit exact reproduction of the calculations but do not overturn the comparative measurements.

The important boundary decision is that penalization qualifies when it actually performs selective suppression, rather than whenever an objective is minimized. A protein that is simply stabilized, a random restriction of candidate rotamers, or a numerical energy cap alone is not a distinct negative-selection mechanism. The cap is an enabling correction to a mechanism, not the mechanism itself.

## Contributions to the catalogue

The following proposals are in the order of the existing sections of `index.md`. They are complete entries, not diffs. No change to the working definition, common pattern, boundaries, or foundational further reading is necessary.

### Biology, ecology, and agriculture

**REPLACE — Negative design of proteins.**

The existing entry identifies the mechanism correctly but lacks the paper's strongest evidence and the important distinction between absolute stability and relative specificity.

```markdown
**Negative design of proteins.** Protein engineering can promote a particular fold or binding interaction by destabilizing competing conformations or unwanted interactions, rather than solely stabilizing the target state. In a direct comparison, combined positive and negative design produced a highly specific SspB heterodimer at the cost of absolute stability, whereas positive design alone also permitted stable competing homodimers. See Bolon et al. (2005), [Specificity versus stability in computational protein design](https://pmc.ncbi.nlm.nih.gov/articles/PMC1200299/), pp. 12724–12729, especially Tables 1–2 and Fig. 2, and Havranek and Harbury (2003), [Automated design of specificity in molecular recognition](https://doi.org/10.1038/nsb877).
```

### Computer science

**REPLACE — Search-space pruning.**

DEE is a named, technically important independent realization of sound pruning. It is sufficiently similar to the existing mechanism that a separate entry would be redundant. All existing references and qualifications are preserved.

```markdown
**Search-space pruning.** Exclude impossible or inferior values, partial assignments, or branches using constraints and bounds, avoiding the exploration of their descendants. Constraint propagation, backtracking, alpha–beta pruning, branch and bound, and dead-end elimination of protein side-chain configurations illustrate the approach; sound rejection preserves relevant solutions within the modeled search space, whereas heuristic rejection can discard viable alternatives. See [constraint satisfaction problems](https://en.wikipedia.org/wiki/Constraint_satisfaction_problem), [alpha–beta pruning](https://en.wikipedia.org/wiki/Alpha%E2%80%93beta_pruning), [branch and bound](https://en.wikipedia.org/wiki/Branch_and_bound), Campbell (1960), [Blind Variation and Selective Retention](https://doi.org/10.1037/h0040373), §4 (reprint p. 106), Desmet et al. (1992), [The dead-end elimination theorem and its use in protein side-chain positioning](https://doi.org/10.1038/356539a0), and Bolon et al. (2005), [Specificity versus stability in computational protein design](https://doi.org/10.1073/pnas.0506124102), pp. 12724–12725 (Computational Design).
```

### Principles and limitations

**ADD — Specificity through competitor suppression.** Insert immediately after **Context and overlap among alternatives.**

This principle is distinct from the existing entry on overlapping candidate features. It concerns correlated responses to interventions and the possibility of improving relative preference while losing absolute quality. The conditional wording preserves the distinction between the authors' hypothesis and their demonstrated trade-off.

```markdown
**Specificity through competitor suppression.** Improving a desired state may also improve structurally or functionally similar competitors, making selective destabilization or suppression of competing states necessary for discrimination. Relative preference can increase even as the absolute quality of the desired state declines, so assess both specificity and minimum acceptable performance. See Bolon et al. (2005), [Specificity versus stability in computational protein design](https://doi.org/10.1073/pnas.0506124102), p. 12724 (introduction), Tables 1–2, Fig. 2, and pp. 12728–12729 (Discussion).
```

**ADD — Modeling competing states and bounding penalties.** Insert immediately after **Criterion fidelity and the precision effect.**

The paper shows a distinctive failure mode: an undesired state can appear impossible under an excessively rigid representation, and disproportionately rewarding its modeled failure can select an inferior target. The entry is complementary to criterion fidelity and representational adequacy, but focuses on competitor adaptation and penalty calibration.

```markdown
**Modeling competing states and bounding penalties.** Negative design requires credible estimates of how undesirable alternatives respond to an intervention, including their capacity to adapt or relax; an excessively rigid model can exaggerate their apparent failure. Where rejection is implemented through soft penalties, bounding unreliable penalty magnitudes or imposing minimum target-performance constraints can help prevent sacrificing desired properties for illusory exclusion. See Bolon et al. (2005), [Specificity versus stability in computational protein design](https://doi.org/10.1073/pnas.0506124102), pp. 12725–12726 (Computational Design) and p. 12729 (Discussion).
```

The minimum-performance constraint is a proposed general remedy inspired by the paper, not a procedure the authors tested; the bounded penalty is the actual procedure reported.

### Editorial summary

| Section | ADD | REPLACE |
|---|---:|---:|
| Biology, ecology, and agriculture | 0 | 1 |
| Computer science | 0 | 1 |
| Principles and limitations | 2 | 0 |
| **Total** | **2** | **2** |

No deletions or mergers. No separate entries for rotamer discretization, steric complementarity, exclusion of cysteine, purification, crystallographic packing, or Monte Carlo search: these are applications, implementation details, ordinary constructive mechanisms, or already covered mechanisms. The proposed staged redesign remains a research hypothesis. The existing boundary against equating minimization with negative selection is adequate, and the foundational reading list remains interdisciplinary rather than becoming a specialized bibliography.

## Research directions

The following are proposed investigations, not results from Bolon et al.

### 1. Determine when competitor suppression adds value

Construct or simulate design landscapes with adjustable correlation between target and competitor responses to interventions. Compare positive-only, negative-only, combined, and random-selection baselines under matched search budgets. Measure absolute target stability, competitor occupancy, relative margin, and the cost of achieving a minimum acceptable target performance. Test whether explicit negative design becomes more valuable with increasing positive response correlation, controlling for competitor number and baseline energy gaps. Test the converse: positive-only design may suffice for weakly correlated or already disfavored alternatives.

### 2. Map the specificity–stability frontier

Rather than treating the paper's two selected designs as the complete trade-off curve, vary the weight of competing-state penalties, or optimize specificity subject to a lower bound on target quality. Estimate a Pareto frontier and determine whether an apparent trade-off is intrinsic to the accessible design space or merely a consequence of chosen objectives and search limitations. Include a negative-only arm to test whether positive stabilization remains essential.

### 3. Calibrate rejection against adaptive alternatives

Compare rigid competitor models, relaxed models, and capped penalties against independently measured competitor behavior. Vary the cap and quantify false exclusion, actual specificity, target stability, and computation time. A testable conjecture is that inaccurate competitor modeling can make increasingly severe negative design counterproductive, and that a validated bound reduces this failure mode. The optimal cap need not generalize across proteins.

### 4. Account for incomplete competitor models

Optimize against a small set of known competitors, then evaluate held-out competing states, including alternative assemblies and unfolded or aggregated states where relevant. Compare fixed competitor sets with adaptive discovery of high-occupancy competitors followed by redesign. This suggests an analogy to counterexample-guided synthesis: find a concrete unwanted state that survives, incorporate it into design, and repeat. The analogy is methodological; the 2005 paper does not implement this loop. Measure the cost of discovering new competitors and the stability sacrificed when adding exclusions.

### 5. Compare staged redesign with joint optimization

Test the authors' suggestion of sequentially extending the set of redesigned positions against a single search over all positions. Use equal computational budgets, several starting structures, and multiple search seeds; measure the best achieved stability and specificity, computational cost, and whether early decisions restrict later possibilities. Compare with the existing cumulative-adaptation entry: incremental selection helps only if retained partial improvements remain useful under later changes.

### 6. Separate model-level correctness from physical success

Benchmark DEE with different rotamer libraries and energy potentials. Record how much search space is eliminated, which solutions are optimal under the modeled objective, and which candidates perform best experimentally. Include independent evaluation of rejected candidates where feasible. The distinction between sound pruning and sound physical prediction is a transferable lesson for surrogate-based selection in engineering and science.

## References

The primary paper was read in full. The following antecedents and extensions are linked for further investigation; their bibliographic records and available abstracts were checked where needed, but they were not subjected to a full-text literature review in this document.

- Bolon, D. N., Grant, R. A., Baker, T. A., & Sauer, R. T. (2005). [Specificity versus stability in computational protein design](https://doi.org/10.1073/pnas.0506124102). *PNAS*, 102(36), 12724–12729. [Full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC1200299/).
- Wilson, C., Mace, J. E., & Agard, D. A. (1991). [Computational method for the design of enzymes with altered substrate specificity](https://pubmed.ncbi.nlm.nih.gov/1856870/). *Journal of Molecular Biology*, 220(2), 495–506. Primary paper ref. 5.
- Yue, K., & Dill, K. A. (1992). [Inverse protein folding problem: designing polymer sequences](https://doi.org/10.1073/pnas.89.9.4163). *PNAS*, 89(9), 4163–4167. Primary paper ref. 6.
- Desmet, J., De Maeyer, M., Hazes, B., & Lasters, I. (1992). [The dead-end elimination theorem and its use in protein side-chain positioning](https://doi.org/10.1038/356539a0). *Nature*, 356, 539–542. Primary paper ref. 23.
- Pierce, N. A., Spriet, J. A., Desmet, J., & Mayo, S. L. (2000). [Conformational splitting: A more powerful criterion for dead-end elimination](https://onlinelibrary.wiley.com/doi/10.1002/1096-987X%28200008%2921%3A11%3C999%3A%3AAID-JCC9%3E3.0.CO%3B2-A). *Journal of Computational Chemistry*, 21(11), 999–1009. Primary paper ref. 22.
- Havranek, J. J., & Harbury, P. B. (2003). [Automated design of specificity in molecular recognition](https://doi.org/10.1038/nsb877). *Nature Structural Biology*, 10, 45–52. Online December 2, 2002; issue year 2003. Primary paper ref. 7.
- Bolon, D. N., Wah, D. A., Hersch, G. L., Baker, T. A., & Sauer, R. T. (2004). [Bivalent tethering of SspB to ClpXP is required for efficient substrate delivery: a protein-design study](https://pubmed.ncbi.nlm.nih.gov/14967151/). *Molecular Cell*, 13(3), 443–449. Primary paper ref. 9.
- Kortemme, T., Joachimiak, L. A., Bullock, A. N., Schuler, A. D., Stoddard, B. L., & Baker, D. (2004). [Computational redesign of protein-protein interaction specificity](https://doi.org/10.1038/nsmb749). *Nature Structural & Molecular Biology*, 11, 371–379. Primary paper ref. 8.
- [Specificity in computational protein design](https://pubmed.ncbi.nlm.nih.gov/20670934/) (2010). A later review, identified for future investigation rather than used as a substitute for the supplied source.
- Protein Data Bank [1ZSZ](https://www.rcsb.org/structure/1ZSZ) (redesigned heterodimer) and [1OU9](https://www.rcsb.org/structure/1OU9) (wild-type design scaffold), identified in the supplied article. Coordinates were not independently analyzed.

