# **G-Square Test (Likelihood-Ratio Chi-Square Test): A Beginner's Guide**

## **1. Introduction**

When analysing categorical data, we often want to understand whether the frequencies observed in our data differ from what we would expect under a particular hypothesis.

For example:

- Are three brands equally popular among customers?
- Is smoking status associated with disease status?
- Does political party preference differ across educational groups?
- Is teaching method associated with examination outcomes?

Two statistical tests commonly used to investigate these questions are **Pearson's chi-square test** and the **G-square test**.

This tutorial explains what the G-square test is, when to use it, how to calculate it, how to perform it in SPSS and R, and how to interpret and report the results.

## **2. What is the G-square test?**

The G-square test (\\(G^2\\)) is a likelihood-ratio test used to compare observed frequencies with expected frequencies under a null hypothesis.

It is also known as the:

- G-test
- Likelihood-ratio chi-square test
- Log-likelihood ratio test
- Likelihood-ratio G-test

In SPSS Crosstabs output, it is labelled **Likelihood Ratio**.

Like Pearson's chi-square test, the G-square test can be used to determine whether the differences between observed and expected frequencies provide sufficient evidence against the null hypothesis.

### **2.1. Observed and expected frequencies**

Suppose a researcher asks 100 people about their preferred product.

Under the null hypothesis, all four products are equally popular.

### **Observed vs expected frequencies**

Observed

Expected

100 respondents, four product categories, and an expected frequency of 25 per category.

| Product | Observed frequency | Expected frequency |
| ------- | ------------------ | ------------------ |
| A       | 40                 | 25                 |
| B       | 30                 | 25                 |
| C       | 20                 | 25                 |
| D       | 10                 | 25                 |
| Total   | 100                | 100                |

**Observed frequency (O):** The actual number of observations in each category.

**Expected frequency (E):** The number of observations we would expect in each category if the null hypothesis were true.

Although the observed and expected frequencies are different, some differences may occur simply because of sampling variation.

The G-square test helps us determine whether these differences are sufficiently large to reject the null hypothesis.

## **3. G-square versus Pearson's chi-square**

Both tests belong to the family of chi-square-based statistical tests.

| Feature                | Pearson's chi-square                      | G-square                                  |
| ---------------------- | ----------------------------------------- | ----------------------------------------- |
| Symbol                 | \\(\chi^2\\)                              | \\(G^2\\)                                 |
| Other name             | Pearson's chi-squared test                | Likelihood-ratio chi-square test          |
| Data type              | Categorical frequencies                   | Categorical frequencies                   |
| Research objective     | Compare observed and expected frequencies | Compare observed and expected frequencies |
| Calculation            | Squared differences                       | Logarithmic ratios                        |
| Reference distribution | Approximately chi-square                  | Approximately chi-square                  |
| Degrees of freedom     | Same for equivalent hypotheses            | Same for equivalent hypotheses            |
| SPSS output            | Pearson Chi-Square                        | Likelihood Ratio                          |
| R function             | `chisq.test()`                            | `DescTools::GTest()`                      |

### **3.1. Mathematical difference**

Pearson's chi-square test statistic is:

\\[ \chi^2=\sum\frac{(O-E)^2}{E} \\]

The G-square test statistic is:

\\[ G^2=2\sum O\ln\left(\frac{O}{E}\right) \\]

Where:

| Symbol     | Meaning                            |
| ---------- | ---------------------------------- |
| \\(O\\)    | Observed frequency                 |
| \\(E\\)    | Expected frequency                 |
| \\(\ln\\)  | Natural logarithm                  |
| \\(\sum\\) | Sum across all categories or cells |

Pearson's chi-square measures discrepancies using squared differences between observed and expected counts.

G-square measures discrepancies using a likelihood ratio, which compares how well the null model explains the observed data with how well a more flexible model explains them.

### **3.2. Which test should we use?**

For many categorical data analyses, particularly when expected frequencies are sufficiently large, Pearson's chi-square and G-square produce similar results.

Pearson's chi-square is more commonly taught and used for standard contingency-table analysis. G-square is particularly useful when working within likelihood-based statistical frameworks, such as log-linear models and logistic regression.

Neither test is universally better than the other. G-square also does not automatically solve problems caused by small expected frequencies.

If a course or assignment specifically requires G-square, use the likelihood-ratio statistic.

## **4. Types of G-square tests**

There are three main applications of the G-square test when analysing categorical frequencies.

|                    | Goodness-of-fit                                                | Independence                                             | Homogeneity                                                    |
| ------------------ | -------------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------------- |
| Research objective | Compare an observed distribution with a specified distribution | Assess the association between two categorical variables | Compare categorical distributions across groups or populations |
| Data structure     | One categorical variable                                       | Two categorical variables                                | A categorical outcome across groups                            |
| Example            | Are four products equally popular?                             | Is product preference associated with education level?   | Does product preference differ across regions?                 |
| Null hypothesis    | The observed distribution follows the specified distribution   | The two variables are independent                        | The population distributions are the same across groups        |
| Degrees of freedom | \\(k-1\\)\*                                                    | \\((r-1)(c-1)\\)                                         | \\((r-1)(c-1)\\)                                               |

