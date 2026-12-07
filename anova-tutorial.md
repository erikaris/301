# ANOVA (Analysis of Variance): A beginner's guide

This tutorial explains when to use ANOVA, how it works, how to calculate a one-way ANOVA by hand, and how to perform and interpret the test in SPSS and R.

## 1. What is ANOVA?

ANOVA is a statistical method for testing whether population means differ across groups or conditions. It is commonly used to compare three or more means, although it can also compare two.

For example, a researcher wants to investigate whether memory test scores differ across three learning methods: reading, watching videos and active recall.

Although ANOVA stands for *Analysis of Variance*, it tests differences in means by comparing sources of variability.

## 2. Which ANOVA should you use?

Throughout this tutorial, we use the same research context: learning method, sleep duration and memory performance.

- **Dependent variable (DV):** memory test score (quantitative).
- **Independent variable (IV) / factor:** a categorical explanatory variable, such as learning method or sleep duration.
- **Level:** a category of a factor (e.g. reading, video or active recall).
- **Group (cell):** participants sharing a particular level or combination of factor levels in an independent-groups design. In repeated-measures designs, the combinations represent conditions, not separate groups of participants.
- **Between-subjects factor:** different participants experience different levels.
- **Within-subjects factor:** the same participants experience multiple levels.

| Test | Study design | Research question |
|---|---|---|
| One-way independent ANOVA | One IV, different participants | Do mean memory scores differ across three learning methods? |
| Two-way independent ANOVA | Two IVs, both between-subjects | Do mean memory scores differ across learning methods and sleep durations? |
| One-way repeated-measures ANOVA | One IV, same participants | Do mean memory scores differ across learning methods when the same participants use each method? |
| Two-way repeated-measures ANOVA | Two IVs, both within-subjects | Do mean memory scores differ across learning methods and sleep durations when the same participants experience all combinations of conditions? |
| Mixed ANOVA | Both between-subjects and within-subjects IVs | Do mean memory scores differ across learning methods (within-subjects) and sleep durations (between-subjects)? |

**Remember:** The number of *ways* refers to the number of factors, not the number of groups. A mixed ANOVA with two factors is also a two-way ANOVA.

### Factor, level and group: what is the difference?

A factor is not a group. A factor is the variable used to define groups or conditions; a level is a category of that variable.

| | One-way independent ANOVA | Two-way independent ANOVA |
|---|---|---|
| Factor 1 (IV) | Learning method | Learning method |
| Levels of factor 1 | Reading, video, active recall | Reading, video, active recall |
| Factor 2 (IV) | — | Sleep duration |
| Levels of factor 2 | — | 6 hours, 8 hours |
| DV | Memory score | Memory score |
| Number of factors | 1 | 2 |
| Number of groups (cells) | 3 | 3 × 2 = 6 |

The number of factors determines the number of *ways*. In a fully crossed design, multiplying the number of levels across factors gives the number of groups or conditions. With independent groups, each participant belongs to one cell; with repeated measures, participants contribute scores to multiple cells.

### How the study design changes

**Case 1: One-way independent ANOVA.** Assign each participant to one learning method. Compare the three independent groups.

**Case 2: Two-way independent ANOVA.** Add sleep duration (6 or 8 hours). Assign each participant to one of six combinations of learning method and sleep duration (a 3 × 2 design).

| Learning method | 6 hours | 8 hours |
|---|---|---|
| Reading | Group 1 | Group 2 |
| Video | Group 3 | Group 4 |
| Active recall | Group 5 | Group 6 |

**Case 3: One-way repeated-measures ANOVA.** Return to one factor, but ask each participant to use all three methods in separate sessions.

**Case 4: Two-way repeated-measures ANOVA.** Each participant completes all six combinations of learning method and sleep duration.

**Case 5: Mixed ANOVA.** Each participant uses all three learning methods, but belongs to only one sleep-duration group. Learning method is within-subjects; sleep duration is between-subjects.

In repeated-measures studies, consider counterbalancing session order and using equivalent memory tests to reduce practice, fatigue and order effects. These are hypothetical designs for teaching purposes.

## 3. Hypotheses

For one-way ANOVA (independent or repeated-measures):

- **H₀:** All population condition means are equal.
- **H₁:** At least one population condition mean differs from another.

