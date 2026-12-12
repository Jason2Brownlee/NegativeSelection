# Ashby (1960) — Design for a Brain

## Source

W. Ross Ashby (William Ross Ashby). *Design for a Brain: The Origin of Adaptive Behaviour*. Second edition, revised. New York: John Wiley & Sons; London: Chapman & Hall, 1960. ix + 286 numbered pages. Originally published in 1952; reprinted with corrections in 1954. Written in English; no translator. [Publisher's edition and DOI](https://doi.org/10.1007/978-94-015-1320-3) · [W. Ross Ashby Digital Archive bibliography](https://ashby.info/bibliography.html) · [Public scan at the Ashby archive](https://www.ashby.info/Ashby%20-%20Design%20for%20a%20Brain%20-%20The%20Origin%20of%20Adaptive%20Behavior.pdf).


## Overview

Ashby addresses a specific problem: how a mechanistic nervous system can learn to produce coordinated, adaptive behavior when neither the desirable behavior nor the correct contribution of each of its parts is known in advance. His solution is not a detailed theory of brain anatomy but a theory of the organization of adaptive systems, developed through operational definitions, dynamical models, probability arguments, physiological examples, and experiments with his electromechanical Homeostat.

The book offers an unusually direct foundation for negative selection. In Ashby's **ultrastable system**, violations of essential-variable limits cause the current behavioral organization to be abandoned; organizations that avoid violations are retained. This is selection among ways of behaving, rather than merely correction of deviations within a fixed way of behaving. The distinction makes ultrastability a strong instance of the project's working definition, while ordinary negative feedback remains a neighboring mechanism.

The deeper contribution is that selective rejection alone is not enough. Ashby devotes much of the book to explaining why adaptation by global trial and error becomes prohibitively expensive, how local successes can be protected, how selective pressure can be directed to the relevant parts of a system, and how environmental feedback supplies information that need not be encoded by the designer or inherited genetically. His final chapter explicitly extends selection to the dynamics of state-determined systems. That generalization is illuminating, but it must be distinguished from useful adaptation and from the stronger inclusion criterion of this project.

## Relevant ideas

### 1. The problem of distributed correctness (Chapters 1–3)

Ashby distinguishes inherited reflex behavior, whose details have been shaped by natural selection, from learned behavior whose details are acquired in an individual's lifetime (§§1/2–5, pp. 1–4). The latter is his principal subject. The normality of an individual neuron cannot establish the correctness of the behavior of the organism. A movement of the tongue, for example, is appropriate or inappropriate in relation to the simultaneous movement of the teeth (§§1/7–8, pp. 5–7). Correctness is relational rather than an intrinsic property of each part. A designer cannot generally prescribe the local rules of successful coordination by evaluating the parts in isolation.

This is an important motivation for selection at the level of outcomes: a global failure test may be available even when the positive specification of the internal configuration is not. But the same relational dependence also limits what failure tells us about individual components. The distinction anticipates the project's existing boundary between failure detection and error localization.

Ashby's method is operational. A system is a chosen set of observable variables, not the material object in its entirety (§§2/3–5, pp. 14–16). An experimenter controls initial states and surrounding conditions, observes transitions, and varies one or more features of the experiment (§§2/7–10, pp. 17–20). The state-determined criterion rejects proposed descriptions whose next state is not uniquely determined by the recorded state under fixed conditions (§§2/15–16, pp. 25–28). This is a methodological filter on descriptions, but its constructive remedy often consists of adding a missing variable. It therefore does not support a general preference for smaller models. His strategy is to establish exact results for tractable ideal cases and use them cautiously to understand nearby complex cases (§2/17, pp. 28–29).

Organism and environment together form the relevant feedback system (§§3/8–13, pp. 36–41). A seemingly incorrect response cannot be judged independently of the environment in which it acts. Ashby's examples include bicycle balance, pursuit and evasion, and the behavior of ducklings offered an empty bathing tin. The **essential variables** are those closely related to survival, and their limits can be investigated by examining the consequences of deviations (§§3/14–15, pp. 41–43). The limits are not all equally urgent: loss of oxygen and an injury to a limb differ in their immediacy. A negative criterion can thus be substantive and measurable without prescribing a single ideal trajectory.

### 2. Stability as a constraint on behavior, not inactivity (Chapters 4–5)

Ashby defines a stable region of a state-determined field by the property that trajectories starting in the region remain within it (§4/8, pp. 48–49). Stability need not mean immobility: a stable cycle, or vigorous compensating activity within a bounded region, can satisfy the criterion (§§4/10, 4/16–17). Feedback can produce stability or instability depending on its detailed organization (§§4/14–15); its mere presence is not beneficial.

Drawing on Cannon's homeostasis, Ashby defines adaptive behavior by the maintenance of essential variables within physiological limits (§5/3, p. 58). Blood glucose, body temperature, retinal illumination, circulating blood volume, and avoidance of mechanical injury illustrate the constraint (§§5/4–6). Both adding and removing may be necessary: blood-glucose regulation can increase glucose when too low and reduce it when too high. He generalizes homeostasis to learned behavior, including a kitten learning to regulate its distance from a fire, and to houses, clothing and transport (§§5/6–8, pp. 61–64).

**Project interpretation:** constraint satisfaction and deviation suppression are not automatically negative selection. A thermostat that reduces temperature error without selecting among alternative organizations is the catalogue's existing boundary case. What matters later is the elimination of behavior-producing configurations that fail the limits. Ashby's distinction between acquiring a mechanism and merely activating an already acquired mechanism (§5/7) is particularly useful here. His treatment of stability as a property of the whole (§§4/18–19) also warns against deleting apparently unstable parts: stable parts can combine unstably, and unstable parts can combine stably.

### 3. Distributed vetoes on equilibrium (Chapter 6)

A parameter changes the field of behavior, rather than merely the position of a system in a fixed field (§§6/3–4, pp. 72–75). Changing parameters can therefore change stability (§6/7). When systems are joined, the whole can be at equilibrium only when each part is at equilibrium under the conditions provided by all the others (§6/8). If one part is not at equilibrium, its change prevents the joint state from being an equilibrium (§§6/9–10, p. 79). Ashby explicitly describes each part as having a veto over possible equilibria of the whole.

This is a formal, distributed exclusion mechanism. For a discrete joint state \(x=(x_1,\ldots,x_n)\) and transition \(F=(F_1,\ldots,F_n)\), a modern restatement is

$$
\operatorname{Fix}(F)=\bigcap_{i=1}^{n}\{x:F_i(x)=x_i\}.
$$

Each part excludes the set of joint states in which its own transition changes it. No individual part needs to enumerate or construct the global equilibria. The equation is our notation for Ashby's equilibrium argument, not a quotation or an assertion that local equilibrium is sufficient for stability under perturbation.

The result concerns equilibria, not all forms of stable dynamics or guaranteed convergence. It does not mean that any local condition represents a desirable global objective. Its value is that conjunctive exclusion is realized by the causal organization of the system itself.

### 4. Ultrastability: failure-triggered rejection of behavioral organization (Chapter 7)

In §§7/2–5 (pp. 80–84), the reacting part \(R\) interacts reciprocally with an environment. Parameters \(S\) determine the behavior of \(R\). The environment affects essential variables, whose excursions outside permissible limits feed back to change \(S\). Ashby describes two feedback loops: the first operates within a trial, the second determines which trial or way of behaving occurs. He argues that, for a completely unknown environment, interaction by trial and error supplies indispensable information (§7/4). Failure is informative even if it fails to bring the organism immediately closer to success.

The basic rule (§7/7, p. 84) is to change the way of behaving when a trial fails and retain it when it succeeds. In §7/11, Ashby applies the equilibrium-veto argument: an equilibrium of the entire system requires equilibrium of the step-mechanisms, which cannot be stationary while an essential variable violates its limits. Consequently any full equilibrium must satisfy the essential-variable condition. His formal definition of ultrastability (§7/26, p. 98) emphasizes intermittent, slower feedback that changes the parameters governing the faster loop.

A modern schematic representation makes the selective role explicit. Let \(e(t)\) denote essential variables, \(K\) the permissible region, \(s\) a candidate parameter setting, and \(Q\) a generator of replacement settings. At trial boundaries, write

$$
s_{k+1}=\begin{cases}
s_k,&e(t)\in K\text{ throughout the tested interval},\\
Q(s_k),&\text{a critical violation occurs}.
\end{cases}
$$

This is a simplified reconstruction of the step-mechanism form, not Ashby's original equations. It makes clear that the unit selected against is the active field or organization, not necessarily a neuron, physical component or stored hypothesis. The replacement may involve addition, reversal or redistribution; net subtraction is not required. Nor is there necessarily a blacklist of prior failures. A rejected setting can be revisited. Selection takes the form of differential persistence, rather than monotone elimination of all possibilities from memory.

Figure 7/23/1 (p. 96) shows the sequence concretely. The representative point meets critical states in successive fields I, II and III; step-mechanisms change the field until field IV is reached, where the representative point settles without further critical violations. In §7/25, Ashby notes that the selection mechanism does not demand an intelligently designed sequence of parameter proposals: uncorrelated values may suffice. Section 7/22 also identifies the scale problem: \(n\) binary step-mechanisms can provide up to \(2^n\) different fields.

**Necessary conditions:** there must be a causal channel from outcomes to parameter changes, an adequate repertoire, a means of exploring it, sufficient time for outcomes to become observable, and configurations that can actually keep the essential variables in bounds. The equilibrium argument does not by itself establish that every trajectory reaches a viable equilibrium. An indefinitely changing or trapped trajectory is possible.

### 5. The Homeostat: proof of principle and informative failure (Chapter 8)

Ashby constructs a four-unit electromechanical apparatus whose magnet positions are the main variables. Coupling polarity and gain are controlled by adjustable parameters, including uniselectors preloaded with randomized values from Fisher and Yates' tables. Four uniselectors with 25 positions each give 390,625 combinations (§§8/2–3, pp. 100–104). A relay triggers a change when the corresponding magnet passes a critical displacement; otherwise the setting remains. The hardware is a physical implementation of failure-contingent replacement, not an optimization algorithm with a graded objective.

In Figures 8/4/1 and 8/5/1 (pp. 105, 107), the experimenter reverses a coupling that previously supported stability. The resulting instability triggers a succession of settings; eventually another coupling compensates for the imposed reversal and stable behavior returns. The successful change was not supplied by the experimenter. In §8/6, Ashby distinguishes ordinary feedback from the capacity to recover a stable *field* after the old field has become unstable. He relates the demonstration to animal experiments by Marina and Sperry involving altered muscular control, but these are analogies and supporting observations rather than proof that animal brains use identical hardware or random switching.

Other demonstrations sharpen the distinction between negative and positive selection. In the Mowrer rat experiment (§8/7, pp. 108–110), behavior that does not terminate an unpleasant stimulus keeps the adaptation process active; operating a pedal terminates the stimulus and permits retention. Ashby's analysis of training (§§8/8–9) treats the trainer as part of the feedback circuit. The Homeostat tracing in Figure 8/9/1 (p. 114) shows the operator disturbing a third unit whenever the first two move in a forbidden combination. The apparatus eventually produces the desired opposite movement. The author distinguishes this outcome-dependent instrumental structure from a Pavlovian arrangement in which the schedule of stimuli is not controlled by the animal's response. He also explicitly simplifies reward, noting that specialized physiological processes complicate the reduction of all training to punishment avoidance (§8/8).

In §§8/10–11 (pp. 115–118), alternating two environmental settings rejects fields incompatible with either, retaining a field that works in both. In another experiment, two magnets are physically tied together: adaptation restores stability under the constraint, but removal of the constraint makes the system unstable again (Figure 8/11/1). This is direct evidence that rejection is conditional on the test environment. No guarantee of general fitness follows.

Ashby identifies three particularly important failure modes (§§8/13–16, pp. 118–121): (1) inaccurate or missing signals of approaching danger; (2) discontinuous, immediately destructive environments, in which feedback arrives too late; (3) inappropriate trial duration. A trial abandoned too early may be falsely rejected; one continued too long can destroy the adapting system. He also notes that some problems simply have no solution in the system's repertoire (§8/11). These are not incidental imperfections: they are structural conditions on whether negative selection is possible at all.

### 6. Biological embodiment and selection of selection mechanisms (Chapter 9)

Ashby considers neural circuits with persistent activity, changes in cellular processes, and molecular configurations as possible step-mechanisms (§§9/4–9, pp. 123–128). He explicitly acknowledges uncertainty about the physiological embodiment. The theory is functional, not a demonstrated map of neural mechanisms. In §§9/10–13 he argues that distinct sustained trials indicate some form of lower-variety, step-like parameter behavior, although whether a process appears discrete depends on observational time scale. His reference to Dancoff's principle concerns the economy of variety in evolved systems, not direct evidence for a particular molecular memory mechanism.

Two time scales of disturbance suggest two levels of feedback: frequent small disturbances can be handled by the existing field, whereas rarer parameter changes require a change of field (§§9/14–15). The goal itself can be changed by modifying the distribution of critical states or the mapping from environmental variables to them (§9/16). In §9/17, genetic inheritance determines the general nature of the mechanism, the essential variables and limits, and the relation that makes failures change the parameters. Individual experience determines particular parameter values. In §9/18 he argues that even one heritable step-mechanism might sometimes improve survival and thus allow gradual evolution toward ultrastability. This is a plausible evolutionary route, not empirical reconstruction of the historical origin of nervous systems.

**Project interpretation:** negative selection can act at nested levels. A population-level evolutionary process selects machinery that subsequently rejects maladaptive configurations within an individual. The preservation of the individual is compatible with the turnover of its active behavioral policies. The criteria and the machinery that implements rejection still require a source of adaptation; negative selection is not a mechanism that supplies its own standards without prior structure.

### 7. Recurrence, memory, and the exclusion of irrelevant feedback (Chapter 10)

Simple ultrastability fails to accumulate adaptations. The Homeostat re-exposed to an old environment may have to search again because its intervening adaptation overwrote the previous parameter values (§§10/4–7, pp. 139–141). A configuration stable in all encountered environments can avoid this, but finding it becomes expensive as the environments multiply; a new condition can reopen the search.

For the ideal case in which adaptation to a second environment leaves the first adaptation exactly intact, Ashby deduces the need for separate sets of step-mechanisms and environment-dependent gating of their inputs and outputs (§§10/8–10, pp. 142–145; Figure 10/9/1). The old store is protected from feedback originating in the second situation and its influence is functionally excluded while it is irrelevant. He stresses that the gate is a functional relation, not necessarily a physically discrete structure; random fixed assignments can suffice if recurrent situations reliably access the same sets. Sections 10/11–13 qualify the proposal: sequential composition is useful only where the environment permits it, and observed accumulation does not uniquely identify the neural implementation.

This is more than a recommendation to remember successes. The selective exclusion of irrelevant signals prevents useful past information from being destroyed by later selection. It qualifies as an enabling mechanism of negative selection, with constructive storage and recall as indispensable complements. It also refines the existing catalogue entry on cumulative exclusion: retaining successful configurations can be much cheaper than recording every rejected setting. Conversely, if recurrence is misleading or the environment changes, reusing an old response can be harmful.

### 8. The cost of whole-candidate rejection versus selective resampling (Chapter 11)

The book's most important quantitative result for this project appears in §§11/2–9 (pp. 148–154). Consider \(N\) independent tests, each passed by a randomly sampled component with probability \(p\). A global test accepts only if all pass. Ashby contrasts three modes: resample all components on every failure; search for one successful component at a time and retain it; or resample only the failing components in parallel.

The expected number of trials for global search is \(p^{-N}\); for serial accumulation it is \(N/p\). For parallel selective resampling, Ashby identifies the maximum of the individual waiting times. A modern exact expression for independent geometric waiting times \(G_i\) on the positive integers is

$$
\mathbb E[\max_i G_i]=\sum_{t=0}^{\infty}\left[1-(1-(1-p)^t)^N\right].
$$

This is an extension of the author's comparison, not his printed formula. For fixed \(0<p<1\), parallel rounds grow logarithmically with \(N\); the total expected number of component samples remains \(N/p\). For \(N=100\), \(p=1/2\), global search averages \(2^{100}\) rounds, serial accumulation 200, and parallel selective resampling about 8 rounds. These are model calculations, not measured biological times. Parallelism changes the accounting of elapsed rounds and resource use, which must be distinguished.

Ashby's wheel example (§11/5), number-plate sequence (§11/7), and crystallization example (§11/8) illustrate this principle. The important distinction is not simply negative versus positive selection; it is whether the test and the architecture permit successful partial configurations to persist. A whole-candidate rejection rule discards 999 successful components along with one failing component. Selective resampling changes only the component that failed. This has a direct analogue in constraint solving, modular engineering, evolutionary computation, and error-correcting learning.

Sections 11/10–12 (pp. 154–157) argue that cumulative adaptation requires restrictions on effective communication: changing the step-mechanisms responsible for one essential variable must not disrupt behaviors already adapted to others. This is a structural requirement under the stated preservation assumptions, not a universal rule that sparse networks are better. When components interact strongly, local success may not be a valid partial solution at all.

### 9. Functional disconnection and polystability (Chapters 12–13)

Ashby's operational independence test compares transitions of \(Y\) from states differing only in \(X\) (§§12/3–8, pp. 159–163). Independence can hold at two points, across a region, or unconditionally; it need not be reciprocal. Physical proximity, a material link, or a flow of energy does not establish causal dependence. This provides a useful test before removing a channel or assuming that a rejected component is irrelevant.

In §§12/10–18 (pp. 164–170), an intermediate variable that remains constant can functionally block a chain of effects. Thresholds can produce such constancies, and changing which variables are constant allows switching without altering physical wiring. Figure 12/12/1 illustrates multiple effective connectivity patterns from one primary graph. Functional suppression of selected pathways can temporarily separate a large system into independent subsystems. The qualification is important: ordinary inactivity is not by itself selective elimination; deliberately or adaptively restricting disruptive channels to conserve useful organization meets the razor.

Ashby's polystable system (§13/2, pp. 172–173) consists of parts rich in equilibrium states, sampled and joined according to a specified distribution. Each particular realization is state-determined; randomness concerns the ensemble from which the observer samples. He distinguishes exceptional possibilities from typical behavior (§13/3). Let \(i\) count the variables currently at equilibrium. In a richly connected system one active variable can disturb many previously equilibrial ones, so that a near-success is lost (§§13/6–9). With no links, \(i\) cannot decrease and reaches total equilibrium if all parts settle (§§13/10–13). Intermediate cases show partial accumulation and occasional reversals. The probability argument depends on the ensemble and independence assumptions; he notes that thresholds may violate these assumptions (§13/12).

Dispersion (§§13/14–20, pp. 178–183) means that different stimuli can activate different, potentially overlapping sets of variables. If each independently activates a fraction \(r\), expected overlap is \(r^2\). This suggests a means of preserving prior adaptations while allowing new ones; it also explains why localization of a function need not correspond to one compact physical region. Ashby discusses the lesion studies of Pavlov and Lashley as consistent with distributed functional organization. Random dispersion alone, however, does not guarantee that related tasks share useful variables or that unrelated tasks avoid harmful overlap. He explicitly raises the risk of cumulative interference (§13/20).

### 10. Habituation and robustness by differential persistence (Chapter 14)

A repeated disturbance moves the system from one equilibrium's confluent (roughly, a basin of attraction) to another unless the disturbance leaves it within the current confluent (§§14/1–5, pp. 184–187). Equilibria that are resistant to that disturbance preferentially retain the system. Ashby argues that smaller responses can have an advantage if larger responses are more likely to alter their own causes. This is a proposed dynamical explanation for habituation rather than a claim that response suppression is always adaptive.

Figures 14/6/1 and 14/6/2 (pp. 188–189) supply a direct demonstration: repeated displacement triggers parameter changes when a large response reaches a critical boundary, but ceases to trigger changes once a setting produces a sufficiently small response. Ashby relates this to Jennings' protozoan observations and Humphrey's snail experiments (§14/7); the latter are presented as evidence against a simple fatigue explanation because stronger stimuli did not produce the earlier habituation expected from fatigue. The demonstrations establish sufficiency of a mechanism in the apparatus, not a unique biological explanation.

The extension to small irregular disturbances (§§14/8–10, pp. 190–191) is especially relevant. Figure 14/9/1 contrasts fields with equilibria or cycles near critical states against one whose equilibrium lies farther from the boundary. The former are more likely to be displaced into critical states, triggering their replacement. The latter can survive many such disturbances. Thus repeated bounded perturbations selectively remove fragile fields and favor fields with greater margins of stability without prescribing a robustness score.

This is a mechanistic precursor to the project's discussions of stress screening, robust feasibility and antifragility through selection. It is not a proof that every perturbation improves robustness: basin geometry, recurrence, accessible alternatives, disturbance distribution and consequences of failure matter. A danger signal that must remain effective should not be habituated away. Nor does surviving sampled small shocks establish resilience to unprecedented large shocks.

### 11. Iterated, serial and multistable adaptation (Chapters 15–16)

Ashby proposes that terrestrial environments often exhibit part-functions: long intervals of constancy interrupted by change, with many possible causal links temporarily inactive (§15/2, pp. 193–196). The same agent can therefore face a succession of partially independent subproblems. His driving example shows that steering, acceleration and gear changes can sometimes be practiced separately but interact in ordinary driving.

The ideal iterated system consists of independent subsystems that can adapt separately (§§15/4–7). Adaptations accumulate without destroying each other. Serially joined environments permit adaptation in a directed order (§§15/8–11, pp. 200–204). Learning to obtain food while preserving an already established collision-avoidance mechanism illustrates how selection can reject new feeding behaviors that conflict with the older function. His reported example of chimpanzees learning to obtain fruit via tokens suggests that a useful sequence of intermediate skills can make a task achievable that was not achievable as a whole (§15/9). The channel capacity between serial stages matters: excessive propagation of disturbance can prevent completion of later stages.

In Chapter 16 he considers reciprocal interaction. Richly joined problems defeat simple ultrastability when viable combinations are rare (§§16/2–4). In contrast, a multistable system contains comparatively weakly coupled environmental subsystems and corresponding adaptive feedback loops (§§16/5–7, pp. 208–210). Local subsystems adapt to one another, while inactive parts may remain unchanged. A setting for a subsystem repeatedly interacting with two neighbors is retained only if it is compatible with both. Figure 16/8/1 (p. 211) records a three-unit Homeostat whose central unit alternately interacts with either neighbor; settings compatible with only one pairing are replaced until a setting compatible with both is found. Weak coupling enables partial successes to accumulate, although general convergence and adaptation time remain conditional (§16/11).

In §§16/12–15 (pp. 214–217), Ashby explains retroactive inhibition using overlap between the sets of step-mechanisms activated by two learning situations. Widely different stimuli may activate nearly disjoint sets, conserving previous adaptation; similar stimuli may interfere. He cites Müller and Pilzecker's reported recall rates (56% after an idle interval versus 26% after intervening learning), and work by Robinson and Skaggs on similarity of learning material. These are historical observations reported by Ashby, not independently checked experimental replications. The model can accommodate both memory and interference: complete isolation maximizes independence but cannot explain interference; full integration allows interference but prevents retention. The useful architecture lies between those extremes.

### 12. Ancillary regulations: selecting where, when and how to reject (Chapter 17)

Section 17/3 (pp. 218–219) makes explicit that additional communication can harm adaptation in three ways: testing before its consequences arrive, overwriting memories of other situations, and disrupting local successes by excessive coupling. But direct communication may be indispensable where the environment cannot carry information rapidly enough (§§17/4–5). Coordination through a shared environment can sometimes replace direct neural communication; the tennis example is an illustration, not an experiment establishing the absence of internal pathways.

Ashby recognizes that efficient ultrastability itself has parameters requiring regulation (§§17/10–12, pp. 227–229): trial duration; the mapping from failure to switching and success to retention; gating of past adaptations; the abundance of local equilibria; and the distribution of second-order feedback. Misrouting the failure signal from subsystem A to subsystem B may erase B's successful adaptation and leave A's problem unresolved (§17/11). His chess example asks whether a loss should induce changes in openings, middle-game or end-game strategy. Negative information alone does not identify the causal locus of correction.

The law of requisite variety constrains these ancillary regulations (§17/13). Their adjustment requires adequate selection capacity, which Ashby ultimately attributes to natural selection or adaptation mediated by inherited machinery. This is a resource constraint on regulation, not independently a method of negative selection. It supports a crucial research distinction between a veto signal that merely announces failure and feedback organized to make rejection informative and appropriately targeted.

### 13. Selection as a property of dynamical systems (Chapter 18)

Ashby's general claim in §§18/1–3 (pp. 231–233) is that selection is pervasive in isolated state-determined systems. Two trajectories can coalesce but one state cannot have two different successors under a single-valued transition. As time passes, the set of possible current states can contract. A rundown clock is a simple example; the Homeostat is a richer one, since its parameter settings settle while its main variables remain capable of active regulation.

For a finite state space \(X\) and fixed deterministic map \(F:X\to X\), the sets \(X_t=F^t(X)\) satisfy

$$
X_{t+1}\subseteq X_t.
$$

This modern restatement identifies the precise sense in which reachable states are eliminated. In a finite system the process eventually reaches the set of periodic states, not necessarily only fixed points; a bijection need not eliminate any states at all. For an infinite or continuous state space, cardinality is generally a poor measure of contraction, and invertible flow may have an attractor without losing distinct states at any finite time. One must specify the measure, observation scale, or asymptotic sense of selection. These qualifications delimit the author's more expansive rhetoric.

His digit-store example (§18/2, p. 232) is stronger than a mere analogy. A randomly selected pair of stored decimal digits is multiplied, and the first digit is replaced by the last digit of the product. Odd can become even, but even cannot become odd. Zero is absorbing at a store and can spread when selected as a multiplier. Thus even digits displace odds, and under suitable initial conditions zeros displace other digits. The operation preferentially preserves particular properties without a separately programmed fitness function. However, convergence to all zeros is not guaranteed for every initial population: a population containing only odd digits, for example, cannot produce zero. The example therefore demonstrates asymmetric state transitions and differential persistence, not inevitable global adaptation or the emergence of valuable complexity.

Ashby goes further in §18/3, suggesting that the same logic makes the emergence of life from a vast polystable world inevitable. That is a speculative extrapolation beyond the formal result. State contraction neither guarantees replication, functional organization, increasing complexity, nor the origin of life. A dead organism may be more persistent in a trivial dynamical sense. The author himself distinguishes the dynamic active defenses of organisms from the passive resistance of granite or a rundown clock. The catalogue should preserve that distinction rather than classify every approach to equilibrium as useful negative selection.

### 14. Amplifying adaptation by delegating selection to the environment (Chapter 18)

Sections 18/4–7 (pp. 234–237) distinguish direct genetically specified regulation from indirect regulation in which genes specify machinery that uses environmental information to learn the details of successful behavior. If a regulator \(M\) can keep essential variable \(X\) within bounds whenever parameter \(P\) is within its own appropriate range, regulating \(P\) may yield much more regulation of \(X\) than the amount directly supplied to \(P\). This is amplification of regulation, not a violation of requisite variety: the environment supplies an additional information channel. Ashby's analogy is teaching a child to use a dictionary rather than spending all the available time supplying definitions. The mouse provides much of the detailed information needed for the kitten to learn to catch mice.

The negative-selection contribution is a design principle: specify the admissibility conditions and provide a mechanism that changes failed configurations, rather than attempt to encode a comprehensive table of successful responses in advance. This delegates the detailed discrimination to outcome feedback. It requires an environment whose structure remains stable long enough for learning, accessible informative feedback, and a repertoire capable of responding to that information. The dictionary analogy illustrates indirect information access, not itself negative selection.

### 15. Higher-order rejection and satisficing (Chapter 17, §§17/7–9)

A particularly valuable refinement occurs on pp. 224–226. Ashby distinguishes finding an acceptable value from finding an optimum, using a market containing a hundred unfamiliar kinds of fruit. Finding the best according to an unknown taste requires extensive comparison and memory; finding an acceptable one may require only a few sequential tests against a threshold. The distinction is strongest when testing is costly and the acceptability criterion is reliable. It anticipates the logic of satisficing, though that terminology is not Ashby's here.

More importantly, Ashby makes adaptation time itself an essential variable at a higher level. If a search has made a hundred unsuccessful trials and time or exhaustion now violates its own limit, the higher-order controller should change the population from which trials are drawn rather than simply perform a hundred-and-first trial of the same kind (§17/8, p. 225). In his example, a cat may abandon manipulation of objects in a box in favor of vocalizing. The lower-level rejection acts on individual responses; the higher-level rejection acts on the class of responses or the search regime. This is an explicit instance of selection over selection mechanisms, distinct from merely rejecting another candidate. It does not guarantee that any alternative search class is better or even viable.

### 16. Mathematical foundations and tests (Appendix, Chapters 19–22)

The appendix supports and qualifies the foregoing arguments:

- **State determination and abstraction (Chapter 19).** Section 19/2 relates a machine with input to a mapping from conditions and internal states into internal states. A simplification is valid if the induced equivalence relation is compatible with the transition law; otherwise information removed from the representation may be essential for prediction. Canonical equations distinguish the actual transitions from the observer's chosen representation. This offers a principled limit on model reduction, not a claim that omission by itself improves a model.
- **Stability and counterexamples (Chapter 20, §§20/2–10, pp. 253–261).** The linear stability criterion uses the real parts of the characteristic roots; Ashby also presents Hurwitz's determinant test, which can reject an unstable matrix without integrating the entire trajectory. His worked examples explicitly demonstrate that fixing a variable or making an individual component more stable can destabilize the whole, and that individually stable variables and stable pairs need not form a stable triple (§20/9). Section 20/10 compares randomly assembled matrices of increasing dimension and reports a declining fraction passing the stability tests. In six series of physical Homeostat experiments with two, three and four interacting units, the stable fraction likewise fell as the number increased (Figure 20/10/1, p. 261). Ashby cautiously proposes an exponential probability in his particular random ensemble; independence of the determinant signs is a hypothesis, not a general theorem. Later work by Gardner and Ashby and by May provides a separate avenue for investigating stability and complexity.
- **Parameters and joining (Chapter 21).** Parameter changes alter fields, and joining systems turns parameters that were previously fixed into functions of other variables. This is the formal basis for the competing effects of connectivity: it increases the available repertoire but can undermine independent adaptation. The chapter is chiefly mathematical infrastructure for the selection mechanism, rather than a separate exclusion procedure.
- **Ultrastability and temporary independence (Chapter 22).** In §22/6 (p. 276), Ashby describes main variables and step-functions governed by coupled equations, with parameter changes at critical surfaces. Section 22/7 derives the expected trial count of \(1/p\) for independent fields with probability \(p\) of being terminal. The assumptions are essential: correlated sampling, changing environments, or an inaccessible viable region invalidate the simple waiting-time calculation. Sections 22/8–14 (pp. 277–280) formalize conditional independence and effective connectivity, including the sufficient condition that a wall of constant intermediate variables isolates two subsystems. Section 22/8 also warns that nonlinear effects need not admit a unique additive partition among their causes, another reason why failure detection and component-level rejection must be distinguished.

## Key quotations

The following short passages were checked against the printed page images of the supplied edition. Emphasis is omitted; quoted spelling and punctuation are preserved. These are Ashby's words, not modern restatements.

> every part has a power of veto over the states of equilibrium of the whole.

— §6/9, p. 79 (last sentence). The most direct formulation of distributed exclusion: a global equilibrium cannot persist against the change-producing action of any constituent part.

> If the trial is unsuccessful, change the way of behaving; when and only when it is successful, retain the way of behaving.

— §7/7, p. 84 (paragraph introducing the basic rule). The clearest specification of the failure-contingent selection mechanism. It couples rejection with selective retention rather than opposing the two.

> partial successes can be conserved and accumulated.

— §11/6, p. 152 (closing clause). The key to avoiding the exponential cost of rejecting whole configurations when their parts can be tested separately.

> Finding an optimum is a much more complex operation than finding a value that is acceptable (according to a given criterion).

— §17/7, p. 224 (second paragraph). An explicit distinction between optimization and threshold-based acceptability; it identifies one circumstance in which a negative veto may save search effort.

> every single-valued operation tends to select forms that are peculiarly able to resist its change-inducing action.

— §18/3, p. 233 (first paragraph). Ashby's most ambitious generalization. It connects selection to dynamical persistence rather than restricting it to reproduction, but requires the qualifications discussed above.

## Synthesis

### Negative selection as a hierarchy of vetoes

The catalogue's definition applies most strongly to Ashby's rejection of inadequate behavioral fields, not to the mere presence of negative feedback. A useful hierarchy is:

| Level | What is tested | What is excluded or changed | What persists |
| --- | --- | --- | --- |
| Ordinary regulation | Deviations of main variables | Deviations are counteracted, not necessarily candidates rejected | The existing control organization |
| Ultrastability | The outcome of a behavioral field | Parameter settings that trigger critical states | A field maintaining essential variables within limits |
| Multistability | Local adaptation and compatibility | Failed local configurations and disruptive effective interactions | Partial adaptations and compatible combinations |
| Ancillary regulation | The performance of the search itself | Inefficient trial regimes, inappropriate feedback routing, or harmful connectivity | A workable process for adaptation |
| Evolution | Survival and reproduction in the environment | Heritable forms with lower differential reproductive success | Mechanisms capable of generating and testing adaptive behavior |

The first level is a boundary case; the next three satisfy the razor when exclusion performs the specified work. The final level belongs to the already established biological selection framework. Ashby's insight is that the levels can support one another without being identical.

### Three kinds of exclusion, three kinds of memory

The project should distinguish three mechanisms that might otherwise all be called elimination:

1. **Extensional exclusion:** an explicit candidate set is narrowed, as in a version space. Rejected members remain excluded unless the assumptions change.
2. **Dynamical exclusion:** an unacceptable active organization cannot remain in operation, as in ultrastability. A previously rejected configuration may reappear; selection acts on residence time and persistence, not on a permanent list.
3. **Functional exclusion:** an irrelevant or disruptive influence is prevented from acting, as in gating or temporary disconnection. The underlying component may remain available in other contexts.

Ashby primarily demonstrates the second and third. The associated memory can be an explicit record of failures, retention of a successful organization, or protection of context-specific stores from unrelated feedback. These are different design choices. The Homeostat shows that a system can become adapted without remembering the entire sequence of failures, but also that simple retention can fail under recurrence. The comparison complements Campbell's blind variation and selective retention and the catalogue's search by cumulative exclusion; it does not replace them.

### The architecture of a useful exclusion test

A binary veto can be very cheap in informational terms. It may identify that a candidate is not viable while leaving the construction of the next candidate unspecified. But the cost saved by avoiding a detailed positive specification can reappear in testing, generating alternatives, or recovering from damage. Ashby supplies several structural requirements for efficient negative selection:

- The tested constraint must be informative about the desired outcome; the available alternatives must include viable ones.
- Failures must be detectable before the adapting entity is irreversibly lost, and trials must last long enough for relevant consequences to arrive.
- The feedback must reach the locus capable of changing the cause of failure, rather than indiscriminately destabilize unrelated successful configurations.
- Tests should exploit the structure of the problem: independently testable subproblems allow local rejection and conservation of partial successes; interacting subproblems require compatibility tests and sometimes global revision.
- The search regime itself may need to be rejected when repeated failure indicates that continued sampling is unproductive.

These requirements qualify the project's general pattern. Selective elimination is not one operation with a universal efficiency advantage. The granularity, timing, routing and conditionality of rejection matter just as much as the strength of the veto.

### Asymmetric knowledge and indirect regulation

Ashby's account supplies a concrete reason that a negative criterion may be easier to specify than a preferred result: a designer may know the essential variables and safe limits without knowing the field of interactions that will maintain them. The environment can then act as the experimental apparatus that supplies discriminating information. This resembles Popperian error elimination, counterexample-guided synthesis and robust constraint screening, but differs from each in the unit rejected and the source of feedback. It also provides a cybernetic counterpart to Taleb's emphasis on identifiable fragilities under uncertainty; Ashby's treatment is more specific about the architecture that makes rejection productive and the limits imposed by destructive experiments.

The resulting synthesis is a conjectural generalization for the project: **effective negative selection may be most economical when undesirable outcomes are easier to detect than desirable internal structures are to specify, and when the consequences of rejection can be confined to the smallest appropriately testable unit.** Neither proposition implies that fewer components or connections are always better.

## Limitations and boundaries

**Selection is not convergence.** The veto theorem establishes a condition on possible equilibria. It does not establish that an acceptable equilibrium exists, that the generator reaches it, that tests correctly identify it, or that the system can survive until it is found. Under independent sampling with a fixed positive success probability, eventual success follows probabilistically; that special case should not be generalized to arbitrary dynamical systems.

**Survival is not optimality.** A retained field has passed the available tests. It may be inefficient, fragile under untested disturbances, harmful to other variables not treated as essential, or one among many adequate alternatives. Ashby's physiological criterion does not furnish a general theory of truth, flourishing, ethics or value. His own distinction between acceptability and the optimum is especially useful here.

**Failure does not imply causal identification.** The fact that a combined state fails a constraint does not establish which component should change. Global rejection can be correct but computationally disastrous. Local rejection can be cheaper but wrong if the tested components interact. The appendix's counterexamples show that fixing or intrinsically stabilizing a component may destabilize the whole. The project should resist interpreting all subsystem removal as a safer alternative to addition.

**Destructive tests and premature rejection.** The time needed to obtain useful information may exceed the time available before irreversible damage. Faster selection is not necessarily better selection; slowing a parameter change, adding a protective layer or using a surrogate experiment may be necessary to make the test meaningful. There is also a genuine difference between suppressing a harmless repeated response and ignoring a warning signal that predicts a future catastrophe.

**Context and nonstationarity.** A previously unsuccessful response can become adaptive in a new environment; an old successful response can fail when conditions change. Context-dependent gating preserves useful alternatives but can also preserve outdated beliefs or policies. Tests that are valid only in one situation should not permanently exclude candidates in all situations.

**The value of connection.** Weak coupling promotes conservation of partial successes, but additional links may increase useful behavioral variety and convey warnings earlier (§§17/5–7). Total disconnection is not a general optimum. The design question concerns the minimum sufficient and appropriately distributed interaction needed for the task, not the smallest number of links irrespective of function.

**Determinism and universality.** Ashby's operational state-determined framework is a deliberate idealization. His physical step-mechanisms and assumptions of independence simplify the exposition. The claim that every isolated state-determined system performs significant selection is too broad if interpreted as strict contraction, and the claim that biological life was inevitable is not proved by the selection argument. The finite-map result and the absorbing digit example do not establish the spontaneous production of complex adaptive life. Systems with cycles, reversible dynamics, metastability or persistent fluctuations demand more careful treatment.

**Empirical status.** The Homeostat provides direct evidence that the specified organization can produce adaptive behavior. The animal studies and clinical observations are historical evidence as reported in the book; they do not establish that all nervous systems are ultrastable or that the particular step-mechanisms are biologically real. Contemporary neuroscience, control theory and evolutionary biology require separate review. Ashby explicitly recognizes the limited physiological specificity of his deductions (§§9/20, 10/13, 16/11, 17/9).

## Contributions to the catalogue

The catalogue already includes natural selection, candidate elimination, constraint propagation, cumulative exclusion, robust feasibility, stress screening, negative feedback as a boundary, and failure detection versus localization. The following proposals are intended to add distinct mechanisms or sharpen existing ones, not repeat those entries. All are proposed text only; `index.md` remains unchanged.

### High-priority additions

**Engineering and design — Ultrastability (Ashby).** A second feedback loop changes the parameters governing a system's behavior when essential variables leave acceptable limits, retaining configurations that avoid further violations; unlike ordinary negative feedback, the process selects among control organizations without requiring their successful form to be specified in advance. See Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §§6/9–10, 7/5–11, 7/23–26 and Chapter 8.

**Mathematics and statistics — Distributed equilibrium vetoes.** In a joined state-determined system, each component excludes from the possible joint equilibria those states in which it would continue to change under the conditions supplied by the others; global equilibrium is the intersection of the component equilibrium conditions, though it need not be stable or reached. See Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §§6/8–10.

**Computer science — Selective resampling and cumulative adaptation.** Retain independently verified partial successes and resample only failing components, rather than discard an entire candidate whenever one component fails; for independent tests this can replace exponentially costly global search with linear total sampling effort. The advantage depends on valid decomposition, reliable tests and preservation of compatibility between parts. See Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §§11/5–10 and Chapters 15–16.

**Engineering and design — Functional disconnection and protected adaptation.** Temporarily block feedback or interactions that would overwrite useful prior adaptations or disrupt independently functioning subsystems, while preserving channels necessary for coordination. See Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §§10/8–10, 12/10–17, 17/3–7 and 17/11.

**Computer science — Higher-order rejection of search regimes.** If continued trials from a candidate-generating process fail an independent limit on time, cost or progress, reject or change that process rather than merely sampling another candidate from the same distribution. This requires alternative search regimes and a criterion for switching that does not prematurely discard productive searches. See Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §17/8, pp. 224–226.

### Refinements to existing entries

**Economics and risk — Robust feasibility and safety constraints / Antifragility through selection.** Add: Repeated bounded disturbances can selectively replace behavioral configurations whose equilibria or trajectories lie too close to critical limits, favoring configurations with greater resilience under the sampled disturbances without explicitly ranking robustness. See Ashby (1960), §§14/8–10. This is a within-system counterpart to cohort selection; do not imply immunity to novel hazards.

**Related ideas and boundaries — Negative feedback and requisite variety (control theory).** Retain the current boundary, adding that Ashby's ultrastability qualifies when a second-order feedback changes the active organization after failure, whereas ordinary deviation correction need not select a new organization. Requisite variety constrains the available regulation rather than constituting a rejection mechanism by itself.

**Related ideas and boundaries — Failure detection versus error localization.** Add: A veto can correctly reject a whole configuration without locating the defective part; effective routing of error feedback can conserve already adapted subsystems, while misrouting destroys useful partial solutions. See Ashby (1960), §17/11.

**Related ideas and boundaries — Selection pressure and premature rejection.** Add: Trial intervals must allow consequences to be observed without exposing the adapting entity to unacceptable damage; a faster cycle of rejection may be less effective or fatal. See Ashby (1960), §§8/14–15, 17/3.

**Related ideas and boundaries — Surviving a filter versus satisfying the full objective.** Add: A failure-triggered process may reach a configuration that passes the tested limits without establishing optimality; all possible equilibria may be admissible even when the system never reaches one. See Ashby (1960), §§7/11, 8/11, 17/7.

**Related ideas and boundaries — Dynamical persistence versus adaptive selection.** Repeated state transitions can eliminate transient forms or favor absorbing properties without explicit comparison or replication, but persistence alone does not establish adaptation, improvement or even strict contraction of the state space. See Ashby (1960), §§18/1–3. Consider incorporating this into the existing Lindy effect and progress-versus-survival boundaries rather than creating a separate main entry.

**Psychology and decision-making — Non-compensatory decision rules.** Add Ashby's fruit-market example (§17/7) as an early explicit comparison between finding the best candidate and stopping at the first candidate meeting a threshold. It supplies a useful reference for satisfactory acceptance under search costs rather than a distinct selection mechanism.

**Further reading.** Add Ashby (1960) as a foundational source on the cybernetic organization of selection, the conservation of partial successes and the architecture of efficient trial-and-error adaptation. It merits a place alongside Campbell and Popper, not simply a citation to requisite variety.

### Borderline candidates not recommended as independent entries

Habituation by differential persistence qualifies when a response-producing configuration is selectively replaced, but habituation as a general behavioral phenomenon need not involve this mechanism. Treat Ashby's Homeostat example under ultrastability and robustness rather than classifying all habituation as elimination. Similarly, distributed representations, generic thresholding, model simplification, homeostasis, and indirect regulation are not independently negative-selection methods unless a particular causal exclusion mechanism is identified.

## Research directions

1. **Measure the value of rejection granularity.** Reproduce Ashby's three search regimes, holding the marginal pass probability fixed. Vary dependency structure, false-rejection rates, cost of component tests and cost of globally retesting combinations. Record total evaluations, elapsed rounds, destruction of previously good components and final joint feasibility. Prediction: local resampling dominates global restarts in sufficiently decomposable problems, but loses its advantage when local tests become poor predictors of joint viability.
2. **Recreate the Homeostat in software.** Use a small continuous linear system with switchable coupling matrices and critical surfaces, implementing failure-triggered resampling. Compare a fixed controller, global ultrastability, local ultrastability and a version with explicit memory of rejected fields. Vary trial length, proposal distribution, hazard severity and feedback routing. Assess feasibility, recovery time, cumulative disturbance and whether rejected settings recur. This separates selective persistence from cumulative logical exclusion.
3. **Test robustness by differential persistence.** Compare selection under no disturbances, bounded recurring disturbances and held-out shifts. Measure distance to critical boundaries, basin geometry, rate of parameter turnover, injury or failure cost and generalization. Prediction: bounded disturbances can enrich configurations with larger margins against the tested distribution, but too much stress can prevent retention or destroy the adapting system. This provides a tractable bridge between Ashby and the project's risk research.
4. **Study gating and interference.** Construct a recurrent-task experiment varying similarity, overlap of active parameters and the strength of between-task coupling. Compare fully shared parameters, fixed independent stores, and dynamically gated modules. Measure old-task retention, new-task acquisition and transfer. The hypothesis is an intermediate optimal degree of coupling for environments with partly shared structure, not a universal optimum or a monotonic advantage of sparsity.
5. **Investigate feedback routing as credit assignment.** Compare random, locally matched and inferred mappings from failed constraints to parameter changes. Measure how many preserved local successes are lost for each corrected constraint. Test whether identifying a small causal neighborhood can be more valuable than obtaining a more precise global failure score. Distinguish the cost of finding the neighborhood from the savings in subsequent trials.
6. **Model higher-order exclusion.** Give a search multiple generators and allow switching only after a separate trial-budget or progress criterion is exceeded. Compare fixed budgets, adaptive switching and restarts of the same generator. Quantify the cost of premature switching and of over-persistence under heavy-tailed search times. This tests the distinctive higher-order mechanism of §17/8.
7. **Define selection intensity in dynamical systems.** For finite maps, compare shrinking reachable sets, occupancy distributions, transient lifetimes and attractor basins. For stochastic or continuous systems, specify an observation scale and appropriate measures before claiming that a process eliminates states. Use reversible systems and absorbing but undesirable outcomes as negative controls. This would turn Ashby's expansive Chapter 18 claim into testable, bounded propositions.
8. **Map the intellectual lineage.** Compare Ashby's 1940–1950 papers and 1956 cybernetics textbook with Campbell's 1960 account of blind variation, Popper's theory of error elimination, later work on near-decomposability and the stability of random networks, and modern safe exploration and continual learning. Establish historical influence from citations or archival evidence rather than assuming that analogous mechanisms imply direct transmission.

## References

### Primary source and works explicitly cited by Ashby

The primary book was inspected directly. The other publications below are selected from its citations and bibliography or from Ashby's own archive; links identify the works for follow-up rather than imply that their full texts were independently reviewed here.

- Ashby, W. R. (1940). Adaptiveness and equilibrium. *Journal of Mental Science*, 86, 478. [Author's bibliography](https://ashby.info/bibliography.html).
- Ashby, W. R. (1945). The physical origin of adaptation by trial and error. *Journal of General Psychology*, 32, 13. [Author's bibliography](https://ashby.info/bibliography.html). A particularly promising antecedent to Chapters 6–8.
- Ashby, W. R. (1947). Interrelations between stabilities of parts within a whole dynamic system. *Journal of Comparative and Physiological Psychology*, 40, 1. [Author's bibliography](https://ashby.info/bibliography.html).
- Ashby, W. R. (1950). [The stability of a randomly assembled nerve-network](https://doi.org/10.1016/0013-4694(50)90085-X). *Electroencephalography and Clinical Neurophysiology*, 2, 471–482.
- Ashby, W. R. (1956). [*An Introduction to Cybernetics*](https://www.ashby.info/Ashby-Introduction-to-Cybernetics.pdf). London: Chapman & Hall. Ashby's companion work, frequently cited as *I. to C.* in the revised edition; especially relevant for the formal theory of regulation, selection and variety.
- Ashby, W. R. (1960). [*Design for a Brain: The Origin of Adaptive Behaviour*](https://doi.org/10.1007/978-94-015-1320-3). 2nd ed., revised. New York: John Wiley & Sons; London: Chapman & Hall.
- Cannon, W. B. (1932). *The Wisdom of the Body*. [Bibliographic search, National Library of Medicine](https://www.ncbi.nlm.nih.gov/nlmcatalog/?term=Cannon+The+Wisdom+of+the+Body). The homeostasis framework used in Chapter 5.
- Jennings, H. S. (1906). [*Behavior of the Lower Organisms*](https://doi.org/10.5962/bhl.title.57732). New York: Columbia University Press. Examples of adaptive activity, habituation and environmental structure.
- Rosenblueth, A., Wiener, N., & Bigelow, J. (1943). [Behavior, purpose and teleology](https://doi.org/10.1086/286788). *Philosophy of Science*, 10, 18–24. Historical cybernetic context for feedback and apparent goal-directedness.
- Sommerhoff, G. (1950). *Analytical Biology*. Oxford. [Bibliographic search, WorldCat](https://search.worldcat.org/search?q=Sommerhoff+Analytical+Biology+1950). Ashby acknowledges independent parallel development of ideas on adaptive coordination (§5/12, footnote, p. 69).

Other promising sources named in the supplied book's references (pp. 281–282) include Humphrey's *The Nature of Learning* (1933), Müller and Pilzecker's work on memory (1900), Hilgard and Marquis's *Conditioning and Learning* (1940), and Sperry's 1947 work on crossed nerves. Their detailed findings should be verified against the original publications before use as independent evidence.

### Cross-disciplinary connections and subsequent work

- Campbell, D. T. (1960). [Blind variation and selective retention in creative thought as in other knowledge processes](https://doi.org/10.1037/h0040373). *Psychological Review*, 67, 380–400. Closely related selectionist account; compare what is varied, what is retained and the role of vicarious tests.
- Popper, K. R. (1963). [*Conjectures and Refutations: The Growth of Scientific Knowledge*](https://www.routledge.com/link/link/p/book/9780415285940). Compare epistemic error elimination with dynamical rejection of a control organization.
- May, R. M. (1972). [Will a large complex system be stable?](https://doi.org/10.1038/238413a0). *Nature*, 238, 413–414. A later mathematical development of the stability–complexity question raised in Ashby's Appendix.
- Taleb, N. N. (2012). [*Antifragile: Things That Gain from Disorder*](https://www.penguinrandomhouse.com/books/176227/antifragile-by-nassim-nicholas-taleb/). Compare bounded stress selection, viability and ruin with Ashby's §§8/13–16 and 14/8–10.

## Source coverage and verification

The supplied PDF was opened directly and has 293 PDF pages, with a scan of the revised edition's title and copyright pages, prefaces, contents, 18 main chapters, four mathematical appendix chapters, references and index. The initial embedded preview exposed only the first 150 PDF pages (through printed p. 142). The remaining mounted pages were rendered and subjected to OCR because the file has no usable embedded text layer. The review uses the supplied scan throughout; public sources were consulted to identify authoritative bibliographic links and further reading, not as a replacement for the book.

| Source section | Printed pages | Inspection and extraction status |
| --- | --- | --- |
| Title, copyright, both prefaces, contents | v–ix and unnumbered preliminaries | Page-image inspection; edition, scope and chapter structure established. |
| 1. The Problem | 1–12 | Page-image reading; reflex/learned distinction, relational correctness, assumptions. |
| 2. Dynamic Systems | 13–29 | Page-image reading; primary operations, state determination, abstraction. |
| 3. The Organism as Machine | 30–43 | Page-image reading; organism–environment system and essential variables. |
| 4. Stability | 44–57 | Page-image reading; region stability, feedback, holistic counterexamples. |
| 5. Adaptation as Stability | 58–70 | Page-image reading; homeostasis, survival and constraints. |
| 6. Parameters | 71–79 | Page-image reading; fields and equilibrium veto theorem. |
| 7. The Ultrastable System | 80–99 | Page-image reading; double feedback, trial and error, critical states, retention. |
| 8. The Homeostat | 100–121 | Page-image reading; construction, experimental tracings and failure modes. |
| 9. Ultrastability in the Organism | 122–137 | Page-image reading; biological hypotheses, levels of feedback and inherited machinery. |
| 10. The Recurrent Situation | 138–147 | Page images through p. 142, OCR inspection of remainder; gating, memory and recurrence. |
| 11. The Fully-joined System | 148–157 | Substantial OCR inspection; probability comparisons and cumulative adaptation; p. 152 visually rechecked. |
| 12. Temporary Independence | 158–170 | Substantial OCR inspection; conditional independence, constancy, thresholds and functional disconnection. |
| 13. The System with Local Stabilities | 171–183 | Substantial OCR inspection; ensemble definition, progression, dispersion and localization. |
| 14. Repetitive Stimuli and Habituation | 184–191 | Substantial OCR inspection; confluents, demonstrations and minor disturbances. |
| 15. Adaptation in Iterated and Serial Systems | 192–204 | Substantial OCR inspection; environment structure, independent and serial accumulation. |
| 16. Adaptation in the Multistable System | 205–217 | Substantial OCR inspection; compatibility, apparatus demonstration and interference. |
| 17. Ancillary Regulations | 218–230 | Substantial OCR inspection; communication, acceptable values, higher-level regulation, routing and requisite variety; p. 224 visually rechecked. |
| 18. Amplifying Adaptation, including Summary | 231–238 | Full page-image inspection of the argument and summary; p. 233 quotation visually rechecked. |
| 19. The State-determined System | 241–252 | Selective OCR inspection, especially §§19/1–7 and chapter structure; not a complete derivation audit. |
| 20. Stability | 253–261 | Substantial OCR inspection, especially §§20/6–10; formal criteria, counterexamples and experiment summaries. |
| 21. Parameters | 262–271 | Structural OCR survey and selected passages; detailed mathematical derivations not exhaustively examined. |
| 22. The Effects of Constancy | 272–280 | Selected OCR inspection, especially §§22/6–14; trial probabilities and conditional independence. |
| References and index | 281–286 | References surveyed through OCR; index not exhaustively read or checked. |

**Coverage limitation.** All 22 chapters were reached and their subject matter considered, but the inspection is not a verified line-by-line reading of the entire book. Several of the longer OCR excerpts were truncated in the inspection output, so portions of Chapters 11–17 received less detailed scrutiny than the first nine chapters or Chapter 18. The mathematical appendix was surveyed selectively rather than fully worked through. OCR occasionally garbled symbols, names and page footers; formulas cited as modern restatements were independently derived from clearly described assumptions, rather than copied from unreliable OCR. No quantitative table cells have been transcribed where the scan or OCR was ambiguous. The index and ancillary bibliographic details were not exhaustively audited. The extraction is therefore a substantial chapter-spanning review, not an assurance that every relevant passage has been identified.

**Quotation verification.** All five direct quotations were rechecked against page images, at printed pp. 79, 84, 152, 224 and 233. No quotation is based solely on OCR. The bibliographic title and edition retain their original spelling. Other source descriptions are paraphrases; new equations, research proposals and cross-disciplinary interpretations are explicitly distinguished from the author's arguments.

**Editorial decisions.** The review prioritizes functional rejection of active configurations and the preservation of partial successes as Ashby's strongest contributions. Mere homeostasis, passive state persistence and anatomical reduction are treated as boundary cases. Proposed entries are organized under the catalogue's current disciplines rather than creating a new cybernetics section. The canonical catalogue has not been modified.