\*For goodness-of-fit tests with fully specified expected probabilities.

The distinction between independence and homogeneity lies primarily in the research objective and sampling design. Both use the same mathematical calculations.

## **5. Assumptions of the G-square test**

Before conducting a G-square test, check the following assumptions.

| Assumption                      | Explanation                                                                                      |
| ------------------------------- | ------------------------------------------------------------------------------------------------ |
| Categorical data                | The variables being analysed consist of categories.                                              |
| Frequency data                  | The analysis uses counts, not percentages, proportions or means.                                 |
| Independent observations        | Each observation is independent of the others.                                                   |
| Mutually exclusive categories   | Each observation belongs to only one category per variable.                                      |
| Sufficient expected frequencies | Expected frequencies must be sufficiently large for the chi-square approximation to be reliable. |
| Appropriate sampling design     | The sampling design should support the intended statistical inference.                           |

For contingency tables, a commonly used guideline is that:

- No expected frequency should be less than 1.
- At least 80% of expected frequencies should be 5 or greater.

For a one-variable goodness-of-fit test, a common introductory guideline is that all expected frequencies should be at least 5. These are practical guidelines for the chi-square approximation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://online.stat.psu.edu\&sz=32)

Analysis of Discrete Data+1



**Important:** These guidelines concern expected frequencies, not observed frequencies.

If expected frequencies are too small, consider an exact test or an appropriate Monte Carlo method. For a small 2 × 2 contingency table, Fisher's exact test is a common alternative.

## **6. G-square goodness-of-fit test**

### **6.1. Research question**

Are four products equally popular among customers?

Suppose we survey 100 customers and ask each customer to select their preferred product.

### **6.2. Dummy data**

| Product | Observed frequency |
| ------- | ------------------ |
| A       | 40                 |
| B       | 30                 |
| C       | 20                 |
| D       | 10                 |
| Total   | 100                |

We want to determine whether these preferences differ significantly from an equal distribution.

### **6.3. Formulate hypotheses**

**Null hypothesis (**\\(H_0\\)**):** All four products are equally popular.

\\[ H_0:p_A=p_B=p_C=p_D=0.25 \\]

**Alternative hypothesis (**\\(H_1\\)**):** At least one product's population preference proportion differs from 0.25.

Significance level:

\\[ \alpha=0.05 \\]

### **6.4. Calculation by hand**

**Step 1: Calculate expected frequencies.**

For a goodness-of-fit test:

\\[ E_i=n\times p_i \\]

Where \\(n\\) is the total sample size and \\(p_i\\) is the expected probability for category \\(i\\).

Since all products are assumed to be equally popular:

\\[ E=100\times0.25=25 \\]

**Step 2: Calculate each category's contribution to G-square.**

\\[ G^2=2\sum O\ln\left(\frac{O}{E}\right) \\]

For Product A:

\\[ 2(40)\ln\left(\frac{40}{25}\right) =37.600 \\]

Repeat this calculation for each category.

| Product | Observed (O) | Expected (E) | \\(O/E\\) | \\(2O\ln(O/E)\\) |
| ------- | ------------ | ------------ | --------- | ---------------- |
| A       | 40           | 25           | 1.60      | 37.600           |
| B       | 30           | 25           | 1.20      | 10.939           |
| C       | 20           | 25           | 0.80      | −8.926           |
| D       | 10           | 25           | 0.40      | −18.326          |
| Total   | 100          | 100          |           | 21.288           |

Individual contributions can be negative. However, the overall G-square statistic is non-negative.

\\[ G^2=21.288 \\]

**Step 3: Calculate degrees of freedom.**

For a goodness-of-fit test with fully specified probabilities:

\\[ df=k-1 \\]

Where \\(k\\) is the number of categories.

\\[ df=4-1=3 \\]

**Step 4: Obtain the p-value.**

Compare the calculated statistic with a chi-square distribution with three degrees of freedom.

\\[ p=0.0000917 \\]

The shaded region represents the rejection region at the 5% significance level. The p-value is the area to the right of the calculated G-square statistic.

**Step 5: Make a statistical decision.**

Since \\(p<0.05\\), reject the null hypothesis.

There is statistically significant evidence that the products are not equally popular.

### **6.5. Performing the test in R**

Install the `DescTools` package if necessary.

```
# Install the package (only needed once)
install.packages("DescTools")

# Load the package
library(DescTools)

# Define observed frequencies
observed <- c(A = 40, B = 30, C = 20, D = 10)

# Define expected probabilities
probabilities <- c(0.25, 0.25, 0.25, 0.25)

# Perform the G-square goodness-of-fit test
GTest(observed, p = probabilities, correct = "none")
```

Expected output:

```
Log likelihood ratio (G-test) goodness of fit test

data: observed
G = 21.288, X-squared df = 3,
p-value = 9.173e-05
```

The scientific notation `9.173e-05` means approximately 0.00009173.

**Alternative: Using base R without additional packages**

