# Effect Size Summary

## What is Effect Size?

> *What is the smallest meaningful difference you care about?*
> *e.g., 5 points on a 100-point quiz, or 0.4 points on a 5-point scale*

**Effect size** is a numerical measure of **how large** a difference or relationship is.
It goes beyond “Is there a difference?” and answers:
→ **How big is the difference?**
→ **How strong is the relationship?**
→ **Is it meaningful or trivial?**

Effect size helps assess practical importance, but whether an effect is meaningful depends on the research context.

---

## Why Effect Size Matters

> Smaller meaningful differences → larger sample needed
> Larger meaningful differences → smaller sample needed

* A p-value indicates how incompatible the observed data are with the null hypothesis under the test assumptions; it does not measure the magnitude of a difference.
* **Effect size tells you how large that difference is**, which is often more important.
* It helps interpret results in a meaningful, intuitive way.
* The target effect size helps determine how many participants you need for your study.

---

## Types of Effect Size

### 1. **Effect sizes for differences** (comparing groups)

Examples:

* **Cohen’s d** (standardised mean difference)
* **Raw mean difference**
* **Hedges g**

Meaning:

* **Small effect** → groups differ only a little
* **Medium effect** → moderate difference
* **Large effect** → strong, noticeable difference

---

### 2. **Effect sizes for relationships**

Examples:

* **Correlation (r)**
* **R²**
* **Odds ratio**
* **Risk ratio**

Meaning:

* Small r → weak relationship
* Large r → strong relationship

---

