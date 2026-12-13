# Price (1995) — The Nature of Selection

## Source

Price, George R. (1995). [The Nature of Selection](https://doi.org/10.1006/jtbi.1995.0149). *Journal of Theoretical Biology*, 175(3), 389–396. Published August 7, 1995. [PubMed record](https://pubmed.ncbi.nlm.nih.gov/7475082/). Written circa 1971 and published posthumously. The supplied PDF is the original English-language journal article; no translator or separate edition is indicated.


## Overview

Price proposes a general, non-intentional definition of selection capable of unifying ordinary subset selection with Darwinian processes in which the resulting entities can differ from, and outnumber, their predecessors. Drawing on the history of information theory, he argues that a sufficiently general concept must precede a mathematical science of selection.

The paper is more foundational to the project's conceptual architecture than to its inventory of independent mechanisms. It supplies a common representation of differential contribution, distinguishes selection from changes within contributions and redistribution, and identifies the dependence of sustained selection on variation. It also exposes a limit of any theory that identifies negative selection solely with a final distribution: the same normalized population can result from removal, differential amplification, or mixtures of the two.

Price is developing a theory of selection broadly, not advocating negative selection or establishing its superiority. Our narrower research problem is to characterize when and how exclusion itself produces a useful outcome, and when it is advantageous relative to other operations. Price supplies a mathematical parent framework and a methodological precedent for that investigation.

## Relevant ideas

### 1. Selection as a general interdisciplinary research program (p. 389)

Price's opening examples range across psychology, recrystallization, paleontology and archaeology, linguistic change, political history, competition among firms and products, and experimental discrimination among scientific hypotheses. The common idea is differential representation rather than any common physical apparatus or conscious act of choosing.

Several examples already satisfy the catalogue's inclusion criterion when the particular exclusion is specified: experimental rejection of hypotheses, the disappearance of economically unsustainable firms, and preferential dissolution of imperfect crystals. Other examples are only sketches. Linguistic change and political expansion may involve constructive growth or differential replication as much as exclusion; the paper provides no detailed evidence establishing a specifically negative mechanism in those domains.

Price uses Hartley's operational definition of information as a precedent for defining selection independently of subjective preference. His aim is not to explain all decisions but to isolate a transformation that can be studied whether its cause is intentional or natural. This offers a valuable strategy for the project: define the operation first, then distinguish its implementation, purpose, and consequences.

A difference from our framework matters. Price intentionally abstracts away decision making; a theory of negative selection as a methodology must restore that layer when analyzing the cost, reliability, availability, and informativeness of rejection criteria. An agent's knowledge of an unacceptable alternative need not be symmetric with its knowledge of an optimal alternative. This epistemic asymmetry is a research question for our project, not a result Price establishes.

### 2. Unifying subset selection and Darwinian selection (pp. 390–392, Figs. 1–4)

Figure 1 contrasts choosing apples from a set with biological reproduction. Ordinary selection yields a subset; biological selection can generate new entities, with multiple parents contributing to offspring. Price represents both through matched pre- and post-selection packages. Figure 2 uses transfers of solution at different concentrations to build the abstraction. Figure 3 shows the liquid example, apples, and Mussorgsky's musical treatment of pictures in the same representational pattern. Figure 4 supplies the general model.

Let each initial package have amount $w_i>0$ and property $x_i$, with corresponding output amount $w'_i\geq 0$ and property $x'_i$ where defined. Price defines the selection coefficient

$$
s_i=\frac{w'_i}{w_i}.
$$

A package may have zero output, retain part or all of its amount, or produce more than its initial amount. Its property may also change. Empty packages preserve correspondence when a candidate contributes nothing to the output. This device is bookkeeping, not a claim that rejected entities physically survive.

Price's definition on p. 392 requires the output amounts, or a function such as the selection coefficients, to be nonrandomly associated with the initial property of interest. He permits correspondence through material identity, derivation, replication, or another sufficiently close relation. Selection need not conserve the identities or types of entities.

**Contribution to negative selection.** Hard exclusion is represented by $s_i=0$, and graded reduction of contribution can be represented by coefficients below an appropriate no-suppression baseline. For literal retention of an existing amount the baseline is one. In reproduction or a growing system, the relevant comparison may instead be the contribution that would have occurred without the exclusionary pressure. Suppression can coexist with net growth. Price's model is broader than our inclusion criterion: a zero output can be merely the complement of an affirmative choice, and a small relative coefficient can result from competitors' amplification rather than actual suppression.

The catalogue's existing definition correctly allows exclusion without net contraction. Price gives that qualification a formal representation but does not show that all negative selection can be reduced to population reweighting. Removal of a network edge, an inhibitor, or a program statement can change the relations and properties of the remaining system; the system-level outcome must also be represented.

### 3. Differential retention and the covariance identity (pp. 391–392, 394)

The liquid example begins with different amounts and concentrations. Taking different fractions changes the weighted mean concentration. Price initially motivates covariance as a measure of selection, then introduces fractional contribution as the more general quantity. On p. 394, equation (1) relates a complicated expression for change under a quadratic fitness function in O'Donald (1969) to a compact covariance expression. He emphasizes that the covariance relation is exact, not a linear approximation based on regression.

The full weighted decomposition below is our algebraic reconstruction from the package model and the covariance framework to which Price refers (1970, 1972), not an equation printed in this general form in the 1995 article.

Define initial weights $p_i=w_i/\sum_j w_j$, expectations with respect to these weights, and $\bar{s}=E_p[s]>0$. Then $p'_i=p_i s_i/\bar{s}$. For a weighted mean $X=E_p[x]$,

$$
\begin{aligned}
X'-X
&=\frac{E_p[sx']}{\bar{s}}-E_p[x]\\
&=\frac{\operatorname{Cov}_p(s,x)}{\bar{s}}
+\frac{E_p[s(x'-x)]}{\bar{s}}.
\end{aligned}
$$

The second term is interpreted as zero for zero-contribution packages; no post-selection property need be assigned to an absent contribution. The first term measures compositional change holding initial properties fixed; the second accounts for property change within contributions. These are accounting components, not automatically independent causal effects. A different mapping or unit of analysis can change the partition.

For unchanged retained members and binary retention $r_i\in\{0,1\}$, let $d_i=1-r_i$ indicate rejection. The result becomes

$$
\Delta X=\frac{\operatorname{Cov}_p(r,x)}{E_p[r]}
=-\frac{\operatorname{Cov}_p(d,x)}{1-E_p[d]}.
$$

For rejection fraction $q=E_p[d]$ with $0<q<1$, this is equivalently

$$
\Delta X=\frac{q}{1-q}(X-X_{\mathrm{rejected}}).
$$

Thus eliminating a large fraction is not intrinsically beneficial; the property distribution of those eliminated determines the change. With unequal initial amounts these are weighted quantities, and the retained fraction is a fraction of the chosen amount, not necessarily a fraction of individuals. If everything is rejected, a survivor mean is undefined.

An illustrative calculation (ours): for equally weighted candidates with values $1,2,3,4$, rejecting 1 raises the mean from 2.5 to 3, whereas rejecting 4 reduces it to 2. Both have identical rejection costs in candidate count but opposite effects. Rejecting 1 and 4 leaves the mean unchanged while changing the distribution. Zero covariance for one measured property therefore need not imply absence of selection: nonrandom dependence can be nonlinear or affect other properties, and realized finite-sample covariance may also arise by chance.

The existing catalogue already contains the binary specialization from Price (1970). The 1995 paper contributes the explicit package interpretation, continuous amounts, property-space representation, and the distinction between primary and associated properties. These warrant strengthening that principle rather than duplicating it.

### 4. Selection and redistribution in a multistage process (pp. 392–394, Fig. 5)

The poultry example separates six parents, their successful gametes grouped by parent, nine newly conceived offspring, and seven surviving offspring. Price avoids the tangled many-to-many parent–offspring mapping by inserting corresponding packages and an intermediate redistribution operation. The grouping of successful gametes is an analytical construct, not necessarily a simultaneously existing physical population.

| Stage | Copies of allele G | Total gene copies | Frequency |
|---|---:|---:|---:|
| Parents | 7 | 12 | 0.5833 |
| Successful gametes grouped by parent | 9 | 18 | 0.5000 |
| Conceived offspring | 9 | 18 | 0.5000 |
| Surviving offspring | 6 | 14 | 0.4286 |

The first transition reflects differential reproductive contribution, and includes one parent with zero successful gametes. The second redistributes the same genetic material into newly conceived individuals, preserving total gene counts. The third is explicit viability selection: offspring 3 and 9 fail to hatch, removing three copies of G and one copy of the other allele. The allele declines at both selection stages.

A further calculation from Fig. 5 confirms the decomposition. Parent G frequencies are $(1/2,1,0,1,1/2,1/2)$, and successful gamete counts are $(2,4,4,0,5,3)$. Applying the contribution weights to parental frequencies yields 9 expected G copies in the 18 gametes. Parent 5's three G copies rather than 2.5 and parent 6's one rather than 1.5 cancel in the aggregate. Thus the first-stage property-change term is zero for G frequency in this constructed example, even though individual package properties change. The first-stage compositional change is $-1/12$; the final survival stage is $-1/14$. The total change is $-13/84$. This check is our derivation, not a table or calculation supplied in this form by Price.

**Interpretation.** The survival stage unambiguously meets the catalogue's criterion. The reproductive stage contains differential contribution and a zero contributor, but the net frequency change alone does not establish how much was caused by active suppression rather than amplification. The redistribution stage is not exclusion and does not change the aggregate allele frequency; it does change the grouping of alleles into individuals and can thereby alter the distribution of genotypes and the possibilities for subsequent selection.

This is a particularly productive framework for comparing mixed procedures: generation, transformation, selective removal, replication, regrouping, and subsequent selection should be treated as distinct operations, not assigned wholesale to negative selection. Regrouping can be irrelevant for an additive aggregate while crucial for later interactions. Similar distinctions matter for population-based algorithms, experimental screening, recombination of ideas, and component-level versus whole-system design.

### 5. Direct criteria, associated properties, and multiple dimensions (pp. 394–395)

Price distinguishes a property that directly influences selection from a property affected because it is associated with the direct criterion. A prospector recognizes gold through appearance; the silver content of chosen samples can change because gold and silver occur together. He also permits composite properties and simultaneous selection on multiple properties.

The analogy to negative selection is immediate but requires changing the operational direction: a filter that rejects one property can unintentionally remove candidates valuable on another. A veto on cost may change robustness; a diagnostic exclusion rule may shift the distribution of unrelated clinical characteristics; removing model components by magnitude may also reduce useful diversity. These are illustrative extensions, not cases studied by Price.

The criterion, the measured outcome, and the actual cause of differential contribution should be separately recorded. Covariance between retention and an outcome does not establish direct discrimination on that outcome. A proxy criterion can be effective, fail through distribution shift, or produce a trade-off. In a vector representation, componentwise covariances describe changes in measured means but need not resolve competing objectives or interactions.

The catalogue already recognizes collateral deterioration and proxy limitations. The explicit primary-versus-associated distinction strengthens the covariance entry rather than requiring another standalone principle.

### 6. Negative selection, positive selection, and representational non-identifiability (pp. 390–392, 394)

Price's apple and book examples show that ordinary affirmative choice can be recorded as zeros for unselected candidates. His musical example maps selected pictures to compositions of differing lengths, even though the output is a different medium. Neither example necessarily constitutes a negative-selection methodology under our razor. The selected objects can be identified affirmatively; no substantive rejection procedure is demonstrated.

A formal consequence of the package model is that replacing every coefficient $s_i$ by $c s_i$ for any $c>0$ leaves the normalized output weights unchanged. Consider an initial population containing one A and one B, with unchanged properties:

| Process | Contributions A, B | Final fraction A |
|---|---:|---:|
| Preferential amplification of A | 2, 1 | 2/3 |
| Suppression of B | 1, 1/2 | 2/3 |

The second row uses divisible amounts or expected contributions. The two processes have the same normalized outcome but different total amounts and different operations. Even observing absolute amounts may not identify the counterfactual contributions in a system with simultaneous generation and suppression.

**Original synthesis:** A theory of negative selection requires an operational criterion additional to Price's statistical characterization. It should specify what was suppressed or excluded, relative to what baseline, through which causal operation, and what result depended on that exclusion. For deliberate methods, it should additionally distinguish the information and tests needed to reject candidates from those needed to identify or construct desired candidates.

This does not imply that a uniquely negative decomposition exists for every mechanism. In some systems, resource limitation couples the survival of one variant to the amplification of another. A physically or computationally meaningful intervention may be required to distinguish competing explanations. When no such distinction is available, describe the process as differential selection and leave its negative component unresolved.

### 7. Differential preservation and biased evidence (p. 389)

Price notes that preservation in paleontology and archaeology favors durable objects, including stone, pottery, and teeth. This is an example of non-intentional differential retention: material less able to survive post-depositional processes can disappear before observation. Price gives no empirical dataset or detailed taphonomic model.

The distinction between selection in the original population and selection in the process that produces the observed record is theoretically important. A fossil collection, historical archive, or accepted-only dataset may reflect filters on evidence rather than a process that improved the underlying population. A schematic observation model would be $p_i^{\mathrm{obs}}\propto p_i a_i$, with $a_i$ the probability that the item survives and is observed. If $a_i$ is unknown, the original distribution is generally not identifiable from the surviving record alone. This is our extension of the package representation.

Although selective physical loss can meet the general definition, a biased sample is a consequence of filtering, not proof of a successful negative-selection method. The catalogue already names survivorship bias but does not distinguish the observation process from selection in the object of inquiry as explicitly. A compact boundary entry is warranted.

### 8. Chemical purification through coupled dissolution and growth (p. 389)

Price's recrystallization example describes preferential dissolution of impure or irregular crystals and growth of pure, well-formed crystals under the stated equilibrium conditions. The process combines selective loss and constructive growth. It is relevant insofar as actual differential dissolution contributes to purification; mere preferential formation of crystals is not sufficient for classification as negative selection.

This is not a general empirical claim about all recrystallization. Solubility, phase behavior, kinetics, and operating conditions determine whether purification or co-crystallization occurs. Price's introductory sketch is a useful independent recognition of a mixed mechanism, not a chemical study demonstrating its performance. The existing purification entry is the appropriate place to incorporate it.

### 9. Information theory and selection from a possibility space (pp. 389, 392, 394)

Price presents Hartley's and Shannon's treatment of symbol selection as a special case of his wider concept. His book-selection example has one surviving package and many empty ones. Probabilities can also serve as amounts in the model. The analogy motivates the search for a general theory of selection, not an identity between selection, information, and purposeful elimination.

For a uniform finite possibility space of size $N$, a reliable exclusion leaving $M>0$ equally plausible alternatives reduces Hartley uncertainty by $\log_2(N/M)$ bits. With nonuniform priors, the posterior support size alone cannot characterize information gain. More importantly, uncertainty reduction is not equivalent to progress: a false veto can remove the correct answer, and an arbitrary reduction can destroy useful diversity. The calculation is our extension, not a result established in the paper.

The existing identification-by-elimination, discriminatory power, version spaces, and positive–negative representational duality entries already cover the operational ideas. Information-theoretic analysis belongs in the formal investigation until its advantages over existing measures are established.

### 10. Property spaces and abstract computational experiments (pp. 395–396, Fig. 6)

Price advocates learning from the complexities of biological selection but studying generalized systems mathematically. Figure 6 gives three elementary models: (a) repeated alternation of property change and selection, (b) property change on a discrete lattice without selection, and (c) a reproduction-like transformation involving both increased contribution and property change.

In Fig. 6(a), fifteen individuals spread in two-dimensional property space. Most are then assigned zero contribution, while five individuals in a favored region produce two or three copies each. Repetition produces a displaced cluster. This is a mixed hard-exclusion and amplification model, not a simulation of pure subtraction. No computational results, measured trajectories, or statistical comparisons are reported. The diagram is conceptual.

For the project, a useful abstraction is a state space, a generator of candidate variations, a test or pressure, a contribution or rejection operator, and a rule for retaining or constructing subsequent states. A study could compare hard vetoes, graded suppression, affirmative selection, and uniform sampling under identical generation and evaluation resources. The key is to vary their information requirements or causal mechanisms rather than merely rename a mathematically identical ranking rule.

Price's lattice model also suggests controlling how alternatives can be generated. Continuous perturbations, discrete moves, and recombination create different accessibility structures. Equal amounts of diversity need not offer equally useful opportunities for selection.

### 11. Selection, variation, and entropy (p. 396)

Price argues that selection depends on variation, often consumes it, and can require continuing variation production in multistage systems. He conjectures that the balance between variation production and selective intensity influences the creation and maintenance of order. He notes low allelic variance near fixation and proposes investigating selection in relation to entropy. Finally, following a question raised by Hamilton, he asks whether different types of variation with comparable thermodynamic resources have different capacities to sustain selection.

There is a significant qualification. Selection requires a relevant distinction among alternatives (or an associated property) for systematic differential contribution, but it need not always reduce a particular measure of variation. Consider equally weighted values $0,1,2$. Rejecting only the middle value raises variance from $2/3$ to $1$, while reducing support size from three to two. This is our counterexample to an unqualified reading of Price's variance-reduction statement. Selection can also maintain variation through frequency-dependent processes; this paper does not develop such models.

One must distinguish support size, diversity of types, variance of traits, information-theoretic entropy, and thermodynamic entropy. They are not interchangeable. In a finite fixed candidate space, repeated exact exclusion cannot enlarge the surviving set; nevertheless its statistical variance can rise. In a generative system, even support size can increase across complete cycles.

**Project contribution:** For open-ended iterative negative selection, relevant and accessible novelty is a renewable resource; exhaustion can prevent further progress. But generating variation can also disrupt retained successes, increase evaluation costs, or introduce new hazards. Static elimination tasks such as a finite sieve do not require renewed variation, and no universal selection–entropy law follows from Price's sketches. The project should investigate the balance between exclusion, novelty, and the preservation of partial successes, rather than promote a blanket rule favoring either diversity or elimination.

## Key quotations

The following brief quotations were transcribed from the supplied pages and rechecked against their wording. Original spelling is retained. Context and interpretations are separate from the quotations.

| Quotation | Location | Significance |
|---|---|---|
| “selection theory” is a theory waiting to be born | p. 389, Introduction | Establishes the general-theory ambition, rather than a genetics-only project. |
| “act or process of transformation” | p. 390, Concepts of Selection | Defines the object of study independently of the decision process that produces it. |
| “empty package” | p. 392, Unification of Selection Concepts | Represents excluded candidates without losing the pre/post correspondence. |
| “random selection” is not selection | p. 392, A General Model for Selection | Makes discriminating association central; random deletion is not itself evidence of criterion-directed selection. |
| “primary criterion of selection” | p. 394, Use of the General Selection Model | Distinguishes the direct discriminator from associated outcomes. |
| “abstract, generalized selection systems” | p. 395, Developing ‘Selection Theory’ | Supports the use of deliberately simplified cross-disciplinary models. |
| “Selection requires variation and acts to reduce variation” | p. 396, Developing ‘Selection Theory’, problem (i) | Identifies the variation–selection tension, but requires qualification regarding the measure and type of selection. |

## Synthesis

### A nested framework, not competing definitions

Price's general selection concept is an appropriate mathematical parent framework for our research. The catalogue's razor is a narrower operational and causal criterion. Neither the sign of a covariance, the existence of unselected alternatives, nor a reduced final population is sufficient to establish that negative selection did substantive work.

A useful candidate structure for later synthesis is:

| Analytical layer | Question |
|---|---|
| Representation | What entities, amounts, properties, and pre/post correspondences are being considered? |
| Operation | What is excluded, suppressed, amplified, transformed, or redistributed? |
| Criterion | What discriminates among candidates, directly or indirectly? |
| Information | What evidence suffices for rejection, compared with affirmative choice or construction? |
| Consequence | What changes in composition, performance, feasibility, knowledge, or risk? |
| Comparative advantage | Under what conditions does the operation outperform a relevant alternative after costs and errors? |

The first layer is especially well supported by Price. The remaining layers express the project's proposed research agenda, not a taxonomy demonstrated in the article. Selection coefficients are useful observations at the first and fifth layers but cannot substitute for evidence at the second, third, or sixth.

### Connections to the existing research program

- **Campbell and Popper:** variation, selection, retention, and rejection of errors form a sequential process. Price clarifies why surviving candidates and changes made to them should be represented separately. Campbell and Popper supply epistemic interpretations that Price intentionally abstracts from.
- **Ashby:** ultrastability selects behavioral configurations when essential variables violate limits; preserving partial successes and insulating previously adapted subsystems can determine whether variation aids cumulative adaptation or destroys it.
- **Aubin and Mitchell:** a viability kernel or version space may shrink through exact exclusion without requiring a scalar score. The support or admissibility of a set may be a more appropriate outcome than a mean property.
- **Tversky and Esponda et al.:** selection outcomes may admit equivalent positive and negative representations. Price's scaling ambiguity provides an analogous but distinct non-identifiability at the level of differential contributions. Equivalence of outcome does not establish equivalence of operation or cost.
- **Bolon et al. and Zeller–Hildebrandt:** competitor suppression and component removal change system states and interactions. A population mean cannot by itself capture the relevant counterfactuals or the preservation of a target function.
- **Taleb:** differential survival can change population robustness without changing any surviving member. Price formalizes this distinction and separates it from transformation. His theory does not imply that differential survival is always beneficial or that individual harm is justified by population improvement.

These connections use the supplied catalogue's summaries and citations as the current project context. They are comparative interpretations, not claims that Price read or anticipated all these works, nor independent re-reviews of them.

### A candidate contribution razor for future synthesis

The project should prioritize claims that explain an advantage, cost, limitation, or distinctive behavior attributable to an identifiable exclusionary operation, relative to a meaningful alternative. A result that applies identically to every selection rule may be valuable foundational material, but is not by itself a distinctive theory of negative selection. This is a proposed research heuristic, not a replacement for the catalogue's inclusion criterion.

The distinction is useful even when positive and negative procedures have identical feasible sets. Differences in required information, criterion description length, evaluation order, construction effort, reversibility, exposure to harm, or failure modes can make the procedures meaningfully different. In the absence of such differences, claiming superiority based on a negative label is vacuous.

## Limitations and boundaries

1. **Not a completed theory.** Price provides a general representation and research problems. Frank's editorial note explicitly states that the general theory was not completed. There are no controlled experiments or comparative measurements in the article.
2. **Exact accounting is not prediction.** The covariance decomposition holds under the specified representation, but does not give the selection coefficients, property transformations, or causal dependencies needed to predict new cases.
3. **General selection is not negative selection.** The book choice, symbol selection, musical adaptation, and reproductive growth examples do not establish that rejection performs substantive work. Negative covariance is not a synonym for an exclusionary mechanism.
4. **The correspondence assumption requires care.** Very broad notions of correspondence risk retrospectively fitting almost any process. Mechanistically justified mappings and an independently specified amount and property are needed. Relational systems and genuinely new alternatives may require extensions beyond one-to-one bookkeeping.
5. **Random deletion and realized association.** Price excludes random selection in his technical usage, although random sampling is conventionally called selection in other fields. A finite random sample may produce an apparent covariance, and stochastic rules can still be discriminating in expectation. The project should require evidence of the discriminating pressure, not infer it from an observed shift alone.
6. **Variation and entropy are not interchangeable.** Price's broad suggestion that selection reduces variation is not universally true; direction, measure, frequency dependence, and generation process matter. His proposed connection to thermodynamic entropy remains a research question.
7. **No objective-independent improvement.** The paper's framework can describe loss of desirable variants, biased observations, and destructive selection just as readily as useful elimination. Independent outcome criteria and the costs of rejected alternatives remain essential.
8. **Historical scope.** Price's claims about the absence of a general theory and disappointing simulations describe the circumstances around 1971, not the state of research today. No exhaustive priority claim or modern literature survey is attempted here.

## Contributions to the catalogue

Six targeted changes are proposed below, grouped in the order of the existing catalogue. The working definition, common pattern, contents, and further reading can remain unchanged. Price is already in the foundational reading list, and its definition already allows mixed mechanisms and excludes mere complements of retention. No existing entry is proposed for deletion or merger.

### Chemistry

**REPLACE — Purification by depletion.**

Price independently identifies differential dissolution as a selection process coupled to constructive growth. Include this example within the existing purification mechanism rather than introducing a redundant entry; the equilibrium qualification avoids treating every recrystallization as negative selection.

```markdown
**Purification by depletion.** Remove impurities or interfering substances from a mixture using selective extraction, filtration, adsorption, or related separation techniques, leaving a purified fraction; examples range from laboratory purification to the clarification of stocks in cooking. Recrystallization can combine preferential dissolution of impure or irregular crystals with the growth of purer crystals under suitable equilibrium conditions. See [chemical purification](https://en.wikipedia.org/wiki/List_of_purification_methods_in_chemistry) and Price (1995), [The Nature of Selection](https://doi.org/10.1006/jtbi.1995.0149), p. 389.
```

### Related ideas and boundaries

**REPLACE — Positive selection (biology and optimization):**

The existing entry addresses complementary descriptions of a chosen set but not the ambiguity between actual suppression and differential amplification. Price's model supports explicitly separating operational mechanisms from relative representation; the baseline qualification is our inference from his model.

```markdown
**Positive selection (biology and optimization):** retaining the best by a positive score can be mathematically equivalent to discarding the worst, and preferential amplification of some variants can produce the same relative frequencies as suppression of others. The distinction of interest is whether rejection criteria or selective removal do substantive work, potentially without fully specifying the preferred outcome; relative representation alone does not establish suppression without a meaningful baseline and evidence of the underlying mechanism. See Price (1995), [The Nature of Selection](https://doi.org/10.1006/jtbi.1995.0149), pp. 391–394, Figs. 3–5.
```

**REPLACE — Selection versus adaptation:**

Preserve the stress-test example and the existing Price (1970) reference while adding the analytical role of redistribution and the dependency on chosen correspondences. This guards against attributing every change in a mixed process to elimination.

```markdown
**Selection versus adaptation:** a stress test can increase the mean robustness of a surviving cohort by eliminating weaker members, without strengthening any survivor. The Price equation separates changes due to differential representation from changes in the characteristics of contributions, while a separate redistribution step can regroup contributions without changing an aggregate property; the distinction depends on the chosen unit and pre/post correspondence. See Taleb (2012), Chapter 4, p. 76; Price (1970), [Selection and Covariance](https://doi.org/10.1038/227520a0), p. 520, equation (4); and Price (1995), [The Nature of Selection](https://doi.org/10.1006/jtbi.1995.0149), pp. 391–394, Figs. 4–5.
```

**ADD — Differential preservation and observation bias.** Insert immediately after **Lindy effect and survival over time:** (before **Schopenhauer on happiness:**).

Differential preservation is actual selective loss in an observation process, but should not be confused with successful adaptation in the original population. This entry is placed among boundaries because its primary contribution is an epistemic warning, not a new design or search method.

```markdown
**Differential preservation and observation bias:** selective loss before observation can distort the apparent composition of a population, as when durable materials are disproportionately represented in archaeological or fossil records. Distinguish selection in the original population from selection in the process producing the observed evidence; surviving records need not faithfully represent the original alternatives or indicate improvement. See Price (1995), [The Nature of Selection](https://doi.org/10.1006/jtbi.1995.0149), p. 389.
```

### Principles and limitations

**REPLACE — Covariance of rejection and population change.**

Preserve the binary-retention result, generalize it to differential contribution, and distinguish direct criteria from associated properties. Specify the positive-retained-amount condition and distinguish retention of amounts from retention of members.

```markdown
**Covariance of rejection and population change.** For unchanged retained members and a nonempty retained population, the shift in a population mean is the covariance between binary retention and the measured attribute divided by the retained fraction (weighted by initial amounts where appropriate); more generally, differential contribution replaces binary retention in this expression when properties remain unchanged. Zero covariance means no net change in that mean due to selection, not necessarily an absence of selection, and selection on a primary criterion can indirectly improve or degrade associated properties. See Price (1970), [Selection and Covariance](https://doi.org/10.1038/227520a0), p. 520, equations (1) and (4), and Price (1995), [The Nature of Selection](https://doi.org/10.1006/jtbi.1995.0149), pp. 391–395.
```

**ADD — Variation renewal and selection.** Insert immediately after **Timing and intensity of selection.** (before **Local rejection versus global destruction.**).

The catalogue acknowledges adequate variation but does not explicitly state the dynamic balance between the exhaustion of useful alternatives and the disruption caused by generating replacements. Price's formulation supplies a starting point; the qualifications concerning finite searches and different measures of diversity are our critical extensions.

```markdown
**Variation renewal and selection.** In open-ended iterative processes, selective exclusion can exhaust useful alternatives, requiring new variation to sustain progress; generating variation can also disrupt retained successes or introduce new failures, so the balance depends on the structure of variation and the intensity of selection. Exclusion need not reduce every measure of diversity, and finite elimination tasks need not generate further alternatives. See Price (1995), [The Nature of Selection](https://doi.org/10.1006/jtbi.1995.0149), pp. 395–396, Fig. 6.
```

### Editorial summary

| Catalogue section | ADD | REPLACE |
|---|---:|---:|
| Chemistry | 0 | 1 |
| Related ideas and boundaries | 1 | 2 |
| Principles and limitations | 1 | 1 |
| **Total** | **2** | **4** |

No independent entry is proposed for general selection, the Price equation, the information-theoretic interpretation, random choice, musical composition, or political and linguistic change. General selection is the parent concept; the covariance principle already exists; information-theoretic efficiency requires further development; random deletion fails the discriminating-criterion requirement; and the remaining examples lack a demonstrated exclusionary mechanism or duplicate existing entries. The poultry example supports the existing purifying selection entry without materially changing its mechanism. The present working definition and common pattern already accommodate the important refinements, so no changes to those sections are warranted.

## Research directions

### 1. Operational identifiability of negative selection

**Question:** When can an observed distribution change be attributed to exclusion rather than amplification or transformation?

Construct paired generative models yielding identical final proportions through different operations. Compare observations of final proportions, absolute amounts, intermediate contributions, and counterfactual interventions. Test whether each additional measurement identifies the exclusionary component. Vary baseline growth, measurement error, and resource coupling. An initial hypothesis is that intermediate process data and intervention-specific baselines matter more than additional samples of the final normalized distribution. The hypothesis fails wherever those data are sufficient for neither mechanism, or where known constraints already identify it from endpoint data.

### 2. Comparative efficiency under asymmetric knowledge

**Question:** When is excluding unacceptable alternatives cheaper or more reliable than identifying the best one?

Generate candidate spaces with separate observable disqualifiers and latent utility. Compare negative vetoes followed by a common final choice rule, direct positive ranking, mixed procedures, and random screening with matched evaluation budgets. Vary prevalence, test reliability, criterion cost, and overlap among disqualifiers. Measure valid-solution recovery, regret, false exclusion, evaluation cost, and the fraction of the search space actually explored. Negative selection should only be credited with a distinctive advantage when the rejection operation, rather than a superior information budget, accounts for the difference.

### 3. Selection intensity and variation renewal

**Question:** Does an intermediate balance of exploration and rejection maximize cumulative improvement under a fixed budget?

Implement a version of Fig. 6(a) with discrete or continuous property spaces. Independently control generation rate, mutation or perturbation size, fraction rejected, reproduction, and retention of an unchanged archive. Include controls with generation alone, rejection alone, replication alone, and positive selection. Compare smooth, deceptive, and changing landscapes. Report time to reach viability, best and mean independent performance, diversity, extinction risk, and cost. An interior optimum is plausible but not universal: finite exact elimination and landscapes with perfectly informative vetoes are important contrasting cases.

### 4. Useful variation versus aggregate diversity

**Question:** Do candidate generators with equal entropy or variance differ in their capacity to produce accessible viable alternatives?

Compare generators with matched entropy over discrete moves but different alignment with viable regions, topology, and correlation structure. Track the probability of generating a viable state and expected evaluations to reach it. The simplest null is that a scalar diversity measure predicts progress; reject it when generators with equal measured diversity have reliably different costs or reachability. This directly operationalizes Price's closing question at an abstract computational level, without claiming to resolve its thermodynamic formulation.

### 5. Direct criteria and collateral selection

**Question:** How do correlations between a rejection criterion and unmeasured valuable attributes alter the net value of exclusion?

Generate correlated multivariate candidate attributes and hold the marginal distribution of the tested criterion fixed. Vary correlations with latent utility and robustness, including changes between training and deployment. Compare per-attribute covariance predictions with causal interventions on the criterion and independent holdout evaluation. This can distinguish statistical association from direct pressure and test whether multi-criterion safeguards improve outcomes enough to justify their cost.

### 6. Redistribution and system-level consequences

**Question:** When is exclusion at one level beneficial at another, and when does regrouping create or remove opportunities for later selection?

Compare selection before and after recombination or regrouping in models where total component counts are preserved but interactions determine system fitness. Vary interaction strength, locality, and alignment of component-level and system-level objectives. Compare measured changes in additive aggregates with changes in viability and performance. This provides a bridge between Price's Fig. 5, Ashby's organization of adaptive systems, and component-removal design.

### Further reading priorities

1. Price (1972), *Extension of covariance selection mathematics*: the direct mathematical continuation identified by the source; examine general selection intensity and the interpretation of the decomposition before developing new notation.
2. Frank (1995), *George Price's Contributions to Evolutionary Genetics*: the companion commentary, useful for distinguishing the manuscript's intended contribution from later theoretical developments.
3. Frank (2012), *Natural selection. IV. The Price equation*, and Frank (2012), *Natural selection. V. How to read the fundamental equations of evolutionary change in terms of information theory*: later developments that may prevent reinventing formal results and help distinguish identities from explanatory models.
4. Hartley (1928) and Shannon (1948): foundations for examining uncertainty reduction, test informativeness, and the costs of representing exclusions. Price draws inspiration from these works, not a proven general equivalence between selection and communication.
5. Hamilton (1970), *Ordering the phenomena of ecology*: Price's cited source for the question about the structure and usefulness of variation. Investigate its actual context before using it to support a general principle.

## References

The primary article is the only external work read in full for this review. The following bibliographic links identify cited works and recommended follow-up sources; their inclusion does not indicate a completed review. For cross-disciplinary comparisons, see the corresponding linked entries in the supplied catalogue.

- Price, G. R. (1995). [The Nature of Selection](https://doi.org/10.1006/jtbi.1995.0149). *Journal of Theoretical Biology*, 175(3), 389–396.
- Price, G. R. (1970). [Selection and covariance](https://doi.org/10.1038/227520a0). *Nature*, 227, 520–521.
- Price, G. R. (1972). [Extension of covariance selection mathematics](https://doi.org/10.1111/j.1469-1809.1957.tb01874.x). *Annals of Human Genetics*, 35, 485–490. The unusual 1957 string in the DOI is part of the publisher's identifier, not the publication date.
- Frank, S. A. (1995). [George Price's contributions to evolutionary genetics](https://doi.org/10.1006/jtbi.1995.0148). *Journal of Theoretical Biology*, 175(3), 373–388.
- Frank, S. A. (2012). [Natural selection. IV. The Price equation](https://doi.org/10.1111/j.1420-9101.2012.02498.x). *Journal of Evolutionary Biology*, 25, 1002–1019.
- Frank, S. A. (2012). [Natural selection. V. How to read the fundamental equations of evolutionary change in terms of information theory](https://doi.org/10.1111/jeb.12010). *Journal of Evolutionary Biology*.
- Hartley, R. V. L. (1928). [Transmission of information](https://doi.org/10.1002/j.1538-7305.1928.tb01236.x). *Bell System Technical Journal*, 7.
- Shannon, C. E. (1948). A mathematical theory of communication. *Bell System Technical Journal*, 27, 379–423, 623–656. [Part I](https://doi.org/10.1002/j.1538-7305.1948.tb01338.x); [Part II](https://doi.org/10.1002/j.1538-7305.1948.tb00917.x).
- O'Donald, P. (1969). [“Haldane's dilemma” and the rate of natural selection](https://doi.org/10.1038/221815a0). *Nature*, 221, 815–816 (publisher pagination, also as cited by Price).
- Hamilton, W. D. (1970). Ordering the phenomena of ecology. *Science*, 167, 1478–1480. [Bibliographic search](https://pubmed.ncbi.nlm.nih.gov/?term=Hamilton%20Ordering%20the%20phenomena%20of%20ecology). Citation details from Price's references; direct article identifier not independently verified.

Project sources referenced in the synthesis (links as listed in the supplied catalogue):

- Campbell, D. T. (1960). [Blind variation and selective retention in creative thought as in other knowledge processes](https://doi.org/10.1037/h0040373).
- Popper, K. R. (1963). [*Conjectures and Refutations*](https://www.routledge.com/link/link/p/book/9780415285940).
- Ashby, W. R. (1960). [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3), revised second edition.
- Aubin, J.-P. (1991). [*Viability Theory*](https://doi.org/10.1007/978-0-8176-4910-4).
- Mitchell, T. M. (1977). [Version spaces: A candidate elimination approach to rule learning](https://ijcai.org/proceedings/1977/68).
- Tversky, A. (1972). [Elimination by aspects: A theory of choice](https://doi.org/10.1037/h0032955).
- Esponda, F., Forrest, S., and Helman, P. (2004). [A formal framework for positive and negative detection schemes](https://doi.org/10.1109/TSMCB.2003.817026).
- Bolon, D. N., et al. (2005). [Specificity versus stability in computational protein design](https://doi.org/10.1073/pnas.0506124102).
- Zeller, A., and Hildebrandt, R. (2002). [Simplifying and isolating failure-inducing input](https://doi.org/10.1109/32.988498).
- Taleb, N. N. (2012). [*Antifragile*](https://www.penguinrandomhouse.com/books/176227/antifragile-by-nassim-nicholas-taleb/).