```
# Define observed frequencies
observed <- c(40, 30, 20, 10)

# Define expected probabilities
probabilities <- rep(0.25, 4)

# Calculate expected frequencies
expected <- sum(observed) * probabilities

# Select non-zero observed counts
positive <- observed > 0

# Calculate G-square
G2 <- 2 * sum(
  observed[positive] *
    log(observed[positive] / expected[positive])
)

# Calculate degrees of freedom
df <- length(observed) - 1

# Calculate the p-value
p_value <- pchisq(G2, df, lower.tail = FALSE)

# Display the results
data.frame(G2, df, p_value)
```

Output:

```
       G2 df      p_value
1 21.28803  3 9.172704e-05
```

### **6.6. Performing the test in SPSS**

The standard SPSS one-sample chi-square procedure provides Pearson's goodness-of-fit statistic, not G-square.

The G-square statistic can instead be calculated directly using SPSS syntax.

```
* Enter observed and expected frequencies.
DATA LIST FREE /product observed expected.

BEGIN DATA
1 40 25
2 30 25
3 20 25
4 10 25
END DATA.

* Calculate each category's contribution.
COMPUTE contribution = 0.
IF (observed > 0)
  contribution = 2 * observed * LN(observed / expected).

* Sum contributions across all categories.
AGGREGATE
  /OUTFILE=*
  /BREAK=
  /G2 = SUM(contribution).

* Calculate degrees of freedom.
COMPUTE df = 3.

* Calculate the p-value.
COMPUTE p_value = 1 - CDF.CHISQ(G2, df).

* Display the results.
FORMATS G2 (F10.3) p_value (F12.8).
LIST VARIABLES=G2 df p_value.
```

Expected output:

| G2     | df | p_value    |
| ------ | -- | ---------- |
| 21.288 | 3  | 0.00009173 |

Using R is generally more convenient for this particular test.

### **6.7. Reporting the results**

> A likelihood-ratio goodness-of-fit test was conducted to examine whether the four products were equally popular. The results indicated that product preferences differed significantly from an equal distribution, \\(G^2(3,N=100)=21.29,\ p<.001\\). Product A was the most frequently preferred product (40%), while Product D was the least frequently preferred (10%).

The significant result tells us that the overall distribution differs from the hypothesised distribution. It does not establish that every product differs significantly from every other product.

### **6.8. Comparing G-square and Pearson's chi-square results**

Using the same data:

```
# Perform Pearson's goodness-of-fit test
chisq.test(observed, p = probabilities)
```

| Test                 | Statistic | df | p-value | Decision         |
| -------------------- | --------- | -- | ------- | ---------------- |
| Pearson's chi-square | 20.000    | 3  | .000170 | Reject \\(H_0\\) |
| G-square             | 21.288    | 3  | .000092 | Reject \\(H_0\\) |

Although the statistics and p-values differ slightly, both tests lead to the same conclusion.

## **7. G-square test of independence**

### **7.1. Research question**

Is political party preference associated with education level?

Suppose we survey 200 respondents and collect information about their education level and preferred political party.

### **7.2. Variables**

| Variable         | Type                | Categories                |
| ---------------- | ------------------- | ------------------------- |
| Education level  | Ordinal categorical | Non-degree, Degree        |
| Party preference | Nominal categorical | Party A, Party B, Party C |

### **7.3. Dummy data**

| Education  | Party A | Party B | Party C | Total |
| ---------- | ------- | ------- | ------- | ----- |
| Non-degree | 50      | 30      | 20      | 100   |
| Degree     | 20      | 50      | 30      | 100   |
| Total      | 70      | 80      | 50      | 200   |

This arrangement of categorical frequencies is called a **contingency table**, also known as a crosstabulation.

### **7.4. Formulate hypotheses**

**Null hypothesis (**\\(H_0\\)**):** Education level and political party preference are independent.

**Alternative hypothesis (**\\(H_1\\)**):** Education level and political party preference are associated.

### **7.5. Descriptive analysis**

Before conducting the test, examine the percentages within each education group.

Party A

Party B

Party C

Non-degree (n = 100)

50%

30%

20%

Degree (n = 100)

20%

50%

30%

0%25%50%75%100%

Party A appears more popular among non-degree respondents, whereas Party B appears more popular among degree holders.

However, we need a statistical test to assess whether there is sufficient evidence of an association.

### **7.6. Calculation by hand**

**Step 1: Calculate expected frequencies.**

For a test of independence:

\\[ E\_{ij}=\frac{\text{Row total}\times\text{Column total}} {\text{Grand total}} \\]

For non-degree respondents who prefer Party A:

\\[ E=\frac{100\times70}{200}=35 \\]

For non-degree respondents who prefer Party B:

\\[ E=\frac{100\times80}{200}=40 \\]

Repeat for all cells.

| Education  | Party A | Party B | Party C | Total |
| ---------- | ------- | ------- | ------- | ----- |
| Non-degree | 35      | 40      | 25      | 100   |
| Degree     | 35      | 40      | 25      | 100   |
| Total      | 70      | 80      | 50      | 200   |

Under independence, we expect both education groups to have the same proportions of political preferences.

**Step 2: Calculate G-square.**

