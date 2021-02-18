Often, you have downloaded data from a survey where the responses now only have a numeric coding.

For example, you may have asked participants questions like "What degree do you study for?", and given them response options like "bachelor's degree", "master's degree", "doctoral degree", and "other". However, in your data this now only shows up with a numeric coding.
This is useful for some purposes, but not for others.

If you downloaded your data using the `formr` package, then it is easy to replace your numeric coding with the choice labels, because these labels are included in the data object you downloaded.

You can switch to the choice labels using the `formr::choice_label_for_values` function.

## Replacing numeric values with choice labels for a single column
Imagine I have a column named **degree_studied** with the responses to the question "What degree do you study for?".
I can replace the numeric values in this column with the choice labels like so:

```
library(tidyverse)
library(formr)

survey_data <- readRDS("survey_data.RDS") # or wherever you stored the survey data you downloaded

survey_data %>%
  mutate(degree_studied = choice_labels_for_values(survey_data, "degree_studied"))
```

## Replacing numeric values with choice labels for multiple columns
Imagine I have three consecutive columns, **degree_studied**, **current_job**, **annual_income** and want to do this for all three.

You can do this like so:

```
survey_data %>%
  mutate(across(c(degree_studied, current_job, annual_income), ~ choice_labels_for_values(survey_data, cur_column())))
```

Or, because the columns you want to replace are all next to each other:

```
survey_data %>%
  mutate(across(c(degree_studied:annual_income), ~ choice_labels_for_values(survey_data, cur_column())))
```

