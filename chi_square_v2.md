# Chi-square tests: a practical guide for beginners (with SPSS and R)

How do we find out whether two categorical variables are associated? How do we test whether the frequencies in a dataset follow an expected distribution? Chi-square (χ²) tests help answer these questions by comparing observed counts with counts expected under a null hypothesis.

This tutorial explains how to choose a test, run it in SPSS and R, and interpret the results. All datasets are hypothetical.

## 1. Which chi-square test should you use?

| Test | Research question | Null hypothesis (H₀) | Alternative hypothesis (H₁) | Example |
|---|---|---|---|---|
| Goodness-of-fit | Does one categorical variable follow specified proportions? | The population proportions follow the specified distribution. | At least one population proportion differs from its specified value. | Are patients equally distributed across three severity levels? |
| Independence | Are two categorical variables associated? | The two variables are independent (no association). | The two variables are not independent (there is an association). | Is education associated with voting? |
| Homogeneity | Is the distribution of a categorical response the same across independent populations? | The response distribution is the same across all populations. | The response distribution differs between at least two populations. | Does policy support differ between regions? |

### Goodness-of-fit versus homogeneity: what is being compared?

Both tests compare categorical distributions, but the key difference is where the expected proportions come from.

| Feature | Goodness-of-fit | Homogeneity |
|---|---|---|
| Comparison | One observed distribution against a specified distribution | Observed distributions across independent groups |
| Expected proportions | Specified in advance | Estimated from the pooled data under H₀ |
| Example question | Are three political parties equally popular? | Are political party preferences distributed in the same way across regions? |

**Goodness-of-fit example:** Survey 120 people and observe 60, 30 and 30 supporters of parties A, B and C. To test equal popularity, specify expected proportions of one-third each (40 respondents per party).

- **H₀:** All three parties have equal population support.
- **H₁:** At least one party's population proportion differs from one-third.

The specified proportions need not be equal: a researcher could instead test a predefined distribution of 50%, 30% and 20%.

**Homogeneity example:** Independently sample 100 people from each of three regions.

| Region | Party A | Party B | Party C | Total |
|---|---:|---:|---:|---:|
| North | 50 | 30 | 20 | 100 |
| Midlands | 30 | 40 | 30 | 100 |
| South | 20 | 30 | 50 | 100 |
| Total | 100 | 100 | 100 | 300 |

- **H₀:** The distribution of party preferences is the same across all three regions.
- **H₁:** The distribution differs between at least two regions.

Under H₀, the expected proportions are calculated from the pooled sample. Here, each party has 100 out of 300 supporters, so the expected count is 33.33 per party in each region. The pooled proportions happen to be equal in this example, but they need not be. The test asks whether the regions share a common distribution, not whether parties are equally popular.

**Quick way to remember:** Goodness-of-fit asks whether a distribution matches specified proportions; independence asks whether two categorical variables are associated; homogeneity asks whether independent populations share the same distribution.

### Are these three tests mathematically different?

All three tests use the same Pearson chi-square statistic:

```math
\chi^2=\sum\frac{(O-E)^2}{E}
```

However, goodness-of-fit differs in how expected frequencies and degrees of freedom are calculated. Independence and homogeneity are mathematically identical: for the same contingency table and test settings, they produce the same statistic, degrees of freedom and p-value. Their main differences lie in the research question, sampling design, hypotheses and interpretation.

| Component | Goodness-of-fit | Independence | Homogeneity |
|---|---|---|---|
| Sampling design | One sample, one categorical variable | One sample, two categorical variables | Independent samples from different groups or populations |
| Main objective | Compare with specified proportions | Test association | Compare response distributions across groups |
| Expected frequency | $`E_i=Np_i`$ | $`E_{ij}=R_iC_j/N`$ | $`E_{ij}=R_iC_j/N`$ |
| Degrees of freedom | $`k-1`$ (see note below) | $`(r-1)(c-1)`$ | $`(r-1)(c-1)`$ |
| Reference distribution | Chi-square | Chi-square | Chi-square |
| SPSS | Chi-Square (Legacy Dialogs) | Crosstabs | Crosstabs |
| R | `chisq.test()` | `chisq.test()` | `chisq.test()` |

Here, N is the total sample size, pᵢ is the hypothesised proportion for category i, Rᵢ is the row total, Cⱼ is the column total, k is the number of categories, and r and c are the numbers of rows and columns. The goodness-of-fit degrees of freedom assume that the probabilities are fully specified in advance; adjustments may be necessary when parameters are estimated from the data.

### Independence versus homogeneity: same data, different study designs

