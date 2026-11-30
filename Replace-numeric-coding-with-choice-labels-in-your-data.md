You may have data from a survey where the responses now only have a numeric coding.

For example, you may have questions like "What degree do you study for?", with response options like "bachelor's degree", "master's degree", "doctoral degree", and "other" where the answers are now shown as 1, 2, 3, and 4.
This is useful for some purposes, but not for others.

If you [downloaded your data using the `formr` R package's `formr_api_results` function](https://github.com/rubenarslan/formr.org/wiki/Import-your-data-to-R-using-the-%60formr%60-package) it is easy to replace your numeric coding with the choice labels. 
That's because the labels are included in the data object you downloaded: choice items are labelled vectors from the [haven](https://haven.tidyverse.org) package.
You can switch to the choice labels using the `haven::as_factor` function.

## Replacing numeric values with choice labels for a single column
Imagine you have a column named **degree_studied** with the responses to the question "What degree do you study for?" (in a joined data frame the column may be called `degree_studied_intake`).
Replace the numeric values in this column with the choice labels like so:

```
library(tidyverse)
library(haven)

survey_data <- readRDS("survey_data_full.RDS") # or wherever you stored the survey data you downloaded

survey_data %>%
  mutate(degree_studied = as_factor(degree_studied))
```

## Replacing numeric values with choice labels for multiple columns
To replace numeric values with choice labels for all labelled columns, use the function `is.labelled` (also from haven) to tell whether a column is labelled.

```
survey_data %>%
  mutate(across(where(is.labelled), as_factor))
```

If you downloaded your data with the older `formr_results()` function, `formr::choice_labels_for_values(survey_data, "degree_studied")` does the same for one column. It doesn't work with data from `formr_api_results()`.
