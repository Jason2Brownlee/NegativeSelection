# Marques-Silva and Sakallah (1999) — GRASP: A Search Algorithm for Propositional Satisfiability

## Source

João P. Marques-Silva and Karem A. Sakallah (1999). [GRASP: A Search Algorithm for Propositional Satisfiability](https://doi.org/10.1109/12.769433). *IEEE Transactions on Computers*, 48(5), 506–521, May 1999. [IEEE Xplore record](https://ieeexplore.ieee.org/document/769433). [Public copy](https://users.encs.concordia.ca/~chvatal/GRASP99.pdf).

## Overview

GRASP (Generic seaRch Algorithm for the Satisfiability Problem) combines Boolean constraint propagation, analysis of conflicts, learned clauses, and conflict-directed backtracking to find satisfying assignments or establish unsatisfiability. The paper is an early foundational account of what is now known as conflict-driven clause learning (CDCL). Its central contribution to negative selection is not simply that unsuccessful trials are abandoned, but that the reasons for their failure are converted into reusable, logically justified exclusions that can prevent entire families of future trials.

GRASP is a particularly useful case because the rejection criterion is exact, the universe of alternatives is finite, and the authors provide both mathematical justification and evidence of computational trade-offs. It shows that constructive changes to a representation can make selective elimination more effective without changing the underlying problem. It also shows that even correct knowledge of what to exclude has a cost: stronger or more numerous exclusion rules need not produce faster search.

## Relevant ideas

### 1. Backtracking and propagation: excluding regions before enumerating their members (§§1, 2.1–2.2, 2.4, pp. 506–509)

The problem is to find a Boolean assignment satisfying a formula in conjunctive normal form (CNF), or to prove no such assignment exists. Each clause is a disjunction of literals; the formula requires all clauses to be true. There are $2^n$ possible complete assignments for $n$ variables. A partial assignment describes a subcube of this space. A falsified clause rules out all completions of that partial assignment, while an unresolved clause is not yet grounds for rejection.

Boolean constraint propagation (BCP) repeatedly applies the unit-clause rule: if every literal of a clause except one has become false, the remaining literal must be true in any satisfying completion. This suppresses the alternative value without testing every completion. If a clause becomes false, the search retreats. The distinction between elective decisions and logically forced assignments is essential: the former explore, the latter eliminate alternatives that cannot satisfy the requirements under the current assumptions.

The authors contrast complete backtracking search with incomplete local search (e.g., GSAT), which can find satisfying assignments but cannot establish unsatisfiability simply by failing to find one. This is a precise instance of the project's distinction between failure to discover and justified exclusion. BCP and ordinary backtracking already qualify under the catalogue's search-space pruning entry; neither is introduced by GRASP.

### 2. Conflict diagnosis as learning a reusable prohibition (§§2.3, 3, 3.1, pp. 508–510; Appendix, Lemma 2, p. 518)

GRASP records antecedents of implied assignments in a directed implication graph. Edges identify the clauses responsible for implications, and a special vertex represents a falsified clause. Decision levels record when assignments were made. When a conflict occurs, the solver traverses the graph backward, distinguishing assignments at the current decision level from those at earlier levels (Eqs. 2–4). It derives a sufficient conjunction of assignments for the conflict rather than treating the complete current search state as the reason for failure.

In modern notation, let $F$ be the original formula and let $P$ be the set of assignments diagnosed as sufficient for contradiction. If $a$ denotes the literal expressing an assignment, then

$$
F \models \neg\bigwedge_{a\in P}a
= \bigvee_{a\in P}\neg a = C_P.
$$

The learned clause $C_P$ excludes every complete assignment containing $P$. The Appendix (Lemma 2) establishes that every such extension is incapable of satisfying the original problem. The proof treats both conflicts following an elective decision and conflicts following previously forced assertions. The latter are especially important: several local exclusions can combine to justify a more general exclusion.

The authors call the storage and reuse of conflict-induced clauses *conflict-based equivalence* (CBE). Related prohibitions in truth maintenance and constraint satisfaction are called *nogoods* (§3, footnote 4); the authors distinguish their clause-derivation mechanism from these earlier methods.

**Why this qualifies:** exclusion does substantive work by moving the frontier of detectable impossibility forward. Merely remembering that one fully specified trial failed is much weaker than proving a partial configuration cannot be completed successfully. For a consistent partial assignment fixing $r$ distinct variables, its forbidden subcube contains $2^{n-r}$ complete assignments. This is the size of that subcube, not necessarily the number of additional states actually avoided; overlap with prior exclusions and the traversal order determine marginal benefit. No minimum-size or unique conflict explanation is guaranteed.

### 3. Constructive learning without changing the valid solution set (§§2.1–2.3, 3, pp. 507–510; Appendix, pp. 517–520)

A critical distinction is between the semantic and operational effects of a learned constraint. Since $F\models C_P$,

$$
\operatorname{Mod}(F\land C_P)=\operatorname{Mod}(F).
$$

No valid model has been removed, and the invalid combinations were invalid all along. What changes is the solver's ability to detect and avoid them using inexpensive propagation rather than repeated search. This is knowledge compilation during search: a more informative representation of the same Boolean function is acquired in response to conflicts.

The authors contrast this adaptive strategy with using a complete formula containing every prime implicate. The Appendix's Theorem 3 states that, for satisfiable complete formulas, BCP prevents conflicts entirely; an unsatisfiable complete formula is represented by the empty clause. A prime implicate is an entailed clause that cannot be strengthened by another entailed clause (in the usual non-tautological clause setting, by deleting literals). The complete representation may require exponentially many clauses. Thus exhaustive anticipation of failure can be expensive even when failure can be characterized exactly.

The project's interpretation is that negative selection can be about reducing *work*, not changing the mathematical answer, and may require adding information. This is not ordinary objective minimization or a change of sign: the learned prohibition materially changes which partial candidates are visited and tested. The ideal of conflict-free search is a representational limiting case, not a practical recipe or a claim that all useful exclusions must be known in advance.

### 4. Failure-driven assertions: necessary positive commitments derived by exclusion (§§2.3, 3.1.1, pp. 508, 510)

Suppose a conflict-induced clause involves the current decision variable and all its other literals are false because of earlier assignments. Undoing the current level leaves a unit clause. Propagation immediately forces the opposite value: a failure-driven assertion (FDA), not another discretionary guess.

The running example in Fig. 1 and Eq. (5), p. 510, diagnoses the conflict using

$$
P=\{x_1=1,x_9=0,x_{10}=0,x_{11}=0\},
$$

and learns

$$
\neg x_1\lor x_9\lor x_{10}\lor x_{11}.
$$

With the three earlier assignments retained, $x_1=0$ is forced. The example makes the relationship between negative and positive selection particularly clear: a positive commitment can be a logical consequence of excluding its only alternative. It is conditional, not necessarily true in every satisfying assignment. In domains with more than two possible values, eliminating one value need not determine another.

### 5. Conflict-directed backtracking: revise the relevant prior commitment (§3.1.2, Figs. 2–5, Eqs. 6–7, pp. 510–513; Appendix, Lemma 3, Corollary 1, Theorem 2)

Chronological backtracking retreats to the most recent level where another choice remains, even if that choice has nothing to do with the conflict. Conflict-directed backtracking (CDB) uses the highest decision level among the assignments sufficient for a conflict, so it can jump across intervening choices that cannot repair it. In the original GRASP procedure, a conflict not involving the current decision variable can be diagnosed and passed back to the relevant earlier level; a new FDA or further backtrack can then follow. This is the paper's algorithm, not an assertion that every modern CDCL implementation computes its backjump in exactly this way.

In the running example, asserting $x_1=0$ at level 6 triggers a second conflict (Fig. 4). Its conflict-induced clause is

$$
x_9\lor x_{10}\lor x_{11}\lor\neg x_{12}\lor\neg x_{13},
$$

whose assignments were all made at levels 1–3. Consequently, levels 4–6 cannot repair the inconsistency while those earlier assignments remain. GRASP jumps directly to level 3, where further diagnosis produces an FDA. The implication graph (Fig. 4a) and decision tree (Fig. 4b) jointly illustrate the difference between causal dependency in the proof and chronological order in the search.

The Appendix establishes that such jumps cannot skip a partial assignment extendable to a solution. In the project framework, this is selective revision at the appropriate level of dependency, not just faster undoing. An irrelevant choice is not established to be intrinsically defective merely because it is erased during a backjump; it may be made again under a different context.

### 6. Unique implication points: compressing the explanation of failure (§3.2.2, Eqs. 8–9, pp. 513–514)

GRASP examines the implication graph for unique implication points (UIPs), graph dominators through which all paths from the current decision to the conflict pass. These permit a conflict to be explained through intermediate conditions rather than tracing every condition directly to the original decision. The authors describe finding UIPs with a linear-time traversal of the implication graph and constructing clauses for adjacent UIPs and for the last UIP and conflict.

In Fig. 1, $x_4=1$ is such an intermediate point. GRASP derives two shorter clauses:

$$
\neg x_4\lor x_{10}\lor x_{11},\qquad
\neg x_1\lor x_9\lor x_4.
$$

Their resolution on $x_4$ yields the earlier four-literal clause. The first identifies a condition for the conflict that does not depend on the original route to $x_4=1$; the second captures a relation that helps imply that intermediate condition. In particular, the first can exclude combinations that the original clause alone would not detect.

A precision qualification: the authors characterize the shorter clauses as stronger. Their conjunction entails the original conflict clause, but an individual new clause involving different variables need not logically entail it. Nor does literal count alone determine how often a clause will be useful. The important mechanism is structural factorization of a conflict explanation, yielding additional useful implications and potential reuse across different search paths. This is not an algorithm that guarantees a globally minimal conflict or an interventionally established physical cause.

### 7. Selection of exclusion rules: finite memory and the costs of negative knowledge (§3.2.1, pp. 512–513; §4.2.1, pp. 515–516; Fig. 6, p. 519)

The standard diagnosis engine adds conflict-induced clauses, with potentially exponential growth. To control this, GRASP uses a fixed clause-length parameter $k$:

- Learned clauses of length at most $k$ (green) are kept.
- Longer clauses (red) are retained while satisfied, unsatisfied, or unit; they are deleted when backtracking leaves them unresolved with more than one free literal. They can therefore support immediate assertions without becoming permanent records.

For fixed $k$, the authors establish a polynomial worst-case bound on clause-database growth in the number of variables under this scheme. As a combinatorial explanation, the number of distinct non-tautological clauses of length at most $k$ over $n$ variables is at most $\sum_{i=0}^{\min(k,n)}2^i\binom{n}{i}$, which is $O(n^k)$ for fixed $k$. This counts the permanently admissible distinct short clauses, not the entire temporary database or execution time. Forgetting an entailed clause can weaken later propagation and allow similar conflicts to recur; it does not admit new semantic models as long as the original formula is retained.

This is a second-order selection mechanism: exclusion rules themselves are selectively retained or discarded. Its criterion is a practical proxy for utility, not proof that long clauses are unimportant. The authors explicitly identify both the overhead of analyzing conflicts and the growing cost of maintaining clauses.

### 8. Configurable architecture and division of labor (§2.5, p. 509; §5, p. 516)

GRASP separates decision, deduction, diagnosis, and erasure. The experiments use a simple greedy decision heuristic choosing the assignment that immediately satisfies the largest number of clauses, in contrast to alternatives favoring simplification and additional propagation. The authors choose it partly to highlight conflict analysis. Decisions generate possibilities; propagation derives necessary implications; diagnosis explains failures; erasure undoes assignments.

This supports a hybrid architecture rather than a universal preference for rejection. The authors suggest using GRASP as a second-choice solver when simpler methods with lower overhead fail within a short time. They also propose adaptive control of database growth, stronger deduction through probing, and characterization of instances benefiting from conflict analysis. Their proposed improvements are research directions, not demonstrated outcomes of this article.

### 9. Correctness, completeness, and a limit of failure-driven search (Appendix, pp. 516–520)

The Appendix assumes the standard diagnosis engine in §3.1. Theorem 1 establishes that a reported complete assignment satisfies the formula. Lemma 1 shows that unit propagation derives necessary assignments conditional on the existing partial assignment. Lemma 2 justifies learned clauses; Lemma 3 and Corollary 1 justify the extent of backtracking. Theorem 2 then establishes completeness by showing that nonchronological jumps cannot skip a possible solution. Theorem 3 explains the conflict-free limiting representation discussed above.

These proofs separate three questions: whether an individual exclusion is sound, whether the overall search preserves access to a solution, and whether the search will be economical. The first two do not establish the third. The article refers readers to the first author's 1995 dissertation for more extensive proofs of the variations. It does not supply a separate detailed completeness proof for every space-bounded or UIP configuration in the article.

One minor textual issue in the Theorem 3 proof (p. 520): its printed relation between a nonprime clause and a prime implicate appears reversed relative to the ensuing example. In that example the shorter prime implicate entails the longer nonprime clause, not vice versa. The unsatisfiable case also immediately clarifies that the empty clause is the relevant prime implicate, despite wording that the constant-zero function has no prime implicates. These are presentation issues; the intended argument uses the stronger entailed clause to force a value before a conflict can occur.

### 10. Empirical evidence: performance is conditional (§4, Tables 1–5, Fig. 6, pp. 514–519)

The authors compare GRASP with POSIT, H2R, C-SAT, 2CL, TABLEAU/NTAB, SATO, TEGUS, DPL, and GSAT (DIMACS benchmarks only where all instances in a class are satisfiable for GSAT). Runs were conducted in 1995–1996, with a 10,000 CPU-second limit per instance and times normalized to a SUN SPARC 5/85. The principal GRASP configuration uses UIPs and a 20-literal permanent retention threshold. Results compare historical implementations, not contemporary solvers.

Selected exact values transcribed from Tables 1–5:

| Instance or class | GRASP | Comparator | Interpretation |
|---|---:|---:|---|
| AIM-100 (24 instances), Tables 1–2 | 1.8 s; 24 solved | POSIT 1,290 s; 24 solved | Large time advantage at equal completion count |
| AIM-200 (24), Tables 1–2 | 10.8 s; 24 solved | C-SAT 4.2 s; 24 solved | Counterexample to the claim that GRASP leads every listed winning class |
| JNH (50), Tables 1–2 | 21.3 s; 50 solved | POSIT 0.8 s; 50 solved | Overhead can dominate |
| dubois100, Table 3 | 26.22 s; 1,438 backtracks | POSIT >10,000 s | 639 nonchronological backtracks; largest jump 67 levels; 150 UIPs; database growth 1,033.54% |
| ii16b1, Table 3 | >10,000 s | POSIT 16.73 s | Conflict learning is not uniformly advantageous |
| BF1355 (149), Tables 4–5 | 125.7 s; 149 solved | POSIT 946,127 s; 64 solved; 2CL 3,555 s; 149 solved | Advantage in a structured engineering class; totals include incomplete runs |
| BF0432 (21), Tables 4–5 | 47.6 s; 21 solved | 2CL 46.7 s; 21 solved | Small counterexample to universal UCSC speed superiority |

Class times are reported totals, not per-instance averages; timeout totals must not be interpreted as times to solve. Table 2 reports that no evaluated algorithm solved any F or PAR32 instance within the limit. GSAT alone solved two of four G instances. In Table 5 GRASP and 2CL both solve all 325 UCSC instances (sum of class counts); GRASP's strongest advantage there is its speed on several larger classes, not a unique ability to solve them all. Tables 1 and 4 also qualify the authors' broad statements of superiority in §§4.1–4.2. Table 3's jumps represent potentially large avoided regions rather than directly measured counts of all avoided nodes.

The authors associate good performance on UCSC circuit benchmarks with sparse CNF formulas and effective propagation-based diagnosis. This is a plausible structural explanation, not a controlled demonstration that sparsity alone causes the advantage. The experiment varies clause retention while holding the decision heuristic fixed, but the comparison against other solvers does not isolate the independent causal contributions of UIPs, backjumping, and learning.

The most general evidence comes from §4.2.1 and Fig. 6. For the SSA and BF benchmarks, the authors vary the permanent length threshold over 0, 5, 10, 15, 20, 30, 40, 60, 80, and 100. The two plots have logarithmic vertical axes and show decreasing or flattening backtrack counts, while CPU time reaches a shallow minimum and can rise as larger clauses are admitted. The authors place a favorable bound near 30 for these suites. A bound of zero does not disable all conflict analysis or temporary clauses. The figure does not warrant a universal optimal threshold or precise values inferred from its curves.

The result provides direct evidence for distinguishing the effectiveness of rejection from its total computational cost. More exclusion information can be correct, improve propagation, and still make the algorithm slower.

### 11. Historical antecedents and independent formulations (§§1, 3, 3.2.2, pp. 506, 509–514; references, pp. 520–521)

The source explicitly situates GRASP in several traditions:

- Davis and Putnam (1960), and the backtracking SAT tradition: the inherited unit-clause and search framework. The historical Davis–Logemann–Loveland (1962) paper is a useful supplementary reference for the backtracking formulation, though not separately cited by GRASP.
- Stallman and Sussman (1977), de Kleer (1986), and McAllester (1980): dependency-directed backtracking and truth maintenance, particularly reasoning about inconsistent assumptions.
- Dechter (1990), Gaschnig (1979), Ginsberg (1993), and Schiex and Verfaillie (1993): backjumping, constraint learning, dynamic backtracking, and nogood recording. These precedents argue against attributing the general idea of learning exclusions solely to GRASP.
- Marques-Silva (1995) and Freeman (1995): immediate predecessors of the specific conflict-analysis procedures. GRASP states that its own derivation has foundations in the former and similarities with the latter and McAllester, while distinguishing its explicit calculations.
- Tarjan (1974): graph dominators, the structural idea underlying UIP identification.

The 1996 GRASP conference paper is an earlier report of the authors' work. Bayardo and Schrag (1997) is a complementary, independently relevant SAT look-back paper for subsequent review. These antecedents and extensions are identified from the source's references and separately located bibliographic records; they have not been reviewed in full here. No direct lineage from philosophical negative selection, Popper, or Taleb is claimed.

## Key quotations

These short extracts have been checked against the supplied article. Quotation marks delimit verbatim fragments; the accompanying interpretations are not the authors' terminology.

1. “learn from the mistake that led to the conflict” — §2.3, p. 508, paragraph introducing conflict diagnosis. Significance: failure is converted into knowledge of an entailed constraint, rather than merely prompting another trial.
2. “implications of conflicts and not decision assignments” — §3.1.1, p. 510, explanation of FDAs. Significance: exclusion can directly entail a positive commitment rather than leave choice entirely open.
3. “costs more than what it saves” — §4.2.1, p. 516, continuation of the discussion of Fig. 6. Significance: even logically correct and useful exclusions have a price that can exceed their search savings.

## Synthesis

### A hierarchy of increasingly useful negative information

GRASP suggests four distinguishable levels of learning from failure:

1. Reject the particular tested candidate or partial state.
2. Explain the failure using a sufficient condition that generalizes across candidates.
3. Retain the explanation as an independently reusable prohibition and use it to derive further exclusions or necessary choices.
4. Select among learned prohibitions according to their expected future contribution and maintenance cost.

The paper implements all four; the hierarchy is this review's synthesis, not a taxonomy proposed by the authors. Its key insight is that the quality of the explanation of failure, rather than the number of failed trials alone, can control the efficiency of subsequent search.

### The economic value of an exclusion

As a proposed abstraction, for a sound learned rule $C$, define

$$
V(C\mid R)=\mathbb E[W_{\mathrm{avoided}}(C\mid R)]
-C_{\mathrm{derive}}-C_{\mathrm{store}}-C_{\mathrm{evaluate}},
$$

where $R$ is the current collection of rules and the cost terms are expressed in comparable units over a specified future horizon. Overlap among rules makes marginal value context-dependent. A rule can have a large forbidden region but little value if the region is unlikely to be explored or already efficiently excluded. If the rule has already been derived, its derivation cost is sunk for the retention decision. For noisy nonlogical domains an additional term for expected harm from false rejection is necessary. This is a proposed research model, not an equation or experimentally validated law from GRASP.

### Connections to existing catalogue mechanisms

| Existing idea | Relationship and distinction |
|---|---|
| Search-space pruning | Pruning is the inherited operation; GRASP learns the criteria for future pruning from diagnosed failures. |
| Candidate elimination and version spaces | Both preserve consistency with constraints. GRASP's added clauses are consequences of existing constraints, not new observations; they increase operational deductive power without shrinking the true model set. |
| Counterexample-guided inductive synthesis | Both generalize a failed candidate into rejection of a class. CEGIS obtains counterexamples from a verifier; GRASP derives prohibitions from logical implication within the same SAT specification. |
| Delta debugging and program slicing | All exploit failure and dependencies. Delta debugging experimentally removes input while preserving a symptom; slicing locates potentially relevant statements; GRASP proves a sufficient forbidden conjunction from an implication graph. None should be equated with finding a unique physical cause. |
| Ashby's selective resampling and targeted correction | CDB directs revision toward earlier relevant commitments. Unlike independent-component resampling, GRASP need not assume independent subsystems, and its proof-relative dependencies are explicit. |
| Falsificationism and strong inference | Both can reject families of alternatives when incompatibility is established. In empirical science, auxiliary assumptions and measurement uncertainty weaken the logical guarantees available in SAT. |
| Non-compensatory rules | Learned constraints operate as contextual vetoes; satisfying many other clauses cannot compensate for violating one. The veto is entailed by a formal specification, not necessarily an externally chosen preference. |
| Local rejection versus global destruction | A failed combination does not condemn each assignment in it. Backtracking can erase choices for operational reasons without judging those choices intrinsically invalid. |
| Positive–negative representational duality | A conjunctive positive-looking description can act as a set of negative vetoes. GRASP adds logically redundant clauses to change propagation cost, not merely to switch between complements. |
| Search by cumulative exclusion | The article supplies an exact algorithmic model and an empirical trade-off for storing negative knowledge, including the possibility of selective forgetting. |

### A lesson for the common pattern

The current catalogue's definition already includes processes that suppress alternatives and retain information from failures, alongside construction. No definition change is necessary. GRASP makes explicit a distinction that is worth stating as a general principle: excluding possibilities from practical consideration may be achieved by discovering constraints already implicit in the problem, rather than adding new substantive requirements. The most productive unit of learning can be a contextual prohibition rather than a surviving candidate.

## Limitations and boundaries

- **Formal versus empirical failure.** GRASP works with a fixed, exact Boolean specification and a sound inference system. Empirical counterexamples may be noisy, context-dependent, or caused by omitted variables; transferring the strategy requires a separate theory of reliability and revalidation.
- **Specification fidelity.** A solver can preserve every model of an incorrectly encoded problem. Soundness relative to a CNF formula does not establish that the formula describes the intended world or objective.
- **Conflict causes are proof-relative.** A sufficient set of antecedent assignments need not be unique, necessary, inclusion-minimal, or minimum-cardinality. UIPs use structure in a particular implication graph, not experimental causal identification.
- **Context matters.** Failure of a conjunction does not justify individually rejecting its members. An FDA is a necessary conditional assignment, not proof that the whole partial state is extendable to a solution.
- **No general efficiency guarantee.** SAT remains NP-complete, learned clauses can grow exponentially without control, and polynomial database growth for fixed length does not imply polynomial runtime. Even conflict-free search using a complete prime-implicate representation can be expensive once construction and storage are accounted for.
- **Learning and forgetting differ.** A forgotten valid clause is not refuted. It is removed for operational reasons; soundness rests on the original constraints and correct deduction.
- **Positive search is indispensable.** GRASP still chooses candidate assignments and constructs satisfying configurations. The simple greedy decision rule is not itself a new negative selection method merely because one can describe the unused alternatives as rejected.
- **Evidence limits.** Benchmarks are historical and comparisons use differing solver implementations and scaled hardware. They do not isolate every mechanism or establish applicability to all SAT classes; several reported results contradict broad claims of superiority. The study has not been replicated here.
- **No automatic cross-domain generalization.** The paper is not evidence that removing regulations, beliefs, medical interventions, or organizational practices is generally preferable to adding them. Its cross-domain relevance lies in the organization of evidence, rejection, revision, and memory.

## Contributions to the catalogue

The supplied catalogue already covers ordinary pruning, candidate elimination, CEGIS, error targeting, and cumulative exclusion. The following changes retain those distinctions while introducing the specific mechanism and its general representational consequence. Existing entries and the canonical document remain untouched.

### Computer science

**ADD — after Search-space pruning.**

Conflict learning is sufficiently distinct from ordinary pruning to merit its own entry: it derives previously implicit rejection criteria, uses them to skip regions of the search space, and can force necessary choices. The title uses established modern terminology while naming the paper's original mechanism.

```markdown
**Conflict-driven clause learning and nogood recording.** Analyze the dependencies behind an inconsistent partial assignment to derive a constraint excluding every completion that contains the conflicting combination; reuse learned constraints to prevent similar failures, force necessary assignments, and backtrack directly to relevant earlier decisions. Such constraints are consequences of the original problem, so sound learning prunes search without removing valid solutions. See Marques-Silva and Sakallah (1999), [GRASP: A Search Algorithm for Propositional Satisfiability](https://doi.org/10.1109/12.769433), §§2.3, 3–3.2 and Appendix, and Dechter (1990), [Enhancement Schemes for Constraint Processing: Backjumping, Learning, and Cutset Decomposition](https://doi.org/10.1016/0004-3702(90)90046-3).
```

**REPLACE — Search by cumulative exclusion.**

Retain the existing distinction between recording failure and retaining success, and add the empirical memory trade-off. This incorporates second-order selection of rejection rules without a separate overlapping entry on clause deletion.

```markdown
**Search by cumulative exclusion.** Record reliable failed tests or generalized exclusion rules when they can prevent repeated work or exclude further candidates; uncertain failures may warrant only reduced confidence. Selectively retain or discard these records according to their expected usefulness and the costs of derivation, storage, retrieval, evaluation, and erroneous generalization: even correct exclusions can reduce search effort while increasing total runtime. See Taleb, [*Antifragile*](https://www.penguinrandomhouse.com/books/176227/antifragile-by-nassim-nicholas-taleb/) (2012), Chapter 13, pp. 192–193; Campbell (1960), [Blind Variation and Selective Retention](https://doi.org/10.1037/h0040373), §4 (reprint p. 108), for the contrasting economy of retaining successes; and Marques-Silva and Sakallah (1999), [GRASP: A Search Algorithm for Propositional Satisfiability](https://doi.org/10.1109/12.769433), §§3.2.1, 4.2.1 and Fig. 6.
```

### Principles and limitations

**ADD — after Positive–negative representational duality.**

This is a different issue from positive/negative complementary representations. It distinguishes narrowing the set of mathematically valid outcomes from narrowing the space that must actually be searched, and gives a precise counterexample to identifying negative selection with subtractive modification of the representation itself.

```markdown
**Semantic versus operational exclusion.** Making previously implicit constraints explicit can reduce the candidates that must be explored without changing the set of valid solutions, as when a satisfiability solver learns logically entailed clauses from conflicts. Constructing a richer representation may therefore enable more effective elimination, but its additional costs can outweigh the resulting search savings. See Marques-Silva and Sakallah (1999), [GRASP: A Search Algorithm for Propositional Satisfiability](https://doi.org/10.1109/12.769433), §§2.1–2.3, 3.2.1, 4.2.1 and Appendix, Lemma 2 and Theorem 3.
```

### Editorial summary

| Section | Additions | Replacements |
|---|---:|---:|
| Computer science | 1 | 1 |
| Principles and limitations | 1 | 0 |
| **Total** | **2** | **1** |

No other sections are changed. Failure-driven assertions, UIPs, nonchronological backtracking, and selective clause deletion are retained within the mechanism, its limitations, or the research review rather than made into multiple narrowly technical entries. Ordinary BCP and backtracking already fit Search-space pruning. CEGIS and candidate elimination are distinct enough to retain their existing entries. No change to the definition, common pattern, related ideas and boundaries, or foundational further reading is needed: the paper is a domain-specific foundation with broad lessons, not a general interdisciplinary theory. No mergers or deletions are proposed.

## Research directions

### Testable computational hypotheses

1. **Generalization of failure matters more than the count of failures.** Compare chronological backtracking, exact-state memoization, learned conflict clauses, and learned clauses with UIP analysis on identical generated SAT or constraint problems. Control the branching heuristic and propagation implementation. Measure solved count, runtime, propagation operations, number of decisions, and the marginal forbidden volume of retained rules for small instances where exact enumeration is possible.
2. **The value of exclusion memory is nonmonotonic.** Reproduce the Fig. 6 experiment using fixed length thresholds, unrestricted retention, and alternative retention policies. Separate learning cost, clause storage, propagation cost, and recurrence of conflicts. Test the hypothesis that the best memory policy depends on structure, redundancy, and the distribution of subsequent queries rather than on length alone.
3. **Dependency structure predicts the value of backjumping.** Manipulate the number of irrelevant decisions between causally relevant assignments and the degree of modularity in generated formulas. Compare actual avoided search work rather than treating jump depth as a direct measure of saved nodes. Test whether sparse dependency structure alone predicts gains after controlling for satisfiability and baseline difficulty.
4. **Compilation versus discovery.** Compare precomputing entailed clauses with learning them on demand and hybrid strategies for repeated queries against a shared formula. Measure the amortized total cost, including precomputation. Investigate when explicit negative knowledge is less costly than implicit inference.
5. **Noisy conflict generalization.** Extend the abstract model to tasks with stochastic tests and possible false exclusions. Compare irreversible rules, confidence-weighted vetoes, and revalidation or expiration of rules under changing conditions. A central question is when generalizing a failure increases expected harm more than it saves in work.
6. **Transfer to human problem-solving.** Experimentally compare recording failed solutions, recording the smallest justified failure conditions, and recording successful subsolutions. Assess recurrence of avoidable mistakes, transfer to new problems, time spent documenting rules, and erroneous exclusion of viable solutions. This is a proposed application, not a demonstrated result of the paper.

### Further literature priorities

Dechter's constraint learning, Schiex and Verfaillie's nogood recording (especially under changing constraints), truth-maintenance systems, and Bayardo and Schrag's relevance-bounded learning are particularly promising next reviews. The first author's dissertation is relevant for the full proof coverage of GRASP variants. Later CDCL work can clarify conflict minimization and clause deletion policies, but should be reviewed separately rather than retroactively attributed to this article.

## References

Primary source:

- Marques-Silva, J. P., and Sakallah, K. A. (1999). [GRASP: A Search Algorithm for Propositional Satisfiability](https://doi.org/10.1109/12.769433). *IEEE Transactions on Computers*, 48(5), 506–521.

Historical and follow-up references (bibliographic leads, not independent full-text reviews):

- Davis, M., and Putnam, H. (1960). [A Computing Procedure for Quantification Theory](https://doi.org/10.1145/321033.321034). *Journal of the ACM*, 7(3), 201–215. GRASP ref. [7].
- Davis, M., Logemann, G., and Loveland, D. W. (1962). [A Machine Program for Theorem-Proving](https://doi.org/10.1145/368273.368557). *Communications of the ACM*, 5(7), 394–397. Supplementary historical reference.
- Dechter, R. (1990). [Enhancement Schemes for Constraint Processing: Backjumping, Learning, and Cutset Decomposition](https://doi.org/10.1016/0004-3702(90)90046-3). *Artificial Intelligence*, 41(3), 273–312. GRASP ref. [8], dated 1989/90 there.
- Schiex, T., and Verfaillie, G. (1993). [Nogood Recording for Static and Dynamic Constraint Satisfaction Problems](https://doi.org/10.1109/TAI.1993.633935). *Proceedings of the International Conference on Tools with Artificial Intelligence*, 48–55. GRASP ref. [31]. A subsequent [journal version (1994)](https://doi.org/10.1142/S0218213094000108) is also available.
- Tarjan, R. E. (1974). [Finding Dominators in Directed Graphs](https://doi.org/10.1137/0203006). *SIAM Journal on Computing*, 3(1), 62–89. GRASP ref. [37].
- Marques-Silva, J. P., and Sakallah, K. A. (1996). [GRASP—A New Search Algorithm for Satisfiability](https://doi.org/10.1109/ICCAD.1996.569607). *Digest of IEEE International Conference on Computer-Aided Design*, 220–227. GRASP ref. [27].
- Bayardo, R. J., Jr., and Schrag, R. C. (1997). [Using CSP Look-Back Techniques to Solve Real-World SAT Instances](https://www.aiinternational.org/Library/AAAI/1997/aaai97-032.php). *Proceedings of the Fourteenth National Conference on Artificial Intelligence*. Supplementary reference.
- Marques-Silva, J. P. (1995). *Search Algorithms for Satisfiability Problems in Combinational Switching Circuits*. PhD dissertation, University of Michigan. GRASP ref. [26]. See the [linked GRASP article's bibliography](https://doi.org/10.1109/12.769433) for its source citation; a separate dissertation access link was not verified.

Project comparison references (from the current catalogue, not re-reviewed here):

- Mitchell, T. M. (1977). [Version Spaces: A Candidate Elimination Approach to Rule Learning](https://ijcai.org/proceedings/1977/68). §§2–3.2.
- Zeller, A., and Hildebrandt, R. (2002). [Simplifying and Isolating Failure-Inducing Input](https://doi.org/10.1109/32.988498). §§II–III, V, VIII.
- Ashby, W. R. (1960). [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3), second edition, especially §§11/5–10 and 17/11.
- Campbell, D. T. (1960). [Blind Variation and Selective Retention in Creative Thought as in Other Knowledge Processes](https://doi.org/10.1037/h0040373). §4.
- Taleb, N. N. (2012). [*Antifragile: Things That Gain from Disorder*](https://www.penguinrandomhouse.com/books/176227/antifragile-by-nassim-nicholas-taleb/). Chapter 13.
- Solar-Lezama, A. (2020). [Program synthesis course, lecture 10](https://people.csail.mit.edu/asolar/SynthesisCourse2020/Lecture10.htm). Counterexample-guided inductive synthesis.
- Esponda, F., Forrest, S., and Helman, P. (2004). [A Formal Framework for Positive and Negative Detection Schemes](https://doi.org/10.1109/TSMCB.2003.817026). §§IV–V.
