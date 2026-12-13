---
title: "Zeller and Hildebrandt (2002) — Simplifying and Isolating Failure-Inducing Input"
---

# Zeller and Hildebrandt (2002) — Simplifying and Isolating Failure-Inducing Input

## Source

Andreas Zeller and Ralf Hildebrandt (2002). Simplifying and Isolating Failure-Inducing Input. *IEEE Transactions on Software Engineering*, 28(2), 183–200, February. [DOI: 10.1109/32.988498](https://doi.org/10.1109/32.988498). [Author's institutional publication record and full text](https://www.st.cs.uni-saarland.de/publications/details/zeller-tse-2002/).

## Overview

Zeller and Hildebrandt turn the manual practice of simplifying bug reports into automated experimental search. Their minimizing algorithm (`ddmin`) deletes input circumstances while preserving an observed failure; their general algorithm (`dd`) narrows the difference between a passing and a failing execution using both removal and addition. They formalize minimality, analyze test complexity, and demonstrate the algorithms on a compiler, a web browser, and UNIX utilities.

The paper is a particularly strong operational example of the [Negative Selection research catalogue](index.md): selective exclusion does substantive work in revealing which circumstances are dispensable for reproducing a phenomenon. Its rejection criterion is deliberately unusual: the investigator rejects proposed removals that lose the target failure and accepts removals that preserve it. A bad outcome is useful evidence rather than a desirable real-world end state. The method needs an operational test of failure, not a model of the fault or an advance specification of the desired minimal input.

The most important broader results are the distinction between property-preserving simplification and contrastive isolation, the adaptive choice of removal granularity, the cost of certifying local minimality, and the trade-off between precision of the selection criterion and attainable reduction. This is an independent technical manifestation of discovery by elimination; the authors do not present it as a general philosophy of negative selection.

## Relevant ideas

### 1. Simplification as experimental generalization

**Source:** §I, pp. 1–2; Figures 1–3.

The Mozilla project faced a queue of bug reports whose long, incidental details impeded diagnosis. The authors identify a tension between sufficient specificity to reproduce a fault and sufficiently simple input to reveal a common problem behind several reports. A smaller reproducer can subsume reports differing only in circumstances that are irrelevant to the observed failure. The authors illustrate the contrast between simplifying all circumstances and finding the difference between a failed and successful flight, while explicitly rejecting actual repeated destructive tests as impractical. Simulated or software executions can make repeated interventions much cheaper.

**Interpretation:** This is a form of abstraction by controlled elimination. Instead of fitting a general model to observations, the investigator actively changes the observed case and retains a smaller witness to the phenomenon. Generalization remains conditional on the test and fixed context: one reduced reproducer does not establish that all removed details are irrelevant in every possible context. The approach complements the catalogue's scientific ablation and unit-and-cost-of-selection entries.

### 2. Represent circumstances as decomposable changes

**Source:** §II A–C, pp. 2–3, Definitions 1–6, Axiom 4, Corollary 7 and footnote 4.

The authors represent a failing run as the result of applying elementary changes to a passing run. Change is a mapping between configurations; composition need not have special algebraic properties, and subsets of elementary changes define test cases. The baseline can be empty input or a nontrivial working configuration. Change decomposition is problem-specific: HTML characters, tags, or lines; program options; and user events are examples. A canonical application order is required where order matters.

For clarity, use the following notation (adapted from the paper). Let $C$ be the finite set of changes from a known passing baseline to a known failing run, with test function

$$T:2^C\rightarrow\{\mathrm{PASS},\mathrm{FAIL},\mathrm{UNRESOLVED}\},\qquad T(\varnothing)=\mathrm{PASS},\quad T(C)=\mathrm{FAIL}.$$

A member of $C$ can represent adding, deleting or replacing a physical or logical circumstance. Removing such a member from the change set may therefore restore a component rather than remove it from the actual system. The abstraction is about exclusion of candidate differences, not necessarily a decline in the physical quantity of anything.

The third outcome matters. An invalid program, indeterminate experiment or different crash need not constitute evidence that the original failure has disappeared. Operationally it blocks a reduction unless the desired outcome is demonstrated. The paper's mathematical test function treats repeated evaluations of a configuration as consistent; real flaky tests require additional handling not supplied by these algorithms.

### 3. Minimality is a graded and representation-dependent guarantee

**Source:** §III A, p. 4, Definitions 8–10; §III C, p. 6, Proposition 11.

The paper distinguishes three notions:

- Global minimum: the smallest-cardinality failing subset of the original change set.
- Inclusion-minimal failing subset (the paper's local minimum): no proper subset still fails.
- $k$-minimal failing subset: removing any nonempty group of at most $k$ retained changes does not yield the target FAIL outcome. The algorithm targets $k=1$.

In adapted notation, a 1-minimal reproducer $S$ satisfies

$$T(S)=\mathrm{FAIL},\qquad \forall x\in S:\ T(S\setminus\{x\})\ne\mathrm{FAIL}.$$

The last condition includes UNRESOLVED; it is not a proof that every deletion produces PASS. If a deletion makes a test impossible to interpret, minimality is only operational, relative to the available tests. For arbitrary black-box predicates, determining a global or inclusion-minimal solution can require exponential exploration. Certifying 1-minimality ordinarily requires testing the individual removals, although cached tests can contribute to that certificate.

**Original counterexample:** Let $C=\{a,b,c,d\}$ and let FAIL occur exactly for $C$, $\{a,b\}$, and $\{d\}$. If the algorithm first tests the partition $\{a,b\}$ and $\{c,d\}$, it can retain $\{a,b\}$. This is inclusion-minimal but not smallest. Another example, where only $\{a,b,c\}$ and $\{a\}$ fail, shows that 1-minimality does not even guarantee inclusion-minimality: neither of the three single deletions fails, but deleting two elements does. These examples are constructed for this review, not reported in the paper.

Under an upward-monotone failure predicate (and determinate tests), 1-minimality implies inclusion-minimality: a failing proper subset would imply that some single-deletion superset also fails. It still does not imply smallest cardinality or uniqueness. A failed removal at one stage need not remain failed after subsequent removals; the final configuration must be checked.

**Project contribution:** This is a precise stopping rule for negative selection, independent of debugging. Minimality is always relative to the removal neighborhood, decomposition, test criterion and context. It should not be confused with optimality or causal completeness.

### 4. Adaptive granularity: coarse-to-fine elimination

**Source:** §III B–C, pp. 4–6, Figures 4–6, Propositions 11–13.

`ddmin` begins with a known failing set $S$, partitioned into roughly equal disjoint blocks. It tests blocks themselves (aggressive simplification) and their complements (conservative deletion). A failing block replaces $S$ and restarts coarse search; a failing complement replaces $S$ while largely preserving the previous granularity. If no tested candidate fails, the algorithm increases the number of blocks, allowing smaller deletions. It stops when it has exhausted the single-element deletion neighborhood without finding a reduction.

The invariant is that the current configuration reproduces the specified failure. Both kinds of test perform selective elimination, not merely scoring by size: a subset is accepted only after a positive demonstration that the target persists. Large removals give greater gains when successful; smaller removals have a better chance of preserving interacting failure conditions in many practical cases. Testing complements avoids the naive binary-search assumption that at least one half of the input must fail independently.

Figure 6 illustrates a failure requiring changes 1, 7 and 8, with incomplete combinations yielding UNRESOLVED. The search eliminates other changes and reuses earlier test results; 19 distinct tests suffice despite 27 numbered steps. The paper reports a quadratic worst-case upper bound of $N^2+3N$ tests (Proposition 12), where $N=|C|$, and logarithmic behavior with a single independently failure-inducing change and failures preserved in its containing subsets (Proposition 13; up to roughly $2\log_2 N$ tests). For non-powers of two, binary-search depth is rounded up. These count test evaluations, not necessarily elapsed time.

**Interpretation:** Granularity is a controllable parameter of negative selection. Search can choose between fast but disruptive elimination and slower, more discriminating removals. The benefit of larger or smaller changes is not universal without assumptions on interaction and monotonicity. Caching exact tests saves repeated evaluations only when configurations and their test outcomes are reproducible. Sound domain structure and better test ordering can improve efficiency without assuming that all excluded material is intrinsically undesirable.

### 5. Isolation by narrowing two experimentally verified bounds

**Source:** §V A–C, pp. 10, 12–13; Definitions 14–15, Figure 15, Propositions 16–18 and Corollary 19.

`ddmin` finds a small failure-inducing input relative to a fixed baseline. The general `dd` algorithm instead maintains nested passing and failing change sets $P\subset F$ with $T(P)=\mathrm{PASS}$ and $T(F)=\mathrm{FAIL}$. Its object is the remaining contrast $D=F\setminus P$, not the size of $F$ alone.

Partition $D$ into blocks $B$. Test configurations $P\cup B$ and $F\setminus B$. If the former or latter fails, it can replace the upper bound $F$; if it passes, it can replace the lower bound $P$. Indeterminate results do not justify either move; when all proposed updates fail to narrow the interval, use finer blocks. The invariant preserves an experimentally confirmed contrast throughout.

At termination the 1-minimal difference satisfies

$$\forall x\in D:\ T(P\cup\{x\})\ne\mathrm{PASS}\quad\land\quad T(F\setminus\{x\})\ne\mathrm{FAIL}.$$

If all intermediate tests are determinate, binary bracketing on nested subsets yields a one-change contrast in at most $\lceil\log_2 N\rceil$ midpoint evaluations when immediately updating the bound according to the first determinate midpoint. The paper states the logarithmic result in Proposition 18; Figure 15's ordered rules could test both halves before accepting a passing midpoint, so the precise test constant depends on implementation and caching. No global monotonicity of the predicate is required to locate an adjacent passing/failing pair. Its direction is observed in that pair, not asserted for all subsets. The quadratic worst-case bound is inherited when unresolved tests prevent such progress (Proposition 17).

The paper contrasts 26 tests to simplify one HTML line with seven tests to isolate a single-character difference (Figures 2–3). In this case adding the character `<` changes plain text to a tag, causing the failure in the retained context. Footnote 15 notes a complementary maximizing variant, `ddmax`, in which the failing bound remains fixed and only the passing case expands.

**Interpretation:** Constructive and subtractive variation are not competing philosophies here. Both remove uncertainty about the unresolved difference. This is not a version space of all hypotheses consistent with evidence: the algorithm commits to one nested interval without backtracking. It can discard other possible contrasts. Its output may be more useful than a globally smaller input for locating a defect, but a long shared context can impair human comprehension or make tests more expensive (§V A). The two objectives are genuinely distinct and should not be compared solely on size.

### 6. Empirical evidence: success, expense, and target fidelity

**Source:** §IV A–D, pp. 6–11, Figures 7–14 and Tables I–II; §VI A–B, pp. 14–15, Figures 16–17 and Table III.

| Case | Simplification (`ddmin`) | Isolation (`dd`) or relevant comparison | Lesson |
|---|---|---|---|
| GCC C input (§IV A, §VI A) | 755 characters to 77; two early tests and 731 additional tests, with 34 seconds reported for the latter | Two-character difference in 59 tests | Fast coarse reduction followed by costly fine certification; isolation reveals a useful contrast rather than an entire minimal program. |
| GCC optimization flags (§IV A) | 31 options; two separate seven-test searches find flags that prevent the crash | One flag rejected as a workaround because it can alter semantics | A criterion detecting only the crash is insufficient for evaluating an acceptable repair. |
| Mozilla user events (§IV B) | 95 user actions to three in 82 tests (21 minutes), after filtering 711 recorded events by event type | Not rerun as a separate `dd` experiment | Exclude irrelevant event categories first, then apply empirical reduction. |
| Mozilla HTML (§IV B, §V A) | 896 lines (39,094 characters) to one line in 57 tests; further character-level reduction to `<SELECT>` | Seven tests for a single-character difference in the line versus 26 character-level simplification tests | Hierarchical representation and contrasting contexts improve tractability. |
| CRTPLOT fuzz, $t_{16}$ (Tables II–III) | 1,000,000 characters to one in 24 tests, low or high precision | One-character difference in 22 high-precision tests | A readily isolated trigger permits very large reductions. |
| FLEX fuzz, $t_{16}$ (Tables II–III) | Low precision: 2,121 characters, 10,619 tests; high precision: 6,749 characters, 37,454 tests | One-character difference in 33 high-precision tests, with 7,811 characters of shared context | Isolation can be dramatically cheaper than full simplification; a different objective, not an equivalent compressed result. |
| NROFF fuzz, $t_1$ (Tables II–III) | Low precision: two characters in 55 tests; high precision: 60 characters in 3,547 tests | One-character difference in 24 high-precision tests | Stronger failure matching can expose an incorrect apparent simplification. |

The fuzz study used six utilities and 16 inputs of differing lengths and character sets on Solaris 2.6. Of 96 runs, 42 crashed (approximately 44%; the paper gives 43%). The authors observed two broad families: failures associated with long character sequences and failures associated with particular short malformed commands. Figure 13 shows how FLEX rapidly approaches its final size but requires more than 10,000 additional tests to remove one more character; Figure 14 illustrates a case with a much easier single-character reduction. Two UNITS failures were not reproducible in the minimization experiment (Table II footnote); Table III nevertheless gives isolation results for these columns, without explaining the discrepancy. Do not treat these as a clean paired comparison.

The abstract's 139 tests for Mozilla correspond to 82 user-action tests plus 57 line-level HTML tests; it does not separately count the later character-level reduction shown in Figure 2. The article's abstract and introduction compress the distinction between the one-line and character-minimal result; §IV B clarifies it. The case studies are demonstrations on particular programs and historical hardware, not estimates of average benefit over a representative population of problems.

### 7. The precision effect and undoing changes

**Source:** §IV D, pp. 10–11, Table II; §VIII, p. 16 (Undoing changes).

The authors initially accepted any crash as FAIL. This allowed simplification to produce a different crash from the original. They reran tests requiring an identical crash backtrace; a different backtrace returned UNRESOLVED, while absence of a crash returned PASS. NROFF, TROFF and FLEX then yielded larger reduced inputs in at least some cases; other utilities were unchanged. Greater precision improved fidelity but frequently increased test cost. Backtrace identity is itself only a proxy: distinct mechanisms may produce the same stack, and the same underlying fault can produce different stacks.

The authors argue that comparing more aspects of the execution generally preserves more input details. A useful qualification: when the exact target predicates are nested, their global feasible minima cannot decrease as the criterion becomes stricter, but the outputs of a heuristic local reducer need not obey that ordering on every run. The algorithm may travel down different reduction paths. More fidelity is not always better when the extra details are causally irrelevant to the question.

Their example of undoing changes is especially important. For a hypothetical HTML parser failing on an unmatched opening tag, the original input `<A></A><B>` fails because of the unmatched `<B>`. Deletion of the closing `</A>` can generate a new failure on `<A>`, which the reducer might report even though the original `<A>` was matched. A coarse predicate can therefore create the very phenomenon it purports to explain. Exhaustive checking of supersets would be expensive; the authors suggest finer tests and domain constraints as partial remedies, not guarantees.

Section VII explicitly contrasts `dd` with an earlier algorithm requiring monotonicity, whereas §VIII describes Delta Debugging as assuming monotone failure. These statements are best distinguished as formal versus explanatory: the local tested-result invariants and 1-minimality do not require monotonicity, but interpreting a reduced failure as the original mechanism and inferring outcomes from subsets/supersets may rely on it or on other fidelity assumptions. Monotonic inference (a passing superset implies passing subsets, and a failing subset implies failing supersets) should be enabled only where established.

**Project contribution:** Distinguish the reliability of a test from its semantic specificity. A perfectly repeatable but overly broad criterion can systematically select the wrong object. This differs from ordinary noise, confirmation bias and excessive strictness. It is a limitation of the operational definition of relevance itself.

### 8. Complementary exclusion by dependency analysis and experiment

**Source:** §VIII, pp. 15–16 (Domain-specific simplification methods, Optimization, Program analysis, Other failure-inducing circumstances); §IX, p. 16.

The authors propose grammar-aware input generation to rule out invalid candidates before execution, replacing expressions with smaller alternatives, incorporating change constraints, choosing informed partitions and prioritizing likely productive tests. These are proposed extensions, not demonstrated as part of the general algorithm. Their Mozilla line-to-character reduction already illustrates a simple hierarchical decomposition.

They also distinguish static and dynamic program slicing from intervention-based reduction. Slicing can exclude statements that cannot affect a specified value through modeled data or control dependencies. Remaining statements are potentially relevant rather than proven causes. The paper proposes combining this analytical exclusion with experimental changes to program state, then locating the statements responsible for the relevant values. Thread schedules, control predicates and executed statements are identified as further domains of application, not additional validated results of this paper.

**Interpretation:** Cheap, sound negative criteria can be used before expensive experimental discrimination. The approach links search-space pruning to scientific intervention. The causal claim is limited: a controlled contrast establishes dependence under the chosen conditions; it does not necessarily locate the implementation fault, exclude redundant causes, or explain the mechanism. Program slicing is a sufficiently distinct methodology to warrant its own concise catalogue entry.

### 9. Multiple causes, economy and integration into testing

**Source:** §IV B, p. 9, footnote 12; §VIII, p. 16; §IX, p. 16.

The original HTML contains several SELECT tags, but the algorithm returns one witness. Options for independent failing subsets are to pursue the first, the smallest, or each; the prototype pursues the first for economy. The authors recommend fixing one failure, rerunning the original regression test, and then reducing another if necessary. This is sequential error correction, not an exhaustive enumeration of causes. Their proposal to integrate automatic reduction into every reproducible failed test couples generative exploration (including fuzzing) with selective simplification and eventual repair. The detector, generator, reducer and repairer have different roles.

## Key quotations

Short excerpts from the supplied PDF, checked against its text and page locations. They are the authors' prose, not the epigraphs.

> “the minimized input may cause a different failure than the original test case.”

— §IV D, p. 10, first paragraph under The Precision Effect. The central warning against equating criterion satisfaction with preservation of the intended phenomenon.

> “analysis disproves causality, and testing proves it.”

— §VIII, pp. 16, Program analysis, final sentence crossing the two columns. The authors' distinction between dependency-based exclusion and intervention. The wording is stronger than warranted outside a controlled test context; a successful intervention establishes a conditional dependence rather than a complete causal explanation.

## Synthesis

### A general formal model of property-preserving elimination

The following abstraction is our synthesis, not a theorem or terminology asserted by the authors. Given an initial configuration $S_0$ satisfying a predicate $Q$ (for example, exhibiting a phenomenon or meeting a functional requirement), propose removals $R_t\subset S_t$ and accept only those for which $Q(S_t\setminus R_t)$ is adequately established. This defines a descending sequence of verified configurations. The terminal guarantee depends on the set of tested removals, not on the mere fact that the sequence shrinks.

This is a distinct form of negative selection from eliminating incorrect hypotheses: the selected objects are circumstances in an experimental case, while the rejected objects are removals that destroy the property. A single test can simultaneously support retaining one configuration and excluding many circumstances. The selection criterion specifies what must be preserved, not what the final structure must contain.

There are two different information products. Simplification yields a small *witness* that an outcome can occur with fewer circumstances. Isolation yields a *contrast* that changes the outcome with a common background held fixed. Witness compression and contrast localization can be complementary: first remove incidental context for intelligibility, then isolate a difference, or vice versa. The proper objective depends on whether the investigator needs communication, diagnosis, repair or a causal model.

### Relationships to existing catalogue mechanisms

| Existing idea | Connection and distinction |
|---|---|
| Ablation and loss-of-function experiments | `ddmin` systematizes repeated ablation with a retained target property; necessity in a reduced configuration differs from necessity in the original one. |
| Strong inference / eliminative induction | Controlled contrasting experiments exclude candidate explanations; delta debugging searches configurations rather than maintaining an explicit list of explanatory hypotheses. |
| Search-space pruning | Sound dependency and monotonicity rules avoid unnecessary testing; ordinary unsuccessful removal attempts cannot justify pruning arbitrary descendants without additional assumptions. |
| Candidate elimination and version spaces | Both narrow possibilities, but `dd` retains a single experimental bracket, not every consistent hypothesis; no backtracking means path dependence. |
| Selective resampling and cumulative adaptation (Ashby) | Both retain verified partial results to reduce search cost. Delta debugging exploits preserved failure or success rather than assuming independent component adaptation. |
| Design by subtraction / via negativa | The predicate could be a desired function rather than a bug. The methodology supplies a concrete test-and-retain protocol, but interacting constraints and poor proxies undermine general claims of safer or better subtraction. |
| Failure detection and targeted correction | A minimal reproducer can guide correction without locating the faulty code; contrastive evidence and analytical dependency exclusion are complementary. |
| Positive–negative representational duality | The same operation may add physical material while removing an elementary deletion from the set of changes. The two-sided algorithm also demonstrates complementary construction and exclusion as search operations. |

### When negative selection is comparatively advantageous

The work gives a useful set of enabling conditions: a known witness; an operational property test that is substantially easier than explicitly identifying a minimal structure; decomposable and controllable circumstances; cheap, safe, reproducible trials; and a search structure allowing informative partitioning. Unresolved outcomes, weak discrimination, expensive reset, strong interactions and a large minimal witness erode those advantages. The paper does not show that subtraction is generally superior to constructive search. In fact, the general algorithm's gains depend on exploiting both directions of change.

## Limitations and boundaries

- **Locality and path dependence.** The first accepted reduction can exclude alternative witnesses or contrasts. Multiple jointly removable items can evade a single-removal stopping condition. There is no claim of globally optimal or exhaustive causal discovery.
- **UNRESOLVED is epistemic, not negative evidence.** Invalid inputs and different failures are not proof of necessity. The GCC character-level reduction often encountered invalid syntax; retaining syntax needed to run a test differs from retaining the cause of the crash.
- **Conditional causal relevance.** A single change causing a transition in a particular retained background is not by itself a standalone sufficient cause. Redundant triggers, interacting circumstances, hidden state, and compensation can change the result. The algorithm does not prove absence of all other causes.
- **Representational limits.** The baseline, granularity, application order and allowed changes define what can be discovered. Pure deletion cannot find an equivalent smaller input requiring replacement or a missing circumstance outside the initial change set. Grammar-aware replacement is an extension proposed in §VIII, not a result validated here.
- **Criterion fidelity.** Failure matching is necessary to prevent causal drift but is not sufficient to identify a mechanism. The GCC workaround shows that removing a symptom can violate another requirement. The precision effect is an especially important boundary on via negativa.
- **Test cost and reproducibility.** The algorithms assume reliable repeated testing. Time bounds can conceal delayed failures, and stochastic behavior can violate caching assumptions. Test counts omit domain-specific setup, oracle construction, and human interpretation. Stopping early for budget reasons sacrifices the corresponding minimality certificate.
- **Formal presentation caveats.** The logarithmic bounds in Propositions 13 and 18 omit rounding for arbitrary $N$; the pseudocode initializes two blocks even for singleton input, where a direct base case is appropriate. The exact constants depend on test order and reuse. The asymptotic comparison and core invariants remain informative. The paper's monotonicity wording and UNITS table discrepancy are discussed above.
- **Scope of evidence.** The tests show practicality for the authors' prototype and selected examples, not comparative performance against all later reducers or all causal discovery methods. No independent experimental replication was performed for this review.

Fuzzing alone, generic size minimization, ordinary binary search, and selecting a workaround solely because it prevents a crash are not independent negative-selection entries. They qualify only where a discriminating exclusion operation does substantive work. No changes to the working definition or common pattern are necessary; both already accommodate property preservation, information discovery, and complementary positive selection.

## Contributions to the catalogue

The following proposals use the supplied `index.md` dated December 13, 2026. Section and insertion titles are exact. All Zeller and Hildebrandt section references refer to the supplied PDF's section numbering. No edits have been applied.

### Computer science

**REPLACE — Delta debugging.**

The existing entry captures simplification but omits the two-sided isolation algorithm and treats lack of reproduced failure as definitive. Preserve the original insight and add the distinct contrastive objective and unresolved-test qualification.

```markdown
**Delta debugging.** Systematically remove parts of a failure-inducing input while testing whether the same failure persists, producing a reduced reproducing case without first identifying its cause; individual removals may be ruled out without establishing a globally smallest case or resolving every test. The general algorithm also expands a passing configuration while shrinking a failing one, isolating a minimal failure-inducing difference within a shared context. See Zeller and Hildebrandt (2002), [Simplifying and Isolating Failure-Inducing Input](https://doi.org/10.1109/32.988498), §§ II–III and V.
```

**ADD — after Delta debugging.**

Program slicing is independent of experimental deletion: it uses modeled dependencies to exclude code that cannot influence the selected computation. It is discussed in §VIII and supported by the cited foundational work.

```markdown
**Program slicing.** Exclude statements that cannot affect a selected program value or computation according to data and control dependencies, either across possible executions (static slicing) or for a particular execution (dynamic slicing). The remaining statements are potentially relevant rather than established causes of a failure, making slicing complementary to experimental elimination. See Weiser (1982), [Programmers Use Slices When Debugging](https://doi.org/10.1145/358557.358577), and Zeller and Hildebrandt (2002), [Simplifying and Isolating Failure-Inducing Input](https://doi.org/10.1109/32.988498), § VIII.
```

### Principles and limitations

**ADD — after Discriminatory power and test cost.**

Adaptive granularity is a transferable search policy rather than a debugging-specific implementation detail. It concerns the size of the proposed exclusion, not the timing or intensity of selection against a population.

```markdown
**Adaptive granularity of elimination.** Test large removals for rapid reduction and progressively smaller removals when coarse tests cannot establish which components are dispensable, preserving the property of interest throughout. The advantage depends on interactions among components, the cost of testing, and the ability to partition the system into meaningful units. See Zeller and Hildebrandt (2002), [Simplifying and Isolating Failure-Inducing Input](https://doi.org/10.1109/32.988498), §§ III B–C and V B–C.
```

**ADD — after Survival is not success.**

The stopping guarantee is not the same as general survival: a precise local irreducibility certificate can be true while a better solution remains. This supports more rigorous statements about subtractive design, ablation and simplification.

```markdown
**Local minimality versus global optimality.** A configuration may be irreducible under every individually tested removal while admitting further reduction through simultaneous removals or a different sequence of changes. Minimality is relative to the permitted interventions, the test criterion, and the context; an unresolved test does not establish that a component is necessary. See Zeller and Hildebrandt (2002), [Simplifying and Isolating Failure-Inducing Input](https://doi.org/10.1109/32.988498), §§ II C, III A–C and V B–C.
```

**ADD — after Integrity of selection criteria.**

The precision effect is distinct from biased or unreliable rejection: even a deterministic criterion can preserve the wrong phenomenon. This warning has particular value for causal inference and scientific replication.

```markdown
**Criterion fidelity and the precision effect.** Selective removal may preserve the observable symptom while changing the underlying phenomenon or creating a different cause of the same outcome. More discriminating tests can protect against such substitutions at the cost of fewer admissible reductions and potentially more testing; even a minimal surviving configuration need not explain the original observation. See Zeller and Hildebrandt (2002), [Simplifying and Isolating Failure-Inducing Input](https://doi.org/10.1109/32.988498), § IV D and § VIII (Undoing changes).
```

### Editorial summary

| Section | ADD | REPLACE |
|---|---:|---:|
| Computer science | 1 | 1 |
| Principles and limitations | 3 | 0 |
| Total | 4 | 1 |

Retain one delta debugging entry rather than splitting `ddmin`, `dd`, `ddmax`, hierarchical reduction, fuzz reduction and option isolation into separate entries. These are related implementations or applications of a common experimental mechanism. Program slicing is distinct because it excludes by structural analysis rather than repeated property testing. No additional ablation, search pruning, causal diagnosis, test caching or via negativa entries are warranted: the existing entries already cover those mechanisms. No new category, boundary entry, foundational further-reading item, definition change, merger or deletion is proposed. The paper is valuable as a formal case study rather than as a new overarching framework.

## Research directions

1. **Granularity and interaction.** Generate synthetic Boolean test landscapes with sparse triggers, conjunctive causes, redundant causes, compensating changes and configurable UNRESOLVED regions. Compare greedy single removal, fixed block removal, `ddmin`, and hierarchical reducers with equal test budgets. Measure retained size, true causal agreement, evaluations and elapsed cost; compute exact global minima for small instances. Hypothesis: adaptive granularity improves performance most when sufficient structure permits large property-preserving removals, but interactions and invalid configurations erode the gain.
2. **Witness versus contrast.** Compare `ddmin` and `dd` on known causal models under matched test functions. Measure witness size separately from contrast size, common-context size and the diagnostic value of the returned contrast. Hypothesis: two-sided search has its largest advantage when full reproducing cases remain large and determinate outcomes are available. Do not score a tiny contrast as a tiny witness.
3. **Criterion precision and causal drift.** Define nested observable failure signatures and ground-truth failure mechanisms. Measure how often reduced cases change the original mechanism, how many removals are allowed, and the cost of testing. Distinguish local algorithm outputs from globally feasible minima. Test whether increasingly precise predicates improve causal fidelity or merely enforce incidental details.
4. **Uncertainty-aware reduction.** Study repeated trials, confidence bounds, and explicit costs of incorrect acceptance under flaky or probabilistic test outcomes. Use a three-valued oracle with an indeterminate interval rather than treating a single nonfailure as conclusive. Investigate whether statistical certification of minimality is tractable under a fixed experiment budget.
5. **Context, compensation and alternate witnesses.** Reapply removed changes, test selected combinations and vary the passing baseline. Compare first-witness economy against enumerating multiple witnesses or repairing and retesting. Investigate whether modest verification budgets can detect undoing changes without exhaustively enumerating supersets.
6. **Cross-disciplinary transfer.** Apply property-preserving elimination to safe simulations, model ablation, experimental protocols and design simplification, with validity constraints and an independently checked target function. Investigate the relative cost of constructing a faithful test, finding a satisfactory witness, and specifying a desirable end state. Do not presume that real-world interventions can be reset safely or that removing a component preserves its function.

Further literature priorities: the earlier 1999 delta debugging paper, program and data slicing, structure-aware test reduction, systematic stochastic test generation, and causal analysis of interacting changes. These are follow-up sources, not additional works fully reviewed here.

## References

Primary source:

- Zeller, A., & Hildebrandt, R. (2002). [Simplifying and Isolating Failure-Inducing Input](https://doi.org/10.1109/32.988498). *IEEE Transactions on Software Engineering*, 28(2), 183–200. [Author version](https://www.st.cs.uni-saarland.de/publications/files/zeller-tse-2002.pdf).

Selected antecedents identified in the paper (bibliographic context, not separately full-text reviewed):

- Kernighan, B. W., & Pike, R. (1999). [*The Practice of Programming*](https://en.wikipedia.org/wiki/The_Practice_of_Programming). Addison-Wesley. Cited in the §III epigraph for manual divide-and-discard debugging.
- Zeller, A. (1999). [Yesterday, My Program Worked. Today, It Does Not. Why?](https://doi.org/10.1007/3-540-48166-4_16). *ESEC/FSE*, 253–267. Source [3]; earlier code-change isolation algorithm.
- Miller, B. P., Fredrikson, L., & So, B. (1990). [An Empirical Study of the Reliability of UNIX Utilities](https://doi.org/10.1145/96267.96279). *Communications of the ACM*, 33(12), 32–44. Source [6]; antecedent of the fuzz experiments.
- Slutz, D. R. (1998). [Massive Stochastic Testing of SQL](https://www.microsoft.com/en-us/research/publication/massive-stochastic-testing-of-sql/). *VLDB*, 618–622. Source [8]; undoing generation steps to reduce failing generated SQL.
- Whalley, D. B. (1994). [Automatic Isolation of Compiler Errors](https://dblp.org/search?q=Automatic%20Isolation%20of%20Compiler%20Errors). *ACM Transactions on Programming Languages and Systems*, 16(5), 1648–1659. Source [9]; domain-specific isolation.
- Weiser, M. (1982). [Programmers Use Slices When Debugging](https://doi.org/10.1145/358557.358577). *Communications of the ACM*, 25(7), 446–452. Source [11].
- Tip, F. (1995). [A Survey of Program Slicing Techniques](https://www.franktip.org/pubs.html). *Journal of Programming Languages*, 3(3), 121–189. Source [12]; author bibliography links the survey.
- Agrawal, H., & Horgan, J. R. (1990). [Dynamic Program Slicing](https://dblp.org/search?q=Dynamic%20program%20slicing%20Agrawal%20Horgan). *ACM SIGPLAN Notices*, 25(6), 246–256. Source [13].

Additional related work located bibliographically for follow-up:

- [Debugging Program Failure Exhibited by Voluminous Data](https://doi.org/10.1002/%28SICI%291096-908X%28199803/04%2910%3A2%3C111%3A%3AAID-SMR167%3E3.0.CO%3B2-8) (1998), an earlier generate-and-test data-reduction study. Its existence suggests that the 2002 paper's novelty claim about previous automated simplification deserves historical checking, not automatic acceptance.