\\[ G^2=2\sum O\ln\left(\frac{O}{E}\right) \\]

| Education  | Party | Observed | Expected | \\(2O\ln(O/E)\\) |
| ---------- | ----- | -------- | -------- | ---------------- |
| Non-degree | A     | 50       | 35       | 35.667           |
| Non-degree | B     | 30       | 40       | −17.261          |
| Non-degree | C     | 20       | 25       | −8.926           |
| Degree     | A     | 20       | 35       | −22.385          |
| Degree     | B     | 50       | 40       | 22.314           |
| Degree     | C     | 30       | 25       | 10.939           |

Adding the unrounded contributions:

\\[ G^2=20.350 \\]

**Step 3: Calculate degrees of freedom.**

\\[ df=(r-1)(c-1) \\]

Where \\(r\\) is the number of rows and \\(c\\) is the number of columns.

\\[ df=(2-1)(3-1)=2 \\]

**Step 4: Calculate the p-value.**

\\[ p=0.0000381 \\]

**Step 5: Make a decision.**

Since \\(p<0.05\\), reject the null hypothesis.

There is statistically significant evidence of an association between education level and political party preference.

### **7.7. Performing the test in SPSS**

#### **Prepare the data**

In SPSS, a dataset can be organised in either individual-level or aggregated format.

**Individual-level data:** One row represents one respondent.

| Respondent | Education | Party |
| ---------- | --------- | ----- |
| 1          | 1         | 1     |
| 2          | 1         | 2     |
| 3          | 2         | 3     |
| 4          | 2         | 2     |
| ...        | ...       | ...   |

**Aggregated data:** One row represents a combination of categories, with a frequency variable.

| Education | Party | Frequency |
| --------- | ----- | --------- |
| 1         | 1     | 50        |
| 1         | 2     | 30        |
| 1         | 3     | 20        |
| 2         | 1     | 20        |
| 2         | 2     | 50        |
| 2         | 3     | 30        |

In Variable View, specify the following:

| Variable  | Type    | Value labels                          | Measure |
| --------- | ------- | ------------------------------------- | ------- |
| education | Numeric | 1 = Non-degree; 2 = Degree            | Ordinal |
| party     | Numeric | 1 = Party A; 2 = Party B; 3 = Party C | Nominal |
| frequency | Numeric | None                                  | Scale   |

#### **Weight the observations (aggregated data only)**

1. Go to **Data > Weight Cases**.
2. Select **Weight cases by**.
3. Move `frequency` into the Frequency Variable box.
4. Click OK.

Skip this step if each row already represents one individual respondent.

#### **Conduct the G-square test**

1. Go to **Analyze > Descriptive Statistics > Crosstabs**.
2. Move `education` into Row(s).
3. Move `party` into Column(s).
4. Click **Statistics**.
5. Select **Chi-square** and **Phi and Cramer's V**.
6. Click Continue.
7. Click **Cells**.
8. Select **Observed**, **Expected**, **Row percentages** and **Adjusted standardized residuals**.
9. Click Continue, then OK.

SPSS automatically calculates both Pearson's chi-square and the likelihood-ratio chi-square when the Chi-square option is selected.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.ibm.com\&sz=32)

IBM+1



There is no separate G-square option required.

#### **Alternative: SPSS syntax**

```
* Create the aggregated dataset.
DATA LIST FREE /education party frequency.

BEGIN DATA
1 1 50
1 2 30
1 3 20
2 1 20
2 2 50
2 3 30
END DATA.

* Label education categories.
VALUE LABELS education
  1 'Non-degree'
  2 'Degree'.

* Label political party categories.
VALUE LABELS party
  1 'Party A'
  2 'Party B'
  3 'Party C'.

* Weight cases using the frequency variable.
WEIGHT BY frequency.

* Conduct the analysis.
CROSSTABS
  /TABLES=education BY party
  /STATISTICS=CHISQ PHI
  /CELLS=COUNT EXPECTED ROW ASRESID.

* Turn off weighting after analysis.
WEIGHT OFF.
```

### **7.8. Understanding SPSS output**

The following tables are reconstructed examples of the relevant SPSS output.

**Output 1: Case Processing Summary**

| Cases   | N   | Percent |
| ------- | --- | ------- |
| Valid   | 200 | 100%    |
| Missing | 0   | 0%      |
| Total   | 200 | 100%    |

All 200 respondents are included in the analysis.

**Output 2: Crosstabulation**

| Education  | Statistic         | Party A | Party B | Party C |
| ---------- | ----------------- | ------- | ------- | ------- |
| Non-degree | Observed count    | 50      | 30      | 20      |
|            | Expected count    | 35      | 40      | 25      |
|            | Row percentage    | 50%     | 30%     | 20%     |
|            | Adjusted residual | 4.45    | −2.89   | −1.63   |
| Degree     | Observed count    | 20      | 50      | 30      |
|            | Expected count    | 35      | 40      | 25      |
|            | Row percentage    | 20%     | 50%     | 30%     |
|            | Adjusted residual | −4.45   | 2.89    | 1.63    |

This table helps us identify the pattern of association.

**Output 3: Chi-Square Tests**

