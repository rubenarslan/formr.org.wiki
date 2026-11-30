*This page used to log in with your email and password (`formr_connect()` and a `.passwords.R` file). The formr R package now gets your data through formr's API, with an API credential that stays in your computer's keyring. The steps below show the current way.*

If you use R and RStudio, then the best way to get your survey data out of `form{r}` is to use the `formr` R package to download your data. 
For this example, we'll assume you'll put your code for downloading your data in an R Markdown file.

## Step 1: Install the `formr` package
Install the `formr` package by running these commands in an R console:

```
install.packages("remotes")
remotes::install_github("rubenarslan/formr")
```

## Step 2: Get an API credential
You will want to keep your credentials private, so you should not put them in the R Markdown file. You also don't need your formr password for this. You create an API credential instead, a `client_id` and a `client_secret` that can only do what you allow.

1. In formr, open your account page and go to *API Credentials*. The API needs admin level 2 on your account. The rights to create studies give level 1. If the tab says you have no API access, ask the people who run your formr instance for it.
2. Give the credential a label, e.g. `download`, and tick the scopes `data:read` (your participants' answers), `run:read` (`formr_api_results()` reads your study's modules) and `session:read` (so it can leave out your test users).
3. Under runs, select your study. If you select none, the credential can read all your studies.
4. Click *Create credential*. The page shows the `client_id`, the `client_secret` and the R commands that store them. Copy them right away, because formr can't show the secret again.

## Step 3: Store the credential
Run the command from the credential page once, in an R console (not in your R Markdown file). It looks like this, with your formr instance's API address as `host`:

```r
library(formr)
formr_store_keys(
    host = "YOUR_API_ADDRESS",
    client_id = "YOUR_CLIENT_ID",
    client_secret = "YOUR_CLIENT_SECRET"
)
```

This keeps the credential in your computer's keyring (the first time, R offers to install the `keyring` package for it). Your R Markdown file then holds no secrets, so you can share it with others.

## Step 4: Download data from a study
Now create an R Markdown file, for example named **download-data.Rmd**.

In a code chunk in this file, authenticate with `formr_api_authenticate()` (this picks up the stored keys), then download the data with `formr_api_results()`:

```r
library(formr)
formr_api_authenticate(host = "YOUR_API_ADDRESS")

results <- formr_api_results("my-study")

# or one data frame per survey, in a list
results_by_survey <- formr_api_results("my-study", join = FALSE)
survey_data <- results_by_survey$survey_name
```

"my-study" here is the name of your study in formr, the one in its admin address (`admin/run/my-study`). `formr_api_results()` fetches the results of every survey in the study and joins them into one data frame. If more than one table comes back (several surveys, or a study whose Shuffle has assigned someone), every survey column except `session` gets the survey's name added, e.g. `extraversion_big5`. If people fill out more than one survey several times, as in a diary, use `join = FALSE` and combine the tables yourself: the joined data frame pairs every row of one survey with every row of the other, without a warning. It reverse-scores items whose name ends in "R" and computes your scales (items such as `extraversion1`, `extraversion2R` and `extraversion3` become `extraversion`). Your question texts and the labels of your response options come along too.

Your own test participants are left out unless you set `remove_test_sessions = FALSE`. So are participants you added under *New Named User* with a name: formr puts `XXX` into their user codes, and the package takes every such code for a test. If you invited people that way, set `remove_test_sessions = FALSE` and leave out your test users yourself.

## Step 5: Store your data
You might just store the data into a CSV:

```
write.csv(results, "survey_data.csv")
```

However, one of the advantages of downloading with the `formr` package instead of clicking 'export results' in formr is that the object you download with the `formr_api_results()` function includes e.g. the labels for your response options.

That is, you might have data where responses to "what degree do you study for" are now numeric, and e.g. a '2' means 'undergraduate degree'.
If you export a CSV from formr, this information is dropped. In the data from `formr_api_results()`, such items are labelled vectors (from the [haven](https://haven.tidyverse.org) package), and `haven::as_factor()` turns them into factors with your labels (see [Replace numeric coding with choice labels in your data](https://github.com/rubenarslan/formr.org/wiki/Replace-numeric-coding-with-choice-labels-in-your-data)).

Therefore, instead of storing your data as a CSV, you may want to store it as an R object like so:

```
saveRDS(results, "survey_data_full.RDS")
# read in with readRDS("survey_data_full.RDS")
```