Suppose we observe the following data:

| Region | Support policy | Oppose policy | Total |
|---|---:|---:|---:|
| North | 30 | 20 | 50 |
| South | 20 | 30 | 50 |
| Total | 50 | 50 | 100 |

**Scenario A: Test of independence**

A researcher randomly samples 100 people from a national population and records their region of residence and policy preference.

- Research question: Is region of residence associated with policy preference?
- **H₀:** Region of residence and policy preference are independent.
- **H₁:** Region of residence and policy preference are associated.

**Scenario B: Test of homogeneity**

A researcher independently samples 50 respondents from the North and 50 from the South and records their policy preferences.

- Research question: Is the distribution of policy preferences the same across regions?
- **H₀:** The distribution of policy preferences is the same across regions.
- **H₁:** The distribution of policy preferences differs between regions.

In both scenarios, every expected cell count is 25. The results are identical using Pearson's test without Yates' continuity correction:

| Statistic | Independence | Homogeneity |
|---|---:|---:|
| Chi-square | 4.000 | 4.000 |
| Degrees of freedom | 1 | 1 |
| p-value | .0455 | .0455 |
| Cramér's V | .200 | .200 |
| Decision at α = .05 | Reject H₀ | Reject H₀ |

```r
# Enter the observed counts row by row
regions <- matrix(c(30, 20, 20, 30), nrow = 2, byrow = TRUE)
# Run the uncorrected Pearson chi-square test for either study design
chisq.test(regions, correct = FALSE)
```

**Reporting independence:** There was a statistically significant association between region of residence and policy preference, χ²(1, N = 100) = 4.00, p = .046, V = .20.

**Reporting homogeneity:** The distribution of policy preferences differed significantly between regions, χ²(1, N = 100) = 4.00, p = .046, V = .20.

In both cases, 60% of northern respondents supported the policy, compared with 40% of southern respondents. The substantive pattern is the same; the study design determines how we frame the inference.

For paired binary observations (e.g. the same people before and after an intervention), use McNemar's test. For small independent contingency tables, consider Fisher's exact test.

## 2. The basic idea: observed and expected counts

- **Observed counts (O):** the frequencies actually recorded in the data.
- **Expected counts (E):** the frequencies predicted under the null hypothesis (H₀).

All three tests use the Pearson chi-square statistic introduced in Section 1. Each cell contributes $(O-E)^2/E$ to the total statistic.

A larger statistic indicates a greater discrepancy between observed and expected counts, relative to the expected counts. The p-value also depends on the degrees of freedom.

Choose a significance level before analysing the data (commonly α = 0.05). A p-value is the probability, assuming H₀ and the test assumptions are true, of obtaining a test statistic at least as extreme as the observed one.

- If p ≤ 0.05: reject H₀; there is statistically significant evidence against it.
- If p > 0.05: fail to reject H₀; there is insufficient evidence against it.

A nonsignificant result does not prove H₀, and a significant result does not establish causation or practical importance.

## 3. Assumptions to check

| Assumption | What to check |
|---|---|
| Categorical data | Use counts of observations, not means or percentages. |
| Mutually exclusive categories | Each observation belongs to one category per variable. |
| Independent observations | Each participant contributes once; account for clustering or repeated observations. |
| Adequate expected counts | For contingency tables, a common guideline is at least 80% of expected counts ≥ 5 and none < 1. For 2 × 2 tables and goodness-of-fit, aim for all expected counts ≥ 5. |

These expected-count rules are practical guidelines for the chi-square approximation, not universal guarantees. Check **expected**, not observed, counts. Normality is not required. If counts are too sparse, consider an exact or simulation-based test. Complex survey designs may require design-adjusted tests.

## 4. Chi-square goodness-of-fit test

### When to use it

Use this test when you have one categorical variable and want to compare its observed distribution with prespecified proportions. The expected proportions need not be equal.

### Worked example: patient severity

**Research question:** Are patients equally distributed across mild, moderate and severe categories?

**H₀:** The population proportions are equal: p(mild) = p(moderate) = p(severe) = 1/3.

**H₁:** At least one population proportion differs from its hypothesised value.

Suppose we observe 120 independent patients. If the three categories are equally common, we expect 120 × 1/3 = 40 patients in each category.

| Severity | Observed | Expected | (O − E)²/E |
|---|---:|---:|---:|
| Mild | 60 | 40 | 10.0 |
| Moderate | 30 | 40 | 2.5 |
| Severe | 30 | 40 | 2.5 |
| Total | 120 | 120 | 15.0 |