### **Chi-Square Tests**

|                    | Value      | df    | Asymptotic Significance |
| ------------------ | ---------- | ----- | ----------------------- |
| Pearson Chi-Square | 19.857     | 2     | .000                    |
| Likelihood Ratio   | **20.350** | **2** | **.000**                |
| N of Valid Cases   | 200        |       |                         |

0 cells (0.0%) have expected counts less than 5. The minimum expected count is 25.00.

When interpreting G-square, focus on the **Likelihood Ratio** row.

| Output component        | Meaning             | Interpretation                         |
| ----------------------- | ------------------- | -------------------------------------- |
| Value                   | G-square statistic  | 20.350                                 |
| df                      | Degrees of freedom  | 2                                      |
| Asymptotic Significance | Approximate p-value | Less than .001                         |
| Expected count footnote | Assumption check    | Expected-frequency guideline satisfied |

SPSS displays `.000` because of rounding. The p-value is not zero and should be reported as \\(p<.001\\).

**Output 4: Symmetric Measures**

| Measure          | Value | Approximate significance |
| ---------------- | ----- | ------------------------ |
| Phi              | .315  | .000                     |
| Cramer's V       | .315  | .000                     |
| N of Valid Cases | 200   |                          |

Cramer's V provides information about the strength of the association, which is discussed in Section 9.

### **7.9. Performing the test in R**

```
# Load the required package
library(DescTools)

# Create a contingency table
observed <- matrix(
  c(50, 30, 20,
    20, 50, 30),
  nrow = 2,
  byrow = TRUE
)

# Assign row names
rownames(observed) <- c("Non-degree", "Degree")

# Assign column names
colnames(observed) <- c("Party A", "Party B", "Party C")

# Display observed frequencies
observed

# Display row and column totals
addmargins(observed)

# Calculate row percentages
prop.table(observed, margin = 1) * 100

# Perform the G-square test
GTest(observed, correct = "none")

# Perform Pearson's chi-square test for comparison
pearson <- chisq.test(observed, correct = FALSE)

# Display Pearson's chi-square result
pearson

# Display expected frequencies
pearson$expected

# Calculate Cramer's V
CramerV(observed)

# Calculate adjusted standardised residuals
round(pearson$stdres, 2)
```

The `DescTools::GTest()` function supports both contingency-table and goodness-of-fit tests.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://cran.rstudio.com\&sz=32)

cran.rstudio.com



**Expected output: G-square test**

```
Log likelihood ratio (G-test) test of independence

data: observed
G = 20.35, X-squared df = 2,
p-value = 3.811e-05
```

**Expected output: Pearson's chi-square test**

```
Pearson's Chi-squared test

data: observed
X-squared = 19.857, df = 2,
p-value = 4.876e-05
```

**Expected frequencies**

```
           Party A Party B Party C
Non-degree      35      40      25
Degree          35      40      25
```

**Cramer's V**

```
[1] 0.3150964
```

**Adjusted standardised residuals**

```
           Party A Party B Party C
Non-degree    4.45   -2.89   -1.63
Degree       -4.45    2.89    1.63
```

### **7.10. Reporting the results**

> A likelihood-ratio chi-square test was conducted to examine the association between education level and political party preference. The results indicated a statistically significant association, \\(G^2(2,N=200)=20.35,\ p<.001\\). Cramer's V was .315, suggesting a moderate association. Party A was preferred by 50% of non-degree respondents compared with 20% of degree holders.

## **8. G-square test of homogeneity**

### **8.1. Research question**

Does political party preference differ across three regions?

Suppose we independently sample 100 respondents from each region.

### **8.2. Dummy data**

| Region  | Party A | Party B | Party C | Total |
| ------- | ------- | ------- | ------- | ----- |
| North   | 50      | 30      | 20      | 100   |
| South   | 20      | 50      | 30      | 100   |
| Central | 35      | 40      | 25      | 100   |
| Total   | 105     | 120     | 75      | 300   |

### **8.3. Formulate hypotheses**

**Null hypothesis (**\\(H_0\\)**):** The distribution of political party preferences is the same across all three regions.

**Alternative hypothesis (**\\(H_1\\)**):** At least one region has a different distribution of political party preferences.

### **8.4. Calculate expected frequencies**

For North and Party A:

\\[ E=\frac{100\times105}{300}=35 \\]

The expected frequencies for all cells are:

| Region  | Party A | Party B | Party C |
| ------- | ------- | ------- | ------- |
| North   | 35      | 40      | 25      |
| South   | 35      | 40      | 25      |
| Central | 35      | 40      | 25      |

The G-square calculation is identical to the test of independence.

\\[ G^2=20.350 \\]

However, there are now three rows and three columns:

\\[ df=(3-1)(3-1)=4 \\]

### **8.5. Performing the test in SPSS**

Follow the same procedure as the test of independence in Section 7.7, replacing education with region as the row variable.

Expected Chi-Square Tests output:

| Test               | Value  | df | Sig. |
| ------------------ | ------ | -- | ---- |
| Pearson Chi-Square | 19.857 | 4  | .001 |
| Likelihood Ratio   | 20.350 | 4  | .000 |
| N of Valid Cases   | 300    |    |      |

