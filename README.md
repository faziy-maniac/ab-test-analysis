# A/B Test Analysis with Hypothesis Testing

## 1. Project Overview

This project analyses an A/B test conducted for an online shop between September 1 and September 21, 2026.

The experiment compares two landing pages:

- **Control group:** Old landing page (`old_page`)
- **Treatment group:** New landing page (`new_page`)

The objective is to determine whether the redesigned landing page improves the conversion rate.

## 2. Hypotheses

- **Null Hypothesis (H0):** The conversion rates of the old and new landing pages are equal.
- **Alternative Hypothesis (H1):** The conversion rates of the old and new landing pages are different.

Significance level: 0.05.

## 3. Data Cleaning

The dataset was checked for:

- Group and landing-page mismatches: 1,180
- Exact duplicate rows: 75
- Users appearing in both groups: 560

These issues were handled by removing duplicate rows, mismatched records and users appearing in both groups.

Final cleaned dataset: **118,628 records**.

## 4. Results

| Metric | Result |
|---|---:|
| Control visitors | 59,281 |
| Treatment visitors | 59,347 |
| Control conversions | 7,095 |
| Treatment conversions | 7,453 |
| Control conversion rate | 11.97% |
| Treatment conversion rate | 12.56% |
| Conversion improvement | +0.59 percentage points |
| Z-statistic | 3.0971 |
| P-value | 0.00195 |
| 95% Confidence Interval | 0.22 to 0.96 percentage points |

## 5. Conclusion and Recommendation

The new landing page achieved a conversion rate of 12.56%, compared with 11.97% for the old landing page.

The p-value of 0.00195 is below the significance level of 0.05. Therefore, the difference is statistically significant, and the null hypothesis is rejected.

However, the improvement is approximately 0.59 percentage points, which is below the manager's minimum business target of 1 percentage point.

**Recommendation:** Although the redesigned landing page improves conversions, it does not meet the required business target. Therefore, the company should not yet adopt the redesign based on the results of this experiment.