$$
H_0: \mu_A=\mu_B=\mu_C
$$

$$
H_1: \text{Not all population means are equal}
$$

For two-factor ANOVA (independent, repeated-measures or mixed), start with the general research question: **Do mean memory scores differ across learning methods and sleep durations?**

This leads to three specific research questions:

| Effect | Research question |
|---|---|
| Main effect of learning method | Do mean memory scores differ across learning methods, averaging across sleep durations? |
| Main effect of sleep duration | Do mean memory scores differ across sleep durations, averaging across learning methods? |
| Interaction effect | Do differences in mean memory scores across learning methods depend on sleep duration? |

Although the 3 × 2 design has six cells, two-way ANOVA tests these three effects separately; it does not simply perform one overall comparison of six means. The interaction is not an additional independent variable.

The corresponding hypotheses are:

| Effect | H₀ | H₁ |
|---|---|---|
| Learning method (main effect) | Population marginal means are equal across methods | At least one differs |
| Sleep duration (main effect) | Population marginal means are equal for 6 and 8 hours | The means differ |
| Interaction | The effect of learning method is the same across sleep durations | The effect of learning method depends on sleep duration |

A marginal mean averages across the levels of the other factor (using the relevant model-defined weighting).

## 4. How does one-way independent ANOVA work?

ANOVA compares differences between group means with variability among observations within each group.

| Source of variation | Meaning |
|---|---|
| Between groups | How far group means are from the grand mean |
| Within groups | How far observations are from their own group mean |

For example, consider two sets of scores with the same group means:

| Scenario | Reading | Video | Active recall |
|---|---|---|---|
| A: large within-group variation | 1, 5, 9 | 3, 7, 11 | 5, 9, 13 |
| B: small within-group variation | 4, 5, 6 | 6, 7, 8 | 8, 9, 10 |

Both have group means of 5, 7 and 9. However, the groups are more clearly separated in scenario B. Its F-statistic is larger (12 versus 0.75).

$$
F=\frac{MS_{\text{between}}}{MS_{\text{within}}}
$$

MS means *mean square*: a sum of squares divided by its degrees of freedom. A larger F-statistic provides stronger evidence against H₀ for given degrees of freedom. An F-statistic near 1 indicates that the two mean squares are similar.

**Why not run multiple t-tests?** Unadjusted multiple tests increase the chance of at least one false positive across the comparisons. ANOVA provides one overall test; adjusted comparisons can then investigate specific differences.

## 5. Worked example: one-way ANOVA by hand

**Research question:** Do mean memory scores differ across learning methods?

The following fictional data represent nine independent participants, three per group. We use scenario B to simplify the arithmetic.

| Reading (A) | Video (B) | Active recall (C) |
|---:|---:|---:|
| 4 | 6 | 8 |
| 5 | 7 | 9 |
| 6 | 8 | 10 |

### Step 1: State the hypotheses

H₀: The three population mean memory scores are equal.

H₁: At least one population mean differs from another.

Use a significance level of $\alpha=0.05$.

### Step 2: Calculate group means and the grand mean

$$
\bar{x}_A=\frac{4+5+6}{3}=5,\quad
\bar{x}_B=\frac{6+7+8}{3}=7,\quad
\bar{x}_C=\frac{8+9+10}{3}=9
$$

The grand mean is the mean of all nine observations:

$$
\bar{x}=\frac{63}{9}=7
$$

### Step 3: Calculate the between-group sum of squares (SSB)

Multiply each squared difference between the group mean and grand mean by the group size.

$$
SS_B=\sum_{j=1}^{k} n_j(\bar{x}_j-\bar{x})^2
$$

| Group | Calculation | SS |
|---|---|---:|
| Reading | $3(5-7)^2$ | 12 |
| Video | $3(7-7)^2$ | 0 |
| Active recall | $3(9-7)^2$ | 12 |
| **Total** | | **24** |

### Step 4: Calculate the within-group sum of squares (SSW)

Subtract each observation from its group mean (or vice versa), square the differences and add them.

$$
SS_W=\sum_{j=1}^{k}\sum_{i=1}^{n_j}(x_{ij}-\bar{x}_j)^2
$$