### **8.6. Performing the test in R**

```
# Load the package
library(DescTools)

# Create a contingency table
observed <- matrix(
  c(50, 30, 20,
    20, 50, 30,
    35, 40, 25),
  nrow = 3,
  byrow = TRUE
)

# Assign row names
rownames(observed) <- c("North", "South", "Central")

# Assign column names
colnames(observed) <- c("Party A", "Party B", "Party C")

# Perform the G-square test
GTest(observed, correct = "none")

# Calculate expected frequencies
chisq.test(observed)$expected

# Calculate row percentages
prop.table(observed, margin = 1) * 100

# Calculate Cramer's V
CramerV(observed)
```

Expected results:

| Statistic          | Value   |
| ------------------ | ------- |
| G-square           | 20.350  |
| Degrees of freedom | 4       |
| p-value            | .000426 |
| Cramer's V         | .182    |
| Sample size        | 300     |

### **8.7. Reporting the results**

> A likelihood-ratio test of homogeneity indicated that political party preferences differed significantly across the three regions, \\(G^2(4,N=300)=20.35,\ p<.001\\). Cramer's V was .182.

The significant result indicates that at least one regional distribution differs. Further analysis is required to establish which regions differ from one another.

## **9. Measuring the strength of association**

### **9.1. Why is G-square alone insufficient?**

The G-square statistic and its p-value tell us whether there is statistical evidence against the null hypothesis.

However, statistical significance does not necessarily indicate that an association is strong or practically important.

For contingency tables, a commonly used effect size is **Cramer's V**.

| Statistic                 | Question answered                                                     |
| ------------------------- | --------------------------------------------------------------------- |
| G-square                  | Is there statistically significant evidence of an association?        |
| p-value                   | How unusual is the observed test statistic under the null hypothesis? |
| Cramer's V                | How strong is the association?                                        |
| Row or column percentages | What is the pattern of the association?                               |
| Adjusted residuals        | Which cells show notable departures from expected frequencies?        |

### **9.2. Calculating Cramer's V**

Conventional Cramer's V is calculated using **Pearson's chi-square statistic**, not the G-square statistic.

\\[ V=\sqrt{\frac{\chi^2}{n\min(r-1,c-1)}} \\]

Using the independence example:

\\[ V=\sqrt{\frac{19.857}{200(1)}} \\]

\\[ V=0.315 \\]

For tables where the smaller dimension has two categories, commonly used rough benchmarks are:

| Cramer's V | Interpretation       |
| ---------- | -------------------- |
| 0          | No association       |
| 0.10       | Small association    |
| 0.30       | Moderate association |
| 0.50       | Large association    |
| 1          | Perfect association  |

These benchmarks are not universal. Interpretation depends on the contingency-table dimensions and the research context.

## **10. Identifying the pattern of association**

A significant G-square result does not tell us exactly which categories are responsible for the association.

Two useful approaches are:

### **10.1. Row or column percentages**

From the independence example:

| Education  | Party A | Party B | Party C |
| ---------- | ------- | ------- | ------- |
| Non-degree | 50%     | 30%     | 20%     |
| Degree     | 20%     | 50%     | 30%     |

We can see that Party A is more popular among non-degree respondents, while Party B is more popular among degree holders.

### **10.2. Adjusted standardised residuals**

Adjusted standardised residuals help identify cells where observed frequencies differ notably from expected frequencies.

\\[ R\_{ij}= \frac{O\_{ij}-E\_{ij}} {\sqrt{E\_{ij}(1-p\_{i+})(1-p\_{+j})}} \\]

Where \\(p\_{i+}\\) and \\(p\_{+j}\\) are the corresponding row and column proportions.

A positive residual indicates more observations than expected. A negative residual indicates fewer observations than expected.

### **Adjusted standardised residuals**

Party A

Party B

Party C

Non-degree

## **+4.45**

## **-2.89**

## **-1.63**

Degree

## **-4.45**

## **+2.89**

## **+1.63**

Fewer than expectedMore than expected

As an initial screening guideline:

| Adjusted residual       | Interpretation                                               |
| ----------------------- | ------------------------------------------------------------ |
| Greater than +1.96      | More observations than expected                              |
| Between −1.96 and +1.96 | No individually unusual departure at the unadjusted 5% level |
| Less than −1.96         | Fewer observations than expected                             |

When conducting formal post-hoc tests across multiple cells, consider a multiple-comparison adjustment such as Bonferroni or Holm.

## **11. Interactive demonstration**

The following example demonstrates how observed frequencies affect both G-square and Pearson's chi-square statistics.

Change the observed frequencies and compare the results.

## **G-square vs Pearson's chi-square**

Observed frequencies (editable)

|           | A  | B  | C  | Total   |
| --------- | -- | -- | -- | ------- |
| Group 1   |    |    |    | 100     |
| Group 2   |    |    |    | 100     |
| **Total** | 70 | 80 | 50 | **200** |

Expected frequencies under independence