Expected counts are calculated as E = N × hypothesised proportion. All are above 5.

χ² = 15; degrees of freedom = 3 − 1 = 2; p = 0.0005531. The degrees-of-freedom formula k − 1 assumes the probabilities are fully specified in advance.

### How to run it in SPSS

1. Enter one row per patient and a column named `severity` (e.g. 1 = Mild, 2 = Moderate, 3 = Severe).
2. If using the three aggregated rows instead, add a `frequency` column (60, 30, 30), then select **Data → Weight Cases → Weight cases by → frequency**.
3. Select **Analyze → Nonparametric Tests → Legacy Dialogs → Chi-Square**.
4. Move `severity` into Test Variable List. Choose **All categories equal** (or enter the prespecified expected values in category order).
5. Click OK. Turn off Weight Cases afterwards if used.

Expected SPSS-style output:

| Severity | Observed N | Expected N | Residual |
|---|---:|---:|---:|
| Mild | 60 | 40 | 20 |
| Moderate | 30 | 40 | −10 |
| Severe | 30 | 40 | −10 |

| Test statistic | Value |
|---|---:|
| Chi-square | 15.000 |
| df | 2 |
| Asymp. Sig. | .001 |

### How to run it in R

```r
# Enter the observed counts for each severity category
obs <- c(Mild = 60, Moderate = 30, Severe = 30)
# Specify the hypothesised proportions (must sum to 1)
p0 <- c(1/3, 1/3, 1/3)
# Perform the goodness-of-fit test
result <- chisq.test(obs, p = p0)
# Display the statistic, degrees of freedom and p-value
result
# Display expected counts
result$expected
# Calculate observed percentages
100 * prop.table(obs)
# Calculate Cohen's w, an effect size for goodness-of-fit
sqrt(unname(result$statistic) / sum(obs))
```

```text
Chi-squared test for given probabilities
X-squared = 15, df = 2, p-value = 0.0005531
```

### Interpretation and reporting

Since p < .05, reject H₀. The distribution differs significantly from equal proportions. Mild cases account for 50% of patients, compared with the expected 33.3%. The overall test does not establish that every category differs significantly from its expected proportion. Cohen's w is .354.

> A chi-square goodness-of-fit test indicated that patient severity differed from an equal distribution, χ²(2, N = 120) = 15.00, p < .001, w = .35. Mild cases were more common than expected (50% compared with 33.3%).

## 5. Chi-square tests of independence and homogeneity

### When to use it

Use the independence test to investigate whether two categorical variables are associated. Use the homogeneity test to compare a categorical response across independently sampled groups. The calculations, assumptions and software procedures below apply to both. See Section 1 for the distinction in study design and hypotheses.

### Worked example: education and voting

**Research question:** Is educational attainment associated with voting behaviour?

**H₀:** Education and voting behaviour are independent in the population.

**H₁:** Education and voting behaviour are associated in the population.

Suppose 150 independent respondents give the following responses.

| Education | Voted | Did not vote | Total | Voted (%) |
|---|---:|---:|---:|---:|
| Secondary | 20 | 30 | 50 | 40% |
| Further | 30 | 20 | 50 | 60% |
| University | 40 | 10 | 50 | 80% |
| Total | 90 | 60 | 150 | 60% |

If the variables were independent, the expected voting proportion would be 60% in every education group. Calculate each expected count as:

```math
E=\frac{\text{row total}\times\text{column total}}{\text{grand total}}
```

For secondary education and voted: E = 50 × 90 / 150 = 30. For secondary education and did not vote: E = 50 × 60 / 150 = 20.

| Education | Expected: voted | Expected: did not vote |
|---|---:|---:|
| Secondary | 30 | 20 |
| Further | 30 | 20 |
| University | 30 | 20 |

All expected counts are ≥ 5. Substituting the six observed and expected counts into the chi-square formula gives:

```math
\chi^2=3.333+5+0+0+3.333+5=16.667
```

Degrees of freedom = (rows − 1)(columns − 1) = (3 − 1)(2 − 1) = 2. The p-value is .0002404.

### How to run it in SPSS

For individual data, enter one row per respondent, with columns for education and voting. For aggregated counts, enter the following six rows:

| Education | Vote | Frequency |
|---|---:|---:|
| 1 | 1 | 20 |
| 1 | 0 | 30 |
| 2 | 1 | 30 |
| 2 | 0 | 20 |
| 3 | 1 | 40 |
| 3 | 0 | 10 |

Assign value labels in Variable View (education: 1 = Secondary, 2 = Further, 3 = University; vote: 1 = Voted, 0 = Did not vote).