| Group | Calculation | SS |
|---|---|---:|
| Reading | $(4-5)^2+(5-5)^2+(6-5)^2$ | 2 |
| Video | $(6-7)^2+(7-7)^2+(8-7)^2$ | 2 |
| Active recall | $(8-9)^2+(9-9)^2+(10-9)^2$ | 2 |
| **Total** | | **6** |

### Step 5: Calculate total sum of squares (SST)

$$
SS_T=\sum_{j=1}^{k}\sum_{i=1}^{n_j}(x_{ij}-\bar{x})^2=SS_B+SS_W=24+6=30
$$

### Step 6: Calculate degrees of freedom (df)

Here $k=3$ groups and $N=9$ total observations.

| Source | Formula | Calculation | df |
|---|---|---|---:|
| Between | $k-1$ | $3-1$ | 2 |
| Within | $N-k$ | $9-3$ | 6 |
| Total | $N-1$ | $9-1$ | 8 |

### Step 7: Calculate mean squares (MS)

$$
MS_B=\frac{SS_B}{df_B}=\frac{24}{2}=12
$$

$$
MS_W=\frac{SS_W}{df_W}=\frac{6}{6}=1
$$

### Step 8: Calculate the F-statistic

$$
F=\frac{MS_B}{MS_W}=\frac{12}{1}=12
$$

### Step 9: Make a statistical decision

Using an F-distribution table with numerator df = 2, denominator df = 6 and significance level .05, the critical F-value is approximately 5.143. Because 12 > 5.143, reject H₀.

Alternatively, use software or an F-distribution calculator to obtain the upper-tail probability:

$$
p=P(F_{2,6}\geq 12)=0.008
$$

Because $p<0.05$, reject H₀. There is statistically significant evidence that population mean memory scores are not all equal across learning methods. We do not yet know which pairs differ.

### Step 10: Construct the ANOVA table

| Source | SS | df | MS | F | p |
|---|---:|---:|---:|---:|---:|
| Between groups | 24 | 2 | 12 | 12 | .008 |
| Within groups (residuals) | 6 | 6 | 1 | | |
| Total | 30 | 8 | | | |

This is essentially the table produced by SPSS and R. The sample is intentionally tiny for hand calculations; it is not intended to demonstrate reliable assumption testing.

## 6. Assumptions

### One-way independent ANOVA

| Requirement or assumption | How to assess | What if violated? |
|---|---|---|
| Quantitative outcome suitable for mean comparisons | Measurement scale | Consider an appropriate alternative model |
| Independent observations | Study design | Use a method accounting for dependence |
| Approximately normal errors within groups | Residual Q-Q plots; Shapiro-Wilk as supplementary evidence | Consider severity, sample size and robust methods |
| Equal population variances | Residual plots, group SDs, Levene's test | Consider Welch's ANOVA |
| No severely influential outliers | Boxplots, residual diagnostics | Investigate and consider robust methods; do not automatically delete observations |

| Test | H₀ | H₁ |
|---|---|---|
| Shapiro-Wilk | The distribution being tested is normal | It is not normal |
| Levene's | Population variances are equal | At least one population variance differs |

For either test, $p<0.05$ provides evidence against H₀; $p\geq0.05$ does not prove the assumption holds. Consider plots, sample size and study design alongside test results. Moderate non-normality is often less concerning in reasonably large, balanced samples.

### Repeated-measures and mixed ANOVA

Observations from different participants should be independent; observations from the same participant are allowed to be dependent. Consider normality of relevant residuals or contrasts and, for mixed designs, variance/covariance assumptions across groups.

**Sphericity** means equal variances of pairwise difference scores. It applies to relevant within-subjects effects with more than two levels (including applicable interactions).

Mauchly's test: H₀ = sphericity holds; H₁ = sphericity does not hold. If violated, consider Greenhouse-Geisser corrected degrees of freedom and p-values. Sphericity is automatically satisfied for a within-subjects contrast with only two levels.

### Alternatives

| Problem | Potential alternative |
|---|---|
| Unequal variances in one-way independent ANOVA | Welch's ANOVA |
| Severe distributional problems in independent groups | Kruskal-Wallis or a suitable robust method |
| Severe distributional problems in repeated conditions | Friedman or a suitable robust method |
| Violation of sphericity | Greenhouse-Geisser correction or an appropriate mixed model |
| More complex dependence or incomplete repeated measurements | Consider a linear mixed-effects model |

