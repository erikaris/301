# Understanding and interpreting boxplots

## 1. What does a boxplot tell us?

A boxplot summarises the distribution of numerical data and allows us to compare distributions across groups. It provides information about central tendency, dispersion, potential skewness and outliers.

![Annotated boxplot showing quartiles, median, whiskers, IQR and a potential outlier](images/boxplot_anatomy.png)

| Component | Meaning |
|---|---|
| Median (Q2) | Middle value of the ordered dataset |
| Q1 | 25th percentile |
| Q3 | 75th percentile |
| IQR | Q3 − Q1; spread of the middle 50% of observations |
| Lower whisker | Lowest observed value within the fences |
| Upper whisker | Highest observed value within the fences |
| Outliers | Observations flagged as unusually distant under the boxplot rule |

Under the usual Tukey convention, whiskers extend to the most extreme observations within the following limits:

$$
\text{Lower fence} = Q_1 - 1.5 \times \mathrm{IQR}
$$

$$
\text{Upper fence} = Q_3 + 1.5 \times \mathrm{IQR}
$$

Observations beyond these limits are flagged as potential outliers. The whiskers end at observed values, not necessarily at the fences themselves.

## 2. Example: Comparing exam scores across teaching methods

Suppose a researcher wants to compare exam scores between students taught using two different teaching methods, with 20 students in each group.

![Boxplots of exam scores for Method A and Method B](images/exam_scores_boxplot.png)

*Figure 1. Distribution of exam scores across two teaching methods using hypothetical summary statistics.*

| Statistic | Method A | Method B |
|---|---:|---:|
| Sample size | 20 | 20 |
| Median | 75 | 48 |
| Q1 | 65 | 40 |
| Q3 | 85 | 60 |
| IQR | 20 | 20 |
| Lower whisker | 50 | 30 |
| Upper whisker | 98 | 78 |

## 3. How to interpret a boxplot

| Aspect | Question to ask | Interpretation in this example |
|---|---|---|
| Central tendency | Which group has a higher median? | Method A |
| Dispersion | Which group has a larger IQR? | Both groups have the same IQR, indicating equal spread within the middle 50% |
| Skewness | Is the median centrally positioned? Are the whiskers balanced? | Method A appears approximately symmetric, while Method B may be somewhat right-skewed |
| Overlap | How much do the distributions overlap? | The boxes do not overlap, but the whiskers do |
| Outliers | Are there any unusually extreme observations? | No potential outliers are displayed |

### Understanding skewness

![Three horizontal boxplots illustrating symmetric, right-skewed and left-skewed patterns](images/boxplot_skewness.png)

| Shape | Typical boxplot pattern |
|---|---|
| Approximately symmetric | Median near the centre of the box, with similar whisker lengths |
| Right-skewed (positive skewness) | Median often closer to Q1, with a longer tail towards higher values |
| Left-skewed (negative skewness) | Median often closer to Q3, with a longer tail towards lower values |

A boxplot can provide indications of skewness, but it cannot establish whether the data are normally distributed. Histograms and Q-Q plots can be used for further assessment.

## 4. Example academic writing

> Figure 1 shows the distribution of exam scores across the two teaching methods. Method A had a higher median exam score (median = 75, IQR = 20) than Method B (median = 48, IQR = 20). Both groups exhibited the same degree of variability within the middle 50% of observations. Method A appeared approximately symmetric, while Method B showed some indication of positive skewness. No potential outliers were identified in either group.

## 5. Important considerations

- A boxplot describes the distribution of data but cannot establish statistical significance.
- Overlapping boxes do not necessarily indicate a non-significant difference.
- Non-overlapping boxes do not necessarily indicate a statistically significant difference.
- A symmetric boxplot does not necessarily indicate a normal distribution.
- Potential outliers are not necessarily errors and should not be automatically removed.
- A longer box indicates a larger IQR, not necessarily a larger standard deviation.

An appropriate statistical test is required to assess whether the observed differences are statistically significant.
