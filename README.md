![SleepWell Insights — Sleep, Health and Lifestyle Data Analysis](docs/project_cover.png)

# SleepWell Insights

An exploratory data analysis project investigating the relationships between sleep duration, sleep quality, reported sleep disorders, and lifestyle factors using R.

**Technology stack:** R · R Markdown · ggplot2 · dplyr · corrplot · ggbeeswarm

## Overview

The bundled dataset contains 374 observations, with 13 variables including age, occupation, sleep duration and quality, physical activity, stress, BMI category, blood pressure, heart rate, daily steps and sleep-disorder category.

- How do sleep duration and quality differ by reported sleep-disorder category?
- How do activity, stress and BMI distributions vary across groups?
- How do patterns differ by age, gender and occupation?

## Approach

1. Check missing values and standardize BMI category labels.
2. Group observations by sleep-disorder category and demographic variables.
3. Compare distributions using histograms, box plots, violin plots and bar charts.
4. Explore relationships using scatter plots and descriptive statistics.

## Results

The following summary was calculated from the CSV in the original project archive.

| Recorded sleep-disorder category | Observations | Mean sleep duration (hours) | Median sleep duration (hours) | Mean quality score | Median quality score |
| --- | ---: | ---: | ---: | ---: | ---: |
| None | 219 | 7.36 | 7.40 | 7.63 | 8 |
| Sleep apnea | 78 | 7.03 | 6.80 | 7.21 | 6 |
| Insomnia | 77 | 6.59 | 6.50 | 6.53 | 7 |

The no-disorder group has the longest mean sleep duration and highest mean quality score. The order of the two disorder groups depends on whether mean or median quality is compared.

## Getting started

The analysis is available directly as [analysis.Rmd](analysis.Rmd). It reads the CSV from the existing archive using a relative path, so no personal computer directory is required.

Install the R dependencies:

```r
install.packages(c("rmarkdown", "ggplot2", "dplyr", "corrplot", "ggbeeswarm"))
```

Open the repository in RStudio, open `analysis.Rmd`, and knit to HTML (or run the cells). For PDF output, a LaTeX installation is also required.

## Repository contents

- [analysis.Rmd](analysis.Rmd) — R Markdown analysis and visualization code.
- [Original project archive](Sleep%2C%20Health%20and%20Lifestyle.zip) — original analysis and dataset, retained for reference.

## Notes

This is a descriptive analysis of the supplied dataset, not a clinical study or a diagnostic tool. The dataset's sampling method and provenance are not documented in the original repository; the summaries should not be generalized to a population. Associations cannot establish causal relationships, and counts must not be interpreted as prevalence or incidence without appropriate group denominators.