1. For aggregated data only, select **Data → Weight Cases → Weight cases by → Frequency**.
2. Select **Analyze → Descriptive Statistics → Crosstabs**.
3. Put Education in Rows and Vote in Columns.
4. Under Statistics, select **Chi-square** and **Phi and Cramér's V**.
5. Under Cells, select **Observed**, **Expected**, **Row percentages** and **Adjusted standardized residuals**.
6. Click Continue → OK. Turn off Weight Cases afterwards if used.

### Understanding the SPSS output

**Crosstabulation:** examine the observed counts, expected counts and percentages shown in the tables above.

**Chi-Square Tests:**

| Test | Value | df | Asymp. Sig. |
|---|---:|---:|---:|
| Pearson Chi-Square | 16.667 | 2 | .000 |
| N of Valid Cases | 150 | | |

Footnote: 0 cells have expected counts below 5; minimum expected count = 20.

SPSS rounds small p-values to .000; report p < .001, not p = 0.

**Symmetric Measures:** Cramér's V = .333.

### How to run it in R

```r
# Create a table of observed counts, entering values row by row
votes <- matrix(c(20, 30, 30, 20, 40, 10), nrow = 3, byrow = TRUE)
# Label the education categories
rownames(votes) <- c('Secondary', 'Further', 'University')
# Label the voting categories
colnames(votes) <- c('Voted', 'Did not vote')
# Display counts and totals
addmargins(votes)
# Calculate percentages within each education group
100 * prop.table(votes, margin = 1)
# Perform Pearson's chi-square test
result <- chisq.test(votes, correct = FALSE)
# Print the test results
result
# Display expected counts
result$expected
# Check the smallest expected count
min(result$expected)
# Check the proportion of expected counts below five
mean(result$expected < 5)
# Display adjusted standardized residuals
result$stdres
# Calculate Cramér's V
sqrt(unname(result$statistic) / (sum(votes) * min(dim(votes) - 1)))
```

```text
Pearson's Chi-squared test
X-squared = 16.667, df = 2, p-value = 0.0002404
```

If you already have individual-level data in a data frame named `df`, use:

```r
# Convert two categorical columns to a contingency table
votes <- table(df$education, df$voting)
# Run the uncorrected Pearson test
chisq.test(votes, correct = FALSE)
```

### How strong is the association?

The p-value provides evidence against independence, but does not measure association strength. Cramér's V is an effect size for contingency tables:

```math
V=\sqrt{\frac{\chi^2}{N\min(r-1,c-1)}}
```

V ranges from 0 to 1. For tables with a smaller dimension of two, .10, .30 and .50 are rough small, medium and large benchmarks. These are not universal cutoffs. Here V = .333, suggesting a moderate association by those conventions.

For a 2 × 2 table, the magnitude of Phi is the same as Cramér's V.

### Which categories contribute to the association?

Examine row percentages first, then adjusted standardized residuals.

| Education | Voted | Did not vote |
|---|---:|---:|
| Secondary | −3.536 | 3.536 |
| Further | 0 | 0 |
| University | 3.536 | −3.536 |

A positive residual means more observations than expected; a negative residual means fewer. Absolute adjusted residuals above about 1.96 can flag unusual cells for exploration. Formal follow-up testing requires attention to multiple comparisons (e.g. Holm adjustment). A significant overall test does not mean all groups differ from one another.

### Interpretation and reporting

> A Pearson chi-square test indicated an association between education and voting behaviour, χ²(2, N = 150) = 16.67, p < .001, Cramér's V = .33. Voting was more common among university-educated respondents (80%) than among those with further (60%) or secondary education (40%).

This is an association, not proof that education causes people to vote.

### Another example: a 2 × 2 table in zoology

**Research question:** Is aggression associated with sex in pigeons?

**H₀:** Sex and aggression are independent in the population.

**H₁:** Sex and aggression are associated in the population.

| Sex | Aggressive | Not aggressive | Total |
|---|---:|---:|---:|
| Male | 30 | 10 | 40 |
| Female | 15 | 25 | 40 |

Expected counts in both rows are 22.5 and 17.5. Assuming independent birds, Pearson χ²(1, N = 80) = 11.429, p = .000723, V = .378. Aggression was observed in 75% of male and 37.5% of female pigeons. The sample odds ratio is (30 × 25)/(10 × 15) = 5.

```r
# Enter counts for the two sex categories
birds <- matrix(c(30, 10, 15, 25), nrow = 2, byrow = TRUE)
# Run Pearson's test without continuity correction
chisq.test(birds, correct = FALSE)
# Run the continuity-corrected version for comparison
chisq.test(birds, correct = TRUE)
```