|         | A     | B     | C     |
| ------- | ----- | ----- | ----- |
| Group 1 | 35.00 | 40.00 | 25.00 |
| Group 2 | 35.00 | 40.00 | 25.00 |

G-square

# **20.350**

p = < .001

Pearson's chi-square

# **19.857**

p = < .001

Degrees of freedom

# **2**

Cramer's V

# **0.315**

**G-square decision:** Reject the null hypothesis.

The expected-frequency guideline is satisfied.

No associationModerate associationStrong associationSmall sample

Things to observe:

- When observed and expected frequencies are identical, both test statistics equal zero.
- As the discrepancies increase, the test statistics generally increase.
- G-square and Pearson's chi-square do not necessarily produce identical statistics or p-values.
- Small expected frequencies can make the asymptotic p-values unreliable for both tests.

## **12. G-square in regression models**

G-square is not limited to contingency tables. It is also used to compare nested likelihood-based statistical models, including logistic regression and log-linear regression.

This explains why G-square is sometimes introduced in quantitative research methods courses alongside regression analysis.

The general likelihood-ratio statistic is:

\\[ G^2=-2\ln\left(\frac{L_0}{L_1}\right) \\]

Or equivalently:

\\[ G^2=2(\ln L_1-\ln L_0) \\]

Where:

| Symbol    | Meaning                                   |
| --------- | ----------------------------------------- |
| \\(L_0\\) | Maximised likelihood of the reduced model |
| \\(L_1\\) | Maximised likelihood of the full model    |

### **12.1. Example: Binary logistic regression**

**Research question:** Does education level predict whether someone votes?

| Education  | Voted | Did not vote | Total |
| ---------- | ----- | ------------ | ----- |
| Non-degree | 40    | 60           | 100   |
| Degree     | 60    | 40           | 100   |

Compare the following models:

| Model         | Specification            |
| ------------- | ------------------------ |
| Reduced model | Voting \~ Intercept only |
| Full model    | Voting \~ Education      |

The null hypothesis is that adding education does not improve the model fit.

The alternative hypothesis is that adding education improves the model fit.

### **12.2. Implementation in R**

```
# Create the dataset
voting <- data.frame(
  education = c("Non-degree", "Degree"),
  voted = c(40, 60),
  not_voted = c(60, 40)
)

# Convert education into a categorical variable
voting$education <- factor(
  voting$education,
  levels = c("Non-degree", "Degree")
)

# Fit the reduced logistic regression model
model_reduced <- glm(
  cbind(voted, not_voted) ~ 1,
  family = binomial,
  data = voting
)

# Fit the full logistic regression model
model_full <- glm(
  cbind(voted, not_voted) ~ education,
  family = binomial,
  data = voting
)

# Compare the two models using a likelihood-ratio test
anova(model_reduced, model_full, test = "Chisq")

# Display the regression coefficients
summary(model_full)

# Convert coefficients to odds ratios
exp(coef(model_full))
```

Expected output:

```
Analysis of Deviance Table

Model 1: cbind(voted, not_voted) ~ 1
Model 2: cbind(voted, not_voted) ~ education

  Resid. Df Resid. Dev Df Deviance Pr(>Chi)
1         1     8.054
2         0     0.000  1    8.054  0.00454
```

### **12.3. Implementation in SPSS**

1. Go to **Analyze > Regression > Binary Logistic**.
2. Place voting status in Dependent.
3. Place education in Covariates.
4. Specify education as categorical and select the appropriate reference category.
5. Click OK.
6. Examine the **Omnibus Tests of Model Coefficients** table.

Expected output:

|       | Chi-square | df | Sig. |
| ----- | ---------- | -- | ---- |
| Step  | 8.054      | 1  | .005 |
| Block | 8.054      | 1  | .005 |
| Model | 8.054      | 1  | .005 |

The chi-square statistic in this output is a likelihood-ratio statistic.

### **12.4. Interpretation**

> The likelihood-ratio test indicated that including education level significantly improved the logistic regression model compared with the intercept-only model, \\(G^2(1)=8.05,\ p=.005\\).

This application extends the same likelihood-ratio principle used in categorical frequency analysis.

## **13. Common mistakes and misconceptions**

| Mistake                                                             | Correct approach                                                        |
| ------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Thinking G-square is a typo for chi-square                          | G-square is a distinct likelihood-ratio statistic.                      |
| Thinking G-square and Pearson's chi-square are completely unrelated | They often test the same hypotheses using different statistics.         |
| Using percentages as observed frequencies                           | Use actual counts.                                                      |
| Checking observed counts instead of expected counts                 | Check expected frequencies when assessing the chi-square approximation. |
| Assuming G-square is always better for small samples                | Both tests can have unreliable asymptotic p-values with sparse data.    |
| Reporting SPSS significance as \\(p=0\\)                            | Report \\(p<.001\\).                                                    |
| Interpreting significance as a strong association                   | Examine an appropriate effect size.                                     |
| Assuming a non-significant result proves independence               | State that there is insufficient evidence of an association.            |
| Assuming a significant association implies causation                | Association alone does not establish causation.                         |
| Calculating conventional Cramer's V using G-square                  | Use Pearson's chi-square statistic.                                     |
| Reporting both tests simply because both are significant            | Select the appropriate test in advance and justify the choice.          |