Kruskal-Wallis and Friedman are rank-based tests and do not directly test equality of means.

## 7. Post-hoc tests: which groups differ?

A significant omnibus ANOVA does not establish that every group differs. Post-hoc tests investigate specific differences while controlling for multiple comparisons.

For the worked example, Tukey HSD yields:

| Comparison | Absolute mean difference | Significant at .05? |
|---|---:|---|
| Reading vs Video | 2 | No |
| Reading vs Active recall | 4 | Yes |
| Video vs Active recall | 2 | No |

Active recall has a significantly higher mean than reading. The other comparisons do not provide sufficient evidence of a difference.

| Method | When to use |
|---|---|
| Tukey HSD | All pairwise comparisons in independent groups with equal variances |
| Games-Howell | Pairwise comparisons in independent groups with unequal variances |
| Bonferroni or Holm adjustment | Adjusting a family of comparisons for multiplicity |
| Dunnett | Comparing multiple independent treatment groups with a control |
| Adjusted paired contrasts / estimated marginal means | Comparisons of repeated conditions or factorial effects, accounting for design |

Planned contrasts may be tested without requiring a significant omnibus test first, depending on the analysis plan and multiplicity control.

## 8. Two-way ANOVA: main effects and interaction

Suppose these are the observed cell means from a balanced 3 × 2 study:

| Learning method | 6 hours of sleep | 8 hours of sleep | Marginal mean |
|---|---:|---:|---:|
| Reading | 50 | 60 | 55 |
| Video | 55 | 70 | 62.5 |
| Active recall | 60 | 90 | 75 |
| **Marginal mean** | **55** | **73.33** | |

- **Main effect of learning method:** compare 55, 62.5 and 75, averaging across sleep durations.
- **Main effect of sleep duration:** compare 55 and 73.33, averaging across methods.
- **Interaction:** the difference between sleep conditions is 10 points for reading, 15 for video and 30 for active recall. The effect of sleep appears to depend on learning method.

Contrast this with the following illustrative means:

| Learning method | 6 hours | 8 hours | Difference |
|---|---:|---:|---:|
| Reading | 50 | 60 | 10 |
| Video | 60 | 70 | 10 |
| Active recall | 70 | 80 | 10 |

Here the sleep difference is constant: there is no interaction pattern in these cell means. On an interaction plot, the lines would be parallel. Non-parallel lines suggest an interaction pattern, but statistical testing is required to establish evidence of a population interaction.

Cell means alone are not enough to calculate a conventional factorial F-test; we also need information about residual variability and the study design. When an interaction is significant, investigate simple effects or appropriate contrasts before making broad statements about main effects.

## 9. Performing one-way ANOVA in SPSS

### Step 1: Enter the data

Each row is one independent participant. Set `Method` to Nominal and `Score` to Scale.

| ID | Method | Score |
|---:|---:|---:|
| 1 | 1 | 4 |
| 2 | 1 | 5 |
| 3 | 1 | 6 |
| 4 | 2 | 6 |
| 5 | 2 | 7 |
| 6 | 2 | 8 |
| 7 | 3 | 8 |
| 8 | 3 | 9 |
| 9 | 3 | 10 |

Value labels: 1 = Reading, 2 = Video, 3 = Active recall.

### Step 2: Explore the data

**Analyze → Descriptive Statistics → Explore**

- Dependent List: Score.
- Factor List: Method.
- Plots: boxplots and normality plots with tests.

### Step 3: Run the test

**Analyze → Compare Means → One-Way ANOVA**

- Dependent List: Score.
- Factor: Method.
- Options: Descriptive statistics, Homogeneity of variance test, Welch (if needed).
- Post Hoc: Tukey or Games-Howell, as appropriate.

### Step 4: Interpret the output

| Output | What to read |
|---|---|
| Descriptives | Group means, SDs and sample sizes |
| Test of Homogeneity of Variances | Levene's test |
| ANOVA | F, numerator and denominator df, Sig. (p-value) |
| Robust Tests of Equality of Means | Welch's test, if appropriate |
| Multiple Comparisons | Adjusted p-values and confidence intervals |
| Effect Sizes (if available) | Magnitude of the observed effect |

### Other ANOVA designs in SPSS