In SPSS, follow the same Crosstabs procedure. R applies Yates' continuity correction by default to 2 × 2 tables; use `correct = FALSE` to match SPSS's uncorrected Pearson row.

## 6. What if expected counts are too small? Fisher's exact test

Fisher's exact test is an alternative to the Pearson test for sparse independent contingency tables.

**H₀:** Education and voting are independent (population odds ratio = 1 for a 2 × 2 table).

**H₁:** Education and voting are associated (odds ratio ≠ 1).

| Education | Voted | Did not vote |
|---|---:|---:|
| University | 8 | 2 |
| No university | 3 | 7 |

Expected counts in each row are 5.5 and 4.5. Half the cells are below 5, so Fisher's exact test is a sensible choice.

```r
# Enter the sparse table
small <- matrix(c(8, 2, 3, 7), nrow = 2, byrow = TRUE)
# Inspect expected counts
chisq.test(small, correct = FALSE)$expected
# Run a two-sided Fisher exact test
fisher.test(small)
```

In SPSS, select Chi-square in Crosstabs and read the Fisher's Exact Test two-sided significance row. The result is p = .06978. Fail to reject H₀ at .05, despite the observed difference (80% vs 30%). This illustrates why sample size and uncertainty matter.

For larger sparse tables, a Monte Carlo approximation may be useful:

```r
# Set a seed for reproducibility
set.seed(42)
# Estimate a conditional p-value using simulated tables
chisq.test(small, simulate.p.value = TRUE, B = 100000)
```

Choose the method based on the data and design, not which p-value is significant.

## 7. What if the observations are paired? McNemar's test

Use McNemar's test for paired binary responses, such as policy support before and after a debate among the same respondents.

**H₀:** The marginal probability of supporting the policy is the same before and after (both directions of switching are equally probable).

**H₁:** The marginal support probabilities differ.

| Before / After | Support | Oppose |
|---|---:|---:|
| Support | 20 | 5 |
| Oppose | 15 | 20 |

Only the discordant pairs (5 and 15) contribute to the test. The continuity-corrected McNemar statistic is 4.05, df = 1, p = .0442; the exact binomial alternative gives p = .04139.

```r
# Enter the paired transition table
paired <- matrix(c(20, 5, 15, 20), nrow = 2, byrow = TRUE)
# Run continuity-corrected McNemar's test
mcnemar.test(paired)
# Run the exact alternative using the 20 discordant pairs
binom.test(5, 20, p = 0.5)
```

In SPSS, select **Analyze → Descriptive Statistics → Crosstabs → Statistics → McNemar**. Use the same participant's before and after responses as the two variables. Reject H₀ at .05: support increased from 25/60 (41.7%) to 35/60 (58.3%). Do not use an ordinary independence test for these paired observations.

## 8. Chi-square or regression?

| Research question | Suggested method |
|---|---|
| Is habitat associated with nesting success (yes/no)? | Chi-square independence test |
| Is nesting success associated with habitat after adjusting for temperature and sex? | Multiple binary logistic regression |
| What predicts a continuous outcome? | Linear regression |
| What predicts event counts? | Poisson or negative binomial regression |

A basic chi-square test does not adjust for covariates. Regression can estimate adjusted associations and include interactions. Neither method automatically establishes causation.

## 9. Quick reference: common questions

| Question | Answer |
|---|---|
| One categorical variable versus specified proportions? | Goodness-of-fit. |
| Two categorical variables, independent observations? | Independence test (or homogeneity, depending on design). |
| Do my data need to be normal? | No. |
| What if expected counts are small? | Consider Fisher's exact or Monte Carlo methods. |
| What if I have repeated binary observations? | McNemar's test for two paired measurements. |
| What does p < .05 mean? | Evidence against H₀ at the 5% significance level. |
| What does p > .05 mean? | Insufficient evidence to reject H₀. |
| How strong is the association? | Use Cramér's V or Phi, alongside percentages. |
| Which categories contribute? | Inspect percentages and adjusted residuals. |
| Why do R and SPSS differ for a 2 × 2 table? | Check whether a continuity correction was applied. |
| Can I adjust for other variables? | Use a suitable regression or stratified method. |

In short, choose the test based on your research question and sampling design, check assumptions, interpret the p-value, and report the actual pattern in the data alongside an appropriate effect size.

*Note: Numerical examples are calculated from the displayed hypothetical counts. SPSS-style tables are illustrative reconstructions, not screenshots or software exports.*