## **14. Frequently asked questions**

### **Is G-square a chi-square test?**

Yes, in the sense that its reference distribution is approximately a chi-square distribution under appropriate conditions. However, it is not the same statistic as Pearson's chi-square.

### **Why is it called G-square?**

\\(G^2\\) is the conventional notation for the likelihood-ratio statistic in categorical data analysis. It is not calculated by squaring another statistic called G.

### **Can G-square be negative?**

The overall G-square statistic is non-negative. Individual cell contributions can be negative.

### **What happens if an observed frequency is zero?**

The contribution of that cell is defined as zero, using the mathematical limit:

\\[ \lim\_{O\to0^+}O\ln(O/E)=0 \\]

This avoids calculating the logarithm of zero directly.

An expected frequency of zero requires separate consideration of the model and table structure.

### **Can G-square be used with continuous data?**

The contingency-table version uses categorical frequencies. However, the general likelihood-ratio test can also be used to compare suitable statistical models involving continuous data.

### **Can G-square and Pearson's chi-square produce different conclusions?**

Yes. Their statistics and p-values can differ, particularly in smaller or sparse samples, or when the p-values are close to the chosen significance threshold.

### **Should I report both tests?**

Usually, reporting the selected and justified test is sufficient. Both may be reported when comparing statistical methods or when specifically required by an assignment.

Do not select whichever test gives the smaller p-value.

### **What is the difference between statistical significance and practical significance?**

Statistical significance concerns evidence against the null hypothesis. Practical significance concerns whether the observed difference or association is large enough to matter in the research context.

## **15. Quick reference**

| Component                       | Goodness-of-fit                                    | Independence                              | Homogeneity                   |
| ------------------------------- | -------------------------------------------------- | ----------------------------------------- | ----------------------------- |
| Number of categorical variables | One                                                | Two                                       | Outcome and grouping variable |
| Objective                       | Compare with a specified distribution              | Assess association                        | Compare distributions         |
| Expected frequency              | \\(np_i\\)                                         | Row total × column total / grand total    | Same as independence          |
| G-square formula                | \\(2\sum O\ln(O/E)\\)                              | Same                                      | Same                          |
| Degrees of freedom              | \\(k-1\\)\*                                        | \\((r-1)(c-1)\\)                          | \\((r-1)(c-1)\\)              |
| Reference distribution          | Chi-square                                         | Chi-square                                | Chi-square                    |
| SPSS                            | Manual calculation or suitable modelling procedure | Crosstabs > Chi-square                    | Crosstabs > Chi-square        |
| SPSS output name                | Depends on procedure                               | Likelihood Ratio                          | Likelihood Ratio              |
| R                               | `GTest(x, p=...)`                                  | `GTest(table)`                            | `GTest(table)`                |
| Possible alternative            | Exact or Monte Carlo goodness-of-fit test          | Fisher's exact test or Monte Carlo method | Exact or Monte Carlo method   |

\*When expected probabilities are fully specified.

## **16. Summary**

The G-square test is an alternative to Pearson's chi-square test for analysing categorical frequencies.

Both tests compare observed frequencies with expected frequencies under a null hypothesis. They differ primarily in the way their test statistics are calculated.

\\[ \boxed{ \begin{aligned} \text{Pearson:}\quad &\chi^2=\sum\frac{(O-E)^2}{E}\\\\[8pt] \text{G-square:}\quad &G^2=2\sum O\ln(O/E) \end{aligned} } \\]

Both can be used for goodness-of-fit, independence and homogeneity tests. G-square is also particularly relevant to likelihood-based statistical modelling.

When interpreting results, consider the assumptions, statistical significance, effect size and the pattern of observed frequencies together.

# **Additional notes: G-Square vs Chi-Square**

Here is the most important information to remember.

| Question                                                      | Answer                                                                |
| ------------------------------------------------------------- | --------------------------------------------------------------------- |
| What is G-square?                                             | Likelihood-ratio chi-square test.                                     |
| Is the research question different from Pearson's chi-square? | Generally no, for equivalent contingency-table tests.                 |
| Are the hypotheses different?                                 | No.                                                                   |
| Are the expected frequencies different?                       | No.                                                                   |
| Are the degrees of freedom different?                         | No.                                                                   |
| Are the assumptions different?                                | Broadly the same for standard contingency-table analyses.             |
| What is different?                                            | The formula for calculating the test statistic.                       |
| Where is G-square in SPSS?                                    | The Likelihood Ratio row in the Chi-Square Tests table.               |
| How do I interpret the p-value?                               | The same way as Pearson's chi-square.                                 |
| How do I measure association strength?                        | Cramer's V.                                                           |
| How do I perform G-square in R?                               | `DescTools::GTest()`.                                                 |
| What if the student is studying regression?                   | G-square may refer to a likelihood-ratio comparison of nested models. |

Summary in one sentence:

> G-square and Pearson's chi-square are two different ways of measuring the discrepancy between observed and expected frequencies, and we generally interpret their results in the same way.