| Test | Menu path |
|---|---|
| Two-way independent ANOVA | Analyze → General Linear Model → Univariate |
| One-way or two-way repeated-measures ANOVA | Analyze → General Linear Model → Repeated Measures |
| Mixed ANOVA | Analyze → General Linear Model → Repeated Measures; add a between-subjects factor |

For independent designs, use one row per participant with columns for factors and the outcome. In the SPSS Repeated Measures dialogue, use wide-format data: one row per participant and separate score columns for repeated conditions. Menu labels may vary slightly by version.

## 10. Performing one-way ANOVA in R

```r
data <- data.frame(
  method = factor(rep(c("Reading", "Video", "Active recall"), each = 3),
                  levels = c("Reading", "Video", "Active recall")),
  score = c(4, 5, 6, 6, 7, 8, 8, 9, 10)
)

# Explore group means and variability
aggregate(score ~ method, data = data, FUN = mean)
aggregate(score ~ method, data = data, FUN = sd)
boxplot(score ~ method, data = data)

# Fit the model
model <- aov(score ~ method, data = data)
summary(model)
```

Expected output (formatting may differ):

```text
            Df Sum Sq Mean Sq F value Pr(>F)
method       2     24      12      12  0.008
Residuals    6      6       1
```

```r
# Residual diagnostics
plot(model, which = 1)
qqnorm(residuals(model))
qqline(residuals(model))
shapiro.test(residuals(model))

# Install car once if needed: install.packages("car")
car::leveneTest(score ~ method, data = data)

# Tukey post-hoc comparisons
TukeyHSD(model)

# Welch's ANOVA (if appropriate)
oneway.test(score ~ method, data = data, var.equal = FALSE)

# F critical value and p-value for the hand calculation
qf(0.95, df1 = 2, df2 = 6)
pf(12, df1 = 2, df2 = 6, lower.tail = FALSE)
```

For a balanced two-way independent design, with a factor column `sleep` in the dataset, the model would be `aov(score ~ method * sleep, data = factorial_data)`. The `*` includes both main effects and their interaction. Repeated-measures and mixed designs require models that account for participant-level dependence.

## 11. Effect size

A p-value describes evidence against H₀. An effect size describes the magnitude of an observed effect.

For one-way independent ANOVA, eta-squared is:

$$
\eta^2=\frac{SS_B}{SS_T}=\frac{24}{30}=0.80
$$

In this sample, 80% of the total observed variation in scores is accounted for by differences between learning-method groups.

```r
# Eta-squared for the one-way model
ss <- summary(model)[[1]][["Sum Sq"]]
ss[1] / sum(ss)
```

Common rough benchmarks for eta-squared are .01 (small), .06 (medium) and .14 (large). Interpret effect sizes in the research context; these benchmarks are not universal. Omega-squared is another option with less upward bias. Partial eta-squared is commonly reported for factorial and repeated-measures ANOVA and should not be confused with ordinary eta-squared.

## 12. Reporting results (APA style)

**Significant result:**

> A one-way ANOVA indicated a statistically significant difference in memory scores across learning methods, *F*(2, 6) = 12.00, *p* = .008, η² = .80. Tukey post-hoc comparisons indicated that the active recall group (*M* = 9, *SD* = 1) scored significantly higher than the reading group (*M* = 5, *SD* = 1). The remaining pairwise comparisons were not statistically significant.

**Non-significant result (a separate hypothetical example):**

> A one-way ANOVA found no statistically significant difference in memory scores across learning methods, *F*(2, 27) = 0.85, *p* = .439.

In a full report, also include descriptive statistics for all groups, effect sizes and relevant confidence intervals, and describe assumption checks. A non-significant result does not demonstrate equality.

## 13. Analysis workflow

1. Identify the research question, DV, factors and whether each factor is between- or within-subjects.
2. Choose an appropriate ANOVA and state the hypotheses.
3. Explore the data and assess assumptions.
4. Run ANOVA or a suitable alternative.
5. Interpret F, degrees of freedom and p-values. For factorial designs, examine interactions.
6. Investigate relevant comparisons with appropriate multiplicity control.
7. Report descriptive statistics, test results, effect sizes and conclusions in context.

## 14. Practice exercises

### Exercise A: Choose the test