## Example for computing effect size (d):
Check [effect size calculator](https://www.socscistatistics.com/effectsize/default3.aspx).

> “A 5-point difference on a 100-point quiz”.
> Suppose the quiz **SD pooled = 15 points**. 
> Then:
> $d=5/15=0.33$
> So the effect size is: **d = 0.33 → a small-to-medium effect**.

---

## Choosing an Effect Size

The appropriate effect size depends on the research question and statistical test.

| Statistical test | Common effect size |
| --- | --- |
| Independent-samples t-test | Cohen's d, Hedges' g |
| Paired-samples t-test | Cohen's $d_z$ (standardised paired differences) |
| Mann–Whitney U | Rank-biserial correlation, Cliff's delta, Z-based r |
| Wilcoxon signed-rank | Matched-pairs rank-biserial correlation, Z-based r |
| Kruskal–Wallis | Epsilon squared |
| One-way ANOVA | Eta squared, omega squared |
| Chi-square test of independence or homogeneity | Phi (2 × 2 table), Cramér's V |

Non-normal data do not prevent you from calculating an effect size. Rank-based measures are often useful alongside non-parametric tests. Different effect size measures have different scales and interpretation guidelines.

---

## Mann–Whitney U Test: Worked Example

Suppose a researcher wants to compare soil moisture between Woodland A and Woodland B. Both groups have 15 independent observations, and a rank-based comparison is appropriate.

### Illustrative SPSS output

**Ranks**

| Woodland | N | Mean rank | Sum of ranks |
| --- | ---: | ---: | ---: |
| A | 15 | 20.00 | 300 |
| B | 15 | 11.00 | 165 |
| Total | 30 | | |

**Test Statistics**

| Statistic | Soil moisture |
| --- | ---: |
| Mann–Whitney U | 45.000 |
| Wilcoxon W | 165.000 |
| Z | −2.800 |
| Asymp. Sig. (2-tailed) | .005 |

Illustrative output assuming no tied ranks and an asymptotic calculation without continuity correction.

### How to interpret each component

| Output | Interpretation |
| --- | --- |
| Mean rank | Average rank of observations within each group |
| U | Test statistic based on the relative ordering of observations |
| Z | Standardised test statistic |
| p = .005 | Evidence against the null hypothesis of identical distributions under the test assumptions |

Woodland A has a higher mean rank, suggesting that soil moisture values generally tend to be higher in Woodland A. The test does not necessarily test a difference in medians unless additional distributional assumptions are met.

### Calculating effect size r

$$
r=\frac{|Z|}{\sqrt{N}}
$$

Where:

- $Z$ = standardised test statistic from SPSS.
- $N$ = total number of independent observations across both groups.

$$
N=15+15=30
$$

$$
r=\frac{2.8}{\sqrt{30}}=0.511
$$

The estimated effect size is **r = .51 (large)**. To calculate this for another dataset, substitute its Z statistic and total sample size into the formula.

### Effect size interpretation

| Absolute r | Conventional magnitude | Meaning in simple terms |
| --- | --- | --- |
| Below 0.10 | Very small | Very little separation in the relative ordering of the groups. |
| 0.10 to below 0.30 | Small | One group tends to have higher values, but the tendency is weak. |
| 0.30 to below 0.50 | Medium | One group shows a noticeable tendency to have higher values. |
| 0.50 and above | Large | One group shows a strong tendency to have higher values. |

![Conceptual illustration of small, medium and large differences between distributions](images/effect_size_magnitude.png)

*Illustration only: these curves show increasing separation for similarly shaped distributions. They do not represent exact Mann–Whitney r values or imply that normality is required.*

### Interpretation in the woodland example

Assume Woodland A has the higher mean rank in each hypothetical example.

| Effect size | Magnitude | Interpretation |
| --- | --- | --- |
| r = .05 | Very small | Soil moisture shows very little tendency to be higher in Woodland A. |
| r = .15 | Small | Soil moisture tends to be higher in Woodland A, but the tendency is weak. |
| r = .35 | Medium | Soil moisture shows a noticeable tendency to be higher in Woodland A. |
| r = .51 | Large | Soil moisture shows a strong tendency to be higher in Woodland A. |

An effect size of .51 does **not** mean soil moisture is 51% higher. The absolute r measures magnitude, not direction or percentage change. Use the mean ranks and descriptive statistics to describe direction.

The thresholds are conventional guidelines, not universal measures of practical importance. Examine actual measurements, medians, IQRs and relevant literature to assess environmental importance.

### Example dissertation writing

> A Mann–Whitney U test indicated a statistically significant difference in soil moisture distributions between Woodland A and Woodland B (U = 45.00, Z = −2.80, p = .005, r = .51). Soil moisture values generally tended to be higher in Woodland A, with a large effect according to conventional benchmarks.

---

## Statistical Significance versus Effect Size

| p-value | Estimated effect size | Interpretation |
| --- | --- | --- |
| Significant | Small | Evidence of a difference, but its estimated magnitude is small. |
| Significant | Large | Evidence of a difference, with a large estimated magnitude. |
| Non-significant | Small | Insufficient evidence of a difference; the estimated magnitude is small. |
| Non-significant | Large | Insufficient evidence of a difference despite a large estimated magnitude; uncertainty may be substantial. |

These combinations are general possibilities across studies, not necessarily all possible for a fixed sample size and a particular Z-based effect size. A non-significant result does not establish that there is no effect. Report confidence intervals for effect sizes where available to communicate uncertainty.

A small effect can be practically important, and a large effect is not automatically practically important.

---

## Population Effect Size and Sample Size

This is the key point many students misunderstand.

A population effect size describes the underlying difference or relationship. It does not change merely because you collect:

* 10 participants
* 100 participants
* 1000 participants

If the population effect is $d=0.5$, it stays the same regardless of sample size. However, the effect size estimated from a sample can vary between samples. Larger samples generally provide more precise estimates.

---

## But Sample Size **Depends On** Effect Size

For a fixed target population effect,
**the number of participants you need depends on how big the effect is.**

Why?

* Large differences are **easy to detect** → less data needed
* Small differences are **hard to detect** → more data needed

### Intuition 

Think of trying to hear someone in a noisy room:

* Loud voice → easy to hear → short listening time
* Quiet voice → hard to hear → long listening time

The “volume” is the **effect size**.
The “listening time” is the **sample size**.

The volume doesn’t change depending on how long you listen.
But how long you must listen depends on the volume.

---

## Why Larger Effects Need Smaller Samples

Example (two independent groups of equal size, two-sided t-test, significance level 0.05, power 80%):

| Effect Size (Cohen’s d) | Interpretation | Approx Sample Needed (per group) |
| ----------------------- | -------------- | -------------------------------- |
| d = 0.8                 | Large          | 26                             |
| d = 0.5                 | Medium         | 64                             |
| d = 0.3                 | Small          | 176                             |

The smaller the effect, the more participants you need to detect it with confidence.

---

## Effect Size Has Direction

Effect size can be:

* **Positive** → group A > group B
* **Negative** → group B > group A
* **Near zero** → little difference on the chosen effect size scale

Some measures, such as Cramér’s V and absolute Z-based $r$, are non-negative and do not indicate direction. For signed measures, the direction depends on:

* how the question is phrased
* how scores are coded
* which group receives higher ratings

Statistics does *not* assume one group is better;
the **data** reveals the direction.

---

## One-Sentence Summary 

> **Effect size estimates how big a difference or relationship is.
> Sample size tells you how many people you need to detect that effect.
> Big effects are easy to detect (small sample), small effects are hard to detect (large sample).**

---
