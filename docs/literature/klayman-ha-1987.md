# Klayman and Ha (1987) — Confirmation, Disconfirmation, and Information in Hypothesis Testing

## Source

Klayman, Joshua, and Young-Won Ha. (1987). Confirmation, disconfirmation, and information in hypothesis testing. *Psychological Review*, 94(2), 211–228. American Psychological Association. [DOI: 10.1037/0033-295X.94.2.211](https://doi.org/10.1037/0033-295X.94.2.211). [ERIC bibliographic record](https://eric.ed.gov/?id=EJ351760). [Public university-hosted copy](https://bear.warrington.ufl.edu/brenner/mar7588/Papers/klayman-ha-psyrev1987.pdf).

## Overview

This is an important corrective to a simplistic account of discovery by elimination. Klayman and Ha distinguish the objective of refuting a hypothesis from the strategy used to locate evidence. They argue that a widespread cognitive heuristic, positive testing, can be a good way to discover counterexamples rather than an inherently irrational attempt to confirm existing beliefs. Its success depends on the relation of the hypothesized category to the actual category, their base rates, the costs of different errors, the availability of evidence, and the cognitive demands of the task.

The paper supplies a formal explanation of why negative selection may require apparently positive actions, a quantitative account of diagnostic testing under uncertainty, and a particularly important warning: selection can change what evidence is available to evaluate the selection rule itself. It also challenges the idea that unfavorable evidence is intrinsically more informative than favorable evidence. These are contributions to the organization and limits of negative selection, rather than a new universal selection mechanism.

## Relevant ideas

### 1. Separate the object of rejection from the object of testing (pp. 211–216)

The introduction distinguishes several phenomena previously grouped under confirmation bias: preferential attention to co-occurrences, reinterpretation of contradictory evidence, and test choices that minimize exposure to counterexamples. The authors' explanation primarily concerns information acquisition, not the subsequent interpretation or acceptance of evidence.

In rule discovery, let $U$ be the domain, $H$ the set classified as positive by hypothesis $R_H$, and $T$ the set actually possessing the target property. The correct rule $R_T$ identifies $T$. Assuming exact feedback and a rule required to be both necessary and sufficient, the objective is $H=T$.

| Test | Sample selected from | Possible refuting outcome | What it tests |
|---|---|---|---|
| Positive hypothesis test (+H) | $H$ | $H\cap T^c$ | Sufficiency |
| Negative hypothesis test (−H) | $H^c$ | $H^c\cap T$ | Necessity |
| Positive target test (+T) | $T$ | $T\cap H^c$ | Necessity |
| Negative target test (−T) | $T^c$ | $T^c\cap H$ | Sufficiency |

The first two tests choose a case on the basis of the rule's prediction and investigate its actual status. The latter two select cases of known status and investigate whether they meet the rule (introduced on p. 218). Agreement is compatible with many rules; disagreement rules out the current exact classifier under the stipulated assumptions. In a known hypothesis space, either outcome can also exclude other candidate rules whose predictions disagree with that outcome. Thus the sign of the sampled case, the sign of the feedback, and the elimination of a hypothesis are three distinct things.

Figures 1–5 (pp. 213–215) make this distinction geometrically explicit:

| Relation of $H$ to $T$ | Which hypothesis tests can refute the rule? |
|---|---|
| Proper subset: $H\subset T$ | Only −H |
| Partial overlap, neither contains the other | Both |
| Proper superset: $T\subset H$ | Only +H |
| Disjoint, nonempty sets | Every +H; some −H |
| Coincident | Neither |

In Wason's 2-4-6 problem, the hypothesized rule of increasing by two is a proper subset of the actual rule of increasing numbers. Testing 6, 8, 10 cannot expose that mistake; testing 2, 4, 7 can. Conversely, if the true rule is consecutive even numbers, testing 1, 3, 5 exposes the overly broad hypothesis of increasing by two. The same reasoning is illustrated by a hypothetical advertiser whose belief in television advertising may be too restrictive, too permissive, or wrong in a different dimension (p. 215).

**Negative-selection interpretation:** falsification removes a rule, not necessarily a positive instance or a negative instance. The critical issue is whether the test exposes a discriminating violation. This supports Popperian error elimination while rejecting any inference that it requires a preference for negative examples. A finite universe can in principle be exhausted to establish extensional equality; positive observations can also establish a unique survivor in a restricted, exhaustive hypothesis language without exhaustively observing the entire domain (our inference, consistent with the focusing discussion on p. 221).

### 2. Base rates and the expected yield of counterexamples (pp. 216–219; Tables 1–2, Equations 1–5)

The authors formalize the probability of obtaining falsifying evidence. In slightly simplified notation, define $t=P(T)$, $h=P(H)$, and

$$z^+=P(T^c\mid H),\qquad z^-=P(T\mid H^c).$$

These are probabilities of error conditional on the prediction, not the conventional signal-detection false-alarm and miss rates conditional on the actual class. Equation 1 follows from partitioning the target set:

$$z^+=z^-\frac{1-h}{h}+1-\frac{t}{h}.$$

If $h=t=q$, the total mass of false positives equals that of false negatives, and, provided there is a nonzero disagreement,

$$\frac{z^+}{z^-}=\frac{1-q}{q}.$$

A minority target ($q<1/2$) therefore favors sampling predicted positives over predicted negatives for finding an error; a majority target reverses the comparison. When the sizes only approximately match, the exact formula and Table 1 matter. For example, if $h<t$ and $H$ is contained in $T$, positive testing is entirely uninformative for falsification regardless of target rarity. The Wason example is precisely this structural exception. The authors' assumptions are plausible in many settings, not a demonstrated universal distribution of tasks.

Target-based testing has a parallel form. With $x^+=P(H^c\mid T)$ and $x^-=P(H\mid T^c)$ (the miss and false-alarm rates), Equation 3 gives

$$x^+=x^-\frac{1-t}{t}+1-\frac{h}{t}.$$

Equations 4–5 compare searches for the *same* error in different sampling strata:

$$z^+=x^-\frac{1-t}{h},\qquad x^+=z^-\frac{1-h}{t}.$$

If both positive sets are small and similarly sized, inspecting predicted positives is an efficient way to find sufficiency violations, while inspecting known positives efficiently reveals necessity violations. These two positive test strategies together can cover both kinds of error. The meteorology example contrasts checking places with predicted tornado conditions against examining conditions at known tornado sightings (pp. 218–219). The authors cite a documentary account of meteorologists' practice, not a quantitative field evaluation of their model.

**Original worked illustration:** in a domain of 1,000 objects, suppose $|H|=|T|=100$ and their intersection contains 80. There are 20 false positives and 20 false negatives. Uniform sampling within $H$ or $T$ gives a 20% chance of a counterexample; within either complement it gives $20/900\approx2.22\%$. Under independent sampling with replacement, the expected waiting times are 5 and 45 tests, respectively. This ninefold difference concerns sampling yield, not the posterior probability that a rule is wrong. Known positive cases must actually be available, and test costs need not be equal.

**Generalization:** the comparative advantage of a rejection method depends not only on the soundness of its rejection criterion but also on the concentration and accessibility of informative failures. Base-rate estimation can be easier than specifying the correct classification rule, providing a limited form of asymmetric knowledge useful in designing elimination procedures.

### 3. Error costs and the intended rule (p. 216)

A researcher may care more about false acceptance than false rejection or the reverse. The article contrasts a hiring decision where accepting an unsuitable candidate is especially costly with disease detection where missing a case can be worse. A search for errors of sufficiency and a search for errors of necessity answer different practical questions. Studies by Vogel and Annau, Tschirgi, and Schwartz are cited as evidence that rewards for individual success can increase emphasis on sufficiency.

This is a distinction between epistemic objectives (discover an accurate rule) and practical objectives (avoid costly errors). Negative selection is not automatically conservative in a useful sense: an overly strict rejection rule can generate the most expensive error. The historical medical prevalence examples in this article are illustrative 1980s estimates, not current epidemiological evidence.

### 4. Irreducible error and the informational value of survival (pp. 219–220, 228)

A deterministic rule-discovery experiment assumes perfect feedback and a perfect rule. Real inquiry may involve measurement errors, irreducible randomness, or limitations of the available model language. Klayman and Ha replace the perfectly correct rule with a best attainable rule $R_B$, with minimum conditional error rates $\epsilon^+$ and $\epsilon^-$. They assume that one rule simultaneously achieves both minima (p. 219, note 3), explicitly acknowledging that a joint objective would be needed for trade-offs.

For a chosen test type, write $C=P(R_H=R_B)$, $z$ for the subjective predictive probability of disagreement, and $\epsilon$ for the probability of disagreement conditional on the rule being best. In the model $z\ge\epsilon$. The appendix (Equations A1–A5) gives posterior beliefs after disagreement $F$ and agreement $V$:

$$C_F=C\frac{\epsilon}{z},\qquad C_V=C\frac{1-\epsilon}{1-z}.$$

Consequently, the expected absolute change in belief is

$$E|\Delta C|=z(C-C_F)+(1-z)(C_V-C)=2C(z-\epsilon).$$

The weighted contributions of agreement and disagreement are each $C(z-\epsilon)$. An unexpected agreement with a weak hypothesis can cause a greater revision than its expected failure when $z>1/2$. With equal irreducible error rates, the higher disagreement probability remains the better test under this measure. With unequal rates, the authors prefer the larger excess $z-\epsilon$, not the larger raw failure rate. For example, a test with $z=0.40$ and $\epsilon=0.35$ has less expected impact than one with $z=0.20$ and $\epsilon=0.01$ (original illustration).

The alternative measure in the appendix (A6–A10) uses the magnitude of change in log posterior odds, equivalent to the absolute log likelihood ratio. It generally favors higher disagreement probabilities and lower irreducible errors, subject to the authors' reported local exceptions; its trade-off is more complex, and under most circumstances disagreement contributes more expected impact than agreement. In the exact-zero-error boundary, a refuting outcome of nonzero predictive probability makes the absolute log-odds change infinite, so this metric needs care at boundaries.

**Source correction:** the printed Equations 7 and 8 on p. 220 omit the factor $C$ for absolute probability changes, although Equations 9–12 and the full derivation on p. 228 include it. The formulas above follow the appendix rather than silently reproducing the discrepancy. The missing common factor does not change the comparison of test types for fixed $C$.

**Interpretation:** the logical conclusiveness of a counterexample is not the same as its expected information or decision value. An anomaly in a noisy environment may justify updating rather than excluding a rule outright. Only actual exclusion or suppression under a discriminating criterion meets the catalogue's razor; Bayesian updating per se need not. This distinction helps prevent converting a principle of discovery into a dogma of rejecting anything that fails once.

### 5. Eliminating classes of hypotheses: concept identification (pp. 220–221)

The paper reviews a restricted concept-learning task with four binary attributes and eight possible single-feature rules. Under simple win-stay, lose-shift behavior, a learner retains the current hypothesis until a wrong choice triggers replacement. This is a genuine iterative error-elimination procedure when feedback is accurate and loss identifies an incompatible rule.

The more efficient focusing strategy, attributed to Bruner, Goodnow, and Austin (1956), uses one test to rule out multiple candidate rules. If a small, black X on the left is correct, the four incompatible single-feature rules are excluded; if a large, black X on the right is also correct, only the rules black and X survive. This depends on a known restricted hypothesis set and reliable feedback. The authors emphasize the mental cost of planning such tests and remembering eliminated candidates; the theoretically efficient strategy may not be cognitively efficient. Studies by Levine, Millward and Spoehr, and Taplin are cited for the prevalence of simpler strategies.

**Project relevance:** this independently connects psychological concept learning to Mitchell's version spaces, constraint propagation, and identification by elimination. It does not warrant a separate catalogue mechanism because these already cover class-level elimination. It does suggest comparing computational and cognitive costs of explicit survivor sets versus testing one current hypothesis.

### 6. Conditional rules and irrelevant counterexamples: the four-card problem (p. 221)

The authors explain Wason's selection task with the proposition that if a card has a vowel on one side, it has an even number on the other. Only a vowel paired with an odd number refutes this implication. The relevant cards are therefore the vowel and the odd number (+H and −T). Testing the even number (+T) is unnecessary because the rule asserts sufficiency, not necessity. The common choice of the vowel and even number is consistent with the general positive-testing heuristic.

Griggs and Cox's concrete drinking-age context helps subjects identify the relevant violation; Hoch and Tschirgi are cited for other contextual improvements. Natural-language conditionals can be interpreted as biconditionals, so abstract-task errors need not all reflect the same logical or motivational defect.

**Project relevance:** selection must match the actual constraint, not a stronger imagined objective. Rejecting candidates because they violate an unnecessary condition is an avoidable source of false exclusions. This is not a new mechanism distinct from logical counterexample testing.

### 7. Nondiagnostic tests and endogenous evidence: personality testing (pp. 221–222)

Snyder and colleagues' interview studies show that people often select questions about traits expected under the assigned personality hypothesis. Some questions elicit similar answers from introverts and extroverts because they contain an assumption about the behavior. Neutral questions can be more informative. The authors attribute the problem to diagnosticity rather than positive testing alone. They report that other studies (including Trope and Bassok, Skov and Sherman) found sensitivity to diagnosticity when suitable questions were available; positive testing nevertheless often persisted. Trope and Bassok's stronger positive-testing preference for extreme traits is suggestive, not conclusive, evidence consistent with a narrower target set.

**Project relevance:** a rejecting test must be able to distinguish alternatives, not merely be designed to elicit an answer fitting a chosen expectation. The testing procedure may itself affect evidence. This should be separated from deliberate suppression or distortion of contrary observations, which the authors do not claim to explain away.

### 8. Selection can conceal its own mistakes: outcome feedback (pp. 222–223)

Drawing on Einhorn and Hogarth (1978), the authors describe an admissions panel that observes the performance of admitted students but rarely sees how rejected students would have performed if admitted. The selection rule determines who receives the opportunity to produce evidence. Merely observing rejected candidates elsewhere may not recover the relevant counterfactual because the act of rejecting them changes their circumstances.

Testing predicted successes can expose mistaken acceptance, but cannot identify mistaken rejection. Attempts to eliminate the former, without observing the latter, can push the rule toward excessive restrictiveness. Trying some cases expected to fail may generate useful information at the expense of current performance. The authors also recognize that one-sided learning can be acceptable when missing qualified candidates is less costly, or errors of acceptance are much more frequent in the available testing strata.

**Project interpretation:** this is a distinctive second-order failure mode of negative selection. Exclusion can censor future feedback about the validity of the exclusion criterion. This is stronger than the observation that survivors are not necessarily good: the selector may lose the ability to discover good alternatives it eliminated. Controlled auditing, reversible exclusion, shadow evaluation, or limited exploration may help where feasible and ethical; these are project-level design implications, not protocols evaluated in the article. The appropriate balance depends on the costs and irreversibility of experiments. An admissions or hiring example describes a statistical issue, not a recommendation to expose individuals to unfair decisions.

### 9. Contingency judgment and selective attention (pp. 223–224; Table 3)

The authors map the four cells of a contingency table onto the same hypothesis/target framework. For cloud seeding and rainfall: A = both; B = seeding without rain; C = rain without seeding; D = neither. Positive hypothesis tests emphasize A and B; positive target tests emphasize A and C. Their combination can neglect D even when D is relevant to assessing contingency. The paper predicts that A will often have the greatest influence, followed by B and C, and D the least, with the relative weighting depending on the context.

The authors review supportive group-level and individual-level studies, including Schustack and Sternberg (1981), Arkes and Harkness (1983), and Shaklee and Mims (1981, 1982). In Doherty and Falgout's 1985 conference report, three data-saving patterns (A/B, A/B/C, and B/C) accounted for 32 of 40 patterns across two experiments. This is a count of patterns as reported by Klayman and Ha, not an independently verified participant count or effect size. The authors acknowledge that a combined positive-testing strategy can resemble a sum-of-diagonals strategy; additional discriminating stimuli are needed to tell them apart. Summary presentations and contextual cues may permit more sophisticated judgments by reducing memory demands.

**Project relevance:** discarding or ignoring information can be anti-epistemic when the missing observations are needed to distinguish explanations. Selective attention is not automatically a successful negative-selection methodology; an independently justified filtering criterion is required. Observing co-occurrence also does not establish causation.

### 10. Alternative hypotheses, benchmarks, and the constructive stage (pp. 224–225; Figure 6)

The closing research agenda proposes moving beyond evaluating one hypothesis to considering multiple explicit alternatives. Figure 6 depicts overlapping sets for two hypothetical rules. Tests might refute both, support both, or discriminate between them. An artificially weak alternative may add little information. The authors propose examining larger candidate sets, standards of adequacy below optimality, and continuous rather than binary predictions. These are research proposals, not results established by the paper.

They also distinguish selecting evidence from interpreting it and generating revised hypotheses. A counterexample does not specify the replacement rule. Elimination is an important component of inquiry but cannot substitute for variation, constructive revision, or a criterion of adequacy. The final conclusions reiterate that the suitability of a heuristic depends on task structure and that cognitive demands can encourage reliance on a default strategy.

## Key quotations

The following short quotations are transcribed from the supplied page images and checked against their printed locations. Each is an extract from the authors' own prose, not a quotation attributed to another work.

- **p. 214, The Logic of Ambiguous Versus Conclusive Events, right column:** “there are only conclusive falsifications, no conclusive verifications.” This describes the exact-rule, reliable-feedback setting; it is not a general claim about all empirical or statistical inquiry.
- **p. 220, Information in Hypothesis Testing: Conclusions, right column:** “the separation of disconfirmation as a goal from disconfirmation as a search strategy.” This is the paper's central distinction: the goal of eliminating error does not dictate the sign of the observations selected.
- **p. 225, Further Theoretical and Empirical Questions, left column:** “Obtaining falsification is only a first step.” Negative selection must be followed by constructive revision and renewed testing if inquiry is to progress.

## Synthesis

### A layered account of elimination

The main contribution is a distinction among four operations: (1) selecting an instance or experiment, (2) acquiring an outcome, (3) deciding which hypotheses are inconsistent or unacceptable, and (4) revising the candidate set or generating alternatives. Only the third and fourth constitute negative selection when actual exclusion occurs. The first two are enabling operations that may themselves use positive or negative sampling. Confusing these levels creates misleading prescriptions such as seeking negative observations rather than informative tests.

The paper's analysis adds a useful complement to the catalogue's common pattern. The current definition already accommodates positive and negative operations in the same process; no change to the definition is required. What needs refinement is how tests are selected and how selection criteria are themselves tested.

### The economics of counterexamples

In deterministic rule discovery, the paper connects error discovery to the density of counterexamples within an accessible stratum. This is analogous to searching a sparse candidate space, but not identical to Mitchell's criterion of partitioning a version space: maximizing the probability of refuting one incumbent can differ from maximizing the expected reduction of all surviving hypotheses. Cost-sensitive selection must additionally account for error severity, sampling cost, and whether tests modify the system. A project-level extension would compare expected useful eliminations per unit cost, not merely the count of rejections.

### Three different asymmetries

The paper separates logical asymmetry (one decisive counterexample can defeat an exact universal rule), sampling asymmetry (errors may be concentrated in one class), and informational asymmetry (an outcome's evidential weight depends on its likelihood under alternatives). A fourth, practical asymmetry arises when false rejection and false acceptance differ in cost. These asymmetries may reinforce or oppose one another. Taleb's via negativa is therefore best treated as a conditional strategy, not as a direct consequence of the logical asymmetry of falsification.

### Self-correcting selection and feedback

Connections to Ashby's adaptive systems, differential diagnosis, immune-system detector blind spots, and candidate elimination are project-level analogies. A search can remove bad candidates only to the extent its sensors or tests expose relevant violations. More subtly, the removal itself can make future errors invisible. A robust selector therefore needs some independent way of estimating missed opportunities, especially when its interventions change outcomes. Archiving rejected alternatives (already in the catalogue) preserves options, but does not by itself produce missing feedback.

## Limitations and boundaries

- **Scope and evidence:** the paper combines a formal set/probability model with a narrative synthesis of empirical studies. Its general positive-testing account is a unifying hypothesis, not a demonstrated exclusive cause of all confirmation bias. Earlier experimental results are reported through the authors' review and were not reanalyzed or independently reproduced here.
- **Assumptions:** the deterministic result requires a fixed domain, well-defined categories, nonempty sampling strata, reliable observations, and an exact rule judged on the appropriate logical condition. Probabilities refer to the specified within-stratum sampling process; strategic sampling, differing costs, and changes in the population can alter them. Similar base rates are not a guarantee of equivalence if they are merely approximate.
- **Probability and utility:** the expected absolute belief change is a particular metric, not Shannon information, expected utility, or an optimal sequential testing policy. The assumed common minimum of both error rates is restrictive. A model can remain useful despite some mismatches, and statistical rejection requires an explicit decision criterion. The paper does not establish a universal ranking of favorable and unfavorable evidence.
- **Hypothesis generation:** identifying a failed rule may leave an enormous, misspecified, or empty hypothesis space. Multiple-hypothesis test design is proposed but not developed fully. The source does not establish a general superiority of eliminative over constructive inquiry.
- **Boundary decisions:** positive testing is evidence acquisition, not a negative-selection mechanism in itself. Neither negative instances nor Bayesian belief updates necessarily eliminate alternatives. Selective attention to incomplete data may be harmful rather than an epistemic improvement. The framework should not subsume all classification, probability updating, or contingency judgment merely because errors or complements appear in the notation.

## Contributions to the catalogue

The following are complete proposed edits against the supplied 13 December 2026 `index.md`, grouped in its existing section order. All existing references in replaced entries are preserved. The new principle is an editorial synthesis grounded in the cited paper, not a technical term attributed to its authors.

### Scientific method and epistemology

**REPLACE — `Falsificationism.`** Clarifies the distinction between the goal of refutation and the choice of cases, correcting a common misreading without changing the Popperian mechanism.

```markdown
**Falsificationism.** Test conjectures by attempting to produce observations incompatible with their predictions, provisionally retaining survivors and revising or rejecting failed hypotheses; a failed prediction may implicate auxiliary assumptions rather than the theory alone. Seeking falsification is not the same as testing cases expected to be negative: either positive or negative tests can expose counterexamples, depending on the hypothesis and the target phenomenon. See Popper, [*Conjectures and Refutations*](https://www.routledge.com/link/link/p/book/9780415285940) (1963), Chapters 1 and 10, and Klayman and Ha (1987), [Confirmation, Disconfirmation, and Information in Hypothesis Testing](https://doi.org/10.1037/0033-295X.94.2.211), pp. 213–219.
```

### Principles and limitations

**REPLACE — `Discriminatory power and test cost.`** Adds the formal base-rate dependence of counterexample discovery to the existing version-space insight. The retained criterion of overall efficiency is broader than simply falsifying one rule.

```markdown
**Discriminatory power and test cost.** Negative selection is most informative when possible test outcomes exclude substantially different sets of alternatives; remaining candidates can guide the design of new tests on which their predictions disagree, while the prevalence of a target phenomenon and the size of the hypothesized set influence where counterexamples are concentrated. Efficiency depends on discriminatory power, test cost, error rates, and the ability to recover or generate candidates, rather than simply on the number eliminated. See Mitchell (1977), [Version Spaces: A Candidate Elimination Approach to Rule Learning](https://ijcai.org/proceedings/1977/68), §3.2.1, pp. 309–310, and Klayman and Ha (1987), [Confirmation, Disconfirmation, and Information in Hypothesis Testing](https://doi.org/10.1037/0033-295X.94.2.211), pp. 216–219, Tables 1–2.
```

**REPLACE — `Exhaustion, noisy rejection, and representational adequacy.`** Adds the distinction between a high apparent failure rate and evidence of an avoidable error, retaining the original point about an exhausted candidate space.

```markdown
**Exhaustion, noisy rejection, and representational adequacy.** When exact consistency-based elimination exhausts a defined candidate space, the combined constraints cannot be satisfied within that space; this can reveal erroneous evidence or an inadequate candidate language without identifying which is responsible. When even the best attainable rule makes errors, tolerating some test failures can protect viable candidates at the cost of slower discrimination, and the informativeness of failures depends on how much their probability exceeds the irreducible error rate. See Mitchell (1977), [Version Spaces: A Candidate Elimination Approach to Rule Learning](https://ijcai.org/proceedings/1977/68), §3.1, p. 309, and Klayman and Ha (1987), [Confirmation, Disconfirmation, and Information in Hypothesis Testing](https://doi.org/10.1037/0033-295X.94.2.211), pp. 219–220 and Appendix, p. 228.
```

**REPLACE — `Integrity of selection criteria.`** Distinguishes genuine confirmation bias from appropriate positive testing and preserves the concern with suppression of inconvenient evidence.

```markdown
**Integrity of selection criteria.** Exclusion can reinforce a preferred conclusion rather than test it when inconvenient observations are suppressed or discriminating tests are overlooked. The value of a test depends on which alternatives its possible outcomes exclude, not whether it examines cases expected to be positive or negative: distinguish rejecting hypotheses by evidence from rejecting evidence by hypothesis. See Wason (1960), [On the Failure to Eliminate Hypotheses in a Conceptual Task](https://doi.org/10.1080/17470216008416717), Klayman and Ha (1987), [Confirmation, Disconfirmation, and Information in Hypothesis Testing](https://doi.org/10.1037/0033-295X.94.2.211), pp. 213–220, Taleb (2012), Chapter 24, pp. 416–419, and [Ioannidis (2005)](https://doi.org/10.1371/journal.pmed.0020124).
```

**ADD — after `Integrity of selection criteria.`** Introduces the distinct failure mode in which implementing a selection rule prevents its errors from becoming observable. It applies beyond hypothesis testing to practical selectors.

```markdown
**Selection-induced feedback blind spots.** When outcomes are observed only for accepted candidates, mistaken rejections may remain undetected, allowing selection criteria to become excessively restrictive; exclusion can also change the outcomes that would otherwise have been observed. Where feasible and safe, independent evaluation of rejected alternatives or limited exploratory exceptions can help expose these errors, at the cost of additional testing and potentially reduced short-term performance. See Einhorn and Hogarth (1978), [Confidence in Judgment: Persistence of the Illusion of Validity](https://doi.org/10.1037/0033-295X.85.5.395), and Klayman and Ha (1987), [Confirmation, Disconfirmation, and Information in Hypothesis Testing](https://doi.org/10.1037/0033-295X.94.2.211), pp. 222–223.
```

### Editorial summary

| Section | ADD | REPLACE |
|---|---:|---:|
| Scientific method and epistemology | 0 | 1 |
| Principles and limitations | 1 | 3 |
| **Total** | **1** | **4** |

No changes to the working definition, common pattern, related ideas and boundaries, or foundational further reading are necessary. The definition already accommodates positive operations and excludes mere negation. Focusing and win-stay, lose-shift are legitimate examples, but already covered by candidate elimination, identification by elimination, and error elimination. The four-card task, biased interviewing, and contingency judgments illustrate test design and failure modes rather than requiring separate entries. The article is best cited at the relevant principles instead of extending the small cross-domain foundational bibliography. No mergers or deletions are proposed.

## Research directions

1. **Map the efficiency of elimination over task structure.** Generate finite domains with controlled $t$, $h$, overlap, feedback error, and within-stratum sampling costs. Compare positive hypothesis tests, negative hypothesis tests, positive/negative target tests, and adaptive combinations. Measure time to valid exclusion, erroneous exclusions, posterior calibration, and total cost. Check the exact base-rate predictions before extending them to heterogeneous tests.
2. **Distinguish incumbent falsification from global search efficiency.** In a known version space, compare a policy maximizing the chance of refuting a current hypothesis with one maximizing expected candidate-set reduction, expected entropy reduction, or decision utility. A test that often defeats an incumbent may leave nearly all other hypotheses unresolved. This is an extension of the authors' Figure 6 research agenda and a direct bridge to Mitchell's candidate elimination.
3. **Model feedback censorship.** Simulate a repeated acceptance threshold where outcomes are observed only for selected cases and, separately, where selection itself changes outcomes. Compare fixed thresholds with periodic audits, bounded randomized exploration, and reversible exclusion where ethically permissible. Track false rejection, false acceptance, opportunity costs, and long-run calibration. Test whether stricter rejection creates apparent improvement while reducing true performance.
4. **Investigate the cost of cognitive selection.** Reproduce a finite concept-identification task and manipulate explicit candidate lists, external memory, time pressure, and the relative costs of false acceptance/rejection. Test the authors' proposal that default positive testing becomes more prevalent when task-specific information is scarce or cognitive demands are high. A separate manipulation of complementary labels can evaluate the DAX/MED finding without assuming it generalizes.
5. **Compare information measures under noise.** Verify the appendix formulas using coherent subjective probabilities, then compare absolute posterior change, log-odds change, expected information gain and decision utility for tests with unequal irreducible error. Evaluate thresholds for actual exclusion rather than treating belief revision as exclusion itself. Test whether evidence of failure relative to a baseline predicts useful elimination better than raw failure frequency.

## References

The primary article is the only work reviewed in full here. The following are linked antecedents and follow-up reading leads, identified in the paper or the existing catalogue; their detailed claims have not been independently assessed in this review.

- Klayman, J., & Ha, Y.-W. (1987). [Confirmation, disconfirmation, and information in hypothesis testing](https://doi.org/10.1037/0033-295X.94.2.211). *Psychological Review*, 94(2), 211–228.
- Bruner, J. S., Goodnow, J. J., & Austin, G. A. (1956). [*A Study of Thinking*](https://works.www.wellcomecollection.org/works/hky8k63j). New York: Wiley. Antecedent of the concept-identification and focusing strategies.
- Wason, P. C. (1960). [On the failure to eliminate hypotheses in a conceptual task](https://doi.org/10.1080/17470216008416717). *Quarterly Journal of Experimental Psychology*, 12, 129–140. The foundational 2-4-6 experiment.
- Popper, K. R. (1959). [*The Logic of Scientific Discovery*](https://en.wikipedia.org/wiki/The_Logic_of_Scientific_Discovery). New York: Basic Books. Philosophical basis of falsification.
- Platt, J. R. (1964). [Strong inference](https://doi.org/10.1126/science.146.3642.347). *Science*, 146, 347–353. Alternative hypotheses and discriminating experiments.
- Einhorn, H. J., & Hogarth, R. M. (1978). [Confidence in judgment: Persistence of the illusion of validity](https://doi.org/10.1037/0033-295X.85.5.395). *Psychological Review*, 85, 395–416. Especially important for biased outcome feedback and learning from selection. The supplied article's bibliography appears to give the first page as 396; the public bibliographic record gives 395.
- Tweney, R. D., et al. (1980). [Strategies of rule discovery in an inference task](https://doi.org/10.1080/00335558008248237). *Quarterly Journal of Experimental Psychology*, 32, 109–123. Complementary DAX/MED rule presentation (discussed on p. 213): subjects tested both labeled categories positively, increasing success despite performing fewer explicitly negative tests.
- Trope, Y., & Bassok, M. (1982). [Confirmatory and diagnosing strategies in social information gathering](https://doi.org/10.1037/0022-3514.43.1.22). *Journal of Personality and Social Psychology*, 43, 22–34. Diagnosticity and social tests.
- Mitchell, T. M. (1977). [Version spaces: A candidate elimination approach to rule learning](https://ijcai.org/proceedings/1977/68). IJCAI, 305–310. Existing catalogue connection, not cited by Klayman and Ha.
- Ashby, W. R. (1960). [*Design for a Brain: The Origin of Adaptive Behaviour*](https://doi.org/10.1007/978-94-015-1320-3), revised second edition. Existing catalogue connection to selective adaptation and feedback, not a cited influence in this paper.

