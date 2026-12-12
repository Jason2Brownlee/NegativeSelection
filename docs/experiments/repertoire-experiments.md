---
title: Negative Selection — Repertoire Construction and Experimental Directions
---
# Negative Selection under Incomplete Knowledge: Preliminary Experimental Directions

*Negative Selection Research · Preliminary research proposal · 13 December 2026 · Version 0.1*

## 1. Motivation and working thesis

Negative selection may make otherwise difficult problems tractable by exploiting an asymmetry in available knowledge: we sometimes know how to recognize unacceptable candidates without knowing how to construct the best candidate or even how to specify success in full. The asymmetry concerns knowledge of different aspects of the same task, not asymmetric information between economic agents.

Distinguish **constructive knowledge** (how to produce a successful solution) from **discriminative knowledge** (how to recognize incompatible, undesirable or unnecessary candidates). A partial negative specification can be useful even when the positive specification is incomplete. This is a conditional advantage, not a definition of all negative selection.

The immune system provides a motivating analogy. Diverse lymphocyte receptors are generated through mechanisms including somatic recombination, and developing T cells with strong self-reactivity are typically eliminated or diverted into regulatory lineages. Positive selection, peripheral tolerance, clonal expansion and other mechanisms complement this process. The system does not need an exhaustive list of future pathogens to prepare a diverse repertoire capable of responding to some previously unseen antigens. This is not a claim of exhaustive pathogen coverage, nor that negative selection alone constructs effective immunity. See [central tolerance](https://en.wikipedia.org/wiki/Central_tolerance) and [thymocyte selection](https://en.wikipedia.org/wiki/Thymocyte).

Two strategies follow:

- **Discovery by exclusion:** progressively narrow a space of possible solutions, explanations or actions using discriminating tests.
- **Construction by censoring:** generate a diverse population of potentially useful instruments, exclude those with known undesirable properties, and retain a repertoire for future use.

The second is especially interesting because exclusion participates in a constructive process. The output is not necessarily a single solution: it may be a population of admissible instruments whose collective coverage is more useful than any individual member.

**Working hypothesis:** Under uncertainty about future requirements, eliminating known defects while preserving complementary diversity may outperform optimization against anticipated requirements, particularly when negative criteria transfer across environments more reliably than positive performance estimates.

This hypothesis may fail. Negative selection supplies neither guaranteed coverage nor a guarantee of useful individual survivors. It can be combined with positive selection, and its advantage must be measured against competent alternatives under comparable resource budgets.

## 2. Candidate application domains

The following are preliminary research opportunities, not claims of undiscovered or unused techniques. The references identify established neighboring approaches. A targeted literature review of each domain is needed before making novelty claims.

### 2.1. Artificial immune systems for reasoning

Generate a population of candidate reasoning critics, represented as executable predicates, small programs or language-model agents. Reject critics that flag independently validated arguments as erroneous. Retain admissible critics with complementary detection behavior and use them to test new arguments.

![Construction of a repertoire of reasoning critics by censoring false alarms.](repertoire-figures/reasoning-critics.svg)

*Figure 1. Candidate critics are censored against trusted reasoning examples. The retained repertoire is subsequently evaluated for coverage of unfamiliar errors.*

**Knowledge asymmetry.** Examples of valid reasoning are available, whereas the space of possible reasoning errors is difficult to enumerate. The same example constitutes positive evidence about an argument and a negative test of a critic that wrongly rejects it.

**Existing work.** Automated hypothesis falsification and ensembles of AI judges are related. The [POPPER system](https://proceedings.mlr.press/v267/huang25n.html) (Huang et al., 2025) automates sequential hypothesis falsification. Forrest et al. (1994), [Self-Nonself Discrimination in a Computer](https://doi.org/10.1109/RISP.1994.296580), provide the direct computational analogue of detector censoring. Neither analogy by itself establishes superiority in reasoning tasks.

**Experiment.** Begin with propositional logic, where validity is decidable by a truth table or solver for small instances. Generate critics from a restricted grammar of syntactic and semantic predicates. Use valid arguments to censor false alarms; assess detection on invalid arguments, holding out entire inference-error families and larger formulas. Compare against hand-written rules, random critics, critics optimized on labeled errors, and a hybrid using censoring and coverage selection. Include a complete solver as an accuracy and cost reference. Measure false alarms, missed errors, unique contribution per critic, coverage, and evaluation cost. Test whether a repertoire provides value when exhaustive verification is expensive, rather than claiming to improve on exact verification where it is cheap.

**Failure condition.** A critic that never objects trivially survives; valid but unrepresentative training arguments permit spurious objections. An error outside the representational reach of the critic grammar may remain invisible regardless of repertoire size. Functional coverage must be independently evaluated.

### 2.2. Machine learning by negative selection of models

Generate multiple models with adequate predictive performance. Eliminate models exhibiting identifiable undesirable behaviors, such as dependence on known nuisance variables, instability under perturbation or violations of physical constraints. Preserve distinct admissible models rather than automatically selecting the model with the best validation score.

![Direct model optimization compared with exclusion of defective regions and preservation of viable model diversity.](repertoire-figures/model-selection.svg)

*Figure 2. Schematic distinction between choosing an individual optimum and retaining diverse admissible candidates. The latter may still use positive optimization for generation or final choice.*

**Knowledge asymmetry.** We may know that certain prediction behaviors are untrustworthy without being able to specify the model that will generalize best.

**Existing work.** D'Amour et al. (2022), [Underspecification Presents Challenges for Credibility in Modern Machine Learning](https://www.jmlr.org/papers/v23/20-1335.html), demonstrate that predictors with similar in-domain performance can behave differently in deployment. Rashomon sets, invariant learning, constrained learning and robust optimization are neighboring approaches.

**Experiment.** Train a population of small classifiers on synthetic data with both causal and nuisance features, then screen for specified counterfactual invariances. Vary spurious-correlation strength, the amount of causal knowledge, the correctness of the invariances and the severity of distribution shift. Compare empirical-risk minimization, regularization, invariance-penalized optimization, veto filtering and hybrid diversity selection. Measure held-out accuracy, worst-group loss, safety violations, retained functional diversity and total training/test cost. Use an independent deployment rule for selecting or combining surviving models; do not choose the best survivor retrospectively without counting the information required.

**Failure condition.** Incorrect invariance assumptions can exclude good models. A sufficiently informative training distribution or well-specified robust objective may make direct optimization preferable. Filtering does not guarantee that any retained model generalizes.

### 2.3. Self-discovering software test systems

Automatically generate candidate failure detectors or test oracles and censor those that produce false alarms on trusted executions. Deploy the surviving repertoire to detect unfamiliar implementation defects.

**Knowledge asymmetry.** Correct executions can be sampled, while future bugs cannot be completely enumerated. A detector may describe what must never occur rather than predict the entire correct output.

**Existing work.** [Daikon](https://plse.cs.washington.edu/daikon/) discovers likely program invariants dynamically. [Metamorphic testing](https://en.wikipedia.org/wiki/Metamorphic_testing) tests relations among executions when a conventional oracle is difficult to obtain. Automated oracle generation and mutation testing are also relevant baselines.

**Experiment.** Generate predicates over input-output pairs from a grammar. Use trusted sorting, collection or numerical routines as the self set. Test retained detectors against independently mutated implementations, holding out mutation families. Start with sorting (order and multiset preservation are clear reference properties), then move to functions where a complete oracle is costly or unavailable. Include dynamic invariant detection, hand-written property tests, random detectors and detectors positively selected on known mutants. Record detection of non-equivalent mutants, false alarms on held-out correct executions, cost, overlap between detectors and structural coverage gaps. Use exact reference outputs for evaluation only where available.

**Failure condition.** Finite trusted executions may fail to exercise valid edge cases. Detectors that merely restate the complete specification provide little novel advantage; exact comparison can dominate where cheap. Equivalent mutants must not be counted as genuine failures.

This is a strong initial domain because experiments can be small, reproducible and objectively evaluated. Its research value is in comparative performance and generalization, not the claim that automatically discovering invariants is new.

### 2.4. Scientific discovery without a best theory

Generate populations of possible explanations. Eliminate models that conflict with trusted observations or physical constraints, retain multiple viable explanations, and choose further experiments to discriminate among them. Maintain a record of rejected families and the assumptions under which they were excluded.

![Several explanatory models remain after successive experimental exclusions.](repertoire-figures/theory-elimination.svg)

*Figure 3. Illustrative trajectories and observational tolerance windows; models incompatible with either observation are rejected. These are hypothetical curves, not empirical data.*

**Knowledge asymmetry.** Enough is known to constrain possible explanations, but not enough to construct the correct theory or reliably rank every alternative.

**Existing work.** Popper's [Conjectures and Refutations](https://www.routledge.com/link/link/p/book/9780415285940) (1963), Platt's [Strong Inference](https://doi.org/10.1126/science.146.3642.347) (1964), candidate elimination and [history matching](https://pmc.ncbi.nlm.nih.gov/articles/PMC4288726/) provide established antecedents. History matching identifies parameter regions that are *not ruled out yet* (NROY), taking account of uncertainty and model discrepancy. Extending this approach to structurally different explanations is the proposed direction, not an assertion that such extensions do not exist.

**Experiment.** Simulate data from hidden symbolic dynamical systems. Generate expression trees or model structures; eliminate candidates inconsistent with calibrated observation intervals, conservation rules or independent interventions. Select tests using expected discrimination per unit cost. Compare best-fit symbolic regression, Bayesian model averaging, random experiment selection, and elimination with regeneration. Include misspecified hypothesis languages, observation noise and data generated by combinations of mechanisms. Measure predictive error, recovery of the generating model when representable, information gained per test, survival of viable hypotheses and calibration of uncertainty.

**Failure condition.** All models may be wrong, and an apparent contradiction may implicate auxiliary assumptions rather than the target theory. Rejection should be recoverable when the test or assumptions are revised. A single survivor is not proof of truth.

### 2.5. Engineering for unknown future requirements

Generate a repertoire of viable designs or controllers that satisfy known hard constraints, then retain functionally distinct alternatives for deployment when the operating environment changes.

**Knowledge asymmetry.** Essential failure conditions are known better than future utility or environmental requirements.

**Existing work.** [Quality-diversity algorithms](https://quality-diversity.github.io/) construct repertoires of solutions across behavioral dimensions. Repertoire-based robotic adaptation and robust design are related. Negative selection here is the admissibility filter, not the entire quality-diversity procedure.

**Experiment.** Generate scheduling policies or simulated robot controllers under a fixed design budget. Eliminate those violating known resource or safety constraints. Compare optimization on historical scenarios, random viable sampling, MAP-Elites-style quality-diversity, robust optimization and a constraint-plus-diversity hybrid. Introduce withheld demand patterns, component failures or environmental changes. Measure adaptation time, coverage, worst-case constraint violation, performance and repertoire storage cost. Use a common deployment policy and adaptation budget.

**Failure condition.** Behavioral diversity may not correspond to useful diversity of future capabilities; constraints estimated from inadequate simulations may not transfer. Preserving many mediocre designs may waste resources when requirements are stable.

### 2.6. Software architecture by selective elimination

Start from a working but overcomplete architecture. Generate candidate removals of dependencies, configuration options, intermediary layers or communication paths. Accept removals only when they preserve required functionality and reduce a relevant burden such as complexity, latency or fragility.

**Knowledge asymmetry.** It may be easier to test whether an existing component is necessary than to construct a minimal sufficient system from scratch.

**Existing work.** Program reduction, dependency minimization and [delta debugging](https://doi.org/10.1109/32.988498) use related operations. This direction concerns ongoing architecture-level intervention rather than only isolating a minimal failure-inducing input.

**Experiment.** Construct small modular software systems with planted unnecessary or harmful dependencies, plus essential redundancy and interacting components. Compare addition-first repair, greedy deletion, bounded joint deletion, refactoring and a balanced search under equal test budgets. Measure functionality, maintainability proxies, resource consumption, regression rate, recoverability and cost. Evaluate using held-out workloads and failure scenarios; retain rollback capability.

**Failure condition.** Tests may not reveal rare but important functions, and single removals may be misleading where components interact. A smaller architecture is not necessarily a better one. This is selective intervention on a system, rather than population censoring, and should not be conflated with the repertoire model below.

## 3. A general computational architecture

Provisionally call the approach **negative-selection repertoire construction**. It combines existing techniques in a way that makes exclusion the explicit source of admissibility and makes future usefulness a separate empirical question.

![Generate, censor, retain, deploy and adapt a repertoire, with feedback to generation.](repertoire-figures/repertoire-construction.svg)

*Figure 4. Proposed architecture. Negative selection establishes admissibility; diversity, deployment and adaptation supply separate functions.*

1. **Generation:** produce candidates through random sampling, grammars, mutation, learning or structured enumeration.
2. **Censoring:** reject candidates that violate reliable constraints or fail diagnostic tests.
3. **Repertoire management:** preserve complementary behavior, not just distinct genotypes or representations.
4. **Deployment:** activate candidates relevant to the newly encountered task, using only information available at deployment time.
5. **Adaptation:** refine useful candidates, update test criteria and regenerate variation, while remembering exclusions and protecting against false rejection.

The architecture does not eliminate positive selection. A useful repertoire may require positive functional screening before censoring, explicit coverage objectives during retention, and task-specific positive selection after deployment.

### Minimal formal model

Let $X$ be the candidate space, $q(x)$ the proposal distribution, and $v_j(x)\in\{0,1\}$ a known violation indicator for test $j$. The admissible set is

$$
A=\{x\in X: v_j(x)=0\ \text{for all }j\}.
$$

Let $R\subseteq A$ be a retained repertoire of size $k$, $T$ the space of future tasks, and $u(x,t)$ the utility of candidate $x$ on task $t$. An idealized coverage measure at threshold $\tau$ is

$$
C_\tau(R)=\Pr_{t\sim P_{\mathrm{future}}}\left[\max_{x\in R}u(x,t)\geq\tau\right].
$$

This is potential coverage, not achieved performance: the maximum assumes an oracle that can identify the best candidate for each task. Actual deployment must use a specified policy $\pi(R,t)$ with a limited evaluation budget; measure its realized utility separately. Admissibility does not imply coverage, and coverage does not imply inexpensive activation.

### Specification versus computational tractability

Negative selection may simplify the specification of a problem without reducing the computational difficulty of solving it. If the fraction of independent proposals surviving a fixed filter is $p=q(A)>0$, the expected number of proposals to obtain one survivor is

$$
\mathbb{E}[N]=\frac{1}{p}.
$$

For $k$ accepted draws (not necessarily distinct), the expected proposal count is $k/p$. If only one in a million proposals is valid, naive sampling requires one million proposals per survivor on average. If $p=0$, it never succeeds. Compare this with constraint-aware generation, pruning whole candidate families and learned proposal distributions. The efficiency of the method depends on the representation and search strategy, not on rejection alone.

The promising regime combines reliable negative criteria, reasonably accessible viable variation, useful complementary coverage, inexpensive tests, bounded false-exclusion costs and the ability to retain knowledge from failures. These are hypotheses about conditions for advantage, not universal necessary or sufficient conditions.

## 4. Flagship experiment: preparation for unknown future tasks

**Question.** Can negative selection prepare a population for an unknown future problem distribution better than direct optimization on known tasks?

### Benchmark

Construct a synthetic finite environment with reproducible random seeds. Each candidate agent has a capability vector over task types and a set of observable constraint violations. Task utility depends on matching the capability vector to the task. Use separate known and future task distributions, with controlled overlap. Include cases where capabilities and defects are independent, positively associated and negatively associated; otherwise the benchmark may encode the desired result by construction. Provide the same proposal generator and information-access budget to each applicable strategy.

Compare four main strategies:

| Strategy | Retention rule |
| --- | --- |
| Random | Sample without preferential ranking or veto. |
| Positive selection | Retain the highest-scoring agents on known tasks. |
| Negative selection | Reject agents violating known constraints; sample uniformly from survivors. |
| Hybrid selection | Reject violations and select for complementary capabilities using known descriptors or tasks. |

Also compare random sampling restricted to a feasible-by-construction generator, constrained positive optimization and a quality-diversity baseline without the veto stage. The latter separates gains from diversity itself from gains attributable to negative selection. Random selection among admissible candidates and negative selection can be distributionally equivalent if they implement the same conditional sampling; their costs may differ.

### Manipulations

Vary environmental shift, quality and completeness of negative information, accuracy of positive performance estimates, survival fraction, repertoire size, capability-defect correlation, diversity, false rejection and test cost. Include environments where direct optimization should win (stable objectives, cheap evaluation, informative positive scores) and environments where no useful negative criterion is available. Test mild and severe shifts, not just a binary contrast.

### Outcomes and hypotheses

Use equal proposal or total computational budgets (including rejected candidates); separately compare matched repertoire sizes when affordable. Count infeasible runs and report the realized size of every repertoire. Freeze the held-out future environment before selecting candidates, and use a separate development set for tuning. Use paired seeds and report uncertainty across independently generated environments; no future-task information is available during retention.

Measure average utility, coverage above threshold, worst-case or lower-tail utility, actual constraint violations, adaptation time, functional diversity, false eliminations and total cost. Distinguish retrospective potential coverage from realized deployment performance. Report per-task violation rates and quality both jointly and separately so a method cannot win by silently violating constraints.

- **H1 (transfer):** Negative selection improves on positive selection under shifts where veto criteria remain informative but historical performance rankings cease to transfer.
- **H2 (hybrid):** Complementary capability selection improves on uniform censoring when useful behavioral descriptors are available.
- **H3 (cost):** The advantage of naive censoring disappears as the survival fraction becomes very small under a fixed proposal budget.
- **H4 (misalignment):** False exclusions and correlation between important capabilities and disqualifying features reduce coverage and may reverse any advantage.
- **H5 (stable environment):** Positive or constrained positive optimization performs at least as well when future tasks resemble known tasks and the objective is informative.

![Conceptual expected performance of four strategies in known and novel environments.](repertoire-figures/illustrative-hypothesis.svg)

*Figure 5. Illustrative numerical predictions from the preliminary discussion, not measured results, fitted values, or quantitative hypotheses. Both states of the original interactive chart are shown. Their only intended message is a possible reversal in relative performance under environmental shift. Actual experiments must be capable of contradicting this pattern.*

### Interpretation

If negative selection wins only because the positive baseline is denied access to reliable safety constraints, the comparison does not establish an advantage over informed positive selection. If the hybrid wins but quality-diversity without censoring does equally well, diversity rather than exclusion may explain the effect. If censoring outperforms alternatives under equal information and cost, investigate whether the mechanism is better transfer of constraints, reduced search cost, retention of complementary capabilities, or some interaction among these factors.

## 5. Toward a general theory of partial problem specification

![Spectrum of available knowledge from a known solution to no useful knowledge, with known partial constraints highlighted.](repertoire-figures/problem-specification.svg)

*Figure 6. A conceptual spectrum, not a measured scale. Objectives and constraints are distinct forms of knowledge and need not lie on a single axis in real problems.*

When a solution is known, construction may suffice. When the objective is known and evaluable, optimization may be effective. When only some constraints are reliably known, exclusion can enable progress without a complete specification of success. With no informative criterion, selection cannot reliably direct progress. This is an explanatory heuristic, not a mutually exclusive classification: a known objective can coexist with powerful pruning, and a specified goal can be achieved by selective component removal.

The potential advantages are separable: simpler specification, elimination of entire candidate families, preparedness through retained diversity, inexpensive generation, and cumulative learning from credible failures. Selective intervention adds a causal advantage when a removed component obstructs an already available capacity. No one mechanism must explain every catalogue entry.

The distinctive research question is not whether subtraction is better than addition. It is whether substantive exclusion allows us to discover, construct or preserve useful outcomes with less demanding knowledge, fewer resources or better performance under uncertainty than alternative procedures.

## 6. Priorities and open questions

Begin with the finite synthetic benchmark (§4), then implement the software oracle experiment (§2.3) and the reasoning critic experiment (§2.1). These provide progressively richer representations while preserving independently checkable ground truth. The scientific-discovery and engineering experiments extend the approach to expensive tests and uncertain future environments; the architecture-removal experiment tests a distinct causal mechanism.

Open questions include how to measure negative information separately from positive information; when complementary coverage can be selected without anticipating future tasks; how to detect structural coverage holes; how to recover from incorrect vetoes; and how to move beyond blind rejection sampling without replacing the relevant exclusion mechanism with ordinary scoring. A further question is whether known constraints transfer more reliably than utility estimates in particular task families, rather than in general.

## 7. Further reading and related research

- Forrest et al. (1994), [Self-Nonself Discrimination in a Computer](https://doi.org/10.1109/RISP.1994.296580). Detector censoring, computational cost and coverage.
- [History matching](https://pmc.ncbi.nlm.nih.gov/articles/PMC4288726/). Exclusion of implausible scientific model regions.
- [Constraint acquisition](https://doi.org/10.1016/j.artint.2015.08.001). Learning constraints from examples and queries.
- [Quality-diversity algorithms](https://quality-diversity.github.io/). Repertoire construction and behavioral diversity.
- [Daikon](https://plse.cs.washington.edu/daikon/). Dynamic discovery of likely invariants.
- [Metamorphic testing](https://en.wikipedia.org/wiki/Metamorphic_testing). Relations as test oracles.
- D'Amour et al. (2022), [Underspecification Presents Challenges for Credibility in Modern Machine Learning](https://www.jmlr.org/papers/v23/20-1335.html). Predictive equivalence and deployment differences.
- Huang et al. (2025), [POPPER](https://proceedings.mlr.press/v267/huang25n.html). Automated hypothesis falsification.
- Popper (1963), [Conjectures and Refutations](https://www.routledge.com/link/link/p/book/9780415285940); Platt (1964), [Strong Inference](https://doi.org/10.1126/science.146.3642.347). Epistemic elimination, test design and the role of generation.

## 8. Status and limitations

This is a preliminary research direction developed from the preceding project discussion, not a systematic novelty review or a report of completed experiments. The motivating analogies, proposed architecture and comparative hypotheses are working interpretations; the figures are schematic. The named related research is a starting point for a more detailed review and competitive baseline selection. No universal superiority, computational complexity improvement or novelty claim is established. The proposed programme should retain negative results and investigate regimes where positive selection, direct construction or hybrid methods are preferable.
