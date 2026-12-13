# Gigerenzer and Goldstein (1996) — Reasoning the Fast and Frugal Way: Models of Bounded Rationality

## Source

Gigerenzer, G., & Goldstein, D. G. (1996). Reasoning the fast and frugal way: Models of bounded rationality. *Psychological Review, 103*(4), 650–669. [DOI: 10.1037/0033-295X.103.4.650](https://doi.org/10.1037/0033-295X.103.4.650). [PubMed record](https://pubmed.ncbi.nlm.nih.gov/8888650/); [public copy, Max Planck repository](https://pure.mpg.de/rest/items/item_2543502_7/component/file_2561658/content).


## Overview

The authors develop explicit cognitive algorithms for inductive inference under limited time, knowledge, and computational capacity. Drawing on Herbert Simon's bounded rationality and Egon Brunswik's ecological psychology, they challenge the assumption that successful reasoning requires exhaustive search and integration of available evidence. Their main algorithm, Take The Best (TTB), stops at the first discriminating cue and uses that cue alone. Two variants relax requirements on knowledge of cue ordering. A simulation on actual German city populations finds that TTB matches the strongest tested integration methods in average accuracy while retrieving substantially fewer cue values.

For negative selection, the strongest contribution is not the generic proposition that simplicity is beneficial. It is a concrete mechanism for **conditional exclusion of information from a decision**, supported by explicit rules, performance comparisons, and identifiable environmental conditions. The paper also exposes a critical boundary: ignorance can be informative without any selective removal having occurred. The project definition requires selective exclusion to do substantive work, not merely to describe the complement of what is chosen.

## Relevant ideas

### 1. Bounded rationality is a relation between an algorithm and its environment (pp. 650–652)

The introduction contrasts classical rationality, the heuristics-and-biases program, and a third approach that takes both cognitive limitations and environmental structure seriously. The authors argue that the first two approaches share a normative commitment to probability and statistical models, even when they disagree about human competence. They propose assessing the success of implementable psychological processes instead.

Simon (1945, 1956, 1990) is the main antecedent: a satisfactory choice can be made without ranking all options, and the environment can make simple decision procedures effective. Brunswik (1955) supplies the ecological perspective on uncertain cues; Reichenbach's frequentist approach supplies the reference-class conception of probabilities (p. 652). The authors' probabilistic mental models (PMM) framework combines these strands.

**Project interpretation:** A rejection or stopping criterion cannot be evaluated solely by its formal simplicity. Its value depends on the alternatives or information available, the cost of processing them, and the relationship between cues and outcomes. This is compatible with the catalog's treatment of environmental filtering, test cost, and criterion fidelity. It does not establish a general superiority of subtraction.

### 2. What is selected: the evidence, not the candidate population (pp. 651–654, Figs. 1–3)

The task is a binary comparison on an unknown quantitative target, such as deciding which of two cities is more populous. The authors distinguish inference from memory from inference from givens. Unlike an experiment in which all evidence is laid out for the subject, memory-based inference may involve both unknown objects and missing attributes for known objects. PMM theory models these two types of incomplete knowledge separately.

For binary cues, TTB operates as follows:

1. If recognition predicts the target and exactly one object is recognized, select it. If neither is recognized, guess; if both are recognized, continue.
2. Retrieve the two values of the highest-ranked remaining cue, ordered by subjective validity.
3. A cue discriminates if exactly one object has a positive value; the other may be negative or unknown in the 1996 version.
4. If it does not discriminate, pass over it and try the next cue. If it discriminates, stop the search.
5. Select the object with the positive cue value; guess if no cue discriminates.

The algorithm's negative-selection aspect is procedural: nondiscriminating cues are bypassed, and all subsequent cues are excluded from evaluation and compensation once a decisive cue is found. The decisive cue positively selects an object, so describing the losing object as eliminated adds little explanatory value. What is genuinely distinctive is the selective suppression of further information processing.

This is not a permanent deletion from memory, nor a claim that skipped cues are globally useless. A cue that was omitted for one pair can determine another inference. The shaded and dotted regions in Fig. 1 show different amounts of knowledge retrieved for different comparisons. The decision rule therefore selects information at the level of the individual inference rather than at the level of the entire model.

The authors distinguish their stopping rule from Simon's search among objects: TTB stops at a discriminating **cue**, while Simon's illustrative satisficing rule stops at an **alternative** satisfying an aspiration level (p. 654). A satisficing procedure qualifies as negative selection only insofar as its rejection or selective withholding mechanism contributes to its operation.

### 3. Noncompensation and vicarious functioning (pp. 654, 662–665)

The authors emphasize one-reason decision making: multiple other attributes cannot compensate for the cue that determines the inference. This breaks with an Archimedean assumption that sufficiently large gains on other dimensions can overturn a preference. Ethical prohibitions provide an illustration of genuine vetoes, but TTB's decisive cue is not necessarily a veto or a necessary feasibility condition.

Brunswik's vicarious functioning describes the use of alternative pathways to infer properties of the world. The authors reinterpret his lens model: substitute another cue if the current cue is unavailable or nondiscriminating, rather than sum evidence from all pathways. On p. 665, they explicitly describe the first discriminating cue as inhibiting other rays in the metaphorical lens.

**Project interpretation:** This is conditional functional suppression. A repertoire can remain rich while its activated subset is small. It resembles the catalog's functional disconnection and selective information filtering, but the trigger is a successful discrimination, rather than a known harmful interaction or independently demonstrated irrelevance. The model excludes evidence even when that evidence might reverse the result under another inference procedure. It therefore requires a justification of the stopping criterion, not simply a declaration that omitted evidence cannot matter.

The authors relate one-reason inference to lexicographic, conjunctive, and disjunctive rules, classification trees, relevance theory, and optimality theory in linguistics (pp. 662–663). They report a clinical classification example from Breiman et al. (1993) using three ordered binary cues rather than up to 19 variables. These are useful leads, not independent results established by this paper. In particular, the linguistics analogy does not by itself establish selective elimination in grammar.

### 4. Validity, discrimination rate, and the conditional value of information (pp. 654–655, Table 1 and note 3; p. 665)

The paper distinguishes the reliability of a cue when it discriminates from the frequency with which it can discriminate. For cue $i$, ecological validity is

$$v_i=\Pr[t(a)>t(b)\mid C_i(a)=+,C_i(b)=-].$$

With complete binary knowledge across $N$ objects, positive and negative proportions $x_i$ and $y_i$, its discrimination rate for uniformly sampled distinct pairs is

$$d_i=\frac{2x_i y_i}{1-1/N}.$$

Table 1 illustrates why these dimensions differ: national capital has validity 1.00 but discrimination rate .02; university has validity .71 but discrimination rate .51; soccer team has validity .87 and discrimination rate .30. In this environment, validity and discrimination rate are negatively correlated. The most accurate cue, when applicable, is not necessarily the most useful first test if time is costly.

The authors make a particularly valuable observation in note 3 (p. 655): redundancy depends on the algorithm. For TTB, what matters about the next cue is the extra correct inferences it supplies in cases that earlier cues did not resolve. Correlations among cues that are never accessed cannot influence the stopping algorithm's current result. Integration algorithms, by contrast, operate on the joint information they combine.

An original formalization of this observation is useful for the project. Let $S_i$ denote the event that the comparison reaches cue $i$ (including both objects being recognized if the recognition stage is used), $D_i$ the event that cue $i$ discriminates, and $v_i^*=\Pr(\text{correct}\mid S_i,D_i)$. Then, for a finite fixed cue order with fair guessing on unresolved cases,

$$A=\Pr(R)\alpha+\sum_i\Pr(S_i\cap D_i)v_i^*+\tfrac12\Pr(G),$$

where $R$ is a recognition-based decision, $\alpha$ its conditional validity, and $G$ the event that no decision is made by a cue or recognition. If $c_i$ is the cost of querying cue $i$, expected cue cost is $\sum_i c_i\Pr(S_i)$, plus recognition cost. These are probability decompositions, not equations presented in the article. They show why ranking by unconditional cue validity need not maximize accuracy or net utility: order changes which cases reach each cue. Importantly, $v_i^*$ is defined using actual discrimination under missing knowledge, which is not necessarily the complete-data validity reported in Table 1.

High redundancy can make cue omission inexpensive, but the city data have only modest pairwise correlations (range −.25 to .54, mean absolute correlation .19) and a reported regression $R^2=.87$. The authors argue that high redundancy and moderate/low $R^2$ are not necessary for the observed success. They suggest redundancy as a sufficient explanation in some situations, but do not prove a general sufficiency theorem. Highly correlated cues may still provide complementary evidence in rare, consequential cases.

### 5. The less-is-more effect: incomplete recognition can carry information (pp. 655–656, Fig. 4)

Recognition validity is the conditional probability that a recognized object exceeds an unrecognized object on the target variable. The authors' pilot survey of 26 University of Chicago undergraduates found a value around .80 for German city size. Simulations construct recognition sets to approximate this validity rather than allowing recognition to be independently random.

The mechanism is clearest when no additional cue values are known. With $N$ objects and $k$ recognized, the proportion of unordered pairs on which exactly one is recognized is

$$q(k)=\frac{k(N-k)}{\binom{N}{2}}=\frac{2k(N-k)}{N(N-1)}.$$

A recognition rule followed by fair guessing otherwise yields expected accuracy

$$A(k)=\tfrac12+(\alpha-\tfrac12)q(k).$$

This is our explicit derivation of the logic explained on p. 656. For $N=83$, $k=41$ or $42$, and $\alpha=.80$, accuracy is approximately .652. At zero or complete recognition, the recognition contrast disappears and accuracy in the no-cue model returns to .50. Figure 4 shows the inverted-U shape and a peak around .77 when some additional cues are known. The amount of recognition knowledge that maximizes accuracy shifts with cue knowledge.

This is a result about the interaction between a particular decision procedure and informative missingness. It does not establish that forgetting facts, withholding education, or randomly deleting information generally improves inference. In particular, making recognition status uninformative destroys the assumed advantage; suppressing knowledge in an already fully informed person need not reproduce naturally acquired recognition patterns.

**Inclusion judgment:** Missing knowledge is an environmental or cognitive state, not a negative-selection operation. The recognition rule's refusal to process other available evidence when recognition discriminates is the qualifying mechanism. The authors explicitly allow the recognition stage to be omitted when recognition does not predict the target (p. 663). Their examples of advertising and food familiarity suggest that recognition may also be manipulated or misaligned with the intended objective.

### 6. Computational evidence: the inference competition (pp. 655–660, Figs. 4–6, Table 2)

The modeled environment is all 83 German cities exceeding 100,000 inhabitants after reunification, with nine binary ecological cues and actual city populations. The simulation crosses 84 levels of recognition knowledge (0–83 cities) with six proportions of known cue values (0, 10, 20, 50, 75, 100%). For each of 504 states, 500 simulated individuals make all 3,403 pairwise comparisons: 857,556,000 comparisons for a full algorithm run. Within the recognition constraints, known objects and facts are varied randomly.

Five comparison procedures retrieve all available cue values: tallying positive evidence, validity-weighted tallying, unit-weight linear integration, validity-weighted linear integration, and multiple regression. Recognition is also supplied as a cue. The regression is deliberately advantaged: coefficients are estimated using actual city populations, including unrecognized cities, with missing predictors filled using the simulated individual's known mean for that cue (or .5 when none are known). There is no independent training/test split (p. 658).

| Algorithm | Mean accuracy (Table 2) | Mean cue values retrieved |
| --- | ---: | ---: |
| Take The Best | .658 | 5.91 |
| Weighted tallying | .658 | 20 |
| Multiple regression | .657 | 20 |
| Tallying | .656 | 20 |
| Weighted linear model | .623 | 20 |
| Unit-weight linear model | .621 | 20 |
| Minimalist | .647 | 5.64 |
| Take The Last | .645 | 5.29 |

Table 2 averages across recognition levels and the five nonzero cue-knowledge levels; its averages are computed from unrounded values. Search counts are the separately reported overall figures (pp. 658, 661); the two averaging bases should not be assumed identical. Integration procedures query 20 cue values per pair, including recognition. TTB retrieves approximately 70% fewer values on the reported aggregate. Retrieval count is a proxy for speed, not measured human response time or end-to-end runtime.

The result is an existence proof, not a general ranking of statistical methods. At 100% cue knowledge, averaged over recognition levels, regression scores .694 and TTB .691; weighted tallying scores .693. The headline result is near-equivalence in average accuracy combined with lower processing cost, not universal accuracy dominance. Figure 6 is smoothed; Table 2 is preferable for numerical comparisons.

### 7. Why ignoring negative evidence can outperform integrating it (pp. 657, 660)

The tallying algorithms encode negative and unknown cue values as zero; the two signed linear models encode negative values as −1 and unknowns as zero. Most cities have more negative than positive cue values. Consequently, a known city can accumulate enough negative values that a signed linear model ranks it below an unknown city. Tallying always gives an unrecognized city zero, while a recognized city receives positive recognition credit. TTB implements recognition directly as a noncompensatory rule.

The authors rerun the signed models with the recognition principle replacing the recognition cue and report that this accounts for the difference in performance (p. 660). The result isolates the importance of the treatment of missingness and recognition more convincingly than a generic claim about informational overload. Under complete knowledge, tallying and unit-weight signed integration are equivalent for ranking, since $u=2t-n$ for fixed cue count $n$ and positive tally $t$ (note 6).

**Project interpretation:** The exclusion of negative evidence from tallying is a sign-based omission rule, and its effect depends on missing-data structure. It is not evidence that negative observations should be suppressed in scientific hypothesis testing. The matched rerun suggests comparing explicit exclusion against improved encoding and decision rules before attributing gains to subtraction itself. A compensatory model that handles informative missingness appropriately may also perform well.

### 8. Removing meta-information: Take The Last and Minimalist (pp. 660–662, Fig. 7)

TTB requires the rank ordering of cue validities, but not regression weights. Take The Last instead orders cues by the recency of successful discrimination; its history does not require correctness feedback. Minimalist searches cues in random order. Both retain the recognition and stopping principles; both require knowledge of the direction of cue effects, not merely raw ignorance.

Table 2 shows that their small average losses in accuracy (1.1 and 1.3 percentage points relative to TTB) are accompanied by fewer retrievals. In this environment, randomly chosen cues tend to discriminate more often than those ranked by validity, because discrimination rate and validity are negatively associated. The two variants remove the need for estimating or maintaining a validity ranking, but these design simplifications are not inherently negative selection unless the dropped operations are selected for exclusion by a performance criterion.

An especially informative failure of experimental design occurs on p. 661: when city comparisons were presented systematically, starting with the largest city and repeatedly pairing it with smaller ones, Take The Last exploited the sequence and exceeded other methods by about ten percentage points. The authors randomized the comparison sequence and reran the competition. This is not an inherent flaw of recency, which might exploit genuine temporal structure, but demonstrates why evaluations must distinguish environmental regularities available in deployment from accidental structure created by testing.

### 9. Coherence, estimation, and the scope of the evidence (pp. 664–666, Fig. 8)

Simple nonlinear algorithms can be transparent. Their performance may be relatively insensitive to exact numerical weights, an extension of the flat maximum effect discussed by Dawes and others. The authors also challenge the use of a good linear model fit as proof that human cognitive processing itself integrates cues linearly.

The 1996 TTB discrimination rule produces transitive comparisons apart from random ties; the stricter 1991 version can generate cycles under particular missing-value patterns. Figure 8 shows such a cycle, and note 7 describes how acquiring particular additional facts can first create and later remove the intransitivity. Minimalist can be intransitive because its cue order can differ between comparisons. The authors argue that coherence violations need not substantially harm average prediction accuracy; this does not make consistency irrelevant to tasks requiring stable global rankings, resource allocation, or guarantees.

By requiring only cue directions or an ordinal ranking, the algorithms reduce the estimation burden (p. 665). They do not eliminate the need to learn those directions, recognize objects, or establish that recognition is predictive. Estimating an ordering can itself be difficult with close cue validities or limited observations. The paper does not demonstrate a statistical bias–variance decomposition or held-out generalization advantage; these are later research questions rather than findings of this simulation.

The concluding sections advocate psychologically implementable, fast, accurate processes; propose generalization to classification and estimation and a better language for environmental structures; and note the social advantage of an easily communicated reason. Justification, however, is not proof of accuracy and can conceal omitted counterevidence. The authors expressly restrict the article's main contribution to comparative simulation, relying on earlier studies for descriptive evidence about actual people (pp. 654, 663).

## Key quotations

- “take the best, ignore the rest.” — p. 653, *The Take The Best Algorithm*. The concise statement of conditional omission; the excluded items are lower-ranked cues for this inference, not necessarily inferior objects.
- “There is no compensation between cues.” — p. 662, *One-Reason Decision Making*. The exclusion acts on the capacity of other evidence to change the decision, not simply the number of facts retrieved.
- “The mind can have it both ways.” — p. 666, *Can Reasoning Be Rational and Psychological?* The authors' conclusion about simplicity and accuracy in their demonstration, not a universal guarantee.

All three quotations were checked against the supplied printed pages; the surrounding analyses are paraphrases or explicitly identified interpretations.

## Synthesis

The paper adds an important kind of negative selection: **decision-local exclusion without destruction of the information store**. This extends the existing catalog's distinction between excluding objects and suppressing components or activities. A cue may be available, useful in general, and positively related to an objective, yet be excluded from a particular inference because an earlier discrimination is treated as sufficient.

Three distinct operations should not be collapsed: (1) rejection of a candidate that fails an independently meaningful criterion (e.g., a veto or falsification); (2) bypass of a test that contributes no discrimination on the present alternatives; (3) termination that excludes additional tests once a sufficient decision condition has been reached. The third may exclude useful counterevidence and is consequently heuristic, unlike sound constraint-based pruning. The ability to stop cheaply is distinct from the validity of the ultimate choice.

This connects naturally to Tversky's elimination by aspects: both are sequential and noncompensatory, but Tversky's algorithm removes members of a candidate set, whereas TTB chiefly restricts evidence processing for a pair. It also complements Ashby's functional disconnection: suppression of interaction can preserve a successful operation while maintaining unused capabilities. Neither analogy establishes identical mathematics or causal mechanisms. Search-space pruning and delta debugging provide useful contrasts because their exclusions are justified by bounds, constraints, or repeated tests of an explicitly retained property, rather than an ordinal cue priority alone.

A general conjecture is that conditional exclusion is most valuable when a cheap signal supplies a high probability of a sufficient decision, subsequent evidence offers little conditional improvement relative to cost, and omitted information can be revisited when the cost of error is high. This is a joint claim about stopping, environmental structure, and recoverability. It is not the claim that total knowledge should be reduced. The appropriate comparison is a better specified full-processing policy operating under the same costs and uncertainty, not an idealized integration method deliberately prevented from using a good representation of missing information.

## Limitations and boundaries

- **Single empirical environment:** the large simulation count reflects repeated comparisons within one fixed 83-city dataset, not independent validation across hundreds of millions of environments. The ranking depends on cue choice, target, sampling, missingness, and recognition validity.
- **Recognition is engineered to be informative:** the pilot motivates .80, but simulated knowledge sets are selected to reproduce it. A different population, media environment, or target may make it weak, reversed, or manipulable.
- **No general out-of-sample test:** true cue validities and regression information come from the modeled environment. The article acknowledges regression on ranks may perform slightly better (p. 658, note 4). Comparisons are with selected integration rules, not all possible competitors.
- **Source data errors:** the appendix reports two starred negative entries that should be positive (Dresden state capital and Krefeld soccer team, p. 668); simulations used the erroneous values. The authors expect little effect and state that validity rank order is unchanged (p. 669). This review has not independently replicated that assessment.
- **Uniform loss and cost proxies:** average pairwise accuracy treats errors alike; the consequences of missing a rare decisive countercue or incorrectly classifying a high-risk case can be very unequal. Retrieval count omits costs of estimating validity, maintaining knowledge, and deciding when to employ a heuristic.
- **No general argument against integration:** independent weak cues, suppressor variables, complementary information, or a need for well-calibrated probabilities can favor integration. An ideal decision-maker able to ignore extra information at no cost cannot be made worse merely by its availability; limitations arise from the rule, information acquisition, and implementation.
- **No general psychological proof:** the article reports a pilot and cites earlier recognition, confidence, and less-is-more experiments. It does not provide a new comprehensive human validation of the entire TTB architecture. The recognition tests reported from prior work are not a direct observation of all the proposed processing stages.
- **Boundary cases:** ordinary ignorance, nonlinearity, random cue ordering, positive choice, simplicity, and flat weight-performance curves are not independent negative-selection mechanisms. Generic satisficing can involve rejection, but accepting the first good-enough option is not by itself evidence of negative selection. Cue omission without regard to relevant counterevidence can reinforce bias rather than improve inference.

## Contributions to the catalogue

The supplied `index.md` already covers noncompensatory vetoes, elimination by aspects, decision-relevant filtering, feature elimination, criterion order, and discriminatory power. The following proposals preserve those entries and introduce only the missing operational distinction, a boundary, and a generalizable condition. They are in the catalog's existing section order. No canonical file has been changed.

### Psychology and decision-making

**ADD** after **Non-compensatory decision rules.**

```markdown
**One-reason decision making (fast and frugal heuristics).** In Take The Best, cues are searched in order of estimated validity, nondiscriminating cues are passed over, and the first discriminating cue terminates search and excludes all remaining cues from influencing the decision; other variants substitute cues in recency or random order. This conditional suppression can reduce information retrieval while preserving much of the accuracy of full integration in suitable environments, without permanently discarding the unused knowledge. See Gigerenzer and Goldstein (1996), [Reasoning the Fast and Frugal Way](https://doi.org/10.1037/0033-295X.103.4.650), pp. 653–654, 658–663 and 665, especially Figs. 1–3 and Table 2.
```

Rationale: Unlike existing candidate vetoes or elimination by aspects, this mechanism excludes further evidence from a particular inference. Unlike the general information-filtering entry, it specifies an operational stopping rule that may omit potentially decision-changing information, not just demonstrably irrelevant detail.

### Related ideas and boundaries

**ADD** after **Positive selection (biology and optimization):**

```markdown
**Satisficing, recognition, and the less-is-more effect (bounded rationality):** Accepting a satisfactory option or possessing less knowledge does not by itself constitute negative selection; partial recognition can improve inference because the contrast between recognized and unrecognized objects is informative. The qualifying mechanism is the selective rejection of unsuitable alternatives or exclusion of further information by a stopping rule, not ignorance, early acceptance, or simplicity alone. See Simon (1956), [Rational Choice and the Structure of the Environment](https://doi.org/10.1037/h0042769), and Gigerenzer and Goldstein (1996), [Reasoning the Fast and Frugal Way](https://doi.org/10.1037/0033-295X.103.4.650), pp. 651, 653–656 and 663.
```

Rationale: Prevents the broad less-is-more thesis from being confused with an actual discriminating exclusion operation. It also separates positive acceptance from the rejection or suppression that may accompany it.

### Principles and limitations

**ADD** after **Discriminatory power and test cost.**

```markdown
**Conditional value of further information.** When a decision procedure stops after a discriminating test, the usefulness of subsequent tests depends on the cases left unresolved by earlier tests, not simply on their overall validity or redundancy; a highly reliable test may discriminate rarely. Evaluate selective omission against the conditional benefit and cost of further information, including the possibility that omitted evidence would overturn an erroneous decision. See Gigerenzer and Goldstein (1996), [Reasoning the Fast and Frugal Way](https://doi.org/10.1037/0033-295X.103.4.650), p. 655, Table 1 and note 3, pp. 661 and 665.
```

Rationale: The existing principle concerns discriminatory power and test costs in candidate elimination; the new entry highlights residual-case conditioning, the distinction between validity and applicability, and the potentially informative evidence left unexamined. It complements rather than duplicates the principle on criterion order.

### Editorial summary

| Catalog section | Additions | Replacements |
| --- | ---: | ---: |
| Psychology and decision-making | 1 | 0 |
| Related ideas and boundaries | 1 | 0 |
| Principles and limitations | 1 | 0 |
| **Total** | **3** | **0** |

No changes are warranted to the working definition or common pattern: selective exclusion of activities and suppression already encompass the mechanism. No separate entries are proposed for TTB variants, vicarious functioning, classification trees, the flat maximum effect, or recognition alone; these are variants, analogues, possible enabling conditions, or boundary phenomena. The broad foundational reading list is left unchanged because this is a specialized contribution to decision procedures, not a demonstrated general theory of negative selection.

## Research directions

1. **Factorial mechanism isolation.** Reconstruct the city dataset from the appendix, run TTB with and without the recognition stage, compare to tallying and signed integration with matched recognition handling, and separate the effects of cue ordering, stopping, and missing-value encoding. Run both the original and corrected appendix datasets. Report paired uncertainty using city-level or environment-level sampling rather than treating all comparisons as independent.
2. **Conditional information and stopping experiments.** Generate synthetic cue environments varying validity, discrimination rate, cue dependence, conditional residual accuracy, information acquisition cost, and loss asymmetry independently. Compare validity ordering, cost-aware ordering, random order, recency order, a calibrated probabilistic stopping policy, and full integration. Test whether conditional quantities predict the value of omission better than unconditional correlation or cue count. Separate cue acquisition savings from errors caused by stopping.
3. **Recognition versus selective removal.** Vary recognition validity and missingness (random, target-correlated, adversarial), including a control in which already known facts are masked without altering recognition. Test whether less-is-more arises from informative recognition rather than deletion itself. Compare random and criterion-based omissions at equal retrieval budgets.
4. **Robustness and reversibility.** Evaluate whether selective exceptions that consult further cues on high-stakes or anomalous comparisons improve cost-adjusted utility, calibration, and worst-case error. Record cases where additional information would reverse the first discriminating cue and whether those reversals improve truth-tracking. A reversible stopping rule may be preferable to destructive removal, but this is a project hypothesis.
5. **Order and coherent ranking.** Quantify cycle frequency under random and history-based cue orders, alternative missingness treatments, and the strict versus relaxed discrimination rules. Compare pairwise predictive accuracy to the quality of a global ranking; test under distribution shift and genuinely autocorrelated query sequences.
6. **Literature priorities.** Simon (1956) is a foundational next reading on the interaction of search and environmental structure; Brunswik (1955) on substitutable cues; Goldstein and Gigerenzer (2002) on formal conditions for the recognition heuristic. The earlier PMM paper (1991) is especially useful for comparing discrimination rules and separating evidence about confidence from evidence about choice. The cited work on noncompensatory classification and improper linear models merits follow-up if the program develops a comparative theory of information exclusion.

## References

The principal article was inspected directly. The following selected antecedents and follow-up references are bibliographic leads, not works independently reviewed here. The original article's references and the supplied catalog support the historical connections; public bibliographic links are included where available.

- Gigerenzer, G., & Goldstein, D. G. (1996). [Reasoning the fast and frugal way: Models of bounded rationality](https://doi.org/10.1037/0033-295X.103.4.650). *Psychological Review, 103*(4), 650–669.
- Simon, H. A. (1956). [Rational choice and the structure of the environment](https://doi.org/10.1037/h0042769). *Psychological Review, 63*(2), 129–138.
- Brunswik, E. (1955). [Representative design and probabilistic theory in a functional psychology](https://doi.org/10.1037/h0047470). *Psychological Review, 62*(3), 193–217.
- Gigerenzer, G., Hoffrage, U., & Kleinbölting, H. (1991). [Probabilistic mental models: A Brunswikian theory of confidence](https://pubmed.ncbi.nlm.nih.gov/1961771/). *Psychological Review, 98*, 506–528.
- Goldstein, D. G., & Gigerenzer, G. (2002). [Models of ecological rationality: The recognition heuristic](https://doi.org/10.1037/0033-295X.109.1.75). *Psychological Review, 109*(1), 75–90. Later work, not cited in this 1996 form in the source; its bibliography lists a 1996 unpublished manuscript on recognition.
- Tversky, A. (1972). [Elimination by aspects: A theory of choice](https://doi.org/10.1037/h0032955). *Psychological Review, 79*, 281–299. Cross-reference from the project catalog, not a claimed antecedent cited in the reviewed article.
- Klayman, J., & Ha, Y. (1987). [Confirmation, disconfirmation, and information in hypothesis testing](https://doi.org/10.1037/0033-295X.94.2.211). *Psychological Review, 94*, 211–228.
- Ashby, W. R. (1960). [*Design for a Brain: The Origin of Adaptive Behaviour*](https://doi.org/10.1007/978-94-015-1320-3) (2nd ed.). Project cross-reference.
- Marques-Silva, J. P., & Sakallah, K. A. (1999). [GRASP: A search algorithm for propositional satisfiability](https://doi.org/10.1109/12.769433). *IEEE Transactions on Computers, 48*, 506–521. Project cross-reference.
- Zeller, A., & Hildebrandt, R. (2002). [Simplifying and isolating failure-inducing input](https://doi.org/10.1109/32.988498). *IEEE Transactions on Software Engineering, 28*, 183–200. Project cross-reference.

