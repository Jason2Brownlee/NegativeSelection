# Tversky (1972) — Elimination by Aspects: A Theory of Choice

## Source

Tversky, Amos. (1972). Elimination by aspects: A theory of choice. *Psychological Review*, 79(4), 281–299. [https://doi.org/10.1037/h0032955](https://doi.org/10.1037/h0032955).

## Overview

Tversky develops elimination by aspects (EBA), a probabilistic theory of individual choice intended to explain systematic dependencies among alternatives that models based on independence cannot accommodate. Alternatives are represented as collections of aspects. A randomly selected aspect eliminates every alternative lacking it, and the procedure repeats on the surviving set. The theory incorporates the importance of shared characteristics, the difficulty of comparing alternatives, and the inconsistency of choices over repeated presentations. Tversky also considers a dual procedure in which possessing an undesirable characteristic is grounds for exclusion.

EBA meets the project's inclusion criterion directly: exclusion is the operative transition in a sequential process, not a retrospective description of everything not chosen. It produces a choice without first calculating a complete overall utility for every alternative. However, the paper is principally descriptive, and its concluding normative analysis is expressly critical of unqualified elimination. Its value to the project lies as much in its counterexamples and boundary conditions as in the proposed mechanism.

The canonical `index.md` (December 13, 2026) already includes EBA, non-compensatory decision rules, search-space pruning, candidate elimination, discriminatory power, criterion integrity, and representational duality. This review therefore concentrates on refinements and distinct transferable principles, not relabeling the existing catalogue.

## Relevant ideas

### 1. Why independent evaluation can fail (pp. 463–467, equations 1–4)

Tversky starts with observed uncertainty and inconsistency in repeated choices. Simple scalability assumes that probabilities can be expressed as monotonic functions of fixed alternative-specific scales. It entails context-independent ordering of choice probabilities; Luce's stronger constant-ratio model also fixes the relative odds between alternatives. Independent random-utility models permit stochastic values but impose another restrictive form of independence.

Three examples expose distinct deficiencies:

- **Debreu's recordings:** a Debussy recording and two recordings of the same Beethoven symphony may be equally attractive in every pair, but the two Beethoven versions compete more directly with each other. A plausible three-way split approaches one-half for Debussy and one-quarter for each Beethoven recording, not one-third apiece.
- **Travel agencies:** with two equally attractive destinations and two equally attractive agencies, all pairwise probabilities can equal one-half and the four-way probabilities one-quarter, yet the probabilities in three-option menus need not be equal. Pairwise and full-menu probabilities need not determine intermediate-menu probabilities.
- **Savage's bonus:** a Paris trip plus a small bonus is certainly preferable to the same trip without it, but the bonus need not resolve uncertainty about Paris versus Rome. An extreme pairwise probability may reflect easy discrimination rather than a large difference in value. Including both Paris and Rome bonus variants also produces a contradiction for independent random-utility representations of the stated preferences.

These are conceptual examples supported by earlier work cited by Tversky, not experiments conducted in this section. For negative selection, the key inference is that the structure of the candidate space matters: a criterion may remove whole families of related alternatives, and its effects cannot generally be inferred from a scalar quality score or candidate count alone. The introductory critique itself illustrates exclusion of incompatible models by counterexample, but does not warrant another catalogue entry for falsification.

### 2. A formal mechanism of stochastic sequential elimination (pp. 467–470, equations 5–6; Figure 20.1)

Let $T$ be a finite universe of alternatives, $A\subseteq T$ the current nonempty choice set, $F_x$ the aspects associated with alternative $x$, and $w(a)>0$ an aspect's weight. In notation adapted from the source, define

$$
D(A)=\left(\bigcup_{x\in A}F_x\right)\setminus\left(\bigcap_{x\in A}F_x\right),
\qquad A_a=\{x\in A:a\in F_x\}.
$$

For each $a\in D(A)$, the process selects $a$ with probability

$$
q(a\mid A)=\frac{w(a)}{\sum_{b\in D(A)}w(b)},
$$

then replaces $A$ by $A_a$. With $P(x,A)=0$ when $x\notin A$, the source's equation 6 becomes

$$
P(x,A)=\sum_{a\in D(A)}q(a\mid A)P(x,A_a).
$$

A singleton is chosen with certainty; if no discriminating aspect remains, alternatives have identical aspect sets and the model assigns uniform probabilities. Aspects shared by all survivors make no progress and can be omitted from effective draws. Every effective step yields a nonempty strict subset, so there are at most $|T|-1$ effective eliminations before a singleton or a residual tie (a derived bound, not a reported complexity theorem). The number of no-op draws, if they are not skipped, and the cost of identifying and evaluating aspects are separate questions.

Figure 20.1 (p. 469) depicts three alternatives as overlapping sets. A unique aspect selects its owner directly, whereas a shared aspect eliminates the outsider and leaves a smaller comparison. The recurrence sums the disjoint paths that can lead to a given final choice. A car purchase illustrates filtering on transmission type and price limit. Unlike a lexicographic rule with a predetermined attribute order, the selection of aspects is probabilistic and depends on the surviving set.

This is a particularly clear instance of positive and negative selection operating at different levels: selecting a desirable criterion positively determines which candidates are rejected. The procedure does not imply that the criteria themselves are negatively worded or that the goal of choosing the best car is unnecessary. It also has no intrinsic learning mechanism or candidate generation stage: candidates and aspect weights are given, and elimination proceeds within a single episode.

### 3. Discriminatory relevance and grouping criteria by their effects (pp. 470–473, equations 7–9; Figures 20.1–20.2; Appendix, pp. 491–492)

The same aspect can be useful early and redundant later. Once all remaining candidates have it, choosing it cannot discriminate among them. This is distinct from its intrinsic desirability: a feature common to every option may be extremely valuable without changing choice probabilities within that menu.

Tversky shows that the individual meanings of aspects need not be identified to formulate EBA. Define the support of aspect $a$ as $B_a=\{x\in T:a\in F_x\}$. Group all aspects with the same support $B$ and assign the group weight $W(B)=\sum_{a:B_a=B}w(a)$. The relevant supports for a current set are those with $\varnothing\subsetneq A\cap B\subsetneq A$. Then

$$
P(x,A)=\frac{\sum_{B:\,\varnothing\subsetneq A\cap B\subsetneq A} W(B)P(x,A\cap B)}{\sum_{B:\,\varnothing\subsetneq A\cap B\subsetneq A}W(B)}.
$$

The appendix proves equivalence to the individual-aspect representation by partitioning aspects according to support and, conversely, constructing a synthetic aspect for each support with nonzero weight. Figure 20.2 visualizes these groups. The weights characterize advantages unique to specified subsets, not the total value of those subsets. Globally identical supports are safely interchangeable for the model; locally identical supports may still differ outside the current set.

**Project inference:** represent elimination criteria by the subsets they reject or retain. Equivalent effects may be consolidated for prediction, and criteria with no discriminatory effect can be omitted. This suggests a way to organize veto systems or test selection; it does not establish that executing every criterion is equally costly, that grouped criteria have the same reliability, or that the model itself can discover meaningful aspects. A physical common component is not necessarily a common evaluative aspect (see §8 below).

If aspects are disjoint after discarding universally shared aspects, EBA reduces to Luce's ratio model. With two alternatives, only their distinctive aspects contribute, recovering Restle's binary choice model (equation 7). Sequential elimination is thus a generalization of those specific representations rather than a claim that every choice must involve multiple effective stages.

### 4. Similarity, candidate composition, and formal predictions (pp. 473–477, equations 10–13; Figures 20.3–20.5)

The theory resolves the recordings example by assigning each Beethoven recording unique weight $a$, their shared aspects weight $b$, and Debussy unique weight $a+b$. Then each pair has equal choice probability but

$$
P(D,\{D,B_1,B_2\})=\frac{a+b}{3a+2b},\qquad
P(B_i,\{D,B_1,B_2\})=\frac{a+b/2}{3a+2b}.
$$

For $b>0$ the dissimilar option is more likely to be chosen than either similar option; as $a/b\to0$ the split approaches $(1/2,1/4,1/4)$. This is a derived consequence under the stated aspect assumptions, not a universal numerical rule. Figure 20.3 depicts the overlapping recordings. Figure 20.4 depicts the bonus-trip example: each bonus variant includes the original trip's aspects. The bonus decisively distinguishes otherwise identical trips, yet a different destination remains competitive. With trip weight $b$ and bonus weight $a$, the cross-destination probability is $(a+b)/(a+2b)$ rather than necessarily one.

The model entails regularity: for $x\in A\subseteq B$, $P(x,A)\ge P(x,B)$. Adding options cannot increase an incumbent's absolute probability of being selected, although it can improve its relative odds against another incumbent. The model also implies moderate (not necessarily strong) stochastic transitivity for binary choices and a multiplicative inequality for triples:

$$
P(x,\{x,y\})P(x,\{x,z\})\le P(x,\{x,y,z\})\le
\min\{P(x,\{x,y\}),P(x,\{x,z\})\}.
$$

Figure 20.5 (p. 477) shows the permissible region between the lower product surface and upper minimum surface. These are parameter-free tests of the choice model. The chapter explicitly labels the broader inequality $P(x,A\cup B)\ge P(x,A)P(x,B)$ a conjecture; its status is not established here. Derivations of several properties are referred to the companion paper *Choice by Elimination*, which was not supplied or read in full.

For $t$ alternatives there are up to $2^t-3$ free grouped weights after normalization, versus $(t-2)2^{t-1}+1$ independent choice probabilities over all nonempty menus. For $t=3$ both counts are five, but nonnegative weights impose substantial restrictions. Tversky reports that the feasible five-dimensional region occupies less than 0.5% of the unit hypercube (p. 477); this is a reported model property, not a recalculation here. Identifiability can fail in special cases, such as uniform choice across all menus. The exponential parameter count also warns against equating ease of executing a filter with ease of estimating a general stochastic choice model.

### 5. Empirical tests: support for the model, not proof of the mechanism (pp. 477–484, Tables 20.1–20.2, Figures 20.6–20.7, notes 4–5)

Tversky uses eight Jerusalem high-school students aged 16–18, each performing three tasks over twelve one-hour sessions (two practice and ten experimental). Stimuli were repeated pairs and triples of two-dimensional alternatives. For the focal triple in each task, two alternatives were deliberately similar, and the third was relatively dissimilar. No member dominated another on both dimensions. Each focal pair was presented twenty times, and each focal triple thirty times per subject. Figure 20.6 illustrates the stimuli.

| Task | Choice judgment | Comparisons in predicted similarity direction (of 16) | Estimates of shared weight $d$ equal to zero (of 8) |
|---|---|---:|---:|
| A | Dot numerosity (frame size and density) | 7 | 6 |
| B | College applicants (intelligence and motivation) | 13 | 1 |
| C | Gambles (winning probability and payoff) | 15 | 1 |

The comparison counts come from the reported results on p. 482 and the zero counts from Table 20.2, p. 483. Task A had an objective correctness criterion; the other tasks involved preference, with some actual monetary gambles played. The constant-ratio rule did not show the predicted systematic deviation in Task A, but the similarity effect appeared in Tasks B and C. Tversky reports sign comparisons at $p<.05$ in both preference tasks but cautions (note 5) that two comparisons per subject may be dependent. The pooled tests in Table 20.1 have mixed significance levels for applicant judgments (one $p<.05$, the other $p<.10$) and both $p<.01$ for gambles. Thus the evidence is suggestive rather than a large independent replication.

For the restricted EBA model, Tversky assumes the third option shares no distinctive aspects with either of the two similar ones. This sets two grouped weights to zero and leaves three free parameters after setting the dissimilar option's unique weight to one. Equation 17 and Figure 20.7 give the restricted model; the extra shared weight $d$ of the similar pair is zero under constant ratios. Likelihood-ratio tests with two nominal degrees of freedom rejected the model in only two of the twenty-four subject-by-task fits at the author's .10 threshold (Table 20.2 reports the rounded significance). The author does not claim universal validity from this result. With limited repetitions, small sample size, boundary estimates and an asymptotic test approximation, lack of rejection is not strong proof of fit or mechanism; pooling also cannot validate a theory of individual choice on its own.

Tversky hypothesizes that unitary stimuli evaluated as wholes may obey simpler constant-ratio rules, whereas composite stimuli invite attribute-level elimination. He distinguishes this hypothesis from the source of stochasticity (imperfect discrimination versus conflicting preferences). It is a hypothesis for further research, not a demonstrated universal division. Most importantly, the author explicitly notes that different cognitive strategies may yield the same fitted probabilities and proposes reaction times, eye movements and verbal protocols as additional evidence (p. 483).

For the project, the empirical evidence establishes plausibility of the model in certain tasks; it does not establish faster decisions, better outcomes, superior negative framing, or actual internal elimination traces.

### 6. Strategic manipulation of similarity and criteria (pp. 485–486, Strategic Implications)

Given two alternatives with fixed comparative probabilities against a disjoint benchmark, the model predicts that the favored option benefits from maximizing overlap with its rival (making comparison more decisive); the less favored option benefits from minimizing overlap (making choice less extreme). Tversky distinguishes the comparability of alternatives from their benchmark-evaluated values. This result is conditional on the formal setup, not a general rule that similar alternatives are better or worse.

In a multi-option menu, holding pairwise probabilities fixed, the relative odds of one option against a rival can be increased by including alternatives that overlap substantially with the rival but not the first option, subject to the stated dominance restriction. The similarity effect is a redistribution of relative probabilities, not necessarily an increase in absolute selection probability; regularity still applies. Product design and advertising are examples. These consequences reveal a vulnerability: actors can influence selection by altering the candidate menu, not merely the criteria or quality of a candidate.

This matters for any process in which alternatives share rejection pathways, especially if the procedure stops at one survivor or criterion choice depends on the current set. It does not imply that deterministic exhaustive constraint filtering is inherently sensitive to the presence of distractors.

### 7. The explicitly negative dual and compensation across levels (pp. 486–487, Psychological Interpretation; note 6, p. 490)

Tversky interprets an aspect sequence as a particular state of mind. Conditional on that sequence (and resolution of ties), choice is deterministic; across different sequences, probabilities capture variation in which state prevails. An extra valued aspect can improve an alternative's aggregate chance even though it cannot rescue that alternative after a disqualifying step. The result is non-compensation locally but compensation in the distribution of choices. It is inaccurate to characterize the full EBA model simply as a non-compensatory model.

The chapter then explicitly proposes a dual EBA model. Aspects may instead be disadvantages or regrets, in which case selecting an aspect eliminates every candidate possessing it. Insurance risks and premiums provide the example. Note 6 attributes to George Miller the observation that some people may be better at spotting disadvantages than advantages; this is an informal suggestion, not experimental evidence of a general negative-selection advantage.

A precise project-level formulation (not a fully developed model in the source): let $G_x$ be undesirable aspects of $x$, and for an effective veto $b$ update $A\leftarrow\{x\in A:b\notin G_x\}$. If $b$ occurs in no current candidate it is irrelevant; if it occurs in all, it would exhaust the set. To construct a single-choice stochastic dual equivalent to the positive formulation, restrict attention to vetoes occurring in some but not all survivors, and use complementary support weights and an explicit tie rule. If instead the objective is genuinely constrained feasibility, exhaustion may be informative and should not necessarily be prevented. Tversky sketches the dual but does not give separate experiments or prove equivalence for arbitrarily elicited positive and negative aspect weights.

The distinction bears directly on the project's razor. Lack of a desired feature and presence of an undesirable feature can induce identical exclusion sets, yet different elicitation costs, representations, or weights. Both are negative selection when they actually remove candidates from subsequent consideration. Neither is intrinsically superior.

### 8. Representation, interaction, and auxiliary assumptions (pp. 487–488)

A coat may be preferred to a jacket in isolation, but the jacket may be preferred when each is combined with matching slacks. Treating the slacks as exactly the same added aspects in both combinations would predict unchanged probabilities. Tversky explains that the matched outfit has emergent evaluative aspects not contained in either component individually. Common physical material is not necessarily common evaluative content.

Thus ignoring common aspects is valid only under a faithful aspect representation. In elimination-based design or screening, apparently redundant elements can interact with other components; effects of removing them cannot safely be inferred from component-level identity. Further, a failed prediction may refute an added representation assumption rather than the core stochastic mechanism. This connects to the catalogue's existing entries on falsificationism, criterion fidelity, targeted correction and local minimality, without introducing another mechanism.

### 9. Why elimination is attractive and why it can be irrational (pp. 488–489, Rational Choice and the Logic of Elimination by Aspects)

Tversky illustrates sequential screening with an advertisement for computer-programming schools. The presenter removes alternatives that lack a sequence of attractive features until only the advertised school remains. The process is easy to follow and defend. It is particularly appealing when numerous complex alternatives overwhelm intuitive computational abilities or when the decision-maker distrusts numerical estimates of values and probabilities. The argument is about reduced explicit computation and justification, not measured savings or a formal guarantee of optimality.

The example exposes a normative failure: a school lacking placement services may nevertheless offer superior education overall. A desirable attribute is not automatically a necessary condition. The sequence of selected aspects can be tailored to produce almost any available alternative that has a distinguishing pathway; advertising may make such a sequence salient, even if the decision-maker later recognizes the induced state of mind as unrepresentative. Tversky invokes Shepard's example of an encyclopedia purchaser who imagined benefits that never materialized.

The author concludes that EBA cannot generally be defended as a rational choice procedure, but may approximate more complicated compensatory models in some circumstances. He leaves the conditions for that approximation to future investigation. This directly challenges the assumption that eliminative simplicity is evidence of normative superiority.

## Key quotations

The following short excerpts are verified against the uploaded chapter. Page references are reprint pages; each quotation has a distinct role in the analysis.

| Quotation | Location | Significance |
|---|---|---|
| “a covert sequential elimination process” | p. 467, Theory, opening sentence | Defines the central mechanism as sequential exclusion. |
| “disadvantages, or regrets” | p. 487, Psychological Interpretation, opening paragraph | Makes the explicitly negative interpretation of aspects part of the source, rather than a retrospective project invention. |
| “with respect to choice probability” | p. 486, Psychological Interpretation, first paragraph | Distinguishes aggregate choice probabilities from the non-compensatory sequence in an individual choice. |
| “its failure to ensure that the alternatives retained are, in fact, superior” | p. 489, Rational Choice and the Logic of Elimination by Aspects, paragraph beginning “From a normative standpoint” | Identifies the decisive normative limitation: survival need not imply comparative superiority. |
| “a useful simplification procedure” | p. 489, final paragraph | Presents elimination as a potentially valuable approximation rather than an unconditional optimum. |

## Synthesis

### A. Elimination is an operator; choosing a criterion is a policy

An elimination process can be factored into a criterion-selection policy and an exclusion operator. In EBA, weights determine the probability of the next criterion; the chosen criterion determines a surviving subset. This separation clarifies the common pattern in the catalogue: the criterion can be chosen positively, negatively, deliberately or stochastically, while the substantive exclusion mechanism remains identifiable. Scientific testing, search pruning, choice screening and immune detection differ substantially in what determines their rejection policy, what is retained and how the outcome is validated.

The algebra also separates deterministic cumulative filtering from contingent choice. Fixed, exact vetoes applied to every candidate define an intersection independent of their order; if that intersection contains the intended answer, safe early pruning cannot remove it. EBA instead changes the available aspects as survivors change, skips nondiscriminating criteria and stops on a choice or tie. Different paths can yield different survivors. This is not a contradiction in set algebra: the effective constraints imposed differ across paths. Selection order and criteria availability can be more consequential than the number of candidates removed.

### B. A conditional guarantee for rational elimination (project derivation)

Let $V(x)$ be an independent objective, $S_k$ the survivors at step $k$, and $M=\operatorname{argmax}_{x\in S_0}V(x)$. If every exclusion step preserves at least one member of $M$, a terminal singleton is globally optimal within the initial set. This trivial but useful invariant expresses the condition that Tversky's heuristic does not guarantee. A sufficient implementation is to remove only provably infeasible or dominated candidates (relative to the actual objective and constraints), or those ruled out by valid bounds. If the goal is constrained utility, infeasible candidates are excluded before defining the feasible optimum.

When such guarantees are unavailable, compare procedures by expected regret $\max_{x\in S_0}V(x)-V(\hat x)$, evaluation cost, and the consequences of rejecting viable candidates. An elicited veto may be defensible as a hard safety constraint, but an attractive ordinary feature should not silently be promoted to that status. One can screen by reliable constraints, retain several survivors, and then use compensatory evaluation. This connects EBA with search-space pruning, avoidance of ruin, candidate elimination and deferred commitment without conflating their assumptions.

### C. Why negative selection can be economical, and when it is not

EBA supplies a plausible mechanism for reducing explicit computations, attention and pairwise comparisons. Grouped aspects and the omission of universally shared aspects further reduce representational detail. It does not prove that computing weights, finding a good aspect structure or validating criteria costs less than positive scoring. In fact, the unrestricted grouped representation grows exponentially with menu size.

A research hypothesis is that sequential screening is most advantageous where reliable rejection criteria are cheap, decision-relevant distinctions are sparse or structured, and the remaining candidates can be compared without large regret. This extends Tversky's unresolved normative question and connects to the catalogue's treatment of discrimination and cost, Ashby's cumulative adaptation, Mitchell's version spaces, and formal positive–negative representational duality. Unlike hypothesis falsification, ordinary consumer-choice vetoes need not correspond to truth-preserving logical constraints. Their validity must be justified independently.

### D. Evaluation must account for dependence and representation

Candidate diversity should be assessed by discriminatory profiles, not just raw counts. EBA shows how overlapping aspects create shared elimination pathways; treating every candidate as an independent draw can misrepresent the distribution of winners. Similarly, nominally common features can interact with other attributes. This motivates tests of overlap, correlation and criterion redundancy in other selection systems. Such transfer is a project conjecture: the psychological evidence does not establish analogous dynamics in biological evolution, engineering or scientific discovery.

## Limitations and boundaries

- **Normative status:** EBA is a descriptive model with possible heuristic uses. It is not a theorem of optimal decision-making, a universal prescription for subtraction, or evidence for Taleb's stronger claims about complex systems.
- **No inherent learning:** the single choice episode does not update weights through outcomes, generate new alternatives, improve survivors, or archive rejected candidates. Those are possible extensions, not features of the basic model.
- **Model identification:** predicted choice probabilities can fit more than one psychological process. The companion paper establishes further formal links to correlated random utility according to the supplied chapter (p. 477); the chapter does not establish that those processes are psychologically equivalent.
- **Scope of evidence:** the restricted experiment tests certain patterns of similarity and goodness of fit, not the dual model, criterion-order manipulations, decision speed, or objective quality of chosen outcomes. The data are small, repeated within participants, and selectively analyzed for one deliberately structured triple per task.
- **Nonempty sets:** positive EBA selects aspects present in available alternatives, so an effective transition cannot eliminate all of them. A veto-based method need not have this safeguard. Uniform residual ties and a finite universe are modeling conventions, not universal properties of negative selection.
- **Regularity:** the basic model imposes restrictions beyond rejecting independence. As external follow-up, Huber, Payne and Puto (1982) report that adding an asymmetrically dominated option can increase the probability of choosing its dominating option, violating EBA's regularity condition. This is based on the publisher's abstract, not a full-text review of their paper. Not all context effects are EBA effects.
- **Representation:** exact equivalence of selection rules does not imply equivalent evaluation costs, robustness or causal roles; apparent common aspects can mask interactions. Model flexibility and auxiliary assumptions can make substantive process identification difficult.
- **No blanket claim about negative framing:** note 6 is an attributed informal remark, not evidence of general psychological superiority. Negative-aspect selection and compensatory regret minimization are distinct mechanisms. A low score or a negative term in a utility calculation does not alone constitute selective elimination.

## Contributions to the catalogue

The following proposals preserve the existing disciplinary ordering, entries and references. Page locators refer to the 2004 reprint of Tversky's 1972 article; DOI links lead to the original publication. No canonical file has been modified.

### Psychology and decision-making

#### 1. REPLACE — **Elimination by aspects.**

The existing entry omits the stochastic weighting, the explicit negative dual and the context-dependent nature of the model. Both variants belong in the same entry because they share the sequential exclusion mechanism.

```markdown
**Elimination by aspects.** Amos Tversky modeled choice as successive probabilistic selection of weighted attributes and elimination of alternatives lacking those attributes, with shared attributes influencing the paths of elimination and attributes common to all remaining alternatives having no discriminatory effect. In the explicitly proposed negative variant, the selected aspects are disadvantages and alternatives possessing them are eliminated. See Tversky, [*Elimination by Aspects: A Theory of Choice*](https://doi.org/10.1037/h0032955) (1972; reprint pp. 467–473, 486–487) and [Choice by Elimination](https://www.sciencedirect.com/science/article/pii/0022249672900119) (1972).
```

#### 2. REPLACE — **Non-compensatory decision rules.**

Retain the distinction between a hard veto and compensatory scoring, and add the source's normative warning about using merely desirable properties as disqualifying criteria. This is distinct from the stochastic descriptive EBA model.

```markdown
**Non-compensatory decision rules.** Screen alternatives using non-negotiable requirements or veto thresholds; an attractive score on one dimension cannot compensate for disqualification on another. This reduces the number of alternatives requiring further evaluation, as when excluding properties, restaurants, or other options that fail essential requirements before choosing among the survivors, but treating merely desirable features as necessary can discard alternatives that are superior overall. See [decision rules](https://en.wikipedia.org/wiki/Decision_rule), the [conjunctive and disjunctive models of consumer choice](https://doi.org/10.1287/mksc.1030.0032), Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §17/7, and Tversky, [*Elimination by Aspects: A Theory of Choice*](https://doi.org/10.1037/h0032955) (1972; reprint pp. 488–489).
```

### Principles and limitations

#### 3. ADD — after **Discriminatory power and test cost.**

The existing entry concerns the power and cost of tests, whereas this principle concerns dependencies among alternatives and the representation of criteria by their elimination effects. This is a transferable structural distinction, with EBA identified as the demonstrated formal example rather than a universal law.

```markdown
**Context and overlap among alternatives.** Where candidates share features, a criterion may eliminate an entire group, and the composition of the candidate set can influence selection probabilities when criteria are chosen in response to the survivors. In elimination by aspects, criteria with identical effects can be grouped and aspects common to all remaining alternatives ignored, provided the representation captures relevant interactions. See Tversky, [*Elimination by Aspects: A Theory of Choice*](https://doi.org/10.1037/h0032955) (1972; reprint pp. 469–474, 485–488 and Appendix).
```

#### 4. ADD — after **Integrity of selection criteria.**

Criterion integrity currently addresses evidence suppression and biased hypothesis testing. Tversky provides a distinct problem: discretionary ordering and salience can steer a legitimate-looking sequence of eliminations toward a preferred outcome, even without suppressing or falsifying data. The distinction between fixed exhaustive filters and path-dependent choice is project synthesis.

```markdown
**Criterion order and selective salience.** Applying the same fixed candidate-level exclusion criteria exhaustively yields the same surviving set regardless of order, but adaptive criterion selection or early stopping that changes which criteria are applied can make the outcome path-dependent. Selectively emphasizing or ordering desirable features as vetoes can steer choice toward a preferred alternative, making it important to justify rejection criteria independently of the intended winner. See Tversky, [*Elimination by Aspects: A Theory of Choice*](https://doi.org/10.1037/h0032955) (1972; reprint pp. 467–468, 486 and 488–489).
```

### Editorial summary

| Existing section | Additions | Replacements |
|---|---:|---:|
| Psychology and decision-making | 0 | 2 |
| Principles and limitations | 2 | 0 |
| **Total** | **2** | **2** |

No other changes proposed. The definition and common pattern already admit stochastic exclusion, positive selection of criteria, and combined methods. The explicit dual is not a separate entry because it is a closely related representation of the same mechanism; the established non-compensatory rules entry is retained and clarified. Similarity effects, common-aspect cancellation and grouped supports belong together as a structural principle, not separate disciplinary mechanisms. The already existing positive–negative representational duality, survival-is-not-success, discriminatory power, and criterion-fidelity entries cover several related insights; adding citations there is optional but not necessary to preserve the new material. Strategic menu manipulation is a consequence of EBA, not a new elimination mechanism. General regret minimization and the claim that people preferentially identify bad features are not promoted to the catalogue. The foundational reading list remains unchanged because the disciplinary entry already references this focused theory; the broader review provides the extended synthesis.

## Research directions

1. **Approximation quality and cost.** Compare EBA, fixed-veto screening, lexicographic rules, additive utility and a two-stage screen-then-score method on controlled multiattribute choices. Vary criterion reliability, overlap, evaluation cost, severity of trade-offs and menu size. Record objective regret, probability of discarding the optimum, candidate evaluations, time and effort; predefine the objective separately from the screening criteria. Test whether a small fraction of high-confidence, inexpensive vetoes produces most of the attainable benefit.
2. **Positive–negative duality under real elicitation.** Randomize positive-requirement versus negative-veto framing with objectively complementary criteria, holding their order and availability constant initially. Then allow participants to generate or weight their own criteria. Measure cost of elicitation, missed criteria, rejection errors, regret and perceived confidence. This distinguishes logical equivalence from a possible psychological asymmetry. Test Miller's suggestion rather than assuming it is true.
3. **Selection order and robustness.** Simulate or experimentally vary the order and salience of aspects, keeping underlying candidates fixed. Compare exhaustive fixed filtering (order-invariant control), stochastic EBA and adaptive stopping; measure how often the same winner survives across orderings. Explore preregistered criteria and retaining a shortlist rather than declaring an early winner as safeguards against strategic steering.
4. **Correlated elimination pathways.** Generate menus with controlled aspect-support overlap and duplicates. Hold relevant benchmark valuations constant and vary the concentration of redundant alternatives. Test predicted relative-odds shifts and compare grouped-support approximations with exact small-menu EBA calculations. Extend cautiously to detector ensembles or correlated tests only after specifying a domain-appropriate criterion policy.
5. **Model identification and context effects.** Replicate the original tasks with larger samples, independent validation menus, sufficient repeats, process tracing, and competing cognitive models. Include asymmetrically dominated options to test regularity separately from similarity effects. Compare actual rejection traces with predicted transitions and distinguish group-level fit from individual-level mechanisms.
6. **Representation and interactions.** Introduce cases where a physically shared feature has different functional effects in different candidates. Test when treating it as a common aspect preserves predictions and when it masks complementarity. Examine whether low-cost interaction-aware screening is possible without full combinatorial modeling.

A useful theoretical extension is a taxonomy of guarantees for elimination: logically safe exclusion, probabilistically controlled exclusion, heuristic screening and strategically induced exclusion. These differ in criterion validity, reversibility, and error cost. The question of when cheap approximate filters are sufficient should be pursued jointly with the catalogue's existing work on test cost, deferred commitment and survival versus success.

## References

Primary source and its companion:

- Tversky, A. (1972). Elimination by aspects: A theory of choice. *Psychological Review*, 79(4), 281–299. [DOI](https://doi.org/10.1037/h0032955). Read in the supplied reprint.
- Tversky, A. (2004). Elimination by aspects: A theory of choice. In E. Shafir (Ed.), *Preference, Belief, and Similarity: Selected Writings* (Chapter 20, pp. 463–492). MIT Press. [Publisher](https://mitpress.mit.edu/9780262201445/preference-belief-and-similarity/). Copyright year 2004; publisher release in 2003.
- Tversky, A. (1972). Choice by elimination. *Journal of Mathematical Psychology*, 9(4), 341–367. [DOI](https://doi.org/10.1016/0022-2496(72)90011-9). Companion work cited as in press in the supplied chapter; publication details verified, full text not reviewed.

Antecedents identified in the source (bibliographic details from its references; external works not independently reviewed in full):

- Luce, R. D. (1959). *Individual Choice Behavior: A Theoretical Analysis*. Wiley. [Library catalogue search](https://search.worldcat.org/search?q=ti%3AIndividual+choice+behavior+au%3ALuce). Baseline choice axiom and constant ratios.
- Restle, F. (1961). *Psychology of Judgment and Choice*. Wiley. [Library catalogue search](https://search.worldcat.org/search?q=ti%3APsychology+of+judgment+and+choice+au%3ARestle). Direct antecedent of the aspect representation (note 2) and binary EBA.
- Debreu, G. (1960). Review of R. D. Luce, *Individual Choice Behavior: A Theoretical Analysis*. *American Economic Review*, 50, 186–188. [Bibliographic search](https://www.jstor.org/action/doBasicSearch?Query=Debreu+Luce+Individual+Choice+Behavior). Similar alternatives as a challenge to independence.
- Lancaster, K. J. (1966). A new approach to consumer theory. *Journal of Political Economy*, 74, 132–157. [DOI](https://doi.org/10.1086/259131). Related nonprobabilistic representation of goods by characteristics, explicitly acknowledged in note 2.
- Becker, G. M., DeGroot, M. H., & Marschak, J. (1963). Probabilities of choices among very similar objects. *Behavioral Science*, 8, 306–311. [Bibliographic search](https://search.crossref.org/?q=Probabilities+of+choices+among+very+similar+objects). Empirical antecedent of the similarity hypothesis.
- Tversky, A., & Russo, J. E. (1969). Similarity and substitutability in binary choices. *Journal of Mathematical Psychology*, 6, 1–12. [Bibliographic search](https://search.crossref.org/?q=Similarity+and+substitutability+in+binary+choices). Comparability and failures of independence.
- Shepard, R. N. (1964). On the subjectively optimum selection among multiattribute alternatives. In M. W. Shelly & G. L. Bryan (Eds.), *Human Judgments and Optimality*. Wiley. [Library catalogue search](https://search.worldcat.org/search?q=ti%3AHuman+judgments+and+optimality). Cognitive computation and choice; quoted examples discussed by Tversky.

External follow-up (publisher abstract or bibliographic record consulted, not full-text review):

- Huber, J., Payne, J. W., & Puto, C. (1982). Adding asymmetrically dominated alternatives: Violations of regularity and the similarity hypothesis. *Journal of Consumer Research*, 9(1), 90–98. [DOI](https://doi.org/10.1086/208899). A later counterexample to regularity.

Cross-disciplinary connections (already present in the project catalogue, not newly reviewed here):

- Ashby, W. R. (1960). *Design for a Brain: The Origin of Adaptive Behaviour* (2nd ed.). [DOI](https://doi.org/10.1007/978-94-015-1320-3).
- Mitchell, T. M. (1977). Version spaces: A candidate elimination approach to rule learning. [IJCAI proceedings](https://ijcai.org/proceedings/1977/68).
- Esponda, F., Forrest, S., & Helman, P. (2004). A formal framework for positive and negative detection schemes. [DOI](https://doi.org/10.1109/TSMCB.2003.817026).
- Klayman, J., & Ha, Y.-W. (1987). Confirmation, disconfirmation, and information in hypothesis testing. [DOI](https://doi.org/10.1037/0033-295X.94.2.211).

