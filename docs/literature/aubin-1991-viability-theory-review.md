# Aubin (1991) — Viability Theory

## Source

Jean-Pierre Aubin. [*Viability Theory*](https://doi.org/10.1007/978-0-8176-4910-4). Boston, Basel, Berlin: Birkhäuser, 1991, originally in *Systems & Control: Foundations & Applications*. Reprinted in the Modern Birkhäuser Classics series, 2009. Original ISBN 0-8176-3571-8; reprint ISBN 978-0-8176-4909-8; electronic ISBN 978-0-8176-4910-4. No translator is credited in the supplied front matter. The publisher lists xxv + 545 pages. The uploaded image-only PDF contains 558 physical pages, including preliminary matter, and the original printed pagination is used below.

## Overview

Viability theory offers an unusually explicit mathematical framework for studying evolution subject to conditions that must not be violated. Instead of defining a single optimal trajectory, Aubin starts with a potentially multivalued dynamics, a set of admissible states, and the question of whether a trajectory can remain admissible over time. The theory characterizes the states from which continued viability is possible, identifies restrictions on controls, and develops procedures for obtaining viable evolutions.

Three organizing ideas appear in the Epigraph (pp. ix–xv): nondeterministic dynamics, viability constraints, and an inertia principle. The first supplies alternatives, the second excludes trajectories that cannot satisfy necessary conditions, and the third can help select among the remaining evolutions. Aubin explicitly contrasts this project with choosing controls to optimize an intertemporal criterion. He also acknowledges that viability alone may be insufficiently discriminating (p. xiii).

The catalogue's inclusion criterion is stricter than simply finding a constrained mathematical problem: selective exclusion must do substantive work. The strongest example here is the **viability kernel algorithm**, which repeatedly discards states that have no admissible continuation. The regulation map is a complementary action-level filter. Inertia, equilibrium, ordinary negative feedback, and minimization are not automatically negative selection. The book supplies formal mathematics, worked models, and some numerical illustrations, not a general empirical demonstration that subtraction is superior.

## Relevant ideas

### 1. Constraint-based evolution without a specified optimum

**Source:** Epigraph, pp. ix–xvii; Introduction, pp. 1–9.

Aubin models systems whose evolution admits alternatives and whose state must remain within viability constraints. He motivates the framework with scarcity in economics, homeostasis in biology, ecological constraints in genetics, power relations in games, and social or cultural constraints. A state-dependent set of controls can be revised over time rather than fixed once at the beginning. Exclusion of impossible evolutions reduces the space of possible histories without needing a complete ranking of the surviving ones.

The mathematical model nevertheless needs a description of possible dynamics and constraints. The distinction is between knowing which transitions are possible and knowing which particular future will occur, not between knowledge and ignorance of all future-relevant mechanisms. Aubin's interdisciplinary examples in the introductory material are motivating mathematical metaphors; the mathematical existence theorems do not validate the empirical adequacy of these models.

**Interpretation:** This is a dynamic analogue of version-space learning, non-compensatory choice, and avoidance of ruin. The novel feature is that admissibility is a property of a trajectory and its possible continuations, not just an isolated alternative. Exclusion is meaningful when an entire class of histories or controls is ruled out by constraints. It does not imply that the survivors maximize welfare, fitness, or utility.

### 2. Viability domains and local geometric exclusion

**Source:** §§1.1–1.2, pp. 23–32; §3.2, pp. 83–88; §3.3, pp. 88–92; §3.4, pp. 92–100.

Let a state evolve according to the differential inclusion

$$
\dot{x}(t)\in F(x(t)),\qquad x(t)\in K,
$$

where $F(x)$ gives the possible velocities and $K$ is the constraint set. A solution is viable if it remains in $K$. A subset is viable when there exists at least one such solution starting from each of its states; invariance is stronger and requires all solutions from those states to remain in the subset (Definitions 1.1.2 and 3.3.1).

The contingent cone $T_K(x)$ characterizes first-order directions consistent with remaining in the set:

$$
T_K(x)=\left\{v:\liminf_{h\downarrow 0}\frac{d_K(x+hv)}{h}=0\right\}.
$$

The viability-domain condition (Definition 3.2.1, p. 84) is

$$
\forall x\in K,\quad F(x)\cap T_K(x)\ne\varnothing.
$$

Under the hypotheses of the global Viability Theorem (Theorem 3.3.5, p. 91), including a Marchaud map and a closed subset of its domain in finite dimensions, this condition is equivalent to global viability (using the necessary condition in §3.4). A Marchaud map has upper semicontinuity, compact convex values and linear growth, with the relevant nonemptiness requirements. Nagumo's earlier result for ordinary differential equations is introduced in §1.2, Theorem 1.2.1 (p. 27).

The practical contribution is a change in the type of test: one can check whether there is an admissible local direction at each state rather than solve all possible trajectories explicitly. For an interior state, the contingent cone is the entire state space, so constraints are most immediately discriminating at boundaries. For nonsmooth sets, conventional tangent spaces are inadequate, making the choice of geometric representation consequential.

**Limits:** The existence of a tangent direction is not an unconditional guarantee. The counterexample on pp. 89–90 (Fig. 3.1) uses a velocity map that points toward zero on either side of zero, but has the nonconvex value $\{-1,+1\}$ at zero. The pointwise tangency condition holds on the interval, yet no solution starts at zero. Allowing the convexified value $[-1,1]$ restores the stationary option. Convexification can therefore change the modeled repertoire, and must not be treated as a harmless mathematical convenience when the additional behavior is physically impossible.

### 3. Recursive exclusion and the viability kernel

**Source:** §4.1, pp. 121–131; §4.2, pp. 131–139; §§4.4–4.5, pp. 147–155; proof in §5.3.5, pp. 178–181.

The viability kernel $\operatorname{Viab}_F(K)$ is the largest closed viable subset of $K$ (Definition 4.1.1). Theorem 4.1.2 identifies it with initial states from which at least one infinite viable solution exists. Proposition 4.1.4 (p. 123) shows that outside this kernel but inside $K$, every solution eventually leaves $K$ in finite time and cannot encounter the kernel while remaining in $K$. If the kernel is empty, the set is a repeller in Aubin's terminology.

This separates **current feasibility from future feasibility**. A presently admissible state can already be beyond recovery under the specified dynamics. The complement of the kernel represents model-based inevitable failure, not simply a list of observed failures.

The clearest negative-selection algorithm appears in the discrete case (§4.5.1, Proposition 4.5.1, p. 154). Let $G(x)$ be the set of possible next states. Starting with $K_0=K$, construct

$$
K_{j+1}=\{x\in K_j:G(x)\cap K_j\ne\varnothing\}.
$$

A state is eliminated when none of its successors remains among the survivors. Its elimination can expose previously surviving states as dead ends. Under the proposition's compactness and upper semicontinuity/closed-value assumptions,

$$
\operatorname{Viab}_G(K)=\bigcap_{j\ge 0}K_j.
$$

In a finite transition graph this is repeated removal of vertices with no surviving outgoing edge. It terminates at the greatest self-sustaining subset: precisely the states with an indefinitely admissible path. As an illustrative example developed for this review, consider a chain $a\to b\to c\to d$, where $d$ is forbidden, alongside a cycle $e\leftrightarrow f$. Remove $c$, then $b$, then $a$; retain $e,f$. A direct veto of $d$ alone would fail to expose the upstream dead ends. This is backward propagation of failure, not optimization of an objective or necessarily trial and error in the physical world.

#### Why a naive continuous-time elimination rule can fail

In §4.4.1 (pp. 147–148), the analogous rule is

$$
K_{j+1}=\{x\in K_j:F(x)\cap T_{K_j}(x)\ne\varnothing\}.
$$

Every iteration preserves the true viability kernel, but the intersection need not equal it. Aubin notes that the earlier structure and zero-dynamics algorithms work in certain equality-constrained settings; general inequality constraints introduce problems with closure and limits of contingent cones.

His counterexample is a particle with position $q\in[0,1]$, velocity $v\in\mathbb R$, and bounded acceleration $|\dot v|\le c$, with $c>0$ (pp. 148–149, Fig. 4.5). The first iteration removes outward-moving boundary states, but leaves the interior states unrestricted in velocity; the next iteration removes nothing further. Nevertheless, the actual kernel is

$$
0\le q\le1,\qquad -\sqrt{2cq}\le v\le\sqrt{2c(1-q)}.
$$

For instance, at $q=0.9$ and $c=1$, a velocity of $1$ is presently admissible, but even maximum braking needs a stopping distance of $0.5$, exceeding the remaining distance $0.1$. This numerical substitution is our illustration of Aubin's formula, not a separate experiment reported by him. A boundary-only test cannot detect the impending violation in time.

Aubin develops global contingent sets (§4.4.2) and a modified viability-domain algorithm (§4.4.3, Proposition 4.4.4) to recover a closed viable domain under specified hypotheses. This does not automatically establish equality to the original kernel. The fast viability kernel algorithm (§4.4.4) removes neighborhoods of outward points, not just the points. Theorem 4.4.6 states convergence under Marchaud and Lipschitz assumptions, and Proposition 5.3.8 constructs an exclusion radius independent of prior knowledge of the kernel. Its proof uses bounds on the separation from admissible directions and Filippov's trajectory estimates. This is a rigorous form of generalized rejection: exclude a region when a certificate establishes that no point in it can survive.

Proposition 4.5.2 (p. 155) supplies a limit inclusion for discrete approximations. It should not be read as a guarantee that arbitrary gridding, time-stepping, or pruning will recover the exact continuous kernel, or that convergence necessarily gives a practical runtime.

### 4. Finite horizons, exit tubes, and degrees of recoverability

**Source:** §4.2, Definitions 4.2.1, 4.2.3, 4.2.5; Propositions 4.2.6–4.2.9, pp. 131–139.

Aubin distinguishes hitting the boundary from actually leaving the constraint set (Fig. 4.3, p. 133). He then defines the exit function using the supremum of exit times over available solutions. Under the stated hypotheses, the exit tube $\operatorname{Exit}_F(K,T)$ consists of states admitting a trajectory that stays in $K$ for at least time $T$. Increasing $T$ makes the surviving sets smaller:

$$
T_2\ge T_1\implies \operatorname{Exit}_F(K,T_2)\subseteq\operatorname{Exit}_F(K,T_1),
$$

$$
\operatorname{Viab}_F(K)=\bigcap_{T>0}\operatorname{Exit}_F(K,T).
$$

The complement of a finite-horizon exit tube contains states from which every solution exits by that horizon (Proposition 4.2.7). On compact subsets outside the infinite-horizon kernel there is a uniform finite bound on the time to exit under the strict Marchaud assumptions. This qualification matters: failure eventually along every trajectory alone need not provide a uniform failure time without further structure.

**Interpretation:** Selection pressure can be parameterized by the time over which acceptable behavior must persist. A short test may retain options unable to survive longer; infinite-horizon demands may be inappropriate for temporary missions. The distinction supports staged tests but does not prescribe how long a real trial should last. Hitting a boundary is a warning, not necessarily a failure.

### 5. Filtering controls rather than states

**Source:** Introduction, pp. 1–5; Chapter 6 introduction and §6.1, pp. 199–204, Definition 6.1.2 and Theorem 6.1.4.

When $\dot x=f(x,u)$ and $u\in U(x)$, the regulation map is

$$
R_K(x)=\{u\in U(x):f(x,u)\in T_K(x)\}.
$$

This map removes controls whose induced velocity is incompatible with the local viability-domain condition. If $K$ is a viability domain and the relevant regularity assumptions hold, there are viable solutions; along viable solutions the controls satisfy the regulation law almost everywhere. For a viable feedback implementation, the resulting closed-loop solution must exist and obey the conditions. For a merely constrained set that is not a viability domain, local filtering must be supplemented by analysis of its kernel.

**Interpretation:** The system may retain a set of permitted actions instead of choosing a globally optimal action. This is the action-level counterpart of eliminating unrecoverable states, and differs from ultrastability: it can reject a control in a model before an essential variable actually violates its limits. Aubin's formalism also distinguishes the availability of acceptable options from the construction of an implementable selection among them. The discussion on pp. 200–201 notes the need for appropriate regularity and the nonconstructive character of some continuous-selection results.

### 6. Inertia, heavy viable solutions, and the last warning threshold

**Source:** Epigraph, pp. xiii–xv, Fig. 0.1; Introduction, pp. 5–7; §6.2, pp. 204–210, Proposition 6.2.1 and Figs. 6.1–6.2; Chapter 7 introduction, pp. 235–240; §§7.5–7.6.2, pp. 259–265.

Aubin advocates retaining an existing control as long as it permits a viable evolution. Slow viable solutions minimize the norm of a viable control; heavy viable solutions instead minimize the instantaneous norm of its rate of change among admissible control velocities. These are different criteria: a large constant control can be heavy even if it is not small. The state can continue to change while its control remains fixed. The book connects this to punctuated equilibrium as a mathematical metaphor, not as an empirical theory established for all biological evolution.

A simple economic model illustrates why non-intervention cannot be absolute. Let consumption $x$ obey $\dot x=ax-u$, with $a>0$, scarcity constraint $0\le x\le b$, and price-like control $u\ge0$. If the price may change arbitrarily quickly, it can be adjusted at the constraint boundary. With $|\dot u|\le c$, the admissible state-control pairs form a smaller viability kernel (Proposition 6.2.1). Waiting for consumption to reach $b$ may be too late; the boundary of that kernel gives a last warning threshold at which control must change. Figure 6.1 depicts heavy solutions; Fig. 6.2 shows simulated trajectories with randomly generated control velocities illustrating the boundary barrier. These are mathematical and computational illustrations, not evidence from an observed economy.

Chapter 7 formalizes the metaregulation map on state-control pairs and the role of bounded control derivatives. A viability cell or niche of a fixed control is itself a viability kernel for the constant-control system (Proposition 7.5.1, p. 259). Proposition 7.5.2 considers polynomial open-loop controls, yielding nested sets of states that can be regulated by increasingly flexible control classes. The heavy-solution existence theorem (7.6.4, p. 263) has regularity and growth hypotheses; its subsequent remark (pp. 263–264) explains the inertia property.

**Interpretation:** Viability filtering and secondary selection should be separated. The rejection of nonviable controls is negative selection; choosing the smallest intervention among viable controls is local optimization. Increasing control flexibility is constructive and can enlarge the kernel. Sometimes the best response to an impending violation is a substantial intervention, a redesigned dynamics, or revision of unjustified constraints, not simply doing less.

### 7. Existence, invariance, and compatibility of constraints

**Source:** §§1.1, 3.3; §§4.1–4.2; §5.4.1, pp. 182–183, Theorem 5.4.2 and following remark.

The invariance kernel contains initial states from which **all** solutions remain within the constraints, under the theorem's assumptions. It is generally contained in the viability kernel, which requires **at least one** solution. If nondeterministic alternatives are selectable controls, existential viability is relevant; if they are uncontrollable disturbances, it is not a sufficient safety guarantee. For mixed control and disturbances, an appropriate game or robust-control quantifier order must be specified; neither ordinary kernel should automatically be treated as that solution.

The remark on p. 183 states that invariance kernels commute with intersections of closed constraint sets in the setting of the theorem. Existential viability generally does not. A single trajectory must satisfy all constraints, whereas different trajectories can witness viability under different individual constraints.

For example (our finite-graph counterexample), let $K_1=\{s,a\}$ and $K_2=\{s,b\}$, with edges $s\to a$, $s\to b$, and self-loops at $a,b$, but no self-loop at $s$. Each constraint set separately admits an indefinite trajectory from $s$. Their intersection $\{s\}$ admits none. Intersecting the separate kernels therefore retains a spurious state. This is a significant qualification to distributed elimination by intersection and equilibrium by intersecting constraints: exact intersection is valid when alternatives have the same identity and a common witness, not when separate existential witnesses are silently conflated.

### 8. Other mathematical results and applications

**Replicator systems (§1.4, pp. 34–43).** The probability simplex is made viable by subtracting the population-weighted average growth rate from each specific growth rate. For constant rates, the explicit solution on p. 39 shows that initially present types with lower rates than the largest initially present rate decline to zero in relative frequency. This models differential selection across biochemistry, population genetics, evolutionary games, and ecology; algebraic normalization by subtraction is not itself negative selection. Asymptotic loss of relative frequency need not entail physical deletion at finite time. The example complements the existing purifying-selection entry rather than requiring a second entry for the same mechanism.

**Stochastic viability (§1.5, pp. 44–52).** Aubin adapts tangency to stochastic equations, involving drift, diffusion, and almost-sure satisfaction of constraints. This is not simply a probability threshold for tolerating failure. The stochastic model and its regularity assumptions determine what is admissible. This extends the viability framework, but does not introduce a distinct negative-selection mechanism.

**Set-valued maps (Chapter 2, pp. 53–75).** Semicontinuity, support functions, separation, and the convergence theorem support rigorous representation and limiting arguments. The separation theorem represents a closed convex hull through inequalities (Theorem 2.3.2, p. 64). Such a representation can implement exclusion, but using a polar cone or an inequality is not by itself a substantive selection process. Convexification also loses information about nonconvex alternatives.

**Further differential-inclusion results (Chapter 3).** Kurzhanski's representation theorem (§3.5.4, pp. 105–106) expresses constrained solution sets as a countable intersection of unconstrained solution sets under structural assumptions, illustrating constructive representation enabling exclusion. The stability theorem (§3.6, pp. 106–109) establishes viability of limits of closed viable domains under the stated assumptions. In §3.7 (pp. 109–117), equilibria and limit sets are linked to viability; a compact convex viable domain contains an equilibrium under the relevant hypotheses, but that does not show that all viable trajectories converge to it. The chaotic-behavior construction (§3.8, pp. 117–118) illustrates how viability can coexist with rich variation given strong controllability conditions. Existence, stationarity, and limit behavior alone are not elimination mechanisms.

**Permanence and fluctuation (§4.1.2, pp. 125–130).** The figures and theorem structure use viability kernels and boundary behavior to characterize persistence and recurrent visits to regions under specified dynamics. They are useful for studying the difference between survival, attraction, and fluctuation. The viability envelopes in §4.1.3 are minimal closed viable supersets of a given subset, providing a complementary problem of extension rather than simply shrinking a set. Neither permanence nor an envelope necessarily indicates negative selection in nature.

**Later extensions (outline, pp. 13–17; not a direct reading of the chapters).** Chapter 8 treats tracking, observation, and decentralization; Chapter 9 treats Lyapunov functions and monotonicity; Chapter 10 discusses projection of dynamics onto contingent cones, fuzzy viability, numerical schemes, and Newton's method. Chapter 11 allows time-dependent constraint tubes; Chapter 12 extends constraints and dynamics to history dependence; Chapter 13 extends viability to partial differential inclusions; Chapter 14 applies viability and playability to differential games. These are promising follow-up targets, especially time dependence, memory, and adversarial uncertainty. The outline is insufficient to establish their detailed assumptions or theorems. The concluding two pages of Chapter 14 (pp. 483–484), directly inspected, illustrate local cooperative minimization and noncooperative saddle-point selections among admissible decisions. They reinforce the distinction between feasibility filtering and optimization, but do not establish the chapter's full game-theoretic framework.

## Key quotations

Each fragment below was checked visually against the supplied page image a second time. Line-wrap hyphenation is not reproduced. Printed pages, not PDF offsets, are cited.

- **“viability theory does not require any knowledge of the future”** — Epigraph, p. xii (PDF page 11). Aubin's contrast with intertemporal optimization. Read in context, this is not a claim that viability can be determined without assumptions about dynamics or constraints.
- **“the controls are kept constant as long as viability of the system is not at stake”** — Epigraph, p. xiii (PDF page 12), definition of the inertia principle. The criterion for changing an existing control is a threat to viability, rather than an independently specified ideal outcome.
- **“the subset of K from which every solution leaves K in finite time.”** — §4.1.1, p. 123 (PDF page 145), prose following Proposition 4.1.4; $K$ denotes the constraint set. The kernel's complement is defined by unavoidable eventual failure, not mere current inadmissibility.
- **“Therefore, it is not the viability kernel.”** — §4.4.1, p. 148 (PDF page 170), after the bounded-acceleration counterexample. An elimination procedure can reach a fixed point without recovering the intended surviving set; proof of the rejection rule and proof of completeness are separate requirements.

## Synthesis

Aubin gives the project a dynamic, set-theoretic counterpart to the elimination of hypotheses. Rather than asking which alternative is best, the theory can ask which states have any permissible continuation, which trajectories cannot be sustained, and which controls can be excluded. Three distinctions are particularly valuable.

First, **exclusion can propagate through future dependencies**. An alternative is eliminated not only because it violates a criterion directly but also because every path from it leads to an eliminated alternative. The recursive discrete kernel algorithm is a greatest-fixed-point construction. Compare it with search-space pruning and GRASP's learned exclusions in the catalogue: the common idea is that one established impossibility licenses further exclusions. Unlike SAT, the problem here may concern indefinite survival rather than the existence of a satisfying terminal assignment. A finite cycle can be a successful outcome, even if no unique terminal solution exists.

Second, **negative criteria can define a permissive space for constructive decisions**. The regulation map filters available controls, while inertia, local optimization, game-theoretic procedures, or other choice mechanisms can select from the filtered set. Ashby's ultrastability describes a second-order response to failure; Aubin provides a formal framework in which threatening failures can sometimes be excluded before realization. The relation is a conceptual comparison, not evidence that Aubin derives his theory from Ashby. Similarly, the connection to Taleb's avoidance of ruin is strongest when exit is unacceptable and dynamically irreversible within the model. Viability does not itself imply antifragility or protection from unmodeled shocks.

Third, **the scope of a negative guarantee depends on its quantifiers**. Rejection based on the existence of a failing trajectory can eliminate states with other safe choices; rejection based on all trajectories failing is less conservative but may be too weak for uncontrolled uncertainty. Likewise, separate feasibility under constraints does not imply joint feasibility with a common continuation. This distinction extends the catalogue's existing attention to criteria, context, and representational adequacy into dynamical systems.

Aubin also illustrates an important relationship between local and global reasoning. Under suitable regularity, tangency provides a powerful local certificate of the existence of a globally viable path. But a naive shrinking procedure may destroy the regularity needed for this reasoning. Consequently, the existence of an efficient local exclusion test is a structural result to be proved, not a universal consequence of negative selection. Model construction, convexification when justified, and stronger neighborhood certificates are constructive means of enabling sound elimination.

### Historical antecedents and influences

The Epigraph explicitly invokes Monod's attribution to Democritus and Eldredge and Gould's punctuated equilibrium. The introductory mathematics traces the contingent cone to Bouligand and the ordinary-equation theorem to Nagumo (1942), which Aubin reports was rediscovered repeatedly. The Bibliographical Comments (pp. 485–486) mention independently developed differential inclusion work by Zaremba and Marchaud, the Polish school around Ważewski, and Filippov's related work. Aubin attributes the viability proof used in Chapter 3 to Haddad and the replicator exposition to Hofbauer and Sigmund. The kernel algorithm's earlier names, structure algorithm and zero dynamics algorithm, are explicitly discussed on p. 147; the fast algorithm is attributed to Frankowska and Quincampoix in Theorem 4.4.6. Saint-Pierre is credited in the bibliographical comments for finite-difference approximation and in Theorem 4.3.8 for a boundary result. These are documented mathematical connections; direct historical links to the project's philosophical and cybernetic sources remain to be investigated.

## Limitations and boundaries

- A mathematical constraint is not, by itself, a negative-selection mechanism. The algorithmic exclusion of states and the regulatory exclusion of controls qualify; ordinary constrained optimization and purely descriptive feasibility need not.
- A viability kernel is model-relative. Empty kernels can reveal incompatible constraints or inadequate modeled controls rather than prove that the actual system must fail. Unknown shocks, latent state variables, imperfect observations, and errors in the transition model undermine guarantees.
- Existential viability is not invariance, robustness under adversarial disturbances, or a guarantee of an implementable feedback with limited information. State and control changes may have delays, bounded rates, or costs; the state may need to include these quantities.
- Infinite-horizon viability is different from eventual return to admissibility, a high probability of success, resilience after failure, or the achievement of an attractive objective. A safe but stagnant evolution can survive while better alternatives remain unexplored.
- Soundness, completeness, convergence, and computational tractability are separate. The continuous-time counterexample in §4.4 demonstrates incompleteness of a naive rule; the convexity counterexample in §3.3 demonstrates a failure of an existence inference without sufficient regularity. Neither establishes that exclusion is intrinsically inefficient.
- Inertia is conditional, not a general injunction to avoid intervention. A viability threshold may require early and substantial action. The notion that interior states are robust merely because they are far from a state-constraint boundary is unreliable if the viable kernel is narrower than the constraint set.
- The introductory biological, economic, and sociological analogies are research motivations, not independent empirical confirmations. Theorems and illustrative simulations cannot establish a universal comparative advantage of negative selection. Later chapters were not read in full, so the present account must not be taken as an exhaustive assessment of the book.

## Contributions to the catalogue

These are proposed manual edits to the December 13, 2026 catalogue, in its existing section order. No changes have been applied. The existing definition and common pattern already accommodate the new mechanisms; no rewrite is needed. Existing entries for search-space pruning, ultrastability, avoidance of ruin, robust feasibility, and equilibrium by intersecting constraints should remain intact.

### Cybernetics and adaptive systems

**ADD after `Equilibrium by intersecting constraints.`**

This records the central mechanism: exclusion propagates backward from dead ends, revealing the largest self-sustaining region without specifying an ideal trajectory. The continuous-time counterexample is an important qualification.

```markdown
**Viability kernel algorithms.** Starting from a set of admissible states, repeatedly eliminate states with no possible successor in the surviving set, revealing the largest subset from which continued satisfaction of the constraints is possible. This is exact for finite transition systems and under appropriate discrete-time regularity assumptions; analogous continuous-time elimination based only on local tangency can stop prematurely. See Aubin, [*Viability Theory*](https://doi.org/10.1007/978-0-8176-4910-4) (1991; reprint 2009), §§4.1, 4.4–4.5 and 5.3.5.
```

**ADD after `Ultrastability (Ashby).`**

The regulation map excludes actions rather than states and can guide decisions before failure occurs. It is complementary to, rather than a restatement of, Ashby's failure-triggered replacement of controls.

```markdown
**Regulation by viability constraints.** At each state, exclude available controls whose induced directions are incompatible with remaining in a viability domain, leaving a set of admissible controls rather than prescribing a globally optimal action. With bounded rates of control change, the relevant viability domain may need to include both the state and the control, requiring intervention before the original state constraints are violated. See Aubin, [*Viability Theory*](https://doi.org/10.1007/978-0-8176-4910-4) (1991; reprint 2009), §§6.1–6.2 and Chapter 7 introduction.
```

### Related ideas and boundaries

**ADD after `Negative feedback and requisite variety (control theory):`**

Aubin's inertia principle is relevant to non-intervention, but minimal control change is secondary optimization, not independently an exclusion mechanism.

```markdown
**Inertia and minimal intervention (viability theory):** Aubin's inertia principle retains existing controls while they remain compatible with viability; heavy viable solutions minimize the instantaneous rate of control change among admissible possibilities. The negative-selection mechanism is the prior exclusion of nonviable alternatives, not minimization or inactivity itself; maintaining viability can require intervention well before a constraint is violated. See Aubin, [*Viability Theory*](https://doi.org/10.1007/978-0-8176-4910-4) (1991; reprint 2009), Epigraph, §6.2 and §7.6.2.
```

### Principles and limitations

**ADD after `Local rejection versus global destruction.`**

The new principle distinguishes instantaneous feasibility from sustained feasibility, and individual witnesses from shared witnesses. It qualifies the existing discussion of intersecting constraints without changing its valid static formulation.

```markdown
**Dynamic feasibility and common continuations.** A currently admissible state can have no viable future, and separate viable trajectories under individual constraints need not supply a single trajectory satisfying all constraints together. Distinguish the existence of at least one viable trajectory from invariance under every modeled trajectory, specifying the horizon and the choices or disturbances over which rejection is assessed. See Aubin, [*Viability Theory*](https://doi.org/10.1007/978-0-8176-4910-4) (1991; reprint 2009), §§3.3, 4.1–4.2 and 5.4.1, especially the remark on p. 183.
```

### Further reading

**ADD after the W. Ross Ashby, *Design for a Brain* entry.**

Aubin offers a substantial interdisciplinary mathematical framework, warranting inclusion among the small set of foundational works. The entry does not imply that all viability theory constitutes negative selection.

```markdown
- Jean-Pierre Aubin, [*Viability Theory*](https://doi.org/10.1007/978-0-8176-4910-4) (1991; reprint 2009). Mathematical foundations for constraint-based evolution, recursive exclusion of states without viable continuations, and regulation without a specified global optimum.
```

### Editorial summary

| Catalogue section | Add | Replace |
|---|---:|---:|
| Cybernetics and adaptive systems | 2 | 0 |
| Related ideas and boundaries | 1 | 0 |
| Principles and limitations | 1 | 0 |
| Further reading | 1 | 0 |
| **Total** | **5** | **0** |

No mergers or deletions proposed. Replicator selection, ordinary feedback, Lyapunov decrease, optimization of control rates, and generic convex constraints are deliberately excluded as separate catalogue mechanisms. Exit tubes, global contingent sets, fast kernel computation, and time-dependent constraints are best developed as refinements of the kernel entry or in research investigations, not as separate overlapping catalogue entries. The proposed additions are independently supported by the sections inspected; later-chapter research could warrant further proposals.

## Research directions

1. **Failure propagation and pruning efficiency.** Compare forward trajectory enumeration, backward recursive kernel elimination, and incremental predecessor updates on finite graphs. Vary branching factor, failure clustering, cycle structure, and horizon. Measure total computational effort, memory, and preservation of the exact viable set rather than elimination counts alone. Hypothesis: elimination has its strongest advantage when failure has many shared predecessors and a cheap certificate can exclude a large region.
2. **Recoverability versus immediate compliance.** Reproduce the bounded-acceleration example in §4.4.1. Compare instantaneous tangency screening, discrete predecessor pruning with decreasing time steps, and exclusion using stopping-distance certificates. Measure false retention and false exclusion relative to the analytical kernel, and distinguish discretization error from incompleteness of the rejection criterion.
3. **Feedback, inertia, and intervention timing.** Reproduce the price-control example of §6.2; compare unconstrained controls, reactive boundary correction, and minimum-change control subject to the state-control viability kernel. Measure survival, intervention magnitude and frequency, and performance under model error. Hypothesis: inertia works better when tied to a recoverability threshold than to immediate constraint violation; this is a proposed empirical/computational test, not a conclusion about real markets.
4. **Compatibility and uncertainty.** Generate systems with multiple veto constraints and compare intersecting individual kernels with computing the joint kernel. Then distinguish selectable nondeterminism from adversarial or stochastic transitions. Determine when independently certified exclusions can be combined without losing viable behavior or retaining spurious states. Study Chapters 5 and 14 in full before developing a formal game-theoretic extension.
5. **Constraint and representation revision.** Examine what an empty kernel should trigger: rejection of the current policy class, creation of alternative controls, improved state estimation, or revision of the constraints themselves. Compare to Ashby's higher-order rejection of search regimes and Mitchell's exhausted version spaces. Test whether adding a state variable or action can permit more selective rather than more conservative elimination.
6. **Extended theory and history.** Complete the direct reading of Chapters 5–14 and the Bibliographical Comments; prioritize Lyapunov epigraphs (§9), projected and fuzzy dynamics (§10), time-dependent tubes (Chapter 11), history-dependent viability (Chapter 12), and differential games (Chapter 14). Trace Nagumo, Bouligand, the structure/zero-dynamics algorithms, and Frankowska–Quincampoix through primary references. Examine Saint-Pierre's later numerical approximation work and subsequent interdisciplinary applications separately.

## References

**Primary reviewed source**

- Aubin, J.-P. (1991). [*Viability Theory*](https://doi.org/10.1007/978-0-8176-4910-4). Birkhäuser. Modern Birkhäuser Classics reprint, 2009. [Publisher's record](https://link.springer.com/book/10.1007/978-0-8176-4910-4).

**Historical and follow-up references (bibliographic links checked; not independently reviewed here)**

- Nagumo, M. (1942). [Über die Lage der Integralkurven gewöhnlicher Differentialgleichungen](https://doi.org/10.11429/ppmsj1919.24.0_551). *Proceedings of the Physico-Mathematical Society of Japan*, 3rd series, 24, 551–559.
- Aubin, J.-P., & Frankowska, H. (1985). [Heavy viable trajectories of controlled systems](https://www.numdam.org/item/AIHPC_1985__2_5_371_0/). *Annales de l'Institut Henri Poincaré C, Analyse non linéaire*, 2(5), 371–395.
- Aubin, J.-P. (1990). [A Survey of Viability Theory](https://doi.org/10.1137/0328044). An earlier overview of the mathematical framework.
- Saint-Pierre, P. (1994). [Approximation of the viability kernel](https://doi.org/10.1007/BF01204182). *Applied Mathematics and Optimization*, 29, 187–209.
- Aubin, J.-P., Bayen, A. M., & Saint-Pierre, P. (2011). [*Viability Theory: New Directions*](https://doi.org/10.1007/978-3-642-16684-6). Springer. A later development, distinct from the supplied reprint.

**Connections to existing catalogue sources (cross-disciplinary comparisons, not newly reviewed)**

- Ashby, W. R. (1960). [*Design for a Brain: The Origin of Adaptive Behaviour*](https://doi.org/10.1007/978-94-015-1320-3). Revised second edition. Chapters 7–8 and 17.
- Mitchell, T. M. (1977). [Version Spaces: A Candidate Elimination Approach to Rule Learning](https://ijcai.org/proceedings/1977/68). §§2–3.
- Marques-Silva, J. P., & Sakallah, K. A. (1999). [GRASP: A Search Algorithm for Propositional Satisfiability](https://doi.org/10.1109/12.769433).
- Taleb, N. N. (2012). [*Antifragile: Things That Gain from Disorder*](https://www.penguinrandomhouse.com/books/176227/antifragile-by-nassim-nicholas-taleb/). Book VI.

## Source coverage and verification

The supplied scan has no machine-readable text layer. Its mounted file was opened directly and found to contain 558 pages, not merely the 150 pages initially shown in the conversation preview. The review used page images and printed page numbers rather than OCR. The reading was sequential across the early chapters and Chapter 4, followed by selected sections. The following ledger distinguishes inspected substantive material from material known only through the author's outline. Mathematical statements and proof strategies were examined for relevance; this is not a line-by-line independent proof audit.

| Source section | Printed pages | Status / extraction notes |
|---|---|---|
| Title, copyright, Epigraph, acknowledgments, contents, figures list | Front matter | Inspected; edition, three principles, motivations, structure |
| Introduction and Outline | 1–9, 11–17 | Inspected; definitions, regulatory concepts, roadmap through all chapters |
| Ch. 1, ordinary/stochastic differential equations | 19–52 | Sequentially inspected; tangency, Nagumo, projection, replicators, stochastic viability |
| Ch. 2, set-valued maps | 53–75 | Sequentially inspected; structural assumptions, support functions, convergence |
| Ch. 3, differential inclusions | 77–118 | Sequentially inspected; viability theorem, nonconvex counterexample, solution maps, stability, equilibria |
| Ch. 4, kernels and exit tubes | 119–155 | Sequentially inspected; kernel, exit times, boundary properties, recursive algorithms and counterexample |
| Ch. 5, invariance | 157–198 | Selected pp. 177–184 inspected, including fast kernel proof and invariance kernels; remaining sections not directly reviewed |
| Ch. 6, regulation | 199–234 | Selected pp. 199–210 and 234 inspected; regulation map and economic example; pp. 211–233 not directly reviewed |
| Ch. 7, smooth/heavy solutions | 235–273 | Selected pp. 235–241 and 258–265 inspected; inertia, niches, heavy solutions; other pages not directly reviewed |
| Ch. 8, tracking | 275–314 | Author's outline only |
| Ch. 9, Lyapunov functions | 315–350 | Author's outline only |
| Ch. 10, miscellaneous issues | 351–375 | Author's outline only |
| Ch. 11, viability tubes | 377–399 | Author's outline only |
| Ch. 12, functional viability | 401–423 | Author's outline only |
| Ch. 13, partial differential inclusions | 425–450 | Author's outline only |
| Ch. 14, differential games | 451–484 | Author's outline and final pp. 483–484 inspected; remaining chapter not directly reviewed |
| Bibliographical Comments | 485–495 | Selected pp. 485–486 inspected; remaining comments not directly reviewed |
| Bibliography and index | 497 onward | Not systematically inspected; specific references above verified through public bibliographic records |

All four direct quotations were rechecked on the rendered source pages (PDF pages 11, 12, 145, 170). Mathematical examples introduced in this review are explicitly labeled. Public sources were used for bibliographic verification and follow-up references, not as a substitute for reading Aubin's text. No comprehensive claim is made for unread chapters. The five catalogue additions are provisional proposals grounded in the directly inspected material; the canonical catalogue remains unchanged.
