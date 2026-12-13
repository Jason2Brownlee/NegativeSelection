# Stibor et al. (2005) — Is Negative Selection Appropriate for Anomaly Detection?

## Source

Stibor, Thomas, Philipp Mohr, Jonathan Timmis, and Claudia Eckert (2005). Is Negative Selection Appropriate for Anomaly Detection? *Proceedings of the 7th Annual Conference on Genetic and Evolutionary Computation (GECCO ’05)*, Washington, DC, June 25–29, pp. 321–328. ACM. [DOI: 10.1145/1068009.1068061](https://doi.org/10.1145/1068009.1068061); [author-hosted paper](https://www.stibor.net/papers/2005/gecco2005c.pdf); [York Research Database record](https://pure.york.ac.uk/portal/en/publications/is-negative-selection-appropriate-for-anomaly-detection/).


## Overview

This paper is a counterweight to the positive case for artificial immune systems: it examines whether constructing a repertoire of detectors by eliminating self-reactive candidates is a useful method for recognizing novel anomalies. Binary matching rules create unavoidable detection gaps; continuous-space versions must choose a radius defining the neighborhood of normal observations and construct a covering of the remaining space. The authors compare the latter approach with direct recognition of self and a one-class support vector machine (SVM).

The central result for the project is not that negative selection fails in general, but that successful rejection at one level (detector selection) does not guarantee success at another (anomaly classification). An exclusion-based representation may hide both an expensive construction problem and an informational assumption about the boundary between desirable and undesirable cases. Moreover, some apparent blind spots are necessary to generalize to legitimate but unseen cases.

The canonical `index.md` defines negative selection as selective elimination, suppression, or exclusion that does substantive work toward an outcome, distinguishing this from mere negation or a complementary description. The detector-censoring algorithm meets that criterion. A direct classifier's default assignment of non-self is not, merely by virtue of that default, an independent negative selection mechanism.

## Relevant ideas

### 1. One-class learning and asymmetric information (§1, PDF p. 1)

The task is to learn a classifier from observations and evaluate its accuracy on unfamiliar data. In the special case motivating this paper, training observations come from only one class, while test observations may belong to either class. Machine faults illustrate why anomalies may be difficult to collect in advance. The paper assumes independent, identically distributed observations in its introductory formulation.

The distinction is important: knowing examples of one class is not the same as knowing its complete extension. Moreover, whether one is learning a distribution of normal events or optimizing the separation of normal and anomalous events is a different objective. The former can be attempted without anomaly examples under appropriate assumptions; the latter generally requires information about anomalies or a surrogate for that information. This is our interpretation of the informational limitation raised in §§6 and 9.

### 2. Biological motivation and renewal (§2, PDF pp. 1–2)

The authors describe censoring self-reactive lymphocytes, random repertoire generation, removal of unstimulated cells and renewal, and positive selection involving self-MHC recognition. Their numerical illustrations of repertoire sizes and turnover are drawn from secondary immunology references [5, 17], not experiments performed in this paper.

Two different selection pressures appear: rejection of self-reactivity and turnover of unused detectors. The latter, coupled to renewal, can potentially exchange instantaneous coverage for coverage over time. But the probability of timely discovery, persistence of the anomaly, overlap of recognition, and replacement rate matter; complete eventual coverage is not established merely by turnover. The paper's antibody/T-cell description is simplified and its broad claim of recognition of all non-self proteins should not be treated as an established biological theorem. The current catalogue's more precise, independently grounded thymic-selection entry should remain unchanged.

### 3. Detector censoring as genuine negative selection (§§3–3.2, PDF p. 2, Algorithm 1 and Definition 1)

Following Forrest et al. [22], the algorithm generates candidate detectors, excludes every candidate matching observed self, then uses retained detectors to flag changes. What is rejected is a *detector*, not an anomalous datum. The eventual recognition of anomalies is an emergent property of the retained repertoire, conditional on the matching relation and generation scheme.

Let $T$ be observed self, $\mathcal D$ the candidate detector language, and $M(d)$ the region recognized by detector $d$. The following is our formal restatement, not notation introduced by the authors:

$$
D_T=\{d\in\mathcal D:M(d)\cap T=\varnothing\},\qquad A_D=\bigcup_{d\in D}M(d),\quad D\subseteq D_T.
$$

The classifier predicts non-self on $A_D$. For a fixed detector language, increasing $T$ can only shrink $D_T$ and its maximal detectable region. This is a statement about model-consistent detectors, not a guarantee of improving classification against the unknown true classes.

The original random generation algorithm may waste many draws on invalid candidates (§3). For independent draws with acceptance probability $p>0$, the expected number of draws per accepted detector is $1/p$ (our elementary derivation, ignoring uniqueness and coverage requirements). High rejection is therefore not itself evidence of efficient search. Direct construction, structured enumeration, and complementary representations are meaningful alternatives to a naive generate-and-reject implementation.

The paper uses a shape-space with an affinity or matching rule, comparing binary strings and continuous Euclidean vectors. An $r$-chunk detector specifies a position and a contiguous substring of length $r$; matching requires exact equality at that position. In contrast, the original $r$-contiguous rule matches a sufficiently long contiguous identical segment. These representations constrain what can be recognized, independently of the effort invested in detector generation.

### 4. Generalization by holes (§3.3, PDF p. 3, Figs. 1–2, Algorithm 2, Eq. 1)

A hole is an unobserved point for which no admissible detector can be generated under the chosen rule. The authors argue that holes have two different meanings: if they contain unseen self they provide desirable generalization; if they contain actual non-self they produce false negatives. Perfect rejection of every point outside the training self set instead produces false positives whenever self extends beyond the sample. Excessively broad non-detection can underfit. Figure 1 illustrates these three regimes schematically, not as an empirical measurement of their prevalence.

For the detector language above, define the structural hole set by

$$
H_T=(U\setminus T)\setminus\bigcup_{d\in D_T}M(d).
$$

This is distinct from an implementation gap: a point in $A_{D_T}\setminus A_D$ could be recognized by an admissible detector that was not generated or retained. Given true self $S_*$ and $N_*=U\setminus S_*$, desirable structural holes are in $H_T\cap S_*$, harmful ones in $H_T\cap N_*$. Their number alone does not establish classification quality; their class membership and probability mass matter. This partition is our synthesis of the paper's discussion.

**Worked example.** Figure 2 uses five-bit self strings $T=\{01010,01110,10001,11010,11011\}$ and $r=3$. The unobserved string `01011` has position-specific chunks `010`, `101`, and `011`, all of which occur at the corresponding positions in training strings. Every detector that could recognize this string is therefore censored. More detector sampling cannot fix it. Whether that is a desirable generalization or a missed anomaly depends on its actual class. Algorithm 2 reconstructs such strings by connecting overlapping observed chunks whose trailing and leading $r-1$ symbols agree (crossover-closure, from Balthrop et al. [2]). The printed edge-index bound appears inconsistent with the number of chunk positions; the worked example makes the intended adjacent-position construction clear. This is not a validated implementation of the pseudocode.

The paper adapts an approximation from Esponda et al. [9] to estimate the number of holes as $H(|S|,l,r)=T_1T_2-|S|$ (Eq. 1). Under the stated size assumption, the authors argue that holes grow exponentially as the matching length decreases; increasing $r$ toward string length $l$ controls underfitting but the cited detector generation algorithms have runtime exponential in $r$. They suggest small strings (e.g., lengths up to 32) as the practical setting. This is a historical assessment of specific algorithms, not a lower bound on all possible negative selection implementations, and the numerical cutoff is illustrative. The approximation is not a deterministic law for every self set; overlap structure matters. Neither the approximation nor its asymptotics were independently validated here.

A sharper general lesson: eliminating candidates at a finer representational resolution can reduce unintended equivalences while increasing the cost of representing or evaluating exclusions. This complements the catalogue's existing principles concerning discrimination, granularity, and representational adequacy. It does not imply that ever finer rules always improve prediction.

### 5. Real-valued detector generation (§4–4.1, PDF pp. 3–4, Fig. 3)

González et al. [13, 14] move the technique to a normalized unit hypercube. Normal examples are expanded into balls with a chosen self-radius $r_s$. Ji and Dasgupta's V-detector [18] places a candidate center randomly outside these balls and expands its recognition radius to the nearest self boundary. The algorithm stops after a chosen detector count or estimated coverage of non-self space. Detection occurs when a new point belongs to any retained non-self ball.

There are now two separate design problems: defining the protected normal region and constructing a set of admissible anomaly detectors that covers its complement. Variable radii improve flexibility, but do not resolve which normal neighborhood is appropriate or guarantee exhaustive coverage. The paper characterizes the search for a minimum detector covering as a hard combinatorial problem (§6); it does not supply a new formal hardness proof or measured complexity curve.

### 6. Direct self recognition as a control (§5, PDF p. 4, Algorithm 3, Figs. 3–4)

The authors propose recognizing normality directly by treating observed self points as centers of equal-radius self detectors. They appeal to positive immune selection and parsimony. A point outside every self detector is classified as non-self. This eliminates the *need to construct* a separate complement covering, not the need to define the class boundary.

For a fixed self sample and radius, our geometric restatement is

$$
B=U\cap\bigcup_{s\in T}\{x:\|x-s\|<r_s\},\qquad C=U\setminus B.
$$

Let $V$ be the region actually covered by admissible V-detectors. Subject to consistent boundary conventions, $V\subseteq C$. Thus direct self classification covers every point in $C$, including the gaps left by finite complement packing. At equal $T,r_s$, direct recognition must have detection rate and false-alarm rate at least as large as the covering classifier on the same test cases. It may improve one rate at the expense of the other. Exact equivalence follows only when the complement is fully covered (up to relevant boundary conventions). The additional gaps may accidentally protect unfamiliar normal cases, so removing them is not necessarily a benefit.

This structural relation explains why the positive and negative representations must be compared at a shared boundary, not merely with different tuned radii. Direct checking has a straightforward nearest-self implementation but its evaluation, memory, and distribution costs are not automatically lower for every data distribution. The paper does not benchmark end-to-end costs. This alternative is best considered a comparator and a lesson in representational economy, not a new disciplinary catalogue entry.

### 7. Rejection thresholds and ROC evaluation (§§5.1–5.2, PDF pp. 4–5, Fig. 5 and Eq. 2)

An always-anomalous classifier achieves 99% accuracy if 99 of 100 test cases are anomalous and only 1% when the class proportions reverse. The paper uses detection rate $d=TP/(TP+FN)$ and false-alarm rate $f=FP/(FP+TN)$ instead. Here an anomaly is the positive class; normal is negative.

Algorithm 3 searches a sequence of radii and minimizes $1-(d_i-f_i)$ (Eq. 2). Equivalently, it maximizes $d_i-f_i$ (Youden's index) or balanced accuracy $(1+d_i-f_i)/2$. These equivalences are our algebraic restatement. This objective weights the two class-conditional errors equally; it does not identify a universally optimal threshold when prevalence, harm, or intervention costs differ.

The objective requires examples of both classes for direct empirical evaluation. Increasing the radius of the direct classifier monotonically expands its normal region, weakly reducing both detection and false alarms on a fixed test set. The analogous empirical direction for a finite randomized V-detector repertoire need not be monotonic across independently generated coverings.

### 8. The hidden information requirement (§6, PDF p. 5)

The authors note that earlier V-detector experiments do not explain the choice of self-radius from normal observations alone. They argue that the radius is strongly related to the unknown data distribution, and that meaningful selection of the radius needs some information about the other class. They also suggest a relationship between estimated density and radius as a possible route if only one class is available.

The important qualification is that their ROC criterion needs anomaly examples; they do not prove that *every possible* one-class method for choosing a radius must use them. For example, a held-out normal quantile could calibrate a target false-alarm probability without anomaly examples. Such calibration cannot guarantee high anomaly detection against an arbitrary alternative distribution. The distinction is between calibrating a constraint on known-class error and optimizing two-class discrimination. It bears directly on the project's thesis of asymmetric knowledge: a method may shift the missing knowledge into threshold selection rather than remove the need for it.

### 9. One-class SVM as an alternative (§7–7.1, PDF pp. 5–6)

A conventional SVM seeks a separating hyperplane in a feature space, and slack permits some margin violations. The one-class variant introduced by Schölkopf et al. [24] separates mapped observations from the origin with a margin, allowing a controlled fraction of training outliers. Its dual minimizes a kernel quadratic form under nonnegative bounded coefficients summing to one; the decision function is a signed kernel expansion minus a threshold. The origin is a mathematical reference, not a collection of observed anomalies.

The authors use LIBSVM 2.6 with an RBF kernel, default settings and $\nu=0.05$. Under the usual assumptions $\nu$ bounds the fraction of training outliers above and the fraction of support vectors below; it does not guarantee 5% error on new cases. The paper's formula for recovering the threshold is stated too broadly: the standard equality is appropriate for free support vectors, not arbitrary multipliers at the bounds. No central result of this review depends on that formula.

The comparison reinforces the distinction between one-class support estimation and two-class discrimination. A one-class SVM can fit on self alone but cannot promise accurate detection of all unknown anomaly distributions. Kernel choices, scaling and $\nu$ still embody assumptions. Slack and the rejection of data outside a learned region are related to exclusion, but optimization or a negative class label alone does not establish a novel negative selection mechanism under the project razor.

### 10. Empirical comparison (§8, PDF pp. 6–7, Tables 1–2)

The authors use Iris Fisher (three classes of 50 instances) and Biomedical (209 observations originally, 134 normal and 75 carriers, four blood measurements; 15 vectors with undefined values omitted). Both datasets are min–max normalized. Training uses 100% or 50% of the designated normal class, with an additional 25% condition for Biomedical. The reported random-subset protocol repeats runs 100 times and averages results; test evaluation uses all examples, including training examples. For Iris each class in turn is normal; for Biomedical only non-carriers are normal. V-detector results are compared with settings from Ji and Dasgupta [18]; the authors also evaluate radii optimized by their ROC procedure. The tables report means and standard deviations.

Selected reported mean percentages (detection / false alarm); the final column is our computed difference in detection and false alarm, in percentage points, for selected self-detector comparisons:

| Dataset / self training | V-detector (radius) | Self-detector (radius) | One-class SVM | Self minus V |
|---|---:|---:|---:|---:|
| Iris, versicolor 100% | 85.95 / 0.00 (0.10) | 98.00 / 0.00 (0.10) | 90.00 / 8.38 | +12.05 / 0.00 |
| Iris, versicolor 50% | 88.30 / 8.42 (0.10) | 99.03 / 15.72 (0.10) | 90.57 / 7.72 | +10.73 / +7.30 |
| Iris, versicolor 50% | 88.30 / 8.42 (0.10) | 92.02 / 3.78 (0.15) | 90.57 / 7.72 | +3.72 / −4.64 |
| Biomedical, 100% | 40.51 / 0.00 (0.05) | 88.05 / 0.00 (0.05) | 40.30 / 5.43 | +47.54 / 0.00 |
| Biomedical, 50% | 42.89 / 1.07 (0.05) | 91.17 / 23.78 (0.05) | 40.27 / 6.24 | +48.28 / +22.71 |
| Biomedical, 25% | 57.97 / 2.63 (0.05) | 78.10 / 14.93 (0.09) | 45.18 / 8.36 | +20.13 / +12.30 |

Source: Tables 1–2, PDF p. 7; values are percentage rates, not ordinary accuracy. The differences use the reported rounded means. This subset illustrates complementary coverage, the cost of increasing sensitivity, and radius tuning. At Biomedical 50%, same-radius direct recognition detects far more anomalies but also misclassifies more self; at Iris versicolor 50%, a larger direct radius improves both rates relative to the stated V-detector setting. The latter comparison combines implementation and calibration differences. Using $d-f$, the two Biomedical 50% methods at radius 0.05 score 41.82 and 67.39 percentage points, respectively. This does not establish superiority under every operating cost.

Additional checks: Table 1's Setosa 50% self-detector radius 0.15 yields 100% detection and 1.88% false alarms versus 99.97% and 1.32% for V-detector; therefore direct recognition does not strictly dominate. Table 2's Biomedical 25% direct radius 0.05 yields 93.87% detection but 48.44% false alarms; radius 0.13 lowers these to 59.37% and 5.05%. Table 2's Biomedical V-detector at radius 0.05 increases detection from 40.51% with full self training to 57.97% with 25% training, while false alarms increase. Less restrictive exposure changes sensitivity, not necessarily overall competence.

The authors attribute poor one-class SVM performance partly to few training examples. This is plausible but not demonstrated by a controlled sample-size study separating parameter selection from sample size. Note also that Table 1 prints `Viginica` for virginica. These tables are illustrative experiments on two low-dimensional datasets, not decisive tests of all anomaly detectors.

### 11. Conclusion and references (§§9–11, PDF pp. 7–8)

The conclusion questions both binary and real-valued negative selection for anomaly detection, highlighting representation/complexity, radius calibration, and unknown scaling to high dimension. The bibliography traces the work from shape-space and biological repertoire theory to binary detector construction, coverage/generalization, continuous detector design, and statistical learning. Its central contribution is a critical comparison and clarification of assumptions rather than a general theory of negative selection. All 28 numbered references were inspected; selected ones are listed below as follow-up reading, not independently reviewed sources.

## Key quotations

The following three short excerpts are transcribed from the supplied PDF, with line wrapping removed. Their locations refer to the uploaded copy, not a secondary source.

- **“Holes are necessary to generalize beyond the training set.”** — Fig. 1 caption, PDF p. 3 (proceedings p. 323). Significance: an absence of detection may be useful, not automatically a defect.
- **“The radius $r_s$ strongly depends on the probability density function”** — §6, PDF p. 5 (proceedings p. 325), paragraph discussing the unexplained choice of radius. Significance: calibration depends on the distribution, not only on the censoring algorithm.
- **“a hard combinatorial problem”** — §6, PDF p. 5 (proceedings p. 325), second column, paragraph beginning “Another problem”. Significance: the explicit complement representation can impose a separate covering problem beyond learning the normal region.

## Synthesis

### Negative selection as a two-level process

The case is valuable because the item undergoing selection differs from the item being classified. A detector is rejected for responding to a normal observation; surviving detectors are subsequently used to reject or flag observations. A good criterion at the first level may be insufficient at the second. This supports a distinction among selection unit, criterion, representation, and downstream outcome. It also relates to the catalogue's principle that survival is not success.

A potential generalization is to design exclusion tests for *tests themselves*: censor unreliable hypotheses, diagnostic rules, or filters, then evaluate the collective behavior of the retained repertoire. The analogy is a research direction, not a demonstrated cross-disciplinary theorem. In particular, two complementary notions of negative selection must not be conflated: rejecting undesirable detector candidates and using a classifier to reject undesirable inputs.

### Three reasons a failure can remain undetected

The source motivates a distinction between exposure gaps (relevant cases not observed), structural gaps (no admissible detector can discriminate the relevant case), and implementation gaps (an admissible detector exists but has not been realized). Each calls for a different remedy: more representative data, a changed representation or matching rule, or a more complete search/covering. A fourth issue, independent calibration, determines whether intended detection gaps correspond to genuine normality. Existing catalogue principles on coverage, representational adequacy, and survival already accommodate much of this; a new taxonomy is better developed in the monograph research rather than as several near-duplicate entries.

### Complementary representations and their costs

The formal relation between direct and covering classifiers complements Esponda et al.'s positive–negative detection framework. It is not a claim that the two implementations are identical at finite coverage. A more useful comparative cost function would account for training, calibration, memory, per-query evaluation, communication, adaptation and errors. Explicit complement generation is most suspect when the acceptable region is already simple to recognize, the non-self representation is large, and no other operational benefit compensates for generation costs. Distributed detection, partial disclosure of self, or repeated queries could change the result; these are hypotheses, not evaluated benefits of the supplied paper.

This is a concrete cross-disciplinary parallel with search-space pruning and candidate elimination: semantic exclusion and operational exclusion can differ greatly in cost, and materializing every forbidden region may be unnecessary if membership in the allowed region is easy to evaluate. It also qualifies the via negativa thesis: the direction of available knowledge and the cost of representing it must be distinguished from the polarity of the eventual decision.

### A simple identifiability argument (our synthesis)

Suppose the distribution of normal examples is fixed and two possible anomaly distributions concentrate, respectively, inside and outside a proposed rejection region. Normal training observations alone cannot distinguish those possibilities, yet the detection rates can be radically different. No detector censoring procedure can recover that absent information without assumptions or additional evidence. This does not prevent meaningful one-class methods; it limits the claims they can justify. The project should distinguish knowledge of undesirable cases, knowledge of acceptable cases, and assumptions about how the unobserved alternatives are distributed.

### Generalization is selective non-exclusion

The paper shows why preserving unresolved possibilities can be rational: an observed normal set is a sample, not a complete specification. In other domains, a conservative rule may deliberately leave ambiguous candidates alive rather than treat every unrecognized option as invalid. There is a connection to version spaces, noisy rejection and deferred commitment, but the analogy is limited: the anomaly detector assigns a class rather than explicitly abstaining. A three-way rule (accept, reject, defer) might separate genuine acceptance from lack of sufficient evidence to reject, at the cost of unresolved cases. That is a proposed extension, not a method tested here.

## Limitations and boundaries

- **Scope of complexity claims:** the binary analysis concerns the specified matching rules and the algorithms considered in 2005. It is not an impossibility theorem for all representations, implicit counting algorithms, detector generation schemes, or later work. The count of holes is not by itself a statistical underfitting measure.
- **Limited empirical scope:** two small, low-dimensional datasets and selected parameter settings; no timing, memory, coverage-size or dimensional scaling benchmarks in the reported comparison. No confidence intervals or formal paired comparisons are provided. Standard deviations alone do not establish significance.
- **Evaluation leakage and resubstitution:** full-class self training makes the normal false-alarm measurement for the direct method a resubstitution result; partial training still includes seen self in evaluation. Min–max normalization is described for the datasets without fold-specific fitting details. ROC calibration radii are obtained using labeled examples, and no independent nested validation split is documented. This creates a risk of optimistic tuning; the exact degree cannot be established from the paper. Reported percentages should not be interpreted as clean estimates of deployment performance.
- **Unequal information:** self-detector radii selected via Eq. (2) use both classes, whereas the one-class SVM is fitted using normal samples. Fixed earlier V-detector radii have unexplained provenance. Comparing these is useful to expose the dependency but not a controlled contest between equally informed learners.
- **One-class SVM qualification:** its ability to train on one class is established by formulation, not a universal advantage in detection accuracy. The paper's claim that a proper self-radius can only be chosen using anomalies is stronger than its evidence; it depends on what proper means and the assumptions available.
- **Biological analogy:** simplified biological background and turnover estimates do not validate the artificial implementation. The mechanism is abstracted from a system with other selection, renewal and regulatory processes. Nor does positive self recognition in the algorithm establish a faithful model of thymic positive selection.
- **Razor:** negative labels, a complement identity, ROC optimization, small models, and one-class classification are not independent instances of negative selection solely on these grounds. The censoring of detector candidates is the substantive exclusion operation. Explicitly evaluating whether an entire exclusion-based implementation can be dispensed with is a methodological lesson, not a new selection mechanism demonstrated by this paper.

## Contributions to the catalogue

The supplied catalogue already contains the central mechanism and several relevant limitations. The proposals below preserve those references and insights while making the new contributions explicit. No changes to the definition, common pattern, biological entry, related ideas, or foundational bibliography are necessary. No existing entry is deleted or merged.

### Computer science

#### REPLACE — Negative selection algorithms (artificial immune systems).

Add the empirical critique and separate structural blind spots from incomplete implementation, while retaining both existing foundational references.

```markdown
**Negative selection algorithms (artificial immune systems).** Generate candidate detectors, reject those matching known normal data (self), and use the survivors to recognize deviations without enumerating possible anomalies; complementary positive and negative representations can recognize the same sets at different implementation costs. Even exhaustive generation can leave structural blind spots, incomplete generation can introduce additional gaps, and valid detectors may be costly to generate when few candidates survive; in some real-valued implementations, direct recognition of normal data avoids constructing the complement and can improve detection, although both approaches depend on calibration of the normal region. See Forrest et al. (1994), [Self-Nonself Discrimination in a Computer](https://doi.org/10.1109/RISP.1994.296580), Esponda, Forrest and Helman (2004), [A Formal Framework for Positive and Negative Detection Schemes](https://doi.org/10.1109/TSMCB.2003.817026), and Stibor et al. (2005), [Is Negative Selection Appropriate for Anomaly Detection?](https://doi.org/10.1145/1068009.1068061), §§3–6 and 8–9, especially Figs. 1–4 and Tables 1–2.
```

### Principles and limitations

#### REPLACE — Survival is not success.

Retain the existing general warning, while distinguishing desirable non-exclusion from missed rejection when criteria must generalize beyond observed cases.

```markdown
**Survival is not success.** Eliminating candidates that violate necessary constraints does not guarantee that the survivors satisfy the full objective, particularly when rejection criteria have structural blind spots; in learning from incomplete observations, some undetected cases are legitimate unseen examples while others are failures, and eliminating all such gaps can cause overfitting. Progress also requires adequate variation, effective search, retention of useful information, and an independent account of improvement. See Forrest et al. (1994), [Self-Nonself Discrimination in a Computer](https://doi.org/10.1109/RISP.1994.296580), D'haeseleer, Forrest and Helman (1996), [An Immunological Approach to Change Detection: Algorithms, Analysis and Implications](https://asu.elsevierpure.com/en/publications/immunological-approach-to-change-detection-algorithms-analysis-an/), Esponda, Forrest and Helman (2004), [A Formal Framework for Positive and Negative Detection Schemes](https://doi.org/10.1109/TSMCB.2003.817026), §§ IV–VI, Stibor et al. (2005), [Is Negative Selection Appropriate for Anomaly Detection?](https://doi.org/10.1145/1068009.1068061), §3.3 and Fig. 1, Ashby, [*Design for a Brain*](https://doi.org/10.1007/978-94-015-1320-3) (1960), §§7/11, 8/11 and 17/7, and Popper (1963), Chapters 10 and 15.
```

#### ADD — Calibration under asymmetric knowledge.

Insert immediately after **Survival is not success.** This is a distinct informational limitation, not merely another warning about unreliable criteria: absence of information may prevent optimizing the rejection rule even when its application is straightforward.

```markdown
**Calibration under asymmetric knowledge.** Knowing examples of only one class may suffice to construct an exclusion rule or control errors on that class, without sufficing to estimate its errors on unobserved alternatives or optimize the trade-off between them. Negative selection can shift a need for knowledge into the choice of rejection criterion or threshold rather than eliminate it; distinguish assumptions about unfamiliar alternatives from evidence about their actual behavior. See Stibor et al. (2005), [Is Negative Selection Appropriate for Anomaly Detection?](https://doi.org/10.1145/1068009.1068061), §§5.1–6 and 8–9, especially Eq. (2) and Tables 1–2.
```

#### REPLACE — Positive–negative representational duality.

Make the comparative lesson concrete while preserving the conditions on distribution and representation already recognized by the catalogue. Explicitly constructing a complement is not required merely because a decision rejects points in that complement.

```markdown
**Positive–negative representational duality.** Complementary positive constraints and negative vetoes can define the same surviving set while differing in construction cost, representation size, evaluation cost, and ease of distribution; an explicit approximation of the complement may introduce errors absent from direct membership testing. Negative representation is advantageous only under appropriate structural and operational conditions, so compare it with direct recognition at equivalent criteria and information. See Esponda, Forrest and Helman (2004), [A Formal Framework for Positive and Negative Detection Schemes](https://doi.org/10.1109/TSMCB.2003.817026), §§ IV–V, and Stibor et al. (2005), [Is Negative Selection Appropriate for Anomaly Detection?](https://doi.org/10.1145/1068009.1068061), §§4–6 and 8, especially Figs. 3–4 and Tables 1–2.
```

### Editorial summary

| Section | ADD | REPLACE |
|---|---:|---:|
| Computer science | 0 | 1 |
| Principles and limitations | 1 | 2 |
| All other sections | 0 | 0 |
| Total | 1 | 3 |

The additional calibration principle captures a distinct, generalizable contribution. The rest strengthens existing entries rather than expanding the catalogue with separate treatments of V-detectors, one-class SVMs, ROC analysis, crossover-closure, or biological repertoire turnover. Those details matter to research but are not separate general mechanisms on the evidence reviewed. The structural-gap/implementation-gap distinction is included in the existing algorithm entry, rather than duplicated under coverage and representational adequacy. The definition remains adequate. The paper is a disciplinary critique rather than a foundational interdisciplinary synthesis, so it is not proposed for the short foundational reading list.

## Research directions

### Experiment 1: disentangle the representation from the rejection rule

Use synthetic normal distributions in a bounded domain and controlled anomaly distributions (near boundary, distant, overlapping, concentrated in cavities). Compare direct nearest-self thresholding, V-detector packing, and a one-class SVM with identical normal-only information; separately allow labeled anomaly calibration equally for all methods. Fit preprocessing on training only, tune on validation only, and reserve independent tests. Measure detection and false alarms, balanced accuracy, cost-weighted loss, training time, per-query time, memory, and covered probability mass as dimension, sample size and detector budget vary.

Hypothesis: finite complement packing adds cost and usually increases false negatives at a shared normal boundary, but can reduce false alarms by leaving additional gaps. Any advantage in memory, query throughput, or distributed evaluation should be measured rather than presumed. The pointwise nesting relation above supplies a testable implementation invariant for matched radii.

### Experiment 2: distinguish structural holes from search holes

Enumerate small binary universes, fixed $r$-chunk languages, and normal samples; compare exhaustive and finite detector sets, computing the exact structural and implementation gap sets. Vary $r$, sample size, class structure and overlap of observed chunks. Label holes independently as normal or anomalous. Compare naive rejection, direct admissible-detector construction, and direct positive representation at matched error. Check the paper's worked example as a unit test; compare Eq. (1) against exact enumeration under its assumed sampling model, not arbitrary datasets.

Hypothesis: structural hole counts can grow as normal samples accumulate at fixed matching language, yet detection accuracy need not worsen if the new holes are mainly true normal. Increasing generation budget eliminates only implementation gaps. Explore how changing representation (rather than merely adding tests) removes structural indistinguishability.

### Experiment 3: price the missing information

Construct pairs of tasks with identical normal data distributions but different anomaly distributions, and tune thresholds under three information budgets: self-only quantile calibration, a declared surrogate anomaly model, and labeled anomalies. Evaluate thresholds under domain shift and unequal error costs. Quantify the marginal value of anomaly labels, the robustness of normal-only constraints, and whether choosing a defer region reduces costly mistaken exclusion. This tests the distinction between learning a rejection rule and knowing whether the rule advances the final objective.

### Experiment 4: compare static with renewable detector repertoires

At fixed memory and evaluation budgets, compare permanent detectors with replenished detectors under stationary and drifting anomaly processes, controlling for structural holes. Measure time to first detection, cumulative detection, false alarms and renewal costs; vary persistence of anomalous events. Test whether turnover helps only with implementation gaps or can also help structural gaps when the representation itself changes. This is inspired by §2, not a reproduction of biological evidence.

### Prioritized follow-up reading

1. Balthrop et al. (2002): crossover-closure, coverage and useful generalization. Essential for evaluating the hole analysis and the role of self structure.
2. Ji and Dasgupta (2004): inspect the original V-detector algorithm and its actual calibration, stopping, and coverage assumptions before judging the critique final.
3. Schölkopf et al. (1999/2001): formal one-class support estimation and assumptions behind outlier control. Useful comparison for the project's informational theory.
4. Stibor, Timmis and Eckert (2005), *A Comparative Study of Real-Valued Negative Selection to Statistical Anomaly Detection Techniques*: follow-up comparative evidence on a more realistic dataset; not inspected for this review.
5. Perelson and Oster (1979): the original shape-space/repertoire reliability model, to test the biological motivation for finite coverage and turnover separately from algorithmic analogies.

## References

The following selected references are cited or identified in the supplied paper, except the explicitly marked follow-up. Links provide access or bibliographic identification; their substantive contents were not independently reviewed here.

- Stibor, T., Mohr, P., Timmis, J., and Eckert, C. (2005). [Is Negative Selection Appropriate for Anomaly Detection?](https://doi.org/10.1145/1068009.1068061). GECCO ’05, 321–328. Primary source.
- Forrest, S., Perelson, A. S., Allen, L., and Cherukuri, R. (1994). [Self-Nonself Discrimination in a Computer](https://doi.org/10.1109/RISP.1994.296580). IEEE Symposium on Research in Security and Privacy. Source reference [22].
- Balthrop, J., Esponda, F., Forrest, S., and Glickman, M. (2002). [Coverage and Generalization in an Artificial Immune System](https://gpbib.cs.ucl.ac.uk/gecco2002/AAAA243.pdf). GECCO 2002, 3–10. [2].
- Esponda, F., Forrest, S., and Helman, P. (2004). [A Formal Framework for Positive and Negative Detection Schemes](https://doi.org/10.1109/TSMCB.2003.817026). *IEEE Transactions on Systems, Man, and Cybernetics, Part B*, 34(1), 357–373. [9].
- Ji, Z., and Dasgupta, D. (2004). [Real-Valued Negative Selection Algorithm with Variable-Sized Detectors](https://doi.org/10.1007/978-3-540-24854-5_30). GECCO 2004, LNCS 3102, 287–298. [18].
- González, F., Dasgupta, D., and Niño, L. F. (2003). [A Randomized Real-Valued Negative Selection Algorithm](https://link.springer.com/search?query=A+Randomized+Real-Valued+Negative+Selection+Algorithm). ICARIS 2003, LNCS 2787, 261–272. [14].
- Schölkopf, B., Platt, J. C., Shawe-Taylor, J., Smola, A. J., and Williamson, R. C. (1999). *Estimating the Support of a High-Dimensional Distribution*. Microsoft Research technical report MSR-TR-99-87. [24]; see the [published 2001 version](https://doi.org/10.1162/089976601750264965).
- Perelson, A. S., and Oster, G. (1979). [Theoretical Studies of Clonal Selection: Minimal Antibody Repertoire Size and Reliability of Self-Nonself Discrimination](https://pubmed.ncbi.nlm.nih.gov/?term=Perelson+Oster+Theoretical+studies+of+clonal+selection+1979). *Journal of Theoretical Biology*, 81, 645–670. [21].
- Freitas, A., and Timmis, J. (2003). [Revisiting the Foundations of Artificial Immune Systems: A Problem-Oriented Perspective](https://link.springer.com/search?query=Revisiting+the+Foundations+of+Artificial+Immune+Systems). ICARIS 2003, LNCS 2787, 229–241. [11].
- Stibor, T., Timmis, J., and Eckert, C. (2005). [A Comparative Study of Real-Valued Negative Selection to Statistical Anomaly Detection Techniques](https://pure.york.ac.uk/portal/en/publications/a-comparative-study-of-real-valued-negative-selection-to-statisti/). ICARIS 2005, 262–275. Follow-up outside supplied bibliography.

