---
title: Negative Selection Research
---
# Negative Selection Research
**_Discovery by elimination_**\
*Last updated: 13 December 2026 · [Jason Brownlee](https://jasonbrownlee.me/)*

This document is a living collection of ideas, methods, and mechanisms from across science and the humanities that embody the principle of *negative selection*, assembled as notes for a possible future monograph.

> **Negative selection** is a way of discovering, choosing, or improving something through selective elimination, suppression, or exclusion, guided by a test, constraint, causal role, or differential selection pressure. Exclusion does substantive work by narrowing possibilities, changing the composition of a population, or altering a system to improve or reveal its properties. It can be deliberate or emergent and can work alongside positive selection. Often it exploits knowledge of what must be ruled out without requiring a complete specification of the desired outcome. Mere negation, indiscriminate reduction, or maximization expressed as minimization is not enough.

**The common pattern**

Negative selection can narrow a space of possibilities, enrich a population, or change a system through targeted removal. A common iterative pattern is to generate or encounter variation, apply a discriminating test or pressure, eliminate or suppress failures, retain what survives, and use feedback to refine or generate further alternatives. Positive selection and constructive change may occur before, during, or after exclusion. Not every mechanism is iterative, and survival alone does not establish success.

![A minimal diagram of the common process in negative selection: generate variation, test against a negative criterion, eliminate failures, retain survivors, and repeat.](negative-selection-process.svg)

**Ongoing research.** The [Negative Selection Investigation](investigation) program extends this catalogue through cross-disciplinary synthesis, formal models, computational experiments, and critical reviews of the literature, investigating when, why, and how negative selection works.

<!-- Editorial rule: one idea per paragraph, a bold descriptive title, one or two sentences specifying what is excluded and what emerges, and a useful reference where possible. Prefer named, independently developed mechanisms to loose analogies. Keep conjectures and boundary cases explicit; consolidate duplicates. Update the date and contents when editing. -->

**Contents:**

- [Biology](#biology)
- [Computer science](#computer-science)
- [Mathematics and statistics](#mathematics-and-statistics)
- [Scientific method and epistemology](#scientific-method-and-epistemology)
- [Psychology and decision-making](#psychology-and-decision-making)
- [Medicine and public health](#medicine-and-public-health)
- [Chemistry and agriculture](#chemistry-and-agriculture)
- [Engineering and design](#engineering-and-design)
- [Economics and risk](#economics-and-risk)
- [Ethics, law and politics](#ethics-law-and-politics)
- [Religion and philosophy](#religion-and-philosophy)
- [Art and literature](#art-and-literature)
- [Everyday life](#everyday-life)
- [Related ideas and boundaries](#related-ideas-and-boundaries)
- [Further reading](#further-reading)

## Biology

**Negative selection in the immune system.** Developing T cells that react too strongly to self-antigens are typically deleted in the thymus, helping produce a repertoire tolerant of the body's own tissues. Positive selection and other tolerance mechanisms complement this process. See [central tolerance](https://en.wikipedia.org/wiki/Central_tolerance) and [thymocyte selection](https://en.wikipedia.org/wiki/Thymocyte).

**Purifying selection in evolution.** Deleterious genetic variants tend to leave fewer descendants, reducing their frequency in a population and preserving functional sequences without specifying an ideal organism. See [negative selection](https://en.wikipedia.org/wiki/Negative_selection_(natural_selection)).

**Developmental sculpting by apoptosis.** Programmed cell death removes particular cells or tissues during development, for example the tissue between forming digits, allowing anatomical structures to emerge by subtraction. See [apoptosis](https://en.wikipedia.org/wiki/Apoptosis).

**Synaptic pruning.** During neural development, some connections are selectively eliminated, refining circuits from an initially exuberant network. Activity and other biological signals influence which connections persist. See [synaptic pruning](https://en.wikipedia.org/wiki/Synaptic_pruning).

**Counterselection in gene targeting.** Unwanted genetic integration events are selected against, enriching a population for correctly targeted cells when combined with positive selection. See Mansour, Thomas and Capecchi (1988), [gene targeting in embryonic stem cells](https://doi.org/10.1038/336348a0).

**Negative selection in cell isolation.** Undesired cell types can be labelled and depleted from a mixed sample, leaving the target cells relatively untouched; useful when labelling the desired cells is undesirable or difficult. See [magnetic-activated cell sorting](https://en.wikipedia.org/wiki/Magnetic-activated_cell_sorting).

**Counterselection in molecular evolution (SELEX).** When evolving aptamers from a library of sequences, removing molecules that bind to unwanted targets or the selection matrix improves the specificity of the remaining pool. See [In vitro selection of aptamers and their applications](https://www.nature.com/articles/s43586-023-00238-7) (2023).

**Negative design of proteins.** Protein engineering can promote a particular fold or binding interaction by destabilizing competing conformations or unwanted interactions, rather than solely stabilizing the target state. See [Specificity versus stability in computational protein design](https://pmc.ncbi.nlm.nih.gov/articles/PMC1200299/) (2005).

**Exploratory locomotion by trial and rejection.** In some simple organisms, an obstructed direction of movement is abandoned and alternatives tried until unobstructed movement is possible; the organism can navigate locally without a complete representation of its surroundings. See Jennings, *The Behavior of the Lower Organisms* (1906), as discussed by Campbell (1960), [Blind Variation and Selective Retention](https://doi.org/10.1037/h0040373), §2 (reprint pp. 93–94).

## Computer science

**Negative selection algorithms (artificial immune systems).** Generate candidate detectors, reject those matching known normal data (self), and use the survivors to recognize deviations without enumerating possible anomalies; complementary positive and negative representations can recognize the same sets at different implementation costs. Even exhaustive detector generation can leave structural blind spots when the match rule cannot distinguish anomalies from self, and generating valid detectors may become expensive when few candidates survive. See Forrest et al. (1994), [Self-Nonself Discrimination in a Computer](https://doi.org/10.1109/RISP.1994.296580), and Esponda, Forrest and Helman (2004), [A Formal Framework for Positive and Negative Detection Schemes](https://doi.org/10.1109/TSMCB.2003.817026).

**Candidate elimination and version spaces.** Concept learning can start with a space of possible hypotheses and discard those inconsistent with observed examples, maintaining the set still compatible with the data. See Mitchell (1977), [Version Spaces: A Candidate Elimination Approach to Rule Learning](https://ijcai.org/proceedings/1977/68).

**Search by pruning.** Test partial candidates against constraints or bounds before generating their descendants, avoiding expansion of excluded stems; logically sound pruning can preserve completeness, whereas heuristic rejection may discard routes to good solutions. See [alpha–beta pruning](https://en.wikipedia.org/wiki/Alpha%E2%80%93beta_pruning), [branch and bound](https://en.wikipedia.org/wiki/Branch_and_bound) and Campbell (1960), [Blind Variation and Selective Retention](https://doi.org/10.1037/h0040373), §4 (reprint p. 106).

**Constraint propagation and backtracking.** A constraint solver repeatedly removes impossible values from variable domains and abandons inconsistent partial assignments, narrowing the space of feasible solutions (as in Sudoku). See [constraint satisfaction problems](https://en.wikipedia.org/wiki/Constraint_satisfaction_problem).

**Counterexample-guided inductive synthesis (CEGIS).** A synthesizer proposes a program and a verifier attempts to find an input for which it fails; each counterexample excludes a whole family of incorrect programs before the next proposal. See [Solar-Lezama's program synthesis lectures](https://people.csail.mit.edu/asolar/SynthesisCourse2020/Lecture10.htm).

**Negative preferences in recommender systems.** Explicit dislikes, exclusions and critiques can eliminate unacceptable items before ranking the survivors, without requiring users to articulate a complete model of their tastes. See Cena, Console and Vernero (2023), [How to deal with negative preferences in recommender systems](https://doi.org/10.1007/s10844-022-00705-9).

**Feature elimination and model pruning.** Remove predictors, tree branches, weights or other model components judged dispensable to obtain a smaller model, potentially improving generalization or efficiency. See [feature selection](https://en.wikipedia.org/wiki/Feature_selection) and [pruning](https://en.wikipedia.org/wiki/Pruning_(decision_trees)).

**Delta debugging.** Automatically remove parts of a failure-inducing input while repeatedly checking that the failure persists, isolating a minimal reproducing case rather than guessing which part caused the problem. See Zeller and Hildebrandt (2002), [Simplifying and Isolating Failure-Inducing Input](https://doi.org/10.1109/32.988498).

**Denylists and exclusion filters.** Permit a broad class of inputs or actions by default while excluding known undesirable categories, as in spam filtering and access control. This is useful when undesirable cases are easier to characterize than acceptable ones, but dangerous when novel threats are common. See [blocklist](https://en.wikipedia.org/wiki/Blacklist_(computing)).

**Search by cumulative exclusion.** Record reliable failed tests when the information can prevent repeated work or exclude further candidates; the benefit must outweigh the costs of storage, retrieval and erroneous generalization, and uncertain failures may warrant only reduced confidence. See Taleb, [*Antifragile*](https://www.penguinrandomhouse.com/books/176227/antifragile-by-nassim-nicholas-taleb/) (2012), Chapter 13, pp. 192–193, and Campbell (1960), [Blind Variation and Selective Retention](https://doi.org/10.1037/h0040373), §4 (reprint p. 108), for the contrasting economy of retaining successes.

**Selective resampling and cumulative adaptation.** Retain independently verified partial successes and resample only failing components, rather than discard an entire candidate whenever one component fails; for independent tests this can replace exponentially costly global search with linear total sampling effort. The advantage depends on valid decomposition, reliable tests and preservation of compatibility between parts. See Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §§11/5–10 and Chapters 15–16.

**Higher-order rejection of search regimes.** If continued trials from a candidate-generating process fail an independent limit on time, cost or progress, reject or change that process rather than merely sampling another candidate from the same distribution. This requires alternative search regimes and a criterion for switching that does not prematurely discard productive searches. See Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §17/8, pp. 224–226.

## Mathematics and statistics

**Sieve of Eratosthenes.** Find primes up to a given limit by successively crossing out multiples of primes; the remaining integers greater than one are prime. See [Sieve of Eratosthenes](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes).

**Proof by contradiction.** Establish a proposition by assuming its negation and showing that this assumption is incompatible with the premises, eliminating the alternative rather than constructing a direct proof. See [proof by contradiction](https://en.wikipedia.org/wiki/Proof_by_contradiction).

**Rejection sampling.** Draw samples from a convenient proposal distribution and accept or reject them using a rule designed to yield a desired distribution among the accepted samples. See [rejection sampling](https://en.wikipedia.org/wiki/Rejection_sampling).

**Rejection of statistical hypotheses.** A statistical test can exclude a null hypothesis when the observed data are sufficiently incompatible with it under the test's assumptions, with a controlled false-rejection rate. Failure to reject is not evidence of truth by itself. See [statistical hypothesis testing](https://en.wikipedia.org/wiki/Statistical_hypothesis_test).

**Sparse estimation and backward elimination.** Backward stepwise selection removes predictors from a larger model; LASSO can set coefficients exactly to zero through a penalty, yielding a sparse model. Neither guarantees identification of the true predictors. See [stepwise regression](https://en.wikipedia.org/wiki/Stepwise_regression) and [LASSO](https://en.wikipedia.org/wiki/Lasso_(statistics)).

**Dominance elimination in game theory.** Iteratively discard strategies that are strictly worse than another available strategy regardless of opponents' choices, potentially identifying a solution without exhaustively comparing all strategy profiles. See [strategic dominance](https://en.wikipedia.org/wiki/Strategic_dominance).

**Braess's paradox (network design by link removal).** In some congested networks with decentralized route choice, removing a link changes users' incentives and can improve the resulting equilibrium travel costs, even though the feasible route set shrinks. The improvement depends on network structure, demand, cost functions and the selection dynamics. See Braess (1968), [*On a Paradox of Traffic Planning*](https://doi.org/10.1287/trsc.1050.0127) (English translation, 2005).

**Distributed equilibrium vetoes.** In a joined state-determined system, each component excludes from the possible joint equilibria those states in which it would continue to change under the conditions supplied by the others; global equilibrium is the intersection of the component equilibrium conditions, though it need not be stable or reached. See Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §§6/8–10.

## Scientific method and epistemology

**Falsificationism.** Test conjectures by attempting to produce observations incompatible with their predictions, provisionally retaining survivors and revising or rejecting failed hypotheses; a failed prediction may implicate auxiliary assumptions rather than the theory alone. See Popper, [*Conjectures and Refutations*](https://www.routledge.com/link/link/p/book/9780415285940) (1963), Chapters 1 and 10.

**Strong inference and multiple working hypotheses.** Develop competing explanations, design experiments whose alternative outcomes can exclude one or more candidates, and repeatedly refine the survivors; maintaining several working hypotheses also helps reduce attachment to a favourite explanation. See T. C. Chamberlin (1890), [*The Method of Multiple Working Hypotheses*](https://doi.org/10.1126/science.ns-15.366.92), and John R. Platt (1964), [Strong Inference](https://doi.org/10.1126/science.146.3642.347).

**Eliminative induction (Bacon and Mill).** Compare observations or design crucial experiments that eliminate proposed causes inconsistent with the results, narrowing explanations subject to the completeness of the alternatives and the validity of the causal assumptions. See Francis Bacon, [*Novum Organum*](https://www.gutenberg.org/ebooks/45988) (1620), Book II, and J. S. Mill, [*A System of Logic*](https://en.wikipedia.org/wiki/A_System_of_Logic) (1843), Book III, Chapter VIII.

**Occam's razor.** Reject unnecessary explanatory assumptions when simpler accounts adequately explain the evidence; parsimony is a constraint on explanation, not proof that the simplest explanation is true. See [Occam's razor](https://en.wikipedia.org/wiki/Occam%27s_razor) and [minimum description length](https://en.wikipedia.org/wiki/Minimum_description_length).

**Ablation and loss-of-function experiments.** Remove or disable components of a system and observe what changes, testing whether those components are necessary for a function (gene knockouts, experimental lesions, or ablation studies in AI). Repeated elimination can expose a minimal sufficient subsystem under the tested conditions. See [gene knockout](https://en.wikipedia.org/wiki/Gene_knockout).

**Scientific exclusion limits.** Experiments in physics and astronomy can rule out regions of parameter space, such as combinations of particle mass and interaction strength incompatible with observations, progressively constraining possible models without identifying a unique one. See [CERN's searches for dark matter](https://home.cern/science/physics/dark-matter).

**Evolutionary epistemology and error elimination.** Generate tentative alternatives, exclude those that fail discriminating tests, and preserve and develop viable results; neither reliable rejection nor abundant variation alone guarantees cumulative knowledge. See Popper, [*Conjectures and Refutations*](https://www.routledge.com/link/link/p/book/9780415285940) (1963), Chapters 10 and 15, and [*Objective Knowledge*](https://www.routledge.com/Objective-Knowledge-An-Evolutionary-Approach/Popper/p/book/9781041139225) (1972); Campbell (1960), [Blind Variation and Selective Retention](https://doi.org/10.1037/h0040373), §§1, 4–5.

**Identification by elimination.** Dichotomous identification keys and forensic exclusion tests narrow candidate identities by ruling out those inconsistent with observed characteristics; a unique match is conclusive only relative to the alternatives and assumptions considered. See [identification keys](https://en.wikipedia.org/wiki/Identification_key).

**Critical traditions.** Transmit not only ideas but also a practice of inviting criticism, allowing inherited explanations to be corrected or rejected without discarding the institutions and knowledge that make criticism possible. See Popper, [*Conjectures and Refutations*](https://www.routledge.com/link/link/p/book/9780415285940) (1963), Chapters 4 and 5. *(Scientific method and epistemology; a mechanism enabling negative selection rather than a new test rule.)*

**Selective collection weeding.** Evaluate individual holdings or records for relevance, redundancy, condition and preservation value, removing or transferring those that fail the collection's criteria while avoiding indiscriminate destruction and protecting rare materials. See Klotz, [*Subtract*](https://us.macmillan.com/books/9781250249937/subtract/) (2021), Chapter 8, §1, and Blair, [*Too Much to Know*](https://doi.org/10.12987/9780300168495) (2010), for historical information-management context.

## Psychology and decision-making

**Subtraction neglect (additive bias).** People may overlook beneficial removals during candidate generation, independently of reluctance to choose a removal once it is considered; explicit cues, repeated opportunities and available cognitive resources can help uncover missed alternatives, with effects depending on the task and population. See Adams et al. (2021), [*People systematically overlook subtractive changes*](https://doi.org/10.1038/s41586-021-03380-y); Klotz, [*Subtract*](https://us.macmillan.com/books/9781250249937/subtract/) (2021), Chapters 1–4; and Juvrud, Myers and Nyström (2024), [*People overlook subtractive changes differently depending on age, culture, and task*](https://doi.org/10.1038/s41598-024-51549-y).

**Failure to seek disconfirmation.** People often test hypotheses using examples compatible with their current beliefs rather than seeking observations that distinguish rival hypotheses. Deliberately trying to rule out one's own conjectures is a corrective strategy. See Wason (1960), [On the Failure to Eliminate Hypotheses in a Conceptual Task](https://doi.org/10.1080/17470216008416717).

**Elimination by aspects.** Amos Tversky modelled choice as successive selection of attributes and elimination of alternatives lacking those attributes, rather than a single overall comparison of every option. See Tversky, [*Elimination by Aspects: A Theory of Choice*](https://doi.org/10.1037/h0032955) (1972) and [Choice by Elimination](https://www.sciencedirect.com/science/article/pii/0022249672900119) (1972).

**Non-compensatory decision rules.** Screen alternatives using non-negotiable requirements or veto thresholds; an attractive score on one dimension cannot compensate for disqualification on another. The decision-maker may then rank the feasible alternatives or stop at the first satisfactory candidate, avoiding the cost of exhaustive comparison. See [decision rules](https://en.wikipedia.org/wiki/Decision_rule), the [conjunctive and disjunctive models of consumer choice](https://doi.org/10.1287/mksc.1030.0032), and Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §17/7.

**Inversion.** Instead of asking how to achieve an outcome, ask how to guarantee its failure and remove the causes identified. Associated with Carl Gustav Jacob Jacobi's mathematical maxim and Charlie Munger's decision-making philosophy; see Munger, [*Poor Charlie's Almanack*](https://en.wikipedia.org/wiki/Poor_Charlie%27s_Almanack) (2005).

**Premortem analysis.** Imagine a planned undertaking has already failed, generate explanations for the failure, and use them to eliminate avoidable weaknesses before proceeding. See Gary Klein, [Performing a Project Premortem](https://hbr.org/2007/09/performing-a-project-premortem) (2007).

**Twenty Questions.** Well-chosen questions exclude large classes of possible answers, making identification possible with few queries. Both yes and no answers can eliminate alternatives; information gain depends on how a question partitions the remaining possibilities, not on its grammatical polarity. See [Twenty Questions](https://en.wikipedia.org/wiki/Twenty_questions).

**Removal of restraining forces.** Kurt Lewin's field theory suggests that desired behavior can sometimes be enabled by eliminating forces that impede it rather than increasing incentives or pressure, potentially reducing tension in the system. The removed force must be a genuine obstacle rather than a necessary safeguard. See Lewin, [*Frontiers in Group Dynamics*](https://doi.org/10.1177/001872674700100103) (1947), and Klotz, [*Subtract*](https://us.macmillan.com/books/9781250249937/subtract/) (2021), Chapter 6, §2.

## Medicine and public health

**Prevention by removing known hazards.** Eliminating exposure to established causes of disease, such as tobacco smoke, lead or asbestos, can improve population health without needing a complete theory of optimal health. See [primary prevention](https://en.wikipedia.org/wiki/Preventive_healthcare).

**Deprescribing.** Clinicians review a patient's medicines and supervise the withdrawal or reduction of those whose burdens or harms outweigh their expected benefits, aiming for a safer treatment regimen. See [A systematic review of the emerging definition of deprescribing](https://pubmed.ncbi.nlm.nih.gov/27006985/) (2015).

**De-implementation and avoidance of iatrogenic harm.** Remove ineffective or harmful clinical practices, including unnecessary tests and treatments, rather than adding interventions to counter their consequences. See [Choosing Wisely](https://www.choosingwisely.org/) and [iatrogenesis](https://en.wikipedia.org/wiki/Iatrogenesis).

**Differential diagnosis and diagnosis of exclusion.** Systematically rule out candidate diseases using findings and tests until the remaining explanations are sufficiently plausible to guide care; some diagnoses specifically require exclusion of relevant alternatives. See [differential diagnosis](https://en.wikipedia.org/wiki/Differential_diagnosis).

**Elimination and rechallenge.** Temporarily remove suspected triggers and observe whether symptoms change, then, where appropriate and safe, reintroduce them to test causal involvement. See [elimination diet](https://en.wikipedia.org/wiki/Elimination_diet); suspected serious allergies require clinical supervision.

## Chemistry and agriculture

**Purification by depletion.** Remove impurities or interfering substances from a mixture using selective extraction, filtration, adsorption or related separation techniques, leaving a purified fraction. See [chemical purification](https://en.wikipedia.org/wiki/List_of_purification_methods_in_chemistry).

**Subtractive analysis in the laboratory.** Remove interfering species or mask their reactions so that the remaining signal can be attributed more specifically to the analyte of interest. See [masking agents](https://en.wikipedia.org/wiki/Masking_agent).

**Selection against undesirable traits in breeding.** Exclude individuals with unwanted heritable characteristics from reproduction, changing the population without having to specify a complete ideal phenotype. See [selective breeding](https://en.wikipedia.org/wiki/Selective_breeding) and [culling](https://en.wikipedia.org/wiki/Culling).

**Crop and forest thinning.** Selectively remove fruit, shoots or trees to redistribute limited light, water or nutrients to those remaining; under appropriate conditions, sacrificing quantity can improve quality or growth. See [thinning](https://en.wikipedia.org/wiki/Thinning).

## Engineering and design

**Designing out failure.** Failure modes and effects analysis (FMEA), fault tree analysis and related methods identify ways a system may fail, enabling designers to remove failure paths rather than simply optimize performance in normal conditions. See [FMEA](https://en.wikipedia.org/wiki/Failure_mode_and_effects_analysis) and [fault tree analysis](https://en.wikipedia.org/wiki/Fault_tree_analysis).

**Inherently safer design.** Eliminate hazardous materials, conditions or process steps at their source where possible, rather than relying solely on additional protective equipment and controls. See Trevor Kletz’s work on [inherent safety](https://en.wikipedia.org/wiki/Inherent_safety).

**Lean production and waste elimination.** The Toyota Production System seeks to identify and remove activities that consume resources without creating value (*muda*), alongside other improvements to flow and quality. See Taiichi Ohno, [*Toyota Production System*](https://www.routledge.com/x/x/p/book/9780915299140) (English edition, 1988).

**Topology optimization.** Some structural design methods begin with a material-filled design domain and progressively remove inefficient material while maintaining required strength or stiffness, producing forms not necessarily anticipated by the designer. See [evolutionary structural optimization](https://en.wikipedia.org/wiki/Evolutionary_structural_optimization).

**Design by subtraction.** Explicitly generate and test removals of unnecessary features, dependencies or barriers, including a second pass over already adequate designs; the user and surrounding system may supply functions previously assigned to the removed component. See Klotz, [*Subtract*](https://us.macmillan.com/books/9781250249937/subtract/) (2021), Chapters 3–6, and Adams et al. (2021), [*People systematically overlook subtractive changes*](https://doi.org/10.1038/s41586-021-03380-y).

**Reliability through stress screening.** Subject manufactured components to screening stresses intended to reveal latent defects, removing failures from the delivered population rather than improving every individual unit. See [environmental stress screening](https://en.wikipedia.org/wiki/Environmental_stress_screening).

**Trigger-based event rejection.** Experimental acquisition systems can reject events that fail predefined signal criteria, retaining a smaller, more informative stream without recording every observation. Such filtering reduces storage and analysis demands but can remove unexpected phenomena if the criteria are too restrictive; see Platt (1964), [Strong Inference](https://doi.org/10.1126/science.146.3642.347), p. 349.

**Failure-driven design correction.** Investigate contained failures and use the resulting evidence to eliminate unsafe designs, assumptions or procedures from subsequent iterations; the system can learn without every individual component surviving. See Henry Petroski, [*To Engineer Is Human: The Role of Failure in Successful Design*](https://us.macmillan.com/books/9781250228079/toengineerishuman/), and Taleb, [*Antifragile*](https://www.penguinrandomhouse.com/books/176227/antifragile-by-nassim-nicholas-taleb/) (2012), Chapter 4, pp. 71–73. *(Could instead be incorporated into Designing out failure if the two entries would be redundant.)*

**Technological impossibility constraints.** Use established no-go results or conditional constraints to exclude infeasible classes of designs and interventions before constructing or testing individual proposals. See Popper, [*Conjectures and Refutations*](https://www.routledge.com/link/link/p/book/9780415285940) (1963), Chapter 16, § IX. *(Engineering and design; optional cross-reference to robust feasibility and search by pruning.)*

**Removal of graphical clutter (chartjunk).** Remove graphical marks that contribute no relevant information or add distracting redundancy, preserving the visual cues needed to interpret the data. See Tufte, [*The Visual Display of Quantitative Information*](https://www.edwardtufte.com/book/the-visual-display-of-quantitative-information/) (1983; second edition 2001).

**Decision-relevant information filtering.** Exclude detail that cannot materially affect the decision at hand, retaining critical constraints and making the remaining information usable within limited attention and time; defer rather than destroy information whose later value is uncertain. See Klotz, [*Subtract*](https://us.macmillan.com/books/9781250249937/subtract/) (2021), Chapters 6 and 8, and Blair, [*Too Much to Know*](https://doi.org/10.12987/9780300168495) (2010).

**Ultrastability (Ashby).** A second feedback loop changes the parameters governing a system's behavior when essential variables leave acceptable limits, retaining configurations that avoid further violations; unlike ordinary negative feedback, the process selects among control organizations without requiring their successful form to be specified in advance. See Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §§6/9–10, 7/5–11, 7/23–26 and Chapter 8.

**Functional disconnection and protected adaptation.** Temporarily block feedback or interactions that would overwrite useful prior adaptations or disrupt independently functioning subsystems, while preserving channels necessary for coordination. See Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §§10/8–10, 12/10–17, 17/3–7 and 17/11.

## Economics and risk

**Via negativa (Taleb).** In complex, poorly understood and potentially fat-tailed domains, removing identified sources of harm or fragility may be more dependable than adding interventions with uncertain effects; the advantage depends on the reliability of the rejection criterion, the consequences of omission and the costs of removal. See Taleb, [*Antifragile*](https://www.penguinrandomhouse.com/books/176227/antifragile-by-nassim-nicholas-taleb/) (2012), Book VI, especially pp. 301–305, and Chapter 7, pp. 119–120.

**Avoidance of ruin.** Exclude strategies that expose the decision-maker to unacceptable, irreversible loss (an absorbing barrier), even if their expected payoff is attractive. This matters especially in repeated, multiplicative processes where ensemble averages need not describe the experience of a single trajectory. See [risk of ruin](https://en.wikipedia.org/wiki/Risk_of_ruin) and Ole Peters, [The ergodicity problem in economics](https://doi.org/10.1038/s41567-019-0732-0) (2019).

**Robust feasibility and safety constraints.** Rule out decisions that violate essential constraints across a specified range of plausible conditions, then optimize among the robustly feasible alternatives rather than betting everything on a point forecast. See [robust optimization](https://en.wikipedia.org/wiki/Robust_optimization).

**Margin of safety.** Reject investments that fail to offer a sufficient cushion against estimation error and adverse conditions rather than relying on precise forecasts of future value. See Benjamin Graham, [*The Intelligent Investor*](https://en.wikipedia.org/wiki/The_Intelligent_Investor) (1949), chapter 20.

**Competitive exit and creative destruction.** Firms and technologies can disappear when they cannot sustain themselves under prevailing conditions, allowing resources to be reallocated; innovation also creates new alternatives. Survival is not necessarily evidence of social value or efficiency. See Joseph Schumpeter, [*Capitalism, Socialism and Democracy*](https://en.wikipedia.org/wiki/Capitalism,_Socialism_and_Democracy) (1942), and Armen Alchian, [*Uncertainty, Evolution, and Economic Theory*](https://en.wikipedia.org/wiki/Uncertainty%2C_Evolution%2C_and_Economic_Theory) (1950).

**Skin in the game.** Exposing decision-makers to the consequences of their actions can prevent harmful practices from persisting when the feedback leads to correction, withdrawal of authority or exclusion of unsafe choices. Accountability must distinguish incompetence from bad luck and must not merely shift harm to others. See Taleb, [*Antifragile*](https://www.penguinrandomhouse.com/books/176227/antifragile-by-nassim-nicholas-taleb/) (2012), Chapter 23, and [*Skin in the Game*](https://en.wikipedia.org/wiki/Skin_in_the_Game_(book)) (2018).

**Antifragility through selection.** A population can become better adapted when bounded, informative stresses disproportionately eliminate vulnerable elements while enough variation and retained knowledge survive for further improvement; this does not imply that individual survivors have strengthened. Similarly, an adaptive system can acquire more robust behavioral configurations when repeated disturbances selectively disqualify those too easily driven beyond acceptable limits, although resilience to tested disturbances does not guarantee resilience to novel hazards. See Taleb, [*Antifragile*](https://www.penguinrandomhouse.com/books/176227/antifragile-by-nassim-nicholas-taleb/) (2012), Chapter 4, especially pp. 65–71 and 76; Danchin, Binder and Noria (2011), [Antifragility and Tinkering in Biology (and in Business)](https://doi.org/10.3390/genes2040998); and Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §§14/8–10.

**Lindy effect and survival over time.** Long-lived non-perishable ideas, practices or technologies may have survived repeated tests that eliminated alternatives, suggesting durability under some conditions. Longevity can also reflect inertia, power, luck or the tendency of dynamical systems to lose transient states; persistence alone does not establish adaptive value or improvement. The Lindy effect is a possible signature of selection, not the selection mechanism itself. See Taleb, [*Antifragile*](https://en.wikipedia.org/wiki/Antifragile_(book)) (2012) and Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §§18/1–3.

## Ethics, law and politics

**Harm reduction as a political objective.** Prioritize the correction of concrete and avoidable miseries over the political realization of a complete ideal of happiness; particular harmful conditions may require constructive remedies rather than literal subtraction. See Popper, [*Conjectures and Refutations*](https://www.routledge.com/link/link/p/book/9780415285940) (1963), Chapters 16 and 18. This could refine the existing negative utilitarianism entry, retaining its earlier reference without implying that Popper endorses every strong form of negative utilitarianism.

**Negative liberty.** Freedom in Isaiah Berlin's negative sense is the domain in which a person is not obstructed by others; removing coercive constraints expands that domain without specifying what the individual should do with it. See Berlin, [*Two Concepts of Liberty*](https://en.wikipedia.org/wiki/Two_Concepts_of_Liberty) (1958).

**Prohibitory rules and negative-list regulation.** Specify forbidden conduct or transactions and leave the remaining space open to individual choice, rather than enumerate everything permitted; constitutional prohibitions on state interference and negative-list trade agreements illustrate the approach. See [negative rights](https://en.wikipedia.org/wiki/Negative_and_positive_rights).

**Institutional error correction.** Design democratic institutions to enable the peaceful removal of failed rulers and the correction of harmful policies without requiring the identification of ideal rulers in advance; free criticism and institutional continuity support this capacity. See Popper, *The Open Society and Its Enemies* (1945), Vol. I, Chapter 7, and [*Conjectures and Refutations*](https://www.routledge.com/link/link/p/book/9780415285940) (1963), Chapter 16.

**Precautionary exclusion of high-consequence interventions.** Withhold or reject proposed interventions that lack sufficient evidence of safety or benefit relative to their potential for serious, irreversible harm, while also considering the risks of inaction. See Taleb, [*Antifragile*](https://www.penguinrandomhouse.com/books/176227/antifragile-by-nassim-nicholas-taleb/) (2012), Chapter 21, pp. 336–340, 348–349, and the [precautionary principle](https://en.wikipedia.org/wiki/Precautionary_principle). *(Alternatively consolidate with Robust feasibility and safety constraints; the difference is the evidential burden.)*

**Piecemeal social engineering.** Target identifiable social defects through limited, revisable reforms rather than reconstructing society wholesale, preserving functioning institutions and allowing unwanted consequences to inform correction. See Popper, [*Conjectures and Refutations*](https://www.routledge.com/link/link/p/book/9780415285940) (1963), Chapters 16 and 18. *(Ethics, law and politics.)*

**Liberal razor.** Exclude unnecessary coercive state powers while retaining those needed to protect freedom and maintain institutions; the test of necessity is itself subject to criticism. See Popper, [*Conjectures and Refutations*](https://www.routledge.com/link/link/p/book/9780415285940) (1963), Chapter 17, §3. *(Ethics, law and politics; optional consolidation with prohibitory rules and negative liberty.)*

**Retrospective regulatory review.** Periodically test existing rules against their intended purposes and remove or revise those that are ineffective, redundant or unnecessarily burdensome, while preserving protections that remain justified. See US [Executive Order 13563, §6](https://obamawhitehouse.archives.gov/the-press-office/2011/01/18/executive-order-13563-improving-regulation-and-regulatory-review) (2011) and Klotz, [*Subtract*](https://us.macmillan.com/books/9781250249937/subtract/) (2021), Chapter 4, §2.


## Religion and philosophy

**Apophatic theology (via negativa).** Approach the divine by denying inadequate attributes and finite descriptions instead of asserting a positive account that may misrepresent the subject. See Pseudo-Dionysius, [*Mystical Theology*](https://en.wikisource.org/wiki/The_Works_of_Dionysius_the_Areopagite/Mystic_Theology), and Maimonides, [*The Guide for the Perplexed*](https://en.wikipedia.org/wiki/The_Guide_for_the_Perplexed), Part I.

**Neti neti (not this, not this).** In the Upanishadic and Advaita Vedanta traditions, negate identification with finite objects and attributes to approach what cannot adequately be captured by such descriptions. See [*Brihadaranyaka Upanishad*](https://en.wikipedia.org/wiki/Brihadaranyaka_Upanishad) 2.3.6 and [neti neti](https://en.wikipedia.org/wiki/Neti_neti).

**Socratic elenchus.** Test a person's professed beliefs through questioning until inconsistencies are exposed and untenable claims can be abandoned; the inquiry may end in acknowledged ignorance rather than a positive doctrine. See Plato's [*Euthyphro*](https://en.wikipedia.org/wiki/Euthyphro) and [Socratic method](https://en.wikipedia.org/wiki/Socratic_method).

**Buddhist liberation by relinquishment.** In the Four Noble Truths, the cessation of suffering is associated with extinguishing craving; the practice involves relinquishing the causes of suffering, alongside the cultivation of the path. See [Four Noble Truths](https://en.wikipedia.org/wiki/Four_Noble_Truths).

**Epicurean tranquility.** Distinguish natural and necessary desires from unnecessary ones and relinquish desires that generate disturbance, seeking freedom from pain (*aponia*) and mental distress (*ataraxia*). See Epicurus, [*Letter to Menoeceus*](https://en.wikisource.org/wiki/Letter_to_Menoeceus).

**Schopenhauer on happiness.** Schopenhauer regarded satisfaction as the cessation of a want or pain, suggesting that wise conduct aims at avoiding suffering rather than pursuing pleasure: a philosophical thesis, not an established psychological law. See *Counsels and Maxims* (1851), [section 1](https://www.gutenberg.org/files/10715/10715-h/10715-h.htm).

## Art and literature

**Sculpture by removal (*per via di levare*).** In carving, form is produced by taking material away from a block, guided by a judgment of what does not belong in the emerging figure, rather than assembling it from parts. See [Michelangelo's letter to Benedetto Varchi](https://it.wikisource.org/wiki/Lettera_a_messer_Benedetto_Varchi) (1547).

**Editing and the art of omission.** Remove words, scenes and explanations that do not serve the work; Hemingway's iceberg theory goes further, holding that meaningful material may be deliberately omitted while still informing what remains. See Hemingway, [*Death in the Afternoon*](https://en.wikipedia.org/wiki/Death_in_the_Afternoon) (1932).

**Perfection through subtraction.** Antoine de Saint-Exupéry describes design attaining perfection when there is no longer anything to remove. See [*Wind, Sand and Stars*](https://en.wikipedia.org/wiki/Wind,_Sand_and_Stars) (1939), translated by Lewis Galantière.

**The detective's method.** Sherlock Holmes expresses the logic of exhaustive elimination: "when you have eliminated the impossible, whatever remains, however improbable, must be the truth" ([*The Sign of the Four*](https://en.wikipedia.org/wiki/The_Sign_of_the_Four), 1890, Arthur Conan Doyle). The inference depends on correctly excluding alternatives and having considered all relevant possibilities.

## Everyday life

**Choice by exclusion.** Decide where to eat, which house to inspect, or which film to watch by first excluding deal-breakers (allergens, budget, location, genre) and then choosing according to taste among the survivors.

**Productivity through subtraction.** Review the existing stock of commitments, meetings and interruptions, removing or deferring those that consume more time and attention than their contribution warrants; preventing new commitments alone cannot correct an already overloaded system. See Perlow (1999), [*The Time Famine*](https://doi.org/10.2307/2667031), and Klotz, [*Subtract*](https://us.macmillan.com/books/9781250249937/subtract/) (2021), Chapter 4, §2.

**Learning by eliminating errors.** Find recurring mistakes through practice and feedback, then systematically correct them rather than merely accumulating additional techniques or information; see [deliberate practice](https://en.wikipedia.org/wiki/Practice_(learning_method)).

**Reducing destructive relationship patterns.** Identify and interrupt patterns of criticism, contempt, defensiveness and stonewalling rather than assuming additional positive experiences will compensate for them. See John Gottman and Nan Silver, [*The Seven Principles for Making Marriage Work*](https://en.wikipedia.org/wiki/The_Seven_Principles_for_Making_Marriage_Work) (1999).

**Clarification and reduction in cooking.** Remove suspended impurities from a stock or excess water from a sauce to produce clarity or concentration. These are elementary physical forms of improvement through targeted subtraction, not claims about taste being universally improved by less.

## Related ideas and boundaries

Not every negative, subtractive or selective process belongs in the above list.

Below are useful neighbours, limiting cases, or things that are easily confused with the principle:

- **Negative evidence and inference from residues (science):** Mill's method of residues, Neptune's discovery, missing transverse momentum, residual analysis and archaeological postholes reveal information through discrepancies or absence. Subtracting a known contribution is not necessarily eliminating a candidate or an unwanted component; it qualifies when the discrepancy is used to rule out explanations.
- **Minimax, regret minimization and the Kelly criterion (decision theory):** optimizing a loss, regret or expected log growth is still optimization. The negative-selection aspect is a separate operation that excludes unacceptable outcomes or strategies, not a change in the sign of an objective.
- **Negative sampling, contrastive learning and dropout (machine learning):** negative training examples and random masking are not in themselves selective elimination of undesirable candidates. Ridge regularization shrinks coefficients but does not generally remove them.
- **Negative feedback and requisite variety (control theory):** suppressing deviations or counteracting disturbances can stabilize a system, but feedback is not necessarily selection. Ashby's ultrastability qualifies because a second feedback loop selectively replaces unsuccessful behavioral configurations rather than merely correcting deviations within an existing configuration. Requisite variety constrains the capacity of a regulator rather than constituting a mechanism of elimination by itself. See Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), Chapters 4, 7 and 8.
- **Positive selection (biology and optimization):** retaining the best by a positive score can be mathematically equivalent to discarding the worst. The distinction of interest is whether rejection criteria or a selective removal mechanism do useful work without first fully specifying the preferred outcome.
- **Negative space, negative staining and subtractive manufacturing (art, microscopy, manufacturing):** contrast, absence and removal of material are related, but do not necessarily entail judging what is dispensable. They qualify where targeted elimination is itself the method of arriving at a design or result.
- **Markedness and default rules (linguistics):** unmarked forms and the Elsewhere Condition describe contrasts or ordering among rules; default-by-exclusion is relevant, but a general theory of grammar as negative selection would require more evidence.
- **Minimalism, fasting, non-intervention and sleep (lifestyle and biology):** having less or doing nothing is not enough. A selective criterion and a plausible link to the desired result are needed; proposed mechanisms such as sleep-dependent synaptic downscaling require care.
- **Survivorship bias, the ludic fallacy, fat tails, optionality and the barbell strategy (risk):** important contexts, warnings or consequences in Taleb's work, not necessarily distinct mechanisms of negative selection. Surviving a filter does not establish universal fitness, truth or value.
- **Subtraction versus selective elimination:** a reduction in component count is not sufficient evidence of negative selection; the removal must do substantive work toward a criterion or discovery. Conversely, a replacement or a process that combines deletion with construction can qualify even when its net component count is unchanged or increases.
- **Design of discriminating tests.** Negative selection is most informative when possible test outcomes rule out meaningfully different alternatives; repeated weak or error-prone filters may provide little information or prematurely discard viable candidates. The efficiency of elimination depends on test cost, discriminatory power, error rates and the ability to introduce or recover candidates, not simply on how many are removed.
- **Surviving a filter versus satisfying the full objective:** eliminating candidates that violate necessary constraints yields a surviving set, not necessarily a useful, complete or optimal solution. Even exhaustive application of a family of tests can leave structural blind spots where undesirable alternatives cannot be distinguished from acceptable ones; diverse representations may reduce these blind spots, but richer tests may be necessary. Moreover, the existence of acceptable configurations does not guarantee that a failure-driven search will discover them. See Forrest et al. (1994), [Self-Nonself Discrimination in a Computer](https://doi.org/10.1109/RISP.1994.296580), D'haeseleer, Forrest and Helman (1996), [An Immunological Approach to Change Detection: Algorithms, Analysis and Implications](https://asu.elsevierpure.com/en/publications/immunological-approach-to-change-detection-algorithms-analysis-an/), Esponda, Forrest and Helman (2004), [A Formal Framework for Positive and Negative Detection Schemes](https://doi.org/10.1109/TSMCB.2003.817026), §§ IV–VI, and Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §§7/11, 8/11 and 17/7.
- **Selection versus adaptation:** a stress test can increase the mean robustness of a surviving cohort by eliminating weaker members, without strengthening any survivor. Measure attrition and within-unit change separately. See Taleb (2012), Chapter 4, p. 76.
- **Corrupted selection and publication bias:** suppressing inconvenient observations while retaining favourable results uses an exclusion mechanism to reinforce a preferred conclusion rather than test it. Distinguish rejecting hypotheses by evidence from rejecting evidence by hypothesis. See Taleb (2012), Chapter 24, pp. 416–419, and [Ioannidis (2005)](https://doi.org/10.1371/journal.pmed.0020124).
- **Failure detection versus error localization.** A failed test may exclude a combination of assumptions or components without identifying the defective member; targeted removal requires further evidence or controlled interventions. Directing corrective feedback toward the responsible subsystem can preserve successful partial solutions, whereas misdirected feedback may destroy useful adaptations without correcting the original failure. See Popper (1963), Chapter 10, §4, and Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §17/11.
- **Selection pressure and premature rejection.** Early failure may justify revision rather than abandonment when a candidate is still being developed; bounded protection should not become permanent immunity from independently testable criticism. Trials must last long enough for their consequences to become informative but not so long that unsuccessful candidates cause unacceptable damage. Increasing the frequency or severity of rejection can therefore reduce the effectiveness of selection. See Popper (1963), Chapter 1, §§ VI–VII, and Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §§8/14–15 and 17/3.
- **The unit and cost of selection.** Where a faithful substitute is available, reject candidate actions, designs or hypotheses in a representation before their costly or irreversible physical realization; validate the substitute against relevant external failure modes. See Popper (1963), [*Conjectures and Refutations*](https://www.routledge.com/link/link/p/book/9780415285940), Chapter 1, § VII, and Campbell (1960), [Blind Variation and Selective Retention](https://doi.org/10.1037/h0040373), §§2–3.
- **Progress versus survival.** Even a well-designed elimination process requires adequate variation, retention of useful information and an independent account of improvement. See Popper (1963), Chapters 10 and 15. Incorporate this into the existing discussion of discriminating tests and surviving a filter rather than adding a redundant standalone entry.
- **Candidate generation versus rejection.** A reliable exclusion test cannot eliminate an unwanted component if the relevant removal is never proposed. Deliberately generating subtractive alternatives complements, but does not replace, their subsequent evaluation.
- **Contextual rejection versus destruction.** A component that fails a local test can remain useful in another system or at another time; defer, archive or redeploy it where appropriate, particularly when evidence is incomplete or removal would be irreversible.
- **Removing a component versus removing a function.** An intervention may remove a device or rule while preserving its function through a different component or existing capability; removing the function itself is a separate decision and can cause harm.
- **Conceptual rejection versus reorganization.** In learning, an incorrect inference may be eliminated while its constituent concepts remain useful in another context. See Smith, diSessa and Roschelle (1994), [*Misconceptions Reconceived*](https://doi.org/10.1207/s15327809jls0302_1). Incorporate under the existing progress, error localization or selection-versus-adaptation boundary rather than treating all learning as deletion.
- **Related ideas and boundaries — Separating generation and editing.** Wide-ranging candidate production can benefit from postponing rejection until proposals are adequately developed, followed by precise screening of inadequate alternatives; strict early tests save effort only insofar as they do not exclude valuable stepping stones. See Campbell (1960), [Blind Variation and Selective Retention](https://doi.org/10.1037/h0040373), §4 (reprint pp. 104–106). Incorporate into *Selection pressure and premature rejection* rather than duplicating it.
- **Related ideas and boundaries — Contextual rejection versus destruction.** Failure under one objective need not imply failure under another; reserve global deletion for criteria that justify it, or preserve promising candidates for alternative problems. See Campbell (1960), [Blind Variation and Selective Retention](https://doi.org/10.1037/h0040373), §4 (reprint pp. 104, 106). Incorporate into the existing entry of this name.
- **Positive–negative representational duality.** Complementary positive constraints and negative vetoes can define the same surviving set while differing in representation size, evaluation cost, and ease of distribution; negative representation is advantageous only under appropriate structural and operational conditions. See Esponda, Forrest and Helman (2004), [A Formal Framework for Positive and Negative Detection Schemes](https://doi.org/10.1109/TSMCB.2003.817026), §§ IV–V.

The principle is not that less is always better. It is most promising when the space of possible solutions is large, unwanted properties are easier to recognize than desirable outcomes are to specify, and elimination is reliable or reversible. In nonlinear or high-stakes systems, removal can itself cause unforeseen harms. A poor filter eliminates good alternatives, a weak filter preserves bad ones, and an empty set of survivors is not a solution. Often the useful pattern is **generate variation → test against constraints → eliminate failures → choose, refine or generate again**. A method for narrowing possibilities need not also be a method for generating them.

## Further reading

A small set of works that connect the principle across domains, rather than an exhaustive bibliography:

- Leidy Klotz, [*Subtract: The Untapped Science of Less*](https://us.macmillan.com/books/9781250249876/subtract/) (2021). The psychology and design practice of improving by subtraction.
- Nassim Nicholas Taleb, [*Antifragile: Things That Gain from Disorder*](https://en.wikipedia.org/wiki/Antifragile_(book)) (2012), Book VI, and the wider [*Incerto*](https://www.penguinrandomhouse.com/series/INO/incerto/) ([*Fooled by Randomness*](https://en.wikipedia.org/wiki/Fooled_by_Randomness), [*The Black Swan*](https://en.wikipedia.org/wiki/The_Black_Swan_(Taleb_book)), [*Antifragile*](https://en.wikipedia.org/wiki/Antifragile_(book)), [*Skin in the Game*](https://en.wikipedia.org/wiki/Skin_in_the_Game_(book))). Via negativa, error removal, fragility and survival under uncertainty.
- Karl Popper, [*Conjectures and Refutations: The Growth of Scientific Knowledge*](https://www.routledge.com/link/link/p/book/9780415285940) (1963) and [*Objective Knowledge: An Evolutionary Approach*](https://www.routledge.com/Objective-Knowledge-An-Evolutionary-Approach/Popper/p/book/9781041139225) (1972). Knowledge as conjecture and error elimination.
- Donald T. Campbell, [*Blind Variation and Selective Retention in Creative Thought as in Other Knowledge Processes*](https://pubmed.ncbi.nlm.nih.gov/13690223/) (1960). A general selectionist account of creativity and knowledge acquisition.
- W. Ross Ashby, [*Design for a Brain: The Origin of Adaptive Behaviour*](https://doi.org/10.1007/978-94-015-1320-3) (1952; revised second edition 1960). Cybernetic foundations of adaptive behavior through failure-driven selection, ultrastability, cumulative adaptation and the organization of efficient trial-and-error search.

For more detailed investigations, see the [research program and literature reviews](investigation).

---

Know of another idea, mechanism, method, quotation or reference that belongs here? Please email [Jason Brownlee](mailto:jason.brownlee05@gmail.com?subject=Negative%20Selection) with **Negative Selection** in the subject line. Suggestions and corrections are welcome.