1. Different participants use one of three learning methods.
2. Each participant uses all three learning methods.
3. Each participant uses one learning method and one sleep duration.
4. Each participant experiences every combination of method and sleep duration.
5. Each participant uses all three learning methods but is assigned to only one sleep duration.

<details>
<summary>Answers</summary>

1. One-way independent ANOVA.
2. One-way repeated-measures ANOVA.
3. Two-way independent ANOVA.
4. Two-way repeated-measures ANOVA.
5. Mixed ANOVA.

</details>

### Exercise B: Calculate ANOVA by hand

Suppose nine independent participants obtain the following memory scores:

| Reading | Video | Active recall |
|---:|---:|---:|
| 2 | 5 | 8 |
| 3 | 6 | 9 |
| 4 | 7 | 10 |

State the hypotheses, calculate the group means, grand mean, sums of squares, degrees of freedom, mean squares and F-statistic. Make a decision at the 5% significance level. Calculate eta-squared.

<details>
<summary>Worked solution</summary>

H₀: All three population mean scores are equal. H₁: Not all population means are equal.

Group means: 3, 6 and 9. Grand mean: 6.

$$
SS_B=3(3-6)^2+3(6-6)^2+3(9-6)^2=54
$$

$$
SS_W=2+2+2=6,\quad SS_T=54+6=60
$$

| Source | SS | df | MS | F | p |
|---|---:|---:|---:|---:|---:|
| Between | 54 | 2 | 27 | 27 | .001 |
| Within | 6 | 6 | 1 | | |
| Total | 60 | 8 | | | |

$$
F=\frac{27}{1}=27,\quad \eta^2=\frac{54}{60}=0.90
$$

Since $p=0.001<0.05$, reject H₀. There is evidence that population mean memory scores are not all equal. Post-hoc comparisons are needed to identify specific differences.

</details>

### Exercise C: Interpret the results

1. ANOVA gives p = .023. Does this mean all groups differ?
2. ANOVA gives p = .31. Does this prove equal population means?
3. Levene's test gives p = .012 for independent groups. Which alternative ANOVA could you consider?
4. A two-way ANOVA finds a significant learning method × sleep duration interaction. What does this mean?

<details>
<summary>Answers</summary>

1. No. There is evidence that not all means are equal; investigate specific comparisons.
2. No. There is insufficient evidence to reject equality of means.
3. Welch's ANOVA for a one-way independent design; Games-Howell for pairwise comparisons if appropriate.
4. There is evidence that the effect of learning method depends on sleep duration (equivalently, that the sleep effect depends on method).

</details>

## 15. Quick reference

| Question | Answer |
|---|---|
| What does ANOVA test? | Differences in population means. |
| Why analysis of variance? | It tests mean differences by comparing sources of variability. |
| What does one-way mean? | One factor, not one group. |
| Is a factor the same as a group? | No. A factor is an IV; its levels or combinations of levels define groups or conditions. |
| How many groups are in a 3 × 2 independent design? | Six groups (cells), formed by combining three levels of one factor with two levels of another. |
| Independent vs repeated-measures? | Different participants vs the same participants across conditions. |
| Mixed ANOVA? | Both between-subjects and within-subjects factors. |
| What is SS? | Sum of squared deviations. |
| What is MS? | Sum of squares divided by degrees of freedom. |
| What is F? | A ratio of appropriate mean squares; for one-way independent ANOVA, between-group MS divided by within-group MS. |
| What if p is below .05? | Reject H₀ at the 5% level. |
| What if p is .05 or above? | Fail to reject H₀ when using the convention p < .05. |
| Does significant ANOVA mean every group differs? | No. At least one population mean differs under the alternative. |
| Which groups differ? | Use appropriate contrasts or post-hoc tests. |
| What is a main effect? | The effect of one factor averaging across levels of another factor. |
| What is an interaction? | The effect of one factor depends on another factor. |
| What is sphericity? | Equality of variances of pairwise difference scores. |
| What if variances are unequal? | Consider Welch's one-way independent ANOVA. |
| What should I report? | Descriptive statistics, F, df, p, effect size and relevant comparisons. |

**Key takeaway:** In one-way independent ANOVA, we investigate whether differences between group means are sufficiently large relative to within-group variability to provide evidence that population means are not all equal.
